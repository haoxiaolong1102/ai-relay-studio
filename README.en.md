# Heliu AI Relay Studio

[中文](README.md) · **English** · [Heliu · heliuai.com](https://heliuai.com/en?utm_source=github&utm_medium=readme&utm_campaign=ai_relay_studio) · [Desktop downloads](https://heliuai.com/en/toolkit/ai-relay-studio?utm_source=github&utm_medium=readme&utm_campaign=ai_relay_studio)

**Switch coding assistants halfway through a project.** AI Relay Studio puts the next task, recent changes and handoff notes together on your Mac. Review what the next assistant will see, then check what changed when you take the project back.

Built for individual developers and small teams using Codex, Claude Code, Antigravity, Doubao and DeepSeek. The source includes a SwiftUI desktop app, a menu bar shortcut and a command-line interface. The desktop controls are in Chinese.

## Choose how to install

| Goal | Where to start |
| --- | --- |
| Use a packaged build | Sign in to the [Heliu toolkit](https://heliuai.com/en/toolkit/ai-relay-studio?utm_source=github&utm_medium=readme&utm_campaign=ai_relay_studio) to download. Check the version and platform on that page, as the packages may differ from this source tree. |
| Inspect, modify or build the source | The desktop app in this repository targets macOS 13 or later. You need Git, `/usr/bin/python3` and the Swift compiler from Xcode Command Line Tools. |

The following instructions cover the source build. Review the [installer](install.sh) and [build script](menubar/build.sh) before running them.

```bash
git clone https://github.com/haoxiaolong1102/ai-relay-studio.git
cd ai-relay-studio
sh install.sh
open "$HOME/Applications/Relay.app"
```

The installer generates local configuration files, installs a Claude Code hook script and two skills, and builds the app if the Swift compiler is available. Keep the cloned directory in place. The app and scripts refer to its path. If you move it, run the installer again and check the project hooks.

## Try a small handoff

Suppose you are building a CSV export feature in Codex and want a second opinion on empty filenames.

1. **Add a project.** Click **添加工程** and choose a backed-up test project. The desktop app sets Codex as the primary assistant for newly imported projects.
2. **Write the next task.** Enter the example below in the task editor and click **保存任务 (STATE.md)**. This writes to `docs/STATE.md` in your project.
3. **Ask another assistant.** Pause edits in your original tool, check the selected conversation and click **一键带此对话去 DeepSeek**. Review the clipboard contents locally. Remove credentials, client information and any code you cannot share before pasting with `⌘ V`. Manual mode requires no API key in Relay Studio.
4. **Take the project back.** Review the response, inspect the file changes and run your tests. Click **收工 / 交回 Codex** and check the project status before starting another handoff.

```text
Done: The export button generates a CSV.
Question: Could an empty filename cause an existing file to be overwritten?
Scope: Suggest two edge cases and their expected outcomes. Do not edit code yet.
```

## Manual and automated workflows

| Tool | How it fits |
| --- | --- |
| Codex | Use it as your primary assistant, bring progress back from Gemini, or run the Codex CLI from a project with a different primary assistant. |
| Antigravity (Gemini) | Paste a handoff manually or configure the agy CLI to work in segments. |
| Doubao and DeepSeek | Paste into a chat manually. Automated edits require configuring the relevant provider's API. |
| Claude Code | Project hooks record handoffs and help restrict writes while another tool is working. The installer includes handoff and takeback skills. |

Before automating a task, review the executable paths, models, permissions and test commands in the [example configuration](config/projects.example.json). Adjust `config/projects.json` for your machine. Projects imported through the desktop app have an empty `test_cmd` by default. Third-party services may require separate accounts and charge for usage.

## Command-line reference

Run these commands from the repository root. Start by checking your project ID. Replace `demo` with the actual ID. The example project's path is a placeholder. Choose one target at a time and take the project back before handing it to another assistant.

```bash
/usr/bin/python3 bin/relay status
```

| Action | Command |
| --- | --- |
| Hand off manually to Doubao | `/usr/bin/python3 bin/relay open --project demo --tool doubao` |
| Hand off manually to DeepSeek | `/usr/bin/python3 bin/relay open --project demo --tool deepseek` |
| Hand off manually to Antigravity | `/usr/bin/python3 bin/relay open --project demo --tool antigravity` |
| Run Antigravity in the background | `/usr/bin/python3 bin/relay handoff --project demo --to antigravity` |
| Run Codex when another tool is primary | `/usr/bin/python3 bin/relay handoff --project demo --to codex` |
| Return to the primary assistant | `/usr/bin/python3 bin/relay takeback --project demo` |
| Run Relay Studio's tests | `/usr/bin/python3 -m unittest discover -s tests -q` |

## Project files, privacy and recovery

- **Import changes the project.** The app may initialize Git, update `.gitignore`, create `raw/` and a missing `docs/STATE.md`, and add Claude Code hooks if none are configured. If you have existing hooks or only use the CLI, review the `hooks` block in `config/claude-hooks.json` and merge it into the project's `.claude/settings.json` as needed.
- **Review what you share.** Handoff notes live in `docs/relay/BATON.md`. Git projects must ignore `docs/relay/`. A handoff can include local paths, file contents and excerpts from a selected conversation. Automated mode may send this material to an external service and modify files directly. Keep API keys in your local configuration private and inspect changes before committing.
- **Coordinate edits.** Relay Studio tracks which assistant has the project. Enabled, correctly configured Claude Code hooks can block certain writes, but other editors can still change files. Pause competing tools. Configured media directories may become read-only during a handoff.
- **Review changes before merging.** Relay Studio takes snapshots at handoff and takeback. The default snapshot directory is `~/ai-relay-snapshots`. With isolated Git commits enabled, takeback can save changes on a local `relay/<tool>/<timestamp>` branch. Pushing is off by default. An assistant can still edit the working tree, so keep separate backups of important files.

## Find a collaborator

Have a working prototype but need a designer or someone to edit a demo? Share what you have built and the specific help you need in the [Heliu community](https://heliuai.com/en/community?utm_source=github&utm_medium=readme&utm_campaign=ai_relay_studio). Remove private project details before posting.

## Support and license

If Relay Studio helped with a project, consider starring this repository. Optional tips are available through **打赏支持** in the app or the WeChat QR code below.

<p align="center">
  <img src="menubar/donate_qr.png" width="210" alt="Optional WeChat tip for Eason Xiaolong" />
</p>

Built on [fatrabbit29/ai-relay](https://github.com/fatrabbit29/ai-relay). Distributed under the [MIT License](LICENSE).
