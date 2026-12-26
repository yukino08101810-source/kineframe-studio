# 影格 KineFrame Studio

> **一句话加一张截图，浏览器 100% 本地生成苹果 / Linear 级 1080p60 有声产品发布片与动效短视频。**

- 🌐 **在线免费试玩（免登录）**：https://studio.kineframe.workers.dev
- ⚡ **官方爱发电创作者主页（官方认证链接）**：https://ifdian.net/a/kineframe
- 🎟️ **Pro 永久买断早鸟通道（前 30 名 ¥29 / 原价 ¥79）**：https://ifdian.net/item/84b485ba010f11f2add5525400c8052f

---

## ✨ 为什么做影格 KineFrame？

独立开发者和科技创作者做完一个好产品后，往往卡在宣传视频这一步：
- 用 AE / Pr 手搓 20 秒动效发布片太耗时；
- 录屏软件买断动辄 ¥500–¥1,400，且不少工具仅限 macOS；
- 干巴巴的静态全屏录屏发到 V2EX / B站 / 视频号没人点开。

受开源项目 [`Leonxlnx/cinetic`](https://github.com/Leonxlnx/cinetic)（MIT）的 5 幕动效编导节奏启发，我将**弹簧运镜、光标聚光灯放大、声画卡点合成与本地 WebCodecs 编码**完整封装成了纯浏览器端工具：

- **100% 浏览器本地硬件渲染**：基于原生 **WebCodecs (`H.264 + AAC`) + `mp4-muxer`**，实测 21.6 秒 `1920×1080 @ 60fps` 有声 MP4 约 8–10 秒即可在本机出片，素材全程不上传任何云端服务器。
- **双画幅原生重排**：一键切换 **16:9 横屏**（官网 / V2EX / B站 / Product Hunt）与 **9:16 竖屏**（抖音 / 视频号 / 手机演示），不是粗暴裁切黑边。
- **5 套电影级模板**：Linear 暗黑流光（免费体验）、Apple 极简白、赛博终端、瑞士红黑编辑、鎏金暖刊，全部支持在线实时预览。
- **程序化声画卡点音效**：Web Audio 数学合成发布会脉冲 / 极简点击 / 温暖氛围音轨，无版权风险，也支持上传自定义 MP3/WAV BGM 自动淡入淡出混流。
- **零 AI 接口抽卡费**：确定性代码渲染，永不报 503，随时改文案秒级重出。

---

## 📸 v1.5 真机样机 & 多镜头实拍效果预览

### 1. v1.5 暗黑效率工作台（4 款设备真机样机 + 3 镜头多图聚焦）
![影格 v1.5 工作台界面](./assets/01-studio-ui.png)

### 2. 镜头 1 · MacBook Pro 金属真机 + 玻璃流光扫边 + 聚光灯点击
![MacBook 真机镜头 1](./assets/02-spotlight.png)

### 3. 镜头 2 · 多镜头智能分镜与声画卡点波形（支持 1–3 张截图丝滑串联）
![MacBook 真机镜头 2](./assets/03-bento-metrics.png)

### 4. 镜头 3 · 本地 WebCodecs 1080p60 硬件编码完成页
![MacBook 真机镜头 3](./assets/04-cyber-terminal.png)

### 5. 9:16 竖屏原生构图 · iPhone 16 Pro 钛金属样机 + 灵动岛（抖音 / 视频号）
![9:16 iPhone 真机竖屏](./assets/05-swiss-portrait-9x16.png)

### 6. 16:9 横屏原生构图 · iPhone 16 Pro 居中 + 左右浮动卖点指标（官网 / V2EX / B站）
![16:9 iPhone 真机横屏](./assets/06-iphone-landscape.png)

---

## 🧭 免费版 vs Pro 买断权益

| 能力 | 免费在线版 | Pro 永久买断（早鸟 ¥29） |
| :--- | :---: | :---: |
| 全部 5 套旗舰动效模板实时预览 | ✅ | ✅ |
| 16:9 横屏 & 9:16 竖屏双构图切换 | ✅ | ✅ |
| 上传产品截图 / 录屏 + 自定义聚光灯焦点 | ✅ | ✅ |
| 本地 MP4 导出 | 720p30（含轻水印） | **1080p60 / 4K60 无水印** |
| 解锁全部 5 套模板高清无水印导出 | 仅 Linear 暗黑流光 | **全部 5 套旗舰模板** |
| 购买与发货方式 | 免登录直接使用 | [爱发电官方商品页](https://ifdian.net/item/84b485ba010f11f2add5525400c8052f) 付款后凭订单号 1 秒自动领专属码 |

---

## 🛡️ 创作者与官方渠道声明

- **官方项目主页**：https://studio.kineframe.workers.dev
- **官方爱发电主页**：https://ifdian.net/a/kineframe （本仓库为「影格 KineFrame」独立开发者官方展示仓库，用于公开产品文档、实拍预览与爱发电原创创作者认证。）
- **反馈与模板建议**：欢迎直接在本仓库提交 Issue 提出想要新增的发布会/短视频动效模板！

## 📄 开源致谢

- 动效节奏、静音自明排版与转场理念致敬 MIT 开源项目 [`Leonxlnx/cinetic`](https://github.com/Leonxlnx/cinetic)（Copyright © Leon Lin）
- 浏览器端本地 MP4 封装使用 [`Vanilagy/mp4-muxer`](https://github.com/Vanilagy/mp4-muxer)（MIT License）
