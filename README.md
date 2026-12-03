# UO_LinkMap (`LinkMap`)

**ウルティマオンライン（Ultima Online）向け 次世代マップツール — 本家 UOAM 100% 互換**  
**Next-Gen World & 3D Dungeon Map Tool for Ultima Online — 100% Classic UOAM Compatible**

- **最新リリース / Latest Release**: `v1.0.0` (Build `#09`)
- **対応OS / Platform**: Windows 10 / 11 (64-bit, .NET Framework 4.x)
- **対応クライアント / Clients**: SA Client (`UOSA.exe`) / Classic 2D (`client.exe`) / New CC Beta (`client_beta.exe`)
- **対応言語 / Languages**: 日本語 / English（アプリ内即時切替・全ボタンツールチップ対応）

---

## [JP] 日本語

### 主な特徴
- **UOAMAssist 内蔵（単体起動）**: 外部ツール不要で SA / 2D / 新CCベータクライアントの座標・ファセットを自動追跡。
- **既存 AM サーバー＆本家 UOAM と 100% 互換**: 周りの仲間が従来の UOAM のままでも、いつもの公開・ギルド AM 部屋にそのまま参加して位置・パニック SOS・共有ピン・チャットを共有可能。
- **3つの生きた惑星（3D球体ビュー）**: トランメル球体・フェルッカ球体（荒廃オリーブ調＋Ocllo専用地形）・7エリア統合球体（Lost Lands〜Ter Mur・Eodon＋立体3D虹のアーチ）をワンタッチで切替。
- **立体ダンジョン＆探索モード自動マッピング**: ダンジョン進入で自動 3D 階層表示（0°〜85°立体角・階段ワープ光球追従）。自分の足で歩いた階段・テレポーターを自動開通（片道＝点線 ➔ 往復確定＝実線、ムーンゲートやリコールは自動除外）＆全18種の探索アワード搭載。
- **カスタムシグナル＆酒場RPボイス**: 狩り・竜の巣・ギルド・PK・酒場RP の6タブ＋VOICEVOX 音声＆自由な `.wav/.mp3/.m4a` 設定。
- **自宅を守るプライバシー機能**: 起動時は安全な「🔒 一人用お試しモード」から開始。最大5枠の非表示ゾーン（PC内ローカル保存のみ）と「共有ピン周辺のみ公開」モードを搭載。
- **GitHub 連動オンライン自動更新**: 初回起動時に高解像度マップを自動取得し、個人設定・探索ログを完全保護したまま差分アップデート。

### ダウンロード ＆ クイックスタート
1. [Releases](https://github.com/koji-craft/UO-LinkMap/releases) から最新の `UO_LinkMap_v1.0.0.zip` をダウンロード。
2. `C:\Tools\UO_LinkMap\` など書き込み可能なフォルダへすべて展開（`Program Files` 直下は避けてください）。
3. `LinkMap.exe` を起動（初回は自動でマップデータをダウンロードします）。

### ドキュメント
- 📥 **インストール手順書**: [`docs/INSTALL_GUIDE.md`](./docs/INSTALL_GUIDE.md)（開発元: [`docs/user_guide/INSTALL_GUIDE.md`](./docs/user_guide/INSTALL_GUIDE.md)）
- 📖 **ユーザー操作手順書**: [`docs/USER_MANUAL.md`](./docs/USER_MANUAL.md)（開発元: [`docs/user_guide/USER_MANUAL.md`](./docs/user_guide/USER_MANUAL.md)）
- 📝 **変更履歴**: [`CHANGELOG.md`](./CHANGELOG.md)
- ⚖️ **クレジット・免責・開発支援**: [`docs/CREDITS.md`](./docs/CREDITS.md)

### 開発ブログ・応援
- **📝 公式 note（導入・開発記事）**: https://note.com/koji_uo
- **🇯🇵 OFUSE（国内向け応援）**: https://ofuse.me/kojikmrk
- **🌍 Ko-fi（海外向け応援）**: https://ko-fi.com/kojikmrk

---

## [EN] English

### Key Highlights
- **Built-in UOAM Assist (Single EXE)**: Auto-tracks Enhanced Client (`UOSA.exe`), Classic 2D (`client.exe`), and New Classic Beta (`client_beta.exe`) with zero extra helper apps.
- **100% Compatible with Classic UOAM Servers**: Join existing public or guild UOAM servers (TCP 2000 DCE/RPC) and share live positions, Panic SOS beacons, shared pins, and chat right alongside classic UOAM users.
- **Three Living Planets (3D Globe View)**: Switch smoothly between the **Trammel Globe**, **Felucca Globe** (distinct weathered olive look + Ocllo terrain), and **7 Sub-Worlds Unified Globe** (Lost Lands, Ilshenar, Malas, Tokuno, Valley of Eodon & Ter Mur with 3D Rainbow Arches).
- **3D Multi-Floor Dungeons & Exploration Auto-Mapping**: Automatic 3D floor-island view (0°–85° live tilt & glowing stair warp orbs). Chart stairs and teleporters on foot (one-way dashed ➔ bidirectional solid, automatically excluding Moongates, Bank Crystals & Recalls) and unlock **18 Explorer Awards**.
- **Tactical Signals, Tavern RP & Custom Audio**: 6 customizable signal tabs (Champ Hunt, Dragon's Den, Guild, PvP/PK, Tavern Owner/Guest RP) with per-button `.wav / .mp3 / .m4a` audio support.
- **Privacy First**: Always starts in safe **Solo Trial Mode**. Register up to **5 local-only Privacy Zones** (never sent to any server) or use **Shared Pin Area Only** sharing mode.
- **Auto-Updating via GitHub**: Automatically fetches high-res map assets on first launch with SHA256 verification while strictly preserving all personal settings and exploration data.

### Quick Start
1. Download `UO_LinkMap_v1.0.0.zip` from [Releases](https://github.com/koji-craft/UO-LinkMap/releases).
2. Extract all files to a writable folder (e.g., `C:\Tools\UO_LinkMap\`, avoiding `C:\Program Files\`).
3. Run `LinkMap.exe` (high-res map assets download automatically on first launch).

### Documentation & Support
- 📥 **Installation Guide**: [`docs/INSTALL_GUIDE.md`](./docs/INSTALL_GUIDE.md)
- 📖 **User Manual**: [`docs/USER_MANUAL.md`](./docs/USER_MANUAL.md)
- 📝 **Changelog**: [`CHANGELOG.md`](./CHANGELOG.md)
- ⚖️ **Credits, Disclaimer & Support**: [`docs/CREDITS.md`](./docs/CREDITS.md)
- ☕ **Support Development (Global)**: https://ko-fi.com/kojikmrk

---

## License
See [`LICENSE`](./LICENSE).
