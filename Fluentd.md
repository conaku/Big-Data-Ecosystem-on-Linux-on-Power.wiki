**Fluentd**  is data Collector for unified logging layer . Fluentd decouples data sources from backend systems by providing a unified logging layer in between. This layer allows developers and data analysts to utilize many types of logs as they are generated. Just as importantly, it mitigates the risk of "bad data" slowing down and misinforming your organization.A unified logging layer lets you and your organization make better use of data and iterate more quickly on your software.

**Fluentd** is written in Ruby for flexibility, with performance sensitive parts written in C   

**Fluentd** is Apache 2.0 Licensed, fully open source software

**Below are the steps to build fluentd on linux-on-power**  

**Linux Distro : RHEL 7.1 PPC64LE**  
**fluentd version : 0.12.20**  

**a) Install below dependencies**  
sudo yum install git ruby gcc gcc-c++ kernel-devel ruby-devel openssl make tzdata   
sudo yum install yum install libffi*   

**b) Build Ruby 2.3.0**  
**https://github.com/conaku/linux-on-power/wiki/Ruby**   

**c) Setup ruby and gem paths**  
export GEM_HOME=/tempdisk/software/ruby/ruby-2.3.0   
export PATH=$PATH:$GEM_HOME/bin   

**d) Build and install latest fluentd gem and dependencies**  
$ gem install fluentd  

**e) validate the installation**  
list the pre-configured gems :  
$ gem list fluentd  

**f) Build and install fluent-kafka-plugin**  
[root@sys-77402 fluentd]# gem install fluent-plugin-webhdfs  
Building native extensions.  This could take a while...  
Successfully installed ffi-1.9.10  
Fetching: bzip2-ffi-1.0.0.gem (100%)  
Successfully installed bzip2-ffi-1.0.0  
Fetching: fluent-plugin-webhdfs-0.5.1.gem (100%)  
Successfully installed fluent-plugin-webhdfs-0.5.1  
Parsing documentation for ffi-1.9.10  
Installing ri documentation for ffi-1.9.10  
Parsing documentation for bzip2-ffi-1.0.0  
Installing ri documentation for bzip2-ffi-1.0.0   
Parsing documentation for fluent-plugin-webhdfs-0.5.1   
Installing ri documentation for fluent-plugin-webhdfs-0.5.1   
Done installing documentation for ffi, bzip2-ffi, fluent-plugin-webhdfs after 10 seconds   
3 gems installed   
[root@sys-77402 fluentd]#  

**f) Build and install fluent-plugin-webhdfs**   
[root@sys-77402 ~]# cd /tempdisk/software/fluentd/  
[root@sys-77402 fluentd]# gem install fluent-plugin-webhdfs  
Fetching: fluent-plugin-webhdfs-0.5.1.gem (100%)  
Successfully installed fluent-plugin-webhdfs-0.5.1  
Parsing documentation for fluent-plugin-webhdfs-0.5.1  
Installing ri documentation for fluent-plugin-webhdfs-0.5.1  
Done installing documentation for fluent-plugin-webhdfs after 0 seconds  
1 gem installed  
[root@sys-77402 fluentd]#  

