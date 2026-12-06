# subaru_brz_ZA1JF00A

2015年前期D型の JDM BRZ MT、ROM ZA1JF00A 用の EcuFlash 定義ファイルです。

Author: S.S

**Warning:** この定義は作者本人の ROM ダンプから作っています。ログで未検証の表があり、OBD ログでは原理的に確認できない表もあります。この定義を使った書き込みは自己責任です。この定義の使用によって生じた損害、傷害、故障について、作者は責任を負いません。ROM を変更する前に、必ず純正 ROM のバックアップを取ってください。

## ログ照合の状態（2026-12-06 時点）

2016年の HKS OB-LINK TYPE-FA20 ログと、この ROM で取った 2026-12-05 / 2026-12-06 の RomRaider OBD ログで照合しました。表ごとの根拠は `ZA1JF00A.xml` の各 `<description>` にある Log check を見てください。

**ログと一致**

- Base Timing B（軽負荷。中負荷は Timing Compensation Per Cylinder A 込み）
- Timing Compensation Per Cylinder A（中負荷、Base Timing B と合算）
- Primary Open Loop Fueling の高負荷（おおよそ 0.9 g/rev 以上）
- CL Fueling Target Compensation A/B（小さな閉ループ補正。この ROM では A と B の中身は同じ）
- Idle Speed Target D（暖機中）

**一部一致 / 矛盾なしだが断定しない**

- Timing Compensation A/B (ECT) — 全面 0。暖機後は矛盾なし
- Primary Open Loop Fueling Additive — 少数点で「表÷Additive」が近い。意味づけは推定のまま
- Cylinder Fill Percentage — 相対スロットル軸は妥当に見える。高開度は未照合
- Desired Overrun Mass Airflow B — A より近い。フューエルカット中かと単位は未確認

**判定不能**

- Base Timing A（使われる条件は未確定）
- Knock Correction Advance Max A（IAM・ノック学習が OBD に無い）
- Transient Ignition Retard（踏み込みの傾向は合うが量が合わない）

**未検証 / OBD ログでは確認できない**

- 上記以外のほとんどの非 DTC 表（項目不足、条件不足、または全面中立／0）
- DTC 有効化の表すべて（故障が起きたときしか動作が分からない）
- 例: MAF／水温センサ電圧、噴射時間、AVCS カム角、Per Injector、クランキング、IAM／ノック学習、2〜4 番シリンダーの点火

**定義に明示したままの未解決点**

- 軽負荷で指令空燃比が約 13.6 になる出どころ（燃料マップの同じセルは 14.7。2016 と 2026 の両方で出ている）
- Primary Open Loop Fueling Additive の意味（生値÷128 の倍率表示は推定）
- Speed Limiting B の SI-DRIVE 名の入れ替えは公開 ZA1JA02A に合わせたもの。この ROM でどちらが正しいかは未確定（4 表とも中身は同じ）

## 入れ方

`ZA1JF00A.xml` を、EcuFlash をインストールしたフォルダの中の `rommetadata\subaru\BRZ\2015\` へコピーしてください。64ビット Windows では、多くの場合は以下です。

`C:\Program Files (x86)\OpenECU\EcuFlash\rommetadata\subaru\BRZ\2015\`

コピーしたあと、EcuFlash を再起動してください。

調整の前に `ZA1JF00A-definition-list.ja.md` または `ZA1JF00A-definition-list.en.md` を読んでください。
