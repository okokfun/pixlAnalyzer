# ATC1441 pixlAnalyzer
基于 PixlJs allmiibo 模拟器中 nRF52832 芯片的简易 2.4GHz 频谱分析仪

这款固件目前兼容你在 Aliexpress（速卖通）上花 10 到 15 欧元左右就能买到的 LCD 和 OLED 版本。它能让设备变成一个非常简单的电池供电 2400-2487MHz 频谱分析仪，带有类似瀑布图的历史显示功能，不过可调节的选项比较少。

![Image](AnalyzerDemo.jpg)


This repo is made together with this explanation video:(click on it)

[![YoutubeVideo](https://img.youtube.com/vi/kgrsfGIeL9w/0.jpg)](https://www.youtube.com/watch?v=kgrsfGIeL9w)

Find them on Aliexpress as example here:

https://aliexpress.com/item/1005008726926205.html


## Flashing

You can flash this firmware fully OTA and go back to the stock Pixl.js firmware as well.
Navigate to the Pixl.js firmware settings and enter the "Firmware Update" menu
The device will reboot and show "DFU Update" now use the nRFConnect App to connect to the "Pixl DFU" device showing.
Select the correct firmware update file "PixlAnalyzerLCD.zip" or "PixlAnalyzerOLED.zip" depending on your device and it will flash and reboot to the new Firmware.

To Go back to the Pixl.js firmware you can open the menu by pressing the middle button, then navigate to "DFU" and flash the Stock firmware in the same way again.

## Compiling

Its made to be used with Windows right now some changes will be needed to make it Linux compatible.
You need to have make and gcc-arm-none-eabi installed and working.

The gcc-arm-none-eabi path needs to be set in the Makefile.windows in the SDK folder (search for it)

## Credits

Credit goes to this repo for the codebase and pinout etc.:

https://github.com/solosky/pixl.js/
