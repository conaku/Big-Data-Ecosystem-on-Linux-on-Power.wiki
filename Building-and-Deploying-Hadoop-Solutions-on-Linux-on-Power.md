**Apache Hadoop Version : 2.7**    
**Apache Derby Version : 10.12.1.1**    
**Apache Hive Version : 1.2.1**    
**Apache Spark Version : 2.0.0**  
**Protobuf ( Google Protocol Buffer ) : Protoc 2.5.0**       
**Linux Distro : RHEL 7.2 PPC64LE**    

# Build Hadoop Source code 

        a)	Build Protobuf ( pre-requisite dependency for hadoop build )
        b)	Build Hadoop – 2.7.2 :
                -> wget http://www-eu.apache.org/dist/hadoop/common/hadoop-2.7.2/hadoop-2.7.2-src.tar.gz 
                -> tar -xvf hadoop-2.7.2-src.tar.gz
                -> mvn package -Pdist,native -DskipTests –Dtar
                Hadoop Dist Tar will be created at location below :
                /tempdisk/software/hadoop/hadoop-2.7.2-src/hadoop-dist/target/hadoop-2.7.2.tar.gz


# Configure and run hadoop

**AS ROOT USER**    

**1. Disable ipv6 from all nodes ( for both Master and all the slave )**      
  
        vi /etc/sysctl.conf
        add ---->
        #disable ipv6
        net.ipv6.conf.all.disable_ipv6 = 1
        net.ipv6.conf.default.disable_ipv6 = 1
        net.ipv6.conf.lo.disable_ipv6 = 1

**2. Disable selinux ( for both Master and all the slave )**    

        install selinux if not already installed
          -> yum install iptables-services -y
          -> vi /etc/selinux/config
          set ----->
          -> SELINUX=disabled
          also turn off firewall on boot
          -> /etc/init.d/iptables save
          -> /etc/init.d/iptables stop
          -> chkconfig iptables off

**3. Add proper host name( for both Master and all the slave )**    

          vi /etc/sysconfig/network
          HOSTNAME=bigdatahdfs1.ibm.com

**4. Create a hadoop user**    

          useradd -G hadoop hadoop
          passwd hadoop

**AS HADOOP USER** 

**5. Add environment variables( for both Master and all the slave )**     

          #JAVA ENVIRONMENT VARIABLES
          export JAVA_HOME="/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.31-2.b13.ael7b.ppc64le"
          export PATH=$JAVA_HOME/bin:$PATH
          export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib
          export JAVA_LDFLAGS="-L/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.31-2.b13.ael7b.ppc64le/jre/lib/ppc64/server -R/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.31-2.b13.ael7b.ppc64le/jre/lib/ppc64/server -ljvm"
          export JAVA_CPPFLAGS="-I/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.31-2.b13.ael7b.ppc64le/include -I/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.31-2.b13.ael7b.ppc64le/include/linux"
          export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.31-2.b13.ael7b.ppc64le/jre/lib/ppc64/server
          
          #HADOOP ENVIRONMENT VARIABLES
          export HADOOP_HOME=/home/hadoop/hadoop-2.7.2
          export HADOOP_MAPRED_HOME=$HADOOP_HOME
          export HADOOP_COMMON_HOME=$HADOOP_HOME
          export HADOOP_HDFS_HOME=$HADOOP_HOME
          export YARN_HOME=$HADOOP_HOME
          export HADOOP_YARN_HOME=$YARN_HOME
          export HADOOP_CONF_DIR=$HADOOP_HOME/etc/hadoop
          export YARN_CONF_DIR=$HADOOP_HOME/etc/hadoop

**6. Setup passwordless ssh( for both Master and all the slave )**     

          ssh-keygen -t rsa -P ""
          cat /home/hadoop/.ssh/id_rsa.pub >> /home/hadoop/.ssh/authorized_keys
          chmod 700 ~/.ssh
          chmod 600 ~/.ssh/authorized_keys
          ssh localhost

**7. Modify Hadoop Environment Variables( for both Master and all the slave )**    

          vi /opt/hadoop-2.2.0/libexec/hadoop-config.sh
          export JAVA_HOME="/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.31-2.b13.ael7b.ppc64le"
          vi /opt/hadoop-2.2.0/etc/hadoop/hadoop-env.sh
          export JAVA_HOME="/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.31-2.b13.ael7b.ppc64le"


**8. Check Hadoop Installation( for both Master and all the slave )**    

          [hadoop@sys-77402 bin]$ ./hadoop version
          Hadoop 2.7.2
          Subversion Unknown -r Unknown
          Compiled by root on 2016-07-15T07:02Z
          Compiled with protoc 2.5.0
          From source with checksum d0fda26633fa762bff87ec759ebe689c
          This command was run using /home/hadoop/hadoop-2.7.2/share/hadoop/common/hadoop-common-2.7.2.jar
          [hadoop@sys-77402 bin]$

**9. Create Hadoop Temp Folder( for both Master and all the slave )**    
 
          mkdir -p $HADOOP_HOME/tmp

**10. Add Hadoop Slaves( for only Master )**

          Add entries of all data nodes in hadoop configuration on MNode ( for only Master )
          vi /opt/hadoop-2.2.0/etc/hadoop/slaves

**11. Hadoop Configuration( for Master Node as well as Slave nodes )**        

          Add the following entry for core-site.xml ( $HADOOP_HOME/etc/hadoop/core-site.xml )
                   <configuration>
                       <property>
                            <name>fs.default.name</name>
                            <value>hdfs://bigdatahdfs1.ibm.com:9000</value>
                       </property>
                       <property>
                            <name>hadoop.tmp.dir</name>
                            <value>/home/hadoop/hadoop-2.7.2/tmp</value>
                       </property>
                    </configuration>
 

          Add the following entry for hdfs-site.xml ( $HADOOP_HOME/etc/hadoop/hdfs-site.xml )
                   <property>
                         <name>dfs.replication</name>
                         <value>1</value>
                   </property>
                   <property>
                         <name>dfs.namenode.name.dir</name>
                         <value>file://${hadoop.tmp.dir}/dfs/name</value>
                   </property>
                   <property>
                         <name>dfs.datanode.data.dir</name>
                         <value>file:/home/hadoop/hadoop-data</value>
                   </property>
                   <property>
                         <name>dfs.permissions</name>
                         <value>false</value>
                   </property>

          Add the following entry for mapred-site.xml ( $HADOOP_HOME/etc/hadoop/mapred-site.xml )
                    <configuration>
                       <property>
                            <name>mapreduce.framework.name</name>
                            <value>yarn</value>
                       </property>
                    </configuration>

          Add the following entry for yarn-site.xml ( $HADOOP_HOME/etc/hadoop/yarn-site.xml )
                    <property>
                        <name>yarn.nodemanager.aux-services</name>
                        <value>mapreduce_shuffle</value>
                    </property>
                    <property>
                        <name>yarn.nodemanager.aux-services.mapreduce.shuffle.class</name>
                        <value>org.apache.hadoop.mapred.ShuffleHandler</value>
                    </property>
                    <property>
                        <name>yarn.resourcemanager.resource-tracker.address</name>
                        <value>bigdatahdfs1.ibm.com:8025</value>
                    </property>
                    <property>
                        <name>yarn.resourcemanager.scheduler.address</name>
                        <value>bigdatahdfs1.ibm.com:8030</value>
                    </property>
                    <property>
                        <name>yarn.resourcemanager.address</name>
                        <value>bigdatahdfs1.ibm.com:8088</value>
                    </property>

**12 . Format the NameNode**    

                cd $HADOOP_HOME/bin
                ./hadoop namenode -format

**13. Start all the hadoop processes**    

             su - hadoop
             cd $HADOOP_HOME/sbin
             ./start-dfs.sh ==> to start NameNode and DataNode
             ./start-yarn.sh ===> to start YARN
             mr-jobhistory-daemon.sh start historyserver  ===> Start job history server

**14. Stop all processes**

             a) Stop history server [ User : hadoop on existing node ]
              ./mr-jobhistory-daemon.sh stop historyserver
             b) Stop YARN [ User : hadoop on existing node ]
              ./stop-yarn.sh
             c) Stop HDFS daemons [ User : hadoop on existing node ]                
              ./stop-dfs.sh

# Build , Configure and Run Hue

           -> Hue is a lightweight Web server that lets you use Hadoop directly from your browser. 
           -> Hue is just a ‘view on top of any Hadoop distribution’ and can be installed on any machine.

             a) Install pre-requisites
                   $ yum install java-1.8.0-openjdk*
                   $ yum install ant asciidoc
                   $ yum install cyrus-sasl-devel cyrus-sasl-gssapi cyrus-sasl-plain gcc gcc-c++ krb5-devel libffi-devel libtidy libxml2-devel libxslt-devel make mvn mysql mysql-devel openldap-devel 
                   $ yum install python-devel  sqlite-devel openssl-devel gmp-devel


              b) Build Hue
                 $ git clone https://github.com/cloudera/hue.git
                 $ cd hue
                 $ make apps
                 $ build/env/bin/hue runserver

              c) Hue should be up and running against above build/deploy 
                 http://localhost:8000

# Build , Configure and Run Hive

           -> data warehouse infrastructure tool
           -> is not a relational database
           -> is not for OLTP
           -> is not for Realtime
           -> stores schema into database and processes data in hdfs 
           -> designed for OLAP
           -> provides SQL type language support called HQL / HiveQL

# Build , Configure and Run Spark on Power

           a) Checkout Spark Code
                 git clone https://github.com/apache/spark
                 cd spark
                 git checkout tags/v2.0.0

           b) Export SPARK Environment Variable ( Optional . Applicable only for functional test against built Spark )
                export SPARK_HOME=$HOME/spark

           c) Invoke the maven build process ( it takes quite some time .... 5/6 hours in cases )

                mvn -Pyarn -Phadoop-2.7 -Phive -Phive-thriftserver -DskipTests package

           d) Maven build will pull hadoop jar from public Hadoop jar from community and copy to maven repo . We need to replace the maven repo with local built jar 
 
                cp ${hadoop.jar} $HOME/.m2/repository/org/apache/hadoop/hadoop-common/2.7.2/hadoop-common-2.7.2.jar 