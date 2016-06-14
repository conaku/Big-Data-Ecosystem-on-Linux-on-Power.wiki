**What is HDFS Federation**    

- It is a technique of splitting file-system namespace into multiple parts    

**Why HDFS Federation**    

- Enabling High Availability of Hadoop Cluster    
- Managing large Hadoop Clusters with large no of files and blocks    

**How HDFS Federation works**   
- NameNode manages namespace which means NameNode inserts the file name into the file system tree and allocates a data block for it. This actually happens when we are trying to put the data into HDFS.
- namespace volume = namespace metadata + blockpool information
- Basically , managing large cluster is done by having multiple namenodes managing defined set of discrete datanodes and thereby achieving scalability

**Configuring HDFS federation**   
Below are the parameters that would need to be considered for HDFS federation . They need to be updated in "hdfs-site.xml" file :    
-  **dfs.nameservices** : HDFS should know what are the nameservices available . nameservice uniquely identifies a particular hdfs cluster . Values are comma separated list of nameservices .
-  **dfs.namenode.rpc-address**: This property defines the RPC address that handles all client requests.
-  **dfs.namenode.https-address**: This property defines the secure HTTP server address for the namenode.
-  **dfs.namenode.name.dir**: This property defines the location of the fsimage file on the local filesystem. If the value is specified as a comma-separated list of locations, the fsimage file will be replicated on all of the locations for redundancy .      
- Let us consider an example as highlighted in the diagram below

       - There are 2 NameNodes : node1.hcluster (NameNode) , node2.hcluster ( NameNode )
       - There are 3 DataNodes : node3.hcluster (DataNode) , node4.hcluster ( DataNode ) , node5.hcluster ( DataNode )
       - We want to define 2 nameservices - ns1 and ns2
       - We will have to define all the parameters for both the nameservices in the hadoop cluster hdfs-site.xml

- **Here are the steps to define hdfs federation for a hadoop cluster with 2 namenodes**

- Add below parameters to hdfs-site.xml     

          <property>
             <name>dfs.nameservices</name>
             <value>ns1,ns2</value>
          </property>
          <property>
             <name>dfs.namenode.rpc-address.ns1</name>
             <value>node1.hcluster:8020</value>
          </property>
          <property>
             <name>dfs.namenode.servicerpc-address.ns1</name>
             <value>node1.hcluster:8022</value>
          </property>  
          <property>
             <name>dfs.namenode.http-address.ns1</name>
             <value>node1.hcluster:50070</value>
          </property>
          <property>
             <name>dfs.namenode.rpc-address.ns2</name>
             <value>node2.hcluster:8020</value>
          </property>
          <property>
             <name>dfs.namenode.servicerpc-address.ns2</name>
             <value>node2.hcluster:8022</value>
          </property>
          <property>
             <name>dfs.namenode.http-address.ns2</name>
             <value>node2.hcluster:50070</value>
          </property>   
