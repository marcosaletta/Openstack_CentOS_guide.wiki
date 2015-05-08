## Configuration example for network interfaces  

  
###Public Interface (ex `eth0`) 
  
For comparison the previous configuration is left commented.  
```
DEVICE=eth1
HWADDR=00:1E:C9:AD:C1:1F
#TYPE=Ethernet
UUID=96a515a1-d023-40c8-8f7f-fbbd082a0985
ONBOOT=yes
NM_CONTROLLED=yes
BOOTPROTO=static
#IPADDR=192.168.1.2
#NETMASK=255.255.255.0
#GATEWAY=192.168.1.254
IPV6INIT=no
USERCTL=no
DEFROUTE=no
BRIDGE="br-ex"
TYPE="OVSPort"
DEVICETYPE="ovs"
OVS_BRIDGE=br-ex
```      
  
###Bridge `br-ex`  
  
```  
DEVICE=br-ex
ONBOOT=yes
BOOTPROTO=static
DELAY=0
IPADDR=$pub-ip-adr
NETMASK=$netmask-adr
GATEWAY=$gateway-adr
NM_CONTROLLED="yes"
#DEFROUTE="yes"
#IPV4_FAILURE_FATAL="yes"
#IPV6INIT=no
TYPE="OVSBridge"
DEVICETYPE="ovs"
```  
       
###Private Interface (ex `eth1`)  
```  
DEVICE=eth1
HWADDR=00:1E:C9:AD:C1:1D
TYPE=Ethernet
UUID=0231e3a9-0c36-4206-8b43-56b7f730f2a1
ONBOOT=yes
NM_CONTROLLED=no
BOOTPROTO=static
IPADDR=$pri-ip-adr
NETMASK=$netmask-adr
GATEWAY=$gateway-adr
```