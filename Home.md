# Guaraci Wiki

Framework web Lua minimalista, auditavel e orientado a seguranca.

## Estado atual
- Fases 1 a 14 concluidas.
- Router explicito (`router_v2`) integrado ao pipeline de requisicoes nesta versao.
- Suite completa de testes validada no runner local.

## Trilha 1: Fundamentos
- [[Instalacao]]: setup local, requisitos e estrutura minima.
- [[Quickstart]]: primeiro fluxo ponta a ponta.
- [[Boas-Praticas]]: padroes para codigo e templates seguros.

## Trilha 2: Core do Framework
- [[Pacote-e-API]]: superficie de API publica, contratos req/res e ordem de despacho.
- [[Templates-e-Modos]]: modo html/text, sandbox e funcoes allow-list.
- [[Roteamento-e-Hooks]]: router explicito, grupos, middlewares e hooks.
- [[Tratamento-de-Erros]]: erro seguro, codigos e negociacao de formato.
- [[Validacao-e-Bind]]: schemas, coercao e bind a partir do request.
- [[Auditoria-e-Hooks]]: log JSONL, redacao de segredos e hooks padrao.
- [[Migracao-FS-para-Router-Explicito]]: guia pratico de migracao sem regressao.

## Trilha 3: Dados e Persistencia
- [[Banco-de-Dados]]: wrapper seguro, transacoes, contrato de drivers e multi-tenancy.

## Trilha 4: Integracao e Operacao
- [[Adapter-CGI]]: referencia de execucao CGI.
- [[Uploads-e-Multipart]]: parsing, validacao e armazenamento de arquivos.
- [[CLI]]: interface de linha de comando (em construcao).
- [[Operacao-e-Release]]: build, validacao e publicacao.

## Trilha 5: Seguranca e Conformidade
- [[Seguranca-e-Conformidade]]: controles por camada e riscos residuais.
- [[Matriz-de-Contextos]]: politica de escaping por contexto.
- [[Determinismo-de-Contexto]]: decisao deterministica do parser.
- [[Selo-de-Conformidade]]: fechamento formal da fase de paridade.

## Evidencias historicas
- [[PHASE11_ISO27001_VALIDATION]]: auditoria da camada REST Dataware (Fase 11).
