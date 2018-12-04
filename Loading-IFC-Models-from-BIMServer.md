 sudo apt install tomcat8
 wget https://github.com/opensourceBIM/BIMserver/releases/download/v1.5.101/bimserverwar-1.5.101.war …
 sudo cp bimserverwar-1.5.101.war  /var/lib/tomcat8/webapps/bimserver.war
 sudo /etc/init.d/tomcat8 restart

 But you do need to change the amount of RAM tomcat can use since bimserver is quite greedy.
 Edit /etc/default/tomcat8 and put a -Xmx4g somewhere in the JAVA_OPTS for example for 4 GB of RAM

 http://localhost:8080/bimserver/

 1. Get BIMServer 1.5.101
 Download https://github.com/opensourceBIM/BIMserver/releases/tag/1.4.0-FINAL-2015-09-12
 Run it:
 java -jar bimserver-1.4.0-FINAL-2015-09-12.jar
 Load an IFC model:

 http://localhost:8080/bimserver/