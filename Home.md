# Guaraci Wiki

Framework web Lua minimalista, auditavel e orientado a seguranca.

## Estado atual
- Fases 1 a 14 concluidas.
- Sprint 0 finalizada com migration guide e evidencias ISO para Fase 11.
- Suite completa de testes validada no runner local.

## Trilha 1: Fundamentos
- [[Instalacao]]: setup local e estrutura minima.
- [[Quickstart]]: primeiro fluxo ponta a ponta.
- [[Boas-Praticas]]: padroes para codigo e templates seguros.

## Trilha 2: Core do Framework
- [[Pacote-e-API]]: superficie de API publica e contratos req/res.
- [[Templates-e-Modos]]: modo html/text, sandbox e funcoes allow-list.
- [[Roteamento-e-Hooks]]: router explicito, grupos e cadeia de middlewares.
- [[Migracao-FS-para-Router-Explicito]]: guia pratico de migracao sem regressao.

## Trilha 3: Dados e Persistencia
- [[Banco-de-Dados]]: wrapper seguro, transacoes e contrato de drivers.

## Trilha 4: Integracao e Operacao
- [[Adapter-CGI]]: referencia de execucao CGI.
- [[Operacao-e-Release]]: build, validacao e publicacao.

## Trilha 5: Seguranca e Conformidade
- [[Seguranca-e-Conformidade]]: controles por camada e riscos residuais.
- [[Matriz-de-Contextos]]: politica de escaping por contexto.
- [[Determinismo-de-Contexto]]: decisao deterministica do parser.
- [[Selo-de-Conformidade]]: fechamento formal da fase de paridade.

## Evidencias historicas
- [[PHASE11_ISO27001_VALIDATION]]: auditoria da camada REST Dataware (Fase 11).
