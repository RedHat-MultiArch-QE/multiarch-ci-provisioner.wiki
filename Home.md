The RedHat Multi-Arch QE provisioner project is an effort to provide Jenkins CI users with an easy way build and test packages across all architectures. It is meant to go hand in hand with the multiarch-test-template project so that users can get up and running with their tests quickly. Currently, this project is only expected to work in RedHat's internal environment, we are making active progress towards supporting general usage.

> This documentation describes installation and usages for the Multi-Arch CI Provisioner version v1.0. This page will always target the latest release.

## Getting Started
The first step to using the Multi-Arch CI Provisioner installation. There are three main options for installation:
1. Installation of a new single-node OpenShift cluster.
> Supports internal and external x86_64 hosts running Fedora, RHEL 7 or CentOS 7.
2. Installation of a Jenkins master pre-configured to support provisioning multi-arch slaves from RedHat's beaker instance.
> Supports internal x86_64 clusters only.
3. Installation of a Jenkins master pre-configured to support provisioning multi-arch slaves from RedHat's beaker instance on a new single-node OpenShift cluster.
> Supports internal x86_64 hosts running Fedora, RHEL 7, or CentOS 7.

### Installing the Prerequisites
You can start the install process by installing Ansible and git on the host you'll be running the installation from. The following shell commands can be used to install Ansible and git and clone down the provisioner repository.
```
$ sudo yum install ansible git -y
$ git clone https://github.com/Redhat-MultiArch-QE/multiarch-ci-provisioner
$ cd multiarch-ci-provisioner
$ git checkout v1.0
```
### Configuring the Installation Playbook
#### Setting the target host(s)
The first step to running the provisioner is to set the target host(s) for your play. Hosts are consumed as an [[Ansible inventory file|https://docs.ansible.com/ansible/latest/user_guide/intro_inventory.html]]. We provide a default inventory file by default at `install/ansible/default.inventory`.

The default inventory file looks like so:
```
[openshift_master]
localhost
```
If the target host for your installation is localhost, no modifications need to be made. However, if you're planning to run this playbook on a remote host you'll want to update the targets for `[openshift_master]` to be an FQDN or public IP for the server.
```
[openshift_master]
10.8.25.48 ansible_user=centos
```
If you play on using beaker to provision hosts, you'll need to use a name (or IP) that beaker knows about.
> While names like `centos@10.8.25.48` are valid inventory file syntax, our plays depend on the inventory hostname being clean of user specifications. If you need to specify a user for the play please override the ansible_user variable as shown above.

#### Installation Options
As described above, the installation playbook is capable of three different installation types. You can configure which installation you desire by modifying the configuration file at `install/ansible/group_vars/openshift_master.yml`.

The key variables to override are the following:
```
# For openshift cluster deployment
deploy_cluster: true
# For multiarch-qe provisioner deployment
deploy_provisioner: true
```
##### Installing a Single Node OpenShift Cluster Only
If you just want to install a single node OpenShift cluster without deploying the provisioner, you should set `deploy_cluster` to `true` and `deploy_provisioner` to false.

##### Installing Jenkins Master with Multi-Arch Provisioning on an Existing Cluster
If you want to install the provisioning environment on an existing OpenShift cluster, you should set `deploy_cluster` to `false` and `deploy_provisioner` to `true`.

##### Full Installation
For a full installation, both variables should be set to `true`. This will create a new single-node OpenShift cluster, and install the Jenkins master capable of multi-arch provisioning on it.

#### Creating and Preparing Secrets
If you are not planning to provision slaves from beaker, you can skip this section in its entirety.
If you are planning to provision slaves from beaker, you'll need to pre-install the "secrets" the provisioner will use to authenticate with beaker and the provisioned hosts. In the `credentials` directory, you want to install the following files.
* id_rsa
* id_rsa.pub
* [kerberos-principal-name].keytab

> Should your Kerberos principal name have '/' characters in its file name, you'll need to create a directory for all levels left of the '/'s. For example, a file called `jenkins/multi-arch/qe/keytab.keytab` would live in `credentials/jenkins/multi-arch/qe/keytab.keytab`.

To help with this step, there is a shell script you can run to generate a keytab and a keypair.
*Note* This install script does not correctly handle the creation of the directory structure for Kerberos principal names with '/'s. (See the note above on how to fix this).

```
$ bash install/secrets/generate_secrets.sh
```

Once you're done creating the ssh keys, you want to upload the public key you'll be using to beaker: https://beaker.engineering.redhat.com/prefs/#ssh-public-keys

> Ensure you're logged into beaker as the same Kerberos service principal that you're using a keytab for before uploading this key! You can authenticate as the user by using kinit with your keytab prior to going to the beaker web portal.

### Running the Installer
Now that you've configured the playbook to suit your installation needs, it's time to run the installation!
```
$ cd install/ansible
$ ansible-playbook -K -i [inventory-file-name] install.yml
```
Now just follow the steps for the provisioner install until it completes. Your provisioning cluster should install without errors. Happy testing!

## Running Your First Multi-Arch Test
Now that you've installed the provisioner, you should be ready to use the environment to run multi-arch tests. By default, the provisioner installs the multiarch-ci-test-template on a Jenkins pod in your environment. Alternatively, you can hook up your new provisioning cluster to an existing Jenkins master.
### Multi-Arch CI Test Template
Documentation for the test template lives here. This is the bread and butter of how to "use" our setup when you have it installed.
https://github.com/RedHat-MultiArch-QE/multiarch-ci-test-template/wiki

### Other Documentation
Documentation for the library lives here. You can think of the library as the API that the test template calls into to get the resources from the provisioner.
https://github.com/RedHat-MultiArch-QE/multiarch-ci-libraries/wiki

## Configuring an External Jenkins
### Jenkins Plugin Dependencies
Beyond the OpenShift Jenkins image plugins, you'll need to install these plugins to get the provisioner running.
1. AnsiColor
2. Timestamper
3. Self-Organizing Swarm Plugin
4. RedHat CI Plugin

### Jenkins Secrets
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

### Cinch Configuration
Depending on whether the Jenkins instance is run in an OpenShift cluster, you'll need to override the following variables to connect via JSwarm.
1. Jenkins Master URL
* Name: `JENKINS_MASTER_URL`
* Description `The URL belonging of the Jenkins master.`
* Type: `URL`
2. JSWARM Extra Arguments
* Name: `JSWARM_EXTRA_ARGS`
* Description: `In the case of running Jenkins in an OpenShift cluster, you'll first want to expose the JNLP port by creating a route object for the JNLP service. From there, this should be set to '-tunnel routeURL'.`
* Type: `JSWARM Parameters`

### OpenShift Service Account
The OpenShift service account used to run the provisioner container image needs to have permission to run containers as root. This can be done by giving the service account access to the OpenShift `anyuid` SCC. In a full install, the Jenkins service account is given these elevated privileges. The step that must be done beyond this in Jenkins is to ensure that the OpenShift oauth token being used to connect to the OpenShift cluster is the Jenkins service account token.
