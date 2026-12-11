# Strings de busca finais (v4)

Busca nas bases feita em 17/11/2026. Todas com período de 2021 a 2025. Os termos são os mesmos em todas as bases; só a sintaxe foi adaptada aos limites de cada interface. Versões de teste da string: `calibracao_strings.csv`, nesta pasta.

| Base | Data | Campo | Filtros | Registros |
|---|---|---|---|---|
| Scopus | 17/11/2026 | TITLE-ABS-KEY | Artigo e trabalho de conferência; inglês, português, espanhol | 498 |
| IEEE Xplore | 17/11/2026 | All Metadata | Periódicos e conferências; 2021–2025 | 436 |
| Web of Science (Core Collection) | 17/11/2026 | TS (tópico) | Article ou Proceedings Paper; inglês, português, espanhol | 315 |
| SBC OpenLib | 17/11/2026 | Resumo | 01/01/2021 a 31/12/2025 | 33 |
| ACM Digital Library | 17/11/2026 | Abstract | Research Article; 2021–2025 | 26 |
| **Total** | | | | **1.308** |

## Scopus

```
TITLE-ABS-KEY("serious game*" OR "educational game*" OR "learning game*" OR "game-based" OR "digital game*" OR "video game*" OR "computer game*" OR "mobile game*" OR "simulation game*")
AND TITLE-ABS-KEY(sustainab* OR environmental* OR ecolog* OR climate OR energy OR water OR pollut* OR biodiversity OR conservation OR "natural resource*" OR agricultur* OR farm* OR recycl* OR waste OR "biological control")
AND TITLE-ABS-KEY(analytic* OR "gameplay data" OR "game data" OR "in-game" OR "log data" OR "log file*" OR "game log*" OR "trace data" OR "interaction data" OR "player data" OR "player behavio*" OR "behavio* data" OR "stealth assessment" OR "game-based assessment" OR telemetry OR "eye tracking" OR "eye-tracking" OR physiological OR "game score*" OR "player performance" OR "game performance" OR "performance data" OR "data mining" OR "machine learning" OR dashboard* OR "educational data")
AND PUBYEAR > 2020 AND PUBYEAR < 2026
AND (LIMIT-TO(DOCTYPE,"ar") OR LIMIT-TO(DOCTYPE,"cp"))
AND (LIMIT-TO(LANGUAGE,"English") OR LIMIT-TO(LANGUAGE,"Portuguese") OR LIMIT-TO(LANGUAGE,"Spanish"))
```

## Web of Science (Advanced Search, Core Collection)

```
TS=("serious game*" OR "educational game*" OR "learning game*" OR "game-based" OR "digital game*" OR "video game*" OR "computer game*" OR "mobile game*" OR "simulation game*")
AND TS=(sustainab* OR environmental* OR ecolog* OR climate OR energy OR water OR pollut* OR biodiversity OR conservation OR "natural resource*" OR agricultur* OR farm* OR recycl* OR waste OR "biological control")
AND TS=(analytic* OR "gameplay data" OR "game data" OR "in-game" OR "log data" OR "log file*" OR "game log*" OR "trace data" OR "interaction data" OR "player data" OR "player behavio*" OR "behavio* data" OR "stealth assessment" OR "game-based assessment" OR telemetry OR "eye tracking" OR "eye-tracking" OR physiological OR "game score*" OR "player performance" OR "game performance" OR "performance data" OR "data mining" OR "machine learning" OR dashboard* OR "educational data")
AND PY=(2021-2025)
AND DT=(Article OR Proceedings Paper)
AND LA=(English OR Portuguese OR Spanish)
```

## IEEE Xplore (All Metadata)

O IEEE aceita no máximo 10 curingas, então os termos com curinga foram escritos por extenso (singular e plural). Ficaram com curinga: sustainab*, environmental*, ecolog*, pollut*, agricultur*, farm*, recycl* e analytic*.

```
("serious game" OR "serious games" OR "educational game" OR "educational games" OR "learning game" OR "learning games" OR "game-based" OR "digital game" OR "digital games" OR "video game" OR "video games" OR "computer game" OR "computer games" OR "mobile game" OR "mobile games" OR "simulation game" OR "simulation games")
AND (sustainab* OR environmental* OR ecolog* OR climate OR energy OR water OR pollut* OR biodiversity OR conservation OR "natural resource" OR "natural resources" OR agricultur* OR farm* OR recycl* OR waste OR "biological control")
AND (analytic* OR "gameplay data" OR "game data" OR "in-game" OR "log data" OR "log file" OR "log files" OR "game log" OR "game logs" OR "trace data" OR "interaction data" OR "player data" OR "player behavior" OR "player behaviour" OR "behavioral data" OR "behavioural data" OR "stealth assessment" OR "game-based assessment" OR telemetry OR "eye tracking" OR "eye-tracking" OR physiological OR "game score" OR "game scores" OR "player performance" OR "game performance" OR "performance data" OR "data mining" OR "machine learning" OR dashboard OR dashboards OR "educational data")
```

## ACM Digital Library (campo Abstract)

Mesma string do IEEE.

```
("serious game" OR "serious games" OR "educational game" OR "educational games" OR "learning game" OR "learning games" OR "game-based" OR "digital game" OR "digital games" OR "video game" OR "video games" OR "computer game" OR "computer games" OR "mobile game" OR "mobile games" OR "simulation game" OR "simulation games")
AND (sustainab* OR environmental* OR ecolog* OR climate OR energy OR water OR pollut* OR biodiversity OR conservation OR "natural resource" OR "natural resources" OR agricultur* OR farm* OR recycl* OR waste OR "biological control")
AND (analytic* OR "gameplay data" OR "game data" OR "in-game" OR "log data" OR "log file" OR "log files" OR "game log" OR "game logs" OR "trace data" OR "interaction data" OR "player data" OR "player behavior" OR "player behaviour" OR "behavioral data" OR "behavioural data" OR "stealth assessment" OR "game-based assessment" OR telemetry OR "eye tracking" OR "eye-tracking" OR physiological OR "game score" OR "game scores" OR "player performance" OR "game performance" OR "performance data" OR "data mining" OR "machine learning" OR dashboard OR dashboards OR "educational data")
```

## SBC OpenLib (sol.sbc.org.br, campo Resumo)

Por limite de caracteres do formulário, só os blocos A e B, reduzidos, em português e inglês; sem o bloco C (desvio registrado no protocolo).

```
("jogo sério" OR "jogos sérios" OR "jogos educacionais" OR "serious game*" OR "educational game*") AND (sustentab* OR ambiental OR "meio ambiente" OR clima OR energia OR água OR sustainab* OR environmental OR climate)
```

Período: 01/01/2021 a 31/12/2025.
