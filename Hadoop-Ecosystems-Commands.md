# Hadoop Ecosystems Commands

1. **Copy from local fileystem to HDFS**     
hadoop fs -copyFromLocal source_location destination_location    

2. **copy from hdfs to local filesystem**     
hadoop fs -copyToLocal source_location destination_location     

3. **Copy from remote location to HDFS**     
hadoop fs -put source_location destination_location           

4. **Copy data from one cluster to another**      
hadoop distcp hdfs://172.8.9.1:8020/input hdfs://172.8.9.1:8020/output     

5. **Move data file from the local directory to HDFS**    
hadoop fs -mv file:///data/datafile /user/hduser/data     

6. **Merge files from multiple directories into a large file**    
hadoop fs -getmerge mydir bigfile   

7. **Command to setup Hadoop replication**  
hdfs dfs -setrep [-R] <path>   
hdfs dfs -setrep -w 4 /user/root/destination/test-data.xml   

8. **List trailing data of a hadoop file**   
hdfs dfs -tail -f [URI]   
hdfs dfs -tail /user/root/destination/test-data.xml  

9. **Change permissions to large no. of files on HDFS** ( This utility is only available in Hadoop 3.0 onwards )   
hadoop distch [-f urilist_url] [-i] [-log logdir] path:owner:group:permissions  

10. **Monitoring the daemons of hadoop cluster** :  ( This can be configured in hdfs-site.xml , mapred-site.xml )            
namenode , secondary namenode , data node , jobtracker , tasktracker    

        http://<serveraddress>:port_number
          -> NameNode => 50070
          -> Secondary NameNode => 50090      
          -> Jobtracker => 50030
          -> Datanode => 50075
          -> Tasktracker => 50060

11. **Monitoring yarn daemons of hadoop cluster** : ( This can be configured in yarn-site.xml )        
NodeManager , Resource Manager    

        http://<serveraddress>:port_number    
           -> Resource Manager : 8088
           -> Node Manager : 8042    


10. **Commands for HDFS administration**    

        - balancer    
              hdfs balancer –threshold <threshold>

        - dfsadmin    
              hadoop dfsadmin -report
              hadoop -safemode <enter | leave | get | wait>
              hadoop dfsadmin -printTopology

11. **NameNode UI can provide following information  : (http://namenode-server:50070)**  

        -> 
        -> Journal Status : provides location information of the fsimage file and the state of the edits logfile
        -> NameNode Storage : This section provides information about edits log and fsimage files location . Type of file indicates that :
               -> IMAGE_AND_EDITS : Both fsimage and edits file are in same location
               -> IMAGE : Indicates the location of fsimage
               -> EDITS : Indicates the location of edits log file 

12. **Secondary NameNode UI can provide following information  : http://secondary-namenode-server:50090/**

        -> checkpoint service for the namenode daemon that performs periodic merging of the edits log and the fsimage file
        -> Provides information about the following :
                -> Name Node Address : 
                -> Start Time
                -> Last Checkpoint Time
                -> Checkpoint Period
                -> Checkpoint Size
                -> Checkpoint Dirs
                -> Checkpoint Edit Dirs

13. **Setup Hadoop Ecosystem**

        -> Flume 
             $ sudo yum install flume-ng
             $ sudo yum install flume-ng-agent
        -> Sqoop 
             $ sudo yum install Sqoop
        -> Pig
             $ sudo yum install pig
        -> Hive
             $ sudo yum install hive
        -> Oozie
             $ sudo yum install oozie
        -> zookeeper
             $ sudo yum install zookeeper
           