### Empty
```
root@xbian:~# xbian-config videoflags
Available arguments for module 'videoflags' are:
list select update
```
### [list]
```
root@xbian:~# xbian-config videoflags list
hdmi_force_hotplug
hdmi_ignore_hotplug
hdmi_ignore_cec_init
hdmi_ignore_cec
disable_overscan
```
### [select]
```
root@xbian:~# xbian-config videoflags select hdmi_force_hotplug
0
```
0: Disabled, 1: Enabled
### [update]
```
root@xbian:~# xbian-config videoflags update hdmi_force_hotplug 1
0
```
0: Failed, 1: Success