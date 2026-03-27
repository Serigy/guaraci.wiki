# Selo de Conformidade

## Status
APROVADO PARA OPERACAO.

## Escopo do selo
- engine de templates ASP (`<% %>`, `<%= %>`)
- selecao deterministica de contexto
- escaping por contexto em `html`
- modo explicito `text`
- registry de funcoes e parciais
- hardening de sandbox e erro seguro

## Evidencias
- `tests/template_equivalence_spec.lua`
- `tests/template_pentest_final_spec.lua`
- `tests/security_regression_spec.lua`
- `tests/determinism_spec.lua`
- `tests/template_text_mode_spec.lua`
- `tests/template_functions_registry_spec.lua`
- `tests/template_partials_spec.lua`

## Diferencas conhecidas formalizadas
- `JS_STRING` em modo `html`: bloqueio hardening
- `CSS_STRING` em modo `html`: bloqueio hardening
- URL perigosa em `URL_ATTR`: bloqueio hardening

## Decisao
Aprovacao emitida com base em contrato de seguranca e suites automatizadas verdes.
