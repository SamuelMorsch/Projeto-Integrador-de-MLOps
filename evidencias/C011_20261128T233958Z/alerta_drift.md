### Alerta de drift de dados

O lote incorporado no ciclo `C011_20261128T233958Z` (`v011_11cc438c1b`) mudou em relação ao histórico.

- PSI máximo: **0.292** em `chamados_suporte_3m`
- Atributos em alerta (PSI >= limite): chamados_suporte_3m, mensalidade
- Taxa de churn: histórico 32.6% -> lote novo 53.9%

Relatório completo: `evidencias/C011_20261128T233958Z/drift_report.csv`. O pipeline retreinou e aplicou a regra de promoção normalmente; verifique se o vigente continua adequado.
