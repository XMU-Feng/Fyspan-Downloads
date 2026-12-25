# 第三方组件

Windows 安装目录的 `应用/当前版本/THIRD_PARTY_NOTICES.md` 和 `licenses/` 保留运行组件的声明及许可。Android 包内的 `assets/THIRD_PARTY_NOTICES.md` 和 `assets/zxing-3.5.3.txt` 保留相关声明。第三方组件适用各自的许可。

Windows 版包含未修改的 [frpc 0.72.1](https://github.com/fatedier/frp/releases/tag/v0.72.1)。其中的 github.com/fatedier/yamux v0.3.1，Copyright IBM Corp. 2014, 2025，适用 Mozilla Public License 2.0。可在 `licenses/frpc/yamux-0.3.1/` 或[上游对应版本](https://github.com/fatedier/yamux/tree/7fdaed23e073260bf4e09666f26978724a6e8b0e) 免费获得该组件源码。Fyspan 的试用条款不限制其 MPL 权利。

# Windows Desktop Components

The FZY Link desktop host is proprietary original code.

- Microsoft.Web.WebView2 SDK 1.0.4370.26: the unmodified SDK license is included
  as `WebView2-SDK-LICENSE.txt`.
- Microsoft Edge WebView2 Fixed Version Runtime 158.0.4370.61, Windows x64:
  distributed unmodified from Microsoft's fixed runtime CAB. The Microsoft
  runtime terms apply. Its bundled third-party notices are available through
  the runtime's `show_third_party_software_licenses.bat` entry.
- Windows Forms and .NET Framework are supplied by Windows.

Official sources:

- https://www.nuget.org/packages/Microsoft.Web.WebView2/1.0.4370.26
- https://developer.microsoft.com/microsoft-edge/webview2/
- https://learn.microsoft.com/microsoft-edge/webview2/concepts/distribution

The pinned input URLs, SHA-256 digests and verified Microsoft runtime signature
are recorded in the build receipt. FZY Link executables are currently unsigned.
The helper's other components and licenses are retained in its own directory.
