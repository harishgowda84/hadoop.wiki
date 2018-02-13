
Big data growth drivers:

Huge amount of data is generated very second
Social media,IOT.

30 EXABYTES OF DATA PER MONTH: Smarter devices, defining cell networks, better pricing.

What is big data?
Big data is the term for a collection of data sets so large and complex that it becomes difficult to process using
on-hand database management tools or traditional data processing applications.

Volume:
Processing increasing huge data sets

Variety:
Processing different types of data

Velocity:
Data is being generated at alarming rate

Value:
Find correct meaning of the data

Veracity:
Uncertainty and inconsistencies in the data

Distributed and parallel approach

Data locality: 

Apache Hadoop
Framework is process Big Data

HDFS: Storage problem
Distributed file system

MapReduce:
Allows parallel and distributed processing

Hadoop Architecture:
Master /Slave Architecure

Namenode:
Maintains and manages Datanodes
Records metadata:information about data blocks: eg: location of blocks stored, size of the files, permissions
Receives heart beat and block report from all datanodes

Datanode:
Slave daemons
Stores actual data
Serves read and write requests from the clients

Secondary Namenode:
  Performs checkpointing
  Checkpointing is the process of combining edit logs with FsImage
  Allows faster failover as it prevents edit logs from getting huge
  Checkpointing happens periodically.







