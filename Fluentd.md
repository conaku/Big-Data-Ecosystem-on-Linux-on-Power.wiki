* Fluentd is data Collector for unified logging layer . Fluentd decouples data sources from backend systems by providing a unified logging layer in between. This layer allows developers and data analysts to utilize many types of logs as they are generated. Just as importantly, it mitigates the risk of "bad data" slowing down and misinforming your organization.A unified logging layer lets you and your organization make better use of data and iterate more quickly on your software.

* Fluentd is Apache 2.0 Licensed, fully open source software

* Below are the steps to build fluentd on linux-on-power  

Linux Distro : RHEL 7.1 PPC64LE  
fluentd version : 0.12.20  

a) Install below dependencies  
sudo yum install git ruby gcc gcc-c++ kernel-devel ruby-devel openssl make tzdata  

b) Build Ruby 2.3.0  

c) Setup ruby and gem paths  
export GEM_HOME=/home/<USER>/.gem/ruby  
export PATH=/home/<USER>/.gem/ruby/bin:$PATH

d) Build and install latest fluentd gem and dependencies  
$ gem install fluentd  

e) validate the installation  
list the pre-configured gems :  
$ gem list fluentd  