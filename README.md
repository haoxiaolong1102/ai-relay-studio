# 合流 AI 接力台 · AI Relay Studio

**中文** · [English](README.en.md) · [合流官网 heliuai.com](https://heliuai.com/?utm_source=github&utm_medium=readme&utm_campaign=ai_relay_studio) · [查看桌面安装包](https://heliuai.com/toolkit/ai-relay-studio?utm_source=github&utm_medium=readme&utm_campaign=ai_relay_studio)

**项目写到一半，换个 AI 接着做。** 在 Mac 上把下一步任务、文件变更和交接记录整理到一起。换工具时，先看一眼要交出去的内容。回来时，检查这一轮实际改了什么。

适合在 Codex、Claude Code、Antigravity、豆包和 DeepSeek 之间切换的独立开发者与小团队。接力台提供 SwiftUI 桌面窗口、菜单栏入口和命令行。

## 选择安装方式

| 你想怎么用 | 从这里开始 |
| --- | --- |
| 直接安装 | [合流工具台下载页](https://heliuai.com/toolkit/ai-relay-studio?utm_source=github&utm_medium=readme&utm_campaign=ai_relay_studio)提供网站版安装包，下载需登录。版本与适用系统以该页为准。 |
| 查看、修改或自行构建源码 | 本仓库的桌面构建面向 macOS 13 及以上。准备好 Git、`/usr/bin/python3` 和 Xcode Command Line Tools 中的 Swift 编译器。 |

以下操作针对仓库源码。安装前可以先读 [安装脚本](install.sh) 和 [构建脚本](menubar/build.sh)。

```bash
git clone https://github.com/haoxiaolong1102/ai-relay-studio.git
cd ai-relay-studio
sh install.sh
open "$HOME/Applications/Relay.app"
```

脚本会生成本地配置、安装 Claude Code 的接力脚本和两个技能，并在 Swift 编译器可用时构建桌面应用。请保留克隆目录，应用和脚本会引用它的路径。需要迁移时，在新位置重新运行安装脚本并检查项目钩子。

## 第一次接力，先试一个小任务

假设你在用 Codex 做导出功能，想请另一个工具检查空文件名的处理。

1. **添加工程。** 点击「添加工程」，先选一个有备份的测试项目。桌面版新导入的工程默认由 Codex 接手。
2. **写好下一步。** 在任务区输入下面这段话，点击「保存任务 (STATE.md)」。它会写入工程的 `docs/STATE.md`。
3. **把问题交出去。** 停止原工具的写入，核对选中的对话，点「一键带此对话去 DeepSeek」。在发送前检查剪贴板内容，确认没有密钥、客户资料或不应分享的代码，再用 `⌘ V` 粘贴。手动模式无需给接力台配置 API 密钥。
4. **收工。** 检查对方的建议和实际文件差异，运行测试，点击「收工 / 交回 Codex」。确认接力状态后再开始下一轮。

```text
已完成：导出按钮能生成 CSV。
待确认：文件名为空时，是否会覆盖已有文件？
本轮范围：先列出两个边界用例和预期结果，暂不改代码。
```

## 手动与自动模式

| 工具 | 使用方式 |
| --- | --- |
| Codex | 可作为主力工具。也可以从 Gemini 带回进展，或在其他工具为主力时通过 Codex CLI 自动执行。 |
| Antigravity（Gemini） | 手动带入任务，或配置 agy 命令行工具后分段执行。 |
| 豆包工作台、DeepSeek | 手动复制到对话窗口。自动修改工程文件需要另行配置对应的 API。 |
| Claude Code | 通过项目钩子记录交接、限制非持棒期间的写入。安装脚本还会提供交出和收回技能。 |

自动执行前，请核对 [示例配置](config/projects.example.json) 中的可执行文件路径、模型、权限和测试命令，并按本机环境填写 `config/projects.json`。桌面导入的工程默认没有测试命令，可设置 `test_cmd`。使用第三方工具可能需要独立账号，也可能产生费用。

## 命令行速查

在仓库根目录运行。先查看工程代号。下表中的 `demo` 需要换成自己的代号，配置样例中的工程路径只是占位符。一次选一个目标，收回后再交给下一个工具。

```bash
/usr/bin/python3 bin/relay status
```

| 操作 | 命令 |
| --- | --- |
| 手动交给豆包 | `/usr/bin/python3 bin/relay open --project demo --tool doubao` |
| 手动交给 DeepSeek | `/usr/bin/python3 bin/relay open --project demo --tool deepseek` |
| 手动交给 Antigravity | `/usr/bin/python3 bin/relay open --project demo --tool antigravity` |
| 后台交给 Antigravity | `/usr/bin/python3 bin/relay handoff --project demo --to antigravity` |
| 后台交给 Codex（当前主力需为其他工具） | `/usr/bin/python3 bin/relay handoff --project demo --to codex` |
| 交回当前工程的主力工具 | `/usr/bin/python3 bin/relay takeback --project demo` |
| 运行接力台自身测试 | `/usr/bin/python3 -m unittest discover -s tests -q` |

## 文件、隐私与恢复

- **导入会写入工程。** 应用会尝试初始化 Git、补充 `.gitignore`、创建 `raw/` 和缺失的 `docs/STATE.md`，并在项目尚无钩子时尝试添加 Claude Code 配置。若已有钩子，或只用命令行，请检查并按需手动合并 `config/claude-hooks.json` 的 `hooks` 到项目的 `.claude/settings.json`。
- **交接有范围。** `docs/relay/BATON.md` 保存交接信息。Git 工程需忽略 `docs/relay/`。交接内容可能包含本机路径、文件内容和所选对话片段。自动模式可能将这些内容发送给外部服务并直接修改文件。保管好本地配置中的密钥，提交前检查差异。
- **写入保护有边界。** 接力台记录谁在操作。启用且正确配置的 Claude Code 钩子可以拦截部分写入，但无法拦住所有编辑器。请先暂停其他工具。接力过程中配置的素材目录可能被设为只读。
- **先检查，再合并。** 交出和收回时会拍摄快照。默认快照位置为 `~/ai-relay-snapshots`。启用 Git 隔离提交后，收回时可将改动保存到本地 `relay/<工具>/<时间>` 分支，默认不推送。接手工具仍可直接改动工作区，重要文件请另外备份。

## 找人一起完成下一步

一个人能把功能写出来，发布时还缺设计或演示视频？到 [合流社群](https://heliuai.com/community?utm_source=github&utm_medium=readme&utm_campaign=ai_relay_studio) 说说你已经完成了什么、希望谁来帮哪一步。分享前记得删去项目里的私密信息。

## 支持与许可

如果这个项目帮到了你，欢迎点亮 Star，或通过应用内「打赏支持」和下方微信二维码自愿赞赏。

<p align="center">
  <img src="menubar/donate_qr.png" width="210" alt="微信赞赏支持 Eason晓龙" />
</p>

基于 [fatrabbit29/ai-relay](https://github.com/fatrabbit29/ai-relay) 开发。采用 [MIT 许可证](LICENSE)。
