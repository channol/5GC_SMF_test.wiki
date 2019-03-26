## redis

`docker run -itd --rm --name redis -p 6379:6379 redis redis-server`

## etcd

`docker run -itd --rm --name etcd -p 2379:2379 -p 4001:4001 quay.io/coreos/etcd etcd -listen-client-urls http://0.0.0.0:2379 -advertise-client-urls http://etcd-srv:2379`

## smfsm

`docker run --privileged --cap-add SYS_PTRACE --name smfsm --rm -it smfsm`

## smfsim

`docker run --privileged --cap-add SYS_PTRACE --name smfsim --rm -it smfsm`

## build cmd：

`docker build -t smfsm -f Dockerfile.tester .`

## docker ip

`docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' container_name`


