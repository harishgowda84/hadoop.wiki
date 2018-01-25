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

harishgowda@harishgowda-VirtualBox:~/hadoop-2.9.0/sbin$ ./hadoop-daemon.sh start datanode

harishgowda@harishgowda-VirtualBox:~/hadoop-2.9.0/sbin$ ./yarn-daemon.sh start resourcemanager


harishgowda@harishgowda-VirtualBox:~/hadoop-2.9.0/sbin$ ./yarn-daemon.sh start nodemanager

harishgowda@harishgowda-VirtualBox:~/hadoop-2.9.0/sbin$ ./mr-jobhistory-daemon.sh start historyserver

harishgowda@harishgowda-VirtualBox:~/hadoop-2.9.0/sbin$ jps
10992 NodeManager
10453 ResourceManager
11142 JobHistoryServer
10843 DataNode
11180 Jps
10750 NameNode
