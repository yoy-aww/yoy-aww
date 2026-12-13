- 👋 Hi, I’m @yoy-aww
- 👀 I’m interested in ubuntu, docker, nodejs, vue
- 🌱 I’m currently learning docker and mysql
- 💞️ I’m looking to collaborate on nothing
- 📫 How to reach me [REDACTED]

---

## 🛠 项目

### machine-monitor · 零依赖机器状态监控面板

实时观测一台机器的运行状态:CPU / 内存 / 磁盘 / 负载 / 网络 / Swap 六项指标卡片 + 自绘 SVG 趋势曲线,下方是 Top 进程、pm2 应用、Docker 容器、监听端口。

- 后端:Node **原生 http 模块**,零 npm 依赖,/proc 直读采集
- 实时性:Server-Sent Events 每 3 秒推送,浏览器 `EventSource` 断线自动重连
- 前端:单页原生 JS,深色/浅色主题,趋势图是**手写 SVG 折线**(不引任何图表库)
- 部署:pm2 托管 + nginx 反代,SSE 需 `proxy_buffering off`

![preview](https://img.shields.io/badge/status-online-brightgreen) ![Node](https://img.shields.io/badge/node-25-43853d) ![deps](https://img.shields.io/badge/deps-0-blue)

[🔗 仓库](https://github.com/yoy-aww/machine-monitor) · 在线体验: `http://43.153.148.187:8895`

<!---
yoy-aww/yoy-aww is a ✨ special ✨ repository because its `README.md` (this file) appears on your GitHub profile.
You can click the Preview link to take a look at your changes.
--->