# 构想台 Codex 归档 Skill

把 Codex 当前轮的问题、完整回复和指定图片保存到构想台，生成私密笔记并保留 Markdown 格式。支持按需保存，也可以在授权后默认归档每轮问答。

归档依赖可访问的构想台 MCP 服务和有效的 API 密钥。Skill 自带 MCP 客户端，配置好密钥即可直接连接线上服务。只有希望 Codex 直接调用构想台 MCP 工具时，才需要在 Codex 的 `config.toml` 中注册该服务。

## 1. 安装 Skill

使用 macOS 和 Python 3.9 或更新版本。通过 Skills CLI 安装需要 Node.js 22.20 或更新版本。

```sh
npx skills add qujsh/demand-workbench-skills --skill demand-workbench-archive -a codex -g
```

也可以下载 ZIP，解压后将 `demand-workbench-archive` 目录放到 `~/.codex/skills/`。安装后重开 Codex。 [下载 ZIP](https://github.com/qujsh/demand-workbench-skills/releases/latest)

## 2. 配置钥匙串并检查连接

在构想台的「API 密钥与 MCP」页面创建 API 密钥，勾选 `notes:create` 和 `notes:upload`。在要归档的项目目录打开 macOS 终端，依次执行以下命令。若安装器显示了其他目录，将第一行改成实际的 `archive.py` 路径。

```sh
archive_script="$HOME/.codex/skills/demand-workbench-archive/scripts/archive.py"
python3 "$archive_script" set-key
python3 "$archive_script" enable --url https://api.freeligo.com/mcp
python3 "$archive_script" check --force
```

运行 `set-key` 时，在终端的隐藏输入提示里粘贴刚创建的 API 密钥。脚本优先读 `DEMAND_WORKBENCH_API_KEY`，变量缺失时从钥匙串读取。

看到 `ready=true` 后，可以试着保存一轮问答。`check --force` 只检查连接及工具可用性。

## 3. 在 Codex 中使用

- **保存当前轮**。发送「使用 $demand-workbench-archive 保存本轮问答及附件」。
- **默认归档每轮**。发送「我授权默认将每轮问题、完整最终回复和指定图片保存到我的构想台。请按 Skill 的 setup.md 添加全局指令」，然后新开聊天。
- **暂停归档**。告诉 Codex「暂停构想台归档」，或执行下面的命令。恢复时重新执行上面的 `enable` 命令。

```sh
python3 "$HOME/.codex/skills/demand-workbench-archive/scripts/archive.py" disable
```

服务暂时不可用时会跳过当轮。可在目标项目执行 `check --force` 重新检查。
