# Boas Praticas

## Seguranca por padrao
- Use `template_mode = "html"` para paginas web.
- Evite `template_mode = "text"` para dados nao confiaveis.
- Nao exponha simbolos perigosos no ambiente de template.

## SQL seguro
- Sempre use placeholders `?`.
- Nunca concatene input do usuario em SQL.

## Templates
- Prefira `<%= ... %>` para output dinamico.
- Use `<% ... %>` apenas para logica de controle.
- Reutilize com `include()` e `partial()` via registry de parciais.

## Hooks
- Use hooks para interceptacao cross-cutting (auth, headers, audit).
- Em erro de hook, mantenha resposta segura e auditada.

## Operacao
- Rode `lua5.4 tests/run_all.lua` antes de publicar.
- Rode `lua5.4 scripts/smoke_cgi.lua` para check end-to-end.
- Mantenha logs protegidos por ACL no ambiente.
