# Garimpando Dados Públicos de Dados


![Qualidade da coleta por fonte, dados simulados](imagem-qualidade.png)

Coleta de dados públicos da web, limpeza, padronização e cruzamento com outras fontes para responder perguntas que nenhuma fonte sozinha responde.

> Apenas dados públicos, respeitando os termos de uso dos sites. Nenhum dado interno de empresa.

## Problema

Preço, sortimento e presença dos concorrentes mudam toda semana. Sem coleta estruturada, a leitura de mercado vira achismo.

## Método

1. **Coleta** . scraping de páginas públicas com registro de data/hora e fonte
2. **Limpeza** . padronização de nomes de produto/marca, deduplicação e validação
3. **Cruzamento de fontes** . cruzamento com outras fontes externas para confirmar o sinal
4. **Análise** . SQL + dashboard com a leitura final e suas limitações declaradas

## Exemplo de consulta (qualidade da coleta)

```sql
SELECT
  fonte,
  DATE(coletado_em) AS dia,
  COUNT(*) AS registros,
  COUNT(DISTINCT produto) AS produtos_unicos,
  SUM(CASE WHEN preco IS NULL THEN 1 ELSE 0 END) / COUNT(*) AS pct_sem_preco
FROM coleta_publica_simulada
GROUP BY fonte, dia
ORDER BY dia DESC, fonte;
```

## O que este projeto demonstra

Web scraping · qualidade de dados · SQL · cruzamento de fontes de fontes · automação · leitura crítica de limitações
