# UO_LinkMap インストール手順書 / Installation Guide

対象バージョン / Version: `v1.0.0` (Build `#09`)  
最終更新日 / Last Updated: 2026-11-30

---

## [JP] 日本語：インストール・導入手順

### 1. 動作環境
- **OS**: Windows 10 / 11 (64-bit)
- **ランタイム**: Microsoft .NET Framework 4.x（Windows 10 / 11 に標準搭載）
- **対応ゲームクライアント**:
  - SAクライアント（Enhanced Client: `UOSA.exe`）
  - 2Dクライアント（Classic Client: `client.exe`）
  - 新CCベータクライアント（`client_beta.exe`）
- **通信**: 初回起動時のマップデータ自動ダウンロードおよび更新確認のためインターネット接続が必要です（`https://github.com/koji-craft/UO-LinkMap` への HTTPS 通信のみ）。
- ※ 従来の `UOAMAssist.exe` は不要です（座標追跡機能を本体に内蔵しています）。

---

### 2. 初回インストール手順（かんたん4ステップ）
1. **配布 ZIP をダウンロード**
   - GitHub Releases（`https://github.com/koji-craft/UO-LinkMap/releases`）から最新の `UO_LinkMap_v1.0.0.zip`（または `LinkMap_XX.zip`）をダウンロードします。
2. **分かりやすいフォルダへすべて展開（解凍）**
   - ZIP を右クリック ➔ **「すべて展開」** で、任意のフォルダ（例: `C:\Tools\UO_LinkMap\` やデスクトップ等）へ解凍します。
   - **重要**: `C:\Program Files\` 直下は書き込み権限の制限で設定やマップ保存に失敗する場合があるため避けてください。また、ZIP を開いたまま直接 `.exe` を実行しないでください。
3. **`LinkMap.exe` を起動**
   - 解凍フォルダ内の `LinkMap.exe` をダブルクリックして起動します。
   - **Windows SmartScreen の警告が出た場合**: 個人開発の無料ソフトのため初回のみ「Windows によって PC が保護されました」と表示されることがあります。**「詳細情報」➔「実行」** をクリックしてください。
   - **管理者権限の確認（UAC）が出た場合**: UO クライアント（特に管理者権限で起動している SA/2D クライアント）から自キャラ座標を読み取るため、管理者権限での起動を推奨しています（「はい」を選択）。
4. **初回マップデータの自動ダウンロード（完了まで約10〜30秒）**
   - 配布 ZIP は軽量化のためマップ画像を除いてあります。初回起動時に GitHub から最新の高解像度マップデータ一式を自動ダウンロードし、SHA256 ハッシュ照合まで完了します。
   - ダウンロード完了後、自動的に安全な **「🔒 一人用お試しモード（外部接続なし）」** で起動します。

---

### 3. アップデート方法（個人設定・探索データ完全保護）
- **通常は自動更新におまかせ**: 起動時に自動で更新を確認します。設定画面 ➔「一般」➔「オンラインアップデートを確認する」から手動確認も可能です。
- **保護される個人データ（更新で消えません）**:
  - `LinkMap.ini`（画面設定・言語・ドッキング配置等）
  - `am_profiles.tsv`（登録したサーバー／ルームのブックマーク）
  - `user_groups.tsv` / `user_directory.tsv`（グループ色分け・別名台帳）
  - `privacy_zones.tsv`（自宅などの非表示ゾーン設定）
  - `signal_tabs.xml`（カスタマイズした合図タブ・ボタン・音声設定）
  - `links_discovered.tsv` / `exploration_awards.tsv` / `links_custom.tsv`（探索モードで発見したリンク・アワード・手動追加リンク）

---

### 4. アンインストール方法
- `LinkMap.exe` を終了し、解凍したフォルダごと削除するだけで綺麗にアンインストールできます（Windows レジストリや UO 本体のファイルは一切変更しません）。

---

## [EN] English: Installation Guide

### 1. System Requirements
- **OS**: Windows 10 / 11 (64-bit)
- **Runtime**: Microsoft .NET Framework 4.x (pre-installed on Windows 10 / 11)
- **Supported Ultima Online Clients**:
  - Enhanced Client (`UOSA.exe`)
  - Classic 2D Client (`client.exe`)
  - New Classic Beta Client (`client_beta.exe`)
- **Network**: HTTPS access to `https://github.com/koji-craft/UO-LinkMap` is used on first launch to automatically download high-resolution map data and check for updates.
- *Note*: No separate `UOAMAssist.exe` is required — coordinate tracking is built in.

---

### 2. First-Time Installation (4 Easy Steps)
1. **Download the Release ZIP**
   - Download `UO_LinkMap_v1.0.0.zip` (or the latest release ZIP) from GitHub Releases (`https://github.com/koji-craft/UO-LinkMap/releases`).
2. **Extract All Files to a Writable Folder**
   - Right-click the ZIP ➔ **Extract All...** into a folder such as `C:\Tools\UO_LinkMap\` or your Desktop.
   - **Important**: Avoid `C:\Program Files\` (restricted write permissions), and do not launch `LinkMap.exe` directly from inside the ZIP archive.
3. **Launch `LinkMap.exe`**
   - Double-click `LinkMap.exe`.
   - **If Windows SmartScreen appears**: Click **More info ➔ Run anyway** (standard warning for unsigned indie freeware).
   - **If UAC (Administrator) prompt appears**: Click **Yes**. Administrator elevation is recommended so `LinkMap.exe` can read read-only coordinates from elevated UO clients.
4. **Automatic First-Time Map Download**
   - To keep the initial download lightweight, high-resolution map assets are downloaded automatically from GitHub on first launch and verified via SHA256 checksums.
   - Once complete, the app opens safely in **🔒 Solo Trial Mode (No External Connection)**.

---

### 3. Updating & Uninstalling
- **Updating**: Built-in online updates check GitHub automatically on startup (or manually via **Settings ➔ General ➔ Check for Online Updates**). All personal files (`LinkMap.ini`, `am_profiles.tsv`, `privacy_zones.tsv`, `user_groups.tsv`, `user_directory.tsv`, `signal_tabs.xml`, `links_discovered.tsv`, `exploration_awards.tsv`, `links_custom.tsv`) are strictly protected and never overwritten.
- **Uninstalling**: Close `LinkMap.exe` and delete the extracted folder. No registry entries or UO client files are modified.
