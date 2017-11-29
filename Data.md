Most data in GUODA is stored as [Apache Parquet](https://parquet.apache.org/) files on our HDFS file system. The parquet file format stores data similar to data frames from Python or R programming. They are a single tabular data structure however each column can contain both simple and complex structure such as numbers, strings, dates, lists, dictionaries, and structs. This data storage format has data types unlike CSV files so parsed dates and numbers can be manipulated immediately after loading.

Parquet files are built from several sources. For iDigBio, the data is read directly from the Elastic Search indexes that power the portal and API because GUODA and iDigBio happen to be hosted in the same data center. For many other data sets, Darwin Core archives are downloaded regularly and converted into parquets.

The code for collecting and formatting some data sets is in the [guoda-datasets](https://github.com/bio-guoda/guoda-datasets) repository. You can view the status of data set download operations on the [GUODA Jenkins server](http://archive.guoda.bio/).

## Current data sources

(Not complete)

1. Biodiversity Heritage Library
1. GBIF
1. iDigBio
1. iNaturalist
1. NEON
1. Reef Life Survey
1. eMammal
1. Maryland Department of Natural Resources (Freshwater Fisheries Program)
1. Maryland Biodiversity Project (introduced species)
1. USGS NAS (Non-indigenous Aquatic Species)
1. USGS BISON (Biodiversity Information Serving Our Nation)