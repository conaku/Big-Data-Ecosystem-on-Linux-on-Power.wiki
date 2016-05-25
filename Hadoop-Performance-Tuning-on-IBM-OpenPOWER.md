**(If GPFS is integrated into Hadoop Cluster)**    
A).Intermediate data location should be on a local disk and not on gpfs . 


    If there is no local disk , we could assign several LUNs (with ext3 or ext4 created over) and assign those luns to "yarn.nodemanager.local-dirs" and "hadoop.tmp.dir" parameters.  Eg :         
    -> mount ext4/LUN1 into /hadoop/yarn/local1, ext4/LUN2 into /hadoop/yarn/local2  on each node    
    -> configure yarn.nodemanager.local-dirs="/hadoop/yarn/local1,/hadoop/yarn/local2"      
    -> yarn.nodemanager.local-dirs are effective for all nodes.     
    -> Assign the same number of ext4/LUN for each node    

**(Applicable for Hadoop Cluster for all application scenarios)**      
B). Below are the hadoop configuration parameters to be considered for performance tuning  

  
       a) dfs.block.size : Size of the data block in which the input data is split     
       b) mapred.compress.map.output : Specify whether to compress output of a map      
       c) mapred.tasktracker.map/reduce.tasks.maximum : The maximum number of map/reduce tasks that will be run simultaneously by a task tracker     
       d) io.sort.mb : The size of in-memory buffer (in MBs) used by map task for sorting its output.     
       e) io.sort.factor : The maximum number of streams to merge at once when sorting files. This property is also used in reduce phase. It’s fairly common to increase this to 100.      
       f) mapred.job.reuse.jvm.num.tasks : The maximum number of tasks to run for a given job for each JVM on a tasktracker. A value of -1 indicates no limit: the same JVM may be used for all tasks for a job.    
       g) mapred.reduce.parallel.copies : The number of threads used : to copy map outputs to the Reducer  
       h) mapreduce.map.java.opts : Apply JVM Settings for Map Tasks    
       i) mapreduce.reduce.java.opts : Apply JVM Settings for Reduce Tasks       

C)  Hadoop Configuration Files to be considered for tuning    

       hadoop-env.sh : Environment variables that are used to run on Hadoop 
       core-site.xml : Configuration settings for Hadoop core such as I/O settings that are common to HDFS and Map-Reduce
       hdfs-site.xml : Configuration Settings for HDFS daemons , Name Nodes , Secondary Name Nodes , Data Nodes     
       mapred-site.xml : Configuration settings for Map-Reduce daemons , Job Tracker , Task Tracker         


D). JVM Settings   


        **** With IBM Java ****    
         -server -Xnoclassgc -Xgcpolicy:optthruput -Xms890m -Xmx890m -Xgcthreads4 -XlockReservation -Djava.net.preferIPv4Stack=true -Xcodecache4m -Xcompressedrefs -Xlp:codecache:pagesize=16m -Xlp:objectheap:pagesize=16m -jit:compilationThreads=1

       **** With OpenJDK ****
            -server -Xms700M -Xmx700M -XX:+UseParallelGC -XX:ParallelGCThreads=4 -XX:-UseAdaptiveSizePolicy -XX:+DisableExplicitGC -XX:NewSize=60M -XX:MaxNewSize=60M -XX:PermSize=12M -XX:MaxPermSize=12M -XX:InitialSurvivorRatio=28

        ****  GC Logging can be enabled using below parameter for GC Monitoring  ****
         “-verbose:gc -Xloggc:<path_to_GC_log_folder>/@taskid@.gc -XX:+PrintGC -XX:+PrintGCDetails -XX:+PrintGCTimeStamps”