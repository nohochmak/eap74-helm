# Base EAP74 install using values from directory helm-umbrella and from the eap74-helm GitHub repo
### Gitlab Repository is the source for war-collector files
### war-collector-coolstore/configuration/standalone-openshift.xml is used to configure the EAP74 server.
### Uses PostgreSql external database to support the coolstore demo application
### war-collector-coolstore/configuration/modules  holds the datasource declarations and jdbc jar files.


---

1. ## Install Helm

2. ## Add Helm repo for JBoss EAP and build Helm dependencies

   ```
   helm repo add jboss-eap https://jbossas.github.io/eap-charts/
   ```


   ```
   helm dependency build # only for multi-war-umbrella
   ```

3. ## Install OpenShift CLI - oc

4. ## Login to OpenShift

   ```
   oc login -u developer -p developer …
   ```

5. ## Install JBoss EAP Operator in openshift-operators (default) NS

   **From OpenShift 4.20 Catalog:  Jboss EAP Operator by Red Hat v. 3.2.28**

6. ## Test authenticated access to laptop / remote Nexus. Below is from a running pod.

   ```
   curl -k -u "admin:password" -L "nexus-laptop:8081/repository/maven-releases/org/jboss/eap/quickstarts/helloworld-rs/7.4.0.GA/helloworld-rs-7.4.0.GA.war"  -o /tmp/helloworld-rs.war
   ```

7. ## Create or connect to project / namespace

   ```
   oc project multi-war-umbrella
   cd helm-umbrella
   ```
8. ## Accessing External GitLab Using Credentials  
   The solutions is to add this annotation to the secret-gitlab-credentials.yaml manifest.  
   ```
      annotations:
         # This annotation directs OpenShift to inject this into the matching Git url
         build.openshift.io/source-secret-match-uri-1: 'http://gitlab-laptop:8080/*'
   ```
   **How it works.**  OpenShift has a built-in feature that automatically injects your secret into any BuildConfig matching a Git URL pattern.  [Chapter 3. Creating build inputs | OpenShit Container Platform](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/builds_using_buildconfig/creating-build-inputs)

   When OpenShift creates or updates a BuildConfig (including during helm install or helm upgrade), it checks for secrets in the namespace with the build.openshift.io/source-secret-match-uri-1 annotation.

   1. ### For GitLab need to use this manifest to create the Secret with a special OpenShift annotation.
      ```
      kind: Secret
      apiVersion: v1
      metadata:
      name: secret-gitlab-credentials
      annotations:
         # This annotation directs OpenShift to inject this into the matching Git url
         build.openshift.io/source-secret-match-uri-1: 'http://gitlab-laptop:8080/*'
      type: kubernetes.io/basic-auth    
      stringData:
      username: root
                  # using PAT
      #password: glpat-uTp5p8ZB_NyphWKxwN5YUW86MQp1OjEH.01.0w10tk5p1
                  # using password
      password: "1Hach K’as&7"
      ```

9. ## Access External Endpoints
   To access external Nexus and GitLab, we need to have a Service and an EndpointSlice allows remote access to services outside of the OCP cluster.  To this end, service-endptslice-ext* are created in the templates/service-endpointslice*.yaml below to setup the named endpoints.  Then use those within the values.yaml as the hostname.  
   

11. ## Apply manifests for SA, secrets-nexus, secret-eap-mgmt.yaml, endpointslices: laptop-nexus / remote-nexus
   These secrets should be stored in an Enterprise Credential store such as HashiCorp Vault or OpenBAO.  Stored there, this would not be stored in Git, and be injected into the corresponding pods at runtime.
   ```  
   oc apply -f secret-eap-mgmt-admin.yaml
   oc apply -f secret-nexus-credentials.yaml
   oc apply -f secret-gitlab-credentials.yaml
   ```
12. ## Helm install to build the deployment image = EAP74 + war files

   ```
   helm upgrade --install  multi-war-coolstore ./ -n multi-war-umbrella
   ```

13. ## Apply WildflyServer manifest to create a JBoss/Wildfly instance managed by JBoss EAP Operator
   After application of the manifest below, review the pod logs until the pod is in a running state without errors.

   ```
   oc apply -f Wildfly_EAP7.yaml
   ```

14. ## Default Route to the ROOT.war application is created
   Helm, via the BuildConfig, creates a default route to the host.  The war is mounted at the context root - named ROOT.war.


15.  ## Test the new route to the app
    1.  Find the new route in the list of Networking | Routes
    2.  Click on the accepted route link
![host-route](assets/route-helloworld-rs.png)

