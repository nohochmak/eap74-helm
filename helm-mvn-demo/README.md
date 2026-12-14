# Base EAP74 Install with standalone-full-ha.xml
## Helm values from directory helm-mvn-demo, and war files from the eap74-helm GitHub/GitLab repo
## Pom.xml, standalone-openshift.xml from directory war-collector-demo/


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
   oc project multi-war-helm-mvn
   ```

8. ## Apply manifests for SA, secrets-nexus, secret-eap-mgmt.yaml, endpointslices: laptop-nexus / remote-nexus
   ```
   oc apply -f CreateSA_EAP7.yaml
   oc apply -f secret-nexus-credentials.yaml
   oc apply -f secret-eap-mgmt-admin.yaml
   oc apply -f service-endptslice-ext-nexus.yaml
   ```
9. ## Helm install to build the deployment image = EAP74 + war files

   ```
   helm install multi-war-app jboss-eap/eap74 -f helm-s2i-multiwar-standalone.yaml
   ```

10. ## Apply WildflyServer manifest to create a JBoss/Wildfly instance managed by JBoss EAP Operator
   After application of the manifest below, review the pod logs until the pod is in a running state without errors.

   ```
   oc apply -f Wildfly_EAP7.yaml
   ```

11. ## Create a Route to the helloworld-rs.war application
   ```
   oc apply -f route-helloworld-rs.yaml
   ```


12.  ## Test the new route to the app
    1.  Find the new route in the list of Networking | Routes
    2.  Click on the accepted route link
![route-helloworld-rs](assets/route-helloworld-rs.png)

