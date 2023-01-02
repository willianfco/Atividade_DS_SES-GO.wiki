O código `tableau_datasets.py` foi desenvolvido para criar bases de dados que serão usadas em análises de distribuição de leitos municipais por ano e em outras análises interativas usando a ferramenta Tableau Public. 

O código lê vários arquivos CSV com os dados de leitos e os junta em um único conjunto de dados. Em seguida, o código seleciona algumas variáveis e trata os tipos dessas variáveis, adiciona informações sobre a região de saúde de cada município usando um arquivo Excel com os dados consolidados da Agência Nacional de Saúde Suplementar e agrupa os dados populacionais para diferentes anos, tratando a variável `CODUFMUN` para o mesmo formato da base de leitos. Por fim, o código salva esse conjunto de dados em um arquivo CSV para uso no Tableau Public.

Para usar este código, é necessário ter os arquivos CSV com os dados de leitos, o arquivo Excel com os dados da Agência Nacional de Saúde Suplementar, e os arquivos CSV com os dados anuais sobre população estadual, armazenados na pasta 'data' e 'data_pop'. Além disso, é preciso ter o módulo Pandas instalado. Para executar o código, basta rodá-lo em um interpretador de Python. 

O conjunto de dados para análises de distribuição regional de leitos de COVID-19 será salvo na pasta 'tableau_datasets' com o nome 'tableau_dataset_leitos_cov.csv'

O conjunto de dados para análises de distribuição regional de leitos de UTI Geral será salvo na pasta 'tableau_datasets' com o nome 'tableau_dataset_leitos_ger.csv'

O conjunto de dados que contém as informações populacionais dos municipios de Goiás também será salvo na pasta 'tableau_datasets' com o nome 'tableau_popmun.csv'