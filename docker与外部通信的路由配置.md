在docker 的主机上：

`iptables -I DOCKER-USER  --dst 172.17.0.0/16 -j ACCEPT`    
`iptables -I DOCKER-USER  --dst 168.35.0.0/16 -j ACCEPT`

在upf 的主机上:

`route add -host 172.17.0.2 gw 172.0.10.61`