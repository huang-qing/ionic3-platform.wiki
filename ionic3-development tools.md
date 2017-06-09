# development tools

+ vscode
+ nodejs
+ npm
+ Cordova
+ webpack
+ gulp
+ Genymotion 
+ Android SDK
+ X-code

/**
 * custom-icons:
 * npm run ionic2-custom-icons
 * 
 */

/**
 * 
 * npm install rimraf -g
 * rimraf node_modules
 * 
 */

/**
 * 
 * 
 * http://ionicframework.com/docs/resources/platform-setup/windows-setup.html
 * https://ionicframework.com/docs/intro/deploying/
 * 
 * Android:
 * http://cordova.apache.org/docs/en/latest/guide/platforms/android/index.html
 * https://cordova.apache.org/docs/en/dev/guide/platforms/android/index.html
 * 
 * 
 * 
 * 
 * ionic cli 2:
 * Build android:
 * ionic platform add android 
 * --- 
 * ionic platform rm android
 * ionic platform add android@latest
 * ionic resources
 * ---
 * ionic run android --prod --release
 * ionic build android --release --prod
 * http://www.jianshu.com/p/dfd98ad47af1
 * 
 * ionic cli 3:
 * https://github.com/ionic-team/ionic-cli/issues/2224
 * 
 * ionic cordova platform add android
 * ionic cordova run android --prod --release
 * ionic cordova build android --release --prod
 * 
 * Sign Android APK：-keytool
 * https://ionicframework.com/docs/intro/deploying/
 * https://cordova.apache.org/docs/en/dev/guide/platforms/android/index.html
 * http://www.jianshu.com/p/dfd98ad47af1
 * http://blog.csdn.net/yu17310133443/article/details/52701492
 * 
 * huangqing:
 * keytool -genkey -v -keystore my-release-key.jks -keyalg RSA -keysize 2048 -validity 10000 -alias my-alias
 * 
 * before android v7.0
 * platforms/android/release-signing.properties 
 * ---config auto signing
 * storeFile=build/outputs/apk/my-release-key.jks
 * keyAlias=my-alias
 * storePassword=huangqing
 * keyPassword=huangqing
 * ---
 * 
 * android>=7.0 use signing v2 :use zipalign before signing
 * cd platforms/android/build/outputs/apk/
 * zipalign -v 4 android-release-unsigned.apk ionic3-demo.apk
 * 
 * jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore my-release-key.jks ionic3-demo.apk my-alias
 * 
 * apksigner verify ionic3-demo.apk

 * 
 * 
 */

/**
 * 
 * IOS:
 * 
 * VMware:
 * http://www.jianshu.com/p/25d2d781bd98
 * http://www.cnblogs.com/DrHao/p/4921929.html
 * VMware 菜单中的“虚拟机”→“安装 VMware 工具(T)”。Workstation 安装目录下的 darwin.iso 光盘镜像
 * 
 * VMware中的mac与主机windows的硬盘文件共享：
 * http://www.cnblogs.com/85538649/archive/2012/06/07/2539858.html
 * Mac->Finder->Finder 偏好设置->通用->已连接的服务器
 * 
 * 网络：VMware Workstation->编辑->虚拟网络编辑器->NAT
 * 
 * 优化：http://www.cnblogs.com/dr-hao/p/4921929.html
 * 

 * 
 * 
 * 
 * 
 * 
 * Agreeing to the Xcode/iOS license
 * http://yijiebuyi.com/blog/988227abf54d474a11999c964f5ec038.html
 * 
 * ionic:
 * sudo －s
 * $ npm install -g ionic cordova
 * 
 * 
 * https://github.com/angular/angular-cli/issues/3541
 * 
 * https://cordova.apache.org/docs/en/latest/guide/platforms/ios/
 * 
 */

/**
 * ionic2 to ionic3 
 * https://ionicacademy.com/ionic-3-lazy-loading/
 * 
 * !!!使用npm加载node_modules，不要使用cnpm，webpack会出现错误，无法打包lazy-loading懒加载文件!!!
 * 
 */


/**
 * error: ionic build andrid --prod
 * 
 * You may need an appropriate loader to handle this file type. | import * as import35
 * https://github.com/ionic-team/ionic-app-scripts/issues/930
 * This should be fixed in 1.3.6. npm install @ionic/app-scripts@latest
 * 
 * Android signing apk signature V2
 * https://stackoverflow.com/questions/41391531/android-signing-apk-signature-v2
 * 
 */

import { AppConfig } from './demo/app.config';

export {
    AppConfig as APPCONFIG
}

## nodejs

[nodejs download](http://nodejs.cn/download/)

![nodejs](./images/nodejs.jpg)

Node.js 是一个基于 Chrome V8 引擎的 JavaScript 运行环境。 
Node.js 使用了一个事件驱动、非阻塞式 I/O 的模型，使其轻量又高效。 
Node.js 的包管理器 `npm`，是全球最大的开源库生态系统。

## cnpm

[cnpm](http://npm.taobao.org)

![npm](./images/npm.jpg)
![npm](./images/taonpm.png)


淘宝 NPM 镜像:这是一个完整 npmjs.org 镜像，你可以用此代替官方版本(只读)，同步频率目前为 10分钟 一次以保证尽量与官方服务同步。

```
$ npm install -g cnpm --registry=https://registry.npm.taobao.org
```

Mac使用npm工具时，先输入以下命令获取权限：[npm ERR! Darwin 15.0.0](http://www.cnblogs.com/feea/p/mac-cnpm.html)

```
sudo -s
```

## git

[git download](https://git-scm.com)

![git](./images/git.png)

Git is a free and open source distributed version control system designed to handle everything from small to very large projects with speed and efficiency.

## github desktop

[github desktop download ](https://desktop.github.com)

![github desktop](./images/github-desktop-icon.png)


Extend your GitHub workflow beyond your browser with our Desktop Beta, completely redesigned with Electron. Get a unified cross-platform experience that’s completely open source and ready to customize.


## visualstudio

[visualstudio download ](https://code.visualstudio.com/Download)

![visualstudio](./images/vscode-logo.jpg)

Code editing.Redefined.Free. Open source. Runs everywhere.


## Java JDK

[jdk8-downloads](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

Envionment Variables:
```
JAVA_HOME : C:\Program Files\Java\jdk1.8.0_131
```

## Android SDK

[android studio download](https://developer.android.com/studio/install.html)

![android studio](./images/androidStudio.jpg)

Envionment Variables:
```
JAVA_HOME : C:\Program Files\Java\jdk1.8.0_131
ANDROID_HOME : C:\Users\huangqing\AppData\Local\Android\sdk
Path: %JAVA_HOME%\bin;%ANDROID_HOME%\tools;%ANDROID_HOME%\platform-tools;%ANDROID_HOME%\build-tools\25.0.3;
```

## Gradle

[gralde](https://gradle.org)

![gradle](./images/gradle.jpg)

通过Android Studio加载Gradle，创建一个新的项目，创建完成之后会联网自动下载gradle。

```
File->New->New Project->...
```

## Genymotion

[genymotion](https://www.genymotion.com/download/)

![genymotion](./images/genymotion.jpg)

注册用户并下载虚拟机

## Xcode in Mac

#### 安装Xcode

![genymotion](./images/Xcode.jpg)

```
Mac->AppStore->Xcode 
```

#### Agreeing to the Xcode/iOS license

[Agreeing to the Xcode/iOS license requires admin privileges, please re-run as root via sudo](http://yijiebuyi.com/blog/988227abf54d474a11999c964f5ec038.html)

```
打开终端，输入  sudo xcodebuild -license
终端提示敲回车键（enter）打开许可协议 ,回车继续
终端提示 按下  “space” 键阅读许可协议，按“q” 不阅读 ,直接 q 即可
最终，终端会出现三个选项，agree 、print、cancel，输入agree，然后enter
```