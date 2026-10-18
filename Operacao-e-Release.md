# Operacao e Release

## Testes locais
```bash
lua5.4 tests/run_all.lua
lua5.4 scripts/smoke_cgi.lua
guaraci test
guaraci check views/*.gc
```

## Suites principais
- Integracao MVP
- Regressao de seguranca
- Determinismo de contexto
- Registry de funcoes e parciais
- Modo text e equivalencia comportamental
- Router explicito, grupos, middlewares e contexto
- Dataware ORM, transacoes, validacao e bind
- Uploads, tratamento de erros e robustez
- CLI (`new`, `check`, `test`, `dev`, `container`)

## CI (GitHub Actions)
`.github/workflows/ci.yml` roda em push, pull request e `workflow_call`:
- **test**: matriz Lua 5.4, 5.3 e LuaJIT 2.1 (5.4 bloqueante; as demais nao bloqueiam), suite completa, smoke CGI, `check_rockspec`, `luarocks lint`, `luarocks make` e `guaraci version`
- **luacheck**: analise estatica de `src`, `hooks`, `scripts` e `tests`
- **sqlite**: instala `lsqlite3` e roda a suite com o driver real
- **stale-names**: falha se sobrar o nome antigo do projeto ou a extensao antiga de template em `docs`, `src`, `README.md` ou `openwiki`

## Release
Pipelines:
- `.github/workflows/release-on-tag.yml`: dispara em tags `v*.*.*`, `X.Y.Z`, `v*.*.*-*` e `X.Y.Z-*`; roda o CI, deriva o rockspec versionado a partir de `guaraci-scm-1.rockspec`, valida/instala/empacota o rock, gera `.zip`/`.tar.gz` e publica a GitHub Release com `.rockspec` e `.src.rock`.
- `.github/workflows/release.yml` (manual): valida a versao semver, roda CI e validacao do rockspec, cria a tag, gera os pacotes, cria a GitHub Release, publica no LuaRocks quando `publish_luarocks` e verdadeiro e commita o rockspec versionado em `rockspecs/`.
- `.github/workflows/openwiki-update.yml`: atualizacao diaria do indice OpenWiki; usa o provider Gemini (Google AI Studio) e exige o secret `GEMINI_API_KEY`.

O LuaRocks e o canal de instalacao/atualizacao; a CLI nao se auto-atualiza. `luarocks test` executa `lua tests/run_all.lua`, e a descricao do rockspec documenta o suporte a LuaJIT 2.1 via shims.

## Checklist pre-release
1. Testes verdes em Lua 5.4 e smoke verde
2. `guaraci check` sem achados nos templates do exemplo
3. Revisao de diffs em `src/`, `hooks/` e `tests/`
4. Verificacao de log/auditoria em cenarios de bloqueio
5. Atualizacao de changelog e versao
6. Rockspec versionado commitado em `rockspecs/` apos a release manual

## Operacao segura
- ACL restrita para logs
- Rotacao/retencao de logs por politica do ambiente
- Monitorar eventos `security` no `guaraci_audit`
