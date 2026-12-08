# ZA1JF00A 定義の一覧

Author: S.S

`ZA1JF00A.xml` にあるのは、番地と換算をこの ROM で確かめ、EcuFlash でマップとして見えた表だけです。断定できないものは、後半の別表に載せています。

## 確認できた定義

| 表 | データ番地 | 軸 | 見えた内容 |
| --- | --- | --- | --- |
| Primary Open Loop Fueling | `111238` | 負荷 `1111a8` 13列、回転 `1111dc` 23行 | 負荷 0.30〜1.40、回転 800〜7400。換算は 14.7÷(1+x÷128)。負荷 0.80 以下は 14.70（高回転は 14.0 前後）、0.85 以上は約 12.4〜11.3、7400rpm の高負荷は約 10.1。2026-12-06 の加速（負荷約 1.0、5500〜6600rpm）では、指令との差の平均は約 0.4。以前この番地は加算の表だった |
| Base Timing A | `1162c0` | 負荷 `11622c` 14列、回転 `116264` 23行 | 負荷が上がると進角が減る。低回転・高負荷は約 -18 度 |
| Base Timing B | `116498` | 負荷 `116404` 14列、回転 `11643c` 23行 | A と同じ形で、高負荷側の進角が少し大きい |
| Rev Limit (Fuel Cut) | `10cc7c` | 2行 | On Above 7400、Off Below 7200 |
| Speed Limiting A Sport/Sport Sharp | `13c344` | 2行 | 表示 109 / 115 mph（中の値 175 / 185 km/h） |
| Speed Limiting B Sport/Sport Sharp | `13c350` | 2行 | 上と同じ |
| Speed Limiting A Intelligent | `13c35c` | 2行 | 上と同じ |
| Speed Limiting B Intelligent | `13c368` | 2行 | 上と同じ |
| MAF Sensor Scaling | `11e31c` | 電圧 `11e244` 54行 | 0.90V で 0.85g/s から 5.00V で 279.23g/s まで単調増加 |
| MAF Compensation (IAT) | `104e0c` | 温度 `104dcc` 6列、空気量 `104de4` 10行 | 冷間はプラス補正、高温はマイナス補正 |
| Timing Compensation (IAT) | `115274` | 温度 `115234` 16行 | -40℃で 0 度、高温側で最大約 -8 度 |
| MAF Correction After Start (Neutral) | `11ad98` | 水温 `11ad4c` 11列、モード `11ad78` 8行 | モード1・2は冷間 40 g/s から高温 6 g/s。モード3以降は 8 g/s から 4 g/s |
| MAF Correction After Start (In Gear) | `11ae94` | 水温 `11ae48` 11列、モード `11ae74` 8行 | モード1の冷間だけ 35 g/s。それ以外はニュートラルに近い |
| Injector Latency | `112398` | 電圧 `112378` 5列、吸気圧 `11238c` 3行 | 6.5V で 3.24ms、16.5V で 0.49ms。吸気圧 -19.34 / 0 / 19.34 psi の3段は同じ |
| Cranking Fuel IPW Compensation (MAP) | `10d3c4` | 吸気圧 `10d39c` 10行 | 3.56psi で -75.8%、14.70psi で 0%。間はほぼ一定の刻み |
| Coolant Temp Sensor Scaling | `11df4c` | 電圧 `11dedc` 28行 | 0.45V で 248°F（120℃）から 4.67V で -40°F。電圧が上がると温度が下がる |
| Timing Compensation Per Cylinder A | `116cec` | 回転 `116c94` 16列、負荷 `116cd4` 6行 | 負荷 0.30 と 0.50 は 0 度。0.70 以上は 2400rpm 付近から最大 -3.87 度 |
| Timing Compensation Per Cylinder B | `116da4` | 回転 `116d4c` 16列、負荷 `116d8c` 6行 | A と同じ軸で、補正の並びも A と同じ |
| Timing Compensation Per Cylinder C | `116e5c` | 回転 `116e04` 16列、負荷 `116e44` 6行 | 全面 0 度 |
| Timing Compensation Per Cylinder D | `116f14` | 回転 `116ebc` 16列、負荷 `116efc` 6行 | 全面 0 度 |
| Requested Torque B (Accelerator Pedal) | `13cd38` | ペダル `13cc9c` 16列、回転 `13ccdc` 23行 | ペダル 0% は 0。100% では 800rpm で 148.9、高回転側は 200 前後まで増える |
| Requested Torque A (Accelerator Pedal) | `103a18` | ペダル `103990` 16列、回転 `1039d0` 18行 | ペダル 0,10,…,100%。回転 800〜7600。800rpm・100% は 250、7600rpm・100% は 171 |
| Per Injector Pulse Width Compensation A〜H | A `111620`、B `1116e0`、C `1117a0`、D `111860`、E `111920`、F `1119e0`、G `111aa0`、H `111b60` | 噴射時間 A `1115cc` から 0xC0 おき、9列。回転 A `1115f0` から 0xC0 おき、12行 | 噴射時間 1〜17ms、回転 800〜7200。8枚とも生値 64。マップ記述子（A は `b5a14`）の倍率は 0.015625、切片は 0。64 は 1.0000 倍。この定義ファイルの `PerInjectorBRZ` |
| Target Throttle Plate Position Maximum | `13c834` | 要求トルク `13c784` 21列、回転 `13c7d8` 23行 | 要求トルク 0〜1、回転 800〜7400。開度は 0% から最終列で約 102.4% |
| Engine Load Compensation (MP) | `104ed0` | 吸気圧 `104e5c` 14列、回転 `104e94` 15行 | 吸気圧 -11.31〜0.00psi、回転 600〜4800。高真空側は約 +4〜8%、大気圧付近は 0% 前後 |
| Transient Ignition Retard | `116a98` | 負荷 `116a1c` 7列、回転 `116a38` 24行 | 負荷 0.15〜0.70、回転 800〜7400。マップ記述子（`b6f90`）の倍率は 0.3515625、切片は -50。800rpm は -9.92度（生値114）から -0.08度（生値142）。6000rpm 以降、負荷 0.15〜0.30 は生値43で -34.88度、負荷 0.40 は生値85で -20.12度、負荷 0.50 は生値114で -9.92度、負荷 0.60 と 0.70 は生値142で -0.08度。この定義ファイルの `TransientRetardBRZ` |
| Transient Ignition Retard Temperature Compensation | `1169ac` | 水温 `116950` 16列、吸気温 `116990` 7行 | 水温は -40〜230°F（中の値 -40〜110℃）、吸気温は -40〜176°F（中の値 -40〜80℃）。マスは全面 1.0000。中の数は 128。マップ記述子（`b6f74`）の倍率は 0.0078125、切片は 0 なので 128 は 1.0000 倍。この定義ファイルの `TransientRetardTempBRZ` |
| Calculated Torque A | `101fb0` | 負荷 `101f24` 12列、回転 `101f54` 23行 | 負荷 0.10〜1.20、回転 800〜7400。800rpm は 14.01 から始まり、負荷 1.00 以降は 143.32。高回転の低負荷は 40 前後、高負荷は 220 前後 |
| Calculated Torque B | `102260` | 負荷 `1021d8` 11列、回転 `102204` 23行 | 負荷 0.10〜1.10、回転 800〜7400。800rpm は 14.01 から始まり、負荷 0.70 以降は 115.87 |
| Cylinder Fill Percentage | `1075c4` | 回転 `10752c` 16列、スロットル `10756c` 22行 | 回転 800〜6800、スロットル 0〜84%。0% は全面 0。開くほど 100 に近づき、高回転側は低くなる。84% でも高回転は 100 より低い |
| GDI Flow Rate | `1143cc` | 燃圧 `11437c` 6列、MAF電圧 `114394` 14行 | 燃圧 2〜20MPa、電圧 0.60〜5.00V。値はだいたい 0.97〜1.20。単位表示は Flow |
| Ignition Timing Compensation Idle Target In Error Range A | `116740` | 回転誤差 `114de0` 9列、回転変化 `11671c` 9行 | 誤差 -300〜200rpm、回転変化 -20〜20rpm。度はおおよそ -10〜10。カテゴリは ALPHA Idle Control |
| Ignition Timing Compensation Idle Target In Error Range B | `1167f8` | 回転誤差 `1167b0` 9列、回転変化 `1167d4` 9行 | 誤差は -200〜200rpm。A と数字は違う。度はおおよそ -12〜12 |
| Desired Overrun Mass Airflow A | `119a14` | 回転 `119980` 21列、水温 `1199d4` 16行 | 回転 400〜6800、水温 -40〜230°F。水温の行はすべて同じ。400rpm は 1.83、6800rpm は 19.06。画面下の単位は Unknown |
| Desired Overrun Mass Airflow B | `119d60` | 回転 `119ccc` 21列、水温 `119d20` 16行 | 軸は A と同じで、水温の行もすべて同じ。400rpm は 1.52、6800rpm は 9.64。単位は Unknown |
| Idle Speed Target A〜G | A `118b40`、B `118b60`、C `118b80`、D `118ba0`、E `118bc0`、F `118be0`、G `118c00` | 水温 `117fdc` 16行（共通） | 水温 -40〜230°F。A は 1800rpm から 650、B は 1800（86°F で 1650）から 650、C は 1200 から 700、D は 1250 から 650、E と F は同じ中身で 1325 から 700、G は 1200 から 700（104〜158°F が 1050/1000/950/850/750 の段）。決め方は、同じ水温軸の16行の曲線が 32 バイトおきに 7 本並び、`ZA1JF00C.xml`の配置と一致したこと |
| Cranking Fuel Injector Pulse Width A (ECT)_ | `1120a8` | 水温 `10cd78` 16列、段 `11209c` 3行（2・4・5） | 水温 -40〜230°F。段2・4は -40°F で 114.80ms から 230°F で 11.00ms。段5は 268.60ms から 8.80ms。決め方は、確認済みの Cranking Fuel IPW Compensation (MAP) を読む始動プログラム（`57aa2`〜`58660`）がこの5枚を読み、5枚の間隔（0xF8、0x48、0xD8、0x48）が`ZA1JF00C.xml`と一致したこと。共通定義に無い名前なので表の形（3D、ms 換算）はこの定義ファイルに書いた |
| Cranking Fuel Injector Pulse Width B (ECT)_ | `1121a0` | 水温 `10cd78` 16列、段 `112198` 2行（4・5） | 段4は 100.00ms から 11.00ms、段5は 90.00ms から 8.80ms |
| Cranking Fuel Injector Pulse Width C (ECT)_ | `1121e8` | 水温 `10cd78` 16列、段 `1121e0` 2行（4・5） | 段4は 107.40ms から 11.00ms、段5は 179.30ms から 8.80ms |
| Cranking Fuel Injector Pulse Width D (ECT)_ | `1122c0` | 水温 `10cd78` 16列、段 `1122b8` 2行（4・5） | 中身は B と同じ |
| Cranking Fuel Injector Pulse Width E (ECT)_ | `112308` | 水温 `10cd78` 16列、段 `112300` 2行（4・5） | 中身は C と同じ |
| Cranking Fuel Injector Pulse Width F (ECT) | `10dd76` | 水温 `10cd78` 16行 | -40°F で 114.80ms、14°F で 124.00ms、230°F で 11.50ms。同じ始動プログラムが読む ms 換算の水温曲線はこれ1本 |
| Front Oxygen Sensor Scaling | `11e428` | 電流 `11e3f4` 13行 | -0.75mA で 12.17、0.00mA で 14.70、0.30mA 以上で 20.28 の A/F。13行の曲線は 2 本あるが、プログラムから読まれているのは `11e428` だけ（`4d074` 経由）。`11e490` はどこからも読まれていない予備 |
| Timing Compensation A (ECT) | `1151f2` | 水温 `114b30` 16行 | 水温 -40〜230°F で全面 0.00 度。プログラムが B と続けて読む組（`6a5d4`）。A-B の距離 0x10、軸との距離 0x6C2 が`ZA1JF00C.xml`と一致 |
| Timing Compensation B (ECT) | `115202` | 水温 `114b30` 16行 | 全面 0.00 度 |
| CL Fueling Target Compensation A (Load) / B (Load) | A `1138ac`、B `1139f8` | A は負荷 `113854` 11列・回転 `113880` 11行、B は負荷 `1139a0`・回転 `1139cc` | A は B と同じバイト。負荷 0.20〜1.20、回転 800〜5600。800rpm は -0.029、回転が上がるほどマイナスが増え、5200rpm 以上は -0.294、高負荷側は -0.441（A/F の加算）。プログラム `5e7b4` が A、`5e7c2` が B を読み、RAM のフラグ（`fff8c917`）が 0 のとき A、それ以外は B |
| Intake Cam Advance Angle Base AVCS_ | `12201c` | 負荷 `121f98` 12列、回転 `121fc8` 21行 | 負荷 0.15〜1.00、回転 800〜6800。800rpm は全面 0 度、2200〜3200rpm の負荷 0.90 以上で最大 37 度、6800rpm の負荷 0.90 以上は 0 度。吸気カムのプログラム（`8dc88`）が読む 12×21 |
| Exhaust Cam Retard Angle Base AVCS_ | `121a48` | 負荷 `1219c4` 12列、回転 `1219f4` 21行 | 負荷 0.15〜1.00、回転 800〜6800。低回転・低負荷は 0 度、2400〜2800rpm の負荷 0.70〜0.80 で最大 50 度、4800rpm 以上の低負荷は 40 度、高負荷側は 20 度以下。排気カムのプログラム（`9022a`）が読む 12×21。この ROM では 1 バイト・-40 の換算なので、共通定義（2 バイト）は使わず、この定義ファイルに `RetardBRZ(degrees)u8` を書いた |
| Intake Cam Advance Angle High Blend AVCS_ | `121bf8` | 負荷 `121b58` 16列、回転 `121b98` 24行 | 混ぜ率 `fff81180` が 0.4 以上のとき、吸気のプログラム `8dc88` が読む。0.3 未満は Low Blend。0.3 以上 0.4 未満は前回の選択。負荷 0.15〜1.40、回転 800〜7400。1 バイト（x-40）で -10〜37 度。Low Blend と 384 バイトのうち 56 バイトが違う。0.7 でこの組、0.0 で Low Blend。Safe か Normal かは付いていない |
| Intake Cam Advance Angle Low Blend AVCS_ | `121e18` | 負荷 `121d78` 16列、回転 `121db8` 24行 | 混ぜ率 0.3 未満で読む。軸と換算は High Blend と同じ |
| Exhaust Cam Retard Angle High Blend AVCS_ | `1221f8` | 負荷 `122158` 16列、回転 `122198` 24行 | 同じ混ぜ率の条件で、排気のプログラム `9022a` が読む。2 バイト（x*0.0015258789）で 0〜50 度。Low Blend と中身は違う。この定義ファイルの `RetardBRZ(degrees)u16` |
| Exhaust Cam Retard Angle Low Blend AVCS_ | `122598` | 負荷 `1224f8` 16列、回転 `122538` 24行 | 混ぜ率 0.3 未満で読む。軸と換算は High Blend と同じ |
| Cranking Fuel IPW Compensation A (RPM) | `110a34` | 回転 `110a04` 5列、水温 `110a18` 7行 | 回転 115〜515（100 刻み）、水温 -22〜32°F。全面 0.0%。この形（5×7）の表は 1 枚だけ |
| GDI Firing Angle Cold Idle / High Load Cold / High Load Hot / Low Load Cold / Low Load Hot | `110198`、`1102c4`、`1103f0`、`11051c`、`110648` | 負荷 11列・回転 17行。順に負荷 `110128` `110254` `110380` `1104ac` `1105d8`、回転 `110154` `110280` `1103ac` `1104d8` `110604` | 負荷 0.20〜1.20、回転 800〜7200。800rpm は負荷 0.70 まで 320 度、0.80 以上は 300 度。3600rpm は全面 300 度。7200rpm は低負荷 320 度から高負荷 370 度。5 枚の中身は同じ。データ番地は `110198` から 0x12C おきで、`ZA1JF00C.xml`の間隔と同じなので、その並びのまま名前を付けた。どの条件で何枚目を読むかは、クランキング A〜E の文字と同じで並び順 |
| Total Injection Ratio Port Cold / Hot / Warm | Cold `110afc`、Hot `110bcc`、Warm `110c9c` | 負荷 12列（Cold `110aa4`、Hot `110b74`、Warm `110c44`）、回転 10行（`110ad4`、`110ba4`、`110c74`） | 負荷 0.10〜1.20、回転 600〜5200。3 枚の中身は同じで、比は 0〜0.50。`5972c` が `fff892cc` を 55・60・75・80 と比べる。55 未満なら `fff8a2a2` を 1 にし、`59836` が Cold を読む。60 以上ではそのフラグを 0 にする。80 以上なら `fff8a2a4` を 1、75 未満なら 0。Hot を読むのは `fff8a2a3` と `fff8a2a4` が両方 1 のときだけ（`5984c`）。同じ関数は `fff8a2a3` に毎回 0 を書く。定数 100.0（`10c494`）と 95.0（`10c498`）を、プログラム内の -120.0（`597f4`）と比べていて、結果は常に 0。したがって Hot は読まれず、60 以上で使うのは Warm（`59856`）。`fff8a286` が 0、`fff8a29e` が 1、`fff891d0` が 1、または `fff8a288` が 1 でないときは 3 枚とも使わない。`fff892cc` へ書くのは `4a170` で、中身は `fff87fa8` のコピー。センサの換算表から来るかは未追跡。以前のメモの `fff8a2e2` は 0x40 ずれた番地だった |
| 故障コード（P と U）197個 | 記録の先頭バイト。先頭は `11bff0`。P0300 は記録が 2 件（`11bff0` と `11bffc`）。2件目の表名は末尾が 2 | 1バイト。0 が disable（オフ）、1 が enabled（オン） | 197個のうち disable（オフ）は 69 個。残り 128 個は enabled。記録は 12 バイトで `11bff0` から 198 件。P0300 だけ記録が 2 件なので、197 + 1 = 198。プログラムは先頭が 1 のときだけその記録を使う。共通定義に名前が無かった P0504 は、この定義ファイルに名前と換算を書いた。P2158、P2270、P2271 は記録に番号が無いので定義から外した |

## 断定できない

定義ファイルからは外しました。場所が決まっていないものは不明と書きます。

| 表 | データ番地 | 理由 |
| --- | --- | --- |
| Injector Flow Scaling | 不明 `10ed28` | 流量の定数が1か所に定まらなかった。`10ed28` の中身は 50.0 で、それらしい値だが証明できていない |
| MAF Compensation A/B (IAT) | 定義に無し | この ROM の定義は MAF Compensation (IAT) だけを参照している |
| Manifold Pressure Sensor Scaling | 不明 `11f860` | 倍率と切片の組が多数あり、まだ 1 か所に絞れていない。`11f860` の中身は 0.0 で、この ROM の換算ではない |
| Knock Correction Advance Max A | 不明 `119c44` | 共通定義 `32BITBASE.xml` は負荷16×回転18、`ZA1JF00C.xml` は負荷14×回転23。この ROM の 14×23 は Base Timing A/B と `117064`。燃料マップは `111238` の 13×23。16×18 は要求トルク A だけ。ノック上限の表はこの形では特定していない。`117064` はノックにしていない |
| 以前の Primary Open Loop Fueling | `117064` | 負荷 `116fd0` 14列、回転 `117008` 23行。空燃比で読むと低負荷 14.70、高負荷は 11.6〜13.7。負荷 1.0 の 6400〜6800rpm は約 13.7〜14.0。2026-12-06 の同じ運転点の指令は約 11.2〜11.5 で、燃料マップではない。加算にもノックにもしていない |
| Primary Open Loop Fueling Additive | 定義に無し | 0 起点の加算に見えていたのは `111238` だけで、それは燃料マップ。同じ形の `111408` は 128 を 1.00 とする倍率で、加算の式では中立が 1.00 の足し算になる。この ROM に 0 起点の加算表は残っていない |
| Tip-in Enrichment Compensation（18 点曲線） | 不明 `10efec`、`10f058`、`10f07c`、`10f09c` | `6523c` は `fff8b3ff` が 1 のとき記述子 `b5148`（`10efec`）と `b5170`（`10f07c`）、1 でないとき `b515c`（`10f058`）と `b5184`（`10f09c`）を `11358` で読む。`10efec` と `10f058` の 18 点は同じバイトで、x*0.004 だと 0.924ms から 2.424ms。軸 `10efa4` と `10f010` も同じ（0, 0.98, 1.95, …, 31.3）。`10f07c` と `10f09c` も同じで、16 点とも生値 0x2000。以前の「片方は全部 0」は、この ROM の中身とは違う。フラグを読むのは `4ef2c`、`4f712`、`4fbf8`、`5bc56`、`5bf80`、`64c82`、`6523c`。どれも読みだけで、直接の書き込みは見つかっていない。A と B のどちらがどちらかは決まらない |
| Solenoid Control / Solenoid Duty | 不明 | 7×5 の未使用マップは `107f9c` の 1 枚だけ。2 つの名前を 1 枚に載せられない |
| Injector Flow Scaling BRZ | 不明 | Injector Flow Scaling と同じで、流量の定数はまだ 1 か所に絞れていない |
| CL to OL Transition with Delay (Accelerator) / (Base Pulse Width)、CL Delay | 不明 | 番地はまだ 1 か所に絞れていない |
| A/F Learning #1 Limits、A/F Learning #1 Airflow Ranges A/B | 不明 | 番地はまだ 1 か所に絞れていない |
| Hotstart Enrichment | 不明 | 番地はまだ 1 か所に絞れていない |
| GDI Pressure Target A/B、GDI Pressure Multiplier A/B | 不明 | 番地はまだ 1 か所に絞れていない |
| Intake Duty Correction A〜D、Exhaust Duty Correction A〜D | 不明 | 番地はまだ 1 か所に絞れていない |
| AFR Sensor Heater Duty Cycle A/B、AFR Sensor Heater Protection | 不明 | 番地はまだ 1 か所に絞れていない |
| Intake Temp Sensor Scaling | 不明 | 番地はまだ 1 か所に絞れていない |
| 1D の定数（回転や負荷のしきい値） | 不明 | 同じ数値の候補が多く、番地はまだ特定できていない |
