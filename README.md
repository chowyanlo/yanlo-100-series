# YANLO 100 SERIES

A free **Buchla-inspired** modular synthesizer instrument for macOS and Windows, modelled on the mid-1960s **Buchla 100 series** and West Coast synthesis: model-numbered modules (106, 110, 123, 140, 146, 158, 180, 191…) in two wooden cabinets of patchable modules — oscillators, timing pulse generators, sequencers, envelopes, gates, filters, mixers and reverb — wired with hanging patch leads.

**Free to download. No account, no licence key, no time limit.**

> **Non-commercial use only — made for fun and for sharing.** If you're interested, come and talk on Instagram: [@yanlo](https://www.instagram.com/yanlo/)

[**Download the latest release**](https://github.com/chowyanlo/yanlo-100-series/releases/latest)

![YANLO 100 SERIES — two cabinets of patchable modules](docs/screenshot.jpg)

## Downloads

| File | Contains |
| --- | --- |
| `YANLO-100-SERIES-0.3.4-macOS.zip` | VST3, Audio Unit (Logic Pro, GarageBand…) and standalone app. macOS 12+, Apple Silicon and Intel |
| `YANLO-100-SERIES-0.3.4-Windows.zip` | VST3 and standalone app. Windows 10/11, 64-bit |

## Install on macOS (no administrator password needed)

1. Unzip the download.
2. In Finder press **⇧⌘G** and go to `~/Library/Audio/Plug-Ins/`.
   - Copy `YANLO 100 SERIES.vst3` into the `VST3` folder.
   - Copy `YANLO 100 SERIES.component` into the `Components` folder.
   - Put `YANLO 100 SERIES.app` anywhere, for example Applications.
3. The plugin is not notarized by Apple, so macOS quarantines downloaded copies. Open **Terminal** and paste:

   ```bash
   xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/VST3/"YANLO 100 SERIES.vst3" ~/Library/Audio/Plug-Ins/Components/"YANLO 100 SERIES.component"
   ```

   For the standalone app, right-click it and choose **Open** the first time.
4. Restart your DAW and rescan plugins. It appears as **YANLO 100 SERIES** by **YANLO** (instrument).

## Install on Windows (no administrator password needed)

1. Unzip the download.
2. Copy the `YANLO 100 SERIES.vst3` folder into your personal VST3 folder: press **Win + R**, paste `%LOCALAPPDATA%\Programs\Common\VST3` and press Enter (create the folder if it doesn't exist).
   If your DAW doesn't scan that folder, add it as a custom VST3 folder in the DAW's plugin settings — or use any folder you like and add that instead.
3. Restart your DAW and rescan plugins.
4. The standalone app `YANLO 100 SERIES.exe` runs from anywhere. It isn't code-signed, so the first time Windows may show "Windows protected your PC": click **More info → Run anyway**.

## Getting sound

- Output starts **muted** to protect your ears and speakers: click **Enable output** at the bottom right.
- **Load Mills patch** loads the built-in two-cabinet demo patch. **Clean Patch** removes every lead.
- Drag from an output jack to an input jack to patch; drag a plug off an input to move or remove it.
- Audio uses the small phone jacks; control voltages and timing pulses use the banana jacks.
- Right-click a module title to swap modules. Undo / Redo cover every edit.
- In the standalone app, **Options** chooses your audio device and saves / loads patches.

---

## 日本語

1960年代中期の **Buchla 100 シリーズ**とウエストコースト・シンセシスにインスパイアされた、macOS / Windows 用の無料モジュラーシンセサイザーです。106・110・123・140・146・158・180・191 などの型番付きモジュールを再現しています。2台の木製キャビネットに、オシレーター、タイミングパルス・ジェネレーター、シーケンサー、エンベロープ、ゲート、フィルター、ミキサー、リバーブなどのモジュールが並び、パッチケーブルで自由に結線できます。

**無料でダウンロードできます。アカウント・ライセンスキー不要、期限もありません。**

> **非商用に限ります。楽しみと交流のためのものです。** 興味があれば Instagram でお気軽にどうぞ：[@yanlo](https://www.instagram.com/yanlo/)

[**最新版をダウンロード**](https://github.com/chowyanlo/yanlo-100-series/releases/latest)

### macOS へのインストール（管理者パスワード不要）

1. ダウンロードした zip を解凍します。
2. Finder で **⇧⌘G** を押し、`~/Library/Audio/Plug-Ins/` を開きます。
   - `YANLO 100 SERIES.vst3` を `VST3` フォルダへコピー。
   - `YANLO 100 SERIES.component` を `Components` フォルダへコピー。
   - `YANLO 100 SERIES.app` は「アプリケーション」など任意の場所へ。
3. Apple の公証を受けていないため、ダウンロードしたファイルは macOS に隔離されます。「ターミナル」を開いて次を貼り付けてください：

   ```bash
   xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/VST3/"YANLO 100 SERIES.vst3" ~/Library/Audio/Plug-Ins/Components/"YANLO 100 SERIES.component"
   ```

   スタンドアロン版は、初回のみ右クリックして「開く」を選んでください。
4. DAW を再起動してプラグインを再スキャンすると、**YANLO 100 SERIES**（インストゥルメント）として表示されます。

### Windows へのインストール（管理者パスワード不要）

1. ダウンロードした zip を解凍します。
2. `YANLO 100 SERIES.vst3` フォルダを個人用 VST3 フォルダへコピーします：**Win + R** を押して `%LOCALAPPDATA%\Programs\Common\VST3` を貼り付け、Enter（フォルダがなければ作成してください）。
   DAW がこのフォルダをスキャンしない場合は、DAW のプラグイン設定でカスタム VST3 フォルダとして追加してください。
3. DAW を再起動してプラグインを再スキャンします。
4. スタンドアロン版 `YANLO 100 SERIES.exe` はどこからでも起動できます。コード署名がないため、初回に「Windows によって PC が保護されました」と表示された場合は **詳細情報 → 実行** を選んでください。

### 音を出すには

- 耳とスピーカーを守るため、出力は**ミュート**の状態で始まります。右下の **Enable output** を押してください。
- **Load Mills patch** で内蔵デモパッチを読み込み、**Clean Patch** ですべてのケーブルを外します。
- 出力ジャックから入力ジャックへドラッグして結線し、入力からプラグをドラッグすると移動・取り外しができます。

---

## Terms / 利用条件

See [LICENSE.txt](LICENSE.txt). Free for personal, non-commercial use, provided as is, without warranty.
個人的・非商用の利用に限り無料です。無保証で提供されます。

VST is a registered trademark of Steinberg Media Technologies GmbH. Audio Unit, Logic Pro, GarageBand and macOS are trademarks of Apple Inc. Windows is a trademark of Microsoft Corporation. Buchla is a trademark of its respective owner; the name is used only to describe the instruments that inspired this project. YANLO 100 SERIES is an independent project, not affiliated with or endorsed by Buchla & Associates or any manufacturer of the original instruments.
