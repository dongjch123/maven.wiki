Welcome to the maven wiki!
# maven
第一种方式： 在pom.xml中定义变量进行替换
<!-- 本地环境配置 -->
<profile>
<id>develop</id>
<activation>
<activeByDefault>true</activeByDefault>
</activation>
<properties>
<!-- 事件 -->
<pom.mq.address>10.10.10.10</pom.mq.address>
<pom.mq.username>aaaa</pom.mq.username>
<pom.mq.password>aaaa</pom.mq.password>
<pom.msg.clusterCode>mq_test</pom.msg.clusterCode>
<pom.event.manager.url>wwww.baidu.com/xxx/index.do</pom.event.manager.url>
<!-- mysql -->
<pom.jdbc.url><![CDATA[jdbc:mysql://10.10.10.10:3306/operations?useUnicode=true&characterEncoding=utf-8]]></pom.jdbc.url>
<pom.jdbc.username>test</pom.jdbc.username>
<pom.jdbc.password>test</pom.jdbc.password>
<pom.market.serverName>//localhost:8080</pom.market.serverName>
<pom.cloud.serverName>//localhost:8080</pom.cloud.serverName>
<pom.item.serverName>//localhost:8080</pom.item.serverName>
</properties>
</profile>

第二种情况：使用不同环境的配置文件进行替换

假如有三个不同的环境，本地开发环境dev，生产环境real，测试环境test
对应的有三个不同的配置文件
config-dev.properties
config-real.properties
config-test.properties

有一个总的配置文件 application.propertis，该文件中的变量值都是${}定义的变量，因此需要替换成上述三个文件中定义的变量替换
 
废话不说，直接上配置文件
<?xml version="1.0"?>
<project
xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd"
xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
<modelVersion>4.0.0</modelVersion>
<parent>
<groupId>com.yonyou.live</groupId>
<artifactId>broadcast-parent</artifactId>
<version>0.0.1-SNAPSHOT</version>
</parent>
<artifactId>broadcast-server</artifactId>
<name>broadcast-server</name>
<packaging>war</packaging>

<properties>
<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
<springframework.version>4.2.5.RELEASE</springframework.version>
</properties>
<dependencies>
<dependency>
<groupId>junit</groupId>
<artifactId>junit</artifactId>
<version>3.8.1</version>
<scope>test</scope>
</dependency>
</dependencies>
<build>
<finalName>broadcast-server</finalName>
<resources>
<resource>
<directory>resources</directory> 
//要替换变量的文件所在的文件夹 例如上面的application.properties
<filtering>true</filtering>
</resource>
</resources>
<plugins>
<plugin>
<groupId>org.apache.maven.plugins</groupId>
<artifactId>maven-war-plugin</artifactId>
<version>2.6</version>
<configuration>
<warName>broadcast-server</warName>
<webResources>
<resource>
<filtering>true</filtering>
<directory>src/main/webapp</directory>
<includes>
<include>**/web.xml</include>
</includes>
</resource>
</webResources>
<warSourceDirectory>src/main/webapp</warSourceDirectory>
<webXml>src/main/webapp/WEB-INF/web.xml</webXml>
<failOnMissingWebXml>false</failOnMissingWebXml>
</configuration>
</plugin>
<plugin>
<groupId>org.apache.maven.plugins</groupId>
<artifactId>maven-compiler-plugin</artifactId>
<version>3.3</version>
<configuration>
<source>1.8</source>
<target>1.8</target>
</configuration>
</plugin>
<!-- resources插件 -->
<plugin>
<groupId>org.apache.maven.plugins</groupId>
<artifactId>maven-resources-plugin</artifactId>
<version>2.6</version>
</plugin>

</plugins>
</build>
<profiles>
<!-- 本地环境配置 -->
<profile>
<id>real</id>
<activation>
<activeByDefault>true</activeByDefault>
</activation>
<properties>
<env>real</env>
</properties>
<build>
<filters>
<filter>src/main/package/config-${env}.properties</filter>
</filters>
</build>
</profile>
<!-- 本地环境配置 -->
<profile>
<id>test</id>
<activation>
<activeByDefault>true</activeByDefault>
</activation>
<properties>
<env>test</env>
</properties>
<build>
<filters>
<filter>src/main/package/config-${env}.properties</filter> //目的变量所在的文件， 上面所示的config-dev.propertie、config-real.properties、 config-test.properties文件中的一个
</filters>
</build>
</profile>
<!-- 本地环境配置 -->
<profile>
<id>dev</id>
<activation>
<activeByDefault>true</activeByDefault>
</activation>
<properties>
<env>dev</env>
</properties>
<build>
<filters>
<filter>src/main/package/config-${env}.properties</filter>
</filters>
</build>
</profile>
</profiles>
</project>
注意： 上面特殊颜色标记的两段，一个是要替换变量的文件的目录，一个是环境变量所在目录
