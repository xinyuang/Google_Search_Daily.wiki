Welcome to the Google_Search_Daily wiki!  
# Setup  
First, install node, npm and yarn  
Then  
`cd ~/Google_Search_Daiy`  
`mvn clean install -U`  
`mvn spring-boot:run`  
`cd ~/src/main/app`  
`yarn install`  
`yarn start`  


# Update  
To update packages:  
`npm update`  
`yarn upgrade`  

To use material-UI:  
`yarn add @material-ui/core`  
`yarn add @material-ui/icons`  


If mySQL cannot be connected, try:  
`netstat -ln | grep -o -m 1 -E '\S*mysqld?\.sock'`  
`ln -s /var/mysql/mysql.sock /tmp/mysql.sock`  

If mnv build failed, try:  
add `
            <plugin>
			    <groupId>org.apache.maven.plugins</groupId>
			    <artifactId>maven-surefire-plugin</artifactId>
			    <version>2.19.1</version>
			    <configuration>
			        <testFailureIgnore>true</testFailureIgnore>
			    </configuration>
	        </plugin>
`
to the pom.xml

Some useful links 
react ui component  
https://ant.design/components/layout/  
 
jpa example  
https://docs.spring.io/spring-data/jpa/docs/current/reference/html/#jpa.repositories  

log issue  
https://www.tutorialspoint.com/spring_boot/spring_boot_logging.html  

api link  
https://docs.microsoft.com/en-us/rest/api/cognitiveservices-bingsearch/bing-news-api-v7-reference  

model design  
https://vladmihalcea.com/the-best-way-to-map-a-composite-primary-key-with-jpa-and-hibernate/

jpa query  
https://docs.spring.io/spring-data/jpa/docs/current/reference/html/#reference  

jwt intro  
https://jwt.io/introduction/  
https://www.javainuse.com/spring/boot-jwt-mysql  