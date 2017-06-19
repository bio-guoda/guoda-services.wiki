Data sets for GUODA are stored on a clustered file system called HDFS. This data store is made available through libraries automatically loaded into the Spark context in your Jupyter notebook. HDFS is not available as a regular file system from the Python part of your programs, it is only available from Spark.

For example, this will read a file from HDFS:

```
df = sqlContext.read.load("/guoda/data/idigbio-20170617T023307-100k.parquet")
```

But this code will give an error that there is no such file:

```
from os import listdir
print(listdir("/guoda/data/idigbio-20170617T023307-100k.parquet"))
```

# Working with files in Jupyter

You will need to use the `hadoop` command from a terminal running on the Jupyter server to move files in and out of HDFS. You can copy files to the Jupyter server but pulling them from Github or downloading them via the command line from the internet (`wget` is a popular program for this). You can move files off the Jupyter hub server by uploading them as part of a repository to Github or with programs like `scp` or `sftp`.

Spark writes files to HDFS in parts, one for each partition of the data frame you are working on. If you plan to read the files back from HDFS using Spark, then this is fine as Spark will automatically read all the parts and assemble them. However if you want to copy the file, such as a CSV, to your home directory to work on or archive elsewhere then you will need to use the `-getmerge` to assemble the file.

This all means you will have to do some extra work to list and move files in and out of HDFS.

## HDFS Commands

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

