## Command line usage examples
### Check currently set parameters
```
# UX/UI; back_color; fore_color; input_color; back_text_color; fore_text_color; input_text_color; arc_fore_color; arc_input_color; radius; box_shadow; gradient_deg; mute; gloss; vintage; sepia; grayscale; background; opacity;
```
```
# Sounds; alarm_sound; ticking_sound; background_sound; focus_sound; type_sound; error_sound; notify_sound; bind_sound; hit_sound; suffer_sound;
```
```
# Fonts; font_ascii; font_latin; font_phone; font_greek; font_cyril; font_arabi; font_korea; font_china; font_other; font_emoji;
```
### Date and time formats
```
date_format: Y-m-d; time_format: H:i:s; # ISO 8601;
```
```
date_format: d.m.Y; time_format: H:i:s; # European;
```
```
date_format: D M j; time_format: h:i A; # American;
```
### Setting permanent wallpaper
> [!NOTE]
> To run these commands with success, you should have installed the following packages
```
get -i eurohouse/baron eurohouse/epoque eurohouse/mascarpone infofintech/kunstkammer
```
```
# Ascent; background: mascarpone.002.00.png; lock: 1; entry: ; hour: 01;
```
```
# Autumn; background: epoque.002.00.png; lock: 1; entry: ; hour: 05;
```
```
# Azul; background: mascarpone.002.00.png; lock: 1; entry: ; hour: 14;
```
```
# Bliss; background: mascarpone.002.00.png; lock: 1; entry: ; hour: 12;
```
```
# Blue hills; background: baron.000.00.png; lock: 1; entry: ; hour: 20;
```
```
# Follow; background: mascarpone.003.00.png; lock: 1; entry: ; hour: 02;
```
```
# Stonehenge; background: kunstkammer.001.00.png; lock: 1; entry: ; hour: 02;
```
```
# Sunset; background: mascarpone.001.00.png; lock: 1; entry: ; hour: 21;
```
```
# Tulips; background: mascarpone.003.00.png; lock: 1; entry: ; hour: 17;
```
```
# Wind; background: mascarpone.003.00.png; lock: 1; entry: ; hour: 20;
```
```
# Winter; background: mascarpone.003.00.png; lock: 1; entry: ; hour: 14;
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
# Unbind other users; &;
```
> [!WARNING]
> Be careful! This command will destroy all your personal data with other stats attached to your account so proceed with caution.
```
## Kiss your account goodbye; ~;
```