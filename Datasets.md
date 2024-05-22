## clientes.csv

Consiste en un archivo CSV con valores separados con comas.

| Dataset | Archivo      | Columnas | Filas |
|---------|--------------|----------|-------|
| csv     | clientes.csv | 6        | 1507  |


```
#Cargar archivo csv:
cli_df = pd.read_csv('clientes.csv')
cli_df.info()

RangeIndex: 1507 entries, 0 to 1506
Data columns (total 6 columns):
 #   Column              Non-Null Count  Dtype 
---  ------              --------------  ----- 
 0   nit                 1507 non-null   int64 
 1   nombre              1507 non-null   object
 2   desc_ciiu_division  1507 non-null   object
 3   desc_ciuu_grupo     1507 non-null   object
 4   desc_ciiuu_clase    1507 non-null   object
 5   subsec              1507 non-null   object
dtypes: int64(1), object(5)
memory usage: 70.8+ KB
```

## MySQL    ![mysql](https://img.shields.io/badge/MySQL-005C84?style=for-the-badge&logo=mysql&logoColor=white)

Consiste en una base de datos MySQL. Para este trabajo se utiliza la siguiente tabla.


| Dataset | BDD              | Tabla             | Campos | Registros |
|---------|------------------|-------------------|--------|-----------|
| MySQL   | u830706108_ia_g8 | clientes_noticias | 5      | 54.709     |

```
#Lectura de base de datos mysql
# Crear  URI de conexión hacia MySQL
uri = "mysql+pymysql://u830706108_ia_g8:2024IA_g8*.*@193.203.166.22:3306/u830706108_ia_g8"
 
# Crear uri a SQLAlchemy
sql_engine = create_engine(uri)

# Senetencia SQL para consultar la data
sql = "SELECT * FROM clientes_noticias"

# Cargar los datos en un DataFrame utilizando SQLAlchemy
not_df = pd.read_sql(sql, sql_engine)

# Cerrar conexion hacia el uri
sql_engine.dispose()

not_df.info()

<class 'pandas.core.frame.DataFrame'>
RangeIndex: 54709 entries, 0 to 54708
Data columns (total 5 columns):
 #   Column             Non-Null Count  Dtype         
---  ------             --------------  -----         
 0   nit                54709 non-null  object        
 1   news_id            54709 non-null  object        
 2   news_url_absolute  54709 non-null  object        
 3   news_init_date     54709 non-null  datetime64[ns]
 4   news_final_date    54709 non-null  datetime64[ns]
dtypes: datetime64[ns](2), object(3)
memory usage: 2.1+ MB
```