# iwillwill AI 工具

刚开始上课，选老师带你用的那一款就够了。工具帮你找到官方下载入口，按昵称或邮箱整理多个账号。名单保存在本机，第一次仍要在官方应用或网页登录。请勿填写密码、密钥或登录文件。

**[下载 Windows 64 位安装包](https://github.com/iwillwill-ALLWILL/iwillwill-ai-tools/releases/latest/download/iwillwill-Setup-x64.exe)**　[Windows 免安装](https://github.com/iwillwill-ALLWILL/iwillwill-ai-tools/releases/latest/download/iwillwill-Windows-x64.zip)　[Mac 苹果芯片](https://github.com/iwillwill-ALLWILL/iwillwill-ai-tools/releases/latest/download/iwillwill-macOS-arm64.zip)　[Mac Intel](https://github.com/iwillwill-ALLWILL/iwillwill-ai-tools/releases/latest/download/iwillwill-macOS-amd64.zip)

**0.3.0** 可以把同一份游戏工程交给 TRAE 国内版和 Codex。重开后会记住工程、上次选的平台和明暗模式。只用一个号就直接用上面的入口，不用添加昵称。

## 安装

- Windows 10 / 11 x64 选 **iwillwill-Setup-x64.exe**，双击安装。程序安装到当前用户的 %LOCALAPPDATA%\iwillwillAI，创建桌面快捷方式并在默认浏览器打开。也可完整解压 Windows ZIP，双击 Install.cmd 安装或直接运行 iwillwill-AI.exe。
- Mac 点苹果菜单 → 关于本机。芯片是 Apple M 系列选 iwillwill-macOS-arm64.zip，处理器是 Intel 选 iwillwill-macOS-amd64.zip。解压到固定位置，双击 iwillwill-AI.command，使用期间保留终端窗口。
- 安装包未签名，系统可能提示或阻止启动。每次只运行一份，关闭页面约三分钟后本地服务自动退出。更新前请先关闭旧版，已打开的客户端、网页和终端仍需分别关闭。

## 第一次打开

上方点老师指定的平台。选「官网与下载」，Codex 选「桌面版安装」。装好以后点「刷新」。看到「打开客户端」或「打开 Codex 桌面版」就点它，也可以从系统菜单启动。在客户端按提示登录，核对头像里的账号。DeepSeek Harness 还要看模型是否已配置。只用一个账号，可以跳过名单。

手里已有工程，点「选择文件夹」，选解压后的工程文件夹。检查输入框里的完整路径和下面的文件名，例如 Godot 工程会显示 project.godot。点「复制工程路径」，在客户端选择打开文件夹。Windows 可把路径粘到地址栏按回车，Mac 在选择框按 Command + Shift + G 粘贴路径按回车，再确认打开。确认左侧文件和路径与自己那份相符。识别不到时，检查有没有多选一层外面的文件夹。没有本地工程就跳过。

- **TRAE 国内版**。点「用 TRAE 打开工程」，核对左侧的工程文件和头像。电脑同时装了国际版时，这个入口仍找国内版。
- **Codex 桌面版**。点「用 Codex 桌面版打开工程」。部分 Windows 开始菜单里显示为 ChatGPT。按钮没出现或目录不对时，复制路径，在应用内「添加项目」。Mac 需同时装有桌面版和 CLI 才有工程按钮。
- **先核对再修改**。在 Codex 页点「复制核对指令」，粘贴到新对话发送。看回复中的实际工作目录和文件清单，确认项目选对了再开始。

## 多个账号怎么切换

1. 选平台，先给每个账号取个自己认得的昵称。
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

独立目录能否分开登录取决于客户端版本、单实例行为和系统登录方式。页面在前台时，当前平台的进程或 CLI 登录状态约每 20 秒检查一次。切回页面会重新检查，也可点「刷新」。「启动进程运行中」仅指这次由工具启动的进程，转交原窗口或重开工具后可能不再跟踪。它不能证明登录成功。想改昵称点「改名」，仍沿用原目录。移除昵称前请先退出对应账号。移除只更新名单，原目录保留，重新添加会创建新的目录。

## 在游戏工程中使用 Codex CLI

1. 已经用过 CLI 就点「用常用 CLI 打开工程」。首次登录点「登录常用 CLI」。若找不到命令行，点「安装 CLI」，按官方步骤安装后重开工具。想用其他账号就添加昵称，点对应的「登录 CLI」。
2. 「已保存登录记录」只说明本机存过登录。点该账号旁的「检查登录」，工具通过官方 CLI 联网读取 ChatGPT 额度，不发对话。若登录失效，点对应的登录按钮重新登录后再查。查询失败先核对网络和 CLI 版本。登录有效也可能已用完额度。
3. 点「选择文件夹」选游戏工程根目录，例如包含 project.godot 的文件夹。也可直接粘贴完整路径。核对路径，再点对应昵称旁的「打开 CLI」，在终端用 /status 核对目录和用量。
4. 切换时点另一个昵称旁的「打开 CLI」，原终端仍属原账号。重新打开工具后核对恢复的工程路径。

## 需要账号或充值时

**Codex 官方代充 / 成品号** 两种服务同价，Plus ¥180，Pro 5x ¥690，Pro 20x ¥1290。Visa 白卡，一卡一绑。质保一个月不掉订阅，带技术指导，长期购买可优惠。展开「Codex 代充与成品号报价」点「复制微信」。联系微信 **iwillexistence**（昵称 iwillwill）。这是授课方报价。

## 移除工具，保留下次使用的记录

先关闭工具页面，等约三分钟让服务退出。Windows 删除桌面上的 iwillwill AI 快捷方式和 `%LOCALAPPDATA%\iwillwillAI\iwillwill-AI.exe`。Mac 删除解压的 `iwillwill-AI.command`。这只移除程序，名单和各客户端配置仍保留在本机。如要换人用这台电脑，先在各个客户端、网页和 CLI 分别退出。
