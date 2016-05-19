# Data Processing Engine REST API

This is the reference document for the REST API and resources provided by Data Processing Engine (DPE).

API endpoint is located at http://data.socialhistory.org/api

## Available Methods

### Geofilter

http://data.sandbox.socialhistoryservices.org/api/geofilter

Returns list of all countries from geocoder

Example:

http://data.sandbox.socialhistoryservices.org/api/geofilter?after=1900&before=2013&selected=14002&classification=modern

Returns available countries from 1900 untill 2013 for indicator with ID 14002 in the modern classification

### Indicators

http://data.socialhistory.org/api/indicators

Returns list of all indicators with topics

### Datasets

https://data.socialhistory.org/api/datasets?handle={handle}

Returns specific indicator data with specified handle or panel,

Examples:

https://data.socialhistory.org/api/datasets?handle=Panel[%27hdl:10622/0PCZX5%27]

### Data download

http://data.socialhistory.org/api/download?&pid={handle}&type[0]={classification}

Example:

http://data.socialhistory.org/api/download?&pid=hdl:10622/SO62N5&type[0]=modern

### Table data

http://data.sandbox.socialhistoryservices.org/api/tabledata?handle={handle}&ctrlist={ctrlist}

Returns data points for selected indicators and countries in tabular form

Example:

http://data.sandbox.socialhistoryservices.org/api/tabledata?handle=hdl:10622/SO62N5&ctrlist=2,5,8,9,1512,726,1523

### Data API

http://data.sandbox.socialhistoryservices.org/api/dataapi?handle={handle}&year={year}

Returns data points with colors and ranges for specified handle and year.

Example:

http://data.sandbox.socialhistoryservices.org/api/dataapi?handle=hdl:10622/DTVESW&year=2000

### Dataverse API

http://data.sandbox.socialhistoryservices.org/api/dataverse?q={q}

Returns list of indicators with metadata from Dataverse

Example:

http://data.sandbox.socialhistoryservices.org/api/dataverse?q=gdp

### Dataset API

http://data.sandbox.socialhistoryservices.org/api/datasets?handle={handle}

Returns original dataset in JSON form

Example:

http://data.sandbox.socialhistoryservices.org/api/datasets?handle=Panel[%27hdl:10622/0PCZX5%27]

### Collabs API

http://data.socialhistory.org/api/collabs?project={projectname}

Returns all metadata and selections for specific project

Example:

http://data.socialhistory.org/api/collabs?project=laborrelations

### Search API

http://dpe.sandbox.socialhistoryservices.org/api/search?q={q}

Returns all indicators with descriptions found on full text search query

Example:

http://dpe.sandbox.socialhistoryservices.org/api/search?q=gdp