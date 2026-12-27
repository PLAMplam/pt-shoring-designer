# PT Slab Shoring Designer (v2.8.1)

Single-file offline web application for Post-Tensioned (PT) slab shoring design (AISC ASD / Thai Ministerial Regulations B.E. 2566 & 2564, TumCivil & Modiz Verified).

## Files
- `index.html` — Ready-to-open v2.8.1 single-file app (same content as `pt-shoring-single-v2.8.1.html`)
- `pt-shoring-single-v2.8.1.html` — Versioned single-file release

## Changelog (v2.8.0 → v2.8.1)
1. **Safety & Core Logic**
   - `updateFrameLockUI()`: Unlock standard/K.O.H. options and restore `#inp-frame` / `#sel-frame-info` when height drops from `> 7.00 m` back to `≤ 7.00 m`.
   - `resetActiveReportRef(clearDocRef)`: Centralize and enforce clearing `activeReportId`, `activeReportMaxH_m`, and `activeReportFs` across height-regime switches and frame mismatches.
   - `updateWatermark()`: Require `(!requiresSwlConfirm || swlConfirmed)` in addition to all 4 sign-off checkboxes before removing the `DRAFT` watermark.
   - `cmp_bounds`: Evaluate only slab thickness `t` and clear height `H` bounds independently of other `hardErrors`.
2. **Test Report Vault / localStorage**
   - `btn-vault-fill-current`: Reset edit mode (`editingVaultId = null`, form title, save button, hide cancel button) to prevent accidental overwrites.
   - `saveVaultFromForm()`: Detach active report if edited `systemId` no longer matches `#inp-frame`.
   - `validateVaultRecord()` & `saveVaultFromForm()`: Enforce mandatory `fsUsed >= 2.0`.
   - `importVaultJSON()`: Detect and skip case-insensitive duplicate `docNo` entries within the same JSON file with a warning summary.
3. **Engineering Formulas & Display**
   - `checkBoxCompactness()` (H-Beam): Separate flange (`bf/2tf`) and web (`h/tw`) checks, add `governingLabel`, and return matching limits.
   - `renderGridSvg()`: Show per-side X remainder width (`ข้างละ X.XX ม.`) on both sides when `align === 'center'`.
   - Step 4 wind: Warn when `q_wind = 0` and highlight `#inp-qwind` border when `q_windSource === 'missing_table_value'`.
   - Step 4 overturning: Separate moment arms (`H_wind / 2` for wind, full `H` for 2% DL & edge lateral loads) and expose `govMotName_X` / `govMotName_Y` in `ASD-3A`.
4. **UI Cleanup, Listeners & BOQ Notes**
   - `bindEvents()`: Deduplicate listeners for `#inp-vendor-swl`, `#inp-doc-ref`, and `#inp-frame`.
   - `runAutoOptimize()`: Re-enable only `#btn-auto` in `finally`.
   - BOQ & CSV export: Clarify meter-with-waste pricing for `joist`/`stringer`, clarify preliminary estimate note for `lateral_brace`, and add a `หมายเหตุ` column in CSV export.
