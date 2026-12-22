# 蜕变寻种 · SeedLens

想在前四层拿到一把带魔晶附魔的短剑，第七层再捡到财富之戒？把两件装备和各自的楼层填进去，**蜕变寻种**就能帮你找出符合条件的地图种子。手里已有种子码，也可以直接查看这一局 1–26 层的物品和来源。

这是一款为《蜕变地牢》**0.3.2fix1** 制作的非官方离线工具。搜索在你的设备上完成，无需登录，也不需要读取游戏存档。

## 下载安装

打开 [SeedLens 1.0.0 下载页](https://github.com/JIUBlE/SeedLens/releases/tag/v1.0.0)，在页面下方的 **Assets** 里选择与你的设备对应的文件。

| 设备 | 下载文件 | 怎么打开 |
| --- | --- | --- |
| Android 9 及以上，ARM64 | [Android 安装包](https://github.com/JIUBlE/SeedLens/releases/download/v1.0.0/SeedLens-1.0.0-Android-arm64.apk) | 下载安装 APK，打开「蜕变寻种」 |
| Windows 64 位，x64 | [Windows 压缩包](https://github.com/JIUBlE/SeedLens/releases/download/v1.0.0/SeedLens-1.0.0-Windows-x64.zip) | 完整解压，双击 `SeedLens.exe` |

Windows 版会自动打开浏览器。使用时保留控制台窗口，关闭它即可退出。若浏览器没有自动打开，把控制台显示的 `127.0.0.1` 地址复制到浏览器即可。

## 先看一局

打开 **查一局**，输入 `AAA-AAH-EXS`，职业选 **战士**，保持 **随机模式** 关闭，点 **查看这一局**。

| 楼层 | 你会看到 |
| --- | --- |
| 第 2 层 | 活化石像携带 **魔晶短剑 +1** |
| 第 7 层 | **财富之戒 +1**，无诅咒 |

点开楼层可以查看物品来源。想玩这一局，复制种子码，在游戏中用相同职业和模式开一局无挑战的新游戏。

## 自己找一个种子

试着把上面那一局搜出来。

1. 打开 **找种子**，把第一行物品改成 `魔晶短剑+1`。选中建议后，展开这一行，点 **单独选层**，选第 **1–4** 层。
2. 点 **添加条件**，输入 `财富之戒`，给它单独选第 **7** 层。组合方式选 **同时满足**。
3. 职业选 **战士**，关闭 **随机模式**。把 **起始种子** 填成 `126000`，**搜索数量** 填成 `1000`，点 **开始搜索**。
4. 这段范围内只有一个结果，`AAA-AAH-EXS`。展开结果，点种子码查看整局，也可以把它加入收藏。

接下来，换成你想找的装备和楼层就行。每件物品都可以单独选层，没单独设置的物品跟随全局楼层。

### 输入时可以这样写

| 输入 | 会查什么 |
| --- | --- |
| `戒指` | 整类戒指，也可以从建议里选具体的一枚 |
| `无诅咒 财富之戒＋2` | 无诅咒、初始等级至少 +2 的财富之戒 |
| `升级卷轴×3` | 至少三张升级卷轴 |
| `枯萎玫瑰` | 自动识别为「干枯玫瑰」 |

想按房间、地形或任务找种子，展开 **楼层生成规则** 即可。只关心楼层时，可以用物品旁的 **×** 删掉所有物品条件。

## 怎么看搜索结果

- **搜索按钮变灰**时，先看按钮上方的提示。有些物品不会在指定楼层生成，有些装备无法带着指定等级或词条出现。
- **结果为零**表示这次检查的范围内没有匹配。可以增加搜索数量，或先放宽一项条件。
- **命中超过 40 条**时，页面先列出前 40 条。总数覆盖本次已检查的范围，想看后续结果可以从第 41 条继续。
- **查饰品**时，楼层指的是魔能触媒出现的楼层。饰品是首次炼金的可选结果，同一次炼金只能选一件。

推演以主地牢、无挑战的新局为准。游戏版本、职业和模式会影响结果。旧存档、分支地牢、战斗掉落和中途改变的装备状态不在推演范围内。详情中同组的互斥奖励只能按游戏规则择一领取。

## 开发与许可

生成和搜索引擎使用 Rust 编写。想把引擎接入自己的项目，可以阅读 [Android AAR 与 Rust 接入指南](INTEGRATION.md)。测试范围和性能数据见 [验证报告](验证报告.md)。

<details>
<summary>从源码构建</summary>

在 Windows 上准备 Node.js、稳定版 Rust 和 C/C++ 链接器。解压 [完整源码包](https://github.com/JIUBlE/SeedLens/releases/download/v1.0.0/SeedLens-1.0.0-source.zip)，在项目根目录打开 PowerShell，执行以下命令构建 Windows 版。

```powershell
./build.ps1 -SkipAndroid
./outputs/SeedLens.exe
```

构建 Android 版还需要 JDK 17、Android SDK Platform 35、Build Tools 35 和 NDK r26b 或兼容版本。将 `JAVA_HOME` 指向 JDK 根目录，`ANDROID_JAR` 指向 `android-35/android.jar`，`BUILD_TOOLS` 指向构建工具目录，`NDK_BIN` 指向 NDK 的 `toolchains/llvm/prebuilt/windows-x86_64/bin`。

```powershell
rustup target add aarch64-linux-android
./build.ps1 -SkipPC
```

构建产物在 `outputs` 下。脚本在 `work/signing` 下生成本地开发签名，请妥善保管该目录。源码包内的 `verification/README.md` 列出了复测步骤。

</details>

本项目采用 [GPL-3.0-or-later](LICENSE.txt)。游戏规则和美术资源来自 [蜕变地牢](https://github.com/dongyusangyu/transformation-pixel-dungeon-master/tree/91a78b3a70791d66ba56f0a96ab85f5596ef3892)，界面使用 [方舟像素字体](https://github.com/TakWolf/ark-pixel-font)。详见 [来源说明](NOTICE.txt) 和 [第三方许可](THIRD-PARTY.txt)。
