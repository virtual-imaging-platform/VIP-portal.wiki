build and deploy the VIP Portal application using Docker and Maven
# 1. Run the Docker Container
`docker run -it --name vip -p 8080:8080 viplatform/vip-portal:latest`

# 2. Build the Application

Use Maven to build the project and generate the .war file:
`mvn clean install `

## # To skipp tests
`mvn clean install -DskipTests`

3. Copy the WAR File to the Container

Transfer the generated WAR file into the Docker container:
`docker cp vip-portal/target/vip-portal-4.6.1.war vip:/vip/tomcat/webapps/ROOT.war`

# 4. Remove the Existing Deployment

Delete the existing ROOT application inside the container:
`docker exec vip rm -rf /vip/tomcat/webapps/ROOT`

# 5. Restart the Container

Restart the container to apply the new deployment:
`docker restart vip`

After restarting, the updated application will be available at:

http://localhost:8080