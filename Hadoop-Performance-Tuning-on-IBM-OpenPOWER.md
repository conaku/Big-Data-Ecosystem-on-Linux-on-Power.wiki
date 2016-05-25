**(If GPFS is integrated into Hadoop Cluster)**    
1.Intermediate data location should be on a local disk and not on gpfs . If there is no local disk , we could assign several LUNs (with ext3 or ext4 created over) and assign those luns to "yarn.nodemanager.local-dirs" and "hadoop.tmp.dir" parameters.  Eg :         
          -> mount ext4/LUN1 into /hadoop/yarn/local1, ext4/LUN2 into /hadoop/yarn/local2  on each node    
          -> configure yarn.nodemanager.local-dirs="/hadoop/yarn/local1,/hadoop/yarn/local2"      
          -> yarn.nodemanager.local-dirs are effective for all nodes.     
          -> Assign the same number of ext4/LUN for each node    

**(Applicable for Hadoop Cluster for all application scenarios)**      
2. Below are the hadoop configuration parameters to be considered for performance tuning    
        a) dfs.block.size : Size of the data block in which the input data is split     
        b) mapred.compress.map.output : Specify whether to compress output of a map      
        c) mapred.tasktracker.map/reduce.tasks.maximum : The maximum number of map/reduce tasks that will be run simultaneously by a task tracker     
        d) io.sort.mb : The size of in-memory buffer (in MBs) used by map task for sorting its output.     
        e) io.sort.factor : The maximum number of streams to merge at once when sorting files. This property is also used in reduce phase. It’s fairly common to increase this to 100.      
        f) mapred.job.reuse.jvm.num.tasks : The maximum number of tasks to run for a given job for each JVM on a tasktracker. A value of -1 indicates no limit: the same JVM may be used for all tasks for a job.    
        g) mapred.reduce.parallel.copies : The number of threads used : to copy map outputs to the Reducer     
