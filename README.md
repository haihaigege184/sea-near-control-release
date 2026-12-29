# sea近控 OTA 更新制品

本仓库仅用于 sea近控（`com.sea.nearcontrol`）的应用内更新分发，不包含源码与签名/调试密钥。

- `update.json`：更新清单（版本号、更新说明、明文 APK 的 SHA-256 与大小、下载地址）
- `sea-near-control-vX.Y.Z.apk.enc`：AES-256-CBC 加密的安装包（16 字节随机 IV + PKCS7 密文）

客户端会在下载后解密并校验 SHA-256、包名、版本号与签名，再调用系统安装器。
