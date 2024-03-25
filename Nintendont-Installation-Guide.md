# THIS PAGE IS WORK IN PROGRESS!!! 
### Bare-Bones Install
A bare-bones Nintendont install has three files:
```
base directory (SD or USB)
    └─ apps/
       └─ nintendont/
          ├─ boot.dol
          ├─ meta.xml
          └─ icon.png
```

### (optional) titles.txt
By default, Nintendont will pull game titles directly from the ROM. Developers are not always consistent with setting these titles; they often have formatting issues, or out-of-date names. To remedy this, copy `titles.txt` into your `nintendont/` folder
```
base directory (SD or USB)
    └─ apps/
       └─ nintendont/
          ├─ boot.dol
          ├─ meta.xml
          ├─ icon.png
          └─ titles.txt
```

### (optional) Gamecube Bios

