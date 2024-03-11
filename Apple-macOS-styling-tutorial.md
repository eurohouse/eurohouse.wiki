![macOS](https://github.com/infofintech/osx/blob/main/osx.2017.00.png?raw=true)

## Apple macOS styling tutorial

### Styling and interface
```
macros back_color: C7C7C7; fore_color: 14CAFC; input_color: F7F7F7; back_text_color: FFFFFF; fore_text_color: FFFFFF; input_text_color: 000000; arc_fore_color: 1861EE; arc_input_color: D7D7D7; radius: 7; box_shadow: 0; gradient_deg: 180; opacity: 64
```
OR
```
macros back_color: C7C7C7; fore_color: DC9D3F; input_color: F7F7F7; back_text_color: FFFFFF; fore_text_color: FFFFFF; input_text_color: 000000; arc_fore_color: C31130; arc_input_color: D7D7D7; radius: 7; box_shadow: 0; gradient_deg: 180; opacity: 64
```
OR
```
macros back_color: C7C7C7; fore_color: F95B73; input_color: F7F7F7; back_text_color: FFFFFF; fore_text_color: FFFFFF; input_text_color: 000000; arc_fore_color: F9253D; arc_input_color: D7D7D7; radius: 7; box_shadow: 0; gradient_deg: 180; opacity: 64
```

### Configuring fonts
```
macros font_ascii: sfprom.ttf; font_latin: sfprom.ttf; font_phone: arialuni.ttf; font_greek: sfprom.ttf; font_cyril: sfprom.ttf; font_arabi: sfprom.ttf; font_korea: arialuni.ttf; font_china: arialuni.ttf; font_other: arialuni.ttf; font_emoji: appemoji.ttf; reload
```
OR
```
macros font_ascii: sfmono.ttf; font_latin: sfmono.ttf; font_phone: arialuni.ttf; font_greek: sfmono.ttf; font_cyril: sfmono.ttf; font_arabi: sfmono.ttf; font_korea: arialuni.ttf; font_china: arialuni.ttf; font_other: arialuni.ttf; font_emoji: appemoji.ttf; reload
```

### Setting up sound effects
Without reloading page
```
macros alarm_sound: iphone_tune.wav; ticking_sound: sfx_timer.wav; background_sound: sfx_vinyl.wav; focus_sound: macos_mouse.wav; type_sound: macos_keyboard.wav; error_sound: macos_ding.wav; notify_sound: macos_notify.wav; bind_sound: macos_infobar.wav; hit_sound: macos_popup.wav; suffer_sound: macos_popup.wav
```
With reloading page
```
macros alarm_sound: iphone_tune.wav; ticking_sound: sfx_timer.wav; background_sound: sfx_vinyl.wav; focus_sound: macos_mouse.wav; type_sound: macos_keyboard.wav; error_sound: macos_ding.wav; notify_sound: macos_notify.wav; bind_sound: macos_infobar.wav; hit_sound: macos_popup.wav; suffer_sound: macos_popup.wav; reload
```