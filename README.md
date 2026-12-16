<p align="center">
  <img src="assets/icon.png" width="112" alt="NeoMount">
</p>
<h1 align="center">NeoMount</h1>
<p align="center">把网络磁盘放进菜单栏。</p>
<p align="center">
  <a href="https://github.com/RoperYoung/NeoMount-for-Mac/releases/download/v1.10.12/NeoMount-1.10.12-arm64.dmg"><strong>下载 NeoMount 1.10.12（34）</strong></a> ·
  <a href="https://github.com/RoperYoung/NeoMount-for-Mac/releases">版本记录</a> ·
  <a href="README.en.md">English</a>
</p>
<p align="center">macOS 13+ · Apple Silicon · 免费使用 · 中英文界面</p>

把 NAS、共享文件夹和远程服务器放在一起管理。现在可以一次勾选多个目录，在访达里分别打开。关掉主窗口，NeoMount 仍留在菜单栏。

### 完整管理窗口

<p align="center"><img src="assets/main-zh.jpg" width="900" alt="NeoMount 中文主窗口"></p>

在左侧按协议筛选，或在右侧搜索名称与服务器地址。点标题旁的侧栏按钮可收起文字，只保留导航图标。

### 菜单栏（状态栏）

<p align="center"><img src="assets/menubar-1.10.10-zh.png" width="400" alt="NeoMount 菜单栏浮窗"></p>

硬盘图标上的数字表示已连接的磁盘数量，可在偏好设置中隐藏。点开图标，用开关连接或断开单个磁盘，点文件夹在访达中打开。底部可以添加连接、进入管理窗口，或从更多菜单调整自动重连、重试间隔和外观。

### 连接与管理

- 支持 **SMB、WebDAV、FTP、SFTP 和 NFS**。可直接输入路径，也可浏览服务器上的目录。
- 「快速填写」旁的「帮助」提供地址示例和八字段模板。也可以复制 AI 提示词，整理不含密码的服务器资料，再粘贴并点「解析」。密码可在本机补填。
- 自动重连间隔可选 15 秒、30 秒、1 分钟或 5 分钟。手动断开的磁盘会保持暂停，应用重启、Mac 唤醒或网络恢复后也不会自动连接。
- 挂载失效时可点「重新连接」。NeoMount 会先尝试正常卸载旧卷，磁盘忙时会提示，不会强制断开。
- 有新版本时，菜单栏和偏好设置会显示提醒。允许系统通知后，也可点通知打开更新说明。

### 添加连接

<p align="center"><img src="assets/form-zh.jpg" width="448" alt="添加连接表单，已从示例地址解析 WebDAV 主机及路径"></p>

#### 一次挂载多个目录

1. 点击「添加连接」，选择协议，填写主机和所需的账号、密码。**「挂载路径」可以先留空**，点「浏览」查看可选目录。已知起始路径时，也可先填入再浏览。
2. 勾选同一服务器、同一账号下的目录。点右侧箭头进入子目录，返回上一级或筛选时会保留勾选。要挂载正在浏览的目录，勾选「当前目录」。
3. 在「已选」核对完整路径，点 × 取消不需要的项，再点「选择」。标有「已有连接」的目录不能重复添加，但仍可进入下一级。
4. 多选时可填写「名称前缀」，留空则使用文件夹名，重名会自动编号。点「保存并连接」开始分别挂载，或点「仅保存」稍后再连。

例如，同时选择 <code>/照片</code> 和 <code>/备份/照片</code>，前缀填「家里」，会得到「家里 · 照片」和「家里 · 照片 (2)」。

每个目录都是独立连接，可分别断开、重试、编辑或移除。NeoMount 会为每条连接单独保存填写的密码，之后修改其中一条不会影响其他连接。编辑已有连接时只选一个目录。

#### 各协议能浏览哪些目录

| 协议 | 浏览和挂载 |
| --- | --- |
| SMB | 留空或先解析 <code>smb://nas.local</code>，点「浏览」列出可见共享。可跨共享勾选文件夹。账号留空时尝试访客访问。保存前需选定或填写共享名，服务器根目录不能挂载。 |
| WebDAV | 默认从 <code>/</code> 开始。若服务有专用入口，请先输入对应路径，例如 <code>/dav</code>。支持 HTTPS 和自定义端口。 |
| FTP | 从服务器开放的根目录开始。支持匿名访问的服务器可留空账号和密码。FTP 以明文传输，敏感文件建议使用 SFTP 或 HTTPS WebDAV。 |
| SFTP | 需要用户名和密码，暂不支持选择 SSH 私钥。首次浏览或连接时请核对 SSH 主机指纹。账号无法列出根目录时，可以直接输入有权访问的路径。 |
| NFS | 无需账号密码。只能选择服务器公布的导出项，不能逐层浏览。服务器不允许查询或列表中缺少目标时，请手动输入导出路径。 |

浏览需要服务器允许当前账号列出目录。已知路径时可直接填写。使用 WebDAV、FTP 或 SFTP 时，留空路径直接保存将使用根目录 <code>/</code>。

### 偏好设置

<p align="center"><img src="assets/preferences-zh.jpg" width="900" alt="主窗口内的偏好设置，显示外观和启动挂载选项"></p>

在「偏好设置 → 连接配置」中可以导出或导入 JSON 文件。导出文件包含服务器地址、账号、路径和启动自动连接设置，不含密码或 SSH 信任记录。

导入前可预览新增、更名和跳过的条目。地址、账号和启动自动连接设置都相同的连接，会采用文件中的名称，保留本机密码和当前挂载。如果同一地址的账号或启动设置不同，则跳过该条。换到新 Mac 后，请为新增连接重新填写所需的密码。

<details>
<summary>深色模式与英文界面</summary>
<br>
<img src="assets/main-dark.jpg" width="900" alt="深色模式下收起侧栏的管理窗口">
<br>
<img src="assets/main-en.jpg" width="900" alt="NeoMount English interface">
</details>

<sub>截图使用 1.10.10 和示例连接。新版添加连接表单在「挂载路径」旁增加了「浏览」。</sub>

### 安装

1. [下载 DMG](https://github.com/RoperYoung/NeoMount-for-Mac/releases/download/v1.10.12/NeoMount-1.10.12-arm64.dmg)，打开后将 **NeoMount** 拖到 **Applications（应用程序）**。
2. 在应用程序文件夹中打开 NeoMount，添加你的服务器。
3. 如需登录 Mac 后自动挂载，在偏好设置中开启登录启动和「启动后自动挂载已连接的服务」，并为所需的连接开启「软件启动时自动连接」。

旧版如果提示「连接到安装程序时出现错误」，请正常退出 NeoMount，用上方的 DMG 替换「应用程序」里的 NeoMount，再重新打开。已有连接配置会保留。

**更新独立安装版**时，点 Mac 菜单栏的 NeoMount 图标，选择「… → 检查更新…」，按提示安装并重启。若从 1.10.7 的偏好设置发起更新后安装按钮没有反应，关闭偏好设置，再点一次即可。

**从 1.10.2 或更早版本升级**需要用 DMG 安装一次。先在旧版关闭登录启动并退出，再用新版替换应用程序中的 NeoMount。已有连接和常用偏好会保留。若旧密码无法从钥匙串读取，请重新输入一次。需要登录启动时在新版重新开启。之后可继续使用应用内自动更新。

当前安装包适用于 **Apple Silicon（M 系列芯片）**，暂不提供 Intel 版本。在「偏好设置 → 外观 → 语言」中选择跟随系统、简体中文或 English，重新打开应用后生效。

### 免费使用 · 隐私与安全

NeoMount 免费使用，无订阅、广告或应用账号。这个仓库用于软件下载、更新和问题反馈，不提供应用源代码。GitHub 自动生成的 **Source code** 压缩包只有本仓库的介绍和资源。安装软件请选择 **DMG**。

- 应用与 DMG 均使用 **Developer ID 签名**，分别通过 **Apple 公证**，并附带公证票据。发布页提供 SHA-256 校验值。
- 没有使用统计或广告追踪。连接配置留在本机，保存的密码使用 AES-GCM 加密。浏览目录、测试和连接时，认证信息只用于你指定的服务器。
- 检查更新会访问 GitHub。更新下载使用 HTTPS，并由 Sparkle 校验 Ed25519 签名。可在偏好设置中关闭自动检查。
- HTTPS 保持系统证书验证。SFTP 主机指纹改变时会停止连接。

更多细节见 [安全与隐私](SECURITY.md)。Apple 公证不是“绝对安全”的保证，也不代表软件由 Apple 开发。

### 使用说明

「测试连通」会检查 WebDAV 目录，多选时会逐项检查并指出首个出错的路径。其他协议仅检查服务器端口。请实际连接后再确认挂载和写入权限。

NeoMount 通过网络按需访问文件，不提供离线同步。FTP 和 SFTP 通过内置 rclone 桥接，适合日常文件访问与复制。使用需要随机写入的软件前，请先确认兼容性。

遇到问题可以[提交 Issue](https://github.com/RoperYoung/NeoMount-for-Mac/issues)，附上 macOS 版本、NeoMount 版本、协议和报错即可，请不要上传密码、真实完整连接地址或配置文件。

---

感谢 [Sparkle](https://sparkle-project.org/) 与 [rclone](https://rclone.org/)。第三方许可见 [licenses](licenses)。NeoMount 的使用说明见 [LICENSE.txt](LICENSE.txt)。
