# Openstack Installation Guide for CentOS (ref. ver. 6.6)  
  
**NOTE** This text is the "translation" of the guide [Prisma](https://github.com/pon-prisma/OpenStack-Installation-Guide/wiki/1.-General-Configuration) if you are using `CentoOS` instead of `Ubuntu`.
Please refere to the link above the original document.   
  
## General Configurations  
  
## Introduction

In this guide, the step-by-step installation of OpenStack Icehouse is illustrated.
The commands after a `#` must be executed as the `root` user, while the ones after a `$` can be executed with any user (including `root`).
Features like IP addresses or passwords are kept general, with environment variables used instead (for example, `$MYSQL_IP` is used to replace `10.10.10.7`).

## Testbed Infrastructure Deployment

Each Openstack installation will have the following nodes with the relative configuration:

* **node01** - controller node & network node on which Keystone, Nova, Neutron and Glance services run  
  
* **node02** - compute node 1 on which Nova-Compute, Cinder (RBD) and Swift services run  
    - sdb 100G for Ceph   
    - sdc 100G for Swift  
  
* **node03** - compute node 2 (Nova-Compute) necessary to implement the Cluster Storage  
    - sdb 100G for Ceph  
    - sdc 100G for Swift  
  
* **node04** - node on which Ceilometer and Heat services run  
    - sdb 500G for MongoDB  
    - sdc 100G for Swift  
  
**Note: in the present guide, sdb/c volumes have been considered   as an example. Check the names of the corresponding devices in your system.**  

The architecture to be deployed is sketched in next figures.  
  
![prompt_install](https://github.com/pon-prisma/OpenStack-Installation-Guide/blob/master/screenshots/TestbedArchitectureOverview.png)  
  
  
![prompt_install](https://github.com/pon-prisma/OpenStack-Installation-Guide/blob/master/screenshots/storage_pon_prisma.png)  
  
  
## The installation roadmap  
The installation guide is organised as follows:  
* **Pre-requirements:**   
    * Step 1: Network interfaces configuration  
    * Step 2: Install Network Time Protocol (NTP)   
    * Step 3: Install the MySQL Python library  
    * Step 4: Install Openstack Packages on all nodes  
    * Step 5: Modify the /etc/hosts file   
    * Step 6: Install the distributed filesystem (Ceph)  
* **Basic services installation**:  
    * _Controller and Network node installation_:  
        * Step 1: MySQL installation/configuration  
        * Step 2: Install the message broker service (RabbitMQ)  
        * Step 3: Install Identity service (Keystone)  
        * Step 4: Install Image service (Glance)  
        * Step 5: Install Compute service (Nova)  
        * Step 6: Install Networking service (Neutron)  
        * Step 7: Install the dashboard (Horizon)  
    * _Compute node installation_:  
        * Step 1: Create nova-related groups and users with   specific id  
        * Step 2: Install Compute packages  
        * Step 3: Install Networking packages  
        * Step 4: Configuring Nova with Ceph-FS  
        * Step 5:Â Configure Live Migration  
* **Advanced services installation**:  
    * Swift  
    * Cinder  
    * Ceilometer   
    * Heat  
  
## Pre-requirements  
  
### Step 1: Network interfaces configuration  
  

As is described in the original guide [Prisma](https://github.com/pon-prisma/OpenStack-Installation-Guide/wiki/1.-General-Configuration), the configuration of at least two network interfaces is needed.  
In CentOS the configuration files for the network interfaces are in  
`vi /etc/sysconfig/network-scripts/`  
An example for a static configuration looks like this:  
```
NETMASK=255.255.255.0  
HWADDR=02:00:0a:0a:14:05  
BOOTPROTO=static  
IPADDR=10.10.20.5  
ONBOOT=yes
```  
`NETMASK`, `IPADDR` and  `HWADDR` are relative to your environment.  
  
**NOTE** To avoid problems in the installation of `Ceph` that will follow, edit the `HOSTNAME` field  in the `/etc/sysconfig/network` file using the name of the node in the public network. The modification will be set at the next reboot.      
  
Make sure that `ntp` is installed (as described also in the guide) and has the right servers addresses for your environment 
