# Dados de interação como evidência de aprendizagem em jogos digitais sérios sobre sustentabilidade ambiental: material suplementar

Material suplementar da revisão sistemática da literatura apresentada como Trabalho de Conclusão de Curso em Engenharia da Computação no Centro de Informática da Universidade Federal de Pernambuco (CIn-UFPE), em dezembro de 2026.

- **Autora:** Juliana Serafim ([@Juliana-serafim](https://github.com/Juliana-serafim))
- **Orientador:** Luiz Augusto de Macedo Morais

## Sobre a revisão

A revisão segue a diretriz PRISMA 2020. Ela investiga como estudos empíricos publicados entre 2021 e 2025 usam os dados gerados pela interação com jogos digitais sérios sobre sustentabilidade ambiental para avaliar a aprendizagem: que dados são registrados (SQ1), que métricas são derivadas deles (SQ2), se essas métricas são validadas (SQ3) e a que mecânicas de jogo estão ligadas, com ênfase em gestão de recursos (SQ4). A síntese é descritiva, sem meta-análise.

**Seleção em números**

| Etapa | Bases de dados | Outros métodos |
|---|---|---|
| Registros identificados | 1.308 (Scopus 498, IEEE Xplore 436, Web of Science 315, SBC OpenLib 33, ACM DL 26) | 349 da busca por referências e citações + 2 relatos da leitura exploratória |
| Duplicatas ou já avaliados | 348 (removidas no Rayyan) | 13 |
| Triados por título e resumo | 960 | 336 |
| Avaliados no texto completo | 63 | 22 |
| Incluídos | 18 relatos de 17 estudos | 7 relatos (3 estudos novos) |

**Total:** 20 estudos, em 25 relatos.

## Estrutura do repositório

```
README.md
00_protocolo/
    protocolo_revisao.md            protocolo de 11/11/2026: pergunta, critérios, fontes, strings, síntese
    registro_protocolo.xlsx         desvios, esclarecimentos e decisões, com data, tipo, motivo e seção do artigo
01_busca/
    calibracao_strings.csv          versões da string testadas na Scopus (v1 a v4 e variações), com resultados
    conjunto_referencia.xlsx        estudos do conjunto de referência (gabarito)
    excluidos_conjunto_referencia.xlsx   estudos do gabarito excluídos, com o motivo
    strings_finais.md               string exata de cada base, com data, filtros e nº de registros
02_triagem/
    triagem_titulo_resumo.csv       os 960 registros, com decisão (incluir, talvez, excluir)
    triagem_texto_completo.csv      os 68 artigos lidos com decisão (incluir, talvez, excluir), quando aplicável código de exclusão e justificativa 
03_referencias_citacoes/
    referencias_citacoes.csv        os 349 registros obtidos através das referências e citações dos artigos incluídos com decisões
04_extracao/
    extracao_dados.xlsx             formulário de extração preenchido para os 20 estudos e avaliação de qualidade
05_prisma/
    fluxograma_prisma.pdf           fluxograma PRISMA 2020
    checklist_prisma_2020.xlsx      checklist PRISMA 2020 com a seção do artigo onde cada item é relatado
```

## Como ler as planilhas

**Decisões da triagem:** `incluir`, `talvez` ou `excluir`. Relatos marcados como incluir ou talvez seguiram para a leitura do texto completo. As exclusões nessa leitura, por código, estão no fluxograma (`05_prisma/`) e na Seção 4.1 do artigo.

**Códigos de exclusão.** Cada exclusão recebeu um único código: o primeiro que se aplicava com certeza, nesta ordem: E8 → E3 → E2 → E4 → E5 → E6. E1 e E7 foram aplicados à parte, nos filtros das bases e na triagem. A justificativa só é obrigatória para as exclusões.

| Código | Exclui quando |
|---|---|
| E8 | Não envolve jogo digital (gamificação de aplicativo, painel, simulação sem elementos de jogo, "game" em outro sentido) |
| E3 | Jogo analógico ou híbrido, com componentes físicos essenciais |
| E2 | Não empírico: revisão, ensaio, proposta ou descrição sem dados de pessoas que usaram o jogo |
| E4 | Fora do domínio da sustentabilidade ambiental |
| E5 | Não usa dados de interação com o jogo como evidência de aprendizagem |
| E6 | Não é artigo completo revisado por pares (tese, preprint, short paper, resumo estendido, pôster, capítulo) |
| E1 | Publicado fora de 2021–2025 (pela data da primeira publicação on-line) |
| E7 | Idioma diferente de inglês, português ou espanhol |

As definições operacionais de jogo digital, domínio ambiental, dados de interação e artigo completo estão na Seção 3.2 do artigo e em `00_protocolo/`.

**Outros rótulos:** `não recuperado` (texto completo não obtido); `caso de borda` (decisão difícil, marcada para o leitor poder considerá-la à parte: S01, S08, S11, S12, S13, S14, S15 e S18).

**IDs dos estudos.** S01 a S24 e S-MHS (Mission HydroSci). Os IDs foram dados na ordem em que os estudos foram incluídos. S02, S03, S04, S06 e S07 pertenciam ao conjunto de referência da calibração e foram aposentados quando esses estudos foram excluídos. Relatos de um mesmo estudo compartilham o ID.

## Livro de códigos da extração (`04_extracao/extracao_dados.xlsx`)

| Grupo | Colunas e valores |
|---|---|
| Identificação | ID do estudo, relatos, ano do primeiro relato, país, veículo |
| Contexto | Jogo, tema ambiental, plataforma (computador, celular, RV, RA, realidade mista), público, amostra (recrutados e analisados), contexto de uso, desenho do estudo, **modo de jogo e unidade de análise** (individual ou colaborativo; aluno, equipe ou sessão) |
| Gênero | **Mecânica central:** Simulação e gestão, Quiz, Quebra-cabeça, Narrativa/RPG/exploração, Ação/Arcade ou Outro (sempre com descrição). Uma categoria nova só foi criada com 2 ou mais estudos. **Simulação e tomada de decisão:** Sim quando o jogo simula um sistema (ecológico, econômico, energético) cujo estado muda com as decisões do jogador ao longo da partida; Não quando o jogador responde, explora ou executa ações com certo e errado |
| SQ1. Dados | Tipos de dado de interação (eventos, decisões, pontuação, tempo, trajetórias, artefatos, sensores, **comunicação e discurso**); ferramenta ou arquitetura de coleta; granularidade; dados coletados mas não analisados |
| SQ2. Métricas | Métricas derivadas; **técnica de derivação** (contagem ou fórmula, agrupamento, mineração de sequências, modelo estatístico, aprendizado de máquina, redes bayesianas, análise de redes, qualitativa); regra de cálculo; dimensão de aprendizagem (cognitiva, afetiva, comportamental, **social ou colaborativa**); construto medido; **definição do alvo** (ganho, mediana, limiar) |
| SQ3. Validação | **Validou?** Sim / Não. **Como:** pré e pós-teste, grupo de comparação, correlação com medida externa, grupos contrastantes. **Resultado:** Confirmou (favorável sem ressalvas), Parcial (só parte das métricas se relaciona com a referência, relação só no pós-teste, acurácia modesta, sem teste estatístico ou sem correlação por participante), Falhou (sem relação com a referência), Não testada. Instrumento de critério; análise estatística; medida de desempenho ou efeito; **linha de base do modelo** (comparador trivial, como a classe majoritária); desenho do estudo |
| SQ4. Mecânicas | Mecânica ligada à métrica (só quando o estudo mostra que a métrica vem dos eventos daquela mecânica); se é gestão de recursos; tipo (escassez, *trade-off*, consequências ao longo do tempo) |
| Qualidade | Q1 a Q8, pontuadas como Sim (1), Parcial (0,5) ou Não (0), com justificativa; a nota total soma as oito (0 a 8) |
| Relatos | Quantidade de relatos; referências R1 a Rn; relato principal; sobreposição de amostras. Em cada resposta, a informação traz o relato de origem (Rn) e a página |
| Evidência | Página ou trecho de origem de cada informação |
| Inconsistências | Problemas internos do estudo (por exemplo, números diferentes entre texto e tabela) |

Informação ausente no artigo foi registrada como **não informado** (NI), sem dedução; **não se aplica** marca um campo sem sentido para o estudo.

**Perguntas de qualidade** (Q1 a Q6 avaliam o relato; Q7 e Q8 foram acrescentadas no piloto):
- Q1: O objetivo ou a pergunta do estudo está explícito?
- Q2: O jogo e o contexto de uso estão descritos?
- Q3: A amostra é relatada (número e perfil)?
- Q4: Os dados de interação estão descritos (o que é registrado e como)?
- Q5: A métrica tem regra de cálculo reproduzível?
- Q6: O estudo discute suas limitações?
- Q7: A métrica ou o modelo foi confrontado com um critério externo (pré e pós-teste, grupo de comparação ou especialistas), com análise adequada?
- Q8: O estudo relata e discute a seleção da amostra e as perdas de dados (exclusões, abandono, falhas de registro)?

A avaliação é descritiva e não foi usada para excluir estudos.

## O que não está aqui

- **Resumos (abstracts) das editoras:** são protegidos por diretos autorais. Título, autores, ano e DOI bastam para refazer a seleção.

## Como citar

SERAFIM, Juliana. *Dados de interação como evidência de aprendizagem em jogos digitais sérios sobre sustentabilidade ambiental: uma revisão sistemática da literatura*. Trabalho de Conclusão de Curso (Engenharia da Computação), Centro de Informática, Universidade Federal de Pernambuco, Recife, 2026. Material suplementar disponível em: https://github.com/Juliana-serafim/rsl-dados-jogos-serios-sustentabilidade
