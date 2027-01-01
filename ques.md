Exam EX280 V4.6
Lab Practice: Total 16 question.
=========================================================================================================================
During Exam: From The desktop/physical machine
Then open a terminal.
# do ssh root@workbench  < --- use root to access workbench / workstation
(pwd: Roxicant6 : password for all users,)
another user: opsadm, pwd: Roxicant6
su - opsadm
oc whoami
the output will be system:admin
=========================================================================================================================
Exam Instructions:
1) you will have 6VMS in the exam
loadbalancer.domain3.example.com registry.domain3.example.com
workbench.domain3.example.com (where you will do our work)
master0.domain3.example.com 
master1.domain3.example.com
master2.domain3.example.com
worker1.domain3.example.com
worker2.domain3.example.com
2) 3 Hours Exam
3) Cluster is already configured and all required packages are installed. In case you need any package, you can install with preconfigured repositories.
4) Docs are available in html and pdf format
5) Cluster Web Console and API url will be given in the exam: https://console.domain3.example.com.
      5.1) wildcard DNS = apps.domainx.example.com --> for exposing the web application
        
6) apiurl: https://api.domain3.example.com:6443
7) kubeadmin user password is stored in /root/kubeadmin-passwd on workbench VM.
8) one common password will be given in the exam; we can use same to access workbench VM as root or opsadm password is Roxicant6
9) You have to solve all the question as kube:admin or job user in workbench console
10)Any other console part of your cluster you can’t login
=========================================================================================================================
QUESTIONS: order of questions might be different
In lab: lab install-troubleshoot start
We have not been given access to login to master node in exam
//First Go to Terminal in Base Machine
ssh root@workbench(oc-client)
# oc whoami  System:admin
#Cat /root/kubeadmin
password
Important Note: After Question 3, In Every question project name is given, so
switch project first before attempting solution using below command:
 $ oc project <projectname>
=========================================================================================================================
Q1. Configure Authentication using below information
Manage Identity providers (secret name and identity provider name will be given in the exam
Create user job with password indionce 
Create user qwerty with password catalog
Create user john with password john123
Create user natasha with password natasha123
Create user harry with password harry123
Create user sarah with password sarah123.
Identity provider name should be ex280-htpasswd and secret name is ex280-idp-secret
oc login -u kubeadmin -p <password> https://api.domain3.example.com:6443
# oc whoami    -----> // check if you are logged in as correct user
# $ sudo yum install httpd-tools -y   -----> //to enable htpasswd command 
# $ source /etc/bash_completion.d/oc      -----> //To enable Tab completion
#vim .vimrc
syntax on
set bg=dark
autocmd FileType yaml setlocal ai et cuc cul ts=2 sw=2
#source ~/.vimrc

oc get nodes
Answers:
htpasswd -c -B -b /tmp/htpassfile job indionce
Note: Do not use -c option from second time
htpasswd -b /tmp/htpassfile qwerty catalog
htpasswd -b /tmp/htpassfile john john123
htpasswd -b /tmp/htpassfile natasha natasha123
htpasswd -b /tmp/htpassfile harry harry123
htpasswd -b /tmp/htpassfile sarah sarah123
oc create secret generic ex280-idp-secret --from-file htpasswd=/tmp/htpassfile -n openshift-config
oc get oauth cluster -o yaml > /tmp/oauth.yaml (extension must be yaml)
vim /tmp/oauth.yaml
spec:                     ------> {} these two flowers must be remove before editing the file.
 identityProviders: 
  - htpasswd:
     fileData:
       name: ex280-idp-secret <name of the secret>
    name: ex280-htpasswd <name of the identity provider >
    mappingMethod: claim
    type: HTPasswd     ---> use html link provided in the exam.    
    
# oc replace -f /tmp/oauth.yaml
NOTE:- Now validate if your user names are able to login

# $ oc login -u harry -p harry123
===> best way validate this in separate tab in terminal, so you do not have to login again to original user
# $ oc logout  ----> don't use oc logout even from the other tab.
Or # $ oc login -u kubeadmin -p <password>
===> we need to login back again to original user which we were asked in exam to attempt questions
=========================================================================================================================
Q2. Add & Remove roles.
•Cluster administrator for job
Harry user remove cluster-admin role  / remove all the user from cluster-admin role
sarah should be able to create project
Delete kubeadmin user <Perfrom this step as the last step in the exam>
Answers:
oc adm policy add-cluster-role-to-user cluster-admin job
oc adm policy remove-cluster-role-from-group self-provisioner system:authenticated:oauth
# self-provisioner --> role
# system:authenticated:oauth -> Group
oc adm policy add-cluster-role-to-user self-provisioner sarah

# Delete kubeadmin user
oc delete secrets kubeadmin -n kube-system ---> # this will be done at the end of the exam
NOTE:- Will do this at the end, as deleting kubeadmin may affect your whole changes in exam
user job will become kubeadmin users , verify the user job access has all power as kubeadmin user

before deleting user kubeadmin. oc get nodes , oc get pvc, etc.
=========================================================================================================================
Q3. Create New projects and assign roles to users
Create project with named project1 project2 project3
add view role to natasha in project1
User harry can modify the project2
Sarah is admin of project3
Answers:
oc new-project project1
oc new-project project2
oc new-project project3
oc policy add-role-to-user view natasha -n project1
oc policy add-role-to-user edit harry -n project2  
oc policy add-role-to-user admin sarah -n project3
=========================================================================================================================
Q4. Add group and add member into the group
Create a groups with named commander and pilot
add qwerty user in commander group
add harry and sarah users in pilot
Answers:
oc adm groups new commander 
oc adm groups new pilot
oc adm groups add-users commander qwerty
oc adm groups add-users pilot harry
oc adm groups add-users pilot sarah
=========================================================================================================================
Q5. Add role to group on project
Give edit permission to commander groups on project1
Give view permission to pilot groups On project2
Answers:
oc policy add-role-to-group edit commander -n project1
oc policy add-role-to-group view pilot -n project2
=========================================================================================================================
Q6. Deploy the Application (Troubleshoot the Node)
Application rocky is running in project project1
Application should run on below link:
https://rocky.apps.domain5.example.com
Answers:
Note : there is application which is already in exam but pod is showing in pending state. Candidates have to fix the issue. so that is related to taint Node.
# oc project project1
# for lab only 
oc new-app --name rocky --docker-image quay.io/redhattraining/hello-world-nginx:v1.0
# oc get nodes 
# oc get all
# oc get pods  
# oc get deployment/dc
# oc get svc
# oc get route
# oc get nodes
//to check worker nodename
// check pods status
# oc get pods
//you will see pod status is pending
# oc get events | grep <podname>
//check error message says: 0/5 nodes available, nodes tainted
# oc describe node <worker1_nodename> | grep -i taint
# oc get pods --->    showing pending
# oc edit pods <pod_name> --> copy tolerations part from there and paste in oc edit deployment.
# oc edit deployment/<what-ever-name-u-get-from oc get deploymet command>
below dnsPolicy: ClusterFirst  <-- enter 4 lines
      tolerations:
       - effect: NoExecute / NoSchedule (whatever u get in worker  node for taint)
         key: app
         value: mysecure
         operator: Equal
         
        Save and exit. 
         
         OR 

//run below commands for each worker node in exam
# oc describe node <worker1_nodename> | grep -i taint
//you will see Taints/tainted keyword in output
# oc edit node <worker1_nodename> //delete taint lines in node file as shown below
//copy name of worker1 and worker2 nodes from get nodes command
# oc edit node <worker2_nodename> (delete same taint lines)
//delete taint lines from worker nodes as shown below 
taints:
 - effect
   key 
   value
   
    OR 

# oc adm taint node <worker-node> app-  --> to remove the taint from worker node.    

Or Refer shared taint pdf while practicing to apply toleration on deployment config
#oc get pod
(Make sure pod should be in running state)
# oc describe service rocky
//check endpoint has ip
# oc get route
# oc delete route rocky
# oc expose service --hostname=rocky.apps.domain5.example.com
//above hostname will work in exam, as dns resolves this hostname
# oc get route
# curl http://rocky.apps.domain5.example.com
//validate if getting output, this will work in exam
=========================================================================================================================
Q7. Create Resources with below information in lobster project
• Quota Name is ex280-quota
• Maximum Pods 5 and Service ip 5 and Replication Controller 5
• Memory 1G and cpu core is 1
Answers:
# oc create quota --help | less
//copy create quota command and run as mentioned below
//copy and paste command from help and then edit values, remove extra
variables
# oc create quota ex280-quota --hard=memory=1G,cpu=1,pods=5,services=5,replicationcontrollers=5
# oc describe quota // to validate 
=========================================================================================================================
Q8. Create Limit Range Ex280-limits Pod: Max: cpu= , memory
Container: Pod: Max: cpu= , memory
Min: cpu= ,memory
Defaults: cpu= , memory=
Note: All values will be given. In demo project  - refer page 196, can also do via web console, chapter 8.
Answers:
//You will not get yaml file for this question, you need to build it in exam as per below command
//Create limit.yml file as below
# vim limit.yaml
apiVersion: "v1"
kind: "LimitRange"
metadata:
   name: "ex280-limits" (this name will be given)
spec:
  limits:
   - type: Pod
     max:
       cpu: "2"
       memory: "1Gi"
     min:
       cpu: "200m"
       memory: "6Mi"
   - type: "Container"
     max:
       cpu: "2"
       memory: "1Gi"
     min:
       cpu: "100m"
       memory: "4Mi"
     defaults:
       cpu: "300m"
       memory: "200Mi"
# oc create --save-config -f limit.yml -n <project name>//to deploy limits
# oc get limitranges // to verify limits
# oc describe limitranges
=========================================================================================================================
Q9. Configure Resource Request & limits into deployment and Apply AutoScale Rule   ---> page 191
• Deployment cpu requests value is 200m & limits 400m
• Auto Scaling cpu threshold 60 percentage
• Min pod in pool 3
• Max pod in pool 6
Answers:
# oc get all
# take backup
# oc get -o yaml deployment/<dc name> > /tmp/anyfile.yaml
# oc edit dc/<dcname>  (dc - deployment config)
Spec:
Containers:
resources:
Add below lines
limits:
cpu: “400m”
requests:
cpu: “200m”
:x
#oc autoscale dc/hello --min 3 --max 6 --cpu-percent 60

Or 
#oc set resources dc/dcname --requests cpu=10m,memory=20Mi --limits cpu=80m,memory=100Mi
#oc autoscale dc/hello --min 3 --max 6 --cpu-percent 60
# oc get hpa
=========================================================================================================================
Q10. Scale Application Manually:
scale the single-pod replicas to 4 under the project world and make sure all pods should run
Successfully.
Answers:
oc project world
or
oc scale --replicas=4 deployment/hello-world-nginx -n world
oc get pods
=========================================================================================================================
Q11. Secure Route
Application should be running on below link:
https://classified.apps.domain15.example.com
Subject line is given in exam which includes values country etc...
subj: /C=US/ST=CA/L=Los Angeles/O=Example/OU=IT/CN=classified.apps.domain3.example.com
Answers:
oc project quart
openssl genrsa -out training.key 2048
openssl req -new -subj "/C=US/ST=CA/L=Los Angeles/O=Example/OU=IT/CN=php-https.apps.ocp4.example.com" -key training.key -out training.csr
openssl x509 -req -in training.csr -days 366 -signkey training.key -out training.crt

$ oc create route edge  --service=nginx --hostname=classified.apps.domain15.example.com --cert=training.crt --key=training.key

CN - Common Name is always the hostname = classified.apps.domain3.example.com
verify - open browser - //paste url from question - https://classified.apps.domain3.example.com
//paste url from question
curl -k <url>
//Now Open browser and paste url using https, in exam you can test in new tab of browser where questions are displayed
# https://url
// url from get route
# Go to Advanced→Add Exception→ Confirm security
//you will able to access site in browser
=========================================================================================================================
Q12) Deploy application in the protect project1: There is one pod already running and, Application should produce output Selector endpoint issue
Refer network sdn lab ----->
oc describe svc/svcname

Check endpoints: <none>
oc describe deployment /deploymentname | grep Labels -A1
oc edit svc svcname
Selector:
  name: <svc name>
verify - oc describe deployment /deploymentname   
=========================================================================================================================
Q13. Create secret using below information
• secret Name is magic
• it hold "RbsGjdsiUvdsmRbsU=" value into decoder_ring variable
Answers:
# oc create secret genric magic --from-literal=decoder_ring=RbsGjdsiUvdsmRbsU=
verify - oc get secret
=========================================================================================================================
Q14. User Secret magic on Running Deployment .
• mysql deployment already running
• set environment variable DECODER_RING
Answers:
# oc set env dc mysql --from=secret/magic
# oc get pods
//run multiple times, ensure app should be running
# oc get route
# curl <url>
//validate if application is giving output
=========================================================================================================================
Q15. Create Service Account for user userroot and assign root priviledge in project1
# oc project project1
// we need to switch project first in every question and then perform solution
# oc create serviceaccount userroot
# oc get scc < look for anyuid >
# oc adm policy add-scc-to-user anyuid -z userroot

## Set saa if asked
# oc set serviceaccount deployment/<deployment_name> userroot # have to do this if pods going into error.
=========================================================================================================================
Q15. Deploy the Application with Service Account
Note:
• there is application which is already in any project , project name will be
given but application pod is not running due to some privilege issue in
pod . So candidates have edit deploy with Service account which already
created above .
• another problem was the service endpoint for pods. So make correct
service selector value according pod label.

oc new-app --name=nginx --as-deployment-config --docker-image=nginx
Answer:
# oc get pod
# oc get all
# oc logs <podname>
//as per screenshot podname is nginx-1-gxdgc
// check logs error: permission denied at last
# oc get dc
// to verify dc name for mentioned app in question
//modify dc or set serviceaccount
oc set serviceaccount dc/dcname userroot -n  project1
//run multiple times, Now you see status of pod will not be error or
Crashbackloopoff - always check oc logs <podname> 
# oc get pods -w
//One more mistake is there, we need to check that
# oc describe service nginx
//check Endpoint is none, should have ip address assigned to endpoint here bcoz
of incorrect value above
# oc get route
# curl <url>
// check url under HOST from get route, this will display error page output, bcoz
you need to correct label in service file
# oc get pod --show-labels [determine the pod label which will use in service ]
//in lab we have label nginx as shown below, however as per exam label may be
different as per app name mentioned
Or oc describe dc/dcname | grep Labels -A1
# oc get service
//check service name for mentioned app
//modify service
# oc edit service/<servicename>
Selector:
app: nginx [this line is pod label ]
# oc describe service nginx
//verify now Endpoint has ip address assigned now
# oc get route
// copy url
# curl <url>
//now this will display page consists welcome to nginx, also you can validate url in
firefox browser
Comments: If you need to remove application in lab then run below command,not for exam# oc delete all -l app=nginx
=========================================================================================================================
Q16 Application oxcart in project mercury
- should be running
- No configuration modified or added
Answers:
# oc project mercury
# oc get pod
// check application --> pending or in error
oc get events | grep <podname>
// Error: 0/5 nodes available, insufficient memory or pod took 600 seconds to
become available
//edit memory from 80Gi to 1 Gi in exam, search with keyword memory in dc
oc edit dc oxcart
containers:
resources:
requests:memory: "1Gi"
:wq!
# oc get pod
//check pod should be running
# oc get service
# oc describe service oxcart
//check Endpoint has ip
# oc expose service oxcart
# oc get route
# curl <url>
In classroom:
oc get events - -field-selector type=Warning
Referlab: schedule-limit lab
ELSE qs like this in rocky project application should produce output
oc project rocky
oc get route
oc delete route routename (as DNS entry wrong)
oc expose svc nginx --hostname nginx.apps.ocp4.example.com
curl http://nginx.apps.ocp4.example.com
=========================================================================================================================
Q16. Application apache in project pathfinder
- should be running on
- should produce output
- dont modify / edit any resource.
Answers:
#//in classroom only :oc label node master02 star=treak
# oc project pathfinder
# oc new-app --name=apache --docker-image=nginx
//to deploy application in our lab, don’t run in exam
# oc get pod
// In exam check pod with mentioned app name, its deploy is in pending status
# oc get events | grep <podname>
//check error if it displays: node selector mismatch# oc get dc //check dc name as per app mentioned in question
# oc edit dc/<dcname> //here as per lab dc name is apache
//below configuration exists in exam,
//to practice in lab add below lines at your end, which is already added in exam
Spec:
nodeSelector:
star: Trek
containers// however there is no node with this label, so bcoz of this pod is in pending
status, we have to fix this
# oc get pod
//check pod with mentioned app name, its deploy is in pending status
# oc get nodes
//select any one of the worker node
//In exam check node label for worker nodes
# oc get nodes <nodename> --show-labels
//check at last star=trek is mentioned, here “t” is in lower case, so need to
overwrite node label in both worker nodes
# oc label nodes <nodename>  star=Trek --overwrite  -- Answers
selected above
# oc get pod
//run multiple times to ensure pod is in running status
# oc describe service <servicename>
//verify Endpoint should have IP assigned
# oc expose service <servicename>
# oc get route
# curl http://<url>
//url mentioned in get route for corresponding route
=========================================================================================================================
17.To create an application based on source code stored in a Git repository:
https://github.com/openshift/ruby-hello-world.
ANS:
oc new-app https://github.com/openshift/ruby-hello-world --name=ruby-hello
Or like this
to create an application named hello-world-nginx. The application source code
is located in the hello-world-nginx subdirectory of the https://github.com/
RedHatTraining/DO280-apps repository.
Create a route for the application using any available hostname in the
apps.ocp4.example.com subdomain, and then verify that the application responds to
external requests.
oc new-app --name hello-world-nginx https://github.com/RedHatTraining/DO280-apps 
--context-dir hello-world-nginx
oc expose service hello-world-nginx --hostname hello-world.apps.ocp4.example.com

______________Finish____________________________________________
Points to Remember:1. Do not untaint master nodes, only worker nodes need to be untainted
2. Check output in all application testing question using curl <url>
3. Make one time practice on dynamic storage ,network-policy and Default project template

oc create deployment hello --image quay.io/redhattraining/hello-world-nginx:v1.0 
https://www.youtube.com/watch?v=Vg3W3wwKF1I -- deploying app in containers
https://www.youtube.com/watch?v=p8ZVl4pzaE0  -- deploying an app using cli

============================================================================================
When a new-app is created , following resources are created automatically.

ImageStream 
BuildConfig
DeploymentConfig
Service


To run an application in OpenShift, different Kubernetes resources are used
Each resource is defined in the API to offer specific functionality
The API defines how resources connect to each other
Many resources are used to define how a component in the cluster is running
1. Pods define how containers are started using images
2. Services implement a load balancer to distribute incoming workload
3. Routes define an FQDN for accessing the application

Resources are defined in the API


https://www.ibm.com/docs/en/cpfs?topic=cloudctl-installing


$ oc get templates -n openshift -o name
$ oc describe template jenkins-ephemeral -n openshift 
$ oc get template jenkins-ephemeral -n openshift -o yaml > jenkins-ephemeral.yaml
# New way 
$ oc new-app --template jenkins-ephemeral -p MEMORY_LIMIT=2Gi
# Old way
$ oc process --file jenkins-ephemeral.yml -p MEMORY_LIMIT=2Gi -o yaml | oc apply -f -

$ oc get clusterrolebindings -o wide | grep -E 'NAME|self-provisioner'
self-provisioner            ClusterRole/self-provisioner        system:authenticated:oauth

$ oc describe clusterrolebindings self-provisioner
Name: self-provisioners
Role:
  Kind: ClusterRole
	Name: self-provisioners
Subjects:
  Group: system:authenticated:oauth	 

$ oc get rolebindings -o wide | grep -v '^system:'			 
edit 		ClusterRole/edit 			dev-group
view		ClusterRole/view			qa-group

$ oc adm policy add-cluster-role-from-group --rolebinding-name self-provisioners self-provisioner system:authenticated:oauth
$ oc get events --sort-by='.metadata.creationTimestamp' 

===========================================================================================================
$ oc adm create-bootstrap-project-templaye -o yaml > project-template.yaml
$ oc create -f project-template.yaml -n openshit-config
# Update the projects.config.openshift.io/cluster resource to use the new project template. 
# Modify the spec section.By default, the name of the project template is project-request.

spec:
  projectRequestTemplate:
    name: project-request  < The name of the template [project-template] >

$ watch oc get pods -n openshift-apiserver    
===========================================================================================================   
$ oc create quota memory-quota --hard=requests.memory=2Gi,limits.memory=4Gi -n <name of the namespace>

ex200v9
ex294v9
ex280v4.14
ex374
ex288
ex188

ex415 / ex342
ex480
ex380
