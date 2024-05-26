## Harness the almighty power of Git
![Collage](https://github.com/eurohouse/baron/blob/main/baron.001.13.png?raw=true)
### Git-based package manager
> [!NOTE]
> Please run these commands in a sequential order
```
get -i https://github.com/infofintech/dice>main
```
```
get dice -r infofintech/tetris infofintech/pong>main
```
```
get pong tetris -r https://github.com/infofintech/mario infofintech/flicker infofintech/chess>main
```
```
get mario flicker chess -p infofintech/rollercoaster>main infofintech/virtualcity
```
```
get rollercoaster virtualcity -m infofintech/snake infofintech/bomberman>main
```
```
get -d snake bomberman
```