1.需要设置一个运行时的CATALINA_HOME目录，你需要下载一个tomcat软件的压缩包，由于我选择的是apache-tomcat-8.0.43-src的源代码，下载对应的tomcat版本，tomcat下载地址
2.和apache-tomcat-8.0.43-src这个目录的上层目录上，建一个和该目录平行的目录catalina-home，将tomcat软件解压后，在解压的目录下，将以下目录拷贝到catalina-home中：
bin
conf
lib
logs
temp
webapps
work
在本地的目录结构是这样的：
－－
｜－apache-tomcat-8.0.43-src
｜－catalina-home

3.在idea的右上角找到run这个按钮，旁边有Edit Configurations...这个选项，点击它。得到一个弹出框。

在Man class:中填入，org.apache.catalina.startup.Bootstrap
在VM options:中填入，你刚刚设置catalina-home路径，我的是：-Dcatalina.home="/Users/helanzhou/Documents/helanzhou/java/Tomcat/tomcat8/catalina-home"
Working directory是默认的，不用管
Use class path of module里选择Tomcat8.0，这个和你在pom.xml中的配置有关
JRE，我选择的是1.8

4.保存上面的配置，然后在右上角选择run，这个时候，可以启动起来了，你可以在控制台上看到下图的启动日志：
