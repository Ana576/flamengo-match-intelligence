# Arquitetura — Flamengo Match Intelligence

## Visão geral

A solução foi desenvolvida integralmente no ecossistema Power BI, com uma arquitetura orientada à análise de desempenho esportivo.

## Fluxo de dados

Fonte pública → Power Query → Modelo dimensional → DAX → Deneb/Vega → Power BI Service

## Engenharia de dados

A base original foi transformada em duas tabelas com diferentes granularidades.

| Tabela | Granularidade |
|---|---|
| FatoPartidas | Uma linha por partida |
| FatoClubePartida | Uma linha por clube em cada partida |
| DimClube | Uma linha por clube |
| DimAdversario | Uma linha por adversário |
| DimCalendario | Uma linha por data |

No recorte completo da temporada, a estrutura contempla 380 partidas e 760 registros por clube-partida.

## Relacionamentos

- DimClube → FatoClubePartida
- DimAdversario → FatoClubePartida
- DimCalendario → FatoClubePartida
- FatoPartidas → FatoClubePartida

Relacionamentos com cardinalidade um para muitos e propagação de filtros em direção à tabela FatoClubePartida.

## Camada semântica

As medidas DAX centralizam as regras de cálculo dos indicadores:

- Pontuação e aproveitamento.
- Vitórias, empates e derrotas.
- Desempenho ofensivo e defensivo.
- Pontuação acumulada.
- Comparação entre mandante e visitante.
- Narrativa executiva dinâmica.

## Camada de visualização

As especificações Vega utilizam os dados e medidas fornecidos pelo modelo semântico do Power BI.

Recursos implementados:

- Animações temporais por sinais.
- Interpolação de curvas.
- Gráficos divergentes.
- Interações por eventos de mouse.
- Tooltips personalizados.
- Narrativas responsivas.

## Validação

As consultas DAX de validação verificam a consistência dos resultados, pontuação, saldo de gols e duplicidades de partidas.

## Publicação

O relatório é disponibilizado pelo Power BI Service, com uma página de acesso integrada ao GitHub Pages.

## Limitações

A análise utiliza os dados públicos disponíveis na fonte selecionada e não representa um sistema oficial do clube.

As próximas versões contemplarão análises históricas, adversários e benchmarking.

## Responsável

Ana Vitória Rodrigues
Business Intelligence & Data Analytics
Microsoft Certified PL-300
