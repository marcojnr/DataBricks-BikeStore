# Projeto Databricks - Arquitetura Medallion

## Objetivo

Este projeto tem como objetivo realizar a ingestão, tratamento e disponibilização de dados utilizando a arquitetura Medallion no Databricks.

## Arquitetura

### Bronze

Camada responsável pela ingestão dos dados brutos.

**Características:**
- Dados recebidos sem transformações.
- Preservação do histórico original.
- Fonte para as demais camadas.

**Exemplos:**
- Arquivos CSV
- JSON
- Dados de APIs
- Bases transacionais

---

### Silver

Camada responsável pelo tratamento e padronização dos dados.

**Principais atividades:**
- Limpeza de dados
- Remoção de duplicidades
- Tratamento de valores nulos
- Padronização de tipos
- Aplicação de regras de negócio

**Resultado:**
- Dados confiáveis e prontos para consumo analítico.

---

### Gold

Camada responsável pela disponibilização dos dados para negócio.

**Principais atividades:**
- Agregações
- Métricas de negócio
- Indicadores (KPIs)
- Modelagem para dashboards e relatórios

**Consumidores:**
- Power BI
- Tableau
- Databricks SQL
- Times de negócio

---


## Fluxo de Dados

```text
Fonte de Dados
      │
      ▼
    Bronze
      │
      ▼
    Silver
      │
      ▼
     Gold
      │
      ▼
 Relatórios e Dashboards
```

## Tecnologias

- Databricks
- Apache Spark
- Delta Lake
- Unity Catalog
- Python
- SQL

## Boas Práticas

- Manter dados brutos apenas na Bronze.
- Aplicar transformações somente na Silver.
- Disponibilizar métricas e visões de negócio na Gold.
- Utilizar tabelas Delta para garantir performance e governança.
- Documentar regras de negócio aplicadas nas transformações.

## Autor

Projeto desenvolvido para estudos e implementação de pipelines de dados utilizando Databricks e arquitetura Medallion.