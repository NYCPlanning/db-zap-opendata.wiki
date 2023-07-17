## Overview

This repo is used to build MapZAP, a dataset of ZAP project records with spatial data.

A ZAP project has a geometry assigned to it from either of two sources:

- Based on the ULURP numbers in a ZAP Project, a geometry from the internal version of the Zoning Map Amendment represents the project
- Based on the BBLs in a ZAP project when it was referred for review (Project certified referred year), a version of PLUTO from that year is chosen and used to find and aggregate BBL geometries to represent the project.

### Data sources

- ZAP Projects
- ZAP Project BBLs
- MapPLUTO (versions from 2002 - 2022)

> Note: All source data is in BigQuery as a result of the ZAP Open Data export workflows in this repo


## Data flow diagram
```mermaid
%%{ init: { 'flowchart': { 'curve': 'curveMonotoneY' } } }%%
flowchart TB
%% source data
src_projects[("ZAP Projects\n(1975 - 2022)")]
src_project_bbls[("ZAP Project BBLs\n(1975 - 2022)")]
src_pluto_years(PLUTO versions\nby year)
src_MapPLUTO[("MapPLUTO\n(2002 - 2022)")]

%% intermediate data
projects("ZAP Projects")
projects_details("ZAP Project\nDetails")
project_bbls("ZAP Project BBLs")
project_info_bbls("ZAP Project BBLs")
pluto_geo("BBL geographies")
project_bbl_geo("Project BBLs\ngeography")

%% final data
project_geo("MapZAP")

%% 
src_pluto_years --> projects
src_projects ---> projects

src_project_bbls ---> project_bbls

src_MapPLUTO ---> pluto_geo

%% 
projects --> project_info_bbls
projects --> projects_details
project_bbls --> project_info_bbls

%% 
project_info_bbls --> project_bbl_geo
pluto_geo ---> project_bbl_geo

%% 
projects_details --> project_geo
project_bbl_geo --> project_geo
```


### Build process (locally only)

1. Clone the repo and create `.devcontainer/.env`

2. Open the repo in the defined dev container in VS code

3. Run the following dbt commands to build BigQuery dataset named `dbt_mapzap_dev_YOUR_DBT_USER`

    ```bash
    dbt debug
    dbt deps
    dbt seed --full-refresh
    dbt run
    dbt test
    ```

    > Note: Use of dbt requires a personal keyfile at `.dbt/bigquery-dbt-dev-keyfile.json`. This can be generated and shared by a Google Cloud Platform admin.

4. Review outputs in BigQuery and export as CSV to Google Cloud Storage
