export HADOOP_HOME=$HOME/hadoop-2.9.0

export HADOOP_CONF_DIR=$HOME/hadoop-2.9.0/etc/hadoop

export HADOOP_MAPRED_HOME=$HOME/hadoop-2.9.0

export HADOOP_COMMON_HOME=$HOME/hadoop-2.9.0

export HADOOP_HDFS_HOME=$HOME/hadoop-2.9.0

export YARN_HOME=$HOME/hadoop-2.9.0


export PATH=$PATH:$HOME/hadoop-2.9.0/bin


export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64

export PATH=$PATH:/usr/lib/jvm/java-8-openjdk-amd64


harishgowda@harishgowda-VirtualBox:~/hadoop-2.9.0/sbin$ ./hadoop-daemon.sh start namenode
starting namenode, logging to /home/harishgowda/hadoop-2.9.0/logs/hadoop-harishgowda-namenode-harishgowda-VirtualBox.out
harishgowda@harishgowda-VirtualBox:~/hadoop-2.9.0/sbin$ ./hadoop-daemon.sh start datanode
starting datanode, logging to /home/harishgowda/hadoop-2.9.0/logs/hadoop-harishgowda-datanode-harishgowda-VirtualBox.out
harishgowda@harishgowda-VirtualBox:~/hadoop-2.9.0/sbin$ ./yarn-daemon.sh start resourcemanager
resourcemanager running as process 10453. Stop it first.
harishgowda@harishgowda-VirtualBox:~/hadoop-2.9.0/sbin$ 
harishgowda@harishgowda-VirtualBox:~/hadoop-2.9.0/sbin$ ./yarn-daemon.sh start nodemanager
starting nodemanager, logging to /home/harishgowda/hadoop-2.9.0/logs/yarn-harishgowda-nodemanager-harishgowda-VirtualBox.out
harishgowda@harishgowda-VirtualBox:~/hadoop-2.9.0/sbin$ ./mr-jobhistory-daemon.sh start historyserver
starting historyserver, logging to /home/harishgowda/hadoop-2.9.0/logs/mapred-harishgowda-historyserver-harishgowda-VirtualBox.out
harishgowda@harishgowda-VirtualBox:~/hadoop-2.9.0/sbin$ jps
10992 NodeManager
10453 ResourceManager
11142 JobHistoryServer
10843 DataNode
11180 Jps
10750 NameNode
