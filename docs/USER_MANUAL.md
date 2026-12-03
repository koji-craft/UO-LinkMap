# UO_LinkMap ユーザー操作手順書 / User Manual

対象バージョン / Version: `v1.0.0` (Build `#09`)  
最終更新日 / Last Updated: 2026-11-30

---

## [JP] 日本語：操作手順書

### 1. 基本操作と画面レイアウト
- **言語切替（日本語 ⇔ English）**: 統合設定 ➔「一般」の **表示言語** またはメイン画面の言語切替からいつでも即座に切り替えられます。
- **ツールチップ**: すべてのボタン・チェックボックス・設定項目にマウスカーソルを合わせると、役割とショートカットが表示されます。
- **ヘルプ起動**: いつでも **`F1` キー** または統合設定の **「❓ 使い方・ヘルプ / 仕様」** からアプリ内ヘルプを参照できます。
- **画面配置のカスタマイズ**:
  - **4方向ドッキング**: 操作パネルを **右・左・上・下** の4方向へ自由に配置できます（次回起動時も自動復元）。
  - **パネル非表示（地図オンリー）**: 地図エリア端の開閉ボタンから操作パネルを一時的に隠して広く地図を見られます。
  - **常に最前面表示（TopMost）**: ゲーム画面の手前に地図を固定表示できます。
  - **サブ地図ウィンドウ（`＋地図窓`）**: メイン地図とは別のファセットや地点を同時に並べて表示できます。

---

### 2. 主な機能と使い方

#### ① 3つの生きた惑星（3D球体ビュー）＆ 2D平面マップ
- 地上フィールドはデフォルトで **3D球体ビュー** で表示されます。
  1. **トランメル球体**（New Haven / Old Haven 専用地形）
  2. **フェルッカ球体**（荒廃オリーブ調の専用地形・Ocllo 表示でトラメルと一目で識別）
  3. **7エリア統合球体**（Lost Lands・Ilshenar・Malas・Tokuno・Valley of Eodon・Ter Mur を1つの惑星に統合＋立体3D虹のアーチ）
- 球体HUDの3連ボタンや左右切替で3惑星を滑らかに切り替えられます。
- マウスドラッグで回転・移動、マウスホイールでズーム。従来の **2D平面マップ**（45度回転ON/OFF対応）へも1クリックで切替可能です。

#### ② ダンジョン立体フロア接続ビュー＆階段ワープ追従
- ダンジョンへ進入すると自動で **立体フロア接続ビュー** へ切り替わります。
- **📐 立体角スライダー（0°〜85°）**: 平面から立体まで見やすい角度へリアルタイム調整できます。
- **フロア島の配置調整**: 各フロアの島をドラッグして見やすく並べ替えられ、配置は自動保存されます。
- **階段ワープ演出＆中央追従**: 階段やテレポーターを通過するとリンク線に光球が走り、移動先フロアと自キャラが画面中央へ滑らかに追従します。

#### ③ 探索モード自動マッピング＆全18種アワード
- 初回は誤リンクのない **探索モード（マスターリンク0件スタート）** が標準です。
- **自動開通**: 自分の足で階段・テレポーターを歩くと自動でリンク線が作成されます。
  - **片道通過** ＝ 点線リンク
  - **往復確認** ＝ 実線（確定）リンクへ昇格
- **賢い自動除外**: 公共ムーンゲート・銀行転送クリスタル・リコール／ルーンブック・自宅発着ワープは自動で除外されます。
- **誤爆取消・手動救済**: 統合設定 ➔「マップ・リンク」➔「★ 探索ログ・発見リンク管理」から、誤って記録されたリンクの1クリック取消や、除外されたワープの手動救済登録ができます。
- **探索アワード**: 開拓数や踏破実績に応じて全18種の称号・アワードが解放されます。

#### ④ 既存 AM サーバー接続＆本家 UOAM 共存
- 起動時は必ず外部通信しない **「🔒 一人用お試しモード」** から開始するため安全です。
- 仲間と合流したいときは、接続設定から既存の公開 AM サーバー（例: `am.intravps.cz:2000`）やギルド専用サーバーへ **ルーム名（パスワード）と表示名** を入力して接続します。
  - 各シャードの **公開広場ブックマーク**（Asuka / Atlantic / Hokuto / Izumo / Mizuho / Sakura / Wakoku / Yamato）を初期同梱しています。
  - **本家 UOAM と 100% 互換**: 周りの仲間が従来の UOAM のままでも、位置・パニック SOS・共有ピン・全体チャットを双方向で共有できます。
  - ※ サーバー種別（公式 `uoamsvr21.exe` vs Linux `uoamhub`）による 1対1 DM や共有ピンの仕様差は、統合設定の **「📋 サーバ仕様・互換ガイド」** でいつでも確認できます。

#### ⑤ カスタムシグナル・酒場RPボイス＆音声変更
- 6つのプリセットタブ（**普段の狩り / 🐉 竜の巣 / ギルド / PK・対人 / 🏮 酒場・オーナー / 🍺 酒場・客**）を切り替えられます。
- 統合設定 ➔「合図・サウンド」から以下を自由に設定できます：
  - 表示するタブの ON/OFF、ボタンサイズ（小・中・大・特大）
  - 酒場RPボイスパック（男店主・女店主・男性客・女性客・ずんだもん）の切替＆試聴
  - 入室通知音・全体チャット着信音・自分宛て DM アラームの ON/OFF
  - **個別サウンド設定**: 各合図ボタンごとに手持ちの `.wav / .mp3 / .m4a` 等を自由設定
  - **タブ・ボタン詳細編集**: オリジナルボタンの追加・並び替え・XML 入出力

#### ⑥ プライバシー機能（自宅・隠れ家の自動保護）
- 統合設定 ➔「プライバシー」で **最大5枠（自宅・別荘・倉庫・ギルドハウス・隠れ家）** を登録できます。
  - **完全ローカル保存**: 登録座標は自分の PC 内（`privacy_zones.tsv`）にのみ保存され、外部サーバーへ送信されることはありません。
  - **自動非表示**: 非表示ゾーンの円内（半径最大80タイル）に入ると、全部屋共通で自動的に位置送信を停止します。
  - **対象エリア**: Felucca 地上・Trammel 地上・Malas・Tokuno・Ter Mur・Eodon（※ダンジョン・Lost Lands・Ilshenar は仕様上除外）。
- **共有ピン周辺のみ公開モード**: イベントや公開広場で、共有ピンの周囲（既定40タイル）にいる間だけ位置を公開する安全モードも選択できます。

---

### 3. よくある質問（FAQ） / トラブルシューティング
- **Q. 自キャラの位置が追尾されない**
  - A. UO クライアントを管理者権限で起動している場合、`LinkMap.exe` も管理者権限で起動する必要があります。起動時の UAC 確認で「はい」を選ぶか、設定で「常に管理者として起動」を有効にして再起動してください。
- **Q. 起動しない / 設定が保存されない**
  - A. ZIP を解凍せず直接起動していないか、`C:\Program Files\` など書き込み制限のあるフォルダに置いていないか確認してください。`C:\Tools\UO_LinkMap\` 等へ移動すると解決します。
- **Q. 初回のマップダウンロードや更新チェックが失敗する**
  - A. セキュリティソフトやファイアウォールが `LinkMap.exe` の HTTPS 通信（`github.com` / `raw.githubusercontent.com`）を遮断していないかご確認ください。
- **Q. 誤って探索リンクが記録された／記録されなかった**
  - A. 統合設定 ➔「マップ・リンク」➔「★ 探索ログ・発見リンク管理」から、直近ワープ履歴を見て 1 クリックで取消または手動救済登録ができます。

---

### 4. 不具合報告・お問い合わせ
- 不具合やご要望は、**GitHub Issues**（`https://github.com/koji-craft/UO-LinkMap/issues`）または公式案内（note: `https://note.com/koji_uo`）までお寄せください。
- 統合設定 ➔「ℹ バージョン・情報」の **「■ バージョン情報をコピー」** ボタンでビルド・地図バージョン情報をコピーして添えていただくと調査がスムーズです。

---

## [EN] English: User Manual

### 1. Basic Controls & Layout
- **Language Switch (`JP / EN`)**: Switch between Japanese and English anytime via **Settings ➔ General ➔ Display Language**.
- **Tooltips & In-App Help**: Hover over any button or control to see its description and shortcut. Press **`F1`** or open **Settings ➔ ❓ Help & Server Guide** anytime.
- **Flexible Layout**:
  - **4-Way Panel Docking**: Dock the control panel to **Right, Left, Top, or Bottom** (persisted automatically).
  - **Map-Only Mode & Always on Top**: Collapse the side panel for maximum map space and pin the map window over your UO client.
  - **Sub-Map Windows (`+MapWin`)**: Open lightweight secondary map windows to monitor multiple facets or areas simultaneously.

---

### 2. Core Features
1. **Three Living Planets (3D Globe View) & 2D Flat Map**:
   - **Trammel Globe** (dedicated New Haven / Old Haven terrain), **Felucca Globe** (distinct weathered olive palette + Ocllo terrain), and **7 Sub-Worlds Unified Globe** (Lost Lands, Ilshenar, Malas, Tokuno, Valley of Eodon & Ter Mur with 3D Rainbow Arches).
   - Drag to rotate/pan, scroll to zoom, or toggle **2D Flat Map** (with optional 45° isometric tilt).
2. **3D Multi-Floor Dungeon View & Stair Warp Tracking**:
   - Automatically enters 3D floor-island view inside dungeons. Adjust tilt from **0° to 85°**, drag islands into your preferred layout, and watch glowing warp orbs follow stair transitions with smooth auto-centering.
3. **Exploration Mode Auto-Mapping & 18 Explorer Awards**:
   - Starts cleanly in **Exploration Mode** (0 pre-populated master links to eliminate outdated/wrong links).
   - Walking stairs/teleporters creates a **dashed one-way link** and upgrades it to a **solid confirmed link** on your return trip. Public Moongates, Bank Crystal Portals, Recalls, and home warps are automatically excluded.
   - Manage false positives or rescue excluded warps anytime via **Settings ➔ Map & Links ➔ ★ Exploration Log & Discovered Links**. Unlock 18 cartographer awards as you explore!
4. **100% UOAM Server Compatibility**:
   - Always starts safely in **🔒 Solo Trial Mode (No External Connection)**.
   - Connect to any classic public/private UOAM server (TCP port 2000 DCE/RPC) with your room password and display name. Fully interoperable with classic UOAM users for live positions, Panic SOS beacons, shared pins, and room chat.
   - Check server-specific notes (`uoamsvr21.exe` vs Linux `uoamhub`) in **Settings ➔ 📋 Server Spec & Compatibility**.
5. **Tactical Signal Tabs, Tavern RP & Custom Audio**:
   - Includes 6 preset tabs (Champ Hunt, Dragon's Den, Guild, PvP/PK, Tavern Owner RP, Tavern Guest RP) with VOICEVOX voice packs and full per-button `.wav / .mp3 / .m4a` customization.
6. **Privacy Zones (Up to 5 Local Slots) & Shared Pin-Only Mode**:
   - Register up to 5 local privacy zones (Home, Villa, Storage, Guild House, Hideout — radius up to 80 tiles). Coordinates stay **100% local on your PC** (`privacy_zones.tsv`) and are never transmitted.
   - Allowed areas: Felucca Overworld, Trammel Overworld, Malas, Tokuno, Ter Mur & Eodon (Dungeons, Lost Lands, and Ilshenar are excluded).
   - You can also enable **Shared Pin Area Only** mode to broadcast your position only near an active shared pin.

---

### 3. FAQ & Troubleshooting
- **Q. My character position is not being tracked.**
  - A. If your UO client runs as Administrator, `LinkMap.exe` also needs Administrator elevation to read coordinates. Approve the UAC prompt or enable **Always Run as Administrator** in settings.
- **Q. Settings are not saved or app fails to start.**
  - A. Make sure you fully extracted the ZIP into a writable folder (not inside `C:\Program Files\` or directly inside the ZIP archive).
- **Q. First-time map download or update check fails.**
  - A. Ensure your firewall/antivirus allows `LinkMap.exe` to access `github.com` and `raw.githubusercontent.com` over HTTPS.

---

### 4. Bug Reports & Support
- Please report bugs or feature requests via **GitHub Issues** (`https://github.com/koji-craft/UO-LinkMap/issues`).
- Use **Settings ➔ ℹ Version & App Info ➔ ■ Copy Version Info** to easily attach your exact build & map version details.
