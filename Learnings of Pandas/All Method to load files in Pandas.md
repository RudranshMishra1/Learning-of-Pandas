# Pandas File Formats Reference

| Format | Extension | Method to Load in Pandas |
|----------|----------|----------|
| CSV | `.csv` | `pd.read_csv('file.csv')` |
| Excel | `.xls`, `.xlsx` | `pd.read_excel('file.xlsx')` |
| JSON | `.json` | `pd.read_json('file.json')` |
| Text | `.txt` | `pd.read_csv('file.txt', delimiter=' ')` |
| Parquet | `.parquet` | `pd.read_parquet('file.parquet')` |
| Feather | `.feather` | `pd.read_feather('file.feather')` |
| Pickle | `.pkl` | `pd.read_pickle('file.pkl')` |
| HTML | `.html` | `pd.read_html('file.html')` |
| XML | `.xml` | `pd.read_xml('file.xml')` |
| HDF5 | `.h5`, `.hdf5` | `pd.read_hdf('file.h5')` |
| SQL Database | `.db`, `.sqlite` | `pd.read_sql()` |
| Stata | `.dta` | `pd.read_stata('file.dta')` |
| SAS | `.sas7bdat` | `pd.read_sas('file.sas7bdat')` |
| SPSS | `.sav` | `pd.read_spss('file.sav')` |
| ORC | `.orc` | `pd.read_orc('file.orc')` |
| Clipboard | - | `pd.read_clipboard()` |

# Export Methods

| Format | Method |
|----------|----------|
| CSV | `df.to_csv()` |
| Excel | `df.to_excel()` |
| JSON | `df.to_json()` |
| HTML | `df.to_html()` |
| XML | `df.to_xml()` |
| Parquet | `df.to_parquet()` |
| Feather | `df.to_feather()` |
| Pickle | `df.to_pickle()` |
| SQL | `df.to_sql()` |