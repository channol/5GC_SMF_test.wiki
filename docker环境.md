# 安装docker
首先需要在任意一台ubuntu设备上安装docker，可以通过172.0.5.75来安装，有两个命令：

`curl -s 172.0.5.75/tools/installer/docker/ubuntu/trusty/ | bash`  
`curl -s 172.0.5.75/tools/installer/docker/ | sh`

第二个命令是升级版，可以自动识别系统版本，建议使用第二个命令
 
# hosts
修改/etc/hosts，用于从美国gitlab下载docker镜像

增加以下几行：

`50.206.125.231  gitlab.casa-systems.com`  
`50.206.125.231  *.gitlab.casa-systems.com`  
`50.206.125.231  registry.gitlab.casa-systems.com`

新专网地址：  

`172.25.2.42  *.gitlab.casa-systems.com`  
`172.25.2.42  gitlab.casa-systems.com`  
`172.25.2.42  registry.gitlab.casa-systems.com`  
 
同时也可修改windows的hosts，浏览器可访问美国gitlab

`C:\Windows\System32\drivers\etc\hosts`

增加以下几行：

`50.206.125.231  gitlab.casa-systems.com`  
`50.206.125.231  *.gitlab.casa-systems.com`  
`50.206.125.231  registry.gitlab.casa-systems.com`
 

# 证书
把certs.d.zip解压释放到/etc/docker（很重要，里面放着证书，没有就连不上gitlab）

`root@CASA-MOBILE:/etc/docker# ll`  
`total 32`  
`drwx------   3 root root  4096 Oct 10 09:12 ./`  
`drwxr-xr-x 117 root root 12288 Oct  9 16:55 ../`  
`drwxr-xr-x   3 root root  4096 Oct  9 17:06 certs.d/`  
`-rw-------   1 root root   244 Oct  9 16:13 key.json`

# 创建网络

 1.创建一个运行的网络环境 (当不使用创建网络环境时，容器默认桥接到docker 0 接口，这里根据自身的需求是否创建，如果不使用创建时 ，以下的 docker run 命令中可以将 --network test-nw 去掉)！！！！！

Create network:  
`docker network create --driver=bridge --subnet=168.25.25.0/24 --gateway=168.25.25.1 test-nw`

可以使用查看命令：

`docker network ls`

docker 75库：  
`docker pull 172.0.5.75:5000/mobility/smfsm`