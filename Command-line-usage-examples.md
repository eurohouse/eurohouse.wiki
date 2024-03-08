## Command line usage examples
### Date and time formats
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
macros date_format: D M j; time_format: H:i:s
```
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
### Executing macros
#### Adding vintage flair and navigate back
```
macros vintage: 1; sepia: 50; grayscale: 50; back
```
#### Clear messages and access chat (only works in root account)
```
macros >>; _news_feed
```
#### Clear your password and log out
```
macros ~; logout
```
#### Display contents of multiple packages
```
macros *botticelli,orchestra,vaudeville
```
#### Unbind other users
```
macros &&
```
#### Kiss your account goodbye
```
macros good riddance
```