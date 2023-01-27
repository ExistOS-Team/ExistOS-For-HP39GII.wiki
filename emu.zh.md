# 模拟器

![Screenshoot](./Emulator/screenshoot.png)

目前使用了 QEMU 与 @Repeerc 编写的GUI和固件适配。

暂时只能在 Windows 上运行。

在 Linux 上使用 Wine 可以运行。
```bash
wine qemu-system-arm.exe
```

## 访问模拟器内文件

Windows 可直接拖拽文件到模拟器窗口。

Linux 可挂载 `flash.img`。
```bash
mkdir -p ./flash
sudo mount -o loop,offset=32256,uid=$(id -u),gid=$(id -g) ./flash.img ./flash
```
<!-- 感谢 @Dreagonmon 贡献此代码片段 -->
