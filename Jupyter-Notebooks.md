## Service Description

Jupyter notebooks that are backed by GUODA's Spark and HDFS infrastructure are currently available at [https://jupyter.idigbio.org](https://jupyter.idigbio.org).

This is an alpha pre-release service. It may be down at times or not work right. It runs on a small cluster donated by the ACIS lab and has limited resources. We are very interested in hearing about your experiences with it so we can improve the services and make it more useful to biodiversity researchers.

## Available data sets

A number of data sets are generated and stored on the HDFS file system. Below is a list of the paths to use to access them.

The 100k and 1M row subsets contain a semi-random sampling of the larger data sets ideal for testing algorithms and code rapidly without needing to occupy the whole cluster.

| Source  |  Date |  Full Path of Latest |   
|---|---|---|
| iDigBio  | 2017-06-09  | /guoda/data/idigbio-20170609T073048.parquet  |
| iDigBio 100k rows  | 2017-06-09  | /guoda/data/idigbio-20170609T073048-100k.parquet  |
| iDigBio 1M rows | 2017-06-09  | /guoda/data/idigbio-20170609T073048-1M.parquet  |
| iDigBio Media Records | 2017-06-11 | /guoda/data/idigbio-media-20170611T154222.parquet |
| iDigBio Media Records 100k rows | 2017-06-11 | /guoda/data/idigbio-media-20170611T154222-100k.parquet |
| iDigBio Media Records 1M rows| 2017-06-11 | /guoda/data/idigbio-media-20170611T154222-1M.parquet |
| BHL  | 2017-01-01  | /guoda/data/bhl-20170101-0559.parquet  |
| GBIF  | unk  | /guoda/data/gbif-idigbio.parquet  |
| elevation | unk  | /guoda/data/elevation.parquet  |
| [GloBI](http://globalbioticinteractions.org) | 2017-04-30 | /tmp/jhpoelen/globi.parquet |
| [GBIF Backbone taxonomy](http://www.gbif.org/dataset/d7dddbf4-2cf0-4f39-9b2a-bb099caae36c) | 2017-05-05 | /tmp/jhpoelen/gbif-backbone.parquet |




***add explicit instructions here for closing the notebook, until there is janitorial service***

