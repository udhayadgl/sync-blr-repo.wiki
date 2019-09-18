Follow below steps for installing Docker-CE (Community Edition) on CentOS 7 OS.

sudo yum remove docker docker-client docker-client-latest docker-common docker-latest docker-latest-logrotate docker-logrotate docker-engine

sudo yum install -y yum-utils device-mapper-persistent-data lvm2

sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo

sudo yum install docker-ce docker-ce-cli containerd.io

sudo systemctl start docker

docker --version

sudo docker run hello-world

The last command, if run successfully will confirm that Docker is correctly installed on your system or not.

3ce8e2dd161e
======================================
    1  exit
    2  docker ps
    3  docker ps -a
    4  docker system df
    5  docker ps -aq
    6  docker ps -lq
    7  docker run -it centos /bin/bash
    8  docker system df
    9  docker run -it centos /bin/bash
   10  docker run jptazzo/clock
   11  docker run jpetazzo/clock
   12  docker run -d jpetazzo/clock
   13  docker ps
   14  docker logs charming_payne
   15  docker logs -3 charming_payne
   16  docker logs --tail 3 charming_payne
   17  docker logs --tail 1 charming_payne
   18  docker logs --tail 1 --follow charming_payne
   19  docker ps -a
   20  docker rm a974f1b11ed0
   21  docker rm 9ceb961bdd67
   22  docker kill 9ceb961bdd67
   23  docker rm 9ceb961bdd67
   24  docker ps -a
   25  docker start bbb0d5913dd3
   26  docker ps
   27  docker exec -i -t bbb0d5913dd3 /bin/bash
   28  docker start -i 1f837c03dd6a
   29  history
