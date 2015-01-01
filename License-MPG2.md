### Empty
```
root@xbian:~# xbian-config licensempg2
Available arguments for module 'licensempg2' are:
select insert delete update
```
### [select]

```
root@xbian:~# xbian-config licensempg2 select
1
```
0 = failed, 1 = succes, -2 = invalid license
### [update]
```
root@xbian:~# xbian-config licensempg2 update 0x12345678
1
```
0 = failed, 1 = succes, -2 = invalid license

### [delete]
```
root@xbian:~# xbian-config licensempg2 delete
1
```
0 = failed, 1 = succes