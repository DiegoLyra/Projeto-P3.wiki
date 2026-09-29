# Relatório de Issues do SonarQube Cloud

**Projeto:** [Projeto-P3](https://github.com/DiegoLyra/Projeto-P3)  
**Fonte dos dados:** exportação do quadro Kanban do GitHub Projects (*Projeto P3 - Kanban - Backlog*)  
**Período das correções:** 09/09/2026 a 21/09/2026  
**Integrantes:** [@DiegoLyra](https://github.com/DiegoLyra), [@joaoflaviolima53](https://github.com/joaoflaviolima53), [@joaogt01](https://github.com/joaogt01), [@usermenob](https://github.com/usermenob), [@Vinicius-MQ](https://github.com/Vinicius-MQ)

## 1. Resumo

O SonarQube Cloud apontou problemas de qualidade no código do projeto. Cada apontamento virou uma issue no GitHub, organizada no quadro Kanban do GitHub Projects. Este relatório considera **200 issues concluídas** (status _Done_), todas com responsável atribuído, fechadas entre **09/09/2026 e 21/09/2026**.

| Indicador | Valor |
|---|---:|
| Issues concluídas | 200 |
| Integrantes envolvidos | 5 |
| Média por integrante | 40,0 |
| Dias com correções | 11 |
| Issues com PR vinculado | 9 |

## 2. Distribuição por severidade

| Severidade | Quantidade | % |
|---|---:|---:|
| 🔴 Critical | 36 | 18,0% |
| 🟠 Major | 121 | 60,5% |
| 🟡 Minor | 41 | 20,5% |
| 🔵 Info | 2 | 1,0% |
| **Total** | **200** | **100%** |

```mermaid
%%{init: {"theme": "base", "themeVariables": {"pieStrokeColor": "#ffffff", "pieStrokeWidth": "2px", "pieOuterStrokeWidth": "0px", "pieSectionTextColor": "#ffffff", "pieSectionTextSize": "14px", "pieTitleTextColor": "#888888", "pieLegendTextColor": "#888888", "pieOpacity": "1", "pie1": "#F57C00", "pie2": "#F9A825", "pie3": "#D32F2F", "pie4": "#1976D2"}}}%%
pie showData title Issues por severidade
    "Major" : 121
    "Minor" : 41
    "Critical" : 36
    "Info" : 2
```

## 3. Distribuição por integrante

| Integrante | Issues | % do total | 🔴 Critical | 🟠 Major | 🟡 Minor | 🔵 Info |
|---|---:|---:|---:|---:|---:|---:|
| 🟦 [@joaogt01](https://github.com/joaogt01) | 50 | 25,0% | 11 | 31 | 8 | 0 |
| 🟩 [@usermenob](https://github.com/usermenob) | 43 | 21,5% | 9 | 24 | 9 | 1 |
| 🟪 [@Vinicius-MQ](https://github.com/Vinicius-MQ) | 37 | 18,5% | 4 | 25 | 7 | 1 |
| 🟧 [@joaoflaviolima53](https://github.com/joaoflaviolima53) | 36 | 18,0% | 7 | 20 | 9 | 0 |
| 🟫 [@DiegoLyra](https://github.com/DiegoLyra) | 34 | 17,0% | 5 | 21 | 8 | 0 |
| **Total** | **200** | **100%** | **36** | **121** | **41** | **2** |

```mermaid
%%{init: {"theme": "base", "themeVariables": {"pieStrokeColor": "#ffffff", "pieStrokeWidth": "2px", "pieOuterStrokeWidth": "0px", "pieSectionTextColor": "#ffffff", "pieSectionTextSize": "14px", "pieTitleTextColor": "#888888", "pieLegendTextColor": "#888888", "pieOpacity": "1", "pie1": "#1E88E5", "pie2": "#43A047", "pie3": "#8E24AA", "pie4": "#FB8C00", "pie5": "#6D4C41"}}}%%
pie showData title Issues por integrante
    "joaogt01" : 50
    "usermenob" : 43
    "Vinicius-MQ" : 37
    "joaoflaviolima53" : 36
    "DiegoLyra" : 34
```

## 4. Distribuição por categoria

As issues foram agrupadas pelo tipo de problema apontado na mensagem do Sonar.

| Categoria | Issues | % | Exemplos de apontamento |
|---|---:|---:|---|
| Tratamento de exceções | 76 | 38,0% | • Replace generic exceptions with specific library exceptions or a custom exceptio<br>• Add a nested comment explaining why this method is empty, throw an UnsupportedOp |
| Logging (System.out/err → logger) | 49 | 24,5% | • Replace this use of System.out by a logger.<br>• Replace this use of System.err by a logger. |
| Legibilidade e Java moderno | 28 | 14,0% | • Remove this empty statement.<br>• Replace this String concatenation with Text block. |
| Nomenclatura | 16 | 8,0% | • Rename this local variable to match the regular expression '^[a-z][a-zA-Z0-9]*$'<br>• Rename package "…" to match the regular expressio |
| Constantes e literais duplicados | 12 | 6,0% | • Define a constant instead of duplicating this literal "…" 4 times.<br>• Define a constant instead of duplicating this literal "…" 6 times. |
| Segurança, CI e dependências | 9 | 4,5% | • Make sure this debug feature is deactivated before delivering the code in produc<br>• Use full commit SHA hash for this dependency. |
| Complexidade e design | 8 | 4,0% | • Refactor this method to reduce its Cognitive Complexity from 38 to the 15 allowe<br>• Constructor has 8 parameters, which is greater than 7 authorized. |
| Outros | 2 | 1,0% | • Explicitly specify the time zone by passing a ZoneId or a Clock to the .now() me |

```mermaid
%%{init: {"theme": "base", "themeVariables": {"pieStrokeColor": "#ffffff", "pieStrokeWidth": "2px", "pieOuterStrokeWidth": "0px", "pieSectionTextColor": "#ffffff", "pieSectionTextSize": "14px", "pieTitleTextColor": "#888888", "pieLegendTextColor": "#888888", "pieOpacity": "1", "pie1": "#E53935", "pie2": "#1E88E5", "pie3": "#43A047", "pie4": "#8E24AA", "pie5": "#FB8C00", "pie6": "#00ACC1", "pie7": "#6D4C41", "pie8": "#757575"}}}%%
pie showData title Issues por categoria
    "Tratamento de exceções" : 76
    "Logging (System.out/err → logger)" : 49
    "Legibilidade e Java moderno" : 28
    "Nomenclatura" : 16
    "Constantes e literais duplicados" : 12
    "Segurança, CI e dependências" : 9
    "Complexidade e design" : 8
    "Outros" : 2
```

### Categoria × integrante

| Categoria | 🟦 joaogt01 | 🟩 usermenob | 🟪 Vinicius-MQ | 🟧 joaoflaviolima53 | 🟫 DiegoLyra |
|---|---:|---:|---:|---:|---:|
| Tratamento de exceções | 20 | 16 | 13 | 12 | 15 |
| Logging (System.out/err → logger) | 11 | 8 | 9 | 12 | 9 |
| Legibilidade e Java moderno | 6 | 5 | 7 | 5 | 5 |
| Nomenclatura | 4 | 2 | 0 | 5 | 5 |
| Constantes e literais duplicados | 6 | 3 | 2 | 1 | 0 |
| Segurança, CI e dependências | 0 | 4 | 5 | 0 | 0 |
| Complexidade e design | 3 | 4 | 0 | 1 | 0 |
| Outros | 0 | 1 | 1 | 0 | 0 |

## 5. Apontamentos mais frequentes

| # | Apontamento do Sonar | Ocorrências |
|---:|---|---:|
| 1 | Replace this use of System.out by a logger. | 47 |
| 2 | Replace generic exceptions with specific library exceptions or a custom exceptio | 37 |
| 3 | Remove this empty statement. | 13 |
| 4 | Add a nested comment explaining why this method is empty, throw an UnsupportedOp | 12 |
| 5 | Replace this String concatenation with Text block. | 11 |
| 6 | Refactor the code of the lambda to have only one invocation possibly throwing a | 10 |
| 7 | Make sure this debug feature is deactivated before delivering the code in produc | 4 |
| 8 | Extract this nested try block into a separate method. | 4 |
| 9 | Change this "try" to a try-with-resources. | 4 |
| 10 | Rename this local variable to match the regular expression '^[a-z][a-zA-Z0-9]*$' | 3 |

## 6. Evolução ao longo do tempo

Quantidade de issues fechadas por dia.

| Data | 🟦 joaogt01 | 🟩 usermenob | 🟪 Vinicius-MQ | 🟧 joaoflaviolima53 | 🟫 DiegoLyra | Total |
|---|---:|---:|---:|---:|---:|---:|
| 09/09 | 0 | 1 | 0 | 0 | 0 | **1** |
| 12/09 | 10 | 0 | 0 | 0 | 0 | **10** |
| 13/09 | 6 | 0 | 0 | 0 | 0 | **6** |
| 14/09 | 1 | 8 | 8 | 12 | 13 | **42** |
| 15/09 | 10 | 8 | 6 | 3 | 2 | **29** |
| 16/09 | 0 | 3 | 0 | 1 | 0 | **4** |
| 17/09 | 0 | 3 | 6 | 6 | 0 | **15** |
| 18/09 | 0 | 0 | 1 | 0 | 0 | **1** |
| 19/09 | 23 | 0 | 0 | 1 | 0 | **24** |
| 20/09 | 0 | 0 | 14 | 0 | 0 | **14** |
| 21/09 | 0 | 20 | 2 | 13 | 19 | **54** |

As barras cinza mostram o total do dia. Cada linha é um integrante: 🟦 joaogt01, 🟩 usermenob, 🟪 Vinicius-MQ, 🟧 joaoflaviolima53, 🟫 DiegoLyra.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"xyChart": {"plotColorPalette": "#B0BEC5,#1E88E5,#43A047,#8E24AA,#FB8C00,#6D4C41", "titleColor": "#888888", "xAxisLabelColor": "#888888", "yAxisLabelColor": "#888888", "xAxisTitleColor": "#888888", "yAxisTitleColor": "#888888", "xAxisLineColor": "#888888", "yAxisLineColor": "#888888", "xAxisTickColor": "#888888", "yAxisTickColor": "#888888", "backgroundColor": "transparent"}}}}%%
xychart-beta
    title "Issues fechadas por dia"
    x-axis ["09/09", "12/09", "13/09", "14/09", "15/09", "16/09", "17/09", "18/09", "19/09", "20/09", "21/09"]
    y-axis "Issues" 0 --> 59
    bar [1, 10, 6, 42, 29, 4, 15, 1, 24, 14, 54]
    line [0, 10, 6, 1, 10, 0, 0, 0, 23, 0, 0]
    line [1, 0, 0, 8, 8, 3, 3, 0, 0, 0, 20]
    line [0, 0, 0, 8, 6, 0, 6, 1, 0, 14, 2]
    line [0, 0, 0, 12, 3, 1, 6, 0, 1, 0, 13]
    line [0, 0, 0, 13, 2, 0, 0, 0, 0, 0, 19]
```

## 7. Lista completa de issues

Issues agrupadas por responsável. Clique para expandir.

<details>
<summary>🟦 <b>joaogt01</b> — 50 issues</summary>

| Issue | Fechada em | Severidade | Categoria | Apontamento | PR |
|---|---|---|---|---|---|
| [#425](https://github.com/DiegoLyra/Projeto-P3/issues/425) | 15/09/2026 | 🟡 Minor | Nomenclatura | Rename class "CategoriaPersistenciaCSVTeste" to match the regular expression: '^ | — |
| [#429](https://github.com/DiegoLyra/Projeto-P3/issues/429) | 15/09/2026 | 🟠 Major | Tratamento de exceções | Refactor the code of the lambda to have only one invocation possibly throwing a | — |
| [#430](https://github.com/DiegoLyra/Projeto-P3/issues/430) | 15/09/2026 | 🟡 Minor | Nomenclatura | Rename class "ItemPersistenciaCSVTeste" to match the regular expression: '^((Tes | — |
| [#434](https://github.com/DiegoLyra/Projeto-P3/issues/434) | 15/09/2026 | 🔴 Critical | Complexidade e design | Refactor this method to reduce its Cognitive Complexity from 38 to the 15 allowe | — |
| [#436](https://github.com/DiegoLyra/Projeto-P3/issues/436) | 12/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#437](https://github.com/DiegoLyra/Projeto-P3/issues/437) | 15/09/2026 | 🟡 Minor | Nomenclatura | Rename class "ContratoPersistenciaCSVTeste" to match the regular expression: '^( | — |
| [#440](https://github.com/DiegoLyra/Projeto-P3/issues/440) | 15/09/2026 | 🟡 Minor | Legibilidade e Java moderno | Replace this lambda with method reference 'resultado::clear'. | — |
| [#442](https://github.com/DiegoLyra/Projeto-P3/issues/442) | 15/09/2026 | 🟠 Major | Legibilidade e Java moderno | Replace this String concatenation with Text block. | — |
| [#445](https://github.com/DiegoLyra/Projeto-P3/issues/445) | 15/09/2026 | 🟠 Major | Complexidade e design | Constructor has 8 parameters, which is greater than 7 authorized. | — |
| [#447](https://github.com/DiegoLyra/Projeto-P3/issues/447) | 15/09/2026 | 🔴 Critical | Constantes e literais duplicados | Define a constant instead of duplicating this literal "Opção: " 6 times. | — |
| [#450](https://github.com/DiegoLyra/Projeto-P3/issues/450) | 12/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#457](https://github.com/DiegoLyra/Projeto-P3/issues/457) | 13/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#468](https://github.com/DiegoLyra/Projeto-P3/issues/468) | 15/09/2026 | 🔴 Critical | Complexidade e design | Refactor this method to reduce its Cognitive Complexity from 40 to the 15 allowe | — |
| [#470](https://github.com/DiegoLyra/Projeto-P3/issues/470) | 12/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#471](https://github.com/DiegoLyra/Projeto-P3/issues/471) | 13/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#472](https://github.com/DiegoLyra/Projeto-P3/issues/472) | 13/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#476](https://github.com/DiegoLyra/Projeto-P3/issues/476) | 13/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#480](https://github.com/DiegoLyra/Projeto-P3/issues/480) | 12/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#483](https://github.com/DiegoLyra/Projeto-P3/issues/483) | 12/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#486](https://github.com/DiegoLyra/Projeto-P3/issues/486) | 12/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#490](https://github.com/DiegoLyra/Projeto-P3/issues/490) | 12/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#498](https://github.com/DiegoLyra/Projeto-P3/issues/498) | 12/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#505](https://github.com/DiegoLyra/Projeto-P3/issues/505) | 12/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#507](https://github.com/DiegoLyra/Projeto-P3/issues/507) | 13/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#510](https://github.com/DiegoLyra/Projeto-P3/issues/510) | 12/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#512](https://github.com/DiegoLyra/Projeto-P3/issues/512) | 13/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#523](https://github.com/DiegoLyra/Projeto-P3/issues/523) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#558](https://github.com/DiegoLyra/Projeto-P3/issues/558) | 19/09/2026 | 🟠 Major | Constantes e literais duplicados | Remove this unused "MSG_ATUALIZAR" private field. | — |
| [#561](https://github.com/DiegoLyra/Projeto-P3/issues/561) | 19/09/2026 | 🔴 Critical | Constantes e literais duplicados | Define a constant instead of duplicating this literal "Opção inválida." 4 times. | — |
| [#562](https://github.com/DiegoLyra/Projeto-P3/issues/562) | 19/09/2026 | 🔴 Critical | Constantes e literais duplicados | Define a constant instead of duplicating this literal " \| Nome: " 9 times. | — |
| [#564](https://github.com/DiegoLyra/Projeto-P3/issues/564) | 19/09/2026 | 🔴 Critical | Constantes e literais duplicados | Define a constant instead of duplicating this literal "Nome: " 4 times. | — |
| [#565](https://github.com/DiegoLyra/Projeto-P3/issues/565) | 19/09/2026 | 🔴 Critical | Constantes e literais duplicados | Use already-defined constant 'MSG_ATUALIZAR' instead of duplicating its value he | — |
| [#567](https://github.com/DiegoLyra/Projeto-P3/issues/567) | 19/09/2026 | 🟠 Major | Tratamento de exceções | Refactor the code of the lambda to have only one invocation possibly throwing a | — |
| [#568](https://github.com/DiegoLyra/Projeto-P3/issues/568) | 19/09/2026 | 🟠 Major | Legibilidade e Java moderno | Replace this String concatenation with Text block. | — |
| [#574](https://github.com/DiegoLyra/Projeto-P3/issues/574) | 19/09/2026 | 🔴 Critical | Tratamento de exceções | Add a nested comment explaining why this method is empty, throw an UnsupportedOp | — |
| [#576](https://github.com/DiegoLyra/Projeto-P3/issues/576) | 19/09/2026 | 🟡 Minor | Nomenclatura | Rename class "ContratoBusinessTeste" to match the regular expression: '^((Test\|I | — |
| [#579](https://github.com/DiegoLyra/Projeto-P3/issues/579) | 19/09/2026 | 🟠 Major | Tratamento de exceções | Refactor the code of the lambda to have only one invocation possibly throwing a | — |
| [#580](https://github.com/DiegoLyra/Projeto-P3/issues/580) | 19/09/2026 | 🟠 Major | Tratamento de exceções | Refactor the code of the lambda to have only one invocation possibly throwing a | — |
| [#582](https://github.com/DiegoLyra/Projeto-P3/issues/582) | 19/09/2026 | 🔴 Critical | Tratamento de exceções | Add a nested comment explaining why this method is empty, throw an UnsupportedOp | — |
| [#593](https://github.com/DiegoLyra/Projeto-P3/issues/593) | 19/09/2026 | 🔴 Critical | Tratamento de exceções | Add a nested comment explaining why this method is empty, throw an UnsupportedOp | — |
| [#601](https://github.com/DiegoLyra/Projeto-P3/issues/601) | 19/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#602](https://github.com/DiegoLyra/Projeto-P3/issues/602) | 19/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#610](https://github.com/DiegoLyra/Projeto-P3/issues/610) | 19/09/2026 | 🟠 Major | Tratamento de exceções | Use or store the value returned from "readLine" instead of throwing it away. | — |
| [#613](https://github.com/DiegoLyra/Projeto-P3/issues/613) | 19/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#616](https://github.com/DiegoLyra/Projeto-P3/issues/616) | 19/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#617](https://github.com/DiegoLyra/Projeto-P3/issues/617) | 19/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#625](https://github.com/DiegoLyra/Projeto-P3/issues/625) | 19/09/2026 | 🟡 Minor | Legibilidade e Java moderno | Remove this empty statement. | — |
| [#626](https://github.com/DiegoLyra/Projeto-P3/issues/626) | 19/09/2026 | 🟡 Minor | Legibilidade e Java moderno | Remove this empty statement. | — |
| [#631](https://github.com/DiegoLyra/Projeto-P3/issues/631) | 19/09/2026 | 🔴 Critical | Tratamento de exceções | Change this "try" to a try-with-resources. | — |
| [#632](https://github.com/DiegoLyra/Projeto-P3/issues/632) | 19/09/2026 | 🟡 Minor | Legibilidade e Java moderno | Remove this empty statement. | — |

</details>

<details>
<summary>🟩 <b>usermenob</b> — 43 issues</summary>

| Issue | Fechada em | Severidade | Categoria | Apontamento | PR |
|---|---|---|---|---|---|
| [#5](https://github.com/DiegoLyra/Projeto-P3/issues/5) | 09/09/2026 | 🟠 Major | Segurança, CI e dependências | Use full commit SHA hash for this dependency. | [#102](https://github.com/DiegoLyra/Projeto-P3/pull/102) |
| [#419](https://github.com/DiegoLyra/Projeto-P3/issues/419) | 17/09/2026 | 🟡 Minor | Segurança, CI e dependências | Make sure this debug feature is deactivated before delivering the code in produc | — |
| [#422](https://github.com/DiegoLyra/Projeto-P3/issues/422) | 17/09/2026 | 🟠 Major | Segurança, CI e dependências | Omitting "--only-binary :all:" can lead to the execution of setup scripts. Make | — |
| [#432](https://github.com/DiegoLyra/Projeto-P3/issues/432) | 16/09/2026 | 🟠 Major | Legibilidade e Java moderno | Replace this String concatenation with Text block. | — |
| [#435](https://github.com/DiegoLyra/Projeto-P3/issues/435) | 15/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#441](https://github.com/DiegoLyra/Projeto-P3/issues/441) | 16/09/2026 | 🟠 Major | Legibilidade e Java moderno | Replace this String concatenation with Text block. | — |
| [#449](https://github.com/DiegoLyra/Projeto-P3/issues/449) | 17/09/2026 | 🔴 Critical | Constantes e literais duplicados | Define a constant instead of duplicating this literal "O que você deseja atualiz | [#545](https://github.com/DiegoLyra/Projeto-P3/pull/545) |
| [#451](https://github.com/DiegoLyra/Projeto-P3/issues/451) | 16/09/2026 | 🔴 Critical | Constantes e literais duplicados | Define a constant instead of duplicating this literal "1 - Nome" 3 times. | — |
| [#464](https://github.com/DiegoLyra/Projeto-P3/issues/464) | 15/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#466](https://github.com/DiegoLyra/Projeto-P3/issues/466) | 15/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#478](https://github.com/DiegoLyra/Projeto-P3/issues/478) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#481](https://github.com/DiegoLyra/Projeto-P3/issues/481) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#485](https://github.com/DiegoLyra/Projeto-P3/issues/485) | 15/09/2026 | 🟠 Major | Tratamento de exceções | Extract this nested try block into a separate method. | — |
| [#489](https://github.com/DiegoLyra/Projeto-P3/issues/489) | 15/09/2026 | 🟠 Major | Tratamento de exceções | Extract this nested try block into a separate method. | — |
| [#494](https://github.com/DiegoLyra/Projeto-P3/issues/494) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#495](https://github.com/DiegoLyra/Projeto-P3/issues/495) | 15/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#496](https://github.com/DiegoLyra/Projeto-P3/issues/496) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#504](https://github.com/DiegoLyra/Projeto-P3/issues/504) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#506](https://github.com/DiegoLyra/Projeto-P3/issues/506) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#509](https://github.com/DiegoLyra/Projeto-P3/issues/509) | 15/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#513](https://github.com/DiegoLyra/Projeto-P3/issues/513) | 15/09/2026 | 🔴 Critical | Complexidade e design | Refactor this method to reduce its Cognitive Complexity from 38 to the 15 allowe | — |
| [#520](https://github.com/DiegoLyra/Projeto-P3/issues/520) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#521](https://github.com/DiegoLyra/Projeto-P3/issues/521) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#556](https://github.com/DiegoLyra/Projeto-P3/issues/556) | 21/09/2026 | 🔴 Critical | Tratamento de exceções | Remove this throw statement from this finally block. | — |
| [#557](https://github.com/DiegoLyra/Projeto-P3/issues/557) | 21/09/2026 | 🔴 Critical | Tratamento de exceções | Refactor this code to not throw exceptions in finally blocks. | — |
| [#559](https://github.com/DiegoLyra/Projeto-P3/issues/559) | 21/09/2026 | 🟠 Major | Segurança, CI e dependências | Using dependencies without locking resolved versions is security-sensitive. | — |
| [#560](https://github.com/DiegoLyra/Projeto-P3/issues/560) | 21/09/2026 | 🔴 Critical | Constantes e literais duplicados | Define a constant instead of duplicating this literal "Opção inválida!" 6 times. | — |
| [#573](https://github.com/DiegoLyra/Projeto-P3/issues/573) | 21/09/2026 | 🟡 Minor | Tratamento de exceções | Remove the declaration of thrown exception 'java.io.IOException', as it cannot b | — |
| [#578](https://github.com/DiegoLyra/Projeto-P3/issues/578) | 21/09/2026 | 🟠 Major | Tratamento de exceções | Refactor the code of the lambda to have only one invocation possibly throwing a | — |
| [#583](https://github.com/DiegoLyra/Projeto-P3/issues/583) | 21/09/2026 | 🔴 Critical | Tratamento de exceções | Add a nested comment explaining why this method is empty, throw an UnsupportedOp | — |
| [#584](https://github.com/DiegoLyra/Projeto-P3/issues/584) | 21/09/2026 | 🟡 Minor | Nomenclatura | Rename class "CategoriaBusinessTeste" to match the regular expression: '^((Test\| | — |
| [#588](https://github.com/DiegoLyra/Projeto-P3/issues/588) | 21/09/2026 | 🟡 Minor | Nomenclatura | Rename class "MultaBusinessTeste" to match the regular expression: '^((Test\|IT)[ | — |
| [#589](https://github.com/DiegoLyra/Projeto-P3/issues/589) | 21/09/2026 | 🔴 Critical | Tratamento de exceções | Add a nested comment explaining why this method is empty, throw an UnsupportedOp | — |
| [#594](https://github.com/DiegoLyra/Projeto-P3/issues/594) | 21/09/2026 | 🔵 Info | Outros | Explicitly specify the time zone by passing a ZoneId or a Clock to the .now() me | — |
| [#603](https://github.com/DiegoLyra/Projeto-P3/issues/603) | 21/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#609](https://github.com/DiegoLyra/Projeto-P3/issues/609) | 21/09/2026 | 🔴 Critical | Complexidade e design | Refactor this method to reduce its Cognitive Complexity from 28 to the 15 allowe | — |
| [#611](https://github.com/DiegoLyra/Projeto-P3/issues/611) | 21/09/2026 | 🟡 Minor | Complexidade e design | Reduce the total number of break and continue statements in this loop to use at | — |
| [#618](https://github.com/DiegoLyra/Projeto-P3/issues/618) | 21/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#621](https://github.com/DiegoLyra/Projeto-P3/issues/621) | 21/09/2026 | 🟡 Minor | Legibilidade e Java moderno | Remove this empty statement. | — |
| [#623](https://github.com/DiegoLyra/Projeto-P3/issues/623) | 21/09/2026 | 🟡 Minor | Legibilidade e Java moderno | Remove this empty statement. | — |
| [#627](https://github.com/DiegoLyra/Projeto-P3/issues/627) | 21/09/2026 | 🟡 Minor | Legibilidade e Java moderno | Remove this empty statement. | — |
| [#638](https://github.com/DiegoLyra/Projeto-P3/issues/638) | 21/09/2026 | 🟠 Major | Complexidade e design | Change the visibility of this constructor to "protected". | [#705](https://github.com/DiegoLyra/Projeto-P3/pull/705) |
| [#642](https://github.com/DiegoLyra/Projeto-P3/issues/642) | 21/09/2026 | 🟡 Minor | Tratamento de exceções | Replace this lambda with method reference 'Entry::getValue'. | — |

</details>

<details>
<summary>🟪 <b>Vinicius-MQ</b> — 37 issues</summary>

| Issue | Fechada em | Severidade | Categoria | Apontamento | PR |
|---|---|---|---|---|---|
| [#416](https://github.com/DiegoLyra/Projeto-P3/issues/416) | 21/09/2026 | 🟡 Minor | Segurança, CI e dependências | Make sure this debug feature is deactivated before delivering the code in produc | [#635](https://github.com/DiegoLyra/Projeto-P3/pull/635) |
| [#417](https://github.com/DiegoLyra/Projeto-P3/issues/417) | 21/09/2026 | 🟡 Minor | Segurança, CI e dependências | Make sure this debug feature is deactivated before delivering the code in produc | [#654](https://github.com/DiegoLyra/Projeto-P3/pull/654) |
| [#418](https://github.com/DiegoLyra/Projeto-P3/issues/418) | 17/09/2026 | 🟡 Minor | Segurança, CI e dependências | Make sure this debug feature is deactivated before delivering the code in produc | — |
| [#420](https://github.com/DiegoLyra/Projeto-P3/issues/420) | 20/09/2026 | 🟠 Major | Segurança, CI e dependências | Use full commit SHA hash for this dependency. | — |
| [#421](https://github.com/DiegoLyra/Projeto-P3/issues/421) | 18/09/2026 | 🟠 Major | Segurança, CI e dependências | Using dependencies without locking resolved versions is security-sensitive. | — |
| [#428](https://github.com/DiegoLyra/Projeto-P3/issues/428) | 15/09/2026 | 🟠 Major | Legibilidade e Java moderno | Replace this String concatenation with Text block. | — |
| [#431](https://github.com/DiegoLyra/Projeto-P3/issues/431) | 17/09/2026 | 🟠 Major | Legibilidade e Java moderno | Replace this String concatenation with Text block. | — |
| [#433](https://github.com/DiegoLyra/Projeto-P3/issues/433) | 17/09/2026 | 🟠 Major | Tratamento de exceções | Refactor the code of the lambda to have only one invocation possibly throwing a | — |
| [#443](https://github.com/DiegoLyra/Projeto-P3/issues/443) | 17/09/2026 | 🟠 Major | Tratamento de exceções | Refactor the code of the lambda to have only one invocation possibly throwing a | — |
| [#444](https://github.com/DiegoLyra/Projeto-P3/issues/444) | 17/09/2026 | 🟠 Major | Legibilidade e Java moderno | Replace this "Map.containsKey()" with a call to "Map.computeIfPresent()". | — |
| [#448](https://github.com/DiegoLyra/Projeto-P3/issues/448) | 17/09/2026 | 🔴 Critical | Constantes e literais duplicados | Define a constant instead of duplicating this literal " \| Nome: " 9 times. | — |
| [#453](https://github.com/DiegoLyra/Projeto-P3/issues/453) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#455](https://github.com/DiegoLyra/Projeto-P3/issues/455) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#458](https://github.com/DiegoLyra/Projeto-P3/issues/458) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#460](https://github.com/DiegoLyra/Projeto-P3/issues/460) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#461](https://github.com/DiegoLyra/Projeto-P3/issues/461) | 15/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#484](https://github.com/DiegoLyra/Projeto-P3/issues/484) | 15/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#487](https://github.com/DiegoLyra/Projeto-P3/issues/487) | 15/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#488](https://github.com/DiegoLyra/Projeto-P3/issues/488) | 15/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#499](https://github.com/DiegoLyra/Projeto-P3/issues/499) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#500](https://github.com/DiegoLyra/Projeto-P3/issues/500) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#511](https://github.com/DiegoLyra/Projeto-P3/issues/511) | 15/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#519](https://github.com/DiegoLyra/Projeto-P3/issues/519) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#526](https://github.com/DiegoLyra/Projeto-P3/issues/526) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#554](https://github.com/DiegoLyra/Projeto-P3/issues/554) | 20/09/2026 | 🔴 Critical | Tratamento de exceções | Remove this throw statement from this finally block. | — |
| [#563](https://github.com/DiegoLyra/Projeto-P3/issues/563) | 20/09/2026 | 🔴 Critical | Constantes e literais duplicados | Define a constant instead of duplicating this literal "Erro: " 4 times. | — |
| [#570](https://github.com/DiegoLyra/Projeto-P3/issues/570) | 20/09/2026 | 🟠 Major | Legibilidade e Java moderno | Replace this String concatenation with Text block. | — |
| [#581](https://github.com/DiegoLyra/Projeto-P3/issues/581) | 20/09/2026 | 🟠 Major | Tratamento de exceções | Refactor the code of the lambda to have only one invocation possibly throwing a | — |
| [#585](https://github.com/DiegoLyra/Projeto-P3/issues/585) | 20/09/2026 | 🟠 Major | Tratamento de exceções | Refactor the code of the lambda to have only one invocation possibly throwing a | — |
| [#605](https://github.com/DiegoLyra/Projeto-P3/issues/605) | 20/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#620](https://github.com/DiegoLyra/Projeto-P3/issues/620) | 20/09/2026 | 🟡 Minor | Legibilidade e Java moderno | Remove this empty statement. | — |
| [#624](https://github.com/DiegoLyra/Projeto-P3/issues/624) | 20/09/2026 | 🟡 Minor | Legibilidade e Java moderno | Remove this empty statement. | — |
| [#630](https://github.com/DiegoLyra/Projeto-P3/issues/630) | 20/09/2026 | 🔴 Critical | Tratamento de exceções | Change this "try" to a try-with-resources. | — |
| [#636](https://github.com/DiegoLyra/Projeto-P3/issues/636) | 20/09/2026 | 🟡 Minor | Legibilidade e Java moderno | Remove this empty statement. | — |
| [#640](https://github.com/DiegoLyra/Projeto-P3/issues/640) | 20/09/2026 | 🔵 Info | Outros | Explicitly specify the time zone by passing a ZoneId or a Clock to the .now() me | [#684](https://github.com/DiegoLyra/Projeto-P3/pull/684) |
| [#641](https://github.com/DiegoLyra/Projeto-P3/issues/641) | 20/09/2026 | 🟡 Minor | Tratamento de exceções | Replace this lambda with method reference 'Entry::getValue'. | — |
| [#644](https://github.com/DiegoLyra/Projeto-P3/issues/644) | 20/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.err by a logger. | — |

</details>

<details>
<summary>🟧 <b>joaoflaviolima53</b> — 36 issues</summary>

| Issue | Fechada em | Severidade | Categoria | Apontamento | PR |
|---|---|---|---|---|---|
| [#423](https://github.com/DiegoLyra/Projeto-P3/issues/423) | 17/09/2026 | 🟡 Minor | Nomenclatura | Rename package "com.loja.padraoFacade.interfaces" to match the regular expressio | — |
| [#424](https://github.com/DiegoLyra/Projeto-P3/issues/424) | 17/09/2026 | 🟡 Minor | Nomenclatura | Rename package "com.loja.padraoFacade" to match the regular expression '^[a-z_]+ | — |
| [#426](https://github.com/DiegoLyra/Projeto-P3/issues/426) | 15/09/2026 | 🟠 Major | Legibilidade e Java moderno | Replace this String concatenation with Text block. | — |
| [#438](https://github.com/DiegoLyra/Projeto-P3/issues/438) | 17/09/2026 | 🟡 Minor | Tratamento de exceções | Remove the declaration of thrown exception 'java.io.IOException', as it cannot b | — |
| [#439](https://github.com/DiegoLyra/Projeto-P3/issues/439) | 17/09/2026 | 🟡 Minor | Nomenclatura | Rename class "FornecedorPersistenciaCSVTeste" to match the regular expression: ' | — |
| [#454](https://github.com/DiegoLyra/Projeto-P3/issues/454) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#456](https://github.com/DiegoLyra/Projeto-P3/issues/456) | 17/09/2026 | 🔴 Critical | Constantes e literais duplicados | Define a constant instead of duplicating this literal "Novo Nome (" 3 times. | — |
| [#462](https://github.com/DiegoLyra/Projeto-P3/issues/462) | 17/09/2026 | 🟡 Minor | Legibilidade e Java moderno | Replace this instanceof check and cast with 'instanceof Funcionario funcionario' | — |
| [#467](https://github.com/DiegoLyra/Projeto-P3/issues/467) | 15/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#474](https://github.com/DiegoLyra/Projeto-P3/issues/474) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#482](https://github.com/DiegoLyra/Projeto-P3/issues/482) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#492](https://github.com/DiegoLyra/Projeto-P3/issues/492) | 15/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#497](https://github.com/DiegoLyra/Projeto-P3/issues/497) | 16/09/2026 | 🔴 Critical | Complexidade e design | Refactor this method to reduce its Cognitive Complexity from 19 to the 15 allowe | — |
| [#501](https://github.com/DiegoLyra/Projeto-P3/issues/501) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#502](https://github.com/DiegoLyra/Projeto-P3/issues/502) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#508](https://github.com/DiegoLyra/Projeto-P3/issues/508) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#515](https://github.com/DiegoLyra/Projeto-P3/issues/515) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#517](https://github.com/DiegoLyra/Projeto-P3/issues/517) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#518](https://github.com/DiegoLyra/Projeto-P3/issues/518) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#522](https://github.com/DiegoLyra/Projeto-P3/issues/522) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#524](https://github.com/DiegoLyra/Projeto-P3/issues/524) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#525](https://github.com/DiegoLyra/Projeto-P3/issues/525) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#555](https://github.com/DiegoLyra/Projeto-P3/issues/555) | 21/09/2026 | 🔴 Critical | Tratamento de exceções | Refactor this code to not throw exceptions in finally blocks. | — |
| [#571](https://github.com/DiegoLyra/Projeto-P3/issues/571) | 21/09/2026 | 🟠 Major | Legibilidade e Java moderno | Replace this String concatenation with Text block. | — |
| [#575](https://github.com/DiegoLyra/Projeto-P3/issues/575) | 21/09/2026 | 🔴 Critical | Tratamento de exceções | Add a nested comment explaining why this method is empty, throw an UnsupportedOp | — |
| [#577](https://github.com/DiegoLyra/Projeto-P3/issues/577) | 21/09/2026 | 🟠 Major | Tratamento de exceções | Refactor the code of the lambda to have only one invocation possibly throwing a | — |
| [#587](https://github.com/DiegoLyra/Projeto-P3/issues/587) | 21/09/2026 | 🔴 Critical | Tratamento de exceções | Add a nested comment explaining why this method is empty, throw an UnsupportedOp | — |
| [#590](https://github.com/DiegoLyra/Projeto-P3/issues/590) | 21/09/2026 | 🔴 Critical | Tratamento de exceções | Add a nested comment explaining why this method is empty, throw an UnsupportedOp | — |
| [#591](https://github.com/DiegoLyra/Projeto-P3/issues/591) | 21/09/2026 | 🟡 Minor | Nomenclatura | Rename class "FornecedorBusinessTeste" to match the regular expression: '^((Test | — |
| [#595](https://github.com/DiegoLyra/Projeto-P3/issues/595) | 21/09/2026 | 🟡 Minor | Nomenclatura | Rename this local variable to match the regular expression '^[a-z][a-zA-Z0-9]*$' | — |
| [#598](https://github.com/DiegoLyra/Projeto-P3/issues/598) | 21/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#600](https://github.com/DiegoLyra/Projeto-P3/issues/600) | 21/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#619](https://github.com/DiegoLyra/Projeto-P3/issues/619) | 21/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#622](https://github.com/DiegoLyra/Projeto-P3/issues/622) | 21/09/2026 | 🟡 Minor | Legibilidade e Java moderno | Remove this empty statement. | — |
| [#629](https://github.com/DiegoLyra/Projeto-P3/issues/629) | 21/09/2026 | 🔴 Critical | Tratamento de exceções | Change this "try" to a try-with-resources. | — |
| [#639](https://github.com/DiegoLyra/Projeto-P3/issues/639) | 19/09/2026 | 🟡 Minor | Legibilidade e Java moderno | Remove this empty statement. | — |

</details>

<details>
<summary>🟫 <b>DiegoLyra</b> — 34 issues</summary>

| Issue | Fechada em | Severidade | Categoria | Apontamento | PR |
|---|---|---|---|---|---|
| [#427](https://github.com/DiegoLyra/Projeto-P3/issues/427) | 15/09/2026 | 🟠 Major | Legibilidade e Java moderno | Replace this String concatenation with Text block. | — |
| [#446](https://github.com/DiegoLyra/Projeto-P3/issues/446) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#452](https://github.com/DiegoLyra/Projeto-P3/issues/452) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#459](https://github.com/DiegoLyra/Projeto-P3/issues/459) | 14/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#463](https://github.com/DiegoLyra/Projeto-P3/issues/463) | 15/09/2026 | 🟡 Minor | Legibilidade e Java moderno | Replace this instanceof check and cast with 'instanceof Funcionario funcionario' | — |
| [#465](https://github.com/DiegoLyra/Projeto-P3/issues/465) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#469](https://github.com/DiegoLyra/Projeto-P3/issues/469) | 14/09/2026 | 🟠 Major | Tratamento de exceções | Extract this nested try block into a separate method. | — |
| [#473](https://github.com/DiegoLyra/Projeto-P3/issues/473) | 14/09/2026 | 🟠 Major | Tratamento de exceções | Extract this nested try block into a separate method. | — |
| [#475](https://github.com/DiegoLyra/Projeto-P3/issues/475) | 14/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#477](https://github.com/DiegoLyra/Projeto-P3/issues/477) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#479](https://github.com/DiegoLyra/Projeto-P3/issues/479) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#491](https://github.com/DiegoLyra/Projeto-P3/issues/491) | 14/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#493](https://github.com/DiegoLyra/Projeto-P3/issues/493) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#503](https://github.com/DiegoLyra/Projeto-P3/issues/503) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#514](https://github.com/DiegoLyra/Projeto-P3/issues/514) | 14/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.out by a logger. | — |
| [#566](https://github.com/DiegoLyra/Projeto-P3/issues/566) | 21/09/2026 | 🟡 Minor | Nomenclatura | Rename class "UsuarioPersistenciaCSVTeste" to match the regular expression: '^(( | — |
| [#569](https://github.com/DiegoLyra/Projeto-P3/issues/569) | 21/09/2026 | 🟠 Major | Legibilidade e Java moderno | Replace this String concatenation with Text block. | [#693](https://github.com/DiegoLyra/Projeto-P3/pull/693) |
| [#572](https://github.com/DiegoLyra/Projeto-P3/issues/572) | 21/09/2026 | 🟡 Minor | Nomenclatura | Rename class "MultaPersistenciaCSVTeste" to match the regular expression: '^((Te | — |
| [#586](https://github.com/DiegoLyra/Projeto-P3/issues/586) | 21/09/2026 | 🔴 Critical | Tratamento de exceções | Add a nested comment explaining why this method is empty, throw an UnsupportedOp | [#690](https://github.com/DiegoLyra/Projeto-P3/pull/690) |
| [#592](https://github.com/DiegoLyra/Projeto-P3/issues/592) | 21/09/2026 | 🔴 Critical | Tratamento de exceções | Add a nested comment explaining why this method is empty, throw an UnsupportedOp | [#690](https://github.com/DiegoLyra/Projeto-P3/pull/690) |
| [#596](https://github.com/DiegoLyra/Projeto-P3/issues/596) | 21/09/2026 | 🟡 Minor | Nomenclatura | Rename this local variable to match the regular expression '^[a-z][a-zA-Z0-9]*$' | — |
| [#597](https://github.com/DiegoLyra/Projeto-P3/issues/597) | 21/09/2026 | 🟡 Minor | Nomenclatura | Rename this local variable to match the regular expression '^[a-z][a-zA-Z0-9]*$' | — |
| [#599](https://github.com/DiegoLyra/Projeto-P3/issues/599) | 21/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#604](https://github.com/DiegoLyra/Projeto-P3/issues/604) | 21/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#606](https://github.com/DiegoLyra/Projeto-P3/issues/606) | 21/09/2026 | 🟡 Minor | Nomenclatura | Rename class "UsuarioBusinessTeste" to match the regular expression: '^((Test\|IT | — |
| [#607](https://github.com/DiegoLyra/Projeto-P3/issues/607) | 21/09/2026 | 🔴 Critical | Tratamento de exceções | Add a nested comment explaining why this method is empty, throw an UnsupportedOp | — |
| [#608](https://github.com/DiegoLyra/Projeto-P3/issues/608) | 21/09/2026 | 🔴 Critical | Tratamento de exceções | Add a nested comment explaining why this method is empty, throw an UnsupportedOp | — |
| [#612](https://github.com/DiegoLyra/Projeto-P3/issues/612) | 21/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#614](https://github.com/DiegoLyra/Projeto-P3/issues/614) | 21/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#615](https://github.com/DiegoLyra/Projeto-P3/issues/615) | 21/09/2026 | 🟠 Major | Tratamento de exceções | Replace generic exceptions with specific library exceptions or a custom exceptio | — |
| [#628](https://github.com/DiegoLyra/Projeto-P3/issues/628) | 21/09/2026 | 🔴 Critical | Tratamento de exceções | Change this "try" to a try-with-resources. | — |
| [#633](https://github.com/DiegoLyra/Projeto-P3/issues/633) | 21/09/2026 | 🟡 Minor | Legibilidade e Java moderno | Remove this empty statement. | — |
| [#637](https://github.com/DiegoLyra/Projeto-P3/issues/637) | 21/09/2026 | 🟡 Minor | Legibilidade e Java moderno | Remove this empty statement. | — |
| [#643](https://github.com/DiegoLyra/Projeto-P3/issues/643) | 21/09/2026 | 🟠 Major | Logging (System.out/err → logger) | Replace this use of System.err by a logger. | — |

</details>

[relatorio_issues_filtrado.csv](https://github.com/user-attachments/files/32804630/relatorio_issues_filtrado.csv)
