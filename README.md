# Fyspan · 在手机上接着用电脑

出门时，电脑上的 Codex 还在跑任务。打开手机，回到刚才那条会话，看进度、补一句要求，再把生成的文件带走。模型和项目仍在自己的电脑上。

**Windows x64 0.2.54 + Android 10 及以上 0.1.65** · 社区预览 · 无需 Fyspan 账号或激活码

[下载安装包](https://github.com/XMU-Feng/Fyspan-Downloads/releases/tag/v0.2.54-preview.1)　[首次连接与外出设置](使用说明.md)　[反馈](https://github.com/XMU-Feng/Fyspan-Downloads/issues)

[Windows 安装包（473 MiB）](https://github.com/XMU-Feng/Fyspan-Downloads/releases/download/v0.2.54-preview.1/Fyspan-0.2.54-Windows-Setup.exe) · [Android 安装包（5 MiB）](https://github.com/XMU-Feng/Fyspan-Downloads/releases/download/v0.2.54-preview.1/Fyspan-0.1.65-Android.apk) · [SHA-256 校验值](https://github.com/XMU-Feng/Fyspan-Downloads/releases/download/v0.2.54-preview.1/SHA256SUMS.txt)

Windows 安装包未签名，APK 使用预览签名。安装前请先阅读使用说明并核对文件。

### 可以做什么

- **接着聊。** 查看已有 Codex、Claude、DeepSeek Harness、Qwen Code 会话。发送、停止和新建等操作取决于适配器、电脑上的软件与设备权限。
- **出门再回来。** 优先使用局域网；另配 SakuraFrp 或自己的 HTTPS 入口后，可以在家庭 Wi-Fi 与移动网络间切换。切网期间可能短暂重连。
- **取回成果。** 在允许访问的目录中预览、下载文件，向可写目录上传资料。支持手机后台下载和符合条件的断点续传。
- **单独用手机。** 手机 Agent 可以使用你自己配置的 API 和模型，处理主动选取的本地文稿。它和电脑上的会话相互独立。

### 先试一次局域网

1. 安装两端，电脑打开已有的 AI 会话。
2. 电脑进入「设备 → 连接设置 → 本地服务」，允许局域网访问。手机接入同一路由器的 Wi-Fi，用 Fyspan 扫码。
3. 在电脑核对设备后批准。手机打开这台电脑，进入「会话」。

**只批准自己的可信设备。** Windows 默认把可读取的磁盘列为只读共享，受保护目录除外。只读仍可下载。第一次建议先用测试环境，不必授予管理员。

### 我想和大家一起验证的地方

这是个人独立制作的 Demo，由我设计、测试，主要借助 AI 编写代码。它不是 Codex++ 的官方客户端或分支。欢迎对照测试长会话、大图、切网重连和发送回执，尤其是「电脑已收到带图消息，手机却还在等回执」的情况。请附复现步骤，不要贴真实会话、令牌或配对码。

跨网 P2P 还没在我的家庭宽带和移动网络之间打通，这一版不包含该实验，也没有内置 Tailscale。安装包不提供模型、代理或隧道账号。

**使用范围**：本仓库仅提供安装包和说明，供个人非商业试用，暂不授权商用或再分发。请分享本页链接。详见 [使用范围](LICENSE.md) · [第三方许可](THIRD_PARTY_NOTICES.md) · [安全反馈](SECURITY.md)。
