# Determinismo de Contexto

A selecao de contexto para `<%= ... %>` e deterministica e baseada na posicao no HTML.

## Regras (ordem)
1. Dentro de `<script>` aberto: `JS_STRING`
2. Dentro de `<style>` aberto: `CSS_STRING`
3. Em atributo quoted:
- URL (`href`, `src`, `action`, `formaction`, `poster`, `cite`, `data`, `srcset`) -> `URL_ATTR`
- Demais -> `HTML_ATTR_QUOTED`
4. Fallback -> `HTML_TEXT`

## Garantias
- Mesma template -> mesmos contextos
- Resultado reproduzivel em compilacoes sucessivas
- Cobertura de casos complexos em teste

## Suite associada
`tests/determinism_spec.lua`
