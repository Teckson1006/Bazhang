# 八张 Bazhang — Flutter MVP v0

目标：2–8人局域网（Wi‑Fi / 热点）联机，先手动输入房主IP；打一局结算。

## 在 GitHub Codespaces 里运行（手机也能用）
1. 把本仓库上传到 GitHub
2. 点击：Code → Codespaces → Create codespace on main
3. 终端运行（Web 预览）：
   ```bash
   flutter run -d web-server --web-hostname 0.0.0.0 --web-port 8080
   ```
4. Codespaces 会自动弹出 8080 的预览链接

> 说明：Codespaces 里跑的是 Web 版预览。真正上 Play Store 需要在电脑上打包 Android。

## MVP v0 当前实现
- 大厅：输入昵称；选择「当房主」或「加入房间（ws://IP:8888/ws）」。
- 单机模式：本地直接进入摆牌/结算（方便验证规则）。
- 规则引擎占位：后续把你定稿的「八张」规则迁入 `lib/engine/`。

下一步：把现有 HTML 规则引擎迁移成纯 Dart，并把 Host/Client 同步消息完善。
