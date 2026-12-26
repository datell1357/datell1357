<p align="center">
  <img src="./assets/minicode.webp" width="100%" alt="MiniCode · 미니코드">
</p>

<p align="center">
  <strong>I build desktop tools for developers and creators.</strong><br>
  코드를 짜고 영상을 만들 때, 창을 오가는 수고를 줄여주는 앱을 만듭니다.
</p>

<p align="center">
  <a href="https://minicode.co.kr/">Website</a> &nbsp; · &nbsp;
  <a href="#code-tour">Code tour</a> &nbsp; · &nbsp;
  <a href="#contribute">Contribute</a> &nbsp; · &nbsp;
  <a href="https://www.threads.com/@mini_yeoreum">Threads</a>
</p>

<table>
<tr>
<td width="50%" align="center" valign="top">
  <a href="https://github.com/datell1357/LazyCopy"><img src="./assets/camera.webp" width="76" alt=""><br><strong>LazyCopy</strong></a><br>
  <sub>Windows · JavaScript + PowerShell</sub>
  <p>Press <kbd>Shift</kbd> + <kbd>Space</kbd> to paste a screenshot of the active window into Codex.</p>
  <a href="https://github.com/datell1357/LazyCopy#install-from-codex-desktop">Install</a> &nbsp; · &nbsp; <a href="https://github.com/datell1357/LazyCopy#commands">Commands</a>
</td>
<td width="50%" align="center" valign="top">
  <a href="https://github.com/datell1357/AI-Usage-for-Windows"><img src="./assets/meter.webp" width="76" alt=""><br><strong>AI Usage</strong></a><br>
  <sub>Windows · Tauri + Rust</sub>
  <p>Check your session and weekly usage for Claude and Codex right in the system tray.</p>
  <a href="https://github.com/datell1357/AI-Usage-for-Windows/releases/latest">Download</a> &nbsp; · &nbsp; <a href="https://github.com/datell1357/AI-Usage-for-Windows#supported-providers">Providers</a>
</td>
</tr>
<tr>
<td width="50%" align="center" valign="top">
  <a href="https://github.com/datell1357/DiscordTranslator"><img src="./assets/chat.webp" width="76" alt=""><br><strong>Discord Translator</strong></a><br>
  <sub>macOS 26+ · Swift · Apple silicon</sub>
  <p>Read translations just below the original Discord messages, all processed on your Mac.</p>
  <a href="https://github.com/datell1357/DiscordTranslator/releases/latest">Download</a> &nbsp; · &nbsp; <a href="https://github.com/datell1357/DiscordTranslator#사용법">Guide</a>
</td>
<td width="50%" align="center" valign="top">
  <a href="https://github.com/datell1357/zcre-supporter"><img src="./assets/bell.webp" width="76" alt=""><br><strong>ZCRE Supporter</strong></a><br>
  <sub>macOS 14+ · Swift</sub>
  <p>Track credits in the menu bar and get notified when a ZCRE job finishes or fails.</p>
  <a href="https://github.com/datell1357/zcre-supporter/releases/latest">Download</a> &nbsp; · &nbsp; <a href="https://github.com/datell1357/zcre-supporter#튜토리얼">Demo</a>
</td>
</tr>
</table>

## Code tour

| How it works | Source | Tests |
| :--- | :--- | :--- |
| Capture a window and paste it into Codex | [AppShot](https://github.com/datell1357/LazyCopy/blob/main/scripts/windows-appshot-fast.ps1) | [Capture](https://github.com/datell1357/LazyCopy/blob/main/test/capture.test.js) |
| Read usage data from a provider | [Codex plugin](https://github.com/datell1357/AI-Usage-for-Windows/blob/main/plugins/codex/plugin.js) | [Plugin](https://github.com/datell1357/AI-Usage-for-Windows/blob/main/plugins/codex/plugin.test.js) |
| Handle a translation failure in Discord | [Sessions](https://github.com/datell1357/DiscordTranslator/blob/main/Sources/main.swift) | [Recovery](https://github.com/datell1357/DiscordTranslator/blob/main/test/run-resilience.mjs) |
| Notify once, even across repeated polls | [Job monitor](https://github.com/datell1357/zcre-supporter/blob/main/Sources/ZCRECore/Monitor.swift) | [Alerts](https://github.com/datell1357/zcre-supporter/blob/main/Tests/ZCRECoreTests/MonitorTests.swift) |

## Contribute

**Missing a provider in AI Usage?** [Request one](https://github.com/datell1357/AI-Usage-for-Windows/issues/new?template=new_provider.yml) or use the [plugin API](https://github.com/datell1357/AI-Usage-for-Windows/blob/main/docs/plugins/api.md) to build it.

**Found a bug?** Pick the app below and include your OS, app version and the shortest steps that reproduce it. 한국어로도 편하게 남겨주세요.

[LazyCopy](https://github.com/datell1357/LazyCopy/issues) · [AI Usage](https://github.com/datell1357/AI-Usage-for-Windows/issues) · [Discord Translator](https://github.com/datell1357/DiscordTranslator/issues) · [ZCRE Supporter](https://github.com/datell1357/zcre-supporter/issues)

---

**After hours** &nbsp; [Diskette Dungeon](https://github.com/datell1357/Diskette-Dungeon) · A roguelike written in C. You're the last intact piece of data on a corrupted floppy disk. The brighter you glow, the harder you hit and the slower you move.
