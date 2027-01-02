# jcgo-downloads

JCGo Windows 版（JCGO.exe）下载文件，由 Vercel 托管，作为 Cloudflare Pages 单文件 25MiB 上限之外的中转渠道。

当前版本：v2.7.4（2027-01-01）

- JCGO.exe：23,951,360 字节，SHA-256 `9e1afa776c45dc609e1b37cb821bf308f75a16e970b58780870a1340c36a2781`
- JCGO-noupx.exe：38,538,752 字节，SHA-256 `e25b54810ad9d43091ee5a81b3ffcde9b67608fa6902c235153da52334571ebb`
- JCGO-tailscale.exe：6,680,064 字节，代码未改动（沿用 v2.3.7），本版 UPX 压得更小，SHA-256 `15daf316e8d055e1d80bfb9434884502268d7ebe7914f90734691e6a312dc14f`，MD5 `e78aa932a656c6117f640167921ce317`（仍是 v2.6.0，v2.7.0 暂未编）
- JCGO-tailscale-noupx.exe：22,918,656 字节，SHA-256 `1b2230d5ee32f93c35c1ca26cd8048ee7928f535f9f9359273e9257d11ae5301`（仍是 v2.6.0，v2.7.0 暂未编）
- 每个 exe 旁的 `.sha256` 文件为对应校验值

安卓版：JCGO.apk 24,841,352 字节（23.7 MB），SHA-256 `a7cf909a6590b75c883947584151cb31c6b927c31f0897c52fae7e5abb11c701`，MD5 `5e665bacafaf9308c6a54c2498d7afa0`，软件页直接下载：https://jccio.com/software/JCGO.apk（已压到 25 MB 以下；GitHub 发布页也有）。

更多平台（v2.7.4，测试版；Linux/macOS 无托盘、无系统代理、无提权、无自启；macOS 未签名、无图标；Windows ARM64 仅未压缩版、TUN 不可用；除 Linux amd64 外只做过结构检查、没在真机上跑过）：

- JCGO-linux-amd64：36,831,392 字节，SHA-256 `98aef422fc573642c0c033a2aee4cb9c4a1e8ca38476c0bfd14fca5db167f7d3`
- JCGO-linux-amd64.deb：23,911,518 字节，SHA-256 `b75b33418e77f431c5eb34703bec7ea5971ee83d0ffd14aae02bc9a4514c8821`
- JCGO-linux-arm64：33,095,840 字节，SHA-256 `31f962784a89e4c97477b53ef8b3f85306ebc61c4c12ec9c878bfdae11a2d2fd`
- JCGO-linux-arm64.deb：20,808,118 字节，SHA-256 `728064518aa985cbcd82c7936eca44790964f2ec6d9033dc7d46994d60cd0a08`
- JCGO-macos-amd64.zip：25,155,770 字节，SHA-256 `f784ffec2630341e940b1703ba4452a967549ffbf205086058461fded0fbe5f9`
- JCGO-macos-arm64.zip：22,868,208 字节，SHA-256 `d63a00415088fab97ef2c4a183fc9fa55b9c820a45eeb8dcc68a7957f1b02599`
- JCGO-windows-arm64-noupx.exe：34,352,128 字节，SHA-256 `3169656f85fb129753620cbcf62488ec744d6972cc91a35213c68eda11c322ad`
- MiniClash.exe：23,892,480 字节，SHA-256 `f6dc7cb6276e16e0168630608b00d81240fa3f8efc9f3055ce5b91ceeb95c9a9`
- MiniClash-noupx.exe：38,004,736 字节，SHA-256 `6fdcc39e18b29af153ce1df43f4aedffc6e85866b897bf54966030402a2087c5`
