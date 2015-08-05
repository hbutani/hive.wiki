** Partition Table
- Partitioned tables can be created using the PARTITIONED BY clause. 
- A table can have one or more partition columns and a separate data
  directory is created for each distinct value combination in the partition columns

*Leads to Partition Pruning*

** Bucketed Tables
- Tables can be bucketed by 1 or more columns, into a static number of
  buckets

CLUSTERED BY(userid) INTO 32 BUCKETS

*bucketing specified at table creation is not enforced when the table
is written to*

set hive.enforce.bucketing = true; 

to force the data to be partitioned using the right number of
reducers.

*Enables bucket map-join*
set hive.optimize.bucketmapjoin=true;

- Both tables bucketed.
- joining on bucketing columns
- number of buckets of 1 is multiplier of other => when reading a
  bucket file can infer what bucket files to read from other side.

Performed as Map-Join, by reading in relevant bucket files and
creating a HashTable.

** Sorted Bucketed Table
Bucket files can be sorted.
CLUSTERED BY(userid) SORTED BY(viewTime) INTO 32 BUCKETS

*Enables sortmerge bucket map-join*
If the bucketed tables actually have the same number of buckets and
the data is sorted by the join/bucket keys,

- Stream both sides of join, in Mappers. Needs configuration:
set hive.input.format=org.apache.hadoop.hive.ql.io.BucketizedHiveInputFormat; 
set hive.optimize.bucketmapjoin=true;
set hive.optimize.bucketmapjoin.sortedmerge=true;

** Skew Tables
Like bucketing, but buckets are based on handful of skewed values and
'other' values'
SKEWED BY (key) ON (1,5,6) [STORED AS DIRECTORIES];

- Just specifying skew values enables *Skew Joins*

*Skew Joins*
- assume other table has 'smaller' number of skew rows.
- Form a HashTable for Skew values.
- Perform Map-Join for Skew values, Common Join  for other values.

* List Bucketing*
SKEWED BY (key) ON (1,5,6) STORED AS DIRECTORIES;

Enables Partition Pruning like functionality based on predicates on
skew column.

** Dynamic Partitions
Enabling multiple partitions in 1 insert.

- Task opens a file for each partition value and writes data.
