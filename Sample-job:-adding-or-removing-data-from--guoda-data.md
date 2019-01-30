This example can be executed from a Jupyter terminal (or other kinds of consoles?????)

The biodiversity occurrence data underlying the [Fresh Data](http://gimmefreshdata.github.io) service (and possibly other services, I'm fuzzy on that) is in hdfs:///guoda/data/gbif-idigbio.parquet. To browse the data sources:

`$ hdfs dfs -ls /guoda/data/gbif-idigbio.parquet`

To browse the last few versions of a given data source, eg:

`$ hdfs dfs -ls /guoda/data/gbif-idigbio.parquet/source=usgsnias `

To add a new version of a data source:
* import the data archive from its public location. Several source files that update regularly are listed in the [Fresh Data](https://github.com/gimmefreshdata) repository
* verify the contents of the archive. It should resemble a DarwinCore archive and include a meta file and a table of occurrence data
* copy the meta file and occurrences file into a temporary directory

`$ wget http://editors.eol.org/eol_php_code/applications/content_server/resources/usgs-nas.zip`
`$ unzip -l gbif-observations-dwca.zip`
`
$ unzip -p gbif-observations-dwca.zip meta.xml | hdfs dfs -put - /tmp/dwca/newresource/meta.xml`
`
$ unzip -p gbif-observations-dwca.zip observations.txt| hdfs dfs -put - /tmp/dwca/newresource/observations.txt
`

You can make a parquet file of this data either in the shared hdfs space:

`
$ [??????That command that adds makeparquet.json, and possibly submitjob.sh, to your home directory]`
 . _<-- This will place the necessary files in your home directory. You only need to do it once_
`$ curl -X POST http://mesos07.acis.ufl.edu:7077/v1/submissions/create --header "Content-Type:application/json;charset=UTF-8" --data @makeparquet.json _<-- This will run the job. Use this command every time_
`

or locally on your own server (what is a better description for this space????), if the hdfs is oversubscribed and refuses your job:

`$ wget https://s3-us-west-2.amazonaws.com/guoda/idigbio-spark/iDigBio-LD-assembly-1.5.9.jar` _<-- This will place the necessary files in your home directory. You only need to do it once_                                                                                                     
`$ spark-shell --jars iDigBio-LD-assembly-1.5.9.jar --class DarwinCoreToParquet hdfs:///tmp/dwca/newresource/meta.xml`  _<-- This will run the job. Use this command every time_                                                                              

When the parquet is ready, you'll see it in your temporary directory. To check, 

`$ hdfs dfs -ls /tmp/dwca/newresource`

Make a new subdirectory with a datestamp in the appropriate directory, and copy the new parquet into it:

`$ hdfs dfs -mkdir /guoda/data/gbif-idigbio.parquet/source=usgsnias/date=20190130`
`
$ hdfs dfs -cp /tmp/dwca/newresource/observations.txt.parquet/* /guoda/data/gbif-idigbio.parquet/source=usgsnias/date=20190130
`

It's a good idea to now remove unneeded files. Current practice is to retain the latest three versions of each data source, so delete older versions if appropriate:

`$ hdfs dfs -ls /guoda/data/gbif-idigbio.parquet/source=usgsnias`
`
$ hdfs dfs -rm -r /guoda/data/gbif-idigbio.parquet/source=usgsnias/date=20180806
`
Delete your temporary directory and all contents, and make a new empty temporary directory:

`$ hdfs dfs -rm -r /tmp/dwca/newresource`
`
$ hdfs dfs -mkdir /tmp/dwca/newresource`

and remove the source archive from your home directory

`$ ls`
`
$ rm usgs-nas.zip `