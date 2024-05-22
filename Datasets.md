
# clientes.csv

Consiste en un archivo CSV con valores separados con comas.

Columnas: 6
Registros: 1507

```
#Cargar archivo csv:
cli_df = pd.read_csv('clientes.csv')
cli_df.info()
```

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