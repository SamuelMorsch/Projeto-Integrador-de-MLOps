### Alerta de drift de dados

O lote incorporado no ciclo `C012_20261129T072347Z` (`v012_80b830606a`) mudou em relação ao histórico.

- PSI máximo: **0.314** em `mensalidade`
- Atributos em alerta (PSI >= limite): mensalidade, chamados_suporte_3m
- Taxa de churn: histórico 34.2% -> lote novo 57.6%

Relatório completo: `evidencias/C012_20261129T072347Z/drift_report.csv`. O pipeline retreinou e aplicou a regra de promoção normalmente; verifique se o vigente continua adequado.
