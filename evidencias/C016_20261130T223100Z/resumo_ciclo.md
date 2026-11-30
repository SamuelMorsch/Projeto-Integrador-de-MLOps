## Ciclo `C016_20261130T223100Z`
- **Gatilho:** `schedule` (run 46527685070)
- **data_version:** `v013_6b5c5beccf` | lotes: 13 | linhas: 12600
- **Features eleitas (9):** `num__chamados_suporte_3m`, `num__mensalidade`, `cat__tipo_contrato_mensal`, `num__tempo_contrato_meses`, `cat__tipo_contrato_bianual`, `num__chamados_por_ano`, `num__gasto_por_servico`, `cat__plano_premium`, `num__uso_por_servico`
- **CV (F1 macro):** A = 0.7319 | B = 0.7345 -> vencedor do ciclo: **modelo_B**
- **Teste:** vencedor = 0.7470 | vigente anterior = 0.7451
- **Decisão:** **MANTIDO**, melhora de 0.0019 < limiar 0.005; vigente preservado
- **Modelo vigente agora:** `C007_20261127T121405Z_random_forest`
- **Drift:** não avaliado (sem dados novos neste ciclo)
