Welcome to the personal-nexus wiki!
## 搭建个人nexus3(通过docker安装nexus)
* 打开网站 https://hub.docker.com/r/sonatype/nexus3/
* docker pull sonatype/nexus3
* 运行nexus镜像  docker run -d -p 8081:8081 --name nexus sonatype/nexus3（本地端口8081映射到8081，前面是客户端，后面是容器）
* docker logs -f nexus （查看是否已经启动成功，可能需要20秒钟左右）
* 打开页面 http://localhost:8081/
* 登录 admin  admin123
* 修改密码 设置->用户->添加用户（上面的系统用户，下面是匿名用户）


