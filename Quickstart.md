# Quickstart

## 1) Crie um template inicial
Arquivo `views/index.nika`:
```html
<!doctype html>
<html>
<head>
  <meta charset="utf-8">
  <title>Nika Quickstart</title>
</head>
<body>
  <h1>Ola, <%= Request.query.nome or "visitante" %>!</h1>
</body>
</html>
```

## 2) Renderize com o core
Exemplo Lua:
```lua
local nika = require("nika")

local res = nika.handle_request({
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

## 3) Rodar via CGI (referencia)
```bash
lua scripts/smoke_cgi.lua
```

## 4) Bootstrap via CDN no template
No `.nika`, adicione HTML estatico normal:
```html
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
```

## Dica
Use `template_mode = "html"` por padrao para manter escaping automatico em output dinamico.
