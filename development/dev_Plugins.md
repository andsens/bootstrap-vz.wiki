# Plugins

Plugins are a key feature of bootstrap-vz.
Despite their small size (most plugins do not exceed 100 source lines of code)
they can modify the behavior of bootstrapped systems to a great extent.

Below you will find documentation for all plugins available for bootstrap-vz.
If you cannot find what you are looking for, consider [developing it yourself](http://bootstrap-vz.readthedocs.org)
and contribute to this list!


## Admin user

This plugin creates a user with passwordless sudo privileges.
It also disables the SSH root login.
If the EC2 init scripts are installed, the script for fetching the
SSH authorized keys will be adjust to match the username specified.

### Settings

* `username`: The username of the account to create.
  *`required`*

## Ansible ##

This plugin runs the supplied ansible playbook in the chrooted environment similar to the puppet plugin.

### Setting ###
  * `playbook`: the path to the playbook on the host OS. ex) `"/opt/playbooks/webserver.yml"`
    * required
  * `hosts`: If you have your playbook broken up into different plays, specify the hostnames of the plays you want to run on the resulting image. ex) `['webserver']`
  * `extra_vars`: You can supply extra vars to the playbook here with the same syntax. ex) `'foo=bar'` [Warning - There appears to be an issue with extra_vars and chroot connections with certain versions of ansible]
  * `tags`: Limit what runs on the playbook by providing the tags for tasks you'd like to run as a comma separated string. ex) `'install,configure'`
  * `skip_tags`: Same as `tags`, but excludes those tasks.
  * `opt_flags`: While not recommended, you can supply any other flags to the ansible playbook as an array of strings.  ex) `['-vvvv']`


## APT Proxy

This plugin creates a proxy configuration file for APT, so you could enjoy the benefits of using cached packages
instead of downloading them from the mirror every time.
You could just install `apt-cacher-ng` on the host machine and then add `"address": "127.0.0.1"` and
`"port": 3142` to the manifest file.

### Settings

* `address`: The IP or host of the proxy server.  
  *`required`*
* `port`: The port (integer) of the proxy server.  
  *`required`*
* `persistent`: Whether the proxy configuration file should remain on the machine or not.  
  Valid values: true, false  
  Default: `false`  
  *`optional`*


## cloud-init

This plugin installs and configures [cloud-init](https://packages.debian.org/wheezy-backports/cloud-init)
on the system. Depending on the release it installs it from either backports or the main repository.

cloud-init is only compatible with Debian wheezy and upwards.

### Settings

* `username`: The username of the account to create.  
  *`required`*
* `disable_modules`: A list of strings specifying which cloud-init modules should be disabled.  
  *`optional`*
* `metadata_sources`: A string that sets the
  [datasources](http://cloudinit.readthedocs.org/en/latest/topics/datasources.html) that cloud-init
  should try fetching metadata from.
  The source is automatically set when using the ec2 provider.  
  *`optional`*


## Docker

Install [docker](http://www.docker.io/) daemon in the image.
Uses init scripts for the official repository.

This plugin can only be used if the distribution being bootstrapped is at least `wheezy`,
as Docker needs a kernel version `3.8` or higher, which is available at the `wheezy-backports`
repository. There's also an architecture requirement, as it runs only on `amd64`.

### Settings

* `version`: Selects the docker version to install.
  To select the latest version simply omit this setting.  
  Default: `latest`  
  *`optional`*


## Image commands

The image commands plugin allows you to run arbitrary commands during the bootstrap process.
The commands are run at an indeterminate point *after* packages have been installed, but
*before* the volume has been unmounted.

### Settings

* `commands`: A list of lists containing strings. Each top-level item is a single command,
  while the strings inside each list comprise parts of a command. This allows for proper shell argument
  escaping (to circumvent this, simply put the entire command in a single string).
  In addition to the manifest variables `{root}` is also available.
  It points at the root of the image volume.  
  *`required`*  
  *`manifest vars`*


## minimize size

This plugin can be used to reduce the size of the resulting image.
Often virtual volumes are much smaller than their reported size until any data is written to them.
During the bootstrapping process temporary data like the aptitude cache is written to the volume
only to be removed again.

The minimize size plugin employs three different strategies to keep a low volume footprint:

* Mount folders from the host into key locations of the image volume to avoid any unneccesary disk writes.
* Use [zerofree](http://intgat.tigress.co.uk/rmy/uml/index.html) to deallocate unused sectors
  on the volume.
  On an unpartitioned volume this will be done for the entire volume, while it will only happen on
  the root partition for partitioned volumes.
* Use [vmware-vdiskmanager](https://www.vmware.com/support/ws45/doc/disks_vdiskmanager_eg_ws.html)
  to shrink the real volume size (only applicable when using vmdk backing).
  The tool is part of the [VMWare Workstation](https://my.vmware.com/web/vmware/info/slug/desktop_end_user_computing/vmware_workstation/10_0) package.

### Settings

* `zerofree`: Specifies if it should mark unallocated blocks as zeroes, so the volume could be better shrunk after this.  
  Valid values: true, false  
  Default: false  
  *`optional`*
* `shrink`: Whether the volume should be shrunk. This setting works best in conjunction with the
  zerofree tool.  
  Valid values: true, false  
  Default: false  
  *`optional`*


## NTP

This plugins installs the Network Time Protocol daemon and optionally defines which time servers it should use.

### Settings

* `servers`: A list of strings specifying which servers should be used to synchronize the machine clock.  
  *`optional`*


## Open Nebula

This plugin adds [OpenNebula contextualization](http://opennebula.org/documentation:rel4.2:cong)
to the image, which sets up the network configuration and SSH keys.

The virtual machine context should be configured as follows:
```
ETH0_DNS      $NETWORK[DNS, NETWORK_ID=2]
ETH0_GATEWAY  $NETWORK[GATEWAY, NETWORK_ID=2]
ETH0_IP       $NIC[IP, NETWORK_ID=2]
ETH0_MASK     $NETWORK[MASK, NETWORK_ID=2]
ETH0_NETWORK  $NETWORK[NETWORK, NETWORK_ID=2]
FILES         path_to_my_ssh_public_key.pub
```
The plugin will install all *.pub* files in the root authorized_keys file.
When using the ec2 provider, the USER_EC2_DATA will be executed if present.

### Settings

This plugin has no settings. To enable it add `"opennebula":{}` to the plugin section of the manifest.


## Pip install

Install packages from the Python Package Index via pip.

Installs `build-essential` and `python-dev` debian packages, so Python extension modules can be built.

### Settings

* `packages`: Python packages to install, a list of strings. The list can contain anything that
  `pip install` would accept as an argument, for example `awscli==1.3.13`.


## prebootstrapped

When developing for bootstrap-vz, testing can be quite tedious since the bootstrapping process can take a while.
The prebootstrapped plugin solves that problem by creating a snapshot of your volume right after all the
software has been installed. The next time bootstrap-vz is run, the plugin replaces
all volume preparation and bootstrapping tasks and recreates the volume from the snapshot instead.

The plugin assumes that the users knows what he is doing and e.g. doesn't check whether bootstrap-vz is
being run with a partitioned volume configuration, while the snapshot is unpartitioned.

When no snapshot or image is specified the plugin creates on and outputs its ID/path.
Specifying an ID/path automatically enables the second mode of operation which recreates the volume from
the specified snapshot instead of creating it from scratch.

### Settings

* `snapshot`: ID of the EBS snapshot to use.
  This setting only works with EBS backed EC2 configurations.
* `image`: Path to the loopbackvolume snapshot.
  This setting works with all configurable volume backings except EBS.

## Puppet

Installs [puppet](http://puppetlabs.com/) and optionally applies a manifest inside the chroot.
You can also have it copy your puppet configuration into the image so it is readily available
once the image is booted.

Keep in mind that when applying a manifest, the system is in a chrooted environment.
This can prevent daemons from running properly (e.g. listening to ports), they will also
need to be shut down gracefully (which bootstrap-vz cannot do) before unmounting the volume.
It is advisable to avoid starting any daemons inside the chroot at all.

### Settings

* `manifest`: Path to the puppet manifest that should be applied.  
  *`optional`*
* `assets`: Path to puppet assets. The contents will be copied into `/etc/puppet`
  on the image. Any existing files will be overwritten.  
  *`optional`*
* `enable_agent`: Whether the puppet agent daemon should be enabled.  
  *`optional`*


## root password

  Sets the root password. This plugin removes the task that disables the SSH password authentication.

### Settings

* `password`: The password for the root user.  
  *`required`*

## Unattended upgrades

Enables the [unattended update/upgrade feature](https://packages.debian.org/wheezy/unattended-upgrades)
in aptitude. Enable it to have your system automatically download and install security updates automatically
with a set interval.

### Settings

* `update_interval`: Days between running `apt-get update`.  
  *`required`*
* `download_interval`: Days between running `apt-get upgrade --download-only`  
  *`required`*
* `upgrade_interval`: Days between installing any security upgrades.  
  *`required`*


## Vagrant

Vagrant is a tool to quickly create virtualized environments. It uses "boxes" to make downloading and
sharing those environments easier. A box is a tarball containing a virtual volumes accompanied by an
[OVF specification](http://en.wikipedia.org/wiki/Open_Virtualization_Format) of the virtual
machine.

This plugin creates a vagrant box that is ready to be shared or deployed. At the moment it is only
compatible with the VirtualBox provider and doesn't requires any additional settings.


## Salt

Install [salt](http://www.saltstack.com/) minion in the image.
Uses [salt-bootstrap](https://github.com/saltstack/salt-bootstrap) script to install.

### Settings

* `install_source`: Source to install salt codebase from.      <span class="valid label label-primary"> `stable` for current stable,
  `daily` for installing the daily build, and `git` to install from git repository.  
  *`required`*
* `version`: Only needed if you are installing from `git`.
  <span class="valid label label-primary">`develop` to install current development head,     or provide any tag name or commit hash from [salt repo](https://github.com/saltstack/salt)  
  *`optional`*
* `master`: Salt master FQDN or IP  
  *`optional`*
* `grains`: Set [salt grains](http://docs.saltstack.com/en/latest/topics/targeting/grains.html) for this minion.
  Accepts a map with grain name as key and the grain data as value.  
  *`optional`*
