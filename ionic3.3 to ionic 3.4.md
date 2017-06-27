# Ionic 3.3 to Ionic 3.4 

## ionic2-custom-icons

由于此插件不兼容3.4.0,在 `package.json` 文件中删除 `ionic2-custom-icons` 插件及相关指令。

升级完成之后在执行

```
npm ionic2-custom-icons --save
```

安装中包依赖会报错，但不影响使用，可以忽略。

## ionic CLI 3.3.0 => 3.4.0

```
ionic info
```

```
? The Ionic CLI has an update available (3.3.0 => 3.4.0)! Would you like to install it? Yes
> npm install -g ionic@latest
✔ Running command - done!

[OK] Upgraded Ionic CLI to 3.4.0! 🎉

Please re-run your command.

Note: You can downgrade to your old version by running:`npm install -g ionic@3.3.0`

```

## @ionic/cli-plugin-cordova 1.3.0 => 1.4.0

```
ionic serve
```

```
? Local plugin @ionic/cli-plugin-cordova has an update available (1.3.0 => 1.4.0)! Would you like to install it? Yes
> npm install --save-dev --save-exact @ionic/cli-plugin-cordova@latest
✔ Running command - done!
[OK] Upgraded @ionic/cli-plugin-cordova to 1.4.0! 🎉

```