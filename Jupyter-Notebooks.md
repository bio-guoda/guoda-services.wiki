## Service Description

Jupyter notebooks that are backed by GUODA's Spark and HDFS infrastructure are currently available at [https://jupyter.idigbio.org](https://jupyter.idigbio.org).

This is an alpha pre-release service. It may be down at times or not work right. It runs on a small cluster donated by the ACIS lab and has limited resources. We are very interested in hearing about your experiences with it so we can improve the services and make it more useful to biodiversity researchers.

## Available data sets

A number of data sets are generated and stored on the HDFS file system. Below is a list of the paths to use to access them.

| Source  |  Date |  Full Path of Latest |   
|---|---|---|
| iDigBio  | 2017-01-30  | /guoda/data/idigbio-20170130.parquet  |
| BHL  | 2017-01-01  | /guoda/data/bhl-20170101-0559.parquet  |
| GBIF  | unk  | /guoda/data/gbif-idigbio.parquet  |
| elevation | unk  | /guoda/data/elevation.parquet  |
| [GloBI](http://globalbioticinteractions.org) | 2017-04-30 | /tmp/jhpoelen/globi.parquet |
| [GBIF Backbone taxonomy](http://www.gbif.org/dataset/d7dddbf4-2cf0-4f39-9b2a-bb099caae36c) | 2017-05-05 | /tmp/jhpoelen/gbif-backbone.parquet |



## Working with files in HDFS

Data sets for GUODA are stored on a clustered file system called HDFS. This data store is made available through libraries loaded into the Spark context in your Jupyter notebook. It is not available as a regular file system from the Python part of your programs.

This means you will have to do some extra work to list and move files in and out of HDFS. There are HDFS client tools available from the terminal provided through Jupyter.

1. Access the idigbio jupyterhub instance at https://jupyter.idigbio.org (the first time will require github authentication)
1. Open a new terminal (via the "New" dropdown in upper right on the home screen)
1. 


#### Deprecated
1. The hadoop script in `/usr/bin` has a problem accessing the `hadoop-config.sh` script, copy locally and modify:
    - `cp /usr/bin/hadoop .`
    - edit to fix the call to the `hadoop-config.sh` script to eliminate relative addressing, diff shown below:
    <pre>
    nickynicolson@idb-jupyter1:~$ diff /usr/bin/hadoop hadoop
    26c26,27
    &lt; . $HADOOP_LIBEXEC_DIR/hadoop-config.sh
    \---
    &gt; #. $HADOOP_LIBEXEC_DIR/hadoop-config.sh
    &gt; . /usr/lib/hadoop-2.2.0/libexec/hadoop-config.sh
    </pre>
1. Now you should be able to list the files in hdfs, using your local hadoop script with the command: 

    `./hadoop fs -ls hdfs://hdfscluster/guoda/data`
    <pre>
    Found 15 items 
    drwxr-xr-x   - hdfs supergroup          0 2016-12-01 22:34 hdfs://hdfscluster/guoda/data/bhl-1k-20160516.parquet
    drwxr-xr-x   - hdfs supergroup          0 2016-12-06 10:41 hdfs://hdfscluster/guoda/data/bhl-20160516-tf.parquet
    drwxr-xr-x   - hdfs supergroup          0 2016-12-01 21:20 hdfs://hdfscluster/guoda/data/bhl-20160516.parquet
    drwxr-xr-x   - hdfs supergroup          0 2017-01-31 18:48 hdfs://hdfscluster/guoda/data/bhl-20161201-0600.parquet
    drwxr-xr-x   - hdfs supergroup          0 2017-02-01 10:35 hdfs://hdfscluster/guoda/data/bhl-20170101-0559.parquet
    drwxr-xr-x   - hdfs supergroup          0 2016-12-04 22:50 hdfs://hdfscluster/guoda/data/bhl-tiny-20160516.parquet
    drwxr-xr-x   - hdfs supergroup          0 2017-01-31 12:24 hdfs://hdfscluster/guoda/data/elevation.parquet
    drwxr-xr-x   - hdfs supergroup          0 2017-02-28 09:53 hdfs://hdfscluster/guoda/data/elevation_compress.parquet
    drwxr-xr-x   - hdfs supergroup          0 2016-10-05 14:57 hdfs://hdfscluster/guoda/data/gbif-idigbio.parquet
    drwxr-xr-x   - hdfs supergroup          0 2016-10-25 16:12 hdfs://hdfscluster/guoda/data/idigbio-20161025.parquet
    drwxr-xr-x   - hdfs supergroup          0 2016-12-05 11:11 hdfs://hdfscluster/guoda/data/idigbio-20161119-100k.parquet
    drwxr-xr-x   - hdfs supergroup          0 2016-12-05 13:28 hdfs://hdfscluster/guoda/data/idigbio-20161119-tf-100k.parquet
    drwxr-xr-x   - hdfs supergroup          0 2016-12-05 14:46 hdfs://hdfscluster/guoda/data/idigbio-20161119-tf.parquet
    drwxr-xr-x   - hdfs supergroup          0 2016-11-19 23:58 hdfs://hdfscluster/guoda/data/idigbio-20161119.parquet
    drwxr-xr-x   - hdfs supergroup          0 2017-01-31 11:19 hdfs://hdfscluster/guoda/data/idigbio-20170130.parquet
    </pre>


## HDFS Directory structure and permissions

HDFS is mostly [POSIX-style](https://hadoop.apache.org/docs/r2.7.1/hadoop-project-dist/hadoop-hdfs/HdfsPermissionsGuide.html) but it does not maintain a uid/gid mapping nor does it have internal groups so users are mapped to groups externally. This is convenient because the string user name is what is used to check permissions so we don't have to maintain a consistent uid mapping across client machines.

We skip the group mapping and permissions layer and simply use user and world level permissions:

| Path  | Mode  | Owner  | Use  | Notes  |
|---|---|---|---|---|
| /guoda/data | 0755 | jenkins | released data sets | only jenkins can write, everyone can read | 
| /home/ | 1777 | hdfs | user homes | users can create any directory under here like tmp but should only create a single sub dir with their user name, left open like this to avoid needing a user homedir creation process that is sync'ed to client machines like the JupyterHub server |
| /home/\<user dir\> | 0700 | \<user\> | user-specific files meant to be kept for a while |
| /tmp  | 1777 | hdfs | temporary files | sticky bit on, anyone can write and list contents but users can only read, delete and modify their own files (umask 0077) |

### umask

The umask is set to 0077 so all new files and directories created have the mask 0700. This means users can only read and write their own stuff.
