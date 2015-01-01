### Empty
```
root@xbian:~# xbian-config resizesd
Available arguments for module 'resizesd' are:
check resize
```
### [check]
```
root@xbian:~# xbian-config resizesd check
1
```
-1: Already resized, 1: Need resize, 0: Failure

### [resize]
```
root@xbian:~# xbian-config resizesd resize
1
```
-1: Already resized, 1: Will resize on reboot, 0: Failure