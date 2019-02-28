This is a guide for how to get the latest version of the provisioner into your OpenShift environment. In truth, the only part that you need to upgrade when you have a running cluster is the actual provisioning image. The playbook below attempts to kick off a build of the latest tagged provisioner so that the image becomes available in your cluster. You can monitor the status of the upgrade in the `Builds` section of your OpenShift cluster in the `redhat-multiarch-qe` project.

### Preparing Your Environment
Before you can run the upgrade playbook, you'll need to make sure that your clone of the multiarch-ci-provisioner is up to date with the latest tagged release. If you don't have a clone of the directory on hand, see the [Installing the Prerequisites](https://github.com/RedHat-MultiArch-QE/multiarch-ci-provisioner/wiki#installing-the-prerequisites) section of the installation guide.
```
$ cd multiarch-ci-provisioner
$ git fetch origin --tags
$ git checkout v1.2.2
```

### Running the Upgrade
Now that you've configured the playbook to suit your installation needs, it's time to run the installation!
```
$ cd install/ansible
$ ansible-playbook -K -i [inventory-file-name] upgrade.yml
```

### Troubleshooting
If you're having any issues running the upgrade, take a look at the comments in the [Running the Installer](https://github.com/RedHat-MultiArch-QE/multiarch-ci-provisioner/wiki#running-the-installer) section of the installation guide.