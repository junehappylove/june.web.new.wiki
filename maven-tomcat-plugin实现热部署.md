# 总共分为五步:

>1. 在tomcat中配置用户权限,即添加管理员帐号
>1. 在maven中添加server,配置tomcat的管理员帐号密码
>1. 在project中添加插件,以及maven中配置的server,
>1. 设置部署命令
>1. 进行部署
>1. 附相关错误及解决办法

## 下面进行分步骤讲解:

### 一.在tomcat中配置用户权限,即添加管理员帐号.

我们需要实现热部署,自然就需要通过maven操作tomcat,所以就需要maven取得操作tomcat的权限,现在这一步就是配置tomcat的可操作权限.

在tomcat的安装目录下,修改conf / tomcat-user.xml文件,在<tomcat-users> 节点下面增加如下配置:
```xml
<role rolename="manager-gui" />  
<role rolename="manager-script" />  
<user username="tomcat" password="tomcat" roles="manager-gui, manager-script" />  
```

### 二.在maven中添加server,配置tomcat的管理员帐号密码
现在tomcat开启了权限,maven既然要操作tomcat,那么maven就要拿到tomcat的管理员帐号和密码才能够使用.

在maven的安装目录下,修改conf / setting.xml文件.在<server> 节点下面增加如下配置:

```xml
<server>    
       <id>admin</id>    
       <username>tomcat</username>    
       <password>tomcat</password>    
</server>    
```

### 三.在project中添加插件,以及maven中配置的server,
现在maven已经拥有操作tomcat的权限了,但是这两者之间想要通信的话还需要一个桥梁,那就是在maven中配置tomcat插件.

修改项目的pom.xml文件,在<build> 节点下面增加如下配置:

```xml
<plugins>  
            <!-- 第一种方式: apache官方tomcat插件,支持deploy -->  
            <plugin>  
                <groupId>org.apache.tomcat.maven</groupId>  
                <artifactId>tomcat7-maven-plugin</artifactId>  
                <version>2.0-SNAPSHOT</version>  
                <configuration>  
                    <url>http://localhost:8080/manager/text</url>  
                    <server>admin</server>  
                </configuration>  
            </plugin>  
            <!-- 第二种方式: 第三方tomcat插件,支持redeploy -->  
            <plugin>  
                <groupId>org.codehaus.mojo</groupId>  
                <artifactId>tomcat-maven-plugin</artifactId>  
                <version>1.1</version>  
                <configuration>  
                    <url>http://localhost:8080/manager/text</url>  
                    <server>admin</server>  
                    <ignorePackaging>true</ignorePackaging>  
                </configuration>  
            </plugin>  
</plugins>  
```

对于以上插件,网上有两种,经过测试都是可以用的,但是注意,以上的配置只能用于tomcat7,如果要用tomcat6的话,需要配置成如下方式:
```xml 
<plugins>  
            <!-- apache官方tomcat插件,支持deploy -->  
            <plugin>  
                <groupId>org.apache.tomcat.maven</groupId>  
                <artifactId>tomcat6-maven-plugin</artifactId>  
                <version>2.0-SNAPSHOT</version>  
                <configuration>  
                    <url>http://localhost:8080/manager/html</url>  
                    <server>admin</server>  
                </configuration>  
            </plugin>  
            <!-- 第三方tomcat插件,支持redeploy -->  
            <plugin>  
                <groupId>org.codehaus.mojo</groupId>  
                <artifactId>tomcat-maven-plugin</artifactId>  
                <version>1.1</version>  
                <configuration>  
                    <url>http://localhost:8080/manager</url>  
                    <server>admin</server>  
                    <ignorePackaging>true</ignorePackaging>  
                </configuration>  
            </plugin>  
</plugins>  
```

不论是tomcat7还是tomcat6,只要用到其中一种插件就行了.但是这两种插件还是有区别的:
第一种是apache官方的插件,支持deploy命令,如果已经部署到tomcat容器,第二次部署的时候就会报错,提示该项目已经部署.

第二种是第三方的插件,可以使用redeploy命令,可以重复部署
同时,请在<project>节点下增加仓库配置,不然可能插件找不到,导致报错:

```xml 
<repositories>  
        <repository>  
            <id>people.apache.snapshots</id>  
            <url>  
                http://repository.apache.org/content/groups/snapshots-group/  
            </url>  
            <releases>  
                <enabled>false</enabled>  
            </releases>  
            <snapshots>  
                <enabled>true</enabled>  
            </snapshots>  
        </repository>  
    </repositories>  
  
    <pluginRepositories>  
        <pluginRepository>  
            <id>apache.snapshots</id>  
            <name>Apache Snapshots</name>  
            <url>http://repository.apache.org/content/groups/snapshots-group/</url>  
            <releases>  
                <enabled>false</enabled>  
            </releases>  
            <snapshots>  
                <enabled>true</enabled>  
            </snapshots>  
        </pluginRepository>  
    </pluginRepositories>  
```


### 四.设置部署命令

一般使用搜是在eclipse中,可以右键点击需要部署的项目,Run as -> Run configurations -> maven build -> 右键 new,这样配置一个新的maven命令
具体配置命令方法:

>1. 在base directory中选择自己的项目
>1. Goals的配置

如果使用apache的官方插件,那么就用 "tomcat7:deploy" 命令

如果使用第三方插件,那么就用 "tomcat:redeploy"命令


### 五.进行部署

右键自己的项目,Run as -> Maven build即可.

注:

有些同学不习惯使用IDE,那么在命令行中使用maven实现部署也是一样的.

通过命令行进入到自己的项目文件夹下,使用mvn命令,例如: mvn tomcat7:deploy


附相关错误及解决办法:

>1. Connection refused错误

    报错信息如下：
    [ERROR]Failed to execute goal org.apache.tomcat.maven: tomcat7-maven-plugin: 2.0- SNAPSHOT: deploy (default-cli) on project helloworld: Cannot invoke Tomcat manager: Connection refused: connect -> [Help 1]
    原因：未启动Tomcat服务器
    解决办法：先启动Tomcat服务器再选择Run
>2. 401错误

    报错信息如下:
    [ERROR] Failed to execute goal org.apache.tomcat.maven:tomcat7-maven-plugin: 2.0-SNAPSHOT:deploy (default-cli) on project helloworld: Cannot invoke Tomcat manager: Server returned HTTP response code: 401 for URL: http://localhost:8080/manager/text/deploy?path=%2Fhelloworld -> [Help 1]
    原因：权限问题
    解决办法在$CATALINA_BASE/conf/tomcat-users.xml，
    如D:\apache-tomcat-7.0.34\conf\tomcat-users.xml文件中添加权限
    <role rolename=”manager”/>
    <user username=”admin” password=”admin” roles=”manager”/>
    修改pom.xml文件，在<configuration>  </configuration>中添加
    <username>admin</username>  <password>admin</password>
>3. 403错误

    报错信息如下：
    [ERROR] Failed to execute goal org.apache.tomcat.maven:tomcat7-maven-plugin: 2.0-SNAPSHOT:deploy (default-cli) on project helloworld: Cannot invoke Tomcat manager: Server returned HTTP response code: 403 for URL: http://localhost:8080/manager/html/deploy?path=%2Fhelloworld -> [Help 1]
    原因：产生该问题有可能因为两个原因，具体参见解决办法
    解决办法：
    >>1. 如果使用的是Tomcat 7，需要修改pom.xml中部署的url地址，将<url>http://localhost:8080/manager</url>改<url>http://localhost:8080/manager/text</url>
    >>1. 给tomcat用户权限分配上，需要同时具备manager-gui和manager-script权限，我在遇到该问题时，就是忘了分配manager-script权限。
    正确的conf/tomcat-users.xml配置应为：
        ```xml
            <tomcat-users>
            <role rolename="manager-gui"/>
            <role rolename="manager-script"/>
            <user username="admin” password="admin" roles="manager-gui, manager-script"/>
            </tomcat-users>
        ```
