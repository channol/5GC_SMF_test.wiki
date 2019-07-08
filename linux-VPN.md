# 安装ppp pptp-linux pptpd
```
apt-get install ppp pptp-linux pptpd
```
思路：创建vpn连接，账号密码，启动；加路由。

root@smfsm:~# cat pptpd.sh

`#!/bin/bash`  
`ppp="$(ifconfig | grep ppp)"`  
`time="$(date)"`  
  
`if [ -z "$ppp" ]; then`    
        `pptpsetup --create vpn1 --server 172.0.11.230 --username ****** --password ****** --start`   
        `route add -net 172.0.20.0/24 gw 172.16.0.1`   
        `echo "$time start vpn connection" >> /var/log/vpn.log`    
`fi`
