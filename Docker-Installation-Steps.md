Follow below steps for installing Docker-CE (Community Edition) on CentOS 7 OS.

sudo yum remove docker docker-client docker-client-latest docker-common docker-latest docker-latest-logrotate docker-logrotate docker-engine

sudo yum install -y yum-utils device-mapper-persistent-data lvm2

sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo

sudo yum install docker-ce docker-ce-cli containerd.io

sudo systemctl start docker

docker --version

sudo docker run hello-world

The last command, if run successfully will confirm that Docker is correctly installed on your system or not.

======================================

   1. 1. * *  1  exit
1. 1. * *     2  docker ps
1. 1. * *     3  docker ps -a
1. 1. * *     4  docker system df
1. 1. * *     5  docker ps -aq
1. 1. * *     6  docker ps -lq
1. 1. * *     7  docker run -it centos /bin/bash
1. 1. * *     8  docker system df
1. 1. * *     9  docker run -it centos /bin/bash
1. 1. * *    10  docker run jptazzo/clock
1. 1. * *    11  docker run jpetazzo/clock
1. 1. * *    12  docker run -d jpetazzo/clock
1. 1. * *    13  docker ps
1. 1. * *    14  docker logs charming_payne
1. 1. * *    15  docker logs -3 charming_payne
1. 1. * *    16  docker logs --tail 3 charming_payne
1. 1. * *    17  docker logs --tail 1 charming_payne
1. 1. * *    18  docker logs --tail 1 --follow charming_payne
1. 1. * *    19  docker ps -a
1. 1. * *    20  docker rm a974f1b11ed0
1. 1. * *    21  docker rm 9ceb961bdd67
1. 1. * *    22  docker kill 9ceb961bdd67
1. 1. * *    23  docker rm 9ceb961bdd67
1. 1. * *    24  docker ps -a
1. 1. * *    25  docker start bbb0d5913dd3
1. 1. * *    26  docker ps
1. 1. * *    27  docker exec -i -t bbb0d5913dd3 /bin/bash
1. 1. * *    28  docker start -i 1f837c03dd6a
1. 1. * *    29  history
