# StepGeomChecker - Free STEP Viewer and 3D Measurement Tool for Windows

<p align="center">
  <b>Free STEP viewer, IGES viewer, STL viewer, and 3D model measurement tool for Windows.</b><br>
  <b>STEPビューワ、IGESビューワ、STLビューワ、3Dデータの計測・確認ツール。</b>
</p>

<p align="center">
  StepGeomChecker is a free Windows desktop tool focused on viewing, measuring, and inspecting STEP / IGES / STL models.<br>
  STEP / IGES / STL の 3Dデータを、表示、断面確認、寸法計測、重量確認、HTMLレポート出力まで実務で扱いやすくするフリーソフトです。
</p>

<p align="center">
  <img alt="Version V3.2" src="https://img.shields.io/badge/Version-V3.2-0a66c2?style=for-the-badge">
  <a href="../../releases"><img alt="Download Releases" src="https://img.shields.io/badge/Download-Releases-2ea44f?style=for-the-badge"></a>
  <a href="https://pandaxp28.github.io/StepGeomChecker/"><img alt="User Manual" src="https://img.shields.io/badge/Manual-JA%20%2F%20EN-f59e0b?style=for-the-badge"></a>
  <a href="http://www.lwj.co.jp/software/stepgeomchecker.html"><img alt="Official Website" src="https://img.shields.io/badge/Website-StepGeomChecker-0a66c2?style=for-the-badge"></a>
  <a href="#license--ライセンス"><img alt="License" src="https://img.shields.io/badge/License-Free%20Software-6f42c1?style=for-the-badge"></a>
</p>

---

## English

**StepGeomChecker** is a free Windows tool for **viewing, measuring, and inspecting** 3D CAD files such as **STEP**, **IGES**, and **STL**.

If you are looking for a **free STEP viewer for Windows** with **section view**, **dimension checking**, **hole checking**, **area / perimeter measurement**, and **HTML reporting**, StepGeomChecker is designed for that workflow.

### Highlights

- Open and inspect **STEP / IGES / STL** models in a Windows GUI
- Use **section view** to check internal geometry
- Check holes in **STEP / IGES** models:
  - normal holes
  - counterbore holes
  - countersink holes
- Filter hole results by hole type, pilot diameter, through / blind / unknown status, counterbore diameter / depth, and countersink outer diameter / angle
- Compare detected hole counts with expected counts
- Review hole totals and individual hole result lists
- Link selected hole results with the 3D view for position confirmation
- Save, reload, and export hole checking results to **CSV**
- Measure:
  - shortest distance between faces
  - cylinder diameter
  - corner radius
  - perimeter and area
  - edge length
  - center-to-center distance
- Use **Shift + click** for edge-priority selection
- Preview edges on hover during measurement
- Manage measurement result lists with memo editing and highlight recall
- Auto-save and restore measurement sessions as **JSON**
- Export measurement and weight information as **HTML reports**
- Set weights for parts and subassemblies
- Use material presets for automatic weight calculation
- Browse **assembly trees** with linked highlight display
- Isolate a selected part or subassembly
- Switch between **perspective** and **orthographic** view
- Use preset views such as **front / right / top / isometric**
- Toggle **wireframe / shaded** display and control transparency
- Export selected parts, subassemblies, or full models to **STEP / IGES / STL**

### V3.2 Update

StepGeomChecker V3.2 expands the viewer and measurement workflow into an assembly and work-instruction environment:

- A redesigned ribbon-based CAD workspace with separate Home, View, Bounds, Inspect/Measure, Assembly, Steps, and Export tasks
- Multi-model assembly editing for STEP / IGES / STL data, including add/delete, fixed/floating state, mouse translation, and rotation
- Mate constraints for coincident, parallel, perpendicular, concentric, distance, and angle relationships
- Save and reopen complete assemblies as **`.sgcassy`** files, including model transforms, visibility, fixed state, mates, measurements, steps, annotations, comments, and thumbnails
- Assembly instruction pages with a scrollable timeline, intermediate insertion, thumbnail updates, comments, and annotations such as text, arrows, assembly arrows, bent arrows, and circles
- Monochrome line-art capture with hidden-line suppression when CAD curves are available, plus assembly-instruction HTML and line-art SVG export
- Rectangular and cylindrical bounding boxes, including cylinder-axis selection
- Mesh-based STL measurement for cylinder diameter, inner diameter, center-to-center distance, and circle-center-to-planar-face distance, with expanded coaxial and coplanar highlights
- DirectX drawing-device selection: Automatic, GPU (Hardware), or CPU (WARP)
- Japanese / English interface and bundled manuals, plus Windows file association for `.sgcassy`

### V2.2.0 Update

StepGeomChecker V2.2.0 adds hole checking for **STEP / IGES** models. The feature supports normal holes, counterbore holes, and countersink holes, with condition-based filtering, expected-count comparison, individual result review, 3D view linkage, result saving, and CSV export.

Hole checking in V2.2.0 is for **STEP / IGES only**. STL, threaded holes, tapped holes, slots, oval holes, 2D drawing comparison, and AI-based manufacturing process judgment are not supported by this feature.

### Typical Use Cases

- Using it as a **STEP viewer** or **IGES viewer** on Windows
- Inspecting internal geometry with section view
- Checking normal holes, counterbore holes, and countersink holes in STEP / IGES models
- Comparing expected hole counts with detected hole counts
- Measuring distances, diameters, radii, perimeter, area, or edge length
- Recording inspection results as HTML reports
- Managing part or subassembly weight information
- Exporting selected geometry for reuse or sharing

---

## 日本語

**StepGeomChecker** は、**STEP**、**IGES**、**STL** などの 3D CAD データを **表示・計測・確認** するための Windows 向けフリーソフトです。

**Windows向けの STEPビューワ** として、形状確認、断面確認、穴チェック、各種寸法計測、外周・面積計測、重量設定、**HTML レポート出力** までを、実務で扱いやすい形でまとめています。

### 特長

- **STEP / IGES / STL** を Windows GUI で表示・計測・確認可能
- **断面表示** により内部形状を確認可能
- **STEP / IGES** モデルの穴チェックに対応
  - 通常穴
  - 座グリ穴
  - 皿穴
- 穴種別、下穴径、貫通 / 止まり / Unknown、座グリ径 / 座グリ深さ、皿外径 / 皿角度による絞り込みに対応
- 期待件数と検出件数の比較に対応
- 穴種別総数と個別穴一覧の確認に対応
- 3D 表示との連動により穴位置を確認可能
- 穴チェック結果の保存、再表示、**CSV 出力** に対応
- 以下の計測に対応
  - 面間の最短距離
  - 円筒径
  - コーナーR
  - 外周・面積
  - エッジ長さ
  - 中心間距離
- **Shift + クリック** によるエッジ優先選択に対応
- 計測時のエッジホバープレビューに対応
- 計測結果一覧のメモ編集、削除、再ハイライトに対応
- 計測セッションを **JSON** で自動保存・復元可能
- 計測結果や重量情報を **HTML レポート** として出力可能
- 部品・サブアセンブリごとの重量設定に対応
- 材料プリセットによる重量自動計算に対応
- **アセンブリツリー** と連動したハイライト表示に対応
- 選択部品やサブアセンブリの **単独表示** に対応
- **透視投影 / 平行投影** を切替可能
- **正面 / 右 / 上 / アイソメ** などの視点へ切替可能
- **ワイヤー / シェーディング** 表示切替と透明度調整に対応
- 選択部品、サブアセンブリ、全体モデルを **STEP / IGES / STL** へ出力可能

### V3.2 更新内容

StepGeomChecker V3.2 では、従来の表示・計測機能に加えて、アッセンブル編集と組立手順書作成のワークフローを強化しました。

- Home、表示、境界BOX、検査・計測、アッセンブル、組立手順、出力に分かれたリボン型CAD画面
- STEP / IGES / STL の複数モデル追加・削除、固定／フロート、マウス移動・回転によるアッセンブル編集
- 一致、平行、垂直、同心円、距離、角度の合致拘束
- モデル変換、表示、固定状態、合致、計測、手順、注釈、コメント、サムネイルを **`.sgcassy`** に保存・再読込
- 横スクロール対応タイムライン、途中工程への差込、サムネイル更新、コメント、文字・矢印・組付矢印・曲げ矢印・丸囲み注釈による組立手順ページ作成
- CAD曲線を利用できる場合の隠線抑制付きモノクロ線画CAP、組立手順HTML、線画SVG出力
- 四角境界BOXと、軸選択に対応した円柱境界BOX
- STLのメッシュ形状を使った円筒径、内径、中心間距離、円中心から平面までの距離計測と、同軸面・同一平面の一括ハイライト
- DirectX描画デバイスを自動、GPU（Hardware）、CPU（WARP）から選択可能
- 日本語／英語UIと同梱マニュアル、`.sgcassy` のWindowsファイル関連付け

### V2.2.0 更新内容

StepGeomChecker V2.2.0 では、**STEP / IGES** モデルを対象とした穴チェック機能を追加しました。通常穴、座グリ穴、皿穴を条件指定で抽出し、期待件数との比較、個別穴一覧、3D 表示との連動、結果保存、CSV 出力に対応しています。

V2.2.0 の穴チェックは **STEP / IGES 専用** です。STL、ネジ穴 / タップ穴、長穴 / 楕円穴、2D 図面との自動照合、AI による加工工程判定は対象外です。

### 主な用途

- **STEPビューワ** や **IGESビューワ** として使いたいとき
- 3Dモデル形状を確認したいとき
- 断面で内部形状を確認したいとき
- STEP / IGES モデルの通常穴、座グリ穴、皿穴をチェックしたいとき
- 期待穴数と検出穴数を比較したいとき
- 距離、径、R、外周、面積などを計測したいとき
- 計測結果を HTML レポートとして残したいとき
- 部品やサブアセンブリの重量を整理したいとき
- 必要部分だけを書き出して再利用したいとき

---

## Quick Links / クイックリンク

- **Download / ダウンロード**  
  [Go to Releases](../../releases)

- **User Manual / マニュアル**<br>
  [日本語](https://pandaxp28.github.io/StepGeomChecker/manual/UserManual.html) / [English](https://pandaxp28.github.io/StepGeomChecker/manual/UserManual.en.html)

- **Official Website / 公式ページ**  
  [LWJ - StepGeomChecker](http://www.lwj.co.jp/software/stepgeomchecker.html)

- **License / ライセンス**  
  See the [License section](#license--ライセンス) below.

---

## Screenshots / スクリーンショット

<table>
  <tr>
    <td align="center"><b>Main View / メイン画面</b></td>

  </tr>
  <tr>
    <td><img src="images/main_UI.png" alt="StepGeomChecker Section View" width="100%"></td>
  </tr>


</table>

---

## Features / 機能一覧

| Feature | English | 日本語 |
|---|---|---|
| STEP / IGES / STL viewing | Open and inspect STEP / IGES / STL models | STEP / IGES / STL を表示・確認 |
| Section view | Inspect internal shape with section display | 断面表示で内部形状を確認 |
| Hole checking | Check normal, counterbore, and countersink holes in STEP / IGES models | STEP / IGES の通常穴・座グリ穴・皿穴をチェック |
| Hole filtering | Filter by hole type, diameter, through / blind / unknown status, counterbore dimensions, and countersink dimensions | 穴種別、径、貫通 / 止まり / Unknown、座グリ寸法、皿穴寸法で絞り込み |
| Hole result management | Compare expected and detected counts, review individual holes, link results with 3D view, and export CSV | 期待件数比較、個別穴一覧、3D連動、CSV出力に対応 |
| Measurement tools | Measure distance, diameter, radius, perimeter, area, and edge length | 距離、径、R、外周、面積、エッジ長さを計測 |
| STL measurement | Approximate diameter, inner diameter, center distance, and circle-center-to-plane distance from mesh geometry | メッシュ形状から直径、内径、中心間距離、円中心・平面間距離を近似計測 |
| Measurement workflow | Use hover preview, edge-priority selection, memos, and highlight recall | ホバー表示、優先選択、メモ、再ハイライトに対応 |
| Session save | Auto-save and restore measurements with JSON | 計測内容を JSON で自動保存・復元 |
| HTML report | Export measurement and weight results to HTML | 計測結果・重量情報を HTML 出力 |
| Weight setup | Set weights for parts and subassemblies | 部品・サブアセンブリ重量を設定 |
| Assembly tree | Browse parts and subassemblies with linked highlight | ツリーから部品・サブアセンブリを確認しハイライト連動 |
| Assembly editing | Add, delete, move, rotate, fix, and float multiple models | 複数モデルの追加・削除・移動・回転・固定／フロートを編集 |
| Mate constraints | Apply coincident, parallel, perpendicular, concentric, distance, and angle mates | 一致・平行・垂直・同心円・距離・角度の合致拘束 |
| Assembly files | Save and reopen complete assembly state as `.sgcassy` | アッセンブル状態を `.sgcassy` で保存・再読込 |
| Assembly instructions | Create step pages, annotations, line-art captures, and HTML instructions | 手順ページ、注釈、線画CAP、組立手順HTMLを作成 |
| Bounding boxes | Show rectangular or axis-aligned cylindrical bounds | 四角または軸指定の円柱境界BOXを表示 |
| Isolation | Isolate selected parts or subassemblies | 選択部品・サブアセンブリを単独表示 |
| View control | Switch projection, view direction, shading, and transparency | 投影方式、視点、表示方式、透明度を切替 |
| DirectX device mode | Select Automatic, GPU (Hardware), or CPU (WARP) drawing | 自動・GPU・CPU（WARP）の描画デバイスを選択 |
| Export | Export full model or selected geometry to STEP / IGES / STL | 全体または選択形状を STEP / IGES / STL へ出力 |

---

## Supported Formats / 対応形式

### Input / 入力
- STEP (.step / .stp)
- IGES (.igs / .iges)
- STL (.stl)
- StepGeomChecker Assembly (.sgcassy)

### Output / 出力
- STEP
- IGES
- STL
- StepGeomChecker Assembly (.sgcassy)
- CSV
- HTML
- SVG

### Hole Checking / 穴チェック

| Format | Support | 日本語 |
|---|---|---|
| STEP / STP | Supported | 対応 |
| IGES / IGS | Supported | 対応 |
| STL | Not supported | 対象外 |

---

## Download / ダウンロード

Please download the latest version from the **Releases** page.  
最新版は **Releases** ページからダウンロードしてください。

**[Download from Releases / Releases からダウンロード](../../releases)**

The V3.2 user manual is available online in Japanese and English.<br>
V3.2 マニュアルは日本語・英語でオンライン閲覧できます。

**[日本語マニュアル](https://pandaxp28.github.io/StepGeomChecker/manual/UserManual.html) / [English User Manual](https://pandaxp28.github.io/StepGeomChecker/manual/UserManual.en.html)**

---

## Website / 公式ページ

The product page is also available on the company website.  
製品ページは当社ウェブサイトにも掲載しています。

**[LWJ - StepGeomChecker](http://www.lwj.co.jp/software/stepgeomchecker.html)**

---

## Notes / 注意事項

- Supported environment is **Windows 10 / 11 64-bit**.  
  対応環境は **Windows 10 / 11 64-bit** です。

- Hole checking in V2.2.0 supports **STEP / IGES only**. STL, threaded holes, tapped holes, slots, and oval holes are not supported.  
  V2.2.0 の穴チェックは **STEP / IGES 専用** です。STL、ネジ穴 / タップ穴、長穴 / 楕円穴は対象外です。

- STL measurements are mesh-based approximations, and their accuracy depends on the tessellation quality of the source STL. Use STEP or IGES when exact CAD geometry is required.
  STL計測はメッシュ形状による近似値で、精度は元STLの分割品質に依存します。正確なCAD形状が必要な場合はSTEPまたはIGESを使用してください。

- Some operations may take time depending on model size and complexity.  
  モデルサイズや複雑さによっては処理に時間がかかる場合があります。

- Please review exported results and measurements according to your workflow.  
  出力結果や計測結果は用途に応じて確認して使用してください。

---

## Environment / 対応環境

- Windows 10 / 11 64-bit

---

## License / ライセンス

This project is distributed as **free software**.  
本ソフトは **フリーソフト** として公開しています。

If you include a license file in this repository, please refer to it for detailed terms.  
詳細条件を記載したライセンスファイルを同梱する場合は、そちらを参照してください。

---

## Feedback / フィードバック

Bug reports, feedback, and suggestions are welcome.  
不具合報告、ご意見、ご要望を歓迎します。
