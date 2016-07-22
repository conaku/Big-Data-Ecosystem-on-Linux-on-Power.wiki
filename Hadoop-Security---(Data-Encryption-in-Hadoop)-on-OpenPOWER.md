* Hadoop allows to encrypt sensitive data that is present in HDFS .    
* Sensitive data encryption is required to adhere to standards such as PCI, HIPPA, FISMA    
* HDFS provides facility called "Data Encryption Zone" so that the data read/written from this zone will be encrypted/decrypted    

**_Below are the steps to leverage the "Data Encryption Zone" feature_**    


1. Start the KMS ( Key Management Server ) tomcat server
      
            /usr/local/hadoop/sbin/kms.sh start

2. Add below configuration to Hadoop Configuration Files     

            In core-site.xml
            <property>
               <name>hadoop.security.key.provider.path</name>
               <value>kms://http@localhost:16000/kms</value>
            </property>

            In hdfs-site.xml
            <property>
                <name>dfs.encryption.key.provider.uri</name>
                <value>kms://http@localhost:16000/kms</value>
            </property>

3. Restart HDFS Daemons

           ./stop-dfs.sh
           ./start-dfs.sh

4. Create the encryption key

           hadoop key create mykey

5. Create an encryption zone - Encryption Zone is a HDFS directory where all encrypted data will be saved

           hadoop fs -mkdir /zone
           hdfs crypto -createZone -keyName mykey -path /zone

6. Start writing files to this directory "/zone" and the data will be encrypted during write operation and decrypted during read operation automatically 