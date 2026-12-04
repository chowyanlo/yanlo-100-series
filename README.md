# YANLO 100 SERIES

A free modular synthesizer instrument for macOS, modelled on mid-1960s West Coast modular systems: two wooden cabinets of patchable modules — oscillators, timing pulse generators, sequencers, envelopes, gates, filters, mixers and spring-style reverb — wired with hanging patch leads.

**Free to download and use. No account, no licence key, no time limit.**

[**Download the latest release**](https://github.com/chowyanlo/yanlo-100-series/releases/latest)

## What's included

| File | Use it in |
| --- | --- |
| `YANLO 100 SERIES.vst3` | Any VST3 host: Ableton Live, Bitwig, Cubase, Reaper, Studio One… |
| `YANLO 100 SERIES.component` | Audio Unit hosts: Logic Pro, GarageBand, MainStage… |
| `YANLO 100 SERIES.app` | Standalone, no DAW needed |

Requirements: macOS 12 or later, Apple Silicon or Intel (Universal).

## Install (no administrator password needed)

1. Download `YANLO-100-SERIES-0.3.4-macOS.zip` from the release page and double-click it to unzip.
2. In Finder press **⇧⌘G** and go to `~/Library/Audio/Plug-Ins/`.
   - Copy `YANLO 100 SERIES.vst3` into the `VST3` folder.
   - Copy `YANLO 100 SERIES.component` into the `Components` folder.
   - Put `YANLO 100 SERIES.app` anywhere you like, for example your Applications folder.
3. The plugin is not notarized by Apple, so macOS marks downloaded copies as quarantined and hosts may refuse to load them. Open **Terminal** and paste:

   ```bash
   xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/VST3/"YANLO 100 SERIES.vst3" ~/Library/Audio/Plug-Ins/Components/"YANLO 100 SERIES.component"
   ```

   For the standalone app, right-click it and choose **Open** the first time (or allow it under System Settings → Privacy & Security).
4. Restart your DAW and rescan plugins. It appears as **YANLO 100 SERIES** by **YANLO** (instrument).

## Getting sound

- Output starts **muted** to protect your ears and speakers: click **Enable output** at the bottom right.
- **Load Mills patch** loads the built-in two-cabinet demo patch. **Clean Patch** removes every lead.
- Drag from an output jack to an input jack to patch; drag a plug off an input to move or remove it.
- Audio uses the small phone jacks; control voltages and timing pulses use the banana jacks.
- Right-click a module title to swap modules. Undo / Redo cover every edit.
- In the standalone app, **Options** chooses your audio device and saves / loads patches.

---

## 繁體中文

免費的 macOS 模組合成器樂器，以 1960 年代中期的西岸模組系統為藍本：兩個木機櫃，內有振盪器、時脈產生器、音序器、包絡、閘門、濾波器、混音器和混響，用垂掛的跳線自由接駁。

**免費下載使用，毋須帳戶、序號，沒有期限。**

[**下載最新版本**](https://github.com/chowyanlo/yanlo-100-series/releases/latest)

### 安裝（毋須管理員密碼）

1. 在 Release 頁面下載 `YANLO-100-SERIES-0.3.4-macOS.zip`，雙擊解壓。
2. 在 Finder 按 **⇧⌘G**，前往 `~/Library/Audio/Plug-Ins/`：
   - 把 `YANLO 100 SERIES.vst3` 放進 `VST3` 資料夾；
   - 把 `YANLO 100 SERIES.component` 放進 `Components` 資料夾；
   - `YANLO 100 SERIES.app` 可放在任何位置，例如「應用程式」。
3. 此插件未經 Apple 公證，macOS 會把下載的檔案標記為隔離，宿主可能拒絕載入。打開「終端機」貼上：

   ```bash
   xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/VST3/"YANLO 100 SERIES.vst3" ~/Library/Audio/Plug-Ins/Components/"YANLO 100 SERIES.component"
   ```

   獨立 App 第一次請按右鍵選「打開」（或在「系統設定 → 私隱與安全性」允許）。
4. 重新開啟 DAW 並掃描插件，名稱為 **YANLO 100 SERIES**（樂器）。

### 出聲

- 為保護耳朵和喇叭，輸出預設**靜音**，請按右下角 **Enable output**。
- **Load Mills patch** 載入內置示範；**Clean Patch** 拔走所有跳線。
- 由輸出插孔拖到輸入插孔即可接線；把插頭拖離輸入可移動或拔除。

---

## Terms

See [LICENSE.txt](LICENSE.txt). Provided free of charge, as is, without warranty.

VST is a registered trademark of Steinberg Media Technologies GmbH. Audio Unit, Logic Pro, GarageBand and macOS are trademarks of Apple Inc. This is an independent project, not affiliated with or endorsed by any manufacturer of the original instruments.
