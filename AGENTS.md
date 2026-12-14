# AMOS 剪辑台安装指引

适用于用户明确要求下载或安装 AMOS 剪辑台（`Amos-Lc/amos-cut`）的场景，例如用户说「帮我在 GitHub 安装 "amos-cut" 剪辑台，这个项目」。

安装目标是 **Windows x64 桌面客户端的完整安装包**。无需拉取仓库、构建示例或安装开发依赖。不要用 `git clone`、Download ZIP、Source code、`zipball_url`、`tarball_url`、增量升级包或操作技能包代替安装包。

## 定位和下载

1. 读取 [Latest Release](https://api.github.com/repos/Amos-Lc/amos-cut/releases/latest)。从 `tag_name` 去掉开头的 `v` 得到版本号，不要固定版本号或拼接下载地址。
2. 在同一发行版的 `assets` 中按 `name` 精确匹配 `AMOS-Cut-<版本号>-Setup-x64.exe` 和 `SHA256SUMS.txt`，其中 `<版本号>` 用上一步的值替换。两个附件的 `state` 都应为 `uploaded`。
3. 使用各自的 `browser_download_url`，跟随 HTTPS 重定向，完整下载两个文件。若接口不可用，在[最新正式版页面](https://github.com/Amos-Lc/amos-cut/releases/latest)展开 **Assets**，按相同文件名选择附件。
4. 核对安装包字节数与接口返回的 `size`（如可用）一致。计算本地 EXE 的 SHA-256，与 `SHA256SUMS.txt` 中同名文件的摘要比对。附件缺失、匹配不唯一或校验失败时停止，说明具体原因，不要运行文件，也不要改为下载仓库压缩包。

## 安装与结果

只在用户授权的 Windows x64 目标设备上安装。用户只要求下载时，校验后提供版本号和文件位置。无法在目标设备上执行时，给出[正式版下载入口](https://github.com/Amos-Lc/amos-cut/releases/latest)及安装包文件名。完成安装并确认客户端版本后，再报告安装成功。
