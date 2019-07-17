# network桥接bridge目录及配置
```
/etc/netplan/*.yml 
```
```
# This file describes the network interfaces available on your system
# For more information, see netplan(5).
network:
    version: 2
    renderer: networkd
    ethernets:
      ens3:
        addresses: [172.0.10.132/24, '172:0:10::132/64']
        gateway4: 172.0.10.1
        gateway6: '172:0:14::1'
        nameservers:
          addresses: [114.114.114.114]
        dhcp4: no
        dhcp6: no
        optional: no
      ens4:
        dhcp4: no
        dhcp6: no
    bridges:
      br1:
        dhcp4: no
        dhcp6: no
        interfaces: [ens4]
        addresses: [172.5.5.1/24, '172:5::1/64']
```
# 启动命令：
`sudo netplan apply`

# Ubuntu18.04 修改DNS

`sudo vim /etc/systemd/resolved.conf`
修改如下：
```
[Resolve]

DNS=119.29.29.29
```
保存退出后
```
systemctl restart systemd-resolved.service
```