# 🎬 Movie Reviews Analysis

> Pipeline de engenharia de dados e análise de sentimento de reviews de filmes, construído no **Databricks** com Python e PySpark.

---

## 📌 Visão Geral

Este projeto implementa um pipeline completo de dados que:

1. **Consome** dados de reviews de filmes via API externa usando Python
2. **Transforma** e integra os dados por meio de joins entre diferentes datasets
3. **Analisa** o sentimento dos comentários dos usuários (positivo, negativo, neutro)
4. **Entrega** um painel analítico com insights sobre as avaliações de filmes

---

## 🗂️ Estrutura do Repositório

```
movie_reviews_analysis/
│
├── api_br_movies.ipynb              # Ingestão de dados da API de filmes brasileiros
├── br_sl_movies.ipynb               # Transformação e junção (Silver layer)
├── sl_gl_movies.ipynb               # Enriquecimento e análise de sentimento (Gold layer)
└── movies_reviews_query.dbquery.ipynb  # Referência SQL: lógica equivalente para uso com Databricks SQL Warehouse
```

---

## 🏗️ Arquitetura do Pipeline

![Pipeline de dados](docs/pipeline_diagram.svg)

> 💡 **Referência SQL:** O arquivo `movies_reviews_query.dbquery.ipynb` demonstra como reproduzir a mesma lógica do pipeline usando SQL no **Databricks SQL Warehouse**, caso prefira essa abordagem.

---

## ⚙️ Tecnologias Utilizadas

| Tecnologia | Finalidade |
|---|---|
| **Databricks** | Plataforma de processamento e orquestração |
| **Python** | Consumo da API e manipulação de dados |
| **PySpark** | Transformações em escala (joins, agregações) |
| **Delta Lake** | Armazenamento em camadas (Bronze/Silver/Gold) |
| **SQL (Databricks Warehouse)** | Consultas analíticas alternativas (referência) |

---

## 🚀 Como Executar

1. **Pré-requisito:** Acesso a um workspace Databricks com cluster configurado.

2. Clone o repositório ou importe os notebooks diretamente no Databricks:
   ```bash
   git clone https://github.com/Alexandre-Cesar/movie_reviews_analysis.git
   ```

3. Execute os notebooks **na ordem abaixo**:
   ```
   1. api_br_movies.ipynb   → Ingestão da API
   2. br_sl_movies.ipynb    → Transformação e joins
   3. sl_gl_movies.ipynb    → Análise de sentimento e painel
   ```

> O notebook `movies_reviews_query.dbquery.ipynb` é **opcional** — use-o apenas se quiser consultar os dados via SQL Warehouse.

---

## 📊 Saída Esperada

Ao final do pipeline, o painel analítico apresenta:

- Distribuição de sentimentos por filme (positivo / negativo / neutro)
- Filmes com melhor e pior avaliação geral
- Tendências de sentimento ao longo do tempo
- Palavras e temas mais recorrentes nos comentários

---

## ⚙️ Atualização Contínua — Databricks Job

O pipeline é orquestrado por um **Databricks Job** que encadeia os três notebooks em sequência, garantindo que os dados sejam sempre atualizados de forma automatizada.

![Databricks Job](docs/job_diagram.svg)

Cada tarefa roda em modo **Serverless**, sem necessidade de gerenciar clusters manualmente. O job pode ser agendado por horário ou acionado via trigger conforme a necessidade.

---

## 📬 Contato

Desenvolvido por [Alexandre Cesar](https://github.com/Alexandre-Cesar).