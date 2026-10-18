# Instalacao

## Pre-requisitos
- Lua **5.3 ou superior** (recomendado 5.4)
- Git

O core usa recursos de Lua 5.2+ (`table.pack`, `table.unpack`, `goto`), portanto **Lua 5.1 nao e suportado**.
Use o binario `lua5.4` nos comandos deste guia.

## Obter o projeto
```bash
git clone https://github.com/Serigy/guaraci
cd guaraci
```

## Instalar via LuaRocks
<!-- TODO(WP2): preencher apos CLI -->
```bash
# TODO(WP2): comando de instalacao do rock (guaraci) sera publicado aqui
```

Enquanto o pacote nao estiver publicado, use o repositorio clonado e ajuste o `package.path`:

```lua
package.path = "./src/?.lua;./?.lua;" .. package.path
local guaraci = require("guaraci")
```

## Executar testes
```bash
lua5.4 tests/run_all.lua
```

## Smoke test
```bash
lua5.4 scripts/smoke_cgi.lua
```

## Estrutura esperada
- `src/`: core do framework
- `hooks/`: hooks nativos de runtime (security headers)
- `views/`: templates `.gc`
- `tests/`: suites de validacao
- `scripts/`: scripts utilitarios
- `history/`: artefatos historicos de validacao

## Observacao
Dependencias externas no core nao sao necessarias para funcionamento baseline.
O driver SQLite (`lsqlite3`) e opcional e so e exigido por `init_dataware_sqlite`.
