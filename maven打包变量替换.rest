第一种方式： 在pom.xml中定义变量进行替换</br>
&lt;!-- 本地环境配置 --&gt;</br>
&lt;profile&gt;</br>
&lt;id&gt;develop&lt;/id&gt;</br>
&lt;activation&gt;</br>
&lt;activeByDefault&gt;true&lt;/activeByDefault&gt;</br>
&lt;/activation&gt;</br>
&lt;properties&gt;</br>
&lt;!-- 事件 --&gt;</br>
&lt;pom.mq.address&gt;10.10.10.10&lt;/pom.mq.address&gt;</br>
&lt;pom.mq.username&gt;aaaa&lt;/pom.mq.username&gt;</br>
&lt;pom.mq.password&gt;aaaa&lt;/pom.mq.password&gt;</br>
&lt;pom.msg.clusterCode&gt;mq_test&lt;/pom.msg.clusterCode&gt;</br>
&lt;pom.event.manager.url&gt;wwww.baidu.com/xxx/index.do&lt;/pom.event.manager.url&gt;</br>
&lt;!-- mysql --&gt;</br>
&lt;pom.jdbc.url&gt;&lt;![CDATA[jdbc:mysql://10.10.10.10:3306/operations?useUnicode=true&characterEncoding=utf-8]]&gt;&lt;/pom.jdbc.url&gt;</br>
&lt;pom.jdbc.username&gt;test&lt;/pom.jdbc.username&gt;</br>
&lt;pom.jdbc.password&gt;test&lt;/pom.jdbc.password&gt;</br>
&lt;pom.market.serverName&gt;//localhost:8080&lt;/pom.market.serverName&gt;</br>
&lt;pom.cloud.serverName&gt;//localhost:8080&lt;/pom.cloud.serverName&gt;</br>
&lt;pom.item.serverName&gt;//localhost:8080&lt;/pom.item.serverName&gt;</br>
&lt;/properties&gt;</br>
&lt;/profile&gt;</br>

第二种情况：使用不同环境的配置文件进行替换</br>

假如有三个不同的环境，本地开发环境dev，生产环境real，测试环境test</br>
对应的有三个不同的配置文件</br>
config-dev.properties</br>
config-real.properties</br>
config-test.properties</br>

有一个总的配置文件 application.propertis，该文件中的变量值都是${}定义的变量，因此需要替换成上述三个文件中定义的变量替换</br>

废话不说，直接上配置文件</br>
&lt;?xml version="1.0"?&gt;</br>
&lt;project</br>
xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd"</br>
xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"&gt;</br>
&lt;modelVersion&gt;4.0.0&lt;/modelVersion&gt;</br>
&lt;parent&gt;</br>
&lt;groupId&gt;com.yonyou.live&lt;/groupId&gt;</br>
&lt;artifactId&gt;broadcast-parent&lt;/artifactId&gt;</br>
&lt;version&gt;0.0.1-SNAPSHOT&lt;/version&gt;</br>
&lt;/parent&gt;</br>
&lt;artifactId&gt;broadcast-server&lt;/artifactId&gt;</br>
&lt;name&gt;broadcast-server&lt;/name&gt;</br>
&lt;packaging&gt;war&lt;/packaging&gt;</br>

&lt;properties&gt;</br>
&lt;project.build.sourceEncoding&gt;UTF-8&lt;/project.build.sourceEncoding&gt;</br>
&lt;springframework.version&gt;4.2.5.RELEASE&lt;/springframework.version&gt;</br>
&lt;/properties&gt;</br>
&lt;dependencies&gt;</br>
&lt;dependency&gt;</br>
&lt;groupId&gt;junit&lt;/groupId&gt;</br>
&lt;artifactId&gt;junit&lt;/artifactId&gt;</br>
&lt;version&gt;3.8.1&lt;/version&gt;</br>
&lt;scope&gt;test&lt;/scope&gt;</br>
&lt;/dependency&gt;</br>
&lt;/dependencies&gt;</br>
&lt;build&gt;</br>
&lt;finalName&gt;broadcast-server&lt;/finalName&gt;</br>
&lt;resources&gt;</br>
&lt;resource&gt;</br>
&lt;directory&gt;resources&lt;/directory&gt; </br>
//要替换变量的文件所在的文件夹 例如上面的application.properties</br>
&lt;filtering&gt;true&lt;/filtering&gt;</br>
&lt;/resource&gt;</br>
&lt;/resources&gt;</br>
&lt;plugins&gt;</br>
&lt;plugin&gt;</br>
&lt;groupId&gt;org.apache.maven.plugins&lt;/groupId&gt;</br>
&lt;artifactId&gt;maven-war-plugin&lt;/artifactId&gt;</br>
&lt;version&gt;2.6&lt;/version&gt;</br>
&lt;configuration&gt;</br></br>
&lt;warName&gt;broadcast-server&lt;/warName&gt;</br>
&lt;webResources&gt;</br>
&lt;resource&gt;</br>
&lt;filtering&gt;true&lt;/filtering&gt;</br>
&lt;directory&gt;src/main/webapp&lt;/directory&gt;</br>
&lt;includes&gt;</br>
&lt;include&gt;**/web.xml&lt;/include&gt;</br>
&lt;/includes&gt;</br>
&lt;/resource&gt;</br>
&lt;/webResources&gt;
&lt;warSourceDirectory&gt;src/main/webapp&lt;/warSourceDirectory&gt;</br>
&lt;webXml&gt;src/main/webapp/WEB-INF/web.xml&lt;/webXml&gt;</br>
&lt;failOnMissingWebXml&gt;false&lt;/failOnMissingWebXml&gt;</br>
&lt;/configuration&gt;</br>
&lt;/plugin&gt;</br>
&lt;plugin&gt;</br>
&lt;groupId&gt;org.apache.maven.plugins&lt;/groupId&gt;</br>
&lt;artifactId&gt;maven-compiler-plugin&lt;/artifactId&gt;</br>
&lt;version&gt;3.3&lt;/version&gt;</br>
&lt;configuration&gt;</br>
&lt;source&gt;1.8&lt;/source&gt;</br>
&lt;target&gt;1.8&lt;/target&gt;</br>
&lt;/configuration&gt;</br>
&lt;/plugin&gt;</br>
&lt;!-- resources插件 --&gt;</br></br>
&lt;plugin&gt;</br>
&lt;groupId&gt;org.apache.maven.plugins&lt;/groupId&gt;</br>
&lt;artifactId&gt;maven-resources-plugin&lt;/artifactId&gt;</br>
&lt;version&gt;2.6&lt;/version&gt;</br>
&lt;/plugin&gt;</br>

&lt;/plugins&gt;</br>
&lt;/build&gt;</br>
&lt;profiles&gt;</br>
&lt;!-- 本地环境配置 --&gt;</br>
&lt;profile&gt;</br>
&lt;id&gt;real&lt;/id&gt;</br>
&lt;activation&gt;</br>
&lt;activeByDefault&gt;true&lt;/activeByDefault&gt;</br>
&lt;/activation&gt;</br>
&lt;properties&gt;</br>
&lt;env&gt;real&lt;/env&gt;</br>
&lt;/properties&gt;</br>
&lt;build&gt;</br>
&lt;filters&gt;</br>
&lt;filter&gt;src/main/package/config-${env}.properties&lt;/filter&gt;</br>
&lt;/filters&gt;</br>
&lt;/build&gt;</br>
&lt;/profile&gt;</br>
&lt;!-- 本地环境配置 --&gt;</br>
&lt;profile&gt;</br>
&lt;id&gt;test&lt;/id&gt;</br>
&lt;activation&gt;</br>
&lt;activeByDefault&gt;true&lt;/activeByDefault&gt;</br>
&lt;/activation&gt;</br>
&lt;properties&gt;</br>
&lt;env&gt;test&lt;/env&gt;</br>
&lt;/properties&gt;</br>
&lt;build&gt;</br>
&lt;filters&gt;</br>
&lt;filter&gt;src/main/package/config-${env}.properties&lt;/filter&gt; //目的变量所在的文件， 上面所示的config-dev.propertie、config-real.properties、 config-test.properties文件中的一个</br>
&lt;/filters&gt;</br>
&lt;/build&gt;</br>
&lt;/profile&gt;</br>
&lt;!-- 本地环境配置 --&gt;</br>
&lt;profile&gt;</br>
&lt;id&gt;dev&lt;/id&gt;</br>
&lt;activation&gt;</br>
&lt;activeByDefault&gt;true&lt;/activeByDefault&gt;</br>
&lt;/activation&gt;</br>
&lt;properties&gt;</br>
&lt;env&gt;dev&lt;/env&gt;</br>
&lt;/properties&gt;</br>
&lt;build&gt;</br>
&lt;filters&gt;</br>
&lt;filter&gt;src/main/package/config-${env}.properties&lt;/filter&gt;</br>
&lt;/filters&gt;</br>
&lt;/build&gt;</br>
&lt;/profile&gt;</br>
&lt;/profiles&gt;</br>
&lt;/project&gt;</br>
注意： 上面特殊颜色标记的两段，一个是要替换变量的文件的目录，一个是环境变量所在目录</br>