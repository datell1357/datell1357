<p align="center">
  <img src="./assets/minicode.webp" width="100%" alt="MiniCode · 미니코드">
</p>

<p align="center">
  <strong>I build desktop tools for developers and creators, and the occasional game.</strong><br>
  코드를 짜고 영상을 만들 때, 창을 오가는 수고를 줄여주는 앱을 만듭니다.
</p>

<p align="center">
  <a href="https://minicode.co.kr/">Website</a> &nbsp; · &nbsp;
  <a href="#github-activity">Activity</a> &nbsp; · &nbsp;
  <a href="#code-tour">Code tour</a> &nbsp; · &nbsp;
  <a href="https://www.threads.com/@mini_yeoreum">Threads</a>
</p>

<table>
<tr>
<td width="50%" align="center" valign="top">
  <a href="https://github.com/datell1357/AI-Usage-for-Windows"><img src="./assets/meter.webp" width="76" alt=""><br><strong>AI Usage</strong></a><br>
  <sub>Windows · Tauri + Rust</sub>
  <p>Check your session and weekly usage for Claude and Codex right in the system tray.</p>
  <a href="https://github.com/datell1357/AI-Usage-for-Windows/releases/latest">Download</a> &nbsp; · &nbsp; <a href="https://github.com/datell1357/AI-Usage-for-Windows#supported-providers">Providers</a>
</td>
<td width="50%" align="center" valign="top">
  <a href="https://github.com/datell1357/Diskette-Dungeon"><img src="./assets/diskette.webp" width="76" alt=""><br><strong>Diskette Dungeon</strong></a><br>
  <sub>Windows + macOS · C</sub>
  <p>A roguelike on a corrupted floppy disk. The brighter you glow, the harder you hit and the slower you move.</p>
  <a href="https://github.com/datell1357/Diskette-Dungeon/releases/latest">Download</a> &nbsp; · &nbsp; <a href="https://github.com/datell1357/Diskette-Dungeon#조작">Controls</a>
</td>
</tr>
<tr>
<td width="50%" align="center" valign="top">
  <a href="https://github.com/datell1357/DiscordTranslator"><img src="./assets/chat.webp" width="76" alt=""><br><strong>Discord Translator</strong></a><br>
  <sub>macOS · Swift · Apple silicon</sub>
  <p>Read translations just below the original Discord messages, all processed on your Mac.</p>
  <a href="https://github.com/datell1357/DiscordTranslator/releases/latest">Download</a> &nbsp; · &nbsp; <a href="https://github.com/datell1357/DiscordTranslator#사용법">Guide</a>
</td>
<td width="50%" align="center" valign="top">
  <a href="https://github.com/datell1357/zcre-supporter"><img src="./assets/bell.webp" width="76" alt=""><br><strong>ZCRE Supporter</strong></a><br>
  <sub>macOS · Swift · Intel + Apple silicon</sub>
  <p>Track credits in the menu bar and get notified when a ZCRE job finishes or fails.</p>
  <a href="https://github.com/datell1357/zcre-supporter/releases/latest">Download</a> &nbsp; · &nbsp; <a href="https://github.com/datell1357/zcre-supporter#튜토리얼">Demo</a>
</td>
</tr>
</table>

## GitHub activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile-summary-card-output/github_dark/3-stats.svg">
    <img width="400" src="./profile-summary-card-output/github/3-stats.svg" alt="All-time GitHub commit count, stars, pull requests, issues and repositories contributed to">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile-summary-card-output/github_dark/2-most-commit-language.svg">
    <img width="400" src="./profile-summary-card-output/github/2-most-commit-language.svg" alt="Top languages by commit count, grouped by each repository's primary language">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile-summary-card-output/github_dark/0-profile-details.svg">
    <img width="812" src="./profile-summary-card-output/github/0-profile-details.svg" alt="Lifetime contributions and a graph of GitHub activity over the last year">
  </picture>
</p>

<sub><a href="https://github.com/datell1357/datell1357/actions/workflows/profile-summary.yml">Updated daily</a> · Commits count toward total contributions. Languages follow each repository’s primary language.</sub>

<details>
<summary>Languages by repository &amp; commit times (KST)</summary>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile-summary-card-output/github_dark/1-repos-per-language.svg">
    <img width="400" src="./profile-summary-card-output/github/1-repos-per-language.svg" alt="Top primary languages across owned, non-fork repositories">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile-summary-card-output/github_dark/4-productive-time.svg">
    <img width="400" src="./profile-summary-card-output/github/4-productive-time.svg" alt="Commit distribution by hour in Korea Standard Time">
  </picture>
</p>

</details>

## Code tour

| How it works | Source | Tests |
| :--- | :--- | :--- |
| Read usage data from a provider | [Codex plugin](https://github.com/datell1357/AI-Usage-for-Windows/blob/main/plugins/codex/plugin.js) | [Plugin](https://github.com/datell1357/AI-Usage-for-Windows/blob/main/plugins/codex/plugin.test.js) |
| Check the game build against its size budget | [Size check](https://github.com/datell1357/Diskette-Dungeon/blob/main/tools/validate_size_baseline.py) | [Validation](https://github.com/datell1357/Diskette-Dungeon/blob/main/tools/test_validation_tools.py) |
| Handle a translation failure in Discord | [Sessions](https://github.com/datell1357/DiscordTranslator/blob/main/Sources/main.swift) | [Recovery](https://github.com/datell1357/DiscordTranslator/blob/main/test/run-resilience.mjs) |
| Notify once, even across repeated polls | [Job monitor](https://github.com/datell1357/zcre-supporter/blob/main/Sources/ZCRECore/Monitor.swift) | [Alerts](https://github.com/datell1357/zcre-supporter/blob/main/Tests/ZCRECoreTests/MonitorTests.swift) |

**Missing a provider in AI Usage?** [Request one](https://github.com/datell1357/AI-Usage-for-Windows/issues/new?template=new_provider.yml) or use the [plugin API](https://github.com/datell1357/AI-Usage-for-Windows/blob/main/docs/plugins/api.md) to build it.

**Report a bug** · [AI Usage](https://github.com/datell1357/AI-Usage-for-Windows/issues) · [Diskette Dungeon](https://github.com/datell1357/Diskette-Dungeon/issues) · [Discord Translator](https://github.com/datell1357/DiscordTranslator/issues) · [ZCRE Supporter](https://github.com/datell1357/zcre-supporter/issues)

<sub>Include your OS, app version and steps to reproduce. 한국어로도 편하게 남겨주세요.</sub>
