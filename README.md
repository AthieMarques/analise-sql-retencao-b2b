# Análise de Receita (MRR), Suporte e Retenção B2B com SQL

Projeto prático de modelagem relacional e análise de dados em ambiente **Python + SQLite (Google Colab)**, simulando uma operação B2B/SaaS para responder a perguntas estratégicas de faturamento recorrente, eficiência de suporte e prevenção de cancelamentos (*churn*).

## Estrutura do Banco de Dados

O modelo relacional foi estruturado em 3 entidades normalizadas com chaves primárias (`PK`) e estrangeiras (`FK`):

* **`clientes`**: Dados cadastrais das empresas (`id_cliente`, `nome_empresa`, `segmento`, `porte`, `data_cadastro`).
* **`assinaturas`**: Histórico financeiro e status contratual (`id_assinatura`, `id_cliente`, `plano`, `valor_mensal`, `status`, `motivo_cancelamento`, `data_inicio`, `data_fim`).
* **`chamados_suporte`**: Registro operacional de tickets (`id_chamado`, `id_cliente`, `categoria`, `prioridade`, `status_chamado`, `data_abertura`).

## Consultas e Competências Aplicadas

O notebook [`analise_retencao_b2b.ipynb`](./analise_retencao_b2b.ipynb) apresenta 6 consultas progressivas (do nível básico ao intermediário):

1. **Mapeamento de Inatividade e Inadimplência:** Filtros condicionais (`WHERE`, `!=`, `IN`) e ordenação (`ORDER BY`).
2. **Receita Mensal Recorrente (MRR) por Plano:** Funções de agregação (`COUNT`, `SUM`) e agrupamento (`GROUP BY`).
3. **Fila de Chamados Pendentes:** Cruzamento relacional direto (`JOIN` / `INNER JOIN`) e priorização cronológica.
4. **Correlação entre Suporte e Churn:** Cruzamento de 3 tabelas e filtragem pós-agregação (`HAVING`).
5. **Monitoramento Preventivo de Adoção:** Preservação de registros sem correspondência (`LEFT JOIN`), tratamento de valores nulos (`COUNT` de coluna específica) e lógica condicional (`CASE WHEN`).
6. **Ranking de Faturamento por Segmento:** Uso de *Common Table Expressions* (`CTE / WITH`) e *Window Functions* (`RANK() OVER (PARTITION BY ...)`).

