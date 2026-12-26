# 记录提高Windows 电脑生存力

### 安装 scoop

**类似 mac brew**

[Scoop 镜像](https://help.mirror.nju.edu.cn/scoop/)

```powershell
$SCOOP_ROOT = "E:\applications\scoop"
$SCOOP_USER = "$SCOOP_ROOT"
[Environment]::SetEnvironmentVariable('SCOOP', $SCOOP_USER, 'User')
$env:SCOOP = $SCOOP_USER

Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
irm get.scoop.sh | iex

scoop config SCOOP_REPO "https://mirror.nju.edu.cn/git/scoop/scoop.git"
scoop bucket rm main
scoop bucket add main "https://mirror.nju.edu.cn/git/scoop/main.git"

scoop bucket add extras "https://mirror.nju.edu.cn/git/scoop/extras.git"
scoop bucket add versions "https://mirror.nju.edu.cn/git/scoop/versions.git"
scoop bucket add java "https://mirror.nju.edu.cn/git/scoop/java.git"
scoop bucket add nerd-fonts "https://mirror.nju.edu.cn/git/scoop/scoop-nerd-fonts.git"
```



### 配置 Windows Terminal

```powershell
# 下载 Windows Terminal，类似 iterm2
winget install --id Microsoft.WindowsTerminal -e

# 查看 Windows Terminal 版本
Get-AppxPackage Microsoft.WindowsTerminal | Select-Object Name, Version

# 安装 power shell 7
winget install --id Microsoft.PowerShell --source winget

# 查看版本
$PSVersionTable.PSVersion
```

打开 Windows Terminal → 设置 → 启动 → **默认终端应用程序** → 选 Windows Terminal。

![image-20261226160536441](./image/image-20261226160536441.png)



#### 美化 Windows Terminal

```powershell
scoop install oh-my-posh
scoop install JetBrainsMono-NF
```

#### 修改 Windows Terminal 默认配置

```json
{
    "profiles": {
        "defaults": {
            "colorScheme": "One Half Dark",
            "font": {
                "face": "JetBrainsMono Nerd Font",
                "size": 12
            },
            "opacity": 88,
            "useAcrylic": true
        }
    }
}
```

#### 配置oh-my-posh

打开 `oh-my-posh` 配置文件

```powershell
code $PROFILE
```



fnm 请查看安装

```json
fnm env --use-on-cd --shell powershell | Out-String | Invoke-Expression
# Oh My Posh 自定义jandedobbeleer
oh-my-posh init pwsh --config "E:\applications\myconfig\jandedobbeleer.omp.json" | Invoke-Expression
# Oh My Posh 默认主题 jandedobbeleer
# oh-my-posh init pwsh --config "$env:POSH_THEMES_PATH\jandedobbeleer.omp.json" | Invoke-Expression
# PSReadLine 增强
Set-PSReadLineOption -PredictionSource History
Set-PSReadLineOption -PredictionViewStyle ListView
Set-PSReadLineOption -EditMode Windows
Set-PSReadLineOption -HistorySaveStyle SaveIncrementally
Set-PSReadLineOption -MaximumHistoryCount 4096
# F2 切换内联/列表预测
Set-PSReadLineKeyHandler -Key F2 -Function SwitchPredictionView
# Ctrl+方向键 按词移动
Set-PSReadLineKeyHandler -Key Ctrl+LeftArrow  -Function BackwardWord
Set-PSReadLineKeyHandler -Key Ctrl+RightArrow -Function ForwardWord
```

[我的 jandedobbeleer.omp.json](./config/ jandedobbeleer.omp.json)

#### 配置 vscode 启用 PowerShell 7

**settings.json**

```json
{
    "terminal.integrated.profiles.windows": {
    "PowerShell 7": {
      "path": "pwsh.exe",
      "icon": "terminal-powershell"
    },
    "Windows PowerShell": {
      "path": "powershell.exe"
    },
    "Command Prompt": {
      "path": "cmd.exe"
    }
  },
  "terminal.integrated.defaultProfile.windows": "PowerShell 7",
  "terminal.integrated.fontFamily": "JetBrainsMono Nerd Font",
  "terminal.integrated.fontSize": 14
}
```



### fnm

```
$fnmDir = "E:\applications\fnm"
[Environment]::SetEnvironmentVariable("FNM_DIR", $fnmDir, "User")
$env:FNM_DIR = $fnmDir

scoop install fnm

npm config set cache "E:\applications\npm-cache"
corepack enable
```

### uv

```
$uvCache = "E:\applications\uv-cache"
[Environment]::SetEnvironmentVariable("UV_CACHE_DIR", $uvCache, "User")
$env:UV_CACHE_DIR = $uvCache

scoop install uv
```



### 