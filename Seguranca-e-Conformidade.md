# Seguranca e Conformidade

## Princípios
- Security by Design
- Zero-magic
- Contrato req/res agnostico
- Erro seguro sem vazamento de detalhes

## Controles implementados
1. XSS: escaping contextual em modo `html`
2. SSTI: sandbox sem `_G`, `require`, `os`, `io`
3. SQLi: placeholders obrigatorios no `db`
4. Traversal: bloqueio em `router`
5. Auditoria: `nika_audit` com eventos JSONL e redacao de segredos

## Evidencias de fase
- Fase 1: rastreabilidade e redacao de segredos
- Fase 2: parser + sandbox
- Fase 3: router + hooks
- Fase 4: SQL seguro
- Fase 5: integracao final MVP
- Fases 6-9: matriz de contexto, determinismo, equivalencia e pentest final

## Diferencas conhecidas (hardening)
- Em modo `html`, `JS_STRING` e `CSS_STRING` bloqueiam com erro seguro.
- URL perigosa em `URL_ATTR` bloqueia com erro seguro.

## Selo final
Ver `[[Selo-de-Conformidade]]`.
