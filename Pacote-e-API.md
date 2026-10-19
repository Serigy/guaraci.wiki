# Pacote e API

Referencia da superficie publica do modulo `guaraci`, gerada a partir de `src/guaraci.lua` e dos modulos que ele expoe.

## Modulo principal

```lua
package.path = "./src/?.lua;./?.lua;" .. package.path
local guaraci = require("guaraci")
```

Todo acesso passa por `handle_request` ou pelas fabricas de roteamento, middleware, modelo, validacao e erro descritas abaixo.

## Ordem de despacho

A partir desta versao, uma requisicao segue:

1. hooks `before_request` e cadeia global de middlewares (`middleware_chain`, estagio `before_request`, prioridade decrescente)
2. `router_v2.match(method, path)` para caminhos seguros
3. se uma rota explicita casar, os middlewares do grupo (quando houver) rodam e depois o handler recebe `(req, res, context)`
4. se nenhuma rota casar, fallback para o roteador de file-system (`router.resolve_or_404`), seguido de `before_render`, `parser.compile`, `sandbox.render_template` e `after_request`

Os parametros `:nome` de rotas explicitas chegam no terceiro argumento do handler: `ctx.params.nome`. A cadeia `after_request` e os hooks `after_request` rodam tambem para rotas explicitas.

Caminhos de rota explicita que contenham `..`, barra invertida ou NUL (inclusive percent-encoded) sao recusados, caem no fallback/`404` e geram o evento de auditoria `route_path_refused`.

Um `context_id` vindo do cliente so e aceito quando casa com `^[%w%-_@]{8,64}$` (o `@` cobre ids do Apache `mod_unique_id`). So ids fornecidos pelo servidor viram `context_id`: `REQUEST_ID`, depois `UNIQUE_ID`; o header `X-Request-Id` do cliente **nunca** e usado como `context_id` e fica apenas em `req.client_request_id`. Sem id do servidor, o core gera um com `guaraci_random`.

Antes desta versao, `handle_request` despachava apenas o roteador de file-system; `router_v2`, grupos e `middleware_chain` eram registrados mas nao executados.

## Entrada principal

```lua
local res = guaraci.handle_request(raw_req, opts)
```

### Contrato de `raw_req`

```lua
{
  method = "GET",
  path = "/",
  query = { key = "value" },
  body = "",
  headers = { ["Content-Type"] = "text/html" },
  body_table = nil,   -- payload estruturado para bind/validacao
  form_data = {},     -- campos de formulario (urlencoded ou multipart)
  files = {},         -- uploads ja processados pelo file_manager
  params = {},        -- disponivel para adapters customizados (rotas usam ctx.params)
  context_id = nil,   -- REQUEST_ID/UNIQUE_ID/X-Request-Id validos ou gerado automaticamente
  client_request_id = nil, -- X-Request-Id valido que nao venceu a precedencia
  remote_addr = nil,  -- IP do cliente (REMOTE_ADDR no CGI, peer no dev server)
  upload_error = nil  -- erro de upload detectado pelo adapter
}
```

O `req` entregue ao pipeline e somente leitura: escrever em qualquer campo gera o erro `Request e somente leitura: <chave>`.

### `opts` de `handle_request`

- `templates_root`: raiz dos templates (padrao do roteador: `views`)
- `base_response`: resposta inicial (`status`, `headers`, `body`)
- `error_handler`: handler de erro pontual, sobrepoe o global
- `env`: `"dev"` expoe detalhes de erro (o dev server usa esse valor); sem ele, o handler le `GUARACI_ENV` a cada request
- `escape`: funcao de escape customizada (padrao `guaraci.escape_html`)
- `template_mode`: `html` (padrao) ou `text`
- `template_api`: valores legados expostos ao template
- `template_functions`: registry allow-list de funcoes
- `template_partials`: registry allow-list de parciais
- `auto_register_default_hooks`: `false` desativa os hooks padrao
- `security_headers_path`: caminho do hook de headers de seguranca

## Contrato de resposta

```lua
{
  status = 200,
  headers = {},
  body = "..."
}
```

Helper JSON:

```lua
return res.json({ ok = true }, 200)
```

## Superficie publica

| Funcao | Assinatura | Papel |
|---|---|---|
| `handle_request` | `(raw_req, opts) -> res` | pipeline completo de uma requisicao |
| `escape_html` | `(value) -> string` | escape de `& < > " '` |
| `router` | `() -> router_v2` | router explicito por metodo HTTP |
| `group` | `(prefix) -> route_group` | grupo de rotas com prefixo |
| `use` | `(middleware_fn, name, priority) -> name` | middleware global no estagio `before_request` |
| `create_context` | `(request_id) -> request_id` | contexto request-scoped |
| `cleanup_contexts` | `() -> true` | limpa contextos pendentes |
| `debug_routes` | `() -> table` | rotas registradas por metodo |
| `debug_middlewares` | `() -> table` | middlewares por estagio |
| `model` | `(name) -> model` | cria/obtem modelo Dataware |
| `get_model` | `(name) -> model` | obtem modelo registrado |
| `list_models` | `() -> array` | lista modelos (`name`, `table_name`) |
| `clear_models` | `() -> nil` | limpa o registry |
| `init_dataware_sqlite` | `(opts) -> true \| nil, err` | configura driver SQLite no `db` |
| `validator_schema` | `(schema_def) -> schema` | compila schema de validacao |
| `validate` | `(payload, schema_def, opts) -> true \| nil, errors` | valida payload |
| `bind` | `(req, schema_def, opts) -> bound \| nil, errors` | coage e valida a partir do request |
| `validate_and_bind` | `(req, schema_def, opts) -> bound \| nil, errors` | alias de `bind` |
| `middleware_cors` | `(opts) -> fn` | fabrica de middleware CORS |
| `middleware_csrf` | `(opts) -> fn` | fabrica de middleware CSRF |
| `middleware_ratelimit` | `(opts) -> fn` | fabrica de middleware de rate-limit |
| `set_error_handler` | `(handler_fn) -> true \| nil, err` | define handler global |
| `reset_error_handler` | `() -> true` | volta ao handler padrao |
| `enable_explorer` | `(opts) -> true \| nil, "explorer_disabled_in_production"` | ativa `GET /__guaraci/api-docs` e o explorer web; ver [[Explorer-de-API]] |

## Roteamento

```lua
local router = guaraci.router()

router.get("/health", function(req, res)
  return res.json({ ok = true }, 200)
end)

router.get("/users/:id", function(req, res, ctx)
  return res.json({ id = ctx.params.id }, 200)
end)
```

Verbos disponiveis: `get`, `post`, `put`, `patch`, `delete`, `head`. Todos delegam a `router.register(method, pattern, handler, name)`.

- `:nome` vira grupo de captura `([^/]+)` e chega em `ctx.params.nome` (terceiro argumento do handler)
- trecho entre chaves (`{[0-9]+}`) vira grupo de captura com o padrao Lua indicado
- rotas sao armazenadas por metodo HTTP
- utilitarios: `router.match(method, path)`, `router.get_routes(method)`, `router.count()`, `router.debug_routes()`, `router.clear()`

## Grupos de rotas

```lua
local api = guaraci.group("/api/v1")

api.get("/users/:id", function(req, res, ctx)
  return res.json({ id = ctx.params.id }, 200)
end)
```

`group.use(fn, name, priority)` registra middlewares no escopo do grupo (consultaveis por `group.get_middlewares()`). O wrapper do grupo executa esses middlewares antes do handler, em prioridade decrescente e depois por nome; retornar `true` faz short-circuit e pula o handler. A cadeia global registrada por `guaraci.use` roda antes e tambem protege o fallback de file-system.

## Middlewares

Registro global:

```lua
guaraci.use(guaraci.middleware_cors({
  allowed_origins = { "https://app.exemplo.com" }
}), "cors", 10)
```

Prioridade maior executa primeiro (padrao 50). Hooks `before_request` rodam **antes** do middleware global, entao um stop de hook (que pula todo o middleware) ignora ate middlewares de prioridade maior. Um middleware ou hook `before_*` que retorna `true` faz short-circuit e **deve definir `res.status` e `res.body` explicitamente**; para respostas vazias intencionais (health check) use `204`, porque o `200` vazio padrao vira `403` (fail-closed) na cadeia global, no wrapper de grupo e nos hooks. A cadeia e os hooks `after_request` (security headers) rodam em **toda** resposta — sucesso, `404`, `500`, erro de upload e qualquer short-circuit — e um hook de `after_request` nao pode ser interrompido por retorno `true` nem por falha de hook/middleware anterior. Middlewares de grupo rodam sob `pcall`: erro e auditado como `group_middleware_error` e propagado como falha do request.

### CORS (`middleware_cors`)
- `allowed_origins`: lista de origens permitidas (vazia = nao bloqueia)
- `allowed_methods`: padrao `GET, POST, PUT, PATCH, DELETE, OPTIONS`
- `allowed_headers`: padrao `Content-Type, Authorization, X-CSRF-Token`
- `allow_credentials`: `true` adiciona `Access-Control-Allow-Credentials`
- origem fora da allow-list: `403` com `cors_origin_not_allowed`
- `OPTIONS`: `204` com os headers de preflight

### CSRF (`middleware_csrf`)
- `header_name`: padrao `X-CSRF-Token`
- `cookie_name`: padrao `guaraci_csrf_token`
- `min_token_length`: padrao 16
- aplica-se a `POST`, `PUT`, `PATCH` e `DELETE`
- estrategia double-submit: header e cookie devem existir, ter tamanho minimo e ser iguais (comparacao em tempo constante)
- falha: `403` com `csrf_token_invalid`

### Rate-limit (`middleware_ratelimit`)
- `window_seconds`: padrao 60
- `max_requests`: padrao 100
- `client_ip_header`: header confiavel para a identidade (`"x-forwarded-for"`, padrao, ou `"x-real-ip"`); sem ele usa `req.remote_addr` (preenchido pelo adapter CGI a partir de `REMOTE_ADDR` e pelo dev server a partir do peer)
- `trusted_hops`: padrao 1; vale a N-esima entrada contada da direita de `X-Forwarded-For`, o salto adicionado pelo proxy confiavel (nunca o primeiro token, controlado pelo cliente)
- `trusted_proxy = true`: alias para `client_ip_header = "x-forwarded-for"` com 1 hop
- `store`, `store_path`, `GUARACI_RATELIMIT_STORE`: backend de contadores. Em CGI (`GATEWAY_INTERFACE` definido), com `store_path` ou `GUARACI_RATELIMIT_STORE`, o middleware usa `ratelimit_store.file`; um `store` injetado tem prioridade
- o caminho padrao do file store e `$TMPDIR` (ou `/tmp`) + `/guaraci_ratelimit_<hash do PWD>.db`; cada request reescreve o arquivo inteiro (limitacao conhecida, aceitavel em dev/sites pequenos; use um `store` proprio para volume)
- falha de escrita/close, arquivo corrompido ou caminho sem permissao conta como falha do store: audita `ratelimit_store_write_failed` e responde `429` com `rate_limit_unavailable` (fail-closed). Use `fail_open = true` para seguir servindo; um caminho invalido avisa uma vez no `create()`
- valor desconhecido em `client_ip_header` gera erro na criacao (aceita apenas `x-forwarded-for` ou `x-real-ip`)
- store em memoria dentro de CGI emite aviso no stderr a cada request (contadores zerariam); `guaraci dev` mantem os contadores no processo do servidor
- excedeu: `429` com `Retry-After` e `rate_limit_exceeded` (`retryable: true`)

## Contexto request-scoped

```lua
local ctx_id = guaraci.create_context()
local context_store = require("context_store")
context_store.set(ctx_id, "tenant_id", "acme")
guaraci.cleanup_contexts()
```

Chaves reservadas: `_request_id`, `system`, `__meta`. `context_store.make_readonly_api(id)` entrega uma visao somente leitura para templates.

## Modelos e dados

```lua
local User = guaraci.model("User")
  :schema({ id = "integer|pk", name = "string|required" })
  :table("users")
  :primary_key("id")

local found = User:find(1):first()
local created = User:create({ name = "Ana" })
local info = User:info()
```

Metodos do modelo: `:schema`, `:table`, `:primary_key`, `:tenant`, `:without_tenant`, `:has_many`, `:find`, `:create`, `:auto_crud(router, opts)`, `:info`.

SQLite de referencia:

```lua
local ok, err = guaraci.init_dataware_sqlite({
  db_path = "app.db"        -- ":memory:" por padrao
  -- sqlite_module = lsqlite3,
  -- connection = conexao_ja_aberta
})
```

Conexoes e statements do `lsqlite3` sao userdata; o driver aceita table ou userdata. Sem `lsqlite3` o retorno e `nil, "sqlite_module_not_available"`. Uploads usam `GUARACI_UPLOAD_DIR` como raiz (padrao `uploads`).

## Validacao e bind

```lua
local schema = guaraci.validator_schema({
  name = "string|required|min:2|max:80",
  email = "string|required|email",
  age = "integer|min:18|max:120"
})

local bound, errors = guaraci.bind(req, schema, { source = "body_table" })
if not bound then
  return res.json({ code = "validation_error", errors = errors }, 422)
end
```

Regras aceitas: `tipo`, `required`, `min:n`, `max:n`, `email`, `pattern:<lua pattern>`, `enum:a,b`. Tipos: `string`, `number`, `integer`, `boolean`, `table`; `email` e atalho para `string` com validacao.

- `bind` coage os tipos antes de validar
- `opts.source`: `"body_table"` ou `"form_data"`; sem hint, usa `body_table` nao vazio e depois `form_data`
- erros: `{ field, code, message }`, com `_request`, `_schema`, `_payload` para falhas estruturais
- `validate(payload, schema, { max_payload_bytes = ... })`: limite padrao de 1 MB

## Tratamento de erros

```lua
local error_handler = require("error_handler")

guaraci.set_error_handler(error_handler.create_default({ env = "dev" }))
-- ...
guaraci.reset_error_handler()
```

- o handler recebe `(err, { req, res, opts })` e devolve `{ status, headers, body }`
- o ambiente e resolvido a cada request: `opts.env` quando presente, senao `GUARACI_ENV`, senao `prod`
- em `prod`, status >= 500 viram `Internal Error` e detalhes sao omitidos; em `dev`, `details` e exposto
- `handle_request` usa `opts.error_handler`, depois `error_handler.create_default({ env = opts.env })` e por fim o handler global
- o formato do corpo e negociado pelo header `Accept`: JSON (padrao), XML ou HTML
- falha do proprio handler cai no fallback `error_handler_failure` com status 500; uma excecao do handler customizado nao escapa do `handle_request` (resposta 500 generica) e o cleanup sempre roda
- os security headers de `after_request` sao aplicados a toda resposta, inclusive `404`, `500`, erro de upload e short-circuits
- `response_to_cgi` recusa nomes/valores de header invalidos (CR/LF/NUL): responde `500` generico (mantendo `X-Frame-Options`, `nosniff` e CSP) e audita `response_header_rejected`
- erro de upload responde `Payload too large` (413) ou `Invalid upload` (400) para falhas do cliente, e `500` para falha de armazenamento no servidor; o motivo cru fica em `details` (apenas em dev) e no log de auditoria, sem internals no corpo
- uploads multi-arquivo sao registrados arquivo a arquivo; se um falhar, os anteriores sao removidos (sem orfaos)
- ids de request/contexto e nomes de arquivo de upload usam `guaraci_random` (`/dev/urandom`; o fallback semeado apenas evita sequencias repetidas e **nao e criptografico**)

Codigos internos do pipeline: `default_hook_load_error`, `upload_error`, `hook_error`, `middleware_error`, `route_invalid_path`, `route_not_found`, `template_read_error`, `template_compile_error`, `template_render_error`, `unhandled_exception`.

## Helpers de debug

```lua
guaraci.debug_routes()      -- { METODO = { { name, pattern, params } } }
guaraci.debug_middlewares() -- { before_request = {...}, before_render = {...}, after_request = {...} }
```

## Modulos de suporte

- `guaraci_io`: fabrica de req/res (req somente leitura, `res.json`)
- `guaraci_random`: bytes/hex/int imprevisiveis (`/dev/urandom` ou fallback semeado)
- `ratelimit_store`: stores de contadores (`memory`, `file` com rename atomico)
- `parser`: compilacao de `.gc` para Lua
- `sandbox`: execucao isolada do template
- `router`: roteador de file-system (fallback)
- `router_v2`: roteador explicito por metodo
- `route_group`: grupos com prefixo
- `middleware_chain`: cadeia global com prioridade
- `context_store`: contexto request-scoped
- `hooks`: hooks legados por estagio
- `db`: wrapper SQL com placeholders obrigatorios
- `sqlite_driver`: driver SQLite de referencia
- `dataware`, `query_builder`, `auto_crud`: modelos e CRUD
- `validator` e `binder`: validacao e coercao
- `middleware_cors`, `middleware_csrf`, `middleware_ratelimit`: seguranca de borda
- `multipart`, `file_validator`, `file_storage`, `file_manager`: uploads
- `error_handler`, `error_formatter`: erro seguro e negociacao de formato
- `adapter_cgi`: ponte CGI
- `guaraci_audit`: logs estruturados JSONL

## Praticas corretas de API

- Tratar toda entrada externa como nao confiavel.
- Usar schemas explicitos para payloads mutaveis.
- Padronizar respostas de erro para clientes HTTP.
- Registrar middlewares com nome e prioridade para rastreabilidade.
- Preferir rotas explicitas a depender da estrutura de diretorios.

## Referencias

- [[Roteamento-e-Hooks]]
- [[Validacao-e-Bind]]
- [[Tratamento-de-Erros]]
- [[Explorer-de-API]]
- [[CLI]]
- [[Banco-de-Dados]]
