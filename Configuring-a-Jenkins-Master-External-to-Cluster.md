## Jenkins Plugin Dependencies
Beyond the OpenShift Jenkins image plugins, you'll need to install these plugins to get the provisioner running.
1. AnsiColor
2. Timestamper
3. Self-Organizing Swarm Plugin
4. RedHat CI Plugin
5. Kubernetes Plugin

## Configuring a Stand-Alone / Central CI Jenkins Master
1. Retreive your Master's Keytab
$ scp jenkins@multiarch-qe-jenkins.rhev-ci-vms.eng.rdu2.redhat.com:/etc/jenkins.keytab* .

## Jenkins Secrets
In order to run the provisioner, you'll need to the following secrets uploaded as Jenkins credentials:
1. Kerberos Principal
* Name: `redhat-multiarch-qe-krbprincipal`
* Description: `Kerberos principal that will be used to authenticate to beaker.`
* Type: `Username & Password`
2. Kerberos Keytab
* Name: `redhat-multiarch-qe-keytab`
* Description: `Kerberos keytab that will be used to authenticate to beaker.`
* Type: `File`
3. SSH Public Key
* Name: `redhat-multiarch-qe-sshpubkey`
* Description: `SSH public key that will be used to authenticate to the provisioned resource`
* Type: `File`
4. SSH Private Key
* Name: `redhat-multiarch-qe-sshprivkey`
* Description: `SSH private key that will be used to authenticate to the provisioned resource`
* Type: `File`
5. Kerberos Configuration
* Name: `redhat-multiarch-qe-krbconf`
* Description: `Kerberos configuration that will be used to authenticate to beaker.`
* Type: `File`
6. Beaker Configuration
* Name: `redhat-multiarch-qe-bkrconf`
* Description: `Beaker configuration that will be used to authenticate to beaker.`
* Type: `File`
7. Jenkins Slave Credentials
* Name: `jenkins-slave-credentials`
* Description: `Credentials used to connect provisioned slaves to your Jenkins Master.`
* Type: `Username & Password`

It is recommended that the key pair be used only to connect your Jenkins node to the provisioned host.

## Cinch Configuration
Depending on whether the Jenkins instance is run in an OpenShift cluster, you'll need to override the following variables to connect via JSwarm. You can set these environment variables in the `Jenkins > Manage Jenkins > Configure System` page.
1. Jenkins Master URL
* Name: `JENKINS_MASTER_URL`
* Description `The URL belonging of the Jenkins master.`
* Type: `URL`
2. JSWARM Extra Arguments
> You only need to set this environment if your Jenkins environment is running in an OpenShift cluster.
* Name: `JSWARM_EXTRA_ARGS`
* Description: `In the case of running Jenkins in an OpenShift cluster, you'll first want to expose the JNLP port by creating a route object for the JNLP service. From there, this should be set to '-tunnel routeURL'.`
* Type: `JSWARM Parameters`

## OpenShift Service Account
The OpenShift service account used to run the provisioner container image needs to have permission to run containers as root. This can be done by giving the service account access to the OpenShift `anyuid` SCC. In a full install, the Jenkins service account is given these elevated privileges. The step that must be done beyond this in Jenkins is to ensure that the OpenShift oauth token being used to connect to the OpenShift cluster is the Jenkins service account token.