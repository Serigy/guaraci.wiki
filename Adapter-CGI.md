# Adapter CGI

## Objetivo
Conectar ambiente CGI ao contrato agnostico do Guaraci.

## Entrada
`adapter_cgi.request_from_cgi(env, stdin_reader)` converte variaveis CGI em `req`:
- `REQUEST_METHOD` -> `req.method`
- `PATH_INFO`/`REQUEST_URI` -> `req.path`
- `QUERY_STRING` -> `req.query`
- `HTTP_*` -> `req.headers`
- `CONTENT_LENGTH` + `stdin` -> `req.body`

## Saida
`adapter_cgi.response_to_cgi(res, stdout_writer)` gera:
- linha `Status`
- headers
- body

## Execucao direta
```lua
local adapter = require("adapter_cgi")
adapter.run_cgi({
  env = _G,
  guaraci_options = { templates_root = "views" }
})
```

## Garantias
- Sem acoplamento do core a servidor especifico
- Resposta segura por padrao em falhas
