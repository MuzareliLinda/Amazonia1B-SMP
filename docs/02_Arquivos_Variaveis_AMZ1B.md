# Inventário de dados — AMZ1B E0 e E3

Notebook: `02_Processamento_AMZ1B_E0_E3.ipynb`. Exemplo de 1–7 de julho de 2023.

> Inventário baseado no código dos notebooks públicos. Os arquivos de dados não foram inspecionados; variáveis adicionais, atributos originais e unidades não declaradas precisam ser confirmados nos arquivos reais.

## Bases auxiliares de entrada (`dados/files/`)

| Arquivo | Variáveis lidas | Finalidade |
|---|---|---|
| `AMZ1B_EASEGrid3km.nc` | `lat`, `lon` | Coordenadas da grade de 3 km |
| `AMZ1B_EASEGrid9km.nc` | `lat`, `lon` | Coordenadas da grade de 9 km |
| `AMZ1B_EASEGrid36km.nc` | `lat`, `lon` | Coordenadas da grade de 36 km |
| `AMZ1B_water_fraction_v1.nc` | `water_fraction`, `lat`, `lon`, `dlat`, `dlon` | Fração de água, eixos e espaçamento angular |
| `AMZ1B_landcover_3km.nc` | `landcover` | Classes de cobertura do solo |
| `AMZ1B_cal_param_v1.nc` | `min_snr`, `slope`, `intercept`, `inc_ang_slope` | Limiar de SNR, coeficientes de calibração e correção angular |
| `AMZ1B_smap_minmax_v1.nc` | `smap_min`, `smap_max` | Limites de referência SMAP na grade de 9 km |

## Recortes intermediários (`dados/files_Brasil_AMZ1B/`)

| Arquivo | Conteúdo | Finalidade |
|---|---|---|
| `lat3.npy`, `lon3.npy`, `lat9.npy`, `lon9.npy`, `lat36.npy`, `lon36.npy` | Um vetor por arquivo | Coordenadas recortadas |
| `landcover3.npy` | `landcover` | Cobertura do solo a 3 km |
| `min_snr3.npy`, `slope3.npy`, `intercept3.npy` | Respectivamente `min_snr`, `slope`, `intercept` | Calibração a 3 km |
| `inc_ang_slope9.npy` | `inc_ang_slope` | Correção angular a 9 km |
| `smap_min9.npy`, `smap_max9.npy` | `smap_min`, `smap_max` | Limites SMAP a 9 km |
| `water_fraction_brasil.nc` | `water_fraction`, `lat`, `lon`, `dlat`, `dlon` | Máscara de água recortada |
| `manifest_brasil.json` | `domain`, `windows`, `water_shape`, `source_files`, `created` | Registro das janelas de recorte e procedência |

Os arquivos NPY contêm arrays únicos, sem variáveis internas nomeadas. Os dois notebooks também obtêm a geometria do Brasil pela rotina `get_brazil_geometry`.

## Entradas específicas

| Arquivo | Variáveis/campos | Finalidade |
|---|---|---|
| `dados/cygnss_ddm/2023/DOY/*.nc` | `power_analog`, `sp_rx_gain`, `rx_to_sp_range`, `tx_to_sp_range`, `gps_eirp`, `ddm_snr`, `sp_lat`, `sp_lon`, `quality_flags`, `sp_inc_angle` | Observações CYGNSS L1 |
| `dados/files/mapbiomas_water.tif` | Banda `annual_water_coverage_2023` | Máscara de água; classes aceitas 0 e 33; mantém 0 |
| `dados/NDVI_BDC/NDVI_BDC_Brasil_2023_Janeiro_EASEGrid9km_QC50_APROX.nc` | `ndvi`, `lat`, `lon` | NDVI de janeiro (carregado mesmo no exemplo de julho) |
| `dados/NDVI_BDC/NDVI_BDC_Brasil_2023_Julho_EASEGrid9km_QC50_APROX.nc` | `ndvi`, `lat`, `lon` | NDVI de julho |
| `coeficientes_E3_9km_2023_Janeiro_DEFINITIVO.json` | `beta0`, `beta1`, `n_pares`, `n_dias`, `ndvi_min_treino`, `ndvi_max_treino`, `ndvi_p05_treino`, `ndvi_p95_treino` | Coeficientes fixos E3 a 9 km |
| `coeficientes_E3_36km_2023_Janeiro_DEFINITIVO.json` | Mesmos campos | Coeficientes fixos E3 a 36 km |

### Variáveis CYGNSS

| Variável | Dimensões esperadas | Significado |
|---|---|---|
| `power_analog` | sample, ddm, delay, doppler | Potência da DDM |
| `sp_rx_gain` | sample, ddm | Ganho da antena receptora no ponto especular |
| `rx_to_sp_range` | sample, ddm | Distância receptor–ponto especular |
| `tx_to_sp_range` | sample, ddm | Distância transmissor–ponto especular |
| `gps_eirp` | sample, ddm | Potência isotrópica efetiva irradiada GPS |
| `ddm_snr` | sample, ddm | Relação sinal-ruído |
| `sp_lat` | sample, ddm | Latitude do ponto especular |
| `sp_lon` | sample, ddm | Longitude do ponto especular |
| `quality_flags` | sample, ddm | Indicadores de qualidade em bits |
| `sp_inc_angle` | sample, ddm | Ângulo de incidência |

## Produtos intermediários e finais

| Arquivo (padrão) | Variáveis | Finalidade |
|---|---|---|
| `AMZ1B_Brasil_SMC_{res}km_{ano}_{doy}.nc` | `soil_moisture`, `lat`, `lon` | E0 diário; resolução no nome com dois dígitos |
| `AMZ1B_NDVI_E3_{ano}_{doy}.nc` | `sm_e0_9km`, `sm_e0_36km`, `ndvi_9km`, `ndvi_36km`, `ndvi_count_36km`, `lat9`, `lon9`, `lat36`, `lon36` | Integração E0 e NDVI |
| `AMZ1B_E3_Definitivo_{ano}_{doy}.nc` | Variáveis da tabela abaixo e coordenadas `lat9`, `lon9`, `lat36`, `lon36` | Produto diário definitivo |
| `AMZ1B_composicao_semanal.nc` | `sm_e0_{r}km`, `sm_e0_comum_{r}km`, `sm_e3_{r}km`, `delta_e3_e0_{r}km`, e `n_dias_` seguido de cada nome anterior; coordenadas espaciais | Média semanal e número de dias válidos por célula |
| PNGs diários e semanal | Não possuem variáveis científicas internas | Representações gráficas |

### Dicionário do produto E3

`{r}` representa 9 ou 36; cada variável tem dimensões `(lat9, lon9)` ou `(lat36, lon36)`, conforme a resolução.

| Variável | Unidade | Significado |
|---|---|---|
| `sm_e0_{r}km` | m³/m³ | Estimativa original |
| `sm_e0_comum_{r}km` | m³/m³ | E0 no suporte válido final de E3 |
| `sm_e3_{r}km` | m³/m³ | Estimativa corrigida aprovada |
| `sm_e3_bruto_{r}km` | m³/m³ | Estimativa corrigida antes do filtro físico |
| `ndvi_{r}km` | 1 | NDVI |
| `correcao_e3_{r}km` | m³/m³ | beta0 + beta1 × NDVI |
| `delta_e3_e0_{r}km` | m³/m³ | E3 − E0 no suporte final |
| `flag_extrapolacao_ndvi_{r}km` | 1 | Posição em relação ao mínimo/máximo de treinamento |
| `flag_faixa_central_ndvi_{r}km` | 1 | Posição em relação aos percentis 5 e 95 |
| `flag_limite_fisico_{r}km` | 1 | Resultado do controle de limites físicos |
| `ndvi_count_36km` | contagem | Número de células NDVI de 9 km agregadas |

A correção não aplica clipping: valores fora de 0–1 são descartados do E3 final. A composição semanal não preenche lacunas.

## Tabelas de acompanhamento

| Registro no código | Campos |
|---|---|
| `registros` | `data`, `doy`, `pasta_existe`, `n_arquivos`, `n_validos`, `n_invalidos`, `n_satelites_identificados`, `satelites`, `tamanho_total_mb` |
| `registros_arquivos` | `data`, `doy`, `arquivo`, `satelite`, `tamanho_mb`, `n_amostras`, `status`, `erro` |
| `registros_coef_21` | `resolucao_km`, `beta0`, `beta1`, `n_pares_treino`, `n_dias_treino`, `ndvi_min`, `ndvi_max`, `ndvi_p05`, `ndvi_p95`, `arquivo_origem` |
| `registro` | `ano`, `doy`, `data`, `resolucao_km`, `n_e0_valido`, `n_aplicacao_e3`, `n_e3_final`, `n_e0_sem_ndvi`, `cobertura_potencial_pct`, `cobertura_e3_pct`, `n_dentro_treino`, `n_abaixo_treino`, `n_acima_treino`, `n_extrapolacao`, `extrapolacao_pct`, `n_fora_faixa_central`, `fora_faixa_central_pct`, `n_fora_limite`, `fora_limite_pct`, `ndvi_medio`, `ndvi_min`, `ndvi_max`, `e0_media_total`, `e0_media_candidata`, `e0_media_comum`, `e3_media_bruta`, `e3_media`, `correcao_media_bruta`, `delta_medio`, `delta_absoluto_medio`, `delta_min`, `delta_max`, `n_correcao_positiva`, `n_correcao_negativa`, `n_correcao_zero` |

Arquivos CSV gerados: `disponibilidade_CYGNSS_Julho_2023.csv`, `diagnostico_arquivos_CYGNSS_Julho_2023.csv`, `diagnostico_preliminar_NDVI_Julho_2023.csv`, `coeficientes_fixos_utilizados_Julho.csv`, `estatisticas_diarias_E3_Definitivo_Julho_2023.csv`.
