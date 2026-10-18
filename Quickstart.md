# Quickstart

## Objetivo
Subir um fluxo minimo e seguro com template `.gc`, rota explicita e resposta JSON.

## 1) Crie um template inicial
Arquivo `views/index.gc`:
```html
<!doctype html>
<html>
<head>
  <meta charset="utf-8">
  <title>Guaraci Quickstart</title>
</head>
<body>
  <h1>Ola, <%= Request.query.nome or "visitante" %>!</h1>
</body>
</html>
```

## 2) Renderize com o core (modo HTML)
Exemplo Lua:
```lua
local guaraci = require("guaraci")

local res = guaraci.handle_request({
    method = "GET",
    path = "/",
    query = { nome = "Alice" }
}, {
    templates_root = "views",
    template_mode = "html"
})

print(res.status)
print(res.body)
```

## 3) Router explicito + parametros
Exemplo minimo de rota:

```lua
local guaraci = require("guaraci")
local router = guaraci.router()

router.get("/users/:id", function(req, res, ctx)
  return res.json({
    user_id = ctx.params.id
  }, 200)
end)
```

## 4) Validacao e bind (Fase 14)
Exemplo para payload em `req.body_table`:

```lua
local guaraci = require("guaraci")

local schema = guaraci.validator_schema({
  name = "string|required|min:2|max:80",
  email = "string|required|email",
  age = "integer|min:18|max:120"
})

local bound, errors = guaraci.bind({
  body_table = { name = "Ana", email = "ana@corp.com", age = "29" }
}, schema)

if not bound then
  -- errors = { { field, code, message }, ... }
end
```

## 5) Middlewares de seguranca (Fase 14)
Exemplo de registro global:

```lua
local guaraci = require("guaraci")

guaraci.use(guaraci.middleware_cors({
  allowed_origins = { "https://app.exemplo.com" },
  allow_credentials = true
}), "cors", 10)

guaraci.use(guaraci.middleware_csrf({
  header_name = "X-CSRF-Token",
  cookie_name = "guaraci_csrf_token"
}), "csrf", 20)

guaraci.use(guaraci.middleware_ratelimit({
  window_seconds = 60,
  max_requests = 120
}), "ratelimit", 30)
```

## 6) Rodar via CGI (referencia)
```bash
lua5.4 scripts/smoke_cgi.lua
```

## 7) Bootstrap via CDN no template
No `.gc`, adicione HTML estatico normal:
```html
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
```

## Praticas corretas
- Mantenha `template_mode = "html"` por padrao para escaping contextual.
- Use `req.body_table` como fonte oficial para bind/validacao.
- Trate falhas de validacao com payload consistente (`field`, `code`, `message`).
- Execute a suite local apos alterar rotas/middlewares:

```bash
lua5.4 tests/run_all.lua
```
