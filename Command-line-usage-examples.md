## Command line usage examples

![Collage](https://github.com/eurohouse/baron/blob/main/baron.001.12.png?raw=true)

### Check currently set parameters
```
# Color; back_color; fore_color; input_color; back_text_color; fore_text_color; input_text_color; blank_color; blank_text_color; arc_fore_color; arc_input_color; # UI; radius; box_shadow; gradient_deg; gloss; opacity; avatar; # Sound; mute; alarm_sound; ticking_sound; background_sound; focus_sound; type_sound; error_sound; notify_sound; bind_sound; hit_sound; suffer_sound;
```
```
# Font; font_ascii; font_latin; font_phone; font_greek; font_cyril; font_arabi; font_korea; font_china; font_other; font_emoji; # UX; theme; menu; icons; # Lock; lock_background; lock_avatar; lock_music; lock_font; lock_sound;
```
### Date and time formats
```
date_format: Y-m-d; time_format: H:i:s; # ISO 8601;
```
```
date_format: d.m.Y; time_format: H:i:s; # European;
```
```
date_format: M j Y; time_format: h:i A; # British;
```
```
date_format: D M j; time_format: h:i A; # American;
```
```
date_format: Y年n月j日; time_format: G时间i分s秒; # 中国;
```
```
date_format: Y年n月j日; time_format: G時間i分s秒; # 日本;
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
> [!NOTE]
> These are some examples of macros commands where commenting should not be put at the end of the sequence.
```
# Adding vintage flair and navigate back; vintage: 1; sepia: 50; grayscale: 50; _;
```
```
# Clear messages and go to chat; >> ; _news_feed;
```
```
# Display contents of multiple packages; *media,avatar,bootfont;
```
```
# Only Eurohouse wallpapers; lock_background: baron,cappuccino,epoque,mascarpone; =;
```
```
# Unbind other users; &;
```
> [!WARNING]
> Be careful! This command will destroy all your personal data with other stats attached to your account so proceed with caution.
```
## Kiss your account goodbye; ~;
```