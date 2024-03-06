## Command line usage

### Date/time formats
```
macros date_format: Y-m-d; time_format: H:i:s
```
```
macros date_format: D j M; time_format: H:i
```
```
macros date_format: M j; time_format: g:i A
```
```
macros date_format: Y年m月d日; time_format: H時i分s秒
```
### Git-based package manager
```
get -i https://github.com/infofintech/system https://github.com/eurohouse/eurohouse>main
```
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
```
get -d monopoly osx metro tetris flicker rollercoaster snake bomberman
```