# nvim-ai

基于 `~/.vimrc` 按键习惯重建的 Neovim 配置，目标是解决三件事：

1. **索引不再慢**：用 GNU GLOBAL 替代全树 ctags，支持跳定义和**查引用**，不依赖 LSP / CMake / `compile_commands.json`。
2. **多种智能体**：`agentic.nvim` + ACP 接 Claude Code / Codex / Gemini / OpenCode 等，`;i` 前缀；不改 `<C-\>` 等 vimrc 习惯。
3. **AI 能读代码**：`aicx` 把 gtags/rg 暴露成 MCP 工具，Claude Code / Codex 可以直接查定义、引用、符号、读文件、看 git diff。

## 部署

```sh
# 配置源
~/configurations/nvim-ai
# 部署位置(NVIM_APPNAME=nvim-ai)
~/.config/nvim-ai -> ~/configurations/nvim-ai
# 启动器
~/.local/bin/aivim
```

日常用 `aivim` 启动；旧的 `nvim` / LazyVim 配置完全不动，可随时对比。

旧配置备份：

- `~/.config/nvim.bak-20261113-142422`
- `~/configurations/nvim-lazyvim-deployed-20261113-142422.tar.gz`
- `~/configurations/nvim-lazyvim` git tag `pre-ai-20261113-142422`


## 新机器 / 新环境

> 完整依赖安装（Neovim、GNU GLOBAL、Node、Claude Code、Codex）请使用打包目录里的 `install.sh`（`~/tmp/nvim-ai-bundle-*/install.sh`）。本仓库的 `scripts/bootstrap.sh` 只适用于**已有这些依赖**的环境。


首次在新环境部署：

```sh
sh ~/configurations/nvim-ai/scripts/bootstrap.sh
```

脚本只做检查/安装，不删除文件：
- 检查 `nvim/python3/gtags/global/git/gcc/node/npm`
- 若 `tree-sitter` 不可用，用 cargo 编译 `0.22.6` 并软链到 `~/.local/bin` 和 Mason bin
- 安装 `claude-agent-acp`、`@agentclientprotocol/codex-acp`
- `Lazy! sync` 安装插件，nvim-treesitter 自动安装解析器
- 打印 MCP 配置命令和索引示例

新环境里的索引需要本地重建；`~/.cache/nvim-ai` 不会随配置复制。

## 设计原则

- **不从 LazyVim 继承按键/缩进/插件行为**：LazyVim 只提供核心插件集合，所有与 vimrc 冲突的默认项都在 `lua/config/` 和 `lua/plugins/` 里显式覆盖。
- **leader = `;`，localleader = `\`**：`;m` 保持 `%`；Agent 面板内部的 `\s`/`\m` 不会冲突。
- **kernel 风格**：`tabstop=8 / shiftwidth=8 / softtabstop=-1 / noexpandtab`，C/C++/Makefile 强制。
- **无 LSP 诊断**：clangd 关闭；高亮靠 treesitter，导航靠 gtags；ALE 默认不对 `kernel_platform/` 和 `vendor/` 自动跑。
- **不自动格式化**：`vim.g.autoformat = false`。
- **鼠标滚轮**：`mouse=a`，AI chat / quickfix / help 窗口可用滚轮；vimrc 原本是 `mouse=c`。
- **顶部 bufferline 极简**：只显示「序号 + 文件名」，无文件类型图标、诊断、修改点、关闭 `x`；序号与 `;1`…`;12` 一致。
- **索引不写源码树**：全部在 `~/.cache/nvim-ai/index/`。

## 目录结构

```
init.lua
lua/config/{lazy,options,keymaps,autocmds}.lua
lua/aivim/{workspace,index,blink}.lua
lua/plugins/{lazyvim,colorscheme,treesitter,editor,legacy,completion,lsp,ai}.lua
tools/aicx.py            # 通用索引器 + MCP server
scripts/check.lua        # 按键/选项审计
KEYMAPS.md
docs/mcp.md
```

## 索引

### 自动识别

打开文件时按路径向上找最近的工作区：

| 标记 | profile | 行为 |
|---|---|---|
| `kernel_platform/common` + `vendor/` | `qcom-kernel` | 合并 kernel + vendor 内核模块，默认 `arm64` |
| `Makefile(VERSION/PATCHLEVEL)` + `arch/` + `Kbuild` | `kernel` | 普通内核树，默认按 `arch/` 自动选架构 |
| `.repo/` | `qcom-kernel` / `android-platform` | 按文件路径分类 |
| `build/soong` 或 `Android.bp` | `android-platform` | 只收 C/C++，排除 prebuilts/out/test/proprietary |
| `.git` + `Makefile/CMakeLists.txt/compile_commands.json` | `generic-c` | 通用 C/C++ 工程 |

没有索引时**后台异步建库**，不阻塞编辑；建库写临时目录，成功后原子替换。查询期间可继续编辑。

建库期间 `<C-\>` / `<C-]>` 会先用 grep 找顶层定义兜底，并提示“索引建立中”；完成后自动切回 GLOBAL，不需要重启。

### 实测

| 工作区 | 文件数 | 建库 | 库大小 | 增量(无改动) |
|---|---:|---:|---:|---:|
| `wkl` qcom-kernel (arm64) | 61,306 | 49.7s | 1.8GB | 4.7s |
| `sys_comp` android-platform | 28,115 | 30.6s | 374MB | — |
| 合成小工程 | 3 | 0.01s | 48KB | 0.01s |

查询 `global -r` 约 3–20ms；`kzalloc` 在 wkl 上 16,000+ 处引用（含 vendor）。quickfix 单次最多 5000 条，超出会标记 `[truncated 5000]`。

### 命令

```
:IndexBuild [path]     自动识别并建/重建(force)
:IndexUpdate           立即增量
:IndexStatus           查看 root/profile/arch/文件数/库大小/时间
:IndexCancel           取消当前建库
:IndexClean [--all]    清理缓存
```

> 注意：`:IndexBuild /path/to/wkl` 会把整个 `wkl` 当成 android-platform（因为同一个 repo 里既有 kernel 又有 userspace）。要建内核库，传 `kernel_platform/common` 下的文件/目录，或在打开内核文件后直接用 `:IndexBuild`。正常打开文件时会自动按路径分类，不需要手动指定。

CLI：

```sh
python3 ~/configurations/nvim-ai/tools/aicx.py workspace detect --json <path>
python3 ~/configurations/nvim-ai/tools/aicx.py index build <path> --json
python3 ~/configurations/nvim-ai/tools/aicx.py index update <path> --profile qcom-kernel --arch arm64 --json
python3 ~/configurations/nvim-ai/tools/aicx.py index status <path> --json
python3 ~/configurations/nvim-ai/tools/aicx.py query refs <symbol> --path <file>
```

### 自定义工程

在工程根放 `.aivim-index.json`：

```json
{
  "profile": "qcom-kernel",
  "arch": "arm64",
  "include": ["kernel_platform/common", "vendor/qcom/opensource/*-kernel"],
  "exclude": ["**/out/**", "**/prebuilts/**", "**/wlan/**"],
  "extensions": [".c", ".h", ".S"]
}
```

## AI 智能体

默认 provider 是 Claude Code（`claude-agent-acp`），已安装：

- `claude-agent-acp` 0.106.0
- `@agentclientprotocol/codex-acp` 2.6.0
- 可选：`gemini`、`opencode-ai`

`agentic.nvim` 复用 CLI 已有登录/环境变量，不在配置里保存 API key。需要 API key 时，按对应 CLI 的方式设置环境变量即可。

### `;i` 键位

| 键 | 作用 |
|---|---|
| `;it` / `;ic` | 打开/切换 Agent 面板（默认 Claude） |
| `;iP` | 选择 provider（Claude / Codex / Gemini / OpenCode） |
| `;iR` | 新会话 |
| `;ir` | 恢复会话 |
| `;is` | 发送可视选区（visual） |
| `;ib` | 当前文件加入上下文 |
| `;ia` | 当前函数加入上下文（只带函数体） |
| `;ie` | 解释当前函数（自动提问，只带函数体） |
| `;iE` | 解析当前文件（自动提问，不塞整个文件） |
| `;ix` | 解释选中代码（visual，自动提问，>800 行会拦截） |
| `;id` | 当前 buffer 诊断加入上下文 |
| `;iS` | 停止生成 |
| `;i?` | AI 键位帮助 |

面板内：`\s` 切 provider，`\m` 切 model，`\l` 会话列表，`]c`/`[c` 跳 diff。

Agent 的 cwd 由 `aivim.workspace` 决定：在 `wkl` 内核里启动就是 `wkl` 根，不是 `mm/` 目录。

## MCP（AI 读代码）

`aicx mcp` 是一个本地 stdio MCP server，工具：

- `workspace_info`：当前工作区/索引状态
- `find_definition` / `find_references` / `find_symbol`
- `search_text` / `list_files`
- `read_file` / `git_diff`

已注册到 Claude Code 和 Codex；Codex 侧已写 `default_tools_approval_mode = "approve"`（只读工具自动批准），否则 `codex exec` 会被审批策略拦住。

```sh
claude mcp list
# aivim-gtags: python3 .../tools/aicx.py mcp - ✔ Connected

codex mcp list
# aivim-gtags ... enabled
```

详见 `docs/mcp.md`。

## 与 vimrc / 旧 LazyVim 的差异

| 项 | vimrc | nvim-ai |
|---|---|---|
| ctags 全树索引 | gutentags 每次重建，慢 | GNU GLOBAL 合并库，增量 4.7s |
| 查引用 | cscope（Neovim 已移除） | `<C-\>` 智能跳定义（1 个直接跳，多个列表）；`;gr` 查引用 |
| `<C-\>` | `g<C-]>` 定义列表 | **智能版：1 个直接跳，多个才列表** |
| `;gs` 符号 | cscope symbol | 定义 + 引用合并去重 |
| `;gt` 文本 | cscope text | grep/rg（不用 `global -g`，大库太慢） |
| `;gc/;gd/;ga` | cscope callers/callees/assign | grep 近似 / treesitter callees |
| ALE | 全文件跑 gcc | 内核/vendor 默认关闭，避免误报 |
| 系统剪贴板 `;y/;p` | 注释掉 | 保持不启用 |
| pastetoggle | `;sp` | `;sp` 映射 `:set invpaste` |
| 缩进 | 8/noexpandtab | 8/noexpandtab（强制） |

## 环境依赖与已处理的问题

- **GNU GLOBAL 6.6.4**：`gtags` / `global`。
- **Python 3.8**：`tools/aicx.py` 只用标准库。
- **Node 24 / npm**：ACP provider。
- **tree-sitter CLI**：Mason 下载的二进制需要 GLIBC 2.35+，本机不兼容；已用 Rust 1.75 编译 `tree-sitter 0.22.6` 并放到：
  - `~/.local/bin/tree-sitter`
  - `~/.local/share/nvim-ai/mason/bin/tree-sitter`
  - 解析器已安装到 `~/.local/share/nvim-ai/site/parser/`（c/cpp 等）。
- **没有 `rg` / `fd` 二进制**：本环境 `rg` 只是 zsh 函数；文本搜索自动回退到 `grep`（实际是 ugrep 7.8.4），文件列表回退到 `find`。
- **旧缓存**：`~/.cache/tags` 约 46GB（旧 LazyVim 配置留下），**未删除**；确认后可手动清理。新缓存独立在 `~/.cache/nvim-ai`。
- **codex-acp**：旧的 `@zed-industries/codex-acp` 需要 `libssl.so.3`，已换成纯 JS 的 `@agentclientprotocol/codex-acp`。

## 验收/自检

```sh
# 按键/选项审计(出现 MISSING 会返回非 0)
aivim --headless "+luafile ~/configurations/nvim-ai/scripts/check.lua" +qa

# 工作区检测
python3 ~/configurations/nvim-ai/tools/aicx.py workspace detect --json <path> --profile qcom-kernel --arch arm64

# agent 健康检查
aivim "+checkhealth agentic"

# MCP
claude mcp list
```

## 启动

```sh
aivim                 # 空启动
aivim path/to/file.c  # 打开文件,自动检测/建索引
```

如需让日常 `nvim` 也使用这套配置，确认稳定后把 `~/.config/nvim` 指向本配置（替换前保留旧备份）。
