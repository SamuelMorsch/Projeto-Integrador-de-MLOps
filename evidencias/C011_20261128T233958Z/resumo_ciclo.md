## Ciclo `C011_20261128T233958Z`
- **Gatilho:** `schedule` (run 46202621157)
- **data_version:** `v011_11cc438c1b` | lotes: 11 | linhas: 11000
- **Features eleitas (10):** `num__chamados_suporte_3m`, `cat__tipo_contrato_mensal`, `num__mensalidade`, `cat__tipo_contrato_bianual`, `num__chamados_por_ano`, `num__gasto_por_servico`, `num__tempo_contrato_meses`, `cat__plano_premium`, `num__uso_por_servico`, `num__uso_dados_gb`
- **CV (F1 macro):** A = 0.7243 | B = 0.7272 -> vencedor do ciclo: **modelo_B**
- **Teste:** vencedor = 0.7311 | vigente anterior = 0.7377
- **Decisão:** **MANTIDO**, melhora de -0.0066 < limiar 0.005; vigente preservado
- **Modelo vigente agora:** `C007_20261127T121405Z_random_forest`
- **Drift:** PSI máx. = 0.292 (`chamados_suporte_3m`) | atributos em alerta: 2 | ALERTA
