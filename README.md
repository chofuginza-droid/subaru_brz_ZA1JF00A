# subaru_brz_ZA1JF00A

日本語: [README.ja.md](README.ja.md)

EcuFlash definition for the 2015 JDM BRZ MT, ROM ZA1JF00A.

Author: S.S

Use at your own risk. The author is not responsible for any damage, injury, or failure resulting from the use of this definition.

Copy `ZA1JF00A.xml` to `rommetadata\subaru\BRZ\2015\` inside the EcuFlash install folder. On 64-bit Windows, in most cases it is:

`C:\Program Files (x86)\OpenECU\EcuFlash\rommetadata\subaru\BRZ\2015\`

Restart EcuFlash after copying.

Read `ZA1JF00A-definition-list.ja.md` or `ZA1JF00A-definition-list.en.md` before tuning.

**Warning:** Before changing the ROM, always keep a backup.

## Sample maps

Stock ROM, Ver.1.80r1.

### Primary Open Loop Fueling

![Primary Open Loop Fueling](images/primary-open-loop-fueling.png)

### Base Timing B

The lookup is stored at fff8aff4. Later ignition reads about -20 degrees at fff8af98.

![Base Timing B](images/base-timing-b.png)
