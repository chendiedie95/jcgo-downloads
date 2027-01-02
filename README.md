# jcgo-downloads

JCGo Windows 版（JCGO.exe）下载文件，由 Vercel 托管，作为 Cloudflare Pages 单文件 25MiB 上限之外的中转渠道。

当前版本：v3.0.1（2027-01-02）

- JCGO.exe：24,052,224 字节，SHA-256 `730e480d48584e0ec815632043750c1a49b0b6bf76bc4a112b9caeb7cf5ba588`
- JCGO-noupx.exe：38,905,344 字节，SHA-256 `be99537c014b3dd986785e26256074db2320a2c03b9810a0ce50c52b71950c57`
- JCGO-tailscale.exe：6,680,064 字节，代码未改动（沿用 v2.3.7），本版 UPX 压得更小，SHA-256 `15daf316e8d055e1d80bfb9434884502268d7ebe7914f90734691e6a312dc14f`，MD5 `e78aa932a656c6117f640167921ce317`（仍是 v2.6.0，v2.7.0 暂未编）
- JCGO-tailscale-noupx.exe：22,918,656 字节，SHA-256 `1b2230d5ee32f93c35c1ca26cd8048ee7928f535f9f9359273e9257d11ae5301`（仍是 v2.6.0，v2.7.0 暂未编）
- 每个 exe 旁的 `.sha256` 文件为对应校验值

安卓版：JCGO.apk 24,931,840 字节（23.8 MB），SHA-256 `772c6ed922959c830d0925025f4d0133d6d76410c92d82e44b02c7d0df2faa84`，MD5 `c04db164d642b01843871b9a03b2682b`，软件页直接下载：https://jccio.com/software/JCGO.apk（已压到 25 MB 以下；GitHub 发布页也有）。

更多平台（v3.0.1，测试版；Linux/macOS 无托盘、无系统代理、无提权、无自启；macOS 未签名、无图标；Windows ARM64 仅未压缩版、TUN 不可用；除 Linux amd64 外只做过结构检查、没在真机上跑过）：

- JCGO-linux-amd64：37,138,592 字节，SHA-256 `992b8311cb85a321b6717ef09787856a18d99259d39c798267d7ceacb4f0c7d9`
- JCGO-linux-amd64.deb：24,005,216 字节，SHA-256 `e28b373f9aadd75977d0b8b1800eea0489a84d20e59a0cf778248550de30ca68`
- JCGO-linux-arm64：33,423,520 字节，SHA-256 `6198eb094f02e2e83675162e0066817b321698f800d8639d2a0ab4723f807a16`
- JCGO-linux-arm64.deb：20,896,750 字节，SHA-256 `6166dcdcb65f882630a12a76b638d74acc340fc015d2dc647cdf2d1fec0c3da0`
- JCGO-macos-amd64.zip：25,280,515 字节，SHA-256 `211531989f2d462db3ded1636982d052e0f61a18e1d45341dcb27bec08dbb7c0`
- JCGO-macos-arm64.zip：22,981,373 字节，SHA-256 `4998ea81a8db2d0abf5ad51ea6cb9127fc847ad92563518481d367f336576363`
- JCGO-windows-arm64-noupx.exe：34,696,704 字节，SHA-256 `000f4f91ad418ff1ac59a678d48aaa28c0c2e611086715f51da043ba78d71ed8`
- MiniClash.exe：23,993,344 字节，SHA-256 `3ba633b4760400583f242008afa448b39c13ec3a9aa5852a040caa875d1c3c70`
- MiniClash-noupx.exe：38,336,512 字节，SHA-256 `4f011dd0c47a39435ad540a2e6e9f4cbed6d54cc6c657de2164e2fda1e821a1f`
