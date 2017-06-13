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



## Working with files in HDFS

### About HDFS
Data sets for GUODA are stored on a clustered file system called HDFS. This data store is made available through libraries loaded into the Spark context in your Jupyter notebook. It is not available as a regular file system from the Python part of your programs.

Spark also writes files to HDFS in parts, one for each partition of the data frame you are working on. If you plan to read the files back from HDFS using Spark, then this is fine as Spark will automatically read all the parts and assemble them. However if you want to copy the file, such as a CSV, to your home directory to work on or archive elsewhere then you will need to use the `-getmerge` to assemble the file.

This all means you will have to do some extra work to list and move files in and out of HDFS. There are HDFS client tools available from the terminal provided through Jupyter.

#### HDFS Commands

1. Access the idigbio jupyterhub instance at https://jupyter.idigbio.org (the first time will require github authentication)
1. Select "Start my server"
1. Open a new terminal (via the "New" dropdown in upper right on the home screen) ****and then what? This is a menu listing two types of things, but I don't know what they are or how I can get from here to one of the files above****
1. You can work with files using the `hadoop fs` command. Arguments to this command follow the form of standard Linux file manipulation commands however the command and the arguments are prefaced with "-".

| Command | Arguments to `hadoop fs` | Description |
|---|---|---|
| List | `-ls /` | show the contents of the root directory, `/` can be replaced with any path |
| List | `-ls -h /` | list, show file sizes in human units like MB and GB |
| Disk usage | `-du -s /` | show how much disk space is used by the path given |
| Disk usage | `-du -s -h /*` | show how much disk space is used by each item under the path in human units |
| Get | `-get <filename> <local filename>` | download the file to your home directory |
| Get | `-getmerge <directory> <local file>` | download all files in the directory and append them together into one file in your home directory |
| Put | `-put <local file> <directory>` | copy a file from your home directory into HDFS |

More commands are described in the [Hadoop documentation](https://hadoop.apache.org/docs/r2.4.1/hadoop-project-dist/hadoop-common/FileSystemShell.html).


***add explicit instructions here for closing the notebook, until there is janitorial service***

