## Command line usage examples

### Check currently set parameters
Appearance
```
macros back_color; fore_color; input_color; back_text_color; fore_text_color; input_text_color; arc_fore_color; arc_input_color; radius; box_shadow; gradient_deg; mute; gloss; background; opacity
```
Fonts
```
macros font_ascii; font_latin; font_phone; font_greek; font_cyril; font_arabi; font_korea; font_china; font_other; font_emoji; reload
```
Sound effects
```
macros alarm_sound; ticking_sound; background_sound; focus_sound; type_sound; error_sound; notify_sound; bind_sound; hit_sound; suffer_sound
```

### Date and time formats
ISO 8601
```
macros date_format: Y-m-d; time_format: H:i:s
```
European
```
macros date_format: d.m.Y; time_format: H:i:s
```
American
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
Adding vintage flair and navigate back
```
macros vintage: 1; sepia: 50; grayscale: 50; back
```
Clear messages and access chat (only works in root account)
```
macros >>; _news_feed
```
Clear your password and log out
```
macros ~; logout
```
Display contents of multiple packages
```
macros *botticelli,orchestra,vaudeville
```
Unbind other users
```
macros &&
```
Kiss your account goodbye
```
macros good riddance
```