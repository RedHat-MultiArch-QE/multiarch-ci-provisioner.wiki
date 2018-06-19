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
```
### Configuring the Playbook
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

### Setting the Installation Options
The multiarch-ci-provisioner is capable installing only specific components as well as overriding other user variables. You can find the configurations file at `install/ansible/group_vars/openshift_master.yml`.

The default configuration is as follows:
```
# For openshift cluster deployment
deploy_cluster: true
# For multiarch-qe provisioner deployment
deploy_provisioner: true

# openshift configuration options
openshift_master_external_ip: "{{ (inventory_hostname is match('(?:[0-9]{1,3}\\.){3}[0-9]{1,3}')) | ternary(inventory_hostname, ansible_default_ipv4.address) }}"
openshift_master_hostname: "{{ (inventory_hostname == 'localhost') | ternary(openshift_master_external_ip, inventory_hostname) }}"
openshift_master_fqdn: "{{ openshift_master_external_ip }}.xip.io }}"
openshift_host_data_dir: /var/lib/origin/local
openshift_install_mode: binary

# container template locations
templates_dir: "{{ playbook_dir }}/../../templates"
jenkins_template_path: "{{ templates_dir }}/jenkins-persistent.yml"
provisioner_template_path: "{{ templates_dir }}/provisioner.yml"

# github repositories
github_clone_org: redhat-multiarch-qe
github_repo_ref: v1.0

# openshift_urls
openshift_version: 3.9.0
openshift_3_9_0_id: 191fece
openshift_3_7_2_id: 282e43f
openshift_3_7_1_id: ab0f056
openshift_3_7_0_id: 7ed6862
openshift_3_6_1_id: 008f2d5
openshift_3_6_0_id: c4dd4cf
openshift_id: "{{ lookup('vars', 'openshift_' + openshift_version | replace('.', '_') + '_id') }}"
openshift_download_url: https://github.com/openshift/origin/releases/download/v{{ openshift_version }}/openshift-origin-client-tools-v{{ openshift_version }}-{{ openshift_id }}-linux-64bit.tar.gz

# kerberos and beaker credentials
credentials_dir: "{{ playbook_dir }}/../../credentials"
secrets_dir: "{{ playbook_dir }}/../secrets"
kerberos_keytab_path: "{{ credentials_dir }}/{{ kerberos_principal }}.keytab"
beaker_private_key_path: "{{ credentials_dir }}/id_rsa"
beaker_public_key_path: "{{ credentials_dir }}/id_rsa.pub"
```
While power users may be interested in overriding additional variables, for most users, the only variables worth investigating are the following:
```
# For openshift cluster deployment
deploy_cluster: true
# For multiarch-qe provisioner deployment
deploy_provisioner: true
```
If you just want to install a single node OpenShift cluster without deploying the provisioner, you should set `deploy_cluster` to `true` and `deploy_provisioner` to false.

If you want to install the provisioner on an existing OpenShift cluster, you should set `deploy_cluster` to `false` and `deploy_provisioner` to `true`.

For a full installation, both variables should be set to `true`.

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

#### Installing a Single Node OpenShift Cluster via Ansible
Now that you've configured the playbook to suit your installation needs, it's time to run the installation!
```
$ cd install/ansible
$ ansible-playbook -K -i [inventory-file-name] install.yml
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
The OpenShift service account used to run the provisioner container image needs to have permission to run containers as root. In a full install, the Jenkins service account is given these elevated privileges. The step that must be done beyond this in Jenkins is to ensure that the OpenShift oauth token being used to connect to the OpenShift cluster is the Jenkins service account token. This is output to the console as the last step in the full installation process.
