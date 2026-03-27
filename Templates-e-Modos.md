# Templates e Modos

## Sintaxe ASP no `.nika`
- Literal: qualquer texto fora de tags ASP
- Output dinamico: `<%= expr %>`
- Logica: `<% codigo_lua %>`

## Contextos de output
- `HTML_TEXT`
- `HTML_ATTR_QUOTED`
- `URL_ATTR`
- `JS_STRING`
- `CSS_STRING`

## Modo `html` (padrao)
- Escaping contextual ativo
- URL insegura bloqueada (`javascript:`, `data:`)
- `JS_STRING` e `CSS_STRING` bloqueados por hardening

## Modo `text`
- Sem auto-escape para output dinamico
- Uso explicito e isolado por opcao `template_mode = "text"`

## Reuso de template
- `include(name, data)`: escreve parcial no buffer
- `partial(name, data)`: retorna string renderizada
- Requer `template_partials` configurado

## Registry de funcoes
- Expor funcoes ao template via `template_functions`
- Apenas allow-list; simbolos reservados/proibidos sao bloqueados

## Exemplo
```html
<h1><%= Request.query.titulo %></h1>
<% if Request.query.admin == "1" then %>
  <p>Admin</p>
<% end %>
<% include("footer", { year = "2026" }) %>
```
