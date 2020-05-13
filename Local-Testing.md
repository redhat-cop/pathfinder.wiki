Individual Components can be tested against server components using [Telepresence](http://Telepresence.io )

For example `telepresence --swap-deployment pathfinder-ui`

## Pathfinder UI

You can run a local copy of the UI by using the following command

`mvn clean package -DdisableTracking=true -DskipTests -Djetty.port=8083 jetty:run`

The jetty:run goal is configured to use the values in the web.xml by default to find the server at http://pathfinder-server:8080/api

However this can be changed by uncommenting the following lines in under the jetty-maven-plugin in the pom.xml

`<webAppConfig>
   <overrideDescriptor>src/main/webapp/WEB-INF/override-web.xml</overrideDescriptor>
 </webAppConfig>`
