


http://ionicframework.com/docs/resources/platform-setup/windows-setup.html
https://ionicframework.com/docs/intro/deploying/

Android:
http://cordova.apache.org/docs/en/latest/guide/platforms/android/index.html
https://cordova.apache.org/docs/en/dev/guide/platforms/android/index.html




ionic cli 2:
Build android:
ionic platform add android 
--- 
ionic platform rm android
ionic platform add android@latest
ionic resources
---
ionic run android --prod --release
ionic build android --release --prod
http://www.jianshu.com/p/dfd98ad47af1

ionic cli 3:
https://github.com/ionic-team/ionic-cli/issues/2224

ionic cordova platform add android
ionic cordova run android --prod --release
ionic cordova build android --release --prod

Sign Android APK：-keytool
https://ionicframework.com/docs/intro/deploying/
https://cordova.apache.org/docs/en/dev/guide/platforms/android/index.html
http://www.jianshu.com/p/dfd98ad47af1
http://blog.csdn.net/yu17310133443/article/details/52701492

huangqing:
keytool -genkey -v -keystore my-release-key.jks -keyalg RSA -keysize 2048 -validity 10000 -alias my-alias

before android v7.0
platforms/android/release-signing.properties 
---config auto signing
storeFile=build/outputs/apk/my-release-key.jks
keyAlias=my-alias
storePassword=huangqing
keyPassword=huangqing
---

android>=7.0 use signing v2 :use zipalign before signing
cd platforms/android/build/outputs/apk/
zipalign -v 4 android-release-unsigned.apk ionic3-demo.apk

jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore my-release-key.jks ionic3-demo.apk my-alias

apksigner verify ionic3-demo.apk



 */
