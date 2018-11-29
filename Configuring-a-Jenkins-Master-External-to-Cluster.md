## Jenkins Plugin Dependencies
Beyond the pre-installed Jenkins plugins, you'll need to install these to be able to connect to the provisioner and provisioned slaves.

### Required Plugins
1. AnsiColor
2. Timestamper
3. Self-Organizing Swarm Plugin
4. RedHat CI Plugin
5. Kubernetes Plugin

### Optional Plugins
6. Validating String Parameter Plugin
> This plugin is only needed if you plan on running tests based on the Test Template v1.2.1 or above. Since the plugin is not included in the default set of plugins available to Central CI images, you'll have to build it using the instructions [below](https://github.com/RedHat-MultiArch-QE/multiarch-ci-provisioner/wiki/Configuring-a-Jenkins-Master-External-to-Cluster#installing-the-validating-string-parameter-plugin-on-a-central-ci-jenkins-master).

7. Email Extension Plugin
> Version v1.2.1 also adds the Email Extension Plugin. Directions on how to use and configure it for usage with the test template are available [here](https://github.com/RedHat-MultiArch-QE/multiarch-ci-test-template/wiki/Emailing-Results).

### All Plugins
A full list of plugins from the Multi-Arch QE Jenkins instance can be found [here](https://github.com/RedHat-MultiArch-QE/multiarch-ci-provisioner/blob/master/s2i/jenkins/master/2.121.3-central-ci-master-plugins.txt).

## Configuring a Stand-Alone / Central CI Jenkins Master
### Retrieving A Central CI Master's Keytab
In a Central CI environment, you can actually use a the Kerberos principal associated with your Central CI Jenkins master to provision hosts from beaker. To do this, you will need to file a ticket with the Central CI team to get access to the keytab, or to get ssh access to the VM as the Jenkins user. If you opt for the second strategy, the command to pull the keytab onto your machine is as follows:
```
$ scp jenkins@some-team-jenkins.rhev-ci-vms.eng.rdu2.redhat.com:/etc/jenkins.keytab* .
```
You'll want to use this keytab when adding the Jenkins secrets (shown below), and when installing your provisioning cluster as described on the wiki [[Home]] page.
> In the step where you upload your ssh public key to beaker, please ensure that the beaker account you're authenticated as matches this keytab. Also, this keytabs are typically named `jenkins/some-team-jenkins.rhev-ci-vms.eng.rdu2.redhat.com` so please machine sure to follow the note about creating a `jenkins` directory under `credentials` where your `some-team-jenkins.rhev-ci-vms.eng.rdu2.redhat.com.keytab` will live.

### Jenkins Secrets
In order to run the provisioner, you'll need to the following secrets uploaded as Jenkins credentials. This can be done in the Jenkins master by selecting `Jenkins > Credentials > global > Add Credentials`.
#### Kerberos Principal
The Kerberos principal your keytab belongs to.
* Name: `redhat-multiarch-qe-krbprincipal`
* Description: `Kerberos principal that will be used to authenticate to beaker.`
* Type: `Username & Password`
#### Kerberos Keytab
The keytab file to be used to authenticate the Kerberos principal.
* Name: `redhat-multiarch-qe-keytab`
* Description: `Kerberos keytab that will be used to authenticate to beaker.`
* Type: `File`
#### SSH Public Key
The SSH keypair that is associated to your Kerberos principal's beaker account.
* Name: `redhat-multiarch-qe-sshpubkey`
* Description: `SSH public key that will be used to authenticate to the provisioned resource`
* Type: `File`
#### SSH Private Key
The SSH keypair that is associated to your Kerberos principal's beaker account.
* Name: `redhat-multiarch-qe-sshprivkey`
* Description: `SSH private key that will be used to authenticate to the provisioned resource`
* Type: `File`
#### Kerberos Configuration
This file is available in the `install/secrets/krb5` directory.
* Name: `redhat-multiarch-qe-krbconf`
* Description: `Kerberos configuration that will be used to authenticate to beaker.`
* Type: `File`
#### Beaker Configuration
This file is available in the `install/secrets/beaker` directory.
* Name: `redhat-multiarch-qe-bkrconf`
* Description: `Beaker configuration that will be used to authenticate to beaker.`
* Type: `File`
#### Jenkins Slave Credentials
These are the credentials the slave can use to login to Jenkins. Typically you use an account with the create and connect node privileges. You can use a token instead of a password, which can be found in Jenkins via `People > user > Configure > Show API Token`.
* Name: `jenkins-slave-credentials`
* Description: `Credentials used to connect provisioned slaves to your Jenkins Master.`
* Type: `Username & Password`

It is recommended that the key pair be used only to connect your Jenkins node to the provisioned host.

### Environment Configuration
Depending on whether the Jenkins instance is run in an OpenShift cluster, you'll need to override the following variables to connect via JSwarm. You can set these environment variables in the `Jenkins > Manage Jenkins > Configure System` page.
#### Jenkins Master URL
This is just the URL to your Jenkins master. You can copy-paste it from the browser.
* Name: `JENKINS_MASTER_URL`
* Description `The URL belonging of the Jenkins master.`
* Type: `URL`
#### JSWARM Extra Arguments
This is a proxy URL in case your Jenkins master is not directly accessible.
> You only need to set this environment if your Jenkins environment is running in an OpenShift cluster.
* Name: `JSWARM_EXTRA_ARGS`
* Description: `In the case of running Jenkins in an OpenShift cluster, you'll first want to expose the JNLP port by creating a route object for the JNLP service. From there, this should be set to '-tunnel routeURL'.`
* Type: `JSWARM Parameters`

### OpenShift Configuration

#### OpenShift Service Account
The OpenShift service account used to run the provisioner container image needs to have permission to run containers as root. This can be done by giving the service account access to the OpenShift `anyuid` SCC. In a full install, the Jenkins service account is given these elevated privileges. The step that must be done beyond this in Jenkins is to ensure that the OpenShift service account token being used to connect to the OpenShift cluster is the Jenkins service account token. The command to get this token from your OpenShift cluster is shown below:
```
oc serviceaccounts get-token jenkins
```
Once you have this token you should add it in Jenkins credentials as you did above for the Kerberos principal.
> **Important** In the Jenkins secret menu, you want to select `Secret Text`.

#### Configuring the Kubernetes Plugin
The last step is to configure your Jenkins master to talk to your OpenShift instance. You can do this by going to `Manage Jenkins > Configure System` and scrolling down to the `Cloud` section. Here you hit `Add a New Cloud > Kubernetes` and populate the following.

##### Name
The name of your new cloud.
* Example Value: `openshift`

##### Kubernetes URL
The URL to your OpenShift cluster's console.
* Example Value: `https://[ip_address]:8443`

##### Kubernetes server certificate key
You can get this from your browser by downloading the self-signed certificate for you OpenShift console. Alternatively, you can copy it from the existing Jenkins master pod that is installed in the provisioning cluster by default. Finally, you can simply leave it blank and not use HTTPS, but this is not recommended.
* Example Value:
```
-----BEGIN CERTIFICATE-----
[secret_jumble_of_characters]
-----END CERTIFICATE-----
```
##### Disable https certificate check
Leave unchecked if you add the certificate, and check it if you opt to use unsecured communication.

##### Kubernetes Namespace
The name of the OpenShift project you're connecting to.
* Value: `redhat-multiarch-qe`

##### Credentials
This is where you want to select the OpenShift service account token you added in the previous step. If you've populated everything above correctly, you should see a `Connection test successful` message when you hit `Test Connection` on the right. This is a great way to make sure that your provisioning cluster and Jenkins master are communicating properly.

##### Jenkins URL
This is the URL to your Jenkins master.
* Example Value: `https://[team_jenkins].rhev-ci-vms.eng.rdu2.redhat.com`

##### Jenkins tunnel
You should need this value unless your Jenkins master is behind a proxy.

##### Connection Timeout
Currently not used. Intended to be a timeout for connections to the Kubernetes endpoint.
* Value: `0`

##### Read Timeout
Currently not used. Intended to be a timeout for reads from the Kubernetes endpoint.
* Value: `0`

##### Container Cap
The number of containers this Jenkins master is allowed to have running on the cluster. If left blank, this is unlimited. If set to zero, no containers will be started.
* Recommended Value: `10`

##### Max Connections to Kubernetes API
The maximum number of requests that can be active to the same Kubernetes endpoint at the same time.
* Recommended Value: `32`

> You may need to hit `Advanced` to see some of the configuration beyond this point.

##### Container Cleanup Timeout
Time in minutes for the Kubernetes agent to come in a clean up idle workers. You may need to increase this for images that take a long time to start.
* Recommended Value: `5`

##### Defaults Provider Template Name
Leave this field blank.

##### Images
Leave these blank, as they will be populated by the multiarch-ci-libraries at runtime.

#### The Last Step
Make sure to save your configuration by hitting `Save` or `Apply` at the bottom of the page.

## Installing the Validating String Parameter Plugin on a Central CI Jenkins Master
1. In a terminal window, clone down the latest version of the multiarch-ci-provisioner.
```
git clone --depth 1 --branch v1.2.1 https://github.com/RedHat-MultiArch-QE/multiarch-ci-provisioner
```
2. Run the validating string parameter plugin build script. Please *note* that this requires root or sudo privileges.
```
bash multiarch-ci-provisioner/utils/build_validating_string_parameter_plugin.sh
```
3. In the Jenkins UI, navigate to `Manage Jenkins > Manage Plugins > Advanced`.
4. Select browse and navigated to the created validating string parameter plugin. It should be available at `multiarch-ci-provisioner/utils/plugins/validating-string-parameter-2.4.hpi`.
5. Hit upload to install the plugin.
6. Restart your Jenkins master to finish installation. This can be done using `Restart Safely > Yes` in the Jenkins UI.

## Troubleshooting Issues
Most issues that will be encountered between your Jenkins master and your provisioning cluster will be logged. You can find this log in Jenkins by going to `Manage Jenkins > Configure System > System Log > All Jenkins Logs`.