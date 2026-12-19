# 成分局 · CS2 战绩查询与赛前分析桌面工具

[![Latest Release](https://img.shields.io/badge/绿色版-v1.3.0-bd5b3c)](https://github.com/HDC327/chengfenju/releases/latest)
[![Platform](https://img.shields.io/badge/系统支持-Windows%2010%2F11%20x64-3f6d96)](https://github.com/HDC327/chengfenju/releases/latest)
[![Portable](https://img.shields.io/badge/形态-绿色免安装%20ZIP-2f7355)](https://github.com/HDC327/chengfenju/releases/latest/download/ChengFenJu-win-x64.zip)

纯本地运行的 CS2 桌面工具（Windows x64），聚合 **5E、完美世界、Steam** 公开战绩与账号资料，提供玩家查询、赛后战报、赛前 10 人名单预测与开黑 5v5 分队。绿色免安装，解压即用。

> 本仓库为「成分局」官方下载与发布仓库，仅提供 Windows 发行包与使用说明。

---

## 一键下载与安装（支持 AI 助手 / 命令行）

- **GitHub 最新版固定直链**（长期有效，始终指向最新版）：  
  https://github.com/HDC327/chengfenju/releases/latest/download/ChengFenJu-win-x64.zip
- **国内备用下载（百度网盘，永久有效）**：  
  https://pan.baidu.com/s/1iqwop0TfJamcgGnGqNmmJA?pwd=1q94 （提取码：`1q94`）
- **版本发布页**：https://github.com/HDC327/chengfenju/releases/latest

### Windows 一行命令自动下载并创建桌面快捷方式

打开 Windows PowerShell，粘贴下方命令回车即可自动下载、解除系统下载拦截标记、解压到本机并在桌面创建「成分局」快捷方式：

```powershell
[Net.ServicePointManager]::SecurityProtocol=[Net.SecurityProtocolType]::Tls12;$u='https://github.com/HDC327/chengfenju/releases/latest/download/ChengFenJu-win-x64.zip';$z="$env:TEMP\ChengFenJu-win-x64.zip";$d="$env:LOCALAPPDATA\ChengFenJu";iwr $u -OutFile $z -UseBasicParsing;Unblock-File $z -ErrorAction SilentlyContinue;Expand-Archive $z $d -Force;$s=(New-Object -ComObject WScript.Shell).CreateShortcut("$([Environment]::GetFolderPath('Desktop'))\成分局.lnk");$s.TargetPath="$d\成分局\成分局.exe";$s.WorkingDirectory="$d\成分局";$s.Save();Write-Host "安装完成，双击桌面「成分局」即可打开。" -ForegroundColor Green
```

### 手动下载使用

1. 点击上方直链下载 `ChengFenJu-win-x64.zip`（绿色版 v1.3.0，38.33 MiB）。
2. **先右键「全部解压缩」**到任意文件夹（不要在压缩包预览窗口里直接双击运行，也不要单独把 exe 拖走）。
3. 进入解压后的 `成分局` 文件夹，双击 `成分局.exe` 即可使用。

> 本程序未做代码签名，首次运行如遇 Windows SmartScreen 提醒，确认 SHA-256 校验一致后点击「更多信息 → 仍要运行」即可。

---

## 主要功能

- **战绩查询与查户口**：输入昵称或 Steam64，分别查看完美与 5E 战绩及 Steam 公开账号资料；首页提供职业选手示例可直接浏览。
- **赛后战报查看**：输入完美或 5E 比赛编号，或从历史战绩点开，查看双方 10 人数据与个人近期表现。
- **赛前名单与胜负预测**：在设置里确认 CS2 目录，按引导在游戏控制台绑定热键，进服后按 `F8` 抓取本局 10 人名单，确认队友后查看实力对比与胜负预测；支持同一 Wi-Fi 下手机扫码同步查看。
- **开黑对比与 5v5 分队**：支持 2–10 人战绩对比，满 10 人自动平衡分队，支持一键截长图保存整页 PNG。

---

## 本地运行与隐私说明

- **绿色便携**：不写注册表，设置与缓存全部保存在程序同目录的 `data/` 文件夹；不需要时退出程序、删掉整个文件夹即可彻底清理。
- **纯本地运行**：所有查询、缓存与配置均在本机完成，不向第三方服务器上传账号凭据或对局记录。
- **数据来源与凭据**：默认即可免登录查看公开基础数据；完美完整赛季与近期对局需在界面由用户确认后读取本机已登录的完美客户端会话，凭据仅通过 Windows DPAPI 加密存放在本机数据目录，随时可在设置中清除。

---

## 完整性校验（绿色版 v1.3.0）

下载后可在 PowerShell 中核对 SHA-256：

```powershell
Get-FileHash .\ChengFenJu-win-x64.zip -Algorithm SHA256
```

- **文件名**：`ChengFenJu-win-x64.zip`
- **体积**：38.33 MiB（40,193,392 字节）
- **SHA-256**：`B6732C5F78936C551706F245B67B68AE7D748D6B3B0010F37ED45BE25F1490D0`

---

## 版本记录

### v1.3.0（2026-12-19，沿用 v1.0.0 下载链接）

- 修正了界面文案，补充了官匹提醒。成分局目前只支持完美和 5E 的战绩查询，查不到官匹数据。打官匹时请关闭自动控制台输入，别绑定或使用成分局快捷键。绿色版不含局中实时监测，本体的实时监测仅在完美实测过。

### v1.0.0（2026-12-18）

- 正式发布 Windows x64 绿色免安装版（`ChengFenJu-win-x64.zip`），解压即用、数据随目录存放。
- 支持 5E、完美世界、Steam 玩家战绩查询、赛后战报查看与一键截长图分享。
- 支持赛前 10 人名单抓取、胜负预测、局域网手机同步查看，以及 2–10 人开黑对比与 5v5 平衡分队。

---

## 使用手册

成分局是给 CS2 玩家做的小助手，帮你快速看清队友和对手的实力底细。平时打完美、5E，或者十人开黑内战，查战绩、算法分队、做战报图都能一键搞定。

### 怎么开始用

1. 把下载好的压缩包解压到顺手的文件夹，别直接在压缩包里双击运行。
2. 双击里面的「成分局.exe」打开，绿色版不用安装。
3. 输入玩家昵称或 Steam64，就能查完美和 5E 的公开战绩，不用来回切网页和 App。

### 功能怎么玩

- **查战绩**：一个昵称通查完美和 5E，看历史段位、近期走势和常用数据，摸清同局玩家的真实水平。
- **赛前名单和胜负预测**：比赛开了名单出来，实时查十人实力，算法算出胜率预测。
- **手机副屏**：软件里打开副屏，手机扫码，手机上看十人信息和胜率预测，不用切屏。
- **开黑分队**：十人信息填进去点分队，算法按综合实力拆成尽量势均力敌的两队，比人工分更快更匀。
- **赛后战报**：对局结束后一键生成战报，截长图发微信群或 QQ 群，谁 C 谁坑一张图看明白。

## 常见问题（FAQ）

1. **要不要登录？** 查公开战绩直接查。完美完整赛季数据需要在界面里确认后同步本机已登录的完美客户端登录状态，凭据只加密存在你自己电脑上，随时可在设置里清除。
2. **会不会封号？** 成分局只读取平台公开战绩数据，不改游戏文件、不注入游戏进程。
3. **数据准不准？** 战绩来自完美和 5E 公开数据，与平台显示一致。胜率预测是算法按实力算的参考，临场手感波动大，图一乐。
4. **查不到人怎么办？** 可能对方隐藏了战绩或太久没打。检查昵称，或换 Steam64 再搜。
5. **杀毒软件报警怎么办？** 个人小工具没买商业签名会被误报，确认 SHA-256 校验一致后点信任或加白名单即可。
6. **手机副屏怎么连？** 手机和电脑连同一 Wi-Fi，软件里打开副屏，手机扫码即可。
7. **开黑分队公平吗？** 算法按十人综合实力凑最接近的两队，比手动瞎分公平得多，地图和手感没法提前算准。
8. **能不能查对手？** 可以，只要对手战绩公开。对方开隐私隐藏就查不到。
9. **软件怎么更新？** 下载最新版压缩包，覆盖前先备份原文件夹里的 `data` 文件夹，再解压覆盖，免得把本地数据盖掉。
10. **不想用了怎么卸载？** 绿色免安装，关掉软件删掉整个文件夹就干净了。

有更好的需求，欢迎提给我。

联系作者：hdc1998327@gmail.com
