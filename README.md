# ⚽ Análise de Gols da Copa do Mundo 2026 — Pipeline ETL e Dashboard

> Projeto de portfólio de Engenharia de Dados demonstrando o ciclo completo: extração de dados brutos, transformação e agregação via ETL, e visualização em dashboard interativo.

Este projeto pega os resultados da fase de grupos da Copa do Mundo de 2026, trata os dados com **Apache Hop** (ferramenta de ETL open-source) e apresenta os resultados em um **dashboard do Tableau Public**. O objetivo analítico: descobrir qual seleção teve o ataque mais consistente na primeira fase, calculando a média de gols marcados por jogo.

---

## 🎯 Objetivo

Responder, a partir de dados reais, a duas perguntas:

1. **Qual seleção teve o ataque mais consistente na fase de grupos?** (média de gols marcados por jogo)
2. **Como cada seleção se posiciona em ataque vs. defesa?** (perfil ofensivo e defensivo)

---

## 🛠️ Stack utilizada

| Ferramenta | Papel no projeto |
|------------|------------------|
| **Apache Hop** | ETL — limpeza, ordenação e agregação dos dados (instalado nativamente no Linux) |
| **Tableau Public** | Visualização — dashboard interativo publicado na web |
| **Git + GitHub** | Versionamento e hospedagem do portfólio |

---

## 🔄 A esteira de dados

```
Dados brutos  →  Apache Hop (ETL)  →  Arquivo agregado  →  Tableau (BI)  →  Dashboard publicado
```

Este fluxo reflete a arquitetura usada no mercado: uma ferramenta de ETL faz o trabalho "pesado" de limpar e transformar os dados, entrega um arquivo pronto, e uma ferramenta de BI cuida da visualização. São papéis distintos e complementares.

---

## 📊 Sobre os dados

O conjunto de dados cobre a **fase de grupos completa** da Copa 2026:

- **48 seleções** (grupos A a L)
- **72 jogos** (cada seleção joga 3 vezes)
- **144 linhas** no CSV (cada jogo aparece sob a ótica de cada uma das duas seleções)

Cada linha registra: a seleção, a descrição do jogo, os gols marcados e os gols sofridos.

> **Nota sobre a origem dos dados:** os placares foram coletados de fontes de imprensa esportiva (FIFA, CNN, DAZN, entre outras) referentes à fase de grupos da Copa 2026. A integridade dos placares foi validada cruzando a classificação final calculada a partir deles (pontos, saldo de gols, posições) com as classificações oficiais reportadas — os 12 grupos bateram exatamente.

---

## ⚙️ Etapa 1 — ETL no Apache Hop

O pipeline (`pipeline/media_gols_copa.hpl`) executa a seguinte sequência de transforms:

```
CSV File Input → Sort rows (por selecao) → Group by (AVG por selecao) → Sort rows (por media, desc) → Text file output
```

### Lógica de cada etapa

**CSV File Input** — lê o arquivo `gols_copa2026.csv`, usando `${PROJECT_HOME}` para portabilidade entre máquinas. Delimitador `;`.

**Sort rows (por `selecao`)** — ordena as linhas por seleção. **Este passo é obrigatório** e não decorativo: o `Group by` do Hop varre os dados sequencialmente e só agrega corretamente quando as linhas de um mesmo grupo estão contíguas. Sem essa ordenação, os grupos "quebram" e a saída sai errada.

**Group by** — agrupa por `selecao` (campo de agrupamento) e calcula a agregação `Average` sobre `gols_marcados`. Colapsa as 144 linhas em 48 (uma por seleção).

**Sort rows (por `media_gols`, decrescente)** — ordena o resultado final do maior ataque para o menor. Esta é a ordenação de *apresentação* (diferente da primeira, que era técnica). Precisa vir depois do `Group by`, pois a coluna `media_gols` só existe após a agregação.

**Text file output** — grava o resultado agregado em `saida/media_gols_por_selecao.txt`.

### Principal aprendizado técnico

> O `Group by` depende de **linhas contíguas**. Ordenar antes de agregar não é opcional quando se agrupa por um campo — é o que garante que cada grupo seja fechado uma única vez. Este projeto usa **dois `Sort rows` com propósitos diferentes**: o primeiro por necessidade técnica (viabilizar a agregação), o segundo por necessidade de apresentação (rankear o resultado).

---

## 📈 Etapa 2 — Visualização no Tableau Public

A partir do CSV detalhado, foram construídas duas visualizações que contam histórias complementares:

### Gráfico 1 — Ranking de Ataques por Seleção
Gráfico de barras horizontais com a média de gols marcados por seleção, ordenado do maior para o menor, com cor em degradê reforçando a intensidade.

### Gráfico 2 — Ataque vs. Defesa por Seleção
Gráfico de dispersão (scatter) posicionando cada seleção pela média de gols marcados (eixo Y) e sofridos (eixo X). Revela o perfil de cada time:

- **Superior esquerdo:** dominantes (atacam muito, sofrem pouco)
- **Superior direito:** ofensivos mas vulneráveis
- **Inferior esquerdo:** defensivos com ataque modesto
- **Inferior direito:** frágeis nas duas pontas

> **Detalhe técnico da visualização:** no Tableau, o campo `Selecao` foi colocado em *Detalhe* (não em *Cor*) para gerar uma marca por seleção — o equivalente visual ao "group over" do ETL. As medidas foram configuradas como `AVG` (média), consistentes com o eixo e os rótulos.

🔗 **[Ver o dashboard interativo no Tableau Public]
(https://public.tableau.com/app/profile/tha.s.gonzaga/viz/Copa2026-Mdiadegols-fasedegrupos/Painel1#1)**

---

## 🏆 Principais resultados

O pódio dos ataques na fase de grupos (média de gols marcados por jogo):

| Posição | Seleção | Média | Gols em 3 jogos |
|---------|---------|-------|-----------------|
| 🥇 | Alemanha | 3,33 | 10 |
| 🥇 | Holanda | 3,33 | 10 |
| 🥇 | França | 3,33 | 10 |
| 4º | Argentina / Canadá / EUA / Noruega / Senegal | 2,67 | 8 |

### Insights que os números revelam

- **Melhor ataque ≠ campeão:** a Alemanha liderou o ranking ofensivo mas foi eliminada nas oitavas, enquanto a Espanha (campeã) teve média modesta de 1,67 gol.
- **Os dois extremos da Copa:** a **Espanha** não sofreu **nenhum gol** na fase de grupos (melhor defesa), enquanto o **Panamá** não marcou **nenhum gol** (pior ataque). Aparecem em cantos opostos do gráfico de dispersão.

---

## 📁 Estrutura do repositório

```
.
├── dados/
│   └── gols_copa2026.csv          # Dados brutos — a fonte
├── pipeline/
│   └── media_gols_copa.hpl        # O pipeline ETL do Apache Hop
├── saida/
│   └── media_gols_por_selecao.txt # Resultado agregado — saída do ETL
├── dashboard/
│   └── (prints do dashboard + link do Tableau Public)
└── README.md                      # Este arquivo
```

---

## 🚀 Como reproduzir

1. **Pré-requisitos:** [Apache Hop](https://hop.apache.org/) instalado.
2. Clone este repositório.
3. Abra o Apache Hop e configure a variável `${PROJECT_HOME}` apontando para a pasta do projeto.
4. Abra `pipeline/media_gols_copa.hpl` e execute (Run).
5. Crie a pasta `saida/` antes de rodar (o Hop não cria diretórios automaticamente).
6. Confira os contadores: o `Group by` deve devolver 48 linhas de saída, com 0 erros.
7. O resultado agregado aparecerá em `saida/media_gols_por_selecao.txt`.

Para a visualização: conecte o `gols_copa2026.csv` no [Tableau Public](https://public.tableau.com/) e reconstrua os gráficos conforme descrito na Etapa 2.

---

## 💡 O que este projeto demonstra

- **ETL na prática:** limpeza, ordenação e agregação de dados com uma ferramenta open-source de mercado.
- **Compreensão conceitual:** entender *por que* ordenar antes de agregar, e como o mesmo raciocínio de agregação se aplica tanto no ETL quanto na ferramenta de BI.
- **Ciclo completo de dados:** demonstrar que engenharia de dados não termina no dado limpo — ela serve a uma decisão, a uma visualização, a alguém que precisa enxergar.
- **Validação de qualidade:** conferir a integridade dos dados cruzando resultados calculados com fontes independentes.

---

## 👤 Autor

**Thaís Rodrigues Gonzaga**

*Dados referentes à fase de grupos da Copa do Mundo FIFA 2026.*
