# Eventos de IA

Este é um projeto de Power BI sobre ataques envolvendo inteligência artificial. A ideia nasceu de uma pergunta simples: a segurança das IAs está melhorando? Se as empresas estão criando mais barreiras, o número de ataques deveria cair com o tempo. O painel tenta responder isso com dados de incidentes e mostra volume, gravidade, dano confirmado e a fila de triagem do time de operações.

O projeto usa o formato PBIP, então o relatório e o modelo ficam em arquivos de texto. Isso facilita o versionamento e permite abrir tudo no Power BI Desktop.

## Objetivo, hipótese e KRs

Objetivo: reduzir os ataques de IA.

Hipótese: conforme as empresas dificultam o uso malicioso, os ataques diminuem ao longo dos anos.

Os KRs de resultado são três:

- Ataques totais: quantidade de ataques no acumulado do ano.
- Ataques graves: ataques com severidade crítica ou alta.
- Ataques com dano: ataques com dano confirmado.

A meta dos três é queda em relação ao mesmo período do ano anterior. Além deles, o painel acompanha a fila de validação, um KPI de apoio. Ela mostra casos de ataque com evidência abaixo da classe A. Não mede segurança diretamente, mas interfere na confiança dos números.

## Páginas

- Objetivo e KRs: placar dos três KRs, comparação com o mesmo período de 2025, evolução anual e a conclusão da hipótese.
- Diagnóstico operacional: concentração dos ataques por severidade, tipo e mês, e a fila de revisão por abrangência.
- Consulta de registros: tabela com os casos e as fontes, com filtros.
- OKRs da triagem: metas para reduzir casos sem tipificação e sem validação.

## Dados

A base tem 395 registros entre dezembro de 2024 e 9 de outubro de 2026. Cada linha é um evento com data, título, tipo de ataque, natureza, severidade, região, confiança da evidência, dano confirmado e link para a fonte.

Os dados estão embutidos no Power Query, na consulta BaseEventos. Não é preciso configurar nenhuma fonte externa para abrir o relatório. O modelo é um esquema estrela com FatoRegistros, as dimensões Natureza, Severidade, Região e Ataque, a tabela Calendario, a tabela desconectada KRs (usada só para os rótulos do placar) e a tabela Medidas.

## Resultado

Para comparar de forma justa, uso o mesmo intervalo nos dois anos: 1º de janeiro a 9 de outubro.

| Recorte (1/1 a 9/10) | 2025 | 2026 | Variação |
| --- | ---: | ---: | ---: |
| Ataques | 35 | 109 | +211,4% |
| Ataques graves | 20 | 95 | +375,0% |
| Ataques com dano | 25 | 89 | +256,0% |

No total anual, 2024 tem 1 ataque (a série começa em dezembro), 2025 tem 52 e 2026 tem 109 até 9/10.

Com esses dados, a hipótese não se confirma. Os ataques aumentaram. Isso pode vir de mais incidentes reais, de mais detecção ou de mais cobertura na imprensa, mas o painel não força uma queda que os dados não mostram.

## Medidas

- Ataques soma o indicador de incidente criado no Power Query. Ataques graves usa CALCULATE com a lista {"critical", "high"}. Ataques com dano soma o indicador de dano confirmado.
- Ataques YTD e Ataques YTD ano anterior usam CALCULATE com o ano atual ou o anterior e um corte de 1/1 a 9/10. O corte acompanha a última data da base.
- Variação YTD de ataques é a diferença entre os dois períodos. Status da hipótese transforma essa diferença em texto com SWITCH.
- O placar da primeira página usa SWITCH(MAX(KRs[KR])) para escolher o valor de cada KR. A variação percentual usa DIVIDE.
- As participações da segunda página usam DIVIDE com ALL na dimensão e comparam cada linha com o total do recorte.

Todas as fórmulas usam apenas recursos da aula de DAX: SUM, DISTINCTCOUNT, CALCULATE, MAX, DIVIDE, SWITCH, ALL, IN, comparações e os operadores &, && e ||. Não há VAR/RETURN, FORMAT, EDATE, REMOVEFILTERS, KEEPFILTERS, HASONEVALUE ou ISBLANK.

## Segurança

O modelo tem RLS com dois perfis. RespostaOperacional vê incidentes e vulnerabilidades. PesquisaGovernanca vê pesquisas, políticas e relatórios.

## Como abrir

Abra Eventos-IA-Revisado.pbip no Power BI Desktop, em uma versão compatível com PBIP. Se o Power BI pedir para atualizar, pode atualizar, porque os dados estão no próprio projeto.

## Estrutura

```text
Eventos-IA-Revisado.pbip
Eventos-IA-Revisado.Report/
Eventos-IA-Revisado.SemanticModel/
```

## Observações

- Os dados param em 9 de outubro de 2026.
- O corte de 9/10 vale para as comparações YTD, para 2026 não ser comparado com um ano inteiro.
- O dano confirmado considera apenas registros de natureza Incidente.
- Um mesmo incidente pode aparecer nas duas filas de revisão.
- As metas de triagem são propostas do projeto, não compromissos oficiais.
- Cache e configurações locais do Power BI ficam fora do Git.
