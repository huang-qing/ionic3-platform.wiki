# VMware for Mac

[VMware 12 安装 macOS S 10.12](http://www.jianshu.com/p/25d2d781bd98)

[VMware 12安装虚拟机Mac OS X 10.10(VMware12安装/共享文件夹)](http://www.cnblogs.com/DrHao/p/4921929.html)

[VMware 12安装Mac OS X 10.11](https://jingyan.baidu.com/article/bea41d4388a8c4b4c51be6ab.html)

[VMware 12安装Mac 共享文件夹](http://www.cnblogs.com/85538649/archive/2012/06/07/2539858.html)

[VMware Mac 优化](http://www.jianshu.com/p/cada5ad68081)

## 电脑配置

1. Inter I5-必须开启CPU虚拟化

```
BIOS--->Intel Virtualization Technology--->Enabled
```

2. 内存 4G以上(IOS开发,安装Xcode,推荐12G及以上)

3. 硬盘40G及以上

## 工具/原料

### VMware12虚拟机程序

按照安装向导安装即可

![VMware 12](./images/VMware_for_MAC/vmware-install.png)

### unlocker208

1. 步骤一完成后，打开任务管理器，找到服务项，选择按名称排序，将框中四项全部停止运行：

![VMware Service Stop](./images/VMware_for_MAC/vmware-service-stop.png)

2. 打开下载的插件，解压unlocker208.zip文件，找到 `unlocker208\win-install.cmd`，右键以管理员身份运行，等待运行完即可。(完成这一步vmware才能识别OS X)。注意：unlocker208.zip 的路径中不能带中文。

### macOS S 10.12.4 安装镜像

+ Yosemite Install(14A389).cdr

## VMware 选择操作系统

Apple Mac OS -> macOS 10.12

![VMware-system](./images/VMware_for_MAC/vmware-mac.png)

第一个界面让你选择安装时的语言，在第二个界面时进入上方的实用工具->磁盘工具后按红色数字顺序进行操作：

1. 选中新建的VMWare虚拟盘

2. 选择`抹掉`选项卡

3. 输入分区名称

4. 点击`抹掉`后弹出对话框，再点击`抹掉`即可

5. 点击完成后就回到原来的安装界面，此时继续就可以安装了

![VMware Hard Drive](./images/VMware_for_MAC/vmware-hard-drive.png)

开启安装：在VM的根文件，找到根文件下的 OS X xx.xx.vmx，找到 `smc.present = "TRUE"`

![VMware vcpu error](./images/VMware_for_MAC/vmware-vcpu-0.jpg)

![VMware smc](./images/VMware_for_MAC/vmware-smc.jpg)


VMware 菜单中的 `虚拟机` → `安装 VMware 工具(T)` 。Workstation 安装目录下的 `darwin.iso` 光盘镜像

![VMware darwin](./images/VMware_for_MAC/vmware-darwin.png)

![VMware Tools](./images/VMware_for_MAC/vmware-tools.png)

VMware中的mac与主机windows的硬盘文件共享

VMware虚拟机 -> 设置

![VMware Shared Folder](./images/VMware_for_MAC/shared-folder.png)

Mac->Finder->Finder 偏好设置->通用->已连接的服务器

![VMware Setting Shared Folder](./images/VMware_for_MAC/finder-shared-folder.png)

![VMware Shared Folder Logo](./images/VMware_for_MAC/wmware-shared-folders-logo.png)

网络：VMware Workstation->编辑->虚拟网络编辑器->NAT

![VMware NAT](./images/VMware_for_MAC/vmware-nat.png)

从Dock上移除Dashboard

禁用各种华而不实的透明窗口和动画效果:访问系统偏好设置 --> 辅助 --> 减少透明度

![减少透明度](./images/VMware_for_MAC/294194-565e88605ffb947d.png)

系统偏好设置 --> Dock --> 缩放效果

![缩放效果](./images/VMware_for_MAC/294194-0222e7530f653871.png)

禁用通知中心无用的组件和扩展:系统偏好设置 --> 扩展 --> 将不使用的组件勾掉即可

![禁用通知中心](./images/VMware_for_MAC/294194-cdc6f317ea5fc19c.jpg)