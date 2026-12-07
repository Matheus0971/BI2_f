# Eventos de IA

Um painel em Power BI para acompanhar incidentes envolvendo inteligência artificial e organizar a fila de revisão dos casos. A ideia é responder duas perguntas: **qual foi o impacto observado?** e **quanto trabalho de triagem ainda existe?**

O projeto está no formato PBIP (Power BI Project), ou seja, o relatório e o modelo ficam em arquivos de texto versionáveis, em vez de um único `.pbix`.

## O que dá para ver

| Página | Para quê serve |
| --- | --- |
| **Visão executiva** | Números gerais, taxa de dano e evolução mensal dos incidentes. |
| **Análise operacional** | Onde estão os danos e as evidências pendentes, por severidade, tipo e região. |
| **Consulta de registros** | Tabela detalhada dos casos e suas fontes, com filtros. |
| **Metas da triagem** | Acompanhamento das metas propostas para reduzir casos sem tipificação e sem validação. |

## Dados

O recorte tem **395 registros entre dezembro de 2024 e 9 de outubro de 2026**. Cada linha representa um evento com data, título, tipo de ataque, natureza, severidade, região, confiança da evidência, indicação de dano confirmado e link para a fonte.

A base está embutida no Power Query (na consulta `BaseEventos`), então não é preciso configurar uma fonte externa para abrir o relatório. O modelo segue um esquema estrela simples: `FatoRegistros`, as dimensões Natureza, Severidade, Região e Ataque, e uma tabela `Calendario`.

## Segurança

O modelo tem RLS com dois perfis:

- **RespostaOperacional**: vê incidentes e vulnerabilidades.
- **PesquisaGovernanca**: vê pesquisas, políticas e relatórios.

## Como abrir

1. Abra `Eventos-IA-Revisado.pbip` no Power BI Desktop (uma versão compatível com PBIP).
2. Se o Power BI pedir para atualizar, pode atualizar: os dados estão no próprio projeto.
3. Para editar o modelo ou o relatório, use o modo de edição normal do Desktop.

## Estrutura

```text
Eventos-IA-Revisado.pbip
Eventos-IA-Revisado.Report/          # páginas, visuais e tema
Eventos-IA-Revisado.SemanticModel/   # tabelas, medidas, relacionamentos e RLS
```

## Observações

- Os dados são um retrato do momento; outubro de 2026 vai até o dia 9.
- A taxa de dano considera apenas registros de natureza Incidente.
- Um mesmo incidente pode aparecer nas duas filas de revisão (tipificar e validar).
- As metas de triagem são propostas do projeto, não compromissos oficiais.
- Cache e configurações locais do Power BI ficam de fora do Git (veja o `.gitignore`).
