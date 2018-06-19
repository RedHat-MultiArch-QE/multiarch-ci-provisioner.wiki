The RedHat Multi-Arch QE provisioner project is an effort to provide Jenkins CI users with an easy way build and test packages across all architectures. It is meant to go hand in hand with the multiarch-test-template project so that users can get up and running with their tests quickly. Currently, this project is only expected to work in RedHat's internal environment, we are making active progress towards supporting general usage.

> This documentation is a work in progress for version v1.0. Please be aware that it may not work until the official release.

## Getting Started
The first step to using the multiarch-ci-provisioner installation. There are two main options for installation: full installation or installation of OpenShift components into a preexisting cluster. Either option requires you to gather secrets before you can get started.

### Installing the Prerequisites
You can start the install process by installing Ansible and git on the host you'll be running the installation from. The following shell commands can be used to install Ansible and git and clone down the provisioner repository.
```
$ sudo yum install ansible git -y
$ git clone https://github.com/Redhat-MultiArch-QE/multiarch-ci-provisioner
$ cd multiarch-ci-provisioner
$ git checkout v1.0
$ cd install/ansible
```

### Creating and Preparing Secrets
The easiest way to complete the install playbook is to pre-install the "secrets".
Basically, in the multiarch-ci-provisioner directory, you want to preload the following files in a directory called `credentials`.
* id_rsa  
* id_rsa.pub  
* [kerberos-principal-name].keytab  

> Should your Kerberos principal name have '/' characters in its file name, you'll need to create a directory for all levels left of the '/'s. For example, a file called `jenkins/multi-arch/qe/keytab.keytab` would live in `credentials/jenkins/multi-arch/qe/keytab.keytab`.

To help with this step, there is a shell script you can run to generate a keytab and a keypair.
*Note* This install script does not correctly handle the creation of the directory struct for Kerberos principal names with '/'s. (See the note above on how to fix this).

```
$ bash install/secrets/generate_secrets.sh
```

### Full Installation
1. Create a standalone VM or spin up a host from Beaker. Supported OS's are Fedora, CentOS 7 and RHEL 7.
2. Create or update the inventory file (`install/ansible/default.inventory`) to point to your target host (created in step 1) as shown below.
```
[openshift_master]
fully-qualified-domain-name/Public IP
```
3. Run the Ansible installer.
```
$ cd install/ansible
$ ansible-playbook -K -i default.inventory install.yml
```
4. Follow the steps for the provisioner install until it completes! Hooray, your provisioning cluster should be installed.
## Running Your First Multi-Arch Test
Now that you've installed the provisioner, you should be ready to use the environment to run multi-arch tests. By default, the provisioner installs the multiarch-ci-test-template on a Jenkins pod in your environment. Alternatively, you can hook up your new provisioning cluster to an existing Jenkins master.
### Multi-Arch CI Test Template
Documentation for the test template lives here. This is the bread and butter of how to "use" our setup when you have it installed.
https://github.com/RedHat-MultiArch-QE/multiarch-ci-test-template/wiki

### Other Documentation
Documentation for the library lives here. You can think of the library as the API that the test template calls into to get the resources from the provisioner.
https://github.com/RedHat-MultiArch-QE/multiarch-ci-libraries/wiki

## Jenkins Setup
### Jenkins Plugin Dependencies
Beyond the OpenShift Jenkins image plugins, you'll need to install these plugins to get the provisioner running.
1. AnsiColor
2. Timestamper
3. Self-Organizing Swarm Plugin

### Jenkins Secrets
In order to run the provisioner, you'll need to have 3 secret files uploaded as Jenkins credentials:
1. `KEYTAB`
Kerberos keytab that will be used to authenticate to beaker.
2. `SSHPUBKEY`
SSH public key that will be installed on the provisioned node.
3. `SSHPRIVKEY`
SSH private key to connect to the provisioned node.

It is recommended that the key pair be used only to connect your Jenkins node to the provisioned host.

### Cinch Configuration
Depending on whether the Jenkins instance is run in an OpenShift cluster, you'll need to override the following variables to connect via JSwarm.
1. `JENKINS_MASTER_URL`
The URL belonging of the Jenkins master.
2. `JENKINS_SLAVE_USERNAME`
Username or key ID that will be used to connect the slave.
3. `JENKINS_SLAVE_PASSWORD`
Password or key that will be used to connect the slave.
4. `JSWARM_EXTRA_ARGS`
In the case of running Jenkins in an OpenShift cluster, you'll first want to expose the JNLP port by creating a route object for the JNLP service. From there, this should be set to '-tunnel routeURL'.

### OpenShift Service Account
The OpenShift service account used to run the provisioner container image needs to have permission to run priveleged containers. In a full install, the Jenkins service account is given this elevated privileges. The step that must be done beyond this in Jenkins is to ensure that the OpenShift oauth token being used to connect to the OpenShift cluster is the Jenkins service account token. This is output to the console as the last step in the full installation process.
