Spectrum scale is new brand for GPFS   

**Spectrum Scale Installables**  
GPFS_4.1_ADV_LSP.tar.gz => Base GPFS  
GPFS-4.1.0.4-power-Linux.advanced.tar.gz ==> Service Pack  

**Benefits of GPFS-FPO**  
* POSIX compliant file system  
* Used in IBM Blue Gene , Watson , Argonne National Labs MIRA system  
* Used in Biomedical research , financial analytics  
* High I/O Performance  
* GPFS-FPO is an implementation of shared nothing architecture  
* GPFS supports block size ranging from 16KB to 16MB and defaults to 256KB  

**Setup Configuration**  
* GPFS Installables Location : /usr/lpp/4.1  
* GPFS Installation Sample Configuration  
* Server-1 : bigdatagpfs01  
* Server-2 : bigdatagpfs02  
* Server-3 : bigdatagpfs03  

**Installation pre-requisite setup configuration**   
a) Configure "/etc/hosts" ( all nodes )   

b) Passwordless ssh configuration for root user ( all nodes )   

c) Disable selinux  ( all nodes )   

d) Prerequisite install - ksh , expect , imake , gcc* , kernel-devel ( all nodes )   

**Installation Setup** 

_a) Extract the installer from "GPFS_4.1_ADV_LSP.tar.gz" ( all nodes )  _  
          tar -xvf GPFS_4.1_ADV_LSP.tar.gz    

_b) Extract the GPFS RPMs from the installer  ( all nodes )        _
          -navigate to extracted directory in step e and run the installer   
          -./gpfs_install-4.1.0-0_ppc64   

_c) RPMs will be extracted to default directory /usr/lpp/mmfs/4.1 . Install all the rmps   ( all nodes )   _
          -rpm -ivh *.rpm   

_d) Update the GPFS install with updated service pack  ( all nodes )   _
         - tar -xvf GPFS-4.1.0.4-power-Linux.advanced.tar.gz   
         - rpm -Uvh *.rpm    

_e) validate all the rpms installed ( all nodes )   _
         - rpm -qa | grep gpfs   
                gpfs.gnr-4.1.0-0.ppc64   
                gpfs.gpl-4.1.0-4.noarch   
                gpfs.base-4.1.0-4.ppc64    
                gpfs.crypto-4.1.0-4.ppc64    
                gpfs.msg.en_US-4.1.0-4.noarch   
                gpfs.docs-4.1.0-4.noarch   
                gpfs.ext-4.1.0-4.ppc64    
                gpfs.gskit-8.0.50-32.ppc64    

_f) Build GPFS compatibility ( all nodes )    _
                go to directory "/usr/lpp/mmfs/src/"   
                make Autoconfig    
                make World    
                make InstallImages    
   Add below environment variables in .bashrc    
   export SHARKCLONEROOT=/usr/lpp/mmfs/src       
   export PATH=$PATH:/usr/lpp/mmfs/bin/      
 
_g) Create the cluster by using the mmcrcluster command ( from one node . I have chosen bigdatagpfs01 )    _
     --Create the cluster    
     # mmcrcluster -N bigdatagpfs01:quorum-manager,bigdatagpfs02:quorum-manager,bigdatagpfs03:quorum -p bigdatagpfs01 -s bigdatagpfs02 -r /usr/bin/ssh -R /usr/bin/scp    
     --Accept the license    
     # mmchlicense server --accept -N bigdatagpfs01,bigdatagpfs02,bigdatagpfs03     
     --Start the cluster    
     # mmstartup -a     
     --Check the status    
     # mmgetstate -a      

_h) Create NSDs :    _
      Create a stanza file which is a config file required for nsd configuration .     
      
      Format of Stanza File :    
          %nsd: device=DiskName nsd=NsdName servers=ServerList usage={dataOnly | metadataOnly | dataAndMetadata | descOnly} failureGroup=FailureGroup pool=StoragePool    
      
      Sample Stanza File :  diskfile.txt
          %nsd: nsd=gpfs1nsd  device=/dev/vdc servers=bigdatagpfs01 usage=dataAndMetadata    
          %nsd: nsd=gpfs2nsd  device=/dev/vdc servers=bigdatagpfs02 usage=dataAndMetadata    
          %nsd: nsd=gpfs3nsd  device=/dev/vdc servers=bigdatagpfs03 usage=dataAndMetadata    
      
      Command to create the nsd :    
          mmcrnsd -F diskfile.txt     

_i) Create the file-system using the nsd just created . _
      mmcrfs gpfs1 -F diskfile.txt -A yes -T /gpfs     

_j) mount the gpfs file-system on all the nodes     _
      mmmount gpfs1 -a