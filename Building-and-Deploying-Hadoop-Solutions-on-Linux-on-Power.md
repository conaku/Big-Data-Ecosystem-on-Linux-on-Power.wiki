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

**3. Add proper host name**    

          vi /etc/sysconfig/network
          HOSTNAME=bigdatahdfs1.ibm.com

**4. Add environment variables**     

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

**5. Setup passwordless ssh**     

          ssh-keygen -t rsa -P ""
          cat /home/hadoop/.ssh/id_rsa.pub >> /home/hadoop/.ssh/authorized_keys
          chmod 700 ~/.ssh
          chmod 600 ~/.ssh/authorized_keys
          ssh localhost

**6. Modify Hadoop Environment Variables**    

          vi /opt/hadoop-2.2.0/libexec/hadoop-config.sh
          export JAVA_HOME="/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.31-2.b13.ael7b.ppc64le"
          vi /opt/hadoop-2.2.0/etc/hadoop/hadoop-env.sh
          export JAVA_HOME="/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.31-2.b13.ael7b.ppc64le"


**7. Check Hadoop Installation**    

          [hadoop@sys-77402 bin]$ ./hadoop version
          Hadoop 2.7.2
          Subversion Unknown -r Unknown
          Compiled by root on 2016-07-15T07:02Z
          Compiled with protoc 2.5.0
          From source with checksum d0fda26633fa762bff87ec759ebe689c
          This command was run using /home/hadoop/hadoop-2.7.2/share/hadoop/common/hadoop-common-2.7.2.jar
          [hadoop@sys-77402 bin]$


      