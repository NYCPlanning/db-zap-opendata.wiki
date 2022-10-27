Welcome to the db-zap-opendata wiki!
This pipeline downloads data from the backend of the [NYC Zoning Access Portal](https://zap.planning.nyc.gov/projects), processes it, and does two exports. The first export sends all records to data library and big query. The second export is just publicly available records to be sent to open data. 

There are 7 datasets pulled from the CRM: `dcp_projectactions`, `dcp_projectmilestones`, `dcp_projectactionbbls`, `dcp_communityboarddispositions`, `dcp_dcprojectteams`, `dcp_projects`, and `dcp_projectbbls`. All publicly available records come from a subset of a `dcp_projects` and `dcp_projectbbls`. 

