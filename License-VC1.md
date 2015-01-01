### Empty
```
root@xbian:~# xbian-config licensevc1 
Available arguments for module 'licensevc1' are:
select insert delete update
```
### [select]

```
root@xbian:~# xbian-config licensevc1 select
1
```
0 = failed, 1 = succes, -2 = invalid license
### [update]
```
root@xbian:~# xbian-config licensevc1 update 0x12345678
1
```
0 = failed, 1 = succes, -2 = invalid license

### [delete]
```
root@xbian:~# xbian-config licensevc1 delete
1
```
0 = failed, 1 = succes