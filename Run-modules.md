To run the web module on the embedded tomcat : 
mvn -Dmaven.tomcat.port=8181 tomcat7:run-war -pl web

To run the rest module on the embedded tomcat : 
mvn -Dmaven.tomcat.port=8180 tomcat7:run-war -pl rest
