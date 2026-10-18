# Instalacao

## Pre-requisitos
- **Lua 5.3 ou superior** (recomendado 5.4) **ou LuaJIT 2.1**
- **LuaRocks** (instala a biblioteca e o binario `guaraci`)
- Git

Lua 5.1 nao e suportado. O core usa `table.pack`/`table.unpack` (com shims para LuaJIT) e o CI cobre Lua 5.4, 5.3 e LuaJIT 2.1.
Use `lua5.4` nos comandos deste guia.

## Instalar com LuaRocks (recomendado)

Enquanto a primeira release nao estiver publicada, instale a partir do repositorio:

```bash
git clone https://github.com/Serigy/guaraci
cd guaraci
luarocks make guaraci-scm-1.rockspec
```

Isso instala a biblioteca e o binario `guaraci` (comandos `new`, `check`, `test`, `dev`).

Depois da primeira publicacao no LuaRocks:

```bash
luarocks install guaraci
```

O LuaRocks e o canal de instalacao e atualizacao; a CLI **nao se auto-atualiza**.
Para o servidor de desenvolvimento, instale a dependencia opcional:

```bash
luarocks install luasocket
```

## Uso sem instalar

Para rodar direto do checkout:

```lua
package.path = "./src/?.lua;./?.lua;" .. package.path
local guaraci = require("guaraci")
```

O script `bin/guaraci` tambem detecta o checkout e adiciona `src/` ao `package.path`.

## Verificar a instalacao

```bash
guaraci version
lua5.4 tests/run_all.lua
lua5.4 scripts/smoke_cgi.lua
```

## Criar um projeto

```bash
guaraci new meu-app
cd meu-app
guaraci test
guaraci dev
```

O scaffold inclui `app.lua`, `views/index.gc`, `hooks/security_headers.lua`, `cgi-bin/app.cgi`, `spec/index_spec.lua`, `paseo.json`, `Dockerfile.dev`, `.gitignore` e `README.md`. Detalhes em [[CLI]].

## Estrutura do repositorio
- `src/`: core do framework
- `src/guaraci_cli/`: implementacao da CLI
- `bin/`: entrypoint `guaraci`
- `hooks/`: hooks nativos de runtime (security headers)
- `views/`: templates `.gc`
- `tests/`: suites de validacao
- `scripts/`: scripts utilitarios
- `history/`: artefatos historicos de validacao

## Observacao
Dependencias externas no core nao sao necessarias para funcionamento baseline.
O driver SQLite (`lsqlite3`) e opcional e so e exigido por `init_dataware_sqlite`.
O `guaraci dev` usa luasocket apenas quando rodado fora do container.
