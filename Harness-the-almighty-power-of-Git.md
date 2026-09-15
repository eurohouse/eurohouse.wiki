## Harness the almighty power of Git

![007 James Bond](https://github.com/eurohouse/baron/blob/main/baron.002.08.webp?raw=true)

_Figure 1. 007 James Bond_

### Getting started
> [!IMPORTANT]
> Please run these commands in a sequential order. This sequence is designed for learning purposes. Once completed, it can be started with a fresh new experience, with all forementioned packages removed from the server.

### Installing single package
```
get -i https://github.com/infofintech/dice>main
```
### Replacing single packages
```
get dice -r infofintech/tetris infofintech/pong>main
```
### Replacing multiple packages
```
get pong tetris -r https://github.com/infofintech/mario infofintech/flicker infofintech/chess>main
```
### First remove, then install packages
```
get mario flicker chess -p infofintech/rollercoaster>main infofintech/virtualcity
```
### First install, then remove packages
```
get rollercoaster virtualcity -m infofintech/snake infofintech/bomberman>main
```
### Remove multiple packages
```
get -d snake bomberman
```