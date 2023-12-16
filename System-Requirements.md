## Client Side

### Minimal Requirements
* Device Type: Any
* Platform: Any
* Connection: Internet
* Components: Web Browser, HTML5, CSS3, JS ES6
* Extensions: None

### Recommended Requirements (Benchmark)
* Device Type: Desktop
* Platform: Ubuntu 23.04
* Connection: Internet
* Components: Microsoft Edge
* Extensions: None

![Collage](https://github.com/eurohouse/eurohouse/blob/main/eurohouse-screenshot.png?raw=true)

### Welcome Screen

After the package installation is completed, the app user interface with welcome screen will show up. Clicking on user avatar will prompt you to the main menu which you can set up by clicking Expand/Collapse button to adjust the menu elements as you wish to. You can also hide the avatar from the main menu and welcome screen, so to switch between these menus you can click on Escape button. You can define whether the main menu is being introduced with icons like in macOS-like web desktop or with the Eurohouse default menu button list. You can set up any wallpaper within the app, just install any wallpaper collection via Git and switch it with the Live Wallpaper Collection switcher on the top of the app screen. Wallpaper collections made by Eurohouse are specially designed for the app for the better app usage experience.

![Collage](https://github.com/eurohouse/baron/blob/main/baron.002.10.png?raw=true)

## Server Side

Eurohouse UX/UI is an excellent solution for web hosting! One of its key features is that this app can download packages even without third-party components.

### Minimal Requirements
* Device Type: Any
* Platform: POSIX
* Connection: Internet
* Components: Git, Web Server, PHP, Text Editor, Terminal
* Extensions: PHP Apache, PHP Multibyte String, PHP Iconv, PHP BCMath

### Recommended Requirements (Benchmark)
* Device Type: Desktop
* Platform: Ubuntu 23.04
* Connection: Internet
* Components: Git, Apache HTTP Server, PHP, MySQL
* Extensions: PHP Apache, PHP MBString, PHP GD, PHP Iconv, PHP BCMath, PHP Imagick

![Collage](https://github.com/eurohouse/baron/blob/main/baron.002.11.png?raw=true)

### Deployment

Here are the instructions on how to host your own copy of Eurohouse UX/UI source code:

* On your server-side device, open Terminal in your server document root directory and execute the following command:
* **git clone https://github.com/eurohouse/eurohouse**.
* Once clone is completed, make sure the Apache HTTP Server is loaded and working.
* Move all files located in a newly cloned repository directory to your web server document root directory.
* Delete repository directory and change mode of your web document root directory to 777 (full access for everyone).
* Open your web browser and go to your server host directory URL.
* The app was launched in your web browser while automatically downloading all needed packages. When completed, the app welcome page will show up so you can now use the app and all its features introduced here.

![Collage](https://github.com/eurohouse/baron/blob/main/baron.002.12.png?raw=true)