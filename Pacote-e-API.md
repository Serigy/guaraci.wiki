# Pacote e API

## Modulo principal: `nika`
Funcao principal:
```lua
local nika = require("nika")
local res = nika.handle_request(raw_req, opts)
```

## `raw_req` esperado
```lua
{
  method = "GET",
  path = "/",
  query = { key = "value" },
  body = "",
  headers = { ["Content-Type"] = "text/html" }
}
```

## `opts` principais
- `templates_root`: raiz de templates (`views` por padrao)
- `base_response`: resposta inicial
- `escape`: funcao de escape customizada
- `template_mode`: `html` ou `text`
- `template_api`: valores legados expostos ao template
- `template_functions`: registry allow-list de funcoes
- `template_partials`: registry allow-list de parciais
- `auto_register_default_hooks`: ativa hooks padrao
- `security_headers_path`: caminho do hook de headers

## `res` retornado
```lua
{
  status = 200,
  headers = {},
  body = "..."
}
```

## Modulos de suporte
- `nika_io`: fabrica req/res
- `parser`: compilacao `.nika` para Lua
- `sandbox`: execucao isolada
- `router`: resolucao segura de template
- `hooks`: ciclo before/after
- `db`: wrapper SQL seguro
- `adapter_cgi`: ponte CGI
- `nika_audit`: logs estruturados
