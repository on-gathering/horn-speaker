# horn-speaker

# A portable, 3D-printable straight horn (φ900 × 1500 mm)
# 持ち運べる、3Dプリントのストレートホーン（口径900mm × 長さ1500mm）

Part of the installation 「集まれる身体」 / インスタレーション「集まれる身体」の一部です。

> **Status: experimental / 実験中**
> The acoustic performance has **not been measured yet**. All numbers below are design values or calculations.
> 音響性能は、**まだ測っていません**。以下の数字は、設計値か、計算値です。

---

## 1. What this is / これは何か

**EN**
A straight (exponential) horn for a compression driver, designed to be 3D-printed, taken apart, and carried.
The mouth is 900 mm wide and the horn is 1500 mm long. It is split into four quarter shells, joined along bolted flanges, plus one single-piece throat part.
It is designed to fit the TOA TU-730A driver (JIS C 5504, 1-3/8"-18 thread). Other drivers with the same thread may work, but this is untested.

**JP**
圧縮型ドライバー用の、ストレート（指数型）ホーンです。3Dプリントで作り、分解して、持ち運べるように設計しています。
口径は900mm、長さは1500mmです。縦に4分割した殻を、ボルト止めのフランジでつなぎ、喉の部分は、1つの部品にしています。
TOAのTU-730A（JIS C 5504、1-3/8インチ・18山のねじ）に合わせています。同じねじのドライバーなら、使える可能性がありますが、試していません。

## 2. Why / 背景

**EN**
This horn is part of an installation about making infrastructure for gathering portable and shareable.
Big loudspeakers and signs are heavy, costly, and hard to set up. Opening the data is one way to make them easier to build and carry.

**JP**
このホーンは、「集まるための道具を、持ち運べて、共有できるものにする」ことを考える、インフラのインスタレーションの一部です。
大きな拡声器や看板は、重く、高価で、設置も大変です。そのため、データを公開して、作りやすく、運びやすくします。

## 3. Design values / 設計値

| Item / 項目 | Value / 値 | Note / 備考 |
|---|---|---|
| Mouth diameter / 口径 | 900 mm | |
| Length / 長さ | 1500 mm | |
| Throat diameter / 喉径 | 30 mm | assumed; check your driver / 仮の値。ドライバーで確認 |
| Profile / 形 | exponential / 指数型 | r(x) = 15 mm × e^(2.267 × x[m]) |
| Flare cutoff / ホーンが効き始める周波数 | about 124 Hz | calculated / 計算値 |
| Stations / 断面の直径 | 30 / 117 / 241 / 455 / 900 mm | |
| Wall / 壁 | 3 mm (wall loops 4) | |
| Material / 材料 | PETG (planned / 予定) | |
| Weight / 重さ | about 10–12 kg | estimate, not measured / 推定。未測定 |
| Filament / フィラメント | about 10–12 kg | estimate incl. failures / 失敗分を含む推定 |
| Print time / 印刷時間 | about 150–220 h | estimate (Bambu Lab H2D) / 推定 |

**Driver note / ドライバーについて**
The TU-730A is specified for 200 Hz and above. Use a **high-pass filter around 150–200 Hz** to protect the driver.
TU-730Aは、200Hz以上が仕様です。ドライバーを守るため、**150〜200Hzあたりで、低域をカット**してください。

## 4. Repository layout / 構成

```
stl/      STL files, one per part / 部品ごとのSTL
LICENSE
README.md
```

More folders (for example CAD source files or a build guide) may be added later.
CADの元データや、作り方の文書などは、追加予定です。

**Part names / 部品名**
Part names are written in the file names. The number of copies to print is written in the file name or in this README.
部品名は、ファイル名に書いてあります。印刷する数は、ファイル名か、このREADMEに書いてあります。

## 5. Print settings (starting point) / 印刷設定（出発点）

Tested printer: Bambu Lab H2D (build volume 325 × 320 × 325 mm). / 使用機：Bambu Lab H2D

- Material: PETG. Dry the filament first (about 65 °C, 6–8 h). / PETG。先に乾燥（約65℃、6〜8時間）
- Layer height: 0.20 mm
- Wall loops: 4 (a 3 mm wall becomes almost solid) / 壁4周（3mm壁が、ほぼ詰まります）
- Top / bottom shell layers: 5
- Infill: 15–20% gyroid; 100% around the flange bolt holes, the throat part, and the thread adapter / フランジのボルト穴の周り、喉、ねじ部は100%
- Nozzle 245–255 °C, bed 70–75 °C, part fan 30–50%
- Anti-tipping ribs: tall, narrow parts can fall over while printing, so some parts include thin vertical ribs on the inside as part of the model. Cut or break them off after printing and sand the surface smooth. / 倒れ止めのリブ：背が高く細い部品は、印刷中に倒れることがあります。そのため、一部の部品には、内側に、細い縦長のリブを、モデルの一部として付けています。印刷後に、切り取るか折って、表面を研磨してください。
- Do not heat the chamber for PETG. / PETGではチャンバー加熱は不要

These are starting values. Print a small test piece first. / 出発点の値です。先に、小さい試験片で確かめてください。

## 6. Assembly overview / 組み立ての流れ

1. **Print the tiles.** Each tier is about 300 mm tall. The last tier is split into 45° pieces so that it fits the build plate.
   **タイルを印刷する。** 1段は、約300mmです。最後の段は、プレートに収まるよう、45°ずつに分けています。
2. **Bond the tile seams** with 2-part epoxy (recommended). Use a half-lap joint or a butt joint with an outer strap rib. Fill and sand the inside.
   **タイルの継ぎ目を、2液エポキシで接着する（推奨）。** ハーフラップか、突き合わせに外側の補強帯を付けます。内側は、パテで埋めて、研磨します。
3. **Join the four quarter shells** along the flanges with **M4 × 15 mm bolts, M4 nuts, and large 12 mm washers (1 mm thick)**. This build uses **no heat-set inserts and no gasket**.
   **4枚の殻を、フランジでつなぐ。** **M4 × 15mmのボルトと、M4のナット、大きめの直径12mm・厚さ1mmのワッシャー**を使います。この組み方では、**インサートも、ガスケットも使いません**。
4. **Pipe joint and strap.** A printed saddle-shaped joint sits under the horn, and a cam-buckle strap around the shell holds the joint in place. A pipe plugs into the joint. The strap tends to slide toward the throat, so a stopper rib on the shell helps.
   **パイプのジョイントと、ベルト。** 印刷した、サドル状のジョイントを、ホーンの下に当て、殻に巻いた、カム式バックルのベルトで、ジョイントを留めます。パイプは、このジョイントに差し込みます。ベルトは、喉の側へ滑るので、殻にストッパーのリブがあると、役に立ちます。
5. **Fit the throat part and the driver adapter** (1-3/8"-18). Use a metal adapter for the thread.
   **喉のパーツと、ドライバー用のアダプターを付ける。** ねじ部には、金属のアダプターを使います。
6. **Set it up.** Fix the pipe to a stand or a base. For stability, read the Safety section. A two-point support (a beam under the horn, clamped to a pole at the center of gravity) is another option that is not tested here.
   **設置する。** パイプを、スタンドか、土台に固定します。安定のため、「安全について」を、読んでください。2点支持（ホーンの下の梁を、重心の位置でポールにクランプする方法）も、考えられますが、ここでは、試していません。

## 7. Bill of materials (summary) / 部品表（概要）

- M4 × 15 mm bolts (stainless recommended), M4 nuts (nylon-insert recommended), 12 mm × 1 mm washers
- 2-part epoxy, filler and primer
- Cam-buckle strap (25 mm wide), for the pipe joint
- Galvanized steel pipe, outer diameter 31.8 mm (the printed pipe joint is made for this size), and a stand or base
  メッキ（亜鉛めっき）の鋼管、外径31.8mm（印刷したパイプのジョイントは、このサイズに合わせています）と、スタンドか土台
- Metal driver adapter (1-3/8"-18)
- Safety lanyard
- (Optional) Turnbuckle, rubber sheet

## 8. Safety / 安全について

**Please read this before you build or use it. / 作る前、使う前に、必ず読んでください。**

- **Hearing / 聴覚:** Horn loudspeakers are very loud. At about 20 W, the level in front of the horn is roughly 120 dB at 1 m and roughly 103 dB at 10 m (estimates). Keep people out of the front area within 10 m, and wear hearing protection when you adjust it.
  ホーンは、とても大きな音が出ます。約20Wで、ホーンの正面は、1mで約120dB、10mで約103dBです（推定）。正面の10m以内に人を入れず、調整のときは、耳を守ってください。
- **Falling / 転倒:** The horn weighs about 10–12 kg and has a large area that catches wind. A tall pole can tip over. Do not use it in strong wind. Use a wide base, ballast, and guy lines.
  ホーンは約10〜12kgで、風を受ける大きな面があります。高いポールは、倒れる恐れがあります。強風の日は使わず、広い底、重り、ロープで、固定してください。
- **Parts coming off / 落下:** Use a safety lanyard between the horn and the support. Check the strap, bolts, and nuts before each use. A strap can slip on a conical shell.
  ホーンと支えの間に、落下防止のワイヤーを付けてください。使う前に、ベルトと、ボルト、ナットを、毎回確認してください。円すい形の殻の上では、ベルトが滑ることがあります。
- **Driver protection / ドライバーの保護:** Use a high-pass filter. Do not drive the driver into distortion.
  ハイパスフィルターを使い、音が割れる大きさまでは、上げないでください。
- **Electrical / 電気:** If you power an amplifier from a portable power station, use correct polarity and a fuse.
  ポータブル電源で、アンプを動かす場合は、極性を確認し、ヒューズを入れてください。
- **Rules / 規則:** Check local rules on noise and on using public places.
  騒音や、公共の場所の使用に関する、地域の規則を、確認してください。

**No warranty. / 無保証。** You build and use this at your own risk. / 作る人、使う人の、自己責任です。

## 9. Known issues / 未解決のこと

- Acoustic performance (frequency response, directivity, sensitivity) is not measured. / 音響性能は、未測定です。
- The flange bolt pitch is still being tested. No gasket is used, so the air-tightness of the flange seams is not verified. / フランジのボルトの間隔は、試験中です。ガスケットは使っていないので、フランジの継ぎ目の気密は、未確認です。
- The throat diameter is an assumption. / 喉径は、仮の値です。
- The strap-and-joint mount has been tried only indoors. Long-term strength of the PETG parts under load is not verified. / ベルトとジョイントの取り付けは、屋内でしか、試していません。PETG部品の長期の強度は、未確認です。

## 10. License / ライセンス

**Design files and documentation: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)**
You may share and adapt this work, including for commercial use, if you give credit and share your changes under the same license.
図面、3Dデータ、文書は、**CC BY-SA 4.0**です。出典を示し、改良版を、同じ条件で公開すれば、共有も、改変も、商用利用も、できます。

## 11. Credits and notes / 謝辞と注記

- The design was informed by commercial straight and reflex horns (for example, TOA TH-750 and Unipex straight horns). This project is **not affiliated with** or endorsed by TOA or Unipex. Product names are used only to describe compatibility.
  商用のストレートホーンやリフレックスホーン（TOA TH-750や、ユニペックスのストレートホーンなど）を、参考にしています。このプロジェクトは、TOAやユニペックスとは、関係がありません。製品名は、適合の説明のためだけに使っています。
- Contact / 連絡先: Instagram — [`@________489273`](https://www.instagram.com/________489273/)
- Issues and improvements are welcome. / 質問や改良は、歓迎します。
