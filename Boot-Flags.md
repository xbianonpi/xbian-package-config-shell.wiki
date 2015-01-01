### Empty
```
root@xbian:~# xbian-config bootflags
Available arguments for module 'bootflags' are:
list select update
```
### [list]
```
root@xbian:~# xbian-config bootflags list
splash
```
### [select]
```
root@xbian:~# xbian-config bootflags select splash
0
```
0: Disabled, 1: Enabled
### [update]
```
root@xbian:~# xbian-config bootflags update splash 1
0
```
0: Failed, 1: Success