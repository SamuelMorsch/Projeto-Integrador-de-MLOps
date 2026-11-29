## Ciclo `C012_20261129T072347Z`
- **Gatilho:** `schedule` (run 46237735506)
- **data_version:** `v012_80b830606a` | lotes: 12 | linhas: 11800
- **Features eleitas (10):** `num__chamados_suporte_3m`, `cat__tipo_contrato_mensal`, `num__mensalidade`, `num__tempo_contrato_meses`, `num__chamados_por_ano`, `num__gasto_por_servico`, `cat__tipo_contrato_bianual`, `num__satisfacao`, `cat__plano_premium`, `num__uso_dados_gb`
- **CV (F1 macro):** A = 0.7273 | B = 0.7275 -> vencedor do ciclo: **modelo_A**
- **Teste:** vencedor = 0.7391 | vigente anterior = 0.7429
- **Decisão:** **MANTIDO**, melhora de -0.0038 < limiar 0.005; vigente preservado
- **Modelo vigente agora:** `C007_20261127T121405Z_random_forest`
- **Drift:** PSI máx. = 0.314 (`mensalidade`) | atributos em alerta: 2 | ALERTA
