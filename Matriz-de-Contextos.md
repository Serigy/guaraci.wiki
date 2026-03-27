# Matriz de Contextos

Referencia consolidada de contextos de output em templates `.nika`.

## Contextos
- `HTML_TEXT`
- `HTML_ATTR_QUOTED`
- `URL_ATTR`
- `JS_STRING`
- `CSS_STRING`
- `RAW_TEXT_TEMPLATE`

## Politica atual
- `HTML_TEXT`: escape HTML
- `HTML_ATTR_QUOTED`: escape de atributo
- `URL_ATTR`: bloqueio de esquemas inseguros
- `JS_STRING`/`CSS_STRING` em modo `html`: bloqueio hardening
- `template_mode = "text"`: sem auto-escape

## Payloads de regressao
- HTML_TEXT: `<script>alert(1)</script>`
- HTML_ATTR_QUOTED: `\"><img src=x onerror=alert(1)>`
- URL_ATTR: `javascript:alert(1)`
- JS_STRING: `";alert(1);//`
- CSS_STRING: `');background-image:url(javascript:alert(1));/*`

## Suite associada
`tests/security_regression_spec.lua`
