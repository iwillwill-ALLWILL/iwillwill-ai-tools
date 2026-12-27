# iwillwill AI 工具

刚开始上课，选老师带你用的那一款就够了。工具帮你找到官方下载入口，按昵称或邮箱整理多个账号。名单保存在本机，第一次仍要在官方应用或网页登录。请勿填写密码、密钥或登录文件。

**[下载 Windows 64 位安装包](https://github.com/iwillwill-ALLWILL/iwillwill-ai-tools/releases/latest/download/iwillwill-Setup-x64.exe)**　[Windows 免安装](https://github.com/iwillwill-ALLWILL/iwillwill-ai-tools/releases/latest/download/iwillwill-Windows-x64.zip)　[Mac 苹果芯片](https://github.com/iwillwill-ALLWILL/iwillwill-ai-tools/releases/latest/download/iwillwill-macOS-arm64.zip)　[Mac Intel](https://github.com/iwillwill-ALLWILL/iwillwill-ai-tools/releases/latest/download/iwillwill-macOS-amd64.zip)

## 安装

- Windows 10 / 11 x64 下载 **iwillwill-Setup-x64.exe**，双击安装。程序安装到当前用户的 %LOCALAPPDATA%\iwillwillAI，创建桌面快捷方式并在默认浏览器打开。也可完整解压 Windows ZIP，双击 Install.cmd 安装或直接运行 iwillwill-AI.exe。
- Mac 苹果芯片选 arm64，Intel 选 amd64。解压到固定位置，双击 iwillwill-AI.command，使用期间保留终端窗口。
- 安装包未签名，系统可能提示或阻止启动。每次只运行一份，关闭页面约三分钟后本地服务自动退出。更新前请先关闭旧版，已打开的客户端、网页和终端仍需分别关闭。

## 第一次登录和切换

1. 选择平台，点「官网与下载」安装客户端。回到工具点「刷新」。只检测常见安装位置，找不到时从系统菜单打开。
2. 输入“课堂”，也可以填账号邮箱，点「添加账号」。也可以展开「批量导入账号清单」，粘贴名单或选择两列的 UTF-8 CSV / TXT，每行填一项，例如 `TRAE,课堂`、`Codex,练习`。核对后点「导入清单」。同一平台重复记录会取消整批导入。邮箱仅供辨认，没有密码导入功能。
3. 有「按昵称启动（试用）」的客户端，点它再登录。换“个人”重复一次，切回“课堂”核对头像、套餐或模型。若两边是同一账户，请先在客户端退出并重新登录。已经运行的窗口请从任务栏切回。
4. 「独立官网窗口」使用 Chrome 或 Edge，每个昵称有单独的浏览器目录。只有官网提供登录时才能切换网页账号。网页和桌面端分别核对，换浏览器或登录过期后可能需要重新登录。

| 平台 | 在哪里操作 |
| --- | --- |
| TRAE、WorkBuddy、CodeBuddy、Qoder | 试用按昵称指定用户数据目录。TRAE 部分版本全局登录。CodeBuddy 也可能显示为 WorkBuddy Code，选 IDE 版。Qoder 在右上角头像登录。 |
| ZCode | 打开客户端，在设置中手动切换账号或模型提供商。 |
| DeepSeek Harness | 试用按昵称指定 Harness 和代理配置目录，在应用内确认模型配置。 |
| Codex 桌面版 | 点「桌面版安装」前往官方页面。已安装可点「打开 Codex 桌面版」，在应用内登录并选择工程。 |
| Codex CLI | 按下文按昵称登录，独立保存配置。不会自动更换桌面版账号。 |

独立目录能否分开登录取决于客户端版本、单实例行为和系统登录方式。状态每约 20 秒刷新。「启动进程运行中」仅指这次由工具启动的进程，转交原窗口或重开工具后可能不再跟踪。它不能证明登录成功。移除昵称前请先退出对应账号。移除只更新名单，原目录保留，重新添加会创建新的目录。

## 在游戏工程中使用 Codex CLI

1. 点「安装 CLI」，按官方步骤安装后重开工具。添加昵称，点「登录 CLI」，在授权页面确认账号。状态来自本机 CLI，不代表当前订阅或剩余额度。
2. 点「选择文件夹」选游戏工程根目录，例如包含 project.godot 的文件夹。也可直接粘贴完整路径。核对路径，再点对应昵称旁的「打开 CLI」，在终端用 /status 核对目录和用量。
3. 切换时点另一个昵称旁的「打开 CLI」，原终端仍属原账号。每次重开工具需重新选工程。

## 需要账号或充值时

**Codex 官方代充 / 成品号** 两种服务同价，Plus ¥180，Pro 5x ¥690，Pro 20x ¥1290。Visa 白卡，一卡一绑。质保一个月不掉订阅，带技术指导，长期购买可优惠。联系微信 **iwillexistence**（昵称 iwillwill）。这是授课方报价。

## 移除工具，保留下次使用的记录

先关闭工具页面，等约三分钟让服务退出。Windows 删除桌面上的 iwillwill AI 快捷方式和 `%LOCALAPPDATA%\iwillwillAI\iwillwill-AI.exe`。Mac 删除解压的 `iwillwill-AI.command`。这只移除程序，名单和各客户端配置仍保留在本机。如要换人用这台电脑，先在各个客户端、网页和 CLI 分别退出。

首版适配情况见上表。Windows 版已核对文件和内置程序，尚未完成 Windows 真机安装测试。
