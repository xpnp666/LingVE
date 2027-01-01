# 凌♡VE 更新系统（Gitee + GitHub 双源）

## 设计原则
1. **双源互备**：Gitee 为主源（国内直连快），GitHub 为备用源（Gitee 不可用时回退）。
2. **零系统侵入**：更新检查全部走游戏内 HTTP 请求（UE 5.9 官方 HttpBlueprint 插件），
   **不修改系统 DNS / 不改系统代理**，退出游戏无需还原任何系统设置。
3. **版本规则**：语义化版本 `主.次.修订-通道.序号`（例 `0.1.0-alpha.1`）。
   - alpha：内部测试；beta：公测；正式版去掉后缀。

## 更新流程（App 内）
1. 启动后台（不阻塞进游戏）请求 `version.json`：
   - 主源：`https://gitee.com/L1NGQwQ/LingVE/raw/master/version.json`
   - 备源：`https://raw.githubusercontent.com/xpnp666/LingVE/master/version.json`
   - 主源 5 秒超时 → 自动切换备源（无需改 DNS，HttpBlueprint 直连）。
2. 对比 `version.json.version` 与本机版本（从 ProjectVersion 读取）。
3. 有新版本 → 弹窗展示 `notes`，用户确认后下载 APK：
   - 下载地址取 `apk.gitee`（主）/ `apk.github`（备）。
   - 下载完成弹出系统安装器（Android FileProvider 安装流程）。
4. 无网络 / 两源都失败 → 静默跳过，不影响游戏。

## 发布流程（发版时执行）
1. 更新本文件同级 `version.json` 的版本号、notes、APK 双源下载链接。
2. git 提交并打 tag：`git tag v0.1.0-alpha.1 && git push origin v0.1.0-alpha.1`
3. Gitee Releases 创建发布并上传 APK：
   https://gitee.com/L1NGQwQ/LingVE/releases/new
4. GitHub Releases 创建发布并上传同名 APK：
   https://github.com/xpnp666/LingVE/releases/new
5. 验证两个 raw 链接均可访问。

## 版本历史
- v0.1.0-alpha.1（2027-01-01）：项目奠基，更新系统上线。
