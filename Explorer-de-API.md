# Explorer de API

## Objetivo
Documentar e explorar interativamente as rotas registradas no `router_v2` (geradas por `guaraci generate`/`guaraci scaffold` ou registradas manualmente) sem Swagger UI, sem OAuth, sem bundle externo e sem cache: o catálogo é recalculado a cada request, a partir do estado real do processo.

## Ativacao
```lua
local guaraci = require("guaraci")

guaraci.enable_explorer({
  path = "/__guaraci/explorer",   -- default; app.js/style.css sao sempre path .. "/app.js" / "/style.css"
  env = "dev",                    -- default: os.getenv("GUARACI_ENV") -> "prod"
  force_production = false,       -- unico jeito de habilitar quando env == "prod"
  title = "Guaraci API",
  version = "0.1.0"
})
```

- `guaraci dev` chama `enable_explorer({ env = "dev" })` automaticamente a cada reload — nenhuma configuração extra é necessária para usar o explorer em desenvolvimento.
- Em CGI (ou qualquer deploy), quem decide habilitar é a aplicação: chame `guaraci.enable_explorer(opts)` dentro do seu `app.lua`/entrypoint.
- `force_production`, `path`, `title` e `version` só são lidos de `opts`, nunca de query string, cookie ou header do cliente.

## Fail-closed em produção
Quando `env == "prod"` (via `opts.env` ou `GUARACI_ENV=prod`) e `force_production` não é exatamente `true`:
- `enable_explorer` retorna `nil, "explorer_disabled_in_production"`.
- **Nenhuma das 4 rotas é registrada** — não há checagem em runtime nem custo por request; as rotas simplesmente não existem, então caem no `404` padrão do roteador, indistinguível de uma rota que nunca existiu.

Com `force_production = true` em produção, as 4 rotas são registradas normalmente e `guaraci_audit.log_security("api_explorer_enabled_in_production", { path = ... })` é chamado uma única vez, na chamada de `enable_explorer`.

## Rotas
| Rota | Content-Type | Observações |
|---|---|---|
| `GET /__guaraci/api-docs` | `application/json; charset=utf-8` | **sempre fixa**, não configurável; documento OpenAPI 3.0.3 simplificado, recalculado a cada request |
| `GET <path>` (default `/__guaraci/explorer`) | `text/html; charset=utf-8` | página do explorer; emite `Set-Cookie: guaraci_csrf_token=<64 hex>; Path=/; SameSite=Lax` (sem `HttpOnly`, de propósito — o JS precisa ler o cookie para o double-submit) |
| `GET <path>/app.js` | `application/javascript; charset=utf-8` | sempre `path .. "/app.js"`, não configurável individualmente |
| `GET <path>/style.css` | `text/css; charset=utf-8` | sempre `path .. "/style.css"`, não configurável individualmente |

Falha ao construir o documento OpenAPI responde `500` com o formato padrão de erro (`{status,error="openapi_build_failed",message="Internal Error",request_id}`) e chama `guaraci_audit.log_error("openapi_build_failed", {error=...})`.

## Documento OpenAPI
- `openapi: "3.0.3"`; `info.title`/`info.version` vêm de `opts.title`/`opts.version`.
- Cada rota gerada por `guaraci generate`/`guaraci scaffold` aparece com `operationId` (o nome registrado no `router_v2`), `summary`, parâmetros de path/query conhecidos, `requestBody` (create/update) e as respostas observáveis por operação.
- `components.schemas.<Modelo>` e `components.schemas.<Modelo>Input` refletem os campos declarados em `--fields`, preservando a ordem de declaração; `tenant_id` só aparece quando o recurso **não** foi gerado com `--no-tenant`; `required` só aparece quando há pelo menos um campo obrigatório.
- Rotas registradas manualmente (ad-hoc, sem passar por `guaraci generate`) aparecem com os parâmetros de path extraídos do padrão da rota e um corpo genérico (`{"type":"object","additionalProperties":true}`) — **nunca** com campos inventados.
- As rotas internas do próprio explorer (`/__guaraci/...`) nunca aparecem no documento que ele mesmo serve.

**Limitação documentada (não é bug):** `auto_crud.generate` não é modificado, então a resposta HTTP crua de `list`/`get` carrega o valor literal da coluna. Um campo `boolean` chega como `0`/`1` (não `true`/`false`); um campo `table` chega como a string JSON crua da coluna (não um objeto aninhado). O documento OpenAPI descreve o tipo *lógico* do campo (`boolean`/`object`), porque é isso que o schema do modelo declara — a serialização de resposta tem essa particularidade conhecida.

## Interface web
- HTML estático (`src/api_explorer/assets.lua`), sem interpolação de dado dinâmico nenhuma; um único `<script src="<path>/app.js"></script>` same-origin, sem `<script>` inline, sem `onclick`/handlers inline, sem CDN/framework externo. Satisfaz `Content-Security-Policy: default-src 'self'` sem precisar de hash/nonce.
- `app.js` busca `GET /__guaraci/api-docs`, lista as operações agrupáveis/filtráveis por método HTTP e texto livre (path/operationId/summary), e renderiza tudo via `textContent`/`createElement` — nunca `innerHTML` com dado vindo da API (defesa contra um nome de rota/campo malicioso).
- Cada operação tem um formulário "Send": campos obrigatórios de path são validados no cliente antes de enviar; operações com `requestBody` ganham um editor de JSON, validado com `JSON.parse` no cliente antes do envio (corpo inválido nunca é enviado).
- A resposta mostra status, **todos** os headers e o corpo — JSON formatado quando válido, texto puro quando não; erro de rede ou status não-2xx aparece como erro visível, nunca como sucesso vazio.
- Tamanho combinado de HTML+CSS+JS é verificado em teste (`< 50 KiB`); hoje soma bem menos que isso.

## CSRF no explorer
A página emite o cookie `guaraci_csrf_token`; `app.js` o lê e envia `X-CSRF-Token` com o **mesmo valor exato** em toda requisição `POST`/`PUT`/`PATCH`/`DELETE` disparada pela UI (nunca em `GET`/`HEAD`). Toda mutação passa pela mesma pipeline de `handle_request` que qualquer outra requisição: se a aplicação registrou `guaraci.middleware_csrf()`, o explorer se comporta como qualquer cliente — token ausente ou incorreto responde `403 csrf_token_invalid`; nada é desabilitado ou contornado para a UI.

## Corpo das requisições mutáveis
O editor de JSON do explorer valida o payload como JSON **no cliente**, mas o transmite como `application/x-www-form-urlencoded` (chaves de topo; um valor aninhado é re-serializado com `JSON.stringify`). Isso não é um detalhe cosmético: **o framework não tem um decodificador de corpo JSON** (`adapter_cgi.lua` só popula `req.body_table` a partir de `multipart` e `application/x-www-form-urlencoded`; `json_util.lua` só tem `encode`, não `decode`). Um cliente externo que enviar `Content-Type: application/json` para uma rota gerada **não** terá `req.body_table` populado — use `application/x-www-form-urlencoded` até uma futura versão adicionar um decodificador JSON na camada do adapter.

## Tenant
Sem `--no-tenant`, a rota gerada exige o header `X-Tenant-Id`; sem ele, a resposta é `403` (texto `Tenant context required`, sem código estruturado — é o comportamento padrão de `dataware_tenancy.create_middleware`, não um formato customizado do gerador). Com `--no-tenant`, nenhuma requisição é bloqueada por falta desse header.

**Limitação conhecida, não corrigida nesta feature:** o extrator padrão de tenant (`src/dataware_tenancy.lua`) procura o header como `"X-Tenant-Id"` ou `"x-tenant-id"`, mas o adapter CGI normaliza nomes de header para MAIÚSCULAS (`HTTP_X_TENANT_ID` -> `X-TENANT-ID`) na volta do round-trip — nenhuma das duas variantes casa. **Isso significa que extração de tenant via header nunca funcionou sobre HTTP real (`guaraci dev` ou CGI)**, só em chamadas diretas a `handle_request` nos testes (que constroem a tabela de headers com a capitalização que o próprio teste escolher). Confirmado manualmente com `curl` contra `guaraci dev`. Está fora do escopo desta feature (o arquivo não está em nenhuma das 8 stories do CLI generator/explorer) — ver [[Seguranca-e-Conformidade]] para o registro completo.

## Referencias
- [[CLI]]
- [[Pacote-e-API]]
- [[Seguranca-e-Conformidade]]
