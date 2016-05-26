**System Tunings**    
A) System Parameters    

         Disk readahead: 32MB
         Disk IO Schedule: deadline
         Disk queue depth: 128
         Disk nr_requests: 4096
         Huge Pages(16MB): 4104
         Infiniband send_queue_size:1024
         Infiniband recv_queue_size:2048
         Infiniband mode: connected
         Infiniband MTU:65520
         Infiniband txqueuelen:10000
         Loopback MTU: 65520

B) Kernel Parameters        


           net.core.wmem_default=262144
           net.core.rmem_default=262144
           net.core.wmem_max=16777216
           net.core.rmem_max=16777216
           net.core.netdev_max_backlog=250000
           net.ipv4.tcp_wmem="4096 262144 16777216"
           net.ipv4.tcp_rmem="4096 262144 16777216"
           net.ipv4.tcp_timestamps=0
           net.ipv4.tcp_no_metrics_save=1
           net.ipv4.tcp_mem="16777216 16777216 16777216"
           net.ipv4.tcp_sack=1
           vm.dirty_background_ratio=1
           vm.dirty_ratio=2
           vm.dirty_writeback_centisecs=100
           vm.dirty_expire_centisecs=1000
           vm.swappiness=5
           kernel.sem="250 32000 100 128"
           fs.aio-max-nr=1048576
           net.core.somaxconn=1000
           vm.min_free_kbytes=16777216



**(If GPFS is integrated into Hadoop Cluster)**    
C).Intermediate data location should be on a local disk and not on gpfs . 


    If there is no local disk , we could assign several LUNs (with ext3 or ext4 created over) and assign those luns to "yarn.nodemanager.local-dirs" and "hadoop.tmp.dir" parameters.  Eg :         
    -> mount ext4/LUN1 into /hadoop/yarn/local1, ext4/LUN2 into /hadoop/yarn/local2  on each node    
    -> configure yarn.nodemanager.local-dirs="/hadoop/yarn/local1,/hadoop/yarn/local2"      
    -> yarn.nodemanager.local-dirs are effective for all nodes.     
    -> Assign the same number of ext4/LUN for each node    

**(Applicable for Hadoop Cluster for all application scenarios)**      
D). Below are the hadoop configuration parameters to be considered for performance tuning  

  
       a) dfs.block.size : Size of the data block in which the input data is split     
       b) mapred.compress.map.output : Specify whether to compress output of a map      
       c) mapred.tasktracker.map/reduce.tasks.maximum : The maximum number of map/reduce tasks that will be run simultaneously by a task tracker     
       d) io.sort.mb : The size of in-memory buffer (in MBs) used by map task for sorting its output.     
       e) io.sort.factor : The maximum number of streams to merge at once when sorting files. This property is also used in reduce phase. It’s fairly common to increase this to 100.      
       f) mapred.job.reuse.jvm.num.tasks : The maximum number of tasks to run for a given job for each JVM on a tasktracker. A value of -1 indicates no limit: the same JVM may be used for all tasks for a job.    
       g) mapred.reduce.parallel.copies : The number of threads used : to copy map outputs to the Reducer  
       h) mapreduce.map.java.opts : Apply JVM Settings for Map Tasks    
       i) mapreduce.reduce.java.opts : Apply JVM Settings for Reduce Tasks       

E)  Hadoop Configuration Files to be considered for tuning    

       hadoop-env.sh : Environment variables that are used to run on Hadoop 
       core-site.xml : Configuration settings for Hadoop core such as I/O settings that are common to HDFS and Map-Reduce
       hdfs-site.xml : Configuration Settings for HDFS daemons , Name Nodes , Secondary Name Nodes , Data Nodes     
       mapred-site.xml : Configuration settings for Map-Reduce daemons , Job Tracker , Task Tracker         


F). JVM Settings   


        **** With IBM Java ****    
         -server -Xnoclassgc -Xgcpolicy:optthruput -Xms890m -Xmx890m -Xgcthreads4 -XlockReservation -Djava.net.preferIPv4Stack=true -Xcodecache4m -Xcompressedrefs -Xlp:codecache:pagesize=16m -Xlp:objectheap:pagesize=16m -jit:compilationThreads=1

       **** With OpenJDK ****
            -server -Xms700M -Xmx700M -XX:+UseParallelGC -XX:ParallelGCThreads=4 -XX:-UseAdaptiveSizePolicy -XX:+DisableExplicitGC -XX:NewSize=60M -XX:MaxNewSize=60M -XX:PermSize=12M -XX:MaxPermSize=12M -XX:InitialSurvivorRatio=28

        ****  GC Logging can be enabled using below parameter for GC Monitoring  ****
         “-verbose:gc -Xloggc:<path_to_GC_log_folder>/@taskid@.gc -XX:+PrintGC -XX:+PrintGCDetails -XX:+PrintGCTimeStamps”      

G) Sample Map-Reduce parameters 
   

     mapreduce.task.io.sort.mb=650
     mapreduce.job.reduce.slowstart.completedmaps=0.0005
     dfs.blocksize=512MB
     Compression=Lz4
     mapreduce.reduce.input.buffer.percent=0.96
     mapreduce.reduce.shuffle.merge.percent=0.96
     mapreduce.reduce.shuffle.input.buffer.percent=0.8
     mapreduce.task.io.sort.factor=200
     mapreduce.reduce.shuffle.copy.mapout.unit=50
     mapreduce.reduce.shuffle.parallelcopies=10
     mapreduce.job.type=UnrecoverableJob
     mapreduce.job.local.dir.locator=roundrobin
     mapred.map.child.log.level=WARN
     mapred.reduce.child.log.level=WARN
     mapreduce.job.intermediatedata.checksum=false

H) Performance Benchmark - Tera-gen/Tera-sort/Tera-validate

       -> The TeraSort benchmark is probably the most well-known Hadoop benchmark.    
       -> The Goal of TeraSort is to sort 1TB of data as fast as possible.     
       -> It is a benchmark that combines testing the HDFS and MapReduce layers of an Hadoop  cluster.    
       -> A full TeraSort benchmark run consists of the following three steps:    
               -> Generating the input data via TeraGen.    
               -> Running the actual TeraSort on the input data.     
               -> Validating the sorted output data via TeraValidate.     

        1. Setup environment variables ( This should be setup against operating user )    
        export JAVA_HOME="/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.65-3.b17.el7.ppc64le"    
        export HADOOP_HOME=”/usr/iop/4.1.0.0/hadoop”        
        export HADOOP_MR_DIR=”/usr/iop/current/hadoop-mapreduce-client”    
        export SPARK_HOME=”/usr/iop/4.1.0.0/spark”     

        2. Execute Terragen    
        yarn jar $HADOOP_MR_DIR/hadoop-mapreduce-examples.jar teragen 1000 /hadoop/teragen-output    

        3. Execute Terrasort   
        yarn jar $HADOOP_MR_DIR/hadoop-mapreduce-examples.jar terasort /hadoop/teragen-output /hadoop/terasort-output       

        4. Execute Terravalidate    
        yarn jar $HADOOP_MR_DIR/hadoop-mapreduce-examples.jar teravalidate /hadoop/terasort-output /hadoop/teravalidate-output        