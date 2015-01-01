### Empty
```
root@xbian:~# xbian-config xbmc
Available arguments for module 'xbmc' are:
guires webserver
```
### [guires]
- list
- select
- update

```
root@xbian:~# xbian-config xbmc guires list
480
540
720
1080
```
```
root@xbian:~# xbian-config xbmc guires select
720
```
```
root@xbian:~# xbian-config xbmc guires update 720
1
```
1: Succes, 0: Failed
### [webserver]
- Select
- Update

```
root@xbian:~# xbian-config xbmc webserver select
1
```
1: Enabled, 0: Disabled
```
root@xbian:~# xbian-config xbmc webserver update enable
1
```
1: Succes, 0: Failed
