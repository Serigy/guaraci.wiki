# Operacao e Release

## Testes locais
```bash
lua tests/run_all.lua
lua scripts/smoke_cgi.lua
```

## Suites principais
- Integracao MVP
- Regressao de seguranca
- Determinismo de contexto
- Registry de funcoes
- Parciais
- Modo text
- Equivalencia comportamental
- Pentest final

## Release
Pipelines existentes:
- `.github/workflows/release.yml`
- `.github/workflows/release-on-tag.yml`

## Checklist pre-release
1. Testes verdes
2. Smoke verde
3. Revisao de diffs em `src/` e `tests/`
4. Verificacao de log/auditoria em cenarios de bloqueio
5. Atualizacao de changelog e versao

## Operacao segura
- ACL restrita para logs
- Rotacao/retencao de logs por politica do ambiente
- Monitorar eventos `security` no `guaraci_audit`
