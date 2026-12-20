> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# TVHelper · TradingView Assistant

<img src="assets/icon.png" width="88" alt="TVHelper icon" />

A locally run multi-account manager for the TradingView desktop app: each account gets its own separate config directory, so several can be online at once without interfering with each other. All changes apply only to the local copy — the installed TradingView is never touched.

## Features

Flip a switch in the UI and it takes effect right away:

- Block ad pop-ups
- Unlock multi-chart layouts
- Unlock indicator overlays
- Unlimited drawings
- Enhanced backtest reports
- Auto-recover from disconnects
- Disable auto-updates
- Local indicator alerts
- Unlock intraday timeframes (minute bars for A-shares and HK stocks are no longer forced to daily)

## Feature not working? Check these in order

Start with the label in the app's top bar:

| Label | Meaning | What to do |
|---|---|---|
| `● Copy 3.5.x · Patches intact` | Everything is ready | If features still don't respond, you're probably not launching the copy — see item 3 below |
| `● Copy 3.5.x · Old package not cleared` (red) | The original package is still in the copy and the client loads it first, so **none of the patches run** | Click "Stop All" first, then flip any switch (this clears it automatically), then "Start All" |
| `● Copy 3.5.x · Patch error` (yellow) | A few patches didn't match | Click "Self-check" and send the report; any `[!] feature name` in the log is the one that isn't active |
| `● Copy not created` | No copy has been created yet | Click "Add" to create an account; the copy is generated automatically the first time |

Still stuck? Check these four things:

1. **Rebuilding while the client is still open** — the programs in the copy are in use and the build aborts. Click "Stop All" first, then add the account again or click "Rebuild Copy".
2. **Antivirus blocking file operations** — the usual symptom is being unable to delete the old package during a rebuild. Add `%USERPROFILE%\.tvx` to your antivirus whitelist, then try again.
3. **You're not launching the copy** — if the shortcut, taskbar, or Start menu points to the TradingView installed on the system, the patches naturally won't apply. Launch it from the app's UI, or confirm in Task Manager that the path of `TradingView.exe` is `C:\Users\<you>\.tvx\apps\...`.
4. **Not restarting the client after changes** — patches load at startup, so you must restart after flipping switches for them to take effect.

When the alert button doesn't appear, a small red "Alerts unavailable" badge shows on the right side of the chart; hover over it to see the reason and how to fix it.

"Self-check" in the top right of the UI generates a full report (also written to `~/.tvx/doctor.txt`); including it when you report a problem is the easiest way to get help.

## Build

Requires Rust stable and the MSVC toolchain (Windows):

```bash
cargo build --release
# 产物：target/release/tvhelper(.exe)
```

## Community

TVHelp chat group — you can add the author on WeChat:

<img src="assets/wechat-qr.png" width="240" alt="Author's WeChat QR code" />

## Disclaimer

- Unofficial tool, not affiliated with TradingView, Inc.; the TradingView name and trademarks belong to their respective owners.
- Runs entirely on your machine — it doesn't modify the original installation, doesn't upload account data, and doesn't bypass server-side quotas or subscription mechanisms.
- Please comply with TradingView's Terms of Service before use; use at your own risk.

---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)
