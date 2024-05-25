## System Requirements

![Collage](https://github.com/eurohouse/baron/blob/main/baron.002.08.png?raw=true)

### Client Side (Frontend)

| System Requirements | Minimal                           | Recommended                                            |
| ------------------- | --------------------------------- | ------------------------------------------------------ |
| Device Type         | Any                               | Any                                                    |
| Operating System    | Any                               | Any                                                    |
| Infrastructure      | Web 2.0 (IPv4, TCP, HTTP/2)       | Web 2.0+ (IPv4/IPv6, TCP/UDP, HTTP/2+)                 |
| Components          | Web Browser (HTML5, CSS3, JS ES6) | Web Browser (HTML5+, CSS3+, JS ES6+, Blink/WebKit, V8) |

#### Welcome Screen

After the package installation is completed, the app user interface with welcome screen will show up. Clicking on user avatar will prompt you to the main menu which you can set up by clicking Expand/Collapse button to adjust the menu elements as you wish to. You can also hide the avatar from the main menu and welcome screen, so to switch between these menus you can click on Escape button. You can define whether the main menu is being introduced with icons like in macOS-like web desktop or with the Eurohouse default menu button list. You can set up any wallpaper within the app, just install any wallpaper collection via Git and switch it with the Live Wallpaper Collection switcher on the top of the app screen. Wallpaper collections made by Eurohouse are specially designed for the app for the better app usage experience.

### Server Side (Backend)

Eurohouse UX/UI is an excellent solution for web hosting! One of its key features is that this app can download packages even without third-party components.

| System Requirements | Minimal                           | Recommended                                            |
| ------------------- | --------------------------------- | ------------------------------------------------------ |
| Device Type         | Any                               | Any                                                    |
| Operating System    | Any (UNIX, Bash, FHS)             | Any (Linux 5.15+, Bash, FHS)                           |
| Infrastructure      | Web 2.0 (IPv4, TCP, HTTP/2)       | Web 2.0+ (IPv4/IPv6, TCP/UDP, HTTP/2+)                 |
| Components          | Git, Web Server (PHP), PHP        | Apache/httpd 2.4+ (PHP), PHP                           |

#### Deployment

Here are the instructions on how to host your own copy of Eurohouse UX/UI source code:

* On your server-side device, open Terminal in your server document root directory and execute the following command:
```
git clone https://github.com/eurohouse/eurohouse
```
* Once clone is completed, make sure the Apache HTTP Server is loaded and working.
* Move all files located in a newly cloned repository directory to your web server document root directory.
* Delete repository directory and change mode of your web document root directory to 777 (full access for everyone).
* Open your web browser and go to your server host directory URL.
* The app was launched in your web browser while automatically downloading all needed packages. When completed, the app welcome page will show up so you can now use the app and all its features introduced here.