# 🏀 Análise de Comunidades e Rankings na NBA

Este notebook realiza uma análise estatística e de redes sobre dados da NBA, com foco em identificação de comunidades e rankings de performance entre jogadores e times, utilizando bibliotecas como `networkx`, `cdlib`, `duckdb`, e o software externo **Cliquer**.

---

## Requisitos

### Bibliotecas Python

Instale as bibliotecas necessárias:

```bash
pip install pandas networkx cdlib duckdb jupysql matplotlib duckdb-engine
```

### Software Externo: Cliquer

O notebook depende do programa de linha de comando **Cliquer** para encontrar cliques máximos em grafos.

**⚠️ Requisito:**

- Baixe e compile o software Cliquer.
- Copie o executável compilado para a pasta principal do projeto com o nome `cl`.
- Garanta que ele esteja com permissão de execução: `chmod +x cl` (Linux/macOS).

---

## Estrutura de Diretórios Esperada

```
.
├── final.ipynb
├── cl                  <- executável do Cliquer
├── data/
│   ├── team_traditional.csv
│   ├── teams.csv
│   ├── traditional.csv
│   ├── performance.csv
│   ├── players.csv
├── nba_igtdc_cliques.csv
```

---

## Formatos dos Arquivos CSV

### `data/performance.csv`

| Coluna      | Tipo   | Descrição             |
| ----------- | ------ | --------------------- |
| `year`      | int    | Ano                   |
| `team_id`   | string | ID do time            |
| `team_name` | string | Nome completo do time |
| `score`     | float  | Pontuação agregada    |

---

### `data/players.csv`

| Coluna       | Tipo     | Descrição                 |
| ------------ | -------- | ------------------------- |
| `id`         | string   | ID do jogador             |
| `full_name`  | string   | Nome completo             |
| `first_name` | string   | Primeiro nome             |
| `last_name`  | string   | Último nome               |
| `is_active`  | bool/int | Jogador ainda está ativo? |

---

### `data/team_traditional.csv`

| Coluna   | Tipo   | Descrição                        |
| -------- | ------ | -------------------------------- |
| `gameid` | string | ID do jogo                       |
| `date`   | date   | Data do jogo                     |
| `type`   | string | Tipo de jogo (temporada/playoff) |
| `teamid` | string | ID do time                       |
| `team`   | string | Nome do time                     |
| `home`   | string | Time mandante                    |
| `away`   | string | Time visitante                   |
| ...      |        | Estatísticas do jogo             |

> Colunas utilizadas no notebook:  
> `PTS`, `FGM`, `FGA`, `FTM`, `FTA`, `OREB`, `DREB`, `AST`, `STL`, `BLK`, `TOV`, `PF`, `PIE_total`

---

### `data/teams.csv`

| Coluna       | Tipo   | Descrição             |
| ------------ | ------ | --------------------- |
| `compact_id` | string | Abreviação do time    |
| `full_name`  | string | Nome completo do time |
| `symbol`     | string | Símbolo do time       |

---

### `data/traditional.csv`

| Coluna     | Tipo   | Descrição                |
| ---------- | ------ | ------------------------ |
| `gameid`   | string | ID do jogo               |
| `date`     | date   | Data                     |
| `type`     | string | Tipo de jogo             |
| `playerid` | string | ID do jogador            |
| `player`   | string | Nome do jogador          |
| ...        |        | Estatísticas individuais |

> Colunas utilizadas no notebook:  
> `PTS`, `FGM`, `FGA`, `FTM`, `FTA`, `OREB`, `DREB`, `AST`, `STL`, `BLK`, `TOV`, `PF`, `PIE_num`

---

### `nba_igtdc_cliques.csv`

| Coluna   | Tipo  | Descrição                        |
| -------- | ----- | -------------------------------- |
| `points` | float | Pontos ou centralidade do clique |

---

## O Que o Notebook Faz

- Lê dados estatísticos da NBA e transforma em grafos.
- Usa algoritmos de detecção de comunidades (`cdlib`).
- Executa o software `cl` (Cliquer) para encontrar cliques máximos.
- Gera rankings com base em intersecções de comunidades.

---

## Passo a Passo de Execução

1. Instale as bibliotecas Python com `pip`.
2. Baixe e compile o software Cliquer
3. Renomeie o executável para `cl` e coloque na raiz do projeto.
4. Coloque os CSVs no formato correto dentro da pasta `data/`.
5. Execute o notebook `final.ipynb` de cima para baixo no Jupyter Notebook ou JupyterLab.

---
