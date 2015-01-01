### Empty
```
root@pi:~# xbian-config sshrootlogin
Available arguments for module 'sshrootlogin' are:
status rootpass enable disable
```
### [status]
```
root@pi:~# xbian-config sshroot status
1
root@pi:~# xbian-config sshroot status
0
```
0 = disabled, 1 = enabled

### [rootpass]
```
root@pi:~# xbian-config sshroot rootpass
1
root@pi:~# xbian-config sshroot rootpass
0
```
0 = no root password set, 1 = root password set

### [enable]
```
root@pi:~# xbian-config sshroot enable
1
root@pi:~# xbian-config sshroot enable
0
```
0 = enabling root ssh login failed, 1 = enabling root ssh login failed succeeded

### [disable]
```
root@pi:~# xbian-config sshroot disable
1
root@pi:~# xbian-config sshroot disable
0
```
0 = disabling root ssh login failed, 1 = disabling root ssh login failed succeeded