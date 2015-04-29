##Introduction     
  
In this guide, the step-by-step installation of OpenStack Icehouse is illustrated. The commands after a  #  must be executed as the  root  user, while the ones after a  $  can be executed with any user (including  root ).   Features like IP addresses or passwords are kept general, with environment variables used instead (for example,  $MYSQL_IP  is used to replace  10.10.10.7 ).
  
  
  
##Testbed Infrastructure Deployment  
Each Openstack installation will have the following nodes with the relative configuration:  
  
•node01 - controller node & network node on which Keystone, Nova, Neutron and Glance services run   
  
  
•node02 - compute node 1 on which Nova-Compute, Cinder (RBD) and Swift services run  
  ◦sdb 100G for Ceph   
  ◦sdc 100G for Swift  
  
  
•node03 - compute node 2 (Nova-Compute) necessary to implement the Cluster Storage  
  ◦sdb 100G for Ceph  
  ◦sdc 100G for Swift  
  
  
•node04 - node on which Ceilometer and Heat services run
  ◦sdb 500G for MongoDB  
  ◦sdc 100G for Swift  
    
