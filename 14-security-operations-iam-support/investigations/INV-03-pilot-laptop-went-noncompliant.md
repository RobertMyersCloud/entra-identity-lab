# INV-03: The pilot laptop went noncompliant

## Support case closeout (lab)

- **Reported symptom:** The pilot laptop showed noncompliant after policy sync. No production user was blocked; compliance-based Conditional Access was not enforced.
- **Diagnosis:** Device-level status was too broad, so I checked per-setting results. `PasswordMinimumCharacterSetCount` failed because CMP001 set it to `0`, outside the supported range of 1–4.
- **Resolution and verification:** Changed only that value to `1`, synced the device, and confirmed the setting and overall device state both became compliant in exported results.
- **Example user update:** “The compliance policy had an invalid value. I corrected it and the pilot laptop now reports compliant. Please sync and report if the status changes again.”

## Question

I assigned compliance policy CMP001 (Windows, password required) to the pilot device group. After the next sync, the only enrolled device, DESKTOP-LAB01, reported **noncompliant**. If a compliance-based Conditional Access policy had been enforced, test.hr01 would have been blocked. Why did it fail?

## Evidence

- [`cmp001-setting-states-summary.csv`](../../exports/phase-06-intune-compliance-conditional-access/cmp001-setting-states-summary.csv): per-setting compliance results before the fix
- [`cmp001-post-tuning-setting-states-summary.csv`](../../exports/phase-06-intune-compliance-conditional-access/cmp001-post-tuning-setting-states-summary.csv): the same results after the fix
- [`cmp001-post-tuning-managed-device-summary.csv`](../../exports/phase-06-intune-compliance-conditional-access/cmp001-post-tuning-managed-device-summary.csv): the device's overall state after the fix
- Full write-up of each step: [investigation](../../06-intune-compliance-conditional-access/cmp001-compliance-evaluation-investigation.md), [tuning](../../06-intune-compliance-conditional-access/cmp001-policy-tuning.md), [validation](../../06-intune-compliance-conditional-access/cmp001-post-tuning-compliance-validation.md)

## What I found

The device-level status only said "noncompliant," so I pulled the setting-level states. Six of the seven password settings were compliant or not applicable. One failed:

| Setting | State | Error |
|---|---|---|
| PasswordMinimumCharacterSetCount | error | -2016281112, remediation failed |

The policy had this setting at **0**. It sets how many character types (upper, lower, numbers, symbols) a password must contain, and the Windows policy behind it takes values from 1 to 4. Zero isn't a value the device can apply, so evaluation failed on that one setting, and one failed setting makes the whole device noncompliant.

## Fix

I changed only that setting, from 0 to 1, left the other values alone, and kept the policy scoped to the pilot device group. Then I synced the device and pulled the states again:

| Check | Before | After |
|---|---|---|
| PasswordMinimumCharacterSetCount | error (-2016281112) | compliant |
| Device compliance state | noncompliant | compliant |

## Conclusion

The device was fine; the policy was misconfigured. A single invalid value made a healthy laptop look like a policy violation.

## What I'd carry forward

- **Read setting-level states before touching the device.** The device-level "noncompliant" said nothing about which setting failed.
- **Validate the compliance policy on a pilot device before any Conditional Access policy depends on it.** Here that order meant the misconfiguration blocked no one. Enforced first, it would have locked out every user on the affected devices.
