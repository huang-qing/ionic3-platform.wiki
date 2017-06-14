# Ionic

[ionicframework docs](http://ionicframework.com/docs/)

## rimraf

install:

    npm install rimraf -g

delete `node_moules` folder:

    rimraf node_modules

## Ionic Installation

[ionic installation](http://ionicframework.com/docs/intro/installation/)

    $ npm install -g ionic@3.3.0 cordova@7.0.1

ionic cordova 将安装到以下目录：

    C:\Users\huangqing\AppData\Roaming\npm

To update the ionic-cli install run:

    $ npm install -g ionic@latest

To update the version of the ionic-angular package, run:

    $ npm install ionic-angular@latest --save --save-exact

To update the version of the @ionic/cli-plugin-cordova plugin, run:

    $ npm install --save-dev --save-exact @ionic/cli-plugin-cordova@latest

## Ionic Project Install

    $ npm install

> 注意：使用npm加载node_modules，不要使用cnpm，webpack会出现错误，无法打包lazy-loading懒加载文件!!!

## Ionic CLI

[ionic cli](http://ionicframework.com/docs/cli/)


    $ ionic info

```
global packages:

    @ionic/cli-utils : 1.3.0
    Cordova CLI      : 7.0.1
    Ionic CLI        : 3.3.0

local packages:

    @ionic/app-scripts              : 1.3.7
    @ionic/cli-plugin-cordova       : 1.3.0
    @ionic/cli-plugin-ionic-angular : 1.3.1
    Cordova Platforms               : android 6.2.3
    Ionic Framework                 : ionic-angular 3.3.0

System:

    Node       : v6.11.0
    OS         : Windows 10
    Xcode      : not installed
    ios-deploy : not installed
    ios-sim    : not installed
```

Start a local development server for app dev/testing]:

[cli serve](http://ionicframework.com/docs/cli/serve/)

    $ ionic serve 

```
[INFO] Starting app-scripts server: --port 8100 --p 8100 --livereload-port 35729 --r 35729 --address 0.0.0.0 - Ctrl+C to cancel
[14:51:02]  watch started ...
[14:51:02]  build dev started ...
[14:51:02]  clean started ...
[14:51:02]  clean finished in 13 ms
[14:51:02]  copy started ...
[14:51:02]  transpile started ...
[14:51:06]  transpile finished in 3.92 s
[14:51:06]  preprocess started ...
[14:51:06]  deeplinks started ...
[14:51:06]  deeplinks finished in 170 ms
[14:51:06]  preprocess finished in 172 ms
[14:51:06]  webpack started ...
[14:51:08]  copy finished in 6.12 s
[14:51:20]  webpack finished in 13.64 s
[14:51:20]  sass started ...
[14:51:22]  sass finished in 2.29 s
[14:51:22]  postprocess started ...
[14:51:22]  postprocess finished in 12 ms
[14:51:22]  lint started ...
[14:51:22]  build dev finished in 20.15 s
[14:51:22]  watch ready in 20.61 s
[14:51:22]  dev server running: http://localhost:8100/

[INFO] Development server running
       Local: http://localhost:8100

[14:51:26]  lint finished in 4.20 s
```