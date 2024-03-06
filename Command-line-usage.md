## Command line usage

### Date/time formats

#### ISO 8601
```
macros date_format: Y-m-d; time_format: H:i:s
```
#### European
```
macros date_format: d.m.Y; time_format: H:i:s
```
#### American
```
macros date_format: n/j/Y; time_format: g:i:s A
```
#### Japanese
```
macros date_format: Y年m月d日; time_format: H時i分s秒
```

### Git-based package manager

#### Installation
```
get -i https://github.com/infofintech/system https://github.com/eurohouse/eurohouse>main
```
#### Replacement
```
get snake -r infofintech/tetris infofintech/pong
```
```
get pong snake tetris -r https://github.com/infofintech/virtualcity infofintech/rollercoaster infofintech/chess>main
```
```
get retro 2012 -p https://github.com/eurohouse/botticelli>main eurohouse/orchestra infofintech/2018>main infofintech/2020
```
```
get osx metro -m eurohouse/baron>main eurohouse/cappuccino eurohouse/nestor>main https://github.com/eurohouse/boheme
```
#### Uninstallation
```
get -d monopoly osx metro tetris flicker rollercoaster snake bomberman
```