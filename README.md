# picora-plugin-jsimages

[Picora](https://github.com/Alnitak44/Picora) 的 [JSimages](https://github.com/0-RTT/JSimages)（Cloudflare R2 图床）插件源码。

插件教程见 [plugin/readme.md](plugin/readme.md)。

## 目录

```text
plugin/
├── plugin.json     插件元信息
├── uploader.json   程序入口（authModes：guest / basic）
├── readme.md       插件教程
├── LICENSE
├── assets/icon.svg
└── tools/pack.ps1  打包脚本
```

## 打包

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\plugin\tools\pack.ps1 -Force
```

产物：`plugin/releases/jsimages-<version>.picora-plugin.zip`，该 ZIP 即 Release 附件。

## 许可

MIT，见 [plugin/LICENSE](plugin/LICENSE)。