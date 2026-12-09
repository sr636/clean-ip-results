# clean-ip-results

美国 / 加拿大干净 IPv4 筛查终选清单，每 48 小时更新。

## 订阅链接

- 订阅（base64，导入代理客户端）：https://raw.githubusercontent.com/sr636/clean-ip-results/main/us-final-sub.txt
- 清单（文字版）：https://raw.githubusercontent.com/sr636/clean-ip-results/main/us-final.txt
- CFData 测速文件：https://raw.githubusercontent.com/sr636/clean-ip-results/main/us-final-cfdata.txt

## 说明

- 终选只过质量关，未实测 vless 可用性；需在自己的线路上用 CFData-WEB 非标模式或 xray-knife 实测。
- 筛选标准：IPv4、美国/加拿大、非 anycast、欺诈分 <20（Scamalytics）；ip-api proxy/hosting、Shodan 端口数只记不判。
- 最新一轮：2026-12-09 05:14，终选 99 条 / 91 个 IP（稳榜 86、观察榜 13）。

## 文件

- `us-final.txt`：终选清单（文字版，含备注）
- `us-final-sub.txt`：终选订阅（base64）
- `us-final-cfdata.txt`：CFData-WEB 非标模式测试文件（`IP 端口`）

## AS14 哥伦比亚大学采样

- `as14-128-59-report.md`：128.59.0.0/16 采样报告（每 /24 抽 1 个，共 256 个，256/256 通过，欺诈分全 0）
- `as14-128-59-pass-cfdata.txt`：256 个 IP 的 CFData 测试文件（`IP 443`）
- 注意：只是裸 IP、只过质量关，未实测 vless 可用性；每 /24 只取 1 个点，不能代表整个 /16。
