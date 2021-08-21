先进入容器的内容
docker exec -it 容器 /bin/bash
然后分别执行这两条命令 就可以使用vim编辑文件

apt-get update
1
apt-get install -y vim
1
评论说使用apt-get update 出现bash: apt-get: command not found
可以把apt-get换成yum试一下
————————————————
版权声明：本文为CSDN博主「科代表」的原创文章，遵循 CC 4.0 BY-SA 版权协议，转载请附上原文出处链接及本声明。
原文链接：https://blog.csdn.net/weixin_43569697/article/details/90649130




命令连接redis  .   docker exec -ti fbbd218bfd63 redis-cli 
docker exec -ti d0b86 redis-cli



d
docker exec -ti d0b86 redis-cli -h localhost -p 6379
docker exec -ti d0b86 redis-cli -h 127.0.0.1 -p 6379
docker exec -ti d0b86 redis-cli -h 172.17.0.3 -p 6379