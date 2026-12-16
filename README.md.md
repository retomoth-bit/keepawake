# Keepawake

ノートPCの蓋を閉じても、作業（アップロードや書き出しなど）を止めずに続けさせる小さなアプリ。
ノート1台での持ち運びに便利です。**macOS（Intel / Apple Silicon）と Windows（x64）に対応**。

*English below ↓*

---

## ⚠️ はじめに（大切）

これは個人が作った**署名なしの無料アプリ**です。そのため初回だけ、macOSの警告を手動で許可する
必要があります（下記手順）。**無保証・自己責任**でご利用ください。作者は本アプリの使用によって
生じたいかなる不具合・損害についても責任を負いません。不安な方は、Mac App Storeの
「Amphetamine」など署名済みの無料アプリのご利用をおすすめします。

---

## ダウンロード

右の [Releases](../../releases) から、お使いのOSのファイルをダウンロードして解凍してください。
- **Mac**: `Keepawake配布.zip`（中に `Keepawake.app`）
- **Windows (x64)**: `Keepawake-Windows.zip`（中に `Keepawake.exe`）

## 使い方（Mac）

1. `Keepawake.app` をダブルクリック。

2. 初回だけ「開けません（開発元を確認できない）」と出ます。あわてず:
   - 「完了」を押す
   - アップルメニュー →「システム設定」→「プライバシーとセキュリティ」を開く
   - 下の方の『"Keepawake" は開けませんでした』の横の **「このまま開く」** を押す
   - Macのパスワード（またはTouch ID）で許可

3. もう一度パスワードを聞かれたら入力（初回セットアップです）。

4. ブラウザが開き、まんなかに丸が出ます。
   - 丸を押して **灯る** ＝ 蓋を閉じても動き続ける（覚醒）
   - もう一度押して **消える** ＝ 通常どおりスリープ（休止）

初回だけパスワードを2回聞かれます。次回からはダブルクリックだけで開きます。

## 使うときの注意

- 蓋を閉じたまま長く使うと本体が熱くなります。風通しのよい場所に置いてください。
- 電源を挿さないと電池を使い切ります。長く使うときは電源に挿してください。
- 外部モニターを使うときは、macOS標準のクラムシェルモードで動くので、このアプリは不要です。

## 使い方（Windows）

1. `Keepawake.exe` をダブルクリック。

2. 初回だけ、青い画面「**Windows によって PC が保護されました**」が出ることがあります。
   署名のない個人作成アプリのための警告です。あわてず:
   - **「詳細情報」** をクリック
   - 下に出る **「実行」** をクリック

3. ブラウザが開き、まんなかに丸が出ます。
   - 丸を押して **灯る** ＝ 蓋を閉じても動き続ける（覚醒）
   - もう一度押して **消える** ＝ 通常どおりスリープ（休止）

管理者権限は不要です。初回のSmartScreen警告を一度許可すれば、次回からはダブルクリックだけで開きます。

## 使うときの注意（Windows）

- 蓋を閉じたまま長く使うと本体が熱くなります。風通しのよい場所に置いてください。
- 電源を挿さないと電池を使い切ります。長く使うときは電源に挿してください。
- 会社支給など管理されたPC（グループポリシーで電源プランが固定されている）では、
  蓋を閉じたときの動作を変更できず、覚醒が効かない場合があります。

## 仕組み

- **Mac**: macOS標準の `pmset -a disablesleep 1/0` を切り替えているだけです。
- **Windows**: 覚醒中だけ、電源プランの「蓋を閉じたときの動作」を一時的に「何もしない」に
  変更し、あわせてスリープを抑止します。休止・終了・異常終了のいずれでも、変更前の設定へ
  自動で復元します（変更前の値を保存し、起動時にも復旧）。

丸を「消す（休止）」にすれば通常状態に戻ります。使っていないとき（休止＆画面を閉じた状態）は、
内部のプログラムが自動で終了します。

## 自分でビルドする（任意・上級者向け）

`server.js` と `build-app.command` を同じフォルダに置き、`bash build-app.command` を実行すると、
`Keepawake.app`（Mac）と `Keepawake-Windows.zip`（Windows x64 の単体 `Keepawake.exe`）が
生成されます（[bun](https://bun.sh) を使用。Windows版は Mac 上からクロスコンパイル）。
Windows 版をスキップしたいときは `SKIP_WIN=1 bash build-app.command`。

---
---

# Keepawake (English)

A small app that keeps your laptop running with the lid closed, so tasks like uploads or
exports don't stop when you close it. Handy for carrying a single laptop around.
**Works on macOS (Intel / Apple Silicon) and Windows (x64).**

---

## ⚠️ Please read first

This is a **free, unsigned app made by an individual**. Because it isn't signed, you'll need to
approve a macOS warning by hand the first time (steps below). Use it **at your own risk, with no
warranty** — the author is not responsible for any problems or damage arising from its use.
If you'd rather avoid the warning, a signed free app such as **Amphetamine** on the Mac App Store
is a good alternative.

---

## Download

From [Releases](../../releases), download the file for your OS and unzip it.
- **Mac**: `Keepawake配布.zip` (contains `Keepawake.app`)
- **Windows (x64)**: `Keepawake-Windows.zip` (contains `Keepawake.exe`)

## How to use (Mac)

1. Double-click `Keepawake.app`.

2. The first time, macOS will say it can't be opened (unidentified developer). Don't worry:
   - Click "Done"
   - Open the Apple menu → **System Settings** → **Privacy & Security**
   - Scroll down and click **"Open Anyway"** next to the message about "Keepawake"
   - Authorize with your Mac password (or Touch ID)

3. If asked for your password again, enter it (this is the one-time setup).

4. Your browser opens with a circle in the middle.
   - Press it so it **glows** = stays awake even with the lid closed
   - Press again so it **dims** = sleeps normally

You'll be asked for your password twice on the first run only. After that, just double-click.

## Notes

- Running with the lid closed for long periods makes the Mac warm. Keep it somewhere well-ventilated.
- It won't sleep, so on battery it will drain. Keep it plugged in for long sessions.
- With an external monitor, macOS's built-in clamshell mode already handles this, so the app isn't needed.

## How to use (Windows)

1. Double-click `Keepawake.exe`.

2. The first time, you may see a blue screen: **"Windows protected your PC"**. This is the
   warning for an unsigned, individually-made app. Don't worry:
   - Click **"More info"**
   - Click **"Run anyway"**

3. Your browser opens with a circle in the middle.
   - Press it so it **glows** = stays awake even with the lid closed
   - Press again so it **dims** = sleeps normally

No administrator rights are required. Once you allow the first SmartScreen prompt, later launches
are just a double-click.

## Notes (Windows)

- Running with the lid closed for long periods makes the PC warm. Keep it well-ventilated.
- It won't sleep, so on battery it will drain. Keep it plugged in for long sessions.
- On managed/corporate PCs where the power plan is locked by Group Policy, the lid-close action
  may not be changeable, so keep-awake may not take effect.

## How it works

- **Mac**: it simply toggles the built-in macOS setting `pmset -a disablesleep 1/0`.
- **Windows**: while awake, it temporarily sets the power plan's "when I close the lid" action to
  "Do nothing" and also suppresses sleep. On dim/exit/crash it automatically restores the previous
  setting (the original value is saved to disk and also recovered on startup).

Dimming the circle returns things to normal. When it isn't in use (dimmed and the page closed),
the small helper process quits itself automatically.

## Build it yourself (optional, advanced)

Put `server.js` and `build-app.command` in the same folder and run `bash build-app.command` to
generate `Keepawake.app` (Mac) and `Keepawake-Windows.zip` (a standalone `Keepawake.exe` for
Windows x64, cross-compiled from the Mac). Uses [bun](https://bun.sh). To skip the Windows build,
run `SKIP_WIN=1 bash build-app.command`.

---

無保証 / No warranty: This software is provided "as is", without warranty of any kind.
