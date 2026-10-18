# Pacote e API

## Modulo principal: `guaraci`

## Entrada principal
```lua
local guaraci = require("guaraci")
local res = guaraci.handle_request(raw_req, opts)
```

## Contrato de `raw_req`
```lua
{
  method = "GET",
  path = "/",
  query = { key = "value" },
  body = "",
  headers = { ["Content-Type"] = "text/html" }
}
```

Campos relevantes de request no ciclo atual:
- `params`: parametros de rota (router explicito)
- `body_table`: payload estruturado para binding/validacao
- `form_data` e `files`: fluxo multipart
- `context_id`: isolamento request-scoped

## `opts` principais de `handle_request`
- `templates_root`: raiz de templates (`views` por padrao)
- `base_response`: resposta inicial
- `escape`: funcao de escape customizada
- `template_mode`: `html` ou `text`
- `template_api`: valores legados expostos ao template
- `template_functions`: registry allow-list de funcoes
- `template_partials`: registry allow-list de parciais
- `auto_register_default_hooks`: ativa hooks padrao
- `security_headers_path`: caminho do hook de headers

## Contrato de resposta (`res`)
```lua
{
  status = 200,
  headers = {},
  body = "..."
}
```

Helper JSON disponivel na resposta:

```lua
return res.json({ ok = true }, 200)
```

## API de roteamento (Fase 10)
```lua
local router = guaraci.router()

router.get("/health", function(req, res)
  return res.json({ ok = true }, 200)
end)

router.post("/users", function(req, res)
  return res.json({ created = true }, 201)
end)
```

Grupo de rotas:

```lua
local api = guaraci.group("/api/v1")
api.get("/users/:id", function(req, res)
  return res.json({ id = req.params.id }, 200)
end)
```

## API de modelos (Fase 11)
```lua
local User = guaraci.model("User")
  :schema({
    id = "integer|pk",
    name = "string|required",
    email = "string|required|email"
  })
```

## API SQLite de referencia (Fase 11/13)
```lua
local ok, err = guaraci.init_dataware_sqlite({
  db_path = "app.db"
})
assert(ok, err)
```

## API de validacao e bind (Fase 14)
```lua
local schema = guaraci.validator_schema({
  name = "string|required|min:2|max:80",
  age = "integer|min:18|max:120"
})

local bound, errors = guaraci.bind(req, schema, { source = "body_table" })
if not bound then
  return res.json({
    code = "validation_error",
    errors = errors
  }, 422)
end
```

## Fabrica de middlewares de seguranca (Fase 14)
- `guaraci.middleware_cors(opts)`
- `guaraci.middleware_csrf(opts)`
- `guaraci.middleware_ratelimit(opts)`

Registro global:

```lua
guaraci.use(guaraci.middleware_cors({ allowed_origins = { "https://app.exemplo.com" } }), "cors", 10)
```

## Praticas corretas de API
- Tratar toda entrada externa como nao confiavel.
- Usar schemas explicitos para payloads mutaveis.
- Padronizar respostas de erro para clientes HTTP.
- Registrar middlewares com nome e prioridade para rastreabilidade.

## Modulos de suporte
- `guaraci_io`: fabrica req/res
- `parser`: compilacao `.gc` para Lua
- `sandbox`: execucao isolada
- `router` e `router_v2`: resolucao de template e roteamento explicito
- `hooks` e `middleware_chain`: extensao de pipeline
- `db`: wrapper SQL seguro
- `validator` e `binder`: validacao e coercao de payload
- `middleware_cors`, `middleware_csrf`, `middleware_ratelimit`: seguranca de borda
- `adapter_cgi`: ponte CGI
- `guaraci_audit`: logs estruturados
