# 成分局 · CS2 本地查分与开局摸底助手

[![Latest Release](https://img.shields.io/badge/绿色版-v1.4.0-bd5b3c)](https://github.com/HDC327/chengfenju/releases/latest)
[![Platform](https://img.shields.io/badge/系统支持-Windows%2010%2F11%20x64-3f6d96)](https://github.com/HDC327/chengfenju/releases/latest)
[![Portable](https://img.shields.io/badge/体积-5.45%20MiB%20解压即用-2f7355)](https://github.com/HDC327/chengfenju/releases/latest/download/ChengFenJu-win-x64.zip)

给**完美世界**与 **5E** 玩家用的免费、纯本地 CS2 桌面工具。开局一眼看清对面什么成分，赛后秒查战绩与战报，10 人开黑一键平衡分队。

## 为什么用成分局

- **纯 Rust 原生后端，仅 5.45 MiB**：无需安装、不带任何运行库，解压双击即开；关进系统托盘打游戏零负担、不掉帧。
- **开局一眼看清双方成分**：进服按 `F8` 读取 10 人名单，自动算出双方实力与地图胜率预测，支持同一 Wi-Fi 下手机扫码同步看。
- **双平台查战绩与对局战报**：一个输入框直查完美、5E 独立战绩、Steam 公开资料与 10 人赛后战报，自带「夯 / 人上人 / 路人 / NPC / 拉」成分评价与一键截长图发群。
- **10 人开黑自动平衡分队**：支持 2–10 人横向对比，满 10 人秒算最公平 5v5 阵容，支持锁队、互换与纯文本一键复制进群。
- **纯本地、不逼登录、零侵入**：所有查询和分析都在本机完成，不用注册成分局账号，不注入游戏进程，也不改写你原有的游戏配置。

---

## 实际界面预览

### 1. 开局摸底：赛前 10 人名单与地图胜率预测
进服按 `F8` 拉出本局 10 人，选好队友即可看清双方实力差、对阵焦点与各自地图胜率，支持手机副屏扫码同步查看。

![赛前 10 人名单与胜率预测](assets/prematch-roster.png)

### 2. 3 秒查成分：双平台战绩、近期走势与主力武器
输昵称、Steam64 或 5E 编号直接出结果，完美与 5E 各自独立定级，附带近 12 场走势、地图表现、主力武器与「截长图」一键保存。

![玩家战绩与成分评价](assets/player-profile.png)

### 3. 朋友开黑：10 人 5v5 一键平衡分队
凑满 10 人自动枚举最均衡的 5v5 阵容，支持切换备选方案、锁队/指定同队/避开，以及一键复制发 QQ/微信群。

![10 人开黑 5v5 平衡分队](assets/team-balance.png)

---

## 立即下载与使用

- **国内秒下 & 交流群**：QQ 群 **`1142505201`**（群文件直接下载 5.45 MiB 绿色包，使用答疑与版本更新也在群里）
- **GitHub 最新版固定直链**（始终指向最新版）：  
  https://github.com/HDC327/chengfenju/releases/latest/download/ChengFenJu-win-x64.zip
- **全部版本发布页**：https://github.com/HDC327/chengfenju/releases/latest

### 方式一：手动下载（推荐）

1. 点击上方直链下载 `ChengFenJu-win-x64.zip`（**v1.4.0，仅 5.45 MiB**）。
2. **先右键「全部解压缩」**到任意文件夹（不要在压缩包预览窗口里直接点开，也不要只拖出单个 exe）。
3. 进入解压后的 `成分局` 文件夹，双击 `成分局.exe` 即可使用。

> 个人免费工具未购买商业代码签名。首次打开如遇 Windows SmartScreen 蓝色提示，核对下方 SHA-256 一致后，点「更多信息 → 仍要运行」即可。

### 方式二：Windows PowerShell 一行命令安装到桌面

```powershell
[Net.ServicePointManager]::SecurityProtocol=[Net.SecurityProtocolType]::Tls12;$u='https://github.com/HDC327/chengfenju/releases/latest/download/ChengFenJu-win-x64.zip';$z="$env:TEMP\ChengFenJu-win-x64.zip";$d="$env:LOCALAPPDATA\ChengFenJu";iwr $u -OutFile $z -UseBasicParsing;Unblock-File $z -ErrorAction SilentlyContinue;Expand-Archive $z $d -Force;$s=(New-Object -ComObject WScript.Shell).CreateShortcut("$([Environment]::GetFolderPath('Desktop'))\成分局.lnk");$s.TargetPath="$d\成分局\成分局.exe";$s.WorkingDirectory="$d\成分局";$s.Save();Write-Host "安装完成，双击桌面「成分局」即可打开。" -ForegroundColor Green
```

---

## 平台范围与安全隐私

- **支持范围**：仅支持**完美世界竞技平台**与 **5E 对战平台**，无法查询官匹战绩。打官匹时请勿开启自动控制台输入，也不要绑定成分局快捷键。
- **零安装残留**：绿色便携形态，不写系统注册表，设置与缓存统一保存在同目录 `data/` 文件夹；卸载只需退出程序后删除整个文件夹。
- **数据归本机所有**：基础战绩免登录即查；需要查看更多完美赛季统计与近期对局时，仅在桌面端由你亲手确认后读取本机完美客户端登录态，经 Windows DPAPI 加密存于本机，查询时只发往完美官方接口，随时可在设置中一键清除。

---

## 完整性校验（v1.4.0）

下载后可在 PowerShell 中核对 SHA-256：

```powershell
Get-FileHash .\ChengFenJu-win-x64.zip -Algorithm SHA256
```

- **文件名**：`ChengFenJu-win-x64.zip`
- **体积**：5.45 MiB（5,710,715 字节）
- **SHA-256**：`045405EE14DA9C0C207A764070A937E9E473FE03D62D95C0DBF91189CADC218E`

---

## 版本记录

### v1.4.0（2027-01-01）

- **纯 Rust 原生后端，体积从 38.33 MiB 降至 5.45 MiB**：彻底移除 Node.js 运行时依赖，启动更快、后台驻留内存更低。
- **统一体验与本地目录**：游戏内绑键命令统一为 `exec chengfenju_bind`，截长图默认保存至「图片\成分局」，界面与说明更清爽。
- **优化历史对局直达**：个人战绩近期对局点击即可直接查看 10 人战报详情。

### v1.3.0（2026-12-19）

- 优化手机副屏断线重连与空闲端口自动切换；完善赛前胜率预测缺分估算与单边地图加权。
- 收紧桌面端完美同步确认边界，修正查询与登录态说明，并补充官匹合规使用提醒。

### v1.0.0（2026-12-18）

- 正式发布 Windows x64 绿色免安装版，支持完美/5E 战绩查询、赛后战报、赛前 10 人名单与胜率预测、手机副屏同步及 10 人开黑 5v5 平衡分队。

---

## 常见问题

1. **必须登录才能用吗？**  
   不用。解压打开就能查完美和 5E 基础战绩、对局战报、赛前名单与开黑分队。只有需要查看更完整的完美赛季统计与近期对局时，才可在设置里按需同步本机完美登录态。
2. **赛前名单怎么用？按 F8 没反应怎么办？**  
   在设置里确认 CS2 日志目录，游戏控制台执行一次 `exec chengfenju_bind`，回到「赛前名单」点「开始监听」，进服后按 `F8` 即可读取 10 人名单。若无日志生成，给 CS2 启动项加上 `-condebug` 重启游戏即可。
3. **会封号吗？**  
   成分局只读取公开战绩与只读游戏日志，不注入游戏进程、不改写 `autoexec.cfg` / `config.cfg` 等原有配置。请遵守平台规则，官匹对局中不要使用任何自动控制台命令或绑定快捷键。
4. **手机副屏怎么连接？**  
   手机和电脑连同一个 Wi-Fi，在「赛前名单」点「手机副屏」，微信或浏览器扫码即可同步看 10 人名单和胜率预测。
5. **怎么升级新版不丢设置？**  
   先从系统托盘完全退出旧版，把旧目录里的 `data` 文件夹复制到新版 `成分局.exe` 同级目录后再启动即可。
6. **问题反馈与交流**  
   欢迎加入 QQ 交流群 **`1142505201`** 直接反馈，或发送邮件至 `hdc1998327@gmail.com`（请附版本号与复现步骤，截图注意遮挡个人敏感信息）。
