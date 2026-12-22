[![Flamengo Match Intelligence](assets/hero.svg)](https://app.powerbi.com/view?r=eyJrIjoiYWVkNmMzZWYtODMxYi00OTUxLTkxN2QtYmJjZDkwMzQwMWZjIiwidCI6Ijk0YjVlZDk2LTA3NWItNDkxYi1iYTYyLWVjODMyMTQzY2Y0MiJ9)

# Flamengo Match Intelligence

> Transformando dados esportivos em inteligência estratégica.

Projeto autoral de Sports Analytics desenvolvido para explorar o desempenho do Clube de Regatas do Flamengo no Campeonato Brasileiro de 2026.

## Explore o painel

**[Acessar dashboard interativo ↗](https://app.powerbi.com/view?r=eyJrIjoiYWVkNmMzZWYtODMxYi00OTUxLTkxN2QtYmJjZDkwMzQwMWZjIiwidCI6Ijk0YjVlZDk2LTA3NWItNDkxYi1iYTYyLWVjODMyMTQzY2Y0MiJ9)**

## A campanha em números

| Indicador | Resultado |
|---|---:|
| Pontos conquistados | 82 |
| Partidas | 38 |
| Vitórias | 24 |
| Empates | 10 |
| Derrotas | 4 |
| Aproveitamento | 71,9% |
| Gols marcados | 76 |
| Gols sofridos | 33 |
| Saldo de gols | +43 |

*Indicadores referentes à temporada de 2026 na base analisada.*

## Descobertas analíticas

O Flamengo apresentou aproveitamento de 80,7% como mandante, contra 63,2% como visitante, uma diferença de 17,5 pontos percentuais.

Mesmo marcando mais gols fora de casa, sofreu menos gols como mandante:

- 14 gols sofridos em casa.
- 19 gols sofridos fora.

## Arquitetura de dados

A solução foi desenvolvida a partir de uma base de partidas do Campeonato Brasileiro, estruturada em um modelo dimensional.

### Engenharia de dados

- Extração de dados públicos.
- Transformação e padronização com Power Query.
- Normalização das partidas por clube.
- Construção de dimensões analíticas.
- Desenvolvimento de indicadores em DAX.

### Modelo dimensional

**Tabelas fato**

- FatoPartidas
- FatoClubePartida

**Tabelas dimensão**

- DimClube
- DimAdversario
- DimCalendario

## Visualização avançada

O diferencial do projeto está na integração do Power BI com Deneb e Vega, possibilitando experiências visuais personalizadas.

- Curva suavizada com animação luminosa.
- Gráfico de resultados com anel animado.
- Comparativo divergente de gols marcados e sofridos.
- Análise comparativa Casa x Fora.
- Tooltips personalizados e interativos.
- Narrativa executiva dinâmica baseada em DAX.

## Tecnologias

`Power BI` · `Power Query` · `DAX` · `Deneb` · `Vega` · `JSON` · `GitHub Pages`

## Roadmap

- [x] Visão executiva
- [x] Modelagem dimensional
- [x] Visualizações animadas
- [x] Tooltips personalizados
- [x] Narrativa executiva
- [ ] Análise detalhada de performance
- [ ] Inteligência de adversários
- [ ] Evolução histórica
- [ ] Benchmark competitivo

## Sports Analytics para clubes

Quer explorar o potencial dos dados do seu clube?

Estou disponibilizando uma primeira análise diagnóstica gratuita para equipes interessadas, conforme a disponibilidade de dados.

Entre em contato para conhecer as possibilidades de desenvolvimento de soluções personalizadas em inteligência esportiva.

## Fonte dos dados

[Base pública do Campeonato Brasileiro](https://github.com/williamorim/brasileirao)

Este é um projeto independente, sem vínculo oficial com o Clube de Regatas do Flamengo.

## Autora

**Ana Vitória Rodrigues**

Business Intelligence & Data Analytics  
Microsoft Certified — PL-300

[LinkedIn](https://www.linkedin.com/in/anarodriguespbi/) · [GitHub](https://github.com/Ana576)
