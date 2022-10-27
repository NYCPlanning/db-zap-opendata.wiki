There is additional processing done to the two open datasets. The processing is done in `visible_projects.py` and `recode_id.py`.

### Rename fields
This is done in SQL queries executed by a sqlalchemy engine

### Recode fields with integer representation
The CRM saves string values in some columns as integers. To get data usable for public consumption these integer values must be re-coded back a to human readable string. There are two kinds of columns that have integer representations: categorical and identifier. 

The categorical columns are easier to recode because there is a consistent set of values these columns can take on. For example project status can only ever be "In Public Review", "Completed", etc. There are two crosswalks to recode these columns, each of which can be accessed from a stable URL. These crosswalks are downloaded in the `get_metadata` method in `visible_projects.py`.

The crosswalks for "id" based integer representations are more complex as new values can be added. For example the field `primary_applicant` will see a new value after an applicant's first project is added to the portal. The CRM doesn't make the crosswalks for these fields available from a single link. Instead you look up the human-readable string values for a *single project* at a time. Our process involves iterating through all public records and pulling the relevant info from the crosswalk specific to that record.
