# Amazonia1B-SMP

AMZ1B — Geração de umidade do solo
Processamento CYGNSS e correção residual por NDVI BDC/INPE (E0 e E3), em 9 e 36 km. Exemplo de aplicação: 1–7 de julho de 2023, com coeficientes fixos de janeiro de 2023. Não inclui notebooks de validação nem ajuste dos coeficientes.

*Execução no Google Colab*
1. Copie a estrutura do projeto para o Google Drive, por exemplo MyDrive/AMZ1B.
2. Preencha as pastas de entrada abaixo. Ajuste PROJECT_ROOT em ambos os notebooks.
3. Execute notebooks/01_Preparacao_NDVI_BDC.ipynb para gerar os mosaicos de janeiro e julho.
4. Execute notebooks/02_Processamento_AMZ1B_E0_E3.ipynb em ordem.
5. Salve os notebooks com as saídas exibidas antes de publicar no GitHub.

*Dados necessários (pasta "dados")*
- dados/files/: AMZ1B_EASEGrid3km.nc, AMZ1B_EASEGrid9km.nc, AMZ1B_EASEGrid36km.nc, AMZ1B_water_fraction_v1.nc, AMZ1B_landcover_3km.nc, AMZ1B_cal_param_v1.nc, AMZ1B_smap_minmax_v1.nc, mapbiomas_water.tif.
- dados/cygnss_ddm/2023/182/ até 188/: arquivos CYGNSS NetCDF diários (preserve a convenção de diretórios do código).
- dados/NDVI_BDC/: catálogo e mosaicos produzidos pelo notebook 01 (BDC S2-16D-2).
- output/AMZ1B_Brasil/E3/calibracao_definitiva/Coeficientes/: JSON originais coeficientes_E3_9km_2023_Janeiro_DEFINITIVO.json e coeficientes_E3_36km_2023_Janeiro_DEFINITIVO.json. Os arquivos devem incluir os limites e percentis de NDVI do treinamento, além dos coeficientes e contagens.

*Resultados*

NetCDF diários E0 e E3, painéis diários e composição semanal em output/AMZ1B_Brasil/E3/produtos_definitivos/2023_Julho/Visualizacao/. A composição usa média dos dias válidos por célula e registra a contagem de dias. E0 completo e E0 no suporte comum de E3 são apresentados separadamente.
