## Date/time formats
### Standard ISO 8601 date/time format:
```
macros date_format: Y-m-d; time_format: H:i:s
```
### European-style date/time format:
```
macros date_format: D j M; time_format: H:i
```
### American-style date/time format:
```
macros date_format: M j; time_format: g:i A
```
### Japanese-style date/time format:
```
macros date_format: Y年m月d日; time_format: H時i分s秒
```
## Git-based package manager
### Installing/updating multiple packages
```
get -i https://github.com/infofintech/system https://github.com/eurohouse/eurohouse>main
```
### Replacing one package for multiple others
```
get snake -r infofintech/tetris infofintech/pong
```
### Replacing mirrored set of packages
```
get pong snake tetris -r https://github.com/infofintech/virtualcity infofintech/rollercoaster infofintech/chess>main
```
### Remove then install any set of packages
```
get retro 2012 -p https://github.com/eurohouse/botticelli>main eurohouse/orchestra infofintech/2018>main infofintech/2020
```
### Install then remove any set of packages
```
get osx metro -m eurohouse/baron>main eurohouse/cappuccino eurohouse/nestor>main https://github.com/eurohouse/boheme
```
### Removing multiple packages at once
```
get -d monopoly osx metro tetris flicker rollercoaster snake bomberman
```