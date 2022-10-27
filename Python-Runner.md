The downloading and processing of the data is done in `src/runner.py`. The `Runner` class in instantiated once for each dataset. 

All data from the CRM is pulled on each run. The data is originally written as a set of JSON files in the `download` method. These JSON files are sent to pandas dataframes and then a POSTGres table in the `combine` method. Finally data is cached as a .csv in the `export` method. 

