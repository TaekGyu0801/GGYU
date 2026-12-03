## 2026-12-04 Project B user decision: defer mesh sensitivity, move to final presentation
- User explicitly skips proposed additional fine-MQW mesh reruns due to deadline and requests proceeding to final presentation. No new SDevice run or modification. Mesh independence remains UNRESOLVED; report 6.8 nm as highest observed IQE under current mesh/conditions, not proven intrinsic optimum. Preserve all 10 paired IQE results; focus detailed presentation on 6.0/6.8/7.0/7.5/7.9; 8nm ON failed, 7.9 near-reference only. Show Chang partial agreement and contradictory explicit trap/lateral transport; no claim that thinning universally suppresses damage. Final slides use actual TCAD raw data, charts derived from audited results, clear matched J40 and limitations. Next: final Project B presentation composition, integrate A/common baseline when actual deck available. Worker not explicitly confirmed/common record.

## 2026-12-04 Project B final J40 ZIP audited (DERIVED / mesh-dependent optimum unresolved)
- Actual uploaded FINAL ZIP 301 entries, 240 unique raw region rows,120 J40, manifest identical to previous mechanism ZIP, recomputed interpolation max relative error 1.33e-14. 280 profiles 36 columns, 51780 rows incl 72 all-dash separators, remaining 51708 numeric rows, coordinates nondecreasing. Source audit actual pp SDE tQB .006/.0068/.007/.0075/.0079, tP .120, EBL0, Wdmg .005, x vertical from p-side, y lateral 0..10 verified via source/line ranges; all ten pp PAR same SHA a02623f..., OFF/ON same mesh per QB (n1/n214/n88/n102/n340 respectively), common refinement declarations, actual meshes differ by thickness. No mesh-convergence proof, full effective model audit/TDR internal metadata still pending.
- Combined existing raw recombination with current-normalized logJ interpolation at 40; ON qR/I % for QB6/6.8/7/7.5/7.9: rad 41.945/55.374/47.937/49.094/50.621; SRH 44.482/18.191/39.649/35.850/26.731; Auger 3.854/5.586/4.649/4.969/5.278; electron eGap 9.432/20.437/7.453/9.743/16.943; sums99.712/99.588/99.687/99.656/99.573. OFF sums99.599..99.723%; close electron-side balance, not proof net pair trap rate. 6.8 vs7.9 +4.753pp rad, -8.540pp SRH, +.308pp Auger,+3.494pp eGap. QW4 SRH 4.088e12 at6.8 vs3.591e12 at7.9; reduction mainly QW1/3 (not QW4). ON average eDensity [1e18 cm^-3]7.7317/7.7582/8.0734/8.2372/8.1641, 6.8 not minimum; QW4 eDensity 12.308 vs12.818, hDensity11.178 vs11.461 (6.8/7.9), no uniformity/overlap proof. 
- Integrated signed near-clean lateral QW cuts y=.0051/9.9949 (0.1nm offset), clipped each QW interval with one-sided duplicate interface samples retained in segment integration; current-normalized logJ. ON outward hole sum J_y dx [A/cm2*um]36.401/79.115/28.836/37.505/65.483, electron conventional outward sign -36.671/-80.501/-29.234/-37.997/-66.746 (electrons moving outward). 6.8 vs7.9 +20.82% hole; agrees eGap rank, opposite Chang mitigation. Actual boundary cuts differ; near-clean not exact flux at damage interface. Full p-side x=.119 mean eJx normalized % of injection .05252/.05190/.02944/.03193/.04225, very small for all; total e+h mean agrees actual J at endpoints max relative1.58e-7. No evidence leakage suppression main IQE gain.
- Center QW band discontinuities ~0.191791eV Ec and0.143831eV Ev same all conditions; no basis for material offset change. At each QW3nm center only 3–4 samples inclusive interface endpoints (1–2 interior), changing sampling pattern and large carrier gradients; 6.8 QW4 has 4 vs 6/7/7.5 3 and7.9 4. Source Ref.MQW max x .002um min .0004um; fine x target .00025–.0005um recommended new cloned runs at selected 6.8/7.9 (optionally7/6), same matched J. Actual element count and convergence unverified. No causal proof of 6.8 intrinsic optimum; retain all raw values and all ten IQE pairs. Chang2020 PMC7410900 thinning improves EQE and reduces sidewall spread; present 6.8 vs7.9 absolute IQE partly agrees but explicit trap/near-edge transport oppose. NEXT: either report conditional observed optimum with limits or mesh sensitivity first; no new solve/edits. Worker unconfirmed/common.

## 2026-12-04 Project B final J40 mechanism extraction PASS (OBSERVED user terminal)
- User ran CMP_B_J40_final_extract.py. All ten nodes 5/6/220/226/94/100/108/114/346/352 exit=0; raw region rows 240/240, valid keys 240, J40 rows 120/120, eDensity/AugerRecombination/eCurrentDensity-X/Y/hCurrentDensity-X missing counts all zero. Profile CSV files 280/280, no failed nodes, missing region keys/profiles or region audit issues. ZIP `/users/student/team3/CMP_B_FINAL_J40.zcjygb1v/CMP_B_FINAL_J40.zip` not yet uploaded. No new SDevice solve.
- PASS for profiles only means CSV exists: inspect actual columns, coverage, units, values, geometry and mesh/PAR audit before physical claims. Y=0..10, x growth, boundary .005/9.995, p-side x=.119 provisional; near-edge QW cuts offset .1nm inward, not exact interface flux. No mismatched-grid interpolation; Auger normalized by current then logJ; densities/current means direct logJ. TDR mapping still inferred. NEXT upload ZIP via SFTP then audit and combine with prior J40 results; no new physical conclusion until actual data reviewed. Worker remains unconfirmed/common.

## 2026-12-04 Project B five-condition J40 mechanism ZIP audited (DERIVED / mechanism still unresolved)
- Read actual uploaded CMP_B_MECH_J40.zip: 18 entries; manifest 20 rows, region_raw 240, region_J40 120, no NA/duplicate keys, all 10 nodes and 12 regions. Recomputed logJ weights and CSV interpolation relative discrepancy <=4.3e-16. QW total areas 0.119999796..0.120000243 um2. SVisual log units Rrad/SRH/eGap s^-1 um^-1, hDensity integral um^-1, hCurrentDensity-Y integral A (divide by um2 then x1e8 for cm units; density x1e12). TDR metadata, actual SDE/PAR/mesh/axis still unverified. 
- Important interpolation distinction: ZIP direct logJ interpolation of Rrad then qRrad/I40 does NOT reproduce previous IQE; calculate qRrad/I at each bracket then logJ interpolate, reproduces all 10 IQEs. For consistent recombination comparison use R40=40*interp_logJ(R/J), not direct logJ rates; linear-J rate interpolation sensitivity gives same key rankings. Raw untouched.
- For QB 6/6.8/7/7.5/7.9 ON at J40, normalized total QW Rrad [1e13] 1.047197/1.382468/1.196785/1.225674/1.263800; SRH [1e12] 11.10543/4.541621/9.898681/8.950399/6.673709; damaged QW eGap [1e12] 2.354756/5.102275/1.860756/2.432514/4.230011. Edge SRH/Rrad 1.081715/.337513/.832635/.728086/.552586 (ordinary SRH only, not total trap loss). OFF total QW SRH [1e12] 12.01663/5.701859/10.59487/9.839292/7.926591. 6.8 vs 7.9 ON Rrad +9.39%, SRH -31.95%, eGap +20.62%, edge SRH/Rrad -38.92%.
- Direct logJ regional signed outward hole J (assume y increases DmgL->DmgR; -left/+right area-weighted, not interface flux), ON [A/cm2] 812.58/1663.77/624.29/821.95/1372.98; 6.8 +21.18% vs 7.9. Linear-J interpolation 717.98/1573.63/578.39/725.50/1271.60 same ranking. QW4 normalized radiative shares ON 94.79/95.14/94.98/97.34/94.25%; hole density QW mean CV ON 28.36/33.62/33.48/28.74/35.66%; no proof of uniformity as main cause. 6.8 ordinary SRH minimum, Rrad maximum but eGap and outward hole indicator maximum. 7.0 eGap and outward indicator minimum, IQE lower. Nonmonotonic. 
- Chang 2020 DOI 10.1186/s11671-020-03372-3 publisher Fig7/8: thinner favors hole transport, edge SRH/Rrad lower with defects and less lateral spread. Partial agreement in edge ordinary SRH/Rrad and IQE (6.8 vs7.9), opposite eGap and lateral hole indicator, not direct reproduction. No net trap-pair rate, leakage/Auger budget or causal proof. 
- NEXT verify SDE/PAR/mesh/axis and TDR metadata, existing snapshots extract eDensity, Auger, QW band profiles if saved, and lateral interface flux/cutline (not regional mean) for representative 6.8/7/7.9. All five retain, full 10 IQE pairs retain. No new solver or source changes. Worker unconfirmed/common.

## 2026-12-04 Project B five-condition J40 mechanism extraction PASS (OBSERVED user terminal)
- User ran CMP_B_J40_extract.py on school server. All 10 nodes batch exit=0, expected/raw/valid rows 240/240/240, J40 region rows 120, failed nodes and missing keys empty, no errors. ZIP `/users/student/team3/CMP_B_MECH_J40.3rthgyww/CMP_B_MECH_J40.zip`. Actual ZIP not yet uploaded; no new numerical physical conclusion or independent content audit.
- J40 brackets (node: Jlo..Jhi A/cm2; Vlo..Vhi): 5:22.992..47.754;3.200..3.225, 6:24.128..87.18;3.250..3.275, 220:25.565..42.577;3.200..3.225, 226:25.24..66.307;3.275..3.300, 94:38.269..76.273;3.225..3.250, 100:25.466..69.827;3.250..3.275, 108:34.643..76.497;3.250..3.275, 114:9.1231..55.587;3.275..3.300, 346:26.197..60.809;3.275..3.300, 352:17.201..58.764;3.300..3.325. All bracket target, no extrapolation. Assumed A/um, width10um, AreaFactor1, TDR ordering inferred not internal metadata. Regional current mean not interface flux.
- NEXT: upload ZIP via SFTP, audit CSV fields/units/region areas, recombination sums against previous IQE, compare matched-J eGap/SRH/Rrad, hDensity and signed lateral hCurrentDensity-Y separately for sides. Determine which trends agree with Chang without excluding contrary data; actual mechanism remains unresolved. Worker unconfirmed/common. No new SDevice runs or original modifications.

## 2026-12-04 Project B five representative conditions frozen (USER DECISION)
- User confirmed QB 6.0/6.8/7.0/7.5/7.9 nm for mechanism analysis; OFF/ON nodes 5/6,220/226,94/100,108/114,346/352. Preserve/report all 10 paired IQE cases, 8nm ON failed and 7.9 is near reference only. No claim of global monotonic trend or validated sidewall mitigation.
- Next proposed: use existing bias TDRs bracketing J=40 A/cm2 independently per node, max 20 snapshots; no new SDevice runs. Extract QW1..4 Clean/DmgL/DmgR Rrad, SRH, eGap, hDensity and signed hCurrentDensity-Y. Current density regional mean is diagnostic, not boundary flux; verify y-axis/left/right, use cutline/interface flux if needed. Reuse previous successful SVisual batch script and audit actual PLT mapping; interpolate only within range and distinguish TDR metadata unverified. Source/mesh/PAR and physical mechanism remain unresolved. Worker unconfirmed/common record.

## 2026-12-04 Project B matched-J injection-normalized IQE (DERIVED from uploaded 42 files)
- Read all actual 20 PLT, 20 pp CMD, raw.csv (320 unique complete rows), audit.txt (20 Curve trace finished, 40 electrode AreaFactor1 records). All pp have 22 explicit traps with correct 0/1e18, same physics/solver/output after node references and trap concentration normalization; 15 times .62,.64,.645,.65,.655,.66,.665,.67,.68,.69,.70,.72,.74,.78,.82, final 1, goal5V, exact matching PLT time/voltage for each node. TDR filename index -> schedule assumed sequential per verified output naming; no actual TDR metadata, SDE/PAR/mesh received. QW domains 0.119999796152..0.120000243187 um2. PLT displacement=0 and max terminal relative imbalance 2.681e-14 on matched snapshots. All 320 qRrad/I efficiencies 1.023..74.142%. Conditional full-width 10um 2D A/um, AreaFactor1, J=abs(I)*1e7, eta=100*q*Rrad/abs(I), linear interpolation in log J without extrapolation. Common sampled J 4.162056..24557.291 A/cm2; J1 incomplete (4.3/6.7/6.8 OFF missing). Not a calibrated measured IQE or EQE.
- Matched J40 OFF/ON IQE (%) by thickness: 4.3 58.9018/50.2066; 6 47.3362/41.9448; 6.4 58.4936/50.1322; 6.7 59.9597/49.8798; 6.8 69.7194/55.3740; 7 52.2442/47.9365; 7.3 61.5384/51.7046; 7.4 64.6514/52.3334; 7.5 54.7962/49.0937; 7.9 61.3723/50.6208. 6.8 highest ON/OFF at J10/40/100; ON 38.8701/55.3740/62.8378%; alternative linear J ON 37.3389/54.3124/62.3685%, remains #1. vs 7.9 ON +4.7532 pp (+9.39%) J40. 6.8 J40 OFF-ON 14.3455 pp (20.576% relative) LARGEST among 10; 7 smallest 4.3076 pp (8.2452% relative). Thus 6.8 best observed absolute IQE at targets, NOT proven sidewall trap mitigation; 7 best J40 damage penalty. 5V ON best 7nm (63.336%) at different high J; avoid conflation. 8nm paired ON failed; 7.9 near-reference NOT baseline. No monotonic thin-is-better; Chang mechanism unproven, nonmonotonic optical efficiency result. No results altered.
- NEXT compare representative 6.8 (highest IQE), 7.0 (lowest penalty), 7.9 (near thick ref) at matched J40 or nearest bias bracket; extract sidewall eGap and lateral hCurrentDensity-Y toward damage, hole density if needed. Interpolated J40 V for ON 6.8 3.2869,7 3.2612,7.9 3.3172; actual TDR snapshots bracket these, not exact values. Need actual mesh/PAR/TD R bias metadata or state caveats; final A IQE definition verify. Worker not explicitly confirmed, common only.

## 2026-12-04 Project B uploaded PLT audit (OBSERVED actual 20 files / conditional J)
- User uploaded all 20 n*_des.plt files, read actual DF-ISE datasets/data via Python. All parse without nonfinite values; all last anode V=5; all 16 nominal bias points (3.10..4.10 and 5V) found exactly in each PLT. Anode displacement current identically zero; terminal current balance relative error <=3.47e-14 for V>=3.1. Current magnitude monotonically increasing in this range. Trap ON terminal current less than OFF at 5V in all 10 pairs. No recombination data in PLT. n6 final I=2.55263092116525e-3 raw.
- Conditional full-width 10um, A/um, AreaFactor1 conversion J=|I|*1e7: common snapshot-sampled J range across 20 nodes ~4.16206 to 24557.2915 A/cm2, assuming actual pp schedules/TD R mapping match nominal. J=1 cannot be interpolated for all 20 (4.3,6.7,6.8 OFF minima >1); J=10,40,100 appear covered. No extrapolation. Need raw.csv, audit.txt, pp_des.cmd files for actual integral values, per-node bias mapping/AreaFactor confirmation; no IQE optimum yet. No school code/run changes. Worker unconfirmed.

## 2026-12-04 Project B 20-node bulk radiative extraction PASS (OBSERVED user terminal)
- All 20 selected OFF/ON nodes 430/436,5/6,290/296,150/156,220/226,94/100,304/310,318/324,108/114,346/352 returned 16 rows each. raw.csv 321 lines including header; no ,NA rows reported. Batch passes extraction-count and explicit failure checks; not yet independently audited numeric content/bias/current normalization. ZIP created on school server `/users/student/team3/CMP_B_IQE_FULL.U8ux7R/CMP_B_IQE_DATA.zip` (241K, 01:28 KST); user has not yet uploaded archive to this chat. No new SDevice runs or source edits.
- NEXT: user downloads via MobaXterm SFTP and uploads ZIP. Inspect raw.csv, audit.txt, input pp decks and PLT headers/data; verify 20 final biases/AreaFactor, 15 snapshot schedules/numbering, domains, current conservation and displacement, dimensional consistency. Then derive injection-normalized qRrad/I vs J, interpolate only in shared supported range for 1/10/40/100 A/cm2, compare ON/OFF and thickness optimum. No IQE values or optimum claimed from extraction count alone. Worker identity remains unconfirmed; common records only.

## 2026-12-04 Project B SVisual batch integration TEST3 PASS (OBSERVED school output)
- Actual school T-2022.03 `create_plot -name IQE_Test -dataset $d` then `integrate_field -plot IQE_Test -geom $d -field $f -regions $q` returned numerical integrals over 12 bulk QW regions for n6 final 5V: Rrad 9.7709101696e15, SRH 5.65650758342e14, Auger 4.5737151144e15, eGap 3.685297912e13 [s^-1 um^-1], area 0.119999945164 um2 via -returndomain. Rrad and eGap agree with prior manual displayed values; first geometry error resolved. hGap not saved. n6 last rounded total 2.553e-3, AreaFactor1, conditional q*Rrad/I ~61.32% (assuming A/um, steady conduction; not measured IQE). Prior Lee timeline uses injection-normalized metric as one of multiple definitions; actual final A curve definition must be confirmed before claiming exact alignment.
- NEXT PROPOSED: extract Rrad and domain only from existing 20-node bias TDRs and final TDR, using same 12 regions, separate scratch per sweep, 5V log check, keep missing/errors explicit. Package raw CSV, actual PLT and pp cmd, compact log audit; map saved bias schedule to filename/PLT, verify current/AreaFactor/normalization, derive qRrad/I and J=|I|*1e8/10 conditionally and interpolate at J1/10/40/100 only within coverage. No new device solve, no source edits, no full batch observed yet. Worker identity unconfirmed.

## 2026-12-04 Project B 20-node mapping / n6 TDR fields (OBSERVED school terminal)
- gtree actual SDevice OFF/ON node pairs (QB nm): 4.3 430/436, 6 5/6, 6.4 290/296, 6.7 150/156, 6.8 220/226, 7 94/100, 7.3 304/310, 7.4 318/324, 7.5 108/114, 7.9 346/352. n6 last anode 5.000V 2.553e-3 raw, Curve trace finished previously observed. pp6 Quasistationary Plot times .62,.64,.645,.65,.655,.66,.665,.67,.68,.69,.70,.72,.74,.78,.82 nominal 3.10..4.10V; actual snapshot correspondence and all other logs/settings pending.
- School SVisual T-2022.03 batch loads n6_des.tdr, list_fields and list_regions succeed. Fields include RadiativeRecombination, exact case srhRecombination, AugerRecombination, eGapStatesRecombination, hCurrentDensity-X/Y, hDensity; hGapStatesRecombination absent. First test no RESULT/FAILED output, root cause not confirmed; no successful numerical integration yet. Older H2013 syntax -region/-material vs O2018/V2024 -regions/-materials; use local help and explicit 12 bulk QW regions, write output to scratch file, smoke-check archived n6 Rrad ~9.770910e15 s^-1 um^-1 before batch. No source/run edits. Injection-based qRrad/I can avoid summing incomplete trap channels if steady-state and dimensional normalization validated; clarify metric definition with A. No IQE calculated yet.

## 2026-12-04 Project B IQE extraction inventory (OBSERVED school terminal)
- User selects all 10 paired QB conditions. Actual `/users/student/team3/JSB/CMP_3V/CMP_B_5nm_3V` read-only terminal: n6_des.plt DF-ISE header has terminal time, voltage, displacement/e/h/total current and charge ONLY; no recombination channels, no anchored CurrentPlot block in grep. n6 has 15 bias TDRs n6_bias_0000..0014_des.tdr plus final n6_des.tdr. n6 log/out Curve trace finished and both electrode AreaFactor=1. Full final bias and actual per-snapshot voltage mapping still need audit; other 19 nodes not verified. gtree confirms 27 QB splits and NtSide=0/1e18; 6nm OFF n5 ON n6, 7nm OFF n94 ON n100, 7.5nm OFF n108 ON n114.
- NEXT (proposed): read actual gtree depth1/3/7 mapping and pp6 Solve/Plot time/fileprefix plus final log; smoke-test SVisual batch integrate_field on existing n6 final TDR, listing fields/regions, compare QW Rrad to archived value. Use separate scratch directory; no SDevice rerun. If confirmed, batch remaining snapshots with actual bias mapping and PLT J; do not calculate IQE from terminal-only PLT or sum e/h trap capture as independent pair loss. Exact school SVisual version execution not yet verified; reference index checked. No IQE or code modification observed. Worker not explicitly identified; common record.

## 2026-12-04 Project B Chang2020 primary-paper reconnection (LITERATURE REVIEW / PROPOSED analysis)
- Primary original paper Chang et al., Nanoscale Res Lett 15:160 (2020), doi:10.1186/s11671-020-03372-3, full publisher HTML read. 10x10um devices, GaN QB6/9/12nm, 4 In0.18GaN QWs, 26nm p-AlGaN EBL, defect width0.5um (vs CMP 5nm), APSYS drift-diffusion/Schrodinger/Poisson. Fig1 trap-free calculated EQE 28.8/24.0/22.2% at J40 A/cm2; Fig2-4 thinner QB improves vertical hole transport, lowers effective valence barrier, less lateral spread (normalized p droop10.7/10.3/9.8%); Fig5 ideal edge SRH/rad trend reverses when defects included (Fig8); Fig6 thinner QB improves EQE/optical power with sidewall defects, measured 6 vs12 trend consistent; Fig7 center and edge hole concentration profiles. This is mechanism hypothesis for CMP, not direct quantitative transfer.
- Counterpoint Baek et al. Nat Commun 14:1386 (2023), doi:10.1038/s41467-023-36773-w, primary full HTML: QB3.5/7.5/10.5nm thicker QB reduced tunneling/surface current and improved low-current EQE in that architecture; no universal thin-is-better conclusion. Verify model physics before claiming tunneling.
- Proposed final Project B framing: test Chang vertical transport/lateral sidewall-loss mechanism in Wu-inspired 10um D5 design, not force agreement. 10 paired completed conditions; verify log/mesh/AreaFactor and bias-resolved available fields. Compare matched J=40 A/cm2 (Chang) plus 1/10/100 A/cm2 where data exist; absolute ON IQE + ON/OFF penalty, center/edge lateral hole/current profile and vertical band/hole distributions; edge-local recombination ratio only with identical domain and nonduplicated rates. Existing QB7 eGap reduction vs historical8 is suggestive, not causal or IQE; all failed nodes remain missing. No new school runs/code edits or final optimum adopted. Worker identity unconfirmed; common record only.

## 2026-12-04 Project B expanded QB sweep (USER SWB SCREENSHOT OBSERVED; worker identity not explicitly set)
- 27 QB thicknesses, 54 rows with NtSide=0/1e18, Vstop=5, TrapEt=.75, TrapSigmaN/P=1e-15. SWB default yellow=done, red=failed. TrapOFF all 27 done; TrapON 10 done (4.3,6.0,6.4,6.7,6.8,7.0,7.3,7.4,7.5,7.9 nm), 17 failed (4.0,4.5,5.6,5.7,5.8,5.9,6.1,6.2,6.3,6.5,6.6,6.9,7.1,7.2,7.6,7.7,8.0 nm). Overall 37/54 done. Status is screenshot evidence, not independently checked 5V logs, physical performance, or exact failure causes. Red cases are missing data, never zero IQE or intrinsic physical failure.
- Prior archived QB6/7/7.5 TrapON IV and recombination and historical separate-project QB8 reference remain provisional; QB7 lowest archived damaged-QW eGap among these, QB7.5 highest absolute QW radiative; neither proves IQE optimum. Newly done seven thicknesses need quantitative extraction. No code or school run changed.
- PROPOSED next: verify full 5V logs and source/mesh/current normalization; extract matched-J IQE for 10 paired ON/OFF cases, initially J=1/10/100 A/cm2 if within common data range; use validated radiative/net pair loss or injection-based definition consistent with A; compare trap penalty and absolute ON IQE, Rrad, eGap (diagnostic only), Vf. Historical QB8 ON separate project reference only until equivalence; do not substitute QB8 OFF. Report optimum only among verified sampled successful cases.

## 2026-11-23 JuSubin Project B progress-presentation extended from 14 to 16 slides (USER REQUEST / PRESENTATION ARTIFACT OBSERVED)
- User explicitly requested **two additional slides** on top of the previously frozen 14-slide CMP A+B progress presentation: (15) Project B nonmonotonic QB6/7/7.5 interpretation; (16) next research mechanism-validation plan. This is a specific revision request superseding the prior no-edit freeze for the new version; the 14-slide file remains preserved unchanged.
- New locally-created file (PPTX **not** GitHub-committed): `CMP_AB_통합_중간발표_결과해석_추가연구_16장.pptx`, SHA256 `556a878b5620818703ab26d6c5ecc24f89df92bb5c16124a3ee19bc126a42aff`, 16 slides. Source file: `CMP_AB_통합_중간발표_가독성개선.pptx`, 14 slides. Re-rendered 16 pages; all 14 prior slide screenshots compared identical, no original content changed.
- New slide 15 plots only the **same newer Claude ProjectB QB6/7/7.5**, normalized to QB7.5=100 (avoid historical Wu QB8 inter-project baseline confounding); includes 7.5→7 current −11.16%, eGap −11.34%, conditional eGap/current −0.21%; 7→6 current +2.65%, eGap +10.27%, full QW Radiative −0.60%; QW4 accounts 93–98% of total QW Radiative. **Not** proven trap suppression/IQE/causal mechanism. Same saved-TDR-5V and model-equivalence limitations footnoted.
- New slide 16: (1) check saved TDR bias and Physics/Mesh/Contact/AreaFactor; (2) compare whole-4QW Radiative and damaged-QW eGap at **matched injected current**, plus Vf; (3) QW1–4 electron/hole densities, current vectors, conduction/valence bands and quasi-Fermi levels to distinguish injection-related changes vs actual carrier redistribution.
- School SDE/SDevice sources/simulations untouched. No claim of established QB7 optimum. Shared 14-slide original still exists independently; latest user-requested working presentation is the 16-slide version, **not** declared an additional final scientific study or merged A+B device.
- Next only on user request: further slide edits; scientific verification plan remains as recorded.

## 2026-11-22 JuSubin Project B combined 3-metric interpretation (DERIVED from archived OBSERVED data; scientific optimum UNRESOLVED)
- Original 4-case TrapON I–V CSV at 5.000V [raw current, units/AreaFactor not independently verified]: QB6 2.552630921170e-3, QB7 2.486686590460e-3, QB7.5 2.798941669710e-3, historical QB8 2.566397093440e-3. QB8-relative -0.53640%, -3.10593%, +9.06113%, 0%.
- Stored 4QW whole-well `RadiativeRecombination` s^-1 um^-1: QB6 9.770910e15 (-1.00245%), QB7 9.830196e15 (-0.40177%), QB7.5 1.050204e16 (+6.40526%), historical QB8 9.869850e15. 12-region Clean+Damaged both sides for four wells. QW4 radiative shares respectively 96.05%, 93.67%, 97.93%, 91.10%.
- Stored 8 damaged-QW `eGapStatesRecombination` s^-1 um^-1: QB6 3.685298e13 (-11.16313%), QB7 3.342200e13 (-19.43377%), QB7.5 3.769752e13 (-9.12730%), historical QB8 4.148388e13. 8-region bilateral DmgL/R QW1..4 only; this channel is not all nonradiative loss.
- Derived within newer Claude ProjectB QB7 vs QB6: current -2.58339%, radiative +0.60676%, damaged-QW eGap -9.30991%. QB7.5 vs QB7: current +12.55707%, radiative +6.83449%, damaged-QW eGap +12.79253%. QB7 is a **promising multi-metric candidate**, NOT established IQE optimum; QB7.5 highest absolute full-QW radiative integral, with larger same-V current.
- Strictly conditional apparent Rrad/I comparisons vs historical QB8: QB6 -0.46856%, QB7 +2.79084%, QB7.5 -2.43521%; these are exploratory within-field/current ratios, **NOT IQE, EQE, photon rate per electron, or validated matched-current performance**, because actual TDR snapshot bias at 5V, current dimensional factor, and historical-vs-Claude source/mesh/physics/contacts/AreaFactor equivalence remain UNVERIFIED. Do not divide whole-QW Rad by damaged-QW eGap to compute IQE; fields have DIFFERENT spatial domains, also eGap is only one trap-related channel.
- QW4 radiative dominance 91–98% suggests strongly uneven well contributions (within archived fields), does not by itself prove carrier-distribution mechanism or physical barrier-thickness causality.
- NEXT: verify each SVisual TDR bias/provenance/2D normalization. If possible compare Rrad and recombination at matched injection current (not fixed 5V). Present numerical 8nm comparison as *exploratory* and distinguish source observations from inferred mechanism. No school or GitHub TCAD source changed.

## 2026-11-22 JuSubin ProjectB 4 TrapON damaged QW eGapStates integration COMPLETE (USER SVISUAL RAW OBSERVED)
- Historical Wu QB8 TrapON SVisual `n6_des` (distinct project from QB6 identically named `n6_des`) 8-region QW-damage `eGapStatesRecombination` integral **4.148388e13 s^-1um^-1**, Domain **1.200013e-04um²**. QW1 1.3607449e12 (3.280%), QW2 1.3948305e12 (3.362%), QW3 1.1418713e13 (27.526%), QW4 2.730960e13 (65.832%). Raw `CMP/results/PROJECTB_QB8_BASELINE_EGAP_TRAPON_20261122.csv`.
- All 4 cases: QB6 3.685298e13 (-11.1631%), QB7 3.342200e13 (-19.4338%), QB7.5 3.769752e13 (-9.1273%), QB8 4.148388e13 (reference 0%). Summary `CMP/results/PROJECTB_QB_EGAP_TRAPON_4CASE_SUMMARY_20261122.csv`. Lowest selected damaged-QW eGap field integral QB7. All QW radiative totals already complete separately and highest QB7.5.
- Caveats: user-pasted Field Integration doesn't prove 5V TDR bias; historical QB8 from separate SWB, AreaFactor/physics/solver/mesh/trap comparability unverified. eGapStates ONLY damaged QW regions, not net nonradiative recombination / IQE. 4QW Radiative integrates entire QWs, so cannot use direct ratio to compute IQE. No school code or simulations changed.
- NEXT: verify source/5V TDR and 2D units if possible, combine three measured metrics in exploratory presentation without claiming IQE/optimality.

## 2026-11-22 JuSubin QB7.5 TrapON damaged QW eGap integral obtained (USER-PASTED SVISUAL)
- QB7.5 `n114_des` 8 Damage QW Region `eGapStatesRecombination` Total `3.769752e13 s^-1um^-1`; domain `1.200016e-04 um²`, expected 8×5nm×3nm. Per-QW sums QW1 4.526328e11 (1.2007%), QW2 5.002054e12 (13.2689%), QW3 8.300413e12 (22.0185%), QW4 2.394242e13 (63.5119%). Raw stored at `CMP/results/PROJECTB_QB7p5_EGAP_TRAPON_20261122.csv`.
- QB6 existing 3.685298e13; QB7 existing 3.342200e13. QB7.5 vs QB6 +2.291646%, vs QB7 +12.792532%; current 7.5 > 6 > 7 for measured eGapStates QW-only. 8nm historical baseline eGap still pending. Printed TDR 5V bias unverified; eGapStates != net nonradiative recombination/IQE. No simulation/source changes.
- NEXT: acquire historical Wu QB8 TrapON (distinct SWB `n6_des`) Field eGapStatesRecombination eight damaged-QW regions and check 5V/normalization before 4-case comparison.

## 2026-11-22 JuSubin QB7nm TrapON damaged QW eGapStates integral (USER SVISUAL OBSERVED)
- ProjectB `n100_des` Field `eGapStatesRecombination`, correct 8 left/right damaged QW regions, total **3.342200e13 s^-1um^-1**, domain **1.200013e-04 um²**. QW1 1.9861413e12 (5.9426%), QW2 7.732185e11 (2.3135%), QW3 7.548750e12 (22.5862%), QW4 2.311389e13 (69.1577%). Raw CSV `CMP/results/PROJECTB_QB7_EGAP_TRAPON_20261122.csv`.
- Earlier QB6 TrapON eGap for same 8 QW damage regions 3.685298e13; QB7 vs QB6 **-9.30991198%**. This is trap-associated `eGapStatesRecombination`, not net nonradiative/IQE. SVisual output does not independently verify 5V TDR.
- NEXT: collect QB7.5 and historical QB8 8-region eGapStates integrals, check actual 5V point, matching model/normalization across separate SWB projects, and summarize. School TCAD source/runs unchanged.

## 2026-11-22 JuSubin QB6nm TrapON damaged-QW eGapStates integral received (OBSERVED USER SVisual)
- ProjectB `n6_des` 8 damaged-QW regions (DmgL_QW1..4 + DmgR_QW1..4), `eGapStatesRecombination` **3.685298e13 s^-1 um^-1**, domain **1.200013e-04 um²**. QW1 2.180919e12 (5.918%); QW2 1.0473137e12 (2.842%); QW3 9.837791e12 (26.695%); QW4 2.378695e13 (64.546%). Archived raw eight values `CMP/results/PROJECTB_QB6_EGAP_TRAPON_20261122.csv`.
- Both sidewalls ~1.8426e13 and ~1.8427e13, closely symmetric. Dataset printout not independently tagged 5V bias; trap-mediated eGap does NOT equal net nonradiative or IQE; only damaged QWs, not every sidewall region. New ProjectB QB6 `n6_des` distinct from historical QB8 baseline same basename.
- NEXT: identical 8-region eGapStatesRecombination extraction for QB7, QB7.5 and historical QB8; verify 5V TDR and AreaFactor/source comparability before final graphs and inference. No school code or run changed.

## 2026-11-22 JuSubin ProjectB QB6 TrapON sidewall QW eGapStates integral observed (USER SVISUAL)
- `n6_des` field `eGapStatesRecombination` 8 damaged QW regions, reported Total Integral **3.685298e13 s^-1um^-1**, Total Domain **1.200013e-4 um²** (matches eight 5nm×3nm strips). QW1 2.180919e12 (5.92%), QW2 1.0473137e12 (2.84%), QW3 9.837791e12 (26.69%), QW4 2.378695e13 (64.55%). Raw 8 rows saved `CMP/results/PROJECTB_QB6_TRAPON_EGAP_DMGQW_20261122.csv`.
- 5V TDR stored bias not directly visible; effective school physics/AreaFactor and cross-project equivalence UNRESOLVED. Selected eight damaged QW regions are NOT entire sidewall and trap-channel total is not total net nonradiative recombination or IQE. NEXT identical eight-region 7/7.5/8nm TrapON extraction; 8nm is historical Wu independent project.
## 2026-11-22 JuSubin ProjectB 4QW Radiative integrals four conditions (OBSERVED USER SVISUAL / COMPARABILITY UNRESOLVED)
- QB6/QB7/QB7.5/QB8(historical Wu) TrapON 12-QW-region integrals now collected: 9.770910e15, 9.830196e15, 1.050204e16, 9.869850e15 [s^-1 um^-1]. Relative to historical QB8: -1.0024%, -0.4018%, +6.4053%, 0%. QB7.5 highest reported integral.
- QW4 shares: QB6 96.0504%, QB7 93.6707%, QB7.5 97.9335%, QB8 91.1002%. Area each ~0.120um² (Clean+DmgL+DmgR × 4×3nm QWs). Data stored `CMP/results/PROJECTB_QB_RADIATIVE_TRAPON_20261122.csv`.
- User corrected QB7 n100 and QB7.5 n114 to `RadiativeRecombination`; previous zero `DopingConcentration` was unrelated. School TDR actual saved bias=5V still unconfirmed, historical QB8 from different SWB, effective physics/mesh/solver/AreaFactor unknown. Treat numerical comparisons as provisional; no measured IQE/causality.
- NEXT: TDR bias validation and ProjectB 6/7/7.5 vs historical QB8 provenance check, then damaged-sidewall eGapStatesRecombination 4-condition Field Integration. No school code/simulation changes.

## 2026-11-22 JuSubin QB8 historical baseline 4QW RadiativeRecombination integral captured (USER RAW, COMPARABILITY UNRESOLVED)
- Baseline named QB0.008um TrapON by user, Field RadiativeRecombination, Dataset `n6_des` (SAME BASENAME as ProjectB QB6 `n6_des`; must distinguish by **full project path**). 12 QW regions, Total Domain .1199999 um², user-reported Total Integral **9.869850e15 [s^-1*um^-1]**.
- Per QW sums: QW1 7.385600935e11 (0.007483%); QW2 1.0669347027e12 (0.010810%); QW3 8.765896290e14 (8.881489%); QW4 8.991454347e15 (91.100218%). 12 displayed rows sum9.8698494707962e15, normal rounding vs Total.
- Earlier ProjectB QB6 TrapON n6 reported total9.770910e15: provisional -1.002446846% relative to historical 8nm, **NOT YET SAME-BIAS or equivalent simulation evidence**, hence no optical/efficiency causal claims. Actual 5V TDR flags unknown for both pasted Field Integration outputs; historical baseline filepath/pp/AreaFactor/source vs Claude B unresolved. n100 QB7 and n114 QB7.5 require RadiativeRecombination re-extraction after wrong-field DopingConcentration outputs.
- NEXT: verify baseline and QB6 source path, 5V TDR, then acquire QB7/7.5 QW integrals and compare all four with provenance caveat. No school model changes.

## 2026-11-22 JuSubin Project B QB6nm TrapON 4QW RadiativeRecombination integral (OBSERVED USER-PASTED SVISUAL)
- `n6_des`: 12 InGaN Region Field Integration values (Clean/DmgL/DmgR × QW1-4) received, all included. Reported total 9.770910e15 s^-1 um^-1; domain .1199999um² agrees 4×3nm×10um. QW1 8.711726910e11 (0.008916%); QW2 6.909082395e12 (0.070711%); QW3 3.781344620e14 (3.870002%); QW4 9.384995625e15 (96.050371%). QW4 dominates apparent field-integrated radiative output. Small summed-vs-total residual due to printed precision.
- NOTE: SVisual output does not contain explicit 5V bias indicator; whether this TDR is 5.000V is not independently verified. Physics/AreaFactor & historical QB8 cross-project comparison remain unresolved; radiative integral is NOT direct IQE.
- NEXT: QB7, QB7.5 and QB8 TrapON 12-region 5V integrals, equal-region and normalization check, 8nm-referenced numerical comparisons, then damaged-region eGapStates integration. No school source change.

## 2026-11-22 JuSubin Project B Trap ON four-condition IV raw CSV analysis (OBSERVED USER-UPLOADED DATA)
- Four CSVs parsed: QB6nm_TrapON.csv Project B n16 (109 points), QB7nm_TrapON.csv Project B n101 (122 points), QB7p5nm_TrapON.csv Project B n115 (110 points), QB8nm_Baseline_TrapON.csv historical baseline separate project n16 (172 points). All include 5.000 V rows. Data file unit labels are explicitly ASSUMED A/um and J(10um), not independently verified.
- 5V raw Current: QB6 2.552630921170e-03, QB7 2.486686590460e-03, QB7.5 2.798941669710e-03, QB8 baseline 2.566397093440e-03.
- Percent vs QB8 5V raw current: QB6 -0.536400711534%, QB7 -3.105930223493%, QB7.5 +9.061129973394%, QB8 0%. Observed 5V ranking QB7.5 > QB8 > QB6 > QB7.
- These observed numbers are electrical current only, not IQE, light output, optical improvement or isolated QB thickness causation. Baseline is historical separate project; common source/mesh/solver/trap/AreaFactor not fully verified; duplicate V=0 and very small negative low-bias points retained from raw CSV.
- Session generated local download-only (not GitHub) raw-source based plot CMP_ProjectB_IV_4conditions.png, zoom CMP_ProjectB_IV_high_voltage_zoom.png, and workbook CMP_ProjectB_IV_Comparison.xlsx (Summary formulas + native scatter chart + four raw sheets).
- NEXT: integrated 4QW RadiativeRecombination and combined left-right damaged-region eGapStatesRecombination, maintaining region/normalization clarity; present cross-project caveat.

## 2026-11-22 JuSubin final Project B reference decision: historical Wu D5 QB8 TrapON instead of failed same-project n142 (USER DECISION / CROSS-PROJECT COMPARABILITY UNVERIFIED)
- User explicitly chooses existing final Wu baseline QB8nm (0.008um) Trap ON results as reference due to deadline; will NOT rerun current Project B QB8 TrapON n142, which was screenshot-observed RED (root cause still unconfirmed). Do NOT replace reference with current Project B QB8 TrapOFF n136.
- Final exploratory series: historical Wu baseline QB8nm (TrapON), Claude D5 Project B QB7.5nm (n114), QB7nm (n100), QB6nm (n6), all intended NtSide1e18, Vstop5V. New Project B nodes' final 5V Curve trace and source/physics equivalence require evidence, and historical Wu D5 QB8 source/effective pp/mesh/solver/contacts/AreaFactor equivalence with Claude cases remains UNRESOLVED. QB6.5nm n128 MinStep failure excluded but retained.
- User accepts potentially mismatched numerics to finish on time; scientific report MUST disclose cross-project baseline provenance / unverified controls, call results preliminary reference comparison, NOT isolate QB thickness causal effect, and avoid quantified IQE claims from recombination alone.
- Minimal gate: verify historical baseline Trap ON 5V endpoint, same 5nm Damage/NtSide1e18/Et0.75/sigmaN=P1e-15 and 2D current units; verify successful 5V for n6/n100/n114. Then extract exactly IV/5V terminal current, sum QW1–QW4 RadiativeRecombination integrals, bilateral damage eGapStatesRecombination integrals, selecting actual shifted regions and recording normalization. No additional school code or runs by ChatGPT.

## 2026-11-22 JuSubin QB8 TrapON n142 RED / 8nm control still missing (USER SWB SCREENSHOT OBSERVED)
- User says n142 (QB0.008um, NtSide1e18 Trap ON) ended in ERROR; SWB screenshot explicitly shows n142 RED. Earlier running state is superseded. Exact terminal n142_des.out/.err/.log cause and last accepted anode are not supplied yet. Do NOT assume MinStep, syntax, license, or intrinsic physical failure without log.
- Same grid maps TrapON QB0.006 to n6, QB0.007 to n100, QB0.0075 to n114; 0.008 TrapOFF n136 already verified 5V in 1454.46s, n128 QB0.0065 TrapON previously had MinStep failure. The non-red indicators of n6/n100/n114 are NOT independent verification of 5V Curve trace finished.
- Critical: cannot compare n136 Trap OFF to TrapON others as baseline. Fast decision tree: read-only verify n142 failure cause and 5V states of n6,n100,n114; if n142 not cheaply recoverable, first consider previously verified historical Wu QB8 TrapON only after effective SDE/SDevice/PP/mesh/trap/AreaFactor equivalence audit, else perform clearly labeled QB6/7/7.5 TrapON comparative trend with no 8nm baseline claim, or compare all four TrapOFF if finished. Preserve existing jobs and avoid unverified solver/model modification.
- Next read-only terminal status scan of n6 n100 n114 n142 (5V and Curve trace) plus tail n142_des.out and n142_des.err, last anode; do not rerun whole QB sweep.

## 2026-11-22 JuSubin Project B fast results plan; n142 QB8 Trap ON user reports active calculation (USER-REPORTED / NOT FINISHED)
- User states n142 (QB .008um, NtSide1e18) IS currently calculating. Earlier shell showed last anode0V/no exit, consistent with uncompleted snapshot, NOT evidence of stalled/failed run. Verified QB8 Trap OFF n136 at 5V in 1454.46s; do not substitute its current for TrapON.
- Deadline research decision: only QB6/7/8 TrapON primary, optional QB7.5 if already full5V; minimum three metrics: IV & 5V anode TotalCurrent; 4QW summed RadiativeRecombination integrals; combined left/right damaged-region eGapStatesRecombination integrals. Must verify SDevice full 5V finish, matching physics/trap/damage/macro/units, region mappings after QB shifts.
- No numerical efficiency improvement proven. At 5V differences may reflect injection level; matched-current comparison desirable if existing results permit, no new runs first. n142 final output pending.

## 2026-11-22 JuSubin Project B QB8 OFF finished; ON not yet confirmed (OBSERVED school terminal)
- Actual school /users/student/team3/JSB/CMP_3V/CMP_B_5nm_3V n136=QB8 NtSide0 TrapOFF: Curve trace finished, final anode5V, wallclock1454.46s (24m14s), raw conduction last column2.569E-03 (unit unverified). This is a confirmed numerical 5V sweep, not an optical/efficiency result.
- n142=QB8 NtSide1e18 TrapON: no finished message nor terminal wallclock in supplied grep output; final logged anode0V. Process status and actual latest out/err unresolved. Need read-only tail of n142_des.out/err/log and scheduler status before deciding whether active, license waiting or early failure.
- Full QB8 Trap ON comparator NOT verified; earlier QB6 and QB7 are user-reported successes. No code edits, new run or measured IQE.

## 2026-11-21 JuSubin QB6.5nm n128 convergence failure confirmed from school log screenshot (OBSERVED)
- SDevice n128 (tQB=0.0065um NtSide1e18) school log: 35 Newton iterations exceeded, cutback attempted, Step-size less than MinStep 9.1004e-11; final plot TDR written but 5V completion not shown. Last successful bias unknown from screenshot. No conclusion about intrinsic physical impossibility.
- Three-condition B research priority still user-reported successful QB6/7 and historical QB8 with 5nm damage; validate their 5V termination and model comparability, then I-V / matched-current 4QW Radiative and sidewall trap metrics. No change to school source/solver.

## 2026-11-21 JuSubin Project B QB6 postprocessing blocker (OBSERVED SCREENSHOT; UNRESOLVED)
- SWB screenshot: QB .006um cases NtSide=0 and 1e18 BOTH red at SVisual; QB .007um NtSide=1e18 yellow at SVisual. This does NOT alone prove SDevice failed or Tcl root cause. Source/error output not supplied. Check exact SVisual job node .err/.out and PP input references, verify upstream completed 5V and files exist before any rerun. Three-condition QB6/7/8 study remains selected.

## 2026-11-21 Project B PRIMARY JuSubin D5 QB thickness 6/7/8nm (USER DECISION / USER-REPORTED SUCCESSES)
- User reports Claude-authored 5nm Damage Project B worked for tQB=.006 and .007um nodes. Exact node IDs, original source and final 5V Curve trace finished logs not supplied; do NOT claim assistant-verified 5V completion. Compare with historical Wu D5 .008um baseline; same-macro/physics/mesh/source equivalence to Claude runs UNRESOLVED.
- User selects three-condition QB thickness comparison (6,7,8nm) as Project B and prioritizes immediate results. Replaces 2026-11-20 B trap cross-section-only proposal for active work (no evidence that proposal ran). Project A unchanged; preserve B1/BNULL, D50 and older analyses.
- Critical fast gates: check 5V terminal + PP node tQB mapping and Trap ON/OFF for each; inspect actual 5 QB/4 QW layout and 5nm Dmg, identical doping/traps/contacts/physics and compatible mesh criteria/normalization; then I-V and at common current absolute QW-integrated radiative and damaged trap recombination. Moving QW boundaries selected by region labels. No causal efficiency enhancement claim without matched-current losses.
- Current blockers: school Claude D5 effective source/PP and exact 6/7 successful logs not accessible; QB8 historical baseline compatibility unknown. No school code edited by this AI.

## 2026-11-20 TOP PRIORITY JuSubin D5 recovery instead of failed D50 A/B (USER DECISION / EXPERIMENTS UNRUN)
- User reports all D50 50nm modified A/B attempts failed and requests fastest direction that produces interpretable results. For the immediate study **return to successful Wu-based 10um, bilateral Damage 5nm common Baseline**. Keep unchanged and backed up; no D50 code should be overwritten/erased.
- Working D5 historical school data: n21 OFF and n25 ON each showed 5V anode rows and earlier trap spatial/integration analyses; actual final school source and completed exit must be verified before reusing/claiming new reproduction.
- Proposed (NOT EXECUTED / NOT literature-calibrated) A: NtSide sensitivity 1e18 baseline, 3e17 and 1e17 cm^-3. Proposed B: electron+hole trap cross section symmetric 1e-15 baseline, 3e-16 and 1e-16 cm2 at NtSide1e18; preserve Et, all 22 regions, mesh, SDE, contacts and solver. Change only SWB parameter values on clones after inspecting actual school final source/PP. These are trap sensitivity studies; label 'passivation proxy', not passivation process simulation.
- Blocker: school exact D5 source/latest PP, new run scheduling and output confirmation unavailable to ChatGPT. D50 candidate files remain proposed/unrun in GitHub; previous truncated A copies should not be considered physical convergence evidence.

## 2026-11-19 JuSubin GPT codes two replacement D50 A/B pilots (GITHUB STATIC VERIFIED / SCHOOL UNRUN)
- User requests exact first-run parameter freeze and full independent Project A/B code. Literature cross-check: Kirilenko et al APE 2022 (pGaN sidewall H passivation) and Chang et al Nanoscale Res Lett 2020 (QB 6/9/12nm). Numeric values are *first-run design pilots*, NOT literature-calibrated optima.
- Created `CMP/tcad/candidates/CMP_PROJECTA_2.0.0_HEDGE/` (6 files). From GitHub *UNRUN* D50 candidate, change only pGaN: 5 pGaN lateral segments; Mg effective active 2e16/cm3 at bilateral y0-.20 and9.80-10um, center2e19, tP.120um, 50nm Damage strips stay trapped; all five top anode segments contacted, three nGaN bottom contacts retained. Local pGaN HEdge mesh added; no H atoms/trap healing. QB8nm unchanged.
- Created `CMP/tcad/candidates/CMP_PROJECTB_2.0.0_QB6/` (6 files). Only SDE physical change tQB.008->.006um for all five GaN QB; 4 QW3nm unchanged; active region52->42nm; Xend4.072->4.062um, nGaN thickness retained.
- Both read-back verified 6 files each; SDE Scheme parentheses balanced, unchanged SDevice physics/Mg parameter/Tcl calculations except name labels, all 22 original damaged Trap Physics regions preserved, Wdmg.050um and NtSide1e18 cm-3 (SWB macro), TrapEt.75eV, sigmae/h1e-15, 5V target inherited. These are STATIC checks only, NOT Sentaurus mesh, solver or scientific validation.
- School Claude D50 Baseline has not been read or verified here; these are self-contained GitHub references from unrun GPT D50, NOT verified patches on a completed school baseline. Preserve Wu D5 and GPT/Claude D50 originals, first confirm Claude D50 PP/mesh/5V, then transplant differences to school-successful clone. Compare A/B vs matched D50 at equal total injected current; no claimed IQE improvement yet.

## 2026-11-19 JuSubin GPT parallel full D50 candidate generated (GITHUB STATIC VERIFIED / SCHOOL UNRUN)
- User requests complete paste-ready 50nm common Baseline codes to run in parallel with Claude. Created independent GPT candidate **five input files + README** in CMP/tcad/candidates/CMP_BASELINE_3.3.1_GPTD50 and fetched back all six to verify file presence. Proposed project name CMP_BASELINE_3.3.1_GPTD50, not the user-confirmed actual school working Wu final source.
- sde_dvs.cmd from previous GPT D50 reference, only physics change from original UNRUN Wu3.2 D5 is Wdmg0.005→0.050um. Dynamic bilateral 50nm Dmg strips, 10um width; original 1nm lateral edge mesh retained for preflight. SDevice and par copied unmodified in executable content from GitHub unrun Wu3.2 candidate (not guaranteed exact school success); changed header descriptions. All 22 Dmg region Physics and Conc=@NtSide@ present and confirmed in read-back, QB remains8nm; 4x InGaN QW3nm.
- SVisual1 is independent GPT candidate derived from 10um Wu GitHub candidate (raw IV, provisional J=abs(I)*1e8/10 with A/um AreaFactor1 **UNVERIFIED**), NOT the actual school-final SVisual the user previously rejected. New SVisual2 Tcl from older known syntax loads previous SDevice n@previous@_des.tdr; MUST be sibling directly after SDevice, not chained after SVisual1, and real PP/path must be checked. This Tcl has no school run.
- Workbench parameters required for SDevice: NtSide1e18 cm^-3, TrapEt0.75eV, TrapSigmaN/P1e-15cm², Vstop5. Actual sdevice.par linked via @parameter@. Verify species datexcodes, orientation, POOLFrenkel/thermionic, contact, TDR, macro mapping and AreaFactor on school before interpreting results.
- IMPORTANT: GitHub candidate **not proven numerically executable or scientifically validated**; no school SDE/SDevice/SVisual ran in this GPT turn, no old school files overwritten. D50 with fixed Nt increases areal trap inventory10x. Must compare A/B to same D50 baseline at matched current, and preserve old D5. Do not fabricate evidence from static checks.

## 2026-11-19 JuSubin authorizes D50 common-baseline implementation trial (USER SELECTED / GITHUB REFERENCE CREATED / SCHOOL UNRUN)
- User requests actual implementation of 50nm-per-side Damaged Region. **Original working school Wu D5 stays protected**. Separate candidate reference created from GitHub **PROPOSED/UNRUN** source, not verified school source: `CMP/tcad/candidates/CMP_BASELINE_3.3.0_D50STRESS/sde_dvs.cmd`, README in same directory. Parent `CMP_BASELINE_3.2.0_WU2023PHY/sde_dvs.cmd` GitHub blob sha `965ed9f29fa4f6db4166a9707ce02d34f2422f74`. One *physical* text change: `(define Wdmg 0.005)` -> `(define Wdmg 0.050)`um. 33-region dynamic segmentation left y0..0.05, center y0.05..9.95, right y9.95..10um; Edge mesh windows/seg-list contact midpoints compute from Wdmg in the **GitHub reference**, but school original implementation remains UNVERIFIED.
- The candidate keeps existing `Ref.Edge` maxX.020 maxY.001 minX.002 minY.0005 um as an *initial mesh pilot*; 50nm bands may produce 10x larger fine-edge mesh footprint, so inspect SDE mesh sizes and SVisual no-overlap/3nm QWs before one SDevice node. DO NOT blindly copy school unverified ref or relax mesh/physics together.
- `sdevice_des.cmd`, `sdevice.par`, SWB macros/AreaFactor/Trap ON settings **unchanged** for D50 (from actual working school parent). Existing 22 Dmg trap Region names preserved; NtSide1e18, Et Ev+.75, SigmaN/P1e-15, 300K, 5V. Fixed NtSide with width5->50nm increases nominal sheet trap inventory per side 5e11 -> 5e12cm^-2 (10x). D50 is **higher-total-trap stress model**, not measured structural damage correction alone. Alt NtSide1e17 same-inventory control not approved for execution.
- Task order: (1) read-only school working Wu SDE/SDevice/PAR/PP/mesh + hardcoded x/y/contact, (2) separate versioned D50 clone with minimal equivalent change, (3) PP/mesh region/doping/contact audit, (4) exactly one 5V Trap ON D50 run, (5) create Project A-D50 and Project B-D50 independently; compare both to D50 at matched total current, not D5 alone. School actual sources and run status not available to ChatGPT; no school files changed.

## 2026-11-19 JuSubin confirms Project A/B replacements (USER DECISION, numeric pilot PROPOSED/UNRUN)
- **User selected** two independent deadline-focused tracks replacing *immediate* Carbon/AlGaN A/B optimization (old data retained): 이택규 Project A = H-inspired pGaN edge Mg deactivation/current confinement; 주수빈 Project B = GaN QB thinning. Prior F-inspired ring plan is historical/superseded for near-term priority, not deleted. Direction is confirmed, **no new school-run or source patch yet**.
- New detailed design and provenance: `CMP/PROJECT_AB_REPLACEMENT_DESIGN_FREEZE_20261119.md`. Repo Wu 3.2.0 source is PROPOSED/UNRUN; school successful source/PP/mesh remains authority.
- A first pilot **assumed numerical proxy** x pGaN [0,.120]um, lateral strips y [0,.200] & [9.800,10]um including 5nm pGaN Dmg, effective Mg2e16 vs center2e19cm^-3; retain original Dmg Trap22 and full contacts. These width/Mg numbers are not from Kirilenko paper, not chemical hydrogen density or demonstrated 1000x sheet resistance. Kirilenko 2022 paper has H diffusion lateral estimate1.7um, c-axis~100nm, pGaN300nm and 20/100um green LEDs; pGaN H passivation alone does not explain every measured benefit (TMAH/nGaN may contribute). First probe high-R field & hole current plus Vf.
- B pilot all five GaN QB widths 8nm -> 6nm with four In0.08GaN wells3nm retained, MQW span52->42nm, nGaN start .172->.162um, total device thickness4.072->4.062um if nGaN3.9 unchanged. Keep full Dmg traps, all contacts and SDevice physics, refresh SDE/Mesh/QW integral region mapping. Chang 2020 uses In0.18, 26nm EBL, 0.5um edge-damage and APSYS Schrödinger; not quantitatively portable to Wu EBL0/In0.08/Dmg5nm/current SDevice quantum coverage.
- Both: read actual school Baseline source before clone/edit; one 5V TrapON pilot each, prove full `Curve trace finished`, inspect PP/mesh/AreaFactor; compare at fixed **total current** absolute 4QW Radiative, net sidewall trap/SRH, h-current spatial maps, Vf penalty. Ignore falsely encouraging drops in fixed5V current or imported literature EQE values. User did not request executable code in this turn; no simulation executed.

## 2026-11-19 JuSubin switches priority to Project F F-inspired p-GaN perimeter ring (USER DECISION, numerical pilot PROPOSED/UNRUN)
- User explicitly rejects spending time on 4 p-contact variation tests; directs immediate F-inspired high-resistance ring on completed Wu Baseline because A/B results are unsatisfactory and deadline near. A/B historical simulations remain as data, not erased.
- Primary literature: Pan et al. ACS Photonics 2026 DOI 10.1021/acsphotonics.5c02363 demonstrates F-treated high-resistivity p-GaN edge surrounding active micro-LED pixel (6/8/10um). Luo et al. J Luminescence 2023 DOI 10.1016/j.jlumin.2023.119903 characterizes F energy/dose distributions. Different 2025 Advanced Science DOI 10.1002/advs.202511520 reports 30keV/5e14cm^-2 and 68->37406ohm/sq, NOT transferable as p-GaN doping/resistivity calibration.
- FIRST-RUN PROPOSED numerical proxy, **not actual F implantation**: 10um stripe; preserve all Wu QWs, 5nm sidewall Dmg traps and original p/full anode/n contact & solver. Add high-resistance perimeter ring in pGaN x=[0,.120]um and y=[0,.200],[9.800,10]um (ring includes outer 5nm Damage so full anode does not directly bypass it). Central nominal Mg=2e19cm^-3; only ring pGaN effective Mg=2e16cm^-3 (factor 1e-3, deliberately uncalibrated CMP assumption). Retain Dmg trap density/energy/cross section in its subregion; other materials/physics unchanged; local coarse mesh maxXY .020um, minXY .005um, with original tighter Dmg/MQW refinements retained. One F-ring 5V TrapON pilot, NtSide=1e18, Et=.75, sigmaN/P=1e-15, compare existing baseline.
- **Limitations:** Literature did NOT substantiate 0.2um/2e16; no claims of physical F concentration, 1000x conductivity change, 30keV implant equivalence or optical improvement. Must check actual **school executed** SDE/SDevice/PP/mesh/contact/AreaFactor before patching and verify region hDensity/hCurrent / matched injected-current QW Rad, nonradiative losses, Vf. User has NOT run or supplied code for this F branch.
- New design/provenance document: CMP/PROJECT_F_FRING_DESIGN_20261119.md. Candidate SWB project name CMP_PROJECTF_1.0.0_FRING (school collision check). No baseline/school code edited.

## 2026-11-19 JuSubin new Project B n5/n6 logs: three 5V sweeps finished, B1 n5 status unresolved (OBSERVED terminal text; physics interpretation pending)
- User-provided school terminal output for NEW projects `/users/student/team3/JSB/CMP_B_B1`, `/users/student/team3/JSB/CMP_B_BNULL`; read-only Bash scan of `n*_des.log` last anode row and last `Finished, because...` excerpts from `n*_des.out`.
- **B1 n5:** last shown anode voltage **1.884E+00 V**, electron column **1.037E-08**, hole **8.085E-30**, last current column **1.037E-08** (raw log values; headers/normalization not yet inspected). Last `Finished, because...` excerpt says `Error smaller than 1 (9.2220E-01)`; this may be inner Newton convergence, **does NOT establish whole sweep completion or fatal failure**. Final process/scheduler state and end-of-file/out tail unverified.
- **B1 n6:** last anode **5.000E+00 V**, electron **2.824E-05**, hole **5.604E-18**, current-last **2.824E-05**; last `Finished, because... Curve trace finished.` **OBSERVED** numerical 5V sweep complete.
- **Bnull n5:** last anode **5.000E+00 V**, electron **7.899E-05**, hole **5.147E-26**, last **7.899E-05**; `Curve trace finished.` **OBSERVED**.
- **Bnull n6:** last anode **5.000E+00 V**, electron **5.447E-05**, hole **2.201E-19**, last **5.447E-05**; `Curve trace finished.` **OBSERVED**.
- Both projects' SWB screenshots show split NtSide=0 and 1e18; n5/n6 **not yet conclusively mapped** to NtSide OFF/ON from effective PP/log/node parameter record. n6 raw last-current ratio B1/Bnull=2.824e-5/5.447e-5≈0.5184 (≈48.2% lower B1), CONDITIONAL on same effective split setting/current units/normalization; not IQE improvement proof. Do not compare different voltage B1 n5 vs Bnull n5 at 5V.
- **Next read-only:** inspect B1 n5 `n5_des.out` final ~30 lines, file timestamp and process status, `n5_des.log` final anode; audit effective `pp5_des.cmd`/`pp6_des.cmd` NtSide and exact Claude-modified school SDE/SDevice/.par, mesh and area factor for B1 and Bnull. Preserve files; no solver change or rerun until status known. Then interpret matched-J radiative/SRH/total-trap and IV.
- Previous 2026-11-17 failure logs belong to DIFFERENT school projects; don't overwrite or conflate.

## 2026-11-19 JuSubin Project B new CMP_B_B1 and CMP_B_BNULL SWB rerun report (USER REPORTED; 5V LOG UNVERIFIED)
- 주수빈 reports Claude-written/modified Project B codes now "all ran" and provided SWB T-2022.03 project/parameter-screen screenshots for new paths `/users/student/team3/JSB/CMP_B_B1` and `/users/student/team3/JSB/CMP_B_BNULL`. These are DIFFERENT paths/names from old `/user/semi/semi437/tmp/myproject/CMP_PROJECTB_1.0.1_GPT_B1` and `..._BNULL`; do NOT mix old n21/n25 failures with new runs.
- Screenshots OBSERVED: both projects have SWB rows `NtSide=0` and `NtSide=1e18`, `Vstop=5`, `TrapEt=0.75`, `TrapSigmaN=1e-15`, `TrapSigmaP=1e-15`. The screenshots show project/parameter grid only: no specific node status, final anode log row, `Curve trace finished`, actual generated input/deck, or 5V completion is visible. New solver completion is USER REPORTED, not independently CONFIRMED.
- Recent Claude code changes are USER REPORTED; exact code, mesh, effective PP and any solver adjustments have not been supplied or GitHub-mirrored. Old Nov17 MinStep failures remain historical observations for OLD paths, NOT proof that new run failed.
- NEXT: read-only enumerate latest `n*_des.out`/`n*_des.log` in both NEW school project directories; confirm individual Trap OFF/ON node IDs, final 5.000E+00 anode and `Curve trace finished`; audit new SDE/SDevice/PAR/PP against protected Wu baseline and matched Bnull/B1 physics/mesh. Then compare same-current 5V I–V/recombination/band/field/trap; no physics or solver edits until source and outcome known. No school code modified by ChatGPT.

## 2026-11-18 Lee wC/dC 12-case terminal verification: 8 at 5V, 4 MinStep (OBSERVED)
- User-provided school terminal results: eight SDevice nodes n72,n121,n165,n84,n132,n176,n95,n198 have final anode 5.000E+00 and `Curve trace finished`; four fail `Step-size less than MinStep`: n143 2.545V, n187 2.499V, n106 2.319V, n154 2.584V (last successful anode values from n*_des.log).
- Mapping (wC/dC in um): n72 .05/.10 SUCCESS 5V last-row final column 2.566E-03; n121 .05/.20 SUCCESS 2.566E-03; n165 .05/.40 SUCCESS 2.566E-03; n84 .10/.10 SUCCESS 2.566E-03; n132 .10/.20 SUCCESS 2.566E-03; n176 .10/.40 SUCCESS 2.565E-03; n95 .20/.10 SUCCESS 2.565E-03; n143 .20/.20 FAIL 2.545V; n187 .20/.40 FAIL 2.499V; n106 .40/.10 FAIL 2.319V; n154 .40/.20 FAIL 2.584V; n198 .40/.40 SUCCESS 2.562E-03. The last column is copied raw without assuming electrical units; confirm log header / AreaFactor before interpreting.
- Fixed SWB values (from screenshot): NtSide1e18, Vstop5V, TrapEt0.75, TrapSigmaN/P1e-15, NCN6e17, NCGa3e17. Source clone: `/user/semi/semi437/CMP_A/Si_X_C_O_WC`. Earlier n72 `eDensity` line1 syntax fault is superseded by successful post-restoration n72 5V output; eight 5V sweeps are numerical completion, NOT validated optical improvement, physical doping, or mesh convergence.
- Known scientific confound from `PROJECT_AB_WU10_DESIGN_FREEZE_20261108.md`: A1u CEdge proposal removes local Si donor while enabling C_N/C_Ga traps; geometry split changes two factors together. A1u vs identically meshed A0u (Si OFF/C OFF) needed for C-only effect. Coarse-first/fine finalists is workflow intent, but actual effective school mesh not validated.
- Next worker handoff to Claude: start read-only compare n143,n187,n106,n154 versus corresponding successful PP/SDE/mesh, last failing bias, trap/region definitions and Newton max error; preserve originals, no blanket solver/physics changes. Must give exact paste-ready, shell-safe school terminal commands, one step at a time, and separate observed vs hypotheses. User explicitly plans to continue checks in Claude.
- Source: user's Nov18 school terminal output and SWB screenshot. No school code edited by ChatGPT in this turn.

## 2026-11-18 Lee wC/dC 12-node log triage: 4 confirmed MinStep, 8 terminal status unresolved (OBSERVED)
- User supplied actual school read-only terminal output for `/user/semi/semi437/CMP_A/Si_X_C_O_WC`. Active `sdevice_des.cmd` and `pp72_des.cmd` start with complete header and `File { Grid=...`; prior `eDensity` line-1 parse issue was from stale/truncated source and is no longer reproduced in this node72 PP.
- Four nodes terminate with explicit `Newton didn't converge` and `Step-size less than MinStep`: n106 = 6.3778e-11 (wC .40/dC .10 um), n143 = 5.3844e-11 (.20/.20), n154 = 6.8759e-11 (.40/.20), n187 = 7.7901e-11 (.20/.40). The remaining nodes n72,n84,n95,n121,n132,n165,n176,n198 report repeated `Finished, because...` and process-finished message but no terminating reason/bias in grep result, so success to 5V is **unverified**.
- All twelve generated n*_des.out files, dated 2026-11-17 18:00 through 2026-11-18 07:27 KST; do not construe `Sentaurus Device simulation finished` as successful 5V convergence. Evidence: user-pasted output of read-only shell grep and PP header, screenshot of 12-case SWB split.
- NEXT: read only all 12 nN_des.out `Finished, because` + following reason lines and last successful anode voltage in nN_des.log. For 4 MinStep failures determine failing bias, common numerical signature, effective PP code, mesh and region names before physics/solver modifications. Do not mass rerun or rewrite physical model.

## 2026-11-17 Lee applied repaired SDevice source to Si_X_C_O_WC (USER TERMINAL OBSERVED; solver UNRUN)
- User executed Bash command with guards: original `/user/semi/semi437/CMP_A/Si_X_C_O_WC/sdevice_des.cmd` backed up to timestamped `.bak_YYYYMMDD_HHMMSS`; copied `sdevice_des_RESTORE_CANDIDATE.cmd` (335 lines) into active `sdevice_des.cmd`; `cmp` succeeded and terminal printed `APPLIED SUCCESS`.
- New file head visibly begins with `* CMP Project A | Si_X_C_O | 200x200nm | PROPOSED / UNRUN`, `* Full candidate based on GitHub Wu 3.2.0 physics template.`, `* Actual school SWB source/solver may differ; do not treat as verified copy.`, followed by `File {` and `Grid="@tdr@"`. This confirms **actual school source replacement**, not preprocessing or running solver on this new input. Earlier pp72/n72 log from 14:50 represents old truncated input; no new pp72 or n72 evidence yet.
- Next: rerun **only one SWB node 72** so preprocessing refreshes pp72; verify pp starts with File block, inspect out/err and 5V convergence before broad wC/dC sweep. Candidate still school-unverified, especially CurrentPlot/Plot Time grammar, region/parameter resolution, and numerical convergence. No GitHub code mirroring of proprietary school source; record factual event only.

## 2026-11-17 Lee school SDevice stale active source proven by file head/timestamps (OBSERVED; NOT DEPLOYED)
- User ran read-only file timestamp/head check in `/user/semi/semi437/CMP_A/Si_X_C_O_WC`. Active `sdevice_des.cmd` modified 2026-11-17 14:49:58 KST and begins `eDensity hDensity` (missing File/Electrode/Physics/Plot prefix). Preprocessed `pp72_des.cmd` modified 14:50:06 KST also begins `eDensity hDensity`. `n72_des.out` modified 14:50:08 KST, matches line-1 parser error. Therefore current executed n72 definitely used **old truncated active source**, NOT previously created 335-line `sdevice_des_RESTORE_CANDIDATE.cmd` or later offered 328-line download proposal. Earlier assistant incorrectly inferred candidate creation constituted deployment; now corrected.
- Immediate action: one-line guarded `bash -c` backup active source and copy 335-line candidate over active `sdevice_des.cmd` once; verify cmp and first lines show file header/File {, then close/reopen SWB editor if needed and reprocess/re-run one node. `pp72_des.cmd` is generated; do not edit directly. Other error families remain unverified until re-run. At this time no user-reported actual deployment or new successful SDevice run.

## 2026-11-17 Lee full 328-line SDevice reconstruction delivered for wC/dC split (PROPOSED / NOT SCHOOL RUN)
- User demanded **complete directly pasteable SDevice code** instead of repeated terminal commands. Assistant constructed 328-line `Si_X_C_O_WC_sdevice_des_FULL_PROPOSED.cmd` as a user-visible local download and direct chat code based on available GitHub Wu 3.2.0 proposed Physics plus archived Project A Carbon physics values and the exact user-pasted CurrentPlot/Math/Solve tail. Structural static check: 22 Damage trap regions, two CEdge Carbon (CN acceptor Ev+.90 NCN, CGa donor Ec-.11 NCGa), 60 Integrate outputs, braces 38/38, parentheses 149/149. `wC/dC` remain SDE macro variables; SDevice uses `NtSide TrapEt TrapSigmaN TrapSigmaP NCN NCGa Vstop`.
- **Source fidelity limitation:** School 335-line `sdevice_des_RESTORE_CANDIDATE.cmd` exists but its first 223 lines were NOT directly accessible to assistant; 328-line reconstruction is **NOT byte-identical** to that file. Correctness of material species, global Mg incomplete ionization and new CurrentPlot/Plot(Time) syntax unverified on user's T-2022.03. Do not call successful or replace known good parent without backup; test exactly one SDevice node and read pp/out/err before all split reruns.
- Evidence source: user console creation of 335-line candidate and earlier code excerpt; GitHub archived macros and Project A plan; local static checks only. The user's school files were not remotely edited.

## 2026-11-17 Lee Project A SDevice 335-line restoration candidate generated on school (USER TERMINAL OBSERVED / UNRUN)
- User executed guarded one-line `bash -c` command successfully. Output: `=== CANDIDATE CREATED ===`; `335 /user/semi/semi437/CMP_A/Si_X_C_O_WC/sdevice_des_RESTORE_CANDIDATE.cmd`. Created by concatenating first 223 lines of `/user/semi/semi437/CMP_A/Si_X_C_O/sdevice_des.cmd` (through opening `Plot {`) and entire current `/user/semi/semi437/CMP_A/Si_X_C_O_WC/sdevice_des.cmd` starting with `eDensity hDensity`.
- Printed candidate section starts include CEdgeL/R Physics lines 204/214, `Plot {` 223, `CurrentPlot {` 238, `Math {` 309, `Solve {` 319, QS intermediate `Plot(Time=(0.60;...;0.70) NoOverwrite)` line 332. This verifies file creation + section presence, NOT T-2022.03 syntax acceptance, preserved full semantic correctness, SWB source replacement or successful SDevice run.
- Previous `pp72_des.cmd` line1 `eDensity` parser failure fits the original truncated source. Next: safeguard original active source with timestamp backup; copy candidate as SWB active source *only after guarded static test*; rerun exactly one representative wC/dC SDevice node then check `nNN_des.err/out`, especially PP parser and regional CurrentPlot. Do not launch full split sweep until one pilot verified. Reference prefix originally marked PROPOSED/UNRUN.

## 2026-11-17 Lee Project A SDevice actual pasted tail confirms missing front block in node72 PP (OBSERVED; FULL SCHOOL SOURCE STILL UNREAD)
- User shows multiple red SDevice nodes in SWB; copied SDevice text begins literally with `eDensity hDensity` and closes a `Plot` block, followed by full `CurrentPlot` regional Integrate list, `Math`, `Solve`, ending file. This matches independently observed `pp72_des.cmd` parser failure at line 1 on `eDensity`. Provided content has **no preceding File/Electrode/Physics/Plot opener**, so source was likely truncated during editor paste or prior candidate integration. The missing prefix, not wC/dC numerical physics or mesh, explains the **confirmed n72 parser error**; other nodes' individual logs still unseen.
- Critical: adding ONLY `Plot {` would still omit File, Electrode, global/region/CEdge Physics and traps; cannot safely invent missing SDevice front half from GitHub baseline proposals. Preserve current `CurrentPlot` and QS Plot Time features; recover true complete school A1u `CMP_A/Si_X_C_O/sdevice_des.cmd` prefix through its original `Plot {` if scientifically compatible. First read-only inspect original full `File/Physics`, CEdge region names, Plot boundary and active new file, then preserve backups; repair only in independent clone, pilot one node and verify output.
- No actual SDevice school edit or simulation by AI. Source code comparison pending.

## 2026-11-17 Lee Project A Si_X_C_O_WC n72 SDevice parser error at pp72 line 1 (OBSERVED / ROOT CAUSE UNRESOLVED)
- User screenshot of school Node 72 Explorer file `/user/semi/semi437/CMP_A/Si_X_C_O_WC/n72_des.out`, Sentaurus Device T-2022.03, shows `Error in "pp72_des.cmd" at line 1, offending input: eDensity` then `syntax error !`. This is a **pre-solver input parser failure**, not evidence of mesh nonconvergence or Newton failure.
- Likely missing top-level `Plot {` / truncated or incorrectly pasted SDevice deck, but **actual school** `pp72_des.cmd` and `sdevice_des.cmd` have not been opened; do NOT assert the exact missing block or repair blindly. Other wC/dC nodes user reports failed but have no logs yet; no verified common error across all nodes.
- Read-only next: `bash -c 'd=/user/semi/semi437/CMP_A/Si_X_C_O_WC; for f in "$d/sdevice_des.cmd" "$d/pp72_des.cmd"; do echo "===== $f ====="; if [ -f "$f" ]; then sed -n "1,45p" "$f"; else echo MISSING; fi; done'`. Compare first lines / complete File, Electrode, Physics, Plot section; check node-specific expansion before any rerun. No user school code changed or solver rerun.
## 2026-11-17 JuSubin B1/Bnull actual Newton MinStep failure shown by school SWB screenshots (OBSERVED / UNRESOLVED)
- B1 n21: `Newton didn't converge`, terminal `Step-size less than MinStep (6.4428e-11)`, finished Nov 16 22:26 KST. Bnull n25: same terminal failure `7.2350e-11`, finished Nov 16 19:39 KST. Both emitted TDR at failure; TDR is not 5V success. Different node IDs; last anode voltage/parameter correspondence not verified.
- No demonstrated shared physical root cause, actual B1 Mg scope or SDE mesh issue yet. Next: read-only last anode voltage + error location and `pp21_des.cmd` versus `pp25_des.cmd` plus effective SWB NtSide/Vstop; then minimum-change B1/Bnull fix only if supported. No new school run/edit.

## 2026-11-17 Lee corrective audit: wC/dC split design vs evidence (GPT REASSESSMENT; SOURCE-DERIVED FACTS / PROPOSED NEXT, SCHOOL UNRUN)
- **Trigger:** Lee challenged GPT reliability after GPT omitted dC and then unilaterally converted an unapproved width+depth plan to a 4x3=12-run grid. GPT explicitly withdrew immediate 12-run instruction; this was never a confirmed experimental schedule. No code should be patched/run solely on the previous prompt.
- **Source audit (2026-11-17):** Re-read `CMP/PROJECT_AB_WU10_DESIGN_FREEZE_20261108.md`, `CMP/PROJECT_NAMING_CONVENTION.md`, proposed `CMP/tcad/candidates/CMP_BASELINE_3.2.0_WU2023PHY/sde_dvs.cmd`, TCAD reference index and latest shared state. The GitHub 3.2.0 baseline SDE is **PROPOSED and has no wC or dC**; the real successful school `/user/semi/semi437/CMP_A/Si_X_C_O/sde_dvs.cmd` remains unavailable to GPT, so neither its SWB macro link nor its physical mesh is verified. No school model's new 5V completion was independently read this turn.
- **Published evidence:** Zhuang Wu et al. `10.1016/j.micrna.2023.207542` directly treats size-effect, sidewall traps and micro-LED IQE; it does not demonstrate GaN:C CEdge width optimum. Weicheng Cao et al. `10.1038/s41598-023-41678-1` treats 2um GaN:C buffer leakage/breakdown in GaN-on-Si (with correction published 2024-04-23), not a carbon-modified micro-LED sidewall or measured 10–400nm optimization. Cite https://www.sciencedirect.com/science/article/pii/S2773012323000390 and https://www.nature.com/articles/s41598-023-41678-1 for study scope. Stanford Synopsys Workbench teaching page https://web.stanford.edu/class/ee212/SWB/swb_d.html confirms two SWB independent parameter splits can create MxN combinations, using source placeholders, but does not prove this live school deck is connected or project-specific syntax valid.
- **Critical physical confound:** adopted A1u(`Si_X_C_O`) is local Si OFF **and** C traps ON, versus parent nGaN Si 5e18. Widening/deepening CEdge with NCEdge=0 changes both the Si-depleted volume and carbon-trap volume simultaneously. wC/dC sweep of A1u therefore tests *combined intervention geometry*, **not a carbon-only length effect**. A1u(w,d) vs same-geometry/physics A0u(w,d) (Si OFF, C OFF) is needed for isolated C effect. A0m(w,d) (Si ON C OFF) and unchanged Wu n25 can help establish mesh/geometry baseline; A1u vs A0m is confounded by both Si and C changes. A1m (Si ON C ON) is separate sensitivity.
- **Two-parameter sweep:** user intends **both** lateral wC and vertical dC variation, not width-only. Claude proposed wC 50/100/200/400nm first and dC 100/400nm later; GPT's previous full `wC=[50,100,200,400]` x `dC=[100,200,400]` 12-grid is an OPTION, not user-confirmed. A lower-cost proposed pilot that still varies both axes: verified 200x200 regression; `(w,d)=(50,200),(100,200),(400,200),(200,100),(200,400)` nm, then consider crossings/interactions / full factorial only if justified. These widths/depths are candidates, not published optima. 10/20 nm optional after mesh checks; actual 400nm boundaries and mesh require live geometry inspection before run.
- **Go/no-go prior to SWB run:** (1) confirm live SDE macro `@wC@`/`@dC@` mapping or minimal one-time parameterization in independent clone; (2) inspect pp SDE effective geometry and 5nm Dmg preservation and local mesh, region and real dopant species; (3) verify latest actual log 5V success and preprocessed `NtSide=1e18` for each named case, and saved PLT/TDR output; (4) ensure fixed-J normalization & matched-J QW radiative/net-trap comparison at e.g. J1/10/100 A/cm2 with correct 2D AreaFactor. 5V terminal currents alone nearly identical (max spread about 0.156%) and do not establish optical gain. Original school decks and proprietary files must not be uploaded to public GitHub.
- **No claims of source/run verification:** Full Claude report only pasted as handoff and unavailable to GPT, full school SDE/SDevice still unviewed. No actual school code modification or simulation performed by GPT. Next read-only school source/log audit, then evidence-based approval to create independent clone and limited two-axis pilot; no automatic mass rerun.

## 2026-11-17 Lee received Claude independent review of Project A wC sweep (CLAUDE-REPORTED REVIEW / PROPOSED / SCHOOL UNRUN)
- **Provenance:** Lee pasted Claude handoff titled "GPT Handoff — Project A wC SWB Split 계획 검증 (Claude, 2026-11-17)". Referenced full report `cmp/PROJECT_A_WC_SWEEP_20261117/PROJECT_A_WC_SWEEP_REVIEW_20261117.md` resides in a Claude project; its contents were NOT available to this GPT. Attempts to find that path under both `CMP/` and `cmp/` in `TaekGyu0801/GGYU` returned NOT_FOUND. Summary below is user-pasted Claude handoff, not independently revalidated against the full report, live school sources or T-2022.03 UG.
- **Claude review:** A1u `Si_X_C_O` independent clone + SWB wC Split + Damage ON + original preservation is directionally accepted **conditionally**, but Claude recommends first widths `wC=50/100/200/400nm` (`0.050/0.100/0.200/0.400um`) with `dC=200nm`, later conditional 20/10nm and 800nm. This differs from earlier Lee/GPT proposed `10/20/50/100/200nm`; revised range is Claude's **PROPOSAL**, not school-validated optimum or new user-confirmed final choice.
- **Bias and outputs:** compare at fixed `J=1,10,100 A/cm2` (after confirming 2D current and AreaFactor mapping), not 5V alone. Logged 5V terminal currents `2.569e-3` vs `2.565e-3` differ ~0.156%, so 5V remains a high-injection sanity check, not sufficient evidence of optical improvement. Claude reports successful Wu-like source may lack `CurrentPlot Integrate` and saved TDR at intermediate bias; inspect actual school `.plt/.tdr`, effective CMD and official UG before concluding a rerun is necessary. Proposed additional `CurrentPlot` ROI integrals and selected Quasistationary bias TDR output are **UNRUN/UG syntax not independently confirmed**.
- **Controls:** Claude proposes same geometry/mesh-setting `A0m(w)` (`NCEdge=5e18`, Carbon OFF) across the width sweep as a numeric geometry/mesh regression. This **does not isolate Carbon alone relative to A1u** because donor differs; eventually require `A0u(w)` (Si OFF/Carbon OFF) matched to `A1u(w)` (Si OFF/Carbon ON) to isolate C effect. Claude's estimate "A1m nominal donor ~4.7e18" is only naive density arithmetic, NOT confirmed effective compensation because trap occupancy and charge state matter. Do not claim A0u failure root cause or A1m response established.
- **Mesh:** Claude proposed width-driven local max lateral element bound `min(0.010,wC/5)`um (quoted proposed expression, not verified in actual SDE). Check actual SDE refinement, bilateral geometry/overlap, and mesh coverage before patch. Changing mesh together with wC may confound comparison; Claude proposes first 200nm regression to existing n72 then other widths. No school file changes/execute by either assistant verified.
- **Next candidate run order (pending school file inspection and user decision):** (0) read-only actual 3 school projects' SDE wC/NCEdge/refinement, SDevice CurrentPlot/Plot, effective node macros and 5V logs; (1) existing `.plt` same-J `Delta Vf` vs Wu n25; (2) in independent clone parameterize wC once and add outputs only where necessary; (3) A1u width200 regression; (4) A1u 50/100/400 and same-geometry A0m 50/100/200/400; (5) compare results with mesh artifacts assessed, conditional A0u/dC/fine mesh. Need not accept arbitrary "3x mesh noise" threshold as verified acceptance rule without sensitivity evidence. Full report unavailable and raw data not supplied.
- **Provenance/validation:** actual A1u n72 5V completion was earlier OBSERVED; current Si_O_C_X / Si_O_C_O_Copy Damage ON 5V remains not directly verified. No school execution or edit by ChatGPT or Claude reported. User has not yet provided the actual school decks for split implementation.

## 2026-11-16 Lee Project A two Si-ON models full SWB offline reference package (PROPOSED, UNRUN)
- User requested full school SWB-ready source and parameters for **two remaining models** `Si_O_C_X` and `Si_O_C_O`, prioritizing nonintrusive 5V test over overdiagnosis.
- Final target common geometry: CEdgeL/R nGaN 200nm lateral × 200nm depth, original 5nm bilateral Damage retained (NtSide1e18), Wu10 baseline/MQW/contacts/physics/solver and 5V target unchanged. Both `NCEdge=5e18 cm^-3`. `Si_O_C_X` sets SWB `NCN=0, NCGa=0`; `Si_O_C_O` sets `NCN=6e17, NCGa=3e17`. Macro `TrapEt=.75, TrapSigmaN=TrapSigmaP=1e-15, Vstop=5`. These are **proposal input settings based on previous user-verified pp**, not new school results.
- Full **offline reference** artifact generated locally for this ChatGPT session: `CMP_PROJECTA_Si_ON_C_OFF_C_ON_PROPOSED_20261116.zip` with each model's `sde_dvs.cmd` (130 lines), `sdevice_des.cmd` (252 lines), `sdevice.par`, `SWB_PARAMETERS.txt`, README and SHA manifest. SDE scheme parens, 22 original Damage traps, two Carbon-region trap blocks, SDevice braces, and macro counts pass offline static checks. Common SDE SHA256 `dde06c79c8977fa20ecd41f38536ea162ecb03fd4bfdabeba5292b7431a6a507`; SDevice SHA256 `2b3fba6d241c2b6fbda95ee5d8762eadb63707e67ba7e4fd82dca40f95d596fb`. **NOT SENT TO SCHOOL/NOT EXECUTED**.
- Crucial provenance: ZIP was reconstructed from GitHub `CMP/tcad/candidates/CMP_BASELINE_3.2.0_WU2023PHY` **PROPOSED** baseline plus observed school CEdge/trap dimensions, and **not byte-verified to actual successful school `/user/semi/semi437/CMP_A/Si_X_C_O` full deck**. Thus preferred school implementation = make two independent SWB clones of actually 5V-finished `Si_X_C_O` and change ONLY SDE local donor NCEdge `0.0`→`5.0e18` in EACH, preserving exact verified school SDevice/.par; change only SWB NCN/NCGa to off/off or 6e17/3e17. This retains source/mesh/physics comparability and avoids replacing school-solved source with unverified reconstructed deck. Rebuild SDE/mesh and preprocess each copy before SDevice 5V; preserve original.
- Existing validation: original `Si_X_C_O` n72 5V and SDevice finished, source NCEdge0 and pp72 Damage1e18/Carbon C_N6e17 C_Ga3e17 verified; local mesh donor not separately verified. `CMP_WU_Copy_Copy` n72 `.sta` only, no `.out/.log` and no CEdge Physics declaration; n21/53/63/69 5V are Damage OFF, so NOT substitutes for 2 desired D-ON controls. Do not assert any new school run or model success.
- Next: user creates 2 independent clones, applies only exact donor/macro differences in SWB editor, SDE→mesh→PP→one SDevice 5V each; if run succeeds proceed CEdge wC/dC split. No arbitrary solver/mesh changes; original 5nm Dmg untouched.

## 2026-11-16 Lee Copy_Copy n72 has status file only; CEdge Physics missing (OBSERVED SCHOOL)
- User read-only `CMP_A/CMP_WU_Copy_Copy`: `grep -nE 'CEdge[LR]_nGaN' sdevice_des.cmd pp72_des.cmd` returned **no matches**. This source/PP contains no named CEdgeL/R-specific Physics blocks, so it does **not establish** carbon-active `Si_O_C_O`. Prior source `NCEdge=5e18`, wC=dC=.200um, pp72 DmgL_nGaN trap1e18 are known.
- `ls -l n72_des.*` showed **only** `n72_des.sta` size52 bytes, modified Nov16 12:25; no n72_des.log or .out matched. 5V SDevice solve of `Copy_Copy/n72` **not observed**. Cannot distinguish never submitted/skipped/error from `.sta` metadata alone; must read state file / SWB status. Existing n21/n53/n63/n69 5V finish logs have Dmg trap Conc0, thus not fixed Damage ON comparison.
- Independent `CMP_A/Si_X_C_O/n72`: preprocessed Damage1e18, CEdge C_N6e17/C_Ga3e17; 5V anode and solver finished observed, `NCEdge=0` in source. Do not infer actual mesh dopant profile without mesh verification.
- **Next:** read-only `cat Copy_Copy/n72_des.sta` and check corresponding SWB status. If feasible, run only the Si ON / Carbon OFF / Damage ON node (with PP macros inspected). For third model, independent clone of the completed Si_X_C_O branch, change only CEdge NCEdge from 0 to 5e18 and regenerate mesh/PP/run 5V, preserving C+Damage settings, baseline and other outputs. No code/edit/run by AI. Geometry sweep waits for three matched cases.

## 2026-11-16 Lee school A node effective trap/Si source audit narrows 3-model verification (OBSERVED)
- User school terminal confirms `CMP_WU_Copy_Copy/sde_dvs.cmd`: `wC=dC=.200um`, `NCEdge=5.0e18` SOURCE. `pp21`, `pp53`, `pp63`, `pp69` each show `Physics(Region="DmgL_nGaN")` trap `Conc=0`; all four had 5V final row and process-finished in preceding log audit, but **these were Damage OFF** and do not validate fixed Damage ON three-case comparison. `pp72` within `CMP_WU_Copy_Copy` has `DmgL_nGaN` `Conc=1e18`, but no corresponding current n72 log/5V success provided.
- User school terminal confirms `Si_X_C_O/sde_dvs.cmd`: `wC=dC=.200um`, `NCEdge=0.0` SOURCE (Si OFF intended CEdge); same project's `pp72_des.cmd` DmgL_nGaN `Conc=1e18`, CEdgeL_nGaN carbon acceptor FromValBand E=.90 Conc=6e17 and donor FromCondBand E=.11 Conc=3e17; previous log has n72 anode5V and Sentaurus Device simulation finished. This is **one** verified joint source/preprocessed physics/5V process configuration, though actual regenerated TDR dopant profile not independently verified.
- The AWK extraction did not print `CEdgeL_nGaN` Physics blocks for any sampled `CMP_WU_Copy_Copy` pp21/53/63/69/72, so no Carbon ON proof there; absence by exact pattern does not preclude different region identifiers or source changes. **`Si_O_C_O` Si-ON C-ON D-ON 5V is not evidenced.** `Si_O_C_X` D-ON 5V is also not evidenced, although D-OFF nodes finished at 5V.
- NEXT minimal: preserve existing files/runs; inspect copy's complete active CEdge Physics source and effective pp, map n72 D-ON run status. For Si-ON C-ON independent clone of proven Si_X_C_O candidate, change ONLY donor NCEdge to5e18 after backing up, rebuild SDE mesh and preprocess then one SDevice 5V. Do not claim result until logs. `wC/dC` size sweep postponed until these three matched Damage ON branches succeed.

## 2026-11-16 Lee school CMP_A 5V log audit (OBSERVED TERMINAL / NODE-TO-MODEL UNVERIFIED)
- Read-only shell `find` output confirms `CMP_WU_Copy_Copy` n21/n53/n63/n69 each last anode at 5.000E+00 V with `Sentaurus Device simulation finished` (Nov 16 12:25,13:46,12:53,15:40 KST respectively), and `Si_X_C_O` n72 last anode 5.000E+00 V / electron1.687E-04, hole2.396E-03, conduction2.565E-03 / finish Nov 16 15:49 KST. Four Copy_Copy branches all have identical printed electron1.695E-04/hole2.399E-03/conduction2.568E-03; this is a check point, not proof carbon traps inactive.
- Copy_Copy n25 log showed no matching final anode or termination line. Parent `CMP_WU_Copy` historical n21/n25 have 5V finish Nov3/4; preMgFix_SDevice_backup logs are archived, not current model evidence.
- Verified **SDevice 5V endpoint and process-finished on five named nodes only**; cannot yet assign all three adopted labels (`Si_O_C_X`,`Si_O_C_O`,`Si_X_C_O`) without node effective macro NtSide/NCN/NCGa and live SDE NCEdge/CEdge trap physics/mesh validation. Name `Si_X_C_O` alone not Si-off source proof. Do not assert three models validated or radiation/trap improvement.
- NEXT minimum read-only node-to-parameter mapping and source values: inspect SWB node-specific pp*_des.cmd and source/mesh provenance for five relevant nodes; only if 3 conditions matched can proceed to wC/dC split. No school TCAD code/mesh/run modified.

## 2026-11-16 JuSubin school B1 .par diff verified COMMENT-ONLY (OBSERVED)
- User supplied actual school `diff -u CMP_WU_Copy/sdevice.par CMP_PROJECTB_1.0.1_GPT_B1/sdevice.par`. Differences are only three introductory comment lines vs two different introductory comments, removed comment lines preceding Material/Thermionic/PooleFrenkel, empty lines, and a trailing blank line. Active parameter contents unchanged: LatticeParameters X=(0,0,-1), Y=(1,0,0); GaN MagnesiumActiveConcentration Ionization E_0=.15 alpha=0 g=4 Xsec=1e-12; Thermionic Formula=1; PooleFrenkel epsPF=9.5,9.5.
- Conclusion: PAR byte unequal but functionally equivalent; no physical reason to overwrite B1 `sdevice.par`. Remaining observed B1 issue is unmodified baseline-equivalent `sdevice_des.cmd` with global Mg IncompleteIonization line29, incompatible risk for AlGaN guard. Propose guarded B1 CMD-only patch: global Mg removed and added in Clean_pGaN/DmgL_pGaN/DmgR_pGaN, 22 damage traps and baseline solver unchanged, backup and source-identity precondition. Actual Sentaurus run not yet verified.
- NEXT: user apply B1-only minimal CMD patch in independent school project and check diff/3 Mg scopes/22 traps/PP; preserve Wu/Bnull and existing equivalent PAR. B1 5V remains UNRESOLVED due license and materials compatibility.

## 2026-11-16 JuSubin B1 actual school CMD/PAR audit: proposed Mg patch NOT applied (OBSERVED)
- User-provided school bash diff of /user/semi/semi437/tmp/myproject/CMP_PROJECTB_1.0.1_GPT_B1/sdevice_des.cmd vs working CMP_WU_Copy/sdevice_des.cmd printed no differences (`diff -u | head -100`); B1 CMD is byte-identical under diff semantics to baseline text (no output), thus currently contains global Mg IncompleteIonization at line 29 rather than 3 region-scoped declarations. Current 22 Traps retained.
- `cmp -s` of B1 vs baseline sdevice.par returned PAR DIFFERENT; precise difference NOT YET inspected, so may be comments or physical numeric values. School B1 CMD timestamp 2026-11-16 13:09:38 +0900 and PAR 12:15:48 +0900.
- This directly establishes that prior proposed CMD/PAR baseline-derived B1 generator **was not applied to the live B1 CMD**. Prior proposal was not a verified school edit. B1 with AlGaN still risks historical global Mg ionization species error. Do not run B1 using current CMD or report 5V success.
- NEXT: backup independent B1 files, generate minimal guarded change from actual school Wu baseline: delete just global Mg ionization, insert identical Mg into Clean_pGaN/DmgL_pGaN/DmgR_pGaN, preserve original 22 traps, unchanged Math/Solve, copy actual school baseline PAR byte-for-byte; verify actual live source diffs and SWB preprocessed effective B1 output after user executes. Bnull/Wu parent unchanged. No school edit made by AI.

## 2026-11-16 JuSubin Bnull second school n25 license wait at 13:40:06 KST (OBSERVED / UNRESOLVED)
- User supplied actual school CMP_PROJECTB_1.0.1_GPT_BNULL/n25_des.out with new Process ID 64105, Date Mon Nov 16 13:40:06 2026 KST, unable to check out 1 sdevice license(s), Currently no/not enough license(s) of type sdevice available, Waiting for license feature sdevice to become available. At capture n25_des.log had no anode rows; .err tail only showed datexcodes variable-redefined warnings, no new demonstrated fatal. No Newton/5V/physics outcome.
- Prior attempt at 13:19 KST had PID 55438. The later PID indicates newer attempted process, but status of prior process not established. Avoid duplicate launches.
- NEXT: read-only ps -p 55438,64105 -o pid,stat,etime,args and latest n25_des.out/log, collect actual 5V if license becomes available. No school code/mesh altered by ChatGPT. Current blocker is license capacity, status may change later.

## 2026-11-16 JuSubin reports copying both Wu Baseline SDevice CMD and PAR into GPT Bnull (USER REPORTED / run not verified)
- Worker says Bnull test is now using both original working Wu Baseline `sdevice_des.cmd` and `sdevice.par` via direct copy. This is **USER REPORTED** source operation; no fresh byte-for-byte comparison or post-copy pp25_des.par proof in this exchange. For Bnull GaN/InGaN guard, restoring both CMD and PAR is a reasonable controlled starting point if actual SDE region names, damage traps, region materials and effective macros remain compatible; successful 5V is NOT established.
- B1 AlGaN is not eligible for blind copying of baseline global Mg IncompleteIonization; prior AlGaN material ionization parameter error needs B1-specific compatible region physics. Ensure Preprocess after any last copy of CMD/PAR, recheck effective pp25 and output. Latest observed n25 blocked on SDevice license checkout at 13:19 KST; no new solver run proof.
- NEXT: first resolve/check license wait process, verify copied Bnull source/PP/Mg/mesh and n25 final 5V; leave original Wu and separate B1 unchanged. No assistant school code edits or simulations.

## 2026-11-16 JuSubin Bnull n25 blocked at SDevice license checkout (OBSERVED SCHOOL LOG / UNRESOLVED)
- User-provided school `CMP_PROJECTB_1.0.1_GPT_BNULL/n25_des.out`: process PID 55438, started `2026-11-16 13:19:02 KST`; exact diagnostic `unable to check out 1 sdevice license(s)`, `Currently no/not enough license(s) of type sdevice available`, `Waiting for license feature sdevice to become available ...`. `n25_des.log` had no anode rows **at the instant of log collection**. Thus Newton solve/5V convergence was not observed and prior FIX1 failure cannot be assigned to this restored-source attempt. `datexcodes.txt ... redefined` lines in `.err` are warnings, not evidenced causal stop.
- **Current blocker is license availability at captured timestamp**, not established geometry/solver numerical failure. Process may still be waiting or may later acquire a license; need fresh read-only process/log check before submitting duplicate job. Source/pp25 previous verification remains: Grid=n1_msh.tdr, single global Mg, baseline QS bare Coupled, Goal anode5V.
- NEXT: school read-only `ps -p 55438 -o pid,stat,etime,args` plus latest `tail n25_des.out`, last anode `n25_des.log`, `.err`; if still waiting preserve queue, if license acquired inspect solver and 5V. Don't kill another user's process or change physics/mesh to address licensing. No AI school file edit/run.

## 2026-11-16 JuSubin Bnull effective preprocessed Math/Solve verified (OBSERVED SCHOOL pp25)
- Actual school read-only output `CMP_PROJECTB_1.0.1_GPT_BNULL/pp25_des.cmd` lines221-239: `Math { Extrapolate Derivatives RelErrControl Digits=5 ErrRef(Electron)=1e8 ErrRef(Hole)=1e8 Iterations=35 NotDamped=100 }`; `Solve`: Poisson Coupled150, P/E/H Coupled150, QS `InitialStep=1e-4 MinStep=1e-10 MaxStep=0.02 Increment=1.25 Decrement=2.0 Goal(anode)=5`, inner bare `Coupled { Poisson Electron Hole }`.
- Earlier actual school pp25 lines12,16,29 verified Grid=`n1_msh.tdr`, Parameter=`pp25_des.par`, global Mg IncompleteIonization single declaration. Thus original Wu-style solver appears in **effective preprocessed** deck, not just source. This is a PP configuration check, NOT a Sentaurus 5V success or verified active NtSide macro.
- NEXT (USER TO EXECUTE ON SCHOOL): run only copied GPT Bnull `n25` with intended NtSide=1e18 / Vstop5; preserve existing SDE/mesh, parent Wu, B1. Check actual SWB node parameter values first, and afterward obtain n25 final log anode voltage, `n25_des.out` final convergence, n25_des.err; 5V success UNRESOLVED. No school AI code edits or runs.

## 2026-11-16 JuSubin Bnull preprocessed Grid/Parameter and global Mg verified; Solver pending (OBSERVED)
- School read-only `CMP_PROJECTB_1.0.1_GPT_BNULL/pp25_des.cmd`: Grid=`n1_msh.tdr` line12, Parameter=`pp25_des.par` line16, global Mg IncompleteIonization line29. KST `sdevice_des.cmd` modified 13:06:18, `pp25_des.cmd` 13:19:01, `n1_msh.tdr` 12:13:20. Chronology is compatible with fresh preprocessing but not proof of solver consistency, mesh regeneration, or successful n25.
- Prior assistant `sed` extraction failed due to diagnostic command syntax, not simulation; effective Math/Solve not yet read. Next obtain pp25 Math/Solve via grep; run only copied Bnull n25 NtSide1e18/Vstop5 after effective source verified. Prior FIX1 0.3265V failure pertains to older numerical deck. No school code/run by AI.

## 2026-11-16 JuSubin GPT Bnull school live SDevice revealed Wu baseline settings already restored (OBSERVED)
- User re-ran guarded patch, output `STOP: Solver 설정 확인 필요`, then ran read-only `sed` of actual school `/user/semi/semi437/tmp/myproject/CMP_PROJECTB_1.0.1_GPT_BNULL/sdevice_des.cmd`.
- **OBSERVED live source** `Math { Extrapolate Derivatives RelErrControl Digits=5 ErrRef(Electron)=1e8 ErrRef(Hole)=1e8 Iterations=35 NotDamped=100 }`; `Solve`: Poisson Coupled150, Poisson/Electron/Hole Coupled150, QS `InitialStep=1e-4 MinStep=1e-10 MaxStep=.02 Increment1.25 Decrement2 Vstop`, inner **bare `Coupled { Poisson Electron Hole }`**. `grep IncompleteIonization` shows only line29 **one global Mg incomplete ionization**. `ls "$f".bak*` shows no backups under that glob.
- These settings match functional original Wu parent SDevice from prior actual school diff. Thus this GPT Bnull file appears **already restored via previous overall Baseline copy / other operation**; who/when changed it UNVERIFIED. Latest guarded patch had no effect due missing target old Coupled50/damping. Not a solver syntax error. **No proof of a new n25 run after this restored source**. The prior n25 0.3265V zero pivot/MinStep outcome belonged to earlier GPT FIX1 settings; cannot extrapolate to current source.
- NEXT: SWB Preprocess n25 copied Bnull, verify effective `pp25_des.cmd` has bare QS Coupled, global Mg, Grid=`n1_msh.tdr` and same existing SDE mesh, then rerun ONLY n25 NtSide1e18/Vstop5, capture final voltage/out. SDE/mesh unchanged. B1 must NOT have global Mg copied due previous AlGaN ionization error, and may need separate compatible physics. No AI school edits.

## 2026-11-16 JuSubin school Wu Baseline vs GPT Bnull SDE/.par full diff assessed (OBSERVED source; controlled test PROPOSED)
- User supplied full actual school terminal `diff -u` of working Wu parent `CMP_WU_Copy/sde_dvs.cmd` and GPT FIX1 Bnull `CMP_PROJECTB_1.0.1_GPT_BNULL/sde_dvs.cmd`, plus `sdevice.par`. Read full 218-line user diff. **SDevice .par functional parameters identical**: `LatticeParameters X=(0,0,-1),Y=(1,0,0)`, GaN Mg Ionization E0.15 alpha0 g4 Xsec1e-12, Thermionic Formula1, PooleFrenkel epsPF9.5; comments/whitespace only.
- SDE original stack tP.120/tEBL0/tQW.003/tQB.008/tN3.9 Wm10/Wdmg.005 nSi5e18 Mg2e19 NBg1e15 In.08 preserved as literals; pGaN/nGaN same 3-part segmentation, contact and original mesh rules. Bnull **intentionally** changes nine QW/QB layers to 5 lateral segments with new 20nm left/right GaN BGuard stripes, replacing former QW-edge InGaN with GaN and retaining baseline 5nm Dmg names/traps; adds interface mesh collars x .117-.175 y 0-.035/9.965-10. Expected 51 regions is STATIC, actual generated mesh region count, material/doping and interface quality not proven.
- Prior final Bnull n25 FAIL at 0.3265V with Newton RHS blow-up, zero pivot, MinStep. New SDE/par diff does **not** prove cause. **PROPOSED discriminating Bsplit material-neutral control:** in an independent clone of GPT Bnull, change only the two BGuard calls from `guardMaterial nval pval guardXAl` to `material nval pval alloy`, leaving 51-region geometry, mesh, SDevice QS 50/damping0.1 and Mg scope unchanged. This reconstitutes original parent material and dopant by layer while retaining split boundaries, testing whether material replacement vs region splitting/mesh/current solver/physics drives failure. Require successful 5V and physical comparison, no actual school run/source edit by GPT. Original parent and existing Bnull/B1/Claude variants protected.

## 2026-11-16 JuSubin GPT FIX1 Bnull n25 FINAL FAILURE confirmed (OBSERVED SCHOOL LOG)
- Real school experimental `CMP_PROJECTB_1.0.1_GPT_BNULL/n25_des.out` ends: `|RHS| increased by more than factor 1.0000E+10`, repeated Newton nonconvergence, `Step-size less than MinStep (step-size = 8.3174e-11)`. `n25_des.err` ends `Supernodal had problems (zero pivot) !` twice; other InGaN eDOSMass/hDOSMass interpolation entries aren't demonstrated fatal. End-of-run `Sentaurus Device simulation finished` is process exit, **not** success.
- `n25_des.log` last 3 anode values all `3.265E-01 V` ≈0.3265V; target5V not reached. Peak memory954MB, wallclock1705.73s. Last C-norm max spatial errors: Poisson x0.1242676 y0.006103516 (within left Barrier0 guard x.120-.128,y.005-.025), electron x0.161 y9.21875 (near QW4/Barrier4 lateral center), hole x0.164 y9.453125 (QW4/Barrier4). These are divergent-step maxima, not proof of a single physical root cause.
- **Decision:** GPT FIX1 Bnull n25 numerical FAIL/REJECTED as a successful 5V result; remain UNRESOLVED about root input/material/mesh cause. Historical school parent Wu SDevice vs GPT branch source diff had just two functional changes: global Mg IncompleteIonization -> 3 pGaN scope; QS bare Coupled -> 50 iterations / damping0.1. Must compare actual school Baseline vs branch SDE and .par, effective pp25 / mesh and physics, not increase Iterations/relax MinStep blindly. The copied branch and original Wu parent must remain untouched pending targeted change. Claude variant independent; no simulation/code edit performed by AI this turn.

## 2026-11-16 Project B literature-to-parameter provenance controlled comparison adopted as review gate (PROPOSED, NO SCHOOL RUN)
- 주수빈 요청에 따라 기존 Wu2023 실제 학교 baseline을 유일한 공통 physical/numerical deck으로 유지하며, Yuanpeng Wu2022의 Al barrier 약15%는 B1 첫 후보만, Furtmayr2011은 lateral confinement 및 high-Al optical penalty의 정성 근거로 사용. 나노와이어의 graded-shell polarization doping/strain/QCSE를 planar uniform 20nm guard 결과로 이전 금지.
- User-approved 2026-11-08 B0/Bnull/B1 geometry and input numbers unchanged: original bilateral Damage5nm, 4 QW3nm xIn.08, five barrier8nm, Bnull edge-GaN/B1 edge-Al.15Ga.85N 20nm/side and original traps intact. Lateral width20nm은 CMP 시험 가정, 직접 논문 도출이 아님.
- Exact details in `CMP/PROJECT_B_PARAMETER_PROVENANCE_20261116.md`. School baseline source/PP and B copies still need direct reconciliation; GPT FIX1 numerical/mesh/Mg-scope edits can confound historical B0. If any common physics/solver changes, B0-regression required before B1 vs B0 interpretation. No school source edits nor 5V solver success reported in this review.

## 2026-11-16 13:24+ KST JuSubin GPT Bnull FIX1 early n25 numerical stall confirmed by new school read-only log (OBSERVED)
- School `CMP_PROJECTB_1.0.1_GPT_BNULL/n25_des.log` last 3 `anode` rows all `3.265E-01` V (0.3265V), extremely small sign-changing raw currents. `n25_des.out` later Quasistationary steps near t=0.065291, repeated `Newton didn't converge`, `#iterations larger than 50`, with step reduced 6.9459e-07→3.4729e-07→2.1243e-07→1.0621e-07→5.3107e-08. Under Vstop5, t~0.065291 corresponds anode~0.326455V; **does not demonstrate 5V**. Last displayed iteration at new step starts; NO final `MinStep` or job termination shown, so final outcome remains UNRESOLVED.
- This direct evidence establishes recurring early-n25 numerical stalls despite GPT FIX1 local mesh-collar+QS 50/damping0.1, but **does not prove mesh/solver was the physical root cause** or invalidate baseline. Compare live school parent `CMP_WU_Copy` full SDE/SDevice/.par and pp25 vs GPT experimental source before modifying numerical limits; stop only experimental n25 if repeated stuck. Request short read-only failure-location/source comparison, protect original school parent. No school change made by GPT in this turn.

## 2026-11-16 Lee Project A n21 last log 5V; other nodes running; distinct donor/carbon cases must be isolated
- OBSERVED school terminal last n21 log anode5.000E+00 / electron1.695E-04 / hole2.399E-03 / conduction2.568E-03. Given prior NCEdge5e18 experimental SDE edit, this is **A0m-intended** but refreshed mesh, effective doping and clean solver exit remain unverified. Do not promote 5V log row to complete A0m validation or infer n21 was run on new mesh without PP evidence.
- User states remaining SWB nodes currently running. Those with Carbon ON under NCEdge5e18 are **A1n** sensitivity, not A1u (requires Si=0). Damage trap NtSide varies separately. Do not overwrite source while tasks active. Next separate saved projects to test A0u (Si0 C OFF) then A1u (Si0 C ON) only if A0u succeeds, avoiding repeated known-failing nodes.

## 2026-11-16 13:24 JuSubin GPT FIX1 Bnull n25 school solver screenshot — repeat nonconvergence, 5V NOT SHOWN
- Under school copy `CMP_PROJECTB_1.0.1_GPT_BNULL` View Output, `n25_des.out` includes `#iterations larger than 50` and Newton retry with smaller step at t0.065284 (~0.326V if Vstop5); large iteration errors, not good convergence. No final MinStep/job exit supplied, so NOT claim terminal failure yet. `datexcodes.txt` species-redefined warnings visible but not identified as fatal. Fresh run of GPT FIX1 code is now user-school OBSERVED, whereas completed 5V result remains UNRESOLVED.
- Next read-only terminal `n25_des.log` last anode and `n25_des.out` final step/status. Then compare actual preprocessed school Wu parent/branch structure and choose targeted fix, not iteration escalation.

## 2026-11-16 Project A A0m SDE parameter changed on school; no solver result yet
- **School shell OBSERVED** from Lee: guarded edit of experimental `CMP_A/CMP_WU_Copy_Copy/sde_dvs.cmd` succeeded with output `32:(define NCEdge 5.0e18)`; formerly `NCEdge=0`, now original nominal n-GaN Si level restored within CEdge. Original Baseline and reusable template are outside command target.
- Prior A0u n21 NtSide0 NCN0 NCGa0 SDevice 2.336V Newton/MinStep failed; A0m test must first regenerate SDE mesh and run n21 only to 5V. **SDE rerun/mesh success and 5V solver result unverified.** No claim of carbon performance improvement.
- Control interpretation: A0m = same CEdge segmentation + donor retained + carbon OFF; A0u = donor OFF + carbon OFF; A1u = donor OFF + C_N/C_Ga traps ON. Compare same damage trap conditions and targets. Root cause of failure still under investigation with minimal-check priority.

## 2026-11-16 Project A n21 Wu parent solver comparison, mesh metadata OBSERVED
- Under authorized `semi437`, school Wu baseline effective n21 SDevice solver options (Grid n1_msh.tdr; Digits5; ErrRef e/h1e8; Iterations35; NotDamped100; initial Coupled150; QS InitialStep1e-4 MinStep1e-10 MaxStep.02) equal to the Project A pp21 settings in displayed grep. Original parent mesh is 984164 bytes (Nov3), copied A mesh 1114636 bytes (Nov13), difference 130472 bytes ~13.26%. File size alone not mesh resolution or physical validity.
- Last failed n21 voltage remains 2.336V; root cause not established. Failed-location `grep` only printed C-norm table headers, not the adjacent data rows. Need extract lines following last table header before any mesh/solver changes. No new school TCAD run or edit confirmed.

## 2026-11-16 Project A n21 effective Grid and numerical controls read; solver cause still unresolved
- Actual editable school `pp21_des.cmd` confirms `Grid="n1_msh.tdr"`, `Digits=5`, `ErrRef(Electron/Hole)=1e8`, `Iterations=35`, `NotDamped=100`, initial two `Coupled(Iterations=150)`, and QS `InitialStep=1e-4 MinStep=1e-10 MaxStep=.02`. Prior last anode 2.336V / 5V target, Newton>35, MinStep 5.4037e-11. No confirmation updated mesh vs source, local numerical error position, or Baseline physics equivalence.
- The SDevice preprocessed deck has a resolved grid path; this n21 failure is nonlinear convergence, not a displayed missing-Grid syntax fatal. Pending next baseline comparison, keep geometry sweep/coarsening unrun.

## 2026-11-16 Lee Project A SDevice failure voltage narrowed to 2.336 V (OBSERVED)
- Actual copied-school Project A n21 final three `anode` rows at 2.336V / raw current 2.624e-12; `t=0.467166` out of 5V goal; Newton >35 iterations and MinStep5.4037e-11. **Not a valid 5 V A0u/control result.** Remaining seven red SWB nodes haven't had their own fatal logs inspected.
- The attempt to print solver settings failed only because pasted bash command was duplicated without a separator (`tail: 12bash: invalid number of lines`). `pp21_des.cmd` effective solver/Grid not yet verified. Actual cause of numerical stiffness still unconfirmed; do not conflate SDE mesh generation with physical result validation.
- Next get preprocessed effective Grid/Math/Solve and failure location, compare with working Wu baseline, fix one n21 case before pursuing coarse-mesh parameter screening.

## 2026-11-16 Lee Project A latest evidence — n21 SDevice nonlinear solve fails (OBSERVED, 5V NOT CONFIRMED)
- User supplied actual experiment `CMP_A/CMP_WU_Copy_Copy/n21_des.out` from Nov 13 15:52:25: Newton exceeded 35 iterations; Quasistationary MinStep 5.4037e-11; TDR written and program exited. This does not mean 5V was attained. Same school screenshot marks eight SDevice nodes red, but per-node fatal of other seven remains unverified.
- Screenshot n21 variables NtSide0/NCN0/NCGa0: failure also occurs without activated parameterized damaged/carbon traps. It is a numerical failure in this case, with physical or discretization source as yet unknown. n21_des.err tail side-material DOS interpolation is not proven fatal. Previous tP unbound SDE log appears to predate/stand apart from n21 SDevice run; actual SDE fix/source and mesh provenance must still be read.
- Immediate focus n21 last anode voltage and fail location in out/log, effective Grid/Math/Solve; obtain controlled 5V success before any broad case sweep. Coarse-to-fine screening is a proposed efficiency strategy not a measured fix.

## 2026-11-13 Lee Project A SDE stopped before geometry: undefined tP (SCHOOL LOG OBSERVED; FIX NOT RUN)
- Active copied experiment: `/user/semi/semi437/CMP_A/CMP_WU_Copy_Copy`; school `n1_dvs.out` T-2022.03 reports `SCHEME COMMAND 4; sde:eval: unbound variable: tP`. Active `sde_dvs.cmd` starts with `(define (seg-list)`, missing baseline Scheme initialization before `(add-layer "pGaN" ... tP ...)`. No SDE mesh/Project A SDevice run validated.
- **PROPOSED**, not applied: restore missing Wu pilot variable definitions and `(sde:clear)`/ABA at top of *experimental copy only*; `wC=dC=.200`um, `NCEdge=0` (A0u), and original 10um/5nm/4QW/3.9um/5e18 constants. Existing Wu GitHub 3.2 source is a candidate, not byte-proven last working school baseline.
- Next: apply SDE header after preserving copied file, SDE-only rerun and review fresh `n1_dvs.out` and region/mesh. Keep template `CMP_A/CMP_WU_Copy` and original `tmp/myproject/CMP_WU_Copy` untouched.

## 2026-11-13 Project B RESET workflow adopted — actual final school Baseline source pending upload (DECISION / NO NEW RUN)
- **USER-DIRECTED NEW WORKFLOW**: stop trial-and-error B1/Bnull numerical parameter changes; user will upload **actual final successful Baseline codes** first. Analyze source geometry/doping/MQW/damage/contacts, region-level SDevice Physics (recombination, trap, polarization, Mg incomplete ionization, thermionic), material .par, solver Math/Solve, SWB macros and actual pp/log provenance. Explicitly distinguish known source facts from literature assumptions and generated repo templates.
- Compare against earlier Project B design (B0 original damaged n25; Bnull 20nm/side GaN QW-edge replacement; B1 same region Al0.15Ga0.85N); prepare a **minimal and explicit source-level change plan first**, preserve valid Baseline 5nm damage/22 trap channels and common physics unless demonstrated material incompatibility, independent Bnull/B1 control and mesh. Do not assume the Wu GitHub PROPOSED template is identical to last school baseline.
- After user uploads actual SDE/SDevice/.par and SWB parameters, make **full Bnull/B1 decks** derived from that source; static verify region names, doping, mesh and material physics, then user runs school SWB in sequence SDE→mesh→preprocess→SDevice 5V; diagnose fresh logs and compare matched-current recombination/IV. **No baseline uploaded this turn, no code written, no school TCAD run performed; previous Bnull numerical damping proposal is not validated.**
- Worker for this turn not explicitly newly identified; record as Project B shared workflow without claiming a named person's school run.

## 2026-11-09 Project Bnull school Newton stagnation diagnosed; QS damping-only trial PROPOSED/UNRUN
- **OBSERVED actual user school output, project `CMP_WU_ProjectB`**: `sdevice_des.cmd` Math = Extrapolate/Derivatives/RelErrControl/Digits5/ErrRef(Electron,Hole)=1e8/Iterations35/NotDamped100. Solve initial Poisson150, coupled150; Quasistationary InitialStep1e-4 MinStep1e-10 MaxStep.02 Increment1.25 Decrement2, Vstop goal, Coupled without local options.
- **OBSERVED solver `n25_des.out` 17:34:10 KST**: iterations26..35 error remains ~3.47-3.49 (>1) and RHS ~4.8e-3, electron C-norm max_error ~3.8e-3 at x=.139um,y=0, alternate updates; 35 iterations -> '#iterations larger than 35', then 'Step-size less than MinStep (5.7456e-11)'. 'simulation finished' is process exit, **NOT 5V success**. Prior n25 last-anode ~1.892V remains last known operating point.
- **PROPOSED minimal Bnull-only numeric trial**: preserve entire deck, original n21/n25 common Baseline, all 22 damage traps/physics/geometry/contacts and Math. Change ONLY the Quasistationary inner `Coupled { Poisson Electron Hole }` to `Coupled(Iterations=50 LineSearchDamping=0.01) { Poisson Electron Hole }`; backup source first, check exactly one matching line, regenerate SWB pp25, rerun n25 and verify last anode at 5V/done. No runtime result yet; if still fails inspect interface/mesh near x=.139/y=0. Source original NOT copied into public GitHub.
- B1 ALBARRIER separately has resolved `Grid="n1_msh.tdr"` in pp25 but still requires solver rerun/5V verification.

## 2026-11-09 Project B1 effective Grid now present; Bnull log collection shell issue (USER TERMINAL, OBSERVED)
- Actual school terminal under `/user/semi/semi437/tmp/myproject/CMP_WU_ALBARRIER`: `grep -nE 'Grid[[:space:]]*=' pp25_des.cmd` returned `12:  Grid="n1_msh.tdr"`. Unlike the earlier stale pp25 without File/Grid, current effective preprocessed deck has a resolved mesh path. This is **OBSERVED Grid binding only**, NOT proof that n25 was rerun or reached 5 V; updated file mtime not yet supplied.
- Subsequent attempted Bnull diagnostics via multiline `bash -lc '` failed in the current shell with `Unmatched '`, `p=...: Command not found`, and `$p` resolving to `/usr/sbin`. These are shell-command/quoting issues, NOT TCAD errors or new Bnull results. The old Bnull `CMP_WU_ProjectB` Newton/MinStep nonconvergence near 1.892 V remains UNRESOLVED.
- **NEXT:** B1 rerun copied SWB n25 only, inspect new n25_des.out/err/log for mesh read, fatal and last anode voltage; maintain original baseline. Bnull obtain read-only Math/Solve source and n25_des.out/err using individually entered full-path commands, then diagnose minimal convergence correction. No new TCAD code modified, no new simulation result observed.

## 2026-11-09 Lee Project A Claude independent review and USER DECISION A1u-D sensitivity — NO NEW SCHOOL TCAD RUN
- **USER DECIDED 19:08 KST:** keep original Wu10 main A1u unchanged (5nm Dmg and n+ Si doping preserved); at 200×200nm representative geometry add just one **A1u-D** *future sensitivity* case, which removes Si and adds C_N/C_Ga traps inside the upper (x=.172..372um) segments of both Dmg_nGaN while preserving original damage trap physics. A1u-D code not yet written or run; splitting damaged regions would need corresponding Physics Region names/22-base-channel coverage and does not leave literal original 22 Region names unchanged in that sensitivity branch. Combined variant not pure Si-only effect.
- **Claude independent static review, USER-SUPPLIED report**: 18e59e5e62e7ae0fdec94197cc2cbabf13fceb115dae57e2b35b5e527b0b6c56 candidate 200×200nm SDE bracket/geometry tests PASS (30+6=36 expected, Dmg22 unchanged in main, nGaN area39um², plausible contacts); verdict SDE-only GO **in proposal sense**, SDevice conditional, proposed 35 geometry sweep NO-GO pending revision. **Claude did not execute TCAD or modify school.** Main candidate A0u is Si-off with C traps absent until SDevice.
- **Critical version conflict:** later complete paste-ready full SDE file SHA256 **8b303e8701930f1eb55e36bcb583d18dd2ad0c744f9b1513aa1e067316b9aa97** was locally rehashed by GPT; **NOT the 18e file Claude validated** despite identical basename. Do not infer review applies byte-for-byte to 8b; choose and verify actual school file SHA before running. Earlier school diff -q only proves source identity at that past time.
- **GPT review**: 5nm n+ lateral bypass plausible concern, but 2e12cm-2 charge balance relies on unmeasured trap occupancy, not proof; user sensitivity plan appropriate. Strict claim `FromConBand` invalid is **unverified**: public Sentaurus Training trap section13 shows FromConBand, example section4 uses fromCondBand, Claude claims T-2022.03 UG fromCondBand; actual installed syntax must decide. `q∫Rad_QW/I` external-current-normalized QW radiative proxy not intrinsic IQE; low-J n21−n25 radiative difference not strict theoretical bound; 50nm→10nm prior intent not yet replaced by Claude's proposed 4×4/25nm option.
- **NEXT:** in copied CMP_A SDE only, ensure chosen file/version SHA/back-up, perform **SDE-only n1 smoke**, inspect 36 region/CEdge Si=0/original Damage/contact/mesh outputs; no SDevice until actual school SDevice/PAR inspected and proper Region Traps/CurrentPlot/Workbench Grid. Freeze baseline original n21/n25. Detailed source-qualified handoff: `CMP/PROJECT_A_CEDGE_CLAUDE_REVIEW_HANDOFF_20261109.md`. No new source/script/solver execution observed.

## 2026-11-09 JuSubin B1 ALBARRIER SDevice full-source restoration COMPLETED ON SCHOOL (OBSERVED TERMINAL), solver rerun pending
- Worker pasted actual school terminal output from guarded Bash restore command. Input: untouched `CMP_WU_Copy/sdevice_des.cmd` as source, truncated `CMP_WU_ALBARRIER/sdevice_des.cmd` as destination, destination backup created with timestamp. Command returned `RESTORE COMPLETE`; output `RESTORED HEADER` begins with candidate comment then `File {` and `Grid="@tdr@"`. `grep -n "IncompleteIonization("` returned 3 region-scoped Mg declarations (lines 35,39,48). `grep -c "Traps("` returned 22. Script's guarded checks also passed (source File, baseline 22 traps/1 global ionization, generated full source File/Grid/22 traps/3 Mg).
- Thus **B1 actual school SDevice source was repaired**, unlike prior GUI paste attempts. Still NOT YET verified that Workbench preprocessing produced proper `pp25_des.cmd` Grid=`n1_msh.tdr`, that SDevice runs without new error, or that 5V was reached. School project folder names unchanged.
- NEXT: reopen school copied `CMP_WU_ALBARRIER`, avoid saving stale GUI editor buffer; run/preprocess n25 for NtSide1e18 Vstop5 and inspect `pp25_des.cmd` Grid and `n25_des.out`/log; do NOT claim successful simulation until 5V and done verified. Preserve original `CMP_WU_Copy` and Bnull separate Newton nonconvergence blocker (1.892V).

## 2026-11-09 JuSubin B1 missing geometry ROOT CAUSE confirmed: truncated SDevice input (OBSERVED) — full file restore PROPOSED
- School direct read-only: `CMP_WU_ALBARRIER/sdevice_des.cmd` and preprocessed `pp25_des.cmd` both begin at `Physics (Region="DmgL_QW3") {`, **not** with required `File {`, `Electrode {`, global `Physics {` etc. Earlier preprocessed grep Grid/Parameter returned no lines, even though `n1_msh.tdr` 1.4MB exists. This directly explains `Couldn't find name for geometry file !`: the source was truncated, so SDevice has no Grid= at all. It is NOT a missing mesh file, material error or Newton solver issue.
- Fix ready **ONLY AS CHAT ARTIFACT**, not applied on school: complete previously static-checked B1 `sdevice_des.cmd` (5,929 bytes, SHA256 `5453e103767cdd4568537684701973add43956f0a2b06bd49eb95c25d98c4625`), available `CMP_WU_ALBARRIER_SDEVICE_FULL_RESTORE_20261109.cmd`. Includes full File Grid=@tdr@, Electrode, global Physics, Clean_pGaN + DmgL/R pGaN scoped Mg IncompleteIonization (3), all original 22 Dmg Trap blocks, Plot/Math/Solve; unchanged SDE/Mesh/5V goal/parameter file. Local static checks PASS. NOT RUN ON SCHOOL YET.
- Immediate NEXT: in *copied* school `CMP_WU_ALBARRIER`, edit SWB SDevice source (`sdevice_des.cmd`), **Select All, replace full contents, Save**, not a fragment; verify via read-only `head -n 15 sdevice_des.cmd`, `grep -c 'Traps(' sdevice_des.cmd` (=22) and after preprocess `pp25_des.cmd` Grid should resolve `n1_msh.tdr`. Then re-run only SDevice n25; if new fatal inspect fresh out/err/log. Preserve Baseline `CMP_WU_Copy`.
- Bnull separate blocker remains Newton MinStep near anode1.892V, not addressed by B1 source fix; do not claim either 5V success. No public GitHub raw copyrighted Sentaurus deck uploaded.

## 2026-11-09 JuSubin confirms Project B SDE mesh files exist, B1 preprocessing Grid unresolved, Bnull stops at 1.892V (ACTUAL SCHOOL LOG)
- Worker supplied read-only shell results for `CMP_WU_ALBARRIER` (B1) and `CMP_WU_ProjectB` (Bnull). BOTH have `n1_msh.tdr` 1.4MB in school folder. B1 SDE source: Wguard=.020um, xAlB=.15, guardMaterial=AlGaN; Bnull: Wguard=.020um, xAlB=0, guardMaterial=GaN. Source configuration observed, but SDE 51-region mesh map not independently checked.
- B1 `grep 'Grid|Parameter' pp25_des.cmd` returned **nothing** and `n25_des.log` no final anode rows; cannot yet tell whether pp25_des.cmd missing entirely vs empty/unmatched Grid section. Latest fatal `Couldn't find name for geometry file !` despite available n1_msh.tdr; preprocessor/mesh binding issue suspected, NOT proof missing mesh file.
- Bnull `pp25_des.cmd` explicitly Grid=`n1_msh.tdr` and Parameter=`pp25_des.par`. Last anode entries from `n25_des.log` are at 1.892V and total current ~3.65-3.68e-17 (log units unconfirmed); Newton fails at MinStep 5.7456e-11 before 5V. No simulated performance confirmed; do not take 'Sentaurus Device simulation finished' as 5V completion.
- NEXT read-only B1 `ls -l pp25_des.cmd sdevice_des.cmd n25_des.log`, `head`/`grep` file for Grid/Parameter + `grep` source File block; Bnull inspect failed-point log and first coupling error, compare true source for proper mesh/refinement before changing numerics. Preserve both branch files and original `CMP_WU_Copy` untouched. No new code or solver run this turn.

## 2026-11-09 JuSubin Project B school logs clarify TWO DISTINCT BLOCKERS (READ-ONLY OBSERVED)
- Worker 주수빈 supplied direct shell output for two actual school folders. **B1 `CMP_WU_ALBARRIER/n25_des.out`** now ends with `Couldn't find name for geometry file !`; same text occurs in `n25_des.err`. Thus previous AlGaN Mg missing-ionization fatal is not observed in this latest run; SDevice fails before reading mesh, so B1 transport/5V not evaluated. Likely Workbench Grid=@tdr@ resolving to missing/unbound mesh, but actual `pp25_des.cmd` Grid and mesh file must be inspected before asserting root cause/patching.
- **Bnull school `CMP_WU_ProjectB/n25_des.out`** reached coupled Newton step but `#iterations larger than 35`, then `Step-size less than MinStep (5.7456e-11)`. It wrote n25_des.tdr and printed `Sentaurus Device simulation finished`, which is PROCESS exit, NOT a confirmed 5V DC sweep completion. Last reached anode voltage and BGuard mesh/region presence are not known. n25_des.err displayed InGaN eDOSMass/hDOSMass interpolation notes, not shown to be fatal.
- These are **different errors**, not shared Mg issue; no new simulations or changed source in this reading. Avoid MinStep/physics edits without evidence.
- NEXT read-only for each branch: inspect preprocessed `pp25_des.cmd` File Grid mapping, list actual `*_msh.tdr` files and SWB SDE dependency for B1; for Bnull inspect last n25_des.log anode voltage, whether BGuardL/R appears in generated mesh/log and last failed t/V; then minimal fix and rerun separately. Preserve original `CMP_WU_Copy`.

## 2026-11-09 JuSubin Project B1 first school SDevice Mg ionization failure and proposed source fix — NO SUCCESSFUL RERUN
- OBSERVED screenshot: school CMP_WU_ALBARRIER SDevice n25_des.out fails material initialization: The doping species MagnesiumActiveConcentration has no incomplete ionization parameters in the parameter file (region BGuardL_Barrier1, material AlGaN). Visible datexcodes.txt variable redefined lines in n25_des.err and license expiry warnings are separately noted, not yet proven fatal.
- Diagnosis: original B1 code globally enabled IncompleteIonization for MagnesiumActiveConcentration, while sdevice.par defines Mg Ionization Species only within GaN. Adding undoped AlGaN BGuard regions reveals mismatch. Root cause based on screenshot and supplied source, NOT yet confirmed via new preprocessed school deck.
- PROPOSED minimal repair: remove global Mg IncompleteIonization, enable same model in only three pGaN regions Clean_pGaN, DmgL_pGaN, DmgR_pGaN. Preserve all 22 original damaged region traps and existing SDE, SDevice solver, polarization, Thermionic and sdevice.par. No fabricated AlGaN Mg constants.
- LOCALLY OBSERVED: 2 corrected full SDevice source files in original conversation, bundled ProjectB_MgIonization_Fix_20261109.zip SHA256 cafbd5b78b6177fd771fba99718882047705bddeccab063d430ca6d85a3ad859. Static checks PASS (3 region-only Mg declarations, 22 unchanged Traps); actual school T-2022.03 SDevice retry PENDING. The ZIP is user-chat-only, NOT uploaded to public GitHub because proprietary Sentaurus commands are excluded.
- Next: replace SDevice input of independent school CMP_WU_ALBARRIER copy with corrected file, re-run only n25; inspect fresh out/err/log for first failure or 5V completion. Baseline original must remain unchanged. Bnull should apply the same correction before its first solver run.

## 2026-11-09 — 주수빈 Project B Bnull/B1 source packages drafted; STATIC CHECKS ONLY (NO SCHOOL TCAD RUN)
- Project B engineering input-deck drafts now CREATED OFF-SERVER in this chat: B1 Al0.15Ga0.85N, Bnull GaN, each 20nm inside preserved 5nm bilateral MQW damage, 9 layer splits / expected 51 SDE regions, 22 original Trap regions unchanged, separate 1nm×2nm local refinement. User-supplied Wu10 source and physics reused, full school generated pp provenance and mesh remain unverified. Package `CMP_ProjectB_B1_Bnull_Wu10_FirstRun_20261109.zip` is available only in chat, no raw proprietary source committed to GitHub. Static checks and synthetic SVisual Tcl data-flow pass; NO SDE/Mesh/SDevice school run or optical performance result. NEXT: create actual SWB copies and SDE-only Bnull then B1 validation, run 5V after passing structure gate.

## 2026-11-08 USER DECISION B1+Bnull CONFIRMED; 4th presentation preparation
- 주수빈 explicitly chose Project B **B1 internal Al0.15Ga0.85N 20nm per edge** (existing design freeze v1.0) **with mandatory Bnull equal-geometry GaN replacement control**, while preserving external 5nm damaged Trap regions of Wu10um `CMP_WU_Copy` working Baseline. QW InGaN width replaced 40nm/10um=.4%; performance still unmeasured. No Project B code or simulation run, school baseline unchanged.
- New presentation request: 4th PPT must compare former hybrid multiple-source model vs new Wu2023-primary working baseline, show source-attributed actual n21/n25 electrical/5V QW/sidewall trap evidence with no fabricated optical IQE or AI-generated TCAD images, then A GaN:C and B AlGaN+Bnull exact numeric regions/literature. Await senior Seoul National University reference PPT upload; slide visual parity not assessed yet.
## 2026-11-08 JuSubin DESIGN FREEZE — first Wu10 A/B numeric geometry approved for code draft, not verified performance
- User explicitly requested final A/B physical values/regions/directions before coding. Reference `CMP/PROJECT_AB_WU10_DESIGN_FREEZE_20261108.md` = **approved first-run design spec**; not a proven experimentally optimal GaN:C/AlGaN width, not demonstrated material-processing method, not strict Wu reproduction or completed simulation. Lee previously approved A-u concept, but no independent Lee numeric approval claimed.
- Shared damaged Wu10 reference `CMP_WU_Copy` n25 NtSide1e18 plus clean n21 diagnostics preserved; no model physics/contact/traps/sidewall damage changed. Project A: x=.172-.372, inner left y=.005-.205/right9.795-9.995um in nGaN; Si OFF only here; C_N acceptor6e17 Ev+.9, C_Ga donor3e17 Ec-.11 sigmae/h1e-15, C_total1e19 metadata. Project B: x=.120-.172, inner y left.005-.025/right9.975-9.995um Al0.15Ga0.85N replacing 20nm per QW/QB side; preserve original Dmg, barrier low background NBg1e15; InGaN QW active width reduced40nm (0.4%).
- Source: recovered GitHub 3.2 code generates 33 region baseline; A planned 36 region partition/B planned 51 region, require new mesh refinements. **Original school live SDE effective pp1/mesh remain UNVERIFIED**, no new code, mesh or SDevice run today. Coding stage starts by preserving master and comparing school copy source before execution; physical result uses matched-J10 absolute QW Rad + net sidewall trap loss + Vf and controls A0u/Bnull.

## 2026-11-08 USER DECISION — Wu 10um selected as A/B WORKING COMPARISON BASELINE
- 주수빈 explicitly: “알았어. 일단 지금확정한 baseline으로 projectA와 B를 이어나가자.” Shared **engineering working comparison parent = actual active school `CMP_WU_Copy` Wu-inspired 10um**, not a newly run/final IQE-certified model. Current n25 damaged Trap ON is A/B reference; n21 clean Trap OFF is diagnostic; both saved results protected. New dated spec: `CMP/WORKING_BASELINE_WU2023.md`.
- Key known working values: 10um, nGaN3.9um Si5e18, 4×In0.08 QW3nm, GaN barriers8nm, Mg2e19 input, pGaN120nm PILOT, EBL0nm PILOT, both sidewalls 5nm damaged. Keep actual school contacts/physics/trap/mesh unchanged between branches; Wu Fig.1(b) AlGaN depiction does not determine EBL thickness. No new school run/source edit.
- IMPORTANT LINEAGE DISTINCTION: older protected `CMP/COMMON_BASELINE.md` defines a **different Kou 4um hybrid**; retain it as historic v1, do not conflate with Wu A/B parent or silently change it. Prior 주수빈 Bspan3/Wedge0.1/xAlB0.15 and previous B runs are **Kou-derived 4um** and are not transferable/compared without a new Wu-specific SDE geometry review.
- Roles: A 이택규 (GaN:C n-side A-u primary); B 주수빈 (lateral AlGaN barrier, precise Wu-target edge region/active area **not yet fixed**).
- Working Baseline selection resolves **scheduling block** for isolated A/B development; strict Wu structure/contact fidelity, 2D J normalization, matched-low-J QW Rad/net sidewall trap-pair losses and quantitatively defensible final efficiency remain **UNRESOLVED**. Stage next school actual-source inventory, isolated versioned A/B clones/mesh-only proof, controlled matched-J comparisons. No A/B result yet.

## 2026-11-08 JuSubin Wu original full PDF verification — AlGaN appears in Fig.1(b), EBL0 remains pilot assumption
- Direct original 10-page Wu 2023 primary PDF supplied by 주수빈 (DOI 10.1016/j.micrna.2023.207542); GPT inspected page 2 schematic and Sec.1.1. Fig.1(b) capture-diffusion schematic **labels AlGaN between p-GaN and MQWs**. Fig.1(a) main device sketch does not separately label its thickness; text does not state AlGaN/EBL thickness, Al composition, doping, or explicit EBL designation. Thus **cannot claim Wu paper proves no EBL**; cannot assert any specific EBL thickness as paper fact. Distinguish schematic evidence from exact TCAD input.
- Wu original explicit: width10um, nGaN3.9um/Si5e18, In0.08 QW3nm x4/GaN barrier8nm, pGaN Mg2e19, sidewall traps 5nm on both sides, piezoelectric/incomplete-Mg/field-related-trapping/Radiative/SRH/Auger. Wu Sec2.2 uses Silvaco TCAD, current school model uses Sentaurus. Original Fig.1(a) additionally depicts ITO, SiO2, realistic contact layout. Present school pGaN120nm and EBL0nm remain inferred **pilot assumptions**; no automatic EBL revision or claim of exact Wu reproduction.
- Paper trap-density scan Sec2.2: 1e17 to 2e18 cm^-3. Table1 capture-diffusion fitting cross sections are not a direct specification of simulator trap cross sections. **Blockers remain:** paper-to-school detailed AlGaN/contact/trap equivalence unverified; matched low-J QW radiative/net defect pair loss and final quantitative baseline unverified. All existing n21/n25 results preserved, no new run or code edit.
- Next practical step: correct presentation citation/qualification to state Wu Fig.1(b) AlGaN; retain Wu-inspired pilot for work, investigate AlGaN geometry only if strict reproduction is intended; prioritize existing agreed matched-low-J optical gate before final IQE claims.

## 2026-11-06 Lee question — is Wu Copy EBL=0nm acceptable for final baseline? (literature review; no run)
- **User asked**, not a user approval to change stack. Actual school pp1_dvs.cmd previously observed tEBL=0.000um; 10um Wu-inspired model, pGaN 0.120um, and prior n21/n25 5V successful are unchanged. Baseline state remains WORKING PILOT, not final scientifically frozen.
- **Evidence:** Wu (2023) accessible publisher methods snippet https://doi.org/10.1016/j.micrna.2023.207542 describes MQWs/nGaN/pGaN/5nm Dmg but EBL presence/absence/thickness in Fig1 is **NOT independently verifiable from accessible original structure**; cannot claim tEBL=0 precisely reproduces Wu. Distinct blue microLED work Lu et al., IEEE TED 71 (2024), doi:10.1109/TED.2024.3478197, reports better low-current performance without p-AlGaN EBL in its tested design; Baek et al., Nat Commun 14,1386 (2023), https://doi.org/10.1038/s41467-023-36773-w, discusses EBL reducing electron overflow but introducing polarization-driven hole injection barriers. These show EBL=0 is physically plausible, NOT that this Wu Copy's zero EBL is quantitatively validated.
- **Saved data at 5V (rounded raw 2D terminal units):** n21 OFF anode electron current 1.695e-4, total 2.569e-3 => 6.598%; n25 ON electron 1.690e-4, total 2.566e-3 => 6.586%. These are terminal **electron-current component fractions**, not an independently proven MQW bypass/leakage fraction, and 5V corresponds to very high stripe J~2.57e4 A/cm2 conditionally; not enough to decide low-J overflow or optical IQE.
- **Interpretive recommendation, PROPOSED:** maintain EBL0 for isolated Wu-inspired pilot and controlled Project A/B comparisons rather than adding an unapproved new layer, because doing so also changes hole/polarization/transport and confounds comparisons. At scientific baseline freeze check correct low-J matched-current QW radiative vs all loss (existing named G3/optical gate) and, if available, p-side electron current density/transport balance; verify actual Wu Fig1 if the claimed goal is exact paper reproduction. Add EBL-vs-no-EBL sensitivity ONLY if evidence of major electron leakage/poor injection appears or stricter paper fidelity requires it, not mandatory rerun now. No run, code change, EBL decision flip, or revised team freeze.

## 2026-11-06 Lee Project A selected A-u direction (planning only)
- USER DECISION forwarded with timestamp 20:12 KST: A-u GaN:C edge with local Si removed is primary Project A path; A-n retaining Si limited to 1–2 sensitivity points. School/Wu baseline NOT changed; this is not a final calibrated design or confirmed process.
- PROPOSED Wu Copy 10um n-side Cedge geometry inside intact 5nm Dmg; controls A0m(Si on,C0) and A0u(Si off,C0), then carbon effect versus A0u at matched J. G3 matched-J baseline optical spatial data not confirmed; baseline final physical freeze remains unresolved.
- Cao 2023 source https://doi.org/10.1038/s41598-023-41678-1 uses CN <=6e18 cm^-3 in its actual trap sweep, distinct from nominal total C 1e19; Claude proposed CN=1e19 and 2e19 are extrapolations/stress cases. Thresholds (20% gain, 5mV/2% null, p-side fallback) NOT approved. No new school simulation or code edit.

## 2026-11-06 Lee Wu low-J spatial TDR availability scoped — n21/n25 pair only in project root
- School read-only `find . -maxdepth 1 -type f ( -name 'n21*.tdr' -o -name 'n25*.tdr' )` listed only `n21_des.tdr`, `n25_des.tdr` from active Wu Copy root. This is a filename/filter finding, not complete recursively audited snapshot coverage or TDR time-step introspection.
- Existing 5V OFF/ON 2D QW integration and C1 low-J electrical IV difference remain valid, but low-J spatial radiative/trap net recombination and low-J IQE loss are **not established**. No new school run/source edit.
- Working Wu-inspired PILOT use for Project A is **recommended conditionally** based on no gross physical source inconsistency and clear low-J electrical sensitivity; do not equate recommendation with user-approved final Baseline, validated Wu clone, or quantitatively proven optical decrease.

## 2026-11-06 Lee Wu Copy gross physical source screen — no obvious p/n/contact reversal; optical low-J pending
- OBSERVED school `CMP_WU_Copy` source grep: `pp1_dvs.cmd` defines pGaN 0.120um first, EBL0 (pilot); places anode at x=0 and cathode at x=Xend; `pp25_des.cmd` declares `Piezoelectric_Polarization(strain)` and 5V anode goal; earlier inspected `pp25_des.par` sets `LatticeParameters X=(0,0,-1),Y=(1,0,0)`. No school edits/simulations.
- Sentaurus Training sdevice §16.3 (https://ghzphy.github.io/Sentaurus_Training/sd/sd_16.html) gives the exact LatticeParameters as standard **UCS** x antiparallel to c-axis; plausibly consistent with p-side x=0 and n-side at +x, conditional on actual school UCS/TDR convention. Not a direct measured polarization-sign validation and not exact Wu Fig1 fidelity.
- DECISION: minimal gross-error screening found no evident wrong p/n contact ordering or disabled polarization; Wu-inspired 10um pilot may proceed to one decisive matched-low-J optical check, not final scientific baseline acceptance. Next read-only check saved spatial states around J10 A/cm2 OFF V3.206047 / ON V3.249371, ask permission before any needed rerun. QW4 mechanism and mesh remain limitations, not immediate blockers for pilot workflow.

## 2026-11-06 Lee Wu Copy C1 low-J I-V first successful read-only comparison — OBSERVED INTERPOLATED
- Worker 이택규 executed corrected AWK token-stream parser directly on school `/user/semi/semi437/tmp/myproject/CMP_WU_Copy/n21_des.plt` Trap OFF and `n25_des.plt` Trap ON. **Actual school output**, no new SDevice run/code edits: `POINTS OFF=100 ON=172`; conditional 2D stripe J range OFF6.43e-14..2.57e4 A/cm2, ON5.94e-14..2.57e4 A/cm2. Last values OFF V5.0000 J2.569e4; ON V5.0000 J2.566e4, agree with archived 5V terminal rows.
- At target J in A/cm2, interpolated `(V_OFF,V_ON,deltaV_ON-OFF,deltaI_ON_at_V_OFF/I_OFF)`: 0.1:(3.030022,3.073078,+0.043056V,-35.9422%); 1:(3.140705,3.204527,+0.063822V,-77.7924%); 10:(3.206047,3.249371,+0.043324V,-89.3471%); 100:(3.280607,3.301718,+0.021111V,-54.0779%); 1000:(3.412496,3.419819,+0.007323V,-8.6693%).
- **Scientific interpretation (DERIVED):** Trap ON shows a much stronger electrical current-suppression response at low/mid stripe J than at 5V J~2.57e4 A/cm2 (prior rounded fixed-5V difference -0.1168%). This strongly supports that evaluating sidewall effect only at 5V was inadequate. The electrical delta is not a direct IQE loss or verified sidewall net pair loss at low J. Parser uses FIRST crossing and log-linear interpolation from original I-V points; monotonicity/looping, noise, and full precision should be checked only if interpretation demands it; not proof of transport mechanism by itself.
- **Now resolved for pilot:** the major `low-J data absent/5V obscures trap impact` screening blocker is resolved at **I-V level** using existing PLT; no extra simulation needed to establish current suppression. Current 5V radiative/QW4 and explicit trap analyses remain as recorded.
- **Remaining:** need actual low-J recombination / trap-aware optical efficiency if final IQE-vs-J claims desired (not in these PLTs); n-side QW4 ~91% radiative source unexplained (not automatically error); school polarization orientation `pp25_des.par` read-only check, Wu Fig1 EBL/pGaN/contact fidelity, Nt/method/mesh sensitivity, 2D stripe vs 3D pixel. Prior hGap/n29 rerun canceled/no rerun. Wu pilot CONDITIONAL GO; final Baseline NO-GO pending evidence, not physical failure.
- **Next one proposed read-only:** school `grep -n -i -A3 LatticeParameters pp25_des.par` from `CMP_WU_Copy`, but only when user wants next; don't repeat I-V or QW integration.

## 2026-11-06 Lee Wu Copy independent Claude review — trap accounting RESOLVED (eGap once); pilot CONDITIONAL GO, final baseline NO-GO
- User supplied Claude independent review dated 2026-11-06, no school execution/source changes. Claude permission to push denied; logged as third-party review, not a fresh GPT verification of school or UG PDFs.
- Claimed **stationary local trap accounting RESOLVED by Claude:** count `eGapStatesRecombination` once as net trap electron–hole pair loss (T-2022.03 UG Ch17 Eq525-529 pp553-554 cited by Claude); eGap+hGap would double count; conventional `SRHRecombination` lifetime contribution distinct (Eq395 p473). Balance residuals as derived: OFF1.8776e13, ON no trap6.0614e13, ON eGap22 once1.8736e13, ON twice-2.3143e13. Closure conditional on unmeasured non-QW/cathode-hole contributions; not an independent complete conservation proof. No hGap rerun.
- Claude computed `q∫Rad_QW/I` OFF61.7675% ON61.6165% (-0.1510 pp), and QW four-channel rate proxy OFF66.2156% ON66.0432%. Existing 3-term IQE OFF66.215622%, ON66.227019% excludes explicit traps. These represent distinct denominators, not interchangeable EQE/IQE.
- At 5V stripe J≈2.57e4 A/cm² if A/um, AreaFactor1 and W10um (Claude says UG p58); Ie leakage ~6.60%, Auger/Rad~0.45, eGap22/Rad~0.00424; high-J-only data inadequate to assess low-J edge traps. QW4 91% of QW Rad (NOT IQE) in OFF/ON may be physical but carrier-polarity/transport source remains UNRESOLVED. School EBL0, pGaN120nm, planar electrodes only provisional Wu fidelity; n29 Nt1e17 stopped at2.42V.
- Claude's judgment: Wu Copy pilot **CONDITIONAL GO for workflow only**, final Baseline **NO-GO**, not verified exact Wu replica or final team acceptance. Essential gates low/mid-J response, QW4 explanation, Wu Fig1 source, Nt/mesh sensitivity.
- **NEXT single read-only C1 (PROPOSED, NOT RUN):** `python3 wu_iv_compare.py n21_des.plt n25_des.plt 10.0` from Claude project `cmp/WU_REVIEW_20261106/`; this script's presence on school machine is **NOT VERIFIED**. Low J 0.1–10 A/cm² compare ΔI/I, same-J ΔVf/ideality; ≥1% is a heuristic not universal acceptance gate. C2 inspect school `pp25_des.par` LatticeParameters later. No new solver runs/edits; cancelled hGap/n29 stay cancelled.
- **Rounding reconciliation required:** displayed 5V 4-digit logs give ΔI/I -0.11678%, whereas Claude detailed current/optical-derived values imply ~-0.0856%; precise PLT input not provided, so preserve BOTH with provenance. From rounded log + prior 3-term proxies GPT recomputes balance residual OFF~2.154e13 and ON~1.596e13 (once), different from Claude's precise-derived values; does not disprove Claude, but forbids asserting exact residual verification.

## 2026-11-06 Lee workflow correction — CMP_WU_Copy remains active; Kou V2 audit archival only
- **USER DIRECTIVE / PROPOSED WORKFLOW:** 이택규 corrected assistant's mistaken switch from active school `/user/semi/semi437/tmp/myproject/CMP_WU_Copy` to historical `~/CMP_BASELINE_2.0.0_V2`. Resume **Wu-based 10um candidate** using already completed 5V `n21_des` Trap OFF and `n25_des` Trap ON; preserve both.
- Previous 2026-11-06 Kou V2 n2/n6 file checks and successfully completed intended 3.6V logs were real OBSERVED archival facts, **not evidence the user chose to resume Kou, not a decision to replace Wu, and not a Baseline GO**. Do not continue Kou n2/n6 RadiativeRecombination analysis in this workstream absent new instruction.
- NEXT Wu, READ ONLY: open `CMP_WU_Copy/n21_des.tdr` and `n25_des.tdr` in SVisual; inspect 5V QW1-4 `RadiativeRecombination` spatial maps and regionwise integrals, then sidewall `SRHRecombination` and already saved `eGapStatesRecombination`. Avoid interpreting eGap alone as full net trap loss or simple three-term IQE as trap-inclusive IQE. No new run, source edit, or canceled hGap rerun. Later decide candidate suitability using evidence; no baseline freeze yet.
- Assistant acknowledged the misdirection and corrected active project after user's explicit question "엥 근데 지금 CMP wu copy 해야하는거 아니야?".

## 2026-11-06 Lee Kou V2 n2/n6 full configured 3.6V sweeps finished normally — OBSERVED; optical emission proxy next
- Worker 이택규 checked actual school effective `pp2_des.cmd`/`pp6_des.cmd`: first Quasistationary `Goal { Name="anode" Voltage=2.0 }`, second `Goal { Name="anode" Voltage=3.6 }`, followed by `Plot(FilePrefix="n2_end")`/`Plot(FilePrefix="n6_end")`. Hence 3.6V was **configured endpoint, not an early halt from a 5V goal**.
- Actual `n2_des.log` end: `Writing 'n2_des.tdr' ... done`, `Sentaurus Device simulation finished`, `Good Bye !`, 2026-10-14 15:44:14 KST, wallclock 7230.65s (~2h 00m 30.65s). `n6_des.log`: same normal ending, 2026-10-14 17:43:51 KST, wallclock 7173.64s (~1h 59m 33.64s). Prior terminal output at 3.6V n2 OFF 3.647e-8, n6 ON 9.220e-9; difference -74.72% (raw fixed-V current, **not** IQE).
- **Resolved numerical-status blocker:** V2 nodes 2 and 6 completed their *intended* 3.6V sweep. This does NOT confirm physically realistic LED emission, valid external light intensity, true current-density, IQE decrease, identical source decks except traps, or Baseline freeze.
- NEXT READ ONLY: open saved `n2_end_des.tdr` and `n6_end_des.tdr` in Sentaurus Visual, inspect `RadiativeRecombination` 2D maps with matched color scale and QW1–QW4 region field integration; if field is absent, inspect effective plot output declaration before any rerun. Map is internal photon-generation proxy, not measured brightness or optical extraction. Also assess QW4 dominance and SRH/trap loss without unverified double counting. Preserve outputs and unapproved hGap rerun.

## 2026-11-06 Lee Kou V2 3.6V node 2/6 effective trap sources and terminal last rows — OBSERVED; physical GO UNRESOLVED
- Worker 이택규 ran school read-only Bash loop under csh/tcsh via `bash -lc` in `~/CMP_BASELINE_2.0.0_V2`: for n=2,6, grep source traps/Pol and latest anode row.
- Effective `pp2_des.cmd` (OFF) has `Piezoelectric_Polarization( strain activation=0.5 )`; six displayed damaged-region `Traps(... Acceptor Level fromValBand EnergyMid=0.75 Conc=0 eXsection=1e-15 hXsection=1e-15)`. `pp6_des.cmd` (ON) has same polarization command and displayed traps `Conc=1e18`. This grep samples first six lines, not a complete source diff.
- Last displayed anode rows: n2 OFF at 3.600E+00V electron2.903E-19 hole3.647E-08 total3.647E-08; n6 ON at 3.600E+00V electron4.432E-22 hole9.220E-09 total9.220E-09. Derived (ON-OFF)/OFF = (9.220e-9/3.647e-8-1)*100≈-74.72%, a **raw fixed-voltage terminal-current change**; NOT IQE, isolated sidewall nonradiative loss, physical current density, or independent cause proof.
- Two 3.6V last-anode lines do NOT establish successful target-5V completion or that `n2_end_des.tdr`/`n6_end_des.tdr` are final 3.6V states. Absolute raw current remains small and geometry/physics baseline suitability is unresolved. No rerun, change, or overwrite.
- PROPOSED NEXT focused read-only: determine per-node run termination and whether 3.6V was configured stop or early halt from `n2_des.log`/`n6_des.log` and effective Solve target. Then existing 3.6V QW radiative and defect pair-recombination once if available, before Project A GO; preparatory Project A design can proceed without treating common baseline as frozen. Avoid repeating AreaFactor or Wu terminal checks.

## 2026-11-05 Lee n25 Trap ON 5V terminal freshly reconfirmed alongside n21 OFF — OBSERVED matched bias current; physical IQE blocker still open
- n21 OFF and n25 ON now both school 5V last anode entries directly checked in session: OFF Ie=1.695e-4 Ih=2.399e-3 total=2.569e-3; ON Ie=1.690e-4 Ih=2.397e-3 total=2.566e-3. Total ON/OFF difference -3e-6, ratio -0.11678%, from displayed rounded raw SDevice values.
- This only validates a **small raw terminal-current change at fixed voltage**. Does not validate physical J, sidewall SRH/trap pair-loss fraction, or QW IQE. Full-structure fidelity (Wu Fig1 EBL/pGaN/contact) and protected 4um Kou Common Baseline status remain UNRESOLVED. Existing n21/n25 preserved; no rerun/source edit.

## 2026-11-05 Lee n21 OFF 5V terminal current reread and prior n25 ON comparison — OBSERVED OFF current / prior ON; physical sidewall loss UNRESOLVED
- School n21 Trap OFF 5V terminal: Ie=1.695e-4, Ih=2.399e-3, Itot=2.569e-3 (same user command twice, identical). Previously OBSERVED n25 Trap ON 5V: Ie=1.690e-4, Ih=2.397e-3, Itot=2.566e-3. Rounded total ON/OFF difference -3.0e-6, relative -0.1168%. Values use raw SDevice terminal-current output units; current physical J conversion and effective z-width remain UNRESOLVED.
- **Do not equate -0.1168% electrode current change with IQE decrease or measured trap recombination.** Trap ON output not newly re-read in this turn, and independent recombination validation missing. No school code edit or solver run. Protected 4um Kou Common Baseline unchanged.

## 2026-11-05 Lee n25 5V terminal electron hole total current and electrode AreaFactor reconfirmed — OBSERVED; physical current-density normalization UNRESOLVED
- Worker 이택규 school `CMP_WU_Copy/n25_des.log` grep returns electrode initial entries `anode` Ohmic area factor 1 and `cathode` Ohmic area factor 1 (lines 236–237). Last terminal current table entries: anode at 4.804V electron 1.364e-4, hole 2.100e-3, total 2.236e-3; 4.904V electron 1.525e-4, hole 2.251e-3, total 2.403e-3; 5.000V electron 1.690e-4, hole 2.397e-3, conduction total 2.566e-3 (Sentaurus 2D terminal-current output convention needs exact-version confirmation). 5V component check electron+hole=2.566e-3; hole fraction 2.397e-3/2.566e-3 = ~93.4% of electrode conduction current, **not** an IQE or QW pair-recombination fraction.
- Historical official Synopsys Sentaurus Device UG N-2017.09 states 2D terminal current default unit A/um, and 2D default missing-direction width 1um unless physics/electrode AreaFactor modifies it. The team's school T-2022.03 UG observation says AreaFactor multiplies currents and charges and may represent missing z width. Under the **conditional** assumptions 2D A/um output, global AreaFactor=1, nominal contact width=10um across stripe, simple planar projected J = (2.566e-3 A/um)/(10um) * 1e8 um2/cm2 = 2.566e4 A/cm2. This number is a *conditional model-stripe J*, NOT verified 10x10um real pixel J or 4um Common Baseline J. Recheck live `pp25_des.cmd` Physics/global AreaFactor and SDevice actual effective unit/geometry and log output before reporting it as validated.
- NOTE: user provided only electrode log and last current entries; **did not yet provide previous requested source grep**. Next READ ONLY single step `grep -nEi 'AreaFactor|^[[:space:]]*Physics[[:space:]]*\\{|^[[:space:]]*Electrode[[:space:]]*\\{' pp25_des.cmd | head -n 35` to check global current scaling. No rerun, no source changes. This raw current should not be labeled as physical measured current or published IQE.

## 2026-11-05 Lee Wu pp1 header and provisional planar contacts verified — OBSERVED source, paper replication blocker UNRESOLVED
- Worker 이택규 actually ran `sed -n '1,32p;80,94p' pp1_dvs.cmd` from school `/user/semi/semi437/tmp/myproject/CMP_WU_Copy` and pasted output. Header labels `CMP_BASELINE_3.2.0_WU2023PHY — PROPOSED/UNRUN` but this header is **stale** relative to observed successful n21 OFF / n25 ON 5V solver logs, so do NOT mistake old source comment for runtime status. It says source-proven Wu data only for Wmesa10um, nGaN3.9um Si5e18, 4x QW3nm In0.08, GaN barrier8nm, Mg2e19 nominal, 5nm damaged; expressly lists pGaN thickness, EBL, barrier count, electrode locations, background QB doping and Mg substitutional fraction UNVERIFIED. The actual definitions include Wm10um, tP0.120um PILOT, tEBL0, ND5e18, PMgActive2e19 (nominal-to-active assumption), NBg1e15 pilot, and four QWs.
- Direct contact code comments: `Boundary contacts: provisional full-width planar Ohmic geometry only!` and `original Wu electrode sizes/placements must be sourced before freeze`. `sdegeo:define-contact-set "anode"/"cathode" 4.0 ...` defines visualization contact sets; its 4.0 must NOT be misread as 4um mesa width or physics AreaFactor. `for-each (seg-list)` sets anode via `find-edge-id(position 0.0 ymid 0)` and cathode via `find-edge-id(position Xend ymid 0)` for each DmgL, Clean, DmgR y section, supporting full-width planar boundary contacts (subject to generated geometry verification). This is NOT evidence that original Wu Fig1 electrode is modeled.
- External corroboration: official publisher Wu 2023 `https://www.sciencedirect.com/science/article/pii/S2773012323000390` states sidewall trap depletion/lateral current dispersion and a separately proposed C-shaped anode, and disclosed methods from 10um width/nGaN3.9um/QW xIn0.08 3nm/ GaN barriers 8nm; publisher text available so far does NOT identify Fig1 exact basic-contact geometry or pGaN thickness/EBL. Do NOT equate proposed C-shaped anode automatically with Fig1 basic anode.
- SCIENTIFIC GATE: current school Wu model remains a distinct 10um pilot; NOT protected Kou-based 4um Common Baseline, not publication-accurate Wu replica, not yet normalized 2D current density/J or validated trap-inclusive IQE. NEXT READ ONLY inspect `pp25_des.cmd` actual AreaFactor and `n25_des.log` electrode area factors and last terminal current; then determine whether defensible current-density conversion is possible. No rerun, no source edit, preserve canceled hGap.

## 2026-11-05 Lee effective Wu school SDE epi and contact configuration confirmed by grep — OBSERVED school source; Wu publication fidelity partially verified, EBL/contacts unresolved
- Worker 이택규 supplied direct school read-only `grep -nE 'Wm|Wdmg|tP|tEBL|tQW|tQB|tN|xIn|anode|cathode' pp1_dvs.cmd | head -n 80` in `CMP_WU_Copy`. Actual effective SDE values: `Wm=10.0µm`, `Wdmg=0.005µm` each side, `tP=0.120µm` comment explicitly PILOT Wu unverified, `tEBL=0.000µm` comment expressly NOT proof Wu has no EBL, `xAlEBL=0.15` UNUSED, `tQW=0.003µm`, `tQB=0.008µm`, `tN=3.900µm`, `xIn=0.08`. Region order pGaN/EBL(0)/B0/QW1/B1/QW2/B2/QW3/B3/QW4/B4/nGaN. Define contacts `anode`/`cathode` and assign on `find-edge-id(position 0.0 ymid 0)` and `find-edge-id(position Xend ymid 0)` respectively; actual full contact spans and Wu publication electrode fidelity are NOT confirmed by this grep alone. No simulation/edit.
- Publisher article Wu et al., *Physical mechanisms on the size-effect in GaN-based Micro-LEDs*, Micro and Nanostructures 177 (2023) 207542, DOI 10.1016/j.micrna.2023.207542, publicly accessible article excerpt confirms example 10 µm, nGaN 3.9µm Si5e18, 4x InGaN In0.08 3nm, GaN QB8nm, pGaN Mg2e19, and 5nm acceptor-like sidewall traps; applied piezoelectric polarization/Mg incomplete-ionization/local field traps/Rad/SRH/Auger. Accessed excerpt does NOT independently confirm pGaN thickness, EBL presence, or exact standard-contact structure from Fig1. These must remain UNRESOLVED; no full paper replica claim.
- Important protected boundary: `CMP/COMMON_BASELINE.md` retains Kou vertical backbone + representative 4µm mesa + Wu sidewall trap concept, so this 10µm Wu school pilot must not silently replace/overwrite protected 4µm Common Baseline. Next READ ONLY: `sed -n '1,32p;80,94p' pp1_dvs.cmd` to inspect exact source header/contacts and their provisional descriptions; then decide whether to obtain original Fig1 and resolve EBL/contact fidelity, before physical J/IQE GO. No rerun, canceled hGap remains canceled.

## 2026-11-05 Lee n21 OFF central QW1-4 ElectricField-X numerical statistics — OBSERVED; polarization/transport root cause UNRESOLVED
- 작업자 이택규 actually executed one-line read-only AWK on school saved `CMP_WU_Copy/WU_n21_C1_QW_Efield.csv` (n21_des Trap OFF, 5 V, Y=5um central cutline C1, QW1 x=[.128,.131), QW2 [.139,.142), QW3 [.150,.153), QW4 [.161,.164)). Output:
  - QW1 N=3, signed Emean +6.881e5 V/cm, abs mean 6.943e5, min -9.345e3, max +1.041e6.
  - QW2 N=4, signed Emean +8.292e5, abs mean 8.495e5, min -4.064e4, max +1.473e6.
  - QW3 N=3, signed Emean +3.108e5, abs mean 3.590e5, min -7.223e4, max +5.762e5.
  - QW4 N=4, signed Emean +4.901e5, abs mean 5.118e5, min -4.338e4, max +1.524e6.
- DERIVED QW4/QW3 abs-mean ≈1.426x; QW2 abs-mean 8.495e5 > QW4 abs-mean 5.118e5; hence field magnitude does NOT monotonically track QW4's highest carrier/radiative sample means. QW4 peak 1.524e6 V/cm may be boundary-sensitive due to small sample counts and duplicated interface points, so inspect raw per-coordinate entries before attributing physical origin. These are **1D sample arithmetic means and extrema**, not region-weighted field integrals, QW internal fields under independent mesh convergence, or causal evidence of polarization/transport. Previous QW4 relative QW3 high carriers and nearly same OFF/ON central values remain established.
- NEXT (PROPOSED READ-ONLY): print raw `X,ElectricField-X` rows over X=0.150..0.164µm and inspect maxima locations/interface duplicates; consider mesh/physics assumptions only after this. No new SDevice simulation, no source changes, canceled hGap rerun remains canceled.

## 2026-11-05 Lee n21 OFF QW3 QW4 interface band steps from saved C1 — OBSERVED / DERIVED; band-step amplitudes not equal transport barriers
- Worker 이택규 read school `CMP_WU_Copy/WU_n21_C1_QW_band.csv` from n21_des Trap OFF at 5V, central Y=5um, and pasted actual X-resolved Ec/Ev/EFn/EFp rows in interval X=0.150..0.165um. At duplicated coordinates (values on two sides of modeled material interfaces), numerical steps:
  - X=.15000001 Barrier2 -> QW3: Ec -0.0808 -> -0.2726, DeltaEc=-0.1918 eV; Ev -3.5177 -> -3.3738, DeltaEv=+0.1439 eV.
  - X=.15300000 QW3 -> Barrier3: Ec -0.1440 -> +0.0478, DeltaEc=+0.1918; Ev -3.2453 -> -3.3891, DeltaEv=-0.1438.
  - X=.16100000 Barrier3 -> QW4: Ec +0.0017 -> -0.1900, DeltaEc=-0.1917; Ev -3.4351 -> -3.2913, DeltaEv=+0.1438.
  - X=.16400000 QW4 -> Barrier4: Ec -0.1040 -> +0.0878, DeltaEc=+0.1918; Ev -3.2052 -> -3.3490, DeltaEv=-0.1438.
- DERIVED interface discontinuity magnitudes are nearly the same for QW3 and QW4: |DeltaEc|≈0.192 eV, |DeltaEv|≈0.144 eV. Thus present data do not show a special QW4-only *material interface band offset*; these individual jumps are not full injection barriers or proof of the root cause of high QW4 n,p. EFn at X=.153 changes -0.2140 -> -0.1340 (0.0800 eV) while EFp -3.2840 -> -3.2830 (0.0010 eV), which must not be assigned to an exact transport mechanism without model validation.
- NEXT READ ONLY: examine X-resolved band bending and carrier/charge profiles across barriers, or matched n25 ON at same central coordinates. Assess polarization, thermionic boundary conditions, geometry fidelity cautiously. No rerun, no changes to saved n21/n25, canceled hGap remains canceled.

## 2026-11-05 Lee n21 OFF Barrier0-4 C1 Ec Ev extrema — OBSERVED / DERIVED; transport barriers and physical cause UNRESOLVED
- 작업자 이택규; direct school csh terminal executed READ-ONLY one-line `awk` on saved `CMP_WU_Copy/WU_n21_C1_QW_band.csv` (n21_des Trap OFF, 5V, central Y=5µm, X cutline .12-.18µm). Five region windows: Barrier0 [.120,.128), B1 [.131,.139), B2 [.142,.150), B3 [.153,.161), B4 [.164,.172), each N=6 samples. Numeric reported extrema in eV:
  B0 Ec min=-0.5787 max=-0.5690; Ev min=-4.0156 max=-4.0039.
  B1 Ec min=-0.4615 max=-0.2697; Ev min=-3.7357 max=-3.5627.
  B2 Ec min=-0.2076 max=-0.0158; Ev min=-3.5113 max=-3.3088.
  B3 Ec min=-0.1440 max=+0.0478; Ev min=-3.4267 max=-3.2453.
  B4 Ec min=-0.1040 max=+0.0878; Ev min=-3.4535 max=-3.2052.
- Derived: B1..B4 Ec maxima ascend; B4 Ev min is lower than B3 Ev min, so not a monotonic simple valence profile across all barriers. Each row gives location-window min/max across six separate points, NOT matching interfacial samples and NOT injection barrier height or carrier barrier energy by itself. Prior OFF QW central mean offsets Ec-EFn QW1..4 .0813,.0727,.0272,-.0009 eV; EFp-Ev .1877,.1612,.0994,.0410 eV; OFF QW4 carrier accumulation seen with traps disabled. Cause cannot be assigned to polarization/contacts/transport solely from extrema.
- NEXT read-only: inspect raw CSV X-resolved Ec/Ev and EFn/EFp around adjacent QW/Barrier interfaces (show actual same-position values and duplicate-interface points), determine barrier direction and energy steps; then compare selected saved n25 ON only if useful. Preserve completed n21/n25 and canceled hGap rerun; no simulation/code modification.

## 2026-11-05 Lee n21 OFF central QW band offsets numerical samples — OBSERVED and DERIVED; physical cause unresolved
- Worker 이택규 actually ran read-only one-line AWK on school saved `CMP_WU_Copy/WU_n21_C1_QW_band.csv` (`n21_des` Trap OFF 5 V, Y=5 µm central C1; QW x ranges [.128,.131)/[.139,.142)/[.150,.153)/[.161,.164)). Reported QW1 N3 Ec=-0.6643 Ev=-3.8774 EFn=-0.7456 EFp=-3.6898 Ec-EFn=+0.0813 EFp-Ev=+0.1877 eV; QW2 N4 Ec=-0.3920 Ev=-3.5771 EFn=-0.4647 EFp=-3.4159 Ec-EFn=+0.0727 EFp-Ev=+0.1612; QW3 N3 Ec=-0.1873 Ev=-3.4005 EFn=-0.2146 EFp=-3.3011 Ec-EFn=+0.0272 EFp-Ev=+0.0994; QW4 N4 Ec=-0.1292 Ev=-3.3144 EFn=-0.1284 EFp=-3.2734 Ec-EFn=-0.0009 EFp-Ev=+0.0410 (rounding may affect last-digit differences).
- DERIVED: QW4 relative QW3 Ec-EFn decreases 0.0281 eV, EFp-Ev decreases 0.0584 eV. This is qualitatively consistent with earlier observed OFF central eMean QW3 3.645e19 vs QW4 5.493e19 (~1.51x), hMean 3.720e18 vs 1.874e19 (~5.04x), and RadMean 1.818e28 vs 2.151e29 (~11.83x). Ec-EFn in QW4 is slightly negative, so do not blindly apply nondegenerate Boltzmann formula. QW-specific means on 1D cutline, not whole-area transport/barrier integrals.
- INTERPRETATION: Relative band-edge/quasi-Fermi alignment correlates with central QW4 higher carrier densities; **does not establish root cause** of alignment. Polarization, barrier band bending, contact/electrode geometry, transport models/quantum assumptions, and Wu paper fidelity remain unresolved. Trap OFF already has QW4 dominance; do not claim trap ON caused it. The numerical profile is not a validated physical IQE.
- NEXT READ ONLY: inspect saved X=0.12–0.18 µm band-edge and quasi-Fermi traces across barriers / optional n25 equivalent under same conditions; discriminate hole injection distribution and potential/band barrier changes, without code changes or rerunning previously canceled hGap. No new solver run.

## 2026-11-05 Lee n21 OFF versus n25 ON central QW CSV numerical comparison — OBSERVED / DERIVED; physical root cause UNRESOLVED
- 작업자 이택규; actual school `CMP_WU_Copy/WU_n21_C1_QW_carrier_rad.csv`, exported from saved 5 V Trap-OFF `n21_des` using central Y=5 µm C1 X=0.12..0.18 µm; terminal `head -n 8` confirms header `X,eDensity,hDensity,RadiativeRecombination` and nonnumeric metadata row `none,none,SELECTED,none`. Single-line AWK `NR>2` produced exact observed QW samples using X ranges [.128,.131)/[.139,.142)/[.150,.153)/[.161,.164) µm:
- OFF QW1 N3 e=1.574e19, h=2.866e16, Rad=3.612e25, mean(np)=1.806e35;
- OFF QW2 N4 e=2.056e19, h=1.093e18, Rad=8.874e25, mean(np)=4.437e35;
- OFF QW3 N3 e=3.645e19, h=3.720e18, Rad=1.818e28, mean(np)=9.090e37;
- OFF QW4 N4 e=5.493e19, h=1.874e19, Rad=2.151e29, mean(np)=1.075e39. e/h units cm^-3; Rad cm^-3 s^-1, np cm^-6. These are sampled 1D means, NOT 2D integral or IQE.
- Prior separate JuSubin ON n25 C1 measured same N=3/4/3/4, e=[1.572e19,2.053e19,3.644e19,5.493e19], h=[2.857e16,1.089e18,3.712e18,1.874e19], Rad=[3.611e25,8.874e25,1.812e28,2.150e29], np=[1.806e35,4.437e35,9.062e37,1.075e39]. Rounded local numbers show very small ON/OFF differences, especially QW4 nearly unchanged. Central QW4 concentration existed with trap OFF: consistent with prior 2D Rad QW4 ~91.03% OFF and ~91.10% ON, but does not rule out sidewall-local effects. Exact sample coordinate pairing and 2D current normalization/whole device loss remain unverified.
- NEXT READ ONLY: on preserved central n21 cutline inspect / export X, ConductionBandEnergy, ValenceBandEnergy, eQuasiFermiEnergy, hQuasiFermiEnergy (and optionally compare to n25) to understand n-side QW4 carrier accumulation. Do not assert physical root cause without verifying band/transport/contacts/polarization. Do not rerun canceled hGap, overwrite existing results, or modify protected baseline.

## 2026-11-04 JuSubin measured n25 central QW carrier radiative CSV — OBSERVED / DERIVED (physical root cause still UNRESOLVED)
- Worker **주수빈** executed a single-line awk read-only analysis of saved `CMP_WU_Copy/WU_n25_C1_QW_carrier_rad.csv` from the `n25_des` Trap ON, 5 V, central Y≈5um C1 cutline. Reported samples `QW1 N=3 eMean=1.572e19 hMean=2.857e16 RadMean=3.611e25 npMean=1.806e35`; `QW2 N=4 e=2.053e19 h=1.089e18 Rad=8.874e25 np=4.437e35`; `QW3 N=3 e=3.644e19 h=3.712e18 Rad=1.812e28 np=9.062e37`; `QW4 N=4 e=5.493e19 h=1.874e19 Rad=2.150e29 np=1.075e39`. e/h units cm^-3, Radiative cm^-3 s^-1, np cm^-6; averages are simple **sample means on one line** not 2D integrals/area-averaged rates or IQE.
- Derived `QW4 / QW3`: e=1.507x, h=5.048x, np=11.863x, radiative=11.865x. Derived per-QW `RadMean/npMean` ≈2.00e-10 cm^3/s for all four wells (empirical effective B in these four local samples, **not yet independently verified against pp25_des.par**). The local radiative hierarchy follows local electron–hole product; do NOT multiply separately averaged e and h to reproduce npMean (covariance).
- Earlier independent n21 **Trap OFF** saved 12-QW integrated Radiative has QW4 ≈91.03% share; n25 Trap ON 12-QW Rad also ≈91.10%. Thus QW4 weighting already exists when explicit sidewall Trap is OFF and should NOT be attributed to NtSide ON without independent evidence. Carrier-accumulation **proximate numerical explanation** found, but physical root cause of high n-side QW4 holes, transport/band offsets/polarization/recombination model and Wu fidelity remain UNRESOLVED.
- NEXT: preserve both saved datasets, compare **central Y=5um n21 OFF** eDensity/hDensity with n25 ON using same exact QW regions and optionally examine saved band-edge/quasi-Fermi cutlines. Do not modify active model or rerun canceled hGap. No new SDevice execution and no source changes.

## 2026-11-04 JuSubin school Wu pp1 actual geometry 10um Cartesian stripe (OBSERVED; PHYSICAL FIDELITY / J UNRESOLVED)
- 작업자 **주수빈** supplied the actual school `CMP_WU_Copy/pp1_dvs.cmd` lines 1–140 via read-only `sed`. This effective preprocessed SDE code explicitly defines `Wm=10.0 um`, `Wdmg=0.005 um` per left/right side, `tP=0.120 um`, `tEBL=0.000 um` (no EBL), four `tQW=0.003 um` InGaN QWs (`xIn=0.08`), five `tQB=0.008 um` GaN barriers, and `tN=3.900 um` nGaN. Derived x-direction total thickness `Xend=0.120+4*0.003+5*0.008+3.900=4.072 um`. This **4.072 um is vertical thickness, not mesa diameter/width**.
- `seg-list` divides y from 0..10 um into left damage 0..0.005, clean 0.005..9.995, right damage 9.995..10.0; total damaged lateral-width share `2*0.005/10=0.001=0.1%`, NOT percentage of actual recombination loss. Geometry is explicitly **2D Cartesian stripe**; header explicitly states NOT measured 10 x 10 um square. Regionwise semiconductor damage (not dielectric replacement).
- Stack is p-side to n-side with QW1 nearest pGaN and **QW4 nearest nGaN**. Whole-width planar `anode` at x=0 and `cathode` at x=Xend are explicitly marked **provisional**; original Wu electrode geometry and EBL presence **unverified**. `PMgActive=2e19 cm^-3` assumes Wu nominal Mg maps to active species; actual ionized/free-hole concentrations unvalidated. `ND=5e18`, `NBg=1e15` background PILOT; local `tP` is PILOT, not Wu-verified. Wu 2023 width/epi claims in header are **source comments**, not independently verified against publication.
- Header `PROPOSED/UNRUN` is stale/inconsistent with previously directly observed n21/n25 completed logs, as already documented. `pp1_dvs.cmd` source geometry + n25 log `Grid=n1_msh.tdr` strongly support the intended 10 um stripe but direct saved-mesh geometric read would further corroborate mesh provenance.
- Scientific conclusion: **DO NOT treat Wu 10 um stripe as the project's protected 4 um Common Baseline** or convert raw 2D terminal current to physical 4 um LED A/cm2 without mapping out-of-plane width/contact area. Keep separate Wu 10 um physics-validation pilot; Common Baseline freeze **UNRESOLVED**, original Wu details unverified. Saved 5 V n21/n25 ON/OFF comparisons remain within-model numerical comparisons; trap-inclusive IQE, 2D current normalization, QW4 (n-side) 91% radiative concentration and carrier transport need further explanation.
- NEXT READ ONLY: inspect saved `n25_des.tdr` or `n21_des.tdr` QW1..4 spatial electron/hole carrier distributions (SVisual `eDensity`, `hDensity`, conduction/valence bands) for n-side QW4 dominance; compare source structure to Wu paper for pilot parameter validity; do not edit/rebuild source or rerun canceled hGap.

## 2026-11-04 JuSubin Wu n25 actual electrode area factor 1 (OBSERVED; 2D current density STILL UNRESOLVED)
- Worker 주수빈 provided read-only school `bash -lc 'sed -n "215,270p" n25_des.log'` output from `CMP_WU_Copy`. Log "Default device parameters > Electrodes" reports `anode : 0.0000e+00 V (Ohmic), area factor : 1` and `cathode : 0.0000e+00 V (Ohmic), area factor : 1`. It also reports `Grid file: n1_msh.tdr`, `ModelParameters file: pp25_des.par`, `Current file: n25_des.plt`, `Plot file: n25_des.tdr`.
- This **confirms applied electrode area factor = 1 in saved ON run**, despite no explicit AreaFactor grep match in pp25 commands. It does **not** verify whether the terminal current uses A, A/um or another simulator reporting convention, nor does it convert a 2D cross-section to the physical 4-um mesa area. Prior n25 raw 5-V total current 2.56639709344131e-03 must not be labeled calibrated A/cm2.
- NEXT READ ONLY: retrieve exact installed T-2022.03 SDevice User Guide wording on 2D device terminal current units, electrode `AreaFactor`, and any out-of-plane depth convention. Then inspect actual active contact geometry and determine scaling before reporting J. No simulation or code changes; keep canceled hGap rerun canceled.

## 2026-11-04 — Lee actual Wu ON Physics/Traps excerpt inspected (OBSERVED / UNRESOLVED)
- User school `pp25_des.cmd` grep confirms global `Physics { Recombination( SRH Radiative Auger ) }` and 22 region-scoped `Traps(...PooleFrenkel)` blocks (11 left/right pairs: DmgL/R pGaN, Barrier0..4, QW1..4, nGaN). This is a configuration check only; full type/Conc/eXsection/hXsection are not shown and physical fidelity/QW4 transport and trap net e/h recombination remain unvalidated. Header line7 labels PooleFrenkel and Thermionic motivated numerical proxies, not direct faithful validation.
- Official Sentaurus Training section 13 confirms PooleFrenkel field-enhanced emission and distinct eGapStatesRecombination versus hGapStatesRecombination outputs (https://ghzphy.github.io/Sentaurus_Training/sd/sd_13.html). Existing pp Plot saved eGap, not hGap; cannot claim net full trap contribution or validated IQE. No new simulation/edit. NEXT read-only `sed -n '1,48p;159,177p' pp25_des.cmd`, then exact T-2022.03 model interpretation and explicit limitations. Do not restart canceled hGap rerun.

## 2026-11-04 — Wu recombination accounting literature audit (DOCUMENTED / PROVISIONAL)
- Historical official Sentaurus Device guides (K-2015.06, O-2018.06) distinguish lifetime-based SRH recombination from explicit trap electron/hole recombination rates; K-2015.06 temperature-source terms use separate SRH and trap net rate terms. Official training sdevice/13.9 defines eGapStates and hGapStates as electron/hole trap recombination outputs. Exact local T-2022.03 guide and full effective Wu Physics/Traps were NOT independently rechecked here, so full double-count-free net trap accounting remains UNRESOLVED.
- Illustrative 12-QW-only ratio Rad/(Rad+SRH+Auger) yields OFF 66.2156%, ON 66.2270%; ON adding measured eGapStates electron field yields 66.0432% (-0.1724 percentage points versus OFF 3-field). These are algebraic scenario values, not validated IQE or measured trap loss. hGap output absent, all-QW OFF eGap total missing, QW-external rates not included, current comparison same V not exactly same I. No new solver/source changes.
- NEXT preserve data; read-only inspect school pp21/pp25 complete Physics/Traps settings and exact T-2022.03 rate definitions before accepting any IQE formula. Canceled hGap-only rerun stays canceled.

## 2026-11-04 — Wu OFF/ON QW 12-region rates comparison (OBSERVED / DERIVED)
- 이택규 school saved n21 OFF and n25 ON at 5.0 V. 12 exact Clean/DmgL/DmgR QW1–4 regional SVisual Field Integration totals [s^-1 um^-1]: Rad OFF 9.902518e15, ON 9.869850e15 (-0.3299%); SRH OFF 6.102184e14, ON 6.086824e14 (-0.2517%); Auger OFF 4.442221e15, ON 4.424524e15 (-0.3984%). ON eGapStatesRecombination QW-only total 4.148388e13 (Clean QWs each zero), 65.8318% from QW4 and 27.5257% QW3. Full OFF 12-QW eGap total not measured. Detailed region-level values in TIMELINE and LIVE_STATE.json.
- These are same-V selected QW rate fields, not whole-device, matched-current exact comparison or IQE. SRH/eGap double-count rules, missing hGapStates and current normalization are UNRESOLVED. No new solver run or code change. NEXT only read-only official T-2022.03 output-model accounting and available saved fields, then decide valid provisional IQE metric. No canceled hGap rerun.

## 2026-11-04 — Wu n21 12-QW SRH/Auger checked (OBSERVED)
- 이택규 saved SVisual n21_des 5V Trap OFF: srhRecombination 12 QW regional Total Integral 6.102184e14 s^-1 um^-1; AugerRecombination 4.442221e15. Earlier Radiative 9.902518e15. Derived QW4 regional contributions: SRH 80.10%, Auger 95.42%, Radiative 91.03%. Individual field/region values in Lee TIMELINE and LIVE_STATE.json. This is NOT IQE or total trap loss, and rate double-counting unresolved. No reruns or code changes. Next collect saved n25 same 12-region three-field batches.

## 2026-11-04 — Wu n21 Trap OFF QW1–4 radiative map, 12 regions (OBSERVED / DERIVED)
- 이택규 school SVisual n21_des 5 V RadiativeRecombination: selected 12 exact Clean/DmgL/DmgR QW1–4 regions; Total Integral=9.902518e15 s^-1 um^-1; Total Domain=1.199999e-01 um2. Representative QW4: Clean 9.005734e15, DmgL 4.466154e12, DmgR 4.465761e12. Derived QW4 91.0341% of QW1–4 radiative integral total, QW3 8.9475%. All 12 numbers in Lee TIMELINE and LIVE_STATE.json. This is radiative distribution, not IQE; no new run/code edit.
- NEXT finish read-only n21 12-region SRH and Auger integrals using same multi-select, then perform corresponding n25 measurements only once. hGap missing and rate double-counting unresolved.

## 2026-11-04 Lee Wu DmgL_QW4 SRH rate comparison (OBSERVED / DERIVED)
- 이택규 screenshots, saved 5 V TDRs: n21_des OFF srhRecombination Integral 2.450705e11 s^-1 um^-1; n25_des ON same field/region 2.397133e11; Domain 1.500003e-05 um2 in both. ON change -5.3572e9 s^-1 um^-1, -2.19% relative to OFF (derived). In the same region previously observed ON eGapStatesRecombination much larger than OFF. Numerical SRH decrease does not prove total nonradiative recombination decrease. Double counting and hole-trap accounting not validated. No new solver runs, no code edit. NEXT verify official rate definitions, then read-only quantify radiative/auger for valid comparison, no canceled rerun.

## 2026-11-04 — Wu QW4 left/right Trap OFF versus ON electron gap-state field now compared (OBSERVED)
- 이택규 SVisual screenshots: n21 OFF eGapStatesRecombination DmgL_QW4 integral 1.387832e-05 over 1.500003e-05 um2; DmgR_QW4 integral 1.387717e-05 over 1.500037e-05 um2. n25 ON left integral 1.365525e13, right 1.365435e13 with matching respective domains. Integrals in s^-1 um^-1. Bilateral sum OFF 2.775549e-05 versus ON 2.730960e13 (derived); no new run/edit. OFF is near numerical zero; do not use ratio as physical trap loss or IQE metric.
- This completes the selected QW4 electron-gap-rate field comparison only. Trap+SRH accounting, true IQE, all regions, current normalization, and physics fidelity remain unresolved. Next read-only investigate saved SRH/Radiative/Auger fields and official Sentaurus recombination definitions; do not rerun canceled hGap case.

## 2026-11-04 — Lee Wu n21/n25 5.0 V PLT final-row current comparison (OBSERVED / DERIVED)
- Worker: 이택규. Direct school CMP_WU_Copy terminal evidence: `tail -n 12 n21_des.plt`, `tail -n 12 n25_des.plt`. Both files end at `time=1` and `anode OuterVoltage=5.00000000000000 V` with 17-column DF-ISE datasets including time and anode/cathode terminal values.
- OBSERVED OFF n21 (5 V): anode TotalCurrent=2.56859586549120e-03, eCurrent=1.69539310159551e-04, hCurrent=2.39905655533165e-03; corresponding cathode TotalCurrent=-2.56859586549119e-03.
- OBSERVED ON n25 (5 V): anode TotalCurrent=2.56639709344131e-03, eCurrent=1.68952709999954e-04, hCurrent=2.39744438344136e-03; corresponding cathode TotalCurrent=-2.56639709344130e-03.
- DERIVED: 5V fixed-voltage absolute TotalCurrent reduction OFF-ON=2.19877204989e-6, relative reduction 100*(OFF-ON)/OFF=0.085602%. Data are raw 2D PLT terminal-current numbers; physical current-density scaling/units not validated. 5 V near-equal current is not an exact matched-current extraction, and low total-current change does not validate IQE or trap-mediated recombination.
- PLT dataset list lacks recombination integrals (IntegrRad, IntegrSRH, IntegrTrap). Further rate accounting needs saved TDR and authoritative definitions. No new runs, no source edits. Respect JuSubin's cancellation of an overnight hGap rerun; next is read-only review of existing fields and recombination definitions.

## 2026-11-04 — Lee Wu n25 right Barrier4 trap regional mean verified (OBSERVED / DERIVED)
- Worker: 이택규. User screenshot of school saved `CMP_WU_Copy/n25_des` SVisual Field Integration, `TotalTrapConcentration`, region `DmgR_Barrier4 (GaN)` exclusively selected. OBSERVED Integral = **3.996092e+01 [um^-1]**, Domain = **4.000092e-05 [um^2]**. DERIVED region-average concentration = (39.96092 / 4.000092e-5) × 1e12 = **9.990e17 cm^-3**, approximately 0.1% below nominal ON `NtSide=1e18 cm^-3`; source of the difference unverified.
- Earlier left Barrier4 sampled average 9.990e17; QW1/QW4 left-right sidewall 1e18, Clean_QW1/QW4 0. This suffices as representative spatial trap placement evidence, not proof of all 22 damaged region averages or uniformity within each region. No direct evidence of total trap-mediated nonradiative IQE loss; `hGapStatesRecombination` was not saved and total rate accounting/current normalization not verified.
- No new SDevice run, school code edit or output modification. NEXT: stop repeated concentration spot checks; review real preprocessed `pp21/pp25_des.cmd` and full rate-term definitions using installed Sentaurus T-2022.03 official references, identify whether saved eGapStates can be combined with SRH and whether any double counting occurs, then determine validated quantities versus provisional IQE. Original n21/n25 data preserved.

## 2026-11-04 — Lee Wu n25 DmgL_Barrier4 trap regional mean (OBSERVED / DERIVED)
- Worker: 이택규. Saved `CMP_WU_Copy/n25_des` Field Integration screenshot, `TotalTrapConcentration` selected only `DmgL_Barrier4 (GaN)`. OBSERVED Integral = `3.996001e+01 [um^-1]`, Domain = `4.000001e-05 [um^2]`. DERIVED regional mean = (39.96001 / 4.000001e-5) * 1e12 = approx `9.990e17 cm^-3`, 0.1% below nominal ON NtSide=1e18 cm^-3. Reason for difference NOT confirmed; avoid exact-equality claims.
- The ON left Barrier4 has near-target local average trap concentration, extending prior QW1/QW4 trap spot checks. This does NOT prove within-region uniformity, all 22 regions, or trap-inclusive IQE. No solver rerun or school code edit.
- NEXT read-only: saved n25 DmgR_Barrier4 regional Integral/Domain; afterward stop repetitive trap placement checks and focus on trap vs SRH rate accounting and current normalization.

## 2026-11-04 — Lee Wu n25 Clean_QW4 trap concentration zero (OBSERVED / DERIVED)
- Worker: 이택규. Screenshot of school saved `CMP_WU_Copy/n25_des` Field Integration, `TotalTrapConcentration`, only `Clean_QW4 (InGaN)` selected. Integral = **0.000000e+00 [um^-1]**; Domain = **2.997006e-02 [um^2]**. Regional mean = 0 cm^-3.
- Alongside previously measured `DmgL_QW4` mean=1e18 and `DmgR_QW4` mean=1e18 cm^-3, the measured **QW4 left-damaged / clean-center / right-damaged regional averages** match the intended ON trap placement. Earlier QW1 left/right and clean spot checks agree. Other damaged layers, within-region uniformity and full trap-inclusive IQE remain unverified.
- No school code edit or SDevice rerun. Next saved n25 `DmgL_Barrier4` and `DmgR_Barrier4` spot checks (if still needed), then focus on rate accounting, matched-current and model fidelity.

## 2026-11-04 — Lee Wu ON DmgR_QW4 trap density checked (OBSERVED / DERIVED)
- Worker: 이택규. Actual saved `CMP_WU_Copy/n25_des` SVisual Field Integration, Field `TotalTrapConcentration`, selected region `DmgR_QW4 (InGaN)`. Screenshot shows Integral=1.500037e+01 [um^-1], Domain=1.500037e-05 [um^2]. Mean = 15.00037 / 0.00001500037 = 1e6 [um^-3] = **1e18 cm^-3**, matching ON NtSide. Earlier DmgL_QW4 region also 1e18 cm^-3; both left and right QW4 regional averages verified. This does NOT establish uniformity inside each region, all 22 damaged regions, recombination loss, or trap-inclusive IQE.
- No rerun or school code edit. NEXT read-only `Clean_QW4` in same n25 TotalTrapConcentration to confirm clean center vs both sidewalls; then sample Barrier4 and review trap-rate accounting.

## 2026-11-04 — Lee Wu Trap ON DmgL_QW4 average Nt verified in saved SVisual (OBSERVED / DERIVED)
- Worker 이택규, school saved `CMP_WU_Copy/n25_des` Trap ON. User screenshot of Sentaurus Field Integration: Field `TotalTrapConcentration`, only Region `DmgL_QW4 (InGaN)` selected. OBSERVED Integral = 1.500003e+01 [um^-1]; Domain = 1.500003e-05 [um^2].
- DERIVED mean = 15.00003 / 1.500003e-5 = 1.000000e6 um^-3 = **1.000000e18 cm^-3**, consistent with target `NtSide=1e18`. This extends earlier direct ON QW1 left/right region checks to ON QW4 LEFT. It is an area-average; no proof of region-wise uniformity beyond this average. QW4 right / clean and Barrier4 remain unmeasured in this turn. This is trap CONCENTRATION evidence, not proof of trap-caused net recombination or complete IQE.
- No SDevice rerun, input edit or output modification. NEXT read-only SVisual saved n25 `DmgR_QW4` `TotalTrapConcentration` Integral/Domain; optionally `Clean_QW4` and `DmgL/R_Barrier4` before moving to rate accounting.

## 2026-11-04 — Lee Wu n21/n25 runtime grid and doping reads confirmed (OBSERVED)
- Worker: 이택규, school `/user/semi/semi437/tmp/myproject/CMP_WU_Copy`. Direct read-only `grep -niE 'n1_msh.tdr|reading grid|grid file|reading mesh' n21_des.log n25_des.log | head -n 30` supplied.
- Both `n21_des.log` and `n25_des.log` show at line 241 `Grid file: n1_msh.tdr`, line 697 `Reading grid 'n1_msh.tdr' ...`, and line 805 `Reading doping 'n1_msh.tdr' (TDR format) ...`. Thus BOTH solver logs confirm loading mesh and doping from the same *file pathname*. Prior `stat` showed mesh mtime 2026-11-03 23:17:11 before OFF/ON solver completions (23:58:02 / 2026-11-04 01:00:20); both log runs finished normally.
- CMD level: after run-output filename and intended Conc normalization, complete `pp21_des.cmd` vs `pp25_des.cmd` diff exit 0, `pp21_des.par` vs `pp25_des.par` byte cmp exit 0. This supports a controlled Trap concentration comparison. IMPORTANT: same pathname/mtime alone do NOT cryptographically prove identical runtime mesh byte snapshot if changed between starts. Physics validity, matched-current, and trap-inclusive IQE remain UNRESOLVED.
- No code changes or new solver runs; next read saved `n25_des.tdr` in SVisual and measure `TotalTrapConcentration` separately for `DmgL_QW4`, `DmgR_QW4`, `Clean_QW4`, and optionally `DmgL/R_Barrier4`. Record each Integral/Domain to calculate cm^-3. Preserve all files.

## 2026-11-04 — Lee Wu n21/n25 solver completion and mesh mtime validated (OBSERVED / read-only)
- Worker: 이택규. Actual school Bash command under `/user/semi/semi437/tmp/myproject/CMP_WU_Copy`: `stat -c '%n | %s bytes | %y' n1_msh.tdr n21_des.log n25_des.log; grep -E 'Curve trace finished|Sentaurus Device simulation finished|Good Bye' n21_des.log n25_des.log | tail -n 10`.
- `n1_msh.tdr`: 984164 bytes, last modified 2026-11-03 23:17:11.223700114 +0900. `n21_des.log` 284309 bytes, mtime 2026-11-03 23:58:02.616861738 +0900. `n25_des.log` 441702 bytes, mtime 2026-11-04 01:00:20.441108178 +0900.
- `n21_des.log`: `Curve trace finished.`, `Sentaurus Device simulation finished (Date: Tue Nov 3 23:58:02 2026 (KST)).`, `Good Bye !`. `n25_des.log`: same three completion signatures, finished Wed Nov 4 01:00:20 2026 (KST). Confirms **both full solver runs terminated normally and curve traces finished**, not physical/LED or IQE validation, and does not prove actual final bias if log details not reread.
- Earlier full normalized `pp21_des.cmd` vs `pp25_des.cmd` diff=0 and `cmp -s pp21_des.par pp25_des.par` exit=0. Both effective CMDs name `n1_msh.tdr` as input grid. Mesh mtime precedes both completion logs, supporting common-source hypothesis, but **same exact mesh snapshot used at both execution instants is not proved by mtime alone**. Need mesh load/log evidence and provenance if necessary.
- No new simulation, no code or output modifications. Preserve both TDRs. NEXT: read-only grep n21/n25 log for mesh file load and grid/region warnings, then existing saved TDR field integration `TotalTrapConcentration` in QW4/Barrier4 (ON and OFF) before trap-inclusive IQE work.

## 2026-11-04 — Lee Wu n21/n25 parameter-file byte equality (OBSERVED)
- Worker 이택규; school directory `/user/semi/semi437/tmp/myproject/CMP_WU_Copy` in Bash, read-only command `cmp -s pp21_des.par pp25_des.par; echo "PAR_CMP_EXIT=$?"` returned **PAR_CMP_EXIT=0**. Thus full preprocessed parameter files are byte-identical in the observed school directory.
- Combined with earlier complete normalized `pp21_des.cmd`/`pp25_des.cmd` diff `CMD_DIFF_EXIT=0`, OFF/ON CMD and parameter content equivalence is supported, after excluding run-specific filenames and intentional trap Conc=0 vs 1e18 cm^-3. This is **not** yet the complete same-mesh-at-run-time or same-current validation.
- NEXT read-only: inspect `n1_msh.tdr` timestamps and n21/n25 completed logs, plus explicit same input grid file in pp; ensure no mesh regeneration between runs before considering controlled Trap study. No solver/code edits; trap-inclusive IQE remains UNRESOLVED.

## 2026-11-04 — Lee Wu full SDevice CMD normalized OFF/ON equality PASSED (OBSERVED)
- Worker 이택규. School shell in `/user/semi/semi437/tmp/myproject/CMP_WU_Copy` executed FULL (untruncated) diff between `pp21_des.cmd` and `pp25_des.cmd`, normalizing run-specific `n21/n25`, `pp21/pp25` output file labels and explicit trap `Conc=(0|1e18)` to `NtSide`. User output exactly `CMD_DIFF_EXIT=0`, with no diff content.
- OBSERVED: the **normalized complete preprocessed SDevice CMD texts are identical**. Prior raw sample showed only expected file-name and trap-concentration differences; prior grep found 22 trap declarations in each (OFF 0, ON 1e18 cm^-3), same trap energy 0.75 eV, e/h cross-sections 1e-15 cm², polarization strain and Mg incomplete-ionization directives. This is a strong **CMD-equivalence gate PASS**.
- LIMITATION: normalization checks equality after masking the specified patterns; does not itself validate `pp21_des.par` vs `pp25_des.par`, mesh snapshot identity at solve time, log completion, source-model correctness, matched terminal current or trap-inclusive IQE. Do not yet label final one-variable causal comparison as complete.
- NEXT READ ONLY: compare full `pp21_des.par` vs `pp25_des.par` first (`cmp -s` exit status and `diff` if needed); then verify mesh/log provenance. User did not run new SDevice or change code.

## 2026-11-04 — Lee Wu OFF/ON pp21 vs pp25 partial diff (OBSERVED / PARTIAL ONLY)
- Worker: 이택규. User read-only command in school's `/user/semi/semi437/tmp/myproject/CMP_WU_Copy`: `diff -u pp21_des.cmd pp25_des.cmd | head -n 120`. Because `head` truncated at 120 lines, this is ONLY a partial diff, NOT proof all differences are known.
- OBSERVED in shown diff: `Grid="n1_msh.tdr"` remains same in context; File output/current/log/parameter filenames differ as expected (n21 vs n25). Sampled trap-region blocks include same Acceptor Level FromValBand EnergyMid=0.75, eXsection=hXsection=1e-15, PooleFrenkel, with OFF `Conc=0` vs ON `Conc=1e18`. Previous full matching grep separately counted 22 identical-form concentration declarations in each preprocessed CMD.
- UNRESOLVED: remaining trailing pp command differences not seen due head truncation; pp21_des.par vs pp25_des.par not yet compared; equivalent mesh file pathname does not yet prove all run inputs/dates/conditions equal. Do NOT yet claim controlled one-variable experiment, calibrated IQE, or full trap validation.
- NEXT READ ONLY: perform normalized FULL pp cmd comparison (normalize only n21/n25 output file names, their pp parameter filenames, and trap Conc values) and then compare pp21_des.par with pp25_des.par; retain existing n21/n25 files and NO reruns.

## 2026-11-04 — Lee Wu n21/n25 effective command inspection (OBSERVED / read-only)
- Worker: 이택규, school terminal `/user/semi/semi437/tmp/myproject/CMP_WU_Copy`; started a standalone `bash` after earlier tcsh shell quoting failure. Actual files OBSERVED: `n21_des.log` 278K (Nov 3 23:58), `n21_des.tdr` 7.2M (23:58), `n25_des.log` 432K (Nov 4 01:00), `n25_des.tdr` 7.6M (01:00); `pp21_des.cmd` and `pp25_des.cmd` both 5.6K, timestamps Nov 3 23:31 / 23:58. File existence does NOT independently prove clean solver termination; prior saved run summaries exist.
- User-provided `grep -nE` on actual preprocessed pp21/pp25: both line28 `Piezoelectric_Polarization(strain)` and line29 `IncompleteIonization(Dopants="MagnesiumActiveConcentration")`; both line219 `eGapStatesRecombination eTrappedCharge TotalTrapConcentration`. `hGapStatesRecombination` NOT in matching output. Both pp files have 22 trap `Conc=` statements (lines 38..206 step 8). OFF pp21 all `Conc=0`; ON pp25 all `Conc=1e18`; each shown with eXsection=1e-15 and hXsection=1e-15. Confirms **source declarations**, not all 22 resolved TDR regional concentrations. Prior TDR spot checks verified only ON QW1 left/right and OFF QW1 left.
- UNRESOLVED: a complete `diff -u pp21_des.cmd pp25_des.cmd` and pp21/pp25 par/mesh provenance were NOT yet checked; cannot claim NtSide is the sole effective difference. Missing hGap field, trap/SRH accounting, full IQE and current-density units remain unknown. No new TCAD run, source edit or saved TDR modification.
- NEXT READ ONLY: `diff -u pp21_des.cmd pp25_des.cmd | head -n 120`; then inspect pp21/pp25 `.par` and mesh lineage if differences imply more than Trap density. Never restart n21/n25 or n29 automatically.

## 2026-11-04 — JuSubin Wu right QW1 Trap ON density validated
- n25_des TotalTrapConcentration DmgR_QW1 integral=1.500030e+01 [um^-1], Domain=1.500030e-05 [um2] => region-average **1.0e18 cm^-3**, matching ON NtSide. Earlier n25 DmgL_QW1=1e18 and Clean_QW1=0; n21 OFF DmgL_QW1 approximately 1 cm^-3. This validates sampled QW1 spatial concentration placement, NOT every damaged region or total trap-inclusive IQE. No new run/code change; hGapStates missing.

## 2026-11-04 — JuSubin Wu n25 ON targeted TotalTrapConcentration integral confirms DmgL_QW1 NtSide=1e18 (OBSERVED / DERIVED)
- USER SVisual `CMP_WU_Copy/n25_des` Trap ON `TotalTrapConcentration` regionwise integration: `Clean_QW1` Integral **0.000000e+00 [um^-1]**, Domain **2.996991e-02 um2**; `DmgL_QW1` Integral **1.499996e+01 [um^-1]**, Domain **1.499996e-05 um2**. Both regions' combined Total Integral **1.499996e+01 [um^-1]**, Total Domain **2.998491e-02 um2**.
- DERIVED area-averaged DmgL_QW1 TotalTrapConcentration = (14.99996 um^-1)/(1.499996e-5 um2) = **1.000000e6 um^-3 = 1.000000e18 cm^-3** (1 um^-3 = 1e12 cm^-3). Clean_QW1 average=0. This matches programmed ON NtSide1e18 in the left damaged QW1 region versus no additional traps in the same-well clean QW1 region. This directly validates local region placement/concentration for these TWO sampled regions, NOT necessarily all 22 damaged regions. The previous broad-red TotalTrapConcentration screenshot is not sufficient alone for all-region validation; dopant-associated TotalTrapConc semantics elsewhere may differ.
- Already observed ON/OFF 22-damaged-region `eGapStatesRecombination` ON 4.18789439e13 vs OFF 4.26866644e-5 [s^-1*um^-1], strong ON electron gap-state activation. The current result is distinct verification of trap density in DmgL_QW1; neither result alone proves net nonradiative IQE loss, because hGapStates not saved and e/h rate accounting not validated.
- NEXT without rerun: if useful verify `DmgR_QW1` and `Clean_QW1` in ON, `DmgL_QW1` in OFF, and representative other damaged layer(s) for 22-region coverage. No code or SDevice rerun by user decision. Keep 5V matched-current, current-density scaling and total trap-inclusive IQE outstanding.

## 2026-11-04 — JuSubin Wu OFF n21 14 non-QW eGapStates integral completes all-22 ON/OFF comparison (OBSERVED / DERIVED)
- USER SVisual post-MgFix 5V `n21_des` (`NtSide=0`) `eGapStatesRecombination` 14 non-QW damaged GaN regions: **3.798444e-7 [s^-1*um^-1]**, total Domain **4.060046e-2 um2**. Raw per-region integral in order DmgL_Barrier0..4, DmgL_nGaN, DmgL_pGaN, DmgR_Barrier0..4, DmgR_nGaN, DmgR_pGaN = [1.932145e-9,1.778112e-9,3.728998e-9,8.145429e-9,9.929364e-8,6.561472e-8,9.432686e-9,1.932189e-9,1.775716e-9,3.729097e-9,8.135554e-9,9.929368e-8,6.561950e-8,9.432901e-9]. Printed regional sum 3.79844367e-7 (rounding consistent).
- Earlier OFF same field 8 damaged QWs **4.230682e-5**, Domain **1.200013e-4 um2**; OFF ALL 22 damaged regions **4.26866644e-5 [s^-1*um^-1]**. Earlier ON same 14 non-QW **3.950639e11**, same 8 damaged QWs **4.148388e13**; ON all 22 **4.18789439e13**. Total ON/OFF ratio approximately **9.8107792e17**; huge because NtSide OFF=0 yields near-zero eGapStates (NOT a ratio of LED efficiencies). All-22 eGap QW share ON99.05665%, OFF99.11016%; ON QW-dominant distribution and near-symmetric sides. All numbers compare same nominal 5V/regions/units, but 5V raw I differs ON2.566e-3 vs OFF2.569e-3.
- Scientifically observed: acceptor sidewall trap activation produces very large increase in explicitly plotted electron gap-state recombination term. NOT confirmed: net nonradiative loss or full trap-inclusive IQE; `hGapStatesRecombination` was not plotted, no current-matched field integrations or calibrated 2D current-density conversion, and Wu device source fidelity incomplete. Existing three-term MQW Rad/(Rad+conventional SRH+Auger) OFF66.215622% vs ON66.227019% may not count separate eGapStates. Do NOT add e+h naively or assert trap-induced IQE change from huge eGap ratio. Even illustrative single-additive ON full-22 eGap yield ~66.04144%, strictly NOT validated.
- USER DECISION: no SDevice reruns; previous hGapStates candidate Plot addition reverted. NEXT no-rerun review: check saved n21/n25 `TotalTrapConcentration` and `eTrappedCharge` maps for applied trap localization and consistency if useful, inspect source definitions/output terms, and prepare provisional result table with explicit limitations. Matched-current, hGap or trap-inclusive IQE remain UNRESOLVED.

## 2026-11-04 — JuSubin Wu n21 5V DopingConcentration integrated accidentally instead of eGapStates (OBSERVED / NEXT)
- USER SVisual `n21_des` Field `DopingConcentration` integration across ALL 33 2D regions (not the requested 14 damaged non-QW regions or `eGapStatesRecombination`), total integral **1.939846e8 [um^-1]**, total Domain **4.072000e+01 um2**. This is a **signed net doping field**; integrated total includes cancellation and must NOT be interpreted as trap recombination.
- OBSERVED polarity: `Clean_pGaN` negative integral -1.014793e6 on 1.1988 um2, `DmgL_pGaN` -5.078884e2 on 6e-4 um2, `DmgR_pGaN` -5.079001e2 on 6.000137e-4 um2; `Clean_nGaN` positive +1.948050e8 on 3.896100e+01 um2, each damaged nGaN ~+9.75e4; each GaN Barrier positive ~+79.9201 for clean and ~+0.04 for Dmg; all four Clean QWs and eight Dmg QWs 0. P/n sign and barrier/QW profile qualitatively consistent with earlier intended doping, but this does NOT alone validate active Mg ionization, free hDensity or complete LED physical fidelity.
- STILL PENDING: OFF `n21_des` `eGapStatesRecombination` integral across exactly **14 damaged NON-QW regions**: DmgL/R_pGaN, DmgL/R_Barrier0-4, DmgL/R_nGaN. User should change FIELD, reset region selection from 33, choose only 14. Then compare against same ON `n25_des` field/regions total **3.950639e11 [s^-1*um^-1]**, combine with previously measured 8 damaged QW subtotal. No SDevice rerun or code changes.

## 2026-11-04 — JuSubin Wu n25 ON 5V eGapStates all 22 damaged regions integrated (OBSERVED / DERIVED)
- USER SVisual `n25_des`, `eGapStatesRecombination`: 14 non-QW damaged GaN regions (`DmgL/R_Barrier0-4`, `DmgL/R_nGaN`, `DmgL/R_pGaN`) total **3.950639e11 [s^-1*um^-1]**, Domain **4.060046e-2 um2**. Region values [s^-1*um^-1]: L Barrier0 1.869949e9, B1 1.726971e9, B2 3.648867e9, B3 7.925232e9, B4 9.379776e10, nGaN 7.929615e10, pGaN 9.240180e9; R B0 1.869923e9, B1 1.724461e9, B2 3.648829e9, B3 7.915338e9, B4 9.388470e10, nGaN 7.927525e10, pGaN 9.240310e9. Sum from rounded per-region values 3.9506392e11, consistent with reported total.
- DERIVED non-QW subtotal decomposition: Barrier0-4 L+R **2.1801203e11** (55.184% of non-QW), nGaN **1.585714e11** (40.138%), pGaN **1.848049e10** (4.678%). Within barriers B4 alone L+R **1.8768246e11**, dominant non-QW barrier term.
- Earlier ON `n25_des` 8 damaged-QW eGapStates **4.148388e13 [s^-1*um^-1]**, Domain **1.200013e-4 um2**; OBSERVED sum over all 22 damaged regions (8 QW+14 non-QW), same bias/field = **4.18789439e13 [s^-1*um^-1]**, integrated Domain **4.07204613e-2 um2**. QW fraction **99.05665%**, non-QW **0.94335%**. This is partitioning OF THE EGapStates integral only, not 99% of total physical recombination nor proof of trap loss localized exclusively in QWs.
- PRIOR OFF `n21_des` same eight damaged QWs 4.230682e-05; ON eight damaged QWs 4.148388e13, ratio 9.80548e17; OFF 14 non-QW data not yet integrated. Reiterate `hGapStatesRecombination` not saved in either n21 or n25, user explicitly declines SDevice rerun. ON and OFF 5V raw currents differ slightly, absolute current/J normalization not validated. Full nonradiative trap-inclusive IQE UNRESOLVED. Three-term MQW 66.227019% (ON) vs 66.215622% (OFF) excludes separate gap-state accounting; do not call it final IQE.
- NEXT NO RERUN: OFF `n21_des` `eGapStatesRecombination` on identical 14 non-QW damaged regions, for complete ON/OFF comparison of all 22 damaged regions. Then inspect 5V spatial distribution/field signs and trap e/h net-rate definition if needed, review matched current and 2D scaling. Preserve existing code/results.

## 2026-11-04 — JuSubin Wu 5V OFF n21 vs ON n25 eGapStates 8 damaged-QW comparison (OBSERVED / DERIVED)
- USER SVisual OFF `n21_des` `eGapStatesRecombination` integrated **4.230682e-05 [s^-1*um^-1]** over DmgL_QW1–4 and DmgR_QW1–4 (eight 2D regions), total Domain **1.200013e-04 um2**; region integrals L: 7.304905e-7,7.087208e-7,5.836181e-6,1.387832e-5; R: 7.305117e-7,7.090642e-7,5.836364e-6,1.387717e-5 (same units). Region sum 4.23068222e-5 (reported roundoff).
- Same-regions post-MgFix ON `n25_des` observed earlier **4.148388e13 [s^-1*um^-1]** with same Domain. DERIVED ON/OFF ~**9.80548e17** (~18 decimal orders), OFF extremely small relative to ON but strictly nonzero. OFF per-well L+R QW1 1.4610022e-6, QW2 1.417785e-6, QW3 1.1672545e-5, QW4 2.775549e-5. ON per-well 1.3607449e12,1.3948305e12,1.1418713e13,2.7309600e13. The ON trap-associated electron-field contribution clearly responds strongly to NtSide change in damage regions at same 5V.
- LIMITATIONS: this eGapStates quantity alone is not independently validated net nonradiative loss or complete trap-inclusive IQE; `hGapStatesRecombination` was not saved. ON/OFF raw currents differ ON2.566e-3, OFF2.569e-3 at 5V, and 2D J normalization is unverified. Existing 3-term IQE (OFF66.215622%/ON66.227019%) excludes explicit trap accounting. Do not naively add e+h or label 18-order ratio as IQE decrease.
- USER PRIOR DECISION STILL STANDS: no new SDevice run or hGapStates Plot source change; previous GitHub candidate change was reverted. NEXT: in saved n25 integrate `eGapStatesRecombination` over all 22 trap-bearing DmgL/R_pGaN, Barrier0-4, QW1-4, nGaN regions (or 14 non-QW regions separately), preserve per-region signs, compare 8-QW subtotal; if useful, OFF n21 same regions. Then assess rate definitions and matched-current/2D normalization before final baseline interpretation.

## 2026-11-04 — JuSubin declines costly SDevice rerun; hGapStates candidate change reverted (DECISION / REJECTED)
- USER DECISION: `hGapStatesRecombination` 출력 추가를 위한 학교 SDevice 재실행은 시간이 많이 걸리므로 수행하지 않음. 학교 SWB SDevice 코드, 기존 `n21_des.tdr` 및 `n25_des.tdr` 그대로 보존.
- GITHUB REVERT COMPLETED: earlier proposed single Plot line `hGapStatesRecombination` addition to `CMP/tcad/candidates/CMP_BASELINE_3.2.0_WU2023PHY/sdevice_des.cmd` was removed, restoring original `eGapStatesRecombination eTrappedCharge TotalTrapConcentration`. Revert commit `c3fb0806a2961d65cdcc647a8ebeea76e4367999`. Previous GitHub proposal remains in history but is NOT active.
- NEXT WITHOUT RERUN: use saved 5V `n21_des` Trap OFF eGapStatesRecombination on the same eight DmgL/R_QW1-4 regions as ON; integrate existing `n25_des` eGapStates over all trap-bearing damaged regions (not only QWs); compare carefully with Radiative/SRH/Auger. Existing ON 8-damaged-QW eGapStates 4.148388e13 [s^-1*um^-1]. Missing hGapStates cannot be assumed zero; full trap-inclusive IQE UNRESOLVED; matched current/2D normalization still open. No new simulation/code change on school server.

## 2026-11-04 — JuSubin Wu hGapStatesRecombination Plot added to GitHub candidate (PROPOSED / NOT RUN)
- USER REQUEST: add `hGapStatesRecombination` to Wu SDevice saved output for proper trap electron/hole diagnostics.
- GITHUB CODE CHANGE DONE: `CMP/tcad/candidates/CMP_BASELINE_3.2.0_WU2023PHY/sdevice_des.cmd` `Plot` changed from `eGapStatesRecombination eTrappedCharge TotalTrapConcentration` to `eGapStatesRecombination hGapStatesRecombination eTrappedCharge TotalTrapConcentration` (ONLY single Plot line). Supported in Sentaurus trap plot output; no changes to Physics, Traps, Solve, NtSide or protected 4um baseline. GitHub commit `f457da1b5ad17ab080038e9813a748b791c64f7b`.
- IMPORTANT: SCHOOL SWB `CMP_WU_Copy` original source code cannot be edited by this GitHub action; generated pp21/pp25_des.cmd and saved n21/n25_des.tdr remain unchanged. In school SWB change SDevice source Plot in same way, preserve existing outputs (backup or run new nodes), then rerun SDevice for desired NtSide=0 and 1e18 outputs. Check new pp*_des.cmd Plot and SVisual field before analysis. Avoid modifying generated pp files. This is a `PROPOSED` school change, NOT a completed solver run.
- RATIONALE: user-provided pp21 and pp25 line219 both list eGapStatesRecombination but omit hGapStates. ON n25 8 damaged QW `eGapStatesRecombination` 4.148388e13 s^-1 um^-1; e/h field meanings/accounting and possible spatial trap contributions remain to validate. Do not add e+h blindly or assert final IQE.

## 2026-11-04 — JuSubin Wu n25 ON eGapStates 8-damaged-QW rate; pp25 Plot confirms h field absent (OBSERVED/DERIVED)
- USER SVisual `CMP_WU_Copy/n25_des` 5V post-MgFix Trap ON NtSide1e18: `eGapStatesRecombination` integration over exactly DmgL_QW1-4 and DmgR_QW1-4 (8 regions) gives **4.148388e13 [s^-1*um^-1]** with Domain **1.200013e-4 um2**. Sum of printed region values 4.14838884e13 (rounding consistency). QW1 1.36074490e12 (3.280%), QW2 1.39483050e12 (3.362%), QW3 1.14187130e13 (27.526%), QW4 2.73096000e13 (65.832%). L 2.07421544e13, R 2.07417340e13.
- OBSERVED user shell `grep -nEi 'GapStatesRecombination' /user/semi/semi437/tmp/myproject/CMP_WU_Copy/pp25_des.cmd` output line219: `eGapStatesRecombination eTrappedCharge TotalTrapConcentration`. Thus the current preprocessed ON `Plot` requests eGapStates but NOT hGapStates. Missing SVisual hGapStates field cannot be interpreted as zero trap-related hole recombination. No code changed/solver rerun.
- DERIVED ON 8-dmg-QW eGapStates 4.148388e13 is about 69.42 times 8-dmg-QW conventional srhRecombination 5.975499136e11; its magnitude is ~0.2784% of ON full-12-QW three-term recombination sum. The previously reported OFF 66.215622% and ON 66.227019% are only three-term proxies. If eGapStates were independent net loss added once, provisional ON estimate ~66.0432%; this is a CONDITIONAL illustration, not a validated trap-inclusive IQE. Need determine definition/sign/double counting and full damaged-region inventory (possibly beyond QW).
- NEXT: Check OFF n21 eGapStates integral in identical 8 QW regions if saved; then ON eGapStates over ALL trap-bearing sidewall regions to avoid MQW-only loss undercount. Read-only verify ON pp25 complete Trap region list and plot block, compare n21 pp21 eGapStates, and assess whether hGapStates additional field requires separate future run. Do not overwrite existing n25; matched injected current, 2D current density calibration and Wu source fidelity pending.

## 2026-11-04 — JuSubin Wu n25 ON 5V intrinsic SRH integrated; explicit trap gap-state gate identified (OBSERVED / DERIVED)
- New SVisual ON `n25_des` `srhRecombination`, same Clean_QW1-4,DmgL_QW1-4,DmgR_QW1-4: total **6.086824e14 [s^-1*um^-1]**, Domain0.1199999um2. PostMgFix OFF n21 corresponding total **6.102184e14**. ON vs OFF at 5V **−0.251713%**, not increased. Per-well QW1 −0.48757%, QW2 −1.33900%, QW3 −0.64292%, QW4 −0.15386%. Clean total ON6.080848183e14 vs OFF6.09606245e14 (−0.24958%). DmgL+R ON5.975499136e11 vs OFF6.122045823e11 (−2.39375%). These numbers are intrinsic `srhRecombination` **field** integrals, not yet verified explicit Trap recombination.
- IMPORTANT NEW METHODOLOGY GATE: Sentaurus trap examples/documentation list `eGapStatesRecombination` and `hGapStatesRecombination` separately as trap-associated electron/hole recombination fields. They must be checked on saved `n25_des.tdr` before attributing observed intrinsic SRH drop to damage physics, or interpreting old OFF 66.2156% three-term Rad/(Rad+SRH+Auger) as complete ON trap-aware IQE. Do not add electron+hole gap-state rates together (could double-count); inspect their signs and consistency, integrate separately by region, including all sidewall damaged pGaN/barrier/QW/nGaN regions when evaluating total trap loss, alongside 12 QW regions for MQW-only metric.
- NEXT: SVisual n25 eGapStatesRecombination and hGapStatesRecombination field existence/regionwise integration first (check if actual TDR Plot recorded); n25 AugerRecombination same 12 QW regions for baseline three-term ON metric; combine trap contributions only with explicit consistent accounting and read-only source model inspection. Current comparison only same 5V; raw currents ON2.566e-3/OFF2.569e-3, physical J normalization still open. No code changes/new runs in this turn.

## 2026-11-04 — JuSubin Wu postMgFix n25 ON 5V 12-QW Radiative integral OBSERVED; OFF/ON matched-voltage change DERIVED
- USER SVisual `CMP_WU_Copy/n25_des`, `RadiativeRecombination`, exactly same 12 2D regions (Clean_QW1–4,DmgL_QW1–4,DmgR_QW1–4) as earlier postMgFix OFF n21. Reported ON Total Integral **9.869850e15 [s^-1*um^-1]**, Domain **1.199999e-1 [um^2]**; printed region sum 9.8698494707962e15 (matches by rounding). OFF same regions Rad Total **9.902518e15**. Calculated ON−OFF = **−3.2668e13 [s^-1*um^-1]**, −0.3298959% relative OFF at **same 5V**. 5V raw anode total ON2.566e-3 vs OFF2.569e-3 (rounded logs, −0.1168%), so equal-V comparisons are not strictly equal injected current and cannot by themselves establish IQE loss.
- DERIVED per-well Rad, each Clean+L+R at 5V: QW1 OFF7.395981904e11, ON7.385600935e11 (−0.14036%); QW2 OFF1.0810392696e12, ON1.0669347027e12 (−1.30472%); QW3 OFF8.860310308e14, ON8.765896290e14 (−1.06558%); QW4 OFF9.014665915e15, ON8.991454347e15 (−0.25749%). Strong QW4 emitter remains in ON, but ON QW4 integrated Rad reduced slightly.
- DERIVED clean-only QW Rad OFF9.8926908197e15, ON9.8604079826e15 (−0.32633%); total Damaged L+R QW Rad OFF9.82676356e12, ON9.4414881962e12 (−3.92067%), ON damaged-QW Rad accounts ~0.09566% of ON total (OFF~0.09924%). The large percentage change within narrow damaged segments is not yet confirmed SRH trap effect or source of 0.33% whole-MQW emission change: true trap ON SRH/Auger and carrier/flux redistribution pending. Do NOT equate local Rad decrease with SRH increase; trap may change local injection and recombination.
- 5V OFF 3-channel model IQE 66.2156% from Rad9.902518e15/SRH6.102184e14/Auger4.442221e15. **ON IQE uncomputable until n25 same 12-region SRH and Auger integrals are supplied.** Need compare at matched injected current/J; 2D AreaFactor=1 observed, absolute normalization unverified; ON trap regions list partial.
- NEXT immediate ON `srhRecombination` integration identical 12 regions, then `AugerRecombination`. Preserve per-region numbers esp DmgL/R and contrast OFF QW SRH; calculate ON 3-channel IQE, SRH sidewall change, then evaluate matched-current and 2D normalization. No code modifications or new server run this turn.

## 2026-11-04 ~01:49+ KST — Wu post-MgFix NtSide1e18 ON n25 5V normal finish VERIFIED, OFF/ON same-voltage current comparison (OBSERVED / DERIVED)
- WORKER 주수빈. New uploaded terminal output from school `/user/semi/semi437/tmp/myproject/CMP_WU_Copy` verifies `n21_des.log` modified 2026-11-03 23:58:02 KST; `n25_des.log` modified 2026-11-04 01:00:20 KST, `n25_des.tdr` saved 2026-11-04 01:00:20.7 KST (~7.6 MB). Therefore earlier concern over OLD pre-MgFix n25 output is superseded: this is post-MgFix fresh trap ON run, corroborated by restored 5V anode hole current.
- ON `n25_des.log`: 5.000V Bank/Rose converged error 1.1827e-03 (<1), `Curve trace finished`, `Writing plot 'n25_des.tdr' ... done`, `Sentaurus Device simulation finished` Wed 2026-11-04 01:00:20 KST; wallclock3690.63s (61min30s), CPU3307.13s, peak755MB. Anode electron +1.690e-4, hole +2.397e-3, total +2.566e-3 RAW native units, cathode total -2.566e-3. Earlier OFF `n21_des.log` 5V electron1.695e-4, hole2.399e-3, total2.569e-3 raw, final normal 23:58:02, QW 3-channel model IQE 66.2156%.
- DERIVED same-voltage raw current ON vs OFF `(2.566e-3-2.569e-3)/(2.569e-3)≈-0.11678%` from rounded displayed 4 significant digit log entries; this is NOT sidewall recombination loss or matched-current IQE difference. Must integrate ON 12 QW Clean_QW1–4 + DmgL_QW1–4 + DmgR_QW1–4 for Rad/SRH/Auger to quantify actual recombination, then compare at matched raw current/J. First verify trap sidewall concentration all intended regions; `pp25_des.cmd` grep head shows repeated Acceptor trap `Conc=1e18` with e/hXsection=1e-15, but head truncated; total count/locations not yet verified. OFF verified `Conc=0` for shown regions.
- PREPROCESSED Wu OFF: `pp21_des.cmd` global `Fermi`, Mobility DopingDependence HighFieldSaturation, Recombination(SRH Radiative Auger), `Piezoelectric_Polarization(strain)`, Mg IncompleteIonization, Thermionic; `pp21_des.par` `LatticeParameters {X=(0,0,-1),Y=(1,0,0)}` with *assumed Ga-polar up* documented as Wu-unverified pilot, hence not established Wu reproduction. n21 log contacts `area factor:1` for each terminal. This does not independently validate conversion from 2D native current to A/cm2. Note `pp21_des.cmd` header still claims 'PROPOSED/NOT RUN' (stale comment) although observed run completed; avoid treating comment as current execution status.
- NEXT: verify total ON trap `Conc=1e18` region count and unchanged physics/mesh, then ON `n25_des.tdr` SVisual radiative/SRH/Auger 12-QW regionwise integrals, compute 5V three-channel IQE; focus DmgL/R trap-induced SRH. 5V current differs ~0.12%, so same-5V is preliminary controlled comparison, matched-current evaluation for definitive conclusions. Audit 2D J normalization and source paper fidelity before final baseline. No server code edit or fresh run by ChatGPT; observation only.

## 2026-11-04 ~01:49 KST — JuSubin Wu post-MgFix Trap ON NtSide1e18 I–V plotted to 5V (USER REPORT + OBSERVED SVISUAL; new solver freshness UNVERIFIED)
- USER REPORT: "NtSide=1e18도 다 돌아갔어" while showing SVisual from `/user/semi/semi437/tmp/myproject/CMP_WU_Copy`. OBSERVED screenshot: `BaselineData_26`, legend `NtSide=1e18`; forward I–V and derived width-normalized J–V extend visually to about 5V, steep current rise after ~3–3.5V, endpoint current visually order 2.5e-3 on label `Anode Current [A/um] (assumed)`; J axis explicitly `Width-normalized |J| [A/cm2] (assumed)`. Image alone does not prove this SVisual dataset reflects *new post-MgFix* trap ON run rather than cached or older preMgFix ON n25; exact 5V current, timestamp, Newton convergence/TDR and node mapping not in screenshot.
- Previous valid postMgFix OFF n21 5V log: anode total raw2.569e-3, model three-channel integrated MQW IQE 66.2156%. Do NOT compute ON/OFF current difference or sidewall efficiency loss from visual estimates, and DO NOT compare pre-MgFix old n25 log to new OFF n21. Current-density AreaFactor remains unknown.
- NEXT IMMEDIATE: user should provide `stat` modification times and `tail -n 45 CMP_WU_Copy/n25_des.log` and pp25 NtSide trap concentration to establish fresh post-MgFix ON 5V normal finish. Confirm n25_des.tdr current and acceptor/hDensity before regionwise SRH/Radiative/Auger 12 QW integrals. Compare at same injected raw current/J, not solely 5V.
- This turn: screenshot + user report only, no code edit or server run by assistant.

## 2026-11-04 — JuSubin Wu n21 preprocessed Physics grep confirms polarization/ionization statements (OBSERVED)
- User read-only shell grep on actual school `/user/semi/semi437/tmp/myproject/CMP_WU_Copy/pp21_des.cmd` and `pp21_des.par` for `PolAct|Piezoelectric|Polarization|AreaFactor|ElectricField|IncompleteIonization` returned: cmd:6 source comment 'Full polarization ON; orientation in sdevice.par'; cmd:28 `Piezoelectric_Polarization( strain )`; cmd:29 `IncompleteIonization( Dopants="MagnesiumActiveConcentration" )`; cmd:213 `Potential SpaceCharge ElectricField/Vector`. No matching `PolAct` or `AreaFactor` declaration in those two searched files.
- Interpretation OBSERVED: active preprocessed SDevice physics contains explicit strain piezoelectric-polarization and Mg incomplete-ionization declarations, and electric-field output (NOT proof of actual field magnitude/sign). Source comment alone cannot establish full spontaneous+piezo polarization magnitude, crystal orientation validity, or QCSE mechanism. AreaFactor absence in these two files does NOT prove native current unit/normalization; require run startup/file/geometry current-unit check and p-n polarity/crystal orientation in parameter file. Do not assume prior 4-um Baseline PolAct controls this Wu deck.
- Prior 5V corrected OFF QW integrated model IQE 66.22% and central e/h peak offsets remain observed, mechanism unresolved. Next read-only inspect pp21_des.cmd main Physics/Electrode/Math blocks, pp21_des.par lattice/orientation parameter definitions, and n21_des.log dimension/area factor metadata. Keep same OFF until review; ON remains future controlled split.
- No simulator rerun or code edit here.

## 2026-11-04 — JuSubin Wu n21 OFF overlay cutline eDensity/hDensity (OBSERVED; mechanism UNRESOLVED)
- SVisual user screenshot central C1 depth cutline Y≈5 um, post-MgFix NtSide=0 at 5V, x≈0.10–0.19 um, log concentration. User explicitly identifies BLUE=hDensity, RED=eDensity. Across four MQW wells, BLUE hole peaks lie consistently toward smaller x (p-GaN side); RED electron peaks toward larger x (n-GaN side). Both carriers have large sharp peaks in all QWs, reaching order 1e20 cm^-3 in QW4. Peak positions are visually offset; direct local wavefunction overlap, per-QW averages and mechanism are NOT established.
- Prior matched-volume QW integrals: MQW 3-rate model IQE≈66.22% at 5V, QW4 accounts for ~91.03% Radiative and ~95.42% Auger. Height of e/h peaks alone does not explain concentration of integrated rates. Material/heterojunction fields and polarization are hypotheses; actual active PolAct/Piezo switch in server preprocessed n21 SDevice must be verified before assigning mechanism. Single 5V high-density result does not validate Wu-paper reproduction.
- NEXT: read-only check active `pp21_des.cmd` and `pp21_des.par` for polarization, ElectricField, AreaFactor/current normalization; then compare QW e/h relative profiles, use matched-density/injection analysis and plan new post-MgFix trap ON only after physical gate. No new solver or code changes.

## 2026-11-04 — 주수빈 Wu MgFix OFF n21 중앙 hDensity Cutline 확인 (OBSERVED / 해석 잠정)
- SVisual screenshot: `CMP_WU_Copy/n21_des`, 5V post-MgFix, NtSide=0, central depth cutline C1 at Y≈5µm. hDensity log plot x≈0.10–0.19µm shows four narrow MQW peaks at x≈0.132/0.143/0.153/0.164µm, maxima roughly 4e19/6e19/7e19/1e20 cm^-3 (visual reading only, unverified point/region values). p-side x≈0.10µm ~1e18, n-side x≈0.18–0.19µm ~1e15–1e16, qualitative decreasing background away from MQW.
- Prior eDensity C1 also had four peaks, generally increasing toward deeper well; thus both carrier populations are appreciable around MQW and QW4 peak is largest in these 1D plots. However e/h peak spatial overlap, per-well averages, and causality of QW4 dominant Rad (91.03%) / Auger (95.42%) are NOT proven from peaks alone. Some concentrations near 1e20 cm^-3 merit physical/injection normalization review.
- Previous identical 12-QW-integral 5V three-channel model IQE=66.2156% (not Wu-calibrated); no new simulator run, code changes or quantitative extracted cutline table.
- NEXT: show eDensity and hDensity on same Y=5µm cutline with depth x≈0.12–0.17µm and log density axis; compare peak positions/overlap vs well boundaries. Audit AreaFactor/current density and lower-current injection conditions before new post-MgFix NtSide1e18 trap ON matched-current split.

## 2026-11-04 — 주수빈 Wu MgFix Trap OFF n21 5V MQW Auger 적분 및 IQE 산출 (OBSERVED + DERIVED)
- OBSERVED SVisual `CMP_WU_Copy/n21_des`, `AugerRecombination`, same 12 regions (`Clean_QW1-4`, `DmgL_QW1-4`, `DmgR_QW1-4`), 5V fresh post-Mg fix and `NtSide=0`. Total Integral **4.442221e15 [s^-1*um^-1]**, Total Domain **1.199999e-01 um^2**; sum of printed region numbers 4.44222133419256e15, agrees by roundoff. QW Auger sums: QW1 1.5457573904e11; QW2 1.4422855352e11; QW3 2.029537289e14; QW4 4.238968801e15. QW4 holds ~95.4245% of total Auger integral.
- Previous *same* 12 QW volumes: Radiative 9.902518e15 and SRH 6.102184e14 s^-1 um^-1 (reported totals). Sum of printed region values R_rad 9.90251758326e15, R_SRH 6.102184495823e14, R_Auger 4.44222133419256e15, all consistent by rounding.
- DERIVED 3-channel proxy IQE=SumRad/(SumRad+SumSRH+SumAuger)=**66.215619%**; channel shares Radiative66.2156%, SRH4.08038%, Auger29.7040%. QW1 IQE48.12954%; QW2 59.03277%; QW3 73.27482%; QW4 65.59746%. QW4 alone contributes **91.03408%** of all QW radiative, **95.42453%** Auger and **91.89194%** of QW total 3-channel recombination. QW3 highest per-well IQE although QW4 dominates volume-integrated emission. `Clean` overall IQE~66.21561% and side-region `DmgL+R` IQE~66.22882% at trap-OFF (very similar; not a trap-effect comparison).
- Numerical *model* 5V IQE metric only: not physical LED/Wu-paper calibrated proof. The 3-channel formula assumes these simulated terms exhaust the desired QW recombination budget and that their rates/signs correspond. Strong QW4 localization may reflect uneven carrier injection/field/crowding; cause not yet verified. Absolute J unverified (2D current native units/AreaFactor/width), and high 5V injection can exaggerate Auger. IMPORTANT old pre-Mg trap-ON n25 cannot serve as controlled comparator; only new post-fix ON run after OFF check.
- NEXT: inspect QW1–4 center/edge `eDensity`/`hDensity` cutlines and local recombination rates, verify 2D AreaFactor and native J for 5V (and consider representative matched operating current), crosscheck Wu2023 published structure/model. Then rerun fixed-Mg NtSide1e18 Trap ON to verify loss at matched J. No new school simulation or code edits in this observation turn.

## 2026-11-04 — JuSubin Wu 5V MgFix OFF QW radiative integral OBSERVED
- Saved n21_des.tdr: RadiativeRecombination across Clean_QW1–4 and DmgL/R_QW1–4 totals 9.902518e15 s^-1 um^-1. Earlier matched SRH total6.102184e14. Calculated radiative share of these two terms 94.1954%, **not final IQE** (Auger pending).
- QW4 contributes 91.0341% of total Radiative. Per-QW carrier density and physical calibration remain unresolved.
- NEXT: same QW regions integrate AugerRecombination; evaluate IQE and QW balance, validate current normalization, eventually rerun corrected trap ON n25 for matched-current comparison.

## 2026-11-04 ~01:xx KST — JuSubin Wu post-MgFix OFF n21 5V 12-region QW SRH integrals received (OBSERVED USER SVISUAL; distribution DERIVED)
- User supplied SVisual Field Integration for `CMP_WU_Copy/n21_des`, field `srhRecombination`, post-MgFix NtSide=0, final accepted 5V (confirmed by fresh n21_des.log). **12 QW regions**, Clean_QW1-4 + DmgL_QW1-4 + DmgR_QW1-4; reported Total Integral **6.102184e14 [s^-1*um^-1]** and Total Domain **1.199999e-01 [um^2]**. Local regionwise integral sum from printed digits 6.102184495823e14 (rounding agrees).
- Per-QW totals, adding Clean+L+R (derived from exact supplied printed values): QW1 6.425083825e11 (~0.10529% of sum), QW2 6.059848698e11 (~0.09931%), QW3 1.2020424023e14 (~19.69856%), QW4 4.887657161e14 (~80.09684%). QW3+QW4 ~99.7954% of MQW SRH integral; uneven QW injection/recombination requires inspection and is not proof of a defect alone.
- Damaged stripe L+R combined integral 6.122045823e11 (~0.10033% of total), similar to combined stripe area fraction ~0.1000% (stripes each ~1.5e-5 um2 per QW vs Clean ~0.02997 um2); with NtSide=0, this does **not** establish sidewall impact for Trap ON. Distinguish intrinsic SRH from parameterized sidewall traps, currently OFF.
- 2D integration units are `s^-1*um^-1` and should not be labeled as absolute per-pixel recombination without proper 3D depth normalization. Peak Radiative/SRH visual ratios cannot yield IQE. No radiative or Auger region-integral values yet; MQW IQE **UNRESOLVED**.
- NEXT: same 12 QW regions, identical 5V OFF TDR integrate `RadiativeRecombination` and `AugerRecombination` (if present, inspect output fields), then compute whole-MQW and QW-wise `Rad/(Rad+SRH+Auger)` using consistent signed/units, assess heavily QW4-concentrated generation and carrier e/h cutlines, audit 2D current normalization. Before any ON comparison, rerun fixed-Mg NtSide=1e18; old pre-fix n25 not comparable. No code edits or new runs this turn.

## 2026-11-04 — Wu post-MgFix NtSide=0 n21 fresh 5V solver normal completion VERIFIED (OBSERVED USER LOG)
- Worker 주수빈; project `/user/semi/semi437/tmp/myproject/CMP_WU_Copy`, post-Mg local acceptor mapping and fresh OFF n21. User's exact `tail -n 45 n21_des.log` shows final t=1 and anode=5.000E+00V; Bank/Rose converged with error 6.9604E-01 (<1), `Curve trace finished.`, `Writing plot 'n21_des.tdr' ... done.`, `Sentaurus Device simulation finished` Tue Nov 3 23:58:02 2026 KST; wallclock1589.90s, CPU1426.26s, memory755MB.
- Final 5V terminal RAW outputs: anode electron +1.695E-04, hole +2.399E-03, total +2.569E-03; cathode electron -2.569E-03, hole -4.409E-16, total -2.569E-03. Anode hole fraction ≈93.4% of raw total. Previous accepted 4.932V anode e1.579E-04, h2.296E-03, total2.454E-03. Distinct older intermediate .out/.err/.log tails stopped at 4.332/4.432V, but fresh later final log supersedes them.
- With prior n21 TDR screens: pGaN acceptor up to2e19, global eDensity1.35933e20/hDensity1.16504e20, MQW RadiativeRecombination max3.43425e29 and SRH max2.05925e28 cm^-3s^-1 (all global pixel legend maxima, not QW-integrated). Thus numerical 5V + TDR and nonzero p-side hole-terminal current established; **NO QW-specific IQE, calibrated operating J, or Wu paper reproduction yet**. Terminal hole dominance is NOT QW internal quantum efficiency. 2D I units / AreaFactor and width normalization are assumed, not independently validated. Pre-MgFix n25 5V ON outputs are not valid comparators against post-MgFix n21 OFF.
- NEXT: region-integrate Radiative/SRH/Auger in the same QW1–4 clean+damaged subregions, confirm QW e/h populations and local injection; calculate IQE=Sum(Rad)/(Sum(Rad)+Sum(SRH)+Sum(Auger)) if positive and same signed convention, then verify 2D J normalization; only after OFF validation rerun NtSide1e18 ON with the fixed Mg mesh and compare at matched current. No code changes/new run in this log-inspection turn.

## 2026-11-04 ~01:03 KST — Wu MgFix OFF n21 SRH recombination SVisual map observed (OBSERVED, IQE pending)
- 작업자 주수빈. User-provided Sentaurus Visual screenshot: `/user/semi/semi437/tmp/myproject/CMP_WU_Copy`, dataset `n21_des`, Scalar `srhRecombination`. Global color legend min 0 and max **2.05925e28 cm^-3 s^-1**. Distinct high-SRH red/orange thin MQW stripes around x~0.15–0.165 um; surrounding p/n material largely yellow/lower on displayed scale. This is a spatial visualization, NOT region-integrated QW SRH or sidewall-only SRH.
- Prior same n21 SVisual RadiativeRecombination global max 3.43425e29 cm^-3 s^-1; do NOT divide separately occurring global maxima to estimate IQE. NtSide=0 signifies parameterized sidewall traps OFF, not intrinsic SRH OFF. QW-by-QW region integrals Radiative/SRH/Auger and carrier cutlines still needed; final fresh 5V log verification still pending; ON n25 deferred.
- No new code changes/run claimed. Next: verify final 5V `n21_des.log`, extract QW regionwise recombination integrals and compute IQE from sums, then inspect ON NtSide=1e18 at matched current.

## 2026-11-04 ~00:55 KST — Wu MgFix OFF n21 TDR acceptor holes electrons radiative observed (OBSERVED, physical calibration not yet complete)
- OBSERVED user SVisual screenshots of post-MgFix CMP_WU_Copy/n21_des.tdr: top pGaN AcceptorConcentration red, legend max 2.000e19 cm^-3 (old pre-fix SDevice acceptor=0). Global hDensity max 1.16504e20 cm^-3, eDensity max 1.35933e20 cm^-3. These are global extrema, not QW-specific averages.
- RadiativeRecombination global legend maximum 3.43425e29 cm^-3 s^-1 with strong thin red stripes in MQW toward x≈0.15–0.165um (lower wells); visually nonzero QW radiative recombination is confirmed but per-QW rates/IQE and uniformity are NOT. Color scales may be nonlinear; large peaks should be interrogated using regionwise integration.
- Interpretation: SDevice Mg acceptor recognized and carrier populations increased after mapping fix. Still NO proof of quantitatively calibrated LED or Wu paper reproduction, no QW regional rate integrals, final 5V terminal log absent. NEXT inspect final newly dated n21_des.log and 5V contact components; then QW1–4 e/h cutlines and Clean/Dmg QW region integrals Rad/SRH/Auger, current normalization, baseline validation before ON n25.

## 2026-11-04 ~00:47 KST — Wu MgFix OFF n21 SVisual full 0-5V IV curve observed (OBSERVED PLOT; PHYSICAL BASELINE UNVALIDATED)
- After local GaN Mg acceptor datexcodes mapping and SDE pGaN net doping sign repair, user reports post-fix Trap OFF n21 finished and supplies SVisual BaselineData_22 NtSide=0 current-voltage plot spanning 0–5V, visual turn-on ~3.2–3.4V. Plotted endpoint around 2.6e-3 raw (A/um assumed) and conditional J near 2.5e4 A/cm2 must NOT be treated as real current density without geometry/AreaFactor verification.
- 5V final SDevice logfile/TDR completion and exact currents still require direct log check; last directly verified 4.332V electron7.286e-5/hole1.415e-3 raw. QW hole density, radiative/SRH/Auger and IQE remain blocker. Do not run ON n25 or declare Wu baseline validated until OFF injection physics checked.

## 2026-11-04 — Wu post-Mg n21 advanced to 4.332V and hole current restored (OBSERVED INTERMEDIATE POST-MG SDEVICE)
- 주수빈 CMP_WU_Copy clean n21 SDevice after Mg mapping successfully converged at 4.332V (t=.866477), anode electron7.286e-5, hole1.415e-3, total1.488e-3 raw, cathode total-1.488e-3, Newton error.24308. Prior Newton backtracking overcame; next 4.432V underway. This is strong indication p-type current component now physically represented but NO 5V finish and no direct QW holes/Radiative/SRH yet. Old pre-fix outputs were backed up. Continue OFF only, verify fresh 5V and QW validation before n25 ON.

## 2026-11-04 ~00:09 KST — Wu2023 SDE pGaN negative net doping verified after local Mg map (OBSERVED; PHYSICAL BASELINE NOT YET VALIDATED)
- 주수빈 school CMP_WU_Copy SDE rerun completed (user report) and SVisual n1_msh DopingConcentration screenshot shows pGaN ≈-2e19 cm^-3, nGaN ≈+5e18 cm^-3. Earlier mesh pGaN net doping0; local Mg acceptor mapping active in datexcodes.txt. SDE p-type dopant recognition now verified; underlying Mg mapping strongly indicated, exact runtime file load unlogged.
- Last prior OFF n21 and ON n25 5V runs are pre-fix and physically invalid for judging hole injection/trap IQE. Current blocker is POST-FIX SDEVICE hole injection/QW recombination verification. Next backup all prior n21/n25 outputs then OFF-only SDevice rerun with fixed mesh, inspect AcceptorConcentration/hDensity/QW rates, preserve Wu epitaxy/physics choices pending paper evidence.

## 2026-11-03 22:13:17 KST — Wu2023PHY Trap ON n25 5V solver normal finish CONFIRMED (OBSERVED USER LOG)
- School project `/user/semi/semi437/tmp/myproject/CMP_WU_Copy`; user pasted `n25_des.log` tail. Actual 5.000E+00V anode electron `2.858E-05`, hole `2.384E-20`, conduction `2.858E-05` raw native units; cathode electron `-2.858E-05`, hole `-4.223E-29`, conduction `-2.858E-05`.
- Last Bank/Rose solver converged error 8.4932E-01 (<1). `Curve trace finished`, `Writing plot 'n25_des.tdr' ... done`, `Sentaurus Device simulation finished` Tue Nov 3 22:13:17 KST, wallclock 530.09s, CPU 529.57s, peak757MB; licenses returned. Thus Trap ON 5V SDevice completion **now directly verified**, replacing earlier screenshot-only/solved-unconfirmed status.
- Clean n21 5V same nominal source split: anode electron `2.884E-05`, hole `3.696E-27`, conduction `2.884E-05` raw, saved TDR. At 5V ON total is `2.6E-07` raw smaller than OFF (about `0.902%` of OFF). THIS IS ONLY a same-voltage *terminal current* difference, NOT IQE/sidewall recombination loss, and published 2D A/um/AreaFactor conventions not independently validated.
- **Major unresolved physics:** clean n21 SDevice `AcceptorConcentration` 0–0 cm^-3 and `hDensity` max~1 cm^-3, but source mesh `n1_msh.tdr` positively verifies pGaN `MagnesiumActiveConcentration`=2e19 cm^-3. Both terminal currents electronic-dominated; ON p-side hole current `2.384e-20` still negligible against `2.858e-5`. Do not treat emission as validated or attribute I difference to NtSide recombination mechanism without QW carrier/rate investigation.
- **NEXT (no rerun yet):** in `n1_msh.tdr` view signed `DopingConcentration` across p-GaN to differentiate mesh net-acceptor mapping. Then inspect local/installed `datexcodes.txt` (GaN MagnesiumActiveConcentration mapping), `pp21_des.par` & command, p-GaN donor/acceptor maps, QW hDensity/RadiativeRecombination. Only a source-supported minimal fix after cause established; preserve both finished TDR and outputs.

## 2026-11-03 ~23:05 KST — Wu2023PHY original n1_msh Mg 2e19 CONFIRMED; root moved to Mg dopant recognition (OBSERVED)
- User screenshot **correctly shows `n1_msh` (original SDE mesh)**, `MagnesiumActiveConcentration` chosen, top pGaN `x≈0..0.12µm` uniform red at **2.000e+19 cm^-3** (range from 0 to 2e19). Below pGaN MQW/nGaN blue/near-zero. This PROVES SDE Mg profile writing and mesh carrying it; prior assumption that Mg was absent from SDE is rejected.
- Distinct existing `n21_des.tdr` plot showed `AcceptorConcentration` 0–0 and `hDensity` top ~1 cm^-3, 5V anode e=2.884e-5/h=3.696e-27 raw. Combined evidence strongly implicates **SDevice or mesh dopant-species→acceptor mapping, custom datexcodes, actual pp21 parameter/incomplete ionization**, not Mg rectangle/profile omission. Still needs `n1_msh.tdr` `DopingConcentration` distribution: negative p region means mesh net doping recognized, zero means upstream net-doping conversion not recognized.
- Official Sentaurus Training III-N materials reference https://ghzphy.github.io/Sentaurus_Training/sd/sd_16.html explicitly maps Mg chemical species to `MagnesiumActiveConcentration` / `MagnesiumMinusConcentration` with `doping=acceptor(material=... GaN ...)` via project-local `datexcodes.txt`; local override may be necessary based on actual installed mapping. Public example `Material=GaN Ionization Species("MagnesiumActiveConcentration") E_0=0.15` needs actual pp check; never assume Mg nominal input equals free holes.
- **NEXT** (read-only): in presently open `n1_msh` SVisual switch from Mg to `DopingConcentration` and inspect top pGaN range and sign (positive/negative/zero). Also inspect effective local/home/installed `datexcodes.txt` for GaN magnesium acceptor link and `pp21_des.par`/cmd; only after these gates construct minimal species mapping fix. No code edit, no rerun.

## 2026-11-03 ~23:02 KST — Wu2023PHY NtSide=1e18 5V I–V shown (USER SCREENSHOT/REPORT; final SDevice log not yet seen)
- School SVisual screenshot `CMP_WU_Copy` shows `BaselineData_26`, legend `NtSide=1e18`, I-V plot 0→5V with near zero to ~2.5–3V then rises to visual ~2.8e-5 raw at 5V. Conditional width-normalized plot shows ~2.8e2 A/cm², **still A/um+AreaFactor1 ASSUMPTION**. User reports Trap ON run finished, but ON SDevice final `n25_des.log` and exact 5V contact electron/hole current have NOT been furnished in current turn; node mapping n25→26 provisional.
- Clean NtSide=0 already confirmed 5V `n21_des.log` total2.884e-5 raw, dominated by electron current; SVisual prior `AcceptorConcentration` auto range0–0 and `hDensity` auto maximum~1 cm^-3. **No electrically validated p-side hole injection.**
- Similar-looking OFF/ON I-V curves alone cannot demonstrate sidewall recombination insignificance, QW IQE or Wu source replication. Exact matched-current trap effect not established; ON e/h balance and QW radiative/SRH unmeasured.
- NEXT 1: verify ON node `tail -n 50 /user/semi/semi437/tmp/myproject/CMP_WU_Copy/n25_des.log` and record whether 5V `Curve trace finished`, TDR save and terminal-current values. NEXT 2: urgently open `n1_msh.tdr` and inspect `MagnesiumActiveConcentration` across pGaN, not merely `n21_des.tdr` AcceptorConcentration or ON PLT; confirm actual Mg source species then datexcodes/ionization. No new code edits or trap interpretation before doping/holes corrected.
- No new GitHub candidate code and no new simulation initiated by ChatGPT.

## 2026-11-03 ~23:00 KST — Wu2023PHY n21 AcceptorConcentration ZERO at clean 5V (OBSERVED screenshot / doping mapping blocker UNRESOLVED)
- User screenshot in Sentaurus Visual of `CMP_WU_Copy/n21_des.tdr`, vertical x 0..~0.2um near p-GaN and QWs, `AcceptorConcentration` selected. Entire map uniform blue with SVisual range **0 min, 0 max cm^-3**, no p-GaN acceptors reflected in SDevice output (assuming auto-range and no clamping). This accompanies prior n21 hDensity auto max 1 cm^-3 and 5V anode electron2.884e-5/hole3.696e-27 raw.
- **New confirmed physical blocker:** simulator does not represent any p-acceptor in `AcceptorConcentration` field of saved clean 5V TDR. Root cause UNRESOLVED; do NOT assume that Mg source concentration missing from SDE mesh solely from output. Candidate SDE writes `MagnesiumActiveConcentration` in pGaN at nominal2e19; SDevice incomplete ionization and installed `datexcodes.txt` dopant mapping must be differentiated.
- External source corroboration: Sentaurus Mesh training https://ghzphy.github.io/Sentaurus_Training/smesh/smesh_04.html explains active dopant naming and resulting net concentration; Sentaurus Device III-N training https://ghzphy.github.io/Sentaurus_Training/sd/sd_16.html explicitly shows Mg acceptor `datexcodes.txt` material mapping and incomplete-ionization species; Synopsys TCAD News Spring2013 describes dopant declaration through `datexcodes.txt`.
- **NEXT READ-ONLY GATE:** open `CMP_WU_Copy/n1_msh.tdr` (original SDE mesh, NOT n21_des.tdr), inspect `MagnesiumActiveConcentration` in top pGaN and SVisual min/max. If absent/zero, inspect actual `pp1_dvs.cmd` SDE profile placement/species; if present2e19, inspect `datexcodes.txt` acceptor mapping GaN/active species and `pp21_des.par` incomplete-ionization. Also compare donor/nSi and net `DopingConcentration` if needed. No code edits/trap ON or new run before gate.
- No school new run or file edits in this observation; preserve existing 5V TDR and I–V as numerically valid but **not** physically functioning LED baseline.

## 2026-11-03 22:02:35 KST — Wu2023PHY CMP_WU_Copy clean n21 5V SDevice FINISHED (OBSERVED USER LOG; physical LED not validated)
- USER-PROVIDED school `/user/semi/semi437/tmp/myproject/CMP_WU_Copy/n21_des.log` final tail: Quasistationary t=0.982621 -> 1.000000, final anode=5.000E+00 V, cathode=0V. Final Newton Bank/Rose error=2.0186E-01 (<1), `Curve trace finished.`, `Writing plot 'n21_des.tdr' (TDR format) ... done.`, Sentaurus Device simulation finished (Tue Nov 3 22:02:35 2026 KST), wallclock460.97s, CPU460.19s, peak memory765MB; hetero/traps/device licenses returned.
- FINAL terminal raw components: anode electron=+2.884E-05, hole=+3.696E-27, total=+2.884E-05; cathode electron=-2.884E-05, hole=+7.591E-36, total=-2.884E-05. Previous accepted step 4.913V anode I=2.780E-05, hole=2.534E-27. 2D raw current units and `AreaFactor` NOT independently confirmed; do not label as 3D amperes or A/cm².
- Comparison: old Wu10 (distinct pilot physics) 5V NtSide0 raw current 3.025E-29; strong raw current change on new candidate, but models, species, polarization, par, traps and transport all changed concurrently. **Cannot attribute causal improvement or claim reproduction/Wu physical baseline.** Mark **numerical clean 5V sweep and TDR confirmed**, **physical device calibration UNRESOLVED**.
- Dominant electron terminal current, near-zero hole terminal current at anode/cathode remain a RED FLAG, though terminal current partitions do NOT prove QW hole density=0. Examine saved n21_des.tdr pGaN `AcceptorConcentration`/`hDensity`/hole quasi-Fermi, QW1–4 `eDensity/hDensity`, conduction/valence bands and `RadiativeRecombination`, `SRHRecombination`, `eGapStatesRecombination`. Inspect Mg ionization/material species and electrodes; inspect C/V-I raw normalization before J. Do NOT run NtSide ON or freeze baseline solely on total I. No code change.

## 2026-11-03 — CMP_WU_Copy Wu2023PHY n21 clean sweep reaches 3.713V with finite electron-dominated current (USER LOG OBSERVED, 5V STILL RUNNING)
- User pasted active `/user/semi/semi437/tmp/myproject/CMP_WU_Copy/n21_des.log` tail. Accepted Quasistationary step `t=0.722621 -> 0.742621` (Vstop5 -> anode 3.713E+00 V), Bank/Rose coupled Poisson+electron+hole solved after 3 Newton iterations; final criterion `Error smaller than 1 (1.7198E-01)`. Next step `t=0.742621 -> 0.762621` was IN PROGRESS when log captured (iteration 2 shown). No full 5V completion, TDR, IV/JV, EQE confirmed.
- Direct log at 3.713V: anode electron current `+1.374E-05`, hole `+1.885E-29`, conduction `+1.374E-05` (raw SDevice current units); cathode electron `-1.374E-05`, hole `+2.334E-40`, conduction `-1.374E-05`. Current continuity total terminal signs match. Existing prior Wu10 (DIFFERENT source, PolAct0 etc) clean 5V raw total 3.025E-29. Numerical magnitude increase indicates injection/transport change but cannot be quantified as paper fidelity improvement across differing physics and bias/geometry or verified as functioning LED.
- **Concern:** terminal current overwhelmingly electronic at both contacts and anode hole current essentially zero. Strong diagnostic flag for Mg ionization/species/contact and QW hole transport, but terminal current partitions alone do not establish zero QW hole density or exact causal mechanism.
- **NEXT:** Do not interrupt ongoing run; confirm eventual 5V `Curve trace finished`, final current, TDR saved. Then inspect `pGaN` AcceptorConcentration, `hDensity`, quasi-Fermi, `eDensity`, band edges/field and QW1–4 Radiative/SRH recombination. Preserve output and no parameter/model edits without diagnosis. 2D raw current units and area factor unverified. No new source changes in this turn.

## 2026-11-03 21:45:44 KST — Wu2023PHY CMP_WU_Copy n21 SDevice stopped on MISSING PARAMETER FILE (OBSERVED / CAUSE CONFIRMED)
- User pasted exact `tail -n 100 CMP_WU_Copy/n21_des.log`: mesh successfully read and 33 semiconductor regions / 40006 triangle elements were enumerated, doping grid `n1_msh.tdr` successfully read. Immediately after `Reading parameter file 'pp21_des.par' ...` message `Cannot open parameter file 'pp21_des.par' !` causes SDevice exit. Log grep line808 shows same. **This is first confirmed blocker; not yet a physics/solver convergence problem**.
- Nonfatal Plot alias warnings: SRHRecombination and eAmorphousRecombination/eAmorphousTrappedCharge aliases in old runtime. They are unrelated to this stop.
- Current independent candidate `CMP_BASELINE_3.2.0_WU2023PHY/sdevice_des.cmd` declares `Parameter="@parameter@"`; `sdevice.par` is a separate newly added file. Workbench needs the first SDevice tool's Parameter input to contain the companion par text, set as shared sdevice.par or an individual file per tool so preprocessing generates `pp21_des.par`.
- **Suggested SWB fix (NOT executed):** select first SDevice tool icon -> Tool > Edit Input > Parameter (or right click icon -> Edit Input -> Parameter), choose empty/create file if needed, paste committed `sdevice.par` contents, save; confirm SDevice Tool Properties Common File vs Individual File as appropriate (two SDevice columns); verify `sdevice.par` and new `pp21_des.par` exist when preprocessing; then rerun failed SDevice only, not SDE. Further syntax/material/physics issues may still appear after this blocker; do not say fixed until new run.
- **Additional mesh caution:** reported min-angle 0.03724225° and worst quality ratio ~769; non-Delaunay elements0. Mesh generated/loaded but quality warrants later convergence validation, not the cause of missing par.
- Wu old baseline and current GitHub source remain unchanged. NO 5V result from Wu Copy has been observed.

## 2026-11-03 — Wu2023PHY first school run attempted at Vstop=5, ERROR REPORTED
- USER: directly launched new Wu physics candidate with Vstop=5, skipping separate 0.1V run; then reported screenshot error. Exact school node/log and PP/parameter substitution not verified. Status **BLOCKED/UNRESOLVED**, not a successful run.
- Old Wu10 n21/n25 5V outputs and GitHub candidate source unchanged. No new verified current or solver conclusion.
- NEXT: read failing node text log before any code fix, identify first error and compare PP/par to committed source.

## 2026-11-03 — Wu2023 physics-first source candidate 3.2.0 created, NOT VALIDATED
- **Code available:** `CMP/tcad/candidates/CMP_BASELINE_3.2.0_WU2023PHY/` (SDE, SDevice, sdevice.par, SVisual, README); parent 3.0.0 and school runs untouched.
- **Change:** Wu 2023 reported Mg nominal2e19 as pGaN nominal substitutional assumption, Mg IncompleteIonization ON with preliminary par E0=0.15, full polarization and assumed c-axis orientation; field-dependence PooleFrenkel and Thermionic as *additional unverified modeling choices*; nSi explicit species. Exact Wu field trapping implementation, contacts, pGaN thickness, EBL, ionization calibration unresolved.
- **Validation:** JS/static source check only, no Sentaurus preprocess, no school SDE/SDevice or new 5V results; scientific baseline still HOLD. Old n21/n25 raw currents 3.025e-29/5.810e-19 persist only as prior results.
- **Next:** separate SWB import; build SDE, confirm actual donor/acceptor species, preprocess par+SDevice, clean Nt0 low-bias and controlled higher bias, inspect QW carriers; THEN ON, no premature baseline freeze.

## 2026-11-03 — CORRECTION: Wu (2023) paper-only baseline implementation (user confirmed, source checked)
- **Source of truth:** Zhuang Wu et al. (2023), DOI 10.1016/j.micrna.2023.207542. Previous incorrect-paper-based EBL/axisymmetric/alloy redesign direction is withdrawn and must not guide this Wu baseline.
- **2023 paper excerpt VERIFIED:** 10um width; nGaN 3.9um Si5e18; 4x In0.08 GaN MQWs 3nm well/8nm barrier; pGaN Mg2e19 chemical; 5nm sidewall acceptor traps. Physics expressly includes piezoelectric polarization, Mg incomplete ionization, field-related trapping and radiative/SRH/Auger.
- **CURRENT Wu10 mismatches:** PolAct=0; incomplete ionization missing; pGaN MgActive3e17 pilot; unknown EBL presence vs current tEBL=0; electrode geometry/material params/trap kinetics unverified. Preserve 5V n21/n25 logs; both finished, LED injection physically unverified. No new code or solver run.
- **NEXT:** verify Wu2023 Fig1 for EBL before changing tEBL. Read-only inspect saved n21/n25 TDR doping, e/h density, bands and PP/material mapping; then one-code-method-at-a-time independent new candidate with justified polarization and Mg ionization.

## 2026-11-03 21:00:31 KST — CMP_WU OFF+ON 5V both actual solver logs verified (OBSERVED)
- **Direct school runtime evidence:** user pasted `n21_des.log` tail for Wu10 clean `NtSide=0, PolAct=0, Vstop=5`. At `5.000E+00 V` anode electron `2.596E-29`, hole `4.286E-30`, total `3.025E-29` (log raw current units), cathode total `-3.025E-29`. Final solver `Error smaller than 1` (1.1212E-12), `Curve trace finished`, `n21_des.tdr` written, simulation finished Tue Nov 3 21:00:31 KST, wallclock 56.91 s, CPU 56.80 s, peak 638 MB. SDevice licenses returned.
- **Matched-V comparison with prior directly verified n25 Trap ON (1e18):** 5V ON anode total `5.810E-19` (electron `1.722E-29`, hole `5.810E-19`), cathode `-5.810E-19`, finished 20:58:41 KST, wallclock 361.62s, peak 640MB. Conditional same-voltage I_ON/I_OFF ≈ `1.921E+10`, but both tiny currents and OFF numerical floor make this **not interpretable as calibrated sidewall LED performance**. Hole component ON/OFF ≈`1.356E+11`, electron ON is ~0.66× OFF. Terminal composition alone doesn't prove QW carrier absence.
- **Status:** BOTH 0→5V forward `PolAct=0` Wu10 SDevice numerical sweeps confirmed complete; earlier SVisual1 both plotted. NOT a physically verified LED baseline, matched-current sidewall reduction, IQE, or Wu replication. Known potential injection/model issue (pilot Mg/EBL/contact, PolAct0), and 2D current A/um, AreaFactor/width normalization still conditional.
- **NEXT:** preserve both `n21_des.tdr` and `n25_des.tdr`. Inspect **same 5V data** in SVisual for `eDensity`/`hDensity`, `ConductionBandEnergy`/`ValenceBandEnergy` through p-GaN → MQWs → n-GaN, and spatial QW `RadiativeRecombination` / `SRHRecombination` / `eGapStatesRecombination`; inspect near-zero-V ON spike separately from `.plt`. Do not run more Vstop or modify physics before diagnosing existing output. Check raw 2D unit & AreaFactor before publishing any J.
- **No school SWB/deck changes** occurred in this ChatGPT turn; evidence is the user's exact pasted logs.

## 2026-11-03 20:58:41 KST — CMP_WU n25 NtSide=1e18 5V solver completed (OBSERVED log)
- User pasted actual school `/user/semi/semi437/tmp/myproject/CMP_WU/n25_des.log` tail. Final anode 5.000E+00 V, electron 1.722E-29, hole 5.810E-19, total 5.810E-19 (SDevice raw units); cathode total -5.810E-19. Thus terminal current is hole-dominated (hole/electron ≈3.37e10), but this does NOT independently prove absence of MQW electrons.
- Final Newton solve converged (error 6.1829E-02 < 1), `Curve trace finished`, `Writing plot 'n25_des.tdr' ... done`, simulation finished 2026-11-03 20:58:41 KST; wallclock 361.62s, CPU 149.23s, peak memory 640 MB. `sdevice`, `sdevice-traps`, `sdevice-hetero` checked in. **Confirmed 5V numerical completion for ON only**, not a working microLED/Wu physical reference.
- Wu10 `PolAct=0` pilot with provisional Mg active, EBL absence, simplified contacts, trap defaults; raw current extremely low. 10um width-normalized J would be 5.810e-12 A/cm² **only if** 2D current is A/um and AreaFactor=1. No physically validated injection, current mapping, QW radiative output or IQE.
- Next: read `n21_des.log` final 35 lines (NtSide0 clean 5V expected, verify mapping), then examine saved `n25_des.tdr` e/hDensity and bands/QW carrier injection and PLT zero-V spike; do not change decks based solely on current.

## 2026-11-03 ~21:48 KST — CMP_WU Trap ON NtSide1e18 Vstop5V SVisual curve shown; current remains tiny (OBSERVED / RUN LOG PENDING)
- User screenshot of Sentaurus Visual T-2022.03 in `/user/semi/semi437/tmp/myproject/CMP_WU` displays dataset `BaselineData_26` with legend `NtSide=1e18`. Two curves extend to 5.0 V: I–V left ~`5.8e-19` A/um (screen label 'assumed') and J–V right ~`5.8e-12` A/cm² (screen label 'Width-normalized |J| [A/cm2] (assumed)'). These are **visual graph estimates**, not exact PLT or final solver values; user's statement "다 돌아갔다" refers to shown visualization. Previous SWB screenshot showed n25 SDevice running; n26 dataset likely corresponding SVisual, but verify actual node mapping/log before asserting final solver finish.
- Current plot J/I ≈`1e7`, consistent with **10um** normalization `1e8/10` and previous code fix; this confirms apparent postprocess scaling, NOT that SDevice 2D raw current is independently verified as A/um or real 3D pixel current density.
- Red curve has a narrow anomalous bump near low V (<0.3V), previously visible at 0.1V NtSide1e18. Cause unverified; inspect first points in `n25_des.plt` and log. At 5 V, current still **extremely small**; no convincing LED turn-on, QW emission or physics-calibrated baseline established. `PolAct=0`, trial Mg/contacts/traps/EBL persist.
- **NEXT single diagnostic:** user run `tail -n 45 /user/semi/semi437/tmp/myproject/CMP_WU/n25_des.log` to confirm actual 5V solver finish, terminal current and warnings. If run complete, inspect ON raw PLT points near 0V; compare NtSide0 5V only when its solver result exists and note matched-current physical comparison requirement. Do not rerun/rewrite solver solely based on visualization; 4um CMP/Kou/Lee baseline not touched.
- No school code modified in this turn. Preserve all results and distinguish visual success from physically functioning diode.

## 2026-11-03 ~21:46 KST — CMP_WU Vstop=5V higher-bias runs launched, n25 in progress (OBSERVED screenshot)
- **User decision:** After successful `Vstop=0.1` Wu10 smoke, set up `Vstop=5` runs; if numerical advance becomes excessively slow, evaluate reducing test stop to `4V` or `3V` **only after inspecting the latest converged log**. No time estimate or unverified pass/fail threshold adopted.
- **User-provided school SWB screenshot OBSERVED:** `/user/semi/semi437/tmp/myproject/CMP_WU` has six rows with `NtSide=0,1e18,1e17`, `PolAct=0`, each with `Vstop=0.1` and `5` experiments configured. `Node n25 Output` visible during `Vstop=5` run, actual Quasistationary pseudo-time `t=0.203799→0.223799`, last printed anode `1.019E+00 V` and current `5.602E−21` raw, cathode negative counterpart. Newton at this stage reports `Error smaller than 1.2238E−01` and continues to next step. **No 3V/4V/5V pass, measured LED turn-on, solver termination or IQE result observed.** The node-to-NtSide binding should be checked in PP if needed; do not infer node n25 condition from screenshot alone.
- **Guidance:** Preserve ongoing run if voltage/accepted pseudo-time advances and solver converges. If stalled, check `n25_des.log` last accepted anode voltage, timestep, cutback/Newton messages and stop reason before aborting. Changing Vstop and running a new SWB split is generally a fresh Quasistationary solve; it does not by itself resume from an existing 5V trace. Avoid concurrent multiple 5V jobs if licence/CPU limited.
- **Known limitations unchanged:** `PolAct=0` numerical smoke setting, pMg/EBL/contact and 2D J normalization not physically validated; Wu10 SVisual1 correction proposed but not confirmed on school server. Existing 4um baseline and Kou candidates untouched. No school source code changed by ChatGPT.

## 2026-11-03 — Wu10 SVisual1 4um→10um correction, SDE/SDevice1 independent static audit (PROPOSED FIX)
- **User request:** deliver corrected SVisual1 specifically for the Wu 10um candidate and verify preceding SDE/SDevice1 source. Avoid mixing with older CMP4um transfer ZIP, which contains a different epistack.
- **Code actually COMMITTED:** `CMP/tcad/candidates/CMP_BASELINE_3.0.0_WU10FULL/svisual1_iv.tcl` (new, commit `a504f60`), SVisual1 v1.1 with `Wmesa=10.0` instead of old `4.0`, unique Wu10 IV/JV/CSV names and source voltage/current preserved (including 0 V anomaly). This corrects geometric normalization **conditional on** raw 2D `A/um`, `AreaFactor=1`: J=abs(I)*1e8/10, 0.4× old displayed 4um-normalized J. Material SDE/SDevice source unchanged. Tcl basic syntax and derived data validated in local **mock** T-2022.03 visual-command simulation, NOT actual Sentaurus new-code execution.
- **SDE source static audit OBSERVED:** candidate `sde_dvs.cmd` has Full 2D width10um; both sidewall damage bands 0.005um; 4×In0.08GaN QWs 0.003um and 5×GaN QB0.008um; nGaN3.9um; total stack 4.072um (includes pGaN0.12um). No EBL (tEBL=0); p Mg active3e17, background1e15, full-width top/bottom Ohmic contact are pilot choices, NOT paper-faithful verified. Source partitions intended 36 regions. Full 2D stripe is NOT 10×10um2 square.
- **SDevice1 source audit + runtime OBSERVED:** `DefaultParametersFromFile` global Physics is present (committed prior `066bbc3`, also user confirmed in school pp2). Fermi, recombination SRH/Radiative/Auger, mobility, PolAct parameterization and 24 assumed acceptor trap regions correspond to SDE region labels. User's actual `CMP_WU/n2_des.log` for NtSide0 PolAct0 Vstop0.1 reached `0.100 V`, `+8.387e-31` raw anode / `-8.387e-31` cathode, `Curve trace finished`, `n2_des.tdr` saved, normal exit Tue Nov 3 20:30:09 KST. School ON NtSide1e18 SVISUAL plot screenshot exists, ON solver log not separately audited; abnormal near-0V spike UNRESOLVED.
- **No physical Baseline freeze:** PolAct0 and omitted Mg incomplete-ionization were pilot numerical smoke assumptions; actual active/free-hole concentrations, EBL/contact physics, trap values, quantum transport, mesh/allele/doping map, polarization, current units/AreaFactor, high-V injection, radiative/SRH and matched-current trap loss unvalidated.
- **NEXT:** Paste/run new Wu10 SVisual1 Tcl only using saved SDevice PLTs, check axes/CSV and near-0V PLT points. Separately confirm ON SDevice finish and dimensional current unit, then plan voltage extension cautiously. Do NOT rerun SDE/SDevice to correct plotting width, and do not alter CMP4um/Kou/Lee model.

## 2026-11-03 ~21:30 KST — CMP_WU NtSide1e18 SVisual1 low-bias plot visible (OBSERVED screenshot / solver log pending)
- User provided school Sentaurus Visual T-2022.03 screenshot from `CMP_WU`: dataset `BaselineData 12`, red legends `NtSide=1e18`, 0–0.1 V I–V and J–V plots. This is a real **SVisual plotted result** for Trap ON; school SDevice log for this branch **not yet provided**, so do not report confirmed solver completion/time or physical accuracy.
- Screenshot approximate at 0.1V: I ≈ `4e-22` A/um as labeled; J ≈ `1e-14` A/cm² as labeled. Prior clean `NtSide=0` branch reached 0.1V with logged total anode current `8.387e-31` raw. These are extremely small 0.1V currents; higher ON current is NOT evidence of improved LED performance or calibrated sidewall damage response.
- **Visual anomaly UNRESOLVED**: near 0 V, an apparent sharp red vertical spike reaching ~`6.5e-22` A/um and `1.6e-14` A/cm² before returning toward 0. Potential initial/bias duplicate point or trap-related numerical behavior; do not assert root cause without PLT and n*_des.log. Check exact voltage/current pairs near start, solver progress.
- **Known postprocessing mismatch STILL OPEN**: screenshot J/I≈`2.5e7`, corresponding to previously pasted `Wmesa=4` while Wu10 mesa is `10um`. With verified raw 2D current A/um and AreaFactor=1, change only Wu SVisual code to `Wmesa=10.0`, then displayed J rescales to ×0.4. 2D units still require verification. Leave protected CMP4/Kou/Lee project inputs unchanged.
- **Next:** inspect corresponding Trap-ON `n*_des.log` tail for 0.1 V finish and warnings; inspect initial points in `n*_des.plt`; correct Wu SVisual1 width and replot (no SDevice rerun necessary); do not advance to physical baseline claim on 0.1V plots alone. No school code was changed by ChatGPT in this event.

## 2026-11-03 — CMP_WU node n2 0.1V clean smoke **confirmed finished** from real log (OBSERVED)
- User pasted `tail -n 35 /user/semi/semi437/tmp/myproject/CMP_WU/n2_des.log`. Terminal end shows last `Computing step from t=0.984303 to t=1`, Newton `|RHS|=8.20e-12 < 1e-10`, anode `1.000E-01 V`, anode electron `7.544E-31`, hole `8.430E-32`, total conduction `+8.387E-31`; cathode total `-8.387E-31` (log raw current units; geometry/2D density normalization still unverified).
- `Curve trace finished.`, `Writing plot 'n2_des.tdr' (TDR format) ... done.`, `Sentaurus Device simulation finished (Date: Tue Nov 3 20:30:09 2026 (KST)).`, licence check-ins for sdevice-hetero, sdevice-traps, sdevice. peak memory **632MB**, wallclock **423.72s** (~7m03s), CPU **41.39s**. No UNDEFINED models reported in last part; low-bias 0.1V task finished. Prior screenshot SVISUAL 1 plotted IV/JV up to 0.1V.
- **Status:** Wu10 candidate `NtSide=0, PolAct=0, Vstop=0.1` SDevice solver + SVisual1 smoke **CONFIRMED finish** (not just plot); **NOT** physical LED turn-on/IQE/Wu-model validation. Current ~8.387e-31 is effectively zero; no actual forward injection established. `NtSide=1e18` separate run not confirmed. One successful licence checkout says no enduring guarantee of availability.
- **Open caution:** earlier SVisual1 used `Wmesa=4` while Wu width is 10um, so update *Wu SVISUAL ONLY* to `10.0` and confirm actual SDevice 2D output units/AreaFactor before reporting J. This change does not require SDevice rerun. Preserve CMP4 baseline and Kou/Lee projects.
- **NEXT:** correct Wu10 postprocess width and rerun only SVisual, inspect log output unit conventions; then separate NtSide=1e18 same 0.1V smoke and deliberate bias/injection physics testing. Final baseline not fixed.

## 2026-11-03 ~21:20 KST — CMP_WU NtSide0 0.1V SDevice→SVisual1 plot obtained; Wu10 J normalization mismatch (OBSERVED / PARTIAL PASS)
- **User SWB screenshot OBSERVED:** `/user/semi/semi437/tmp/myproject/CMP_WU`, dataset `BaselineData 6`; SVisual displays I–V/J–V red curve `NtSide=0` extending 0→0.1 V, user confirms SDevice/SVisual1 resumed after licensing wait. Previous `UNDEFINED model` prevented execution; `DefaultParametersFromFile` confirmed in school's `pp2_des.cmd` line22 in preceding terminal. This is a **low-bias procedural smoke pass**, not an independently verified solver finish/log audit or validated forward LED operation.
- **Values visually estimated:** I(0.1V) ≈8.5e−31 A/um; displayed J(0.1V) ≈2.1e−23 A/cm². The displayed J/I scale ≈2.5e7 corresponds to `Wmesa=4um` normalization in earlier chat SVisual1 code, but this Wu10 SDE is **10um** lateral width. Conditional on SDevice current units being A/um, area factor1 and stripe uniformity, use `Wmesa=10.0` → corrected J≈8.5e−24 A/cm² (~0.4× displayed). Actual dimensional units/AreaFactor NOT independently audited; do not report plotted J as calibrated.
- **What is NOT established:** `NtSide=1e18` row completion, high-voltage LED injection, QW1–4 distributions, physical polarization/Mg/trap parameters, matched-current SRH loss, IQE, fully validated Wu replication or final baseline. The plotted current is effectively numerical-zero at 0.1 V and uninformative for turn-on.
- **Changes:** Candidate README status and runtime/normalization note updated in commit `08a0208`; prior GitHub `sdevice_des.cmd` single-line proposed fix commit `066bbc3` remains. No user's school source file automatically changed by GitHub; no server access to edit/validate. Existing CMP4um/Lee/Kou decks untouched.
- **NEXT:** inspect `n2_des.log` terminal finish/target 0.1V; edit *only Wu10 SVisual1* local Tcl `set Wmesa 4.0`→`10.0`, rerun just SVisual, check current units; after status gate compare NtSide0 and 1e18 low-bias smoke then cautious bias/injection checks. Avoid unnecessary SDevice rerun before license availability.

## 2026-11-03 ~21:09 KST — CMP_WU first SDevice runtime: license checkout succeeded, GaN/InGaN UNDEFINED material models (OBSERVED / PROPOSED FIX)
- School screenshot: `/user/semi/semi437/tmp/myproject/CMP_WU/n2_des.out` and `n2_des.err`. SWB NtSide=0, PolAct=0, Vstop=0.1. SDevice log at Tue Nov 3 20:19:12 2026 shows `checked in 1 sdevice-traps license(s)`, `checked in 1 sdevice license(s)`: prior license WAIT no longer blocks this **one execution** (other users/host not verified).
- Runtime blocker (OBSERVED): `Region "Clean_pGaN" (Material "GaN"): UNDEFINED model "Bandgap", "eDOSMass", "hDOSMass", "Scharfetter", "Auger", "RadiativeRecombination", "ConstantMobility", "DopingDependence"`; similar across Dmg GaN/InGaN. SDevice stops before electrical validation. No successful 0.1V/I-V result.
- GitHub Wu10 pilot `CMP/tcad/candidates/CMP_BASELINE_3.0.0_WU10FULL/sdevice_des.cmd` previously omitted `DefaultParametersFromFile` and a local `.par` override. Minimal **PROPOSED**, not yet server-tested patch adds global `Physics { DefaultParametersFromFile ... }`; commit `066bbc3`. Do not disable `CheckUndefinedModels`, do not fabricate GaN numbers, no SDE or other baseline changes.
- NEXT: user applies one-line patch to school's SDevice command (GitHub change is NOT automatically deployed), inspect installed MaterialDB GaN.par/InGaN.par, preprocess and rerun same clean low-bias smoke. If undefined persists, read first material parameter warnings, exact `pp2_des.cmd` and MaterialDB resolution before any physics change. Kou candidates/Lee project untouched.

## 2026-11-03 — JuSubin Kou paper-size correction / 20um 3D SDE candidate (CODE COMMITTED / NOT RUN)
- Previous `CMP_BASELINE_3.1.0_KOU4FULL` using CMP4um/5nm is NOT Kou-paper geometry; leave files unchanged for separate CMP4 target only. Paper actually simulates 20,60,100um square and 4um sidewall damaged ring; smallest clean core =12×12/20×20=36%.
- New original source `CMP/tcad/candidates/CMP_BASELINE_4.0.0_KOU20FULL3D/sde_dvs.cmd` + README: 3D Full square, 4um border, 4nm? **CORRECT QW=3nm** ×4 In0.15GaN, 22nm QB, EBL26nm pAl0.15, pGaN120nm, p+20nm, nGaN4um Si5e18. 5QB assumed; total depth4.288um. 117 cuboids. Code-only, no SDE mesh, simulator or solver output.
- UNRESOLVED paper reproduction: pPlus Mg input1e19 is PILOT; p-layers specified as hole 3e17 (not Mg chemical); top/bottom full Ohmic pilot not paper 4um p-contact; quantum physics/traps absent and old Kou4 SDevice incompatible.
- NEXT JuSubin: new SWB Kou20 SDE-only preprocess & mesh, region/contact and 3D resource audit; compatible SDevice only after gate.

## 2026-11-03 — 주수빈 Kou4 SDevice pilot code added (CODE COMMITTED, NOT RUN)
- `CMP/tcad/candidates/CMP_BASELINE_3.1.0_KOU4FULL/sdevice_des.cmd` added; matching Full2D SDE region names with SWB `NtSide`, `PolAct`, `Vstop`. One SDevice can run separate clean and damaged parameter splits; no SDevice2/SVisual2 required for first smoke.
- Initial proposed syntax/solver smoke AFTER SDE mesh pass: NtSide=0, PolAct=0, Vstop=0.1. Not an LED operating-point or physics validation.
- Uses provisional CMP volumetric 5nm trap-host regions and inherited pilot physics; Kou original surface recombination formulation NOT reproduced. EBL/pGaN/contacts/Mg/MaterialDB and current normalization remain blockers. No server run or parser verification.
- NEXT: SDE preprocess/mesh audit, then SDevice clean smoke log and effective PP inspection. Do not claim baseline freeze.

## 2026-11-03 ~20:46 KST — 주수빈: Kou4 Full2D 독립 SDE 신규 후보 생성 (PROPOSED, NOT RUN)
- 사용자 결정: Wu와 Kou의 두 후보를 독립 제작/실행하고 검증 결과로 최종 Baseline 선택. 본 방은 Kou 전용. 별도 Wu 후보는 그대로 유지.
- 새 GitHub 코드: `CMP/tcad/candidates/CMP_BASELINE_3.1.0_KOU4FULL/sde_dvs.cmd`, `README.md`. CMP가 기존에 Kou 기반으로 기록한 4µm Full2D, In0.15 QW 4×3nm, QB 5×22nm, nGaN 4µm, 좌우 5nm Dmg geometry. 이전 shelf 포함 원본을 그대로 복제하지 않은 새 독립 구조 후보.
- 미검증/임시: pGaN0.12µm, EBL OFF, active Mg3e17, n donor5e18, background1e15, full Ohmic contacts 및 damage strips는 발표 논문의 완전 복제 아님. Surface SRH physics, SDevice/PAR 미작성, SDE 미실행; Kou의 원 논문 실제 소자 폭과 CMP 4µm 대표 크기를 혼동하지 말 것.
- 비교 방법: 각 후보 SDE/mesh/solver → QW1–4 distribution/transport → 동일 J에서 Clean/Trap-on radiative loss 검증. 10µm Wu와4µm Kou 결과를 그대로 '논문 우열'로 비교하지 않고 공통 4µm scaling 등 형평성 평가 필요.
- **NEXT 주수빈:** 서버 SWB 새 프로젝트 이름 중복 확인→Kou SDE 단독 preprocess/mesh 빌드→log, pp1, mesh/contacts/QW/5nm geometry 확인→통과 시 SDevice 작성. 실제 학교 서버 실행 증거 없음.

## 2026-11-03 ~17:43 KST — JuSubin Wu 10µm Full2D candidate source COMMITTED, unexecuted and uncalibrated
- **Code OBSERVED on GitHub:** `CMP/tcad/candidates/CMP_BASELINE_3.0.0_WU10FULL/sde_dvs.cmd`, `sdevice_des.cmd`, `README.md` created following explicit JuSubin request. Original, separate candidate. SDE nominal Full10µm, dual5nm local damaged regions, In0.08 4×3nm QW, 5×8nm QB, nGaN3.9µm; regionwise trap ON/OFF and separate numerical polarization/voltage settings in SDevice.
- **NOT RUN / NOT A WU REPRODUCTION:** pGaN thickness0.120µm, active Mg3e17, no EBL, full-width simplified contacts, pilot trap EtEv+0.75/Nt1e18/σ1e−15, initial PolAct0 and disabled incomplete-ionization are transparent **numerical placeholders**, not sourced Wu full device. Wu paper reports Mg chemical2e19, NOT pilot free Mg. MaterialDB compatibility, SDE Scheme parse, SDevice run, mesh and physical QW transport untested. Static bracket/region checks passed only.
- **Blocked:** original Wu detailed contacts/EBL/pGaN/Trap model, T-2022.03 equivalent mobility/recombination/strain and 2D current conventions; old V2.1 QW4 physical anomaly remains independent. JuSubin NEXT: verify SDE-only on school server and report actual input/log/mesh before any SDevice long run. Lee original project state remains B/FREEZE HOLD and POL0 comparison read-only gate, preserved unchanged.

## 2026-11-03 — Claude independent PolAct=0 review recommends provisional Baseline B / Project A CONDITIONAL GO (USER-FORWARDED CLAUDE DECISION; NO NEW RUN)
- **Source/provenance:** 이택규가 2026-11-03 Claude 독립 검토 문장을 전달. Claude는 main `817fa2d` (11/03 10:08 KST) 및 Issue #7 최신까지 읽었다고 보고했으나 GitHub push 권한 거부로 직접 기록하지 못했다고 함. 이 문장은 **Claude 해석/권고**이며 학교 서버에서 새 실행·코드 수정 없음. 원문은 `CMP/members/LeeTaekGyu/TIMELINE.md` 2026-11-03 항목에 그대로 보존.
- **OBSERVED prior run, NOT new:** 보호 복사 `CMP_BASELINE_2.1.0_POL0NOSHELF`, pp n2/n6 `PolAct=0`/`Iterations=12`, 3.6V PLT; PolAct0.5 대비 I 131.8×/492.6×, PolAct0에서도 QW4 share OFF 99.88898644%, ON 99.96413545%. 단, 전체 코드 수동 복붙으로 원본 대비 실제 PP/PAR/mesh 단일변수 일치 검증 없음.
- **Claude's CONDITIONAL INTERPRETATION (NOT CONFIRMED):** 분극은 주입/Vf 민감도에는 주요하지만 QW4 집중의 유일 필요조건이라는 H1은 약화; 고전 DD가 3nm QW 첫 우물 포획을 과장한다는 H2는 미검증 가설이며 ΔEc≈0.41eV 수치의 런타임 검증 근거는 별도 확인 필요. `J≈240/227 A/cm²`는 이전 2D 폭 정규화 가정에 따른 환산값이지 검증된 4×4um 사각 픽셀 실측 J 아님.
- **RECOMMENDATION ONLY:** Claude는 선택지 B, `PolAct=0.5` 물리 기준을 확정하지 않은 **임시 Baseline**, Project A `CONDITIONAL GO` 제안. 지금 허용 가능한 작업은 Project A 덱 준비; 물리적 해석/보고/Project A 효과 주장에는 (1) read-only 덱/mesh diff 유효성 게이트, (2) 같은 전류에서 Trap 효과 방향 동일 & 제안 ±25% 이내 여부, (3) QW4 집중/고전 모델 한계 명시 필요. ±25%는 검증된 물리 상수가 아닌 Claude 제안 작업 기준. 사용자/팀이 최종 채택했다고 확정하지 말 것.
- **NEXT single action (READ ONLY):** 두 프로젝트 간 메시 md5, `pp1_dvs.cmd` diff, `pp2/pp6_des.par` diff, `pp2/pp6_des.cmd` diff `-w -B`로 실제 단일변수 시험 유효성을 확인. 그 뒤(게이트 통과 시) PLT 전체 공통 전류 범위를 확인하여 `polact_compare.py` 같은전류 IQE_sim/Trap loss(정의 명시) 및 QW 분포를 계산. 같은 전압 Trap loss 3.3% vs ~34%를 같은 전류의 차이로 오독 금지.
- **Baseline physical verdict:** 기존 B/FREEZE HOLD 유지; Project B 별도 판정; 이후 H2 band-offset 단일변수 실험은 사용자 사전 승인 필요.

## 2026-11-03 — PolAct=0 both PLTs parsed: QW4 still >99.88% while current rises strongly (OBSERVED + DERIVED)
- **작업자:** 이택규. **Source:** user pasted real Bash/Python DF-ISE `n2_des.plt`/`n6_des.plt` final-row extraction in `/user/semi/semi437/CMP_BASELINE_2.1.0_POL0NOSHELF` (2026-11-03, pp previously verified `activation=0`, global Iterations12, both runs finished). Final `anode OuterVoltage=3.600000 V` for both.
- **OBSERVED PolAct=0, Trap OFF n2:** native anode current `4.80713937e-06`; total QW integrated radiative rates: QW1 `7.53686944e18`, QW2 `4.48979847e20`, QW3 `1.98055890e22`, QW4 `1.82316579e25`; QW4 fraction `99.88898644%`.
- **OBSERVED PolAct=0, Trap ON n6:** native anode current `4.54183989e-06`; rates: QW1 `4.28900936e17`, QW2 `5.25004116e19`, QW3 `5.92590845e21`, QW4 `1.66646275e25`; QW4 fraction `99.96413545%`.
- **OLD OBSERVED reference:** original PolAct=0.5 3.6V n2 current `3.64728524885323e-08`, QW4 share `99.96877481383976%`; n6 current `9.21970771341943e-09`, share `99.99294273758203%` (prior 2026-10-31 PLT audit).
- **DERIVED at same voltage, NOT matched current:** change QW4 share n2 `-0.07978837384 percentage points`, n6 `-0.02880728758 pp`; current ratios n2 `131.8004774×`, n6 `492.6229802×`. Formula QW4 share = 100×QW4 Rad / sum(QW1..QW4 Rad). PolAct=0 changes total transport/current dramatically yet QW4 radiative localization remains >99.88%: simple 'polarization-only' cause is **not supported** as sole explanation. NOT proof of classical-DD capture as root cause, since local QW1 JnX/J and matched-current distribution not yet assessed.
- **INTERPRETATION LIMITS:** `strain activation=0` is global (including EBL) and not a physical baseline. Old/new are same-V, very different-I; raw 2D current not independently calibrated as square-pixel A/cm². QW4 fraction ≠ IQE. Need fresh shelfless geometry, SDE/par/mesh, source/PP diff except polarization verified before claiming a strict one-variable sensitivity. Physical Baseline B/FREEZE HOLD; no device code changed.
- **NEXT priority:** using existing PLT histories, compare QW shares and IQE_sim proxy at **matched anode current** where interpolation overlap exists, plus verify geometry/input provenance. If no current overlap, state cannot compare. No further blind re-runs.

## 2026-11-03 — POL0NOSHELF n2/n6 both finished; PolAct=0, global Iterations=12 confirmed (OBSERVED)
- **Worker:** 이택규, school-server output in `/user/semi/semi437/CMP_BASELINE_2.1.0_POL0NOSHELF`. `n2_des.log` tail shows `Sentaurus Device simulation finished (Tue Nov 3 01:52:08 2026 KST)` and `Good Bye!`. n2 wallclock=9809.91s (2h43m29s), peak memory=2.41GB. Prior user output confirmed n6 `Curve trace finished`, `Sentaurus Device simulation finished (Tue Nov 3 04:38:53 2026 KST)` and `Good Bye!`. Both `n2_des.plt` and `n6_des.plt` exist.
- **Effective input OBSERVED:** `pp2_des.cmd:22` and `pp6_des.cmd:22` `Piezoelectric_Polarization(strain activation=0)`. Both lines 175 `Iterations=12`, independent initial Coupled scopes lines 182 (`Iterations=200`) and 183 (`Iterations=100`) unchanged. This resolves previous n2-finished and effective-PolAct uncertainties.
- **Remaining verification:** successful termination ≠ proven 3.6V bias achieved or physical model validity. Fresh mesh `Wshelf=0` and original-vs-copy source/PP equivalence except activation unverified; no new QW-specific Rad integrals or same-current IQE_sim. Comparing `PolAct=0.5` old QW4 shares n2 99.9687748%, n6 99.9929427% to PolAct=0 new values is next. Global PolAct test also affects EBL (not pure MQW polarization). Physical Baseline B / FREEZE HOLD.
- **NEXT:** read-only `grep`/PLT parse confirm actual final anode voltage/current and QW1–4 Rad per n2/n6, then compare QW4 fractions at same terminal current where possible; never label QW4 fraction itself as IQE. Avoid changing original source.

## 2026-11-03 — PolAct=0 POL0NOSHELF n6 finished; n2 output exists (OBSERVED terminal, NOT YET VALIDATED n2)
- 작업자: 이택규 / AI: ChatGPT. 학교 서버의 실제 디렉터리 `/user/semi/semi437/CMP_BASELINE_2.1.0_POL0NOSHELF`를 `find`로 확인한 뒤 해당 디렉터리에서 출력 확인.
- **OBSERVED:** `n2_des.log` 338K (2026-11-03 01:52), `n2_des.plt` 293K (01:52); `n6_des.log` 340K (04:38), `n6_des.plt` 293K (04:38), 모두 실제 `ls -lh`에 존재. `n6_des.log`는 `Curve trace finished.`, `Sentaurus Device simulation finished (Date: Tue Nov 3 04:38:53 2026 KST)`, `Good Bye!` 출력으로 solver 정상 종료 직접 확인.
- **UNRESOLVED:** `grep ... | tail -25`는 n6 최후 부분만 보여 `n2`의 정상 종료를 입증하지 않음. 두 노드 최종 전압 3.6V/전류/재결합 및 실제 pp `activation=0`, `Iterations=12`, 메시 `Wshelf=0`, 원본과 단일변수 일치 모두 검증 전. n6 완료는 물리적 타당성 검증 완료가 아님.
- **NEXT READ ONLY:** `tail -n 12 n2_des.log; tail -n 12 n6_des.log; grep -nE 'Piezoelectric_Polarization|Iterations[[:space:]]*=' pp2_des.cmd pp6_des.cmd` 확인. 이후 원본 PolAct=0.5와 비교해 QW1–4 Rad share, 단자 전류 및 가능한 동일 전류 재결합 비율 평가. Common Baseline physical B/FREEZE HOLD; 서버 원본 소자 무변경.

## 2026-11-02 — Lee interwell QF windows audited; end repetitive read-only loop (OBSERVED + PROPOSED WORKFLOW CHANGE; NO RUN)
- OBSERVED user-read-only n2 3.6V qw4_36_depth.csv at Y=1um, hand-selected X windows: B1 x=(0.191,0.213) um N=44 ΔeQF=+0.0109032700 eV max(Ec-eQF)=0.61493831 eV; B2 x=(0.216,0.238) um N=47 ΔeQF=+0.25042766 eV max=0.594776913 eV; B3 x=(0.241,0.263) um N=43 ΔeQF=+0.0099175800 eV max=0.5580799700 eV. The spans are broad user-selected ranges, not yet verified as strictly barrier-only region boundaries; quoted end-to-end eQF difference is not independently a thermionic transport barrier nor proof that B2 causes QW4 dominance. No new solver run.
- Research workflow decision: too many redundant CSV/material grep audits were performed. Confirmed n2/n6 QW4 extreme radiative concentration, local electron-continuity numerical closure, n/p localization, same pointwise Radiative/(n*p) at QW1 and QW4 centers. Fundamental driver of n/p focusing remains UNRESOLVED; Baseline B physical FREEZE HOLD. Shift to concise go/no-go root-cause test design, not continued incremental read-only command requests. Proposed protected copy only after Lee explicitly authorizes: keep mesh, contact, trap-off settings and other parameters fixed, compare polarization interface activation 0.5 vs 0, subject to exact installed T-2022.03 model semantics and runtime sourcing checks. This is PROPOSED, NOT RUN, not a baseline edit or proven mechanism.
- NEXT: stop for now. On continuation present one minimal decisive controlled-test protocol and decision criteria for authorisation, or state risks of advancing Project A on provisional baseline; no automatic SDevice run or source edits.

## 2026-11-02 — Lee QW1/QW4 center radiative normalization equality (OBSERVED + DERIVED; NO RUN)
- OBSERVED from Lee school-server user-executed Python read-only existing n2 3.6V Y=1um fine CSV at QW1 X=0.18948437um and QW4 X=0.26459765um: QW1 RadiativeRecombination=3.0583003e20 cm^-3 s^-1 and Radiative/(n*p)=2.000000011528524e-11 cm3/s; QW4 RadiativeRecombination=3.075366e25 cm^-3 s^-1 and Radiative/(n*p)=1.999999930276919e-11 cm3/s. Source is actual pasted output; no fresh TCAD run.
- DERIVED radiative rate ratio QW4/QW1=100558.01256665; previously observed n*p ratio=100558.0166519; ratio of normalized rates=0.999999959374 (relative difference -0.00000406258%). Therefore QW4 vs QW1 center radiative-rate contrast is numerically explained by n*p difference, with no evidence of a QW4-only larger effective radiative coefficient at those two points. Does not establish that model B is globally identical across all wells or explain upstream reason for n,p concentration. QW4 physical cause remains UNRESOLVED, Baseline B FREEZE HOLD; no deck/lib edits.
- NEXT READ ONLY: inspect interwell electron/hole transport and energy-band/quasi-Fermi profiles in archived n2 depth CSV, with emphasis on potential versus actual flux, then decide whether protected-copy one-variable sensitivity merits user approval. Avoid more redundant recombination normalization commands; no new simulation without approval.

## 2026-11-02 — Lee QW1 vs QW4 center carrier and quasi-Fermi comparison (OBSERVED + DERIVED, NO RUN)
- OBSERVED USER SCHOOL TERMINAL (read-only existing n2 3.6V Y=1um fine CSV): QW1 center-nearest X=0.18948437um, n=4.8448286e15 cm^-3, p=3.1562523e15 cm^-3, Ec-eQF=0.22401485eV, hQF-Ev=0.23767840eV, JnX=8.8535045e-05 A/cm2, JpX=1.823539 A/cm2. QW4 center-nearest X=0.26459765um, n=1.0123225e18, p=1.5189656e18, Ec-eQF=0.08558352eV, hQF-Ev=0.07756020eV, JnX=0.96137367 A/cm2, JpX=0.86228261 A/cm2. Earlier repeated identical QW1/QW4 continuity command is duplicate output, not separate run.
- DERIVED ratios QW4/QW1: electron n=208.9490844x; hole p=481.2560770x; n*p=100558.01665x at selected center points; JnX ratio=10858.6794x. Ec-eQF offset is lower by 0.13843133eV and hQF-Ev lower by 0.16011820eV in QW4. Jn/Jtotal at selected center points QW1=0.00485488639%, QW4=52.71682392%; Jn+Jp QW1=1.823627535045 vs QW4=1.82365628 A/cm2. These are local cutline samples and do NOT prove barrier/transport causation, recombination model validity or 2D current conservation.
- NEXT READ ONLY: evaluate B0-B3/QW1-QW4 full 3.6V depth profile and e/h quasi-Fermi discontinuities and barrier-to-well Jn, plus lateral JnY contribution where possible, to distinguish depletion, capture and electron bottleneck. No model change or new run; Baseline B physical FREEZE HOLD, QW4 cause UNRESOLVED.

## 2026-11-02 — Lee QW1 vs QW4 fine cutline continuity comparison (OBSERVED + DERIVED; NO RUN)
- Lee user server read-only Python over n2 3.6V Y=1um existing fine CSV (identical output posted twice, not two runs): QW1 fine N=66, X=0.1800625..0.19995312um, deltaJnX=0.0001961119898955 A/cm2, qIntTotalR=0.0001961108057556653 A/cm2. QW4 fine N=62, X=0.25543749..0.27428126um, deltaJnX=1.8217438432 A/cm2, qIntTotalR=1.8216004716537455 A/cm2. q conversion 1.602176634e-23 C*cm/um used in trapezoidal depth integration. Closure QW1=99.9993961920%, QW4=99.9921299832%; deltaJnX ratio 9289.30375. Data spans differ and include barriers: not QW-only radiative integral nor proof of full 2D continuity or cause of QW4 carrier accumulation.
- NEXT READ ONLY: compare actual center-point QW1 and QW4 n,p, Ec-eQF, hQF-Ev, Jn/Jp and recombination using existing fine CSVs, then assess interwell transport hypothesis. No TCAD solver run, no deck/MaterialDB modifications. Root cause UNRESOLVED; Baseline B physical FREEZE HOLD.

## 2026-11-02 — Lee InN polarization coefficients and conditional InGaN spontaneous interpolation (OBSERVED / CONDITIONAL DERIVED; NO RUN)
- OBSERVED USER SERVER: read-only grep installed T-2022.03 MaterialDB/InN.par found Piezoelectric_Polarization block beginning line525; psp_z=-4.2000e-06 C/cm2 line622, e31=-4.8586e-05 C/cm2 line632, e33=+1.0629e-04 C/cm2 line634, a=3.54 Angstrom line640 and relax=0.1 line641. Previously independently read installed GaN.par piezo block: psp_z=-3.4000e-06, e31=-5.2740e-05, e33=+8.9460e-05 C/cm2, relax=0, a=3.189 Angstrom. InGaN.par header defines x=0 GaN, x=1 InN and describes default linear interpolation for some material-dependent models, with explicit overrides possible.
- DERIVED CONDITIONAL: IF InGaN piezo-model spontaneous-polarization endpoint coefficients inherit linear GaN/InN values, at x=0.15 psp_z=0.85*(-3.4e-6)+0.15*(-4.2e-6)=-3.52e-6 C/cm2. Prior n2 QW1-4 center PE_Polarization-X=+8.2162955e-07 C/cm2 vs hypothetical orientation-flipped spontaneous-only +3.52e-6 gives magnitude difference 2.69837045e-6 C/cm2. This does not prove a specific piezoelectric contribution, runtime parameter origin, interface activation or physical cause; strain and activated polarization model need verification. Previous observed barrier-center Px=+3.4e-06. Do not assume QW4-specific material constants. Baseline B, physical FREEZE HOLD. NO NEW SDEVICE RUN, NO DECK OR LIBRARY EDIT.
- NEXT READ ONLY: inspect installed InN.par polarization block around lines605–645 to identify formula/a0/a and strain model assumptions, then verify effective runtime InGaN polarization coefficients/strain/activation using n2 logs and available parameter sources; avoid new simulation or changing physical baseline without explicit user approval.

## 2026-11-02 — Lee T-2022.03 GaN polarization coefficients confirmed; InGaN still open (OBSERVED, NO NEW RUN)
- OBSERVED USER SERVER grep (read only, no solver run): GaN.par Piezoelectric_Polarization block lines 793–869: formula=1 (793), relax=0.0 (795), psp_z=-3.4000e-06 C/cm^2 (820), e31=-5.2740e-05 C/cm^2 (861), e33=+8.9460e-05 C/cm^2 (863), piezo block a0=3.189 Å and a=3.189 Å (868–869). Distinguish from other GaN.par a0 lines 366/428 outside this block and unrelated model formula 1,1 line530. InGaN.par output only a0(0)=3.5480e-10 m (270), a0(1)=3.1890e-10 m (271), formula=2,2 (356; owning model block NOT established); grep yielded no anchored psp_z/e31/e33/relax assignments for InGaN. This does NOT prove InGaN lacks effective polarization coefficients or that formula=2,2 is polarization formula. AlGaN.par previously observed polar formula=1/relax=0 and psp_z(0)=-3.4e-06 etc.
- DERIVED / LIMITED: archived n2 3.6V GaN barrier center Px=+3.4e-06 C/cm^2 has same magnitude as GaN.par psp_z=-3.4e-06 and sign is compatible with source lattice orientation X=(0,0,-1); this supports but does not independently prove effective runtime coefficient origin or all interface sheet charges. QW1–4 center Px previously matched +8.2162955e-07 and xMoleFraction 0.15, so a QW4-only DIFFERENT BULK polarization coefficient is not supported by center data. Physical QW4 ~99.97% radiative concentration causality remains UNRESOLVED. Baseline verdict B, physical FREEZE HOLD, no source/library edits.
- NEXT READ ONLY: inspect complete InGaN.par context to determine whether Piezoelectric_Polarization block/psp/e31/e33 data actually exist and how InGaN coefficients are inherited/interpolated; suggested grep -nEi -C 2 'Piezoelectric_Polarization|psp_|relax|e31|e33|d31|d33' .../MaterialDB/InGaN.par (no head) and targeted file section context. Only then compare QW center Px and runtime parameter inheritance; do not run source changes or 0.5→0 activation test without approval.

## 2026-10-31 — Lee n2/n6 area factor and actual half-geometry read-only audit (OBSERVED USER SERVER + DERIVED; NO NEW RUN)
- User supplied actual V2.1 server `pp1_dvs.cmd` lines20-68 and contact grep lines151-168. Coordinate helper `P(lat dep z)=(position dep lat z)`, so depth is SDE x and lateral is SDE y. Source `Wm=4.0um` full design; `Xs=Wm/2=2.000um` simulated half; `Wdmg=0.005um` (5nm); `Wedge=0.1um`; `Xe=1.895um` (Clean/Edge), `Xd=1.995um` (Edge/Dmg), `Xend=2.000um` because `Wshelf=0`. `Bspan=0` baseline, `Cath=0` bottom cathode selector. `sdegeo:set-contact` calls target three distinct top anode segments (Clean/Edge/Dmg) and `Cath=0` bottom contact branch; this is source-level mapping, not 4um Full mesh proof.
- Newly supplied `n6_des.log` lines237–238: **anode** and **cathode** both Ohmic `area factor : 1`; earlier user-provided `n2_des.log` lines237–238 identical factors. So both runs have verified runtime **contact AreaFactor=1**, despite no literal matching CMD/PAR AreaFactor assignment. Do NOT silently change physics setting or double old PLT currents.
- Source-backed 2D interpretation: publicly available Sentaurus training/tutorial notes 2D device assumes 1um *out-of-plane width* and displays current in A/um, with AreaFactor modifying width (https://ghzphy.github.io/Sentaurus_Training/sd/sd_3.html section 3.2.1). Actual **T-2022.03 UG not re-opened in this session**; `CMP/references/TCAD_REFERENCE_INDEX.md` documents user-provided official version with CurrentPlot section p166. If native currents follow this convention for this 2D simulation, effective 1um out-of-plane, cross-section area half 2um×1um =2×10^-8cm², so n2 at 3.6V `3.64728524885323e-8/(2e-8)=1.8236426244 A/cm2`; n6 `9.21970771341943e-9/(2e-8)=0.4609853857 A/cm2`. **CONDITIONAL 2D slice J**, NOT measured/calibrated 4um×4um square pixel J, and not a proof of Half/Full current or corner equivalence.
- Preserved older q×1e-12 current budget 99.99904% closure and QW4 shares n2~99.9688%/n6~99.9929%; extreme n-side QW4 localization cause unvalidated. Baseline physical FREEZE HOLD, no code/mesh/device run changes.
- NEXT: read-only inspect actual mesh geometry and boundary labels at y=0, and verify out-of-plane width/current convention with T-2022.03 UG before using physical J in publication. Then compare separate 4um full reference versus 2um half (symmetry, both etched sidewalls/traps, current, recombination), without overwriting original run. QW4 causal transport sensitivity needs explicit Lee approval.

## 2026-10-31 — Lee n2 runtime contact area factor=1 observed (OBSERVED USER LOG, READ ONLY, NO RUN)
- 이택규 학교 서버 `CMP_BASELINE_2.0.0_V2/n2_des.log`에서 `grep -niE 'dimension|2d|2-d|area factor|device width' n2_des.log | head -n 40` 결과를 직접 제공: **line237** `"anode" : 0.0000e+00 V (Ohmic), area factor : 1`; **line238** `"cathode" : 0.0000e+00 V (Ohmic), area factor : 1`.
- This resolves the previous **absence of a literal AreaFactor match in the inspected n2 CMD/PAR** by confirming anode/cathode *runtime contact area factors* both 1 in n2. It does NOT alone confirm native 2D terminal-current units, effective out-of-plane depth, lateral half-width, or Half/Full scaling; **n6 contact area factor not supplied in this message**.
- User included only DEVICE DIMENSION LOG section; earlier requested `sed -n '20,68p' pp1_dvs.cmd` and contact geometry grep outputs not provided this turn. Do not infer an independently verified 4um Full geometry or 2um Half width from this new log alone.
- No new TCAD execution, deck modifications, or QW4 root-cause finding. Previously observed QW4 dominance and conditional q×1e−12 four-channel current closure unchanged. Baseline physical freeze HOLD.
- NEXT READ ONLY: confirm n6 contacts' runtime area factor via `grep -ni 'area factor' n6_des.log`, inspect `pp1_dvs.cmd` actual lateral width and contacts, then cross-check official T-2022.03 2D terminal current normalization semantics.

## 2026-10-31 — Lee pp2/pp6 AreaFactor literal grep returned no match (OBSERVED USER TERMINAL, READ ONLY, NO NEW RUN)
- 이택규 actual school-server `CMP_BASELINE_2.0.0_V2` executed `grep -niE 'AreaFactor|CurrentUnit|CurrentDensity|A/cm|A/um|IntegrationUnit|OutOfPlane|2D device' n2_des.log n6_des.log pp2_des.cmd pp6_des.cmd pp2_des.par pp6_des.par | head -n 100`. It returned **only** plot-request tokens `eCurrentDensity/Vector`, `hCurrentDensity/Vector`, `TotalCurrentDensity/Vector` (each log lines 696–698, CMD line 61) and `CurrentPlot( IntegrationUnit = um )` (both CMD line 177).
- **Observed scope precisely limited to those six files and literal search patterns:** no matched `AreaFactor`, `CurrentUnit`, `A/cm`, `A/um`, `OutOfPlane`, or `2D device` lines. This does NOT independently establish the default effective AreaFactor, physical current units, injection area, lateral/full-vs-half normalization, or polarity/transport correctness. `TotalCurrentDensity/Vector` is a plot request, not physical area proof.
- Earlier q×1e−12 four-channel I-budget consistency and QW4 ~99.97% dominance remain conditionally established; no newly confirmed physical normalization. Baseline physical FREEZE HOLD, new simulation/source edits NONE.
- NEXT: read-only confirm actual geometric lateral width / contact extent from `pp1_dvs.cmd`, compare actual n2/n6 log header for model dimension/runtime area information, then consult T-2022.03 Device UG (reference catalog `CMP/references/TCAD_REFERENCE_INDEX.md`, CurrentPlot p166) for 2D current/AreaFactor semantics. No invented default or geometry conversion before verification; new model test only after permission.

## 2026-10-31 — Lee QW4 matched-current bracket from archived PLT (OBSERVED USER TERMINAL + DERIVED LINEAR INTERPOLATION; NO NEW RUN)
- Worker 이택규 executed read-only Python on n2_des.plt and n6_des.plt under `/user/semi/semi437/CMP_BASELINE_2.0.0_V2`; no new run or source edits. n6 reference final 3.600V: I=9.21970771341943e-09 in native displayed 2D current unit, QW4 Radiative fraction (among 4 QWs) 99.99294273758203%.
- Closest n2 sampled bias rows: 3.512V I=8.63290391977055e-09, QW4=99.97314950045252% (I error −6.364668077218736% vs n6 target); 3.528V I=1.10599185065263e-08, QW4=99.9725752700292% (I error +19.959535055850118%). n2 current brackets n6 reference. Earlier n2 points 3.496V I=6.79875982765003e-09 QW4=99.97362443574278%; 3.480V I=5.40844779915237e-09 QW4=99.97400379975159%.
- **DERIVED (not separately simulated matched-I):** linear interpolation in current between n2 3.512/3.528V: alpha=(9.21970771341943e-09−8.63290391977055e-09)/(1.10599185065263e-08−8.63290391977055e-09)=0.24178008523355246; V_n2_est=3.5158684813637366 V; QW4 share n2_est=99.97301066297183%. n6 actual share at its 3.6V=99.99294273758203%; difference +0.019932074610196082 percentage points. Both are overwhelmingly QW4-dominated at near/equal native current.
- Interpretation: QW4 domination does **not depend solely on activation of sidewall trap**, and is not limited to 3.6V in n2. More concentration with Trap ON in these values is an observed/derived association, NOT proof Trap causes it; interpolation may not capture nonlinear I-dependence. No independently validated effective 2D AreaFactor, experimental IQE, polarization magnitude, Thermionic causality or Full/Half. Physical baseline FREEZE HOLD.
- NEXT: stop repeating QW4 integrated share; READ ONLY audit actual 2D terminal current normalization/AreaFactor, active runtime/physics provenance. Only after that and explicit Lee approval design isolated single-variable heterointerface/transport sensitivity on protected copy to falsify QW4 mechanism hypothesis. No need for new simulation just to replicate observed concentration.

## 2026-10-31 — Lee n2/n6 full PLT 3.6V direct field parse confirmed (OBSERVED USER TERMINAL + DERIVED, NO NEW RUN)
- 이택규 실제 학교 서버 `/user/semi/semi437/CMP_BASELINE_2.0.0_V2`에서 Bash로 진입하여 읽기 전용 Python DF-ISE PLT parser 실행 SUCCESS. 직전 tcsh quote/here-doc 쉘 문제는 우회 성공. 기존 10/14 PLT만 읽었고 새 TCAD RUN/코드 수정 없음.
- Parsed n2 final: `anode TotalCurrent=3.64728524885323e-08`, cathode negative equal; `IntegrRad_all=1.52414203814656e23`, `IntegrSRH_all=1.25722226677967e22`, `IntegrAug_all=6.26570284700597e22`, `IntegrTrap_all=1.17883032026416e6` (all values raw PLT). Per-QW integrated Radiative: QW1 1.88484712e18, QW2 2.71876253e18, QW3 4.29867210e19, QW4 1.52362488e23. Calculated QW4 radiative share **99.96877481383976%** of four QWs, agreeing with older ~99.9688%.
- Parsed n6 final: anode `9.21970771341943e-09`, cathode negative equal; Rad_all `2.55552035945039e22`, SRH_all `4.32337288643595e21`, Aug_all `7.83993596604716e21`, Trap_all `1.98258247754075e22`. QW1 2.52601416e15, QW2 5.97947823e16, QW3 1.74113011e18, QW4 2.55527360e22. Calculated QW4 share **99.99294273758203%**, more concentrated than n2 at same 3.6V; **NOT matched current**.
- DERIVED channel shares of global Rad/SRH/Aug/Trap sum: n2 ~66.95304% / 5.52277% / 27.52420% / ~0%; n6 ~44.40959% / 7.51312% / 13.62417% / 34.45313%. This ratio is a **conditional recombination-channel proxy**, not calibrated IQE. Ratio of terminal current n6/n2 =0.25278274345 at 3.6V, decrease 74.72173%, not IQE-loss.
- CONDITIONAL UNIT CHECK: adopting earlier project-observed numerical PLT-to-SVisual 2D conversion factor 1e-12 and q=1.602176634e-19, `q*1e-12*(Rad_all+SRH_all+Aug_all+Trap_all)/|I_anode|` = **99.99904025% n2**, **99.99904051% n6**. Residual terminal current n2 ~3.50048e-13, n6 ~8.84617e-14 native displayed current units. This strongly supports numerical internal accounting **conditional on unit mapping**. Absolute 2D effective width/AreaFactor physical validity, region-sum interpretation, full device calibration still UNRESOLVED.
- KEY PHYSICAL ASSESSMENT: n2/n6 four-QW Radiative overwhelmingly in n-side QW4; sidewall Trap ON **is not required** for this concentration. No isolated single-parameter causality test proving whether polarization/heterointerface/thermionic or other model physics drives it. Baseline physical FREEZE HOLD.
- NEXT READ ONLY: compare both nodes at a common *terminal-current* target by interpolating/nearest values in existing full PLT history, including per-QW Rad shares and global channel proxy, then inspect exact AreaFactor/2D normalization and source-vs-runtime correspondence. New interface model experiment requires Lee explicit approval.

## 2026-10-31 — Lee n2/n6 terminal 3.6V and PLT inspection reverified (OBSERVED USER TERMINAL; NO NEW RUN)
- School server same protected `/user/semi/semi437/CMP_BASELINE_2.0.0_V2`; actual `n2_des.sta` and `n6_des.sta` both report `done`. Existing October 14 PLT and TDR remain; no new run or source edit.
- At 3.600 V, original SDevice log's three displayed recent anode rows: n2 3.576V 2.424e-08, 3.592V 3.180e-08, 3.600V 3.647e-08; n6 3.576V 7.077e-09, 3.592V 8.433e-09, 3.600V 9.220e-09 (native displayed terminal-current units; effective area/2D unit remain to validate). At equal 3.6V, n6/n2 = 9.220e-09/3.647e-08 = 0.2528105, 74.71895% smaller; not matched-J or IQE-loss measurement.
- Both `n2_des.plt` / `n6_des.plt` have DF-ISE xyplot header with per-region QW1-4 Clean/Edge/Dmg Radiative/SRH/Auger plus global Radiative/SRH/Auger and eGapStates trap region columns. `head -25` gives only partial header; `tail -12` gives only final numeric continuation, NOT a complete field-label/value mapping. Directly visible near final row: n2 global SRH 1.25722226677967e22, Auger 6.26570284700597e22 and final Trap-all near 1.17883032e6; n6 global SRH 4.32337288643595e21, Auger 7.83993596604716e21, Trap-all 1.98258247754075e22. These numeric associations agree with prior October 21-22 archived full-PLT audits, but this paste alone did not display full Rad-all or dataset counts.
- Prior project record independently documents n6 all-device Rad=2.55552035945039e22 and conditional trap-inclusive full-device channel ratio Rad 44.4096%, trap 34.4531%. Do not reclassify as new result. QW4 n2 QW-radiative ~99.9688% remains physics-UNRESOLVED, baseline physical FREEZE HOLD.
- NEXT READ ONLY on school server: map *all* PLT datasets to final-row numbers (avoid treating tail alone as a full numeric row); obtain n2/n6 global Rad/SRH/Auger/Trap, all four QW radiative region sums, precise I, and check 2D units & AreaFactor before claiming current closure. Avoid model/mesh edits and further GUI-only repetition.

## 2026-10-31 — Lee V2.1 deployed pp2/pp6 read-only audit (OBSERVED USER TERMINAL; NO NEW RUN)
- Worker 이택규 provided direct school-server Bash output from `/user/semi/semi437/CMP_BASELINE_2.0.0_V2` (2026-10-31). **Both actual preprocessed files** `pp2_des.cmd:174` and `pp6_des.cmd:174` have `Iterations = 12`; separate `Coupled` blocks at lines181/182 specify initialization `Iterations=200` (Poisson) and `100` (Poisson Electron Hole). This settles the *observed pp2/pp6 file settings* in favor of 12 over the earlier Claude SWB_PASTE 20 report; contemporaneous run-log provenance still needs confirmation. Do not overwrite/retcon the older report's historical source difference.
- Both pp2/pp6 CMD: `Piezoelectric_Polarization( strain activation=0.5 )` at line21; `Thermionic` interfaces InGaN/GaN, AlGaN/GaN, AlGaN/InGaN at lines24-26; `CurrentPlot( IntegrationUnit = um )` at line177. Both PAR: corresponding `ThermionicEmission { Formula = 1 }` at lines166/169/172. These are **configuration declarations**, not independent proof of complete runtime physics/current normalization or physically correct polarity.
- Existing 2026-10-14 output files are still present: n2_des.plt (293K), n6_des.plt (295K), n2_end_des.tdr (21M), n6_end_des.tdr (23M). This **does not indicate a new simulation**. The grep output contains no `AreaFactor` entry in these four files; absence of a match does not establish total effective area/scaling without more runtime/source checks.
- **Blocker unchanged:** n2 QW4 ~99.9688% of QW radiative recombination remains physically UNRESOLVED; Baseline physical freeze HOLD, Full-vs-Half and matched-J not validated.
- NEXT READ ONLY: inspect n2/n6 original .plt header/data and last row, cross-check log run settings and complete current/recombination accounting with careful 2D units/AreaFactor. Do not edit or rerun successful V2.1; interface-transport sensitivity still requires explicit approval.

## 2026-10-23 — New V2.1 n2 QW4 quantitative cutlines from 10/14 TDR (USER-REPORTED OBSERVED, CLAUDE-DERIVED; NO NEW RUN)
- **Progress:** User/Claude report SVisual qw4cut.tcl exported four CSVs 2026-10-23 ~17:27 from existing n2_eq_des.tdr / n2_end_des.tdr at y=1.0um. Files qw4_eq_depth.csv, qw4_36_depth.csv, qw4_36_qw4fine.csv, qw4_36_qw1fine.csv exist per user report on school server; GPT has not inspected files or script. This *supersedes older note* that fine TDR CSV exports were pending, but does not change any prior observed old n2 run or imply a new SDevice simulation.
- **New report:** four sampled wells xMole=0.15, Eg=2.8569eV, EBL Eg=3.7564eV, GaN Eg=3.4376eV; 2D local and contact J both ~1.8236A/cm2 under reported 2um half-width normalization. Reported Ga-polar-consistent PE_Charge signed interface peaks and unchanged xMole/BandGap disfavour the previously hypothesized *single QW4 deeper-composition* and *simple polarity inversion* hypotheses for the sampled locations; magnitude of physical polarization remains UNKNOWN.
- **Internal QW4 carrier structure:** x=0.263um electron peak 9.14e19cm^-3 (p-side) and x=0.266um hole peak 8.27e19cm^-3 (n-side), far larger than earlier center probe; charge spatial separation/QCSE-like profile per Claude. From fine cutline Claude reports Jrad QW4~1.220A/cm2 and 3-channel fractions Rad~67.0%, Auger~27.6%, SRH~5.4%; total QW4 contribution of 99.9688% across QWs previously observed. QW center Rad/(n*p)=2.000e-11 equals model B (Claude-user report; no CSV independent recalculation).
- **QF:** reported QW1–4 quasi-Fermi splitting 2.395/2.405/2.478/2.694 eV; ~0.299eV QW4-QW1 excess, so nonuniform nonequilibrium carrier overlap is supported by reported cutline. Claimed Thermionic-only per-interface bottleneck and ~1.6 eV interface energy loss explaining large turn-on are still Claude DERIVED / HYPOTHESIS; correlation != independently established causation.
- **Assessment:** Code/runtime setting error not found in this check, **but not generally excluded** (actual Iterations=12 vs 20 still unresolved, effective polarization sheet magnitude PolAct0.5 not calibrated, n6 not reviewed). Independent cross-check of raw CSV/integration normalization not performed here. Baseline decision B / physical FREEZE HOLD; even if operational relative baseline accepted later, absolute QW spatial distribution, Vf and IQE remain not experimentally validated. Original SWB code / params unchanged.

## 2026-10-23 — Claude QW4 review handoff: still NOT physically validated (CLAUDE-PROPOSED; NO RUN)
- n2 n-side QW4 ~99.9688% QW-radiative integral share remains a previously observed model result, not normality or IQE validation. Claude assesses aggregation artifact as less likely (reported non-overlapping regions; centerpoint Bnp 99.973% proxy; estimated radiative ~1.47 A/cm2 vs reported ~1.22 A/cm2). Original n2/n6 PLT/TDR and full deployed source not reviewed by Claude.
- Claude explicitly RETRACTS 2026-10-22 inferred QW4 n~1.6e19/p~8e16 cm-3; prefer prior SVisual center values n=1.35190e18 p=1.13508e18. Claude centerpoint-derived Auger/Rad~0.062 vs integrated ~0.411; SRH/Rad~0.201 vs integrated ~0.082. Possible intra-well carrier peaks are hypothesis only. Claude-derived effective n+p~1.6e19 is NOT a measured point value.
- Claude's proposed classical DD+Thermionic electron capture at n-side first QW4 and possible quantum-confinement omissions are UNRESOLVED hypotheses. Need actual xMoleFraction, BandGap and signed interface PE_Charge validation.
- Prior q*QW Rad/I~66.95% vs QW 3-channel Rad~66.96% suggests (Claude DERIVED) a possible mostly-QW recombination budget, but does NOT prove negligible leakage/complete continuity without checking 2D current unit normalization, trap/whole-device accounting, source conditions.
- Claude reports diff: attached 199-line code has line 174 Iterations=12 vs SWB_PASTE/log Iterations=20; GPT has not seen both files or matching deployed pp2/pp6; exact runtime provenance remains unresolved. Older repo tcad/CURRENT SDevice file is not the V2.1 deployed source.
- Baseline physical freeze remains HOLD, no new run/edit in this handoff.

## 2026-10-23 — QW4 literature plausibility status clarification (UNRESOLVED)
- **QW4 = n-side QW in V2.1**, as already recorded below. David et al. APL 2008 p-side QW dominance and Bojarska-Cieślińska et al. Sci Rep 2025 thick-barrier p-side dominance thus cannot validate modeled n2 QW4~99.9688% QW-radiative share. Do NOT conclude model is normal because p-side dominance has been published.
- Counterexample: Casu et al., Micromachines 2022 DOI 10.3390/mi13081266 documented n-side well stronger than p-side in a two-different-In-content MQW, explained by deficient electron transport to p-side. Different wells/geometry/prejudice: does not establish our value/physical correctness. Literature cannot presently determine whether our n-side QW4 dominance is valid.
- Current blocker remains QW4 99.97% extreme e+h concentration mechanism and calibrated physics. NEXT read-only verify model's exact stack/QW-integrals/current normalization/charge polarity, then consider minimal controlled sensitivity at matched J. No new RUN or source edit.

## 2026-10-23 — Lee PE_Charge signed spikes visualized (OBSERVED)
- Linear SVisual PE_Charge cutline of existing n2_end_des at Y=1um shows both positive and negative sharp interface-associated spikes near four nominal QWs. Log-axis visualization issue resolved; polarity correctness, QW4 accumulation cause, and precise interface sheet charge remain unresolved. No code/run change.

## 2026-10-23 — Lee n2 3.6V PE_Charge Y=1.0um cutline screenshot (OBSERVED; READ ONLY)
- User SVisual screenshot of existing `n2_end_des` PE_Charge confirms Cutline Properties endpoints (x1,y1)=(0.14,1.0)um and (x2,y2)=(0.29,1.0)um. It is a depth cut across the MQW at lateral Y=1um; no new calculation.
- OBSERVED: narrow, tall PE_Charge plot spikes cluster around nominal heterointerface positions in active stack; 2D color legend displays positive and negative ranges of approximately 10^21 cm^-3. The Cutline_Y graph's vertical scale is logarithmic (tick labels 1e+21 down to tiny positive values), hence the signed interface charge cannot reliably be read from this 1D graph or attributed positive/negative by QW interface.
- LIMIT: plotting nonzero PE_Charge is not proof of correct polarization sign, true crystal polarity, interfacial sheet charge magnitude, QW4 carrier-accumulation mechanism, or calibrated 4um physics; the colorbar limits are not local peak values.
- NEXT SINGLE READ ONLY STEP: change vertical PE_Charge plot axis to Linear (disable Logarithmic), autoscale, and inspect positive vs negative spikes about zero at verified region interfaces before judging sign. Preserve the original deck and TDR.

## 2026-10-23 — Lee V2.1 actual lattice axis parameter declarations verified (OBSERVED SERVER OUTPUT; NO RUN)
- User ran read-only `grep -nEi -C 4 "LatticeParameters|Piezoelectric_Polarization|SpontaneousPolarization|Polarization" pp2_des.cmd pp2_des.par pp6_des.cmd pp6_des.par` in /user/semi/semi437/CMP_BASELINE_2.0.0_V2.
- OBSERVED in both `pp2_des.par:1-4` and `pp6_des.par:1-4`: `LatticeParameters { X = (0, 0, -1) Y = (1, 0, 0) }`; both command files line21: `Piezoelectric_Polarization( strain activation=0.5 )`. Prior pp1_dvs.cmd line14 says Ga-polar c-axis points to -x. Thus actual preprocessed parameter vectors match the design COMMENT and n2/n6 match on these inspected lines.
- LIMIT: the alignment of source comment with values does NOT independently verify true Ga-polar polarity, actual piezoelectric/spontaneous charge signs, magnitudes, physical correctness, or why n2 QW4 has concentrated e/h and ~99.97% QW radiation. Need inspect actual PE_Charge field at interfaces and active polarization constants/runtime log to establish effects; grep finds declarations, not resulting net charge.
- NEXT READ ONLY: use n2_end_des.tdr existing result to inspect `PE_Charge` near all four wells at lateral Y=1.0um, with well coordinate mapping X=[0.188-0.191,0.213-0.216,0.238-0.241,0.263-0.266]um as PRIOR SOURCE-DERIVED; verify legend sign/units and whether field is resolvable, no fresh simulation. Also audit current normalization/matched-J. No TCAD code change.

## 2026-10-23 — Lee V2.1 actual preprocessed Piezo/Thermionic source check (USER-OBSERVED; READ ONLY)
- School server path: /user/semi/semi437/CMP_BASELINE_2.0.0_V2. User ran Bash read-only grep/ls; pp1_dvs.cmd, pp2_des.cmd, pp2_des.par, pp6_des.cmd, pp6_des.par exist with Oct 14 timestamps.
- OBSERVED exact pp2_des.cmd:21 and pp6_des.cmd:21: `Piezoelectric_Polarization( strain activation=0.5 )`. Both command files at lines24–26 declare `Thermionic` for InGaN/GaN, AlGaN/GaN and AlGaN/InGaN material interfaces; lines65/67 request `PE_Charge PE_Polarization/Vector` and xMoleFraction output. Both par files lines166/169/172 include `ThermionicEmission { Formula = 1 }`.
- pp1_dvs.cmd line14 COMMENT claims Ga-polar c-axis points to -x and suggests `LatticeParameters X=(0,0,-1) Y=(1,0,0)`. This is a comment, not independent verification of the active lattice orientation or polarization charge sign. Piezo strain activation 0.5 is the confirmed code setting; spontaneous polarization and actual PE_Charge sign/value NOT YET VERIFIED. Presence of plot requests does not prove field values.
- n2/n6 code-line settings agree for these searched terms only; full-source equivalence and original run/gtree correspondence are still UNRESOLVED. No simulations or source edits.
- NEXT READ ONLY: inspect actual `LatticeParameters` and relevant polarization parameter blocks within pp2_des.par/pp6_des.par and device cmd, then compare computed PE_Charge sign at verified QW interfaces; only then discuss QW4 concentration mechanism.

## 2026-10-23 — Lee V2.1 3.6V four-energy SVisual inspection finished (OBSERVED; NO NEW RUN)
- The previously planned GUI first-pass is COMPLETE: user-overlaid Ec (ConductionBandEnergy, magenta), Ev (ValenceBandEnergy, cyan), eQuasiFermiEnergy (red), hQuasiFermiEnergy (blue) from n2_end_des on one depth X~0.14–0.29um cut; n2_eq_des equilibrium reference green near zero. Cutline lateral Y nominally 1.0um from prior setting; current screenshot does not independently show each curve's coordinate properties.
- Four QW-associated energy features and step-like e/h QF variations are visually apparent. No numeric band barriers, polarization signs, net interface charges, or local transport mechanism verified. Existing n2 QW4 ~99.9688% radiative share and strongly concentrated e/h center densities remain a PHYSICAL-VALIDATION BLOCKER, not disproven or confirmed by an overlay.
- Do NOT spend time repeating spot probes without a concrete diagnostic. Existing simulation/runs and parameters unchanged. Next move to read-only active deck/polarization + region mapping, exact 2D unit/current normalization and n2/n6 matched-current/recombination audit. Full/Half and calibrated 4um reference remain open.

## 2026-10-22 — Lee n2 3.6V four-QW center density probes and Bnp check (OBSERVED + DERIVED; NO RUN)
- User-provided SVisual n2_end_des, Cut Y both hDensity(Curve_1) and eDensity(Curve_2) at lateral Y=1.0um. Nominal QW centers from existing V2.1 vertical source stack: x[um]=QW1 0.1895, QW2 0.2145, QW3 0.2395, QW4 0.2645. Probe readouts [cm^-3]: QW1 p=3.42849e15,n=4.46006e15; QW2 p=4.47871e15,n=4.99354e15; QW3 p=1.82582e16,n=2.04189e16; QW4 p=1.13508e18,n=1.35190e18. GUI numeric readout = OBSERVED screenshot; nominal material-center alignment = DERIVED from earlier verified preprocessed stack; not re-probed region labels.
- Derived center n*p [cm^-6]: QW1=1.52912711e31; QW2=2.23646175e31; QW3=3.72812360e32; QW4=1.53451465e36. QW4 center n*p / sum(QW1-3 center n*p) ≈ 3738.45. Equal-B point-product QW4 share ≈99.973258%, numerically close to prior actual 2D QW radiative-integral QW4 share ~99.9688%. QW4 p/pQW1≈331.07, n/nQW1≈303.11; n/p(QW4)≈1.191. Thus evidence supports a strong carrier-overlap correlation for QW4 radiative dominance; Claude's hypothesized n~1.6e19 and p~8e16 at QW4 is not reproduced at THIS x,y.
- CRITICAL CAUTION: single-point B*n*p surrogate is NOT 2D integrated spontaneous-radiative-recombination evidence, and cannot establish cause of carrier buildup or physical correctness. Full field, polarization sign, equilibrium/biased band profile, quasi-Fermi, actual net charge and 2D QW-region integrals are not fully validated. Avoid claiming numerical 99.973% as actual IQE or proof of model validity.
- NEXT READ ONLY (priority updated): stop repetitive spot-probing; compare QW1 vs QW4 equilibrium and biased Ec/Ev (and electron/hole quasi-Fermi), polarization charge sign and carrier profiles on same lateral Y=1.0um; confirm well region mapping. Then review existing full 2D QW radiative and current balance, matched-J n2/n6. NO code edits/new simulations.


## 2026-10-22 — Claude V2.1 독립 검토 인계 (USER-SUPPLIED, PROPOSED, 새 RUN 없음)
- 작업자 이택규, Project A. Claude 판정 B: 구조 유지 + 필수 검증, 확신 중간 이하. 이는 검토 의견이지 검증 완료/베이스라인 확정 아님.
- Claude 주장 근거: SWB_PASTE SHA256 prefix SDE 907d267c, SDevice c01ab2c1, PAR 826b63c7, LOG #01/#02, T-2022.03 UG pp.58–59,253,473,580. 서버 active 덱 동일 여부 및 n2/n6 PLT/TDR 원문 Claude 미확인; Wang 2023 원문만 접근 보고. 이번 인계에서 원 보고서와 원시 로그를 별도 검증하지 않음.
- 다른 크기의 Kou J=20A/cm2 사례로 우리 3.6V 저전류를 injection failure라 단정하는 과거 해석 기각 제안. n_id~2.3은 Claude 보고값으로 독립 재계산 전.
- QW4 전체 방사 기여 약 99.97%, Auger QW 3채널 약 27.5%는 기존 결과; Claude는 QW4가 n측 우물이며 n~1.6e19, p~8e16cm^-3이라고 DERIVED 제시하나 유도 원문 미제공, 독립 검증 전. CAL4V QW1 98.7% 비교도 reviewer-reported.
- QW 3채널 rad/(rad+SRH+Auger)은 gap-state trap loss를 직접 포함하지 않음. Claude UG pp.253/473/580에 SRHRecombination 및 eGapStates/hGapStatesRecombination 구분을 인용(페이지 자체 재검증 안함). 전류와 적분 단위, 보존 확인 후 같은 J에서 q×QW 방사 적분 / 단자 전류 지표 비교 제안; 실측 IQE로 표현 금지.
- 5nm Dmg는 2um Half 폭의 0.25%지만 n6 전류 1/4은 gtree 및 수치/비선형 depletion 검증 필요. 폭만으로 전류 감소가 불가능하다고 단정하지 않음. 2D stripe P/A 0.5/um vs 4x4 square 1.0/um. Equivalent S~1e4cm/s는 가정 v_th=2e7cm/s에 의존한 도출값이며 보정 전.
- READ ONLY 다음: 기존 n2_eq_des.tdr 및 n2_end_des.tdr 존재/필드명 확인 후 y=1.0um x=0~0.40um cutline으로 polarization charge sign, Ec/Ev, hDensity/eDensity, 우물별 n/p, QF 검증. 이어 n2/n6 PLT와 bl2_check.py 전류 수지/동일 J 검증; gtree 차이 및 full I-V; 필요하면 승인받고 단일 변수 민감도. 논문 전 2D geometry 보정 검토. Claude cutV21.tcl 스크립트는 인계에만 언급, 원문 제공 안됨.
- 판정 변경 조건은 제안: polarization 부호 또는 밴드 오프셋 확정 오류면 C 재평가. Claude의 qR/I<0.9 조건은 보편적 leakage 임계값이 아니므로 자동 C 판정 금지. 기존 코드/서버 런 변경 없음.

## 2026-10-22 — Lee Project A: 4um Baseline reference framework and IQE metric audit (SOURCE-VERIFIED, MODEL_UNCALIBRATED)
- USER concern is scientifically valid: CMP V2.1 is a self-designed **hybrid representative 4um mesa** model, NOT Kou 2019 model reproduction (Kou laterals 20/60/100um). Kou's 4-QW In0.15/3nm, barrier22nm, EBL26nm and vertical GaN doping/thickness can serve as design-source EPI; Wu 2023 5nm acceptor sidewall is separate physical starting assumption. Neither supplies size-matched 4um TCAD efficiency benchmark, and 4um pitch JBD != verified mesa.
- DIRECT real-size literature: Chen et al ACS Applied Electronic Materials 2024 DOI 10.1021/acsaelm.4c01540 fabricated 4x4um² blue LEDs, nitrogen treatment light output +97.29% at J25A/cm² (relative optical output, NOT IQE). Wang et al Nature Communications 2023 DOI 10.1038/s41467-023-43472-z fabricated 3.5x3.5um² blue, **16 MQWs** and NBE, peak **EQE** 37.5% around J3A/cm² (NOT 4-QW IQE). Also Ryu&Geum Opt Express 2026 DOI 10.1364/OE.580848 gives size-dependent SRV/diffusion length IQE framework, no literal equal-parameter benchmark. Validated 4um physical existence/trends, not a single exact device/parameter ground truth.
- IQE definitions need precision: QW recombination internal efficiency `∫QW Rrad/(∫QW Rrad+SRH+Auger)` is a **QW-only three-channel** property; full-device current-normalized internal photon-generation yield `q∫QW Rrad / I_terminal` (with exact 2D width/conservation/leakage checked) accounts for sidewall/trap/carrier loss and is apt Project A comparison; whole-device `∫Rad/(∫Rad+SRH+Aug+Trap)` approximates same when full recombination current closes, but not external photon EQE or independently validated absolute IQE. EQE=η_injection×η_QW_rad×LEE under consistent definitions. Existing n2 QW-rad~66.9624%, n6 QW-rad~67.7744%, n6 global trap-inclusive rad fraction~44.4096%, n2 tentative current-normalized ~66.9506%; ALL model outputs not measured physical standards and ON/OFF at equal voltage 3.6V, different current.
- KEY CRITICAL GEOMETRY GAP: planar 2D full width 4um models an infinitely long stripe with two lateral sidewalls, P/A_eff =2/W=0.5 per um; physical square 4x4um has four walls P/A=4/W=1 per um, factor 2 geometry difference even at same width (assuming straight walls). Half2um doubling to planar Full4um checks numerical reflection/symmetry, NOT true square's sidewall P/A, edge/corner, nor real 3D leakage. Do not multiply Nt by 2 indiscriminately: space charge/current spreading nonlinear and calibration needed.
- PARAMETER BASIS CURRENTLY UNRESOLVED: 4um mesa representative hypothesis; 5nm sidewall damaged width from Wu; acceptor Nt1e18, Et Ev+.75eV, sigma1e-15 are **calibration starting choices**, not measured 4um C-device values. Active model PolAct0.5, mobility, pGaN hole activation, QW radiative B, Auger C, contact/AreaFactor need an explicit reference/provenance table and tests. n2 3.6V QW4 radiative ~99.9688% and Auger QW-3chan~27.53% remain red flags, not failed physics proof.
- **RESEARCH DECISION PROPOSED (NOT USER FINAL FREEZE):** Retain Kou EPI as documented representative design; add Chen 4um and Wang 3.5um as SIZE-SPECIFIC experimental phenotype/benchmark, Wu as 5nm sidewall mechanism, ABC/SRV size dependence as IQE modeling source, and GaN:C compensation source for Project A when separately validated. No paper offers exact "4um with Kou QWs plus Wu traps" IQE target. Treat n2/n6 as operational pilot, not publication-calibrated baseline; no need restart everything.
- NEXT first phase without sim edit: freeze/report **parameter provenance matrix** (DIRECT literature / adopted modeling assumption / numerically adjusted), **current normalization and 2D-vs-square P/A**, **IQE metric definitions**, then extract existing n2/n6 modeled radiative/trap metrics versus common J; check QW4/physics. Only afterwards compare GaN:C ON+carbon to same ON damage no-carbon control, not to unrealistic Trap OFF as primary experimental performance. Protect both workstreams' original projects.

## 2026-10-22 — 4um transferability gate: literature-matched vertical stack but NOT calibrated 4um device
- User correctly noted Kou et al. 2019 uses 20/60/100um chip sizes; retaining original 4-QW In0.15/3nm, 22nm barriers, 26nm EBL, 120nm pGaN, 4um nGaN as representative 4um lateral device is a modeling hypothesis, NOT proven incorrect merely by size scaling. These vertical epitaxy thicknesses do not have to shrink with lateral size.
- Must not transplant Kou **4um-wide damaged dead zone**, lateral contact geometry, I-V/J current, EQE as directly valid at 4um. CMP uses a DIFFERENT Wu-inspired 5nm sidewall defect layer, planar half cross-section (not 4-sided square/circular cross-section) and model-assumed contact/trap parameters. 4um JBD pixel pitch is not measured 4um mesa. Square perimeter/area increases 5x from 20x20um (0.2/um) to 4x4um (1/um), so sidewall effects can differ even if vertical stack is fixed.
- Newly checked 3.5x3.5um experimental blue microLED Wang et al., Nature Communications 2023 (open access, DOI s41467-023-43472-z): EQE peak at J~3A/cm2, EQE peak~37.5%, 16 QWs with neutral-beam etching, thus NOT same stack or trap case. 4x4um blue microLED Chen et al., ACS Appl Electron Mater 2024 DOI10.1021/acsaelm.4c01540, sidewall plasma treatment optical output +97.29% at 25A/cm2, also different epitaxy/treatment. These support feasibility of 4um-scale devices, not CMP absolute IQE/J.
- **Reassessed Kou-J warning**: CMP 3.6V nominal n2 planar J1.824/n6 J0.461 A/cm2 vs Kou J20A/cm2 at 3.23–3.48V is an unmatched-size/model comparison. It cannot by itself prove a forward-injection blocker or invalid baseline; few-A/cm2 can be relevant at true few-micron size. Remaining independent validation: exact current normalization and contact geometry, TCAD active physics/band/quasi-Fermi, QW4 extreme radiation concentration, proper trap model size dependence, matching J benchmark, Full/Half planar symmetry. No code changed.

## 2026-10-22 — Kou full text Open Access and "no injection" wording corrected (SOURCE VERIFIED)
- User questioned Kou 4um size, paywall and meaning of "current injection not working." Independently opened Optica Publishing Group official full-text page https://doi.org/10.1364/OE.27.00A643; journal page explicitly marks **Open Access** and displays full Sections 1–4, figures/captions. No paid purchase required to read HTML full text; separate PDF direct-open not needed nor claimed.
- Kou 2019 Section2: nGaN **thickness**=4um; **4 quantum wells**; lateral chip sizes are 20x20,60x60,100x100 um², NOT 4um mesa. Our CMP intended representative mesa 4um (JBD pitch should not be equated to mesa width), Kou used as vertical epitaxy backbone; earlier reference-size correction stands.
- At **applied terminal voltage** V=3.6V, CMP V2.1 nonzero n2 current raw3.64728525e-8 and n6 raw9.21970771e-9; conditional planar J~1.824/0.461 A/cm². Kou Fig3 reports **20 A/cm²** at V3.23–3.48V for different-sized and different-model devices. Therefore at same order terminal bias CMP shows much lower normalized current; "전류 주입이 안 된다" wrongly suggests zero injection or a proven mechanism. Correct statement: model has measurable forward current and radiative recombination but **relative forward J is low**, while whether it reflects injection barriers, interface polarization, Mg hole activation, mobility/contact series resistance or geometric/trap-model differences remains **unresolved**.
- Distinguish terminal J(V) (total electrical conduction) from injection efficiency (portion of carriers entering/recombining in MQWs). Same terminal V need not result in same J if internal voltage drops/barriers/resistance and structure differ; terminal V is not direct voltage across wells. Lower terminal J alone is NOT direct evidence that carriers fail to enter wells nor proof of poor injection efficiency. Kou abstract and Sections3 indicate trap-caused carrier loss via sidewall SRH; their traps form leakage path (different direction than CMP ON current reduction), requiring matched current/physics audit.
- NEXT: compare same area-normalized J and evaluate injection through carrier currents/profile, bands/quasi-Fermi and per-QW radiative/sidewall traps; preserve V2.1 baseline. No simulations or code changed.
## 2026-10-22 — Project A Kou 2019 / Wu 2023 benchmark audit
- Worker reaffirmed: **이택규 Project A (carbon-induced high-resistivity GaN:C sidewall edge)**; 주수빈 Project B (AlGaN). Prevent mixing user ownership or claiming both are completed.
- Primary reference Kou et al., *Impact of the surface recombination on InGaN/GaN-based blue micro-light emitting diodes*, Optics Express 27 A643-A653 (2019), DOI https://doi.org/10.1364/OE.27.00A643. Paper Section 2 vertical epitaxy: nGaN 4um donor 5e18 cm^-3, 4×In0.15Ga0.85N QW 3nm, barrier 22nm, EBL 26nm Al0.15Ga0.85N, pGaN 120nm, p-layer holes 3e17 cm^-3, p+ cap20nm, ~445nm. Most of intended V2.1 stack matches design dimensions, BUT actual pGaN free hole profile and optical ~445nm emission unverified; ours has changed contact/half setup and 4um nominal mesa.
- Paper's size models are **20x20, 60x60, 100x100 um²**, not 4um. Kou damaged **dead zone width 4um**; sidewall electron trap Ec−0.24eV density1e13 cm^-3 sigma3.4e−17cm²; hole trap Ev+0.46eV density1.6e13 cm^-3 sigma2.1e−15cm². Their numerical method APSYS, Auger coefficient1e−30 cm^6/s, SRH lifetime1e−7s; ours Sentaurus V2.1 Wu-inspired **5nm** damaged region acceptor trap Ev+0.75eV Nt=1e18cm^-3 sigma_n/p=1e−15cm² calibration starting values and Auger 5e−31 (reported pp2_des.par). DO NOT claim Kou's IQE/Trap parameter numerical replication. Wu et al. 2023 DOI https://doi.org/10.1016/j.micrna.2023.207542 uses 5nm sidewall acceptor-like traps, representative example 10um with 4 QWs In0.08, GaN barrier8nm (different epi).
- **Direct numeric benchmark Kou Fig.3:** At J=20 A/cm², forward voltage Trap-free (sizes 100/60/20um) 3.48/3.37/3.33V; defective counterparts 3.47/3.33/3.23V. Existing school-server V2.1 at 3.6V, using provisional 2D planar 2um×1um area, J_n2_OFF=1.823642625 A/cm² and J_n6_ON=0.4609853855 A/cm². Compared with paper's benchmark 20 A/cm² at LOWER 3.23–3.48V, ours at higher 3.6V is ~10.967× (OFF), ~43.385× (ON) less than 20 A/cm². This is a material mismatch/check flag, NOT conclusive physical error due to major size, geometry, trap, contacts, models, normalization differences. Do not extrapolate paper I-V to precisely 4um without new data.
- **Trap direction flag:** Kou Fig.3 trap-affected 20um device achieves J20 at 3.23V vs no trap 3.33V (leakage channel effect); ours at equal 3.6V ON/OFF current ratio0.2528 (Trap ON suppresses terminal I). Not directly comparable bias or material; warrants verifying actual sidewall depletion, terminal current path, trap recombination and leakage. Matched-J IQE and Project A high-resistance edge mechanism cannot be concluded from terminal current alone.
- Existing V2.1 n2 PLT QW4 contributes ~99.9688% of QW total radiative; Kou/Wu retrieved text does not provide identical per-QW 4um metric for quantitative validation. e/h-density 1D cut peaks deepest-highest, but does not establish 2D physical plausibility. Under provisional J_n2~1.824A/cm², QW Auger three-channel fraction27.53%; literature typical lower-current Auger smaller (https://pmc.ncbi.nlm.nih.gov/articles/PMC8175512/) -> investigation priority, NOT automatic model error because local carriers can accumulate strongly.
- **VERDICT:** Structural epitaxy broadly matched; qualitative sidewall damage reduces recombination in Wu/Kou and n6 relative to n2 (same 3.6V) aligns; V2.1 is NOT QUANTITATIVELY BENCHMARKED to Kou-level forward injection, not an independent calibrated IQE/EQE or 445nm proof; may not safely freeze baseline for final Project A claim.
- NEXT READ-ONLY: 1) use existing n2/n6 PLT to extract J-V at equal J within common range and modelled radiative/trap balance; verify exact 2D contact/current scaling and target current injection. 2) Inspect current active physics, EBL/hole injection and transport, EPI material settings and polarization against Kou assumptions—no speculative code editing. 3) Check QW4 99.97% and Auger share physical reason with spatial integrated data. 4) independent protected Full-vs-Half run for symmetry once Half audit passes. Existing V2.1 source and finished runs untouched. Project A may advance as isolated exploratory pilot but cannot make calibrated performance/efficiency claims before benchmark.
## 2026-10-22 — JuSubin Project B Bspan 0/1/3 node matrix screenshot and RUN reported (USER OBSERVED/REPORTED; COMPLETION UNVERIFIED)
- User SWB screenshot header: `/user/semi/semi437/CMP_B0/CMP_BASELINE_2.0.0_V2` (separate visible path from older root `/user/semi/semi437/CMP_BASELINE_2.0.0_V2`; protect parent). User states already cloned, split and running Bspan=1/3; no proof of individual terminal solve success, so mark SWB setup OBSERVED and simulation launch USER-REPORTED.
- Screenshot shows one copied SWB project with 3 Bspan groups: `Bspan=0` SDE n1, SDevice Trap OFF n2 (NtSide=0), ON n6 (NtSide=1e18); `Bspan=1` SDE n17, OFF n24, ON n30; `Bspan=3` SDE n31, OFF n38, ON n44. `Wedge=0.1`, `PolAct=0.5`, `NCedge=0`, `V1=2.0`, `Vmax=3.6`, `NPlot=8` appear shared. Color cells in screenshot do NOT prove every run done; n31 SDE appears not yellow done; must verify actual preprocessed `pp17_dvs.cmd`, `pp31_dvs.cmd`, timestamp of `n17_msh.tdr`, `n31_msh.tdr`, and final SDevice logs n24/n30/n38/n44.
- **No source modification indicated/needed at first pass:** observed SDE in-Bspan? mapping prewires 1 & 3 lateral AlGaN replacements; SDevice AlGaN/GaN and AlGaN/InGaN Thermionic blocks and polarization already present. Don't edit protected original or copied *generated* pp*. If error occurs use actual log and minimal justified change in copied user project only. Do not launch duplicate RUN before inspecting jobs.
- NEXT: in screenshot-specific copied project folder read-only inventory + grep SDE parameter substitutions and n24/30/38/44 logs. Ensure Bspan1 and 3 use new meshes, verify region material/xMoleFraction/5nm Dmg and contacts. Once completed, current and matched-current QW/sidewall recombination analysis. Unresolved baseline physical freeze/2D current normalization and QW4 issue remain; result not publication-confirmed.

## 2026-10-22 — Clarification of total IQE proxy from existing n2/n6 3.6V recombination (DERIVED, NOT CALIBRATED)
- QW-only Rad/(Rad+SRH+Aug): n2 ~66.9624%, n6 ~67.7744%, excludes trap. n6 all-device measured raw Rad 2.55552035945039e22, SRH 4.32337288643595e21, Aug 7.83993596604716e21, eGapStates Trap 1.98258247754075e22: Rad/(all four)=44.40959%; trap fraction=34.45313%. This is a trap-inclusive all-device radiative recombination share, useful as **conditional IQE proxy**, not validated absolute LED IQE.
- n2 trap almost zero but full-device channel integrals not extracted; n2 QW-only 66.9624% approximates full radiative fraction, conditional injected-current approach q×1e-12×QW Rad / I≈66.95058%. Avoid false precision or absolute IQE claims.
- Comparison is equal-V3.6V, not equal-current. 22.55 pp apparent proxy difference cannot isolate trap impact at matched carriers/current; QW4 radiative localization remains separately unresolved. No TCAD edits or new experiments.

## 2026-10-22 — Project B isolated pilot authorized; scientific Baseline freeze remains unresolved (USER DECISION)
- JuSubin authorized NEW SWB project CMP_PROJECTB_1.0.0_ALBARRIER cloned using Save As from protected CMP_BASELINE_2.0.0_V2; Bspan0→3 only in clone; Wedge .1um, xAlB .15, Wdmg .005um, traps and other parameters unchanged. Fresh SDE mesh/region validation is first, then Trap ON 3.6V SDevice pilot if passes. No actual user-reported clone/mesh/run yet. Existing 2D current normalization, Full/Half and QW4 physical checks not automatically resolved. See runbook.

## 2026-10-22 — V2.1 QW layer depths analytically mapped to e/h cutline spikes (DERIVED FROM OBSERVED SDE STACK)
- Current user-observed eDensity Cutline_Y spikes at depth ~0.190/.215/.240/.265um; earlier hDensity spikes in same locations. Actual `pp1_dvs.cmd` layer thicknesses separately recorded by JuSubin: pCap .020, pGaN .120, EBL .026, GaN B0..B4 .022 each, QW1..4 .003um. Assuming X=0 top, QW depth ranges by cumulative sum: QW1 .188–.191um; QW2 .213–.216um; QW3 .238–.241um; QW4 .263–.266um. Image spikes closely align with intended QW intervals.
- Derived depth alignment is not an independent probe/field export and cannot explain the ~99.97% integrated QW4 radiative fraction by itself. Regionwise electron/hole overlap, net radiative distribution and bias physical plausibility remain open. No code/run changes.

## 2026-10-22 — n2 eDensity MQW-range Cutline observed; cause of 99.97% QW4 radiative unresolved
- User SVisual `eDensity(C2(n2_end_des))` screenshot at lateral Y~1.3um, depth X~0.14–0.29um, shows four pronounced peaks near X~0.19,0.215,0.24,0.265um, deep-most visually greatest. Prior same-cut hDensity deeper peak greatest; their exact alignment with InGaN wells or adjacent interfaces and peak magnitudes are not independently verified.
- A single 1D line cannot establish 2D region-integrated radiative causality. Previously observed QW4 share ~99.9688% (more than ~3,000x QW1–3 sum) remains a material physical plausibility question. Do not assert mechanism, absolute IQE, or calibrated 4um circular J. No TCAD change.

## 2026-10-22 — JuSubin GaN/InGaN vs AlGaN band-parameter audit (OBSERVED + DERIVED; NO PROJECT B RUN)

### Direct server evidence (read-only)
Source: `CMP_BASELINE_2.0.0_V2/pp2_des.par`, user terminal `sed -n '1,85p' pp2_des.par` on 2026-10-22. `LatticeParameters: X=(0,0,-1), Y=(1,0,0)`; `Material=GaN`: Eg0=3.4376 eV, Chi0=4.1000 eV, alpha=9.09e-4, beta=830, Tpar=300 K; `Material=InGaN`: Eg0=2.8569 eV, Chi0=4.5065 eV, alpha=8.09e-4, beta=799, Tpar=300 K. Both displayed ConstantMobility(300,10), Scharfetter taumax=1e-7, Radiative C=2e-11, Auger A=5e-31. Previous actual `pp2_des.par` output: `AlGaN` Eg0=3.7564 eV, Chi0=3.8768 eV, Tpar=300 K; actual preprocessed SDE `xIn=xEBL=xAlB=0.15`, `Wedge=0.1um`, `Bspan=0`, `Wdmg=0.005um`.

### Conditional analytic estimates (not Sentaurus solved band structure)
Using electron-affinity/Anderson vacuum-reference rule at 300K with `Ec=-Chi`, `Ev=-Chi-Eg` and neglecting electrostatic potential, strain-induced changes, interface charges, polarization and local carrier redistribution:
- GaN: Ec=-4.1000 eV, Ev=-7.5376 eV
- InGaN: Ec=-4.5065 eV, Ev=-7.3634 eV
- AlGaN: Ec=-3.8768 eV, Ev=-7.6332 eV
- Going from GaN into AlGaN: nominal electron upward Ec=+0.2232 eV, hole downward Ev=0.0956 eV.
- Going from InGaN into AlGaN: nominal electron upward Ec=+0.6297 eV, hole downward Ev=0.2698 eV.
Neither is the actual 2D lateral barrier under bias. Do not claim physically validated sidewall confinement from numbers alone. Recombination and strain/polarization are model-dependent.

### Practical design decision
- The `Bspan=3, xAlB=0.15, Wedge=0.1um` case is an INITIAL PROPOSED geometry/material-substitution screening candidate, not a proven optimal design and **not yet launched**; `Bspan=0` with same sidewall trap and frozen source/mesh is the proper control. `Bspan=1` is a candidate for localization-range sensitivity, after basic smoke.
- `Bspan>0` changes material in the lateral 100nm QW Edge, i.e. 5% of 2um half QW lateral width; compare corrected active region integral and absolute radiative emission at matched current as well as defect trap SRH, band-edge lateral cutlines and current crowding.
- Previously audited `AlGaN` params have fixed scalar Eg0/Chi0 without explicit composition-dependent interpolation visible in displayed section. Don't vary `xAlB` as if bandgap/affinity automatically recalibrate; inspect runtime mole-fraction interpolation in T-2022.03 effective material parameters before alloy sweeps.
- No TCAD code, SDevice input, new SWB project or simulation modified. Must check final Baseline frozen status/source provenance before independent Project B clone.
- Today's prep work is now sufficiently defined: await verifiable freeze; then clone preserved baseline into independently named Project B, run separate preprocess/SDE mesh smoke for Bspan=3, inspect AlGaN Edge region xMoleFraction and new lateral Ec/Ev and polarization before running 3.6V ON trap comparison.

## 2026-10-22 — V2.1 n2 hDensity QW-resolved Cutline (OBSERVED SCREENSHOT; QUANTITATIVE PEAKS ESTIMATED)
- User screenshot of `n2_end_des` Cutline_Y hDensity at lateral Y~1.3um, depth X~0.14–0.29um, log density shows 4 QW-aligned sharp peaks increasing toward deepest QW4. Approx graph-read peaks QW1~9e18, QW2~1e19, QW3~2e19, QW4~8e19 cm^-3, locations X~0.190/.215/.240/.265um respectively (approximate, not measured numeric extraction). QW4 maximum hole density along this line visibly highest.
- The prior PLT n2 QW4 radiative share ~99.9688% remains separately OBSERVED. Elevated holes at QW4 plausibly correlate but do not establish cause of integrated light distribution: electron density, overlap and local recombination coefficients need examination. This is a single interior cut, not entire 2D sidewall or experimental calibration. Next read-only eDensity same cut; no TCAD changes.

## 2026-10-22 — 주수빈 Project B AlGaN material / interface parameter block read (OBSERVED; sweep model warning)
- Source: user terminal `sed -n '108,176p' pp2_des.par` at school-server `CMP_BASELINE_2.0.0_V2` (existing Bspan=0 baseline). `Material="AlGaN"`: Bandgap `Eg0=3.7564eV`, `Chi0=3.8768eV`, `alpha=1.043e-3`, `beta=925`, `Tpar=300K`; ConstantMobility `mumax=300,10`; Scharfetter `taumin=0,0`, `taumax=1e-7,1e-7`, `Nref=1e16`, `gamma=1`; Radiative `C=2e-11`; Auger `A=5e-31,5e-31`; PDopant and pMagnesium ionization species definitions, each `E_0=0.2eV`; ThermionicEmission Formula1 specified for InGaN/GaN, AlGaN/GaN, AlGaN/InGaN interfaces. User text, not project B runtime evidence.
- INTERPRETATION: `Eg0` at `Tpar=300K` is reference-temperature parameter according to older Sentaurus UG; actual polarization, band offsets (Ec/Ev), and carrier injection are NOT validated from these scalars. Doping-dependent Scharfetter lifetime reduction cannot be inferred from parameters alone without enabled recombination dependence. `xAlB=0.15` was observed in pp1_dvs.cmd previously, but this par block shows only scalar Eg0/Chi0 and no explicit mole-fraction interpolation terms; **do not sweep xAlB and assume the material bandgap/affinity follow x** without checking effective per-region material parameters and SDevice material DB/interpolation method. Prioritize x=.15 fixed for initial structural pilot and verify parameterization before Al-fraction DOE.
- NEXT READ-ONLY: `sed -n '1,85p' pp2_des.par` to view GaN/InGaN bandgap/electron affinity and determine nominal heterointerface offsets and material assumptions. Confirm actual effective Ec/Ev using SVisual *after separately versioned Project B has run*. Existing baseline untouched; Project B runs only after Baseline verified freeze.

## 2026-10-22 — JuSubin Project B SDevice material-interface model declarations observed (SERVER OUTPUT, NO B RUN)
- User provided read-only `grep -nEi 'AlGaN|Piezoelectric_Polarization|Thermionic|MoleFraction|BandOffset|Bandgap' pp2_des.cmd pp2_des.par | head -n 90` from actual server `CMP_BASELINE_2.0.0_V2`.
- OBSERVED: `pp2_des.cmd` line21 `Piezoelectric_Polarization( strain activation=0.5 )`; lines24-26 `Physics (MaterialInterface="InGaN/GaN") { Thermionic }`, `AlGaN/GaN`, `AlGaN/InGaN`. Lines59-67 requested `ConductionBandEnergy`, `ValenceBandEnergy`, `BandGap`, `ElectronAffinity`, `xMoleFraction` plot outputs. `pp2_des.par` line112 `Material = "AlGaN" { Bandgap {...}` start, lines166/169/172 `ThermionicEmission { Formula = 1 }` under relevant interface sections (verify exact headers via expanded excerpt).
- Inference limited: these are present in baseline preprocessed n2 deck with **Bspan=0**; they DO NOT confirm correctness or runtime application of newly introduced lateral AlGaN interfaces at Bspan>0, orientation-dependent polarization charge, model parameter suitability, or Project B performance.
- NEXT READ-ONLY: `sed -n '1,34p' pp2_des.cmd` and `sed -n '108,176p' pp2_des.par` to inspect effective AlGaN Bandgap, electron affinity, alloy interpolation and all Thermionic context. No code changes and no Project B simulation until verified Common Baseline freeze.

## 2026-10-22 — 주수빈 Project B actual Al mole fraction verified (OBSERVED USER TERMINAL; NO RUN)
- User ran grep on actual school-server V2.1 preprocessed SDE `pp1_dvs.cmd`. Some shell commands were concatenated (`pp1_dvs.cmdsed`) producing harmless grep No such file messages, but an independent `grep` returned actual line-number values: line32 `(define (P lat dep z) (position dep lat z))`; line39 `Wedge=0.1 um`; line42 `xIn=0.15`; line43 `xEBL=0.15`; line44 `xAlB=0.15`; line99 `MF_AlB` uses `xMoleFraction xAlB`. Existing Bspan=0 confirmed in prior `pp1_dvs.cmd` line45.
- OBSERVED design candidate means when changing Bspan to 1/2/3 in a *future cloned project*, selected 100nm-wide QW/Barrier Edge semiconductor material can become Al0.15Ga0.85N. Baseline remains Bspan=0 (no additional edge heterobarrier).
- DERIVED geometry under existing 2um Half width: Clean 1.895um, Edge 0.1um, Damage 0.005um; replacement of QW Edge InGaN by AlGaN for Bspan>0 corresponds to 5% of original lateral QW width (0.1/2.0); actual radiative volume, output IQE, carrier confinement, band profile and input equality still unverified. 5nm Damage stays host material in SDE, but carrier access can change. This change is not an exterior deposited passivation film.
- PROPOSED next gate: clone only after verified Baseline freeze; use Bspan=0 control and a single isolated Bspan candidate at xAlB=.15 Wedge=.1um, geometry/mesh and composition smoke first. Bspan3 provides the fullest uninterrupted QW+GaN barrier Edge material conversion among coded choices, but more AlGaN interfaces/injection impacts; neither mechanism nor improvement established. Need verify material parameters, potential interface polarization/strain, QW radius/effective width and trap partition. Do not execute on historical baseline.

## 2026-10-22 — n2 hDensity enlarged QW map still not quantitatively diagnostic (OBSERVED)
- User screenshot n2_end_des hDensity log global legend ~1e-30–8.279e19 cm^-3, four QW strata visibly separated in depth X~0.17–0.27um, but camera ROI lateral Y~1.0–1.65um excludes actual sidewall. Image cannot establish QW4 hDensity dominance or reproduce specific per-well carrier densities; broad 50-order magnitude color legend is not numeric field extraction.
- Next use Sentaurus Visual Cut Y at Y~1.3um to produce hDensity vs depth X along MQWs, then compare eDensity at same cut if needed. Existing PLT radiative QW4 dominance independent of untested carrier mechanism. No TCAD edits/reruns.

## 2026-10-22 — JuSubin Project B material-substitution, region and mole-profile code observed (OBSERVED USER TERMINAL, NO RUN)
- 주수빈 학교 서버 실물 `CMP_BASELINE_2.0.0_V2/pp1_dvs.cmd` lines60–145 발췌: stack pCap0.020, pGaN0.120, EBL0.026, B0..B4(each0.022), QW1..4(each0.003), nMesa dEtch. base-mat: qw→InGaN, ebl→AlGaN, else→GaN.
- `in-Bspan?` is exact layer-selection logic: 1→QW1..4, 2→QW1..4+B1..B3, 3→QW1..4+B0..B4. `edge-mat` sets selected Edge layers to AlGaN. `mC=(base-mat role)`, `mE=(edge-mat name role)`, `mD=(base-mat role)`: selected Edge material changes but Clean and Dmg host material stay as baseline. `rect 0..Xe, Xe..Xd, Xd..Xs` creates all three regions at each layer; `dope-region` uses original role-based host dopant in Edge.
- `MF_AlB` constant `xMoleFraction=xAlB` in `mole-region` for AlGaN with role≠ebl; existing EBL uses separate `MF_EBL=xEBL`. **Actual numerical xAlB, xEBL, xIn and all other variables were NOT in lines60–145, still require earlier pp1_dvs.cmd header.**
- Verified geometry is in-mesa host semiconductor Edge replacement, NOT added exterior conformal sidewall coating. Existing InGaN QW Edge area becomes AlGaN, potentially changing emissive area, carrier injection, band interfaces/polarization; unchanged 5nm Dmg physical region does not mean recombination unchanged under applied bias. No performance conclusion.
- NEXT: READ-ONLY `sed -n '23,59p' pp1_dvs.cmd` plus `grep -nEi 'xAlB|xEBL|xIn|MF_AlB|define.*P' pp1_dvs.cmd` to verify active composition values and coordinate transform; no file edits, no Bspan>0 run until baseline freeze and isolated test. Bspan3 continuous MQW+all barriers is a **PROPOSED candidate**, not decided or demonstrated superior; Bspan1 limited-scope alternative.

## 2026-10-22 — V2.1 n2 hDensity screenshot received; carrier-profile gate still open (OBSERVED)
- User SVisual image: `n2_end_des` hDensity logarithmic map, legend ~1e-30 to 8.2788e19 cm^-3 and Y~0–2um; X vertical view far larger than MQW ~0.17–0.27um, preventing individual QW carrier assessment. Full-domain maximum should not be treated as any QW density. No finding of the cause of ~99.97% QW4 radiative integral share.
- Next narrow vertical X~0.14–0.29um at entire 2um Y width, compare QW1–4 hDensity; then eDensity same view if needed. Still separate current-normalization/circular Full/Half model limitations. Existing output untouched.

## 2026-10-22 — JuSubin Project B active V2.1 Bspan/Edge code hooks verified (OBSERVED USER TERMINAL)
- User ran READ-ONLY `grep -nEi 'Bspan|Wedge|Wdmg|AlGaN|Aluminum|Edge_|Dmg_' sde_dvs.cmd pp1_dvs.cmd | head -n 140` in actual school server directory `/user/semi/semi437/CMP_BASELINE_2.0.0_V2`; source and preprocessed SDE printouts matched semantic definitions.
- OBSERVED `sde_dvs.cmd`: Wdmg=0.005um (line38); Wedge=`@Wedge@` line39; Bspan=`@Bspan@` line45; `Xd=Xs-Wdmg`, `Xe=Xd-Wedge` lines54–55. Actual `pp1_dvs.cmd` has Wedge=0.1um and Bspan=0 (lines39,45).
- OBSERVED documented mapping: `Bspan=0` baseline no new lateral AlGaN edge; Bspan1 -> Edge of QW1–4, Bspan2 -> Edge of QW1–4 plus B1–B3, Bspan3 -> Edge of QW1–4 plus B0–B4; explicit `in-Bspan?` function and conditional `AlGaN` material selection lines80–89. `MF_AlB` material profile for selected AlGaN edge referenced at line112; value/composition and actual geometric/electrical interpretation are UNVERIFIED. `Edge_`/`Dmg_` region dynamic names lines128–129; Edge keeps host doping by source comment at line133.
- INTERPRETATION: This is a PREWIRED lateral **material substitution** in QW and optionally GaN barrier EDGE regions, **not proof of a deposited outside coating**, unchanged active/emissive area, polarization consistency or viable physical performance. Baseline unchanged, no Bspan>0 preprocessing or RUN tested. Potential material-replacement/polarization/offset impacts are open review items.
- NEXT FIRST: read-only `sed -n '65,145p' pp1_dvs.cmd` to obtain `base-mat`, `in-Bspan?`, actual "MF_AlB" definition/use and `make-layer` region geometry; if Al mole fraction outside displayed block then grep `MF_AlB|MoleFraction|Aluminum|xAl` in pp1_dvs.cmd. Verify sidewall and vertical extents before choosing a Project B test condition. Do not edit V2.1 or start Project B runs pending frozen baseline.

## 2026-10-22 — V2.1 Xs relation and source top-contact coverage established (OBSERVED, MODEL AREA CONDITIONAL)
- User actual pp1_dvs.cmd grep: Wshelf=0, Wedge=0.1um, Xs=Wm/2, Xd=Xs-Wdmg, Xe=Xd-Wedge, Xend=Xs+Wshelf (lines37/39/53–56). Combined with previously observed top anode Clean/Edge/Dmg contacts and mesh bbox width 2um, this supports intended 2um planar Half domain contact full-span. Wm/Wdmg literals not printed in this grep, so avoid claiming their numerical values newly reverified from this excerpt.
- Given both n2/n6 have no explicit AreaFactor/Cylindrical in scanned runtime .cmd/.par, and Sentaurus Training default 2D effective width 1um, conditionally equivalent J 3.6V: n2 1.823642625 A/cm2; n6 0.4609853855 A/cm2. This is a 2D planar proxy, NOT certified J of a 4um circular mesa and NOT a validation of MQW transport or IQE.
- Area/control inspection ready to move on; next inspect actual SVisual `hDensity` and `eDensity` around MQW/QW4 (if fields exist) to check unusual QW4 localization. Retain original converged Half; Full/Half separate comparator required. No source/run edit.

## 2026-10-22 — Team next-phase assignment specified; Project B preparation started (USER PLAN; NO NEW RUN)
- User plan after Baseline freeze: 이택규 Project A(GaN:C); 주수빈 Project B(localized lateral AlGaN). Not evidence of completed freeze today, Lee's direct agreement, or any Project A/B simulation.
- JuSubin now working on Project B read-only physical design prep, SDE Bspan/region mapping, electron/hole band-offset/polarization verification, minimum pilot/DOE plan; see `members/JuSubin/PROJECT_B_PLAN_20261022.md`. Existing V2.1 and Lee final validation remain untouched.

## 2026-10-22 — V2.1 anode/cathode contact source inspected (OBSERVED SDE, NUMERICAL SPAN STILL PENDING)
- User `pp1_dvs.cmd` lines 150–168: anode contact assigned to three p+ cap top edges (Clean/Edge/Dmg), sampled at 0.5Xe, 0.5(Xe+Xd), 0.5(Xd+Xs); code notes "whole mesa top". Cathode branch with Cath!=1 assigns bottom edge midpoint 0.5Xs, optional extra shelf part only for Wshelf>0. Earlier observed Cath=0, Wshelf=0.
- Confirms source intent and contact segmentation, not yet actual numerical Xs/Xe/Xd or post-mesh effective contact length. Planar 1um default depth and 2um top width yield provisional J_n2=1.82364 / J_n6=0.460985 A/cm2 at 3.6V (Synopsys training for AreaFactor default), not certified circular-device J. Need close Xs geometry with brief grep before advancing. Existing TCAD unchanged.

## 2026-10-22 — V2.1 AreaFactor override negative search and provisional planar J (USER REPORTED; CONDITIONAL)
- 사용자 후속 `grep -niE 'AreaFactor|Cylindrical|CoordinateSystem' pp2_des.cmd pp6_des.cmd pp2_des.par pp6_des.par` 무출력 보고. 두 노드 preprocessed decks에서 해당 명시적 override는 발견되지 않음. 기존 로그 `CurrentPlot` µm 메시지는 적분 단위일 뿐.
- 일반적인 Sentaurus 2D default effective depth=1um (Synopsys training)과 simulated Half lateral contact width=2um 가정: effective planar area 2um²=2e-8cm². 3.6V n2 raw current 3.64728525e-8 => provisional J=1.823642625 A/cm²; n6 9.21970771e-9 => 0.4609853855 A/cm². 실제 원형 4um LED 성능/물리적 J 확정 아님. 상단 contact span, current units and comparator geometry must still be considered.
- No TCAD edits or simulations. Next validate anode contact span read-only, then physical assessment and independent Full/Half comparator.

## 2026-10-22 — V2.1 current normalization gate: explicit AreaFactor not found (OBSERVED, UNRESOLVED)
- User terminal searched `pp2_des.cmd pp2_des.par n2_des.log n6_des.log` for `AreaFactor|current unit|length unit|A/cm|A/um`; only log line297 in both n2 and n6: `Use length unit of micrometer during currentplot integration.`
- This documents CurrentPlot integration length, not terminal-current unit or device-area definition. Absence of printed explicit AreaFactor in searched files does not independently validate A/cm² for 4um circular LED. Verify n6 preprocessed cmd/par and coordinate/cylindrical settings, plus Sentaurus default 2D width and contact area. Prior 3.6V terminal raw values remain OBSERVED; absolute J UNRESOLVED. No code/run change.

## 2026-10-22 — V2.1 n6 radiative spatial plot captured (OBSERVED; COMPARISON PENDING)
- Sentaurus Visual user screenshot shows `n6_end_des` with `RadiativeRecombination`, depth X~0–0.45um and lateral Y~1.2–2um. Horizontal MQW radiative bands, prominent deep band ~X0.26um; legend upper value ~5.02e24 cm^-3 s^-1.
- Observation is spatial/qualitative only. Prior n2 screenshot exists, but common legend range/ROI comparison is not demonstrated; n6 screen alone does not establish causal spatial trap suppression, per-QW integrals, the bias stored in the TDR, calibrated current density, or matched-current IQE. Next controlled plotting + current units/AreaFactor + separate Full/Half validation. No code/run changes.

## 2026-10-21 — V2.1 OFF/ON trap-output controlled comparison verified (OBSERVED)
- n2 3.6V `IntegrTrap_all eGapStatesRecombination` raw=1.17883032026416e6, n6 raw=1.98258247754075e22. OFF is nonzero but ~1.68e16× smaller. Under conditional q×1e−12 conversion n2 trap=1.888694e−25 terminal equivalent (5.18e−18 fraction), n6 trap=3.176447e−09 (34.4528% fraction). n6 standard 3-channel plus trap ~99.99904% current closure.
- Controlled trap split now supported by both preprocessed deck and actual outputs; still NOT proof of physical mechanism, true calibrated device efficiency, matched-current results or AreaFactor normalization. Continue broad Half current-density/physical plausibility gate, then independent professor-requested Full/Half comparison. No TCAD edits.

## 2026-10-21 — V2.1 n6 3.6V whole-device recombination+Trap balances terminal current (OBSERVED WITH CONDITIONAL UNIT CONVERSION)
- n6 final `IntegrTrap_all eGapStatesRecombination`=1.98258247754075e22, `IntegrRad_all`=2.55552035945039e22, `IntegrSRH_all`=4.32337288643595e21, `IntegrAug_all`=7.83993596604716e21 raw PLT.
- Using PLT ×1e−12 conversion supported numerically by earlier n2 SVisual ROI and elementary charge, total non-trap Rad+SRH+Aug equivalent=6.043171931e−09 (65.546% of measured I=9.21970771e−09), trap equivalent=3.176447320e−09 (34.453%); sum=9.219619252e−09, ~99.99904% of terminal current. Prior QW-only missing ~34.48% is numerically explained by Trap plus tiny extra-QW channels.
- **Do not infer** absolute IQE, causal explanation of 74.72% current reduction or equal-current performance. Units/AreaFactor still not independently checked; n2 IntegrTrap_all comparison pending. Half still in validation, Full/Half after that, no rerun/edit.

## 2026-10-21 — V2.1 n6 최종 3.6V Trap 포함 전체 재결합 수지 확인
- User-observed n6 PLT: IntegrTrap_all=1.98258247754075e22, global Rad=2.55552035945039e22, SRH=4.32337288643595e21, Auger=7.83993596604716e21 (raw). With q and 1e-12 numerical conversion, summed 4channel equivalent current=9.21961925e-09, n6 terminal I=9.21970771e-09; balance=99.99904%, residual=0.00096%. Trap contribution ~34.4528% I. This closes n6 charge/recombination budget numerically; NOT independent physical calibration, AreaFactor verification, or proof trap causes I reduction.
- Continue broad audit: n2 global trap/channel control, current normalization and extreme QW4 recombination dominance; then separate Full/Half comparator as professor requested. TCAD unchanged.

## 2026-10-21 — V2.1 3.6V n2/n6 PLT direct quantitative data check (OBSERVED)
- Both terminal currents balance to displayed precision and displacement=0: n2 anode+3.64728525e-08, cathode−3.64728525e-08; n6 anode+9.21970771e-09, cathode−9.21970771e-09 at 3.600V. Equal-voltage n6/n2 current 25.278%; raw 2D current normalisation AreaFactor not yet independently validated.
- 12 QW-region integrations from PLT: n2 Rad1.52410078e23, SRH1.25388758e22, Aug6.26565608e22, three-channel fraction Rad66.962%; n6 Rad2.55545394e22, SRH4.31092452e21, Aug7.83986116e21, Rad67.774%. ON radiative rate only 16.77% of OFF, despite ~0.812pp higher internal three-channel fraction; cannot infer device IQE improvement or equal-current effect.
- PLT raw ×1e−12 matches earlier SVisual n2 units numerically; q×converted QW 3-channel sum / terminal I ~99.98% n2 and 65.52% n6. Possible unaccounted sidewall trap/other QW-external channels n6; identity unresolved. Need extract IntegrTrap_all and device-wide channels; check real 2D unit definitions. Python post-print NameError harmless. No code/sim change.

## 2026-10-21 — V2.1 n2 .plt contains terminal currents and region-resolved recombination integration metadata (OBSERVED)
- n2_des.plt DF-ISE xyplot header reports anode/cathode terminal currents (electron/hole/displacement/total), voltage and QW1..QW4 Clean/Edge/Dmg integrals for Radiative, SRH and Auger, EBL/trap integration outputs. Potentially use existing .plt to quantitatively verify recombination without manual SVisual, provided data columns and units genuinely populated.
- pp2_des.cmd File/Electrode/Physics checks consistent with previous review: both electrodes initial 0V, global Fermi, NoBandGapNarrowing, HighFieldSaturation, SRH/Radiative/Auger, Mg/PDopant incomplete ionization, polarization activation0.5 and explicit 3 heterointerface Thermionic physics blocks. n6 runtime Thermionic Formula1 and identical pp2/pp6 parameter file reconfirmed.
- Data values, current 2D units/AreaFactor, full J-V and IQE remain UNRESOLVED. No model changes/run.

## 2026-10-21 — V2.1 n2/n6 parameter-file diff 동일 (OBSERVED; COMPARISON SETUP GATE PASSED)
- `diff -u pp2_des.par pp6_des.par | head -n 80` output blank (user pasted terminal); preprocessed .par contents no differences observed. Existing full 76-line .cmd diff showed only 13 damaged-region SideTrap `Conc=0` n2/`Conc=1e18` n6 and node-specific input/output/checkpoint names; global model/solver/mesh and terminal target equal. Both n2/n6 logs confirm thermionic electron+hole Formula1.
- Thus **input-control equivalence for ON/OFF comparison** supported. Cannot claim model calibration, current-density scaling, true 3.6V TDR bias, matched-current IQE or experimental validation. Next terminal I–V/current unit AreaFactor audit, n6 QW recombination. No code edits/run.

## 2026-10-21 — V2.1 n2/n6 command deck equivalence except Trap concentration (OBSERVED)
- Full 76-line diff -u pp2_des.cmd pp6_des.cmd supplied. Both same Grid=n1_msh.tdr, physics/electrode/solver/bias settings, except 13 Dmg region SideTrap Conc=0 vs 1e18. Other changes are input par path, output filenames and checkpoint prefixes. Material .par equivalence pending.
- n2 and n6 runtime logs both report Thermionic emission for electron/hole across heterointerfaces, Formula1 override. Physical carrier injection, AreaFactor and 2D current normalization remain unverified.
- Half V2.1 outputs preserved; Full comparator only after Half verification.

## 2026-10-21 — V2.1 Thermionic n2 runtime confirmed, ON/OFF entire-diff pending (OBSERVED)
- 실제 `n2_des.log`: `With Thermionic Emission at heterointerfaces for electrons and holes` 3줄과 `ThermionicEmission: Formula = 1, instead of: 0 [1]` 3줄 존재. n2에서 모델 실행 인식은 CONFIRMED BY SHARED LOG EXCERPT. 모델 물리 타당성은 별개.
- `diff -u pp2_des.cmd pp6_des.cmd | wc -l`=76, 실제 변경 hunk 미제공. ON/OFF deck 완전 동일성은 미확인. `AreaFactor` keyword n2 log grep 매치 없음; 실제 전류 정규화 아직 미확인. No source/run changes.

## 2026-10-21 — 이택규 V2.1 n2/n6 active preprocessed physics/trap configuration (OBSERVED DECK; RUNTIME/UNIT GATE OPEN)
- 실제 사용자 터미널 `pp2_des.cmd`/`pp6_des.cmd` grep output: Both explicitly include `Recombination(SRH Radiative Auger)`, Mg+PDopant incomplete ionization, `Piezoelectric_Polarization(strain activation=0.5)`, recombination/gap-state field outputs.
- n2 `SideTrap` on all 13 Dmg regions (pCap, pGaN, EBL, B0..B4, QW1..4, nMesa) has Conc=0; n6 corresponding 13 regions Conc=1e18, identical displayed energy reference 0.75 from valence band and capture cross sections 1e-15. EdgeTrap in both conditions Conc=0 with 0.9 from valence band. Not a carbon implantation physical profile.
- Full pp2/pp6 diff and SDevice runtime model summary still need audit; AreaFactor/ThermionicEmission absent from currently displayed keyword grep, **do not assume enabled or disabled**. Contact J normalization and actual QW transport physical calibration unresolved. Previous Half mesh outlier flagged but not current gate blocker. No edits/run.

## 2026-10-21 — 이택규 V2.1 actual geometry and generated mesh quality gate (OBSERVED/UNRESOLVED)
- SDE confirms 2um half width, 4.288um vertical depth, 4×3nm QWs, 5nm damaged sidewall, top pCap anode and bottom nGaN cathode. Mesh generator successfully saved n1_msh.tdr: 62529 points, 123917 elements, bbox 4.288×2um², area 8.576um².
- Mesh quality flagged: minAngle 0.0167024deg, min edgeLength 1.95312e-05um=0.0195312nm near (depth0.0041875,lateral1.89501)um; active `Xe=1.895um` (Clean/Edge). Need actual SVisual local triangle geometry/quality check; convergence error has **not** been established.
- Explicit user sequencing: complete original Half verification before creating/launching Full-vs-Half comparator. No Full run yet, existing Half code/results preserved.

## 2026-10-21 — 새 Full/Half validation gate (PROPOSED, USER-REPORTED PROFESSOR FEEDBACK)
- 교수 피드백(사용자 전달): 기존 2um Half로 논문 주장을 하려면 원형인 4um Full 결과와 전류밀도/재결합 및 공간 대칭성 정량 비교가 필요. 현재 Full-to-Half 등가성 **UNRESOLVED**. 구 V2 `_Copy`는 Full 대조군이 아니라 shelf 유지 half 계산.
- `pp1_dvs.cmd` 실제 서버: Wshelf0, Wedge0.1um, Bspan0, Cath0. Mesh file `n1_msh.tdr` 약 2.0MB 존재 Oct14 13:43; element quality/mesh convergence 미확인.
- 다음: SDE geometry, contacts, midplane symmetry 확인 후 독립 Full 만들고 3.6V까지 NtSide0 우선 비교; 2D AreaFactor 확인 후 I_full/2I_half 및 J-V/QW 재결합, NtSideON 반복. 아직 실제 Full simulation 미실행; baseline freeze 보류.

## 2026-10-21 — 이택규 V2.1 실제 SDE Mesh 설정 추가 확인 (OBSERVED SOURCE; VALIDATION PENDING)
- 실제 서버 제공 `CMP_BASELINE_2.0.0_V2/sde_dvs.cmd` 발췌: x=depth/y=lateral, full mesa 4um/half 2um, sidewall damage 5nm, `Wshelf=0`, `Cath=0`. `RS` window-based refinement에서 QW depth max 0.3nm, active depth max 1.5nm, heterointerface depth max 0.2nm, damaged-sidewall lateral max 0.5nm, Bulk max 250nm. 3nm well/0.3nm ≈10 및 5nm damage/0.5nm≈10은 설정상 기대값일 뿐 생성 mesh count 아님.
- `R_sh` shelf-corner window는 여전히 정의됨. 영향 여부 미확인. preprocessed `Wedge/Bspan`, `n1_msh.log`/실제 mesh, mesh convergence, 3.6V transport consistency 모두 미검증. 새로운 오류나 물리적 baseline 확정 아님. 코드/런 미변경.

## 2026-10-15 — V2.1 n2 MQW 3-channel integrals OBSERVED, physics gate open
- 주수빈 SVisual 실제 출력 동일한 Clean/Edge/Dmg QW1..4 총 12 ROI (Domain=0.02399999 um²): Rad 1.524099e11, SRH 1.253894e10, Auger 6.265625e10 s^-1 um^-1. Derived 3-channel QW radiative fraction 66.9624%, SRH 5.5091%, Auger 27.5285%. QW4의 극단적 편중, 높은 Auger, current balance/AreaFactor/실제 n2 TDR bias 등 검증 필요. n6 적분 대기. This is not calibrated device IQE.

## 2026-10-15 — 주수빈 n2 MQW SRH 적분 관찰 (OBSERVED)
- V2.1 SVisual n2_des srhRecombination 12 QW ROI Total Integral=1.253894e10 s^-1 um^-1, Domain=0.02399999 um²; QW4 98.6438%. 앞선 Radiative=1.524099e11. 두 채널 radiative share≈92.40% (not IQE). Auger/n6 미측정, AreaFactor와 TDR 최종 bias 미확인.

## 2026-10-15 — V2.1 n2 4QW Radiative 적분 첫 확보 (OBSERVED; SRH/Auger pending)
- 출처(OBSERVED): 주수빈이 2026-10-15 실제 Sentaurus Visual `Dataset: n2_des`, `Field: RadiativeRecombination`, `Regions of Dimension 2`의 Field Integration 출력 전체를 채팅에 제공. `Clean_QW1..4`, `Dmg_QW1..4`, `Edge_QW1..4` 총 12개 물리 영역이 확인됨. `Total Integral = 1.524099e+11 [s^-1*um^-1]`, `Total Domain = 2.399999e-02 [um^2]`; 12개 개별 값의 합 = 1.52409866249133e11 (출력 반올림과 일치).
- QW별 세 영역 합계(표시 정밀도): QW1=1.884852e6, QW2=2.718766e6, QW3=4.298663e7, QW4=1.52362276e11 [s^-1*um^-1]. QW4 비중 ≈99.9688%. 공간적 방사 재결합 분포일 뿐 IQE가 아님. QW4 우세의 수송/전자·정공 주입 물리 원인은 미확인.
- 각 Clean 합계≈1.44408491777e11, Edge≈7.62036249754e9, Dmg≈3.81011974593e8; 과거 `Dmg_QW14` 사용자 간략 표기와 달리 실제 적분에서 `Dmg_QW1..4` 개별 이름 확인. n6, SRH/Auger 및 3.6V에 대응하는 TDR 최종 저장점·물리 모델/AreaFactor 미검증.
- 다음: 동일한 12개 ROI로 **n2 SRH** 적분 (`Total Domain` 동일 확인), 이후 Auger 적분하고 n6 반복. `Radiative/(Radiative+SRH+Auger)`는 정의 한정의 QW 내 비율이며 전류/누설/Trap 생성·재결합 수지 별도 검증 전 물리적으로 확정된 IQE 또는 matched-current 성능 차이가 아님. 코드/시뮬레이션 변경 없음.

## 2026-10-15 — V2.1 n2/n6 3.6V 실행 완료 직접 터미널 확인 (OBSERVED, 물리 검증 계속 UNRESOLVED)
- 근거: 주수빈이 2026-10-15 실제 학교 서버에서 복사한 읽기 전용 출력. 경로 `/user/semi/semi437/CMP_BASELINE_2.0.0_V2`; `cat n2_des.sta n6_des.sta`에서 두 노드 모두 `done`; `grep '^ *anode' n2_des.log | tail -3` 마지막 (3.576V,2.424e-08), (3.592V,3.180e-08), (3.600V,3.647e-08); n6 동일 전압에서 7.077e-09 / 8.433e-09 / 9.220e-09 (SDevice raw terminal total-current log values).
- 파일 존재: n2_des.plt 293K, n2_des.tdr 21M (Oct14 15:44); n6_des.plt 295K, n6_des.tdr 23M (Oct14 17:43). 출력 시점 및 최종 전압 기록은 사용자가 직접 제시한 실제 파일/로그 텍스트로 **OBSERVED**. 이는 종전의 Claude 단독 RUN 전사 근거를 강화함.
- 동일 3.6V n6/n2 raw terminal current ratio = 9.220e-09/3.647e-08≈0.2528. 진정한 QW 주입/효율/트랩 효과 원인, 2D A/µm/AreaFactor 정확한 설정, TDR가 목표 3.6V 최종 저장본인지, 활성 코드 Wshelf·PolAct·접촉 설정은 아직 **UNRESOLVED**.
- 원본 소스/실행 변경 없음. 다음은 TDR 저장 시점·활성 덱 정의와 SVisual ROI·물리 필드 확인 후 QW별 Radiative/SRH/Auger 적분; 단일 전압에서 IQE causality 단정 금지.

## 2026-10-15 — Baseline V2.1 working structure 3.6V endpoint (USER-REPORTED RUN; physical baseline UNVALIDATED)
- **최신 사용자 전달 Claude 서버 실행**: `CMP_BASELINE_2.0.0_V2`에서 shelf 제거(`Wshelf=0`), shelf region·바닥 cathode 제거, PolAct=0.5, 기본 solver(Iterations20/NotDamped50, PARDISO 없음)로 n2 NtSide=0 및 n6 NtSide=1e18 모두 **3.600V 도달**. 조건부 half-width 2µm 기준 `I_total`=3.647e-08/9.220e-09 A/µm, J=1.8235/0.4610 A/cm², `didn't converge` 0/1회. 수치 출처는 Claude 보고이며 **GPT에서 서버 원본 로그 미검증**.
- **대조:** shelf 유지+PolAct=0 `CMP_BASELINE_2.0.0_V2_Copy`는 n2/n6 2.069/2.036V에서 정체. 분극 제거 단독 해결 가설은 지지되지 않음; shelf 제거와 cathode 경계조건 변경을 하나씩 격리한 인과 실험은 아님. 구체적 수치 불안정 원인 미확인.
- **의사결정(이택규/Claude 보고):** shelf 없는 **V2.1을 작업용 Baseline 구조로 채택**. 기존 shelf V2 수렴 실패한 계보는 현 검증 흐름에서 사용하지 않음. **Common Baseline 물리·효율 검증/정식 freeze 아님**.
- **최신 blocker:** 활성 deck/AreaFactor·contact·mesh 대조, 3.6V QW·EBL·측벽 recombination 및 누설/current balance, `bl2_check.py` IQE 계산 정의 확인, NtSide ON 전류 25.3%의 원인, 문헌 I–V 대비 turn-on, 구조 변경의 A/B lateral physics 적합성 검증 필요. 3.6V 도달 = 동작 타당성 검증 완료 아님.
- **다음:** V2.1 실제 pp/log/.plt 검증→ J–V/지역별 적분·동일전류 비교→ 기준 논문 I–V → 검증 통과 시 S3 PolAct1.0, A/B pilot; 필요 시 Save/Load 확인 후 복사본에서 4–5V 확장. [근거 #02](members/LeeTaekGyu/LOG_20261015_02_baseline_v2_1_shelf_removal.md).
- 과거 CAL, POL50, Half+Coarse 5V 수치·이슈는 독립 계보로 유지함. 학교 서버 실제 코드 수정 없음.

## 2026-10-13 — 이택규 Claude V2 독립 수치·물리 검토 (GPT ANALYSIS / USER-REPORTED RUN3)
- 사용자 전달 Claude 설명: run1 2.31V 도달 후 QS Newton 진동, run2 2.070V 조기 종료, **run3는 Claude가 수정한 복사본**에서 `Method=Blocked, SubMethod=ParDiSo, NumberOfThreads=4, Iterations=20, NotDamped=50, ExtendedPrecision` 설정으로 실행 중이라고 보고됨. **새 복사본의 원본 pp*/log 및 성공/개선은 직접 검증되지 않음**.
- 독립 검토(해석, 결과 아님): QS MaxStep는 V가 아닌 정규화된 t에 작용하므로 stage 2.0→3.6V의 MaxStep 0.01은 최대 0.016V, 0.02는 0.032V, MinStep 1e-6은 1.6 microV. 2.3V 수렴은 스텝 크기/수치 stiff 문제 가능성 높으나 물리 원인 미확정. `NotDamped=50>Iterations=20`은 기본적으로 Bank–Rose damping을 지연시키지만 Sentaurus 교육자료는 QS에서 작은 스텝을 일반적으로 우선하므로 '오류'로 단정 금지.
- Sentaurus 교육자료 `sd_6`에 따라 CNormPrint/NewtonPlot 좌표로 실패 방정식/영역을 확인. 사용자 서버 n2 파일 목록에는 `n2_des_min_des.tdr` 존재하므로 near-MinStep 자동 진단과 관계 있을 가능성(확정 전 로그 확인). 저밀도 `HighFieldSaturation` driving-force smoothing은 **실제 electron/hole 저밀도 수치 불안정이 확인되는 경우만** 제안.
- `Method=Blocked, SubMethod=ParDiSo`는 mixed-mode에 적합; standalone device면 `Method=ParDiSo`가 교육자료 예시. `ExtendedPrecision`은 III-N에서 권장되지만 PARDISO 4-thread와 조합 시 병렬 성능이 저하될 수 있음. `Iterations=20` 일반적으로 합리적. T-2022.03 UG p221/1070 사용자 인용은 원문 직접 미대조.
- 2.31V J≈1.3e-6 A/cm2 및 국소 이상계수≈1.6이 3.6V에서 J>1A/cm2 증거는 아님: 300K/고정 n=1.6 가정의 **순수 수학적** 외삽에서 J=1A/cm2는 V≈2.871V이며 높은 주입/직렬저항/수송 변화로 물리적 예측 불가. 2D J/AreaFactor 실제 설정 확인 필요.
- A/B 보류사항: 50% polarization/70:30 offset calibration 없음; p+Mg/EBL PDopant 실제 활성 정공 및 thermionic interface 확인; sidewall uniform 5nm Nt1e18 cm-3→조건부 5e11cm-2 등가 면밀도, C implant의 실측 프로파일 아님; Project B edge-QW AlGaN replacement는 QW 부피/밴드·계면을 동시에 바꾸며 conformal barrier와 다름; equal-current QW IQE/transport, symmetry/full-vs-half/mesh convergence 검증 필요.
- 근거: 사용자 메시지+앞서 제공된 n2/n6 실제 파일 목록/로그, GitHub 기존 V2 감사 및 Synopsys 교육자료 웹 미러 sd_6/sd_8/sd_9/sd_16, 학술 microLED 문헌. **코드 수정 또는 run 재시작 없음.**
- 다음: 복사본 실제 전처리 Solve/Math, 최근 마지막 accepted voltage/current 및 CNormPrint/MinStep 메시지 확인. 실행 중인 원본 n6 및 복사본 무단 종료 금지.

## 2026-10-13 — 이택규 Claude V2 n2 조기 종료 사용자 확인 (USER-REPORTED / CAUSE UNRESOLVED)
- n2 SWB done / SDevice finished에도 최종 목표 3.6V 미도달이라고 사용자 확인. 마지막 로그 anode 2.070V, raw current 1.781e-16. 종료 근거/원인 미확인; baseline gate 불통과. n6는 보호하며 n2 solve block과 상세 종료 로그만 읽기 전용 확인.

## 2026-10-13 — 이택규 Claude V2 n2 최종 출력 anode 2.070V / 1.781e-16, 목표 3.6V와 불일치 (OBSERVED / UNRESOLVED)
- 근거: 사용자 실제 서버 `grep -E '^[[:space:]]*anode[[:space:]]' n2_des.log | tail -n 8` 및 `grep -nE 'Goal|Voltage|Vmax' pp2_des.cmd`. n2 마지막 표시 단자 anode voltage 2.070E+00 V, electron 6.437E-45, hole 1.781E-16, conduction current 1.781E-16 (**raw solver 값; 2D 정규화 미검증**). 로그는 n2 SDevice Simulation finished/Good Bye 및 SWB done이므로 프로그램 정상 종료는 확인됐으나, 최종 물리 bias가 3.6V 도달했다는 증거는 아님.
- 실제 전처리 `pp2_des.cmd`에는 `Goal { Name="anode" Voltage=2.0 }` (L188), `Goal { Name="anode" Voltage=3.6 }` (L194) 둘 다 존재. 최종 *출력된* 전압은 목표 3.6V의 57.5%; 어떤 이유로 2.070V 이후 목표로 진행하지 않았는지는 **UNRESOLVED**. BreakCriteria/최종 PLT voltage/solve blocks 등 미확인. `2.070V`의 1.781e-16을 기존 4–5V 데이터와 비교하여 전류 문제를 악화/개선됐다고 단정하지 말 것.
- Node6 서버 `ps -p 93107`: PID 93107 `gjob` wrapper (S-state, CPU 0.0%, elapsed 01:27:43), **실제 sdevice 자식 PID 생존 여부를 뜻하지 않음**. `n6_des.log` mtime `2026-10-13 20:18:51.645 +0900`, 259,459 bytes. SWB 상태는 running; 현 진행/정체 여부는 실제 SDevice process 및 로그 추세 확인 필요.
- Next READ ONLY: `sed -n '170,210p' pp2_des.cmd`; `grep -niE 'break|stop|abort|fail|converg|quasistationary|goal|simulation finished' n2_des.log | tail -n 35`; `tail -n 20 n2_des.plt` (binary 여부 주의) 또는 2.070V 이후 log; `ps -fu semi437 | grep '[s]device'`, `tail -n 10 n6_des.log`. 기존 실행/코드 건드리지 않음.

## 2026-10-13 — 이택규 Claude V2 SDE done / SDevice n2 정상 종료, n6 실행 중 (OBSERVED SERVER LOG)
- 근거: 사용자 제공 `CMP_BASELINE_2.0.0_V2` 실제 서버 `cat n1_dvs.sta n2_des.sta n6_des.sta`, `tail -n 35 n2_des.log`, `tail -n 20 n6_des.log`.
- Node1 SWB status `done`; `n1_msh.tdr` 파일 존재. 기하/접촉/메쉬 품질은 별도 검증 필요.
- **Node2 SWB `done` 및 `Sentaurus Device simulation finished (Tue Oct 13 18:51:50 2026 KST)`, `Good Bye !` 확인**. `n2_end_des.tdr`, `n2_end_des.sav`, `n2_des.tdr` 저장. wallclock 13107.96 s (3h38m27s), peak memory 2.41GB. **종료 확인 ≠ 물리적 Baseline 타당성 확인**; 최종 전압/전류 및 효과적인 physics는 아직 읽지 못함.
- Node6 SWB status `running`; 마지막 제공 로그에는 직전 완료 단계 anode V=2.018E+00, conduction current=9.514E-17 (solver raw unit), cathode opposite sign. 새 단계 t=0.0113234→0.0119577가 Newton iteration 4 시점까지만 보이며 아직 accepted/failed 여부 미확인. 로그가 이후에도 최신 진행 중인지는 미확인. `n6_des.tdr` 최종 파일은 아직 없던 목록.
- `grep -iE 'fatal|error|failed|simulation finished|good bye'`는 일반 Iteration 헤더와 `Error smaller than 1`까지 포함하여 끝부분 출력만으로 n6 fatal/종료 여부 판정 금지.
- 사용자 시간 제약 때문에 다음 최소 read-only 점검: `grep -E '^[[:space:]]*anode[[:space:]]' n2_des.log | tail -n 8`; `grep -nE 'Goal|Voltage|Vmax' pp2_des.cmd | tail -n 20`; `ps -p 93107 -o pid,stat,etime,pcpu,args`; `stat -c '%y %s bytes' n6_des.log`. n2 최종 bias/current 수치 확보 후 전류 정규화 및 physics validation. 원본 코드·SWB 런 변경 없음.

## 2026-10-13 — 이택규 Claude V2 서버 실행 산출물 최초 확인 (OBSERVED FILE INVENTORY / UNRESOLVED RUN STATUS)
- 사용자 제공 실제 학교 서버 Bash `ls -lh` 및 `find` 출력. 실 프로젝트 경로는 `/user/semi/semi437/CMP_BASELINE_2.0.0_V2` (**`tmp/myproject` 아래가 아님**); 이전 경로 안내를 정정.
- SDE node1: `n1_bnd.tdr` 109,952 bytes, `n1_msh.tdr` 2,060,977 bytes, `n1_dvs.log` 8,046 bytes 및 `n1_msh.log` 2,992 bytes. 파일 생성 자체 확인, 메쉬 품질/접촉 검증 미완료.
- SDevice node2: `n2_des.log` 324,401 bytes, `n2_des.plt` 134,765 bytes, `n2_des.tdr` 20,661,842 bytes, `n2_end_des.tdr` 및 `n2_end_des.sav` 존재; `n2_eq_des.tdr` 존재. 이는 실제 실행 산출물의 존재를 확인하는 것이지 완료 성공/최종 전압/전류 검증은 아님.
- SDevice node6: `n6_des.log` 257,035 bytes, `n6_des.plt` 65,627 bytes, `n6_eq_des.tdr` 및 `n6_V1_des.sav` 존재; 보여준 목록에는 `n6_des.tdr` 없음. 실제 진행/실패/완료 미확인.
- 기존 정적 감사의 'NOT RUN'은 ZIP 배포 당시의 기록으로만 유지. 현 서버에는 2026-10-13 실제 출력 파일이 존재하므로 현재도 미실행이라고 말해서는 안 됨. 현재 상태는 **runtime artifacts observed; physics/electrical validation unresolved**.
- 사용자는 시간 제약으로 빠른 read-only 검증 요청. 다음 실행: 현재 V2 폴더에서 `cat n1_dvs.sta n2_des.sta n6_des.sta`, `tail -n 35 n2_des.log`, `tail -n 20 n6_des.log`, `grep -iE 'fatal|error|failed|simulation finished|good bye' n2_des.log n6_des.log | tail -n 25` 출력 확인. 성공이 입증되면 목표 전압, raw terminal current, contact balance, physics runtime 적용을 점검. 모델/원본 결과 무단 수정·재실행 금지.

## 2026-10-13 — CORRECTION: Claude V2 SRH activation + full audit (OBSERVED source / pending T-2022.03 run)
- Existing V2 risk entry treating Scharfetter doping-dependent τ as *active* is superseded. Source shows `Recombination(SRH Radiative Auger)`, so expected τ=taumax=100ns for all materials; actual T-2022.03 parse not yet confirmed. V2 remains independent PROPOSED/NOT RUN; no physically calibrated common baseline promoted. Verify 50% polarization vs 100% control, EBL Mg and p+cap, leakage-aware IV/recombination and QW quantum assumptions before S1/S2/A/B.

## 2026-10-13 — 이택규 Claude Baseline V2 ZIP static audit (OBSERVED code / PROPOSED run / UNRESOLVED physics)
- New **independent** `CMP_BASELINE_V2_20261013.zip` proposal received and statically inspected (SHA256 8f26d1d17fb24ba4528dc51daf0bb9edf3f95c6c984ceb942e02e5882099bde8). Claude README states NOT RUN; user earlier wrote they had run code, so exact execution status is UNRESOLVED until real server log is supplied. No change to current CAL/POL50 run validation, no promotion of V2 to Common Baseline.
- BLOCKER: `bl2_des.par` SRH Scharfetter settings are doping-dependent despite claimed fixed 100ns (nominal EBL≈0.050ns, pGaN≈0.166ns). 50% polarization, EBL 2e19 acceptor incomplete ionization, simplified mobilities and geometry are assumptions, not calibrated device facts. qR/I=1 test not a universal current-balance criterion. Further details in Lee TIMELINE and Issue #7.

## 2026-10-13 — 이택규 CAL 1.2.0 별도 4.207V 로그 검증 (OBSERVED / UNRESOLVED)
- 사용자 제공 실제 학교 서버 read-only 출력 `tail -n 20 ../CMP_BASELINE_1.2.0_CAL/n2_des.log`. CAL 1.2.0 마지막 표시된 완료 단계 anode Voltage `4.207E+00 V`, anode electron current `2.330E-17`, hole current `6.423E-14`, total current `6.429E-14` (raw solver output; 단위 정규화 미확정). 다음 계산 시도 `Computing BE-step from 0.841422 s to 0.841424 s (Stepsize 1.6305e-06 s)`; 뉴턴 반복 2 `|Rhs| = 1.39e-03`으로 threshold 1e-03 미달, 해당 단계의 성공/실패 아직 미확인. 직전 완료 단계 wallclock 8.03 s.
- 앞서 `/proc` cwd 실제 출력: PID 88354 -> `CMP_BASELINE_1.2.0_CAL`; PID 94012 -> `CMP_BASELINE_1.4.0_POL50`. POL50 이전 시도 시작 시각 0.572527s, ≈2.863V, stepsize 6.7501e-06 s, 반복 RHS 1.17e-03. 두 프로젝트 모두 매우 작은 adaptive step에서 느리게 진행함. 로그의 마지막 iteration 종료 여부만으로 job 실패/성공 판단 불가; 실제 CAL/POL50 log mtime 및 accepted step 후속 확인 필요.
- CAL 1.2.0 최근 완료 4.207V와 POL50 2.863V의 raw current를 공정한 민감도 비교로 취급하지 않음. 원래 CAL 1.2.0이 목표 5V인지, 현재 데이터를 보존하고 중단 가능한지 재확인 필요. 이미 독립 CAL4V 4V 결과는 GitHub에 user-reported 존재, 따라서 우선 목표는 POL50 동일 조건 4V 비교이지만 CPU 경합과 CAL 중단의 적절성은 UNRESOLVED.
- NEXT READ ONLY: `ps -p 88354,94012 -o pid,etime,time,pcpu,pmem,nlwp,stat,args` 와 `nproc` 출력으로 활성 프로세스의 자원 상태 파악; 필요시 `stat`와 `tail`로 각 로그의 실시간 시간 증가 검토. 원본 job의 무단 kill/restart 금지. 코드 수정 없음.

## 2026-10-13 — 이택규 POL50 PID 출처 확인 (OBSERVED)
- 사용자 제공 서버 `/proc` cwd 출력으로 PID 88354는 `CMP_BASELINE_1.2.0_CAL`, PID 94012는 `CMP_BASELINE_1.4.0_POL50`임을 확인. 두 SDevice 동시 실행은 사실이지만 CPU 경합이 지연 원인인지 미확인. 다음 단계: 각 로그 진행 상태 및 자원 사용량 읽기 전용 점검. 계산 중단 또는 코드 변경 없음.

## 2026-10-13 — 이택규 POL50 slow-step Newton pattern and two SDevice PIDs (OBSERVED / UNRESOLVED)
- Evidence: user-pasted live server `tail -n 40 n2_des.log`, `ps -fu semi437 | grep '[s]device'`, `stat -c '%y %s bytes' n2_des.log`, `tail -n 15 n2_des.log` in `/user/semi/semi437/tmp/myproject/CMP_BASELINE_1.4.0_POL50`. n2_des.log reported modified 2026-10-13 11:54:26.576373260 +0900; size 3,371,197 bytes.
- Earlier completed BE-step at t=0.572417s with RHS 4.97e-04 <1e-03 and anode V ~2.862V, raw total I=7.796e-14. Later snippet shows new attempt `Computing BE-step from 0.572527 s to 0.572534 s (Stepsize: 6.7501e-06 s)` at 5V/s. Thus log advanced from t=0.572417 to a new attempt starting t=0.572527 (difference 1.10e-4 s = 0.00055V). Latest attempt is NOT shown converged. RHS iterations 2–6 repeatedly 1.17e-03 > criterion 1e-03, with alternate reported error around 6.34e2/4.16e3: observed iteration plateau; future acceptance/cutback/termination unknown.
- Two observed `sdevice --max_threads 4 pp2_des.cmd` processes owned by semi437: PID 88354 (start Oct10, displayed CPU 99), PID 94012 (start Oct12, displayed CPU 99). The matching command alone does not establish which is POL50; need read-only `ls -l /proc/88354/cwd /proc/94012/cwd` to map cwd, and fresh n2_des.log tail/stat to confirm current liveness/progress. No proof of actual final POL50 completion. Existing CAL4V/5V_TEST results preserved.
- DERIVED: time 0.572527s ×5V/s ≈2.862635V; target 4V corresponds t=0.8s. If 6.7501e-6s step never grows, approximately (0.8−0.572527)/6.7501e-6 ≈33,699 more steps would be needed, but solver adaptive stepping makes elapsed-runtime extrapolation invalid. Do not claim estimated completion time, root cause or failure from this partial log. No TCAD code or run modifications.
- Next: map PID to project and check fresh accepted t/stepsize trend; then decide whether continuing the long run is justified. Avoid killing/restarting or changing physics before verifying.

## 2026-10-13 — 이택규 POL50 n2_des.log 직접 확인: 약 2.862 V, 작은 시간 간격 (OBSERVED / UNRESOLVED)
- 사용자 제공 학교 서버 터미널 `tail -n 40 n2_des.log` 출력. 경로: `/user/semi/semi437/tmp/myproject/CMP_BASELINE_1.4.0_POL50`.
- 마지막으로 단자 값이 출력된 수렴 단계: `Computing BE-step from 0.572412 s to 0.572417 s (Stepsize: 4.5285e-06 s)`; Newton iteration 2에서 `|RHS|=4.97e-04 < 1.0e-03`로 `Finished`. Anode Voltage 출력 `2.862E+00 V`, eCurrent `3.023E-17`, hCurrent `7.793E-14`, TotalCurrent `7.796E-14` (로그 원래의 전류 단위/AreaFactor는 아직 별도 확인 필요). Cathode TotalCurrent `-7.796E-14`. 직전 단계 시간 6.82 s wallclock.
- 다음 계산 **시작만 확인**: `Computing BE-step from 0.572417 s to 0.572422 s (Stepsize: 5.4342e-06 s)`; iteration table header에서 출력이 끝남. 이 다음 단계 수렴 여부, 현재 실제 프로세스 동작 및 최근 파일 갱신 여부 미확인.
- DERIVED: 5 V/s 램프 기준 0.572417 s → 약 2.862085 V, 4 V 목표의 약 71.55%; 다음 nominal time step의 bias 증가량 = 5×5.4342e-06 = 2.7171e-05 V (27.171 µV). 최근 매우 작은 stepsize 때문에 진행이 느릴 가능성 있으나 축소 원인과 미래 완료 시간은 예측/확정하지 않음.
- 현재 발췌에 MinStep/fatal/simulation complete 출력 없음; **정상 완주나 현재 살아 있는 프로세스의 증거는 아님**. 즉시 종료/재시작·코드/물성 변경하지 말고 `ps -fu semi437 | grep '[s]device'`와 로그 수정 시각 및 새 BE accepted t를 확인하여 진행/정체/실패 분류. CAL4V 4V 값과 POL50 2.862V 값은 동등 조건이 아니므로 성능 개선 결론 금지.

## 2026-10-13 — 이택규 POL50 약 15시간 경과 미완료 보고 (USER-REPORTED / UNRESOLVED)
- 사용자는 `CMP_BASELINE_1.4.0_POL50` 4V transient 계산이 시작된 지 약 15시간이 되었으나 아직 완료되지 않았다고 보고함. 경과 시간은 추정, 학교 서버 실제 `n2_des.log`/SWB 상태/프로세스는 ChatGPT가 직접 확인하지 못함. 오류·정체·진행 중 여부와 현재 accepted t/V/Stepsize는 불명.
- 우선 READ-ONLY `cd /user/semi/semi437/tmp/myproject/CMP_BASELINE_1.4.0_POL50; tail -n 40 n2_des.log; ps -fu semi437 | grep '[s]device'`로 현재 계산 진행/반복 실패/프로세스 확인. 필요한 경우 반복 log snapshots로 accepted time과 Stepsize 비교.
- 오류 미확인 상태에서 잡 강제 종료/재실행, 물성·메쉬·분극 추가 변경 금지. 기존 CAL4V 원본/5V_TEST 보존. POL50 최종 4V 결과·민감도 개선은 계속 UNVERIFIED. 사용자 로그 확인 후 계속/중단/수정 여부 결정.

## 2026-10-12 — Lee CAL4V cutline audit and POL50 running report (USER-REPORTED / DERIVED / RUN NOT DIRECTLY VERIFIED)
- User provided Claude notes labeled 19:40 and 20:28 KST. Raw school-server cutline CSV / SWB job log not directly accessible to this ChatGPT. Claude reports completed CAL4V central y=2.0um x cutline: QW1 eQF=-1.4025eV, hQF=-3.017eV; anode hQF=-4, cathode eQF=0. Thus arithmetic exact 4.000=1.4025 electron difference +0.9830 hole difference +1.6145 QW splitting. Their alternative 1.397+0.983+1.615=3.995 is rounded/mismatched sampling, not proof of extra loss. QF drops localize especially B0 and QB interfaces, but heterojunction discontinuity alone does not identify tunneling absence.
- EBL Potential reported 2.3215 to 3.3274 over 0.026um: 1.0059V, mean field ~0.3869MV/cm. EBL Ev -3.995 to -5.041 means 1.046eV change, ~96.2% numerical slope consistent with electrostatic contribution within reported homogeneous EBL. Source of equilibrium polarization vs imposed bias UNRESOLVED.
- At QW1/B1 E fields QW +2.61 MV/cm, B1 -0.15 MV/cm, nominal epsilonr=9.5 each: epsilon0*epsilonr*deltaE/e = ~1.45e13 cm^-2. Caution: correct normal D boundary requires eps each side and can include mobile/free sheet charges; not direct proof of exact polarization sheet nor '100% of physical polarization'. External historical technical paper 'Material Properties of GaN in the Context of Electron Devices' explicitly cites In=0.15 Ppiezo=1.65e13 e/cm2 (Cambridge Core); Bernardini/Fiorentini/Vanderbilt Phys Rev B 56 R10024 (1997) spontaneous/piezo parameters. Exact CAL MaterialDB/strain/polarity unverified.
- Claude says WKB single-energy triangular spike estimate T~9e-3 and tunneling effect <=2x. The latter is NOT justified as an upper bound on energy-integrated current (unknown electron and hole distributions/masses/spike widths/transmission, possible assisted paths). MQW tunneling patch still ON HOLD.
- User forwarded Claude report that new independent version CMP_BASELINE_1.4.0_POL50 was generated by SWB Save As from 1.3.0_CAL4V, global Piezoelectric_Polarization(strain) changed to (strain activation=0.5) only; source/preprocessed pp2 diff line64, .par unchanged, no FixedCharge/override; isolated equilibrium smoke ran successfully and all user-reported PE_Charge interface samples halved 5.7719771e20 to 2.8859886e20 cm^-3. NtSide0 node2 same 4V 5V/s 0.8s run REPORTED STARTED, NOT reported completed. This is **source-level and smoke validation only**; entire 4V transport result not yet known. Preserve original CAL4V and JuSubin 5V_TEST.
- Critical prior inference: q*whole-domain recombination / anode I = 5.63% does NOT establish 94% transient charging. EBL SRH localization 99.77% by itself does not identify hole-injection cause; AlGaN SRH lifetime, electron leakage, current-continuity and net-generation remain checks.
- NEXT priority once POL50 finishes: paired 4V at same t and same normalized geometry: TotalCurrent anode/cathode, EBL total SRH, all QW Rad/SRH/Auger, B0 hole density, e/h QF, Potential and effective PE_Charge (smoke equilibrium separate), inspect if POL50 response supports sensitivity; a promising 50% is not a calibrated baseline and do not edit 100% control. If current 4V node run incomplete, inspect live job log first. Avoid additional long job before first comparison. Wiki/dash: https://taekgyu0801.github.io/GGYU/.

## 2026-10-12 — JuSubin 5V_TEST numeric SDE y coordinates and half-contact lengths verified (OBSERVED / CONDITIONAL J)
- Worker 주수빈. Actual terminal `sed -n '65,160p' pp1_dvs.cmd` plus prior `sed -n '415,495p' pp1_dvs.cmd`. SDE defines W_mesa=4.000 um, W_domain=5.000 um, W_damage=0.005 um. Therefore yL=(5-4)/2=0.500 um, yDL=yL+W_damage=0.505 um, yC=W_domain/2=2.500 um; x0=0.
- Anode set-contact top two edges centered at y=(yL+yDL)/2 and (yDL+yC)/2: segment DmgL y=0.500..0.505 (0.005um), Clean y=0.505..2.500 (1.995um), half-mesa anode total=2.000um. Bottom cathode in numerical n-GaN base y=0..2.500 total=2.500um. y=yC is an artificial symmetry plane (not an etched wall). Cathode numerical extent is NOT equal to emissive mesa width. Device described as LEFT HALF of full 4um mesa in 2D Cartesian.
- Earlier actual no-match grep for literal `AreaFactor` in pp2_des.cmd, pp4_des.cmd, FASTC1_pp6_des.par, n2/n4 logs. Older Sentaurus UG material indicates default 2D out-of-plane thickness=1um, `AreaFactor` multiplies electrode current; this should be verified against licensed T-2022.03 installation/effective options before publication-grade claims.
- IF default thickness 1um, raw PLT currents representing that 1um extrusion and physical planar mesa width 2um (half): equivalent half-strip area=2um². CONDITIONAL J_n2=1.44801646079583e-11/(2e-8)=7.24008230397915e-4 A/cm², J_n4=7.05011114486348e-12/(2e-8)=3.52505557243174e-4 A/cm² at 5V. Symmetry reconstruction doubles both current and mesa area and cancels for J. Low current density remains a physical-calibration blocker independent of successful solver completion. J is not verified until effective units/normalization and contact physical relevance confirmed.
- No server TCAD source, model, mesh, or output modified. Next verify T-2022.03 default units/AreaFactor applicability, then inspect injection and SRH physics; preserve already completed 5V datasets.

## 2026-10-12 — JuSubin 5V_TEST SDE top/bottom electrode selection read-only (OBSERVED)
- Worker 주수빈, AI ChatGPT. Real server stdout `sed -n '415,495p' pp1_dvs.cmd`, unchanged source.
- SDE `sdegeo:define-contact-set` names "anode"/"cathode". Top p-contact `sdegeo:set-contact` assigns TWO distinct edges by `find-edge-id(position x0 ((yL+yDL)/2) 0)` and `find-edge-id(position x0 ((yDL+yC)/2) 0)` to anode, covering DmgL and Clean pieces of top half-mesa edge (provided edge geometry actually spans respective y ranges).
- Bottom n-contact assigns ONE edge at `position xb (yC/2) 0` to cathode; source comment explicitly says half-domain numerical n-GaN base spans y=0...yC. `y=yC` is artificial mirror-symmetry boundary, NOT etched sidewall.
- From previous observed W_mesa=4.0um and W_domain=5.0um for left-half symmetric model, predicted upper physical mesa span 2.0um and numerical bottom base 2.5um IF variable definitions satisfy yL=0.5, yC=2.5um; numerical values of yL,yDL,yC,x0,xb and exact edge lengths still to be read directly. Do not use bottom numerical-contact width as LED emission area.
- Previous `AreaFactor` literal text check had no matches in pp2_des.cmd, pp4_des.cmd, FASTC1_pp6_des.par, n2/n4 logs; still NO independently established effective 2D raw-current unit/default or verified physical current density. Prior conditional J n2 ~7.24008e-4 A/cm2 and n4 ~3.52506e-4 at 5V require unit and width verification.
- NEXT READ ONLY inspect `pp1_dvs.cmd` numeric definitions `yL,yDL,yC,x0,xb,W_mesa,W_domain` with grep and ensure SDE actual edge spans; no TCAD code/run/result edits.

## 2026-10-12 — JuSubin Half-Mesa geometry OBSERVED
SDE left-half geometry: physical full mesa 4um, simulated mesa 2um, numerical domain 5um. Conditional I_2D(A/um)/2um conversion at 5V gives n2 J=7.24008e-4 A/cm2 and n4 J=3.52506e-4 A/cm2; NOT validated until contact extents and T-2022.03 effective 2D current scaling established. No TCAD changes.

## 2026-10-12 — 이택규 CAL4V polarization 50% one-variable experiment (DECISION / PROPOSED; not yet run)
- User explicitly chooses an immediate isolated sensitivity test: clone current completed CAL4V, change ONLY effective polarization-charge activation 1.0 to 0.5 (after verifying the actual active Sentaurus T-2022.03 syntax/parameter scope). No assumption this is experimentally calibrated.
- Verify actual server parent input, pp2_des.cmd/.par, Physics scope, interface polarization charge and absence of independent overriding FixedCharge; clone and preserve parent TDR/log/mesh/results. Nominal Goal 4V, FinalTime 0.8s, 5V/s transient, contacts, geometry, doping, NtSide=0, SRH lifetime, traps, all other physics, material parameters, mesh, solver held fixed.
- Candidate name CMP_BASELINE_1.4.0_POL50, subject to server name collision and version policy check (physics change needs MINOR not PATCH). SWB native filenames unchanged; check original model actually applies activation 1 and where.
- Claude may prepare/run isolated clone after preprocessed one-factor diff and quick syntax smoke. No second factor or additional bias hold. Compare parent/new exact bias/time, anode/cathode currents, EBL/QW SRH+Radiative, e/h QF/density, actual PE_Charge distribution, geometry and unit consistency. Improvement proves sensitivity only, not polarization as sole cause.
- No school server execution or code edit by ChatGPT. JuSubin 5V_TEST unchanged; Claude/user must report actual simulation outcome and GitHub sync according to protocol. Prior CAL4V 99.77% EBL SRH user-reported, cause UNRESOLVED.

## 2026-10-12 — JuSubin 5V_TEST AreaFactor text audit (OBSERVED)
- User provided actual terminal screenshot running `grep -ni 'AreaFactor' pp2_des.cmd pp4_des.cmd FASTC1_pp6_des.par n2_des.log n4_des.log | head -n 60` from JUSUBIN_FAST_HALF_5V_TEST. No matches printed, prompt returned. This confirms NO explicitly named `AreaFactor` text in these five files; it DOES NOT prove the effective 2D current unit, default scaling, or correct contact/device-area normalization. No error was reported.
- Prior n2 5V raw terminal TotalCurrent=1.44801646079583e-11, n4 5V=7.05011114486348e-12 (different injection). Physical J (A/cm²) remains UNRESOLVED pending mesh 2D planar geometry/active contact width, and Sentaurus T-2022.03 default 2D normalization verification. `COMMON_BASELINE.md` describes representative 4um mesa, 5um numerical domain, Cartesian 2D and no cylindrical symmetry; avoid equating pixel pitch, mesa area and model domain.
- Next read-only inspect n2 active SDevice File/Electrode/Math block and actual SDE dimensions/contact widths; do not assign an unverified current density. No TCAD source or simulation changed.

## 2026-10-12 — 주수빈 5V_TEST n2 matched-current-nearest PLT current decomposition (OBSERVED)
- Worker 주수빈. Terminal read-only parser output nearest recorded `n2_des.plt` point to n4 5V raw TotalCurrent target=7.05011114486348e-12: time=0.984673772998644s; anode OuterVoltage=4.92336886499322V; raw anode TotalCurrent=7.14463993632474e-12; DisplacementCurrent=3.0437121600456e-18; eCurrent=1.01944917915676e-13; hCurrent=7.0426919746969e-12.
- Target-current deviation of this DISCRETE point = +1.34081278% (n2 vs n4); not exactly matched. Displacement/Total at selected n2 bias = 0.0000426013%, confirming negligible final comparison-point capacitive component. n4 actual 5V final Displacement=3.38231191699972e-18, Total=7.05011114486348e-12, fraction=0.0000479753%.
- Previously two-point PLT interpolation gave n2 bias ~4.921801256V for exact n4 raw current and n4-minus-n2 +78.198744mV, but NO spatial TDR at that bias; 5V Radiative/SRH/Auger 4QW ratios cannot be interpreted as matched-current IQE. Neither negligible displacement nor electrode e/h fractions proves steady state or QW injection.
- NEXT: read-only audit effective AreaFactor/2D current normalization in n2/n4 preprocessed SDevice decks and output logs (e.g. grep AreaFactor), before physical current density comparison. No solver rerun, model, mesh or result edits.

## 2026-10-12 — 주수빈 5V_TEST n2/n4 equal-raw-terminal-current bias from n2 PLT (OBSERVED + LINEAR INTERPOLATION)
- Worker: 주수빈. Evidence: user terminal output of read-only 1023-point `n2_des.plt` scan against target `n4_des.plt` last 5V anode TotalCurrent=7.05011114486348e-12 (raw Sentaurus 2D values).
- n2 bracketing recorded points: (V=4.91836886499322, I=6.84313365428304e-12, t=0.983673772998644s) and (V=4.92336886499322, I=7.14463993632474e-12, t=0.984673772998644s). Nearest discrete n2 sample is V=4.92336886499322, I=7.14463993632474e-12 (absolute error=9.452879146125942e-14).
- Derived (LINEAR INTERPOLATION, NOT directly saved 2D result): n2 V at target raw I ≈ 4.921801256006416 V; n4 actual target voltage 5.0 V, so delta V=n4 minus n2≈+0.078198743993584 V = +78.20mV on 5 V/s transient sweep. Do not represent interpolation as an actually computed n2 spatial TDR or as validated steady-state series resistance.
- Only spatial TDR files in recursive project inventory are n2_des.tdr and n4_des.tdr at final nominal 5V. Thus the existing radiative/SRH/Auger eight-QW full-region 5V ratios 0.10947478% (n2) vs 0.04893717% (n4) CANNOT be compared as equal-current spatial recombination results. No intermediate-voltage TDR near ~4.9218V. Same raw electrode current doesn't yet mean calibrated physical current density (AreaFactor check pending) and n2 transient displacement at target bias is not yet checked.
- Next read-only n2 .plt nearest two points' DisplacementCurrent/eCurrent/hCurrent and current monotonicity; verify total-current definition / AreaFactor, decide what time and bias snapshots needed. Any new simulation/continuation requires explicit user decision; preserve completed files.

## 2026-10-12 — 이택규 Claude CAL4V 4V whole-domain recombination integration; interpretation correction (USER-REPORTED / DERIVED / UNRESOLVED)
- SOURCE: 이택규 전달 Claude 19:30 KST server-output summary; raw server .tdr / SVisual integration report not directly retrieved by this ChatGPT. Claude says CAL4V 4V `n2_4V_final_des.tdr` integrated whole-domain: SRH=12294.2, Radiative=2.43e-3, Auger=2.96e-4 [s^-1 um^-1]. Per reported named regions: Clean_EBL=12230.8, DmgL_EBL=34.8; Clean QW1 4.94, QW2 0.125, QW3 0.049, QW4 5e-5; previous 8-QW total SRH≈5.134. Anode TotalCurrent=3.498e-14 [A/um]. No source modifications or new simulations.
- DERIVED from transmitted values: EBL SRH subtotal 12265.6 / total 12294.2 = 99.76737% of modeled whole-domain SRH. 8-QW SRH fraction ≈0.04176%; Barrier1(19.6)+Barrier2(3.69)=0.18944%. Strong evidence for modeled EBL SRH localization **if** all region integrations are correct; NOT proof EBL hole barrier causes it. Check AlGaN actual SRH lifetime/Scharfetter parameters, electron/hole densities, field and region tags.
- DERIVED: q*(12294.2 + 0.00243 + 0.000296)=1.9697484e-15 [A/um]. Ratio to anode total=0.0563107=5.6311%. Under unverified normalization W=2um, equivalent J_rec=9.8487e-8 A/cm2. **CRITICAL CORRECTION**: the remaining 94.3689% is NOT demonstrated capacitive/transient current. q*net recombination is a bulk recombination sink, not independently the total DC conduction: it does not account for possible carrier through-current/leakage, carrier storage, generation, contact/boundary and terminal signs. Claim '94% charging and 5.6% true DC' is UNRESOLVED, not OBSERVED or CONFIRMED. Read-only anode Charge dQdt small (≈0.008 ratio 2.5–4 V) also does not prove or disprove total device charging since electrode charge scope differs from entire device; reported contact DisplacementCurrent ~1e-18 alone cannot classify the remainder.
- Claude ranks EBL/Barrier0/QW1 boundary hole transport candidate P1, intrawell NLM P2; both PROPOSED. Previous user-reported EBL hQuasiFermi flat complicates direct assignment of large hQF drop inside EBL; full cutline must resolve actual layer boundaries. Need both e/hCurrentDensity and n/p as well as QF, Potential, Ec/Ev, srhRecombination and PE_Charge.
- NEXT READ ONLY: (1) Verify entire integration spatial coverage/units, EBL effective SRH lifetime in actual `pp2_des.par` or effective SDevice material properties; (2) central verified CLEAN growth-direction x cutline from p-GaN through EBL–Barrier0–QW1 and MQW, with ElectrostaticPotential, Ec/Ev, e/hQF, e/hDensity, e/hCurrentDensity, SRH, PE_Charge; geometry lateral cutline to check y=2um clean position; (3) assess spatial current continuity/cathode currents and transient balance. No NLM/polarization/lifetime changes before verification. JuSubin 5V_TEST untouched.
- REFERENCE for general continuity/electrode-charge concepts: Sentaurus Device UG O-2018.06 Ch. 7 Electrode Charge Calculation and Ch. 8 Carrier Transport in Semiconductors, https://studylib.net/doc/27467177/sdevice-ug---%E5%89%AF%E6%9C%AC (older publicly viewable edition, NOT independent verification of T-2022.03 exact text).

## 2026-10-12 — JuSubin 5V_TEST project-wide TDR/SAV inventory (OBSERVED)
- Worker 주수빈; actual terminal screenshot command `find . -type f \( -name '*.tdr' -o -name '*.sav' \) | sort | head -n 100` from JUSUBIN_FAST_HALF_5V_TEST; only 10 matching entries displayed.
- TDR: n1_bnd.tdr, n1_msh.tdr, n2_des.tdr, n4_des.tdr. No intermediate-bias spatial TDR in this project inventory. n2/n4 final datasets previously verified as 5V.
- SAV: n2_5V_ckpt_circuit_des.sav, n2_5V_ckpt_des.sav, n2_smoke_ckpt_0p3V_circuit_des.sav, n2_smoke_ckpt_0p3V_des.sav, n4_5V_ckpt_circuit_des.sav, n4_5V_ckpt_des.sav. Saved-state files are NOT automatically visualization-ready intermediate spatial snapshots. Do NOT assume '0p3V' filename proves an actual 0.3V solve: prior QS trace only accepted around 0.019304636V before failure; provenance of these specific SAV files should be separately audited.
- Result boundary: already established n2 and n4 5V 4QW 3-channel recombination fractions stay OBSERVED; true matched-terminal-current spatial 3-channel comparison cannot be produced immediately from existing 5V TDR alone.
- Next: read-only parse 1023-point n2/n4 PLT I-V traces to locate overlapping current bias targets and assess stationarity/displacement; separate any future need for saved spatial TDR from existing checkpoint and request approval before additional simulation. No source/model/result edits.

## 2026-10-12 — 이택규 CAL4V Claude 19:30 재판단 전달 / ChatGPT 독립 검토 (USER-REPORTED / DERIVED / UNRESOLVED)
- SOURCE: 이택규가 Claude 작성 `CAL4V_LOWJ_LOWIQE_DIAGNOSIS.md` 텍스트를 현재 채팅에 제출. 이는 **Claude 보고서의 내용**이지 ChatGPT가 Sentaurus 학교 서버나 T-2022.03 원본 문서를 직접 검증한 결과가 아님. 기존 CAL4V 코드/실행 변경 없음.
- Reported CAL4V 4V: anode TotalCurrent=3.498e-14 A/um; QW integrals Rad=6.29e-4, SRH=5.13, Auger=2.13e-4 s^-1 um^-1. From these values, q*(Rad+SRH+Auger)=8.221e-19 A/um and ratio to anode total=2.350e-5 (0.002350%). This **does not itself prove** 98% charging current or hole-only starvation: QW-outside recombination, other leakage paths, transient charge and sign/normalization must be checked.
- Claude RETRACTED claims that 4V current is 98% charging, MQW QF jumps add up to 2V loss, or EBL band bending proves 1V electrostatic loss. Claude reported parent 5V displacement=3.29e-18 against total=1.448e-11 (different run/bias); cannot infer 4V CAL4V charging fraction from 5V parent electrode component. Earlier 4V I(V) plateau and tau-insensitive anode current are suggestive, not direct transient charging measurement.
- Claude also reported flat hQuasiFermi through EBL on user SVisual cutline, reducing evidential support for EBL as dominant **hole electrochemical potential drop**. QW1 radiative concentration alone cannot establish which carrier is limiting; inspect n, p, e/h current and QF across verified coordinates.
- Claude reported T-2022.03 UG text inspection: NonLocal keywords exist but proposed V2 has potential wrong mesh-side coverage and missing tunneling mass mt. Exact manual excerpts were not independently made accessible to this ChatGPT; no V2 deployment. Model choice (NLM/polarization/composition variation) UNRESOLVED, baseline protected.
- Important verification boundary: SDevice `anode Charge` is **electrode charge plus associated doping-well space charge**, not necessarily the device-wide stored-charge integral (O-2018.06 UG, Electrode Charge Calculation). Thus d(anode Charge)/dt / anode TotalCurrent near one is a diagnostic only, NOT a sufficient standalone confirmation that 90-100% of current is junction charging; require terminal signs/conservation, time/bias dependence and charge scope. 4V conduction-vs-charging remains unresolved.
- NEXT (READ-ONLY): inspect CAL4V `n2_des.plt` actual datasets and synchronized `anode/cathode Charge, TotalCurrent, DisplacementCurrent, eCurrent/hCurrent, time, bias`; estimate finite differences with units/signs and no sharp arbitrary thresholds. Then export verified central clean-region TDR cutline e/hQF, density, current, Ec/Ev, Potential, polarization fields; resolve actual NLM coverage/manual before any user-approved small-scale smoke. JuSubin 5V_TEST untouched.

## 2026-10-12 — JuSubin 5V_TEST n4 final anode-current decomposition verified (OBSERVED)
- Worker 주수빈. User submitted terminal output from read-only Python parser of `JUSUBIN_FAST_HALF_5V_TEST/n4_des.plt`. Prior shell quoting produced a SyntaxError, but subsequent command succeeded: 1023 records, remainder 0; last time=1.0 s, anode OuterVoltage=5.0 V.
- n4 raw anode: TotalCurrent=7.05011114486348e-12; DisplacementCurrent=3.38231191699972e-18; eCurrent=7.53447212445082e-14; hCurrent=6.97476304130706e-12. Electron + hole + displacement reproduce TotalCurrent (display precision).
- Existing n2 same last-bias: TotalCurrent=1.44801646079583e-11, DisplacementCurrent=3.29132361382365e-18, eCurrent=2.78143237811134e-13, hCurrent=1.42020180788235e-11.
- n4 vs n2 (both 5V final transient points): TotalCurrent -51.31194%, eCurrent -72.91154%, hCurrent -50.88893%. Displacement / Total=0.0000479753% in n4 vs 0.0000227299% in n2; neither final-time total is displacement-dominated. n4 current composition: 1.0687% electron and 98.9312% hole; this is electrode composition, NOT QW injection or carrier balance.
- Prior 4QW eight-region modeled recombination share n2=0.10947478%, n4=0.04893717% (Radiative/(Radiative+SRH+Auger)). Those ratios at 5V are NOT matched-current effect, validated whole-device IQE, or EQE. Model AreaFactor/current units and real steady state remain unverified.
- NEXT read-only examine full n2/n4 I-V records to pick current in overlapping range, extract associated voltages and check pre-existing bias-resolved TDR snapshots. No source/mesh/solver/rerun changes.

## 2026-10-12 — JuSubin 5V_TEST n2 electrode current decomposition (OBSERVED)
Final n2_des.plt record (time 1.0s, V=5V): anode TotalCurrent 1.44801646079583e-11, DisplacementCurrent 3.29132361382365e-18, eCurrent 2.78143237811134e-13, hCurrent 1.42020180788235e-11 (raw units). Ratio displacement/total ~0.00002273%, so terminal current at final bias not capacitive-current dominated. Not proof of true DC steady state, correct AreaFactor or physically meaningful MQW injection. Next read-only n4 .plt current decomposition. No TCAD source changes.

## 2026-10-12 — JuSubin 5V_TEST n2/n4 eight-QW three-channel recombination comparison (OBSERVED)
- Worker 주수빈. Evidence: Sentaurus Visual Field Integration pasted outputs for RadiativeRecombination, srhRecombination, AugerRecombination on 8 distinct 2D regions Clean_QW1..4 + DmgL_QW1..4 (avoid '+' interface labels). Total Domain 0.02400002 um² for each node, units for all integrals s^-1 um^-1.
- n2 NtSide0: Radiative 40072.82; SRH 36562940; Auger 1599.707; 3-channel total 36604612.527; Radiative fraction 0.10947478264%; SRH share 99.88615498397%; Auger share 0.00437023339%.
- n4 NtSide1e18: Radiative 7056.261; SRH 14411700; Auger 265.2578; 3-channel total 14419021.5188; Radiative fraction 0.04893716949%; SRH share 99.94922319250%; Auger share 0.00183963801%. n4 Auger detailed Clean region sum (display rounded)=264.6098086; DmgL region sum=0.6480449636; rounded sum 265.25785356 (within display rounding of stated total).
- n4 relative to n2 at nominal 5V: Radiative -82.3914%; SRH -60.5839%; Auger -83.4184%; radiative fraction relative decrease 55.2982% (absolute -0.0605376 percentage points).
- Grouped 3-channel radiative shares from region-rounded sums: n2 Clean ~0.10984%, DmgL ~0.05195%; n4 Clean ~0.04909%, DmgL ~0.02484%. Regional fractions represent spatially integrated model channel ratios only.
- CRITICAL INTERPRETATION: these are 4QW modeled 3-channel recombination fractions, NOT measured EQE or independently validated whole-device IQE. n2 raw 5V current=1.4480164608e-11 vs n4=7.050e-12 (different injection), so fixed-voltage difference is not matched-current trap causal proof. TCAD 2D current AreaFactor, time-dependent/displacement contribution, QW hole injection and physical calibration still require validation. Node2 explicit 12 DmgL sidewall traps Conc=0 while global SRH is active. Dominant SRH is an observation, its microscopic cause is not established.
- NEXT: review n2/n4 electrode TotalCurrent vs DisplacementCurrent and normalized J from saved .plt; examine whether equal-current comparison is possible with existing saved intermediate 2D TDRs, else mark additional snapshot requirements before any new run. Do not modify baseline/code or rerun until plan approved.

## 2026-10-12 — JuSubin n2 Auger integration (OBSERVED)
SVisual 8 distinct 2D QW regions n2: Auger=1599.707 s^-1 um^-1, total area=0.02400002 um^2. Previously Rad=40072.82, SRH=36562940. Three-channel Rad fraction=0.10947478%, SRH=99.88615498%, Auger=0.00437023%. This is internal QW recombination fraction, NOT experimental EQE nor physical baseline acceptance. n4 Auger remains pending; different 5V terminal current complicates IQE interpretation. No source or run changes.

## 2026-10-12 — CAL4V MQW QF steps observed by user; causality not established (OBSERVED user report / CRITICAL REVIEW / PROPOSED)
- 2026-10-12 18:23+ KST 이택규 supplied second Claude proposed CAL4V patch: SVisual center(? y=2.0um) x=0.10..0.30um QW band cutline shows sharp ~0.35-0.5eV jumps in electron/hole quasi Fermi across QW/Barrier interfaces, EBL bent Ev ~-4.0 to -5.05 and Ec~-0.3 to -1.55. Values are USER-REPORTED from SVisual, no raw screenshot/point data independently read; lateral y=2.0 may be edge depending half-device coordinate, so actual region/cutline must be checked. Critical physics review: across QWs BOTH eQF and hQF rise in same direction, so local F_n-F_p approximate QW1~1.95,QW2~1.90,QW3~1.75,QW4~1.45 eV; these splits are not voltage loss from 4V. QF jumps permitted at Thermionic heterojunction boundary, thus not proof of absent tunneling. EBL ~1eV band edge slope not equivalent direct electrostatic voltage drop without Potential/offset extraction. Capacitive equivalent thickness ~24nm near EBL26nm is NOT proof of voltage localization. Existing n2_des.plt true transient DisplacementCurrent not yet extracted; do not treat total as conduction nor 98% claim as verified. Important corrected external literature finding after reading primary full 11-page PDF: Rahman, Jamal-Eddine, Xia, Awwad, Armitage, Rajan, J Appl Phys 132:235702 (2022) DOI 10.1063/5.0125684 / arXiv 2211.05704 explicitly uses thermionic emission (TE), field emission (FE), and non-local quantum barrier tunneling (QB tunnel) across QWs/QBs in SILVACO TCAD (p3 lines 102-114); Fig3c p5 says including FE and QB transport improved forward-voltage trends; BUT even all relevant transport models uniform-well simulation overestimated turn-on, and actual key improvement was composition fluctuation low/high In lateral current path. Thus strong support to TEST a QB tunneling sensitivity as model physics, NOT proof Sentaurus T2022 source syntax or that QB tunneling alone fixes homogeneous CAL4V blue 4QWs. Older SDevice guide O-2018.06/H-2013.03 independently checked on web: global Math NonLocal named mesh supports reference MaterialInterface/RegionInterface/Electrode with Length/Permeation/Direction/MaxAngle; global Physics eBarrierTunneling meshname,hBarrierTunneling meshname; Plot eBarrierTunneling/hBarrierTunneling valid field rates (per cm3/s) with mesh dependence. The EXACT required T-2022.03 UG text reference/tcad_ug_text/sdevice_ug.txt is NOT present in connected CMP GitHub or available directly, so ALL EXACT VERSION SYNTAX compatibility explicitly unverified; user-reported T2022 line ranges 43563 etc cannot be independently crosschecked. Do not claim syntax has been verified T2022. New proposed NonLocal Math(MaterialInterface=InGaN/GaN Length=5e-7 cm Permeation=5e-7 cm Direction=(1 0 0) MaxAngle=5 degrees) may target material interfaces regardless clean/Dmg lateral branch if actual material identities appropriate; actual count 4 QW*2 vertical interfaces =8 vertical planes, each split into clean/damaged lateral segments. Count/lines require simulator log, not assumed. Direction x normal is conceptually consistent if actual mesh x growth (user-reported) but MaxAngle5 can suppress tilted paths. Length/Permeation 5nm are geometrical nonlocal mesh limits NOT necessarily physically calibrated spike thickness or tunnel through 22nm GaN quantum barriers; actual lines need inspect, potential risk double-count or unintended paths. Since QB22nm, 5nm likely insufficient as full interwell bridge, may still sample narrow interface spikes. e/h tunneling can increase compute time, user approval needed, no Run or code changed. Do not accept 'Goal3.5V total I>=1e-12A/um' as scientifically grounded pass/fail; if ramp same5V/s charging current may remain, total is not DC conduction; compare matched bias/current true conduction after ramp-hold/stationarity, QF discontinuity and QW n/p and recombination, inspect tunneling rates integrated/mesh dependence. Sequence: existing CAL4V PLT displacement current, QW band/charge/current cutlines in non-damaged central region; verify effective 2022.03 manual actual excerpts and NonLocal generated lines, THEN separate minimal test (1D-like 2D column not representative of sidewalls; prior QS failed); only after successful physics-sensitive trial consider versioned 2D half study and compare with saved untouched CAL4V. Polarization 50% literature-assumed sensitivity (Lu 2021 DOI 10.1186/s11671-021-03557-4; Yin 2024 DOI 10.1007/s12200-024-00111-9), not calibrated or a substitute for QB. No changes to JuSubin 5V_TEST and no scripts run. Scientific decision status: QB NLM is PROPOSED for independent test after proof of transport restriction, not baseline adopted. Main blocker physical low-J Gate0 remains.

## 2026-10-12 — JuSubin 5V_TEST n4 8-QW SRH integrated; 2-channel comparison (OBSERVED)
- Worker: 주수빈. User-provided Sentaurus Visual Field Integration exact result: dataset n4_des, field srhRecombination, 8 separate 2D QW regions Clean_QW1..4 and DmgL_QW1..4. Total Integral=1.441170e+07 s^-1 um^-1, Total Domain=2.400002e-02 um^2.
- n4 Clean_QW1=7.535253e4, QW2=2.335633e4, QW3=2.936031e5, QW4=1.392685e7; subtotal of region-rounded values=14,319,161.96. n4 DmgL_QW1=3.279025e2, QW2=8.810076e1, QW3=7.204654e2, QW4=9.139782e4; subtotal=92,534.28866. Rounded-entry sum=14,411,696.24866 vs displayed SVisual total=14,411,700, normal decimal rounding difference.
- Previously observed same 8-region n2 SRH total=3.656294e+07; n2/n4 Radiative totals=4.007282e4/7.056261e3 s^-1 um^-1. At nominal 5V, n4 SRH total lower by 60.5839%, while Radiative lower by 82.3914%.
- Two-channel Rad/(Rad+SRH) is n2 0.1094796%, n4 0.0489381% (n4 ~55.30% relatively lower). This is NOT final IQE; Auger integration incomplete, both 5V terminal currents differ and current-density normalization/physics remain unresolved. SRH falling with trap ON does not prove nonradiative trap effect absent: injection levels differ.
- NEXT: On n2 and n4 SVisual integrate AugerRecombination for same eight 2D QW regions, inspect signs, then calculate 3-channel radiative share; matched-current comparison separately. No solver rerun or TCAD code/mesh change.

## 2026-10-12 — JuSubin 5V_TEST n2 SRH integration observed
- SVisual n2_des `srhRecombination` integrated over 8 distinct 2D QW Clean_QW1..4/DmgL_QW1..4: Total=3.656294e7 s^-1 um^-1, area=2.400002e-2 um^2. Clean subtotal=3.633415525e7, damaged subtotal=2.287896575e5 from rounded region entries. 98.0342% of SRH integral is QW4.
- Prior n2 8-QW Radiative=4.007282e4, so Rad/(Rad+SRH)~0.10947957% (Auger missing, NOT final IQE). n4 SRH and both Auger totals pending. No TCAD inputs/results changed.

## 2026-10-12 — CAL4V charging/EBL interpretation remain unproven (REVIEW)
- 2026-10-12 18:23 KST, worker 이택규 shared Claude independent CAL4V low-J diagnosis for critical review. This is REVIEW, NOT actual new simulation evidence. 1. CAL4V 4V Transient ramp 5V/s, terminal total=3.498e-14 A/um. Claude says 98% displacement and conduction 0.7e-15 A/um. Actual charging fraction UNVERIFIED: plateau alone cannot decompose; inspect n2_des.plt anode DisplacementCurrent and TotalCurrent data at 4V. Current-density conversion remains conditional on 2D normalization. Output eCurrent~5.27e-20, hCurrent~3.498e-14, total~3.498e-14 should be identified carefully before claims. 2. With all current assumed capacitive, C'=I/(5V/s)=6.996e-15 F/um. eps_r 9.5 and 2um x1um assumed footprint give equivalent t~24.0nm near EBL 26nm; arithmetic correct but distributed capacitance cannot localize EBL voltage drop. Need actual Ec/Ev/Potential profile. 3. From Rrad/SRH ≈ B tau (n+p) with B=2e-10 cm3/s and tau=100ns, n+p≈6.12e12 cm-3 conditional on ideal Bnp, equal lifetimes, negligible SRH n1/p1, uniform carrier density; integrated 8-QW values and doping-dependent lifetime invalidate direct inference. Not proof of low hole density. 4. EBL hole barrier/polarization is scientifically plausible from published studies but causal ranking remains PROPOSED; alternative current normalization, contact injection, active hole doping, band offsets, distributed carrier density, missing calibrated transport physics remain. 5. Literature verified: Lu et al 2021 Nanoscale Research Letters 16:99 DOI 10.1186/s11671-021-03557-4 explicitly uses 50% polarization and 100ns SRH; Yin et al 2024 Frontiers of Optoelectronics 17:8 DOI 10.1007/s12200-024-00111-9 explicitly uses 50% polarization, 100ns and SRV=1e4 in different MIS microLED; Baek et al 2023 Nat Commun 14:1386 DOI 10.1038/s41467-023-36773-w is low-current QB/EBL engineering (not source for 50% polarization); Rahman et al 2022 JAP 132:235702 DOI 10.1063/5.0125684 explains composition fluctuations / limits 1D fixed-polarization models, not proof a specific Nonlocal tunneling keyword is mandatory. 6. Do not copy global eBarrierTunneling+hBarrierTunneling with NonLocal Barrier(Region=Clean_EBL Region=DmgL_EBL) Length=4e-6 into current model. Sentaurus documentation states Barrier(...) mesh configuration primarily for direct insulator barriers; AlGaN EBL is semiconductor, actual valid T2022.03 geometry and tunneling masses/method unknown. Turning polarization off only at AlGaN/GaN interfaces does NOT remove InGaN/GaN MQW QCSE. Polarization 0% and 50% allowed only as clear diagnostic/sensitivity hypothetical with original 100% controlled, no arbitrary recalibration. Next: inspect existing n2_des.plt dataset list for DisplacementCurrent/TotalCurrent and 4V values, then SVisual existing n2_4V_final_des.tdr vertical center cutline Ec/Ev, quasi Fermi, n/p, PiezoCharge and current density; ONLY then consider independently versioned 1D controlled stack or 2D half run. 1D loses mesa/sidewall and QS may not converge; no promise faster. Maintain JuSubin 5V_TEST split ownership. No simulation/TCAD source changed.

## 2026-10-12 JuSubin 5V_TEST Radiative integration
OBSERVED: SVisual total 4QW radiative rate integral n2 (NtSide 0) = 40072.82 and n4 (NtSide 1e18) = 7056.261 s^-1 um^-1. Both use the same 8 2D QW regions, total domain area = 0.02400002 um^2. At fixed nominal 5V n4 value is 82.3914% lower. n4 raw total terminal current is also lower (7.050e-12 vs n2 1.4480164608e-11), so this is NOT a matched-current IQE result. SRH, Auger and equal-current analysis are pending. No simulation files changed.

## 2026-10-12 — CAL4V 12 traps OFF; low-J and bulk SRH unresolved (OBSERVED)
- 2026-10-12 이택규 read-only live CAL4V pp2_des.cmd grep confirms twelve explicit `Traps` blocks at 141/161/181/201/221/241/261/281/301/321/341/361, all corresponding `Conc=0` lines 145/165/185/205/225/245/265/285/305/325/345/365. Therefore 4V completed CAL4V n2 is **explicit NtSide trap OFF** (source preprocessing evidence), yet prior MQW 8-QW integrated recombination Rrad=6.286680e-4, SRH=5.134239, Auger=2.127778e-4 (s^-1 µm^-1), radiative fraction 0.01224261249% and SRH 99.98361378%. Those zero-concentration explicit sidewall traps cannot cause observed CAL4V SRH dominance, but unknown other SRV/interface or bulk SRH mechanisms cannot be excluded. Active global Physics contains SRH(), Auger(), Radiative, Fermi, Thermionic, Piezoelectric_Polarization(strain), custom referenced InGaN Scharfetter taumax=1e-7 s; physical carrier transport and 2D current normalization remain unverified. Hypotheses about bad contact, EBL/polarization or carrier imbalance remain UNRESOLVED, not findings. Next read-only inspect current-density normalization in SDevice output and available .plt or existing electron/hole densities in 4V final TDR, and possibly effective QW doping. No code or simulator change. Independent track from JuSubin 5V_TEST trap ON/OFF study.

## 2026-10-12 — CAL4V region Physics audit step (OBSERVED)
- 이택규 provided real CAL4V pp2_des.cmd read-only grep: global Physics line 50, Piezoelectric_Polarization(strain) 64, global SRH() 80; separate Physics(Region="Clean_pGaN") at 126 and 12 Physics(Region="DmgL_...") at 135,159,179,199,219,239,259,279,299,319,339,359. No separate Recombination/SRH declaration and no literal SurfaceRecombination, SurfaceTrap, Interface= matched in this search. Plot SRHRecombination et al at 398+ are output field names, not evidence of extra active recombination. IMPORTANT search omitted Traps, so region-specific explicit traps may still exist; absence of named surface keywords does not prove actual SRV=0. Existing CAL4V referenced InGaN Scharfetter taumax=1e-7s remains confirmed nominal. Root cause of low J/radiative fraction unresolved. NEXT perform read-only `grep -nEi 'Traps|Conc[[:space:]]*=' /user/semi/semi437/tmp/myproject/CMP_BASELINE_1.3.0_CAL4V/pp2_des.cmd | head -n 35` to check n2 trap concentrations. No model changes; separate JuSubin 5V_TEST split task unaffected.

## 2026-10-12 — CAL4V 100ns input confirmed; effective lifetime and low-J unvalidated (OBSERVED)
- 2026-10-12 이택규가 실서버 read-only grep 출력으로 CAL4V actual custom material parameter file `/user/semi/semi437/tmp/myproject/CMP_BASELINE_1.3.0_CAL4V/FASTC1_pp6_des.par`의 `Material="InGaN" { Scharfetter {...} }` 항목을 확인. pp2_des.cmd의 File Parameters가 바로 이 파일을 가리키고 Global Physics에서 SRH() 활성화. InGaN Scharfetter lines 47–53: `taumin = 0.0,0.0`, `taumax=1.0e-7,1.0e-7` seconds, `Nref=1.0e16,1.0e16` cm^-3, `gamma=1,1`, `Talpha=0.0,0.0`, `Tcoeff=0.0,0.0`. Therefore nominal maximum electron/hole lifetime 100ns actually PRESENT in referenced CAL4V custom .par, and missing-entry hypothesis weakens. Scharfetter is doping-dependent; 100ns is a maximum under this parametrization, NOT a verified spatially constant effective QW lifetime. QW doping/concentration and any Material/Region Physics/SRH overrides unknown. This does not solve extraordinarily low raw 4V terminal current or 8-QW 3-rate fraction 0.0122426%, and no rationale to tune params again. NEXT read-only inspect remaining pp2_des.cmd Physics blocks and interface SRV, QW doping and actual injection/2D current scaling, keeping JuSubin's separate NtSide 5V_TEST track untouched. OBSERVED source setting; effective per-point carrier lifetime and physical adequacy UNVERIFIED. No SDevice/model changes.

## 2026-10-12 — CAL4V global Fermi/Thermionic/Piezo/SRH/Auger/Radiative inspected
- 2026-10-12 이택규 CAL4V의 실제 `pp2_des.cmd` lines 14–90 read-only sed 출력 제공. File: Grid=n1_msh.tdr; Parameters=FASTC1_pp6_des.par; Plot=n2_des.tdr; Current=n2_des.plt; Output=n2_des.log. Electrode anode/cathode both initial Voltage=0.0. Global Physics: Temperature=300.0, Fermi, Thermionic, Piezoelectric_Polarization(strain), DefaultParametersFromFile, EffectiveIntrinsicDensity(NoBandgapNarrowing), Recombination(SRH(), Auger(), Radiative). 이 블록은 세 재결합 모델 활성화의 직접 증거지만 InGaN 유효 SRH tau=100ns 또는 국소 재결합 수치의 근거 자체는 아니다. 이전 whole pp2 grep에는 AreaFactor 미표시; 단자 전류 단위, 2D normalization 미확인. 다른 per-material/per-region Physics overrides, 명시적 surface recombination 설정 존재 여부도 아직 미확인. NEXT 별도 CAL4V custom active par `FASTC1_pp6_des.par`에서 InGaN Scharfetter/SRH tau 및 active material blocks 읽기전용 검사; 이후 pp2 global/local Physics 범위와 current scaling 검증. 서버 파일이나 계산 결과 변경 없음. 주수빈의 5V_TEST split parity/QW integration과 다른 독립 track 유지.

## 2026-10-12 — CAL4V pp2 Grid/Parameters/Thermionic/Piezo confirmed; AreaFactor not explicit (OBSERVED)
- 2026-10-12 ~17:xx KST 이택규가 CAL4V 전처리 입력 pp2_des.cmd에서 읽기전용 grep 실제 출력 제공: `20: Grid="n1_msh.tdr"`, `22: Parameters="FASTC1_pp6_des.par"`, `26: Current="n2_des.plt"`, `60: Thermionic`, `64: Piezoelectric_Polarization(strain)`, `462: PE_Polarization/vector`, `466: PiezoCharge`. 주어진 grep 정규식에 대한 `AreaFactor` 결과 없음. 이는 pp2_des.cmd 내 명시적 AreaFactor 항목이 없는 것으로 보인다는 관찰이며, 실제 terminal current A/µm/2D normalization 또는 활성 polarization 전하 크기가 정확하다는 뜻이 아님. Polarization 및 Thermionic 선언은 존재하나 정확한 Physics 범위, piezo activation, parameter value는 추가 확인 필요. 저주입/0.01224% 방사비율의 원인을 단정하지 않으며, 다른 연구원 주수빈이 맡도록 제안된 n2/n4 5V Trap-on/off 작업과 중복하지 않음. NEXT CAL4V pp2 `sed -n '14,90p'` 읽기 전용으로 File/Electrode/Physics/Math/계면 블록 범위 확인; 이후 active .par 및 n2_des.log 2D 단위/AreaFactor audit. 실행 코드 및 결과 변경 없음.

## 2026-10-12 — Team coordination: separate CAL4V low-J and 5V_TEST NtSide tracks (PROPOSED)
- 2026-10-12 ~17:03 KST, current worker 이택규 says he is now working alongside 주수빈 and wants nonoverlapping tasks. Proposed coordination (not confirmed as accepted by 주수빈): 이택규 owns read-only physical Gate0/low-current audit in separate project `CMP_BASELINE_1.3.0_CAL4V` (2D terminal current units/AreaFactor, active InGaN SRH 100ns, QW injection/EBL/polarization) without source modifications; 주수빈 may own `JUSUBIN_FAST_HALF_5V_TEST` NtSide0 Node2 vs NtSide1e18 Node4 5V parity gate (pp2/pp4 deck and .par/mesh differ only trap) followed by paired MQW Rrad/SRH/Auger integrals, avoiding overlapping CAL4V. Both finished sources/results remain protected. Last user-provided `pp4_des.cmd` grep explicitly showed 12 Traps Conc=1e18, confirming planned NtSide1e18 actual preprocessing (pending pp2-vs-pp4 other-input parity). No fresh simulation or technical result here; this is a PROPOSED parallel work allocation. AI cannot directly send task to collaborator's separate chat; share via GitHub as a proposed handoff only.

## 2026-10-12 — 5V_TEST Node4 completed: check NtSide actual trap input
- 2026-10-12 현재 작업자 이택규가 SWB Node4 Explorer 실제 `/user/semi/semi437/tmp/myproject/JUSUBIN_FAST_HALF_5V_TEST/n4_des.out` 마지막 화면 제공. 노드 n4: 5.000E+00 V, electron current 7.534E-14, hole current 6.975E-12, total terminal current 7.050E-12 (log raw values; 2D units/AreaFactor unverified), successful `n4_5V_ckpt_des.sav` and `n4_des.tdr` writes, `Curve trace finished`, `Sentaurus Device simulation finished`, `Good Bye`. Finished Mon 2026-10-12 00:12:02 KST; wallclock 29806.55s (~8h16m46.55s), CPU total 80172.55s, peak memory 3.11GB. **CONFIRMED 5V SDevice n4 completion**, but screenshot does not show NtSide parameter: intended n4 NtSide1e18 split condition NOT CONFIRMED until pp4_des.cmd actual DmgL trap `Conc` audit and parent n2 input comparison. Previous 5V_TEST NtSide0 n2 terminal raw I2D~1.4480164608e-11, so n4 raw current ratio ~0.487; no trap-only causal claim without pp2/pp4 parity. CAL4V 100ns 4V MQW radiative fraction=0.0122426% remains distinct simulation and bias; do not confuse n4 5V with CAL n2 4V. GitHub COMMON_BASELINE.md explicitly says blue InGaN/GaN, xIn=0.15 4QW, nominal ~445nm; desired color BLUE not red, spectral peak not verified by EL. Researcher asks whether normal efficiency '0.1': distinguish fractional 0.1=10%, 0.1%=0.001 as fraction, 0.1 A/cm2 current density not an efficiency. None is default expected at arbitrary J; literature (Kou 2019 10.1364/OE.27.00A643; Baek 2023 10.1038/s41467-023-36773-w; Wang 2023 10.1038/s41467-023-43472-z) confirms blue microLED efficiency depends on J, fabrication and sidewalls. CAL 0.01224% is modeled MQW 3-mechanism radiative share, NOT observed experimental EQE, and physical low-J Gate0/2D current normalization still open. NEXT read-only `grep -nE 'Conc[[:space:]]*=' /user/semi/semi437/tmp/myproject/JUSUBIN_FAST_HALF_5V_TEST/pp4_des.cmd | head -n 16` to confirm actual trap concentrations. Further compare pp2/pp4 other physics/current and matched 5V QW recombination; preserve all existing outputs. No server code modified.

## 2026-10-12 — Low-J CAL4V physical plausibility assessment
- 2026-10-12 Research assessment (이택규 question whether CAL4V radiative fraction 0.01224% is typical): Treat result as unusually low vs peer-reviewed working MicroLEDs, NOT sufficient proof of a model defect. Evidence: CAL4V 4.000V 2D raw terminal current 3.498e-14 (assuming A/µm), conditional half width ≈2µm gives J=(3.498e-14/2)*1e8≈1.749e-6 A/cm²; current conversion/AreaFactor/actual injection/steady-state remains unverified. Thus this is ~0.01/1.749e-6 ≈5718x below a published low-J example 0.01 A/cm² and ~0.1/1.749e-6≈57176x below 0.1 A/cm² benchmark. Published 3.5µm NBE-etched blue MicroLED Nature Communications 2023 DOI 10.1038/s41467-023-43472-z reports peak EQE 37.5% around 3 A/cm² and at 0.01 A/cm² only ≈26% relative droop; Nature Communications 2023 DOI 10.1038/s41467-023-36773-w reports 10x10µm blue MicroLED EQE 3.00% at 0.1 A/cm². Neither EQE benchmark is directly comparable to this model's MQW three-rate radiative share due to injection, geometry, sidewall processing and extraction differences. SRH normally dominates extremely low-current regime (literature-supported), but here NtSide0 still high SRH implies bulk/volume SRH or injection bottleneck rather than explicit sidewall trap; cannot infer causal parameter without matching sample and checking effective par. Existing parent 1ns at 5V had 0.10947% integrated QW fraction; CAL100ns at 4V is NOT matched bias, so changing lifetime cannot be causally judged. Recommended PRIORITY: verify current units, 2D AreaFactor, actual working J, effective InGaN 100ns parameter overrides, p/hole-injection/EBL/polarization/quantum well carrier densities, compare QW rates at same current and bias before baseline freeze, and avoid unmotivated long reruns. This is literature-backed review/diagnostic recommendation; NO simulation/model edit or confirmation of a single root cause.

## 2026-10-12 — CAL4V 4V MQW 8 regions integrated, SRH dominates (OBSERVED)
- 2026-10-12 이택규가 Sentaurus Visual 캡처 3장으로 완료된 `CMP_BASELINE_1.3.0_CAL4V` `n2_4V_final_des` (4.000V; custom InGaN 100ns Scharfetter taumax model) 8개 **2D** QW 영역 `Clean_QW1..4 + DmgL_QW1..4` 적분 결과를 제공. 세 필드 모두 정확히 동일 영역, Total Domain=2.400002e-02 µm². 전체 적분값 [s^-1 µm^-1]: RadiativeRecombination=6.286680e-04; srhRecombination=5.134239; AugerRecombination=2.127778e-04. 합=5.1350804458. Radiative/(Rrad+SRH+Auger)=0.01224261249%; SRH share=99.98361378%, Auger=0.004143612%. 여기서 방사비율은 해당 세 재결합 필드의 **MQW spatial integrated radiative fraction**이며, 100ns 모델 소자/실험 검증 IQE 또는 EQE가 아님. QW1 Clean+DmgL accounts for approx 98.78% all-4QW Rrad. DmgL 4QW only radiative ≈5.35942e-05 and SRH≈0.020185 (subtract clean 4QW totals; rounded), not independent lifetime physics validation. Preexisting 1ns parent result (NtSide0, **5V**) 4-QW Clean+DmgL Rrad=40072.8158452, SRH=36562944.9075, Auger=1599.706168587 and radiative fraction=0.1094747566%; because these are at DIFFERENT biases (100ns 4V, 1ns 5V), cannot attribute change to lifetime or claim 100ns improves/worsens IQE. Parent 4V near-terminal-current PLT exists but 4V TDR spatial map not yet established. Low-J Gate0 and current-normalization/physical validity still UNRESOLVED. Next inspect other user-reported completed NtSide1e18 split normal-finish log; for IQE causality compare same J/voltage/regions/geometry and effective .par, ideally reuse saved checkpoints, avoid rushing new multi-day run. No code/server run changed.

## 2026-10-12 — CAL4V 4 Clean QWs rates verified; damaged QWs pending
- 2026-10-12 이택규 provided THREE SVisual Field Integration screenshots for CAL4V final dataset `n2_4V_final_des`, 4.000V, selecting ONLY the four dimension-2 regions `Clean_QW1` through `Clean_QW4` (not damaged sidewall strips). Recombination integrals unit s^-1 um^-1, in QW1/QW2/QW3/QW4 order: Radiative [5.674131e-4, 7.202020e-6, 4.579290e-7, 8.117469e-10] (displayed total 5.750738e-4); srhRecombination [4.940556, 1.246185e-1, 4.882792e-2, 5.108214e-5] (displayed total 5.114054); Auger [2.045051e-4, 1.234635e-7, 1.495005e-8, 8.907546e-11] (displayed total 2.046436e-4). Four Clean QW total area 2.394002e-2 um2. With displayed rounded totals sum=5.1148337178 and eta_rad,clean=0.01124326%, eta_SRH,clean≈99.9848%; QW1 accounts ~98.67% of clean-QW Rrad, ~96.61% clean-QW SRH. This is CONFIRMED SCREENSHOT-BASED 4-CLEAN-QW regional recombination fraction, NOT the full MQW IQE: `DmgL_QW1..4` not selected, no 1ns matched bias / optical injection calibrated comparison. Do NOT compare raw 4V clean-QW value to earlier 1ns 5V full-Clean+DmgL MQW radiative fraction (0.10947%) as lifetime-causality. Next select the 4 additional `DmgL_QW1..4` true 2D regions (not `Clean_QW# + DmgL_QW#` interface rows), while keeping Clean_QW1..4, repeat three integrations, check exactly 8 regions and no other domains, then compare and validate AreaFactor/current. Low-J baseline gate remains UNRESOLVED; no model or server code modified.

## 2026-10-12 — CAL4V clean QW1 regional recombination measured (not whole MQW)
- 2026-10-12 이택규 공유 SVisual `CMP_BASELINE_1.3.0_CAL4V/n2_4V_final_des` Field Integration 실제 결과: Dimension 2 region `Clean_QW1` 하나만 선택, Domain=5.985012e-03 um^2; RadiativeRecombination=5.674131e-04 s^-1 um^-1; srhRecombination=4.940556 s^-1 um^-1; AugerRecombination=2.045051e-04 s^-1 um^-1. 3항 합=4.9413279182 s^-1 um^-1. Clean_QW1에 한정한 radiative fraction =0.0114830084%, SRH fraction=99.9843783%. VERIFIED screenshot-based single-region integrations and ARITHMETIC; NOT entire four QWs, not total device IQE. Other QWs may differ substantially. Next integrate 2D volume Clean_QW1..4 AND DmgL_QW1..4 in all three fields (avoid `Clean_QW1+DmgL_QW1` interface rows if shown as Dimension 1). Compare 100ns 4V with 1ns at matched V/J and check current normalization. No TCAD source edits. NtSide1e18 split separate log verification remains.

## 2026-10-12 — CAL4V saved field maps confirmed; QW integrals pending
- 2026-10-12 이택규 제공 Sentaurus Visual T-2022.03 screenshots for `CMP_BASELINE_1.3.0_CAL4V` loaded dataset `n2_4V_final_des` (saved final 4V field). Observed Scalars `RadiativeRecombination` visible, color range min -8.67029e-34 max 7.00132e13 cm^-3 s^-1; `srhRecombination` visible, min -6.57253e-06 max 2.98898e18 cm^-3 s^-1. Earlier screenshot showed `AugerRecombination` as available Scalar. Mesh status shows Elements=138194, Points=65513. These are MAXIMUM VALUES ACROSS DISPLAYED SPATIAL FIELD and may not be colocated / may be in different physical regions. DO NOT interpret ratios of maxima as IQE or whole-QW integrated recombination; maxima do not establish 100ns physical IQE improvement. Need use Regions tab to identify Clean_QW1..4 and DmgL_QW1..4 region names in current saved TDR, then integrate RadiativeRecombination, srhRecombination, AugerRecombination separately in matched QW regions, ensure geometry/units 2D and compare to prior 1ns at matched bias. Other NtSide1e18 split separately pending log verification. Data only displayed, no 3-rate integral or new run/code change.

## 2026-10-12 — CAL4V 4.000V endpoint/current confirmed (OBSERVED)
- 이택규가 실제 `CMP_BASELINE_1.3.0_CAL4V/n2_des.log` grep 출력 공유. 마지막 `Computing BE-step from 0.799739 s to 0.8 s (Stepsize: 2.6098e-04 s)` 직후 `anode 4.000E+00 5.270E-20 3.498E-14 3.498E-14`가 표시됨. 직전 단계 0.798939→0.799739s에서는 anode 3.999V, 총전류 표기 3.496E-14. 앞서 확인된 동일 Node2 `Curve trace finished` / `Good Bye` 및 final `n2_4V_final_des.tdr`, `n2_4V_ckpt_des.sav` 저장과 연결되므로 100ns CAL4V에서 최종 time 0.8s / anode 4.000V, 로그 전류 마지막 열 3.498E-14 달성과 정상 완료 CONFIRMED. 로그 전류 물리 단위/2D AreaFactor 및 정상 DC상태는 독립 검증 미완료; 기존 기록의 2D A/um 관행에 따른 원시 수치이며 조건 없이 면적 전류밀도나 IQE로 간주하지 않는다. 참고: 기존 1ns 5V_TEST 가까운 4.003369V에서 I2D=3.505521343e-14였고 CAL4V 4.000V와 약 0.2% 원시 전류 차이이나 서로 완전한 동일 바이어스 아님. 100ns의 재결합 개선 여부 미확정. NEXT 이미 확보한 final TDR의 4QW별 Radiative/SRH/Auger 적분과 비교전류 정상화 후 연구 판단; 별도 NtSide1e18 split은 실제 로그 미검증. 원본 데이터 보존.

## 2026-10-12 — CAL4V 100ns n2 실제 SDevice 완료 (CONFIRMED normal finish; physical baseline not yet validated)
- Screenshot supplied by current worker 이택규 of SWB Node 2 Explorer in `/user/semi/semi437/tmp/myproject/CMP_BASELINE_1.3.0_CAL4V/n2_des.out` confirms `Curve trace finished.`, `Plot(FilePrefix="n2_4V_final")` written to `n2_4V_final_des.tdr` successfully, `Save(FilePrefix="n2_4V_ckpt")` wrote `n2_4V_ckpt_des.sav` and circuit .sav, `n2_des.tdr` written, `Sentaurus Device simulation finished`, `Good Bye !`. Completed on Mon Oct 12 01:12:13 2026 (KST); wallclock 29706.72s (~8h15m6.72s), total CPU 84070.27s (~23h21m10.27s), peak memory 4.05 GB. Status **OBSERVED/CONFIRMED NORMAL SDEVICE FINISH and saved spatial final state**, replacing prior RUN-CLICKED-ONLY uncertainty for this CAL4V n2. Important: screenshot tail does NOT show numeric final anode V/current, nor `pp2_des.cmd` active physics/Goal/FinalTime, so numerical 4.000V endpoint and current/IQE are NOT YET EXTRACTED/INDEPENDENTLY VERIFIED. Prior source Goal=4.0, FinalTime=0.8, InGaN Scharfetter taumax 100ns were reviewed in previous conversation. Other reportedly completed NtSide=1e18 split not yet supported by its own log. Baseline physical Gate0 (low J, radiative fraction ~0.1095% old 5V) remains open. Protect saved results and existing 5V parent. Next: read-only last bias/current in n2_des.log or n2_des.plt, inspect n2_4V_final_des.tdr, extract 4 QW integrated radiative/SRH/Auger and compare matched V/J to old 1ns; independently inspect NtSide1e18 node output.

## 2026-10-12 — 두 Run 완료 보고 / 증거 검증 대기
- 상태: USER-REPORTED 완료, 실제 로그 종료 및 출력 존재는 UNVERIFIED.
- 이택규가 2026-10-12 대화에서 주수빈이 전날 실행해 두고 간 '두 개' 시뮬레이션이 모두 끝났다고 보고. 직전 인수인계상 대상은 (1) 기존 `JUSUBIN_FAST_HALF_5V_TEST` 기반 NtSide=1e18 split과 (2) `CMP_BASELINE_1.3.0_CAL4V` (100ns, 0→4V)로 추정되며 **어느 두 SWB node인지 실제 로그나 화면으로 확인하기 전까지 프로젝트/노드 매칭 미검증**. 사용자 보고는 완료 주장의 근거이나 actual SDevice `Good Bye`/final V/timestep/terminal current/PLT/TDR/SAV는 미제공. NtSide=1e18 case가 NtSide-only matched input인지도 재확인 필요. 새 런이나 baseline freeze를 의미하지 않음. 기존 5V_TEST NtSide0 및 5V CAL 보호. 다음: 두 SWB 노드 이름, `n*_des.log` 마지막 35~50행, `pp*_des.cmd` Goal/Trap, 생성 PLT/TDR/SAV 확인→주입 전류 및 4QW Rrad/SRH/Auger를 동일 바이어스/전류 조건에서 비교. Gate0 낮은 J, 물리적 IQE/Full-Half 검증은 계속 미해결.

## 2026-10-11 — JuSubin reports 4V CAL4V Run initiated after FinalTime=0.8 check (USER-REPORTED; SOLVER START UNVERIFIED)
- Worker 주수빈 explicitly reports checking `FinalTime=0.8` in separately cloned `CMP_BASELINE_1.3.0_CAL4V/sdevice_des.cmd` and clicking SWB **Run** for the new CAL4V simulation. The previous screenshot independently verified this clone's `Goal anode Voltage=4.0`, post-transient `Plot(FilePrefix="n@node@_4V_final")` and `Save(FilePrefix="n@node@_4V_ckpt")`, and custom `FASTC1_pp6_des.par` InGaN Scharfetter `taumax=1.0e-7s` for electrons/holes. New `FinalTime=0.8` is **USER-CONFIRMED**, not in a new screenshot. This retains nominal 5V/s ramp 0→4V. Source editing DONE by user; SWB Run action USER-REPORTED.
- Do NOT claim run has entered SDevice, succeeded or finished; **no new generated `ppN_des.cmd`, `nN_des.log`, job status, process PID, PLT, spatial TDR or SAV supplied yet.** SWB may auto-preprocess on Run; verify actual preprocessed Goal=4.0 FinalTime=0.8 Plot/Save and parameter file, and initial log for syntax/error/accepted time steps. End-point Plot/Save created only after successful final solve. Do not promise it finishes tonight.
- NEXT short READ-ONLY run-health check in `/user/semi/semi437/tmp/myproject/CMP_BASELINE_1.3.0_CAL4V`: `ls -lt n*_des.log n*_des.err n*_des.out 2>/dev/null | head -n 12`; based on actual node filename, `tail -n 35 nN_des.log` and `grep -nE 'FinalTime|Voltage|4V_final|4V_ckpt|Parameters' ppN_des.cmd`; inspect SWB status screenshot if no logs yet. Leave existing 5V `CMP_BASELINE_1.2.0_CAL` and completed `JUSUBIN_FAST_HALF_5V_TEST` untouched; NtSide1e18 separate split status also not yet confirmed.
- Scope: exploratory SRH 100ns/4V sensitivity model. Prior low-J Gate0 and 5V_TEST physical baseline freeze unresolved. No ChatGPT access to school server, no direct run or code edit by assistant.

## 2026-10-11 ~17:4x KST — JuSubin CAL4V cloned source edit and 100ns .par CONFIRMED (OBSERVED screenshot; preprocess/run pending)
- Worker 주수빈 supplied terminal screenshot from directory `CMP_BASELINE_1.3.0_CAL4V` showing actual post-edit `sdevice_des.cmd` tail: `Goal {Name="anode" Voltage=4.0}`, old transient step controls retained (`InitialStep=1e-5, MinStep=1e-9, MaxStep=1e-3, Increment=1.2`), `Coupled(Iterations=15){Poisson Electron Hole}`, following Transient close `Plot(FilePrefix="n@node@_4V_final")` then `Save(FilePrefix="n@node@_4V_ckpt")` still inside overall Solve. Source edit **OBSERVED/CONFIRMED** (unlike prior unexecuted terminal heredoc).
- Separate local-to-server read-only grep in screenshot confirms cloned custom `FASTC1_pp6_des.par` `Material="InGaN" {Scharfetter {taumin=0,0; taumax=1.0e-7,1.0e-7; Nref=1.0e16,1.0e16; gamma=1,1; Talpha/Tcoeff/Etrap=0}}` at lines 46–56. Thus intended 100ns **max lifetime input** preserved in clone; material effect in finished simulation not yet proven.
- Screenshot `tail` is cropped ABOVE final-time declaration; `FinalTime=0.8` and actual mesh/grid existence require further independent read-only check. Earlier sed command was instructed to set it, but only Goal4 and Plot/Save + material par can be asserted from current image. No intermediate 3.8V Plot/Save appears, and **recommend NOT adding** it now because it is optional and user wants to launch promptly; final 4V Plot/Save suffice if entire sweep converges.
- NEXT READ-ONLY in cloned project: `grep -nE 'FinalTime|Voltage|FilePrefix|Plot\(|Save\(' sdevice_des.cmd` confirm FinalTime0.8, Goal4, output; `ls -lh n1_msh.tdr` optional if SDE output reused. SWB Preprocess on CAL4V node only; inspect generated ppN for actual Goal/FinalTime/Plot/Save and Parameters .par; Run only after preprocessing is clean, monitor early log; preserve running original `CMP_BASELINE_1.2.0_CAL` 5V and completed `JUSUBIN_FAST_HALF_5V_TEST`. User has not shown preprocess, run, or 4V TDR.
- Physical low-J Gate0 and paper-grade baseline freeze remain unresolved.

## 2026-10-11 17:39 KST — JuSubin confirms CAL4V clone still 5V source, before terminal patch (OBSERVED)
- User terminal screenshot directly shows normal shell read-only grep of `/user/semi/semi437/tmp/myproject/CMP_BASELINE_1.3.0_CAL4V/sdevice_des.cmd`: line 587 `FinalTime = 1.0`, line 597 `Voltage = 5.0`, line 608 `FilePrefix = "n@node@_5V_ckpt"`. There are also 0V initial electrodes at lines 38/43. No `3p8V`, `4V_final`, `4V_ckpt`. Confirms previous lengthy Python heredoc did NOT change this clone; no 4V simulation launched. Existing CAL5V remains separate active job.
- Decision: perform safe backup and short single-line shell sed edits in clone only. Replace FinalTime1.0→0.8, transient Goal Voltage5.0→4.0 (preserving 5V/sec rate), rename post-transient checkpoint to 4V, insert spatial Plot at 4V; optionally add intermediate t=.76 (~3.8V) Plot and Save once Solve shape checked. Do not touch 0V electrode defaults or custom CAL InGaN Scharfetter `taumax=1e-7`. Verify effective custom .par after clone; current `sdevice_des.cmd` grep alone does not prove clone's material params.
- NEXT: backup `sdevice_des.cmd` within `CMP_BASELINE_1.3.0_CAL4V`, use short commands in ordinary shell, grep/tail source after, SWB Preprocess only and check generated ppN/Plot/Save before RUN. This is a diagnostic 4V CAL, not frozen physical baseline. No remote edit performed by ChatGPT.

## 2026-10-11 17:20 KST — CAL 4V clone patch pending (OBSERVED source, NOT RUN)
- User screenshot confirms source Solve with original anode Goal=5V, FinalTime=1.0, post-Transient 5V Save. 4V new clone only: Goal=4V, FinalTime=.8, intermediate Plot/Save at t=.76 (~3.8V), final Plot/Save at 4V, same 100ns custom .par and NtSide0.
- Running 5V CAL untouched; original 5V_TEST NtSide0 and NtSide1e18 plan separate. Next user clone+edit source, Preprocess, verify expanded command/par, RUN and show log. Baseline low-J Gate0 persists.

## 2026-10-11 — JuSubin DECISION: stage CAL 100ns 4V branch for run today (CODE PROPOSAL, NOT APPLIED)
- Worker 주수빈: in addition to a separate 5V_TEST NtSide=1e18 split, wants to edit today's 100ns CAL maximum applied voltage from 5V to 4V and launch before leaving. User explicitly requested code revision, but **school-server SWB files are not directly accessible from GitHub/ChatGPT**; no server changes or run verified. Running original `CMP_BASELINE_1.2.0_CAL` last accepted ~4.179V is NOT to be edited in-place, since altering on-disk input cannot retroactively make it save the earlier ~4.0V TDR.
- Planned versioned clone, tentative unique project name `CMP_BASELINE_1.3.0_CAL4V` (must check not already used on school server before creation). Preserve original CAL and 5V_TEST, and 100ns InGaN Scharfetter custom `FASTC1_pp6_des.par`. New case NtSide=0, all material/physics/mesh/solver unchanged except intentional voltage sweep endpoint and output scheduling.
- Known 5V parent/CAL 0→5V ramp: Transient InitialTime=0, FinalTime=1.0s, Goal anode Voltage=5.0V, InitialStep=1e-5, MinStep=1e-9, MaxStep=1e-3, Increment=1.2, Coupled Iterations=15; post-transient Save named `n2_5V_ckpt`. For matching original 5V/sec ramp up to 4V, change BOTH `FinalTime=0.8` AND `Goal {Name="anode" Voltage=4.0}` (changing only Goal with FinalTime=1 changes dV/dt), and after completed Transient add explicit `Plot(FilePrefix="n@node@_4V_final")` and `Save(FilePrefix="n@node@_4V_ckpt")` within Solve. TDR contains QW spatial fields selected by existing Plot section; PLT stores IV. Do not change Mesh, NtSide, active custom 100ns lifetime, Math/Physics, or original parent's already-completed results.
- Guardrail before copy/paste full live code: **READ ONLY** `sed -n '580,612p' /user/semi/semi437/tmp/myproject/CMP_BASELINE_1.2.0_CAL/pp2_des.cmd` and `sed -n '/^Solve[[:space:]]*{/,/^}/p' /user/semi/semi437/tmp/myproject/CMP_BASELINE_1.2.0_CAL/sdevice_des.cmd` (second command could be adapted for braces); actual live Solve block not fully shared yet, avoid replacing initialization portions. Source file `sdevice_des.cmd` edited in SWB clone, **never manually modify preprocessed `pp2_des.cmd`**. Clone preprocess validate Goal=4/FinalTime=.8, Plot/Save paths, custom .par 100ns, then run node2 only and confirm new log/TDR. 4V convergence is not proof physical baseline/IQE valid; low-J Gate0 remains.
- Status: design explained and evidence-based syntax from Sentaurus Training chapters sd_8/sd_1; user hasn't shown revised live cmd, preprocessing or run log. 5V CAL process not interrupted; 5V_TEST NtSide1e18 launch unverified.

## 2026-10-11 — 주수빈 DECISION: use completed 5V_TEST NtSide=0 reference; proceed with NtSide=1e18 split (DECISION / RUN NOT YET VERIFIED)
- Worker 주수빈 explicitly states CAL runtime is too costly and decides to continue without waiting by using `JUSUBIN_FAST_HALF_5V_TEST` completed NtSide=0, 0→5 V 5V-tested solver result as **working comparative parent** and launching/checking a companion **NtSide=1e18** SWB split. This is a concrete research workflow decision, **not proof NtSide=1e18 run started, preprocessed, converged, or reached 5 V**. Keep NtSide=0 files/results and archived parent unchanged; retain CAL as separate 100ns hypothesis/sensitivity (no stop authorized).
- VERY IMPORTANT provenance: older different branch Sep26 Node12 NtSide=1e18 initialized and failed; its Node6/12 PP decks .par were different/stale, so cannot call old completed NtSide0 and old failed NtSide1e18 an apples-to-apples test. New planned split must come from **the same 5V_TEST SDE/SDevice/custom .par revision** and differ in NtSide only; check effective preprocessed trap Conc at all intended damaged regions and consistent Physics/Math/Solve/parameter reference, rather than simply reusing stale cached output. If same-project split risks invalidating completed results, back up/archive first or clone a separately versioned SWB project per PROJECT_NAMING_CONVENTION.
- QUICK PRE-RUN GATE: (1) preserve `JUSUBIN_FAST_HALF_5V_TEST` completed node n2 log/PLT/TDR and input hash, (2) SWB split setting NtSide=0 vs 1e18 while preserving 0 branch, (3) preprocess new SDevice node and compare new `ppN_des.cmd` with completed `pp2_des.cmd` ignoring expected NtSide trap Conc/output node names, verify `FASTC1_pp6_des.par` same physics and exact 5V goal, (4) only then run new trap-ON SDevice, monitor initial log for convergence and 5V completion. Avoid waiting multi-days for a broken parameter or cached source. Do not regenerate new `sdevice.par` default-Silicon or mix CAL 100ns custom .par into 1ns parent.
- Research qualification: this choice is a **working/numerical baseline operational decision**, NOT scientific Common Baseline freeze; original parent low-J Gate0 and QW SRH issue persist (4QW radiative share 0.10947%, provisional J_5V~7.24e-4 A/cm²). NtSide1e18 can serve comparison only if both branches truly share identical physical input except trap concentration, and trap-on converges. Publication-level A/B IQE still requires current/AreaFactor + physical injection, region-integrated rates and mesh/full equivalence.
- No direct school-server SWB run/start/edit from ChatGPT in this turn; user announced plan. Next: request SWB parameter table/tree screenshot showing both NtSide values or new node PP command output; guide preprocess check then run. CAL preserved.

## 2026-10-11 — JuSubin corrects baseline diagnosis chronology: CAL built from prior TaekGyu audit (CONFIRMED historical records; physics still UNRESOLVED)
- Worker 주수빈 pointed out that 이택규 had **already analysed** `JUSUBIN_FAST_HALF_5V_TEST`'s low-current/low-radiative issue on 2026-10-09 and purposely modified cloned CAL. Cross-checked LeeTaekGyu TIMELINE: complete 5V_TEST NtSide0 4-QW integrated Rrad=40072.8158452, SRH=36562944.9075, Auger=1599.706168587 [s^-1 um^-1], Rrad fraction≈0.1094747566%. These show strong *bulk SRH* recombination in QWs with sidewall parameter NtSide0, not an established sole cause of low contact current.
- Actual factory `MaterialDB/InGaN.par` was inspected by 이택규: default `Scharfetter taumax=1e-9s` both carriers (other defaults C=2e-10, Auger A=1e-30); independent published 100ns case motivated a **literature-based hypothesis/sensitivity check**, NOT proven cause. On 2026-10-10 researcher saved cloned `CMP_BASELINE_1.2.0_CAL/FASTC1_pp6_des.par` with `Material="InGaN" { Scharfetter { taumin=0,0; taumax=1e-7,1e-7; Nref=1e16,1e16; gamma=1,1; Talpha/Tcoeff/Etrap=0 } }`; live file output and user's clarification **OBSERVED/CONFIRMED FILE EDIT**. Parent 5V_TEST preserved. Effective spatial lifetime/100ns impact in running CAL and physical model validity not yet validated.
- IMPORTANT corrected guidance: do **not** ask JuSubin to repeat baseline initial material-file audit or claim CAL was unmotivated. The existing diagnosis was performed and one candidate repair attempted, but low-J Gate0 NOT closed. At nearly matched bias, parent 5V_TEST ~4.00337V PLT I2D=3.505521343e-14 A/um and CAL ~3.99967V I2D=3.497895e-14 A/um (~0.22% raw difference across nonexact biases); this does not show improved injected current at ~4V (nor definitively proves the 100ns runtime effective). Parent 5V at 1.44801646e-11 A/um remains low under conditional normalization. IQE changes at matched injection require spatial QW outputs, which CAL currently lacks near 4V.
- NEXT: review previous baseline audit conclusions as starting point; evaluate CAL relative to parent at matched current/voltage (and QW rates when output exists), verify effective lifetime if scientifically necessary without assuming earlier file work wasn't done. Investigate EBL/transport/polarization/current normalization *remaining* questions, not restart known SRH discovery. Preserve active CAL until output/checkpoint plan; original Common Baseline still not frozen. No school-server changes.

## 2026-10-11 — JuSubin asks to reuse completed 5V_TEST as working baseline (PROPOSED; freeze NOT approved)
- Worker: 주수빈. Research question: instead of waiting for extremely slow `CMP_BASELINE_1.2.0_CAL` 100ns-sensitivity run, can the already completed `JUSUBIN_FAST_HALF_5V_TEST` serve as baseline?
- Review: **YES as numerical/working reference ("solver golden")**, because `JUSUBIN_FAST_HALF_5V_TEST` NtSide=0 achieved full 5.000V transient on 2026-10-09 14:29:52 KST with log completion, and existing TDR/PLT/mesh can be audited without new expensive SDevice runs. **NO as physically validated, frozen common baseline** yet. Distinguish computation completion from qualified MicroLED operation.
- Pending Gate0: raw 2D I2D=1.44801646e-11 A/um at 5V, conditional J≈7.24e-4 A/cm² using 2µm half mesa and documented convention (2D normalization, geometry, AreaFactor, displacement/steady-state still need independent verification); all-QW radiative recombination share previously estimated ≈0.1095% is **not an independently validated IQE**. No proof realistic LED injection despite solver success. Region-specific Mg incomplete-ionization species interpretation, QW material/lifetime/polarization/transport remain unqualified.
- Validation gates: NtSide=0 trap OFF 12 regions verified; NtSide=1e18 trap-ON matched-reference solution not established. Half+Coarse vs Full/Fine mesh/geometry convergence, A/B common conditions and source hashes/clean-account reproduction still pending.
- Proposed approach: preserve `JUSUBIN_FAST_HALF_5V_TEST` and archived source unchanged; treat as WORKING numerical reference, not overwrite `COMMON_BASELINE.md` "freeze". Do inexpensive READ-ONLY audit of completed n2_des.plt/TDR/pp2 cmd and current components / 2D J, QW band/injection/recombination, then target one well-justified calibration/short pilot in a new versioned copy only after researcher approval. Compare matched J and trap-on; proceed to publication-level Project A/B only after physical Gate0. CAL sensitivity does not gate initial audit; keep running job unchanged unless user explicitly decides stop after spatial data preservation plan.
- Status: PROPOSED, no SWB/TCAD changes executed in this response.

## 2026-10-11 ~16:5x KST — JuSubin proposes 4V instead of 5V for future CAL runs (PROPOSED / NOT IMPLEMENTED)
- Researcher asks whether very slow 5V `CMP_BASELINE_1.2.0_CAL` run should instead have 4V endpoint and what applied bias represents; assistant reviewed `CMP/COMMON_BASELINE.md`: Common Physics explicitly says `Initial forward sweep 0 → 5 V`, but does **not** document a special physical 5V threshold or numeric reason it is mandatory.
- Interpretation: 5V was a broad initial forward-bias characterization limit for I–V, injection and sidewall defect comparison, **not a validated device operating voltage**. InGaN/GaN LED IQE and A/B comparisons need meaningful injected current density and QW recombination at matched J; fixed applied bias alone is not the acceptance criterion.
- Existing completed `JUSUBIN_FAST_HALF_5V_TEST`: nominal half-width normalized 5V J ~7.24e-4 A/cm2 (LOW-J Gate0). Separate `CMP_BASELINE_1.2.0_CAL` 100ns transient PLT at 3.99967374V: I2D 3.497895e-14 A/um, conditional nominal J ~1.75e-6 A/cm2 for 2um width; most recent accepted ~4.179V I2D 5.555e-14 A/um, conditional J ~2.78e-6 A/cm2. Geometry/AreaFactor/displacement and SRH lifetime differences prevent direct physical A/B comparison. Low J remains unresolved irrespective of choosing 4V.
- 4V **diagnostic/pilot upper limit is technically acceptable as a proposal**, not common-baseline freeze or universal A/B production cutoff. Do not alter original Common Baseline's 0→5V definition or live CAL without explicit approval. Current CAL already above 4V, so editing endpoint/aborting now will not retroactively produce a saved 4V spatial TDR; current preprocessed `Save(FilePrefix="n2_5V_ckpt")` is after Transient, no 4V intermediate Plot/Save seen. If using new separately cloned 4V pilot, choose explicit time-voltage ramp and in-run 4V spatial output, preserve comparable rate/physics when comparing to 5V parent, verify 100ns effective .par override and do minimal convergence test before full solve.
- NEXT: Read-only confirm full Transient `Goal` via `sed -n '580,612p' .../pp2_des.cmd`, evaluate data-save paths and conditional termination. Decide separate 4V pilot after user confirmation. No school-server operations or code changes.

## 2026-10-11 ~16:46 KST — JuSubin CAL node2 Plot/Save audit (OBSERVED pp2_des.cmd excerpt)
- User-provided screenshot of READ-ONLY grep on actual `/user/semi/semi437/tmp/myproject/CMP_BASELINE_1.2.0_CAL/pp2_des.cmd`. `File` section lines 20-28 points `Grid="n1_msh.tdr"`, `Parameters="FASTC1_pp6_des.par"`, `Plot="n2_des.tdr"`, `Current="n2_des.plt"`, `Output="n2_des.log"`. `Plot { ... Potential ... }` at lines 379-582 specifies **variables**, not a bias-specific snapshot schedule.
- `Transient(` lines 585+, `InitialTime=0.0`, `FinalTime=1.0`, `InitialStep=1e-5`, `MinStep=1e-9`, `MaxStep=1e-3`. After `Transient` closes at lines 604-605, `Save(FilePrefix="n2_5V_ckpt")` occurs at lines 607-609. The grep listed **no intermediate in-transient `Plot(Time=...)` or `Save(Time=...)`** for ~4V.
- Interpretation: existing `n2_des.plt` records terminal I–V near 4V, but neither setting the global TDR filename nor declaring Plot variables proves a 4V spatial TDR exists. Post-transient Save is reached on normal traversal of the Solve sequence after Transient, not automatically at 4V. Do NOT Stop/Abort CAL before assessing loss of unsaved spatial state. Previous top-level n2 listing showed no n2*.tdr/sav; alternate paths not excluded.
- Note line584 comment `Short syntax/mesh/physics smoke: 0 -> 0.3 V only` appears inconsistent with independently accepted ~4.179V; it may be stale and is not proof of active goal. The actual `Goal` lines were not visible in grep; verify `sed -n '580,612p' .../pp2_des.cmd` READ-ONLY before asserting exact ramp mechanics or Save execution.
- NEW attention: `Parameters="FASTC1_pp6_des.par"`; intended 100ns lifetime override should be checked against the *effective* parameter file and runtime log before claiming calibration, but do not change a running model.
- Status OBSERVED command excerpt / UNRESOLVED 4V spatial TDR, 5V completion and physical low-J Gate0. No SWB/SDevice/CAL changes.

## 2026-10-11 ~16:45 KST — JuSubin locates CAL pp2_des.cmd (OBSERVED)
- READ-ONLY `ls -lh .../CMP_BASELINE_1.2.0_CAL/*des.cmd` screenshot verifies three files: `FASTC1_pp6_des.cmd`, `pp2_des.cmd`, `sdevice_des.cmd`. Node2 `pp2_des.cmd` present (~5.8 KB, Oct10 00:40). No file body/Plot/Save schedule was printed yet; no proof of a 4V spatial TDR.
- Previous accepted 100ns CAL state ~4.179 V; screenshot shows old log only and cannot establish further progress. Existing low-J baseline Gate0 unresolved.
- NEXT read-only inspect `grep -nEi -C 4 'Plot|Save|CurrentPlot|Time[[:space:]]*=' /user/semi/semi437/tmp/myproject/CMP_BASELINE_1.2.0_CAL/pp2_des.cmd | tail -n 120` and, if appropriate, alternate TDR locations. No changes to CAL process, solver or source.

## 2026-10-11 ~16:41 KST — JuSubin 100ns CAL accepted ~4.179V (OBSERVED screenshot)
- Actual `CMP_BASELINE_1.2.0_CAL/n2_des.out` screenshot: accepted BE 0.835804→0.835806s (`RHS=7.30e-04<1e-3`), anode voltage ~4.179V, total terminal current 5.555e-14 A/um in the documented 2D convention. About **83.58% of the 0→5V voltage sweep**, not compute time; prior Oct10 saved ~4.14965V -> +~0.029V.
- Next BE 0.835806→0.835808s trial Newton RHS ~1.03e-3–1.09e-3 (iterations 2-6), still above 1e-3; later acceptance/failure not in screenshot. 5V completion/ETA **UNRESOLVED**, no observed fatal termination.
- Gate0 remains **LOW-J UNRESOLVED**; 4V spatial TDR/Save currently not confirmed. Do NOT Stop/Abort CAL solely from terminal voltage. Next READ-ONLY inspect later n2_des.log/out, actual Plot/Save directives, and any alternate saved TDR paths; no SWB or simulation change.

## 2026-10-10 ~22:38 KST — CAL n2* files listed; no TDR/SAV in top-level folder (OBSERVED terminal screenshot; 4V space-state missing or saved elsewhere UNRESOLVED)

- Worker 주수빈 executed READ-ONLY `find /user/semi/semi437/tmp/myproject/CMP_BASELINE_1.2.0_CAL -maxdepth 1 -type f -name 'n2*' -printf '%f %k KB\n' | sort` while separate `CMP_BASELINE_1.2.0_CAL` (InGaN SRH tau 100 ns sensitivity) has been progressing slowly above 4V.
- ACTUAL top-level list: `n2_des.err 12 KB`, `n2_des.job 4 KB`, `n2_des.log 5120 KB`, `n2_des.out 5376 KB`, `n2_des.plt 1416 KB`, `n2_des.sta 4 KB`, `n2_local.err 0 KB`. **No `n2*.tdr` and no `n2*.sav` matching this level/name**; do NOT assume no data in subdirectories or alternate file names.
- Previously OBSERVED from valid `n2_des.plt`: near 4V time=0.79993475s, V=3.99967374V, TotalCurrent=3.497895e-14 A/um; last PLT entry shown at time=0.82993089s, V=4.14965446V, I=4.839436e-14 A/um. This permits *transient terminal I–V* diagnostics, but a spatial `4V TDR` suitable for plotting local QW radiative/SRH rates, IQE or bands is NOT documented by this file list.
- CAUTION: `.sta`, `.job`, `.log`, `.plt` cannot simply substitute for 4V 2D spatial state. Merely aborting at >4V will not automatically generate a 4V TDR/snapshot. Need verify `n2_des.cmd`/`pp2_des.cmd` actual Plot/Save directives and any different-named output location before deciding early endpoint; current CAL not stopped/edited. Existing low-J Gate0 remains unresolved. Reported file sizes are `find %k` allocation sizes, not necessarily exact byte sizes.
- NEXT READ-ONLY: `grep -nEi -C 3 'Plot|Save|CurrentPlot|FinalTime|Time[[:space:]]*=' /user/semi/semi437/tmp/myproject/CMP_BASELINE_1.2.0_CAL/n2_des.cmd | tail -n 100` **only after checking that n2_des.cmd exists**. Otherwise use `ls .../*des.cmd` to identify actual command filename; optional deeper `find` for output types. No SWB/SDE/SDevice/CAL process change.

## 2026-10-10 ~22:30 KST — CAL 100ns 4.0V and latest 4.14965V I–V rows extracted (OBSERVED terminal screenshot; derived interpretation; CAL run untouched)

- Worker **주수빈** used read-only Python to parse 17-field `DF-ISE text` `CMP_BASELINE_1.2.0_CAL/n2_des.plt` and printed **actual near-4V record**: `time=0.79993475 s`, `anode OuterVoltage=3.99967374 V`, `anode TotalCurrent=3.497895e-14` (2D current-per-length A/um). This confirms usable transient I–V output near 4.0 V.
- The **last recorded row in this snapshot**: `time=0.82993089 s`, `anode OuterVoltage=4.14965446 V`, `anode TotalCurrent=4.839436e-14 A/um`. The screenshot was taken ~22:30 KST, but this file's stored latest record does NOT prove that the running job is still exactly at this voltage at time of reading; last successfully written output may lag solver activity.
- Consistent with 5V/1sec ramp; time ~0.8s corresponds 4V. **SRH tau=100ns** in InGaN is a physical recombination lifetime sensitivity parameter, not a simulation step length.
- SCIENTIFIC DECISION: These I–V values allow a 4V read-only current comparison, but currents remain extremely small and old low-J Gate0 is unresolved; neither 4V data availability nor reducing endpoint to 4V establishes physically valid luminous baseline/IQE. Transient TotalCurrent may include displacement current and 2D geometry normalization; need to check components and steady-state comparability. To conclude at 4V and analyze spatial band/recombination, FIRST inspect whether any ~4V TDR/SAV output or Plot/Save snapshots exist. **Do not Abort/Stop the running CAL** without deciding whether needed output is saved. Compare tau 1ns and tau 100ns only at matched voltage/current-density if datasets permit.
- NEXT **read-only**: `find /user/semi/semi437/tmp/myproject/CMP_BASELINE_1.2.0_CAL -maxdepth 1 -type f \\( -name 'n2*.tdr' -o -name 'n2*.sav' \\) -printf '%f %k KB\\n'` (actual shell escaping in user command needs only `\\(` escaped parens, not literal double slash). Review Save/Plot directives if no such snapshot. No SWB, source, mesh, running CAL or separate completed 5V_TEST changed.

## 2026-10-10 22:25 KST — CAL PLT confirmed readable text with anode I–V datasets
- OBSERVED JuSubin terminal `head -n 30` of separate `CMP_BASELINE_1.2.0_CAL/n2_des.plt`: DF-ISE text, type=xyplot, Info 17 datasets including time, anode OuterVoltage, anode eCurrent/hCurrent/TotalCurrent/DisplacementCurrent; numeric Data rows present. Thus can extract transient I–V around 4V from existing PLT. 4V actual row/value and 4V full TDR still unverified. Next read-only parse complete 17-field rows; preserve live CAL and low-J Gate0. No changes to solver or model.

## 2026-10-10 22:21 KST — 100ns CAL n2_des.plt file existence confirmed (OBSERVED)
- JuSubin screenshot confirms correct CAL `n2_des.plt` 1.4M, mtime Oct10 21:30; preceding `No such file` refers to mistyped path `n2_des.pltls`, NOT missing correct file. File existence does NOT prove usable 4V trace, checkpoint, TDR, or completed/validated 5V. Team last CAL accepted ~4.149V at ~22:11 KST. Preserve running job; next read-only `head -n 30` of CAL PLT followed by inspecting voltage/current history and Save/Plot coverage. No server changes.

## 2026-10-10 ~22:11 KST — CAL 4.149V accepted; next BE-step Newton oscillatory (OBSERVED server log, READ ONLY)

- 이택규가 학교 서버 `CMP_BASELINE_1.2.0_CAL/n2_des.log` `tail -n 60` 실제 출력 제공. CAL n2 100ns sensitivity의 **accepted** 두 단계 확인: (1) 직전 접촉 anode=4.149E+00V, total current=4.831E-14 (로그 표시 단위, 2D normalization 주의); (2) `Computing BE-step from 0.829858 s to 0.829862 s (Stepsize 3.8830e-06 s)` 후 Newton iteration2 RHS=8.97e-04<1e-3, `Finished because |RHS| less than 1e-3`, anode 4.149E+00V, total current 4.832E-14. **4.149V는 이번 실제 로그에서 정상 수렴 확인됨**; 표시가 소수 셋째 자리로 반올림되어 정확한 몇 mV 변화인지는 이 로그로 계산 불가.
- 다음 trial: `Computing BE-step from 0.829862 s to 0.829867 s (Stepsize:4.6596e-06s)`; Newton iteration2-9 RHS around 1.28e-3–1.34e-3 (criterion 1e-3), reported C-norm error alternating ~1.21e3 and 4.76e3. Tail 끝에 iteration9까지만 나타나서 **그 step 수렴 여부, 컷백 여부, 프로세스 현재 구동/최종 종료 상태는 이 스냅샷만으로 미확정**. `Step-size is too small`/Abort/Finished simulation 등 최종 실패 출력 없음.
- 5V 목표 대비 4.149/5=82.98%은 **전압 스윕 비율, 연산 시간 비율 아님**. CAL 5V ETA 근거 부족; CAL이 현재도 CPU 소비 중이라는 것은 로그 스냅샷만으로 확정 못 함. 4V 기준점 과학적 채택 여부는 별도 J/IQE Gate0로 판단, 그냥 4V 도달했기 때문에 중단하면 안됨.
- NEXT: 기존 CAL 그대로 보존, 필요 시 일정 시간 뒤 `tail -n 60 /user/semi/semi437/tmp/myproject/CMP_BASELINE_1.2.0_CAL/n2_des.log` 재확인해 다음 step accepted/bias progression/step-cutbacks 확인. FAST_C1 실패와 혼동하지 말 것. Server code/CAL process user action 없음.

## 2026-10-10 ~22:11 KST — CAL 100ns n2 accepted ~4.149V; next step Newton oscillatory (OBSERVED LOG)

- **Evidence:** 이택규 실서버 `CMP_BASELINE_1.2.0_CAL/n2_des.log` latest 60 lines shared. BE from 0.829858 to 0.829862 s (stepsize 3.8830e-06s), iter2 `|Rhs|=8.97e-04 < RHSMin 1e-3`, `Finished, because... |RHS| less than 1.0000E-03`; anode=`4.149E+00 V`, total current=`4.832E-14` (2D A/um convention). **Thus 4.149 V was accepted**, not just being attempted. Next BE 0.829862→0.829867s (trial 4.6596e-06s), Newton iter2–9 oscillates RHS ~1.28–1.34e-03 (>1e-3), no eventual convergence/failure outcome in this truncated tail.
- Voltage fraction 4.149/5≈82.98% is **bias sweep fraction, NOT runtime progress**. Step2 completed in 86.24s vs earlier 13.67s; no reliable 5V ETA. Note previous accepted iteration still reports `error=1.11e+03` alongside small RHS, so examine numerical convergence robustness before claiming high-accuracy physical solution.
- Preliminary magnitude under parent-model width convention 2um: J~4.832e-14/2*1e8≈2.416e-6 A/cm² **conditional**; this is a transient total terminal current including possible displacement, not directly accepted as steady-state LED J. Cannot compare blindly against 5V_TEST parent's 5V result because voltage and SRH lifetime differ; low-current physical validation unresolved.
- NEXT read-only: inspect later CAL log and retained PLT 4V+ sweep only as useful; do NOT abort/modify/restart CAL just because 4V was exceeded. 4V is not an automatic verified working baseline. Preserve old 5V parent, project A/B NO-GO.

## 2026-10-10 22:04 KST — JuSubin independently confirms 5V_TEST n2 terminal completion (OBSERVED from screenshot; old job ended 2026-10-09 14:29:52 KST)

- Worker 주수빈 re-read existing `/user/semi/semi437/tmp/myproject/JUSUBIN_FAST_HALF_5V_TEST/n2_des.log` via grep/tail (two screenshots repeat identical output). Last accepted BE step: `0.999674 s -> 1.000000 s`. Terminal anode voltage `5.000E+00 V`; terminal electron current `2.781E-13`, hole current `1.420E-11`, total current `1.448E-11` in Sentaurus 2D current-per-length convention (A/um, not total measured 3D A). `Sentaurus Device simulation finished (Date: Fri Oct 9 14:29:52 2026 KST)` and `Good Bye!` show successful completion.
- This closes uncertainty about **solver log reaching 5V**, but does not yet prove specific opened `n2_des.tdr` snapshot was written at the final 5V state. Document provenance/time/Plot directive if required. Independently reported raw I2D ~1.44801646e-11 A/um / nominal J~7.24e-4 A/cm2 under documented width normalization and MQW Rrad share~0.1095% remain LOW-J GATE0 blocker; successful solver convergence is not physical baseline validation.
- A separate `n1_msh.tdr: Permission denied` arose because TDR binary/data file was typed as an executable in shell; **not a TCAD job failure**. Existing MgMinus ionization-field interpretation and EBL barrier causality also unresolved. CAL project status not updated and its running job must remain untouched.
- NEXT: prioritize quantitative low-current/injection Gate0 from existing outputs, verify TDR time-bias linkage if necessary, no repeated reruns or unsolicited code edits.

## 2026-10-10 ~21:57 KST — JuSubin Clean_pGaN and Clean_EBL numerical Ev/EFp comparison (OBSERVED SVisual screenshots; derived local-gap difference; transport cause UNRESOLVED)

- Worker 주수빈 provided TWO Probe screenshots in project `JUSUBIN_FAST_HALF_5V_TEST/n2_des.tdr`, NtSide=0. Both at Y=1.0 um, Z=0; see zone to avoid accidental interface mixing.
- **Clean_pGaN(GaN)** X=0.05 um: `ValenceBandEnergy = -5.130097037559 eV`, `hQuasiFermiEnergy = -4.999999973858 eV`. Derived local `EFp-Ev = 0.130097063701 eV`. Earlier same-point `hDensity=3.000342790006e17 cm^-3`.
- **Clean_EBL(AlGaN)** X=0.13 um: prior screenshot `ValenceBandEnergy=-5.252508407140 eV`, `hQuasiFermiEnergy=-4.999999939039 eV`, so `EFp-Ev=0.252508468101 eV`; `hDensity=5.787900714824e15 cm^-3`; `Acceptor=3e17`, `Doping=-3e17`, `Donor=0 cm^-3`.
- DERIVED difference in **local** gaps EBL minus pGaN `0.122411404400 eV`. pGaN/EBL hole-density ratio ~51.84. Increased local EFp–Ev at EBL is consistent with lower hole density via nondegenerate `p ≈ Nv exp[-(EFp-Ev)/kBT]`, recognizing Nv differs for GaN vs AlGaN and thermodynamic/bias conditions matter. Not the full spatial hole-injection barrier or proof that EBL causes weak terminal current.
- IMPORTANT: device is labeled 5V_TEST but these snapshots alone do NOT prove TDR represents fully converged 5.0V final bias; an earlier `n2_des.log` screenshot mid-run showed anode around 4.139V at t~0.8277s. Verify actual final condition/status before claiming any 5V conclusion or baseline acceptance.
- Next: read-only inspect latest `n2_des.log` for last converged anode OuterVoltage/completion or recorded terminal voltage; then examine spatial Ev/EFp/valence-band offsets across exact EBL and MQW boundaries if low holes still important. No TCAD code/model or separate CAL job modified.

## 2026-10-10 — successful 5V_TEST Thermionic vs Piezo model log context inspected (OBSERVED; no physics bug proven)

- 이택규가 성공한 `JUSUBIN_FAST_HALF_5V_TEST/n2_des.log` lines 345–425 실제 서버 출력을 제공. 셸 첫 입력이 두 `sed` 명령이 합쳐져 `.../n2_des.logsed` 파일 에러를 출력했으나 **뒤따른 동일 출력으로 필요한 본문을 정상 확보**, TCAD 자체 오류와 무관.
- 실제 물리 모델 설명: `With Thermionic Emission at heterointerfaces for electrons and holes` 바로 아래 `Without Piezo`; 별도 항목 `Without polarization` (line373), `Piezoelectrice Activation = 1` (line379), `Piezoelectric polarization model: strain` (line416), `With default parameters from file`, 이어 `Clean_pGaN` region override `With incomplete ionization` (line425 onward). 또한 이전 grep line803 `ThermionicEmission: Formula = 1, instead of: 0 [1]`. **Formula1 인식/이종계면 thermionic 켜짐 확정.**
- `Without Piezo`는 ThermionicEmission 하위 옵션 문맥에 있고, `Without polarization`는 strain piezo 모델 자체 상태와 구별해야 하는 별도 물리 설정 출력으로 보임. **근거만으로 실제 interface polarization charge 분포가 올바르거나 전역 piezo가 OFF라는 결론 불가**. No Piezo file도 model OFF 증거가 아님. 파라미터/분극 값을 수정하지 말 것.
- 계산 성공한 5V_TEST의 low J (~7.24e-4 A/cm2 nominal) 물리 원인 remains UNRESOLVED. Alias Plot deprecation warnings nonfatal. Next rather than repetitive grep/screenshots, use existing band, quasi-Fermi & density observations to prioritize a targeted quantitative injection/transport audit (exact layer boundary/QF drops and effective polarization charge); new experiment only after validated causal hypothesis and user approval.
- No server/TCAD code/CAL job changes.

## 2026-10-10 — completed 5V reference thermionic setting directly confirmed (OBSERVED); polarisation log context pending

- 실서버 5V_TEST `n2_des.log`에 Thermionic emission at heterointerfaces (354)와 ThermionicEmission Formula1 (803)가 출력되어 성공한 model에 실제 해당 설정 인식 확인. Claude audit의 설정명 불일치 의심은 이 실행에서는 뒷받침되지 않음.
- Piezo strain model(416), activation1(379) 기록과 'Without Piezo'(355), 'Without polarization'(373)이 함께 있으므로 각 로그 heading context 확인 전 full physics 가정 유지. Plot 별칭과 Nnet recalculation 경고는 5V 저전류 근본 원인 아님. 저전류 Gate0 여전히 미해결. CAL 최신 직접 accepted≈4.142V, 별도 사용자 시도≈4.144V에서 더 새 로그 근거 없음.
- NEXT read only `sed -n '345,425p' .../JUSUBIN_FAST_HALF_5V_TEST/n2_des.log`.

## 2026-10-10 — JuSubin EBL local energy offset measured
- OBSERVED 5V NtSide0 saved TDR, Clean_EBL(AlGaN), X=0.13um/Y=1.0um: Ev=-5.252508407140eV, EFp=-4.999999939039eV (separate direct SVisual screenshots). Derived local EFp-Ev=+0.252508468101eV. EBL hDensity=5.7879e15, Acceptor=3e17, Net=-3e17 cm^-3 at same coordinate. Local offset is NOT the EBL hole injection barrier.
- NEXT read-only same TDR pGaN X=0.05um/Y=1.0um Ev and EFp Probe, then region-aligned spatial band/transport review. Keep CAL and codes intact.

## 2026-10-10 21:48 KST — Clean_EBL local EFp measured, Ev numeric reading next
- OBSERVED JuSubin completed 5V NtSide0 SVisual Probe in Clean_EBL(AlGaN), X=0.13,Y=1.0 um: `hQuasiFermiEnergy=-4.999999939039 eV`, `hQuasiFermiPotential=+4.999999939039 V`. Same coordinate previously had `Acceptor=3e17`, `Donor=0`, `NetDoping=-3e17`, `hDensity=5.787900714824e15 cm^-3`. Do NOT infer barrier height or cause from absolute EFp alone.
- NEXT read-only same-point Probe `ValenceBandEnergy`, then spatially compare Ev and EFp across EBL/neighboring layers. Original TCAD decks and CAL remain untouched.

## 2026-10-10 ~21:43 KST — JuSubin hQuasiFermiEnergy C1 zoom completed
- OBSERVED on saved completed NtSide0 5V device: hQuasiFermiEnergy(C1(n2_des)) plotted over depth X=0–0.4um at Y≈1um, step-like EFp increase across approx X=0.15–0.25um. Prior Ev 1D curve showed sharp structure in same depth range; no quantitative region/energy barrier extraction yet. Next read-only probe both fields at same confirmed Clean_EBL coordinate X=0.13,Y=1.0um, then compare spatial structure. No model/source/job changes.

## 2026-10-10 — JuSubin 5V upper-layer Ev cutline zoom
- OBSERVED SVisual completed NtSide0 5V C1 ValenceBandEnergy plot X range 0–0.4 um, strong band bending/multiple offsets near X≈0.12–0.26 um (location/values only screenshot estimates). This may be relevant to prior 5V Clean_EBL hDensity≈5.7879e15 at X=0.13 um while acceptor/net doping correctly applied at 3e17. Exact band offset, injection barrier and cause NOT verified.
- Next: hQuasiFermiEnergy same 1D cutline, keep Ev screen for comparison. No code or CAL changes.

## 2026-10-10 ~21:29 KST — JuSubin 5V Clean_EBL net doping and donor Probe confirmed (OBSERVED, PHYSICS CAUSE UNRESOLVED)

- Worker 주수빈 provided SVisual Probe screenshot of saved, completed `JUSUBIN_FAST_HALF_5V_TEST/n2_des.tdr`, NtSide=0, 5V endpoint. Coordinates `X=0.13 um,Y=1.0 um,Z=0`; Zone `Clean_EBL(AlGaN)`.
- **New directly observed:** `DonorConcentration = 0.000000000000e+00 cm^-3`; `DopingConcentration = -3.000000000000e+17 cm^-3`. Prior screenshots **same point**: `AcceptorConcentration=3.000000000000e17 cm^-3`, `hDensity=5.787900714824e15 cm^-3`.
- EBL effective acceptor input and signed net doping agree with nominal acceptor=3e17 / donor=0. The local 5V mobile hole density is ~51.8x lower than effective acceptor doping, so this is NOT evidence that SDE EBL dopant is missing/misassigned. It may reflect a space-charge/polarization/heterojunction/bias effect; **no single mechanism or bad EBL design is proven from one local point**. Kou literature nominal hole concentration is not interchangeable with 5V local electron/hole density.
- Next **read-only** on same existing TDR: vertical cutline across pGaN/EBL/MQW (Y=1.0 um), inspect `ValenceBandEnergy` and `hQuasiFermiEnergy` plus local hole density to investigate effective hole-injection barrier. Start by checking availability of `ValenceBandEnergy` in Data Selection; no new solver jobs nor model changes. Existing MgMinus custom mapping versus effective net doping is a SEPARATE unresolved item.

## 2026-10-10 — JuSubin EBL acceptor probe
- OBSERVED completed 5V NtSide0 Clean_EBL(AlGaN), X=0.13um,Y=1um: AcceptorConcentration=3.000000000000e17 cm^-3. Prior same-position hDensity=5.787900714824e15 cm^-3. Nominal EBL acceptor correctly present; biased free holes much lower. Next compare net doping and donor fields at same position, then band/0V check. No TCAD job/source modifications.

## 2026-10-10 ~21:22 KST — EBL free hole density much below nominal target at one biased point
- OBSERVED by 주수빈, successful 5V NtSide0 SVisual Probe, `Clean_EBL(AlGaN)` X=0.13 µm Y=1.0 µm: hDensity=5.787900714824e15 cm^-3 vs nominal literature EBL free-hole reference 3e17. These are not directly interchangeable under 5V. The pGaN single point X=0.05 previously gave 3.00034e17; MgMinus field semantics still unresolved. NEXT read-only EBL acceptor/net-doping Probe at the same point and assess EBL hole transport. No solver/code change.

## 2026-10-10 ~21:17 KST — Same-point n1 mesh vs 5V net doping directly compared (OBSERVED SVisual screenshots; ionization-field interpretation unresolved)

- Worker 주수빈 opened `JUSUBIN_FAST_HALF_5V_TEST/n1_msh.tdr` and used SVisual Probe at X=0.05 um, Y=1.0 um, Z=0; Zone `Clean_pGaN(GaN)`.
- **Direct initial mesh Probe**: `DopingConcentration = -9.590000000000e18 cm^-3`; `NDopantActiveConcentration = 0`; `PDopantActiveConcentration = 0` (Mg is a separate pMagnesium species). Two screenshots of identical panel provided; count as one observation.
- **Existing previous finished 5V n2 Probe at same coordinates**: `DopingConcentration≈-3.000317924998e17 cm^-3`; `hDensity≈+3.000342790006e17 cm^-3`; `pMagnesiumActiveConcentration=9.59e18 cm^-3`; `pMagnesiumMinusConcentration=9.59e18 cm^-3`; `AcceptorConcentration=9.59e18 cm^-3`; `DonorConcentration=0`.
- Initial nominal net doping and final effective net doping are demonstrably distinct, and SDevice log previously confirmed `IncompleteIonization` and explicit Nnet recomputation. The ratio |Nnet(final)|/|Nnet(mesh)|≈0.0313 is **NOT independently established as the Mg ionization fraction**, because exported MgMinus still equals MgActive while net doping is much lower. Actual species charge/output semantics need validation. Single-point target match is not spatial, EBL or 0V calibration.
- No SDE/SDevice codes, numerical parameters, or CAL job modified. Suggested next step: check whether effective ionized acceptor field `AccepMinusConcentration` can be obtained or verify custom pMagnesiumMinus output behavior in same saved 5V run; preserve this as UNRESOLVED. Optionally proceed to EBL point-by-point hole-density checks once scope clarified.

## 2026-10-10 — Mg ionized field mapping found; exported values unresolved
- OBSERVED by JuSubin in datexcodes mapping: `doping = acceptor(active=pMagnesiumActiveConcentration, ionized=pMagnesiumMinusConcentration)`; labeled `pMagnesiumMinusConcentration` as incomplete-ionization concentration. Screenshot omitted explicit filename header. 
- Existing 5V_TEST pGaN Probe at X=0.05um,Y=1.0um: active=minus=acceptor=9.59e18, donor=0, signed net doping≈-3.00032e17, holes≈3.00034e17 cm^-3. Species mapping demonstrates intended ionized output relationship but these TDR values cannot yet be reconciled; pGaN ionization physical calibration NOT CONFIRMED.
- NEXT preserve original and CAL; read-only compare initial mesh and final TDR MgMinus if exposed, verify ionized acceptor field; EBL probe separate. No code changes.

## 2026-10-10 — Runtime GaN Mg parameters confirmed by JuSubin
- OBSERVED n2_des.log GaN Species pMagnesiumActiveConcentration acceptor E_0=0.2, alpha=8e-9, g=4, Xsec=1e-14, highdop_formula=1, b_Nref=6e18, E_Nref=2e18 (and beta0 gamma1). Activation and Nnet recalc confirmed. MgMinus equals MgActive at one 5V pGaN Probe yet Doping/hDensity near 3e17: output mapping remains unresolved. Next check effective datexcodes and ionized species semantics; no code changes.

## 2026-10-10 ~20:59 KST — n2 effective parameter file binding confirmed from pp2_des.cmd (OBSERVED TERMINAL SCREENSHOT)

- 작업자: 주수빈. Actual read-only grep of `JUSUBIN_FAST_HALF_5V_TEST/pp2_des.cmd` showed line 22 `Parameters = "FASTC1_pp6_des.par"`, line 68 `DefaultParametersFromFile`, lines 128-129 and 137-138 `IncompleteIonization( Dopants="pMagnesiumActiveConcentration" )`, and Plot lines 456/458 `pMagnesiumActiveConcentration` and `pMagnesiumMinusConcentration`.
- The previously inspected named `FASTC1_pp6_des.par` in the same working directory has a GaN Ionization Species pMagnesiumActiveConcentration block with `E_0=0.2`, `alpha=8e-9`, `g=4.0`, `Xsec=1e-14`. The effective Node2 SDevice input explicitly REFERENCES this file despite pp6 in the filename; runtime n2 log confirms Mg incomplete ionization is enabled and net doping is recalculated. File reference established; precise resolved parameter semantics/ionized-species output remain to be validated.
- Previously Clean_pGaN 5V Probe at X=0.05/Y=1um yielded hDensity≈3.00034e17, DopingConcentration≈-3.00032e17, Acceptor=MgActive=MgMinus=9.59e18, Donor=0 cm^-3. These values are not proof of correctly calibrated ionization physics; exported MgMinus and recalculated net-doping relation remains unresolved.
- NEXT read-only: inspect `sed -n '115,145p;450,465p' .../JUSUBIN_FAST_HALF_5V_TEST/pp2_des.cmd` for region-specific Mg ionization scope and Plot fields, then if needed cross-check T-2022.03 species mapping/ionized acceptor fields. Do not change current TCAD decks nor running separate CAL simulation.

## 2026-10-10 ~20:40 KST — 5V_TEST region scope and Nnet recalculation log context (OBSERVED)

- 주수빈 terminal screenshot of read-only `sed -n '410,445p;2138,2160p' JUSUBIN_FAST_HALF_5V_TEST/n2_des.log` confirms region **DmgL_pGaN** `With incomplete ionization` selected `pMagnesiumActiveConcentration`; subsequent **DmgL_EBL** lists no incomplete-ionization. Previously inspected live pp2 Physics confirms `Clean_pGaN` also has region-specific incomplete ionization.
- Log explicitly identifies three recognized species used in acceptor/donor concentrations: `NDopantActiveConcentration (donor)`, `PDopantActiveConcentration (acceptor)`, `pMagnesiumActiveConcentration (acceptor)`. `DopingConcentration` and `TotalConcentration` are recomputed, and `WARNING: Doping concentration (Nnet) will be recalculated because of incomplete ionization!` is printed. Thus this warning is not itself a fatal error.
- The `With Bulk Traps` declaration lists acceptor trap Ev+0.75eV and electron/hole cross-sections 1e-15cm2; it **does not prove trap concentration >0**. Earlier preprocessed NtSide=0 deck independently verified all 12 sidewall traps `Conc=0`.
- IMPORTANT UNRESOLVED: Clean_pGaN 5V Probe X=0.05,Y=1um: hDensity≈3.00034e17 and signed Doping≈−3.00032e17 vs MgActive=MgMinus=Acceptor≈9.59e18. Region activation and Nnet recalculation are observed but not an independent proof of correctly calibrated ionization fraction or semantics of exported MgMinus. Sentaurus device guide uses `AccepMinusConcentration` to visualize ionized acceptor density; verify whether output is available and investigate custom `datexcodes.txt` mapping/Plot before interpretation. No new TCAD run or code edit.
- NEXT READ-ONLY: inspect effective GaN Ionization Species block in existing `FASTC1_pp6_des.par` and relevant `pp2_des.cmd` Plot fields, then reconcile field semantics; do not alter running CAL or finished baseline.

## 2026-10-10 — JuSubin pGaN net doping probe
- OBSERVED: 5V NtSide0 SVisual, Clean_pGaN at X=0.05 Y=1.0 um: DonorConcentration=0, DopingConcentration≈-3.0003179e17 cm^-3. Prior same-coordinate hDensity≈3.0003428e17 cm^-3. Single-point target consistency; MgActive=MgMinus=9.59e18 cm^-3 remains semantically unresolved.
- NEXT: read AcceptorConcentration at same point and inspect effective Mg ionization model. No SWB modifications.

## 2026-10-10 — Claude v2 independent CMP audit submitted; low-current Gate 0 prioritized (DOCUMENT-BASED REVIEW / PROPOSED)

- 작업자 이택규가 Claude 작성 `CMP MicroLED TCAD — 독립 중간 기술감사 및 연구계획 재수립 (v2)` 전문을 채팅 업로드함. **Claude의 독립 감사 의견이며 이번 메시지는 새 실험/로그가 아님.** Claude는 GitHub 기록과 구 FAST 입력은 보았으나 5V_TEST/CAL 현재 실제 pp/log/TDR을 직접 읽지 못했다고 보고함.
- Claude의 핵심 의견: JUSUBIN_FAST_HALF_5V_TEST NtSide0 5V transient 성공(~10596.76s)에도 raw I2D=1.44801646e-11 A/um, half mesa width≈2um, assumed AreaFactor1이면 nominal J≈7.24e-4 A/cm²; QW Rrad share≈0.1095%. 충분한 구동 전류·주입·IQE 검증이 **Baseline freeze 이전 Gate 0**이 되어야 함. 수치는 기존 GitHub 감사 기반이며 새 측정 아님. `not turned on` 결론은 비교대상 J–V/전류 정규화 검증 전에는 물리 가설로 남김.
- 수용 가능한 점: 5V_TEST 계산 플랫폼 보존, high-bias FAST_C1 n6 ~4.801V step-size failure는 재실행 보류, CAL n2 100ns sensitivity current reported ~4.144V accepted unverified로 관찰·중단 사용자 승인 필수; A/B 동일 J·null controls, τ sensitivity, QW와 Cedge 총 비방사, transient trap DC check, stripe vs 3D 형상 한계 분리.
- 별도 검증 필수: Claude가 제시한 활성층 외 `2.9V drop`은 단일 QW n,p, ni 가정 기반 추정이지 밴드/준페르미 지도에서 측정된 전압 분배 아님. 분극 activation/thermionic/EBL를 저전류 확정 원인으로 판단 금지. FAST half/full ~1% 동일은 4.798 vs 4.801V 단일 단자전류의 근사 보정이므로 메쉬 수렴·공간발광 정확도는 미증명. 2D stripe perimeter/area가 4um square보다 2배 작은 기하학적 사실에서 실제 SRH 2배 과소평가를 단정할 수 없음. 1D pilot 분 단위/10월23일 초록 데드라인/수치 PASS 기준은 Claude의 제안이며 별도 확인 필요.
- 우선순위 제안: **S0 원본 5V_TEST 결과의 구동 전류/J 및 potential/band/quasi-Fermi 분포 점검(기존 TDR)** → **S1 EBL doping/polarization/thermionic interpretation 및 재결합 영역별 전류 회계** → 원인 가설이 분리되면 기존 소자 보존한 별도 소형 1D/pilot 설정 검토(사용자 승인 전 미실행) → NtSide0/1e18 동일 J → A/B. CAL은 보고서의 임의 시간·전압 임계치만으로 중단 결정하지 않음.
- 서버/SWB/코드/CAL 변화 없음. Claude에게 직접 메시지 보내지 않음.

## 2026-10-10 20:21 KST — JuSubin observed p-GaN Mg ionization-output ambiguity

- Existing completed `JUSUBIN_FAST_HALF_5V_TEST` 5V NtSide0 Probe, Clean_pGaN at (X=0.05,Y=1.0 um): `hDensity=3.000342790006e17`, `pMagnesiumActiveConcentration=9.59e18`, `pMagnesiumMinusConcentration=9.59e18 cm^-3`. One-point hole target matches nominal, but MgMinus=MgActive cannot independently establish the correct incomplete-ionization physics or its ionization fraction. This is a model interpretation/calibration gate, not proven code error.
- NEXT: read-only same-position `DopingConcentration`, `AcceptorConcentration`, `DonorConcentration`, `eDensity` in Probe; verify actual T-2022.03 custom doping-species definition and ionization behavior. Keep completed 5V source and CAL running job untouched.

## 2026-10-10 (last log time unspecified) — FAST_C1 n6 tiny BE-steps oscillate near 4.801V; final minimum step failure (OBSERVED)

- Worker 이택규 supplied filtered **actual** `GaN_PiN_Diode_FAST_C1/n6_des.log` tail. Pseudo-time printed `0.960247 s` on successive BE attempts (6 decimal digits only), corresponding to ~4.801235 V at unchanged 0→5V ramp. Last repeated anode printed `4.801E+00V`, not proof exact zero time advancement.
- Seen rejected timestep trials: `9.0176e-08, 4.5088e-08, 2.2544e-08` s; some intervening **accepted** attempts printed with anode current (e.g. following `1.1272e-08, 6.7632e-09, 1.0145e-09` s). Newton alternated failures and very small accepted progress. Last rejected attempt `1.2174e-09 s` immediately followed by `Step-size is too small.`
- If the previously documented `MinStep=1e-9 s` is indeed active in **this actual pp6 deck**, next 0.5× cutback = `6.087e-10s`, explaining stopping threshold. This must be verified against `GaN_PiN_Diode_FAST_C1/pp6_des.cmd` (not yet shown).
- Earlier detailed n6 Newton tail alternated electron C-norm errors ~0.966 and ~74.4 at adjacent x=0.119–0.120um, y=2.617188um; Poisson and hole errors small there. **Electron-equation instability seen, underlying physics/material/mesh root cause unproven**; cannot blame Mg/traps without regional/model checks.
- Prior process end: 2026-10-10 17:39:07 KST after 525152.85s wallclock, n6_des.tdr written at failure. No successful 5V. Last 4.801V/5V≈96.02% *voltage* sweep only.
- CAL n2 separate: latest direct observed ~4.142 V accepted, 5V/100ns override unresolved; no new CAL evidence in this turn. Preserve active CAL and prior completed 5V_TEST parent.
- NEXT READ-ONLY: inspect exact preprocessed FAST_C1 pp6 `MinStep`, `Iterations`, `RHSMin`, and solving block; save logs/tdr; do not merely lower MinStep, rerun 145h or claim saved TDR is restart checkpoint. No school-server changes.

## 2026-10-10 (after ~19:02 KST, exact capture time unknown) — FAST_C1 n6 last printed V 4.801, MinStep failure before 5V (OBSERVED)

- 작업자 이택규 제공 `grep -n 'anode ' /user/semi/semi437/tmp/myproject/GaN_PiN_Diode_FAST_C1/n6_des.log | tail -n 5` 실제 로그: lines 239133, 239222, 239344, 239400, 239532 모두 `anode 4.801E+00`, electron 4.594E-14, hole 5.318E-12, total 5.364E-12 (raw SDevice output units). 로그는 3-decimal V이므로 마지막 다섯 로그 행의 정확한 t/V 동일성은 미증명.
- 앞서 캡처한 동일 n6 전체 종료 로그: 15 Newton iterations exceeded → `Newton didn't converge, trying again with smaller timestep` → `Step-size is too small` → wrote n6_des.tdr, process exited 2026-10-10 17:39:07, wallclock=525152.85s. `simulation finished / Good Bye`는 성공 의미 아님.
- 마지막 **표시 전압** 4.801V / 목표 5V = 96.02% of sweep, 0.199V remaining; NOT runtime completion, and last exact accepted BE step/time, checkpoint validity and fundamental divergence cause unresolved. No confirmed 5V in this FAST_C1 node. Do not infer 4.801 V is exact last converged to >3 decimals from grep alone.
- Separate CAL n2 latest user log ~4.142V accepted; no new CAL observation in this turn. Completed JUSUBIN_FAST_HALF_5V_TEST parent preserved.
- NEXT READ ONLY: `grep -E 'Computing BE-step|Finished, because|Step-size is too small|Newton didn.t converge|anode ' /user/semi/semi437/tmp/myproject/GaN_PiN_Diode_FAST_C1/n6_des.log | tail -n 35` to see last BE transitions/timestep/rejections/accepted contact; optional `n6_des.sta`. Preserve current TDR/log, do not rerun nor change MinStep/iterations yet. Current chat made no simulator changes.

## 2026-10-10 after 19:02 KST — FAST_C1 n6 MinStep failure confirmed; CAL n2 advances to ~4.142 V (OBSERVED LOG)

- 작업자 이택규가 학교 서버 실제 터미널 로그 두 개 제공. FAST_C1 `GaN_PiN_Diode_FAST_C1/n6_des.log` (NtSide=0)는 반복 Newton 15회 초과 후 `Newton didn't converge, trying again with smaller timestep...` 그리고 `Finished, because... Step-size is too small.`가 나타남. 2026-10-10 17:39:07 KST 정상 프로그램 종료 메시지 `simulation finished`, `Good Bye !`, `n6_des.tdr` 쓰기 및 라이선스 반환이 있더라도 5V 목표 달성/물리적 성공이 아니라 **수치적 최소 time-step 실패**. Wallclock 525152.85s ≈145h52m32s, peak mem 5.94GB. 마지막 accepted voltage는 제공된 50줄에 없어 UNRESOLVED; 깊은 원인(물성/mesh/수치 설정) 역시 확정 불가.
- 별개 프로젝트 `CMP_BASELINE_1.2.0_CAL/n2_des.log`에서 t=0.828339→0.828343s BE step은 Newton 2회 후 `|RHS| less than 1e-3`로 accepted, 표기 anode=4.142E+00 V, total current=4.678E-14 raw. 기존 4.138V보다 약 0.004V 진전(4.142/5≈82.84% 전압 구간이지 walltime 아님). 후속 t=0.828343→0.828348s attempt은 Iteration 11까지 `RHS≈1.09e-03 >1e-03`; 스크린샷/로그가 중간에 끝나 아직 accepted/failure 미확인. 5V 완료·tau_max=100ns 실제 유효성·ETA 미확인.
- 변경: GitHub 진단 기록뿐. 학교 서버 소스, SWB, 실행 중 CAL, 완료된 `JUSUBIN_FAST_HALF_5V_TEST` 결과는 건드리지 않음.
- NEXT READ-ONLY: `grep -n 'anode ' /user/semi/semi437/tmp/myproject/GaN_PiN_Diode_FAST_C1/n6_des.log | tail -n 5` 로 FAST 마지막 성공 전압을 확인하고 n6_des.sta/err 및 버전 비교. CAL은 시간 경과 뒤 tail로 accepted t/V, `Newton didn't converge`, step-size, fatal/Good Bye 여부 확인. FAST n6 즉시 재실행 또는 MinStep/Iterations 임의 완화 금지.

## 2026-10-10 ~19:02 KST — FAST_C1 node6 red in SWB; CAL progress still unresolved (OBSERVED SCREENSHOT / UNRESOLVED)

- 이택규 제공 새 SWB 화면의 선택 프로젝트는 `GaN_PiN_Diode_FAST_C1`이며 NtSide0 SDevice `n6` 빨간색(기본 팔레트상 failed), n12 연파란색, SDE n1 노란색. `CMP_BASELINE_1.2.0_CAL`은 왼쪽 목록에만 있으므로 CAL 상태 판단 근거가 아님.
- CAL의 최종 검증된 수치: 수빈이 2026-10-10 ~18:08 제공 n2 로그 약 4.138V, Newton 15회 및 cutback; 5V 완료 미확인. 사용자도 아직 완료되지 않았다고 보고.
- Blocker: FAST_C1 n6 원인·종료시점 로그 부재; CAL 고전압 수렴 병목 및 최근 accepted step 부재. 기존의 완료된 `JUSUBIN_FAST_HALF_5V_TEST` 부모 결과는 별도 보존. 새 코드/시뮬레이션 변경 없음.

## 2026-10-10 ~18:08 KST — CAL NtSide0 high-bias Newton 15 cutback 관찰 (OBSERVED)

- 주수빈 최신 `CMP_BASELINE_1.2.0_CAL/n2_des.log` 터미널 화면: 4.138V 부근(시도 시작 t=0.827672 s; 5V/s ramp라면 4.13836V)에서 BE step Newton iterations 15회에도 최종 RHS≈1.21e-3 (RHSMin 1e-3보다 큼). `#iterations larger than 15` 후 `Newton didn't converge, trying again with smaller timestep...` 출력; 실패 시도 wallclock 51.13초.
- 새 시도 t=0.827672→0.827674 s, Stepsize 2.8452e-06 s 시작. 해당 시도 accepted/finished 여부 화면에서 보이지 않음. **전체 계산의 fatal failure로 판단하지 않으며**, high-bias cutback에 의한 속도 저하 근거임.
- 기존 5V 목표의 **전압** 진행률 약 82.8%이지 완료까지 시간 비율이 아님. 최신 5V 정상 종료 및 CAL effective InGaN 100ns 반영 여부 미확인. CAL input/solver 변경 없음.
- NEXT READ-ONLY: 시간 차를 두고 `n2_des.log` 최종 accepted BE step/time/anode 전압 추세, 반복 reject 및 파일 mtime, 프로세스 상태 확인. 보존 중인 5V parent와 비교는 CAL 정상종료/파라미터 검증 후 수행.

## 2026-10-10 ~18:07 KST — CAL NtSide0 4.138 V 확인 (OBSERVED SCREENSHOT, NOT FINISHED)

- 주수빈이 `/user/semi/semi437/tmp/myproject/CMP_BASELINE_1.2.0_CAL/n2_des.out`의 SWB Node n2 Output 스크린샷 제공. 화면의 직전 Newton step은 `Finished, because |RHS| less than 1.0000E-03`이고 anode voltage `4.138E+00` 표시. 이어서 `Computing BE-step from 0.82766 s to 0.827663 s`가 시작되지만 최종 수렴은 표시되지 않음.
- 기존 0–5 V linear ramp 기준, voltage sweep ≈82.76% (이전 확인값 4.122 V보다 약 0.016 V 진전), **wallclock duration 완료율 아님**. 새 고전압 solver attempt의 진행·종료 미확인. `n2_des.err` vanOverstraetendeMan E0 isotropic/anisotropic warning 표시, fatal로 확인되지 않음.
- **UNRESOLVED:** 실제 5 V 정상 종료, InGaN 100 ns override의 effective 적용, 2D current/injection, physical recombination validity, full/half mesh equivalence, trapped NtSide=1e18 run.
- **NEXT READ ONLY:** CAL `n2_des.log` tail과 `n2_des.err` 변화 확인. 완료 전 소스/solver 변경 또는 재실행 금지.

## 2026-10-10 (after 12:09 KST; exact log capture time not given) — CAL NtSide0 SDevice actually advancing to 4.122 V (OBSERVED LOG, NOT FINISHED)

- Worker 이택규 supplied live command output from `tail -n 40 /user/semi/semi437/tmp/myproject/CMP_BASELINE_1.2.0_CAL/n2_des.log`.
- Last **confirmed completed** step is `Computing BE-step from 0.824472 s to 0.824478 s`, `Finished, because |RHS| less than 1.0000E-03`. Newton iteration 2 RHS `7.30e-04`; per-step total wallclock 7.39 s. Terminal `anode voltage=4.122E+00`, `anode total current=4.344E-14` in raw output units. If the known 0–5V linear time ramp is unchanged, `0.824478*5≈4.12239 V`. Thus approximately 82.45% of **voltage sweep**, not runtime, complete.
- The **next BE attempt** `0.824478→0.824487 s` at `8.3662e-06 s` shows iterations 0–5; final printed iteration 5 RHS `1.10e-03` above `1e-03` threshold. Its acceptance, cutback, failure or subsequent progress cannot be determined because output excerpt ends mid-iteration.
- **Interpretation:** Real numerical progress verified at least to 4.122 V (stronger evidence than SWB Running). There is a possible Newton convergence slowdown at high bias, not yet confirmed stall/error. 100ns InGaN override **still NOT verified effective** from this excerpt; time-to-finish cannot be projected reliably.
- **Read-only next action:** retain running job and unchanged input; sample log later to check last accepted t/V and repeated 'Newton didn't converge'/step-retry messages; also inspect preprocessed/custom parameter usage only without edits. No source or simulator modification was made by AI.

## 2026-10-10 12:09 KST — CAL SDevice continues running in SWB (USER-REPORTED / LOG UNVERIFIED)

- Worker 이택규 reports that the previously launched `CMP_BASELINE_1.2.0_CAL` SDevice still appears **running** in SWB at ~12:09 KST on Oct 10, with no completion observed.
- Start time described as "어제 새벽 1~2시" (literally Oct 9 01:00–02:00), which would imply 34h09m–35h09m elapsed, but the same CAL project's SDE meshing was previously screenshot-confirmed completed **Oct 10 00:11:50 KST**. A **different interpretation of the date** (Oct 10 01:00–02:00) implies 10h09m–11h09m; therefore actual start date/time is **UNRESOLVED**, and must not be treated as known.
- **SWB running display is user-reported only**; there is no freshly supplied CAL `n2_des.log` or `n2_des.out`, no observed accepted BE steps/current voltage, no proof the 100ns material override was applied, and no reliable ETA. Do not call this a hang or success.
- Next **READ ONLY**: inspect `tail -n 40 /user/semi/semi437/tmp/myproject/CMP_BASELINE_1.2.0_CAL/n2_des.log` and the SWB job/experiment identity and start timestamp; compare changing accepted-voltage/current and Newton retry patterns. Keep existing run and original completed 5V parent intact; no parameter/source edits while it is running.

## 2026-10-10 — CAL 1.2.0 parent 5V run independently audited (OBSERVED/DERIVED)

- Source: private user-uploaded 9-file archive; detailed nonproprietary results in `CMP/reviews/BASELINE_1_2_0_CAL_AUDIT_20261010.md`. 5V_TEST NtSide0 reached 5V, normal SDevice finish 10596.76s; new CAL 1.2.0 project NOT CREATED or run.
- **Physical fields**: Clean/DmgL QW1-4 TDR Rrad/(np)=2e-10 cm3/s, Auger/[np(n+p)]=1e-30 cm6/s, SRH(n+p)/(np)=1e9 s-1 (tau=1ns), exact up to floating-point precision. Prior four-QW radiative 0.1094748% = simulated recombination share, not calibrated IQE. Mg effective -DopingConcentration is 9.59e18*ionization occupancy (max occupancy ~3.1286%) despite raw-looking MgMinus field, verifying numerical region incomplete ionization.
- **Execution discrepancy:** comments claim 4/4.5/4.8V checkpoints and 1.05 high-V increment; actual Source/pp2 only 5V Save and a single 1.2 Increment ramp, with no intermediate spatial Plot schedule. Next long CAL branch must correct documentation/output plan before launch.
- Last raw 5V anode I=1.4480164608e-11; 2D width normalization, injection, alloy model calibration, 5V steady-state check and Full/Half equivalence remain open. A/B production remains NO-GO.
- NEXT: exact InGaN.par Scharfetter / material override syntax -> independent evidence-backed SRH-lifetime sensitivity branch (100ns from published distinct device is a trial, not experimentally validated fit) -> short smoke -> NtSide0 then 1e18 comparisons.

## 2026-10-08 — 주수빈 Half+coarse QS performance test ready (PROPOSED)

- Existing accelerated SDE half+selective-coarse mesh PASS: 138,194 elements / 65,513 points; SWB SDE done.
- Half+coarse 0→0.3 V *Transient* smoke actually running/accepted at about 0.0083 V; one step wallclock 109.74 s (solve 90.20 s), so runtime blocker persists despite smaller mesh.
- Separate `Quasistationary` 0→0.3 V test deck generated and statically audited PASS (SHA256 `a7281c79e7e440c6192726f4ce6edefb58f8d76ed30ec921900fee5ff5a5ec01`). Solver execution not started; correctness/runtime unverified.
- New branch only; original full FAST_C1 reference protected. Next: old half-transient smoke clean stop/backup if switching → QS preprocess → QS short run → compare time/convergence/current.

## 2026-10-08 — cmp216 FAST_C1_ACCOUNT_TEST n6 logging stopped during new BE-step (OBSERVED / TERMINATION CAUSE UNRESOLVED)

- cmp216 ssudisu2 cross-account Node6 test shows successful step at 0.9534V then `n6_des.log` ends after next BE-step iteration header; no normal termination/fatal/killed signature found in log. Log/PLT last modified Oct 7 ~17:47/17:45; current date Oct 8. Local `sdevice` process absent as separately observed. Status: **not currently progressing on checked host**, reason **UNRESOLVED** (session hangup/job termination/remote host etc not evidenced).
- No final TDR; cross-account runtime improvement cannot be confirmed at <1V. Verify process/session/job history before rerun.

## 2026-10-08 — cmp216 FAST_C1 cross-account benchmark: local run apparently inactive near 0.9534 V

- 작업자: 이택규; 상태: OBSERVED / TERMINATION CAUSE UNRESOLVED.
- `cmp216@ssudisu2` in `~/FAST_C1_ACCOUNT_TEST`: last accepted Node6 anode voltage 0.9534 V at 2026-10-07 file mtime; next BE-step starts in `n6_des.log` but no completion shown in terminal tail.
- `n6_des.log` last modified 2026-10-07 17:47, `n6_des.plt` 17:45; no local cmp216 `sdevice` process observed on ssudisu2 on Oct 8; no `n*_des.tdr` found.
- Cannot identify interruption cause or conclude cross-account performance. Do not restart until output/status review; original `semi437` reference run is separate and must not be stopped.
- Evidence: user supplied `ls -lhtr`, `tail -n 80 n6_des.log`, earlier `ps` output.

## 2026-10-07 — Project A/B production pre-run audit: Baseline parent OK, broad A/B run NO-GO

- 작업자: 주수빈
- 상태: REVIEWED / PRE-RUN GATE
- FAST_C1/Common Baseline은 Project A/B parent로 유지 가능. physical baseline 재구축 사유 없음.
- 다만 broad multi-day A/B run은 다음이 끝날 때까지 NO-GO:
  - actual active preprocessed deck/output dataset audit
  - tested spatial integration/extraction workflow
  - current-density normalization
  - A Cedge parameterized geometry/mesh/physics/null-control
  - B vertical-span decision + parameterized AlBarrier/mesh/null-control
  - Save/Load smoke
  - one representative pilot per project
- detailed audit: `CMP/PROJECT_AB_PRE_RUN_AUDIT.md`.

## 2026-10-06 — Revised C2 smoke started; premature duplicate Load tests detected

- 작업자: 이택규
- 상태: OBSERVED / SMOKE RUNNING
- revised C2 smoke generator hash matched expected `c39925d5...030c`.
- generated smoke deck shows D2-approved policy: segment1 Iterations=15, Increment=1.2; Save at 0.2 V; segment2 Iterations=15, Increment=1.05.
- smoke SDevice PID 13881 started successfully and was still in the initial Poisson solve at the captured log; no checkpoint file had yet been created in the shown listing.
- before smoke completion/checkpoint creation, two restart-check jobs were accidentally launched from the shell: PIDs 14179 and 14180.
- these duplicate Load tests must not be used as evidence; stop/ignore them if still alive, then wait for smoke Save checkpoint creation before performing a single Load check.
- next: verify only c2smk_des process remains, monitor c2smk.out, confirm c2smk_ckpt_0p2V* exists, then launch exactly one restart check.

## 2026-10-06 — D6 complete: current C1 intermediate restart rejected

- 작업자: 이택규
- 상태: OBSERVED / D6 COMPLETE / OPTION 3 REJECTED
- scratch Load test used Node 6 `n6_inter_0004_des.tdr` (~4.7 V) with copied mesh/pp files and a check-only restart deck.
- SDevice parsed `Load(FilePrefix="n6_inter_0004")`, found and read `n6_inter_0004_des.tdr`, then terminated with `contains no SLP information !` and exit code 5.
- conclusion: the existing C1 `Plot(-Loadable)` intermediate is not a restart checkpoint. Option 3 is closed for the current Node 6 run.
- live Node 6/12 reference runs were not stopped and were unaffected.
- the D6 job successfully checked out SDevice/hetero/parallel/trap licenses before the load failure, so the test was not blocked by license availability at that moment.
- next strategy: Option 2 only — keep C1 references running and validate a new C2 smoke that prospectively creates a real `Save` checkpoint, then tests `Load` from that Save-generated file.
- D2 policy remains: first common C2 keeps `Iterations=15`; `Increment=1.05` is the first high-bias runtime lever.
- new public helper added: `CMP/tcad/tools/make_c2_smoke_deck.py` (PROPOSED; Python syntax/synthetic text transformation tested). Full proprietary deck remains off GitHub.

## 2026-10-06 — D3 IV extraction and D5 CPU headroom check

- 작업자: 이택규
- 상태: OBSERVED / VALIDATION

### D3 I(V) extraction
- copied live current files parsed successfully with proposed `iv_window.py`.
- Node 6: 3323 points, V range 0 -> 4.7128 V, I_max = 2.8954e-12 A/um (under standard 2D no-AreaFactor interpretation).
- Node 12: 1236 points, V range 0 -> 4.2474 V, I_max = 7.9816e-14 A/um.
- selected same-voltage Node12/Node6 total-current ratios:
  - 3.0 V: 0.9566
  - 3.5 V: 0.9562
  - 4.0 V: 0.9252
  - 4.1 V: 0.8150
  - 4.2 V: 0.5829
  - 4.23 V: 0.5276
  - 4.24 V: 0.5125
- provisional current-density conversion with 4 um mesa gives values only ~1.5e-6 to 3.8e-6 A/cm2 in the shared 3.0-4.24 V range; default target list 0.1-1000 A/cm2 is not reached.
- therefore Decision 0 (truncate production range based on already-reached J window) is NOT supported by current data and remains pending.
- explicit AreaFactor is absent in pp6/pp12 cmd/par. Older Sentaurus documentation states default 2D width 1 um / current unit A/um, but exact T-2022.03 manual confirmation is still pending before publication use of J.
- the extremely low extracted current density should be treated as a model/result sanity-check item, not automatically as a valid LED operating-current range.

### D4 current snapshot
- 21:52 KST:
  - Node 6 latest attempt t0=0.942564 -> ~4.71282 V.
  - Node 12 latest attempt t0=0.849478 -> ~4.24739 V.
- both runs remain live and progressing.
- fixed 1-2 h progress-rate measurement is not yet complete from this snapshot alone.

### D5 CPU resource
- nproc=128.
- load average ~7.46 / 7.70 / 7.81.
- active SDevice CPU: Node6 ~280%, Node12 ~268%.
- CPU headroom is ample for a short third smoke/load test.
- Sentaurus license headroom remains unverified.

- next: D6 scratch Load test using Node 6 4.7 V intermediate TDR without stopping Node 6/12; if license unavailable, the test must not disturb reference runs.

## 2026-10-06 — D2 exception check confirmed; D3 structural gate passed

- 작업자: 이택규
- 상태: OBSERVED / VALIDATION
- Node 12 accepted >8-iteration exceptions are real accepted transient steps, not parser artifacts:
  - idx 1103: V0=4.233805 V -> V1=4.233915 V, dt=2.1351e-5, 15 iterations, final RHS=9.98e-4, wallclock=121.55 s.
  - idx 1165: V0=4.237610 V -> V1=4.237710 V, dt=1.9766e-5, 13 iterations, final RHS=9.98e-4, wallclock=104.02 s.
- both barely satisfy RHSMin=1e-3, confirming that universal C2 caps 8/10 would create genuine false rejections.
- common C2 Iterations=15 decision is strengthened.

### D3 structural checks
- Node 6 current file: n6_des.plt, 1.4 MB, mtime 2026-10-06 21:45.
- Node 12 current file: n12_des.plt, 496 KB, mtime 2026-10-06 21:46.
- both preprocessed File blocks point Current to the corresponding .plt.
- both .plt datasets include time, anode OuterVoltage/InnerVoltage, eCurrent, hCurrent, TotalCurrent, Charge.
- no explicit AreaFactor string found in pp6_des.cmd/par or pp12_des.cmd/par.
- therefore .plt files are suitable for I(V) extraction.
- absolute current-density normalization remains provisional until exact T-2022.03 default 2D current/AreaFactor semantics are verified; older Sentaurus documentation indicates default 2D current units A/um when no AreaFactor is specified.
- next: run iv_window.py on copied live .plt files to obtain I(V) and provisional J(V), while keeping Decision 0 pending.

## 2026-10-06 — D2 complete: Iterations=8/10 rejected as a universal C2 cap

- 작업자: 이택규
- 상태: OBSERVED / DECISION
- current log snapshots audited with `sdevice_newton_audit.py`.

### Node 6 (NtSide=0)
- attempts=3957, accepted=3311, rejected=645.
- accepted Newton histogram:
  - 2 iters: 2378
  - 3 iters: 778
  - 4 iters: 155
- accepted max = 4.
- predicted false rejections:
  - N=5/6/8/10: 0
  - N=15: 0
- measured attempt wallclock in parsed snapshot:
  - total 190868 s
  - accepted 87377 s
  - rejected 103491 s
  - rejected fraction ≈54.2%.

### Node 12 (NtSide=1e18)
- attempts=1325, accepted=1223, rejected=101.
- accepted Newton histogram:
  - 2: 329
  - 3: 815
  - 4: 60
  - 5: 13
  - 7: 4
  - 13: 1
  - 15: 1
- accepted max = 15.
- predicted false rejections:
  - N=5: 6
  - N=6: 6
  - N=8: 2
  - N=10: 2
  - N=15: 0
- first cap-induced trajectory divergence for N<=10 appears around 4.195 V.
- parsed attempt wallclock:
  - total 44143 s
  - accepted 31939 s
  - rejected 12204 s
  - rejected fraction ≈27.6%.

### Decision
- Claude C2 proposal `Iterations=8` is NOT accepted as a universal/common-baseline high-bias cap.
- `Iterations=10` is also not evidence-safe for Node 12.
- first publication-oriented C2 candidate should keep `Iterations=15` for both NtSide=0 and NtSide=1e18, while testing `Increment=1.05` as the first high-bias runtime lever.
- the previously recorded full C2 deck SHA-256 `b876f614424202e6deaf0655411d7bc15733095da297c1df9ca5ebaacbb578d1` contains Iterations=8 in high-bias segments and is therefore **REJECTED FOR EXECUTION AS-IS**; retain only as provenance.
- optional later optimization: NtSide=0-specific cap=8 branch may be benchmarked separately, but it must not be treated as the common C2 numerical policy without separate validation.
- next: inspect the two Node 12 accepted attempts requiring >8 iterations, then proceed to D3 current normalization / J-window gate.

## 2026-10-06 — D1 complete: high-bias failure is not a GMRES-maxit stall

- 작업자: 이택규
- 상태: OBSERVED / DIAGNOSIS
- Node 6 representative failed step (0.942217 -> 0.942229, dt=1.1842e-5):
  - nonlinear factor remains 1.00e+00.
  - |step| remains about 1.33e-2 to 1.34e-2 instead of collapsing toward zero.
  - #iterative is typically ~48-54, far below configured linear-solver maxit=200.
  - RHS drops rapidly to ~1.41e-3 by Newton iteration 2 and then remains essentially flat through iteration 15.
- half-step retry (dt=5.9211e-6):
  - #iterative remains similar (~50-52), yet RHS reaches 4.58e-4 at Newton iteration 2 and converges.
- therefore the observed failure is NOT explained by the inner GMRES reaching maxit, and the linear-solver iteration count itself does not distinguish failure from success.
- the logged error column alternates between values similar to those also seen on the successful retry, so its semantic meaning must not be over-interpreted without the T-2022.03 manual.
- working interpretation: a timestep-dependent nonlinear residual floor just above RHSMin is the immediate bottleneck; this supports testing safer high-bias timestep growth before changing the linear solver.
- implication for FAST_C2: keep linear solver unchanged for the first C2 candidate. Proceed to D2 accepted-iteration audit before approving Iterations=8.

## 2026-10-06 — Claude high-bias runtime analysis reviewed; FAST_C2 proposed

- 작업자: 이택규
- 상태: REVIEWED / PROPOSED / NOT EXECUTED
- Claude package `FAST_C2_strategy_for_GPT.zip` reviewed by ChatGPT.
- central diagnosis accepted as a working numerical model:
  - high-bias runtime is dominated by a local convergent-timestep ceiling (`dt*`) plus `Increment=1.2` growth -> expensive rejection -> ~0.5 cutback cycling.
  - Node 6 representative failure: dt=1.1842e-5, RHS ~1.41e-3 stagnates through Iteration 15; retry dt=5.9211e-6 converges in 2 iterations.
  - idealized cycle model reproduces current Node 6 speed (~2.24 mV/h model vs ~2.2 mV/h observed).
  - under the same idealized assumptions, Increment=1.05 + Iterations=8 gives ~5.24 mV/h; this is a model prediction, not measured C2 performance.
- FAST_C2 remains numerical-only PROPOSED:
  - staged global-time Transient
  - 4 V+ Increment 1.05
  - candidate Iterations 8 subject to D2 accepted-iteration audit
  - checkpoints at 4.0/4.4/4.6/4.8 V
  - RHSMin/physics/mesh/5 V endpoint unchanged
- important ChatGPT caveat:
  - changing iteration cap/timestep growth changes the transient step sequence; identical convergence criteria do not by themselves guarantee identical trap/transient state.
  - NtSide=1e18 C2 validation must include trap charge/occupancy, SRH, radiative/Auger and carrier distributions, not I-V alone.
  - Claude trap-emission estimate uses generic GaN assumptions and is not a confirmed active-deck timescale.
- current Node 6/12 runs MUST continue as reference evidence.
- syntax/manual gates remain unresolved: segmented InitialTime/FinalTime+Goal semantics, Save/Load syntax, and whether existing Plot(-Loadable) TDR can be loaded.
- Decision 0 is separate and pending team approval: whether production analysis endpoint may be defined by a validated current-density window instead of always requiring 5 V. Baseline 5 V endpoint is not changed.
- `iv_window.py` J values are provisional until AreaFactor/2D current normalization is verified.
- public files added:
  - `CMP/FAST_BASELINE_C2.md`
  - `CMP/tcad/tools/make_restart_deck.py`
  - `CMP/tcad/tools/iv_window.py`
- proprietary full C2 deck was NOT uploaded; recorded production deck SHA-256 = `b876f614424202e6deaf0655411d7bc15733095da297c1df9ca5ebaacbb578d1`.
- helper scripts passed Python syntax and synthetic-only tests; no live Sentaurus test yet.
- next: D1–D6 in order, then C2 smoke gate before any production C2 run.

## 2026-10-06 — Node 6/12 logs confirm forward progress with repeated timestep cutback, not a hard stall

- 작업자: 이택규
- 상태: OBSERVED / RUNTIME DIAGNOSIS
- user-provided logs show both SDevice runs are advancing in accepted pseudo-time.
- Node 6 (FAST_C1):
  - recent BE-step attempts progress through ~0.942147 -> 0.942238.
  - representative failed attempt: 0.942217 -> 0.942229, dt=1.1842e-05, reaches Iteration 15 with RHS ~1.41e-3 and is rejected.
  - automatic retry halves the step to 5.9211e-06 and converges in 2 iterations with RHS 4.58e-4.
  - subsequent accepted steps increase again (7.1054e-06, then 8.5265e-06).
  - mapped bias is ~4.711 V at pseudo-time ~0.9422 for the known 0->5 V ramp.
  - diagnosis: not hung; local nonlinear convergence causes periodic reject -> ~0.5 cutback -> quick recovery.
- Node 12 (FAST_C1_Copy):
  - recent BE-step attempts progress through ~0.848534 -> 0.848697.
  - repeated pattern visible: larger attempt rejected, then step approximately halved (e.g. 2.1922e-05 -> 1.0961e-05; 1.8941e-05 -> 9.4703e-06; 1.9638e-05 -> 9.8188e-06), followed by renewed growth.
  - accepted steps generally converge in 2 iterations around 18-19 s in the provided tail.
  - mapped bias is ~4.243 V around pseudo-time ~0.8486 for the known 0->5 V ramp.
  - current last shown attempt at dt=2.0360e-05 had RHS ~1.17e-3 by iteration 3, so its eventual accept/reject outcome is not yet shown.
- conclusion:
  - no evidence of syntax error or frozen solver in these logs.
  - dominant runtime cost is repeated high-bias step rejection/cutback, especially Node 6.
  - do not terminate current runs solely on suspicion of a stall.
- next:
  - keep current runs as reference evidence.
  - accelerated branch should target numerical continuation / sweep strategy and/or reduced mesh, while preserving physics.
  - any solver-policy change must be validated against these reference trajectories.

## 2026-10-06 — Node 6 and Node 12 SDevice processes confirmed alive at evening check

- 작업자: 이택규
- 상태: OBSERVED / RUNTIME
- user-provided process listing at ~2026-10-06 21:43 KST shows both baseline runs have live SDevice processes:
  - FAST_C1 Node 6: PID 69457, command `sdevice --max_threads 4 pp6_des.cmd`
  - FAST_C1_Copy Node 12: PID 93915, command `sdevice --max_threads 4 pp12_des.cmd`
- both processes showed active CPU usage in the provided `ps` output.
- a solver line `Computing BE-step from 0.845455 s to 0.845473 s (Stepsize: 1.7909e-05 s)` was also provided, but the originating project/node is not yet attributable from the pasted context alone.
- `ls n6_des.out` failed only because it was run from the home directory (`~`), not from the FAST_C1 project directory; this is not evidence that the log file is missing.
- next: inspect timestamp and tail of `n6_des.out` and `n12_des.out` from their respective project directories to determine whether accepted pseudo-time is still advancing or a convergence retry loop is occurring.

## 2026-10-06 — Node 6 reached 4.703 V; 4.7 V intermediate TDR confirmed

- 작업자: 이택규
- 상태: OBSERVED / RUNTIME EVIDENCE
- direct terminal evidence from active FAST_C1 Node 6:
  - intermediate snapshots written successfully at pseudo-times 0.80, 0.84, 0.88, 0.92, 0.94, corresponding to 4.0, 4.2, 4.4, 4.6, 4.7 V.
  - newest confirmed snapshot: n6_inter_0004_des.tdr at 4.700 V.
  - current log tail advanced to pseudo-time 0.940668 = 4.70334 V.
  - recent accepted steps: 7.2336e-06 and 8.6804e-06 pseudo-time, equivalent to about 36.2 and 43.4 microvolts per accepted voltage step.
  - each accepted solve converged in 2 Newton iterations after the initial row and took about 22.6 s wallclock.
  - RHS converged below 1e-3; the run is not stalled.
- important provenance: n6_des.tdr has timestamp 2026-09-24 and is stale relative to the current FAST_C1 run; current spatial evidence is in n6_inter_*.tdr.
- interpretation: dominant blocker remains timestep collapse / poor timestep recovery, not per-step Newton cost.
- if the current 7.2e-6 to 8.7e-6 step scale never recovers, a no-rejection constant-step extrapolation alone would require roughly 43-52 additional hours to 5 V; this is not a completion ETA, only a bottleneck-scale estimate.

## 2026-10-06 — Node 6 / Node 12 actual runtime paths confirmed

- 작업자: 이택규
- 상태: OBSERVED / DIRECT PROCESS EVIDENCE
- ps -fu semi437에서 두 SDevice run의 실제 경로와 process chain을 직접 확인.
- Node 6 (NtSide=0):
  - project: /user/semi/semi437/tmp/myproject/GaN_PiN_Diode_FAST_C1
  - gsub PID 69166
  - gjob PID 69396
  - sdevice PID 69457
  - command: sdevice --max_threads 4 pp6_des.cmd
- Node 12 (NtSide=1e18):
  - project: /user/semi/semi437/tmp/myproject/GaN_PiN_Diode_FAST_C1_Copy
  - gsub PID 93737
  - gjob PID 93864
  - sdevice PID 93915
  - command: sdevice --max_threads 4 pp12_des.cmd
- 두 SDevice process 모두 CPU 99%로 active.
- Node 12 exact project path가 이제 확인되었으므로 기존 VERIFY NEEDED path blocker는 해소.
- 다음: 각 project에서 source/preprocessed cmd/par/mesh/log provenance를 실제 파일 기준으로 확인.

## 2026-10-06 — CRITICAL DEADLINE: abstract due Oct 23; runtime is now primary blocker

- 작업자: 이택규
- 상태: DECISION / BLOCKER
- 사용자 명시: 논문 초록 제출 마감은 2026-10-23.
- 현재 primary blocker는 node failure 자체가 아니라 multi-day runtime/high-bias timestep collapse로 인해 Common Baseline 및 A/B 결과 확보가 일정에 맞지 않을 위험이 큰 것.
- FAST_C1 Node 6과 별도 Node 12는 가능한 한 reference evidence로 계속 보존하되, 완주만 기다리는 전략은 중단.
- 오늘부터 병행: exact same physics/mesh를 유지한 numerical-only acceleration branch를 short benchmark로 검증.
- 우선 후보: DC sweep용 Quasistationary 또는 staged continuation, existing converged state 재사용/Save-Load, bias segmentation, thread/I/O benchmark. T-2022.03 지원 syntax는 공식 자료와 실제 preprocess/log로 검증 후 사용.
- 금지: 논문 일정 때문에 SRH/trap/polarization/geometry를 임의 제거하거나 convergence criterion을 검증 없이 완화.

## 2026-10-06 — Node 12 appears to be running normally by Workbench F7 check

- 작업자: 이택규
- 상태: USER-REPORTED / OBSERVED VIA WORKBENCH
- 사용자가 Workbench에서 F7로 확인했을 때 별도 Node 12 run이 정상적으로 돌아가는 것으로 보인다고 보고함.
- 현재 계획:
  - Node 6 (NtSide=0): 기존 FAST_C1 run 계속 유지
  - Node 12 (NtSide=1e18): 별도 병렬 run 계속 유지
- 아직 Node 12의 solver log/process output은 직접 검증하지 않았으므로 CONFIRMED running으로 승격하지 않음.
- baseline 두 run이 진행 중인 동안 physics/numerical settings를 추가 변경하지 않음.
- 다음 검증 시점: Node 12 n12_des.out/process 확인 또는 어느 한 node 완료 시점.

## 2026-10-06 — Priority reset: finish and validate Common Baseline before Project A/B

- 작업자: 이택규
- 상태: DECISION / PRIORITY
- 사용자가 연구 우선순위를 Common Baseline 완성으로 재확정.
- 즉시 우선순위:
  1. FAST_C1 Node 6 (NtSide=0) 현재 run 유지 및 완주.
  2. 별도 프로젝트로 시작한 Node 12 (NtSide=1e18)의 실제 정상 실행 여부를 process/log로 확인.
  3. 두 run의 source/mesh/parameter/numerical provenance를 확인.
  4. 완주 후 I-V, convergence, key output sanity를 검증.
  5. 두 조건이 모두 통과한 뒤에만 FAST_C1 Common Baseline을 freeze.
- Project A/B 설계 및 sweep은 baseline freeze 이후로 보류.
- publication-grade 기준 유지: physics/trap/geometry/convergence criterion을 일정 때문에 임의 완화하지 않음.

## 2026-10-06 — Node 12 separate parallel run started by user

- 작업자: 이택규
- 상태: USER-REPORTED / VERIFY NEEDED
- User reports that a separate copied project/file for Node 12 (NtSide=1e18) has been started in parallel while FAST_C1 Node 6 continues.
- Exact new project path, source hash, pp12_des.cmd/par provenance, and initialization success are not yet directly verified.
- Do not mark Node 12 as CONFIRMED running until process/log evidence is checked.
- Intended purpose: reduce wall-clock schedule by parallelizing the two Common Baseline branches.
- Publication-grade baseline conditions remain unchanged; no physics/convergence relaxation is authorized by this action.

## 2026-10-06 — Deadline-aware publication-grade simulation strategy

- 작업자: 이택규
- 상태: DECISION / RESEARCH STRATEGY
- 사용자 요구: 결과는 논문에 사용할 수 있을 정도로 수치적으로 타당해야 하지만, 전체 연구 일정도 맞춰야 함.
- 결정:
  1. publication-grade reference/final cases와 screening cases를 분리한다.
  2. Common Baseline 및 최종 대표 A/B case는 full validation(0–5 V, same physics, mesh/convergence checks)으로 유지한다.
  3. broad parameter exploration은 operating-current/bias window 중심의 reduced-window screening으로 수행한다.
  4. screening winner/representative/worst case만 full 0–5 V로 최종 검증한다.
  5. C1 Iterations=15은 numerical-only candidate로 유지; full-range equivalence validation 후에만 baseline freeze.
  6. RHSMin 완화 같은 convergence-criterion 변경은 publication baseline에 바로 적용하지 않는다. 별도 sensitivity/convergence study로 결과 불변성이 입증될 때만 고려한다.
  7. 우선순위 높은 시간 단축 수단: parallel independent runs, staged bias schedule, thread benchmark, checkpoint/restart, mesh coarsening only after mesh-convergence evidence.
- 논문 방어 원칙:
  - physics/geometry/trap model을 runtime 때문에 임의 완화하지 않는다.
  - numerical acceleration은 reference와 I–V/Vf/spatial metrics equivalence를 검증한다.
  - 최종 논문 figures/tables는 validated runs에서만 생성한다.
- 현재 실행:
  - FAST_C1 Node 6은 C1 full-reference evidence로 유지.
  - Node 12는 자원 확인 후 separate clean project에서 병렬 실행 고려.
  - A/B full brute-force sweep은 하지 않는다.

## 2026-10-06 — FAST_C1 Node 6 confirmed progressing after 41 h 05 min wall time

- 작업자: 이택규
- 상태: OBSERVED / RUNTIME
- direct process evidence at 2026-10-06 08:51 KST:
  - sdevice PID 69457
  - ELAPSED = 1-17:05:26 (~41 h 05 min wall time)
  - CPU = 280%, consistent with multithreaded activity
  - process state SNl
- n6_des.out modification time = 2026-10-06 08:51:49 KST, proving the log was actively updating.
- recent accepted pseudo-time advanced to at least ~0.936443; current attempted endpoint ~0.936458.
- mapped anode bias remains ~4.682 V.
- C1 cap is active: repeated '#iterations larger than 15.'
- recent successful attempts still converge in ~21 s with 2–3 Newton iterations, but occasional attempts sit just above RHSMin and run toward the 15-iteration cap.
- high-bias timestep remains ~7e-6 to 1.45e-5 pseudo-time, so the remaining ~0.318 V can still take a long time.
- conclusion: Node 6 is not hung; current blocker is high-bias timestep collapse, not process death.
- planning implication: two-node sequential completion can plausibly take multiple additional days; Node 12 runtime cannot be assumed equal without evidence and may be similar or worse.
- do not launch broad A/B full-sweep brute force from this runtime pattern.

## 2026-10-06 — FAST_C1 Node 6 confirmed alive at ~4.682 V; Iterations=15 active

- 작업자: 이택규
- 상태: OBSERVED / RUNTIME EVIDENCE
- process evidence:
  - gsub PID 69166
  - gjob PID 69396
  - sdevice PID 69457 at ~99% CPU
  - FAST_C1 project path confirmed
- `n6_des.out` timestamp observed: 2026-10-06 08:49 KST, size ~3.5 MB.
- latest accepted pseudo-time observed: approximately 0.936405.
- 0→5 V ramp mapping gives latest accepted anode target ≈ 4.682025 V; current attempted step to 0.936419 corresponds ≈ 4.682095 V.
- solver output directly shows anode voltage 4.682E+00 V on recent accepted steps.
- C1 cap is definitely active: repeated `#iterations larger than 15.` followed by timestep retry.
- recent accepted steps converge in 2–3 Newton iterations and ~21–22 s wallclock.
- current difficult attempt at 0.936405→0.936419 reached iteration 14 with RHS ~1.03e-3, just above RHSMin=1e-3; likely near rejection unless the next iteration converges.
- recent timestep scale is ~7.8e-6 to 1.6e-5 pseudo-time, showing severe high-bias timestep contraction.
- interpretation:
  - run is NOT hung at the captured time.
  - C1 successfully removes the old 50-iteration cap behavior, but the dominant remaining bottleneck is now very small high-bias timesteps and repeated 15-iteration rejections.
  - latest accepted bias exceeds the prior copied x8 audit endpoint (~4.643 V) by ~39 mV.
- remaining voltage from 4.682025 V to 5.0 V is ~0.317975 V.
- do not estimate finish time from full-run average; high-bias tail is strongly nonlinear.
- next: quantify recent progress rate over a longer fixed window (e.g. 30–60 min of log) and count accepted/rejected attempts to estimate remaining runtime more defensibly.

## 2026-10-06 — FAST_C1 Node 6 still unfinished after ~41 h 48 min

- 작업자: 이택규
- 상태: USER-REPORTED / RUNTIME BLOCKER
- FAST_C1 Node 6 recorded start: 2026-10-04 15:46 KST.
- Current checked time: 2026-10-06 09:34 KST.
- Elapsed since recorded start: approximately 41 h 48 min.
- User reports that no node has completed yet.
- For comparison, the historical NtSide=0 run completed in ~65.4 h; current elapsed time is already ~64% of that historical full-run wallclock.
- The prior ~2.11x C1 speedup number was an idealized estimate from the observed x8 path, not a completion-time prediction; the current run has not yet demonstrated that speedup.
- This observation alone does not distinguish slow progress from a stall. Do not infer hang/failure without current n6_des.out/process evidence.
- Next: read current FAST_C1 n6_des.out tail + process state, determine latest pseudo-time/anode voltage, confirm rejected attempts cap at 15, and measure progress rate before deciding whether to continue/stop.
- Research strategy remains staged: do not plan brute-force full 0→5 V for every Project A/B parameter point.

## 2026-10-04 — Runtime strategy re-evaluation: do not brute-force full 0–5 V for every A/B case

- 작업자: 이택규
- 상태: DECISION / PROPOSED IMPLEMENTATION
- 냉정한 재평가 결과, 모든 baseline/A/B parameter case를 동일한 0→5 V full sweep으로 순차 실행하는 방식은 총 연구시간 관점에서 비효율적임.
- validation scope는 유지하되 계산 전략을 staged 방식으로 변경한다.
- 즉시 수정:
  - 현재 FAST_C1 Node 6은 이미 실제 SDevice solve 중이고 generated pp6_des.cmd/par가 존재함.
  - 먼저 running 상태에서 read-only preprocess equivalence gate를 수행한다.
  - gate PASS이면 현재 진행분을 버리지 않고 B1 run으로 계속 인정한다.
  - gate FAIL일 때만 FAST_C1 Node 6을 중지한다.
- production 전략:
  1. numerical FAST validation용 full reference sweep는 소수의 대표 case에만 수행.
  2. Project A/B parameter screening은 실제 연구 지표가 필요한 operating-current/bias window를 먼저 정의한 후 그 구간 중심으로 수행.
  3. screening winner/representative/worst case만 full 0→5 V sweep으로 최종 검증.
  4. independent parameter points는 가능한 자원 범위에서 병렬화.
  5. future long runs에는 loadable Save checkpoint를 별도 검토하여 crash/restart 손실을 줄인다. 현재 x8 intermediate Plot은 `-Loadable`이라 restart checkpoint가 아님.
- 근거:
  - x8 B0에서 rejected attempts가 관측 attempt wallclock의 약 75%를 차지했고, high-bias가 주요 병목.
  - Sentaurus 공식 training은 ramped solve에서 Newton 15–20회 이후에는 timestep을 줄이는 편이 더 효율적일 수 있다고 설명함.
- 이 전략은 physics/validation을 생략하는 것이 아니라, screening과 final validation을 분리하는 방식임.

## 2026-10-04 — Runtime planning implication for Project A/B

- 작업자: 이택규
- 연구 판단: FAST common baseline optimization은 단순 baseline 편의가 아니라 이후 Project A/B parameter study의 총 계산시간을 줄이기 위한 필수 단계.
- Project A의 localized GaN:C high-resistance 영역은 carrier transport를 더 강하게 제한하고 수치 stiffness/cutback을 증가시킬 수 있어 baseline보다 느려질 가능성이 있음. 단, 실제 slowdown magnitude는 아직 미측정이며 추측하지 않음.
- 따라서 production A/B sweep 전에 representative single-case pilot를 먼저 실행해 runtime/convergence를 측정하고, 그 결과로 parameter grid/parallelization 계획을 확정해야 함.
- baseline C1 검증 후 동일 numerical framework를 A/B에 유지하고, physics shortcut 대신 numerical efficiency + independent parallel runs로 시간을 단축한다.

## 2026-10-04 — FAST C1 baseline acceptance sequence clarified

- 작업자: 이택규
- 연구 판단: FAST_C1은 단순히 Node 6/12가 완주했다는 이유만으로 baseline으로 확정하지 않는다.
- 최종 공통 baseline은 두 조건을 포함한다:
  - NtSide=0: defect-free control
  - NtSide=1e18: nominal sidewall-defect baseline
- acceptance sequence:
  1. FAST_C1 preprocess equivalence gate PASS.
  2. NtSide=0 B1 run: golden x8 overlap에서 accepted/rejected trajectory, Iterations=15 적용, I-V/Vf/출력 등가성 검증.
  3. NtSide=1e18 run: 동일한 C1 source/mesh/physics 유지, trap concentration만 1e18로 변경되었는지 확인하고 완주/물리 sanity 검증.
  4. 두 조건이 모두 통과하면 FAST_C1을 Project A/B 공통 baseline numerical implementation으로 freeze.
- Project A/B는 이후 이 frozen common baseline 위에서 각각 GaN:C high-resistance 영역과 AlGaN barrier를 추가한다.

## 2026-10-04 — FAST_C1 Node 6 solve accidentally launched before preprocess gate

- 작업자: 이택규
- 상태: OBSERVED / BLOCKER
- process check shows FAST_C1 Node 6 was actually launched, not preprocess-only:
  - gsub PID 69166: `-e 6 .../GaN_PiN_Diode_FAST_C1`
  - gjob PID 69396
  - sdevice PID 69457: `sdevice --max_threads 4 pp6_des.cmd`
  - start time 15:46, active at ~99% CPU.
- therefore the ~3 h delay is real SDevice solve runtime, not preprocess delay.
- since SDevice is running from `pp6_des.cmd`, preprocessing has already produced the generated deck.
- this run began before the mandatory preprocess equivalence gate, so it must not be accepted as B1 evidence unless the generated deck is validated.
- immediate action: stop only the FAST_C1 Node 6 job via Workbench (do not kill unrelated jobs), then audit `pp6_des.cmd/par` before any restart.
- the current process list showed no other user-owned x8 gsub/sdevice process; user had reported stopping other runs.

## 2026-10-04 — FAST_C1 preprocess appears stalled >3 h

- 작업자: 이택규
- 상태: USER-REPORTED / BLOCKER
- 사용자가 FAST_C1 단계가 약 3시간째 완료되지 않았다고 보고함.
- preprocess-only라면 비정상적으로 긴 시간이며, 실제 SDevice solve가 시작되었거나 Workbench 상태/queue 문제일 가능성 확인 필요.
- 아직 원인 확정 전. 임의 종료하지 말고 프로세스와 최근 로그를 먼저 확인한다.

## 2026-10-04 — FAST_C1 copied .status ownership resolved

- 작업자: 이택규
- 상태: OBSERVED / RESOLVED
- FAST_C1 `.status`에 남아 있던 PID 78941을 `/proc/78941/cwd`와 cmdline으로 확인함.
- PID 78941의 실제 cwd와 gsub 대상은 원래 live Copy x8:
  `/user/semi/semi437/tmp/myproject/GaN_PiN_Diode_Copy_Copy_Copy_Copy_Copy_Copy_Copy_Copy`
- 따라서 FAST_C1의 `.status`는 Save As 과정에서 복사된 stale metadata이고, live process ownership은 x8에 있음.
- PID 78941은 절대 종료/수정하지 않음.
- FAST_C1 source는 exact C1 SHA-256 `f62eab51816ba21a9fba6f9d26ef39606ea76b17c2a522153d4b45ed8cf27f93`.
- 다음: Workbench에서 FAST_C1 프로젝트만 열고 Node 6(NtSide=0)을 preprocess-only. SDevice solve는 시작하지 않음.

## 2026-10-04 — FAST_C1 exact source installation PASS

- 작업자: 이택규
- 상태: OBSERVED / SOURCE-INSTALL PASS
- separate project: `/user/semi/semi437/tmp/myproject/GaN_PiN_Diode_FAST_C1`
- exact patch applied successfully to `sd_fdiv_des.cmd`.
- resulting SHA-256:
  `f62eab51816ba21a9fba6f9d26ef39606ea76b17c2a522153d4b45ed8cf27f93`
- this matches the canonical Claude C1 source hash exactly.
- golden backup remains `sd_fdiv_des.cmd.golden_x8`.
- live x6/x7/x8 untouched.
- next: inspect copied Workbench node/status metadata before preprocess; do not launch SDevice yet.

## 2026-10-04 — FAST_C1 patch dry-run PASS

- 작업자: 이택규
- 상태: OBSERVED
- separate FAST_C1 directory에서 `patch --dry-run -p0 < ~/CMP_B0/FAST_C1_exact_source.patch` 실행.
- 출력: `checking file sd_fdiv_des.cmd`; reject/error 없음.
- 아직 실제 patch 적용 전.
- 다음: actual patch apply 후 `sd_fdiv_des.cmd` SHA-256이 exact C1 hash와 일치하는지 확인.

## 2026-10-04 — B0 cutback-rule validation CLOSED

- 작업자: 이택규
- 상태: OBSERVED / B0 COMPLETE
- regenerated x8 CSV with the updated audit tool using explicit `Stepsize`.
- all 285 rejection/retry pairs were checked.
- `retry_dt / rejected_dt`:
  - pairs = 285
  - min = 0.499975805
  - max = 0.500023337
  - mean = 0.499999621
- interpretation: the retry timestep is effectively exactly 0.5 of the rejected timestep; remaining spread is consistent with printed Stepsize precision.
- this closes the B0 assumption that the transient cutback factor is independent of whether the rejected Newton attempt ran to 50 or is capped at 15.
- therefore C1 should preserve the x8 rejection points/accepted-step trajectory over the observed overlap; only the rejected-attempt Newton count changes 50 -> 15.
- C1 source remains unchanged: SHA-256 `f62eab51816ba21a9fba6f9d26ef39606ea76b17c2a522153d4b45ed8cf27f93`, `Iterations=15`.
- next: separate FAST C1 Workbench project/copy -> source hash -> preprocess gate.
- live x6/x7/x8 untouched.

## 2026-10-04 — Old B0 CSV ratio spread is a rounding artifact, not a physics/cutback result

- 작업자: 이택규
- 상태: OBSERVED / VALIDATION PENDING
- old CSV ratio check over all 285 rejection/retry pairs: min 0.47826087, max 0.52173913, mean 0.499405569.
- old audit CSV computed dt from rounded t0/t1, so these values cannot be used to test whether the cutback factor is constant.
- updated Claude audit tool reads the explicit `Stepsize` field and must regenerate the CSV before the cutback-ratio assumption is closed.
- existing raw log examples using printed Stepsize are ~0.5.
- C1 `Iterations=15` decision is unchanged; this affects only the auxiliary validation of the timestep-reduction rule.

## 2026-10-04 — Full CSV cutback-ratio check exposed old-dt rounding artifact

- 작업자: 이택규
- 상태: OBSERVED / TOOLING INTERPRETATION
- old B0 CSV ratio check across all 285 rejection/retry pairs returned:
  - pairs = 285
  - min = 0.47826087
  - max = 0.52173913
  - mean = 0.499405569
- This CSV was produced by the older audit parser whose `dt` was computed from printed `t1-t0`.
- T-2022.03 prints t0/t1 with limited decimal precision, so small high-bias timesteps are distorted when subtracting the rounded endpoints.
- Therefore the 0.478–0.522 spread is **not valid evidence that the cutback factor varies**.
- Claude's updated audit tool specifically fixes this by reading the explicit `(Stepsize: ... s)` value from each log line.
- Existing raw examples using printed Stepsize show exact/near-exact 0.5 cutback.
- Next: regenerate x8_attempts.csv with the updated audit tool and repeat the 285-pair ratio check using the explicit Stepsize-derived dt.

## 2026-10-04 — Claude B0 review accepted; C1 source unchanged

- 작업자: 이택규
- 상태: PROPOSED / CLAUDE-REVIEWED / READY FOR SEPARATE PREPROCESS
- Claude review package verified:
  - C1 source unchanged
  - C1 SHA-256 = `f62eab51816ba21a9fba6f9d26ef39606ea76b17c2a522153d4b45ed8cf27f93`
  - `Iterations = 15` retained
- B0 interpretation correction accepted:
  - ~4.33 V is **not** a trajectory divergence.
  - It is the first observed rejected attempt where the Newton count is expected to differ: x8 50 -> C1 15.
  - Over the overlapping observed path, C1 is expected to preserve the accepted-step sequence and rejection points; any unexplained mismatch is UNEXPECTED and must be investigated.
- Acceptance additions:
  - A1': accepted steps (t0,t1,Newton count) + rejection points (t0,dt) should match over the overlap.
  - A1'': every C1 rejected attempt must report `#iterations larger than 15.`; seeing 50 means the cap did not apply and the run must stop.
  - A3/A4: identical-to-printed-precision is the expectation on the observed overlap; 1e-3 / 1 mV remain outer limits, not automatic acceptance bands.
- Updated audit tool package SHA-256:
  - `9a935633e92bc55fa86849b6988b60a8a8ee55f637387ced62721d9f6267d281`
  - package selftest independently rerun by ChatGPT and passed.
- Cutback-ratio evidence:
  - actual x8 excerpts already observed show retry/rejected dt ratios approximately 0.5 (e.g. 2.2968e-05->1.1484e-05, 2.3813e-05->1.1907e-05, 2.4690e-05->1.2345e-05).
  - the full B0 CSV itself was not included in the Claude review ZIP, so constancy across all 285 rejections is still **PENDING FULL-CSV VERIFICATION**.
- Patch-equivalent review changes applied at commit `ace056fcb01d2e6e785dbee08a213e1148d6be35`.
- live x6/x7/x8 remain untouched.

## 2026-10-04 — FAST C1 cleared by B0 for separate-project benchmark

- 작업자: 이택규
- 상태: PROPOSED / B0-PASSED / NOT YET EXECUTED
- raw Copy x8 audit: 1950 accepted steps, max accepted Newton iterations = 4; 285 rejected attempts, each reaching 50 iterations.
- N=15 false rejection count on observed x8 trajectory = 0.
- raw log confirms effective failed-attempt cap behavior of >50 iterations even though transient inner Coupled has no explicit Iterations in pp6_des.cmd.
- rejected attempts account for ~75% of observed attempt wallclock; under the observed fixed-cutback pattern and approximately uniform per-iteration cost, N=15 predicts ~2.1x speedup over the observed path.
- B0 evidence currently covers x8 only to ~4.643 V.
- next: create/preprocess separate FAST C1 project, run preprocess gate, then NtSide=0 benchmark. Keep live x6/x7/x8 untouched.
- C1 remains PROPOSED until execution/equivalence checks pass.

## 2026-10-04 — Real T-2022.03 BE-step syntax identified; B0 parser patched

- 작업자: 이택규
- 상태: OBSERVED / TOOL FIXED
- real x8 log uses:
  - `Computing BE-step from <t0> s to <t1> s (Stepsize: <dt> s)`
  - `Iteration |Rhs| factor |step| error #inner #iterative time`
  - rejected attempt message: `Newton didn't converge, trying again with smaller timestep...`
  - accepted attempt message: `|RHS| less than 1.0000E-03.`
- repeated retry at the same t0 with a smaller dt is directly visible, validating the high-level accepted/rejected classification rule.
- `CMP/tcad/tools/sdevice_newton_audit.py` patched to recognize the actual T-2022.03 BE-step start format while preserving the previous synthetic format.
- B0 statistics must be rerun with the updated parser before any Iterations=15 decision.

## 2026-10-04 — B0-1: Copy x8 preprocessed Iterations check

- 작업자: 이택규
- 상태: OBSERVED
- active Copy x8 `pp6_des.cmd`에서:
  - `RHSMin = 1e-3`
  - `CheckRhsAfterUpdate`
  - `Iterations = 500` (initial Poisson)
  - `Iterations = 100` (equilibrium Coupled)
  - transient inner Coupled에 explicit `Iterations` 없음
  - `NotDamped` 없음
- 따라서 프로젝트 기록의 ~50-row/iteration failure는 preprocessed deck에 명시된 `Iterations=50` 때문이 아님.
- 다음: exact x8 `n6_des.out` raw audit으로 50의 의미를 확인하고 accepted-step iteration 분포를 측정.

## 2026-10-04 — FAST_BASELINE C1 reviewed; B0 required before execution

- 작업자: 이택규
- 상태: PROPOSED / REVIEWED / NOT EXECUTED
- Claude C1 golden/FAST hashes verified.
- executable change vs Copy x8: transient inner `Coupled` only → `Iterations=15`.
- C1 and prior ChatGPT FAST v0.1 are executable-statement equivalent; C1 is now the canonical provenance candidate.
- Synopsys 2022 training documents default 20 Newton iterations for ramped solves and recommends roughly 15–20 before timestep reduction. This supports 15 as a first candidate but conflicts with the project record of ~50-iteration failed attempts.
- Current blocker: B0 read-only audit of exact x8 `pp6_des.cmd` and raw `n6_des.out` to resolve the 20-vs-50 discrepancy, verify parser correctness, and ensure no accepted x8 step needs >15.
- Do not launch C1 until B0 passes.
- live Copy x6/x7/x8 remain untouched.
- reviewed record: `CMP/FAST_BASELINE_C1.md`.

## 2026-10-04 — Current Copy x8 Node12 pending location narrowed to Workbench/gsub dispatch queue

- 작업자: 이택규
- 상태: OBSERVED / NARROWED
- Current Copy x8 gexec.cmd:
  - Node6: `job 6 -d "1" ... sdevice pp6_des.cmd`
  - Node12: `job 12 -d "1" ... sdevice pp12_des.cmd`
  - therefore both depend on Node1 and Node12 does not depend on Node6 at graph level.
- Current Node12 status: `pending`, `local:-1`.
- No current `n12_des.job` exists.
- No current Node12 `gjob` or `sdevice` process exists.
- Sep26 n12 out/log/err/local.err are stale historical artifacts.
- Current x8 gsub0 process was launched with `-q local:default -e remaining`, while only Node6 has been dispatched to gjob/sdevice.
- Three separate project copies currently each have one active Node6 SDevice process.
- Therefore current Node12 is waiting before SDevice launch, inside Workbench/gsub scheduling/dispatch, not failing inside the current SDevice deck.
- Most plausible explanation is local queue/resource/concurrency serialization while three SDevice jobs are already active, but exact queue limit is not yet proven.
- If immediate Node12 execution is desired, first retire one duplicate active run (prefer x7), then observe whether x8 gsub dispatches Node12 automatically. If not, inspect Workbench local queue/concurrency settings before manually relaunching.


## 2026-10-04 — Why Node12 is not running: separate old solver failure from current pending state

- 작업자: 이택규
- 상태: CONFIRMED BOUNDARY
- Two different events must not be conflated.
1. OLD Sep26 Node12 execution:
   - actually launched and terminated during SDevice initialization.
   - logs show Mg incomplete-ionization parameter mismatch in InGaN while global/species ionization handling was active.
   - this is the historical solver-initialization failure.
2. CURRENT Sep28 Copy x8 Node12:
   - pp12_des.cmd/par were freshly preprocessed at Sep28 18:43.
   - n12_des.sta = pending, local:-1.
   - there is no current n12 gjob/sdevice process and no current Sep28 n12 output/log.
   - gexec.cmd shows Node12 depends only on Node1, not on Node6.
   - therefore the current Node12 has not failed in SDevice; it has not been launched yet.
- Current cause of pending is outside the SDevice numerical solve. Possible causes include Workbench launch selection / project execution policy / job concurrency-resource scheduling, but the exact scheduler reason is not proven by the captured package.
- Three separate project copies currently consume active SDevice jobs on the same account/host, so resource/concurrency pressure is plausible, but not yet proven as the exact pending cause.
- Do not attribute current Node12 pending to the stale Sep26 Mg error.


## 2026-10-04 — Golden baseline pair confirmed at preprocess level

- 작업자: 이택규
- 상태: CONFIRMED
- Copy x8 current preprocess:
  - Node 6 = NtSide 0 control
  - Node 12 = NtSide 1e18 damaged branch
- pp6_des.par SHA256 = 60405755de61500d9815a8e9ecca6a7a465783d77eb8e5dadf1db515aeb10039
- pp12_des.par SHA256 = 60405755de61500d9815a8e9ecca6a7a465783d77eb8e5dadf1db515aeb10039
- diff pp6_des.par vs pp12_des.par = no differences.
- Current pp6_des.cmd vs pp12_des.cmd differences are node-specific filenames/intermediate-output prefix plus trap Conc 0 -> 1e18 in the intended sidewall trap regions; no parameter-file difference.
- Therefore the current Copy x8 Node6/Node12 pair is a valid NtSide-only validation pair at preprocess/parameter level.
- Important: current Node12 remains pending; current Sep28 pp12 has not yet been executed. Sep26 Node12 failure logs are stale and must not be used to judge this pair.
- Next:
  1. re-upload the refreshed CMP_REFERENCE_20261004.tgz containing pp12 files/diffs/timestamps;
  2. sync exact reference bundle metadata and safe source files to GitHub;
  3. generate Claude FAST_BASELINE prompt against this exact pair;
  4. require clean-account preprocess/hash equivalence before any multi-day full run.


## 2026-10-04 — Copy x8 Node12 current preprocess is NtSide-only pair; visible Node12 failure logs are stale

- 작업자: 이택규
- 상태: CONFIRMED
- Evidence from current Copy x8 directory:
  - pp6_des.cmd timestamp: 2026-09-28 18:43
  - pp12_des.cmd / pp12_des.par timestamp: 2026-09-28 18:43
  - n12_des.out / log / err timestamp: 2026-09-26 14:24
  - n12_des.sta: pending, local -1
- Exact diff pp6_des.cmd vs pp12_des.cmd shows:
  - node-specific Parameters/Plot/Current/Output filenames
  - trap Conc 0 -> 1e18 in all intended sidewall regions
  - intermediate FilePrefix n6_inter -> n12_inter
  - no shown Physics/Math/Solve differences in the captured diff
- Therefore the current Copy x8 Node6/Node12 command pair is consistent with an NtSide-only validation pair at cmd level.
- Critical provenance correction:
  - the visible Node12 Mg-incomplete-ionization failure logs are from Sep26 and do NOT correspond to the current Sep28 pp12_des.cmd/par.
  - current Node12 has not yet executed; status is pending.
- Do not use stale n12 logs to judge the current v1.2 Node12 deck.
- Next discriminator:
  1. exact SHA/diff pp6_des.par vs pp12_des.par
  2. if identical, current Node12 should be launched in a clean execution context and initialization checked before full run.
  3. clean-account reproduction must avoid inheriting stale outputs from copied Workbench directories.


## 2026-10-04 — Copy x8 exact reference package audited: active Node 6 is NtSide=0 control, not nominal damaged baseline

- 작업자: 이택규
- 상태: CONFIRMED FROM UPLOADED ACTIVE PACKAGE
- 근거: user-uploaded `CMP_REFERENCE_20261004.tgz` extracted and inspected.
- Exact hashes:
  - sd_fdiv_des.cmd: `56a8be698321e5056e33bf22d4b873063728013e8a2383f4e264a42662c4aa2c`
  - pp1_dvs.cmd: `5685528bc3ec338ce104040b0503be43ef032094976d69995529eb5d6fb4e658`
  - pp6_des.cmd: `2dfcc98effe145ec944fb8ee5d6914f5f098e54d1bf2319c69acc76afe1692e6`
  - pp6_des.par: `60405755de61500d9815a8e9ecca6a7a465783d77eb8e5dadf1db515aeb10039`
  - n1_msh.tdr reference hash: `762d2d57a352a00bb030b968985cbf3b71d53118c68e5c53b7586e613f392ea3`
- Critical correction:
  - gtree.dat maps Node 6 to NtSide=0 and Node 12 to NtSide=1e18.
  - pp6_des.cmd contains `Conc = 0` in all sidewall trap regions.
  - Therefore the currently inspected/running Copy x8 Node 6 is the pristine validation control, NOT the nominal NtSide=1e18 damaged baseline.
  - The Workbench tree currently contains only NtSide={0,1e18}; the source comments list 1e17/1e19 but those sweep points are not in the captured tree.
- Runtime:
  - Math: Digits=5, ErrRef(e/h)=1e4, RHSMin=1e-3, Transient=BE, ExtendedPrecision(80), Blocked + ILS(set=22).
  - Transient: InitialStep=1e-5, MinStep=1e-9, MaxStep=1e-3, Increment=1.2; transient Coupled has no explicit Iterations setting.
  - Logs show repeated high-bias residual stagnation slightly above RHSMin with long rejected steps.
- External runtime event:
  - n6_des.err records license-server outage/suspension from 2026-09-30 23:02 to 2026-10-01 13:02, roughly 14 hours, so calendar runtime is inflated by infrastructure downtime in addition to solver convergence cost.
- Mesh:
  - 138137 vertices, 274946 elements, 41 regions, max connectivity 9.
- Immediate consequence:
  - FAST optimization should first benchmark against this exact NtSide=0 control for numerical equivalence, but a scientifically valid Common Baseline still requires the NtSide=1e18 branch (Node 12) to be independently recovered/run from the same frozen source and parameter revision.


## 2026-10-04 — overnight active-run progress confirms severe high-bias runtime bottleneck

- 작업자: 이택규
- 상태: OBSERVED
- 2026-10-04 11:52 KST 터미널 확인:
  - Copy x6: still running; latest visible pseudo-time ~0.942317, anode ~4.712 V.
  - Copy x8: still running; latest visible pseudo-time ~0.928460, anode ~4.642 V.
  - Copy x7 is also still running despite being previously identified as a duplicate v1.1 active calculation.
- Compared with the 2026-10-03 evening captures, overnight progress is only a few to ~10 mV while repeated Newton stagnation persists near RHS ~1e-3.
- Copy x6 again shows a step spending >1000 s while residual stalls around 1.42–1.43e-3.
- Copy x8 is entering the same pattern.
- Conclusion: do not wait for current decks to reach 5 V before starting runtime optimization. Preserve x8 as reference, retire duplicate x7, and begin a separate FAST_BASELINE benchmark today.

## 2026-09-29 — Active baseline run confirmed alive; severe Newton cutback near 4.66 V

**OBSERVED:** direct `n6_des.out` output shows the active job is Node 6. It has reached pseudo-time ≈0.93254, corresponding to ≈4.66 V for the 0→5 V linear transient ramp.

A BE step exceeded 50 Newton iterations, was rejected, and SDevice immediately retried with a smaller timestep of about 8.67e-06. The failed attempt consumed about 1244 s wallclock (~20.7 min), including about 999 s solve time.

Therefore the job is not hung at the captured moment. The current blocker is poor high-bias convergence causing repeated timestep cutbacks and potentially very long completion time. Do not abort or change baseline physics based on this screenshot alone.

## 2026-09-29 — Ju Subin current run: one branch waiting, active branch progress unverified

**OBSERVED from user screenshot:** the selected upper SDevice branch shows `Status: waiting` in Workbench Properties, so that branch has not begun SDevice computation. The lower branch's Node 19 visually appears active/running, but the graph view alone does not prove that SDevice is still advancing after three days.

**Current blocker:** determine whether Node 19 is actively advancing or stalled, and why the other branch remains queued. Highest-value evidence is Node 19 Job Log bottom plus the last 30–50 lines and modification time of `n19_des.out`.

Do not restart the run or change Nt/Et/sigma/geometry/solver physics until that evidence is checked.

# Current Status

## 2026-09-28 — CRITICAL SYNC GAP: Ju Subin Final SDevice v1.2 is NOT in tcad/CURRENT

**OBSERVED by Lee Taek Gyu session:** GitHub Issue #7 and JuSubin timeline record that Final SDevice v1.2 was prepared with intermediate visualization TDR saves, while preserving physics/traps/solver/0→5 V ramp.

However, the actual source-of-truth file `CMP/tcad/CURRENT/sdevice2_defect_on.cmd` is still an older deck:
- sidewall trap concentration is hard-coded as `Conc = 1e18`
- global `IncompleteIonization` is still present
- no v1.2 intermediate `Plot(... Time=(...))` saves are present
- therefore this file is not the recorded Final SDevice v1.2 and should not be treated as current final code

**BLOCKER:** the exact full user-provided Final SDevice v1.1/v1.2 source is not present in GitHub CURRENT. Do not reconstruct or overwrite it from Issue snippets. The exact full source must be recovered from the JuSubin chat/user file or re-uploaded, then synchronized verbatim/minimally patched.

**Data status:** Issue #7 / Gmail notifications correctly reflect JuSubin's progress, but the executable CURRENT source file is stale.

---


## 2026-09-26 — Presentation-ready baseline scope

For today's deadline, the baseline can be considered **implementation-frozen / structurally validated** once the corrected current source preprocesses cleanly and the NtSide=1e18 branch passes initialization/early solve. It is **not yet fully electrically validated** until same-revision NtSide=0 and 1e18 full runs complete.

Presentation wording should preserve this distinction.


## 2026-09-26 — Fair comparison requirement updated

Successful Node6 and current Node12 differ in both generated command and parameter files.

Node6 `pp6_des.par`:
- PDopantActiveConcentration
- NDopantActiveConcentration

Node12 `pp12_des.par`:
- pMagnesiumActiveConcentration

Therefore the existing Node6 result cannot serve as the final control for a modified/current Node12. A valid baseline comparison requires both NtSide=0 and NtSide=1e18 to be regenerated from the same frozen SDevice source and same parameter-file revision, with NtSide as the only intentional difference.


## 2026-09-26 — Mg incomplete-ionization scope mismatch identified

Node 12 `pp12_des.par` contains incomplete-ionization parameters only for `Material="GaN"` and `Species("pMagnesiumActiveConcentration")`. It contains no InGaN ionization block.

The failed Node 12 log terminates after reporting that an Mg-related active-concentration species in InGaN QW regions has no incomplete-ionization parameters. The current SDevice source activates Mg incomplete ionization globally.

This establishes a strong configuration mismatch: the model is globally active where the parameter file does not provide the corresponding InGaN ionization parameters.

Proposed minimal fix: scope Mg incomplete ionization to the p-GaN regions only (`Clean_pGaN`, `DmgL_pGaN`, `DmgR_pGaN`) rather than globally. Keep Thermionic, sidewall trap Nt/Et/sigma, geometry, and Plot unchanged for this diagnostic.


## 2026-09-26 — Full source resolves the Node 6/12 preprocessing discrepancy

The current full SDevice source contains no NtSide-dependent conditional preprocessing. `@NtSide@` appears in trap concentration only. The current source always includes `Thermionic`, species-selected Mg incomplete ionization, and the expanded Mg/quasi-Fermi Plot fields.

Therefore the successful Node 6 generated deck (which lacked these lines) is almost certainly from an earlier source revision and was not regenerated when Node 12 was rerun. Existing Node 6 output remains a valid result for its historical deck, but it is not a clean same-source control for the current Node 12.

The current Node 12 initialization failure remains strongly correlated with Mg incomplete-ionization setup in InGaN. Next evidence required: `pp12_des.par` Ionization/Magnesium/InGaN definitions.


## 2026-09-26 — Node 12 failure reproducible on rerun

The NtSide=1e18 Node 12 was rerun alone and failed again in the same manner. This makes a transient scheduler/license glitch less likely and points to a reproducible input/configuration problem for Node 12.

Because the user confirms a single source with only NtSide split, the observed pp6/pp12 differences most plausibly come from either:
1. NtSide-dependent preprocessing in the source, or
2. stale/cached Node 6 generated files from an earlier source revision while Node 12 was re-preprocessed from the current source.

No physics change should be made until the original source conditional logic/provenance is checked.


## 2026-09-26 — Correction: Node 6/12 came from the same source split

User explicitly confirmed that Node 6 and Node 12 were generated from the same SDevice source and only `NtSide` was split (0 vs 1e18).

Therefore the observed pp6/pp12 differences must not be interpreted as proven manual/source-deck drift. Plausible mechanisms now include:
- NtSide-dependent preprocessor conditionals in the source,
- parameter-dependent macro expansion,
- or node/input version/cache differences.

No physics/model line should be removed yet. The next diagnostic is to inspect the original `sd_fdiv_des.cmd` around NtSide and any conditional preprocessing.


## 2026-09-26 — Ju Subin Node 6/12 deck diff resolved a major confounder

Direct comparison of the successful Node 6 and failed Node 12 preprocessed Physics/Plot blocks confirms that the two runs differ by more than NtSide:

- Node 6: no `Thermionic`; plain `IncompleteIonization`; no Mg-specific/quasi-Fermi-energy Plot fields.
- Node 12: `Thermionic`; `IncompleteIonization(Dopants="pMagnesiumActiveConcentration")`; extra `eQuasiFermiEnergy`, `hQuasiFermiEnergy`, `pMagnesiumActiveConcentration`, `pMagnesiumMinusConcentration` Plot fields.
- Trap concentration: 0 vs 1e18 as intended.

Therefore the failed Node 12 is **not a clean NtSide-only comparison**. The immediate recovery plan is to restore the successful Node 6 Physics/Plot configuration in the original SDevice source and vary only the trap concentration for the 1e18 rerun. No claim is made yet that Thermionic or species-selected incomplete ionization is intrinsically invalid.


## 2026-09-26 — Failed Node 12 preprocessed deck differs from synchronized baseline

User supplied the failed Node 12 preprocessed Physics/Plot section. It contains:
- `Thermionic`
- `IncompleteIonization(Dopants="pMagnesiumActiveConcentration")`
- sidewall trap Conc=1e18 in DmgL/R pGaN, EBL, Barrier0~4, QW1~4, nGaN
- expanded Plot keywords for SRH subcomponents, trap fields, and Mg species

The synchronized baseline deck currently in GitHub has plain `IncompleteIonization`, no `Thermionic`, and a simpler Plot list. Therefore the failed Node 12 cannot yet be treated as a proven NtSide-only split until it is directly diffed against successful Node 6.


## 2026-09-26 — Ju Subin baseline result strengthened

**CONFIRMED:** successful `NtSide=0` Node 6 reached 5.0 V, finished the curve trace, wrote `n6_des.tdr`, and ended with normal SDevice completion text. Wallclock ≈235312 s (~65.4 h, ~2.7 days).

**FAILED:** `NtSide=1e18` Node 12 exits during initialization with SDevice `exit(1)`, before normal solve/output completion.

Key branch difference observed in logs:
- Node 6 success: no `mMagnesiumActiveConcentration` message found by user search.
- Node 12 fail: repeated InGaN incomplete-ionization parameter messages immediately before termination.

This is a strong diagnostic difference but not yet sufficient to change physics. First verify preprocessed CMD/PAR files differ only by intended NtSide trap concentration.


## 2026-09-26 — Ju Subin baseline split-run result

**OBSERVED:** 주수빈이 학교에서 이전에 실행해 둔 Common Baseline split run을 확인함.

- `NtSide=0`: 정상 완료
- `NtSide=1e18`: failed

현재는 1e18 실패 원인이 아직 식별되지 않았다. 0 조건이 완료됐다는 사실은 동일 flow가 최소한 trap-off 조건에서 실행 가능함을 보여주지만, 이것만으로 1e18 실패가 trap physics 자체 때문이라고 확정할 수는 없다.

**Immediate diagnostic:** 실패한 1e18 node의 `*.err` 전체와 `*.out` 마지막 50~100줄에서 최초 error/fatal/convergence failure를 확인한다. 원인 확인 전 Common Baseline의 Nt/Et/sigma/5 nm damage width/epitaxy를 변경하지 않는다.


Last synchronized: 2026-09-21

## Current stage

**Common Baseline v1 validation — geometry mostly validated; SVisual2 output-file linkage currently unresolved.**

## Parallel work — Ju Subin

**Status: OBSERVED — shared project conversation / user report**

주수빈은 별도 채팅에서 Common Baseline 관련 메인 SDevice 및 앞서 검토한 관련 코드를 최종 수정했다고 보고했으며, 장시간 simulation을 시작하기 전에 Project A와 Project B 모두에 적합한 baseline인지 마지막 정적/논리 검토를 진행 중이다.

현재 계획:
- 우선 `NtSide=0`
- 우선 `NtSide=1e18`

두 조건만 먼저 실행해 baseline 동작을 확인.

주수빈 보고 기준으로 한 run이 약 3일 걸릴 수 있어 전체 sweep 전에 코드 검증을 우선한다.

**중요:** 이 기록 시점에는 주수빈 측 최신 전체 코드 원문 및 새 simulation 결과가 GitHub에서 직접 검증되지 않았다. 따라서 코드 정확성이나 실행 성공을 CONFIRMED로 간주하지 않는다.

## Confirmed

### Geometry / Regions
Sentaurus Visual에서 다음 region들이 실제로 존재함을 확인:
- Clean_Barrier0~4
- Clean_EBL
- Clean_QW1~4
- Clean_nGaN
- Clean_pGaN
- DmgL_Barrier0~4
- DmgL_EBL
- DmgL_QW1~4
- DmgL_nGaN
- DmgL_pGaN
- DmgR_Barrier0~4
- DmgR_EBL
- DmgR_QW1~4
- DmgR_nGaN
- DmgR_pGaN
- Nitride_L / Nitride_R

따라서 `DmgL | Clean | DmgR` partition은 구조적으로 구현됨.

### Doping visual check
DopingConcentration map에서:
- p-side 약 -3×10^17 cm^-3 scale
- n-GaN 약 +5×10^18 cm^-3 scale
확인됨.

### Vertical stack visual check
- MQW 층이 존재
- n-GaN 시작 위치가 p-GaN 0.120 µm + EBL 0.026 µm + MQW 0.122 µm ≈ 0.268 µm와 시각적으로 일치
- Nitride_R 폭이 약 0.1 µm scale로 보임

### SVisual1
초기 오류 수정:
1. `"Anode Voltage [V]"`의 Tcl command substitution 문제
   - 수정: `{Anode Voltage [V]}`
2. `fit_plot` unsupported
   - 수정/제거 후 실행 가능 상태 확보

### SDevice2
Node 9 `n9_des.out`에서:
- `Sentaurus Device simulation finished`
- `Good Bye !`
확인.
즉 SDevice2 solver 자체는 정상 종료한 실행 이력이 있음.

## Current blocker

SVisual2(Node 10)가 다음 파일을 읽도록 되어 있음:

```text
n9_des.tdr
```

현재 SVisual2 오류:

```text
Error: File 'n9_des.tdr' could not be loaded.
```

Node 9 Explorer의 Output Files 화면에서는 당시:
- n9_des.err
- n9_des.job
- n9_des.out
- n9_des.sta
- n9_local.err
- pp9_des.cmd
- pp9_des.par

가 보였으며 `n9_des.tdr`은 목록에서 확인되지 않았음.

따라서 현재 핵심 질문은:

**SDevice2가 실제 Plot/TDR output을 어떤 파일명으로 생성하도록 preprocessing 되었는가, 또는 왜 TDR이 생성되지 않았는가?**

## Important: do not change yet

이 blocker를 해결하기 위해 아래 baseline parameter를 바꾸지 말 것:
- Nt
- Et
- sigma_n / sigma_p
- 5 nm damage width
- Kou epitaxy
- mesa width
- doping

현재 문제는 우선 output/dependency/file-linkage 문제로 취급한다.

## Files synchronized to GitHub

- `CMP/tcad/CURRENT/sdevice2_defect_on.cmd`
- `CMP/tcad/CURRENT/svisual1_iv.tcl`
- `CMP/tcad/CURRENT/svisual2_maps.tcl`

아직 최신 전체 원문이 GitHub에 없는 것:
- SDE
- SDevice1
- 주수빈 측 최신 수정 코드 전체 원문

이들은 연구자가 실제 최신 코드를 동기화하기 전까지 추정 생성 금지.


## Parallel blocker update — Ju Subin runtime

**OBSERVED 2026-09-22:** Node 6 SDevice는 18시간 이상 실행 중이지만 현재 출력상 멈춘 것이 아니라 BE stepping을 계속 수행하고 있다. 공유 화면에서 직전 step은 수렴 완료됐고 총 wallclock 약 3563.68 s(약 59분), 다음 step은 `0.0766738 → 0.0776738` with `Stepsize=1e-3`로 진행 중이다.

현재 주수빈 트랙의 즉시 blocker는 **실패가 아니라 과도한 per-step runtime / 총 run time 불확실성**이다. 다음 판단에는 `pp6_des.cmd` Solve block의 최종 목표와 step-control 값 확인이 필요하다. Baseline physics parameter는 이 진단 때문에 임의 변경하지 않는다.


## Ju Subin runtime blocker — cause identified

**CONFIRMED 2026-09-22:** Node 6의 장시간 실행은 현재 `Transient` bias ramp의 매우 작은 `MaxStep=1e-3`와 큰 per-step solve cost가 결합된 결과다. Goal은 anode 5.0 V이며, 로그의 pseudo-time 0.0766738에서 anode ≈0.3834 V가 `5×time`과 일치한다. 따라서 MaxStep 1e-3은 약 5 mV/bias step에 해당하며 5 V까지 약 1000 accepted steps 규모가 필요하다. 현재 지점에서만 최소 약 923~924 steps가 남는다.

최근 약 3564 s/step을 그대로 외삽하면 남은 시간이 약 38일 수준이 될 수 있으므로, 현재 blocker는 **numerical step strategy / computational cost**로 갱신한다. 물리 baseline parameter는 이 문제 해결을 위해 변경하지 않는다.


## Ju Subin runtime diagnosis refinement

사용자가 **최종 수정 전 거의 같은 deck이 약 3일 내 완료**되었다고 보고했다. 따라서 현재 확인된 `MaxStep=1e-3`은 긴 총 step 수를 설명하지만, **이번 run이 과거보다 느려진 원인을 단독으로 설명하지는 못한다.** 이전 run과 step-control이 같았다면 핵심 차이는 per-step 계산비용 또는 step rejection/cutback 증가다.

현재 우선 비교 대상은 old vs current의 mesh 규모, Physics/Trap 적용 범위, Math/linear solver 설정, 그리고 n*_des.out의 rejected/repeated step 이력이다. 최근 3564 s 한 step으로 산출한 ~38일 값은 실제 총시간 예측이 아니라 단순 외삽 참고치로 강등한다.


## Ju Subin runtime evidence — old run around 0.30 V

과거 약 3일 내 완료된 run에서 anode 약 0.3034 V step의 Total time은 172.57 s, 약 0.3084 V step은 123.94 s였고 각각 5 Newton iterations로 수렴했다. 현재 run의 약 0.3834 V step은 Total 약 3563.68 s가 관찰됐다. bias가 완전히 같지는 않지만, **현재 run의 accepted step 비용이 과거 run보다 크게 증가한 정황이 강해졌다.** 최종 비교를 위해 과거 0.38 V 부근 로그 확인이 필요하다.


## Ju Subin runtime root cause narrowed at identical bias

Old/current를 **동일 accepted anode ≈0.3834 V**에서 직접 비교했다. old run은 Total 177.47 s (Assembly 64.84 s, Solve 108.74 s), current run은 Total 3563.68 s (Assembly 598.77 s, Solve 2928.83 s)였다. 현재 step은 old 대비 약 **20.1× 느림**. 따라서 현재 장시간 문제는 MaxStep/step 개수보다 per-step computational cost 증가가 핵심이다.


## Correction — Ju Subin runtime interpretation (2026-09-22)

앞서 'old run 0.3834 V = 177.47 s vs current = 3563.68 s'로 기록한 비교는 **무효**다. 177.47 s 로그도 현재 Node 6의 동일 `n6_des.out` 초기 구간임이 확인됐다.

현재 확인된 사실:
- 현재 run 초기 구간: 0.0756738→0.0766738, accepted anode ≈0.3834 V, Total 177.47 s.
- 같은 현재 run의 더 뒤쪽 화면: accepted anode ≈0.3834 V 직후 Total 3563.68 s.
- 따라서 현재 핵심 질문은 **한 run 안에서 같은 ramp coordinate가 왜 다시 나타나는지 / 서로 다른 Transient or Solve stage인지**이다.

old-vs-current 20.1× slowdown 결론은 철회하고, stage identification 전까지 원인을 mesh/physics/solver 변화로 확정하지 않는다.


## Re-correction — old/current runtime comparison restored

사용자가 직전 스크린샷이 **예전에 약 3일 만에 완료된 노드의 `n6_des.out`**이라고 명확히 확인했다. 따라서 앞서 추가한 "같은 current run 내부 초기 구간" 해석은 철회한다.

유효한 동일-bias 비교:
- old run, anode ≈0.3834 V: Assembly 64.84 s, Solve 108.74 s, Total 177.47 s
- current run, anode ≈0.3834 V: Assembly 598.77 s, Solve 2928.83 s, Total 3563.68 s
- current/old Total ≈ 20.1×

따라서 현재 장시간 문제는 **per-step solve cost 증가**가 핵심이며, old/current deck 차이 비교가 우선이다.


## Ju Subin old 3-day deck captured

과거 약 3일 완료된 preprocessed SDevice deck의 전체 설정을 확보했다. 이 old deck은 모든 sidewall damage trap의 `Conc=0`인 **NtSide=0 케이스**다. 또한 Transient 설정은 `1e-5 / 1e-9 / 1e-3 / Increment 1.2 / Goal 5 V`로 현재 slow run에서 확인한 step-control과 동일하다.

따라서 다음 판정의 핵심은 현재 slow Node 6도 `Conc=0`인지 여부다. current가 1e18이면 old 0과 runtime을 직접 비교하면 안 된다. current도 0이면 Math/Physics/mesh 차이로 바로 좁힌다.


## 2026-10-09 11:30 KST update
- OBSERVED (user report): `JUSUBIN_FAST_HALF_SWB` run completed overnight.
- Previous blocker "half+coarse transient still running" is cleared at report level.
- Verification gate remains: confirm final 0.3 V, no fatal termination, output artifacts, and extract runtime/I-V before treating the run as a validated result.


## 2026-10-09 — Half transient completed, QS Copy MinStep failure
- OBSERVED: `JUSUBIN_FAST_HALF_SWB` original transient completed `Curve trace finished` at 0.300 V, wallclock 25019.43 s, and wrote n2_des.plt/tdr/sav. I-V 0.3 V very low current; full LED turn-on/IQE/reference equivalence not yet validated.
- UNRESOLVED: distinct `JUSUBIN_FAST_HALF_SWB_Copy` QS run ended with `Step-size less than MinStep (step-size = 8.3986e-07)` after 18417.09 s (5:06:57); wrote sav/tdr and `Good Bye`, but goal 0.3 V is NOT verified. Do not call it successful or faster than transient.
- Current blocker: obtain last accepted QS bias and diagnose rejected steps/Newton using QS n2_des.plt/log/err.


## 2026-10-09 — QS Copy last accepted bias determined
- 작업자: 이택규. OBSERVED from user-provided `JUSUBIN_FAST_HALF_SWB_Copy/n2_des.plt` tail and `n2_des.log` grep.
- Last recorded QS pseudo-time: 6.43487876313307E-02; last anode OuterVoltage: 1.93046362893992E-02 V (0.0193046363 V; 19.3 mV, only ~6.435% of requested 0.3 V).
- Last log attempts at t=0.0643488 to 0.0643505 then terminated `Step-size less than MinStep (step-size = 8.3986e-07)`.
- QS runtime 18417.09 s but did NOT reach goal. Cannot compare as speedup to original transient that reached 0.3 V in 25019.43 s.
- Root numerical/physics trigger not yet established. Next: inspect QS log around lines 6900-7000 and `n2_des.err`; no blind MinStep or baseline modification.


## 2026-10-09 — QS Copy nonlinear convergence failure mechanism
- OBSERVED: last QS Copy step failed after 15 iterations, with large oscillating Newton residuals (RHS up to ~1.26e8); following cutback 8.3986e-7 below min 1e-6. Hence QS stopped near 0.0193046363V; this is not a valid 0.3V runtime result. Underlying numeric/physical cause UNRESOLVED. E0 material model mismatch warning appears but direct causal connection unproven. Original half transient completed 0.3V; baseline equivalence not validated.


## 2026-10-09 — QS Math/Solve complete context inspected
- 작업자: 이택규; OBSERVED from `JUSUBIN_FAST_HALF_SWB_Copy/pp2_des.cmd` lines 505–530 and 565–610 supplied in chat.
- Math: `ErrRef(electron/hole)=1e4`, `RHSMin=1e-3`, `CheckRhsAfterUpdate`, `Transient=BE`, `ExtendedPrecision(80)`, `TensorGridAniso(aniso)`, `ComputeDopingConcentration`, `Method=Blocked`, `SubMethod=ILS(set=22)`.
- Solve initialization: Poisson `Coupled(Iterations=500 LineSearchDamping=1e-2)`; carrier-coupled zero-bias `Coupled(Iterations=100)`.
- QS: `InitialStep=0.03 MinStep=1e-6 MaxStep=0.15 Increment=1.5 Decrement=2.0 Goal(anode)=0.3 V`, inner `Coupled(Iterations=15)` over Poisson/Electron/Hole with NO explicit LineSearchDamping.
- The initial Poisson damping does not imply the QS inner Coupled has damping. Hypothesis to test: QS Newton stabilization numerics may improve convergence; no direct causal verification yet. Math `Transient=BE` does not replace QS Solve command.
- IMPORTANT discrepancy: code comment says 0.3V checkpoint written only after sweep completed, but actual logs prove Save ran after QS `Step-size less than MinStep` termination at last accepted V=0.019304636 V. Thus `n2_qs0p3_ckpt` is NOT a verified 0.3V checkpoint; never use filename as endpoint evidence.
- Next before code edits: compare numeric & physics control lines of original transient `JUSUBIN_FAST_HALF_SWB/pp2_des.cmd` with QS Copy actual deck. No solver setting modified yet.


## 2026-10-09 — Original transient vs QS Copy settings compared
- 작업자: 이택규; 상태: OBSERVED from user-shared original `JUSUBIN_FAST_HALF_SWB/pp2_des.cmd` grep and previous QS Copy preprocessed deck.
- Both original transient and QS Copy: `ErrRef(electron/hole)=1e4`, `RHSMin=1e-3`, `CheckRhsAfterUpdate`, startup Poisson `Coupled(Iterations=500, LineSearchDamping=1e-2)`, startup carrier `Coupled(Iterations=100)`, sweep inner `Coupled(Iterations=15)` without explicit sweep-local damping.
- Original transient: `Transient` with InitialStep=1e-5, MinStep=1e-9, MaxStep=1e-3, Increment=1.2 (actual final 0.3V result was confirmed earlier). QS Copy: `Quasistationary` InitialStep=0.03, MinStep=1e-6, MaxStep=0.15, Increment=1.5, Decrement=2.0, Goal(anode)=0.3V. Time coordinates have different meanings and cannot be compared directly as numerical step sizes.
- Correction: lack of explicit sweep-local LineSearchDamping is NOT a unique QS setting and cannot by itself explain the divergent convergence. Underlying cause still UNRESOLVED. Other Physics settings and actual complete original Goal/Decrement block not yet side-by-side audited.
- The original source header comments say 0-4.0V/4.0-5.0V, whereas current observed result was a 0.3V smoke; must read executable original Goal in `pp2_des.cmd` to resolve the potentially stale header comment.
- Next: inspect original `pp2_des.cmd` lines 583–615 for actual executable voltage Goal and step-control; preserve both results and Common Baseline. No code changes.


## 2026-10-09 — Original transient executable Goal confirmed (smoke only)
- 작업자: 이택규. OBSERVED from user terminal `../JUSUBIN_FAST_HALF_SWB/pp2_des.cmd` lines 580–615 (actual executable block): `Transient(InitialTime=0.0, FinalTime=0.06, InitialStep=1e-5, MinStep=1e-9, MaxStep=1e-3, Increment=1.2, Goal{Name="anode", Voltage=0.3})` and inner `Coupled(Iterations=15){Poisson Electron Hole}`, followed by `Save(FilePrefix="n2_smoke_ckpt_0p3V")`.
- Therefore full 0.3 V endpoint was explicitly intended for this short syntax/mesh/physics smoke; earlier header comments describing 0–4.0 V/4.0–5.0 V are NOT the executable sweep configuration for Node 2. Previous comment/Goal discrepancy resolved.
- Original Transient smoke successfully finished 0.3 V; does not establish 3–5 V forward I–V, IQE or half+coarse equivalence to full/fine reference. QS Copy stalled at 0.019304636 V and remains an experimental numerical branch.
- Decision: preserve both existing projects and all outputs; prioritize preparing a separate, reviewed high-bias Transient branch for actual LED operation, only after source/provenance, bias plan, solver stability and half-vs-full validation gates. Do NOT modify original 0.3 V smoke or automatically launch 5 V.


## 2026-10-09 — Half 5V test directory copied; SWB recognition pending
- 작업자: 이택규 / 상태: OBSERVED (terminal), UNRESOLVED (SWB project opened)
- User running shell appears C-shell-like: earlier provided Bash `if [ ! -e ... ]; then` led to `if: Expression Syntax.` and `then/fi: Command not found.` No basis to treat those syntax errors as file copy failure.
- A standalone `cp -a JUSUBIN_FAST_HALF_SWB JUSUBIN_FAST_HALF_5V_TEST` was issued. `ls -ld JUSUBIN_FAST_HALF_5V_TEST` confirms copied folder exists. `cmp JUSUBIN_FAST_HALF_SWB/sdevice_des.cmd JUSUBIN_FAST_HALF_5V_TEST/sdevice_des.cmd` produced no output, verifying those two files are byte-identical.
- This is NOT yet verified as a SWB-opened project. SWB project recognition depends on copy of hidden `.project` metadata (described in Sentaurus Workbench User Guide, N-2017.09); check `ls -la` and `.project` in original/copy. If project metadata present, use SWB Projects browser to open or `swb /path/to/project &` for a separate view; no simulation launch.
- Preserve original smoke and QS Copy; copied test must remain separate and unmodified until SWB registration and inputs validated.


## 2026-10-09 — SWB `.project` files verified in original and 5V test copy
- 작업자: 이택규; OBSERVED in user terminal `ls -la JUSUBIN_FAST_HALF_SWB/.project JUSUBIN_FAST_HALF_5V_TEST/.project` from `myproject`.
- Both `.project` files exist, zero bytes, each mode `-rw-r--r--`, timestamp Oct 8 16:58; the 5V test is an actual copy with SDevice source previously compared identical.
- This supports SWB project marker preservation, but SWB GUI successful open, flow nodes, and project paths are NOT yet confirmed.
- Next: in existing SWB GUI locate/open `JUSUBIN_FAST_HALF_5V_TEST`, screenshot the project flow and verify independent folder before any source edits, preprocessing or Run/F7. Original smoke project remains preserved.


## 2026-10-09 — Half 5V test SDevice edit performed in copied SWB project
- 작업자: 이택규. OBSERVED from terminal in `/user/semi/semi437/tmp/myproject/JUSUBIN_FAST_HALF_5V_TEST`: user ran `cp -p sdevice_des.cmd sdevice_des_0p3V_backup.cmd`, then `sed -i` replacing `FinalTime = 0.06` with `1.0`, `Goal Voltage = 0.3` with `5.0`, and `Save FilePrefix n@node@_smoke_ckpt_0p3V` with `n@node@_5V_ckpt`.
- Follow-up `grep -nE 'FinalTime|Voltage =|FilePrefix =' sdevice_des.cmd` confirmed line 587 FinalTime=1.0, line 597 Goal Voltage=5.0, line 608 new 5V Save prefix; initial electrode Voltage=0.0 appears at lines 38 and 43.
- Code modification is OBSERVED in the user's remote copied project, NOT yet synced as full source to GitHub. Backup command executed but exact backup-byte equality not independently checked. Original `JUSUBIN_FAST_HALF_SWB` and QS Copy were not targeted.
- Numerical intent: preserve the old 5 V per time-unit voltage ramp by adjusting 0.3/0.06 to 5/1; note `Transient` time is physical simulation time and this is not a steady-state QS. Not yet validated for high-bias convergence/current/IQE. The old 0.3V smoke comment in source may remain stale.
- NEXT: in the copied SWB project select SDevice Node 2 and run Ctrl+P preprocessing only; check generated `pp2_des.cmd` for actual FinalTime=1.0, anode Goal Voltage=5.0, Save prefix and expected mesh/physics/NtSide before F7. Do NOT run 5V yet; check that copied project prep is independent from original.


## 2026-10-09 — 5V_TEST SDevice preprocess output verified
- 작업자: 이택규. OBSERVED from terminal `JUSUBIN_FAST_HALF_5V_TEST/pp2_des.cmd` grep: executable `Transient(` line 585, `FinalTime=1.0` line 587, `Goal Voltage=5.0` line 597, generated Save prefix `n2_5V_ckpt` line 608. Initial anode/cathode electrode voltages remain 0.0 at lines 38/43.
- This confirms 5V edits propagated into a generated preprocessed deck. However, this grep alone does NOT verify output Grid file, effective `NtSide=0` trap substitution, preexisting copied results safety, full physics/solver correctness, or high-bias convergence. 5V SDevice run is NOT yet confirmed launched.
- NEXT before F7: check Grid and parameter/trap substitutions in `pp2_des.cmd`, check `n1_msh.tdr` and existing n2 outputs in copied project (preserve old results if present), then decide whether to start prolonged high-bias 5V transient. If future result Save executes after failed sweep, `n2_5V_ckpt` name alone does not establish 5 V reached.


## 2026-10-09 — Copied 5V test contains old 0.3 V node2 outputs: protect before Run
- 작업자: 이택규. OBSERVED user `ls -lh` in `/user/semi/semi437/tmp/myproject/JUSUBIN_FAST_HALF_5V_TEST`: `n1_msh.tdr` 1.6M (Oct 8 18:08), `n2_des.log` 1.1M (Oct 9 01:39), `n2_des.plt` 412K (Oct 9 01:39), `n2_des.tdr` 15M (Oct 9 01:39).
- These outputs are inherited from the original 0.3V smoke folder by `cp -a`; they are NOT evidence that 5V has run. A new Node2 Run may overwrite/clear outputs. The original source 0.3V project exists separately.
- User did not include requested grep of preprocessed Grid/Parameter/Conc/RHSMin/Iterations in this message; settings not yet verified for 5V run.
- Next proposed: create a timestamped tar.gz snapshot of entire 5V_TEST directory from parent folder and confirm archive exists; then retrieve missing `pp2_des.cmd` Grid/trap/solver grep before deciding F7. Do not claim backup succeeded until terminal verifies. Preserve original smoke/QS branches.


## 2026-10-09 — 5V copied Half/Coarse transient backup and Grid/Trap preflight observed
- 작업자: 이택규; 상태: OBSERVED from user's terminal (archive integrity check pending; 5V run NOT YET observed).
- At `/user/semi/semi437/tmp/myproject`, user executed `tar -czf JUSUBIN_FAST_HALF_5V_TEST_pre5V_20261009.tar.gz JUSUBIN_FAST_HALF_5V_TEST`; `ls -lh` confirms archive 12M, timestamp Oct 9 11:25. This is an existing compressed project snapshot made *after* 5V source edits, containing copied old 0.3V outputs; not a verified successful 5V result. Archive contents/integrity have not yet been independently checked with `tar -tzf`.
- In copied project `pp2_des.cmd` grep: Grid=`n1_msh.tdr` line20; 12 displayed region-level `Conc=0` lines145–365; RHSMin=1e-3 line510; startup Coupled Iterations=500 and 100; sweep `Coupled(Iterations=15)` line600. Earlier pp2 verification showed executable Transient, FinalTime=1.0, Goal anode=5.0, Save prefix `n2_5V_ckpt`.
- Original 0.3V smoke and separate QS Copy preserved. Current blocker: archive integrity check and launching SDevice Node2 only in copied SWB; don't launch SDE or modify original. 5V high-bias numerical/physical validity, IQE, I-V, mesh/symmetry equivalence are not established. Allow initial run only as exploratory independent branch, with output/log monitoring and no runtime/accuracy promise.
- NEXT: `tar -tzf ../JUSUBIN_FAST_HALF_5V_TEST_pre5V_20261009.tar.gz > /dev/null` and `echo $status` (C-shell-compatible; 0 expected); then copied SWB Node2 SDevice Run F7 only; inspect new n2_des.log/err after startup, verify no immediate failure and logs no longer Oct 9 01:39 copied outputs.


### 2026-10-09 archive check
- 이택규 verified tar listing of JUSUBIN_FAST_HALF_5V_TEST_pre5V_20261009.tar.gz: C-shell status 0.
- 5V SDevice Node2 startup is now next; F7 launch not yet observed. Original projects preserved.


## 2026-10-09 — 5V copied project Node2 not running; old 0.3V log confirmed
- 작업자: 이택규; OBSERVED user terminal from `JUSUBIN_FAST_HALF_5V_TEST`.
- `ps -fu semi437 | grep '[s]device'` showed ONLY two old active sdevice processes: PID 69457 running `pp6_des.cmd` since Oct04, and PID 93915 running `pp12_des.cmd` since Oct06 (both 99% CPU). No `pp2_des.cmd` SDevice process present in this observed process list. A queued SWB job, if any, was not separately checked.
- `n2_des.log` mtime Oct 9 01:39:13 +0900; its tail says the *old original 0.3V smoke* completed with `Good Bye` Oct9 01:39:13, wallclock 25019.43 s and 2.61GB peak memory. This log was inherited by directory copy and is NOT a 5V result.
- Therefore no indication 5V SDevice Node2 has launched; do NOT Clean Up Node merely to start. Existing pre5V archive readable (tar listing status 0), pp2_des.cmd preprocessed 5V parameters confirmed earlier.
- NEXT: if concurrent machine/license resources are acceptable, select **only** SDevice Node2 in the SWB copied `JUSUBIN_FAST_HALF_5V_TEST` and run F7. Avoid SDE re-run. Monitor fresh `n2_des.log` timestamp and View Output; check convergence and actual attained anode voltage. CPU contention from pp6/pp12 may prolong 5V run. Do not mark 5V started/completed before evidence.


## 2026-10-09 11:33 KST — Copied Half 5V SDevice Node2 launched via SWB
- 작업자: 이택규. OBSERVED in user-supplied SWB Project Log screenshot for `/user/semi/semi437/tmp/myproject/JUSUBIN_FAST_HALF_5V_TEST`: preprocessor successfully initialized, dependency on node 1 recognized, local submit for job 2, status changed ready -> pending -> running, `11:33:14 Oct 09 2026 job '2' <sdevice> started on host ...`.
- Correct project title/path visible and scenario NtSide=0. This establishes SWB submitted/launched Node2 at the recorded instant, but DOES NOT establish process still alive, solver convergence, 5V reached, I-V or IQE. No new `n2_des.log` contents received since launch.
- Preflight had verified pp2 Transient FinalTime=1.0 Goal anode=5.0V, Grid=n1_msh.tdr, 12 displayed Conc=0, RHSMin=1e-3, inner Coupled Iterations=15, and readable 12MB pre5V archive. Existing unrelated pp6 and pp12 SDevice jobs observed on the same account immediately prior.
- NEXT: do not Clean Up Node or press F7 again. In copied test directory check `ps -fu semi437 | grep '[s]device'`, `ls -lh --full-time n2_des.log`, `tail -n 20 n2_des.log` to confirm fresh process/log and whether simulation is progressing. Avoid interrupting unrelated pp6/pp12 and original smoke/QS projects.


## 2026-10-09 — Concept-study focus: Baseline qualification and Project A Carbon implementation
- 작업자: 이택규; USER says hands-on TCAD temporarily unavailable and requests conceptual study. Existing 5V_TEST SWB Node2 launch was observed earlier, but no new log/process evidence of current progress; do NOT assume run stopped or completed.
- CONFIRMED from CMP/PROJECT_AB_PRE_RUN_AUDIT.md and JuSubin/TIMELINE.md: 5V arrival alone is NOT a publication-ready Common Baseline. Half+coarse NtSide=0 is trap-off control; final validation requires consistent NtSide=1e18 nominal damaged reference, full-vs-half mesh/geometry and convergence checks, unbiased same-current I/Vf, MQW Rrad/RSRH/RAuger, integrated sidewall SRH and IQE/injection/current-crowding, and 2D current normalization. Common baseline parent FAST_C1 usable candidate, Project A/B production still NO-GO until gates.
- Project A 1st-stage TCAD is NOT carbon implantation process simulation. Geometry defines GaN `Cedge_L/R` immediately inside preexisting 5nm Dmg_L/R region, first test upper n-GaN under MQW; SDevice implements distinct C-related deep acceptor/trap/compensation physics (nominal literature anchor C_N approx Ev+0.9eV with variable capture cross sections), donor/compensation slot, explicit GaN region boundary meshing, A-null carbon-off control. Half domain retains one physical sidewall and one center symmetry boundary, not two Cedge regions in half representation.
- Carbon ion implantation is a possible physical fabrication option BUT not decided as exact process route and requires separate depth/lateral profile, implantation damage/activation/recovery study; don't call current Stage1 model simulated implantation or proven fabrication. Hypothesis is steering current away from sidewall to reduce SRH and improve IQE; may also increase Vf/reduce injection, not demonstrated.
- NEXT while user studies: explain C incorporation vs ion implantation and electrically compensated semi-insulating GaN:C, distinguish A mechanism-screen from future SProcess/process-realistic study; no TCAD changes requested. Once TCAD accessible review actual 5V_TEST log and baseline comparator, not rerun/cancel based on conversational assumption.

## 2026-10-09 — Half+Coarse NtSide=0 5V simulation completed; publication Baseline validation pending

- OBSERVED source: user-provided terminal in `/user/semi/semi437/tmp/myproject/JUSUBIN_FAST_HALF_5V_TEST`, `tail -n 40 n2_des.log` after run. Final anode voltage `5.000E+00 V`, anode electron `2.781E-13`, hole `1.420E-11`, total current `1.448E-11` (terminal output units require current-normalization audit). `Finished, because... Curve trace finished.`, `Sentaurus Device simulation finished`, `Good Bye !` at 2026-10-09 14:29:52 KST.
- OBSERVED files written per log: `n2_5V_ckpt_des.sav`, `n2_5V_ckpt_circuit_des.sav`, `n2_des.tdr`. `wallclock=10596.76 s` (2 h 56 m 36.76 s), total CPU 30641.23 s, peak memory 2.97 GB. `ps` showed only pp6 PID 69457 and pp12 PID 93915; no active pp2 at check.
- Proven: copied **Half+Coarse NtSide=0** Transient Node2 reached 5V and terminated normally. Not proven: publication-grade/common damaged NtSide=1e18 baseline, physical I-V/current-density validity, full-vs-half equivalence, IQE/optical emission, extracted current units, or A/B improvements. Do not treat save filename alone as 5V evidence; here independently supported by final 5V terminal row + normal curve trace.
- Previous 116h extrapolated runtime and 3–7+day planning range are superseded by the **measured 10596.76 s** for this run; reason for fast runtime relative to old 0.3V smoke remains unverified. Do not infer speedup or solver equivalence without source/deck/log comparison.
- NEXT: preserve 5V outputs/checkpoints and current reference pp6/pp12 jobs; inspect `n2_des.plt` for full I-V, ensure actual postprocess unit/AreaFactor/2D symmetry normalization, compare intermediate MQW Rrad/SRH/Auger and carrier/injection with full/fine at matched bias/current; then separate nominal `NtSide=1e18` damage case after controlled preprocess/short-run gate. Project A/B production remains NO-GO pending existing audit.

## 2026-10-09 — Half+Coarse 5V_TEST output artifact and PLT schema gate (OBSERVED / partial PASS)

- 이택규 user terminal in `/user/semi/semi437/tmp/myproject/JUSUBIN_FAST_HALF_5V_TEST`: `ls -lh --full-time` confirms `n2_des.plt` 412K (mtime 14:29:52), `n2_des.tdr` 16M (14:29:53), `n2_5V_ckpt_des.sav` 3.2M (14:29:50), and `n2_5V_ckpt_circuit_des.sav` 306B (14:29:50). Artifacts correspond temporally to observed normal 5V finish at 14:29:52; contents of .tdr/.sav not independently decoded.
- `head -n 30 n2_des.plt` confirms `DF-ISE text` and 17 datasets: time, cathode/anode outer/inner voltage, quasi-Fermi, displacement current, electron/hole/total current, and charge. Full PLT data trajectory/last row NOT YET PARSED; do not confuse schema presence with verified IV physical correctness.
- `grep -ni 'AreaFactor' pp2_des.cmd pp2_des.par` returns `grep: pp2_des.par: No such file or directory`; no `AreaFactor` match printed for `pp2_des.cmd`. Missing `pp2_des.par` is a parameter-path audit item, not evidence of SDevice failure. Actual parameter reference and 2D area/current normalization still UNRESOLVED.
- NEXT (read-only): parse PLT as 17-field data records, report first/last V and current, full I–V and voltage monotonicity; inspect `Parameters` reference from `pp2_des.cmd` and actual `*.par` files before any A/cm2 normalization. Preserve outputs and other pp6/pp12 jobs.

## 2026-10-09 — Half+Coarse 5V_TEST PLT 1023-point I–V readout and Parameters path confirmed (OBSERVED)

- 작업자: 이택규. User ran read-only awk across `n2_des.plt` DF-ISE Data with 17 fields per record: `ROWS=1023`, `REMAINDER=0`, first anode OuterVoltage 0 V, last exactly 5.00000000000000E+00 V; last anode TotalCurrent (raw printed) 1.44801646079583E-11. This confirms a fully parsed 17-column series from 0 to 5V but not yet its physical current units or validity.
- Sampled voltage/raw total current pairs: (0 V, -9.34556980161972E-27), (0.503368865 V, 5.81275673304787E-15), (1.003368865 V, 6.13100514338505E-15), (1.503368865 V, 7.84214693612489E-15), (2.003368865 V, 1.31567117783539E-14), (2.503368865 V, 2.84645414227297E-14), (3.003368865 V, 3.17582117791696E-14), (3.503368865 V, 3.28516927136479E-14), (4.003368865 V, 3.50552134304176E-14), (4.503368865 V, 3.69335070901735E-13), (5V, 1.44801646079583E-11). Sample points show pronounced rise above ~4V, not evidence of confirmed LED emission or normal operating current; full 1023-point monotonicity not checked.
- `pp2_des.cmd` File block points to `Grid="n1_msh.tdr"`, `Parameters="FASTC1_pp6_des.par"`, `Plot="n2_des.tdr"`, `Current="n2_des.plt"`, `Output="n2_des.log"`. User `find . -maxdepth 1 -type f -name '*.par'` returned `./FASTC1_pp6_des.par`. Therefore absent `pp2_des.par` is explained by correct alternate parameter filename. Parameter *contents*, AreaFactor absence across all active sources, radiative coefficient and steady-state-vs-transient interpretation not yet verified.
- Source header comments claim staged 0–4 / 4–5V with multiple checkpoint saves, but previous actual executable Solve was a single 0–5V transient and log showed end Save only; comments cannot substitute for active code. Do not assert multi-stage operation from comments.
- NEXT: read-only inspect `FASTC1_pp6_des.par`, actual `pp2_des.cmd` Physics/Plot and any AreaFactor; establish semiconductor radiative coefficient/output fields, 2D width and current scaling; then evaluate MQW Rrad/SRH/Auger and terminal carrier-current consistency using `n2_des.tdr`. Do not modify working code, clean up, or rerun as part of audit. NtSide=0 endpoint success does not validate damaged NtSide=1e18 or final common baseline.

## 2026-10-09 — Half+Coarse 5V endpoint contact-current components and recombination declarations (OBSERVED / emission UNRESOLVED)

- 작업자: 이택규. User provided direct terminal outputs from `JUSUBIN_FAST_HALF_5V_TEST`: last DF-ISE PLT record `time=1.00000000000000E+00, V=5.00000000000000E+00`. Anode raw `DisplacementCurrent=3.29132361382365E-18`, `eCurrent=2.78143237811134E-13`, `hCurrent=1.42020180788235E-11`, `TotalCurrent=1.44801646079583E-11`. At final step, terminal displacement contribution is negligible relative to total; anode hole current dominates. This does NOT establish MQW hole injection or steady-state across complete device.
- Actual parameter linkage confirmed: `pp2_des.cmd` uses `Parameters="FASTC1_pp6_des.par"` and `find` locates that exact file. User `cat FASTC1_pp6_des.par` shows only `LatticeParameters`, `Thermionic Formula=1`, and GaN Mg active-species `Ionization`; **no explicit Radiative coefficient in this parameter file**. Material database / other effective settings may still supply parameters: do not infer radiative coefficient=0 from this absence.
- User `grep -niE 'AreaFactor|Radiative|SRH|Auger|Recombination|CurrentPlot' pp2_des.cmd FASTC1_pp6_des.par` shows SDevice Physics `Recombination(SRH(), Auger(), Radiative)` at pp2 lines ~78–84, and Plot datasets `SRHRecombination`, `RadiativeRecombination`, `AugerRecombination` ~398–408. No AreaFactor match in these two files. These are code/model/output declarations, **not proof that any MQW Rrad is positive, integrated, or emitted light**.
- Prior Synopsys T-2022.03 UG audit recorded in `LeeTaekGyu/TIMELINE.md` (2026-10-08; Device UG §16 pp.488–489) cautions non-GaAs radiative-coefficient default may be zero without override; need verify effective GaN/InGaN material coefficients instead of claiming emission. Material database not reviewed in this turn.
- Next: read-only inspect `pp2_des.cmd` Physics/Plot context and `n2_des.log` radiative/material parameter clues, then open final `n2_des.tdr` in SVisual and confirm fully visible `RadiativeRecombination` values inside `Clean_QW1`–`Clean_QW4`; compare SRH/Auger and carrier maps and, when validated, perform spatial integration. Current-density normalization/AreaFactor still unresolved; no code modified, no rerun.

## 2026-10-09 — 5V Half+Coarse SVisual RadiativeRecombination field visible, QW attribution pending (OBSERVED)

- 작업자: 이택규. User shared Sentaurus Visual T-2022.03 screenshot, project title `JUSUBIN_FAST_HALF_5V_TEST`, data `n2_des`, selected scalar `RadiativeRecombination` (not only an output-deck declaration). Colorbar displays max `7.483e+19 cm^-3*s^-1` and minimum `-7.512e-34 cm^-3*s^-1` (numerically ~0). Therefore the **displayed spatial field includes nonzero positive radiative recombination** at the plotted state. Note values are 3D volume-rate density and do not imply integrated photon rate or EQE.
- Spatial map shows high rate in several thin **top** layers and near-zero deep bulk. Individual colored layers are not yet labelled as Clean_QW1–Clean_QW4. Screenshot top Data Selection was `Lines/Particles`, not a visible region-isolation of each InGaN QW. Hence precise QW rate, total QW-integrated radiative recombination, meaningful LED optical emission, efficiency/IQE, material coefficient C, and carrier balance are **not yet verified**.
- Bottom status: `Elements=138194`, `Points=65513`, consistent with accelerated Half+Coarse SDE mesh provenance. The screenshot is direct evidence for field visualization, not a quantitative integration of MQWs or a comparison against reference Full/fine.
- NEXT: in SVisual, open `Regions` tab and identify/visually isolate `Clean_QW1`–`Clean_QW4` while keeping RadiativeRecombination selected; zoom near top quantum-well stack, verify region names and use Probe to obtain numerical QW values. After check, inspect SRH/Auger spatial distributions and integrated rates. Preserve current saved data/other active jobs; do not launch new run. Material radiative coefficient and 2D current normalization remain unresolved.

## 2026-10-09 — 5V_TEST four InGaN Clean_QW local RadiativeRecombination Probe measurements (OBSERVED; IQE NOT YET)

- 작업자: 이택규. User supplied four direct Sentaurus Visual Probe screenshots in `JUSUBIN_FAST_HALF_5V_TEST` / `n2_des`, with scalar `RadiativeRecombination`, explicit zone label, x/y coordinates and Magnitude (cm^-3 s^-1, unit grounded in preceding SVisual legend).
- `Clean_QW1(InGaN)`: x=0.169818746552, y=0.560459877538, z=0, `Rrad=1.836010164996e+13`.
- `Clean_QW2(InGaN)`: x=0.194326754006, y=0.556958733616, z=0, `Rrad=3.558921779790e+12`.
- `Clean_QW3(InGaN)`: x=0.22058533342, y=0.56571159342, z=0, `Rrad=8.395713573050e+14`.
- `Clean_QW4(InGaN)`: x=0.245093340874, y=0.58321731303, z=0, `Rrad=7.094266327897e+18`.
- Result: **each of four named InGaN QWs contains a positive local Rrad point**, beyond mere output declaration or plot-wide maximum. The QW4 sampled point exceeds sampled other QW values by several orders of magnitude. HOWEVER: points differ in both vertical and lateral coordinates (x/y), so local values are **NOT** region-integrated emission, per-well averages or a verified QW4 total-emission dominance. Do not treat local peak, photon escape, IQE or material radiative coefficient as validated.
- Remaining: check SRH and Auger at the *same probe coordinates*, map Rrad spatially through each QW and perform mesh/region correct integrals, confirm 2D current normalization, injection/current plausibility and half-vs-full correspondence; NtSide=0 branch only. No new solver or source changes.

## 2026-10-09 — 5V_TEST local SRH Probe in Clean_QW4 (OBSERVED; not co-located with earlier Rrad)

- 이택규 supplied SVisual Probe screenshot for `n2_des` 5V test: Zone `Clean_QW4(InGaN)`; selected field `srhRecombination`; (x,y,z)=(0.244864017914, 0.599783903626, 0); SRH = `1.681637512936e+22` cm^-3 s^-1 (field units refer to same SVisual recombination output convention).
- The previous QW4 local `RadiativeRecombination=7.094266327897e+18` was probed at (x,y,z)=(0.245093340874, 0.58321731303, 0). They are in the same named region but have **different coordinates**, especially lateral y. It is invalid to form a local loss ratio or IQE from the two values without co-locating them. The high SRH number is a measured point, not evidence of whole-QW dominance.
- NEXT: in SVisual use Probe At or coordinate entry to probe `SRHRecombination` at the exact earlier QW4 Rrad coordinates and verify zone. Then measure Auger at that same point; subsequently validate spatial integrals for IQE. Preserve outputs; no solver/source modifications.

## 2026-10-09 OBSERVED: 5V half/coarse NtSide=0 SVisual same-position QW4 Probe yields Rrad 7.103015017104e18, SRH 1.681575471039e22, Auger 1.238545872618e15, Total 1.682285896396e22 cm^-3 s^-1. Local radiative fraction around 0.0422%, SRH dominant at this single point. Device IQE and SRH cause UNRESOLVED. Need region integrated rates, material lifetime and J normalization. No new simulation.

## 2026-10-09 — Corrected measurement priority: QW3 probes confirmed, per-region integration needed (OBSERVED / SCIENTIFIC DECISION)

- Worker: 이택규. User submitted SVisual Probe screenshots in the successful `JUSUBIN_FAST_HALF_5V_TEST/n2_des` 5V result. Clean_QW3(InGaN) same location x=0.219173763524, y=0.555622585194, z=0: `RadiativeRecombination=8.333611568957e14`, `srhRecombination=5.390114530106e19`, `AugerRecombination=5.79338765299e8` cm^-3 s^-1. Other captured fields include electron density 1.385821616728e14 and hole density 4.507709343047e11 (units of densities expected cm^-3, panel exact unit not shown). Numerical point checks are local only, no physical IQE claim.
- User correctly identified that publication analysis requires **integrating the recombination rate over each entire QW**, not further collecting isolated probes. Adopt `CMP/PROJECT_AB_PRE_RUN_AUDIT.md` G5 and metric definition: integrate Rrad, SRH, Auger over each QW region, sum integrals, THEN compute recombination-based IQE. Do not average or sum local fractional IQEs. The local QW3 and QW4 probes suggest large SRH at those sampled points but are not representative of whole-well rates.
- First non-destructive operational check: SVisual Tools > Integrate (∫dr right toolbar), field RadiativeRecombination, Region/Material filter Clean_QW3 only, complete spatial domain and Start Integration. Save/report raw integral AND domain units displayed; then integrate same QW's srhRecombination and AugerRecombination and expand QW1..4. Include DmgL_QW regions as appropriate for complete active-QW physical volume and matched full/half comparisons, explicitly avoid counting Clean-only as total QW losses. Two-dimensional SVisual integration produces an area integral with native geometrical units; out-of-plane depth/2D normalization and actual physical cm unit conversion MUST be verified for absolute recombination counts; a ratio of comparably normalized integrals cancels common factors.
- Older and newer Sentaurus Visual User Guides document Field Integration GUI and `integrate_field -field ... -regions {Clean_QW3}`; current environment T-2022.03-specific GUI behavior and output units still require a user screenshot before scripting/automation is treated as validated. No TCAD source or baseline changes or new solver runs.

## 2026-10-09 — 5V SVisual Clean_QW3 Rad field integral and '+' label correction (OBSERVED / UNRESOLVED)

- Worker 이택규 supplied `Field Integration` screenshot for `JUSUBIN_FAST_HALF_5V_TEST/n2_des`: field `RadiativeRecombination`, right pane `Regions of Dimension 2` shows ONLY `Clean_QW3 (InGaN)` with `Integral = 2.657110e+02 [s^-1*um^-1]`, `Domain=5.985012e-03 [um^2]`. This is **Clean_QW3-only 2D area integral**, not full QW3 or total photon output, and NOT IQE. Left list highlights both `Clean_QW3` and `Clean_QW3+DmgL_QW3` but only Clean_QW3 appears in right output, possibly stale result until Start Integration; do not interpret highlighted items as proven integrated.
- **Correction of previous GPT claim:** `Clean_QW3+DmgL_QW3` should NOT be assumed to denote union of bulk regions or selected as sole full-well ROI. Its structure and lack of inclusion in the dimension-2 output indicate it is likely a lower-dimensional boundary/interface label. Exact T-2022.03 metadata for '+' label has not been independently inspected, so interface interpretation remains PROVISIONAL. Safest method: select standalone region `DmgL_QW3` (not '+' named item), click `Start Integration`, verify `Regions of Dimension 2: DmgL_QW3`, record its Integral/Domain, then **sum independent Clean_QW3 and DmgL_QW3** integrals for whole QW3 (or choose both standalone 2D regions and verify both appear in output). Do not double-count interface or mix old results.
- The physical measured rate is 2D area-integrated per out-of-plane unit; raw SVisual [s^-1 um^-1] is NOT absolute 3D photon rate without explicit effective thickness. Same geometric normalization cancels for recombination fraction ratios when all wells are treated consistently; continue SRH/Auger over same 2D set and four QWs before IQE.
- Source: user screenshot Oct9 and earlier GitHub `PROJECT_AB_PRE_RUN_AUDIT.md`, SVisual manual Integration Tool general region-filter procedure. No code or TCAD source modified, no new run.

## 2026-10-09 — QW3 full 2D Radiative integration obtained from separate Clean/Dmg regions (OBSERVED)

- Worker 이택규; user SVisual Field Integration screenshot of completed `JUSUBIN_FAST_HALF_5V_TEST/n2_des`, field `RadiativeRecombination`, `Regions of Dimension 2` explicitly lists **DmgL_QW3 (InGaN)**: `Integral=5.268180e-01 [s^-1*um^-1]`, `Domain=1.500002e-05 [um^2]`.
- Previously directly observed **Clean_QW3 (InGaN)**: `Integral=2.657110e+02 [s^-1*um^-1]`, `Domain=5.985012e-03 [um^2]`.
- These are separate disjoint **2D area region** integrals, so the full QW3 half-device measured raw regional sum = **266.237818 s^-1 um^-1**; total measured 2D domain area = **0.00600001202 um^2**. Arithmetic: 265.711 + 0.526818; 0.005985012 + 0.00001500002. **Derived**, not direct SVisual combined group output.
- This supersedes earlier incorrect idea that '+' item is a merged area. The `Clean_QW3+DmgL_QW3` entry should not be used as integrated 2D union without proof (likely lower-dimensional interface). Not full device IQE/absolute 3D photon rate. At NtSide=0, parametric damaged-edge traps are off, while DmgL_QW3 geometry exists.
- NEXT READ-ONLY: Integrate `srhRecombination` for standalone Clean_QW3 and DmgL_QW3 (or both as explicitly distinct 2D regions with actual Total Integral verification), then `AugerRecombination` same region scope. Keep units and voltage fixed; after all four QWs, compute recombination-based IQE from summed Rrad/SRH/Auger integrals; confirm normalization, full-vs-half equivalence and current physics before declaring baseline.
- No TCAD source edit, no new run; original files and checkpoints retained.

## 2026-10-09 — 5V half TEST DmgL_QW3 spatial SRH integral measured (OBSERVED)

- Worker 이택규 sent direct Sentaurus Visual Field Integration screenshot, Dataset=n2_des, field=srhRecombination, Regions of Dimension 2: **DmgL_QW3 (InGaN)**. Integral `1.655249e+03 [s^-1*um^-1]`, Domain `1.500002e-05 [um^2]`, Total Integral same. This is a verified **2D area-region** integral (per out-of-plane um), not a local Probe point and not combined whole-QW SRH.
- Prior independent DmgL_QW3 Radiative 2D area integral `5.268180e-01 [s^-1*um^-1]` on same region and domain. Observed DmgL segment SRH substantially exceeds Radiative; Auger integral for that area still unknown, so no exact regional radiative share or IQE claim. NtSide=0 does not eliminate generic SRH() bulk recombination; causal attribution to sidewall trap or Project A carbon NOT supported.
- Other prior independent 2D area result Clean_QW3 Radiative 265.711 [s^-1*um^-1]. Current full QW3 total Radiative Clean + DmgL = 266.237818 [s^-1*um^-1]. **Clean_QW3 SRH integral still missing**, so no total QW3 SRH or IQE.
- NEXT read-only GUI: choose `srhRecombination`, select **standalone `Clean_QW3`** (not plus-named 1D interface), press Start Integration and capture result and Domain. Then integrate AugerRecombination over both standalone Clean_QW3 and DmgL_QW3. Verify corresponding area and results before summing for QW3 radiative-recombination ratio. Preserve saved 5V_TEST outputs, no solver/code changes.

## 2026-10-09 — QW3 DmgL Auger spatial integral measured (OBSERVED)

- 이택규 supplied direct SVisual Field Integration screenshot for completed `JUSUBIN_FAST_HALF_5V_TEST/n2_des`: `AugerRecombination` `Regions of Dimension 2: DmgL_QW3 (InGaN)`; `Integral=5.774334e-02 [s^-1*um^-1]`, `Domain=1.500002e-05 [um^2]`.
- Prior directly observed same-region 2D Radiative `0.526818`, SRH `1655.249` [s^-1 um^-1] and same Domain. Therefore DmgL_QW3 has all 3 regional integrals and SRH dominates *this segment*. At `NtSide=0`, generic SRH remains active; do NOT attribute to parameterized edge traps or infer full QW/device IQE.
- The earlier request was `Clean_QW3` SRH; user instead measured DmgL_QW3 Auger, which is useful and preserved. Still missing standalone `Clean_QW3` SRH and Auger for full QW3 radiative-vs-nonradiative integration. Clean_QW3 Radiative=265.711 [s^-1 um^-1]. NEXT: switch field `srhRecombination` + select only standalone `Clean_QW3` + Start Integration, screenshot. Then `AugerRecombination` + standalone `Clean_QW3`, repeat. No code edits or rerun.

## 2026-10-09 — QW3 whole-well 2D recombination integrals and derived recombination fraction (OBSERVED + DERIVED)

- Worker: 이택규. User screenshots of Sentaurus Visual Field Integration from successful 5V `JUSUBIN_FAST_HALF_5V_TEST/n2_des`. Newly OBSERVED `Clean_QW3(InGaN)`, Region of Dimension 2: `srhRecombination Integral=5.841611e+05 [s^-1 um^-1]` and `AugerRecombination Integral=1.265704e+01 [s^-1 um^-1]`; both Domain `5.985012e-03 um^2`. Earlier standalone Clean_QW3 Rrad=265.711; DmgL_QW3 Rrad=0.526818, SRH=1655.249, Auger=0.05774334 [s^-1 um^-1], Dmg Domain=1.500002e-05 um^2.
- Independent nonoverlapping **Half-domain QW3 Clean+DmgL** 2D area integral sums [s^-1 um^-1]: Rrad=**266.237818**; SRH=**585816.349**; Auger=**12.71478334**; sum all 3=**586095.30160134**. Derived recombination-based **QW3-only, 5V, NtSide=0 ratio** = 100*266.237818/586095.30160134 = **0.0454256871%**. SRH fraction ≈99.9524049%, Auger fraction≈0.0021694054%.
- Fraction of QW3 SRH integral from Clean region = 584161.1/585816.349 ≈99.71745%; DmgL contribution ~0.28255%. This matters for Project A sidewall-loss hypothesis: high QW3 SRH is not dominated by Dmg region under NtSide=0 in this output. It does NOT diagnose causes; Clean area is also ~99.75% of total QW3 physical cross-section. Generic SRH remains active even when NtSide=0. Need verify effective SRH lifetimes, material radiative coefficients, carrier density, local recombination maps and current normalization before claiming physical LED model is valid.
- **Strict scope**: QW3 recombination-ratio from spatial integrals, NOT whole-MQW/device IQE, EQE, measured experimental light, or proof that damaged NtSide=1e18 device behaves similarly. 2D integrals are per out-of-plane micrometer per SVisual display, common thickness factors cancel in within-device ratios. Full/fine vs Half/coarse and mesh convergence still unverified.
- NEXT: integrate Rrad/SRH/Auger in standalone Clean_QW1 + DmgL_QW1, QW2, QW4; record Region Dimension 2/Domain and compute 4-QW summed IQE. In parallel physical parameter and J-normalization audit; no modifications/re-run now.

## 2026-10-09 — Physical plausibility review after very low QW3 radiative share (OBSERVED vs HYPOTHESES)

- Worker: 이택규 asks whether real LED IQE is similarly low, whether device is incorrectly configured, and whether recombination can occur at QW/barrier interfaces or mesa edge instead of QW interiors. This is an interpretation/audit response, **not a new TCAD measurement**.
- Actual 5V_TEST `NtSide=0` Half/Coarse **QW3 only** Clean+DmgL spatially integrated Rrad=266.237818, SRH=585816.349, Auger=12.71478334 s^-1 um^-1, recombination radiative ratio 0.0454256871%. Device-wide IQE and electrical injection efficiency NOT verified. Rad >0 in all four QWs locally, so physically modeled radiative recombination occurs in InGaN wells; NOT equivalent to confirmed practical LED electroluminescence.
- Of QW3 SRH, 584161.1/585816.349≈99.717% integrated over **Clean_QW3** versus DmgL_QW3≈0.283%. Crucial area context: Clean area 0.005985012/0.00600001202≈99.75%, Dmg≈0.25%; cannot infer defects strongly favor clean core or sidewall merely from integrated shares. NtSide=0 means parametric Dmg trap off, but global SRH() remains active.
- Earlier co-located QW3 Probe x=0.219173763524 y=0.555622585194 has electron density 1.385821616728e14, hole density 4.507709343047e11 cm^-3 (from user panel), a strong local n/p imbalance (single-point only); one working mechanism to investigate is weak hole injection and/or QW polarization overlap. Others: very small 5V terminal current raw 1.44801646079583e-11 with 2D unit/AreaFactor unverified, excessive effective SRH rates / lifetimes, insufficient radiative coefficient/overlap, transient vs quasistationary solver output and mesh sensitivity. Hypotheses only; no cause established.
- Actual user-supplied `pp2_des.cmd` declares `SRH()`, `Auger()`, `Radiative`, and output recombination fields. `FASTC1_pp6_des.par` showed only lattice/Thermionic/Mg active ionization and no explicit Rrad coefficient/lifetime; active SDevice material database or effective parameter paths not checked. Legacy GitHub `CMP/tcad/CURRENT/sdevice2_defect_on.cmd` is NOT source of truth for live 5V_TEST pp2 (avoid confusing).
- Physics: desirable radiative e/h recombination inside InGaN QWs; QW/barrier boundary can exhibit radiative or non-radiative recombination, but interfacial SRH requires corresponding interface traps / relevant bulk SRH near boundary; screenshots cannot attribute to interfaces. DmgL_QW3 is the existing etched mesa-sidewall strip and only one area. Published low-current density InGaN microLED study (PMCID PMC8175512) explains SRH can dominate at low injection; published Nature Communications 2023 10×10 um2 blue microLED reports EQE 3.0% at J=0.1 A/cm2 (DOI 10.1038/s41467-023-36773-w) and IEEE TED 2024 reports passivated device EQE≈25% (DOI 10.1109/TED.2024.3449829). Comparisons are EQE vs *only QW3 recombination fraction*, not apples-to-apples benchmarks.
- DECISION / PRIORITY: Do not freeze baseline, alter SRH lifetimes, or conclude failure solely from 0.0454%; FIRST inspect active pp2 physics, actual InGaN effective radiative/SRH material parameters, 2D current normalization & J(V), QW carrier distribution, and 5V final-state quasi-static consistency. Continue four-QW integrals for true recombination-based IQE, then matched-current NtSide1e18 damaged and Full/fine mesh comparisons; Project A/B production still NO-GO.

## 2026-10-09 — QW4 full Half 2D recombination integrals, Clean+DmgL (OBSERVED + DERIVED)

- Worker 이택규 submitted SVisual Field Integration screenshots from completed `JUSUBIN_FAST_HALF_5V_TEST/n2_des` 5V, NtSide=0. 2D `Clean_QW4(InGaN)` (domain 5.985012e-03 um²), values s^-1 um^-1: Radiative=3.874696e+04 (=38746.96), srh=3.561769e+07 (=35617690), Auger=1.327983e+03 (=1327.983).
- Same field, separately integrated 2D `DmgL_QW4(InGaN)` (domain 1.500002e-05 um²): Radiative=9.876800e+01 (=98.768), srh=2.264962e+05 (=226496.2), Auger=2.414354e+00 (=2.414354). Repeated DmgL Rad screenshot is duplicate, not independent new sample.
- **Derived QW4 complete Half Clean+DmgL integral sums** [s^-1 um^-1]: Rrad=**38845.728**, SRH=**35844186.2**, Auger=**1330.397354**, sum=**35884362.325354**. Recombination-based QW4-only ratio `100*38845.728/35884362.325354=0.1082525242%`. SRH fraction = 99.8880400%; Auger=0.00370746%. Comparatively prior QW3-only same type ratio 0.0454256871%; QW4 is ~2.383 times QW3's ratio, yet SRH dominates both.
- Of QW4 integrated SRH, clean 35617690/35844186.2≈99.3681%, but clean area is ~99.75% of total area; area ratio matters and no defect or sidewall cause can be inferred solely from total shares. All values are modeled 2D normalized integrals at 5V and NtSide0. QW4 ratio is **NOT** the 4-QW/device IQE, EQE, or experimental device efficiency. Physical validity still needs carrier injection, 2D current normalizations, effective radiative/SRH material parameters and mesh/reference comparison.
- NEXT: independently integrate Radiative, SRH, Auger in standalone 2D `Clean_QW1` / `DmgL_QW1` and `Clean_QW2` / `DmgL_QW2` and combine four-QW totals. No source changes, solver rerun, or cleanup. Continue physics audit (live pp2 and material database) before declaring baseline valid.

## 2026-10-09 — QW2 complete 2D Clean/DmgL radiative, SRH, Auger integrals + active physics grep (OBSERVED / DERIVED)

- Worker 이택규 shared six Sentaurus Visual T-2022.03 Field Integration screenshots from the completed `JUSUBIN_FAST_HALF_5V_TEST/n2_des` dataset at 5V, NtSide=0, Half+Coarse. Right pane confirms Regions of Dimension 2 for every selected independent region/field, and common per-region 2D Domains. Units for rate area-integrals [s^-1 um^-1].
- **Clean_QW2(InGaN)** (Domain=5.984982e-03 um²): Radiative=8.331490e+01 (=83.3149), srh=5.464576e+04 (=54645.76), Auger=1.736316e+00 (=1.736316).
- **DmgL_QW2(InGaN)** (Domain=1.499994e-05 um²): Radiative=1.672872e-01 (=0.1672872), srh=1.416049e+02 (=141.6049), Auger=3.800247e-03 (=0.003800247).
- Derived nonoverlapping **full QW2 Half-domain** sums: Rrad=**83.4821872**; SRH=**54787.3649**; Auger=**1.740116247**; All=**54872.587203447** [s^-1 um^-1], Total Area=0.00599998194 um². Derived `IQE_rec,QW2=100*Rrad/(Rrad+SRH+Auger)=0.1521382378%`; SRH share=99.8446906%, Auger share=0.00317119%. IMPORTANT: **QW2-only**, not device IQE/EQE; QW1 pending and physics unvalidated. Comparators QW3=0.0454256871%, QW4=0.1082525242%, all QW-only.
- Same user terminal ran read-only `grep -niE 'Lifetime|Tau|Radiative|SRH|Auger|DefaultParametersFromFile|AreaFactor' pp2_des.cmd FASTC1_pp6_des.par | head -n 90`: `pp2_des.cmd:68 DefaultParametersFromFile`, lines 80/82/84 `SRH()`, `Auger()`, `Radiative`; lines 398–406 desired output fields; NO explicit lifetime/Tau/Radiative coefficient/AreaFactor matched in these two files. This proves model declarations and default-parameter flag but **NOT** the numerical effective lifetime/radiative coefficients; material DB and log remain to be checked. No right to conclude unphysical defaults or that Radiative coefficient is zero without material model verification.
- Next: run QW1 six standalone 2D region integrations (Clean_QW1 and DmgL_QW1, each Radiative/srh/Auger); sum four QW integrals to compute recombination-based full MQW fraction. In parallel inspect actual effective SDevice material SRH/radiative coefficients and 2D terminal J/AreaFactor; do not modify source or rerun, Common Baseline still not frozen, A/B NO-GO.

## 2026-10-09 — Four MQW 5V half-device area-integrated recombination ratios completed (OBSERVED + DERIVED)

- Worker: 이택규. Six direct SVisual `n2_des` Field Integration screenshots completed Clean_QW1 and DmgL_QW1 2D regions at 5V on `JUSUBIN_FAST_HALF_5V_TEST` NtSide=0 Half+Coarse. Clean_QW1, domain=5.985012e-3 um²: Radiative=8.579041e2, srh=7.765839e4, Auger=2.525448e2 [s^-1 um^-1]. DmgL_QW1, domain=1.500002e-5 um²: Radiative=1.946374e1, srh=4.966036e2, Auger=2.309115e0 [s^-1 um^-1]. All six corresponding fields and 2D region names verified from screenshots.
- Derived QW1 complete Half-domain Clean+DmgL: Rrad=877.36784; SRH=78154.9936; Auger=254.853915; Total=79287.215355 [s^-1 um^-1], recombination-based well radiative fraction 1.1065691185%.
- Prior QW2 totals: Rrad 83.4821872, SRH 54787.3649, Auger 1.740116247, well fraction 0.1521382378%; QW3 totals Rrad 266.237818, SRH 585816.349, Auger 12.71478334, well fraction 0.0454256871%; QW4 totals Rrad 38845.728, SRH 35844186.2, Auger 1330.397354, well fraction 0.1082525242%. All original user SVisual screenshots already separately logged.
- **NEW derived four-QW total** (independent Clean and DmgL 2D area integral sums in same units s^-1 um^-1): Rrad=40072.8158452; SRH=36562944.9075; Auger=1599.706168587; total three-rate recombination=36604617.4295138. **MQW recombination-based radiative share = 100*Rrad/Total=0.1094747566%**; SRH share=99.8861550%; Auger share=0.00437023%. QW4 contributed 96.9378547% of measured integrated MQW Rrad. The single-well 1.10657% QW1 ratio must NOT be averaged with other well ratios to get this total.
- **Scope/limitations**: This is only the 4-InGaN-QW recombination-based ratio at one simulated 5V step in the Half+Coarse NtSide=0 2D deck; it is NOT experimental LED IQE/EQE nor complete optical output, injection efficiency, or proof of sound reference physics. SVisual reports 2D integration [s^-1 um^-1], so true absolute total requires depth/current-area normalization. Presence of `DefaultParametersFromFile`, `SRH()`, `Auger()`, `Radiative` in pp2 does NOT establish numerical lifetimes or radiative coefficients. Existing reported endpoint current 1.44801646079583e-11 in n2_des.plt requires dimension/unit validation. High SRH under NtSide=0 and QW4 dominance require material model, hole injection/polarization, steady-state and current normalization audit BEFORE baseline freeze or A/B operation. No 5V data or source modified, no rerun.

## 2026-10-09 — Paper provenance cross-check and MaterialDB load log (OBSERVED / QUALIFIED)

- 이택규 asked whether dimensions and QW stack are all paper-based and supplied fresh read-only `grep -niE 'Radiative|SRH|Auger|Lifetime|Tau|material|parameter|AreaFactor' n2_des.log | head -n 100` for `JUSUBIN_FAST_HALF_5V_TEST`.
- Repository `CMP/COMMON_BASELINE.md` documents a **literature-based representative hybrid TCAD model, not JBD exact pixel/mesa replica**. Documented nominal full geometry: 2D Cartesian planar, mesa width 4.0 um **modeling choice**, computational domain 5 um, numerically defined 0.3um n-base and 0.1um nitride, each sidewall Dmg width 5nm modeled from Wu; n-GaN 4um, p-GaN 120nm, p-Al0.15Ga0.85N EBL 26nm, four In0.15Ga0.85N QWs each 3nm and five GaN barriers each 22nm from Kou 2019. It does **not** claim all settings direct from same publication. The current 5V_TEST Half+Coarse geometry/source was NOT freshly inspected here; do not equate stated nominal to exact current coordinate boundaries without comparing live pp1_dvs.cmd or n1_msh.tdr.
- Primary sources externally confirmed: Kou et al., `Impact of the surface recombination on InGaN/GaN-based blue micro-light emitting diodes`, Optics Express 2019 DOI 10.1364/OE.27.00A643 documents ~445nm emission, four-period In0.15Ga0.85N/GaN with QW 3nm/barrier 22nm, 4um nGaN, 26nm p-Al0.15 EBL, 120nm pGaN; full original paper also includes a 20nm highly doped pGaN contact cap beyond documented baseline vertical stack—verify if full deck implements this before saying exact Kou copy. Wu et al. `Physical mechanisms on the size-effect in GaN-based Micro-LEDs`, Micro and Nanostructures 2023 DOI 10.1016/j.micrna.2023.207542 sets acceptor-like sidewall traps in 5nm damaged strip; Wu's own epitaxy differs (In fraction 0.08, barrier 8nm, nGaN 3.9um), so our baseline intentionally does NOT mix that epi. Chen et al. 2024 DOI 10.1021/acsaelm.4c01540 has an experimental 4x4um mesa, supporting size relevance, but does not establish that JBD's mesa is 4um. JBD official 0.13inch 640x480 documentation explicitly has pixel pitch 4um, **not mesa width** (https://www.jb-display.com/product_des/3.html).
- User `n2_des.log` grep actually showed 338 With SRH-Recombination, 345 With Auger, 346 With Radiative and 417 With default parameters from file; `DefaultParametersFromFile: material GaN: .../MaterialDB/GaN.par` around 804 and `InGaN: .../MaterialDB/InGaN.par` around 951 (also Silicon, InN). Thus material files **were opened/parsed**. No effective numeric SRH lifetime or Radiative/Auger coefficients were established by this grep. `Use Si parameters` at log ~336 requires context; cannot conclude InGaN uses Si because the log separately reads GaN/InGaN material DB. Potential library parameter fallback/interpolation needs direct material file and log context inspection.
- Important physical caveat: numerical trap NtSide=1e18, Et=Ev+0.75 eV and capture sigma 1e-15 cm² were calibration/modeling assumptions in COMMON_BASELINE, NOT direct measured JBD or Wu parameters. Same goes for p active concentration ~3e17 approximations and barrier background doping. 5V Half/Coarse model's MQW integrated recombination radiative share ~0.10947% is observed/derived but low; geometry being literature-motivated does NOT validate material coefficients, current injection, or IQE.
- NEXT read-only terminal gate: inspect `sed -n '264,355p' n2_des.log` around default/Use Si context; read exact material database `InGaN.par`, `GaN.par`, `InN.par` SRH/Radiative/Auger sections and *effective parameter interpolation* or material overrides; inspect live `pp1_dvs.cmd` SDE geometry against literature documented nominal; leave solver/source and baseline unchanged.

## 2026-10-09 — CRITICAL OBSERVED InGaN MaterialDB warning: GaAs-derived recombination parameters require calibration

- 작업자 이택규 provided direct terminal `sed -n '855,925p' /user/tools/synopsys/sentaurus/T-2022.03/tcad/current/lib/sdevice/MaterialDB/InGaN.par` for actual Sentaurus T-2022.03 environment. **Direct vendor material file warning** immediately before Scharfetter SRH / Auger / Radiative sections: `Parameters for the recombination models below were taken from GaAs and require calibration for accurate simulations`.
- The InGaN.par values documented in actual file: `Scharfetter taumin=0,0 [s]`; `taumax=1.0e-9,1.0e-9 [s]`; `Nref=1.0e16,1.0e16 cm^-3`; `gamma=1,1`; `Talpha=Tcoeff=0`; `Etrap=0`. `Auger A=1.0e-30,1.0e-30 cm^6/s`, `B=C=H=0`; `RadiativeRecombination C=2.0e-10 cm^3/s`. The radiative coefficient symbol in par is C (commonly referred to as B in LED ABC notation).
- This is ACTUAL MATERIAL FILE evidence, **not yet complete proof of effective per-In0.15Ga0.85N parameters at the active QWs** (material mixing/overrides and file-precedence audit pending). `n2_des.log` previously observed `DefaultParametersFromFile` for InGaN.par, and SRH/Rad/Auger enabled, without field/doping/temperature-dependent lifetimes. Never automatically infer effective SRH lifetime everywhere equals 1ns without inspecting enabled model and resolved coefficients.
- SCIENTIFIC STATUS: Existing 5V Half+Coarse NtSide=0 recombination-only 4-QW ratio=0.1094747566% with SRH 99.886155%. The GaAs-derived uncalibrated InGaN recombination parameters make physical validity an **explicit calibration blocker**, not proof of a geometrically incorrect Mesa/MQW or sole proven cause of low efficiency. NtSide=0 removes parameterized edge traps, but global SRH() persists. Deep-electrical injection/J normalization, polarization, band profiles, material mixing may also matter.
- DECISION / NEXT: preserve baseline and measured simulation outputs (do not silently tune lifetime to increase efficiency); first verify active log/model parameter precedence `sed -n '945,970p' n2_des.log` and `sed -n '270,310p' n2_des.log`, determine proper In0.15Ga0.85N interpolated/overridden Rrad/SRH/Auger coefficients, verify 2D current injection. Then establish literature-backed parameter calibration and sensitivity with unchanged geometry and documented alternate physics branch only after team approval. No TCAD source edited or rerun in this check.

## 2026-10-09 — Literature cross-check & Baseline rerun GO/NO-GO after 5V_TEST low MQW efficiency (REVIEWED, not new simulation)

- Worker 이택규 supplied actual n2_des.log sections. Observed DefaultParametersFromFile loads T-2022.03 MaterialDB/InGaN.par and InN.par, and ModelParameters FASTC1_pp6_des.par, Grid n1_msh.tdr, Current n2_des.plt; log says no separate Lifetime file. This does NOT mean SRH is off or there is no lifetime: active MaterialDB Scharfetter section provides it. The global default block 'Use Si parameters' / 'Without incomplete ionization' cannot be assigned to active InGaN wells or Mg settings without region context. No override coefficients or final mole-fraction interpolation verified yet.
- **Peer-reviewed basis**: Kou et al. Optics Express 2019 DOI 10.1364/OE.27.00A643 uses Auger 1e-30 cm6/s, SRH numerical lifetime 1e-7 (paper displays unit s^-1, which is inconsistent with lifetime and must be flagged as a likely notation error, not ignored); Baek et al. Nature Communications 2023 DOI 10.1038/s41467-023-36773-w simulation uses SRH 100ns, Radiative 1e-10 cm3/s, Auger 1e-31 cm6/s, with a DIFFERENT 6-QW epitaxy and fitted polarization/interface assumptions. Low-current SRH dominance also discussed in Nanoscale Research Letters 2021 https://pmc.ncbi.nlm.nih.gov/articles/PMC8175512/. None uniquely fixes our model values without calibration.
- **Existing vendor file**: InGaN.par explicitly warns GaAs-derived SRH/Auger/Radiative parameters require calibration; Scharfetter taumax 1e-9 s; Rrad C=2e-10; Auger A=1e-30. File values are not yet proven to be final effective xIn=0.15 parameters. Relative to published 100ns example the file taumax is 100 times shorter, potentially explaining large SRH but not a proved sole root cause.
- Existing 5V NtSide0 Half+Coarse integrated 4 QWs Clean+DmgL: Rrad 40072.8158452, SRH 36562944.9075, Auger 1599.706168587 [s^-1 um^-1], fraction 0.1094747566%. Source no user code changes. QW4 ~96.94% of Rrad integral. 2D PLT terminal current raw =1.44801646079583e-11, dimension and AreaFactor still unresolved. From 2D QW3 area 0.00600001202um2 and QW thickness 0.003um, inferred Half width approximately 2um: **CONDITIONAL** on no scaling and A/um terminal current, J_5V ≈ 1.448e-11 / 2 × 1e8 ≈ 7.24e-4 A/cm2, much less than literature 0.1 A/cm2 low-current example; this is NOT verified operating J.
- **Verdict**: No evidence the nominal four-QW Kou-based geometry itself must be rebuilt; no validation of a publishable absolute IQE/optical LED baseline. Need to resolve active material parameters, low current density, carrier injection/polarization, steady-state validity and Half-vs-Full reference. Current IQE issue **must be addressed or clearly bounded** before using baseline for credible Project A/B SRH/IQE improvement conclusions. Causality not established. No new long run now; original finished files protected.
- **Stage plan** (proposal only): (1) read-only pp2/log/material model precedence and QW In mole interpolation, 2D J and equivalent 2D Half area, carrier/hole density and interface traps; (2) literature-supported calibrated parameter *separate branch* including tau sensitivity 1ns/10ns/100ns as exploratory, not automatic performance tuning; compare at same J and keep nominal sidewall Trap; (3) Short NtSide0 QS/steady + checkpoint pilot, electrical/optical checks; (4) NtSide1e18 matched-current sidewall contrast; (5) Mesh convergence and Full-vs-Half, 4/10/20um and Nt sensitivity for paper; (6) only then freeze revised physical Baseline, Project A/B null-control/pilot and broader DOE. Must not silently alter original source.

## 2026-10-09 — Live pp2_des.cmd partial physics grep: region incomplete-ionization + traps, BE transient (OBSERVED)

- Worker 이택규 sent live read-only terminal output from `JUSUBIN_FAST_HALF_5V_TEST`. `sed -n '55,110p' pp2_des.cmd` confirms `Fermi`, `Thermionic`, `Piezoelectric_Polarization(strain)`, `DefaultParametersFromFile`, `EffectiveIntrinsicDensity(NoBandgapNarrowing)`, `Recombination(SRH(),Auger(),Radiative)`, Masetti/CaugheyThomas/Lombardi mobility, `Aniso`.
- `grep -niE 'IncompleteIonization|MoleFraction|Piezoelectric|Traps|AreaFactor|Quasistationary|Transient' pp2_des.cmd FASTC1_pp6_des.par` finds **IncompleteIonization on pp2 lines 128 and 137**, many **Traps declarations lines 141–361**, `xMolefraction/yMolefraction` plot fields lines 486/488, `Transient=BE` line 515 and `Transient(` line 585. **No visible AreaFactor or Quasistationary in the two scanned files.**
- Interpret conservatively: previous global-default `Without incomplete ionization` log entry does not prove region-specific Mg ionization disabled; need inspect actual Physics scope lines 115–170 and region parameter settings. The presence of Trap statements even for `NtSide=0` does not prove finite active traps; inspect real `Conc`, trap types, region names and possible `0` concentration in actual pp2. `Transient=BE` confirms time-dependent solver, so having reached 5 V and produced normal termination is NOT proof of steady DC equilibrium; compare same-bias QS/hold only after confirming physics and numerical convergence. xMolefraction plot declaration is NOT evidence the actual alloy composition assignment has been checked; verify SDE mesh/material.
- Existing InGaN.par is GaAs-derived and warns lifetime/Rad/Auger need calibration; actual QW effective alloy values, 2D current normalization and SRH model remain unverified. Existing 4-QW recombination share 0.1094747566% cannot be used as validated experimental IQE/EQE. No source edits or rerun in this turn.
- NEXT csh-safe read-only: `sed -n '112,175p' pp2_des.cmd` to confirm ionization and first sidewall trap region/Conc and `sed -n '505,615p' pp2_des.cmd` to confirm bias ramp, final time/goal, BE step and possible hold. If Trap conc is zero in n2 confirm explicitly; do not infer solely from label `NtSide=0`. Preserve completed 5V outputs/full references.

## 2026-10-09 — SWB Create Parameter File dialog and silicon-vs-GaN misconception; controlled baseline calibration plan (OBSERVED + REVIEWED)

- Worker 이택규 screenshot: SWB title shows **/user/semi/semi437/tmp/myproject/JUSUBIN_FAST_HALF_SWB** (the *original branch*, NOT already-completed `JUSUBIN_FAST_HALF_5V_TEST`). Dialog `Create Parameter File`: **`Parameter file sdevice.par does not exist`**, radio choices `Silicon` default selected, `Choose Materials`, `Create Empty File`; scenario `NtSide=0`, SDE→SDEVICE.
- This is an **input-generation dialog** not an SDevice error or proof the existing 5V simulation used Silicon physics. Actual completed 5V_TEST n2_des.log lists `ModelParameters file: FASTC1_pp6_des.par`, `DefaultParametersFromFile` loading GaN/InGaN/InN MaterialDB, and a working 5V curve trace; that branch's `pp2_des.cmd` has region-specific incomplete ionization and `NtSide=0` ALL 12 sidewall `Conc=0` entries preprocessed (already earlier recorded in LIVE_STATE JSON). Do not confuse same old SWB input-file workflow with 5V_TEST source.
- Synopsys SWB User Guide (publicly accessible N-2017.09 pages 65–68, https://studylib.net/doc/28266667/swb-ug) documents `Tool > Edit Input > Parameter` then `Choose Materials` and selection, copies chosen release MaterialDB files into project and includes `Material="GaN" { #includeext ... }` etc in sdevice.par; Silicon default merely generates Silicon material file; `Create Empty File` possible. Tool properties can use common `sdevice.par` or per-tool .par. Sentaurus Device default physical parameters have builtin/material DB/custom parameter file precedence; blindly generating/using a new sdevice.par can overwrite working FASTC1_pp6_des.par customization (e.g., lattice/polarization/thermionic and Magnesium ionization), and merely copying the uncalibrated GaAs-derived InGaN.par does NOT improve recombination IQE.
- Intended mesh materials in Common Baseline: GaN, InGaN, AlGaN, Nitride (Si3N4); InN relevant as InGaN constituent and file-loader but not necessarily an explicitly meshed domain. Confirm exact mesh material names before choosing in a NEW clone. Danger: picking only GaN does not set all InGaN/AlGaN regions to GaN; material assignment is in SDE/TDR.
- **Immediate safe recommendation**: Cancel current parameter creation in original JUSUBIN_FAST_HALF_SWB, do NOT hit OK with Silicon or generate any .par there, do NOT rerun there yet. Clone known 5V_TEST to separate calibration sandbox after backing up existing source and results, audit `File{Parameters}` of active sdevice source and actual pp2_des.par/FASTC1_pp6_des.par before integrating a region/material-specific calibration par.
- As of 2026-10-08 JuSubin timeline (documented, not necessarily new actions today): Half+coarse mesh 138,194 elements/65,513 points versus Full 290,814; half+coarse equivalence to Full unverified; Mg/n-GaN doping-profile physical validation not complete; QS 0.3V pilot proposed; later LeeTaekGyu Oct9 run of QS Copy failed at **0.019304636 V** with Newton 15 iterations then MinStep; physical cause unresolved. Additional sidewall trap-ON NtSide=1e18 in accelerated Half branch unverified. C2 save/load reference gating remains separate.
- New blocker classification: P0 preserve original proven 5V_TEST source and metadata, establish exact active materials and .par custom overrides; P1 check doping/currents/2D AreaFactor and material B/SRH lifetime, NtSide0 region trap status; P2 conditional calibration branch and short smoke/QS/Transient checks; P3 NtSide1e18 at matched J; P4 Half+Coarse vs Full/mesh and no-project modification without explicit approval. Issue #7 append only.

## 2026-10-09 — 5V_TEST SDE p-GaN, EBL and n-GaN doping region placement inspected (OBSERVED / VALUES PENDING)

- Worker 이택규 directly supplied read-only `sed -n '501,615p' /user/semi/semi437/tmp/myproject/JUSUBIN_FAST_HALF_5V_TEST/pp1_dvs.cmd`. Actual SDE declarations:
  - `CP_pGaN_Mg`: `pMagnesiumActiveConcentration` assigned variable `N_Mg_p`, placed in `DmgL_pGaN` and `Clean_pGaN`.
  - `CP_EBLp`: `PDopantActiveConcentration` assigned `N_A_EBL`, placed in `DmgL_EBL` and `Clean_EBL`. Explicit code comment calls it an effective active acceptor approximation **deliberately separate from GaN Mg incomplete-ionization calibration**.
  - `CP_EBLx`: `xMoleFraction` assigned `x_Al_EBL`, placed in `DmgL_EBL` and `Clean_EBL`.
  - `CP_nGaN`: `NDopantActiveConcentration` assigned `N_D_n`, placed in `DmgL_nGaN`, `Clean_nGaN`, and `nGaN_base`.
- These observations support correct intended doping **species/region assignment in SDE code**, NOT actual numeric concentrations or actual meshed profiles/free carrier density. The current excerpt does not contain the values of `N_Mg_p`, `N_A_EBL`, `N_D_n`, `x_Al_EBL`, and does not cover QW/Barrier background doping or mole fraction sections below line 615. Cannot declare the entire doping validation gate passed.
- Previous live `pp2_des.cmd` shows `IncompleteIonization` only in `Clean_pGaN` / `DmgL_pGaN`, and all 12 DmgL sidewall traps `Conc=0` in NtSide=0. This now gives a consistent intended separation of GaN Mg and generic effective EBL p-doping, but material-specific activation and numerical ionized density still require validation.
- NEXT read-only: inspect actual parameter constant definitions with `grep -nE 'N_Mg_p|N_A_EBL|N_D_n|x_Al_EBL' /user/semi/semi437/tmp/myproject/JUSUBIN_FAST_HALF_5V_TEST/pp1_dvs.cmd | head -n 40`; if numeric definitions split across lines, `sed -n '95,145p' .../pp1_dvs.cmd`. Then inspect SVisual `n1_msh.tdr` Mg/n dopant and EBL Al fraction spatial profiles, compare with specified Kou-based baseline. No edits or rerun.

## 2026-10-09 — Active 5V_TEST SDE numeric doping constants observed (NOT an error conclusion)

- 이택규 ran `grep -nE -C 3 'N_Mg_p|N_A_EBL|N_D_n|x_Al_EBL' .../JUSUBIN_FAST_HALF_5V_TEST/pp1_dvs.cmd | head -n 100`. Live SDE shows `x_In=0.15` at line 100, `x_Al_EBL=0.15` at line 102, `N_Mg_p=9.59e18 cm^-3` at line 119, `N_A_EBL=3e17` at 121, `N_D_n=5e18` at 123, `N_D_bar=1e15` at 125. Prior lines 501-615 show these variables assigned to intended pGaN, EBL, nGaN/base regions.
- **Critical semantic distinction**: `CMP/COMMON_BASELINE.md` documents `p-GaN effective active acceptor≈3e17 cm^-3`, while SDE assigns **raw `pMagnesiumActiveConcentration`=9.59e18 cm^-3**, with specific GaN `IncompleteIonization` and E0=0.2eV etc in SDevice. This is NOT automatically an error: Mg dopant density ≠ actual ionized Mg acceptor concentration, hole density, or effective active acceptor density. But the intended correspondence to documented 3e17 target is NOT YET CALIBRATED/VERIFIED; do not call 9.59e18 physically valid just from ionization declaration. Very high Mg input may present compensation/solubility concerns needing later literature physical validation.
- `N_A_EBL=3e17, N_D_n=5e18, N_D_bar=1e15, x_In=0.15, x_Al_EBL=0.15` match nominal documented model values (subject to actual SDE material/profile assignment). No code or simulation errors in this grep, no need to rerun now.
- JuSubin TIMELINE earlier records a Half+Coarse `DopingConcentration` SVisual screenshot color scale near -9.59e18 to +5e18, suggestive of signed *input/net dopant profile* representation but no pointwise verified ionized Mg/free-hole density or across-layer cutline. Do not equate `DopingConcentration` with p or ionized Mg.
- NEXT read-only, csh-safe: `sed -n '105,128p' /user/semi/semi437/tmp/myproject/JUSUBIN_FAST_HALF_5V_TEST/pp1_dvs.cmd` (inspect inline comments on rationale for 9.59e18); then probe existing n2_des.tdr for `pMagnesiumMinusConcentration`, `hDensity`, `DopingConcentration` in central Clean_pGaN away from contacts and verify 3e17 target only if this is the intended metric. Later calibration/low-current analysis separately. Preserve all sources/data; no new run.

## 2026-10-09 — SDE Mg calibration rationale from actual 5V_TEST comment (OBSERVED COMMENT, NOT MEASURED hDensity)

- 이택규 read `sed -n '105,128p' /user/semi/semi437/tmp/myproject/JUSUBIN_FAST_HALF_5V_TEST/pp1_dvs.cmd`. Source comment says: `Mg concentration calibrated previously in this project so that hDensity ~ 3e17 cm^-3 at 300 K with incomplete ionization.` Defined Mg input `N_Mg_p=9.59e18 cm^-3`; EBL effective active acceptor `N_A_EBL=3e17`; n-GaN donor `N_D_n=5e18`; barrier background `N_D_bar=1e15`.
- Distinguish **commented historical calibration intention** from actual reproducible `hDensity`/ionized Mg values: no p-GaN carrier-density probe or calibration condition/equilibrium state was supplied. The comment does NOT prove the current 5 V transient p-GaN `hDensity=3e17`, especially near interfaces/bias. Mg raw input 9.59e18 need NOT be changed to 3e17; do not modify existing .par or do an unnecessary SDE rerun.
- Next action: open preserved `n2_des.tdr` in SVisual, inspect `hDensity` as a 2D field in `Clean_pGaN` at a representative bulk point away from junction/contacts, record coordinates/units/value and bias (5 V). Where available also inspect `pMagnesiumMinusConcentration` (ionized Mg) from same data; check initial 0 V/equilibrium TDR or original calibration artifact before claiming 300 K zero-bias target 3e17 truly reproduced. Do not equate pMagnesiumActiveConcentration or DopingConcentration with free hole density.
- 12/12 NtSide0 sidewall traps verified zero and SDE Mg/EBL/n donor source placements checked earlier. Remaining: effective Mg/holes, donor actual map, 2D J normalization, InGaN SRH calibration and Full/Half comparison. No new run.
