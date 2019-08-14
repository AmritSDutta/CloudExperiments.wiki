# Welcome to the CloudExperiments wiki!
# Project : **gkeemailing**
1. Create blank Spring boot project , with web as dependency.
2. Modify the blank project as required.

3. Expose at least one endpoint for testing (REST service.)

4. create docker file as in the repo.

5. Build your container image using Cloud Build to build and docker push, but it happens on GCP. Replace PROJECT_ID  

   `gcloud builds submit --tag gcr.io/[ProjectID]/gkeemailing`

6. Create the cluster. Replace YOUR_GCP_ZONE

   `sudo gcloud container clusters create gkeemailing \`

   `--num-nodes 1 \`

   `--enable-basic-auth \`

   `--issue-client-certificate \`

   `--zone asia-south1 \`

   `--no-enable-autoupgrade`

7. verify

    `kubectl get nodes`

8. Create the deployment.yaml (as in the proj), deploy and verify.

   `sudo kubectl apply -f deployment.yaml`

   `sudo kubectl get deployments`

   `sudo kubectl get pods`

9. Create the file service.yaml, apply and verify.

     `sudo kubectl apply -f service.yaml`

     `sudo kubectl get services`

10. findout the External IP , and access it. for test-

     `curl [EXTERNAL_IP]`

11. Using secret -

    a) Define a secret.yaml file as in the codebase. Secret should be converted to Base64 encoding.

    b) in application.yaml file of Spring boot app, mention as follow-
 
           sg.api.key=${SG_API_KEY}

    c) use the property like any other spring boot property from code.

---------------------------------------------------------------------------------------------------------------
---------------------------------------------------------------------------------------------------------------


# Project : **emailing**

Description: Objective is same as above but specially developed for AppEngine deployment.

1. Create blank project from Spring initializer.
2.  Apply changes of choice, at least one REST service.
3. Run locally for test :

     `mvn spring-boot:run`

4. comment out "spring-boot-starter-tomcat" dependency, and add following dependency

        <dependency> 

           <groupId>javax.servlet</groupId>

           <artifactId>javax.servlet-api</artifactId>

           <version>3.1.0</version>

           <scope>provided</scope>

        </dependency>`

5. Add following plugin

          `<!-- add appengine-maven-plugin -->`

             <plugin> 

                 <groupId>com.google.cloud.tools</groupId>

                 <artifactId>appengine-maven-plugin</artifactId>

                <version>1.3.1</version>

            </plugin>

6. Add appengine_web.xml for deployment descriptor- 

    `mkdir -p src/main/webapp/WEB-INF/`

    `touch src/main/webapp/WEB-INF/appengine-web.xml`

7. Add following context to appengine-web.xml-

        <appengine-web-app xmlns="http://appengine.google.com/ns/1.0">

         <version>1</version>

         <threadsafe>true</threadsafe>

         <runtime>java8</runtime>

         </appengine-web-app>

8. run following for local testing , app available in localhost:8080

    `mvn appengine:run`

9. Select PROJECT_ID and region for GCP , and run following command-

      `mvn appengine:deploy`

10. Previous step would output the URL for the app deployed, if successful.