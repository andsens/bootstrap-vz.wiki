# bootstrap-vz

## Introduction
bootstrap-vz is a bootstrapping framework for Debian.  
It is specifically intended to bootstrap systems for virtualized environments.  
It runs without any user intervention and generates ready-to-boot images for
[a number of virtualization platforms](dev_Providers).

Its aim is to provide a reproducable bootstrapping process using [manifests](dev_Manifest)
as well as supporting a high degree of customizability through plugins.<br/>
bootstrap-vz was coded from scratch in python once the bash scripts that were used in the
[build-debian-cloud](https://github.com/andsens/build-debian-cloud) bootstrapper reached their
limits.

## Quick start
Here are a few quickstart tutorials for the most common images.  
If you plan on partitioning your volume, you will need the `parted` package and `kpartx`:
```sh
root@host:~# apt-get install parted kpartx
```

### VirtualBox Vagrant
```
user@host:~$ sudo -i # become root
root@host:~# git clone https://github.com/andsens/bootstrap-vz.git # Clone the repo
root@host:~# apt-get install qemu-utils debootstrap python-pip # Install dependencies from aptitude
root@host:~# pip install termcolor jsonschema fysom docopt pyyaml # Install python dependencies
root@host:~# bootstrap-vz/bootstrap-vz bootstrap-vz/manifests/virtualbox-vagrant.manifest.yml
```
If you want to use the [minimize_size](dev_Plugins#minimize_size) plugin,
you will have to install the `zerofree` package and
[VMWare Workstation](https://my.vmware.com/web/vmware/info/slug/desktop_end_user_computing/vmware_workstation/10_0)
as well.

### Amazon EC2 EBS backed AMI
```sh
user@host:~$ sudo -i # become root
root@host:~# git clone https://github.com/andsens/bootstrap-vz.git # Clone the repo
root@host:~# apt-get install debootstrap python-pip # Install dependencies from aptitude
root@host:~# pip install termcolor jsonschema fysom docopt pyyaml boto # Install python dependencies
root@host:~# bootstrap-vz/bootstrap-vz bootstrap-vz/manifests/ec2-ebs-debian-official-amd64-pvm.manifest.yml
```
To bootstrap S3 backed AMIs, bootstrap-vz will also need the `euca2ools` package.
However, version 3.2.0 is required meaning you must however install it directly
from the eucalyptus repository like this:
```sh
apt-get install --no-install-recommends python-dev libxml2-dev libxslt-dev gcc
pip install git+git://github.com/eucalyptus/euca2ools.git@v3.2.0
```

## Cleanup
bootstrap-vz tries very hard to clean up after itself both if a run was successful but also if it failed.
This ensures that you are not left with volumes still attached to the host which are useless.
If an error occurred you can simply correct the problem that caused it and rerun everything,
there will be no leftovers from the previous run
(as always there are of course rare/unlikely exceptions to that rule).
The error messages should always give you a strong hint at what is wrong, if that is not the case
please consider [opening an issue](https://github.com/andsens/bootstrap-vz/issues)
and attach both the error message and your manifest (preferably as a gist or similar).

## Dependencies
bootstrap-vz has a number of dependencies depending on the target platform and
[the selected plugins](dev_Plugins).
At a bare minimum the following python libraries are needed:

* [termcolor](https://pypi.python.org/pypi/termcolor)
* [fysom](https://pypi.python.org/pypi/fysom)
* [jsonschema](https://pypi.python.org/pypi/jsonschema)
* [docopt](https://pypi.python.org/pypi/docopt)
* [pyyaml](https://pypi.python.org/pypi/pyyaml)

To bootstrap Debian itself [debootstrap](https://packages.debian.org/wheezy/debootstrap)
is needed as well.  
Any other requirements are dependent upon the manifest configuration and are detailed in the corresponding
sections of the documentation.
bootstrap-vz will however warn you if a requirement has not been met, before the bootstrapping process begins.