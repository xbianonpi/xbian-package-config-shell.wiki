All commands in the network module gives a return code of either 0 or 1, where 0 is failure and 1 is success

In case of success, the module will print the expected output or simply "1" if it's an action, in case of failure one of these error codes will be printed at stdout

```
  -1: Wrong number of arguments
  -2: Invalid argument
  -3: No interfaces available
  -4: Invalid interface
  -5: Interface not configured
  -6: Invalid IP
  -7: Invalid netmask
  -8: Invalid Gateway
  -9: Invalid DNS
  -10: Invalid wireless protection
  -11: WLAN already restarting
  -12: Awaiting progress status
```

### Empty
```
root@xbian:~# xbian-config network
Available arguments for module 'network' are:
list status dhcp static credentials scan restart progress type
```
### [list]
```
root@xbian:~# xbian-config network list
eth0
wlan0
```
### [status] in case of wlan
```
root@xbian:~# xbian-config network status wlan0
MODE dhcp
STATE UP
IP 
NETMASK 
GATEWAY 
NAMESERVER1 192.168.1.1
NAMESERVER2 
PROTECTION WPA
SSID myssid
KEY mykey
```
### [status] in case of wired
```
root@xbian:~# xbian-config network status eth0 
MODE dhcp
STATE DOWN
IP 
NETMASK 
GATEWAY 
NAMESERVER1 192.168.1.1
NAMESERVER2 
```
### [dhcp]
```
root@xbian:~# xbian-config network dhcp eth0
1
```
See the beginning of this page for possible output
### [static]
This command take 4 to 5 arguments, the nameservers are optional (Inteface IP Netmask Gateway Nameserver1 Nameserver2)
```
root@xbian:~# xbian-config network static eth0 192.168.1.13 255.255.255.0 192.168.1.1 192.168.1.1
1
```
See the beginning of this page for possible output
### [credentials]
This command take 3 to 4 arguments, key is only used for Open protection mode

Mode can be one of WPA, WEP or Open (case sensitive)
```
root@xbian:~# xbian-config network credentials wlan0 WPA myssid mykey                           
1
```
See the beginning of this page for possible output
### [scan]
This command takes the wlan interface as the only argument
```
root@xbian:~# xbian-config network scan wlan0                         
5XE9BF-0DDEBC,on,WPA2,100
Zy_private_E8K4RE,on,WPA2,64
Zy_private_L355I8,on,WPA2,44
ZiggoJQ9Q3V,on,WPA,20
Tele2-modem,off,WPA2,7
```
The output list contains of three variables.<br />
1) Name of the access point<br />
2) Security, can be on or off<br />
3) Security type, WEP or WPA<br />
4) Signal strength
<br />
See the beginning of this page for possible return codes

### [restart]
This command will restart a wlan interface. Only one interface can restart at the time. If a restart is already in progress it will return -11.
```
root@xbian:~# xbian-config network restart wlan0
1
```
See the beginning of this page for other possible return codes

### [progress]
This command will tell the status of the restart progress.
```
root@xbian:~# xbian-config network progress wlan0
1
```
2: Restart in progress, 1: Successfully connected to wlan, 0: Failed to connect to wlan or wlan was not restarted.

See the beginning of this page for other possible return codes

### [type]
Show the type of adapter of connected adapters
```
root@xbian:~# xbian-config network type eth0
0
```
```
root@xbian:~# xbian-config network type wlan0
1
```
1: Wlan, 0: Lan