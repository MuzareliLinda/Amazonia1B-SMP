# Guia das funções auxiliares

Referência dos dois notebooks públicos. São documentadas as funções definidas no próprio código, não todas as funções das bibliotecas importadas.

## Funções compartilhadas

| Função | Entradas | Operação e retorno |
|---|---|---|
| `processing_days` | `mindoy, maxdoy, minyear, maxyear` | Gera array de ano, dia do ano (DOY) e mês para cada data do intervalo inclusivo. |
| `bitget` | `arr, bit` | Extrai um bit (numeração a partir de 1) e retorna máscara booleana. |
| `latlon2rowcol` | `lat, lon, resap` | Converte coordenadas geográficas em índices globais EASE-Grid de 3, 9 ou 36 km. |
| `latlon2xy` | `lat, lon` | Projeta coordenadas geográficas em X e Y, em metros. |
| `xy2latlon` | `x, y` | Realiza a transformação inversa para latitude e longitude. |
| `require_files` | `file_map` | Verifica a existência dos arquivos auxiliares e interrompe a execução se faltarem arquivos. |
| `load_grid` | `path` | Lê e verifica os vetores unidimensionais `lat` e `lon` de um NetCDF. |
| `brazil_grid_window` | `lat, lon, margin=5, resolution=3` | Calcula a janela de índices globais que envolve o Brasil, com margem em pixels. |
| `crop_lonlat_variable` | `ds, var_name, row0, row1, col0, col1` | Recorta uma variável originalmente ordenada em longitude e latitude e retorna matriz em latitude e longitude. |
| `get_brazil_geometry` | Nenhuma | Obtém a geometria territorial brasileira utilizada no recorte. |
| `point_in_brazil` | `lon, lat` | Testa a localização dos pontos em relação à geometria brasileira. |
| `make_grid_country_mask` | `lat, lon` | Cria máscara espacial a partir dos centros das células da grade. |
| `save_product` | `data, lat, lon, resolution, year, doy` | Exporta a umidade do solo em NetCDF e PNG e retorna os caminhos dos produtos. |

**Nota de implementação:** `require_files`, `load_grid` e `save_product` são definidos duas vezes em cada notebook. A última definição é a efetivamente utilizada após a execução da célula. Algumas funções compartilhadas são mantidas no notebook NDVI mesmo sem participação direta na geração do mosaico.

## Funções específicas do NDVI

| Função | Entradas | Operação e retorno |
|---|---|---|
| `localizar_asset` | `nome` | Busca, sem distinção de maiúsculas/minúsculas, o asset no item STAC corrente; retorna seu endereço `href` ou `None`. |
| `ler_tile_rapido` | `item` | Lê NDVI, CLEAROB e TOTALOB em resolução reduzida, aplica controle de qualidade e reprojeta para 9 km. Retorna NDVI, fração válida, cobertura e índices locais do recorte, ou `None` se não houver interseção. |
| `gerar_ndvi_rapido` | `periodo` | Monta o mosaico do período, priorizando cobertura e fração válida nas sobreposições; aplica QC50, salva NetCDF e retorna caminho e lista de erros. |

## Funções específicas do AMZ1B

| Função | Entradas | Operação e retorno |
|---|---|---|
| `carregar_mascara_mapbiomas` | `ano` | Seleciona a banda anual, verifica classes 0 e 33 e retorna matriz, transformação afim, largura e altura. |
| `filtrar_agua_mapbiomas` | `lon, lat, dados, transform` | Localiza os pontos no raster e retorna máscara booleana que mantém somente pontos internos de classe 0. |
| `selecionar_ndvi_e3` | `ano, doy` | Associa a data às composições de janeiro ou julho de 2023 (dias 1–7); retorna matriz e período ou dois valores `None`. |
| `agregar_ndvi_36` | `ndvi9, mascara9` | Calcula a média de NDVI válido de 9 km por célula de 36 km, com pesos iguais; retorna média e contagem. |
| `media_segura_21` | `a` | Calcula média de valores válidos, com tratamento de ausência de dados. |
| `minimo_seguro_21` | `a` | Calcula mínimo com tratamento de ausência de dados. |
| `maximo_seguro_21` | `a` | Calcula máximo com tratamento de ausência de dados. |
| `percentual_21` | `n, total` | Calcula percentual com proteção contra denominador zero. |
| `aplicar_e3_21` | `e0, ndvi, coef` | Aplica a correção residual beta0 + beta1 × NDVI, verifica limites físicos sem clipping e retorna estimativas, correções, diferenças, flags e máscaras de validade. |
| `painel_sm` | `ds, titulo, nome` | Gera painel de seis mapas (E0, E0 comum e E3, a 9 e 36 km), exibe e salva a figura. |

## Dependências entre etapas

- Preparação espacial: `get_brazil_geometry` → `brazil_grid_window` → `crop_lonlat_variable` → `make_grid_country_mask`.
- NDVI: `localizar_asset` → `ler_tile_rapido` → `gerar_ndvi_rapido`.
- AMZ1B: seleção de datas, filtros, conversão espacial, geração E0, seleção/agregação NDVI, `aplicar_e3_21` e `painel_sm`.

A descrição é baseada na implementação dos notebooks, sem execução com os dados originais. Não inclui funções dos notebooks de validação.
