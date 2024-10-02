Welcome to the notes wiki!

- [[Druid|https://github.com/luoyh/notes/wiki/2017-01-12-Druid]]
- [[nginx|https://github.com/luoyh/notes/wiki/2017-01-12-nginx]]
- [[chrome.extensions|https://github.com/luoyh/notes/wiki/2017-01-19-chrome.extensions]]
- [[git|https://github.com/luoyh/notes/wiki/2017-01-19-git]]
- [[vi|https://github.com/luoyh/notes/wiki/2017-01-19-vi]]
- [[linux|https://github.com/luoyh/notes/wiki/2017-01-22-linux]]
- [[vmware|https://github.com/luoyh/notes/wiki/2017-01-25-vm]]


```
bc834-d8c1c
0ce26-26f2a
b49d0-19026
e8120-87557
444b9-29f46
e22fa-c93f1
0c08a-4093d
98d1c-331a5
3e280-1ba2c
4efa8-490a1
62cdc-0fee5
ca750-4ffb0
2de46-f6409
d97d8-560a0
b3241-d942f
05fb1-30e34

```


### remove steam game show in windows uninstall list

```bat
@title Remove Steam Uninstall Links From Windows
@net session >nul 2>&1
@if %errorlevel% == 0 (
    @for /F "delims=" %%a in ('reg query HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall ^| findstr /C:"Steam App"') do @reg delete "%%a" /f
    @for /F "delims=" %%a in ('reg query HKLM\SOFTWARE\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall ^| findstr /C:"Steam App"') do @reg delete "%%a" /f
    @echo Success!
    @pause>nul
) else (
    @echo You do not have Administrator Priveleges. Try right clicking and choosing 'run as administrator '
    @pause>nul
)
```