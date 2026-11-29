### Alerta de drift de dados

O lote incorporado no ciclo `C013_20261129T174816Z` (`v013_6b5c5beccf`) mudou em relação ao histórico.

- PSI máximo: **0.296** em `mensalidade`
- Atributos em alerta (PSI >= limite): mensalidade, chamados_suporte_3m
- Taxa de churn: histórico 35.8% -> lote novo 59.5%

Relatório completo: `evidencias/C013_20261129T174816Z/drift_report.csv`. O pipeline retreinou e aplicou a regra de promoção normalmente; verifique se o vigente continua adequado.
