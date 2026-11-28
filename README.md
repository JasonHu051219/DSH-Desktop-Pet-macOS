# DSH大肥鱼桌宠

一个用于 **DeepSeek Harness** 的 macOS 原生余额桌宠。角色手持平板显示余额，扣费时播放受击动画与原版音效，充值时显示提示。使用 Swift + AppKit 开发，无第三方运行时依赖。

**当前版本 v1.6.2**：支持蓝色大肥鱼、GPT龙娘、大小姐Claude、北美猫娘Gemini四个角色；蓝色大肥鱼换成表情立绘，平时开心、失去焦点生气、扣费时紧张；未连接时显示抱盆图；拖动松手吸附到最近的底部角落，左右两侧都贴紧屏幕边缘，停在右侧时立绘自动镜像；按住桌宠会摸头（紧张表情、缩头、起止音效），松手恢复；摸头与扣费音效可在菜单里分别开关；桌宠与 DSH NEXT、DSH Desktop 窗口绑定，窗口最小化或关闭时自动隐藏。

## 四个角色

以下为应用实际渲染的四角色拼图，使用统一示例余额，不包含真实账号信息。

<table>
  <tr><th width="50%">蓝色大肥鱼</th><th width="50%">GPT龙娘</th></tr>
  <tr>
    <td align="center" width="50%"><a href="dsh-balance-pet-macos/Resources/expression_happy.png"><img src="dsh-balance-pet-macos/docs/previews/sprite.webp" alt="蓝色大肥鱼（平时）" width="360" height="270"></a></td>
    <td align="center" width="50%"><a href="dsh-balance-pet-macos/Resources/sprite-gpt.png"><img src="dsh-balance-pet-macos/docs/previews/sprite-gpt.webp" alt="GPT龙娘" width="360" height="270"></a></td>
  </tr>
  <tr><th width="50%">大小姐Claude</th><th width="50%">北美猫娘Gemini</th></tr>
  <tr>
    <td align="center" width="50%"><a href="dsh-balance-pet-macos/Resources/sprite-claude.png"><img src="dsh-balance-pet-macos/docs/previews/sprite-claude.webp" alt="大小姐Claude" width="360" height="270"></a></td>
    <td align="center" width="50%"><a href="dsh-balance-pet-macos/Resources/sprite-gemini.png"><img src="dsh-balance-pet-macos/docs/previews/sprite-gemini.webp" alt="北美猫娘Gemini" width="360" height="270"></a></td>
  </tr>
</table>

原始透明 PNG 均包含在 [`Resources`](dsh-balance-pet-macos/Resources) 文件夹中；上表图片可点击查看原图。蓝色大肥鱼的旧版单张立绘 `sprite.png` 已从 `Resources` 里删除，应用已改用表情立绘。

**切换方法：** 右键桌宠 → 切换角色。选择立即生效，重启后自动恢复；切换保留余额、动画、窗口位置和尺寸。

蓝色大肥鱼在未配置 API Key / 账号凭证、连接中或连接失败时，改为显示抱盆图，不显示余额标题、金额、状态点或金额飘字；连接成功后自动恢复手持平板和余额显示。其他三个角色保持原有显示方式。
![离线状态](dsh-balance-pet-macos/Resources/sprite-deepseek-offline.png)

## 蓝色大肥鱼的三种表情

[![三种表情](dsh-balance-pet-macos/docs/previews/expressions.webp)](dsh-balance-pet-macos/Resources/expression_happy.png)

| 表情 | 触发条件 |
| --- | --- |
| 平时（`expression_happy.png`） | 默认状态 |
| 紧张（`expression_nervous.png`） | 发生扣费时，动画期间并额外保持 1 秒 |
| 生气（`expression_angry.png`） | DSH 窗口仍然可见、但当前前台不是 DSH 时；DSH 最小化或关闭时桌宠直接隐藏，不会显示生气 |

表情切换只换立绘，平板上的余额、飘字、受击抖动照常。表情立绘为 1024 × 1024，窗口宽度按立绘比例自动调整；其他三个角色仍是单张 1536 × 1024 立绘，不受影响。

## 更新记录

### v1.6.2 · 支持 DSH NEXT

- 窗口绑定同时识别新版 **DSH NEXT**（`ai.deepseek.dsh.desktop.next`，可执行文件 `DSH NEXT`）和旧版 DSH Desktop（`ai.deepseek.dsh.desktop`）：任一应用有窗口显示在屏幕上就显示桌宠，全部最小化、关闭或退出后才隐藏。
- 焦点判断同步识别两个版本，摸头、生气表情的切换规则不变。
- 自检补充两个应用标识与可执行文件名的匹配回归。

更早版本的更新内容写在各自的 git tag 里：`git tag -n` 看摘要，`git show <tag>` 或 GitHub 的 Tags 页面看全文。

| 版本 | 标签 |
| --- | --- |
| v1.6.1 · 音效二级菜单 | `v1.6.1` |
| v1.6.0 · 按住摸头 | `v1.6.0` |
| v1.5.1 · 左右角落吸附与水平镜像 | `v1.5.1` |
| v1.5.0 · 表情立绘与吸附贴底 | `v1.5.0` |
| v1.4.0 · 跟随 DSH 窗口显示 | `v1.4.0` |
| v1.3.2 · 吸附左下角修复 | `v1.3.2` |
| v1.3.1 · 离线抱盆状态 | `v1.3.1` |
| v1.3.0 · 四角色切换 | `v1.3.0` |

## 下载与运行

前往 [最新 Release](https://github.com/Andromedahk/DSH-DaFeiYu-Desktop-Pet/releases/latest)，下载 `DSH-balance-pet-macOS-arm64.zip`，解压后将 **DSH大肥鱼桌宠.app** 放入“应用程序”并打开。

- 支持 **macOS 13 及以上**；发布版本仅包含 Apple Silicon架构。
- 应用可读取本机 DeepSeek Harness 凭证，独立运行；默认跟随 DSH 窗口显示，可在菜单里关闭该联动后单独使用。
- 应用使用本地临时签名，尚未经过 Apple 开发者签名和公证。首次打开可能被系统拦截；确认下载来源后，可在“系统设置 → 隐私与安全性”中允许打开。

## 日常操作

| 操作 | 功能 |
| --- | --- |
| 左键拖动 | 移动桌宠；默认松手吸附到最近的底部角落（左或右），可在菜单关闭 |
| 右键 / Control + 单击 | 打开菜单，切换角色、尺寸及音效等 |
| 测试一次扣费 / 演示连续扣费 | 本地演示动画，不发起真实扣费 |

角色透明区域支持鼠标穿透，余额文字随手持平板倾斜和震动，长金额自动缩小显示。

桌宠默认与 **DeepSeek Harness 窗口**绑定：新版 **DSH NEXT** 和旧版 DSH Desktop 只要有一个窗口显示在屏幕上就出现；它们的窗口最小化、关闭、退出或切到其他桌面空间时自动隐藏，窗口回来时自动恢复。两个版本同时开着时也一样，全部关掉才隐藏。**切到别的 App 但 DSH 窗口仍然可见时，桌宠保持原位不动**，不会隐藏也不会跳动。该联动只控制显示与隐藏，不跟随窗口移动；可在右键菜单里关闭「跟随 DSH 窗口显示」。

## 从源码构建

安装 Xcode Command Line Tools 后运行：

```sh
cd dsh-balance-pet-macos
ARCH=universal ./build.sh
./verify.sh
open "dist/DSH大肥鱼桌宠.app"
```

省略 `ARCH=universal` 时只构建当前机器架构。离线验证使用独立临时配置，检查四角色资源、切换绘制、配置恢复、余额逻辑、签名和启动行为。

## 文档与来源

- [macOS 版源码与完整使用说明](dsh-balance-pet-macos/README.md)
- [代码审查与验证记录](dsh-balance-pet-macos/docs/REVIEW.md)
- [角色素材来源与文件哈希](dsh-balance-pet-macos/Resources/README.md)
- [Windows 原版项目](https://github.com/VKmich16/V)

本项目基于 [VKmich16/V](https://github.com/VKmich16/V) 的 Windows 原版移植，感谢原作者。上游 Windows 源码与素材不随本仓库分发，需要对照请查阅上游项目；本仓库只用 `dsh-balance-pet-macos/Resources/` 里的素材，缓存、编译产物及个人凭证不纳入版本控制。

上游暂未附带许可证；本仓库保留来源说明，不对上游代码和素材另行授予许可。
