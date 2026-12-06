# subaru_brz_ZA1JF00A

日本語: [README.ja.md](README.ja.md)

EcuFlash definition for the 2015 JDM BRZ MT, ROM ZA1JF00A.

Author: S.S

**Warning:** This definition was built from the author's own ROM dump. Some tables are unverified against logs, and some cannot be checked from OBD logs at all. Flashing with this definition is at your own risk. The author is not responsible for any damage, injury, or failure resulting from the use of this definition. Always keep a backup of the stock ROM before changing anything.

## Log verification status (as of 2026-12-06)

Checked against a 2016 HKS OB-LINK TYPE-FA20 log and RomRaider OBD logs from 2026-12-05 and 2026-12-06 on this ROM. Details are in each table's `<description>` Log check notes in `ZA1JF00A.xml`.

**Matched the logs**

- Base Timing B (light load; mid load with Timing Compensation Per Cylinder A)
- Timing Compensation Per Cylinder A (mid load, with Base Timing B)
- Primary Open Loop Fueling at high load (about 0.9 g/rev and above)
- CL Fueling Target Compensation A/B (small closed-loop offset; A and B are identical in this ROM)
- Idle Speed Target D during warm-up

**Partial match / consistent but not decisive**

- Timing Compensation A/B (ECT) — all zeros; no contradiction once warm
- Primary Open Loop Fueling Additive — divide-by-additive trend on few samples; meaning still inferred
- Cylinder Fill Percentage — relative-throttle axis looks plausible; high throttle not checked
- Desired Overrun Mass Airflow B — closer than A on overrun-like segments; fuel-cut state and units not confirmed

**Could not decide from these logs**

- Base Timing A (when it is used is not determined)
- Knock Correction Advance Max A (IAM / knock learning not available over OBD)
- Transient Ignition Retard (trend matches tip-in, magnitude does not)

**Not checked / cannot be checked from these OBD logs**

- Most other non-DTC tables (missing OBD parameters, missing operating conditions, or neutral/all-zero data)
- All DTC enable tables (behavior only appears when a fault occurs)
- Examples that need parameters OBD does not provide here: MAF/coolant sensor voltage tables, injector pulse width, AVCS cam angles, per-injector maps, cranking maps, IAM / knock learning, cylinders 2–4 timing

**Open questions left explicit in the definition**

- Source of commanded AFR around 13.6 at light load (fuel map cell is 14.7; seen in 2016 and 2026 logs)
- Meaning of Primary Open Loop Fueling Additive (inferred raw/128 multiplier only)
- Speed Limiting B SI-DRIVE name swap follows public ZA1JA02A; which label is correct on this ROM is not determined (all four speed-limit tables have the same contents here)

## Install

Copy `ZA1JF00A.xml` to `rommetadata\subaru\BRZ\2015\` inside the EcuFlash install folder. On 64-bit Windows, in most cases it is:

`C:\Program Files (x86)\OpenECU\EcuFlash\rommetadata\subaru\BRZ\2015\`

Restart EcuFlash after copying.

Read `ZA1JF00A-definition-list.ja.md` or `ZA1JF00A-definition-list.en.md` before tuning.
