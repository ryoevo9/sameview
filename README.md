# SameView（そろえビュー）0.1.0

Blender と Unity の視点の動かし方を、同じにする道具。
**どちらか一方の操作を選ぶと、両方のアプリがその操作になる**（設定は 2 つのアプリで共通）。

| 選ぶ操作 | Blender | Unity |
|---|---|---|
| **Unity式**（最初はこれ） | Unity と同じ操作になる | いつもどおり |
| **Blender式** | いつもどおり | Blender と同じ操作になる |

切り替え：Blender は 3D ビューの上の［操作: Unity式］ボタン、Unity はシーンビューの［操作: Unity式］ボタン（どちらかで押すと、もう一方も変わる）。Unity では Tools › SameView からも選べる。

## Unity式の時の Blender
- 右ボタンを押したままマウス：見回す　＋ W A S D で前後左右、Q E で下上（Shift で速く、ホイールで速さ）
- 右クリックだけ：いつものメニュー
- Alt＋左ドラッグ：回す（Alt＋クリックはいつもどおり。辺のループ選択など）
- 中ボタンドラッグ：平行移動　／　Alt＋右ドラッグ：ズーム　／　ホイール：ズーム
- F：選んだ物に寄る（オブジェクトモード・ポーズモード）
- 編集モードの F（面を張る）など、ほかのショートカットは変えない

## Blender式の時の Unity
- 中ボタンドラッグ：回す　／　Shift＋中：平行移動　／　Ctrl＋中：ズーム
- テンキー 1・3・7：正面・右・上（Ctrl か Shift で反対側：Shift＋1 で真後ろ）。押すと平行投影になり、回すと戻る（Blender と同じ）
- テンキー 5：遠近の切り替え　／　2・4・6・8：15 度ずつ回す（Ctrl で平行移動）　／　9：裏へ
- テンキー .：選んだ物に寄る　／　0：カメラの視点　／　Home：全体
- テンキーが無いキーボードは、Preferences › SameView で「上の数字キーをテンキーの代わりにする」
- 右ボタン＋WASD など、Unity の他の操作は変えない

## 入れ方
- ボタンで入れる：配る zip の中の `簡単導入.exe`（緑のアイコン）をダブルクリック → 入れる先と切り替えボタンの場所を選んで［導入］
  - Unity：プロジェクトの `Packages\com.ryoevo9.sameview` に入れ、`Packages\vpm-manifest.json` に書く（VCC の一覧に出る）。古い `Assets\SameView` は消す
  - Blender：インターネットがあれば更新の置き場（下の URL）を Blender に足してそこから入れる。無ければ手元の zip から入れる
- VCC：Settings › Packages › Add Repository に `https://ryoevo9.github.io/sameview/vpm.json`
- Blender：プリファレンス › 機能拡張 › リポジトリ に `https://ryoevo9.github.io/sameview/blender/index.json`

## 新しい版を出す
1. 版の番号を 3 か所そろえて上げる：`元\blender\sameview\blender_manifest.toml`・`元\unity\com.ryoevo9.sameview\package.json`・`SameView.cs` の `Version`
2. `CHANGELOG.md` に一行足す
3. `python 配布を作る.py`（Unity で読み込めるか・Blender の形が正しいかを確かめてから、`docs\` と `配布\` を作り直す。`docs\vpm.json` は前の版も残す）
4. git で commit して GitHub に push → 数分で VCC・Blender に更新が出る。BOOTH には `配布\SameView_<版>.zip` を上げ直す

## フォルダの中
| フォルダ・ファイル | 中身 |
|---|---|
| `配布\SameView_<版>.zip` | **BOOTH に上げる物**（git には入れない） |
| `docs\` | 更新の置き場（GitHub Pages で公開）。`vpm.json`＋`vpm\`＝VCC 用、`blender\`＝Blender 用、`index.html`＝案内のページ。`配布を作る.py` が作る |
| `配布を作る.py` | `元\` から `docs\` と `配布\` を作る |
| `元\blender\sameview\` | Blender の追加機能の中身 |
| `元\unity\com.ryoevo9.sameview\` | Unity の拡張（VCC のパッケージの形。.meta の番号は変えない） |
| `元\簡単導入\` | `簡単導入.exe` の元（`Installer.cs`）・アイコン `icon.ico`（`アイコンを作る.py` で描く）・`app.manifest` |
| `元\簡単導入\場所\` | 簡単導入の「切り替えボタンの場所」に出す写真 7 枚（選ぶ丸にマウスを乗せても出る）。赤い枠がボタンの場所 |
| `元\説明書\` | zip に入れる `はじめにお読みください.txt`・`ReadMe_EN.txt`（`{VERSION}` は版の番号に置き換わる） |
| `BOOTH\` | 商品画像の写真と作る道具（git には入れない） |

共通の設定ファイル：Windows `%APPDATA%\SameView\settings.json`（Mac `~/Library/Application Support/SameView/`）。中身は `style`（unity / blender）・`unity_button`（overlay / toolbar / menu）・`blender_button`（header_right / header_left / topbar / sidebar）

## ライセンス
- Blender の部分：GPL-3.0-or-later（Blender のアドオンは GPL にする決まり。売ってよいが、買った人が中身を配り直すことも認められる）
- Unity の部分：独自ライセンス（購入者本人のみ・再配布禁止。`元\unity\com.ryoevo9.sameview\LICENSE.txt`）。中身は DLL で配り、ソースは含めない
