1. Disable ipv6 from all nodes    
        vi /etc/sysctl.conf
        add ---->
        #disable ipv6
        net.ipv6.conf.all.disable_ipv6 = 1
        net.ipv6.conf.default.disable_ipv6 = 1
        net.ipv6.conf.lo.disable_ipv6 = 1
      