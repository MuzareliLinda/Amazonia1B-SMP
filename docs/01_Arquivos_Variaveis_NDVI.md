# Inventário de dados — preparação do NDVI BDC

Notebook: `01_Preparacao_NDVI_BDC.ipynb`. Janeiro e julho de 2023, EASE-Grid 9 km.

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

As bases de calibração, água e cobertura são exigidas pelo bloco compartilhado de preparação, embora não sejam todas utilizadas diretamente no cálculo do mosaico NDVI.

## Entradas remotas BDC/INPE — S2-16D-2

| Arquivo/asset | Variável ou campo | Descrição |
|---|---|---|
| COG `NDVI` | Banda 1 | NDVI bruto; fator de escala 0,0001 |
| COG `CLEAROB` | Banda 1 | Número de observações claras |
| COG `TOTALOB` | Banda 1 | Número total de observações |
| Resposta STAC (JSON) | `features`, `id`, `assets`, `href`, `properties`, `start_datetime`, `end_datetime`, `links`, `rel`, `method`, `body` | Localização dos tiles, datas e paginação |

## Produtos (`dados/NDVI_BDC/`)

| Arquivo | Variáveis/colunas | Descrição |
|---|---|---|
| `catalogo_BDC_Brasil_Jan_Jul_2023.csv` | `periodo`, `id`, `tile`, `inicio`, `fim`, `ndvi_url`, `clearob_url`, `totalob_url`, `data_id` | Catálogo dos tiles e URLs; separador `;` |
| `NDVI_BDC_Brasil_2023_Janeiro_EASEGrid9km_QC50_APROX.nc` | `ndvi`, `valid_fraction`, `spatial_coverage`, `tile_count`, `lat`, `lon` | Mosaico de janeiro |
| `NDVI_BDC_Brasil_2023_Julho_EASEGrid9km_QC50_APROX.nc` | Mesmas variáveis | Mosaico de julho |

| Variável NetCDF | Dimensões | Significado |
|---|---|---|
| `ndvi` | lat, lon | Índice adimensional entre -1 e 1; NaN nas células rejeitadas |
| `valid_fraction` | lat, lon | Fração de amostras válidas (0–1) |
| `spatial_coverage` | lat, lon | Cobertura geométrica (0–1) |
| `tile_count` | lat, lon | Contagem de tiles elegíveis |
| `lat`, `lon` | lat / lon | Coordenadas em graus |

O QC50 exige fração válida e cobertura geométrica de pelo menos 0,5. A leitura reduzida anterior à agregação torna o produto aproximado. O modo de teste substitui `Brasil` por `TESTE` no nome do produto.
