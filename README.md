<p align="center">
  <img src="./assets/icon.svg" width="88" height="88" alt="Zen Tab Snooze logo" />
</p>

<h1 align="center">Zen Tab Snooze</h1>

<p align="center">
  <strong>Snooze tabs in Zen Browser.</strong><br />
  Hide a tab for a while and get it back later, right where it was.
</p>

<div align="center">
    <a href="https://zen-browser.app/">
        <img width="240" alt="Made for Zen Browser Badge" src="https://raw.githubusercontent.com/heyitszenithyt/zen-browser-badges/fb14dcd72694b7176d141c774629df76af87514e/light/zen-badge-light.png" />
    </a>
</div>

<p align="center">
  <a href="#installation"><strong>Install</strong></a> ·
  <a href="#settings">Settings</a> ·
  <a href="#contributing">Contributing</a> ·
  <a href="LICENSE">License</a>
</p>

<a href="./assets/screenshot.png">
  <img src="./assets/screenshot.png" width="100%" alt="Zen Browser with the Snoozed Library open beside the Zen homepage, showing tabs grouped by return date" />
</a>

Right-click a tab and choose **Snooze Tab**, or press `Alt+Shift+S`. The tab closes and reopens automatically in the same space when the time is up.

- **Presets**: 1h, 3h, tomorrow, next week, indefinitely, or custom.
- **Library**: view, reschedule, wake or remove snoozed tabs.
- **Survives restarts**, with undo for snoozes and removals.
- **Essentials** stay put (copy snoozed); **returned tabs** get an alarm marker.

> [!IMPORTANT]
> This is not a regular extension: it runs inside Zen without a sandbox. Please look over `src/` and `install.sh` before installing or updating.

## Installation

### With Sine _(Recommended)_

1. Open Sine's settings and turn on **Enable installing JS from unofficial sources**.
2. **Install** this mod via Sine's **From GitHub repo** option, using `jndotg/tab-snooze-zen`.
3. **Restart** Zen to activate the mod.

<details>
<summary><strong>With fx-autoconfig</strong></summary>

Prerequisite: [fx-autoconfig](https://github.com/MrOtherGuy/fx-autoconfig#install) has to be set up first.

1. **Clone** this repo: `git clone https://github.com/jndotg/tab-snooze-zen.git`
2. **Quit** Zen.
3. In a terminal in the cloned folder, run `./install.sh`.
4. **Start** Zen again to activate the mod.

The shortcut can be changed in `about:keyboard`.

</details>

## Settings

All settings are optional. With Sine, change them in this mod's settings dialog. With fx-autoconfig, change them in `about:config`:

| Setting | Default | Description |
| --- | --- | --- |
| **Presets**<br>`zen.tab-snooze.presets` | `1h,3h,tomorrow,nextweek,indefinitely` | Entries in the snooze menu. Also `evening`, `weekend`, `30m` or `2d`. |
| **Morning hour**<br>`zen.tab-snooze.morning-hour` | `9` | Wake time for tomorrow, weekend and next week (0 to 23). |
| **Evening hour**<br>`zen.tab-snooze.evening-hour` | `18` | Wake time for this evening (0 to 23). |
| **System notification**<br>`zen.tab-snooze.system-notification` | `true` | Notify when Zen isn't focused. |
| **Select on wake**<br>`zen.tab-snooze.select-on-wake` | `false` | Switch to the tab when it comes back. |

## Contributing

Issues and pull requests are welcome. Please note that this repo is not very actively worked on, so responses may take a while.

## License

MIT, see [LICENSE](LICENSE).
