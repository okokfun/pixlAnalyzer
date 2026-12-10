# ATC1441 pixlAnalyzer
基于 PixlJs allmiibo 模拟器中 nRF52832 芯片的简易 2.4GHz 频谱分析仪

这款固件目前兼容你在 Aliexpress（速卖通）上花 10 到 15 欧元左右就能买到的 LCD 和 OLED 版本。它能让设备变成一个非常简单的电池供电 2400-2487MHz 频谱分析仪，带有类似瀑布图的历史显示功能，不过可调节的选项比较少。

![Image](AnalyzerDemo.jpg)


本仓库（Repo）配套了一段详细的讲解视频，你可以直接点击观看：（点击下方图片）

[![YoutubeVideo](https://img.youtube.com/vi/kgrsfGIeL9w/0.jpg)](https://www.youtube.com/watch?v=kgrsfGIeL9w)

你可以在速卖通（Aliexpress）上找到这些设备，比如这个链接：

https://aliexpress.com/item/1005008726926205.html


## 烧录固件

这款固件完全支持 OTA（无线）刷入，并且随时可以刷回 Pixl.js 的官方原版固件。
刷入新固件的步骤：
在 Pixl.js 的设置菜单中，进入“Firmware Update（固件更新）”选项。设备会自动重启并显示“DFU Update”。接着，打开手机上的 nRF Connect App，搜索并连接名为“Pixl DFU”的设备。根据你的屏幕类型，选择正确的固件文件（LCD 版选 "PixlAnalyzerLCD.zip" ，OLED 版选 "PixlAnalyzerOLED.zip" ），系统就会自动完成刷写并重启进入新固件。

如果想刷回官方原版固件：
只需按下中间按键唤出菜单，导航进入"DFU" 选项，然后按照同样的步骤重新刷入官方原版固件即可。

## 编译

目前，这套工具（或脚本）是专门为 Windows 系统编写的，如果想要在 Linux 下兼容使用，还需要进行一些修改。

在编译前，你需要确保已经安装并配置好了  make  和  gcc-arm-none-eabi （ARM 交叉编译工具链），并且它们能正常工作。

此外，你还需要在 SDK 文件夹下的  Makefile.windows  文件中，设置好  gcc-arm-none-eabi  的绝对路径（你可以在文件里搜索一下相关的配置项）。

## 致谢

本项目的代码库、引脚定义（Pinout）等基础资料，均参考/鸣谢自以下代码仓库：

https://github.com/solosky/pixl.js/
