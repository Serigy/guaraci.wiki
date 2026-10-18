# Instalacao

## Pre-requisitos
- Lua 5.1+ (recomendado 5.4)
- Git

## Obter o projeto
```bash
git clone https://github.com/Serigy/guaraci
cd guaraci
```

## Executar testes
```bash
lua tests/run_all.lua
```

## Smoke test
```bash
lua scripts/smoke_cgi.lua
```

## Estrutura esperada
- `src/`: core do framework
- `views/`: templates `.gc`
- `tests/`: suites de validacao
- `scripts/`: scripts utilitarios
- `history/`: artefatos historicos de validacao

## Observacao
Dependencias externas no core nao sao necessarias para funcionamento baseline.
