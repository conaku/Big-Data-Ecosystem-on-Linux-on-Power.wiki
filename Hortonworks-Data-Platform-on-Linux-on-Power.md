**Linux Distro** : RHEL 7.2 PPC64LE    
**Hortonworks Version** : HDP 2.6     
**Ambari** : 2.5    
**Software Links**    
HDP : http://public-repo-1.hortonworks.com/HDP/centos7-ppc/2.x/updates/2.6.0.0/hdp.repo    
HDP Utils : http://public-repo-1.hortonworks.com/HDP-UTILS-1.1.0.21/repos/ppc64le     
Ambari : http://public-repo-1.hortonworks.com/ambari/centos7-ppc/2.x/updates/2.5.0.0/ambari.repo​    

1) Pre-Requisite S/W installation required on all nodes :         

        • yum and rpm (RHEL 7)
        • scp, curl, unzip, tar, and wget
        • OpenSSL (v1.01, build 16 or later)
        • Python 2.7
        • OpenJDK 1.8        

2) Setup Passwordless ssh from ambari server host to all other hosts :     

3) Enable NTP on the cluster

4) Create a local repository of Hortonworks Release 2.6         