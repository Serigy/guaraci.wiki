# Tratamento de Erros

## Objetivo
Garantir que toda falha termine em uma resposta segura, previsivel e auditavel, sem vazar detalhes internos.

## Isolamento no pipeline
`handle_request` executa o pipeline dentro de `pcall`. Qualquer excecao nao tratada vira `500` com codigo `unhandled_exception`, e o erro e registrado via `guaraci_audit.log_error`.

Falhas esperadas recebem codigos proprios:

| Codigo | Status | Origem |
|---|---|---|
| `default_hook_load_error` | 500 | hook padrao de security headers nao carregou |
| `upload_error` | 400/413 | multipart invalido ou arquivo grande demais |
| `hook_error` | 500 | excecao em hook de qualquer estagio |
| `middleware_error` | 500 | excecao em middleware de `before_request`/`after_request` |
| `route_invalid_path` | 404 | path invalido no roteador de file-system |
| `route_not_found` | 404 | template/rota inexistente |
| `template_read_error` | 500 | falha de leitura do template |
| `template_compile_error` | 500 | falha de compilacao do template |
| `template_render_error` | 500 | falha no sandbox |
| `unhandled_exception` | 500 | excecao fora dos pontos tratados |

Middlewares de seguranca tambem respondem com codigos estaveis: `csrf_token_invalid` (403), `cors_origin_not_allowed` (403) e `rate_limit_exceeded` (429, `retryable: true`).

## Handler padrao
`error_handler.create_default(config)` devolve uma funcao com a assinatura:

```lua
handler(err, { req = req, res = res, opts = opts }) -> { status, headers, body }
```

Comportamento:
- normaliza tabela, string ou valor desconhecido em `{ status, code, message, details }` (status padrao 500)
- em `status >= 500` e ambiente diferente de `dev`, a mensagem publica vira `Internal Error`
- em `dev`, `details` e exposto para status >= 500
- o payload inclui `request_id` (`req.context_id`), para correlacao com logs
- o formato do corpo e negociado pelo header `Accept`

## Negociacao de formato
`error_formatter.negotiate(accept, default_format)` escolhe:

1. `application/json` -> JSON
2. `application/xml` ou `text/xml` -> XML
3. `text/html` -> HTML
4. `application/*` -> JSON
5. `text/*` -> HTML
6. `*/*` ou ausente -> formato padrao (`json`)

Exemplo JSON:

```json
{
  "status": 404,
  "error": "route_not_found",
  "message": "Not Found",
  "request_id": "ctx-1712345678-424242"
}
```

Exemplo XML:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<error>
  <status>404</status>
  <code>route_not_found</code>
  <message>Not Found</message>
</error>
```

## Ambiente
O ambiente e resolvido a cada request, no momento em que o handler trata o erro: `opts.env` quando presente (o dev server passa `"dev"`), senao `GUARACI_ENV`, senao `prod`. Em `prod`, detalhes nunca aparecem; em `dev`, `details` e exposto para status >= 500.

O handler global nao fixa ambiente. Para expor detalhes sem variavel de ambiente, injete um handler:

```lua
local guaraci = require("guaraci")
local error_handler = require("error_handler")

guaraci.set_error_handler(error_handler.create_default({ env = "dev" }))
```

`guaraci.reset_error_handler()` volta ao handler global, que tambem resolve o ambiente a cada request.

Precedencia em `handle_request`: `opts.error_handler`, depois `error_handler.create_default({ env = opts.env })` quando `opts.env` e string, por fim o handler global.

## Handler customizado

```lua
local ok, err = guaraci.set_error_handler(function(erro, ctx)
  return {
    status = tonumber(erro.status) or 500,
    headers = { ["Content-Type"] = "application/json; charset=utf-8" },
    body = '{"code":"custom_error","message":"Falha controlada"}'
  }
end)

if not ok then
  -- err = "error_handler_must_be_function"
end
```

`set_error_handler` aceita apenas funcao. Se o handler customizado lancar excecao ou devolver algo que nao seja tabela, `error_handler.apply` cai no handler de producao com codigo `error_handler_failure` (500); a excecao nao escapa do `handle_request` e o cleanup sempre roda.

## Falhas em hooks e middlewares
- hook com excecao: `hooks.run_stage` marca o estagio como `hook_error`; no `handle_request` a resposta final e reescrita pelo handler de erro (`hook_error`, 500)
- hooks `before_request` rodam antes do middleware global: um stop de hook pula todo o middleware
- hook `before_request`/`before_render` que retorna `true` deixando `200` e corpo vazio: `403` (fail-closed); use `204` para corpo vazio intencional
- middleware global com excecao: a cadeia interrompe e o erro e registrado como `middleware_error`
- middleware de grupo com excecao: o wrapper roda sob `pcall`, audita `group_middleware_error` e propaga a falha (500 seguro)
- middleware de seguranca deve sempre preencher `res.status` e `res.body` antes do short-circuit; caso contrario a resposta vira `403` (fail-closed)
- a cadeia e os hooks `after_request` rodam em toda resposta; um hook de `after_request` nunca e interrompido (headers de seguranca sempre aplicados)
- erro de upload: `Payload too large` (413) ou `Invalid upload` (400) para falhas do cliente, `500` para falha de armazenamento no servidor; o motivo cru vai para `details` (apenas em dev) e para a auditoria, sem internals no corpo
- uploads multi-arquivo registram cada arquivo imediatamente; se um falhar, os anteriores sao removidos (sem orfaos)
- resposta com nome/valor de header invalido (CR/LF/NUL): `response_to_cgi` responde `500` generico mantendo `X-Frame-Options`, `nosniff` e CSP, e audita `response_header_rejected`
- falha do store de rate-limit: `429 rate_limit_unavailable` (fail-closed, salvo `fail_open = true`) e evento `ratelimit_store_write_failed`

## Praticas corretas
- Nao devolver `message` de banco, stack trace ou caminho de arquivo ao cliente.
- Usar `code` estavel para decisao automatica do cliente e `retryable` para retry.
- Correlacionar `request_id` da resposta com o log JSONL.
- Testar os fluxos 400, 401, 403, 404, 413, 429 e 500.
- Manter `details` restrito a ambientes de desenvolvimento.

## Referencias
- `src/error_handler.lua`
- `src/error_formatter.lua`
- `tests/error_handler_spec.lua`
- `tests/guaraci_error_flow_spec.lua`
- [[Auditoria-e-Hooks]]
