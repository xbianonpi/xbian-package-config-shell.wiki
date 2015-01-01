### Empty
```
root@xbian:~# xbian-config locales
Available arguments for module 'locales' are:
select list update
```
### [select]
```
root@xbian:~# xbian-config locales select
en_GB.UTF-8
```

### [list]
```
root@xbian:~# xbian-config locales list A
aa_DJ,Afar_(Djibouti),0,
aa_ER,Afar_(Eritrea),0,
aa_ET,Afar_(Ethiopia),0,
af_ZA,Afrikaans,0,Afrikaans
am_ET,Amharic,0,Amharic
an_ES,Aragonese,0,
ar_AE,Arabic_(United_Arab_Emirates),0,
ar_BH,Arabic_(Bahrain),0,Arabic
ar_DZ,Arabic_(Algeria),0,Arabic
ar_EG,Arabic_(Egypt),0,Arabic
ar_IN,Arabic_(India),0,Arabic
ar_IQ,Arabic_(Iraq),0,Arabic
ar_JO,Arabic_(Jordan),0,Arabic
ar_KW,Arabic_(Kuwait),0,Arabic
ar_LB,Arabic_(Lebanon),0,Arabic
ar_LY,Arabic_(Libyan_Arab_Jamahiriya),0,Arabic
ar_MA,Arabic_(Morocco),0,Arabic
ar_OM,Arabic_(Oman),0,Arabic
ar_OA,Arabic_(Qatar),0,Arabic
ar_SA,Arabic_(Saudi_Arabia),0,Arabic
ar_SD,Arabic_(Sudan),0,Arabic
ar_SY,Arabic_(Syrian_Arab_Republic),0,Arabic
ar_TN,Arabic_(Tunisia),0,Arabic
ar_YE,Arabic_(Yemen),0,Arabic
as_IN,Assamese,0,
ast_ES,Asturian,0,
az_AZ,Azerbaijani,0,
hy_AM,Armenian,0,
sq_AL,Albanian_(Albania),0,
sq_MK,Albanian_(Macedonia),0,
```
Columns:
1) ISO language code
2) Language name
3) XBian supported
4) XBMC language name (if supported)
```

### [update]
```
root@xbian:~# xbian-config locales update en_GB
1
```
If a language was never generated, it will do this first. This can take up to 1 minute. A reboot is needed for the changes to take effect.