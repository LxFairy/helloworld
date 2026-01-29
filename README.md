#  GLaDOS 禅意签到情报站 (2026 Edition)

> "Stay Hungry, Stay Foolish." —— 这是一个追求极致优雅的自动签到方案，集成必应美图、实时天气与禅意资产进度条。

## ✨ 核心特性
* **双端推送**：同步支持钉钉机器人与微信（Server酱）通知。
* **禅意视觉**：自动获取必应每日美图，并提供基于 ASCII 的资产增值进度条。
* **精准预测**：根据当前积分自动计算断粮日期，提供三段式资产兑换建议。
* **高准时性**：支持通过 `cron-job.org` 远程触发，规避 GitHub Actions 固有的延迟。

## 🛠️ 快速部署

### 1. 环境变量配置
在 GitHub 仓库的 `Settings -> Secrets and variables -> Actions` 中添加以下加密变量：

| 变量名 | 说明 | 必填 |
| :--- | :--- | :--- |
| `GLADOS_COOKIE` | GLaDOS 账户的 Cookie (支持多账号，换行分割) | 是 |
| `DINGTALK_WEBHOOK` | 钉钉机器人的 Webhook 地址 | 否 |
| `DINGTALK_SECRET` | 钉钉机器人的加签 Secret | 否 |
| `SERVER_CHAN_SENDKEY` | Server酱 Turbo 版的 SendKey | 否 |

### 2. 自动化触发
项目默认支持 GitHub Actions 定时触发，若需更高准时性，建议配合 `cron-job.org` 使用。

---

## 📸 运行预览
![推送效果预览](https://cn.bing.com/th?id=OHR.GreatWallNight_CN-ZH1084288476_1920x1080.jpg&rf=LaDuo_1920x1080.jpg)
*(图示：典型的早报简报效果，包含美图、天气及对齐的资产列表)*

## ⚖️ 许可证
MIT License. 仅供技术研究使用。
