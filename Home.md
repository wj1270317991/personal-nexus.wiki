Welcome to the personal-nexus wiki!
## 搭建个人nexus3(通过docker安装nexus)
* 打开网站 https://hub.docker.com/r/sonatype/nexus3/
* docker pull sonatype/nexus3
* 运行nexus镜像  docker run -d -p 8081:8081 --name nexus sonatype/nexus3（本地端口8081映射到8081，前面是客户端，后面是容器）
* docker logs -f nexus （查看是否已经启动成功，可能需要20秒钟左右）
* 打开页面 http://localhost:8081/
* 登录 admin  admin123
* 修改密码 设置->用户->添加用户（上面的系统用户，下面是匿名用户）

## 配置 .m2 里面的setting.xml (如果没有的话就添加)

```
<?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">

    <!-- the path to the local repository - defaults to ~/.m2/repository
   -->
    <!-- <localRepository>/path/to/local/repo</localRepository>
    -->
    <mirrors>
        <mirror> <!--Send all requests to the public group -->
            <id>nexus</id>
            <mirrorOf>*</mirrorOf>
            <url>http://localhost:8081/repository/maven-public</url>
        </mirror>
    </mirrors>
    <activeProfiles>
        <!--make the profile active all the time -->
        <activeProfile>nexus</activeProfile>
    </activeProfiles>
    <profiles>
        <profile>
            <id>nexus</id>
            <!--Override the repository (and pluginRepository) "central" from the Maven Super POM
                to activate snapshots for both! -->
            <repositories>
                <repository>
                    <id>central</id>
                    <url>http://localhost:8081/repository/maven-public/</url>
                    <releases>
                        <enabled>true</enabled>
                    </releases>
                    <snapshots>
                        <enabled>true</enabled>
                    </snapshots>
                </repository>
            </repositories>
            <pluginRepositories>
                <pluginRepository>
                    <id>central</id>
                    <url>http://localhost:8081/repository/maven-public/</url>
                    <releases>
                        <enabled>true</enabled>
                    </releases>
                    <snapshots>
                        <enabled>true</enabled>
                    </snapshots>
                </pluginRepository>
            </pluginRepositories>
        </profile>
    </profiles>

    

    <pluginGroups>
        <pluginGroup>org.sonatype.plugins</pluginGroup>
    </pluginGroups>
    <servers>
        <server>
            <id>nexus</id>
            <username>wj</username>
            <password>wj123</password>
        </server>
    </servers>


</settings>
```

