# J1900 优选入口清单

在用户自己的 J1900 网络和现有 EdgeTunnel 部署上，一次性完成实际连接检查，保存结果后停止测试。每个保存入口在记录时间通过了六轮 HTTP 检查，以及后续 27 项连接复用 / Google 页面检查。

- [preferred.txt](preferred.txt)：`IP:端口#备注`。支持远程优选来源的 EdgeTunnel / WorkerVless2sub 部署可使用其 Raw 链接，例如 `ADDAPI` 设置。
- [endpoints.txt](endpoints.txt)：纯 `IP:端口`。
- [qualified.json](qualified.json)、[qualified.csv](qualified.csv)：测量摘要、来源和每个入口自己的测试时间。
- [metadata.json](metadata.json)：每次检查范围、合格数量和未测完整候选库。

日常使用保存清单。想刷新时，在本地资料包的 `one-shot` 目录运行 `pwsh -NoProfile -File .\update.ps1 -Mode Refresh -ApplyLocally`。只重新上传已有结果用 `-Mode PublishOnly`，不会测速。没有常驻扫描器或定时 GitHub Actions。

旧入口保留原测试时间；后续刷新中失败的旧入口会移除。备注中的 ms 是完整 HTTP 耗时，没有做下载带宽排行。不同网络和部署的效果可能不同。

入口清单需要配合你自己的 UUID、TLS / WS 和出口设置使用，不能直接当作完整代理订阅。Google 看到的出口还受 Worker / ProxyIP 影响；入口测试不能认证出口低共享、固定地区、永久可用或账号无验证码。共同的网络 / Worker / 出口故障可能影响整批地址。

公开仓库只保存入口和测量摘要，不包含私人代理配置或订阅密钥。
