# Changelog

What changed in each version of Coco. Downloads are on the [releases page](https://github.com/ClipXonchain/coco-releases/releases).

## 0.3.11 · 25 Dec 2026

- **Events is its own tab (Mac),** next to News, with Economic, Earnings and Unlocks. It replaces the Calendar view inside News.
- The tab bar stays in place when many tabs have new items.
- Windows has the same version number and no other changes.

## 0.3.10 · 25 Dec 2026

- **Calendar (Mac).** A new view in the News tab: US releases that move crypto (CPI, jobs report, Fed decisions), earnings of crypto companies and the largest stocks, and token unlocks, each with a countdown. Earnings dates are expected dates and can move.
- **Your Binance account (Mac, optional).** Connect it with a read-only key to see your portfolio, open orders, Earn and activity, with alerts for fills, deposits and withdrawals. Coco refuses any key that can trade, withdraw or transfer, keeps yours in the Keychain, and never sends it to Coco's server.
- **Foresight News** is a new news source, in English. Mac and Windows.
- **Simpler notification settings:** one level for each type of alert. Quiet hours are gone; you can still snooze for an hour. Mac and Windows.
- **Fixed on Mac:** Open on an alert no longer shows the last article you read.

## 0.2.3 · 10 Nov 2026

- **Easier to find.** Mac: Coco shows in the Dock and a click opens the island (Settings › General › Show Coco in the Dock turns it off). Windows: Coco shows in the taskbar and the Start menu, so you can pin it.
- **Windows is now a normal installer**, `CoCo-Setup-<version>.exe`: it installs for your user, adds Start menu and Desktop shortcuts, and shows under Apps & features. Update Now installs the new version in place. If you ran the old portable exe, run the installer once.

## 0.2.2 · 10 Nov 2026

- **The X tab has three views.** **Following** is your accounts, with alerts. **X Feed** is a live feed of every post from the accounts Binance's Social tracker covers, with each account's picture and the post's image. **List** is every account, searchable and grouped (Crypto, Security), with a Follow button.
- **Voices is gone.** X Feed already shows every account, so there's no Show button any more. Accounts you follow keep working.
- Update from 0.2.1 with **Update Now**. Mac and Windows.

## 0.2.1 · 10 Nov 2026

- **Update Now.** Coco downloads the new version, checks it, installs it and restarts by itself, on Mac and Windows. This is the last update you install by hand: 0.2.0 and older can't do it yet.
- On Windows the portable `.exe` swaps itself in after Coco quits.

## 0.2.0 · 9 Nov 2026

- **Settings is simpler:** the X section is gone. Follow accounts from the X tab.
- **Lost your key?** now opens a message to bnbcaptain on X, instead of an email form.

## 0.1.9 · 9 Nov 2026

- **Check for Updates** in Settings › About, and a **Download Update** button in General and About when a newer version is out. Mac and Windows.

## 0.1.8 · 9 Nov 2026

- **A one-row compact bar:** Coco, the newest headline and the count. Headlines at every level show, including Badge-level news. A long headline scrolls left like a news ticker, and on Macs with a notch it sits in the right ear. Same bar on Windows.

## 0.1.7 · 7 Nov 2026

- **Coco for Windows.** Every release now has a portable `CoCo-<version>.exe` next to the Mac DMG. Windows 10 and 11, 64-bit, everything except Telegram.
- **Wallet tab.** Watch up to three EVM or Solana addresses: each wallet's total and top holdings, and alerts when tokens arrive, leave or get swapped. Spam and dust stay out. Addresses only: Coco never asks for keys or seed phrases.
- **Fixed:** the Markets price list could freeze while Top Movers kept updating. Coco now reconnects the price feed when it goes silent.

## 0.1.6 · 3 Nov 2026

- **Open Coco at login.** A new switch in Settings › General › Startup, so Coco is back in the notch and menu bar after a restart. Coco has to be in your Applications folder for it to work.
- **Required update.** Coco 0.1.3 to 0.1.5 ask you to download 0.1.6.

## 0.1.5 · 3 Nov 2026

- **The Binance tab is now Markets.**
- **Premium follows as many X accounts as you like** from the Voices list. A trial still follows two.
- **Pulse is the default alert sound.** If you already picked a sound, it stays.

## 0.1.4 · 2 Nov 2026

- **X: pick your voices.** Market voices became a **Voices** list on the X tab, with a search box. Show an account's latest posts without alerts, follow it for alerts, and remove or restore any of the built-in accounts.
- **Alert rules follow their section.** A category follows its section ("same as section") until you give it a different level. Saved rules that only repeated the section's level are tidied on launch.
- **SurfAi is now Briefs.**
- **Live News** rows no longer show the same Binance News logo on every row, and article text leaves out Square's footer and reply count.
- **New alert sounds:** Crystal, Nova and Pulse.

## 0.1.3 · 29 Oct 2026

- **News and X come through Coco's own server**, pushed live instead of polled. X is its own tab with its own alert rules.
- **Coco Premium** (card and sound alerts, X tracking). Every Mac gets a **3-day trial**. Already have a key? Settings › General › Coco Premium › Activate.
- **Alert rules per category:** each announcement type, news topic and followed X account can have its own level, on the island and in Settings › Notifications.
- **Market voices** skips off-topic posts, and old items that a feed resends no longer alert.
- **Settings** redesigned, with a Plan row and the full notification controls.
- The old optional X token setting is gone: X no longer needs one.
