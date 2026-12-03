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

## 2026-12-04 Project B follow-up final mechanism extraction (PROPOSED / school unrun)
- User asks fast extraction of remaining quantities. Reopened uploaded prior ZIP and successful script; exact manifest validated locally (10 nodes,20 TDRs), created downloadable CMP_B_J40_final_extract.py, Python compile and Tcl completeness checked. Reuses previous server manifest and validates 240 area keys. New scratch only, no solver run or source edits.
- Extract eDensity/Auger/eCurrentDensity-X/Y/hCurrentDensity-X per 12 QW regions for all 20 snapshots; 120 J40 rows. Auger normalized by current before logJ interpolation; densities/current means direct logJ. Cutline CSV export all available fields: vertical center, two assumed D5 interfaces and near-clean offsets, per-QW near-clean lateral current line, candidate p-side x=.119 for electron leakage. 14 profiles per snapshot, max280; coordinate assumptions and local SVisual cutline syntax not yet verified. Source/PAR/mesh identity and selected geometry/model excerpts captured for audit, not proof of mesh convergence. Profiles raw endpoints only, do not mix unequal spatial grids. Missing fields/cuts explicit, partial ZIP preserved. Do not interpret near-interface line integral as exact boundary flux without geometry/unit validation.
- NEXT user uploads script to /users/student/team3 and runs python3 /users/student/team3/CMP_B_J40_final_extract.py; upload generated CMP_B_FINAL_J40.zip even if PARTIAL. Worker unconfirmed/common only.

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

## 2026-12-04 Project B SVisual integration smoke test 2 (OBSERVED / FIX PROPOSED)
- Actual T-2022.03 `help integrate_field` supports -plot, -geom, -field, -regions/-materials, -returndomain; does NOT advertise -dataset. All four integrations failed `reference resolving failed [geom]` after load_file only. No numerical values extracted. This is postprocessing context resolution, not a new SDevice failure.
- Proposed minimal fix: create_plot -name IQE_Test -dataset $d, then integrate_field -plot IQE_Test -geom $d -field $f -regions $q; also report -returndomain output. Validate against archived n6 Rrad 9.770910e15 s^-1 um^-1 and QW domain ~0.12 um2 before full batch. No source or simulation changes; fix untested on school server. Current worker unconfirmed.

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

## 2026-11-23 JuSubin Project B progress-PPT next-step slide updated for IQE evaluation (USER REQUEST / PPTX OBSERVED)
- User explicitly requested inserting Project B IQE-as-key-performance-metric follow-up into **last Project B next-research slide** of the most recent 18-slide merged deck; no new slide needed. Local artifact created and rendered: `CMP_AB_통합_중간발표_ProjectB_IQE연구계획추가_18장.pptx` SHA256 `473dce3e1c1960525ce19f3e8faa0b322e21c5a706c3968c54539d2ec45db8cd`. PPTX is NOT stored on GitHub.
- Final slide 18 (Project B 9, "다음 연구 계획") **revised in-place**: (01) validate TDR bias, AreaFactor, IQE definition, nonduplicated trap-inclusive net loss; (02) **prioritize IQE vs Current Density for QB6/7/7.5/historical QB8**, with same-J reference at J=1/10/100 A/cm² (matching Project A's nominal selection, only after normalization verified); (03) same-J Radiative/SRH/Auger/Trap and QW-resolved carrier transport analyses.
- Clear caveat retained: existing Radiative + eGap integral alone cannot establish IQE; historical QB8 is a separate project requiring effective comparability audit; current reported eGap minimum at QB7 is NOT confirmed IQE optimum.
- Maintained original 18-slide order/count, did not edit TCAD source/runs or previous 17 slides. Exported/raster-verified final slide for layout and readability. Earlier 18-slide deck preserved unchanged.
- NEXT study priority: ascertain whether a consistent IQE can be calculated from available PLT/TDR outputs, aligning Project A/B metric definitions and 2D current normalization. If insufficient, consider minimal additional output/re-run only as needed.

## 2026-11-23 JuSubin integrated final-presentation draft from Project A upload and Project B archives (USER SOURCE / PRESENTATION DERIVED; NO NEW SCHOOL SIMULATION)
- User uploaded `Project_A_주간진척_1120_연구실양식.pptx` (8 slides; provenance is team member's supplied PPT, not independent TCAD log/PP verification). Project A *source-reported* common Wu 10um damaged ON baseline IQE 0.121 at 1A/cm2, 0.351 at 10A/cm2; trap OFF reference IQE 0.247 and 0.456. 10nm? No: lateral damage width 5nm per side.
- Project A slide 6 same-mesh controls at current density 1/10/100 A/cm2: C-free 0.130/0.352/0.575 vs C 50/100nm 0.138/0.354/0.574; differences +0.008/+0.002/-0.001 absolute IQE. Large C 400/400nm IQE=0.053 at 1 A/cm2 and 0.241 at 10 A/cm2 in supplied slide 4; slide5 reported sidewall trap loss 0.429->0.266 but added C-region trap loss 0.413 (the 400/400 case). C-edge size also varies local Si removal, so cannot isolate carbon from donor removal without matched Si-off C-free control.
- Project B previously archived 4-condition current at 5V, full-4QW Radiative and 8 damaged-QW eGap. Historical Wu QB8 is separate project and TDR saved 5V bias / physics/mesh/AreaFactor equivalence unverified. QB7 vs Wu QB8 exploratory current -3.11%, full-QW Rad -0.40%, damaged-QW eGap -19.43%; QB7.5 Rad +6.41% with current +9.06%. Not validated IQE/EQE or a combined A+B treatment.
- Created **local-only** (NOT GitHub-uploaded) 18-slide combined presentation `CMP_AB_통합_최종발표_초안.pptx` with source-style orange title/teal stripe, original Project A SDE CEdge screenshot and result objects, Project B charts, new baseline parameter slide, cross-project comparison and cautious final conclusion. PPTX roundtrip/raster render/slide overflow test passed. No school source or TCAD code edited.
- Current slide 3 **does not have actual clean Wu10um D5 SDE image** (not present in uploaded slides); has explicit insertion placeholder rather than mislabeling CEdge screenshot. ProjectB full 0-5V IV raw curves cannot be reconstructed from currently accessible source; left IV plot therefore only verified 5V points. These are presentation asset blockers, not simulation-result claims.
- NEXT for production ready: user supplies original common Baseline SDE/SVisual capture and preferably four ProjectB raw IV CSV; replace placeholder and 5V-only chart; validate A IQE provenance, and B same-bias/model comparability before final unqualified claims. Never add A and B improvements into one IQE because joint A+B run is absent and reported metrics differ.

## 2026-11-22 JuSubin all three Project B data categories available (QC / presentation next)
1. All four QB TrapON damaged QW `eGapStatesRecombination` integrals complete [s^-1 um^-1]: QB6 3.685298e13; QB7 3.342200e13; QB7.5 3.769752e13; Wu historical QB8 4.148388e13. Relative to QB8: -11.16313%, -19.43377%, -9.12730%. Full 8-region totals in `CMP/results/PROJECTB_QB_EGAP_TRAPON_4CASE_SUMMARY_20261122.csv`.
2. Existing four-condition IV 5V data and 4QW full-area RadiativeRecombination totals also stored; prepare comparison charts and presentation with precise labels, caveat that QB7 lowest eGapStates does NOT mean lowest net nonradiative/IQE, QB7.5 highest radiative at fixed bias does NOT mean best efficiency.
3. Main unresolved gate: verify `n6_des`, `n100_des`, `n114_des` SVisual TDR snapshots actually 5V, historical Wu 8nm `n6_des` belongs separate project, and contacts/AreaFactor/physics/traps/mesh/solver normalization. 5V I-V CSV rows do not prove TDR snapshot voltage. No new school runs necessarily needed.
4. If only exploratory presentation is possible, explicitly label cross-project historical baseline and unverified physics/normalization and do not infer causality/efficiency, avoid ratio eGap over Rad because spatial scopes differ.

## 2026-11-22 JuSubin final step-3 eGapStates extraction: 8nm historical reference pending
1. User SVisual outputs now have 8-region damaged-QW eGapStates TrapON totals: QB6 `n6_des` **3.685298e13**, QB7 `n100_des` **3.342200e13**, QB7.5 `n114_des` **3.769752e13** [s^-1um^-1]; 7.5 vs 6 +2.29165%, vs 7 +12.79253%. Full raw available `CMP/results/PROJECTB_QB{6,7,7p5}_EGAP_TRAPON_20261122.csv`.
2. NEXT PRIORITY: historical Wu QB8nm TrapON baseline (separate SWB project, basename `n6_des`) collect 8 region `eGapStatesRecombination` 2D integrations DmgL_QW1..4 and DmgR_QW1..4 only, domain around 1.2e-4 um². Do NOT confuse same basename with QB6 ProjectB n6; verify source folder and saved TDR target 5V.
3. Build 4-condition QW-by-QW eGap sum/change vs historical QB8 plus two main existing datasets (5V IV CSV, 4QW radiative); keep cross-project solver/mesh/trap/AreaFactor non-equivalence caveat. Do NOT claim net nonradiative/IQE or causation from eGap alone.

## 2026-11-22 JuSubin damaged QW eGapStatesRecombination comparison underway (QB6 and QB7 observed)
1. QB6 TrapON `n6_des`: 3.685298e13 s^-1um^-1; QB7 TrapON `n100_des`: 3.342200e13 s^-1um^-1, QB7 minus QB6 -9.30991198%. Each is 8 regions DmgL_QW1..4 + DmgR_QW1..4 and domain ~1.2e-4 um². Raw data now `CMP/results/PROJECTB_QB6_EGAP_TRAPON_20261122.csv`, `CMP/results/PROJECTB_QB7_EGAP_TRAPON_20261122.csv`.
2. Next request QB7.5 `n114_des` Trap ON and historical Wu QB8 Trap ON `n6_des` (distinct separate project), using **Field eGapStatesRecombination** and **8 damaged QW regions only**; verify TDR 5V and consistent AreaFactor/trap/physics/mesh source before claiming fixed-bias comparisons.
3. Aggregate QW-level and total sidewall-QW trap-field results, compare to historical QB8 with caveats. `eGapStatesRecombination` is NOT whole sidewall/net nonradiative/IQE. School TCAD code unchanged.

## 2026-11-22 JuSubin step 3 damaged-QW eGapStatesRecombination ongoing
1. QB6 TrapON `n6_des` 8-region damaged-QW eGapStates total **3.685298e13 s^-1 um^-1**, domain `1.200013e-04 um²` (user SVisual observed). Raw saved `CMP/results/PROJECTB_QB6_EGAP_TRAPON_20261122.csv`.
2. Next send QB7 n100, QB7.5 n114, historical Wu QB8 baseline n6 (different project): `Field=eGapStatesRecombination`, region **DmgL_QW1..4 + DmgR_QW1..4 ONLY**, 8 regions, area ≈1.2e-4 um²; do not select `DopingConcentration` or Clean.
3. Verify effective TDR bias 5V and identical AreaFactor/physics/trap conditions; historical QB8 is separate project. Sum both sides QW-wise and total, calculate QB8-relative changes; avoid interpreting eGapStates alone as actual net nonradiative recombination/IQE.
4. Present alongside previously completed 4QW radiative and IV comparisons, with scientific limitations.

## 2026-11-22 JuSubin third metric (eGapStatesRecombination) QB6 DONE, remaining conditions
1. `QB6 TrapON n6_des` eight damaged-QW eGapStatesRecombination regions observed, Total **3.685298e13 s^-1um^-1**, Area **1.200013e-4um²**. Raw source `CMP/results/PROJECTB_QB6_TRAPON_EGAP_DMGQW_20261122.csv`.
2. Extract **exact same 8 regions**, DmgL_QW1–4 and DmgR_QW1–4, for QB7 `n100_des`, QB7.5 `n114_des`, historical Wu QB8 TrapON `n6_des` in separate baseline project. Field must be `eGapStatesRecombination`, 2D area ~1.2e-4um², units s^-1um^-1. Do not include Clean QW or whole damage sidewall in this QW-only metric.
3. Verify 5V actual saved TDR voltage and uniform physics/AreaFactor; report 8nm-relative totals as preliminary if historical reference mismatch unresolved. Do not equate eGap integral to net nonradiative or IQE.
## 2026-11-22 JuSubin 4-condition RadiativeRecombination data now collected, sidewall trap channel NEXT
1. Four QB TrapON `RadiativeRecombination` 12-QW-region integrals COMPLETE (user-provided data), CSV saved `CMP/results/PROJECTB_QB_RADIATIVE_TRAPON_20261122.csv`: 6nm9.770910e15, 7nm9.830196e15, 7.5nm1.050204e16, historical8nm9.869850e15 [s^-1um^-1]. Provisional 8nm-relative: -1.0024% / -0.4018% / +6.4053%.
2. Verify each dataset's actual TDR saved bias=5V, matching NtSide TrapON and 2D AreaFactor; verify historical Wu baseline path/project vs current Claude ProjectB sources/mesh/solver. IV CSV 5V endpoints alone do not prove 5V TDR.
3. Extract `eGapStatesRecombination` from **damaged QW regions only** DmgL_QW1–4 and DmgR_QW1–4, or predefine other damage regions only if explicitly explaining alternate scope, for all 4 conditions. Keep region definitions and normalization identical, report sum and historical reference change. Distinguish eGapStates trap-mediated term from net nonradiative recombination and IQE; no double counting.
4. Add presentation-ready 5V current vs 4QW radiative data with cross-project caveat; do not claim QB7.5 produces higher IQE solely from fixed-bias integrals. No more TCAD runs proposed unless required for evidence.

## 2026-11-22 JuSubin ProjectB radiative data triage — QB6 + historical QB8 RAW observed
1. Received true RadiativeRecombination 12-region totals: ProjectB QB6 `n6_des` 9.770910e15; historical Wu QB8 baseline `n6_des` 9.869850e15 [s^-1 um^-1], both user-pasted. **Same filename but purportedly DISTINCT projects**; verify absolute source paths / file hashes, 5V TDR bias and effective trap and solver/mesh/normalization before treating as comparable.
2. Preliminary QB6 vs historical QB8 at as-yet-unverified bias: -1.002446846% reported total integrated radiative signal; NOT proof of thickness-caused optical or IQE improvement/loss.
3. Obtain QB7 `n100_des` and QB7.5 `n114_des` TRUE `RadiativeRecombination` values over all 12 Clean/DmgL/DmgR×QW1..4 regions (their previous submitted field was DopingConcentration=0).
4. Four-condition integration summary, 5V and 2D AreaFactor checks, later bilateral eGapStatesRecombination. Preserve school code/runs.

## 2026-11-22 JuSubin Project B 4QW radiative postprocessing follow-up (QB6 USER SVISUAL OUTPUT RECEIVED)
1. QB6 TrapON `n6_des` has user-observed 12-region RadiativeRecombination integral total 9.770910e15 s^-1 um^-1, correct 4-QW .1199999um² selected area; QW4 share 96.050%.
2. Verify that `n6_des` TDR corresponds to target **5V** (this is not explicit in Field Integration paste), then collect matching 5V TrapON 12-region Integrals for QB7 (n100), QB7.5 (n114), and historical Wu QB8 (actual baseline node). Keep full sidewall Clean + DmgL + DmgR on all four QWs.
3. Make per-QW and four-QW total comparisons vs historical 8nm reference with strict cross-project caveat; check 2D units. Follow with separate eGapStatesRecombination damaged-region integrations. Avoid IQE and causal claims absent matched conditions.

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

## 2026-11-22 FIRST JuSubin Project B deliverable only (n142 QB8 TrapON USER-REPORTED RUNNING)
1. Let QB8 NtSide1e18 n142 continue; do not rerun/edit solver or mistake earlier 0V snapshot for failure. On user completion verify final anode5.000V and Curve trace finished in n142_des.out/log.
2. Reuse existing QB6/QB7 TrapON results, and QB7.5 only if already confirmed completed; for QB8 n142 verify matching same-school Wu5nm damage, 5 QB/4x3nm QW, NtSide1e18/Et.75/sigmas1e-15, contacts/physics/solver, current AreaFactor/2D geometry. Do NOT mix QB8 OFF n136 current with ON.
3. Extract exactly three first-pass metrics: SVisual1 I-V and I at5V (anode TotalCurrent); 4QW total integrated RadiativeRecombination; left+right damaged region integrated eGapStatesRecombination. Use region labels/updated QW boundaries; consistent units and spatial selection, no double counting. Compare percent changes vs QB8.
4. Produce one I–V overlay + two integration comparison plots + 5V summary table. If injected current differs at 5V, qualify any radiative changes as fixed-bias response and compare same-current when existing available bias-resolved maps permit. Do not call eGap-only total nonradiative or IQE; avoid new runs/extra figures under deadline.

## 2026-11-21 Immediate blocker triage: QB6 SVisual red (SCREENSHOT)
1. In SWB select tQB=.006 NtSide=1e18 red SVisual cell, open job output/error for actual SVisual node; copy FIRST meaningful Tcl error and the node number. Also inspect QB=.006 NtSide=0 if needed.
2. Confirm corresponding SDevice node successfully produced .tdr/.plt and finished at 5V (Curve trace finished); don't rerun physics because SVisual status red.
3. Compare preprocessed SVisual input and file paths with QB7; distinguish missing input / @previous@ or @plot@ mapping / stale fixed QW coordinate; make minimal evidence-based SVisual-only correction when diagnosed.

## 2026-11-21 FIRST — JuSubin Project B QB6/QB7/QB8nm fast results (USER SELECTED, LOGS PENDING)
1. Do NOT initiate more parameter sweeps yet. Identify actual Claude D5 QB6 and QB7 node IDs, original Wu D5 QB8 baseline node; read-only verify each ends at 5.000V with Curve trace finished and correct Trap ON macro mapping (NtSide vs 0), plus process termination. If only successful sweeps at other bias, do not label 5V completed.
2. Source/PP minimum consistency: QB=.006/.007/.008um (five barriers expected), four QWs 3nm expected, damage=.005um both sides; check all doping, trap Nt/Et/sigmas and 22 blocks, contacts, temperature, solver, AreaFactor, remaining geometry and same refinement policy. School sources not available; GitHub GPT D50 candidate must not be assumed to match real Claude D5.
3. Use existing outputs: overlay 3 I-V curves and table 5V current. At common current in overlap, compare voltage and integrated all-four-QW RadiativeRecombination; compare damage-region eGapStates and physical net nonradiative definition without double counting. Integrals must use updated actual QW positions/region names and common 2D normalization.
4. Only after 1-3, optional hole density / bands to explain mechanisms. Present results as QB thickness numerical sensitivity, not validated EQE/IQE or unmeasured optical efficiency. Preserve existing project and logs.
5. School 6/7 nodes are USER-REPORTED success only; exact IDs/logs, 8nm same-source comparability and 5V outcome require raw evidence. B sigma-only sweep proposal superseded for active Project B.

## 2026-11-20 FIRST (JuSubin D5 return; A/B minimal trap-parameter tests) — USER D5 DECISION / A-B PILOT PROPOSED
1. STOP D50 simulations for near-term presentation; preserve all D50/GPT/Claude candidate codes and failure logs; switch to real completed SCHOOL Wu10um 5nm Damage clone, never alter original. Check 5V control n21 TrapOFF/n25 TrapON and actual SDE/SDevice/PAR/PP/SWB NtSide/TrapEt/TrapSigmaN/P, 22 region traps, AreaFactor, completed Curve trace.
2. Proposed Project A (Lee) independent clone: NtSide baseline1e18 -> 3e17 cm^-3 first, optional1e17 if success. Everything including 5nm Dmg, EtEv+.75, sigmas1e-15 fixed. Do not remesh for existing SDevice-only SWB macro variations unless actual deck requires it.
3. Proposed Project B (Ju) independent clone: NtSide1e18 fixed, TrapSigmaN=TrapSigmaP 1e-15 ->3e-16 cm2 first, optional1e-16 if success; leave geometry/mesh/Et/contact/solver fixed. Source school macros required; never trust GitHub proposed source as actual successful school deck.
4. First one 5V TrapON case per project and verify final log plus normal completion; then expand to one more case if time. Extract I-V, same-current voltage, QW absolute Radiative integration, damaged eGap and physically defined net loss where available; DO NOT label eGap-only as IQE or compare optical efficiency at unmatched injected current.
5. If code or macro mapping differs from school, use exact actual school successful source and one-line read-only shell diagnostics rather than full source rewrites. A/B are proposed numerical parameter sensitivities, not demonstrated manufacturing solutions. D50 remains archived/deferred.

## 2026-11-19 A/B D50 pilot codes ready (PROPOSED / NO SCHOOL RUN)
1. First verify real *Claude* D50 baseline SDE/SDevice/par/PP/mesh, physical region contacts, terminal current AreaFactor and one completed TrapON 5V node. **Do not launch a separate GPTD50** per user request.
2. Compare school Claude D50 actual source vs GitHub candidate `CMP_BASELINE_3.3.1_GPTD50`; do not blindly overwrite. Transplant only Project A pGaN edge Mg split/contact/local mesh from `CMP_PROJECTA_2.0.0_HEDGE` and Project B all five QB 8->6nm from `CMP_PROJECTB_2.0.0_QB6` into two separate clones. Keep all 22 Dmg regions/Traps.
3. For A verify pGaN five-region Mg mapping including DmgL/R and all anode contact fragments; if comparative mesh effect is significant, run A0 same geometry/split with Mg uniformly2e19. B check exact 6nm barrier/3nm QW and new x positions.
4. Run one 5V TrapON per A/B only after mesh and macros audit. Verify pp+log finish and SVisual IV, integrated Rrad, Rtrap, current paths, I matching; IQE definition avoid double-counted recombination. Compare A and B individually vs same D50 at matched current. Numerical pilots are not validated physical optima.

## 2026-11-19 GPT independent D50 candidate complete in GitHub, next on school (PROPOSED/UNRUN)
1. User now has five separate paste-ready GPT candidate files (SDE/SDevice/par/SVisual1/SVisual2) at CMP/tcad/candidates/CMP_BASELINE_3.3.1_GPTD50/; README explains source provenance and SWB branching. Other Claude implementation path remains independent.
2. Clone actual verified school Wu10um D5 baseline into new independent project, never overwrite. Before substituting GPT candidate full stack, verify source differences and pGaN active doping species, 22 regions, solver version and parameter link. GitHub Wu3.2 candidate is UNRUN and different from final school source.
3. For GPT candidate SWB create required parameter columns NtSide1e18, Vstop5, TrapEt0.75, TrapSigmaN/P1e-15. Set SDE→SDevice→sibling SVisual1 and SVisual2 (both directly dependent on SDevice); map sdevice.par in parameter editor. First SDE preprocess mesh (50nm edge strips, 3nm MQWs, doping/contacts), then one5V Trap ON solver with `Curve trace finished`, then Visual validation. Do NOT promise it works before school log.
4. If errors arise, retain generated pp*_dvs/des cmd, .par, .log and first actual error evidence and minimal fix. Do not alter all physics/solver or overwrite Wu D5. Claude can run its own independent D50 and compare.
5. After verified common D50, A-D50 and B-D50 independent clones (H-inspired pGaN edge Mg depletion; QB8->6nm). Compare each against common D50 at matched total current.

## 2026-11-19 Claude implementation handoff — FIRST ACTION
1. Claude reads GitHub protocol, LIVE_STATE, RELAY, current status/errors/next actions, latest Issue7, A/B design and D50 proposed README.
2. Claude locates actual school successful Wu10um D5 SDE/SDevice/parameter/final SVisual and PP/Mesh/logs. Do not substitute old 4um GitHub CURRENT SVisual or unrun Wu3.2 candidate for verified final. If no school shell, give JuSubin precise one-line read-only bash commands, inspect outputs before patch.
3. Claude produces separate cloned D50 common control (wDamage5->50nm, NtSide1e18 unchanged, 22 trap region names unchanged), audits mesh and completes one TrapON 5V. Then independently A-D50 (pGaN effective Mg at edge) and B-D50 (five QB8->6nm) one run each, matched current vs D50.
4. Provide full paste-ready edited files and mark untouched files UNCHANGED. Protect original D5 and existing Carbon/AlGaN data, no additional p-contact sweep. School path and source hashes required before edits. No school edit yet.
Reference: CMP/PROJECT_AB_REPLACEMENT_DESIGN_FREEZE_20261119.md and CMP/tcad/candidates/CMP_BASELINE_3.3.0_D50STRESS/README.md.

## 2026-11-19 FIRST — implement independent D50 reference before A/B (USER DECISION / SCHOOL UNRUN)
1. School read-only: locate actual working Wu 10um *completed* baseline `sde_dvs.cmd`, `sdevice_des.cmd`, `sdevice.par`, n*_msh.tdr, preprocessed cmd, node setup and per-device AreaFactor; audit `Wdmg`, hardcoded `0.005/9.995`, `Win.Edge`, `Ref.Edge`, `set-contact`. Parent in GitHub candidates is PROPOSED/UNRUN and not byte-verified school successful source.
2. Make **separate** new SWB D50 common-control clone; see proposed `CMP/tcad/candidates/CMP_BASELINE_3.3.0_D50STRESS/sde_dvs.cmd` and README. In actual cloned school source change only bilat Damage width y0..0.005/9.995..10 -> y0..0.050/9.950..10 with dynamically linked region/edge mesh/contacts; if macros differ, inspect full school SDE before any patch. Preserve D5 baseline unchanged.
3. Leave school-verified SDevice 22 region Traps, `sdevice.par`, dopant/physics/contacts and `NtSide=1e18 cm^-3`, Et0.75, σe/h1e-15, Vstop5 unchanged in this D50 *stress* first run. Width10x at constant volume Nt = 10x nominal sheet inventory, not 10x proven R_nonrad. Keep reference SDE edge mesh first; check node count, 50nm Dmg and 3nm QW in SVisual before SDevice; relax edge refinement only in separately documented mesh revision if necessary.
4. Run exactly 1 TrapON D50 5V node and verify SDevice last anode5.000E+00 + `Curve trace finished`. Then A-D50 selective pGaN Mg and B-D50 GaN QB6 from SAME D50 parent; compare at same total injected I, absolute QW radiative, net sidewall nonrad, Vf, hole maps and 2D AreaFactor. D5 only separate sensitivity reference, not direct A/B improvement control.
- Design doc and proposed code: CMP/DAMAGE_WIDTH_STRESS_TEST_REVIEW_20261119.md and CMP/tcad/candidates/CMP_BASELINE_3.3.0_D50STRESS/README.md. Old files and simulation data retained.

## 2026-11-19 TOP PRIORITY — approved replacement A/B tracks (PILOT PROPOSED/UNRUN)
1. Both: read-only actual school Wu successful Baseline `sde_dvs.cmd`, `sdevice_des.cmd`, `sdevice.par`, `pp*`, `n*_msh.tdr`, `.plt/.tdr/.log`, Contact and AreaFactor; never overwrite working originals. Reference design `CMP/PROJECT_AB_REPLACEMENT_DESIGN_FREEZE_20261119.md`.
2. **이택규 A** independent clone candidate `CMP_PROJECTA_2.0.0_HEDGE`: partition pGaN left/right each0.20um (including original 5nm Damage) and effective Mg2e16cm^-3 vs core2e19; preserve 22 Damage Trap settings, rest physics and p contact; verify region doping, local mesh, PP and 5V.
3. **주수빈 B** independent clone candidate `CMP_PROJECTB_2.0.0_QB6`: SDE only all 5 GaN QB8->6nm, 4x QW In0.08 3nm unchanged, nGaN thickness3.9um, 5nm Damage Traps and original physics unchanged; update dynamic QW positions and mesh, PP then 5V.
4. Both verify same-current `Vf`, QW absolute integrated Radiative, sidewall defect nonrad, hole spatial current/density, 2D area normalization; inspect bias-point TDR/PLT; publish **observed** numbers only. Preserve baselines and prior F/C/Al plans for provenance.
- Why: user explicitly adopted two topics; old Carbon/AlGaN work and prior F ring deferred from immediate execution. **No code was written or run by ChatGPT.** Numeric A parameters remain uncalibrated hypotheses, B paper differing in EBL/defect width / quantum models. No extra p-contact four-case sweep.

## 2026-11-19 New highest-priority work: Project F F-inspired ring (USER-DECIDED DIRECTION / PILOT UNRUN)
1. Read-only school working Wu baseline exact sde_dvs.cmd, sdevice_des.cmd, sdevice.par, pp*, mesh, and compare to archived GitHub candidate; protect original and existing A/B projects. Verify full anode boundary, pGaN actual 0.120um and Dmg 5nm, NtSide and AreaFactor.
2. In separately named CMP_PROJECTF_1.0.0_FRING branch implement the exactly specified **effective-Mg proxy only**, not actual F implantation: pGaN perimeter y0-.2 and 9.8-10um, depth x0-.120um; Mg input 2e16cm^-3 vs central 2e19; preserve all 22 Damage trap models, QWs, contacts and physics, original mesh plus ring-local coarse. Verify in preprocessing and do 1 5V TrapON smoke. Source/spec CMP/PROJECT_F_FRING_DESIGN_20261119.md.
3. Confirm full sweep completion and evidence of high resistivity in local hDensity/hCurrent; compare existing Wu n25 baseline at same normalized current to absolute QW radiative and sidewall defect loss, voltage penalty, current-path heatmap. Do not claim IQE gain from 5V current reduction.
4. If numerical proxy fails high-resistance or converges poorly, inspect specific failing bias and effective deck first. No speculative F dose or physically unverified trap level.
- Original Project A/B diagnostics retained as deferred historical work, not physically completed or scientifically invalidated. Four p-contact setback cases explicitly canceled for schedule.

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

## 2026-11-17 Lee immediate Project A SDevice n72 syntax preflight (OBSERVED BLOCKER / NEXT READ ONLY)
- n72 `pp72_des.cmd` line 1 rejects `eDensity`; inspect first 45 lines of **both** school `sdevice_des.cmd` and `pp72_des.cmd` in `CMP_A/Si_X_C_O_WC`. If first line is `eDensity`, establish missing wrapper / truncation from actual source first, preserve backup, then minimal repair. Do not rerun full wC/dC sweep until a one-node parser check passes. No school modifications by ChatGPT.

## 2026-11-17 Project B B1/Bnull terminal failure diagnostic (NEXT / NOT YET EXECUTED)
- Both B1 n21 and Bnull n25 SWB output screenshots confirm Newton `Step-size less than MinStep`. Inspect node-specific latest log/out/err and ppN commands, SWB NtSide/Vstop mapping and last anode V (not yet observed); compare effective initial and QS Solve blocks, B1 region-local Mg, Bnull parent physics, and material/mesh. Only after locating failure make reversible one-factor fix in copied project; no multiple reruns or wholesale solver edits. See JuSubin TIMELINE.

## 2026-11-17 Lee A1u wC-dC COARSE SDE paste-ready revision (PROPOSED CODE / LOCAL STATIC PASS / SCHOOL UNRUN)
- User specifically asked for full copy-paste SDE source with the earlier agreed Coarse-first mesh change. Created local-only artifact `Si_X_C_O_WC_sde_dvs_COARSE.cmd` (144 lines, SHA256 `27ee5b1bd43a90ca5b090f33089489145a2a6f596d991096a86784160cac246d`), derived from exact user-pasted SDE and incorporating SWB `@wC@`, `@dC@` macros.
- Changed ONLY intended numeric settings: `(define wC 0.200)`→`(define wC @wC@)`, `(define dC 0.200)`→`(define dC @dC@)`, `Ref.CEdge` from `0.010 0.010 0.002 0.002` to coarse `0.020 0.010 0.004 0.002` (maxX20nm/maxY10nm/minX4nm/minY2nm, x depth/y lateral). Original MQW and Dmg 5nm mesh, all geometry, Si-off NCEdge0, contacts unchanged. Comments/header revised to identify clone and proposal.
- Local static checks PASS: balanced Scheme parentheses ignoring comments/strings, one set of both SWB macros, 6 nGaN region placements, unchanged Ref.Edge and Ref.MQW, one mesh build. **No school T-2022.03 preprocessing, mesh inspection, 5V run, performance or speed-up verification.** First test wC0.20 dC0.20 with existing SWB physics macros, verify effective PP and new mesh; then coarse wC/dC split and shortlist fine mesh; remember CEdge size sweeps jointly vary Si-removal and Carbon trap region volume. Proprietary source not committed to public GitHub.

## 2026-11-17 Lee reiterates Coarse-first two-axis SWB screening, Fine-only finalists (USER-REITERATED STRATEGY / PROPOSED MESH CHANGE, NOT RUN)
- Lee reminded ChatGPT that his original chosen experiment workflow was to run MANY wC/dC configurations on a **looser coarse mesh**, then rerun ONLY viable/high-performing candidates on finer mesh for validation. GPT earlier mistakenly kept the 10nm/2nm CEdge refinement and failed to carry this preference forward.
- Actual user-pasted clone SDE: x=vertical depth, y=lateral width; baseline `(sdedr:define-refinement-size "Ref.CEdge" 0.010 0.010 0.002 0.002)` (maxX/maxY/minX/minY in um). GPT proposed a FIRST-SWEEP exploratory local relaxation `0.020 0.010 0.004 0.002` (vertical max20nm/min4nm, lateral max10nm/min2nm), preserving separate MQW and original 5nm Dmg refinements. **This is unrun and not mesh-converged.** At smallest proposed wC=50nm, nominal lateral max10nm yields about 5 maximum-sized intervals; actual mesh must be inspected.
- Compare all initial sweep nodes at **same coarse-mesh recipe** including 200x200 control, and at matched current density and QW radiative/net defect loss, not just 5V currents; distinguish solver success from genuine device improvement. Shortlist 2–3 finalists, rerun fine mesh with unchanged physical conditions and verify stability before scientific ranking/claims. Keep original A1u project safe; only cloned `Si_X_C_O_WC` modified by user. A1u wC/dC changes both local Si depletion and carbon trap volume; A0u matched counterfactual needed for Carbon-specific claims.
- No school files edited or simulations run by GPT in this turn. This note records a user preference and PROPOSED mesh parameters, not confirmed runtime or speedup.

## 2026-11-17 Lee A1u SWB split raw-output SDevice full draft (PROPOSED SCRIPT / LOCAL STATIC PASS / SCHOOL UNRUN)
- Lee explicitly requested ADD output functionality to the full SDevice source he pasted, for forthcoming A1u (`Si_X_C_O_WC`) wC/dC SWB split. Generated local **download-only** complete SDevice candidate `Si_X_C_O_WC_sdevice_des_with_raw_outputs.cmd` (335 lines, SHA256 `6c8baccdee24e5bc49d2a745bf6549c70e8b7c8289ea5518aa0f6d4dc26a7806`). This artifact exists only in the producing ChatGPT sandbox and user link; NOT copied to school/GitHub source tree and **NOT school-tested**. Avoid claiming byte-identical to school working deck; user source header says GitHub Wu3.2.0 proposal.
- Preserved original Physics, 22 Damage region trap sections, 2 carbon CEdge Physics trap sections, Plot fields, Math and Solver numerics. Added top-level `CurrentPlot` before Math: regionwise `RadiativeRecombination`, `SRHRecombination`, `AugerRecombination` integrals across all 4 QWs × {Clean,DmgL,DmgR} (36), plus `eGapStatesRecombination` integrals for 22 Damage regions and 2 CEdge regions (24); total 60 spatial integrals saved with I-V into `@plot@`. Trap electron capture-related eGap field **not automatically net pair recombination**, do not double count.
- Added within original 0→5V Quasistationary body `Plot(Time=(0.60; 0.62; 0.64; 0.65; 0.66; 0.68; 0.70) NoOverwrite)` to save spatial TDR near 3.0/3.1/3.2/3.25/3.3/3.4/3.5V, while leaving `Current=@plot@`, `Plot=@tdrdat@` unchanged. These are equal-V samples, **NOT necessarily equal-J** across geometry variants. Use PLT interpolation to compare matched J; 2D AreaFactor must be verified before interpreting A/cm2. 200x200 baseline pilot first, then sweep.
- Public Synopsys training examples corroborate CurrentPlot `Integrate(Region=...)` and Quasistationary `Plot(Time=(...) NoOverwrite)` syntax in prior releases: https://ghzphy.github.io/Sentaurus_Training/sd/sd_8.html and https://ghzphy.github.io/Sentaurus_Training/sd/sd_11.html. User's specific T-2022.03 proprietary UG and **actual live school preprocessed deck** not opened; treat compatibility as PROPOSED until school preprocessing and one 200x200 pilot. No solver/physics changes, school run/edit or measured improvement done.
- Local static check PASS: balanced braces/parentheses, exactly 22 Dmg blocks, 2 CEdge blocks, 60 integral operations and 1 intermediate Plot instruction. No claims of executed Sentaurus syntax or valid TDR file yet.

## 2026-11-17 Lee pasted complete A1u-clone SDevice and reviewed sweep/output necessity (USER-SUPPLIED SOURCE INSPECTED / NO SCHOOL RUN)
- Lee supplied full copied `Si_X_C_O` `sdevice_des.cmd` source; header explicitly says "PROPOSED / UNRUN", "Full candidate based on GitHub Wu 3.2.0 physics template", not verified byte-identical to running school deck.
- Direct text inspection: `File { Grid="@tdr@" Current="@plot@" Plot="@tdrdat@" Output="@log@" Parameter="@parameter@" }`; Physics includes Fermi, SRH/Radiative/Auger, polarization, Mg incomplete ionization, thermionic. Original 22 Damage region blocks use `@NtSide@`, `@TrapEt@`, capture xsections, PooleFrenkel. Named `CEdgeL_nGaN`, `CEdgeR_nGaN` blocks **present**, each C_N acceptor Ev+0.90eV `Conc=@NCN@`, C_Ga donor Ec-0.11eV `Conc=@NCGa@`, both xsections1e-15cm2. These region names exactly match SDE names pasted by user earlier. The text does **not** establish effective pp trap/doping values or successful run.
- `wC` and `dC` occur in SDE only; **no SDevice physics edit is needed for geometry-only wC/dC split** provided region names and macros remain valid. No reason to modify previously working Carbon traps, Damage physics, or solver to conduct a basic geometry sweep. Verify SWB pp for `@NCN@`, `@NCGa@`, `@NtSide@` and 5V per node before claiming active.
- Output limitation: `Plot` lists carrier densities, currents, fields, bands, Radiative/SRH/Auger/eGapStatesRecombination etc; `Current="@plot@"` supports current-vs-voltage after run. No explicit `CurrentPlot` ROI integrals or selected intermediate-bias `Plot(Time=...)` in Solve. Thus same-J *spatial/recombination* output cannot be guaranteed from this deck, especially if only end TDR exists. Plan output-only minimal changes in independent SWB clone before broad sweep, but exact T-2022.03 syntax must be validated against private UG/working source before code supplied. Existing school source and outputs not directly accessed, no write/run by GPT.
- Note: A1u `NCEdge=0` geometry changes both local Si-removal area and Carbon trap region area when wC/dC split; no carbon-only claim without A0u matched control.

## 2026-11-17 Lee shared actual text of A1u-clone SDE source and two SWB macro edit (USER-SUPPLIED SOURCE / PROPOSED CHANGE, NOT RUN)
- User pasted complete SDE code headed `; CMP Project A | Si_X_C_O | 200x200nm | PROPOSED, UNRUN`, explicitly derived from GitHub CMP_BASELINE_3.2.0_WU2023PHY, and stated not byte-identical to latest successful school SWB source. The presence of this text does not establish school run or numerical equivalence. User's copied SWB branch name earlier visibly `Si_X_C_O_WC`.
- **Verified by text inspection:** direct SDE definitions `(define wC 0.200)`, `(define dC 0.200)`, `(define NCEdge 0.0)`. Both variables already used in CEdgeL/R region partition and corresponding `Win.CEdgeL/R` mesh windows. `xNstart=xActiveEnd=0.172um`; CEdge local GaN nSilicon donor0, background nGaN ND5e18; bilateral Wdmg0.005um intact; `Ref.CEdge` max x/y0.010um min x/y0.002um; `Ref.Edge` separate. Current source has **no SWB `@wC@`/`@dC@` placeholders**, so changing SWB values alone would NOT change geometry.
- **Minimal user-requested clone-only proposed patch:** replace exactly `(define wC 0.200)` -> `(define wC @wC@)` and `(define dC 0.200)` -> `(define dC @dC@)`. Preserve NCEdge, CEdge construction, contacts, device physics, Dmg, mesh source, original A1u. Add independent SWB params wC/dC in um, only after new PP/SDE checks. Proposed choices wC=[.05,.10,.20,.40]um dC=[.10,.20,.40]um; full crossed split makes 12 nodes but **12-run NOT approved**. Lower-cost two-axis pilot around verified 200x200: (50,200), (100,200), (400,200), (200,100), (200,400)nm. Verify one 200x200 PP effective width/depth and Dmg/Carbon/Si prior running any sweep.
- **Limitations:** This school source text says PROPOSED/UNRUN; SDevice carbon trap region physics not supplied here, actual school mesh and output not inspected. wC and dC control both carbon trap volume and local Si removal volume, so matched Si OFF/C OFF A0u needed to identify carbon-only effect. No source write or school TCAD execution by GPT; only instructions provided.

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

## 2026-11-17 Lee Project A wC SWB Split plan / Claude independent review (USER-SELECTED PLAN / PROPOSED, NOT RUN)
- In this chat Lee shared SWB tree showing `CMP_WU_Copy`, `Si_O_C_X`, `Si_X_C_O`, `Si_O_C_O_Copy`, and reported all previously running jobs finished. New screenshot alone does not verify each SDevice 5V endpoint, model identity, or effective Dmg ON. Prior OBSERVED school evidence remains `Si_X_C_O/n72` 5V process-finished with source NCEdge0, pp Damage1e18 and Carbon C_N6e17/C_Ga3e17. A0m/A1m matched D-ON 5V remain unverified in accessible logs.
- Lee selected **SWB Parameter Split** instead of manually editing a distinct SDE file for each width. Proposed single independent clone of actually successful `Si_X_C_O` (A1u, Si OFF / C ON): vary only lateral `wC=[0.010,0.020,0.050,0.100,0.200]` um (10/20/50/100/200nm); hold vertical `dC=0.200`um, local donor `NCEdge=0`, `NCN=6e17`, `NCGa=3e17`, `NtSide=1e18`cm^-3, `Vstop=5`, other validated Wu physics/damage5nm/geometry constant. 5nm width is optional later, only if mesh can resolve.
- **Preflight gate:** read actual school `sde_dvs.cmd` to check whether `wC` is already an SWB macro or hard-coded, validate effective preprocessed SDE split, bilateral CEdge geometry, mesh resolution at 10nm, and node effective Carbon/Damage/Si conditions. If macro absent, propose only the necessary one-time SWB-compatible parameterization after reading current source. Rebuild SDE/mesh and SDevice each new width. Reuse existing 200nm outcome only if exact effective input/mesh/5V provenance matches. Preserve original source and successful jobs.
- Extract PLT terminal I–V and available bias TDR spatial fields + region integrations; evaluate at 5V and matched injection, ensure 2D AreaFactor and trap loss accounting. Current 3 models do NOT isolate Carbon effect at Si-OFF; A0u (`Si_X_C_X`) may be needed as an additional matched control. No claim of optimal size, improvement, or new execution.
- A complete Korean handoff/review prompt was drafted for Claude asking for independent validation of scientific controls, SWB Split mechanism, mesh adequacy, minimum gate, and raw-data export. Actual school SDE source and logs were not supplied in this turn; no school files edited or simulations run by ChatGPT.

## 2026-11-16 Lee Project A two Si-ON models full SWB offline reference package (PROPOSED, UNRUN)
- Two model SWB clones from actual 5V-finished `CMP_A/Si_X_C_O`: both change only `NCEdge=0.0`→`5.0e18`; keep SDevice/.par exact, wC=dC.200um, NtSide1e18, Vstop5; `Si_O_C_X` NCN=NCGa=0; `Si_O_C_O` NCN6e17/NCGa3e17. Rebuild SDE/mesh, preprocess, run one 5V SDevice branch each, preserve parent. Offline full-file ZIP candidate delivered but reconstructed GitHub Wu3.2 PROPOSED; do NOT overwrite working school source blindly. No new school execution yet.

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
- Five 5V-finished runs observed: Copy_Copy n21/n53/n63/n69, Si_X_C_O n72. Copy_Copy n25 no terminal row. Map each to model via actual node macros and SDE NCEdge before confirming three-case success. Avoid rerunning or editing completed runs. Then CEdge geometry split (first 10/50/200nm diagonal, proposed, not run).

## 2026-11-16 Lee Copy_Copy_Copy terminal-current inspection returned zero lines (OBSERVED; filename/path unresolved)
- User actually ran read-only `bash -c 'd=/user/semi/semi437/CMP_A/CMP_WU_Copy_Copy_Copy; for f in "$d"/n*_des.log; do [ -f "$f" ] || continue; ...; done'` and received only the new shell prompt, **no node lines**. The loop silently skips if no regular files match `$d/n*_des.log` at top level. This does **NOT** prove solver failure, 5V completion, missing results, or model wrong. User earlier said SDevice ran and SVisual was resolved; these are still user-reported, and actual output path/name unknown.
- Next read-only, csh-safe one-line command supplied to `ls -ld` copied folder and `find -maxdepth 2 -type f` for `*des*`, `*.plt`, `*.tdr`; after actual names found, inspect relevant terminal-current / normal-exit logs. Do not assume path or write files; preserve all school SWB source/results.

## 2026-11-16 Lee reports SVisual issue fixed; Copy_Copy_Copy is intended A1u, not A1m (USER REPORT / IDENTITY CONDITIONAL)
- User reports `SVisual 해결됨` for copied Project A. Prior `n73_vis.err` `ERROR : No Display available.` is **user-reported resolved**; no new run logs/screenshot supplied and no proof of exported plots.
- Naming based on code that GPT supplied: **`A1u = Si_X_C_O`** (NCEdge0, NCN6e17, NCGa3e17, wC=dC200nm, NtSide1e18); `A1m = Si_O_C_O` (NCEdge5e18, C traps ON); `A0m = Si_O_C_X` (NCEdge5e18, C traps OFF). This is conditional on actual SDE/SDevice being pasted/saved; no school source proof yet. Do not mislabel Copy_Copy_Copy A1m.
- Next: verify `Si_X_C_O/A1u` last 5V terminal values and normal solver exit; then compare fixed-geometry, fixed Damage ON `A1m` against `A1u` using 5V/at matched current, MQW RadiativeRecombination and sidewall trap/SRH rates, with same physics/mesh. The newly reconstructed full deck was a GitHub Wu 3.2.0 PROPOSED source, potentially differs from running A1m's actual school deck; cannot attribute outcome solely to Si until code differences inspected.
- No new school execution or editing by assistant.

## 2026-11-16 Lee SVisual n73 failure root cause confirmed as missing X display (OBSERVED)
- User on `ssudisu3` read `/user/semi/semi437/CMP_A/CMP_WU_Copy_Copy_Copy/n73_vis.err`: exact `ERROR : No Display available.`; `n73_local.err`: `Job failed / Error: Unknown error: child process exited abnormally / gjob exits with status 1`; `n73_vis.out` empty. The preceding generated `n73_vis.tcl`, `pp73_vis.cmd`, `n73_vis.job` exist.
- Root cause of this SVisual **process** failure is failure to obtain graphical X11 DISPLAY; the abnormal exit is downstream wrapper. SDE/SDevice results are not invalidated by this message (user earlier reported completed). This log does not establish whether the SVisual Tcl script itself is valid after a display is available.
- Synopsys SVisual guide documents CLI `svisual -b` pure batch no DISPLAY and `-bx` virtual X for exports, and SWB GUI launch; GUI mode requires X11. On school environment prefer checking `n73_vis.job` and `pp73_vis.cmd` launch options and `DISPLAY` in actual SWB process, or MobaXterm Xserver/SSH X11 forwarding for GUI. Do not modify SDE/SDevice or rerun solved nodes; consider re-run SVisual only after display/launch mode fix.
- Immediate next diagnostic: one-line csh-safe `bash -c 'd=/user/semi/semi437/CMP_A/CMP_WU_Copy_Copy_Copy; echo "=== DISPLAY ==="; printenv DISPLAY || true; echo "=== VIS launch ==="; grep -nEi "svisual|display|batch|^\s*exec" "$d/n73_vis.job" "$d/pp73_vis.cmd" | head -n 35'` for read-only clarity. School actual launch command and GUI session environment still unverified.

## 2026-11-16 Lee reports all copied SDevice jobs completed; prior bash multiline failed under csh/tcsh (USER-REPORTED/OBSERVED SHELL ERRORS)
- User's school terminal at semi437@ssudisu3 printed `Unmatched '.`, `d=...: Command not found`, `d: Undefined variable`, `Missing }` and `done: Command not found` after pasting ChatGPT multi-line `bash -lc ' ... '` snippet. This demonstrates the interactive login shell parses lines as csh/tcsh-style syntax and pasted multi-line bash block does not survive; **a shell input error, not TCAD/SDevice error**. Assistant should only give **single-line, copy-once** `bash -c '...'` when using bash code in this environment, or actual csh syntax. Avoid multiline wrapper and avoid user confusion.
- User states explicitly `디바이스까지는 다 돌아갔어` for copied `CMP_WU_Copy_Copy_Copy`. Record as **user-reported SDevice completion** (do not certify 5V, normal solver exit or source provenance absent logs); the remaining user complaint is SVisual stage failed/not run.
- Previous SWB screenshot shows first SVisual at node n73 after first SDevice and before extra SDevice n74. Assistant supplied single-line read-only `bash -c 'd=/user/semi/semi437/CMP_A/CMP_WU_Copy_Copy_Copy; echo "=== SVisual files ==="; ls -1 "$d"/n73* "$d"/pp73* 2>/dev/null; for f in "$d"/n73*.err "$d"/n73*.out "$d"/n73*.log; do if [ -f "$f" ]; then echo "=== $f ==="; tail -n 25 "$f"; fi; done'` to discover exact SVisual errors. No SVisual log content yet; do not fabricate root cause or rewrite TcL until evidence.

## 2026-11-16 Lee reports Copy_Copy_Copy runs (USER REPORT; 5V completion unverified)
- User says `일단 copy3개 다돌아감`. Context refers to copied school SWB project with three Copy suffixes, path presumed `/user/semi/semi437/CMP_A/CMP_WU_Copy_Copy_Copy`; exact identity, number of nodes and interpretation of '다돌아감' unverified. **Do not claim 3 model results, physical validation, 5V or convergence** absent school log.
- Previously supplied new full SWB candidate configured local Si donor NCEdge=0.0, wC=dC=0.200um, NCN6e17 NCGa3e17, NtSide1e18, Vstop5, but actual pasted source and SDevice parameter-file provenance still unverified.
- Earlier SDevice license queue/-96 problem may have cleared because user reports run progressed, but **do not claim license issue permanently resolved** without latest run outputs.
- Next: read-only examine copied project's `n*_des.log` final anode 5V and `n*_des.out` end/.`err`, matched against original `Si_O_C_O` under same mesh, solver and physics. Keep school source unchanged and preserve existing eight runs.

## 2026-11-16 Lee license status command returned FlexNet -96,7 from SNU-named host while running at ssudisu3 (OBSERVED / ROOT CAUSE UNRESOLVED)
- User on `semi437@ssudisu3` executed `lmstat -a -f sdevice` at 2026-11-16 14:23, output `License server status: 27020@snu.polaris.09`; `License file(s) ... 27020@ryu_synop:27020@ssudisu3:27009@ssudisu3:`; `lmgrd is not running: License server machine is down or not responding. (-96,7:2 "No such file or directory")`. The hostname mentions SNU, **but the user states their school server is Soongsil**. This does not establish a 5-license occupancy condition; actual remote server/port reachable status and environment resolution need checking. A school account/server can use a separate central licensing host; do not conflate SSH host and license server or assert SNU settings incorrect.
- Authoritative references: Synopsys licensing guide: SNPSLMD_LICENSE_FILE preferred, LM_LICENSE_FILE also supported, colon-separated port@host when multiple servers (https://www.synopsys.com/support/licensing-installation-computeplatforms/licensing.html); FlexNet documented -96 unreachable/wrong host (https://docs.revenera.com/fnp/2025r2/LicAdmin_Guide/Content/helplibrary/Error_Code_Descriptions.htm).
- Read-only one-paste diagnostic supplied: display SNPSLMD_LICENSE_FILE, LM_LICENSE_FILE, SCL_LICENSE_FILE; loop `timeout 8s lmstat -a -f sdevice -c <each>` for exactly the three listed configured port@host servers `27020@ryu_synop`, `27020@ssudisu3`, `27009@ssudisu3` to distinguish reachability from usage. No changes to license config or code, keep running/queued jobs untouched. Next: user actual output, then select correct institution-authorized server only, no speculative port rewrites.

## 2026-11-16 Lee screenshot of SDevice license wait — execution BLOCKER OBSERVED
- User screenshot of school Sentaurus SDevice startup/status window: `Reached limit of 5 users/licenses to be displayed`, `For a full list of users, run the command: lmstat -a -f sdevice`, `Waiting for license feature sdevice to become available ...`. This is **an unavailable SDevice license / job waiting** message, not proof of code/mesh failure. Five refers only to truncated displayed list, **not proven number of total licenses/seats**. Actual license server usage/users and queue duration unknown. No evidence SDevice solver started or reached 5V. Existing jobs may consume licenses but cannot identify from screenshot.
- Next: preserve running original eight and queued copy, do not repeatedly restart or alter source due to license wait; optionally run school `lmstat -a -f sdevice` read-only to inspect allocation. Once license acquired, check PP, normal completion and anode 5V in log. 
## 2026-11-16 JuSubin B1 complete SDevice CMD regenerated from user-supplied full Baseline text (PROPOSED / STATIC PASS)
- Worker pasted complete nominal final Wu Baseline `sdevice_des.cmd` directly into current chat (header still marks `CMP_BASELINE_3.2.0_WU2023PHY — PROPOSED/NOT RUN ON SCHOOL T-2022.03`; user identifies this as final school Baseline). Distinguish source text supplied by user from newly school-verified actual solver process. Text reconstructed in local artifact to 239 lines / 6183 bytes, consistent with GitHub 3.2 candidate file size; user-provided text is authoritative for this requested edit.
- Generated complete B1 text `CMP_PROJECTB_B1_sdevice_des_FROM_FINAL_BASELINE.txt` and same contents as `.cmd` (244 lines / 6348 bytes, SHA256 e89012705b0715476a899927d6fc3ebd6f477d4113381353004e849db5565e48). Derived only by removing one global `IncompleteIonization(Dopants=MagnesiumActiveConcentration)` declaration and inserting same ionization into Region Physics Clean_pGaN, DmgL_pGaN, DmgR_pGaN. Diff manually checked, 22 Trap blocks and original Math/Solve/Plot/File macros all retained.
- Static checks PASS: 3 scoped Mg ionizations, 22 Damage traps, unchanged original @NtSide@/@TrapEt@ occurrences, 2 initial coupled 150 and bare QS Coupled; balance of braces. This is **PROPOSED/NOT SCHOOL RUN**. B1 existing PAR differs only in comments/whitespace and active values remain baseline-equivalent; no PAR change proposed.
- Files exist in ChatGPT sandbox and were linked to user. **No school B1 code edited by ChatGPT and no SDevice 5V success asserted.** Next: back up B1 school CMD, paste TXT in B1 SDevice editor, SWB Preprocess, inspect pp25 effective Mg 3 and original 22 traps / correct AlGaN SDE/mesh, run when license available; B0/Bnull matched Mg-scope regression before B1-Bnull attribution. Protected Wu parent and Bnull untouched.

## 2026-11-16 JuSubin B1 full standalone CMD TXT generated from GitHub Wu 3.2 candidate (PROPOSED / STATIC PASS / SCHOOL UNRUN)
- User specifically requested the entire final proposed B1 SDevice CMD as a directly copyable TXT, not another shell patch. Created local downloadable artifact `CMP_PROJECTB_B1_sdevice_des_FINAL.txt` (242 lines, 6189 bytes, SHA256 16d3c7ab459adae1a99ee725f1c44e47613db758b2b322f3e9f0c2644c68e8d2).
- Source is **GitHub** `CMP/tcad/candidates/CMP_BASELINE_3.2.0_WU2023PHY/sdevice_des.cmd` marked PROPOSED/NOT SCHOOL RUN, **not** a byte-verified copy of the actual successful school `/user/semi/semi437/tmp/myproject/CMP_WU_Copy/sdevice_des.cmd`. File explicitly declares that provenance. Preserve original Wu and test branch Bnull.
- Artifact keeps File @tdr@/@plot@/@tdrdat@/@log@/@parameter@, Electrode, global mobility/recombination/polarization/Thermionic, 22 Dmg L/R trap declarations, Plot, Math(Digits5/ErrRef E,H 1e8/Iterations35/NotDamped100), Solver initial Coupled150, quasistationary @Vstop@ goal, bare inner Coupled. Sole physics change from GitHub Wu candidate: remove global Mg IncompleteIonization and apply in Clean_pGaN, DmgL_pGaN, DmgR_pGaN Physics Region blocks.
- Static local checks PASS: 22 trap declarations, 3 region-specific Mg declarations, 23 region Physics blocks, 11 layer naming groups, balanced braces, no LineSearchDamping, appropriate baseline solver/macro presence. **Not tested in school T-2022.03, not certified exact school source, not verified 5V.** B1 `sdevice.par` actual school user diff already shows active values equal Wu, only comments differ, so retain current B1 PAR.
- NEXT: back up actual school B1 CMD; compare full generated candidate against actual school Wu source (expect Mg-only functional differences plus header) before replacing; verify current B1 SDE material and region names and SWB PP output; run only after license available; account for Mg scope difference when comparing B1 vs Bnull/B0. Proprietary model source not committed to public GitHub; only provenance log.

## 2026-11-16 Lee SWB screenshot shows one-row parameters set; SDE/first SDevice run NOT confirmed
- Screenshot of independently copied Project A SWB visible row: NtSide=[n9]1e18; Vstop=[n36]5; TrapEt=[n42]0.75; TrapSigmaN=[n48]1e-15; TrapSigmaP=[n52]1e-15; NCN=[n62]6e17; NCGa=[n72]3e17. No-variable column at far right. These seven values match proposed `Si_X_C_O` Carbon ON/Damage ON/5V **if** SDE source contains NCEdge0.0 and CEdge regions with remeshing; screenshot alone cannot prove source files pasted or successful runtime.
- SWB flow visible: SDE on left, first SDEVICE associated with parameter series, then SVisual [n73], and **an extra rightmost SDEVICE [n74]**. Purpose of extra SDEVICE unclear without command/macro/file provenance; do not run whole chain blindly. First execute SDE/mesh and first SDevice only; SVisual optional for IV plots; **leave rightmost second SDevice unused and do not delete until verified**.
- School Tool source, parameter file, mesh generation, preprocessed SDevice and node status UNVERIFIED. Next request first SDE output status/error then first SDevice 5V/normal exit. No school files changed by AI.

## 2026-11-16 JuSubin B1 PAR comment-only confirmed; CMD-only safeguarded patch prepared (PROPOSED / MOCK PASS)
- Actual school B1 vs Wu parent `sdevice.par` unified diff shows **comment and whitespace changes only**; active X/Y LatticeParameters, GaN Mg ionization E0=.15 alpha0 g4 Xsec1e-12, Thermionic Formula1, PooleFrenkel epsPF9.5,9.5 all identical. Therefore **do not overwrite B1 PAR** merely to force a byte match.
- Actual B1 `sdevice_des.cmd` remains identical to Wu baseline, global Mg ionization at line29 (previous read-only diff), 22 Trap blocks. Prepared direct tcsh-compatible one-line Python command for user to run on school B1 **only**: read parent+target, require initial byte-identical CMD, one global Mg declaration, 22 traps, exact pGaN regions; backup B1 CMD; remove global Mg, add same Mg to Clean_pGaN/DmgL_pGaN/DmgR_pGaN, preserve entire remainder including solver, verify 3 Mg/22 traps. **Mock fixture PASS**; school CMD edit NOT YET OBSERVED; no 5V claimed.
- Bnull/Wu parent and current B1 PAR protected. Need B1 preprocess and verify pp25 CMD + params; material interpolation and any new school error remain unverified. Matched scoped-Mg Bnull/B0 regression required for clean B1-Bnull material-effect attribution.

## 2026-11-16 Lee Project A full SWB editor code candidate delivered for Si_X_C_O 200x200nm (PROPOSED, UNRUN)
- User firmly demands **full, directly SWB-editor-pasteable Tool text** grouped by SDE, SDevice, SDevice Parameter File, plus SWB macros (not bash patch commands or fragments). ChatGPT generated locally complete `sde_dvs.cmd` (140 lines, 5519 bytes), `sdevice_des.cmd` (250 lines, 6129 bytes; 22 Dmg + 2 CEdge Traps, balanced braces), `sdevice.par` (397 bytes), `SWB_PARAMETERS.txt` and zipped `CMP_PROJECTA_Si_X_C_O_200nm_SWB_CANDIDATE.zip`. Local SDE parentheses balanced, nominal 30 original-layer +6 nGaN=36 regions, SDevice braces balanced. **Not run in school Sentaurus T-2022.03**, no parser/mesh/doping/5V outcome evidence.
- Provenance explicitly `CMP/tcad/candidates/CMP_BASELINE_3.2.0_WU2023PHY` **PROPOSED** Wu candidate, customized 200nm bilateral CEdge regions + Si0 local + carbon traps Ev+.90 acceptor/ Ec-.11 donor, trap cross sections 1e-15. This full reconstruction is **NOT byte-identical to actual latest school success source**: original school's source unknown. Full replacement may change mesh, numerical and region physics in ways beyond NCEdge alone; don't claim strict matched-Si comparison without diff vs actual original. Used existing Wu candidate global Mg ionization / original QS bare coupled as a **candidate**, not verified school code. Source keys and syntax need school PP parser check.
- SWB candidate macros NCN6e17, NCGa3e17, NtSide1e18, Vstop5, TrapEt0.75, TrapSigmaN/P1e-15. T-2022.03 actual current values may differ. New candidate is only for independently copied project; protect running 8-node `CMP_A/CMP_WU_Copy_Copy`, Wu working parent. Code files remain private chat artifacts, **not uploaded to public Github**.
- Next: SWB tool editors paste complete candidate (or minimally edit true school copy for cleaner matched comparison), SDE preprocess/mesh verify 36 regions & CEdge Si0 and old 5nm Damage; SDevice preprocess resolve Grid/parameters, one ON+Carbon case to 5V and verify normal exit. Any error inspect actual school log rather than invent fixes.

## 2026-11-16 JuSubin B1 actual school CMD/PAR audit: proposed Mg patch NOT applied (OBSERVED)
- User-provided school bash diff of /user/semi/semi437/tmp/myproject/CMP_PROJECTB_1.0.1_GPT_B1/sdevice_des.cmd vs working CMP_WU_Copy/sdevice_des.cmd printed no differences (`diff -u | head -100`); B1 CMD is byte-identical under diff semantics to baseline text (no output), thus currently contains global Mg IncompleteIonization at line 29 rather than 3 region-scoped declarations. Current 22 Traps retained.
- `cmp -s` of B1 vs baseline sdevice.par returned PAR DIFFERENT; precise difference NOT YET inspected, so may be comments or physical numeric values. School B1 CMD timestamp 2026-11-16 13:09:38 +0900 and PAR 12:15:48 +0900.
- This directly establishes that prior proposed CMD/PAR baseline-derived B1 generator **was not applied to the live B1 CMD**. Prior proposal was not a verified school edit. B1 with AlGaN still risks historical global Mg ionization species error. Do not run B1 using current CMD or report 5V success.
- NEXT: backup independent B1 files, generate minimal guarded change from actual school Wu baseline: delete just global Mg ionization, insert identical Mg into Clean_pGaN/DmgL_pGaN/DmgR_pGaN, preserve original 22 traps, unchanged Math/Solve, copy actual school baseline PAR byte-for-byte; verify actual live source diffs and SWB preprocessed effective B1 output after user executes. Bnull/Wu parent unchanged. No school edit made by AI.

## 2026-11-16 JuSubin Bnull second school n25 license wait at 13:40:06 KST (OBSERVED / UNRESOLVED)
- User supplied actual school CMP_PROJECTB_1.0.1_GPT_BNULL/n25_des.out with new Process ID 64105, Date Mon Nov 16 13:40:06 2026 KST, unable to check out 1 sdevice license(s), Currently no/not enough license(s) of type sdevice available, Waiting for license feature sdevice to become available. At capture n25_des.log had no anode rows; .err tail only showed datexcodes variable-redefined warnings, no new demonstrated fatal. No Newton/5V/physics outcome.
- Prior attempt at 13:19 KST had PID 55438. The later PID indicates newer attempted process, but status of prior process not established. Avoid duplicate launches.
- NEXT: read-only ps -p 55438,64105 -o pid,stat,etime,args and latest n25_des.out/log, collect actual 5V if license becomes available. No school code/mesh altered by ChatGPT. Current blocker is license capacity, status may change later.

## 2026-11-16 Lee SWB-editor handoff clarified; use existing copied full tool files, not terminal scripts or unverified reconstructed decks (USER REQUIREMENT / PROPOSED UNRUN)
- User explicitly corrected AI workflow: **paste code directly in SWB Tool editors**, and requests the required SDE code, SDevice code, parameter file and SWB variable values grouped clearly; no terminal bash one-shot editing commands. Previous GPT answer sent a terminal patch contrary to user's workflow.
- For copied Project A `Si_X_C_O` 200×200nm Damage ON at Vstop5, only supported *minimal SDE source modification* relative to OBSERVED source is define `wC=.200`, `dC=.200`, `NCEdge=0.0` (current prior source had 5e18). Leave all other copied SDE geometry/Ref.CEdge and original MQW/Dmg windows, original SDevice physics/22 baseline Dmg traps + CEdge trap blocks, original `sdevice.par` unchanged. New SDE remesh and one SDevice branch. SWB settings NCN6e17, NCGa3e17, NtSide1e18, Vstop5; historical candidate TrapEt=.75, TrapSigmaN/P=1e-15 are only provisional until **actual copied school SWB values confirmed**. Verify CEdgeL/R and NCN/NCGa macros exist in copied actual SDevice.
- **Limitation:** exact full source bytes of the current copied school SDE/SDevice and parameter file are NOT available from GitHub; public `CMP_BASELINE_3.2.0_WU2023PHY` is PROPOSED and may differ from school proven working. Per AI_SHARED_MEMORY_PROTOCOL.md §8, do not invent replacement complete tool files or paste untested reconstructed physics over school copy. Full SWB-editor replacement code can only be certified after actual three copied files are provided. No school changes/run by AI; this turn only guidance.

## 2026-11-16 Lee copy-paste guarded command provided for independent Si_X_C_O 200×200nm (PROPOSED/UNRUN)
- User reports copied school project name contains one additional `Copy` beyond `CMP_WU_Copy_Copy`; path **assumed, not verified by AI**, as `/user/semi/semi437/CMP_A/CMP_WU_Copy_Copy_Copy`. User reiterated requirement for complete one-shot copy-paste terminal commands rather than source snippets.
- GPT supplied `bash -lc` guarded source patch that first requires exact copy `sde_dvs.cmd`, `sdevice_des.cmd`, checks copied SDE not same file/inode as original `CMP_WU_Copy_Copy/sde_dvs.cmd` and not symlink, checks exact single `(define NCEdge 5.0e18)`, wC=dC=.200, carbon Region names CEdgeL/R and `@NCN@`/`@NCGa@` tokens. On pass, time-stamped backup of copied SDE and replace one donor constant with `(define NCEdge 0.0)`. Original school running project not targeted. Will STOP without edit on guard failures.
- Target model `Si_X_C_O` means source local Si donor0 and carbon traps ON at NCN6e17/NCGa3e17, NtSide1e18 Damage ON, Vstop5; 200×200nm. User must run copied project SDE/mesh rebuild and **one** SDevice branch, inspect last anode5V and solver completion. Carbon trap semantics, actual copy path and school patch execution unverified; this turn is **CODE PROPOSED, NOT APPLIED**.
- Keep current active 8-node SWB untouched and no retrospective results renaming.

## 2026-11-16 JuSubin B1 SDevice CMD/PAR generation patch prepared (PROPOSED / mock-checked / SCHOOL UNRUN)
- User requested directly usable B1 CMD/PAR. Since exact actual school Wu parent full raw contents are not in GitHub and existing 3.2 candidate is PROPOSED, do not falsely deliver it as verified exact source. Prepared local helper `CMP_ProjectB_B1_generate.sh` for user execution at school: reads actual successful `/user/semi/semi437/tmp/myproject/CMP_WU_Copy/{sdevice_des.cmd,sdevice.par}`; checks B1 `sde_dvs.cmd` references AlGaN; requires original global Mg incomplete ionization exactly once, DmgL/DmgR_pGaN blocks exactly once, and 22 damage Traps. Backs up current independent `/user/semi/semi437/tmp/myproject/CMP_PROJECTB_1.0.1_GPT_B1/{sdevice_des.cmd,sdevice.par}`; copies entire school Baseline SDevice CMD with only global Mg line removed and equivalent Mg ionization inserted in `Clean_pGaN`, `DmgL_pGaN`, `DmgR_pGaN`. Copies `sdevice.par` from actual school Baseline **byte-for-byte**, leaving GaN ionization Thermionic PooleFrenkel and versioned AlGaN interpolation via default library. Unchanged original 22 damage traps, plot, Math/Solve, File macros and electrode models.
- Helper passed bash syntax and **synthetic fixture** transformation test: preserved 22 traps, produced exactly three region Mg declarations, preserved PAR bytes. This is NOT proof of school-specific source compatibility, AlGaN material parameters, SWB preprocess/mesh or SDevice convergence. The helper exists as ChatGPT downloadable artifact only; **no school files modified/execution performed**. Before 5V run: execute only on B1 test copy, inspect generated CMD/PAR, then SWB B1 n25 preprocess and read effective pp25 CMD/PAR, verify xAl0.15 SDE and node NtSide1e18; current recorded SDevice license resource contention persists until fresh logs.
- Scientific comparison gate: B1 with region-scoped Mg vs Bnull with baseline global Mg is not strictly same physical deck; after Bnull 5V check, prepare matched region-Mg Bnull/B0 regression controls before claiming Al-only effects. Protect original Wu parent and Bnull, do NOT copy global Mg into AlGaN B1.

## 2026-11-16 Lee chooses an already copied running Project A SWB project for independent CEdge geometry sweep (USER DECISION; NO EDIT/RUN)
- User reports they have already copied the currently running Project A SWB project and prefers to use the **copy** for next width/depth changes, preserving original running eight cases. **Copy path, SWB project identity, actual source provenance and independence of generated files are not yet supplied or verified**; do not assume a specific destination or shared/independent mesh.
- Proposed first one-case clone smoke: wC=dC=.050 µm (50×50nm) with Si/C model conditions unchanged as desired; SDE→mesh→PP→one SDevice 5V, then widen scan. Three primary cases remain Si_O_C_X (donor5e18 Carbon OFF), Si_O_C_O (donor5e18 Carbon ON), Si_X_C_O (donor0 Carbon ON). Carbon-off Si-on reference generally one case; other two vary geometry. Use Damage ON for final comparisons. Preserve MQW3nm/Dmg5nm local mesh and verify CEdge mesh for thin regions.
- Next **one essential input**: get actual copied SWB project full path/name; confirm the copy's sde_dvs.cmd, sdevice_des.cmd and output directories are independent of running original before any source edits. Never edit a shared input while original jobs run. No school code edits, parameter changes, SDE run or server simulation by AI in this turn.

## 2026-11-16 JuSubin Bnull n25 blocked at SDevice license checkout (OBSERVED SCHOOL LOG / UNRESOLVED)
- User-provided school `CMP_PROJECTB_1.0.1_GPT_BNULL/n25_des.out`: process PID 55438, started `2026-11-16 13:19:02 KST`; exact diagnostic `unable to check out 1 sdevice license(s)`, `Currently no/not enough license(s) of type sdevice available`, `Waiting for license feature sdevice to become available ...`. `n25_des.log` had no anode rows **at the instant of log collection**. Thus Newton solve/5V convergence was not observed and prior FIX1 failure cannot be assigned to this restored-source attempt. `datexcodes.txt ... redefined` lines in `.err` are warnings, not evidenced causal stop.
- **Current blocker is license availability at captured timestamp**, not established geometry/solver numerical failure. Process may still be waiting or may later acquire a license; need fresh read-only process/log check before submitting duplicate job. Source/pp25 previous verification remains: Grid=n1_msh.tdr, single global Mg, baseline QS bare Coupled, Goal anode5V.
- NEXT: school read-only `ps -p 55438 -o pid,stat,etime,args` plus latest `tail n25_des.out`, last anode `n25_des.log`, `.err`; if still waiting preserve queue, if license acquired inspect solver and 5V. Don't kill another user's process or change physics/mesh to address licensing. No AI school file edit/run.

## 2026-11-16 Lee actual Project A CEdge mesh size observed from school SDE (OBSERVED / SWEEP PROPOSED)
- User read-only `sed -n '165,183p' /user/semi/semi437/CMP_A/CMP_WU_Copy_Copy/sde_dvs.cmd` shows `Win.CEdgeL/R` rectangles from xActiveEnd to xActiveEnd+dC, y ranges [Wdmg,Wdmg+wC] and [Wm-Wdmg-wC,Wm-Wdmg]; `(sdedr:define-refinement-size "Ref.CEdge" 0.010 0.010 0.002 0.002)`, both windows have refinement placements. In project µm unit convention = max 10nm in x/y and min 2nm in x/y. Previous grep lines30-32 wC=.200µm, dC=.200µm, NCEdge5e18. This is **source setting**, not measured generated mesh cell size nor proof newest running n1 mesh provenance.
- Critical caution: applying max=10nm CEdge mesh unchanged to a 10nm thin-region sweep does NOT ensure adequate internal cells; small wC/dC candidates need locally smaller refinement length and mesh-convergence comparison (and unchanged 3nm QW, 5nm Dmg preservation). Do not assume finer mesh improves convergence, or that any optimum is known.
- While user's current eight runs execute, do not edit the active SDE/SDevice/mesh/SWB. First inspect 5V endpoint+solver completion per completed node and back up results. **PROPOSED not approved or run:** first representative (wC,dC) nm {(10,10),(50,50),(200,200)} with matching physics, then 3x3 grid of {10,50,200}nm x {10,50,200}nm, compare Si_O_C_O and Si_X_C_O at fixed NtSide ON and matched current, with Si_O_C_X reference held fixed; coarse only noncritical bulk and fine mesh validate finalists. This is a plan, no school code or simulation changes.

## 2026-11-16 Lee corrects 200nm geometry anchoring: wide thin-edge exploratory sweep proposed, NOT SELECTED/RUN
- User questioned earlier concentration of sweep near 200nm: thin 5–20nm CEdge might perform differently. Correct scientific status: Project A `wC=dC=.200µm` was chosen as an **arbitrary initial test geometry**, not literature-certified optimum or a justified lower bound. The relevant Cao2023 carbon-trap GaN-on-Si buffer study uses a structurally different 2µm GaN:C buffer and does not validate 200nm microLED sidewall CEdge optimization (https://www.nature.com/articles/s41598-023-41678-1).
- GPT proposed, **not yet adopted/executed**: exploratory width×depth grid {10,50,200}nm each (9 candidate geometries) with later 5–20nm tests and local refinement around winners; adjust if 10nm-scale shape requires finer local CEdge interface mesh. Compare `Si_O_C_O` and `Si_X_C_O` at same geometry, Damage ON, same physical and solver settings; `Si_O_C_X` remains preserved baseline control. Preserve 3nm QWs, 5nm Damage and C edges; bulk-only coarse mesh; final mesh convergence. Thin-region efficacy UNKNOWN; carbon active volume and changed transport may trade off, so do not predict optimum.
- No new school code change or TCAD run. Keep currently running 8 nodes untouched; no user final approval of a specific sweep range as of this turn.

## 2026-11-16 Lee Project A geometry sweep preparation: verified SDE nominal 200nm x 200nm Si retained, refinement numbers pending
- Actual copied-school SDE lines30-32: `wC=.200`, `dC=.200` (µm, hence 200nm each), `NCEdge=5.0e18`; lines100-104,112-113 show independent lateral and vertical CEdge construction, and 177-182 call `Ref.CEdge` but numeric refinement-size operands were NOT displayed by previous grep. Line29 Si-OFF comment is historical/stale; runtime `define` line specifies Si-on source.
- Current code and 8 SWB nodes: leave untouched. Next ONE read-only `sed -n '165,183p' .../sde_dvs.cmd` to see mesh window and actual numeric CEdge refinement settings; later verify SDE-mesh regeneration/provenance and each completed node's 5V normal exit. For independent next SWB copies only: three adopted main model labels `Si_O_C_X`, `Si_O_C_O`, `Si_X_C_O`; geometry wC/dC sweep requires remesh per size. Coarsen only noncritical bulk; preserve QW3nm/Dmg5nm/C boundaries. No new school run/edit.

## 2026-11-16 JuSubin GPT Bnull school live SDevice revealed Wu baseline settings already restored (OBSERVED)
- User re-ran guarded patch, output `STOP: Solver 설정 확인 필요`, then ran read-only `sed` of actual school `/user/semi/semi437/tmp/myproject/CMP_PROJECTB_1.0.1_GPT_BNULL/sdevice_des.cmd`.
- **OBSERVED live source** `Math { Extrapolate Derivatives RelErrControl Digits=5 ErrRef(Electron)=1e8 ErrRef(Hole)=1e8 Iterations=35 NotDamped=100 }`; `Solve`: Poisson Coupled150, Poisson/Electron/Hole Coupled150, QS `InitialStep=1e-4 MinStep=1e-10 MaxStep=.02 Increment1.25 Decrement2 Vstop`, inner **bare `Coupled { Poisson Electron Hole }`**. `grep IncompleteIonization` shows only line29 **one global Mg incomplete ionization**. `ls "$f".bak*` shows no backups under that glob.
- These settings match functional original Wu parent SDevice from prior actual school diff. Thus this GPT Bnull file appears **already restored via previous overall Baseline copy / other operation**; who/when changed it UNVERIFIED. Latest guarded patch had no effect due missing target old Coupled50/damping. Not a solver syntax error. **No proof of a new n25 run after this restored source**. The prior n25 0.3265V zero pivot/MinStep outcome belonged to earlier GPT FIX1 settings; cannot extrapolate to current source.
- NEXT: SWB Preprocess n25 copied Bnull, verify effective `pp25_des.cmd` has bare QS Coupled, global Mg, Grid=`n1_msh.tdr` and same existing SDE mesh, then rerun ONLY n25 NtSide1e18/Vstop5, capture final voltage/out. SDE/mesh unchanged. B1 must NOT have global Mg copied due previous AlGaN ionization error, and may need separate compatible physics. No AI school edits.

## 2026-11-16 Lee Project A: current jobs finish; three-case nomenclature and geometry-sweep preparation (USER DECISION / PROPOSED)
- Adopt exactly three main model labels: `Si_O_C_X` (Si retained, C OFF; historical A0m), `Si_O_C_O` (Si retained, C_N+C_Ga ON; historical A1m), `Si_X_C_O` (Si removed, C_N+C_Ga ON; historical A1u). `Si_X_C_X` is not a fourth adopted primary case. Add `_D_ON/OFF` and `_W<nm>_H<nm>` for result labels if needed, without renaming active SWB-native files; new projects follow `PROJECT_NAMING_CONVENTION.md`.
- CURRENT screenshot eight branches are NCN 0/6e17 x NCGa 0/3e17 x NtSide 0/1e18 with Vstop5; this probes trap species and damage effects at **one fixed intended 200x200nm CEdge**, not geometry optimization. A n21 5V row exists, but updated mesh/donor provenance and complete normal exit need minimum read-only confirmation; results of the other seven are not yet proven.
- While school runs: do not change currently executing project's SDE/mesh/solver; draft independent geometry sweep with wide first-pass width/depth points followed by 10nm local refine, and plan matched conditions (Damage ON, all other physics same). Preserve local mesh near 3nm QW, 5nm Dmg and C boundaries; use coarser mesh only in noncritical bulk; validate finalists with fine mesh. Keep Si_O_C_X fixed as control instead of duplicating it at every width/depth; for carbon branches compare `Si_O_C_O` vs `Si_X_C_O` at matched geometry. All geometry values beyond 200x200 remain proposed, not executed.

## 2026-11-16 JuSubin Bnull GPT solver guard STOP: no source modification (OBSERVED SCHOOL TERMINAL)
- User ran guarded command on `/user/semi/semi437/tmp/myproject/CMP_PROJECTB_1.0.1_GPT_BNULL/sdevice_des.cmd` intended to replace exact QS inner `Coupled(Iterations=50 LineSearchDamping=0.1) { Poisson Electron Hole }` with baseline `Coupled { Poisson Electron Hole }`, while retaining three scoped Mg declarations.
- Actual terminal printed `STOP: Solver 설정 확인 필요` (displayed shell escaped Korean). This is emitted when `grep -Fc` count of the exact old QS string is NOT 1. Script has `set -eu` and exited BEFORE Mg count guard, backup and `sed -i`; therefore this invocation did **NOT** modify SDevice or create its backup. Whether a prior FIX2 overwrite happened, or whitespace/command source differs, cannot be inferred.
- NEXT READ ONLY inspect actual live `Math {}` and `Solve {}` blocks, `grep -n IncompleteIonization`, and backup listing in Bnull source; do not rerun old patch or SDevice until actual target verified. Keep Wu original and B1/Claude branches unchanged. Last n25 FIX1 proven failed at 0.3265V Newton/MinStep/zero pivot.

## 2026-11-16 JuSubin SDE/SDevice consistency clarification (PROPOSED)
- User questioned whether exact school Wu baseline SDevice can be copied while Bnull/B1 SDE changes material/geometry. Global Physics can apply to newly created material regions, but material parameters, interfaces and Region Trap names need verification. Bnull GaN guard might run with school baseline global Mg; B1 AlGaN guard must NOT restore globally enabled Mg because previous school error was missing AlGaN Mg ionization params. Restrict ionization to GaN pGaN for B1.
- Previous FIX2 full SDevice copy for Bnull changes two aspects together (Mg ionization scope and QS 50/damping0.1), not a causal isolation and not a validated final code. For fair Bnull-vs-B1 comparison, preferably use matching scoped Mg and only restore original bare QS Coupled to both copied branches as a minimal numerical trial. No evidence material/solver is proven cause of last Bnull 0.3265V failure; no new school code change/run.

## 2026-11-16 JuSubin Bnull GPT FIX2 immediate one-run SDevice rollback; Bsplit not selected
- User requests direct revision without extra Bsplit control. For Bnull ONLY: back up copied `CMP_PROJECTB_1.0.1_GPT_BNULL/sdevice_des.cmd`; replace with byte-identical already-school successful `CMP_WU_Copy/sdevice_des.cmd` after guarding File/Grid, 22 Traps, original global Mg and original bare QS Coupled. Keep existing Bnull SDE+mesh, sdevice.par and NtSide1e18/Vstop5 untouched. Explicit SWB preprocess then run n25 once and inspect final anode/MinStep. Do not change B1 this way, it needs AlGaN-safe Mg physics.
- Reason: GPT FIX1 0.3265V zero-pivot FAIL, original parent differs by two unverified SDevice functional edits; restore working numerics before altering physical guard. **This is a fix hypothesis, not proven root cause or solved 5V**. If fails again inspect changed geometry/mesh, do not blindly raise Iterations/MinStep.

## 2026-11-16 JuSubin GPT Bnull source-level diff verified: run isolated Bsplit material-neutral control (PROPOSED)
- School SDE/.par diff: full parent geometry layer thicknesses/dopants/contacts/material parameters unchanged outside intentional 20nm MQW-side GaN guards + boundary mesh. .par physics numerically identical. Extra global SDevice changes remain Mg scope and QS Iterations50/damping0.1. GPT FIX1 Bnull 0.3265V MinStep/zero pivot final FAIL; root cause unknown.
- **NEXT one controlled test only**: separately duplicate GPT Bnull project (not original Wu, nor current failed Bnull) as GPT_BSPLIT. In its `sde_dvs.cmd`, change BOTH `BGuardL` and `BGuardR` call last args `guardMaterial nval pval guardXAl` to `material nval pval alloy`; no other changes. This maintains exactly same Guard geometry/mesh/SDevice/.par while ensuring QW BGuard remains InGaN, barrier remains GaN, matching parent material/dopant per layer. SDE→mesh→SWB preprocess→one n25 5V. If Bsplit succeeds, material replacement/heterointerface implicated; if fails, suspect split mesh or shared changed SDevice and test matched B0 next. Do NOT declare proof from either without logs/region maps, and avoid bulk sweep or arbitrary solver escalation.

## 2026-11-16 JuSubin GPT Bnull FIX1 final numerical FAIL — source/mesh isolation first
- School n25 final: anode 0.3265V vs5V; Newton RHS >1e10 growth, Supernodal zero pivot, Step-size below MinStep8.3174e-11. Max error Poisson at (x.12427,y.00610) in GuardL_Barrier0; electron at (x.161,y9.21875), hole at (x.164,y9.453125). Direct numerical failure confirmed, no single root cause established.
- NEXT one read-only audit: school successfully solved `CMP_WU_Copy/sde_dvs.cmd` vs experimental GPT Bnull `sde_dvs.cmd` diff (include guard geometry, profile and mesh), compare `sdevice.par` and effective preprocessed `pp25_des.cmd` to isolate intentional/unintentional changes. Check B0 regression with matched numerical settings before interpreting Bnull if solver/physics differs; baseline remains protected. Correct one root input issue at a time, rerun copied Bnull only. No further blind Newton/MinStep escalation.

## 2026-11-16 Project B paper-to-TCAD parameter provenance gate (JuSubin; PROPOSED)
- 먼저 `CMP/PROJECT_B_PARAMETER_PROVENANCE_20261116.md` 참조. 2026-11-08 approved B shape 유지; Wu2023 학교 성공 Baseline의 실제 SDE/SDevice/.par/pp/physics/solver가 공통 source. GitHub Wu3.2 PROPOSED나 nanowire Wu2022의 whole param set을 실제 성공 baseline으로 대체하지 말 것.
- 기존 B0/Bnull/B1을 동일 numerical/physical decks로 비교. pGaN Mg ionization scope, QS damping/Iterations 등 수정이 필요하면 동일 변경을 적용한 B0-regression이 기존 B0와 같은 결과인지 우선 검증. Bnull↔B1은 20nm guard 재료 및 xAl0.15만 의도된 차이로 남기기.
- 학교 source audit/SDE/mesh/pp25/n25 5V 뒤 동일 terminal current에서 absolute InGaN QW radiative, original 5nm Dmg net trap loss, lateral Jn/Jp, EC/EV, field, Vf 평가. xAl15%와 lateral20nm는 문헌에서 검증된 planar 최적값 아님. 이 항목은 기존 Claude/GPT 병렬 작업 지시를 대체하지 않고 검증 gate를 명확히 함.

## 2026-11-16 JuSubin GPT Bnull FIX1: verify actual school Baseline before another solver change
- Direct school `n25_des.log`: last 3 anode voltages 0.3265V; `n25_des.out`: Newton50 failures at t~0.065291 with reduced QS step 5.3107e-08, no 5V and no final MinStep yet shown. If output still locked around 0.3265V, stop only copied Bnull SDevice to save runtime. **No further blind Iterations/MinStep escalation**.
- Highest priority: read-only compare actually successful Wu school `CMP_WU_Copy` with GPT Bnull copied `sde_dvs.cmd`, `sdevice_des.cmd`, `sdevice.par` plus effective pp25 (physics/doping/contact/mesh); get last C-norm/spatial Newton location. Determine single physical/input mismatch, then isolate one corrected code change and rerun n25. Maintain B1/Claude versions separate. This is observed continuing numerical stall, no confirmed final solver exit.

## 2026-11-16 Lee next: finish current A0m-family run; isolate A0u then A1u in independent copies
- n21 school log already shows 5V anode row (I conduction2.568e-3); normal completion / new SDE-generated mesh and donor map still to be confirmed with minimum checks. User reports other nodes running; preserve active project and outputs, no in-place NCEdge switches while running.
- Finish/save all existing results; mark carbon-on branches under NCEdge5e18 as A1n, **NOT A1u**. Create **separate** SWB project copies from the now-running experimental A0m if necessary. Set NCEdge0 in copied SDE and remesh for A0u (NtSide/carbon matched), run one A0u 5V first. Only after A0u converges (prior failed2.336V), enable carbon traps on separate copy for A1u; compare matched trap/donor/mesh physics. If A0u still fails, do not waste parallel A1u solver run; address single root cause. Avoid 8-case reruns, preserving original Wu baseline.

## 2026-11-16 13:24 JuSubin GPT FIX1 Bnull n25 immediate diagnostic — NO NEW PATCH UNTIL LOG
- View Output shows Newton50 repeated and reattempt smaller QS step near t0.065284 (~0.326V of Vstop5), large errors. No proof of final job failure yet. **Do not keep rerunning unchanged deck or increase iterations/relax MinStep blindly.**
- One read-only school check: `n25_des.log` last-anode, `n25_des.out` final `Computing step from`/Newton/MinStep and tail; optionally initial C-norm location and actual `pp25_des.cmd` values. Determine whether stage later progressed, failed early, or finally reached 5V. If persistent early nonconvergence, compare guard dopant/material/contacts/mesh with school successful Wu baseline and make smallest traceable physical/mesh revision; Claude candidate remains independent. No school code edits by GPT this turn.

## 2026-11-16 JuSubin ChatGPT Project B FIX1 full code candidate ready OFFLINE (not run)
- GPT chat-only ZIP `CMP_ProjectB_GPT_FIX1_Bnull_B1_20261116.zip` created; Bnull/B1 full SDE/SDevice/.par independently named `CMP_PROJECTB_1.0.1_GPT_BNULL` / `_B1`, static pass 51 expected regions/22 damage traps/3 scoped pGaN Mg/complete Grid. Includes improved mesh interface collar (x .117-.175, y [0,.035]/[9.965,10]) and controlled QS Newton local damping `Coupled(Iterations=50 LineSearchDamping=0.1)` to test historical 1.892V stall; **fix efficacy UNRESOLVED, school T-2022.03 UNRUN**. Does not edit any school source or repo proprietary raw deck.
- Must compare uploaded true school final successful Wu10 source/pp/parameter and preserve full original baseline first (GitHub 3.2 is PROPOSED), then SWB copy: SDE→mesh (51 regions, true 3nm QW, 5nm Dmg)→explicit n25 preprocess Grid/Parameter→n25 NtSide1e18 Vstop5. Inspect logs fatal and last anode at 5V; keep Claude competitor separate. A 'finished' line is not enough. After successful run compare correct physics and matched current, no 'error-free alone' final conclusion.

## 2026-11-16 Lee handoff to Claude — stop unverified Newton iteration escalation (USER DIRECTIVE)
- User explicitly rejected earlier unproven proposal to increase Quasistationary coupled Iterations35→60 / LineSearchDamping0.1, calling for a concise independent Claude review instead. Previous GPT SDevice numerical patch was **PROPOSED only**; no school application evidence. Do not execute it or treat it as an accepted solution.
- Already observed school experimental SDE `NCEdge=5.0e18` (A0m source) but **fresh SDE/mesh/n21 output absent**. Original A0u n21 stopped 2.336V, Newton35, MinStep5.4037e-11. Eight red SDevice nodes screenshot, logs of other seven not inspected. Displayed pp21 Grid/Math/Solve match Wu parent; mesh file sizes differ, root physical/numerical reason unresolved.
- NEXT: Claude first reads actual latest school SDE/SDevice/.par/pp/log (and protocol, issue #7), compare only essential geometry/doping/region physics and effective deck vs working Wu baseline; propose minimal, isolated change with full paste-ready code if justified. No blind iteration/MinStep increases, no 8-case rerun. Original Wu and first CMP_A template must remain untouched. Coarse→Fine mesh screening after validated base-case 5V.

## 2026-11-16 Lee Project A next guard-patch SDevice QS numerical settings before n21 rerun (PROPOSED/UNRUN)
- User explicitly pointed out all 8 SDevice nodes previously failed and rejected no-op repeated rerun. Following already observed A0m SDE NCEdge5e18 edit, GPT provided full paste-ready **Python one-liner** for experimental `CMP_A/CMP_WU_Copy_Copy/sdevice_des.cmd`: guarded unique QS inner `Coupled { Poisson Electron Hole }` match; backup then change to `Coupled(Iterations=60 LineSearchDamping=0.1) { Poisson Electron Hole }`. Protect original baseline/template; no global physics/Solve replacements or blind assumptions if guard aborts.
- **Await school confirmation** (command print `UPDATED`), then regenerate SDE mesh, confirm SWB effective pp21 is based on updated source, rerun only n21 (NtSide0 NCN0 NCGa0, 5V). The result is numerical stability test, not a clean donor-only attribution because source donor and solver options both changed vs failed A0u. If not converged, inspect fresh final fatal, not repeat eight cases.

## 2026-11-16 Lee A0m SDE source now edited on school — rerun only SDE then n21
- Observed school command completed and displayed `32:(define NCEdge 5.0e18)` for editable `CMP_A/CMP_WU_Copy_Copy/sde_dvs.cmd`. This is a source change only. No school simulator reexecution yet verified; parent Baseline untouched by command.
- **Immediate action**: SWB SDE node only → require fresh SDE/mesh success → n21 SDevice only with NtSide0 NCN0 NCGa0 and Vstop5. Read final n21_des.log anode voltage and n21_des.out tail to judge full sweep vs MinStep error; do not run 7 other cases yet.
- If A0m reaches 5V whereas A0u stalled2.336V, support donor removal as plausible contributor (still needs matched source and parameter isolation). Do not assume physics cause purely from numerical status. User explicitly requests essential checks only; coarse-to-fine mesh design screening follows basic working control.

## 2026-11-16 JuSubin Project B: Claude code-authoring handoff, ChatGPT physics verification after successful school run (USER DECISION)
- Claude next: read full GitHub CMP protocol/status plus actual final successful **school** `CMP_WU_Copy` SDE/SDevice/sdevice.par/SWB parameter/pp provenance (upload needed). Analyze before editing, then generate complete isolated Bnull/B1 source derived from real Wu10 baseline and keep n25 reference/damage unchanged. Static-check full File/Grid, Mg ionization scope in new AlGaN, 22 Damage Traps, nine MQW/barrier splits / anticipated 51 regions, 20nm per side, mesh and preprocess. Fix one first fatal at a time and produce paste-ready sources/run steps.
- School 5V completion for Bnull/B1 remains **UNRESOLVED**; only claim success with fresh `n25_des.log` last anode 5V plus solver completion. User will return to ChatGPT AFTER successful code execution for matched-current, absolute QW radiation, net sidewall defects, ΔV, volume-aware scientific validation. No new school files changed this turn.

## 2026-11-16 Lee: execute guarded A0m SDE one-line donor change; run n21 only (APPROVED TEST, SCHOOL UNRUN)
- User agreed to minimal control run. Guarded terminal command **provided but not executed by GPT** for only editable `CMP_A/CMP_WU_Copy_Copy/sde_dvs.cmd`: if unique `(define NCEdge 0[.0])`, preserve timestamped backup and replace with `(define NCEdge 5.0e18)`. No changes to SDevice, carbon trap or solver. If guard says STOP request exact live `grep` result before any edits.
- User to rerun SDE to regenerate mesh, then only n21 SDevice with NtSide0/NCN0/NCGa0, Vstop5. Verify final anode at 5V and actual successful termination; compare against A0u stalled2.336V. Do not rerun all eight nodes yet.
- Actual school edit, new SDE output and n21 success NOT VERIFIED. Broad mesh coarse→fine screening remains next phase after control behavior clarified.

## 2026-11-16 Lee Project A priority changed by user: essential tests only, no extended C-norm forensics
- User requested rapid, minimal checks. Instead of continuing C-norm/mesh microdiagnostics, test a controlled A0m reference on copied experimental model. Previously recorded A0u `NCEdge=0` differs from original Si-doped Clean_nGaN `ND=5e18`; CEdge donor removal, not just lateral geometry, is a plausible reason n21 (NtSide=NCN=NCGa=0) stalls at 2.336V. **Not proven.**
- NEXT TEST **PROPOSED/UNRUN**: back up experimental SDE and restore `NCEdge=5e18` only in inner CEdge segments (Carbon OFF; NtSide=0 n21), SDE→mesh then one n21 to 5V. Compare to previous A0u failure and parent Wu 5V reference. Do not overwrite original Wu parent or reusable CMP_A template. Verify run target/last voltage and numerical success only; no broad 8-case rerun.
- Once single basic case converges, proceed Coarse Mesh noncritical bulk screening with 3nm QW/5nm Dmg local refinement, Fine Mesh validation of shortlisted candidates. Full replacement code only when editing file is actually requested and current school source available.

## 2026-11-16 Lee next: retrieve actual n21 C-norm max_error coordinates, no mesh modification yet
- Read-only baseline/A comparison succeeded as `semi437`; displayed SDevice effective solver settings identical, but mesh files differ 984164 vs 1114636 bytes (size diff 130472 bytes; not proof of mesh granularity).
- First C-norm grep inadvertently selected headers only; retrieve the **actual error rows following** the last C-norm header using awk or grep -A. Determine if error is near CEdge nGaN, QW junction or mesh interface. Only then choose minimal code/mesh fix on experimental copy. Previous n21 stalled at 2.336V and broad 8-case sweep must wait for base-case 5V. Preserve Wu baseline and first CMP_A template.

## 2026-11-16 Lee Project A n21: compare to working Wu parent and inspect error position before modifying mesh
- Confirmed actual `CMP_A/CMP_WU_Copy_Copy/pp21_des.cmd`: Grid n1_msh.tdr, Digits5, ErrRef electron/hole1e8, Iterations35, NotDamped100, coupled-init Iterations150, QS InitialStep1e-4 MinStep1e-10 MaxStep.02. n21 ends 2.336V on Newton/MinStep, not 5V. Root cause unconfirmed.
- Next READ-ONLY command: show last failing `max_error` locations in `n21_des.out`, original working `CMP_WU_Copy/pp21_des.cmd` solver/Grid settings, copied vs reference mesh files presence and dates. Then decide minimum controlled solver/mesh/physics change. Retain pristine baseline; coarsened bulk-only mesh for broad geometry screen only after n21 5V converges.

## 2026-11-16 Lee Project A next: inspect pp21 effective solver after 2.336 V stall
- n21 actual school `n21_des.log` final anode 2.336V, raw current 2.624e-12. `n21_des.out` Newton iterations>35 and MinStep 5.4037e-11 at t=0.467166 of Vstop5. Do NOT treat last TDR / process exit as 5V success. NCN0 NCGa0 NtSide0 is simplest case.
- Previous combined terminal command was inadvertently pasted twice and `tail -n 12bash` failed; effective solver settings still missing. NEXT one read-only command showing `pp21_des.cmd` Grid/Math/Solve (and ideally max_error location), then compare protected original school Wu baseline geometry+mesh+physics without modifying it. Do not rerun all 8 cases yet.
- Only after fixing n21 5V proceed with coarse-mesh geometric screening outside 3nm QW /5nm damaged lateral strips; fine-mesh convergence verification on shortlisted designs. No new code/mesh/TCAD execution in current turn.

## 2026-11-16 Lee Project A immediate n21 numerical triage — READ ONLY FIRST
- Actual school n21 SDevice log shows Newton iterations >35 then `Step-size less than MinStep (5.4037e-11)` on Nov 13 15:52. n21 screenshot NtSide=0,NCN=0,NCGa=0; program end/TDR does not prove 5V reached. Do NOT rerun all 8 or tune traps before diagnosing common base case.
- NEXT **one terminal check**: from copied `CMP_A/CMP_WU_Copy_Copy` read last `anode` rows in `n21_des.log`, last `Computing step from`/`max_error` in `n21_des.out`, and `pp21_des.cmd` Grid/Math/Solve effective options. Diagnose failing V/region and minimal mitigation. Preserve master `tmp/myproject/CMP_WU_Copy` and reusable template.
- User suggested efficient future sweep: coarse mesh on noncritical bulk, preserve local refinement through QW 3nm and damage 5nm; run one base case to 5V first, screen geometric candidates then fine-mesh convergence verification on selected candidates. NOT applied/run.

## 2026-11-13 Lee Project A immediate SDE unblock — `tP` missing initialization (OBSERVED ERROR, PATCH PROPOSED)
- Current school copied SDE `CMP_A/CMP_WU_Copy_Copy/sde_dvs.cmd` begins at `(define (seg-list)`, with no Baseline define preamble. School T-2022.03 `n1_dvs.out` directly reports `sde:eval: unbound variable: tP` (SCHEME COMMAND 4). Fix this before any SDevice/math changes; `datexcodes.txt` warnings not current fatal.
- BACK UP experiment SDE and prepend missing initialize lines (`sde:clear`; `sdegeo:set-default-boolean "ABA"`; baseline Wm=10, Wdmg=.005, tP=.120, tEBL=0, tQW=.003, tQB=.008, tN=3.9, ND=5e18, Mg=2e19, NBg=1e15, xIn=.08 and vertical coordinates, plus A-u wC=dC=.200um,NCEdge=0). These reflect archived GitHub Wu pilot and Project A first-run design; verify actual original school baseline before claiming exact parity.
- Run **SDE node only** on second editable copy; read fresh `n1_dvs.out/err`, mesh and region/doping. Only after SDE success verify actual SDevice source has 22 damage trap blocks, both CEdge CN/CGa traps for A1u, one complete Solve, resolved `@tdr@` and .par; do not touch baseline and first copy.

## 2026-11-13 Project B RESET workflow adopted — actual final school Baseline source pending upload (DECISION / NO NEW RUN)
- **USER-DIRECTED NEW WORKFLOW**: stop trial-and-error B1/Bnull numerical parameter changes; user will upload **actual final successful Baseline codes** first. Analyze source geometry/doping/MQW/damage/contacts, region-level SDevice Physics (recombination, trap, polarization, Mg incomplete ionization, thermionic), material .par, solver Math/Solve, SWB macros and actual pp/log provenance. Explicitly distinguish known source facts from literature assumptions and generated repo templates.
- Compare against earlier Project B design (B0 original damaged n25; Bnull 20nm/side GaN QW-edge replacement; B1 same region Al0.15Ga0.85N); prepare a **minimal and explicit source-level change plan first**, preserve valid Baseline 5nm damage/22 trap channels and common physics unless demonstrated material incompatibility, independent Bnull/B1 control and mesh. Do not assume the Wu GitHub PROPOSED template is identical to last school baseline.
- After user uploads actual SDE/SDevice/.par and SWB parameters, make **full Bnull/B1 decks** derived from that source; static verify region names, doping, mesh and material physics, then user runs school SWB in sequence SDE→mesh→preprocess→SDevice 5V; diagnose fresh logs and compare matched-current recombination/IV. **No baseline uploaded this turn, no code written, no school TCAD run performed; previous Bnull numerical damping proposal is not validated.**
- Worker for this turn not explicitly newly identified; record as Project B shared workflow without claiming a named person's school run.

## 2026-11-09 Lee Project A A0u/A1u full SDevice and .par delivered as PRIVATE OFFLINE CANDIDATES — NO SCHOOL TCAD RUN
- User asked to stop repeated SDE hash checks and supply **immediately pasteable full SDevice source + parameter file + explicit Workbench settings** for editable **`/user/semi/semi437/CMP_A/CMP_WU_Copy_Copy`** only. Reusable template `CMP_A/CMP_WU_Copy` and original `tmp/myproject/CMP_WU_Copy` must not be edited.
- Chat artifact **`CMP_PROJECTA_A1u_sdevice_des.cmd`**, 6,790 bytes, 259 lines, SHA256 **`a41221fb1da81414cd0659410a2985ce72f9ba06600e4aa30060bfd52803515b`**: reconstructed from GitHub Wu10 **PROPOSED template** `CMP/tcad/candidates/CMP_BASELINE_3.2.0_WU2023PHY/sdevice_des.cmd`, preserving File Grid=@tdr@, param @parameter@, electrode/global Physics, 22 original Dmg Region Traps(acceptor Ev+@TrapEt@, @NtSide@, PooleFrenkel), Plot/Math/Solve; add two extra Region Physics for `CEdgeL_nGaN`/`CEdgeR_nGaN` C_N acceptor Ev+.90 `Conc=@NCN@`, C_Ga donor Ec-.11 `Conc=@NCGa@`, σn/p1e-15. 22 baseline Dmg +2 CEdge=24 Traps blocks, 4 carbon trap species statements across sides. Static braces and exact counts PASS; **school actual copied sdevice_des.cmd was not supplied/byte-compared**, therefore reconstructed deck untested and potential divergence from school-run parameter/model remains an open risk. Do not assert school SDevice success.
- Chat artifact **`CMP_PROJECTA_A1u_sdevice.par`**, 727 bytes SHA256 **`2ba2d70db3d38b98cb25530a77f1a8a4ef9986d9b46d6050f47d9a360d70b27d`**: provisional physical settings based on GitHub Wu10 candidate: LatticeParameters x negative c axis, GaN Mg ionization E_0 .15,g4,Xsec1e-12, Thermionic Formula1, PooleFrenkel epsPF9.5. **Prefer preserve current school sdevice.par and compare first**, since actual school .par content not examined this chat.
- Chat artifact **`CMP_PROJECTA_SWB_PARAMETERS.txt`** SHA256 **`52bb45734e17fcfcda66b0ddb79ee6f736f62dc9028856c4bc2d393f04fdaaf6`**. Suggested SWB values: NtSide1e18, Vstop5, TrapEt.75, TrapSigmaN/P1e-15 (existing Wu pilot values; verify against actual school current); NEW NCN=0,NCGa=0 for A0u, NCN6e17,NCGa3e17 for A1u. SDE values wC=dC=.200µm and NCEdge0 are hardcoded, **not SWB sweep variables yet**. A0m would require SDE NCEdge5e18+remesh; A1u-D future sensitivity separate (not in this deck).
- **Important prior unresolved actual school SDE SHA** `b7734db6d65fab94e3bd138ca8e3baa5281a23ecea329509f8f148cde3e9ae64` differs from GPT full-paste 8b and Claude review18e; no CEdge mesh verification. **Next safety gate before SDevice**: check second-copy SDE syntax/mesh output and region presence, backup its SDevice before paste, then SWB preprocess and verify Grid and @NCN@/@NCGa@ resolved; do not overwrite source template or original. No new school runs or edits performed by GPT.
- Documentation references read: `CMP/references/TCAD_REFERENCE_INDEX.md`, candidate SDevice/.par + README; public Sentaurus Training sd_10 SWB macro description and sd_4/sd_16 trap syntax. Full actual T-2022.03 UG PDF inaccessible this session; parser validation still needed. Public repo holds only workflow/status/hash, no full proprietary deck.

## 2026-11-09 Lee Project A second copy SDE source HASH CHANGED to unrecognized value — OBSERVED, VALIDATION PENDING
- User terminal read-only after previously confirmed backup: `sha256sum /user/semi/semi437/CMP_A/CMP_WU_Copy_Copy/sde_dvs.cmd` -> **`b7734db6d65fab94e3bd138ca8e3baa5281a23ecea329509f8f148cde3e9ae64`**.
- Earlier source in second copy had exact original SHA **`ecbfc2ed80480c7f20ab9cd0992f553910023d8161c6f3552b130ec53571fa6f`**, and user observed backup `sde_dvs.cmd.before_CEDGE` 5125 bytes. Thus active second SDE source was modified since earlier hash. **New SHA is neither GPT later complete paste-ready 8b303e... nor Claude-reviewed 18e59...**. This does NOT establish a solver/code failure or successful complete CEdge patch; actual school contents unknown until inspection.
- GPT local rechecks: paste-ready `CMP_PROJECTA_A0u_SDE_8b303e87.cmd` exact 6255 bytes SHA8b303e...; conversion of all LF→CRLF alone gives SHAa49fae... (not reported b773), so no evidence that the difference is *only* EOL. Avoid causal claims.
- NEXT (read-only, csh-safe) in second copy only: `bash -lc 'cd /user/semi/semi437/CMP_A/CMP_WU_Copy_Copy || exit 1; echo "=== BYTES ==="; wc -c sde_dvs.cmd; echo "=== EOL NORMALIZED SHA ==="; tr -d "\r" < sde_dvs.cmd | sha256sum; echo "=== REGIONS ==="; grep -nE "CEdgeL_nGaN|CEdgeR_nGaN|CleanTop_nGaN|sde:build-mesh" sde_dvs.cmd'`. Compare EOL-normalized SHA to 8b expected, then, if still mismatch, read entire school file before execution. **NO SDE MESH/SDEVICE RUN observed**.
- Preserve first CMP_A/CMP_WU_Copy template, original tmp/myproject/CMP_WU_Copy, backup in second; A1u-D future only.

## 2026-11-09 Lee confirms CMP_A template and editable copy have byte-identical ORIGINAL SDE input — OBSERVED school SHA, NO TCAD RUN
- Actual school user terminal: `bash -lc 'cd /user/semi/semi437/CMP_A || exit 1; ls -l CMP_WU_Copy/sde_dvs.cmd CMP_WU_Copy_Copy/sde_dvs.cmd; sha256sum CMP_WU_Copy/sde_dvs.cmd CMP_WU_Copy_Copy/sde_dvs.cmd'`.
- BOTH `CMP_A/CMP_WU_Copy/sde_dvs.cmd` (preserved template) and `CMP_A/CMP_WU_Copy_Copy/sde_dvs.cmd` (designated editable A run) existed, 5125 bytes each, mtime Nov 3 21:38, identical SHA-256 **`ecbfc2ed80480c7f20ab9cd0992f553910023d8161c6f3552b130ec53571fa6f`**.
- Therefore second copy is **still original Wu-copy SDE**, no Carbon CEdge SDE applied as of this shell output; prior version designation (Claude-reviewed 18e vs later paste-ready 8b) must be chosen explicitly. SDE source identity only; other files/meshes/SDevice node and source equality NOT established. **No school TCAD or code edit observed.**
- **NEXT:** backup **ONLY second** SDE in `CMP_A/CMP_WU_Copy_Copy`, paste a single versioned CEdge A0u SDE into same second SWB input, verify sha, then SDE-only run and TDR region/doping/contacts/mesh. Never edit first `CMP_A/CMP_WU_Copy` nor preserved `tmp/myproject/CMP_WU_Copy`. Carbon traps absent until SDevice phase; A1u-D still future representative sensitivity.

## 2026-11-09 Project Bnull school Newton stagnation diagnosed; QS damping-only trial PROPOSED/UNRUN
- **OBSERVED actual user school output, project `CMP_WU_ProjectB`**: `sdevice_des.cmd` Math = Extrapolate/Derivatives/RelErrControl/Digits5/ErrRef(Electron,Hole)=1e8/Iterations35/NotDamped100. Solve initial Poisson150, coupled150; Quasistationary InitialStep1e-4 MinStep1e-10 MaxStep.02 Increment1.25 Decrement2, Vstop goal, Coupled without local options.
- **OBSERVED solver `n25_des.out` 17:34:10 KST**: iterations26..35 error remains ~3.47-3.49 (>1) and RHS ~4.8e-3, electron C-norm max_error ~3.8e-3 at x=.139um,y=0, alternate updates; 35 iterations -> '#iterations larger than 35', then 'Step-size less than MinStep (5.7456e-11)'. 'simulation finished' is process exit, **NOT 5V success**. Prior n25 last-anode ~1.892V remains last known operating point.
- **PROPOSED minimal Bnull-only numeric trial**: preserve entire deck, original n21/n25 common Baseline, all 22 damage traps/physics/geometry/contacts and Math. Change ONLY the Quasistationary inner `Coupled { Poisson Electron Hole }` to `Coupled(Iterations=50 LineSearchDamping=0.01) { Poisson Electron Hole }`; backup source first, check exactly one matching line, regenerate SWB pp25, rerun n25 and verify last anode at 5V/done. No runtime result yet; if still fails inspect interface/mesh near x=.139/y=0. Source original NOT copied into public GitHub.
- B1 ALBARRIER separately has resolved `Grid="n1_msh.tdr"` in pp25 but still requires solver rerun/5V verification.

## 2026-11-09 이택규 Project A experiment naming / template preservation — USER DECIDED, NO TCAD RUN
- **User screenshot / explicit instruction:** SWB root `/user/semi/semi437/CMP_A` has two experiment entries `CMP_WU_Copy` (blue selected) and **`CMP_WU_Copy_Copy`** (underneath). Worker will **PRESERVE `CMP_A/CMP_WU_Copy` as reusable unchanged template** for repeated copying and will **EDIT ONLY `CMP_A/CMP_WU_Copy_Copy`** as active Project A candidate. They report both presently same; this equality is USER-REPORTED, no new disk diff/hash run yet.
- **Correction:** Earlier GPT instructions to replace SDE under `/user/semi/semi437/CMP_A/CMP_WU_Copy` are now superseded; DO NOT paste into that first template. Also preserve original `/user/semi/semi437/tmp/myproject/CMP_WU_Copy` and n21/n25 results. Nominal second experiment filesystem path `/user/semi/semi437/CMP_A/CMP_WU_Copy_Copy/sde_dvs.cmd` is INFERRED FROM SWB LABEL and requires school file existence verification before edits.
- NEXT ONE READ-ONLY: check both `CMP_A/CMP_WU_Copy/sde_dvs.cmd` and `CMP_A/CMP_WU_Copy_Copy/sde_dvs.cmd` exist; calculate sha256 and `diff -q` to verify source identity. Then backup only **second** input and paste one explicitly selected SDE candidate SHA; run only second experiment's SDE node; check 36 regions, CEdge Si0, mesh. Do not run SDevice or claim physical improvement. Claude reviewed 18e candidate, later paste-ready 8b differs; choose hash deliberately.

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

## 2026-11-09 JuSubin B1 stale pp25 proven by filesystem timestamps; PREPROCESS-FIRST gate (OBSERVED)
- Actual school CMP_WU_ALBARRIER/sdevice_des.cmd: mtime 2026-11-09 18:16:28 +0900, size 6348 B; head starts full candidate header + File { Grid="@tdr@" } (lines11-12). Repaired source persisted.
- Actual CMP_WU_ALBARRIER/pp25_des.cmd: mtime 18:15:41 +0900, size 2425 B; begins Physics (Region="DmgL_QW3") and has NO File/Grid block. Preprocessed deck predates restored source by ~47 seconds. Corresponding 18:15:43 n25 run fatal Couldn't find name for geometry file ! came from OLD preprocessing, NOT proof current repaired source fails.
- Next: force SWB preprocessing using Project > Operations > Preprocess (Ctrl+P), or Editable run dialog Preprocess, then run (NOT Just run, do not preprocess). Check newly generated pp25_des.cmd timestamp and Grid="n1_msh.tdr" BEFORE invoking SDevice solver. If still no File/Grid check actual SWB input mapping and preprocessor.log; do not edit generated pp or original baseline.
- No new school preprocessing or solver result yet. Bnull CMP_WU_ProjectB 1.892V Newton MinStep separate blocker remains.

## 2026-11-09 JuSubin B1 ALBARRIER: restored SDevice but latest SWB n25 STILL missing Grid (OBSERVED)
- Actual school user terminal AFTER earlier guarded `RESTORE COMPLETE`: `grep -n "Grid=" CMP_WU_ALBARRIER/pp25_des.cmd` prints NO MATCH, `n25_des.log` has NO anode line, `n25_des.out` ends `Couldn't find name for geometry file !` at 18:15:43 KST. It is confirmed only that the **preprocessed deck still has no Grid**, not that the previously restored source still exists or not. Earlier restored `sdevice_des.cmd` did pass File/Grid/22Trap/3Mg checks before SWB reopening; cannot infer why SWB subsequently has a bad preprocessed deck without new source/header/mtime inspection.
- Root-cause fork: (A) actual `sdevice_des.cmd` reverted/truncated on SWB load/save, or (B) current source contains File/Grid but SWB preprocessing read a stale/different tool input or failed to update `pp25_des.cmd`. Workbench official docs: Tool > Edit Input > Commands chooses instance's command file; `@tdr@` should resolve to upstream mesh. Never edit generated `pp25_des.cmd` as permanent fix.
- NEXT read-only inspect `sdevice_des.cmd` and `pp25_des.cmd` timestamps/size/first 18 lines and count `File/Grid`; compare other `*des.cmd` candidates in this copied project. Then fix source selection/overwrite without changing device physics. No new SDE, physics, or SDevice success proven. Bnull 1.892V Newton issue remains separate.

## 2026-11-09 Lee requests whole-file paste-ready Project A SDE rather than snippets — OFFLINE ARTIFACT ONLY
- User: Wu-copy based Project A SWB project already exists, wants directly pasteable **complete code**; can supply specific current server SDevice/PAR when needed.
- Assistant wrote complete private-chat SDE A0u deck `CMP_PROJECTA_1.0.0_CEDGE_sde_dvs.cmd` from exact school SDE text user pasted (not from reconstructed GitHub candidate): 6,255 bytes/157 lines/SHA256 `8b303e8701930f1eb55e36bcb583d18dd2ad0c744f9b1513aa1e067316b9aa97`; delivered as sandbox artifact + full chat code block. This **replaces SDE input in existing Project A copy only**, not original school Wu Baseline. SDE intentionally models GaN CEdge Si-OFF but NO C_N/C_Ga traps until later SDevice deck update.
- Offline static verification: Scheme parentheses balanced; 6 nGaN disjoint rectangles cover total 39 µm²; expected total 36 regions (33−3+6), Dmg 22 expected; 200nm left/right CEdge, mesh max10nm/min2nm. Original 5nm Dmg, contact positions, stack and baseline mesh windows preserved. NOT YET checked on T-2022.03 simulator/SVisual and not proof of physical benefit.
- Safe next: user replace `/user/semi/semi437/CMP_A/CMP_WU_Copy/sde_dvs.cmd` via SWB SDE Input Editor ONLY after backup, run SDE only; inspect region names, Si doping, and node mesh. For SDevice full-file follow-up request the **actual Project A copied** `sdevice_des.cmd` and `sdevice.par` before any replacement to preserve Mg mapping, all 22 Dmg traps, and @tdr@ binding; don't use old GitHub candidate to overwrite school SDevice.
- Proprietary Synopsys deck not committed to public GitHub; no school simulation or files modified by assistant.

## 2026-11-09 JuSubin B1 ALBARRIER SDevice full-source restoration COMPLETED ON SCHOOL (OBSERVED TERMINAL), solver rerun pending
- Worker pasted actual school terminal output from guarded Bash restore command. Input: untouched `CMP_WU_Copy/sdevice_des.cmd` as source, truncated `CMP_WU_ALBARRIER/sdevice_des.cmd` as destination, destination backup created with timestamp. Command returned `RESTORE COMPLETE`; output `RESTORED HEADER` begins with candidate comment then `File {` and `Grid="@tdr@"`. `grep -n "IncompleteIonization("` returned 3 region-scoped Mg declarations (lines 35,39,48). `grep -c "Traps("` returned 22. Script's guarded checks also passed (source File, baseline 22 traps/1 global ionization, generated full source File/Grid/22 traps/3 Mg).
- Thus **B1 actual school SDevice source was repaired**, unlike prior GUI paste attempts. Still NOT YET verified that Workbench preprocessing produced proper `pp25_des.cmd` Grid=`n1_msh.tdr`, that SDevice runs without new error, or that 5V was reached. School project folder names unchanged.
- NEXT: reopen school copied `CMP_WU_ALBARRIER`, avoid saving stale GUI editor buffer; run/preprocess n25 for NtSide1e18 Vstop5 and inspect `pp25_des.cmd` Grid and `n25_des.out`/log; do NOT claim successful simulation until 5V and done verified. Preserve original `CMP_WU_Copy` and Bnull separate Newton nonconvergence blocker (1.892V).

## 2026-11-09 JuSubin: ALBARRIER full-code paste STILL not persisted, missing File/Grid error reproduced (OBSERVED)
- User provided NEW read-only terminal evidence after 18:08 SDevice failure: `CMP_WU_ALBARRIER/sdevice_des.cmd` STILL starts directly at `Physics (Region="DmgL_QW3") {` and generated `pp25_des.cmd` STILL starts identically. `n25_des.out` line 544 + `n25_des.err` end both say `Couldn't find name for geometry file !`. Thus attempted full-code restore did not persist to actual source, and Workbench preprocessor regenerated same truncated deck. Prior source backup/edited GUI cannot be assumed successful. `n1_msh.tdr` was already verified present (1.4MB).
- Root cause CONFIRMED: SDevice source missing top-level File/Grid due truncation. This particular error is not an AlGaN model failure, not a missing physical mesh file, not a converged attempt. Relative Bnull 1.892V Newton stop remains separate.
- NEXT PROPOSED: close any SWB source editor; **server-side guarded restoration** of copied B1 source only from complete untouched school `CMP_WU_Copy/sdevice_des.cmd`: check baseline header `File {`, 22 Traps, one global Mg ionization; backup truncated B1 file; generate temporary full source with original global Mg Ionization removed and identical ionization inserted only to Clean_pGaN, DmgL_pGaN, DmgR_pGaN; validate 22 Traps/3 region declarations/File/Grid; atomically replace only `CMP_WU_ALBARRIER/sdevice_des.cmd`. Do NOT alter original CMP_WU_Copy or SDE/mesh/par. Reopen SWB and preprocess; check `pp25_des.cmd` includes resolved Grid=\"n1_msh.tdr\" BEFORE SDevice n25 re-run. Stop if source verification fails.
- This response provides shell remediation only; no command executed on school server by AI, no school success established.

## 2026-11-09 Lee Project A full school SDE source diff verified; A0u 200nm×200nm SDE candidate prepared OFFLINE — PROPOSED/UNRUN
- **OBSERVED from user's school terminal:** `diff -q /user/semi/semi437/tmp/myproject/CMP_WU_Copy/sde_dvs.cmd /user/semi/semi437/CMP_A/CMP_WU_Copy/sde_dvs.cmd` produced no differences; user pasted full content of copied `CMP_A/CMP_WU_Copy/sde_dvs.cmd`. Verified source dimensions Wm10.0, Wdmg.005, tP.120, tEBL0, tQW.003, tQB.008, tN3.900; original `add-layer` makes 11×3 = 33 region pattern; `Clean_nGaN` initially receives region nSiliconActiveConcentration5e18.
- **PROPOSED (offline file prepared, NOT on school):** first-stage SDE-only A0u 200nm×200nm geometry draft `CMP_PROJECTA_1.0.0_CEDGE_sde_dvs.cmd` provided privately in chat; SHA256 `18e59e5e62e7ae0fdec94197cc2cbabf13fceb115dae57e2b35b5e527b0b6c56`. Keeps original all non-nGaN layers, contacts, DmgL/R names+doping and mesh; replaces original Clean_nGaN with 4 **disjoint** parts: CEdgeL x.172..372/y.005..205 Si0; CleanTop x.172..372/y.205..9.795 SiND; CEdgeR x.172..372/y9.795..9.995 Si0; lower Clean_nGaN x.372..4.072/y.005..9.995 SiND, plus untouched DmgL/R nGaN full-depth. Adds Ref.CEdge mesh max10nm/min2nm both strips. Expected total regions=36, 22 original Dmg regions preserved. Offline static checks parentheses balanced, nonoverlap of rectangles, total area exactly39 µm². **No real T-2022.03 SDE/mesh/physics run, no physical improvement verified**.
- This is initially **A0u geometry Si-off Carbon traps zero**, not A1u. Actual C_N=6e17 Ev+.9 acceptor / C_Ga=3e17 Ec-.11 donor, both σn/p1e-15cm² must be separately added to Project A SDevice Region Physics later with T-2022.03 syntax validation. Do not claim adding SDE region equals applying carbon.
- **NEXT user action:** in Project A SWB copy only, open its SDE input, replace with private candidate or apply two explained changes, run **SDE only**, inspect mesh TDR/SVisual 36 regions/22 Dmg/Si0 CEdges/contacts. Check new SDE→SDevice node association before future SDevice runs to avoid invalid `Grid=@tdr@`. Preserve original `/tmp/myproject/CMP_WU_Copy`, original n21/n25. A0m regression, A0u, A1u controls and FULL/HALF gate remain to do.
- Official documentation index reviewed: `CMP/references/TCAD_REFERENCE_INDEX.md`; no claim of full guide PDF contents re-read in this chat. Code published only as private chat attachment, not public GitHub due proprietary syntax policy.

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

## 2026-11-09 Lee school Wu10 SDE source inventory verified — OBSERVED READ-ONLY, NO SOURCE CHANGE
- 이택규 provided literal `bash -lc` output from active school `/user/semi/semi437/tmp/myproject/CMP_WU_Copy`: existing `sde_dvs.cmd` (5125 bytes; Nov 3 21:38), `pp1_dvs.cmd` (5121 bytes; Nov 3 23:16), `n1_msh.tdr` (984164 bytes; Nov 3 23:17), `pp25_des.cmd` (5714 bytes), `pp25_des.par` (767 bytes; both Nov 3 23:58). File existence verified only; current run success/reuse or byte equality NOT newly verified.
- From school `grep -nE`: Wm10.0µm, Wdmg.005µm, tP.120µm pilot, tEBL0µm pilot, tQW.003µm, tQB.008µm, tN3.900µm, 4 QWs; `DmgL`/Clean/`DmgR` lateral partition, nSi placed via `nSiliconActiveConcentration` in source. Derived 5QB×.008+4QW×.003=.052µm; nominal nGaN begins x=.172µm, consistent with Project A x target. No evidence for exact Wu EBL.
- School source file sizes differ between original `sde_dvs.cmd` and preprocessed `pp1_dvs.cmd`, and from GitHub candidate; do NOT assert byte-identical source based on grep. NEXT read full original SDE text and check new Project A naming collision; then isolated named SWB copy with mesh-generation dependency, first 200×200nm A0m/A0u/A1u SDE pilot. Preserve all original n21/n25/mesh.
- No code copied/edited, no new run, no FULL/HALF equivalence test.

## 2026-11-09 JuSubin Project B school logs clarify TWO DISTINCT BLOCKERS (READ-ONLY OBSERVED)
- Worker 주수빈 supplied direct shell output for two actual school folders. **B1 `CMP_WU_ALBARRIER/n25_des.out`** now ends with `Couldn't find name for geometry file !`; same text occurs in `n25_des.err`. Thus previous AlGaN Mg missing-ionization fatal is not observed in this latest run; SDevice fails before reading mesh, so B1 transport/5V not evaluated. Likely Workbench Grid=@tdr@ resolving to missing/unbound mesh, but actual `pp25_des.cmd` Grid and mesh file must be inspected before asserting root cause/patching.
- **Bnull school `CMP_WU_ProjectB/n25_des.out`** reached coupled Newton step but `#iterations larger than 35`, then `Step-size less than MinStep (5.7456e-11)`. It wrote n25_des.tdr and printed `Sentaurus Device simulation finished`, which is PROCESS exit, NOT a confirmed 5V DC sweep completion. Last reached anode voltage and BGuard mesh/region presence are not known. n25_des.err displayed InGaN eDOSMass/hDOSMass interpolation notes, not shown to be fatal.
- These are **different errors**, not shared Mg issue; no new simulations or changed source in this reading. Avoid MinStep/physics edits without evidence.
- NEXT read-only for each branch: inspect preprocessed `pp25_des.cmd` File Grid mapping, list actual `*_msh.tdr` files and SWB SDE dependency for B1; for Bnull inspect last n25_des.log anode voltage, whether BGuardL/R appears in generated mesh/log and last failed t/V; then minimal fix and rerun separately. Preserve original `CMP_WU_Copy`.

## 2026-11-09 JuSubin — Both Project B branches have SDevice failures (GANNULL first run; ALBARRIER retry)
- OBSERVED/USER-REPORTED: copied school B1 ALBARRIER SDevice n25 failed again after previously proposed pGaN-only Mg IncompleteIonization modification. SWB project log only says failed/exit(), not fatal solver reason. User additionally reports GANNULL initial unmodified SDevice run failed; its first fatal message/node details are not yet available.
- Important: do NOT assume GANNULL failure shares ALBARRIER AlGaN Mg ionization cause. Bnull guard material is GaN; source/log needed for separate diagnosis. Prior project screenshot proves B1 failure but not pGaN-only fix correctness.
- No new source modifications or successful simulations in this update.
- NEXT read-only inspect the latest n25_des.out, n25_des.err and n25_des.log (or actual failing SDevice node) for BOTH independent SWB project directories, compare first fatal lines; do not change device physics until actual causes identified.

## 2026-11-09 JuSubin Project B1 first school SDevice Mg ionization failure and proposed source fix — NO SUCCESSFUL RERUN
- OBSERVED screenshot: school CMP_WU_ALBARRIER SDevice n25_des.out fails material initialization: The doping species MagnesiumActiveConcentration has no incomplete ionization parameters in the parameter file (region BGuardL_Barrier1, material AlGaN). Visible datexcodes.txt variable redefined lines in n25_des.err and license expiry warnings are separately noted, not yet proven fatal.
- Diagnosis: original B1 code globally enabled IncompleteIonization for MagnesiumActiveConcentration, while sdevice.par defines Mg Ionization Species only within GaN. Adding undoped AlGaN BGuard regions reveals mismatch. Root cause based on screenshot and supplied source, NOT yet confirmed via new preprocessed school deck.
- PROPOSED minimal repair: remove global Mg IncompleteIonization, enable same model in only three pGaN regions Clean_pGaN, DmgL_pGaN, DmgR_pGaN. Preserve all 22 original damaged region traps and existing SDE, SDevice solver, polarization, Thermionic and sdevice.par. No fabricated AlGaN Mg constants.
- LOCALLY OBSERVED: 2 corrected full SDevice source files in original conversation, bundled ProjectB_MgIonization_Fix_20261109.zip SHA256 cafbd5b78b6177fd771fba99718882047705bddeccab063d430ca6d85a3ad859. Static checks PASS (3 region-only Mg declarations, 22 unchanged Traps); actual school T-2022.03 SDevice retry PENDING. The ZIP is user-chat-only, NOT uploaded to public GitHub because proprietary Sentaurus commands are excluded.
- Next: replace SDevice input of independent school CMP_WU_ALBARRIER copy with corrected file, re-run only n25; inspect fresh out/err/log for first failure or 5V completion. Baseline original must remain unchanged. Bnull should apply the same correction before its first solver run.

## 2026-11-09 Lee Project A FULL/HALF optimization comparability question — PROPOSED, NO RUN
- 이택규: FULL vs HALF에서 최적 가로/세로 Carbon 위치가 달라질 수 있다는 우려 제기. **실제 차이 측정 없음**, 지오메트리/경계조건/전류정규화/mesh 동등성 검증 전 유불리 판단 금지.
- Proposal: exact Wu10 FULL n25 parent에서 중앙 y=5um 대칭 HALF를 신규 파생(외측 Damage 한 개 보존, 중앙에 물리적 Damage 넣지 않음), FULL/HALF n25, A0u, A1u 200x200nm를 같은 J 및 정규화 ROI 비교. 일치 시 HALF로 50nm coarse→10nm fine 탐색, shortlist FULL 재검증. 기존 Kou/과거 HALF 모델 혼용 금지.
- Detailed protocol: CMP/PROJECT_A_WU10_SWEEP_PLAN_20261109.md. Source/mesh/solver 미변경.

## 2026-11-09 JuSubin Project B — NEXT EXECUTION (source ZIP ready; school not run)
- Chat-provided `CMP_ProjectB_B1_Bnull_Wu10_FirstRun_20261109.zip`: 2 versioned input source bundles for Bnull GaN and B1 Al0.15Ga0.85N 20nm guard, 51 expected regions, local guard refinement max x1nm/y2nm, 22 Dmg traps preserved. Static source & Tcl mock passed, NOT a SWB importable project or school-tested model.
- P0: copy (never overwrite) school `CMP_WU_Copy` into separate `CMP_PROJECTB_1.0.0_GANNULL` and `CMP_PROJECTB_1.0.0_ALBARRIER` after checking collisions. Use SWB-native input filenames and case contents. Keep root source/pp generated files/mesh of original untouched.
- P1: Bnull SDE-only → SVisual mesh 51 regions, 22 Dmg, x[.120,.172]um, y[.005,.025]/[9.975,9.995], guard=GaN, 4 intact InGaN centers; then B1 SDE-only, guard=AlGaN x=0.15, both contacts and 5nm damage correct. Examine actual log for mesh/region errors before invoking SDevice.
- P2: if both SDE verified, each 5V NtSide=1e18 Trap ON SDevice; obtain end log errors and spatial TDR/PLT; then same-current n25/Bnull/B1 I-V, absolute QW Rad/SRH/Auger and correctly defined net damage trap pair loss. Raw 2D J formula requires AreaFactor/unit confirmation. No result invented.
- Remaining blocker: no school generated pp/mesh read-only diff; new school TCAD execution not yet performed. ZIP in chat only; avoid pushing proprietary sources to public GitHub.

## NEXT — 2026-11-09 Lee Project A coarse/fine geometry optimization planning — PROPOSED, NO TCAD RUN
- 이택규 제안: 기존 Wu10um GaN:C A-u 설계를 가로/세로 3단계로 탐색할 때 50nm coarse sweep 후 성능 좋은 구간에서 10nm fine sweep 진행. 각 축 독립 탐색 뒤 우수 후보 결합도 실험; 독립 최적을 합쳐도 결합 최적임은 보장되지 않음.
- Assistant illustrative scan: w,d=50..400nm 50nm step, other dimension 200nm fixed; 8+8-1=15 unique coarse A1u geometries. Fine example ±40nm step10 around each coarse best, up to 16 new axial structures; 2x2 combos max4 new; conditional cap 35 unique A1u geometries. **Exact bounds and max cases remain PROPOSED**, user only specified resolution strategy.
- Preserve unchanged n25 Trap ON 5nm Damage / no carbon-parameter change; A0u Si-off carbon-zero controls required on shortlisted/final geometry and n25 reference; matched-current absolute QW Radiative, net sidewall trap loss, Vf evaluate. **No code/mesh/simulation/claimed performance**.
- Plan: `CMP/PROJECT_A_WU10_SWEEP_PLAN_20261109.md`; before run source preflight `CMP_WU_Copy` actual SDE and independent copy, geometry/mesh proof.

## 2026-11-08 JuSubin — 사용자 삽입 슬라이드 반영된 4차 발표 24장 최신본 확보
- **LATEST PPT**: `CMP_4차발표_최종디자인통일_SDE영역표시.pptx` (채팅 파일 제공, GitHub 바이너리 미업로드). 직접 추가된 6/8장 리디자인과 1~24 페이지, Fig1~12 통일; 컴퓨터 렌더/슬라이드 overflow 검사 완료. 이전 18장 및 24장 초안은 참고용으로 유지.
- **A/B 그림은 미실행 구조를 그림으로 속이지 않는 주석**: 실제 Baseline SDE/SVisual 업로드 이미지 위 A(16장) GaN:C 양측 200×200nm 예정 영역, B(19장) MQW 측면 AlGaN 내부20nm 예정 영역 + 기존 Dmg5nm 보존을 PPT 편집 가능 박스로 표시. A/B 코드/mesh/run 여전히 없음.
- **NEXT**: 학교 Project A/B 각각 SDE geometry+mesh를 독립 실제 실행한 뒤 해당 사진을 진짜 모델 결과로 교체할 것. 발표 전에 기존 n21/n25 학교 수치, Wu EBL0 pilot 가정, 조건부 J 보간, IQE 아직 미검증 구분을 마지막으로 확인. 사용자 새 발표 슬라이드 재구성을 추가로 요구한 것은 없으며 현재 artifact 준비 완료.

## 2026-11-08 — 4차 발표 새 박상현 과제형식 PPT 제작 완료; 원본 TCAD Figure만 교체 필요
- 주수빈이 제공한 `1주차_meeting_박상현.pptx`의 12–20장 **과제 파트**만 참고해 18장 시각 중심 발표로 재작성. 파란 그라데이션/주황 제목, 위 2줄 요약+큰 그래프+소형 숫자패널. 실제 학교 n21/n25 값으로 만든 재도표를 명확히 식별했으며 새로운 A/B 실측 없음.
- 채팅 산출물: `CMP_4차발표_박상현과제형식_시각중심_개정.pptx`. 사용자의 이전 H조 템플릿 20장 버전보다 이번 파일이 최신.
- NEXT: (1) SDE Material/Doping 원본 이미지, (2) n21/n25 I-V 원본, (3) n25 eGapStates/Trap SVisual 확대 캡처 삽입, (4) 발표 전에 Wu EBL0 pilot/2D J conditional/IQE 미검증 등 수치 출처 최종 점검. 연구 실행/코드 상태 변경 없음.

## 2026-11-08 JuSubin fourth presentation PPT pending senior reference template; B1+Bnull now user CONFIRMED
1. **Architecture choice resolved:** B1 internal AlGaN xAl0.15 20nm per side across 52nm MQW/QB stack; Bnull same QW loss via GaN replacement required. Preserve original n25 damaged 5nm, compare matched absolute current, QW Rad, net trap-pair loss, ΔV, 0.4% projected QW width change; do not call Bnull perfectly inert.
2. **NEXT USER INPUT:** senior SNU undergraduate-research slide deck uploaded in chat, not available yet. Inspect *actual slides* for design, font, title/body/figure sizes, visual grid, figure captions and citations, style before drafting new PPT.
3. Build 4th presentation: (i) prior multi-paper baseline problem/motivation, (ii) Wu 2023 single-primary-reference working baseline; first/second slide baseline table of actual/pilot distinctions, (iii) real SDE/SVisual source evidence & n21/n25 Trap OFF/ON 5V and low-J I–V/∆V, 5V QW Rad/eGap with caveat no same-J optical IQE result, (iv) Project A Cao/Richter GaN:C values + coordinates and controls, (v) Project B WuY2022/Furtmayr/Baek AlGaN x.15 20nm coords/Bnull and active-volume confound, (vi) execution plan. Professor: no AI generated device images; only actual TCAD raw screenshots/plots or empty labeled placeholders, figures from cited papers allowed with source labeling.
4. User's school original sde/pp1/mesh unavailable; never depict GitHub 3.2 proposed code as actual final school validated image. PPT/file not yet created, no school code/run.
## 2026-11-08 Project B design challenge before code — replacement vs additive shell methodology
- JuSubin questioned B1's InGaN/QW edge material replacement. **METHODOLOGICAL FINDING:** addition-only is NOT required for valid device comparisons; A itself changes Si donor. However B1 (20nm each side×9 MQW/QB layers) replaces 40nm (=0.4% of 10µm) InGaN QW projected width and introduces AlGaN band/polarization interfaces. `Bnull` matched-width GaN replacement is necessary but is not a perfect inert placebo. See `CMP/PROJECT_B_REPLACEMENT_VS_ADDITIVE_COMPARISON_REVIEW_20261108.md`.
- Exterior AlGaN shell would leave InGaN intact but lie outside ORIGINAL Dmg5nm and NOT guarantee barrier between QW core and inner trapped region; preserving emitter volume changes the mechanism/geometry. QB-only AlGaN edge modifies original QB rather than MQW InGaN, but barrier discontinuous through QWs. Surface dielectric passivation requires different defect physics. Do not silently switch B1 to exterior shell or claim it is equivalent.
- **NEXT:** prior to coding B, choose/report intended physics: (1) retained initial B1 internal replacement with Baseline+Bnull and same-J absolute optical/net trap-loss benchmarks, or (2) alternate emitter-preserving external shell/passivation or QB-only hypothesis with a new, explicitly recorded design/revised controls. Preserve design freeze v1.0 historically; no code/run yet. Project A stays A-u unless new user direction.

## 2026-11-08 NEXT after JuSubin initial A/B design freeze: code drafting from recovered Wu SDE, do not touch parent
- **DESIGN VALUES APPROVED FOR FIRST CODE VERSION** in `CMP/PROJECT_AB_WU10_DESIGN_FREEZE_20261108.md`. A: 200×200nm Si-off C-edge in upper nGaN both sides, CN6e17/CGa3e17 Ev+.9/Ec-.11 sigmas1e-15, C_total1e19 nominal metadata; B: inside original 5nm Dmg, Al0.15Ga0.85N lateral20nm per side across x.120-.172 MQW+QB; control Bnull same host QW-edge replacement with GaN. All earlier baseline physics untouched. DOE candidates not yet run.
- **NEXT SOURCE/CODE TASK:** obtain fresh repo Wu3.2 `sde_dvs.cmd`, `sdevice_des.cmd`, `sdevice.par`, write independent versioned `CMP_PROJECTA_1.0.0_CEDGE`, `CMP_PROJECTB_1.0.0_ALBARRIER` source *candidates* (check collision server and names). Do not claim production school files identical to repo 3.2 or silently overwrite school `CMP_WU_Copy`. A split original Clean_nGaN to4 non-overlap rectangles (36 total expected); B split 9 Clean QB/QW layers to3 each (51 expected) leaving Dmg names/physics intact. Add local refinement A first target maxXY10nm, B maxX1nm maxY2nm; check exact source doping, AlGaN material interpolation, strain/polarization/thermionic interfaces, Mg mapping and regions.
- **SCHOOL WHEN AVAILABLE:** read-only compare hash/diff current school sde/pp/mesh/datexcodes; SDE-only independent geometry+mesh validation first. Then authorized minimal control SDevice runs damaged n25 source vs A0u/A1u and Bnull/B1 at matched conditional stripe J~10A/cm² (correct current unit before claiming absolute J). Judge absolute QW Rad, one correct net trap pair loss, lateral e/h current, Vf, QW surviving active volume, not only fixed-V terminal current. No simulations/source edits in freeze session.

## 2026-11-08 SOURCE RECOVERY — Wu3.2 candidate SDE found, use to review A/B now, exact school pp1 still absent
- Full GitHub tree scan found `CMP/tcad/candidates/CMP_BASELINE_3.2.0_WU2023PHY/sde_dvs.cmd` (and SDevice/par/README), plus older Wu3.0 candidate. Earlier conclusion of 'no Wu SDE source in GitHub' was **too broad and corrected**; old filenames were under **`tcad/candidates/`** not `tcad/CURRENT/`.
- Source directly reveals 33 region names via 11 vertical layers × `DmgL/Clean/DmgR` and actual Ref.All/MQW/Edge mesh declarations. School's old actual pp1 excerpts match parameters, but no school-generated pp1 or mesh file exists in GitHub; current school exact source provenance inaccessible.
- Engineering region fit: A newly split inside `Clean_nGaN` (x.172-.372, y .005-.205 &9.795-9.995); B split inside `Clean_QW1..4`+`Clean_Barrier0..4` (x.120-.172, y .005-.025 &9.975-9.995). Existing Ref.Edge window **only** 5nm damage; 20nm B guard and A new internal interfaces require new refinement. No new region already present.
- Next after user confirmation of paper-based proposals: draft isolated A/B derived SDE changes from recovered candidate with explicit region/mesh and maintain local copy provenance; actual school final pp1/datexcodes/source diff and SDE+mesh smoke when campus available. Preserve `CMP_WU_Copy` outputs; do not falsely assert byte identity or code already modified.

## 2026-11-08 Wu A/B geometry audit: historical stack fits proposals; latest school sources and new mesh still MISSING
- Source audit `CMP/PROJECT_AB_WU_SDE_GEOMETRY_AUDIT_20261108.md` reuses real archived Wu `pp1_dvs.cmd` lines and n1_msh/n21/n25 region observations; attempted GitHub live school source paths NOT_FOUND. **Do not describe as direct read of current school sde_dvs.cmd/pp1_dvs.cmd.**
- Histor. x coordinate: 0-.12 pGaN; .12-.172 5 QB/4 QWs; .172-4.072 nGaN; full y0..10um, damaged y0..005 and9.995..10. Proposed A (.172..372 x, .005..205 and9.795..9.995 y) is inside nGaN; B (.120..172 x, .005..025 and9.975..9.995 y) intersects 9 intended MQW-stack layers while leaving 5nm damage untouched. Both only PROPOSED before user approval.
- **NEXT ONE:** user school read-only provide *complete* actual `CMP_WU_Copy/sde_dvs.cmd` and `pp1_dvs.cmd` (plus stat/sha and `n1_msh.tdr` SVisual mesh or mesh log) for strict Region names/coordinate contacts/doping/refinement verification. THEN user approve A/B widths/concentrations and independently clone SDE-only. No edits to parent or unapproved solver.

## 2026-11-08 Project A/B literature analysis complete; proposed numerical/region design is NOT YET FINAL
- READ research matrix `CMP/PROJECT_AB_LITERATURE_PARAMETERS_REVIEW_20261108.md`: PRIMARY verified Cao GaN:C C_total1e19 distinct active C_N values6e16..6e18, C_Ga0.5C_N, Ev+.9/Ec-.11 sigma1e-15; Richter carbon high-resistivity (different bulk GaN). B Furtmayr/2022-Wu nanowire AlGaN shell x~.15, Baek vertical AlInGaN EBL17/45nm and Gong vertical AlGaN interlayer1nm are **not direct lateral width prescriptions**.
- **PROPOSED A first model:** GaN:C nGaN side guard, Si removed main, total C1e19, C_N6e17/C_Ga3e17, width0.2um per side, vertical x=.172..372um; do not change Dmg5nm, compare Aref/A0m/A0u/A1u then higher-CN only if necessary. Values from materials paper, WIDTH DEPTH modeled guesses needing user agreement.
- **PROPOSED B first model:** xAl.15 AlGaN, nominal undoped, width20nm immediately inward of each damage strip, vertical x=.120..172um across QW+barriers; no support for 20nm from cited papers. Bnull xAl0 same replacement isolates Al from lost QW InGaN width ~0.4%; optional xAl .10 after evidence. Need explicit lateral interior replacement vs external shell decision; do not transplant Kou Bspan3 blindly.
- NEXT: read current school `CMP_WU_Copy` exact SDE/pp CMD/PAR and existing material/Piezo implementation read-only; confirm actual X/Y coordinates, 5nm Dmg and active MQW region, then agree A/B candidate numbers/geometry (still PROPOSED). Only then separate versioned clones and SDE-only smoke; no new SDevice unless authorized. Preserve historical A/B/OFF/ON inputs/results, matched-J optical gate later.
- DO NOT claim any proposed dimension, resistance, EQE/IQE gain or underlying exact lateral transport was proven by cited papers.

## 2026-11-08 JuSubin ordered workflow: Trap ON baseline diagnosis -> A/B dimensions & material numbers -> source changes
- **STEP 1 REVIEWED (no new execution):** compile verified Wu `CMP_WU_Copy` NtSide1e18 ON vs 0 OFF behavior, effect magnitudes and unresolved mechanism. Source-attributed full table: `CMP/BASELINE_TRAP_ON_DIAGNOSIS_20261108.md`. Key: low-J electrical current suppression at fixed OFF voltage (1A/cm² -77.79%,10A/cm² -89.35%) and same-J voltage penalties (+63.82/+43.32mV) under conditional 2D stripe J; at 5V QW integrated radiative -0.3299%, electron gap-state trap channel active, but IQE loss unverified. Not a new solver result or proof of exact lateral-field mechanism.
- **STEP 2 NEXT DECISION:** obtain exact current school `CMP_WU_Copy` full SDE & effective CMD/PAR/mesh references read-only. Then explicitly **fix physically motivated numerical values and region coordinates** separately for A: Lee n-edge Si-off GaN:C and its Si-only controls; B: Ju sidewall lateral AlGaN barrier including physical host-replacement versus coating and QW volume effect. Do not transplant previous Kou 4um Bspan code or decide numbers without school source.
- **STEP 3 AFTER DESIGN FREEZE:** create two isolated versioned Wu source-derived SWB working copies, minimum SDE-only geometry/mesh region maps; only then minimal authorized SDevice A/B runs. Preserve `CMP_WU_Copy` n21/n25 and damaged 5nm Nt/Et/sigma, contacts/physics/mesa conditions. Extract same-J absolute QW Rrad, SRH, Auger, one stationary net trap pair-loss channel, 2D current normalization, Vf, band/carrier/edge current. Check saved matched-low-J G3 snapshots before any output-only rerun.
- Baseline is **user-selected working A/B comparison reference**, not Wu exact/published scientific IQE certified. This staged scope replaces premature A/B parameter/source changes.

## 2026-11-08 JuSubin directs immediate Project A/B continuation with shared Wu 10um working baseline
- **USER-APPROVED A/B WORKING PARENT:** active school `CMP_WU_Copy`, 10um, existing 5nm left/right damaged sidewalls; **reference = n25 Trap ON** and diagnostic clean = n21 Trap OFF. No rebuild of baseline or Kou 4um detour. See `CMP/WORKING_BASELINE_WU2023.md`. Protected historic `CMP/COMMON_BASELINE.md` left untouched; scientific final baseline/IQE not certified.
1. **Read-only school** actual full Wu SDE source and active effective SDevice CMD/PAR, mesh provenance, current n21/n25 and any G3 low-J output files. No rerun or delete.
2. **Project A (이택규):** existing approved A-u n-GaN GaN:C edge design main; Si-present and Si-removed/C0 controls before carbon pilot. Design from actual Wu source in separate versioned branch, not editing common parent.
3. **Project B (주수빈):** resolve exact Wu-mesa lateral AlGaN insertion/replacement region / active QW effect and 5nm Dmg preservation. Historical `CMP_B0/CMP_BASELINE_2.0.0_V2` Bspan1/3 mesh/jobs belong to Kou model; **never** copy parameter definitions blindly or label their output as Wu result. Verify material, composition/interpolation, polarization, mesh after first independent SDE run.
4. **Both:** ensure same T, contacts, mesa, QWs, trap and physics. First engineering action isolated SWB copies + SDE mesh/region validation, only then author-approved minimal SDevice experiments. Compare damaged Wu parent vs A/B at same normalized current: absolute QW Radiative, intrinsic SRH/Auger, one net trap-pair loss channel, ΔV, carrier/field, and QW active volume. No artificial source changes to boost performance.
5. **Keep scientific caveat:** 5V terminal OFF/ON and low-J PLT establish current electrical trend, not validated low-J optical improvement. Prior 10 A/cm2 matched-J optical output gate can be done later if needed; do not block geometry design or launch unapproved surprise jobs. Wu Fig1(b) AlGaN thickness remains unspecified; EBL0 stays pilot comparative choice.
- User decision is workflow GO, **not evidence of actual code/run**. No changes to source, mesh, solver or previous n21/n25 outputs.

## 2026-11-08 JuSubin Wu original Figure 1 source clarification — no forced EBL change
1. For presentation and baseline attribution, label current school EBL0nm as **pilot-only model assumption**. Cite Wu 2023 **Fig.1(b) AlGaN between p-GaN and MQWs** and state Wu original does **not specify AlGaN/EBL thickness or alloy fraction** in Sec.1.1; do not assert paper “has no EBL.”
2. Preserve actual 10um Wu-inspired CMP_WU_Copy pilot n21/n25, pGaN120nm/EBL0 until separate decision; do not import unrelated protected Kou 26nm AlGaN or alter source on schematic interpretation alone. If exact Wu structural replication is necessary, seek paper author supplementary parameters or plan isolated EBL sensitivity after permission.
3. Existing high-priority gate unchanged: matched-low-stripe-J OFF/ON spatial QW radiative + net trap-pair losses to support optical IQE conclusions; existing PLTs alone are electrical. No new simulation has run from PDF review.

## 2026-11-06 Lee Project A next actions — A-u user selected, implementation NOT RUN
1. **School read-only first:** check saved G3 data via ls/find of g3off*/g3on* and spatial TDR near stripe J=1,10,100 A/cm2; current GitHub has NO verified G3 completion. Preserve existing n21/n25.
2. **Retrieve actual active school source:** full CMP_WU_Copy/sde_dvs.cmd, preprocessed pp1_dvs.cmd and required corresponding SDevice/par configuration for eventual Project A copy; don't generate final paste-ready SDE from GitHub candidate alone.
3. **After separate user approval:** build versioned isolated Project A working copy and run ONLY A0 SDE/mesh check. wC0 reference parity with unchanged original artifacts; do not require identical MD5 for independently generated meshes.
4. **After matched-J baseline optical gate and consent:** prepare A0m(Si retained,C0) vs A0u(Si removed,C0) null controls, then low-point carbon pilot. Main **USER DECISION** A-u (Si removed), A-n sensitivity 1–2 points.
5. **Before A2/A3/DOE:** revise proposed CN1e19/2e19 stress concentrations vs Cao actual CN max6e18; keep ranges, 20% metric, 5mV/2% tolerances and p-side fallback explicitly PROPOSED/undecided. Evaluate QW radiative, all pair-loss paths and voltage at same J, not solely local damaged-region recombination.
- Handoff source: user-provided Claude summary dated 2026-11-06; no server execution/source mutation by Claude or GPT in this planning update.

## 2026-11-06 Lee Wu Copy n21/n25 root TDR check complete — advance pilot, defer optional low-J solve until approval
- Completed single read-only filename inventory: only `n21_des.tdr`, `n25_des.tdr` matched n21/n25*.tdr in root. No evidence yet of *separately named* low-J spatial TDR for matched stripe J10A/cm2 (V_OFF~3.206047, V_ON~3.249371 from saved PLT); other node filenames/nested files not searched. Do NOT repeat 5V SVisual integrations.
- **NOW:** Stop redundant verification. Recommend start preparatory Project A design on Wu-inspired 10um working PILOT while documenting that low-J IV suppression is electrical only, not an IQE loss. No final common-baseline freeze or optical performance claim until evidence.
- **Later only if publication/research claim requires it:** user-approved minimal paired matched-J low-J spatial recombination snapshot comparison; preserve n21/n25 and existing decks, no surprise SDevice run. Mesh sensitivity for quantitative figures later. Previously canceled hGap/n29 and Kou detour remain deferred.

## 2026-11-06 Lee Wu Copy physical gross screen reviewed — next one low-J optical evidence gate
- User school source grep confirmed `pGaN` begins x=0, `anode` x=0, `cathode` Xend, `tP=.120um`, `tEBL=0`, and `Piezoelectric_Polarization(strain)` ON. Previously observed `LatticeParameters X=(0,0,-1),Y=(1,0,0)` matches Sentaurus Training UCS crystal example (https://ghzphy.github.io/Sentaurus_Training/sd/sd_16.html). No obvious gross reversal; actual mesh coordinate convention/physical interface polarization sign not independently measured. No rerun/source edits.
- **NOW NEXT ONE read-only school check:** list already saved bias-resolved spatial TDRs in `CMP_WU_Copy` and see if there are usable OFF/ON states near matched J=10A/cm2 (prior OFF 3.206047V, ON 3.249371V, conditional 2D stripe normalization). PLT has current curves but NOT spatial Radiative/SRH/Auger/trap at that J. Do not repeat existing 5V integrations.
- If matched-J spatial TDRs absent, **do not silently rerun**: propose one minimal new OFF/ON *output-only* duplicate preserving original source/results, request user authorization, then compare defined radiative/total pair recombination proxy. Wu working pilot can continue conditional on lack of gross problem; full publication-grade baseline and actual IQE-vs-J claims remain unverified. Leave hGap/n29, full Nt/QW4 sweeps and Kou detour deferred.

## 2026-11-06 Lee directive — pragmatic gross-error screen; advance Wu Copy baseline without microscopic verification
- **USER DIRECTIVE (14:59 KST):** “지금 검증할거 알려줘, 너무 하나하나 골치아프게 검증하지 말고 큰틀에서 문제가 안되면 일단 넘어가자.” Trim the previous three-gate/fidelity-heavy plan. Active `CMP_WU_Copy`, no Kou detour, no repeated n21/n25 or QW integration.
- **Plan prioritized:** (1) ONE short **read-only** gross physical source screen for unmistakable mistakes in p-n ordering, polarization axis and sign convention, contact orientation; school `pp25_des.par` already shows `LatticeParameters X=(0,0,-1),Y=(1,0,0)`, but correctness not inferred from declaration alone. If no clear contradiction, do not hold pilot on QW4 91% fraction or exact Wu Fig1 details. (2) ONE matched low-stripe-J optical loss check (candidate J10 A/cm2; C1 OFF V~3.206047, ON V~3.249371) only because final research claim concerns sidewall optical recombination/IQE; check for existing saved spatial output before proposing any new SDevice run. No new run without user approval.
- **Gate outcome policy:** PASS gross source consistency + credible one-point low-J optical effect => recommend **project working baseline adoption** as Wu-inspired, NOT proven perfect paper reproduction or independently fully mesh-converged publication-grade final result; explicitly flag limitations. Mesh convergence is reserved for eventual quantitative paper figures, NOT a reason to block ongoing Project A preparation. n29 repeat, hGap repeat, full Nt sweep and exhaustive QW4 cause investigation deferred indefinitely unless decisive conflicting evidence emerges.
- **Existing evidence:** 5V n21 OFF/n25 ON success, radiation/sidewall traps applied, C1 low-J electrical ON current suppressed 35.94%–89.35% for 0.1–10 A/cm2 vs OFF; electrical response != optical IQE. Wu Copy active, prior Claude pilot conditional GO and final fully validated baseline not yet achieved.
- **NO EXECUTION**: no new school access, simulation, code edits, or results. Only priority/governance decision modified.

## 2026-11-06 Lee directive — MINIMAL final Wu Copy baseline validation plan (no redundant checks)
- **USER DECISION:** Stop repeated or optional validations. Keep current active school `CMP_WU_Copy` (Wu 10um pilot, 5V n21 OFF/n25 ON) and only do tests necessary to decide final baseline readiness; no surprise SDevice reruns, source edits, or recycled Kou detours.
- Existing DONE: OFF/ON 5V convergence, trap placement examples, 12QW Radiative/SRH/Auger integrations, 22 damaged-region eGapStates comparisons, Claude conditional stationary trap-pair accounting, C1 saved PLT low-J I-V 0.1–1000 A/cm2 with strong ON current suppression (-35.94% to -89.35% at 0.1–10), and school `pp25_des.par` LatticeParameters declaration X=(0,0,-1), Y=(1,0,0).
- **ESSENTIAL GATE 1, read-only now:** establish physical meaning and sign of school lattice/strain/polarization orientation with p→n coordinate, existing pp25_des.par/pp25_des.cmd and SDE source; verify physically consistent Wu-inspired *defined* model. Only if source contradiction is found consider edits, with new approval.
- **ESSENTIAL GATE 2, after Gate1:** at one common low stripe-J (suggest 10 A/cm2, using C1 V_OFF≈3.206047V/V_ON≈3.249371V), compare spatial integrated QW radiative, intrinsic SRH, Auger, and one correct net trap-pair channel, and calculate clearly defined loss/efficiency proxy. First check whether saved intermediate state TDR exists; if absent, *ask authorization before* a minimally duplicated pair of output-only OFF/ON simulations. The existing PLT does NOT contain spatial/optical recombination fields.
- **ESSENTIAL GATE 3, only before final quantitative baseline freeze:** one minimum mesh refinement comparison of the chosen conditions / major observables, with predeclared numerical tolerance and targeted damage/QW interfaces. No broad sweep or extra runs now.
- **NOT TODAY / NOT AUTOMATIC:** No QW4-only rerun, hGap output rerun, blind n29 repeat, full Nt sweep, forced exact Wu-paper parameter fit, historical Kou V2 checks, or repeated 5V QW integration. QW4 ~91% Radiative *share* is not IQE and not standalone fail; assess mechanism after polarity and low-J data. Wu deviations EBL=0, pGaN120nm, provisional Ohmic contacts need honest model disclosure, not automatic remake.
- STATUS: Wu pilot CONDITIONAL GO now; final baseline **not yet quantitatively verified**. USER asked for a reduced plan, not executing any task at this step; no new server job/code change.

## 2026-11-06 Lee Wu Copy lattice orientation read-only check
- User ran school `grep -n -i -A3 LatticeParameters pp25_des.par` in `CMP_WU_Copy` and observed `X = (0, 0, -1)`, `Y = (1, 0, 0)` on lines 4-7.
- This confirms declaration, not whether polarity agrees with the physical device axis and polarization convention. No school run or edits. Active Wu Copy, C1 electrical low-current response already observed. Next analyze existing code/UG without repeated simulations.

## 2026-11-06 Lee Wu Copy C1 low-J I-V first successful read-only comparison — OBSERVED INTERPOLATED
- Worker 이택규 executed corrected AWK token-stream parser directly on school `/user/semi/semi437/tmp/myproject/CMP_WU_Copy/n21_des.plt` Trap OFF and `n25_des.plt` Trap ON. **Actual school output**, no new SDevice run/code edits: `POINTS OFF=100 ON=172`; conditional 2D stripe J range OFF6.43e-14..2.57e4 A/cm2, ON5.94e-14..2.57e4 A/cm2. Last values OFF V5.0000 J2.569e4; ON V5.0000 J2.566e4, agree with archived 5V terminal rows.
- At target J in A/cm2, interpolated `(V_OFF,V_ON,deltaV_ON-OFF,deltaI_ON_at_V_OFF/I_OFF)`: 0.1:(3.030022,3.073078,+0.043056V,-35.9422%); 1:(3.140705,3.204527,+0.063822V,-77.7924%); 10:(3.206047,3.249371,+0.043324V,-89.3471%); 100:(3.280607,3.301718,+0.021111V,-54.0779%); 1000:(3.412496,3.419819,+0.007323V,-8.6693%).
- **Scientific interpretation (DERIVED):** Trap ON shows a much stronger electrical current-suppression response at low/mid stripe J than at 5V J~2.57e4 A/cm2 (prior rounded fixed-5V difference -0.1168%). This strongly supports that evaluating sidewall effect only at 5V was inadequate. The electrical delta is not a direct IQE loss or verified sidewall net pair loss at low J. Parser uses FIRST crossing and log-linear interpolation from original I-V points; monotonicity/looping, noise, and full precision should be checked only if interpretation demands it; not proof of transport mechanism by itself.
- **Now resolved for pilot:** the major `low-J data absent/5V obscures trap impact` screening blocker is resolved at **I-V level** using existing PLT; no extra simulation needed to establish current suppression. Current 5V radiative/QW4 and explicit trap analyses remain as recorded.
- **Remaining:** need actual low-J recombination / trap-aware optical efficiency if final IQE-vs-J claims desired (not in these PLTs); n-side QW4 ~91% radiative source unexplained (not automatically error); school polarization orientation `pp25_des.par` read-only check, Wu Fig1 EBL/pGaN/contact fidelity, Nt/method/mesh sensitivity, 2D stripe vs 3D pixel. Prior hGap/n29 rerun canceled/no rerun. Wu pilot CONDITIONAL GO; final Baseline NO-GO pending evidence, not physical failure.
- **Next one proposed read-only:** school `grep -n -i -A3 LatticeParameters pp25_des.par` from `CMP_WU_Copy`, but only when user wants next; don't repeat I-V or QW integration.

## 2026-11-06 Lee Wu PLT actual Data block wraps 17-value records across physical lines — OBSERVED; token-stream parser TESTED SYNTHETIC, school C1 PENDING
- Worker 이택규 pasted read-only school `sed -n '21,35p' n21_des.plt` from actual `CMP_WU_Copy`. First data record has 17 numeric fields **wrapped across five lines**: time scalar alone, then 5+5+5+1 scalars, repeated for the following record. This proves assistant's prior AWK `NF==17` physical-line assumption was wrong. No conclusion about low-J data absence can be drawn from zero parsed points.
- Header already inspected: 17 data fields, 1-indexed `time` #1, `anode OuterVoltage` #10, `anode TotalCurrent` #16. The sample values show initial negative anode terminal current; read-only I-V analysis will take its absolute magnitude for J.
- CORRECTION PROPOSED: use one-line AWK numeric **token-stream** accumulator, group every 17 numeric scalars, convert J=abs(anode total)*1e7 [A/cm²] conditional 2D current A/µm and lateral W10µm, compare interpolated same J=0.1,1,10,100,1000 A/cm², and fixed OFF-voltage relative current, print sample counts/ranges/last-point cross-check. This corrected parser was tested locally on SYNTHETIC, wrapped 17-value DF-ISE records and produced 12 OFF/12 ON and expected analytical differences; **NOT YET RUN ON ACTUAL SCHOOL FILES**.
- No SDevice run, school source edit or output overwrite. Existing n21/n25 saved, active Wu; Claude helper file school availability still unverified. NEXT receive actual corrected C1 output; if no rows, inspect only the formatting difference, not repeat device validations.

## 2026-11-06 Lee CMP_WU_Copy n21/n25 5V PLT confirmed ASCII DF-ISE xyplot with anode V/current columns — OBSERVED; C1 pending
- Worker 이택규 returned actual school read-only `ls -lh`, `file`, `head -n 20` for `/user/semi/semi437/tmp/myproject/CMP_WU_Copy/n21_des.plt` and `n25_des.plt`. Both exist, `ASCII text`, start `DF-ISE text` / `Info { type=xyplot ... Data {`; sizes ~41K (n21 OFF, 2026-11-03 23:58) and ~70K (n25 ON, 2026-11-04 01:00). The `datasets` header has 17 variables, including `anode OuterVoltage` (column10, 1-indexed), `anode TotalCurrent` (column16), `cathode TotalCurrent` (col8). The actual numerical rows have NOT yet been displayed, so full C1 low-J curves and exact current density are **NOT YET COMPUTED**.
- NEXT SINGLE READ-ONLY: compute V_OFF, V_ON, deltaV and ON-vs-OFF current percent at same OFF voltage for J targets 0.1/1/10 (and 100/1000 if available) using existing ASCII PLT and conditional 2D stripe conversion J=abs(anode TotalCurrent)*1e7 for W10um and A/um; no new simulator, no file changes. Use robust parser and print NOT_COVERED for ranges absent rather than extrapolate. Verify numeric rows are 17 columns and time sweep monotonic if needed.
- Claude helper `cmp/WU_REVIEW_20261106/wu_iv_compare.py` was NOT shown existing on school; do not pretend it is installed or run it blindly. No revisit Kou V2, no hGap/n29 rerun.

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
- NEXT focused read-only: determine per-node run termination and whether 3.6V was configured stop or early halt from `n2_des.log`/`n6_des.log` and effective Solve target. Then existing 3.6V QW radiative and defect pair-recombination once if available, before Project A GO; preparatory Project A design can proceed without treating common baseline as frozen. Avoid repeating AreaFactor or Wu terminal checks.

## 2026-11-05 Lee both n21 OFF and n25 ON current reconfirmed at 5V
- OBSERVED: School 5V anode current n21 OFF Ie 1.695e-4 Ih 2.399e-3 total 2.569e-3; n25 ON Ie 1.690e-4 Ih 2.397e-3 total 2.566e-3. Current change -0.1168% from rounded totals, NOT IQE or trap loss percentage.
- NEXT READ ONLY: compare existing saved 5V region-integrated Radiative, SRH and Auger fields; establish T-2022.03 correct net trap pair rate before any IQE calculation. Physical 2D J/z-width normalization remains unresolved. No more terminal-current grep; no rerun, no model edit, canceled hGap remains canceled.

## 2026-11-05 Lee n21 OFF 5V terminal current reread and prior n25 ON comparison — NEXT READ ONLY
- 이택규 n21 OFF terminal at 5 V directly rechecked (Ie 1.695e-4, Ih 2.399e-3, total 2.569e-3). Earlier n25 ON at 5V was Ie1.690e-4, Ih2.397e-3, total2.566e-3, implying nominal -0.1168% raw total electrode current difference. No proof of IQE loss magnitude.
- **One next school command, from CMP_WU_Copy:** `grep -E '^[[:space:]]*anode[[:space:]]+[0-9.E+-]+' n25_des.log | tail -n 1`. Verify 5.000E+00 and log label n25. The two commands in latest terminal both targeted n21.
- Once ON is freshly verified, evaluate regionwise integrated Rad/SRH and net gap-state-trap pair-rate accounting at equal bias, including assumptions about injected current, leakage and IQE; keep raw 2D current unit/J normalization as independent blocker. Do NOT rerun canceled hGap or modify existing completed sources.

## 2026-11-05 Lee Wu n25 source AreaFactor grep verified — OBSERVED, 2D J still UNRESOLVED
- Worker 이택규 pasted actual school `CMP_WU_Copy` terminal read-only grep: `grep -nEi 'AreaFactor|Physics|Electrode' pp25_des.cmd | head -n 35` lists `Electrode {` at line 18 and global `Physics {` at line 22, with region Physics blocks through line 203; **no explicit AreaFactor occurrence in this effective source grep**. Earlier `n25_des.log` showed anode/cathode electrode area factor=1. This establishes no explicit AreaFactor in this inspected pp25 source, not complete validation of units or geometry.
- Repeated user n25 terminal rows: 4.804V Ie=1.364e-4 Ih=2.100e-3 total=2.236e-3; 4.904V Ie=1.525e-4 Ih=2.251e-3 total=2.403e-3; 5.000V Ie=1.690e-4 Ih=2.397e-3 total=2.566e-3. 5V hole share=(2.397e-3/2.566e-3)*100=93.41% of electrode conduction current, NOT IQE.
- Current-density units/effective z width and projected area are still unresolved; conditional planar 10um stripe J is NOT a verified 4um physical pixel J. NEXT READ ONLY inspect `sed -n '1,33p' pp25_des.cmd` for electrode global physics and `sed -n '1,32p;80,94p' pp1_dvs.cmd` for geometry/contacts if needed; resolve unit convention before any physical J/IQE GO. Do not rerun or modify protected models; canceled hGap run stays canceled.
- No new simulator run or school source edit. Source: user-pasted 2026-11-05 command outputs.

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

## 2026-11-05 Lee baseline go/no-go gate shift from field profiling to Wu structural fidelity — PROPOSED workflow change; no new model decision
- Worker 이택규 agreed to proceed beyond repetitive central QW field extraction toward **baseline suitability evaluation**. PRELIMINARY ASSESSMENT: school saved `CMP_WU_Copy` 10 µm lateral stripe is a **separate Wu pilot, not the protected 4 µm Kou-epitaxy Common Baseline**. `CMP/COMMON_BASELINE.md` specifies representative 4 µm mesa, Kou In0.15Ga0.85N 4x QW3nm / 5x GaN barrier22nm, p-Al0.15Ga0.85N EBL26nm, and Wu 5nm damaged-sidewall physics. School Wu effective SDE previously OBSERVED Wm10µm, 4x QW In0.08 3nm, GaN QB8nm, EBL0, 5nm sidewall. These are materially different test vehicles, not interchangeable; neither has a confirmed publication-ready IQE / J normalization baseline.
- Wu 2023 publisher abstract DOI 10.1016/j.micrna.2023.207542 confirms sidewall traps, radiative size effect and lateral current dispersion as research concerns, but accessible abstract does NOT settle exact paper Fig.1 contacts/EBL details. Avoid claiming full Wu paper fidelity or pretending 4um Common Baseline has been replaced.
- NEXT one READ ONLY school step: from `CMP_WU_Copy`, inspect actual effective `pp1_dvs.cmd` geometry variables and anode/cathode placement via `grep -nE 'Wm|Wdmg|tP|tEBL|tQW|tQB|tN|xIn|anode|cathode' pp1_dvs.cmd | head -n 80`. Then build source-by-source structure/contacts/physics fidelity table, identify UNKNOWN paper Fig1 details; only afterward evaluate J normalization, trap pair rate/IQE, and go/no-go to compare Wu pilot vs protected Kou candidate. No SDevice rerun and do not touch canceled hGap output-only run.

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

## 2026-11-04 JuSubin T2022 AreaFactor official definition (OBSERVED / J NORMALIZATION UNRESOLVED)
- 주수빈 학교 T-2022.03 sdevice_ug.pdf에서 pdftotext grep AreaFactor 문맥 출력(텍스트 2539-2544, 28835-28836). 공식 정의: global Physics AreaFactor는 currents 및 charges multiplier이며 1D/2D에서 모델에 빠진 공간 방향의 연장폭을 나타내는 데 사용 가능. 대칭 모델 부분 영역 보정에도 쓰이고 Electrode/Thermode AreaFactor와 함께 있을 때는 배율이 곱해진다. 2D 트랩 농도 계산에서는 Physics AreaFactor를 z 방향 폭으로 사용.
- 학교 n25_des.log의 실제 anode/cathode area factor=1은 별도로 앞서 검증했음. 그러나 실제 2D 외부 z-width, lateral device/contact dimensions 및 4um 원형 LED로의 물리적 전류 밀도 A/cm2 변환은 확인 안 됨. Previously observed same-bias n21/n25 raw current percentage (~0.0856%) is a within-model comparison only.
- NEXT READ ONLY: check school effective pp25_des.cmd complete global Physics for area scaling and SDE actual lateral width/contact extents; compare manual 2D units before converting raw current to J. Preserve completed outputs, no rerun and no school code changes.

## 2026-11-04 JuSubin Wu n25 actual electrode area factor 1 (OBSERVED; density normalization unresolved)
- School n25_des.log "Default device parameters > Electrodes": anode (Ohmic) area factor 1; cathode (Ohmic) area factor 1. Grid=n1_msh.tdr, current=n25_des.plt, parameter=pp25_des.par.
- Confirms applied electrode AreaFactor=1, NOT 2D terminal current unit or conversion to 4 um mesa area. Preserve n21/n25, no rerun. NEXT read installed T-2022.03 manual on 2D currents and area factor.

## 2026-11-04 JuSubin T-2022.03 trap steady-state net recombination Eq529 (OBSERVED / DERIVED INTERPRETATION)
- 작업자 주수빈, 학교 설치 T-2022.03 SDevice UG `pdftotext -layout ... | sed -n "29105,29175p"` 직접 출력. Chapter 17 p.554 Equation (529): in stationary state, V-model, a trap with concentration N0 has Shockley–Read–Hall-form **net recombination** rate proportional to N0 × thermal velocities × electron/hole cross sections × (np - n_i,eff^2), divided by capture/emission occupancy denominator. This is the **trap-level net e–h-pair recombination law for its stated assumptions**, not instruction to sum distinct e/h trap rates as independent pair losses. Eq. (530) specifies capture-emission detailed balance. Text around p.553 distinguishes electron picture and hole picture (occupation complement and rate sign change).
- IMPORTANT limitation: Wu saved `pp25_des.cmd` declares PooleFrenkel, polarization and quasi-stationary bias sweep; Eq.529's simplified stationary V-model formula is not proof of the **exact net output accounting** for modified field-dependent emission or all model options. Conventional `SRHRecombination` lifetime contribution and explicit `eGapStatesRecombination`/missing `hGapStatesRecombination` must be interpreted from actual physical model and net balance before valid IQE claim; e/h capture channels should NOT simply be added as two full independent recombination-pair losses.
- Data status unchanged: OFF/ON 12-QW fixed 5V three-term Radiative/(Radiative+SRH+Auger) are diagnostic proxies (~66.2156%, ~66.2270%), not complete trap-inclusive IQE; 12-QW OFF eGap missing, ON hGap not output, matched-current scaling and whole-device accounting unverified. No new simulation or changes to school code/outputs. Existing canceled hGap rerun stays canceled.
- NEXT: stop repetitive manual snippets; check whether existing archived saved data and model allow defensible *limited* proxy publication labeling, and read-only validate 2D current normalization and QW4-dominated injection before baseline approval.

## 2026-11-04 JuSubin T2022 p555 local trap capture emission equations 531 532 — OBSERVED / NET PAIR ACCOUNTING UNRESOLVED
- Worker 주수빈 supplied read-only school `pdftotext -layout .../sdevice_ug.pdf - | sed -n "29175,29255p"` output. It directly identifies **T-2022.03 SDevice UG Chapter 17 p.555**, Local Capture and Emission Rates, electron conduction-band capture (Eq. 531), hole valence-band capture (Eq. 532), corresponding thermal/emission rate definitions, trap occupancy and detailed-balance conditions. Formulae show capture/emission dependence on carrier densities, cross-sections, thermal velocities, factors/parameters; `eXsection`/`hXsection` are nominal constant cross-sections with optional model adjustments.
- Important source distinction: manual explicitly states trap **occupancy computation is independent of trap concentration**, while trap charge comes from multiplying occupancy by trap concentration. Trap concentration alone does not imply a specific net recombination rate. Rates can be local for semiconductor traps or semiconductor-interface traps, while insulator-only traps without nonlocal connection are ignored (manual).
- Wu pp25 region traps `Acceptor Level FromValBand EnergyMid=0.75 Conc=1e18 eXsection=hXsection=1e-15 PooleFrenkel` are previously OBSERVED. Yet equations 531/532 are capture processes, not themselves the net trap-mediated electron–hole-pair loss or the rule for adding SRH/eGap/hGap. 2D current normalization, charge/carrier conservation, steady state, and trap-inclusive IQE are **still UNRESOLVED**.
- NEXT read-only check adjoining manual section for occupancy balance / net electron/hole trap processes and distinguish capture vs emission before any IQE denominator. Do not rerun canceled `hGapStatesRecombination` job; preserve school n21/n25.

## 2026-11-04 — JuSubin 2026-11-04 T-2022.03 official recombination output definitions verified (OBSERVED / INTERPRETATION STILL UNRESOLVED)
- 작업자 주수빈 supplied school terminal output from installed local `sdevice_ug.pdf` (T-2022.03 installation path), `pdftotext -layout ... | grep -ni -C 5 -E 'eGapStatesRecombination|hGapStatesRecombination|SRHRecombination' | head -n 120`.
- Direct manual excerpt shows `Physics{Recombination(SRH...)}` activates SRH model, `Plot{SRHRecombination}` outputs SRH rate (text line 24512–24518). Plot variable glossary names `srhRecombination` = SRH net `R_net` and points to Shockley–Read–Hall Recombination p.473 (text line 83190). The Traps section explicitly states **eGapStatesRecombination is trap recombination rate for the conduction band** and **hGapStatesRecombination is corresponding valence-band rate**, and distinguishes capture/emission/TrappingRates (text lines 30517–30523; Chapter 17 p.543 in glossary).
- Other `eSRHRecombination/hSRHRecombination/tSRHRecombination` outputs on user snippet belong to *Dynamic Nonlocal Path Trap-Assisted Tunneling* (glossary references p.481), so do not equate them with the ordinary `SRHRecombination` + `eGapStates` output interpretation.
- Definitively established by the excerpt: SRH and e/h trap fields are separately named/modelled outputs. NOT YET established: how e/h capture-emission net terms form a single steady-state electron–hole-pair trap loss (incl. non-local effects), whether any cross-field double counting arises in this exact Wu deck, what domain must be integrated, or validated total IQE. Existing Wu n25 has only eGap plotted; no fresh hGap simulation is approved.
- NEXT READ ONLY: print short contiguous official manual passages around extracted text lines 24505–24521 and 30496–30545 to capture surrounding caveats/rate accounting; if necessary inspect trap charge/emission equations before deciding physically justified loss denominator. Preserve n21/n25 and user-canceled hGap rerun. No deck edit or solver run.

## 2026-11-04 — Next after all 22 Wu n25 Trap declarations matched
- COMPLETED (OBSERVED): all 22 damaged region blocks in school pp25_des.cmd display identical Acceptor Level FromValBand 0.75 eV, Conc=1e18, eXsection=hXsection=1e-15 and PooleFrenkel. No need to repeat region-setting grep. User duplicated terminal paste but successful grep lines were returned.
- NEXT (READ ONLY): establish T-2022.03 exact accounting of `eGapStatesRecombination`, `hGapStatesRecombination`, SRH and potential trap pair-rate imbalance. Distinguish model-declaration consistency from trap-inclusive IQE validity; assess original Wu fidelity and 2D current normalization before locking baseline.
- Do not overwrite n21/n25 or rerun canceled hGap case. No new run or code edit.

## 2026-11-04 — Lee Wu validation gates after pp25 Physics grep (READ ONLY)
- COMPLETED: OFF/ON 5V solve and selected QW 12-region Radiative/SRH/Auger comparisons; n25 eGap ON integrated, representative trap concentrations, pp command/par comparison, n25 global SRH/Radiative/Auger and 22 regional Trap+PooleFrenkel blocks confirmed.
- FIRST NEXT: one read-only command `sed -n '1,48p;159,177p' pp25_des.cmd` to see model header/global physics and exact QW4 trap type, level, concentration, cross sections, PF. Review against T-2022.03 reference (guide original not accessible through repository). No rerun/code edit.
- THEN: resolve whether electron trap field equals net electron-hole trap pair loss under actual simulation options; correct denominator vs lifetime SRH, radiative, Auger; distinguish illustrative 12-QW proxy (66.04% hypothetical ON) from validated whole-device IQE. Cross-check QW4 >90% radiative concentration and Wu proxy fidelity before selecting physical baseline; consider exact current-density scaling/matched current only when quantitative comparison requires it.
- Canceled hGap-only overnight rerun remains canceled. Never silently restart.

## 2026-11-04 — Wu physical trap-rate audit: targeted read-only checks
- DOCUMENTED from historical Synopsys guides (K-2015.06 / O-2018.06) and Sentaurus Training: `SRHRecombination` is from separate SRH lifetime model; explicit trap outputs `eGapStatesRecombination` and `hGapStatesRecombination` are electron/hole trap rates. This supports distinct rate sources but does not settle exact T-2022.03 net pair loss or runtime effective options.
- NEXT ask school operator for read-only actual `pp21_des.cmd`/`pp25_des.cmd` Physics/Traps/TrapFilling/Tunneling inspection, and verify precise definitions from installed T-2022.03 official manual. Source changes and extra simulation not authorized. Compare saved observations with correct formula; do not claim conditional 66.04% scenario is established IQE.
- Previous optional overnight hGap-only rerun explicitly canceled; do NOT initiate or re-propose automatically.

## 2026-11-04 — Lee Wu OFF/ON 12 QW rate fields complete: next physics/accounting audit
- COMPLETED OBSERVED: saved n21 OFF and n25 ON RadiativeRecombination, srhRecombination, AugerRecombination for 12 exact QW Clean/DmgL/DmgR regions at 5 V, and n25 eGapStatesRecombination same 12. Details in Lee TIMELINE and LIVE_STATE.json. Do not repeat these measurements. Full n21 OFF 12-region eGap not collected; n21 QW4 left/right negligible samples already available.
- NEXT first: READ-ONLY examine verified T-2022.03 Sentaurus Device User Guide / current preprocessed deck definitions for srhRecombination vs eGapStatesRecombination, trap electron/hole rate accounting and possible overlap. Do not naively add eGap to SRH or calculate trap-inclusive IQE until validated. Evaluate whether 12-QW-only rates suffice or non-QW region rates needed for desired physical quantity. Match current if making strict transport loss interpretation; 5 V currents differ ~0.086%.
- Later only if justified: decide supplementary saved data needed or report limitations. Prior JuSubin cancellation of overnight hGap rerun remains in effect; no new run or edits absent new user decision.

## 2026-11-04 — Lee n21 done; switch to n25 for matching 12-QW rates
- OBSERVED: Saved n21 Trap OFF 12-region Radiative, SRH, Auger Field Integration completed; no more n21 repetition needed for these three fields. NEXT user action: open saved n25_des (Trap ON), select exact Clean_QW1..4, DmgL_QW1..4, DmgR_QW1..4 (no '+' composite regions), then Field Integration once for each RadiativeRecombination, srhRecombination, AugerRecombination. Record all 12 integrals and totals; compare only matching fields/regions and identical bias. Rate-term overlap, hGap missing and physical IQE still unresolved. Do not rerun canceled hGap case.

## 2026-11-04 — Lee Wu n21 Radiative 12 QW regions completed; next batch SRH (OBSERVED / NEXT)
- OBSERVED SVisual n21_des saved 12-region RadiativeRecombination total integral 9.902518e15 s^-1 um^-1; no repeats necessary. NEXT keep n21_des selected, retain the same 12 exact Clean/DmgL/DmgR QW1–4 region multi-selection, switch Field to srhRecombination, run Field Integration once and record all regions plus total (then AugerRecombination once). Only switch to n25 after n21 batches completed. Avoid '+' composite selections; no solver rerun/source edit. The cancellation of the overnight hGap rerun remains in force. Double counting/physical IQE remains unresolved.

## 2026-11-04 — Lee n21-first data collection sequence (PROPOSED, no run)
- User requested an efficient workflow: finish all useful n21 Trap OFF inspections before switching to n25 Trap ON. Preserve already collected values, avoid repeating measurements.
- NEXT read-only: on saved n21_des, collect RadiativeRecombination Integrals/Domains for QW1–4 exact Clean_QW*, DmgL_QW*, DmgR_QW* regions (12 distinct regions; avoid composite region entries with '+'), ideally in a single SVisual Field Integration multi-selection; then repeat for srhRecombination and AugerRecombination. Record all names and units and inspect rate-accounting constraints. Later do matching n25 fields once. 5-V same-bias values are available; full current normalization and trap-inclusive IQE remain unverified.
- No new SDevice run or code changes. Previously canceled hGap-only overnight rerun remains canceled.

## 2026-11-04 Lee — next after bilateral QW4 eGapStates checks
- OBSERVED: n21 OFF and n25 ON eGapStatesRecombination DmgL_QW4 and DmgR_QW4 integrals are now available; do not repeat the four checks.
- NEXT READ ONLY: quantify saved QW4 RadiativeRecombination, SRHRecombination and AugerRecombination per region, and verify trap versus SRH rate accounting against authorized T-2022.03 manual before deriving IQE. Missing hGapStates field remains an analysis limitation. No runs or code edits; existing cancellation of optional rerun remains in effect.

## 2026-11-04 — JuSubin CANCELLED overnight simulation proposal (REJECTED / NOT RUN)
- USER DECISION: "아니다 이건 하지 말자. 취소해줘ㅈ" — prior optional overnight `hGapStatesRecombination`-only ON rerun proposal is **CANCELLED**. Do not execute or schedule it, do not restart `n29`, and do not modify SDevice/SWB/code.
- ChatGPT had not run or scheduled any school-server simulation. Previously completed `CMP_WU_Copy` n21 OFF and n25 ON TDR/results remain unchanged.
- 2026-11-05 LeeTaekGyu handoff remains **read-only review of saved Wu outputs** and independent assessment of rate accounting/current normalization/physics; any future rerun needs a fresh deliberate user decision. The preceding overnight PROPOSED entry is superseded by this cancellation.

## 2026-11-04 — JuSubin overnight optional rerun proposal (PROPOSED / NOT RUN)
- 작업자 주수빈 asked what to leave running overnight before LeeTaekGyu resumes 2026-11-05. No new run or source modification has been performed by ChatGPT.
- RECOMMENDATION: only if school server's **actual successful post-MgFix** `CMP_WU_Copy` ON deck can be safely duplicated in a new SWB experiment (no overwrite of `n21/n25`): keep exact existing geometry/physics/solver, `NtSide=1e18 cm^-3`, `Vstop=5V`, and add **Plot output only** `hGapStatesRecombination` to the real SDevice code. Check new `pp*_des.cmd` contains the field and the job parses/advances before leaving. Source keyword corroborated by Synopsys Sentaurus training and historical user-guide entries; exact T-2022.03 current school deck is NOT yet supplied/verified in this chat.
- PURPOSE: complement observed `eGapStatesRecombination` with hole trap recombination; then independently validate e/h trap rate accounting, avoid double counting with SRH and only after that evaluate trap-inclusive IQE. ON rerun is highest-value optional night computation; OFF counterpart may be considered later, not necessary to start both blindly.
- DO NOT rerun `n29` NtSide1e17 blind; it previously failed near 2.42 V Newton/MinStep with root unresolved. Do not launch unrun GitHub Wu3.2 candidate blindly, or perturb protected Kou/CMP baseline. If safe output-only duplicate cannot be confirmed, preserve existing data and defer rerun.
- STATUS: PROPOSED, not executed. Previous user no-rerun preference applied to prior analysis; new overnight inquiry invites considering a deliberate additional run, but no user confirmation/execution yet.

## 2026-11-04 — JuSubin → LeeTaekGyu 2026-11-05 Wu handoff (PROPOSED PLAN, no new run)
- 작업자: 주수빈, ChatGPT. User states 이택규 will continue tomorrow (2026-11-05). This is a handoff plan, NOT newly observed solver result.
- Source: school `/user/semi/semi437/tmp/myproject/CMP_WU_Copy`, saved post-MgFix 5V `n21_des` NtSide0 OFF and `n25_des` NtSide1e18 ON; raw anode current OFF 2.569e-3, ON 2.566e-3 (2D units unvalidated). Do NOT overwrite existing outputs or confuse with original `CMP_WU` and unrun GitHub candidate `CMP_BASELINE_3.2.0_WU2023PHY`.
- OBSERVED: ON `TotalTrapConcentration` left/right damaged QW1 both 1e18 cm^-3, Clean_QW1=0; OFF left damaged QW1 about 1 cm^-3 residual and Clean_QW1=0. Only sampled regions validated. 22 damaged-region `eGapStatesRecombination` OFF 4.26866644e-5 vs ON 4.18789439e13 [s^-1 um^-1]; ON QW share 99.05665% OF eGap term. Three-term MQW IQE OFF 66.215622%, ON 66.227019% is NOT full trap-inclusive IQE.
- BLOCKERS: `hGapStatesRecombination` not saved, gap-state vs SRH/Auger accounting and double-counting unclear; same-current comparison/current density 2D scaling unverified; full 22-region trap concentration unverified; Wu2023 EBL/contact/polarization source fidelity not established. Separate `n29` NtSide1e17 stopped around 2.420V due coupled Newton/MinStep; root cause unresolved.
- NEXT, in order: (1) read latest GitHub + school preprocessed pp21/pp25 and logs, preserve TDR; (2) using saved n21/n25 only, sample trap concentration in QW4/Barrier4/nGaN L/R and cross-check all trap declarations; (3) inspect official Sentaurus references and actual Plot/Physics to establish whether `eGapStatesRecombination` is separate from `srhRecombination`, how h-gap term relates, and whether valid trap-inclusive IQE can be computed without rerun; (4) inspect current normalization, matched-current state availability, carrier/energy bands/polarization and Wu2023 figure/stack; (5) decide Wu vs Kou baseline based on predeclared criteria before Project A/B. Do not claim verified final baseline. No SDevice rerun without new deliberate decision; earlier user elected no reruns during current analysis.
- No school code edits or reruns made for this handoff.

## 2026-11-04 — JuSubin Wu n25 ON right damaged QW1 trap concentration verified (OBSERVED / DERIVED)
- USER SVisual `n25_des`, `TotalTrapConcentration`, `DmgR_QW1`: integral **1.500030e+01 [um^-1]**, domain **1.500030e-05 [um²]**; derived mean = (15.00030 / 1.500030e-5) um^-3 = **1.000000e6 um^-3 = 1.000000e18 cm^-3**. Direct local right-side damage QW1 concentration matches ON NtSide=1e18.
- PRIOR verified on same saved n25: `DmgL_QW1` =1e18 cm^-3, `Clean_QW1` =0. OFF n21 `DmgL_QW1` ~1 cm^-3 (negligible but nonzero) and `Clean_QW1` =0. Hence ON left and right damaged QW1 and clean center mapping confirmed; OFF right is NOT separately sampled and all 22 damaged regions NOT individually concentration-validated.
- Prior ON/OFF `eGapStatesRecombination` all 22 damaged regions: ON **4.18789439e13** vs OFF **4.26866644e-5 [s^-1*um^-1]** (same 5V, not identical terminal current). Strong sidewall electron gap-state term response. True trap-inclusive IQE NOT established because `hGapStatesRecombination` was not recorded and rate accounting/current normalization unresolved.
- USER DECISION remains no SDevice rerun. No school code/solver changes. NEXT: consolidate representative spatial trap validation and existing gap-state comparisons; if useful, inspect other saved region trap averages/read-only physics to establish full 22-region uniformity and source fidelity. Do not claim full final baseline validation.

## 2026-11-04 — JuSubin Wu OFF n21 DmgL_QW1 TotalTrapConcentration near-zero control verified (OBSERVED / DERIVED)
- USER SVisual `n21_des` (post-MgFix, NtSide=0) `TotalTrapConcentration`, Clean_QW1 Integral **0.000000e+00 [um^-1]**, Domain **2.996991e-02 um2**; DmgL_QW1 Integral **1.499996e-17 [um^-1]**, Domain **1.499996e-05 um2**; total **1.499996e-17 [um^-1]**, Domain **2.998491e-02 um2**.
- DERIVED regional-average OFF DmgL_QW1 = (1.499996e-17 um^-1)/(1.499996e-5 um2) = 1e-12 um^-3 = **1 cm^-3**, physically negligible relative to ON 1e18 cm^-3, but mathematically nonzero; cause of 1 cm^-3 residual (floor/rounding/internal representation) NOT independently verified. OFF Clean_QW1=0.
- PRIOR matched ON n25 `DmgL_QW1` same field/area = 1.499996e1 um^-1 /1.499996e-5 um2 = 1e18 cm^-3; ON Clean_QW1=0. Thus measured local Trap ON/OFF concentration contrast **1e18-fold** in the same sampled damaged-QW1 region, with clean QW1 zero in both conditions. Confirms intended local sidewall trap setting for DmgL_QW1; NOT proven for all 22 damage regions nor for DmgR_QW1 pending.
- PRIOR 22-region eGapStatesRecombination ON 4.18789439e13 vs OFF 4.26866644e-5 [s^-1*um^-1] remains as measured; this is distinct from trap concentration and does NOT prove physical net trap-inclusive IQE. `hGapStatesRecombination` not saved; SDevice reruns declined by user, no code changes. NEXT optional ON n25 `DmgR_QW1` TotalTrapConcentration integral and/or spot-check other damage regions, then consolidate validation and limitations.

## 2026-11-04 — NEXT: Wu local NtSide trap concentration check confirmed
- ON n25 SVisual TotalTrapConcentration: DmgL_QW1 14.99996 um^-1 / 1.499996e-5 um2 = **1e18 cm^-3** matching NtSide ON, while Clean_QW1=0. Direct local concentration/placement verified for sampled left QW1 only; full 22 regions not yet checked.
- Optional without rerun: OFF n21 DmgL_QW1 and ON n25 DmgR_QW1 + representative barrier region TotalTrapConcentration integrals to extend mapping check. Full trap-inclusive IQE and 2D current normalization still unresolved; no SDevice reruns.

## 2026-11-04 — JuSubin Wu ON n25 TotalTrapConcentration SVisual screenshot (OBSERVED / VALIDATION PENDING)
- USER screenshot Sentaurus Visual T-2022.03 `CMP_WU_Copy` plot title `n25_des` (Trap ON, NtSide=1e18), selected scalar `TotalTrapConcentration`; visible legend max ~**2.100e19 cm^-3** (Range upper 2.1e19, unchecked Fixed), log-scale lower 1e-30, broad red fields and narrow QW stripes in left-edge crop Y≈0–0.32µm and depth X≈0–0.23µm. Previously OFF `n21_des` same field legend max ~**2.000e19 cm^-3** (upper 2e19; different autoscale). Difference 1.0e18 in DISPLAYED top-of-range matches NtSide magnitude but is NOT yet proof that the intentional traps occupy only sidewalls or that those maxima are at corresponding coordinates. Color displays are not directly comparable with different ranges; field may include other states, exact semantics not yet independently verified.
- NEXT NO RERUN: On saved `n25_des`, SVisual Field Integration `TotalTrapConcentration` for separately selected `DmgL_QW1` and `Clean_QW1`, record integrals AND Domain, compare each integral/area to derive region-average concentration and assess difference; optionally same OFF `n21_des`. Do not claim a specific numerical result before output. Keep previous 22-region eGapStates ON/OFF comparison separate. Existing SDevice runs and code unchanged.

## 2026-11-04 — JuSubin Wu OFF n21 TotalTrapConcentration SVisual screenshot (OBSERVED / INTERPRETATION UNRESOLVED)
- USER screenshot Sentaurus Visual T-2022.03 `CMP_WU_Copy`: plot title `n21_des` (Trap OFF, NtSide=0), selected scalar `TotalTrapConcentration`, color legend ~1.000e-30 to 2.000e19 [cm^-3] (range controls 0 and 2e19). Visible plotted near-edge crop lateral Y≈0–0.32um with device depth X≈0–0.23um; large p/n-related regions appear red, MQW stripes different colors. Since even OFF image shows broad 2e19-scale field, do NOT interpret its red areas as `NtSide=1e18` sidewall traps or call trap spatial localization verified. Source field semantic contributions and plotted color scale require read-only validation; incomplete-ionization trap/dopant interpretation is only a hypothesis.
- No ON `n25_des` `TotalTrapConcentration` screenshot yet; next inspect same scalar in ON with same viewport and fixed range, or use `eTrappedCharge` and source `pp25_des.cmd` regionwise `Traps` declarations as complementary checks. Existing ON/OFF eGapStates across all 22 damaged regions are already complete. No additional SDevice run or code modifications.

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

## 2026-11-04 — NEXT: assess Wu ON explicit gap-state rates; three-term IQE done
- USER OBSERVED SVisual `CMP_WU_Copy/n25_des` 5V, post-MgFix NtSide=1e18, same 12 Clean_QW1-4/DmgL_QW1-4/DmgR_QW1-4: AugerRecombination Total Integral **4.424524e15 [s^-1*um^-1]**, Domain **1.199999e-1 um2**. OFF n21 Auger **4.442221e15**, change **-0.398382%** (same 5V, not identical current).
- Existing matched 12-QW totals: OFF Rad9.902518e15/SRH6.102184e14/Auger4.442221e15; ON Rad9.869850e15/SRH6.086824e14/Auger4.424524e15. DERIVED 3-term IQE=Rad/(Rad+srhRecombination+Auger): OFF **66.215622%**, ON **66.227019%**, ON-OFF **+0.011397 percentage points**. ON components: Radiative66.227019%, conventional SRH4.084279%, Auger29.688702%. Not an established total trap-inclusive IQE because explicit gap-state recombination may not be included in srhRecombination.
- CAUTION: ON/OFF 5V anode raw current2.566e-3 vs2.569e-3; same-V is not matched-injection comparison, J conversion still unvalidated. A marginal positive 3-term IQE delta does NOT prove sidewall traps improve LED efficiency or do nothing.
- NEXT FIRST: Inspect saved n25_des.tdr for eGapStatesRecombination/hGapStatesRecombination availability, their signs and separately integrated rates over damaged QW regions and ideally all trap regions; inspect corresponding pp25 Plot/Physics if missing. Do not add electron+hole gap-state integrals naively. Then establish rate accounting, matched current and 2D current normalization. No new simulator run or code modification in this turn.

## 2026-11-04 — Wu ON n25 SRH decreases (not trap loss proof); GapStates fields are NEXT
- ON `srhRecombination` across 12 QW regions6.086824e14 vs OFF6.102184e14 s^-1 um^-1: −0.2517%; DmgL+R −2.3938%, Clean −0.2496% at 5V. NOT a reason to conclude trap reduces recombination.
- PRIORITY NEXT: check `eGapStatesRecombination` / `hGapStatesRecombination` saved Scalars in n25_des.tdr, integrate individually for DmgL/R_QW1-4 and ideally entire 22 damaged trap regions. Compare e/h separately, not sum, and inspect signs. These fields can capture explicit trap recombination missing from ordinary SRH field. If unavailable, verify actual pp25_des.cmd Plot list before proposing new run; no speculative code changes.
- Continue `AugerRecombination` n25 same 12 QWs for three-channel ON IQE, label 3-term proxy until explicit trap rates accounted; matched current, 2D normalization, Wu-paper calibration remain pending.

## 2026-11-04 — Wu ON n25 Radiative integration; SRH and Auger NEXT
- New post-MgFix ON n25 Rad=9.869850e15 s^-1 um^-1 vs OFF n21 9.902518e15 (-0.32990%, 5V only). DmgL+R Rad -3.921%. ON 5V I differs -0.1168% from OFF.
- Next in fresh n25_des.tdr integrate srhRecombination then AugerRecombination over same Clean_QW1-4, DmgL_QW1-4, DmgR_QW1-4. Preserve 12 per-region values; compare MQW IQE and local sidewall SRH, then matched-current and AreaFactor checks. No final baseline claim yet.

## 2026-11-04 — Wu post-MgFix n25 NtSide1e18 TRAP ON 5V FINISHED; next region integrals
- CONFIRMED log 2026-11-04 01:00:20 KST n25 5V final error1.1827e-3, saved `n25_des.tdr`, anode RAW e1.690e-4/h2.397e-3/total2.566e-3, wallclock3690.63s. Post-MgFix OFF n21 earlier 5V total2.569e-3; matched-voltage raw current difference -0.1168% APPROX from rounded log, not SRH or IQE loss. Actual new ON run verified, older pre-fix ON cannot be used.
- NEXT IMMEDIATE: verify count/region coverage of ON `Conc=1e18` traps (current grep output truncated); in SVisual open fresh `n25_des.tdr`, check p-GaN Acceptor/hDensity if needed then integrate SRH, Radiative, Auger using EXACT SAME Clean_QW1–4,DmgL_QW1–4,DmgR_QW1–4 as OFF at 5V. Collect individual integrals for clean/sidewall distinction and total MQW IQE.
- THEN compare ON/OFF trap effects and investigate bias/current matching: same-5V currents differ ~0.12%, so quantitative same-current comparison requires matching saved states/interpolation, not assuming 5V identical injection. Audit `AreaFactor=1` and native 2D current density conversion; check lattice orientation assumption vs Wu 2023 and high-QW4 generation.

## 2026-11-04 ~01:49 — New Wu NtSide=1e18 I–V displayed; ON freshness and 5V numerical gate NEXT
- OBSERVED SVisual `BaselineData_26` NtSide1e18 curve extends to 5V, user reports ON completed; not yet independently confirmed whether plot refreshed after MgFix. Need `stat` n25 vs n21 outputs and `tail -n 45 n25_des.log`, pp25_des.cmd trap concentrations; requires 5V exact current, `Curve trace finished`, TDR save and later timestamp than MgFix backup.
- AFTER confirmation: n25_des.tdr AcceptorConcentration/hDensity and 12-region QW Rad/SRH/Auger integrals, compare vs fresh post-Mg OFF n21 5V 66.2156% model IQE; matched J/total raw current comparison. Stay cautious about 2D AreaFactor/Wu-paper fidelity. Avoid incorrect comparison to older pre-fix n25.

## 2026-11-04 — Wu n21 polarization grep confirmed; NEXT orientation/current normalization verification
- OBSERVED from actual school pp21_des.cmd: line28 `Piezoelectric_Polarization( strain )`, line29 `IncompleteIonization( Dopants="MagnesiumActiveConcentration" )`, line213 `ElectricField/Vector`. Line6 'Full polarization ON; orientation in sdevice.par' is a source comment, not an independent numerical verification. No `PolAct` / `AreaFactor` hits in pp21_des.cmd or pp21_des.par.
- NEXT READ ONLY: inspect actual `pp21_des.cmd` Electrode/Physics main block and `pp21_des.par` lattice/orientation/polarization settings; examine `n21_des.log` current dimensional output and area-factor metadata. Don't assert polarization-induced QCSE magnitude/polarity from grep alone or infer 2D current density from native currents. Then evaluate QW3/4 e/h overlap and determine suitability of clean OFF baseline and new ON split.

## 2026-11-04 — Wu n21 e/h cutline overlay readout NEXT
- OBSERVED at Y≈5um, four MQW hDensity (blue, p-side of each well) and eDensity (red, n-side) high density peaks separated; highest near QW4 around 1e20 cm^-3. This suggests spatial separation but not its physical cause; QW4 91% Rad and 95% Auger localization still UNRESOLVED.
- NEXT FIRST READ-ONLY: inspect actual preprocessed `pp21_des.cmd` / `pp21_des.par` for Piezoelectric_Polarization/PolAct and AreaFactor/Physics; avoid claiming QCSE or correct current density until settings confirmed. Then evaluate QW spatial overlap quantitatively and optional lower/matched-current bias; corrected new NtSide1e18 ON only after clean accepted.

## 2026-11-04 — Wu n21 hole-density cutline observed; NEXT e/h overlap and J normalization
- OBSERVED SVisual C1 center Y≈5µm hDensity QW peaks x≈0.132/0.143/0.153/0.164µm, roughly 4e19 to1e20 cm^-3. Earlier eDensity also peaked across four QWs. These are image-read peak approximations, not QW-averaged or quantified spatial overlap. Strong QW4 Rad/Auger concentration remains causal UNRESOLVED.
- NEXT: overlay eDensity and hDensity from same C1 on matched X=0.12–0.17µm and log Y axis, compare QW region boundaries and carrier overlap; then audit 2D raw I, AreaFactor and operating current before rerunning post-MgFix NtSide1e18 ON matched J. IQE5V 66.2156% is model-internal, not calibrated literature confirmation.

## 2026-11-04 — Wu MgFix OFF 5V three-channel QW IQE calculated; physical validation before ON
- All 12 exact MQW regions at 5V: Rad9.902518e15 / SRH6.102184e14 / Auger4.442221e15 s^-1 um^-1 => DERIVED internal 3-channel IQE **66.2156%** (Rad 66.2156, SRH4.0804, Auger29.7040%). QW1 48.13%, QW2 59.03%, QW3 73.27%, QW4 65.60%; QW4 contributes 91.034% Rad and 95.425% Auger, so physical spatial injection imbalance remains suspect/not established.
- NEXT 1: read-only same `n21_des.tdr` inspect QW1-4 and lateral QW cuts for `eDensity/hDensity`; identify whether p/n bipolar injection broadly reaches MQW or deep QW4 dominance comes from field/high carrier accumulation. Compare center and near sidewall.
- NEXT 2: verify actual 2D `AreaFactor`, width10um normalization and current density; do not treat 5V Raw2.569e-3 as physical 3D current without evidence. Consider targeted lower/matched-current IQE, not single 5V point.
- NEXT 3: only after OFF physical review, rerun **post-MgFix** n25 NtSide=1e18 ON using same baseline settings; old n25 pre-fix physically invalid comparator. Compare at same injected J, analyze SRH sidewall separately. Validate Wu2023 paper details before declaring baseline finalized.

## 2026-11-04 — Wu MgFix OFF n21 radiative integration complete; AUGER integration NEXT
- OBSERVED Radiative 12 QW regions total9.902518e15 s^-1 um^-1; previous SRH same 12 regions total6.102184e14 s^-1 um^-1. Derived two-channel Rad/(Rad+SRH)=94.1954%, **not final IQE** because Auger pending. QW4 alone 91.0341% of all Rad. Investigate unusual per-QW distribution and physical carrier balance before accepting baseline.
- NEXT IMMEDIATE: Select field `AugerRecombination` in SVisual saved clean `n21_des` 5V, and integrate exactly same 12 Clean_QW1-4, DmgL_QW1-4, DmgR_QW1-4. Record per-region and total values, units and signs. If field unavailable or signed unexpectedly, inspect SDevice Plot/Physics before calculating IQE.
- THEN QW-specific + whole-MQW `Rad/(Rad+SRH+Auger)` with consistent regions; investigate QW4 domination and e/h profiles, 2D AreaFactor normalization, calibrate vs Wu2023. Do not compare old pre-Mg ON n25 with corrected OFF; new ON run later.

## 2026-11-04 — Next after Wu OFF n21 12-region SRH integration (IN PROGRESS)
- DONE/OBSERVED: 5V fresh post-MgFix n21 finished and saved; 12-QW-region integrated SRH =6.102184e14 s^-1 um^-1. Derived QW1 0.1053%, QW2 0.0993%, QW3 19.6986%, QW4 80.0968%, dominated by QW4; sidewall DmgL/R ~0.1003% with NtSide0, near their cross-section fraction, NOT a trap ON conclusion.
- NEXT IMMEDIATE: SVisual n21_des field RadiativeRecombination, **same exact Clean_QW1-4,DmgL_QW1-4,DmgR_QW1-4** integrate and save per-region numbers. Next AugerRecombination same selection. Sum matching QW segments, calculate IQE with consistent definitions, evaluate rate field sign and QW spatial carrier balance.
- PENDING: current 2D AreaFactor/unit checks, baseline vs Wu paper validity, *new post-MgFix* n25 NtSide1e18 trap ON followed by matched-current comparison; prior pre-MgFix ON n25 invalid for controlled split.

## 2026-11-04 — Wu post-MgFix n21 clean 5V log CHECK PASSED (NEXT PHYSICAL GATES)
1. DONE (OBSERVED): user `n21_des.log` 5.000V, anode e1.695e-4 / h2.399e-3 / total2.569e-3 raw; error .696, curve finished, fresh TDR saved, normal exit 2026-11-03 23:58:02 KST.
2. NEXT: compute QW1–4 (Clean and DmgL/R consistently) **region integrals** of RadiativeRecombination, SRH, Auger from fresh OFF `n21_des.tdr`, with field sign/unit and region boundaries checked. Ratio of global maxima is not IQE. Inspect QW spatial eDensity/hDensity profiles and highly concentrated stripes.
3. THEN: audit 2D AreaFactor/current normalization and Wu 2023 pilot physics/paper-fidelity before calling baseline validated. If OFF accepted, rerun fixed-Mg NtSide=1e18 ON (old pre-fix n25 unusable for causal comparison), verify 5V then compare at matched injected current, not voltage-only.

## 2026-11-04 ~00:55 KST — Wu MgFix OFF n21 TDR acceptor holes electrons radiative observed (NEXT VALIDATION)
- New n21 SVisual TDR maps visually validate pGaN AcceptorConcentration max2e19, global hDensity max1.165e20, eDensity max1.359e20, localized MQW RadiativeRecombination max3.434e29 (screen color legend; NOT QW-integrated). First verify exact 5V output and normal finish with tail of n21_des.log. Then sample QW1–4 carrier density and integrate Rad/SRH/Auger by region under identical definitions; investigate uneven lower-QW emission and high global carriers. Do not equate colored peak with IQE, or assumed 2D current normalization with actual J. Hold n25 until clean OFF properly evaluated.

## 2026-11-04 ~00:47 KST — Wu MgFix OFF n21 SVisual full 0-5V IV curve observed: verify 5V log and physical output
1. Read NEW post-MgFix CMP_WU_Copy/n21_des.log final ~50 lines; require actual 5.0V voltage, e/h/total terminal currents, Curve trace finished, newly dated SDevice simulation finished and output TDR (SVisual NtSide=0 IV plot now spans 0–5 V).
2. Inspect NEW n21_des.tdr pGaN AcceptorConcentration and hDensity vs old absent acceptor/hole, QW1–4 eDensity/hDensity and RadiativeRecombination/SRH/Auger; quantify consistent region integrals and assess holes reaching QWs before ON.
3. Keep preMgFix backups and n25 OFF split unrun. Plot A/um and width-normalized A/cm2 both labelled assumed; audit current normalization before absolute J, Wu paper quantitative comparisons or baseline acceptance.

## 2026-11-04 — Wu post-Mg n21 advanced to 4.332V and hole current restored (NEXT)
- n21 POST-Mg rerun is advancing. Last accepted 4.332V/t=.866477 error.24308, total raw1.488e-3 (anode hole1.415e-3, electron7.286e-5); next step 4.432V not yet converged in supplied tail. Do not stop/restart while progressing. Check final 5V solver completion and fresh TDR/log date after run.
- Then inspect pGaN AcceptorConcentration/hDensity, QW1-4 eDensity/hDensity, QW Rad/SRH/Auger and carrier balance; nominal magnesium and terminal current are not proof of free-hole/QW emission. Avoid n25 until n21 physically validated. .err reported InGaN DOSMass calculated from GaN/InN, not proven fatal; monitor other real errors.

## 2026-11-04 ~00:43 KST — Wu post-Mg SDevice n21 Newton step reduction screenshot (READ-ONLY DIAGNOSIS)
1. With post-Mg n21 SDevice running, examine live n21_des.out, .err, .log tails. Screenshot shows Newton >35 iterations then smaller step t=.637961→.642158 and datexcodes duplicate-var warnings. This is a local convergence failure, not final whole-run failure.
2. If step t advances steadily and solver ultimately writes 5V TDR, inspect pGaN acceptor/holes and MQW rates. If t stalls and step repeatedly shrinks or final failure, avoid brute-force retries: inspect specific convergence failure and project-local datexcodes duplicate redefinitions before any source/physics changes.
3. Do not run Trap ON n25; preserve pre-fix SDevice backup and corrected SDE mesh.

## 2026-11-04 — Wu n21 post-MgFix OFF validation checklist agreed (PROPOSED CHECKS)
- AFTER new clean n21 OFF SDevice, confirm new execution time and 5V solver completion (not stale Nov 3 22:02:35 log), fresh TDR saved.
- Inspect pGaN SDevice AcceptorConcentration and hDensity; compare old Acceptor=0, hDensity~1cm^-3. Then QW1–4 eDensity/hDensity, carrier transport and Rad/SRH/Auger rates in same QW volumes, compute consistent IQE only if meaningful positive recombination; nonzero free holes not equal to Mg nominal dose.
- Inspect anode/cathode e/h current partitions for restoration vs pre-fix all-electron raw 2.884e-5, but avoid forcing a specific new current or IQE target. If results abnormal investigate actual SDevice datexcodes, effective ionization/contacts/bands before ON. After OFF passes, ON NtSide split, matched-current comparison, normalization, Wu paper-fidelity validation.

## 2026-11-04 — Wu2023 pre-fix n21 n25 SDevice output backup verified (BACKUP GATE PASSED; NEXT n21 OFF ONLY)
- User verified six pre-fix n21/n25 SDevice .log/.plt/.tdr files stored in CMP_WU_Copy/preMgFix_SDevice_backup (~15 MB). Previous output preserved as comparison evidence; no post-MgFix SDevice run yet.
- NEXT run only clean Trap OFF n21 SDevice on refreshed n1_msh.tdr, not n25. After run check normal 5V numerical completion; examine SDevice acceptor and free holes and QW recombination before claiming device validity or performing ON split.

## 2026-11-04 ~00:09 KST — Wu2023 SDE pGaN negative net doping verified after local Mg map: next execution gate
1. SDE mesh doping gate PASSED (user SVisual screenshot n1_msh pGaN≈-2e19 / nGaN≈+5e18 cm^-3). Do not repeat datexcodes debugging unless new SDevice evidence demands it.
2. BACKUP old pre-fix n21/n25 5V TDR/PLT/log files (they remain useful as failure-control evidence); verify backups.
3. Run ONLY fresh clean NtSide=0 SDevice n21 against newly generated n1_msh.tdr; DO NOT run ON n25 yet. Check 5V log convergence/current, new TDR pGaN AcceptorConcentration and hDensity, and QW carrier densities and Radiative/SRH integrals. If clean hole injection remains missing, investigate ionization/contact/bands before NtSide ON. Neither free holes nor IQE confirmed yet.

## 2026-11-04 — Wu2023 SDE rerun user-reported after local Mg datexcodes: verification gate
- User reports SDE executed after installing local Mg acceptor datexcodes in CMP_WU_Copy, with old mesh backup present. No numerical fresh mesh output yet supplied. Immediately inspect NEW n1_msh.tdr SVisual DopingConcentration pGaN 0..0.12um sign (requires negative) and nGaN +5e18. If still zero check runtime local datexcodes pickup and species chemical/active linkage, NOT SDevice rerun. If negative, validate newly calculated SDevice OFF hole density/AcceptorConcentration and QW recombination before ON.

## 2026-11-04 — Wu2023 project-local Mg acceptor map and mesh backup verified (READ-ONLY CHECK PASSED; NEXT GATE SDE-ONLY)
- User verified CMP_WU_Copy/datexcodes.txt 3.5 KB with uncommented Mg acceptor mapping for GaN (active=MagnesiumActiveConcentration, ionized=MagnesiumMinusConcentration), plus backup n1_msh_before_MgFix.tdr 962 KB. Do not alter global installed datexcodes.txt.
- NEXT: From SWB, run SDE node ONLY, explicitly avoid running downstream n21/n25 SDevice. Verify new n1_msh.tdr pGaN signed negative DopingConcentration and positive nGaN donor ~5e18 (also MgActive profile retained). If no negative pGaN, inspect actual SDE execution working directory / effective datexcodes and whether MagnesiumConcentration chemical species is required before any further changes. If negative, test OFF SDevice holes, QW radiative/SRH then ON. Original 5V output preserved.

## 2026-11-03 — Wu2023 school SDevice IncompleteIonization switch matches Mg Species: next controlled fix
- No SDevice Physics or GaN Ionization Species change needed at this gate: pp21_des.cmd and pp21_des.par both reference MagnesiumActiveConcentration (confirmed actual school files). Missing Mg acceptor registration is most probable.
- Preserve original school n1_msh.tdr and 5V n21/n25. Use isolated Wu test project and project-local datexcodes from installed official GaN example; don't modify global lib. Run SDE/mesh only, check top pGaN negative DopingConcentration and nGaN positive5e18, then new OFF SDevice holes/Acceptor. Treat unverified runtime dir and 5V physics as unresolved until tested.

## 2026-11-03 — Wu2023 pp21_des.par Mg ionization species confirmed: next command and SDE-only gate
- Actual school pp21_des.par confirmed GaN Ionization Species(MagnesiumActiveConcentration) E0=0.15 alpha0 g4, which is NOT Mg acceptor registration; E0 is generic rather than Wu sourced. First check actual school pp21_des.cmd Physics IncompleteIonization switch and other effective parameter linkage via grep.
- Then in isolated project copy use documented project-local datexcodes Mg acceptor mapping chemical=MagnesiumConcentration, active=MagnesiumActiveConcentration, ionized=MagnesiumMinusConcentration (never modify installed global file); verify real SWB working-directory application. Run SDE mesh-only first to verify negative pGaN net doping; then clean SDevice QW holes/rec. Keep n21/n25 5V outputs archived.

## 2026-11-03 — Wu2023 school pp1_dvs MgActive-only confirmed: next validation gate
- READ school's actual pp21_des.par ionization Species/parameters and effective runtime SWB working-directory overrides (SDE pp1_dvs.cmd line61 confirmed MgActive-only p-GaN). Default installed Mg acceptor mapping commented out, local/home datexcodes absent at checked locations.
- Prepare *isolated*, project-scoped datexcodes mapping using verified installed GaN example (do not edit global library). Run only SDE mesh to confirm negative pGaN DopingConcentration (vs 2e19 MgActive chemical/active profile). After mapping gate, run OFF SDevice and examine acceptor, holes, QW rates; preserve prior n21/n25.

## 2026-11-03 — Wu2023 Mg net-doping map diagnostic (OBSERVED)
- User SVisual n1_msh DopingConcentration plot: p-GaN blue near 0; n-GaN +5e18 cm^-3. Earlier same n1_msh showed p-GaN MagnesiumActiveConcentration 2e19 cm^-3.
- Mg field exists but does not contribute to net p-type doping; SDevice AcceptorConcentration 0 and hDensity near zero are consistent. Dopant-species mapping is suspected, exact definition not yet inspected.
- Next: read local and installed datexcodes.txt magnesium donor/acceptor definitions before editing; require negative p-GaN net doping in re-meshed copy, then test SDevice. No code modified.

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

## 2026-11-03 — Wu2023PHY immediate next from actual n21 3.713V log
- RUN IN PROGRESS at n21 new CMP_WU_Copy. Last accepted 3.713V contact currents: anode electron=1.374e-5, hole=1.885e-29, total=1.374e-5 raw; next step calculating. Wait for 5V finish, do NOT relabel as physical LED functioning.
- When done: record actual 5V terminal e/h, `Curve trace finished` and TDR saved. Read generated clean 5V TDR: pGaN `AcceptorConcentration` / `hDensity`/hole quasi-Fermi, nGaN donor/eDensity, QW1–4 eDensity/hDensity, BandEdges, radiative and SRH maps. Electron dominated anode current raises critical injection concern.
- No code edits or trap ON comparisons until clean QW electron/hole injection verified. Current 2D raw units unverified.

## 2026-11-03 21:45:44 KST — Wu2023PHY CMP_WU_Copy n21 SDevice stopped on MISSING PARAMETER FILE (OBSERVED / CAUSE CONFIRMED)
- User pasted exact `tail -n 100 CMP_WU_Copy/n21_des.log`: mesh successfully read and 33 semiconductor regions / 40006 triangle elements were enumerated, doping grid `n1_msh.tdr` successfully read. Immediately after `Reading parameter file 'pp21_des.par' ...` message `Cannot open parameter file 'pp21_des.par' !` causes SDevice exit. Log grep line808 shows same. **This is first confirmed blocker; not yet a physics/solver convergence problem**.
- Nonfatal Plot alias warnings: SRHRecombination and eAmorphousRecombination/eAmorphousTrappedCharge aliases in old runtime. They are unrelated to this stop.
- Current independent candidate `CMP_BASELINE_3.2.0_WU2023PHY/sdevice_des.cmd` declares `Parameter="@parameter@"`; `sdevice.par` is a separate newly added file. Workbench needs the first SDevice tool's Parameter input to contain the companion par text, set as shared sdevice.par or an individual file per tool so preprocessing generates `pp21_des.par`.
- **Suggested SWB fix (NOT executed):** select first SDevice tool icon -> Tool > Edit Input > Parameter (or right click icon -> Edit Input -> Parameter), choose empty/create file if needed, paste committed `sdevice.par` contents, save; confirm SDevice Tool Properties Common File vs Individual File as appropriate (two SDevice columns); verify `sdevice.par` and new `pp21_des.par` exist when preprocessing; then rerun failed SDevice only, not SDE. Further syntax/material/physics issues may still appear after this blocker; do not say fixed until new run.
- **Additional mesh caution:** reported min-angle 0.03724225° and worst quality ratio ~769; non-Delaunay elements0. Mesh generated/loaded but quality warrants later convergence validation, not the cause of missing par.
- Wu old baseline and current GitHub source remain unchanged. NO 5V result from Wu Copy has been observed.

## 2026-11-03 — Wu2023PHY Vstop=5 error; immediate diagnosis
- No separate Vstop0.1 run required when 0→5 Quasistationary input already launched; do not restart blindly.
- User screenshot reports error in first new candidate run. P0: find latest school SWB `n*_des.log` or `n*_dvs.log` / `n*_msh.log`; inspect first error and `pp*_des.cmd` / `pp*_des.par`. Do not infer failure root from screenshot alone.
- Only after exact error: fix minimal offending file while preserving 3.0.0 parent and 3.2.0 current revision history; retest preprocess/SDE/SDevice as appropriate. For successful 5V sweep, evaluate clean QW carriers and current, NOT just solver completion.

## 2026-11-03 — Wu2023 candidate 3.2.0 next gate (PROPOSED/UNRUN)
- P0 Open new SWB project named `CMP_BASELINE_3.2.0_WU2023PHY`, import SDE/SDevice/sdevice.par/SVisual from GitHub candidate README. Do NOT overwrite school `CMP_WU` or old results.
- P0 SDE mesh/PP check: n-GaN donor `nSiliconActiveConcentration`, pGaN `MagnesiumActiveConcentration` really appear as donor/acceptor. Verify 3nm QW/5nm edges/contact p to n, no orphan regions. At present 33 active material partitions with EBL0.
- P0 SDevice `@parameter@` check for valid .par and `LatticeParameters`, Mg Ionization, `Thermionic`/PF syntax on T-2022.03. SWB params: NtSide0, Vstop0.1 then 5 after gate, TrapEt0.75, TrapSigmaN/P1e-15. New version has no PolAct parameter.
- P1 If syntax and doping verified, clean 5V e/hDensity, bands, quasi Fermi, current vectors, QW recombination and current unit; if near 0, diagnose contact/species/heterointerface before Trap ON. Later match-current Trap ON, PF control and current normalization.
- P1 Acquire Wu 2023 full Fig1 and methods: pGaN thickness, EBL, contacts, trap Et and sigma, actual field-trapping model, c-axis, quantum transport. Do not assert that pilot values are Wu reported.

## 2026-11-03 — CORRECTION: Wu (2023) paper-only baseline implementation (user confirmed, source checked): revised priority
- P0 SOURCE: Only Zhuang Wu et al. 2023 (10.1016/j.micrna.2023.207542) is the intended Wu baseline. Prior redesign recommendations using a different paper are withdrawn.
- P0 Geometry: retain paper-supported W10um, nGaN3.9um, Si5e18, 4 In0.08 QW3nm, 8nm GaN barrier and 5nm sidewalls. Verify actual paper Fig1(a) EBL/other vertical layers/contacts (unconfirmed); no borrowing from Kou or old V2.
- P0 Physics: Wu2023 explicitly uses piezoelectric polarization and Mg incomplete ionization; old Wu10 PolAct0/disabled Mg-ionization is smoke only. Verify Mg chemical 2e19 vs active/free hole, and installed MaterialDB species before coding physically grounded polar/Mg models.
- P1 Current diagnostics: preserve n21/n25 5V TDR/PLT and check doping, e/hDensity, band/quasi-Fermi profiles, current units and PP. Tiny currents not automatically explained by EBL omission or PolAct0. Once geometry and physics justified, run clean OFF and then ON with same validated setup.
- P1 Traps: Wu2023 mentions local-electric-field-related trapping, sidewall acceptor defect; current uniform static bulk traps are simplification. Compare paper method before freeze.
- No school model edits or new SDevice runs recorded here.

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

## 2026-11-03 ~20:46 KST — JuSubin Kou4 SDE-only NEXT (PROPOSED)
- New source committed `CMP/tcad/candidates/CMP_BASELINE_3.1.0_KOU4FULL/sde_dvs.cmd` and README. **NO server run, no SDevice yet**.
- JuSubin first: separate SWB `CMP_BASELINE_3.1.0_KOU4FULL`→ SDE-only preprocess/mesh→ verify region/material/contacts/5nm strips/QW widths/mesh → send logs. After pass construct Kou-specific SDevice; do not blindly reuse Wu/Wu-traps or old Kou V2. Wu candidate remains separate.
- Common model comparison at matched 4µm and validated J/2D normalisation; baseline selection remains OPEN.

## 2026-11-03 ~17:43 KST — 주수빈: Wu10 Full2D **NEW PROPOSED CODE** SDE-only first validation
- **Owner 주수빈; distinct from Lee's continuing POL0NOSHELF gate below.** User directed starting code, new candidate source actually committed: `CMP/tcad/candidates/CMP_BASELINE_3.0.0_WU10FULL/{sde_dvs.cmd,sdevice_des.cmd,README.md}`. Source code creation confirmed by GitHub; **not preprocessed, mesh-generated or school-server simulated**.
- **IMMEDIATE NEXT for JuSubin:** on actual school server, create a separate SWB project `CMP_BASELINE_3.0.0_WU10FULL` only after checking folder/name conflicts, paste full `sde_dvs.cmd` as SDE input, preprocess/build **SDE alone**; inspect region/material names, 5nm dual damage strips, QW3nm/8nm barrier widths, contacted outer boundaries, mole fraction0.08, mesh min-angle/min-edge, doping and x vertical/y lateral. Show SDE log and `pp1_dvs.cmd` before running SDevice.
- **NEXT AFTER SDE PASS only:** set SWB node params `NtSide=0`, `PolAct=0`, `Vstop=0.1` for short clean SDevice **numerical** smoke, verify runtime. Do NOT treat this as validated Wu physics or A/B baseline until missing Wu EBL/pGaN/contact/Trap data and Mg species ionization/strain/parameters are confirmed and verified.
- This is a **new source line** and does not override Lee's next read-only full/clone diff (below), nor change protected `CMP/COMMON_BASELINE.md`.

## 2026-11-03 — Claude review: FIRST read-only POL0NOSHELF single-variable validity gate (PROPOSED, NOT RUN)
- **Owner:** 이택규; Source: user-forwarded Claude independent PolAct=0 assessment, not new server output or a final team decision. Claude recommends provisional PolAct0.5 Baseline B (physical FREEZE HOLD) and Project A `CONDITIONAL GO` for **deck preparation only**.
- **Immediate NEXT ONE:** in Bash, compare original `/user/semi/semi437/CMP_BASELINE_2.0.0_V2` versus clone `/user/semi/semi437/CMP_BASELINE_2.1.0_POL0NOSHELF`: mesh md5, preprocessed `pp1_dvs.cmd` diff, `pp2/pp6_des.par` diff, `pp2/pp6_des.cmd` diff `-w -B`. Record provenance, allow only intended `PolAct 0.5→0`, don't assume line numbers or source formatting establish effective equivalence; `-w -B` alone may leave comments or preprocessed node labels differing.
- **If validity gate passes:** using full old/new n2/n6 PLT histories, test current-range overlap and calculate matched-current QW4 share, `IQE_sim` (define rate sum/current mapping first) and Trap ON/OFF efficiency loss. No extrapolation or reuse of same-voltage 3.3% vs ~34% as matched-current result.
- **Claude proposed interpretation:** QW4 share stays OFF 99.88898644% / ON 99.96413545% under PolAct0 despite 132×/493× change in native I at 3.6V. H1 sole polarization-driven localization weakened; H2 quantum-uncorrected classical DD hypothesis not tested. Neither is proven causal.
- **Decision gate (Claude proposal, not physics law):** Project A code/design may begin, but A-effect interpretation/report requires input equivalence, same-current Trap-loss sign and ±25% heuristic consistency, plus explicit QW4/model limits. Later band-offset-only sensitivity requires user approval. Do not alter protected Baseline. Original detailed Claude text verbatim in Lee TIMELINE.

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

## 2026-11-02 — Lee pasted full SDevice into new shelf-free POL0 clone (USER-REPORTED, NO RUN VERIFIED)
- 사용자: 잘못된 shelf 포함 복사본을 중단하고 정확한 `CMP_BASELINE_2.0.0_V2`를 새 복사한 프로젝트에서 PolAct=0 SWB 파라미터 및 GPT 전체 SDevice 코드 붙여넣기까지 완료했다고 보고. 원본 SDE와 PAR는 수정 없이 유지한 것으로 설명. 실제 clone 유효 SDevice/geometry 증거는 추가 확인 전.
- **NEXT MINIMAL:** 새 SDE mesh에 옆 턱이 없는지 확인 (올바른 원본에는 Wshelf=0). 그다음 n2 NtSide=0 우선 실행하여 pp `activation=0` / `Iterations=12` 및 solver convergence 확인; n6는 후속. PolAct=0은 진단 전용 (EBL 포함 global); 기존 baseline과 정확히 단일 변수 비교할 수 있는지는 소스/PP 동일성 검증 필요. 새로운 결과/성공은 아직 없음. Baseline B/FREEZE HOLD.

## 2026-11-02 — Lee parameter changed on shelf-free clone; full copy-paste SDevice delivered (USER-REPORTED, NO RUN VERIFIED)
- 올바른 shelf-free `CMP_BASELINE_2.0.0_V2`를 다시 복사한 후 이택규가 SWB **파라미터 변경 완료**라고 보고. 새 복사본 실제 폴더명/PolAct=0/다른 파라미터 동일성은 화면/pp로 재확인 필요.
- 기존 V2.1 SDevice와 기능상 동일한 전체 복붙 텍스트 제공: `activation=@PolAct@`, Math `Iterations=12` 포함. 코드를 실제 편집기에 적용했다는 사용자 응답은 아직 없음. Original V2.1 수정 금지.
- NEXT: SDE Wshelf=0, mesh에 우측 shelf 없는지 먼저 확인; SWB 새 파라미터/pp `activation=0`/`Iterations=12`, SDE/PAR/mesh/solver/contacts 동일성 검사; 그다음 n2 Trap OFF 진단 및 n6 follow-up. 사용자 사전 결과 판정 gate 및 기존 matched-current IQE_sim 기준 계속 보류. Physical Baseline B/FREEZE HOLD.

## 2026-11-02 — POL0DIAG geometry blocker: likely copied shelf-retained V2_Copy (STOP/REBUILD CORRECT BASE)
- User now states new POL0DIAG was copied from `CMP_BASELINE_2.0.0_V2_Copy` (or old Copy version) rather than shelf-free `CMP_BASELINE_2.0.0_V2`. SVisual `n1_msh` displayed right-side ledge/shelf Y≈2.0→2.5um; original V2.1 verified prior `Wshelf=0`, half lateral 2.0um. Wrong lineage is USER-REPORTED and image supports inconsistency; definitive new input code diff still pending.
- **STOP** interpreting/scheduling this run as controlled PolAct diagnostic. Keep outputs for audit, **do not change frozen original**.
- **NEXT:** choose **actual `CMP_BASELINE_2.0.0_V2` (without `_Copy`)** in SWB and create new safeguarded clone with distinct version-compliant name; do not overwrite mistaken POL0DIAG until archived. Clone SDE/PAR/SDevice/mesh and all settings, change only SWB `PolAct 0.5→0`, keep n2 first, n6 later. Check `Wshelf=0`, `Xend=Xs=2um`, no visual protrusion, preprocess activation=0 and Iterations=12 before solver. Predeclare heuristics and matched-current IQE_sim for comparison; no physical Baseline promotion. B/FREEZE HOLD.

## 2026-11-02 23:33 — Lee intends to run new POL0DIAG n2 (USER INTENT; NO EXECUTION VERIFIED)
- User wants to start testing `CMP_BASELINE_2.1.0_POL0DIAG` without further preprocess steps and asks if safe. New clone SWB PolAct=0 and stored SDevice macro/Iterations12 observed; actual source/PAR/SDE/mesh equivalence and pp effective settings remain unverified. Do NOT claim simulation has run or guarantee scientific single-variable equivalence.
- Recommended n2 (`NtSide=0`) first; once produced, check `pp2_des.cmd` for `activation=0` and `Iterations=12`, then `n2_des.log` convergence and file/parameter provenance, followed by n6 if appropriate. Missing preprocessed pp files before running is not an error by itself. Global PolAct=0 also modifies EBL heterointerface and cannot be adopted as physical Baseline. Prior same-current IQE_sim and H1/H2 thresholds still need sign-off before result interpretation. Original V2 baseline protected.

## 2026-11-02 — Confirmed POL0DIAG top-level pp absent; preprocessing next (READ ONLY / NO RUN)
- 학교 서버에서 `~/CMP_BASELINE_2.1.0_POL0DIAG`를 정확히 대상으로 `find . -maxdepth 1 -name 'pp*_des.cmd' -print` 두 차례, 빈 출력. **현 프로젝트 최상위에서 아직 pp 전처리 산출물 발견되지 않음**, 잘못 만든 소자라는 뜻은 아님; 전체 하위폴더 검색/전처리 수행 여부는 미확인.
- NEXT: SWB 새 프로젝트 n2 노드와 의존성(SDE mesh), 복사한 SDevice / PAR / SWB parameter 연결 확인 → 가능한 경우 SWB n2 **preprocess-only** 실행 → `pp2_des.cmd` 등 유효 입력에서 `Piezoelectric_Polarization(strain activation=0)`, `Iterations=12` 및 원본 대비 기타 동일 조건 확인 → 이후 solver 진단 실행 결정. n6 후속. 원본 V2 불변, Baseline B FREEZE HOLD.

## 2026-11-02 — POL0DIAG csh prompt recovery and PP file presence check (NO RUN)
- User submitted terminal output: previous Bash-only loop failed `for: Command not found`, `do: Command not found`, `f: Undefined variable`, and shell now shows `else?`. This is a ChatGPT-supplied shell syntax incompatibility with csh/tcsh, not TCAD run failure.
- **NEXT ONE STEP:** press `Ctrl+C` to cancel unfinished shell construct; at normal `$` prompt run `find . -maxdepth 1 -name 'pp*_des.cmd' -print` (read-only, csh-compatible). If no pp files, SWB preprocess-only path to be clarified; if files, inspect activation=0 and Iterations=12. No SDevice solver RUN until effective settings/diff verified.
- Original V2 baseline remains protected, POL0DIAG PolAct=0 shown in SWB; saved SDevice source grep confirmed macro and Iterations=12. Other pp/SDE/PAR/mesh equivalence, prior same-current IQE_sim and predeclared thresholds still pending. Baseline B FREEZE HOLD.

## 2026-11-02 — POL0DIAG SDevice macro+Iterations12 grep PASS; next pp existence (OBSERVED; NO RUN)
- User terminal confirmed `~/CMP_BASELINE_2.1.0_POL0DIAG/sdevice_des.cmd`: line39 `Piezoelectric_Polarization(strain activation=@PolAct@)`, line276 global `Iterations=12`. This fixes the previously identified unintended 20-vs-12 source difference.
- **NEXT:** new project `ls -l pp2_des.cmd pp6_des.cmd` (read-only). If present, check effective `activation=0` and global `Iterations=12`; if absent, SWB **Preprocess only**, not solver run, before checking same. Further gate: original vs clone SDE/PAR/mesh/input differences only intended PolAct, existing n2/n6 matched-current IQE_sim, predeclared heuristic thresholds lock before diagnostic execution.
- No solver run/result; original `CMP_BASELINE_2.0.0_V2` protected; Baseline B/FREEZE HOLD.

## 2026-11-02 — After Lee reports pasting full POL0DIAG SDevice (USER-REPORTED, PRE-RUN)
- 이택규가 clone `CMP_BASELINE_2.1.0_POL0DIAG` SDevice에 전체 입력을 복붙하여 `Iterations=12` 복원했다고 **보고**. 아직 디스크 코드/pp 또는 실제 실행 로그를 확인하지 않음. SWB 두 행 PolAct=0은 이전 화면에서 직접 확인됨.
- **NOW NEXT (READ ONLY):** clone 저장 파일의 `Piezoelectric_Polarization(strain activation=@PolAct@)`, global `Math Iterations=12` grep 출력 확인. 이후 preprocess-only를 통해 clone n2/n6 유효 `activation=0`, `Iterations=12`, 나머지 SDE/PAR/Solve/mesh 동일성 확인. 새 실험 전에 기존 n2/n6 동일 전류 IQE_sim baseline 확보 및 Claude heuristic thresholds 사전 선택/기록 필요.
- **NO RUN / B FREEZE HOLD**. 원본 프로젝트 변경 금지, PolAct=0은 global EBL effect가 있는 진단 전용.

## 2026-11-02 — Minimal copy-paste Math block offered to restore Iterations=12 (PROPOSED, NOT APPLIED)
- 사용자 요청: 자동 cp 명령 대신 SWB SDevice 편집기에 직접 복붙할 수 있는 코드 제공.
- ChatGPT는 사용자 제공 실제 diff의 유일한 기능적 SDevice 차이(원본 `Iterations=12`, 복사본 `Iterations=20`)를 수정하기 위해 **Math 블록만 원본과 동일한 값**으로 교체하는 코드 제시. 나머지 original/clone diff는 주석/포맷 차이로 확인됨. Polarization line `Piezoelectric_Polarization(strain activation=@PolAct@)`은 유지, SWB Parameters는 PolAct=0(사용자 화면 관측).
- **사용자 적용 전**: 편집 실행 증거/결과 없음. 적용 후 clone SDevice의 `Iterations=12` 및 preprocess `activation=0` 확인, 다른 입력/물성/PAR·mesh 비교, 같은전류 IQE_sim 및 판정 기준 고정 전 solver RUN 금지. 원본 보존, B/FREEZE HOLD.

## 2026-11-02 — Lee next fix: restore clone SDevice source byte-for-byte (NO RUN)
- **OBSERVED:** 실제 원본/복사본 `sdevice_des.cmd` diff에서 solver `Iterations=12 → 20` unintended 변화. 분극 `activation=@PolAct@`는 원본과 복사본 동일; 앞서 SWB 표시값은 복사본 PolAct=0.
- **NEXT ONLY (PROPOSED, NOT YET EXECUTED):** clone의 `sdevice_des.cmd`를 `.bak`으로 보존하고 원본 `CMP_BASELINE_2.0.0_V2/sdevice_des.cmd`를 clone의 같은 이름에 복사한 후 `cmp`로 바이트 동일 확인. 다음 preprocessed pp에서 clone activation=0, Iterations=12 확인. SDE/PAR 및 다른 SWB parameters/mesh 동일성, 기존 PLT 동일전류 IQE_sim, Claude threshold 잠금 등 추가 gate 미완료. solver Run 금지, B/FREEZE HOLD.

## 2026-11-02 — Pre-run blocker: uploaded SDevice candidate Iterations=20 vs actual pp=12 (NO RUN)
- User attached 2026-10-13-marked `sdevice_des.cmd` text. It already contains `Piezoelectric_Polarization(strain activation=@PolAct@)` (line38), thus no need to edit that line for SWB PolAct=0. **But** attached Math section has `Iterations=20` (line275) versus user-observed original `CMP_BASELINE_2.0.0_V2/pp2_des.cmd` and `pp6_des.cmd` `Iterations=12` on 2026-10-31.
- **NEXT READ ONLY FIRST:** compare actual server original/new `sdevice_des.cmd` (and other source/PAR as appropriate), determine whether uploaded text is just an old unexecuted template. If clone's actual source has Iterations=20, restore exact original deployed solver configuration (12) before any run. Confirm PolAct=0 effective in preprocessed copy and source diff is single intended change only. Do not paste old proposed 20-iteration deck wholesale. Existing n2/n6 same-current IQE_sim still pending. NO RUN / B FREEZE HOLD.

## 2026-11-02 — Lee screenshot verifies PolAct=0 in both SWB nodes; pre-run check next (OBSERVED / NO RUN)
- Copied project `CMP_BASELINE_2.1.0_POL0DIAG` screenshot shows n2-equivalent `NtSide=0` and n6-equivalent `NtSide=1e18`, both **PolAct=0**, `Wedge=0.1`, `Bspan=0`, `NCEdge=0`, `V1=2.0`, `Vmax=3.6`; NPlot=8/0 respectively. User reports only PolAct edited; comparison to original not independently proven.
- **NEXT SINGLE READ-ONLY ACTION:** inspect SDevice source `Piezoelectric_Polarization` / `activation` / `PolAct` binding in copied project. Then preprocess new nodes without solving and compare effective `pp` vs original (normalize filenames/node IDs; confirm only intended activation difference), verify clone source/PAR/input, existing n2/n6 same-current IQE_sim and user approval of heuristic gates before solver run.
- PolAct UI change ≠ proof actual solver uses PolAct=0; **NO RUN** and Baseline B/FREEZE HOLD. Original protected. Global activation affects EBL too.

## 2026-11-02 — Lee reports new SWB project CMP_BASELINE_2.1.0_POL0DIAG created (USER-REPORTED, NO RUN)
- 이택규는 SWB에서 `CMP_BASELINE_2.0.0_V2`를 복사하고 `CMP_BASELINE_2.1.0_POL0DIAG` 이름으로 프로젝트를 만들었다고 보고. 서버의 실제 입력/설정 일치 여부 및 실행 결과는 검증 전.
- **NEXT ONE STEP:** 새 복사본 프로젝트의 SWB Parameters 표에서 `PolAct=0.5`를 `0`으로만 바꾸고, 다른 파라미터/노드 구조는 유지한 채 표 스크린샷으로 확인. 원본 변경 금지. Run 아직 금지.
- **PRE-RUN GATES:** 원본/복사본의 유효 입력·mesh·contacts·solver·PAR를 비교하고 preprocess `pp` diff에서 activation에 따른 차이만 확인; 기존 n2/n6 .plt 동일전류 IQE_sim 기준 계산; Claude 제안 H1/H2/Project A 판정 기준 사전 최종 확정 후 진단 n2(Trap OFF), 필요 시 n6(Trap ON). `PolAct=0`은 EBL 계면 분극까지 바꾸는 비물리적 진단 전용, Baseline 후보 아님. B/FREEZE HOLD.

## 2026-11-02 — Lee selects manual SWB project creation and paste (PROPOSED, NO RUN)
- 이택규: “내가 그냥 직접 만들어서 코드랑 파라미터 넣을게.” 작업 방식은 **SWB 신규 프로젝트 직접 생성 + 기존 V2.1 원본 SDE/SDevice/PAR 코드 및 파라미터 복사 입력**으로 변경. 실제 신규 프로젝트 생성, 파일 입력, 시뮬레이션 수행은 보고되지 않음.
- 새 프로젝트 임시 이름 제안: `CMP_BASELINE_2.1.0_POL0DIAG` (실제 학교 서버 내 중복 및 부모 프로젝트 검증 전 확정명 아님). 원본 `CMP_BASELINE_2.0.0_V2` 절대 수정 금지. 새로 짜는 코드가 아니라 원본 전체 원문 복사 후 SWB PolAct만 0.5→0 단일 변수 변경; NtSide=0 먼저, NtSide=1e18은 이후 필요 시.
- 실제 SWB 원본에서 `activation=@PolAct@` 바인딩, 모든 다른 파라미터·물성·Solve·Math·mesh·Electrode·모델이 동일한지 검사. 입력 후 preprocess 생성 pp(원본 대 신규)의 정상화된 실제 조건 diff가 activation만 변경되었는지 검증 전 solver 시작 금지. 직접 수작업 복붙은 다른 입력 누락 위험이 존재.
- 실험 판정 thresholds/Project A 25% 허용범위는 아직 이택규의 수치 확정 응답 없음. 기존 n2/n6 PLT 동일 전류 IQE_sim 읽기 전용 산출도 미수행. PolAct=0은 진단 전용(EBL global effect), Baseline B physical FREEZE HOLD, 실제 코드 수정/실험 없음.

## 2026-11-02 — Lee PolAct 진단 진행 의사 확인 및 사전 검증 단계 (PROPOSED, NO RUN)
- 이택규 질문: “일단 수정해서 돌려볼까?” — 진단 실험 추진 의향으로 해석하되 **실제 학교 서버 실행이나 원본/복사본 수정이 수행됐다고 기록하지 않음**.
- ChatGPT 권고: 이전 Claude 판정 gate(1%/80%, 0.1%/99%, Project A ±25%)를 결과 확인 전에 고정하는 방향. 사용자로부터 gate 숫자 최종 채택 답변은 아직 없음.
- 실행 범위 권고: n2(NtSide=0) 먼저 smoke/비교 확인 후 n6(NtSide=1e18) 순차 진행. 양쪽 조건의 결과가 있어야 Project A 동일 전류 Trap 비교 가능하며 사용자 실행 범위 최종 확정은 아직 없음.
- **NEXT READ ONLY**: 학교 서버에서 원본 CMP_BASELINE_2.0.0_V2의 `sdevice_des.cmd`, `pp2_des.cmd`, `pp6_des.cmd` 실제 PolAct 바인딩/적용 확인. 기존 n2/n6 .plt 동일 전류 IQE_sim 기준 계산. 원본 프로젝트 변경하지 않음.
- 그 다음 SWB 프로젝트 복사본/이름 확인, 복사본 파라미터만 PolAct 0.5→0 설정, preprocessed pp에서 의도된 activation 변화만 있는지 diff 확인한 후 새 노드 실행. Global activation의 EBL 영향 때문에 원인 단독 확정 불가. 현재 **어떤 코드 변경/시뮬레이션도 실행하지 않았음**. Baseline B/FREEZE HOLD 계속.

## 2026-11-02 — 사용자 결정 대기: 이택규 PolAct 진단 실험 (NO RUN / FREEZE HOLD)
- **결정 1 [미선택]:** 실험 전 Claude 제안 판정 기준을 **그대로 채택**하거나 **값 수정(수정 수치 기록)**. H1: QW1 중심 JnX/J≥1% 및 QW4 방사비중<80%. H2: JnX/J<0.1% 및 QW4>99%. 그 사이/혼합: 양쪽 기여 또는 원인 판정 보류. 문헌 검증 값이 아닌 사전 설정용 heuristic.
- **Project A 사전 기준(제안, 미승인):** 동일 전류 `IQE_sim=q∫Rad_QW/I`의 Trap OFF→ON 감소율이 PolAct=0.5 및 0에서 같은 부호, 상대 차이 ±25% 이내. 감소율/상대차 산식 및 오차 정의는 사용자 결정 전 명시 필요.
- **결정 2 [미선택]:** (가) n2 NtSide=0 + n6 NtSide=1e18 두 노드를 함께 진단(Claude 추천; 시간 약 2배라는 추정, 실제 시간 미검증); (나) n2만 우선 진단하고 Project A 판단 시 n6 추가.
- **모든 선택에서 고정:** 원본 `CMP_BASELINE_2.0.0_V2` 보존, SWB 보호 복사본에서 PolAct **0.5→0만 변경**. Claude가 보고한 덱 21행 `activation=@PolAct@`는 실행 전 실제 덱/pp에서 재확인. 메시·전극·par·Thermionic/Formula=1·Fermi·재결합·Math(Iterations=12)·Solve 램프 동일. 원본과 복사본 pp diff가 활성화 설정 **한 줄만** 달라지는지 검증. Global activation은 EBL 계면에도 영향을 주며 PolAct=0은 진단용, Baseline 후보가 아님.
- **실행 전 READ ONLY:** 기존 n2/n6 .plt로 동일 전류 `IQE_sim` 기준값을 계산. 아직 계산·복사·실험을 수행하지 않았으며 **이택규 승인도 없음**. Baseline B / FREEZE HOLD 유지.
- 기존 11/02 오전 QW4 계획의 CSV sheet 적분 단계는 밤 Claude 결정에 따라 불필요(SUPERSEDED); 이 결정 대기 단계로 대체.

## 2026-11-02 — Lee requests independent Claude decision review before next TCAD run (HANDOFF PROPOSED, NO RUN)
- Worker Lee requested a concise independent Claude reassessment because extensive read-only QW4 audits have become repetitive. ChatGPT proposes STOP additional data-gathering for now, classify physically-verified vs unexplained evidence, and request Claude to decide whether a single controlled sensitivity test is actually informative and whether provisional Project A work can proceed.
- Evidence already available: n2 QW4 fraction of four QW radiative ~99.9688%; n6 ~99.9929% (not IQE). Existing n2 3.6V Y=1um QW1 vs QW4 pointwise n ratio~208.95, p ratio~481.26, n*p~100558; Rad/(n*p) both ~2e-11 cm3/s. Fine CSV electron-current-versus-q-integrated-recombination consistency QW1~99.9994% and QW4~99.9921% across well+adjacent barrier ranges. QW4 focusing causal physics remains unresolved. B2 broad-window ΔeQF=0.25042766eV cannot alone prove bottleneck.
- PROPOSED Claude independent review, NOT YET SENT: Read live GitHub state/protocol, independently triage hypothesis/data gaps, state minimal go/no-go physical validity requirements for Project A, critique candidate protected-copy n2 same-mesh Trap-OFF interface-polarization activation 0.5→0 diagnostic and its interpretation, propose at most one decisive authorized run with predeclared metrics. No authorization for any new simulation, baseline modification, or suggested Claude result. Baseline B physical FREEZE HOLD.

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

## 2026-11-02 — Lee InN documented strain polarization equation inspected; pause MaterialDB audit (OBSERVED, NO RUN)
- User's read-only installed T-2022.03 InN.par lines 525–570 show strain-mode Pz=psp_z+2*d31*strain*(c11+c12-2*c13^2/c33), strain=(1-relax)*(a0-a)/a, plus stress-model tensor and crystal/simulation coordinate transformations. No numeric formula assignment shown in this excerpt or prior full 525–645 assignment grep.
- Confirmed only documentation/formula source; actual runtime InGaN interpolation, default formula, applied strain and cause of n2 QW4 ~99.97% concentration UNRESOLVED. No code change, no new simulation. Physical Baseline FREEZE HOLD.
- Lee wants to stop repetitive material-file lookup now. NEXT: return to existing n2 QW4 mechanism validation with read-only runtime/model provenance and 2D transport evidence; prioritize direct decisive checks, not more repetitive MaterialDB greps. Sensitivity tests only with approval.

## 2026-11-02 — Lee InN piezo formula assignment absent in block (OBSERVED; NO RUN)
- OBSERVED from user executed awk with NR 525..645 over installed T-2022.03 MaterialDB/InN.par Piezoelectric_Polarization section: only a0=3.189 Angstrom (line639), a=3.54 Angstrom (line640), relax=0.1 (line641) matched; there was no explicit assignment formula = within the inspected 525–645 range. This confirms absence of literal formula assignment IN THAT BLOCK, not which default formula SDevice uses and not polarization-model inactivity.
- Existing n2 source pp2_des.cmd has Piezoelectric_Polarization(strain activation=0.5) and DefaultParametersFromFile; archived n2 QW1–QW4 Px center matches +8.2162955e-7 C/cm2, but InGaN effective material coefficients/strain and default formula NOT VERIFIED. QW4 ~99.97% QW radiative share cause UNRESOLVED; baseline B physical FREEZE HOLD. No new simulation or any source/material/mesh editing.
- NEXT READ ONLY: inspect unexamined opening of InN Piezoelectric_Polarization block lines 525–570, especially comment about formula default. Then determine actual T-2022.03 default and n2 runtime InGaN material parameter inheritance, without speculative model changes.

## 2026-11-02 — InN piezo coordinate transform documentation inspected (OBSERVED; NO RUN)
- 이택규 user-pasted installed T-2022.03 MaterialDB/InN.par lines 570–600 (read-only): documentation says stress tensor is transformed from stress-system to crystal-system, polarization computed using strain/stress model, then polarization vector transformed crystal-system to simulation-system. Excerpt displays an illustrative LatticeParameters example, NOT n2-specific active geometry; previous source-based n2 LatticeParameters X=(0,0,-1), Y=(1,0,0) must be used for interpreting Px sign.
- These lines do NOT contain a numerical Piezoelectric_Polarization formula assignment; previous suggestion to read 570–600 for formula was incorrect. Do not conclude formula absent from all InN.par or infer active model solely from sample documentation.
- NEXT READ ONLY inspect assignments within actual InN.par Piezoelectric_Polarization block lines 525–645 (formula, a0, a, relax) with line numbers. If no explicit formula, verify installed T-2022.03 default/model source before quantitative InGaN polarization prediction. No simulator run, no source/library edits; QW4 localization cause UNRESOLVED, Baseline B FREEZE HOLD.

## 2026-11-02 — Lee InN piezo a0 a relax strain defaults observed (OBSERVED + CONDITIONAL DERIVED, NO RUN)
- OBSERVED (user school server, read only): installed T-2022.03 MaterialDB/InN.par lines600–645 Piezoelectric_Polarization block contains d31=-3.5000e-10, d33=+7.6000e-10 cm/V; psp_z=-4.2000e-06 C/cm2; c11=2.2300e11, c12=1.1500e11, c13=9.2000e10, c33=2.2400e11 Pa; e31=-4.8586e-05, e33=1.0629e-04 C/cm2; strain a0=3.189 Angstrom, a=3.54 Angstrom, relax=0.1. The excerpt does not show the piezo model formula number (previous lines needed). `a0` matches GaN piezo a0=a=3.189 Angstrom, consistent with GaN-lattice-reference pseudomorphic simplified strain assumptions; no claim actual active InGaN strain is proven.
- DERIVED (pure InN parameter block only, conditional on simplified-strain equation strain=(1-relax)*(a0-a)/a): strain=0.9*(3.189-3.54)/3.54≈-0.08924. DO NOT apply pure InN strain to InGaN x=0.15; InGaN actual effective parameters/interpolation and runtime overrides not verified. Prior hypothetical linear InGaN spontaneous psp_z=-3.52e-06 C/cm2 and observed QW Px=+8.2162955e-07 are not directly equal; piezo cancellation is a plausible mechanism, NOT confirmed. QW1–4 bulk Px are equal; QW4 ~99.97% recombination root cause remains UNRESOLVED. Physical baseline B/FREEZE HOLD; NO NEW RUN, NO CODE CHANGE.
- NEXT READ ONLY: obtain InN.par lines 570–605 containing piezo formula and model notes; cross-check actual InGaN runtime parameter inheritance and 2D n2 default-sourcing logs before predicting QW polarization. Do not adjust installed MaterialDB or run activation test without approval.

## 2026-11-02 — Lee InN polarization coefficients and conditional InGaN spontaneous interpolation (OBSERVED / CONDITIONAL DERIVED; NO RUN)
- OBSERVED USER SERVER: read-only grep installed T-2022.03 MaterialDB/InN.par found Piezoelectric_Polarization block beginning line525; psp_z=-4.2000e-06 C/cm2 line622, e31=-4.8586e-05 C/cm2 line632, e33=+1.0629e-04 C/cm2 line634, a=3.54 Angstrom line640 and relax=0.1 line641. Previously independently read installed GaN.par piezo block: psp_z=-3.4000e-06, e31=-5.2740e-05, e33=+8.9460e-05 C/cm2, relax=0, a=3.189 Angstrom. InGaN.par header defines x=0 GaN, x=1 InN and describes default linear interpolation for some material-dependent models, with explicit overrides possible.
- DERIVED CONDITIONAL: IF InGaN piezo-model spontaneous-polarization endpoint coefficients inherit linear GaN/InN values, at x=0.15 psp_z=0.85*(-3.4e-6)+0.15*(-4.2e-6)=-3.52e-6 C/cm2. Prior n2 QW1-4 center PE_Polarization-X=+8.2162955e-07 C/cm2 vs hypothetical orientation-flipped spontaneous-only +3.52e-6 gives magnitude difference 2.69837045e-6 C/cm2. This does not prove a specific piezoelectric contribution, runtime parameter origin, interface activation or physical cause; strain and activated polarization model need verification. Previous observed barrier-center Px=+3.4e-06. Do not assume QW4-specific material constants. Baseline B, physical FREEZE HOLD. NO NEW SDEVICE RUN, NO DECK OR LIBRARY EDIT.
- NEXT READ ONLY: inspect installed InN.par polarization block around lines605–645 to identify formula/a0/a and strain model assumptions, then verify effective runtime InGaN polarization coefficients/strain/activation using n2 logs and available parameter sources; avoid new simulation or changing physical baseline without explicit user approval.

## 2026-11-02 — Lee InGaN header endpoints and QWStrain a0 discrepancy (OBSERVED/UNRESOLVED; NO RUN)
- OBSERVED: 이택규 학교 서버 설치 T-2022.03 MaterialDB/InGaN.par lines 1–100 read only. Header explicitly says InGaN(x=0)=GaN and InGaN(x=1)=InN; for unspecified mole-dependent parameters example interpolation P=x*P(InN)+(1-x)*P(GaN), with explicit parameters overriding that interpolation. Epsilon(0)=8.9, epsilon(1)=15.3 consistent with stated endpoints. For n2 xMoleFraction=0.15, conditional linear combination is 0.85*GaN+0.15*InN; this does NOT establish piezoelectric polarization runtime interpolation/override.
- CROSS-CHECK OBSERVED: earlier installed InGaN.par QWStrain section lines~270–271 listed a0(0)=3.5480e-10 m (3.548 Å), a0(1)=3.1890e-10 m (3.189 Å), reversed versus file header's declared GaN(0)/InN(1) and GaN.par piezo a=3.189 Å. Unclear whether QWStrain uses independent endpoint convention or source inconsistency; not confirmed model active; do NOT claim cause of QW4 focus. QW4 radiative localization ~99.97% remains unresolved; Baseline B FREEZE HOLD; no solver/deck/library changes.
- NEXT READ ONLY: verify existence and actual Piezoelectric_Polarization parameters of installed InN.par via grep; inspect InGaN model inheritance rules and effective n2 defaults. No edits or experiments pending explicit consent.

## 2026-11-02 — Lee InGaN QWStrain block inspected; polarization origin unresolved (OBSERVED; NO RUN)
- OBSERVED user pasted read-only `sed -n '225,285p'` installed Sentaurus T-2022.03 MaterialDB/InGaN.par. `QWStrain` block starts at line 238; comments state it models strain-dependent quantum-well subband energy shifts, and wurtzite lattice constants a0/c0 require formula 2. Reported `a0(0)=3.5480e-10 m`=3.548 Angstrom, `a0(1)=3.1890e-10 m`=3.189 Angstrom, `eps(0)=eps(1)=0`, and `a_c(0)=a_c(1)=-4.08 eV`. `* Default formula = 1` is a COMMENT, not proof of active formula. This QWStrain block is not the Piezoelectric_Polarization block; the output lacks polarization-specific psp/e31/e33. `eps=0` does NOT establish zero actual device strain without model and context.
- Previous grep found no explicit InGaN.par Piezoelectric_Polarization section; nonzero InGaN QW Px=+8.2162955e-07 C/cm2 persists in existing n2 cutline (same all QWs). It is possible that model coefficients are inherited/interpolated from endpoint material files, but T-2022.03 actual implementation and provenance have NOT been verified. Do NOT confuse QWStrain parameter a0 with piezo polarization model a0, or assert QWStrain is necessarily enabled. QW4 ~99.97% radiative localization remains causally unresolved. No new TCAD run or source changes. Baseline B physical FREEZE HOLD.
- NEXT READ ONLY: inspect InGaN.par top header for component material and molefraction interpolation convention, check availability of installed InN.par and its polarization block, and compare GaN.par counterpart. Determine actual runtime inherited coefficients/overrides before interpreting QW Px or proposing parameter sensitivity tests; no baseline modification.

## 2026-11-02 — Lee InGaN MaterialDB polarization grep found no direct matching entries (OBSERVED; NO RUN)
- 이택규 학교 서버에서 설치된 T-2022.03 MaterialDB/InGaN.par를 읽기 전용 grep -nEi 'Piezoelectric_Polarization|psp_|relax|e31|e33|d31|d33|strain' 실행. 실제 출력은 line132 주석 EnergyRelaxationTime, line238 QWStrain, line242 주석 StrainConstant eps(formula=1) or lattice constant 3곳뿐이다. 검색어와 일치하는 명시적 Piezoelectric_Polarization/psp/e31/e33/relax 정의는 이 파일의 이번 검색에서 발견되지 않음 (OBSERVED). QWStrain의 구체 내용·분극 모델과의 연결은 아직 미확인.
- InGaN.par 직접 정의 부재 != 실제 SDevice 런타임에서 InGaN 분극 비활성. 기존 n2 3.6V cutline QW1–QW4 모두 Px=+8.2162955e-07 C/cm2 관찰. 물성 상속, 혼합물 interpolation, 명령/기본 물성 중 어떤 출처인지는 아직 검증되지 않음; QW4 약99.97% 집중 원인은 UNRESOLVED. Baseline B physical FREEZE HOLD; 새 simulation 및 source 변경 없음.
- 다음 READ ONLY: sed -n '225,285p' /user/tools/synopsys/sentaurus/T-2022.03/tcad/T-2022.03/lib/sdevice/MaterialDB/InGaN.par 로 QWStrain 원문(블록 경계·의미) 확인. 이후 런타임 분극 파라미터 계승 출처 확인; 단일 변수 실험 승인 전 실시 금지.

## 2026-11-02 — GaN polarization file audit (Lee, OBSERVED; NO RUN)
- GaN.par polarization block: formula=1, relax=0, psp_z=-3.4000e-06, e31=-5.2740e-05, e33=+8.9460e-05 C/cm^2, a0=a=3.189 Å (user server grep).
- InGaN polarization block and runtime coefficient origin unverified; investigate read-only. QW4 causality unresolved, baseline FREEZE HOLD.

## 2026-11-02 — Lee installed AlGaN polarization coefficients observed — follow-up READ ONLY
- Worker 이택규 actual school-server read-only grep of installed T-2022.03 MaterialDB *GaN.par (output truncated by head -n 120): AlGaN.par Piezoelectric_polarization block line1017; formula=1 line1076; relax=0.0 line1078; psp_z(0)=-3.4000e-06, psp_z(1)=-9.0000e-06, B(psp_z(1))=-2.10e-06, C(psp_z(1))=0; e31(0)=-5.2740e-05, e33(0)=8.9460e-05 C/cm^2. GaN.par polarization section heading line737 observed but numeric coefficients not within pasted output; InGaN.par numeric coefficients not within pasted output.
- NEXT READ ONLY: grep assignment lines for psp_z, e31, e33, a0, a, relax and formula in GaN.par, InGaN.par, AlGaN.par WITHOUT head truncation; check InGaN x=0.15 and runtime provenance. No physics perturbation without approval.

## 2026-11-02 — MaterialDB material files found, polarization coefficients NEXT (OBSERVED; NO RUN)
- READ ONLY user `find` in confirmed T-2022.03 MaterialDB gave `GaN.par`, `InGaN.par`, `AlGaN.par`, `AlInGaN.par`. Files' presence confirmed; numerical polarization parameters/effective settings NOT yet viewed.
- FIRST NEXT READ ONLY: grep psp_z/e31/e33/a0/relax/Piezoelectric_Polarization in installed material files, no copies or writes. Interpret overrides in n2 cmd/par and possible runtime release defaults after collecting exact source rows. Current physical baseline B/FREEZE HOLD, cause QW4 ~99.97% unresolved.

## 2026-11-02 — Sentaurus MaterialDB installed directory verified; identify GaN and InGaN files NEXT (OBSERVED/PROPOSED)
- User actual school server `find` output confirms `/user/tools/synopsys/sentaurus/T-2022.03/tcad/T-2022.03/lib/sdevice/MaterialDB`; executable `/user/tools/synopsys/sentaurus/T-2022.03/bin/sdevice`. Thus no need for unset STROOT/STRELEASE. Existence of GaN/InGaN individual files and numeric coefficients remains NOT YET VERIFIED.
- NEXT READ ONLY shell: `find /user/tools/synopsys/sentaurus/T-2022.03/tcad/T-2022.03/lib/sdevice/MaterialDB -maxdepth 1 -type f \( -iname '*gan*' -o -iname '*ingan*' -o -iname '*algan*' \) -print` then check any matched .par files' psp_z/e31/e33/a0/relax, compare with actual `PE_Polarization-X`. Do not edit default DB or source model; physical baseline HOLD.

## 2026-11-02 — sdevice actual path confirmed; MaterialDB directory search NEXT (OBSERVED/PROPOSED)
- User `which sdevice` on school server gave `/user/tools/synopsys/sentaurus/T-2022.03/bin/sdevice`. Environment `STROOT`/`STRELEASE` exported values were not present; installation executable is nevertheless locatable. Path to MaterialDB still NOT VERIFIED.
- FIRST NEXT READ ONLY `find /user/tools/synopsys/sentaurus/T-2022.03 -maxdepth 8 -type d -name MaterialDB -print` to locate installed release MaterialDB. Then check GaN/InGaN polarization coefficients via file read and compare effective model parameters; if no result check symlinks/alternate install root rather than asserting absent. No new run/deck edit. Baseline FREEZE HOLD.

## 2026-11-02 — Environment lookup empty; use sdevice executable location for MaterialDB discovery (OBSERVED + PROPOSED)
- READ ONLY `env | grep -E '^(STROOT|STRELEASE)='` yielded no lines at school server. Means exported STROOT/STRELEASE absent in current environment, not absence of Sentaurus or MaterialDB. Earlier Bash-style fallback failed due likely csh syntax.
- FIRST NEXT READ ONLY `which sdevice`. If path found, derive candidate versioned install MaterialDB location and inspect existing file without change. If not found, check module/PATH separately, don't assume no installation. No actual run and Baseline B FREEZE HOLD.

## 2026-11-02 — default MaterialDB polarization coefficients must be checked on server (OBSERVED/PROPOSED; NO RUN)
- `pp2_des.par` grep for `Piezoelectric|Strain|e31|e33|Psp|Relax|Lattice|Polarization|a0` returned only LatticeParameters X=(0,0,-1),Y=(1,0,0). No locally explicit polarization model parameter block found (search limited to these terms); `Piezoelectric_Polarization(strain activation=0.5)` and `DefaultParametersFromFile` are active in cmd, Px/PE_Charge appear in existing output.
- Public Sentaurus Training §16.4.4 explicitly points to `$STROOT/tcad/$STRELEASE/lib/sdevice/MaterialDB/` for GaN/AlGaN/InGaN default polarization coefficients. Do not infer concrete installed coefficients without reading files.
- FIRST NEXT READ ONLY: `printf 'STROOT=%s\nSTRELEASE=%s\n' "$STROOT" "$STRELEASE"` and locate release-specific MaterialDB GaN/InGaN par files without creating outputs. Then inspect polarization blocks and `n2_des.log` parameter warnings/path; compare expected Px from actual library vs existing CSV.
- Existing Baseline B, physical FREEZE HOLD; protected copy activation trial only after explicit authorization.

## 2026-11-02 — Lee nominal GaN/InGaN offsets 70:30 verified; polarization material parameters NEXT (OBSERVED/DERIVED, NO RUN)
- Actual n2 `pp2_des.par` GaN Eg0 3.4376 Chi0 4.1000, InGaN Eg0 2.8569 Chi0 4.5065, AlGaN Eg0 3.7564 Chi0 3.8768; all `ConstantMobility mumax=300,10`. Derived ΔEg=.5807, ΔEc=.4065, ΔEv=.1742 eV (nominal 70:30). These are nominal material band offsets, **not** `Ec−eQF` and not sufficient to establish why QW4 has 99.97% 4-QW radiative share.
- FIRST NEXT READ ONLY inspect polarization/strain parameters and inheritance: `grep -niE -C 2 'Piezoelectric|Strain|e31|e33|Psp|Relax|Lattice|Polarization|a0|Bandgap' pp2_des.par | head -n 120`; if no match except LatticeParameters/Bandgap, do not assume no polarization—the default library+Physics may supply them. Then controlled experiment design upon user approval only, physical freeze HOLD. No solver run/edits.

## 2026-11-02 — n2 polarization activation and Thermionic runtime source verified; band offset material params NEXT (OBSERVED; NO RUN)
- `pp2_des.cmd` actual global Physics `Fermi`, `Piezoelectric_Polarization(strain activation=0.5)`, `DefaultParametersFromFile`, recombination SRH/Radiative/Auger, incomplete ionization; three heterointerfaces with `Thermionic`; `pp2_des.par` `ThermionicEmission{Formula=1}` for each; `LatticeParameters` X=(0,0,-1),Y=(1,0,0). Source code verified.
- Public Sentaurus Training Ch16 §16.4.3 describes `activation` scaling **interface polarization charge from polarization discontinuity**; not 'piezo strain only'. Fermi/Formula1 pair is consistent with public Ch16 §16.7.5. Original T-2022.03 UG clause not independently re-opened; no physical calibration implied.
- FIRST READ ONLY next shell: `grep -nEi -C 3 'Chi0|Eg0|mumax|Piezoelectric_Polarization|psp|relax|a0|formula|Bandgap' pp2_des.par | head -n 140`; inspect source-specific band/strain params without changing deck. If these parameters absent due to `DefaultParametersFromFile`, distinguish library parameter inheritance. Optionally search other actual `pp2_des.cmd` tunnel models.
- ONLY AFTER source/material/UG audit: user-approved protected-copy `activation=.5→0` **diagnostic**, all else fixed, no expected QW4 outcome asserted; physical freeze HOLD.

## 2026-11-02 — 동일 QW/B 내부 분극 관측 후 활성화 및 수송 설정 감사 NEXT (OBSERVED; NO RUN)
- DONE: n2 3.6V original depth CSV Y=1um: QW1–QW4 center `PE_Polarization-X=8.2162955e-07`, `xMoleFraction=0.15` all identical; B0–B4 centers `PE_Polarization-X=3.4e-06`, xMole=0 all identical. PE_Charge bulk center ≈0 (several ±5.8e3), distinct from previously observed QW4 interface ±1.2297757e21 local peaks.
- CONCLUSION LIMITED: unusual QW4-only *bulk polarization magnitude/composition* not supported. Uniform polarization can still alter transport and QW-specific carrier populations; 8 interface effective sheet charges NOT measured and carrier bottleneck root cause unresolved.
- FIRST NEXT READ ONLY: inspect `pp2_des.cmd` and `pp2_des.par` for actual `Piezoelectric_Polarization` `activation` `Fermi` `Thermionic`, lattice orientation and band offset; don't confuse syntax appearance with effective run settings. Then compare signed interface peaks at all 4 QWs. Baseline B/FREEZE HOLD; no new run or modification.

## 2026-11-02 — QW4 두 계면 분극 불연속·bipolar PE_Charge 확인 후 QW 간 비교 NEXT
- DONE OBSERVED user `qw4_36_qw4fine.csv`: B3/QW4 x=.26300001 `PE_Charge=+1.2297757e21`, QW4/B4 x=.266 `PE_Charge=−1.2297757e21`; at each duplicated X polarization jumps GaN Px3.4e−6 ↔ InGaN Px8.2162955e−7. Derived conditional |ΔP|/q≈1.6092923e13 cm^-2 (P units C/cm²), **not verified effective activated sheet charge or PE_Charge integral**.
- FIRST NEXT READ ONLY: sample all 4 QWs and adjoining B0-B4 at center depths in `qw4_36_depth.csv` for `PE_Polarization-X`, `PE_Charge`, `xMoleFraction`. If each QW has same jump, QW4-selective 99.97% recombination still needs explanation from transport/band filling; do not label polarity alone root cause.
- SECOND: exact `pp2_des.cmd` Piezoelectric_Polarization activation + lattice orientation and corresponding parameters, verify applied charge scaling; avoid naïve trapezoid across duplicate-X discontinuity. New model run/edit not permitted before user's explicit approval; freeze HOLD.

## 2026-11-02 — QW4 local ΔJn vs q∫TotalRdx 폐합 99.9921%, 분극 sheet 검사 NEXT (OBSERVED/DERIVED, NO RUN)
- DONE: n2 3.6V fine cutline x=.26300001–.266um (24 numeric rows) ΔJn=1.8216831695 A/cm², q∫TotalRecombination dx=1.8215397088407301, closure 99.99212483%, discrepancy=.0001434606593 A/cm² (0.00787517%). Local channel q∫Rad=1.2205564144, Auger=.5018975294, SRH=.0990857589 A/cm²; sum matches TotalR. This establishes near-local-depthwise balance only; Y flux not independently integrated and underlying QW4 preference unresolved.
- FIRST NEXT READ ONLY: retrieve signed PE_Charge & PE_Polarization-X **sample peaks** at B3/QW4 interface x=.263 and QW4/B4 interface x=.266 from `qw4_36_qw4fine.csv`; inspect unit and mesh interpolation before computing sheet cm^-2. DO NOT treat raw PE_Charge cm^-3 value as sheet charge. Also pp2_des.cmd/par polarization/thermionic and band offsets.
- AFTER: compare interface sheet sign/magnitude and transport properties with T-2022.03 UG and appropriate literature. Approval required for protected-copy PolAct0.5→0 sensitivity; FREEZE HOLD. No new TCAD run/deck changes.

## 2026-11-02 — QW4 fine Jn/JP profile indicates strong sink, not proven B3 bottleneck (OBSERVED/DERIVED; NO RUN)
- USER-OBSERVED `qw4_36_qw4fine.csv` x=.26250389 B3 JnX=.0017779541 JpX=1.8218258 Rad=9.6067543e14; x=.26355079/.26459765/.26551366 within QW4 JnX=.33616893/.96137367/1.5101376 and Rad≈(2.44–3.08)e25; x=.26656055 B4 JnX=1.8234614 JpX=.0003014948 Rad=7.47e18. Jtot≈1.8236 throughout.
- DERIVED QW4 boundaries JnX change = 1.8216834459 A/cm², 99.90249565% of B4-side JnX; this is single cutline current drop, NOT QW4's 99.97% QW-integrated radiative share. Due to 2D ∂JnY/∂Y contribution and possible carrier capture, do not label this 'barrier blockade' or fully recombination-matched without continuity check.
- FIRST NEXT READ ONLY: QW4 fine CSV x in [.263,.266] sorted numerical grid, trapezoid `q∫(Radiative,Auger,srh,TotalRecombination)dx` with x µm→cm, compare with JnX from QW4 edge-nearest rows and report sampling/2D lateral error. Confirm `TotalRecombination` includes activated terms.
- THEN PE_Charge units/sheet and source polarization/thermionic band model. Approval only before any PolAct copy run. Baseline FREEZE HOLD.

## 2026-11-02 — n2 3.6V 장벽 p/n·Jx 실제 검산 완료: QW4 국소 전류 분포 세밀 검사 NEXT (OBSERVED/DERIVED, NO RUN)
- DONE user read-only CSV extraction: B0/B1/B2/B3 local p/n≈5.90e4/1.00e5/4.04e4/1.43e4, Ec−eQF≈0.507/0.5144/0.4895/0.4449eV; Claude 10/23 derived table corroborated to precision of nearest-depth sample. QW3→QW4 n rises 43.28×, p rises 95.30×; QW4 center JnX .96137367 vs B3 JnX .0017767865, while JnX+JpX remains ~1.8236. These indicate strong QW4 recombination sink/flux transfer, **not proof that B3 band barrier is the cause**.
- FIRST READ ONLY: finer QW4 file `qw4_36_qw4fine.csv` sample `JnX/JpX/Jtotal/PE_Charge/Ec−eQF` at x~.260/.2625/.2635/.2645/.2655/.2665/.270µm; check coordinate and same-source sample. Look for within-well vs interface jumps and spatial current continuity.
- SECOND: signed PE_Charge to sheet density with unit and interface bounds verified, then actual pp2/par polarization, Chi0/Eg0/mobility model check. Any copy-model `PolAct` sensitivity requires independent Lee approval; Baseline physical FREEZE HOLD, no new RUN.
- Provenance: Lee user-pasted 2026-11-02 `python3 -c` output of `qw4_36_depth.csv`. No independent server access by ChatGPT and no solver or source edit.

## 2026-11-02 — Cutline X/Y coverage 검증 완료, 장벽 중심 전자·정공 전류/밴드 값 채취 NEXT (OBSERVED / PROPOSED)
- 새 서버 측정: 3.6V depth/eq CSV 각각 392 filtered numeric rows, X=0.13988867–0.2973125um, Y=1.0um; QW1fine 66 rows X=0.1800625–0.19995312, QW4fine 62 rows X=0.25543749–0.27428126, Y=1.0um. pasted long Python 한 번 문장 접합 SyntaxError 후 동일 코드 재실행 성공; solver error 아님.
- `pp1_dvs.cmd` 원문 stack pCap 20nm/pGaN 120nm/EBL26nm/B0~B4 each22nm/QW1~4 each3nm; coordinate x(depth) 누적에서 QW1=.188-.191, QW2=.213-.216, QW3=.238-.241, QW4=.263-.266um. B0=.166-.188, B1=.191-.213, B2=.216-.238, B3=.241-.263, B4=.266-.288um.
- FIRST READ ONLY: `qw4_36_depth.csv`의 B0–B3 및 QW1–4 중심 최근접 샘플 실제 X, e/hDensity, Ec, eQF, Ev, hQF, e/hCurrentDensity-X를 함께 채취하고, raw sampled ratio와 band energy detuning이 Claude의 B0-B3 p/n 1e4–1e5 및 Ec−eQF .45–.51 eV 주장과 맞는지 검증. 민감도 실험/소스 수정 금지.
- SECOND: PE_Charge interface signed volume-to-sheet integration only after sorted depth/units/extent verified; old report coordinates shifted by 20nm 여부는 provenance 검증 필요. FREEZE HOLD.

## 2026-11-02 — QW4 실제 CSV 스키마 확인 완료; 좌표 범위 및 QW 좌표 매핑 NEXT (OBSERVED READ ONLY)
- eq/3.6V depth `head -n 6`으로 field `PE_Charge`, `PE_Polarization-X`, Ec/Ev, e/h QuasiFermiEnergy, e/h Density, e/h CurrentDensity-X, X/Y/Distance 존재 확인. 각각 첫 줄 variable header, 둘째 줄 `none` metadata 행 -> 수치 파싱 시 건너뛸 것.
- `wc -l`: depth eq/3.6V 각 395행, qw1fine 69행, qw4fine 65행. User 3.6V 표본 `TotalCurrentDensity-X~1.8236326` near conditional J~1.8236426; PE_Charge -5.502e20 value는 **local value**이고 cm^-2 sheet 적분 결과 아님.
- FIRST READ ONLY: `X`/`Y` bounds and step/duplication check for 4 CSVs; current `pp1_dvs.cmd` QW1–4 stack coordinate intervals, then `PE_Charge` layer-interface integration only when units and data ordering verified. Do not execute/find replacement for missing Claude script.
- NO NEW RUN; existing Baseline FREEZE HOLD; transport bottleneck hypothesis remains NOT CONFIRMED.

## 2026-11-02 — QW4 CSV 존재 확인 후 데이터 구조 파악 NEXT (OBSERVED USER FILE SEARCH; READ ONLY)
- 실제 V2.1 서버 `find` 결과에서 `qw4_eq_depth.csv`, `qw4_36_depth.csv`, `qw4_36_qw1fine.csv`, `qw4_36_qw4fine.csv` 네 파일 존재 확인. 클로드의 `server_readonly_cmds_20261102.sh`는 해당 폴더 4단계까지 검색에서 **미발견**. 스크립트 실행 불필요; 새 solver run 불필요.
- IMMEDIATE: shell-compatible `wc -l qw4_*.csv`, `head -n 6 qw4_eq_depth.csv`, `head -n 6 qw4_36_depth.csv` 출력으로 원자료 헤더/변수/단위·좌표 열 파악. 실제 헤더 확인 전 PE_Charge 면밀도를 가정 계산하지 말 것. 첫 두 CSV를 확인한 뒤 QW1/4 fine CSV도 점검.
- 이후 실측 coordinate와 column layout을 기준으로 signed PE_Charge 깊이 적분→cm^-2 (원본 출력 단위 확인 필수), QW3/4 quasi-Fermi 강하 검산. `PolAct` 변경 제안은 승인 이전 **NOT RUN**, Baseline FREEZE HOLD.

## 2026-11-02 — 이택규 QW4 집중 Claude 독립 재평가 후 다음 검증 순서 (PROPOSED, NOT RUN)
- **CURRENT:** n2/n6 old 3.6V results QW4 Rad ~99.9688%/~99.9929%; Baseline 판정 B, 물리 FREEZE HOLD. 이번 메시지는 Claude 제안의 전달이며 신규 관측/서버 실행 없음. 인계 원문은 `members/LeeTaekGyu/TIMELINE.md`의 2026-11-02 Claude 섹션.
- **FIRST READ ONLY:** 실제 기존 10/23 TDR cutline CSV가 서버에 존재하는지 확인한 뒤, (a) signed `PE_Charge`의 계면별 **면전하 밀도** cm^-2를 위치·단위·적분 범위·mesh에 맞게 검산, (b) QW3/QW4 양쪽 장벽 Ec/Ev와 e/h quasi-Fermi 낙차의 좌표·전류 상관 확인, (c) 실제 pp2/pp6 `.par` Chi0/Eg0/mumax 및 `.cmd` Fermi, polarization, Thermionic, `n2_des.log` 경고 확인. Claude가 언급한 `server_readonly_cmds_20261102.sh`는 **여기서 원본/서버 존재 확인되지 않음**, 그대로 실행하기 전 내용을 검토할 것.
- **STUDY QUESTION:** Claude는 10/23의 장벽 표로 p/n~1e4–1e5, Ec−eQF~0.45–0.51eV, hQF−Ev~0.28–0.30eV를 재해석하여 전자 수송 병목 가설을 제시. 이는 **DERIVED / HYPOTHESIS**, raw CSV 및 전류밀도 분포/수송항으로 독립 입증되지 않았음. 예전 '계면 1.6eV 손실'은 Claude가 철회.
- **IF 승인 및 UG 검증 후 ONLY:** 기존 소스/mesh 보호된 별도 SWB 복사 프로젝트에서 `Piezoelectric_Polarization( strain activation=0.5 )`의 activation을 0으로 변경하는 **진단 민감도** 후보 (NtSide=0, 나머지 설정 고정). 반드시 `activation=0`이 어떤 분극 성분을 제거하는지 T-2022.03 UG+실제 deck 확인; **전체 분극 OFF라고 전제하지 말 것**. QW4<80% / 장벽 n>100배 및 QW4>99% / Ec−eQF>0.4eV는 Claude의 자의적 작업 기준일 뿐 인과확정 기준 아님. 실험은 사용자 별도 승인 전 수행 금지.
- **BASELINE GATE:** 전류·재결합·QF의 동일 전압 및 동일 전류 비교, Full/Half, mesh quality, 수렴 오차 및 단위 구분. Project A 상대 비교 운영 Baseline 제안은 아직 채택되지 않았고, Project B 효과 일반화 금지. 공식 UG 원문은 공개 GitHub에 올리지 않음.

## 2026-10-31 — Lee runtime n2 contact area-factor confirmed; geometry/2D normalization NEXT
- DONE (OBSERVED n2_des.log 237–238): both `anode` and `cathode` Ohmic runtime `area factor : 1`. Prior no-match of literal `AreaFactor` in CMD/PAR never established defaults; actual log narrows **n2 contact scale** only.
- READ ONLY FIRST: `grep -ni 'area factor' n6_des.log` for n6 runtime contact scaling. Then actual `pp1_dvs.cmd` lateral half-width and anode/cathode edge coordinates (`sed -n '20,68p' pp1_dvs.cmd`, relevant contact definitions). Consult version-matched SDevice UG to distinguish 2D total-current units / out-of-plane depth / current-density conversion.
- Retain matched-current QW4 concentration and conditional q×1e−12 current budget; do not conflate `area factor=1` with physically calibrated 4um full device. Baseline physical FREEZE HOLD, no new run/edit.

## 2026-10-31 — Lee after matched-current-bracketing from PLT (NO RUN)
- DONE: n6 3.6V native current I=9.21970771341943e-09; n2 3.512V 8.63290391977055e-09 (QW4 99.9731495%) and 3.528V 1.10599185065263e-08 (99.9725753%) bracket target. By **linear interpolation only**, n2 matched-I QW4 ~99.97301066% at ~3.51586848V; n6 99.99294274%. Do not present interpolated n2 as an actual simulation or confuse same V with same I.
- FIRST READ ONLY: verify active log/source effective 2D terminal current normalization and AreaFactor / width; check runtime linkage and device physics state. Earlier input had no explicit AreaFactor match in pp2/pp6, but that does not prove effective scaling.
- THEN only with Lee permission, create separate protected-copy one-variable heterointerface transport sensitivity (Thermionic vs verified alternative, tunneling separately), with T-2022.03 UG/syntax check. QW4 physical calibration, polarity magnitude, Full vs Half unresolved; keep Baseline original intact and FREEZE HOLD.

## 2026-10-31 — Lee after successful direct full-PLT audit (READ ONLY NEXT)
- DONE: original full DF-ISE PLT final-row mapping; n2/n6 both terminal equal/opposite, global 4-channel rates and QW1–4 Radiative sums extracted. QW4 shares at 3.6V: n2 **99.96877481383976%**, n6 **99.99294273758203%**. Global channel sums recover each raw terminal current to ~99.99904% using **conditional** `q×1e−12` numeric factor; not independent proof physical validity. Shell here-doc error RESOLVED by interactive Bash.
- **NEXT FIRST READ ONLY**: retrieve 3.6V n6 anode-current value (~9.2197077e-09) and find n2 history at closest / bracketing same terminal current in old n2_des.plt, extract matched-current QW shares and global channel proportions. Label nearest vs interpolated explicitly; ensure bias, current, row integrity.
- NEXT: confirm 2D current units / AreaFactor and model geometry from official Sentaurus T-2022.03 docs+actual log; then controlled single-variable sensitivity of heterointerface transport only after Lee approval in protected copy. QW4 physical cause and Full/Half remain blocker; freeze HOLD. No new code/runs.

## 2026-10-31 — Lee after n2/n6 STA/log/PLT head-tail (READ-ONLY NEXT; NO RUN)
- DONE: n2/n6 status both `done`, at 3.600V anode log current n2 3.647e-08, n6 9.220e-09; ratio 0.25281. PLT DF-ISE includes per-QW Clean/Edge/Dmg Radiative/SRH/Auger, all-device channels and Trap-all. Tail is a *fragment of one last long numeric row*, not safely paired with truncated head; avoid field misalignment.
- NEXT immediately: on server read-only parse `n2_des.plt` and `n6_des.plt` **full datasets + Data columns** and extract last-row precise `anode TotalCurrent`, `cathode TotalCurrent`, `IntegrRad_all`, `IntegrSRH_all`, `IntegrAug_all`, `IntegrTrap_all`, QW1-4 Radiative sum; check row-width and samples; compare global channels with conditional q×1e-12 conversion only after units/AreaFactor verification.
- Then evaluate n2/n6 matched-J across bias; QW4 physical mechanism, model polarization magnitude, Full/Half baseline remain unresolved; no new simulation before user approval.

## 2026-10-31 — Lee immediate NEXT after actual pp2/pp6 grep (NO RUN)
- **DONE (user server output):** both preprocessed CMD line174 main `Iterations=12` (not SWB_PASTE 20); 200/100 are separate Coupled initialization iterations. Both CMD have PolAct strain activation0.5, three Thermionic interfaces, IntegrationUnit=um; both PAR Formula1. Four old n2/n6 .plt/.tdr files exist.
- **FIRST READ ONLY:** examine exact n2/n6 `n2_des.plt` / `n6_des.plt` text structure (`head`, `tail`, relevant key strings) plus n2/n6 `.log` for actual run completion/parameters; retain native 2D current units and dimensions before converting to A/cm2. Check AreaFactor/source-level scaling beyond the filtered grep. Do not treat lack of literal AreaFactor match as proof of value.
- **SECOND READ ONLY:** compare all-device + QW radiative/SRH/Auger/trap terms versus terminal anode/cathode current at shared bias and *matched J* where supported, with correct 2D conversion and trap accounting; verify QW4 concentration independence from aggregation.
- **REMAINS BLOCKED:** exact QW4 physical cause, PolAct0.5 calibration, Full4um vs Half2um. New model sensitivity only in protected copy with user approval; baseline freeze HOLD. No new TCAD simulation/source changes.

## 2026-10-24 — Presentation tasks (주수빈 planning; not new device run)
- 2026-10-26 Monday CMP progress: verify actual latest Bspan 0/1/3 SWB node statuses and only present OBSERVED mesh / finished logs; keep QW4 physics/baseline freeze disclaimer. Prepare distinct slides from Thursday paper review.
- 2026-10-29 Thursday 14-minute joint PPT: 이택규 Kou 2019 7min, 주수빈 Baek W.J. et al., Nat Commun 14,1386 (2023), DOI 10.1038/s41467-023-36773-w, 7min (working selection; user approval pending). Use Baek Fig 1 structure, Fig 2 QB surface current/EQE, Fig 3 carrier/QW recombination Silvaco, Fig 4/5 EQE/Jmax metrics and constraints. State no direct proof of CMP AlGaN lateral Bspan benefit.
- Prior Zhao 2026 recommendation moved to alternate after reading uploaded Week-2 slides and Kou PDF, not marked rejected as a paper. Actual CMP simulation/analysis backlog below unchanged.

## 2026-10-23 — Lee QW4 3.6V TDR cutlines extracted; NEW RUN requires approval (USER-REPORTED OBSERVED)
- Completed per user/Claude report **on existing n2 eq/end TDR, not new simulation**: qw4cut.tcl CSV outputs (four paths: qw4_eq_depth.csv, qw4_36_depth.csv, qw4_36_qw4fine.csv, qw4_36_qw1fine.csv); xMole/BandGap per QW, signed equilibrium PE_Charge, QW4 intra-well n/p peaks, QF splitting and local J evaluated. Prior NEXT item "export existing n2 TDR CSV" is reported DONE; GPT has not independently received CSVs/script.
- Immediate READ ONLY before any new run: (1) confirm active pp2_des.cmd/pp6_des.cmd Iterations 12 vs 20 and relevant effective physics parameters (B/C/tau, PolAct, Thermionic, contact/AreaFactor); (2) independently audit existing CSV QW integration, units, current continuity and full-device source/result consistency after actual files are supplied; (3) inspect n6 and n2/n6 matched-J trap comparisons with actual PLT if available.
- Claude PROPOSED sensitivity only with explicit 이택규 permission and protected copy: one-variable interface transport study (alternative Heterointerface continuous-QF and/or explicit interface tunneling, not simultaneous); verify Sentaurus T-2022.03 UG p.870 and p.1070 syntax and effects before implementing. **Do not run, change common baseline, or treat classic-DD/Thermionic explanation as proven.**
- Baseline physical freeze HOLD. Update GitHub on actual run/result only after independently observed values.

## 2026-10-23 — Lee Claude QW4 review read-only validation sequence (CLAUDE PROPOSED)
1. Verify exact preprocessed pp2_des.cmd/pp6_des.cmd and .par on /user/semi/semi437/CMP_BASELINE_2.0.0_V2; grep Iterations, compare CMD/PAR accounting for node parameter substitutions, check Radiative B/Auger C/SRH lifetimes/BandGap/polarization/Thermionic. Resolve attached Iterations=12 versus Claude SWB_PASTE/log=20 before causal analysis. READ ONLY.
2. After obtaining/reviewing Claude's proposed qw4_plt_audit.py (CLAUDE-FOLDER ONLY; no server execution confirmed), use actual n2/n6 PLT for Rad/SRH/Auger/trap by QW & voltage, QW4 fraction, matched-current and q*QW Rad/I with correct 2D units and trap/SRH accounting. Reported script parser test was on SYNTHETIC DATA ONLY.
3. After obtaining/reviewing Claude-proposed qw4cut.tcl (not confirmed present on server), export old n2 equilibrium/3.6V Y=1.0um X=0.14..0.30um plus QW1/QW4 fine cuts. Compare xMoleFraction/BandGap four wells, signed PE_Charge by named interface, e/h QF drops, intra-well electron/hole peaks using actual mesh. No new SDevice run.
- Baseline physically unvalidated / freeze HOLD; only after error exclusion consider limited operational relative baseline with explicit caveats, not absolute experimental IQE or validated QW distribution.

## 2026-10-23 — Lee PE_Charge GUI check complete
- Signed positive/negative PE_Charge spikes were visualized on linear cutline. Stop repeating GUI. Next READ ONLY verify active area/current normalization, original n2/n6 I-V and recombination budget at matched current. Detailed polarization sign versus named interfaces remains open; preserve V2.1 source.

## 2026-10-23 — Lee immediate PE_Charge plotting fix (READ ONLY)
- User verified SVisual cutline PE_Charge on existing n2_end_des from X=0.14 to 0.29um at lateral Y=1.0um. Narrow charged interface-associated peaks visible, but 1D ordinate currently logarithmic and cannot reliably distinguish signed positive/negative spikes.
- FIRST: set PE_Charge graph vertical axis to Linear and autoscale; record +/− signs at known well interfaces, if visible. No rerun/code edit.
- THEN: assess whether actual model polarity is correctly configured and whether any interface polarization sign imbalance can be related to n2 QW4 carrier concentration; do not infer causation from one cut or conclude valid device without additional physics/current checks.

## 2026-10-23 — Lee V2.1 actual lattice axis parameter declarations verified (OBSERVED SERVER OUTPUT; NO RUN)
- User ran read-only `grep -nEi -C 4 "LatticeParameters|Piezoelectric_Polarization|SpontaneousPolarization|Polarization" pp2_des.cmd pp2_des.par pp6_des.cmd pp6_des.par` in /user/semi/semi437/CMP_BASELINE_2.0.0_V2.
- OBSERVED in both `pp2_des.par:1-4` and `pp6_des.par:1-4`: `LatticeParameters { X = (0, 0, -1) Y = (1, 0, 0) }`; both command files line21: `Piezoelectric_Polarization( strain activation=0.5 )`. Prior pp1_dvs.cmd line14 says Ga-polar c-axis points to -x. Thus actual preprocessed parameter vectors match the design COMMENT and n2/n6 match on these inspected lines.
- LIMIT: the alignment of source comment with values does NOT independently verify true Ga-polar polarity, actual piezoelectric/spontaneous charge signs, magnitudes, physical correctness, or why n2 QW4 has concentrated e/h and ~99.97% QW radiation. Need inspect actual PE_Charge field at interfaces and active polarization constants/runtime log to establish effects; grep finds declarations, not resulting net charge.
- NEXT READ ONLY: use n2_end_des.tdr existing result to inspect `PE_Charge` near all four wells at lateral Y=1.0um, with well coordinate mapping X=[0.188-0.191,0.213-0.216,0.238-0.241,0.263-0.266]um as PRIOR SOURCE-DERIVED; verify legend sign/units and whether field is resolvable, no fresh simulation. Also audit current normalization/matched-J. No TCAD code change.

## 2026-10-23 — Lee after completed band/QF SVisual first pass (NEXT READ ONLY)
1. No more repetitive SVisual curves immediately: the same-cut 3.6V Ec/Ev/eQF/hQF overlay is observed and recorded, but does not identify why both electron and hole populations grow so much toward QW4.
2. Next prioritize active preprocessed SDE/SDevice/parameter inspection for QW region positions, polarization orientation/sign, band offsets and carrier transport settings. Confirm results and current code correspondence; avoid guesses about cause.
3. Audit n2/n6 terminal current and 2D effective width/area normalization; inspect full-device QW Rad/SRH/Auger/trap integrals and compare Trap ON/OFF at matched J. Do not treat 4um planar half as calibrated 4x4um square.
4. Only then determine minimal controlled sensitivity validation and future Full4um/Half2um symmetry run on a protected copy. No baseline physical freeze and no new run/code edit from today's SVisual inspection.

## 2026-10-22 — Lee four-QW carrier center measurements complete (READ ONLY priority)
- OBSERVED n2_end_des 3.6V, Y=1.0um h/e center probes for all four QWs (Lee TIMELINE for exact numerical values). Derived point n*p QW4/(QW1+QW2+QW3)≈3738.45; equal-B pointwise QW4 share 99.9733%, close to earlier QW4 integrated radiation 99.9688%. DO NOT equate center-point proxy with whole-device radiation or IQE.
- NEXT 1: diagnose WHY both carrier densities rise ~300x by QW4, not repeat Probe: use existing n2_eq/n2_end Ec/Ev / QF / polarization-charge field profiles at lateral Y=1.0um, verifying correct field and material regions and QW1/QW4 alignment.
- NEXT 2: validate geometry/unit/current conservation and region-integrated QW radiative/SRH/Auger, then matched-J Trap ON/OFF; preserve existing server runs and baseline code.

## 2026-10-22 — Lee Claude 독립 검토 후속 (PROPOSED; READ ONLY)
1. n2_eq_des.tdr, n2_end_des.tdr 존재 및 SVisual 필드 이름부터 확인; y=1.0um x=0~0.40um Ec/Ev, polarization charge, QW별 n/p/QF cutline 점검.
2. 실제 active 덱 vs SWB_PASTE SHA, n2/n6 gtree와 PLT 전체 I-V, 2D 단위, terminal current와 재결합 적분 전류 수지 확인.
3. 동일 J에서 Trap ON/OFF 비교 및 Project A carbon 대비 같은 damage-ON control 구성. 기존 모델 보호.
4. 모형 변경·단일 변수 민감도는 사용자 결정 후. 2D stripe와 square geometry 차이 검증 필요. Claude 판정 B는 확정 freeze가 아님.

## 2026-10-22 — Lee Project A: 4um Baseline reference framework and IQE metric audit (SOURCE-VERIFIED, MODEL_UNCALIBRATED)
- USER concern is scientifically valid: CMP V2.1 is a self-designed **hybrid representative 4um mesa** model, NOT Kou 2019 model reproduction (Kou laterals 20/60/100um). Kou's 4-QW In0.15/3nm, barrier22nm, EBL26nm and vertical GaN doping/thickness can serve as design-source EPI; Wu 2023 5nm acceptor sidewall is separate physical starting assumption. Neither supplies size-matched 4um TCAD efficiency benchmark, and 4um pitch JBD != verified mesa.
- DIRECT real-size literature: Chen et al ACS Applied Electronic Materials 2024 DOI 10.1021/acsaelm.4c01540 fabricated 4x4um² blue LEDs, nitrogen treatment light output +97.29% at J25A/cm² (relative optical output, NOT IQE). Wang et al Nature Communications 2023 DOI 10.1038/s41467-023-43472-z fabricated 3.5x3.5um² blue, **16 MQWs** and NBE, peak **EQE** 37.5% around J3A/cm² (NOT 4-QW IQE). Also Ryu&Geum Opt Express 2026 DOI 10.1364/OE.580848 gives size-dependent SRV/diffusion length IQE framework, no literal equal-parameter benchmark. Validated 4um physical existence/trends, not a single exact device/parameter ground truth.
- IQE definitions need precision: QW recombination internal efficiency `∫QW Rrad/(∫QW Rrad+SRH+Auger)` is a **QW-only three-channel** property; full-device current-normalized internal photon-generation yield `q∫QW Rrad / I_terminal` (with exact 2D width/conservation/leakage checked) accounts for sidewall/trap/carrier loss and is apt Project A comparison; whole-device `∫Rad/(∫Rad+SRH+Aug+Trap)` approximates same when full recombination current closes, but not external photon EQE or independently validated absolute IQE. EQE=η_injection×η_QW_rad×LEE under consistent definitions. Existing n2 QW-rad~66.9624%, n6 QW-rad~67.7744%, n6 global trap-inclusive rad fraction~44.4096%, n2 tentative current-normalized ~66.9506%; ALL model outputs not measured physical standards and ON/OFF at equal voltage 3.6V, different current.
- KEY CRITICAL GEOMETRY GAP: planar 2D full width 4um models an infinitely long stripe with two lateral sidewalls, P/A_eff =2/W=0.5 per um; physical square 4x4um has four walls P/A=4/W=1 per um, factor 2 geometry difference even at same width (assuming straight walls). Half2um doubling to planar Full4um checks numerical reflection/symmetry, NOT true square's sidewall P/A, edge/corner, nor real 3D leakage. Do not multiply Nt by 2 indiscriminately: space charge/current spreading nonlinear and calibration needed.
- PARAMETER BASIS CURRENTLY UNRESOLVED: 4um mesa representative hypothesis; 5nm sidewall damaged width from Wu; acceptor Nt1e18, Et Ev+.75eV, sigma1e-15 are **calibration starting choices**, not measured 4um C-device values. Active model PolAct0.5, mobility, pGaN hole activation, QW radiative B, Auger C, contact/AreaFactor need an explicit reference/provenance table and tests. n2 3.6V QW4 radiative ~99.9688% and Auger QW-3chan~27.53% remain red flags, not failed physics proof.
- **RESEARCH DECISION PROPOSED (NOT USER FINAL FREEZE):** Retain Kou EPI as documented representative design; add Chen 4um and Wang 3.5um as SIZE-SPECIFIC experimental phenotype/benchmark, Wu as 5nm sidewall mechanism, ABC/SRV size dependence as IQE modeling source, and GaN:C compensation source for Project A when separately validated. No paper offers exact "4um with Kou QWs plus Wu traps" IQE target. Treat n2/n6 as operational pilot, not publication-calibrated baseline; no need restart everything.
- NEXT first phase without sim edit: freeze/report **parameter provenance matrix** (DIRECT literature / adopted modeling assumption / numerically adjusted), **current normalization and 2D-vs-square P/A**, **IQE metric definitions**, then extract existing n2/n6 modeled radiative/trap metrics versus common J; check QW4/physics. Only afterwards compare GaN:C ON+carbon to same ON damage no-carbon control, not to unrealistic Trap OFF as primary experimental performance. Protect both workstreams' original projects.

## 2026-10-22 — Project A 4um baseline scale-transfer review, revised priorities
- Do NOT rebuild 4um epitaxy merely because Kou 2019 used 20/60/100um: use its vertical layer dimensions as representative design, clearly label extrapolation. Avoid using Kou damaged 4um dead-zone, 20A/cm2 Fig3 voltage, numerical IQE as an exact 4um pass/fail criterion.
- First READ ONLY verify width/current-density normalization and contact layout (planar Half2um versus actual 4x4um square/circular limitations), then matched-J n2/n6 Trap recombination and actual e/h injection, and investigate n2 QW4 99.97% radiative + high low-J local Auger. Compare **qualitative** trends at 3.5–4um against Wang Nature Communications 2023 3.5um (EQE peak~3A/cm2 but 16 QWs) and Chen ACS 2024 4um nitrogen plasma results (different process).
- Retain as UNRESOLVED whether 5nm Wu-inspired damaged region/Trap density reproduces any real 4um etched device. No new run or arbitrary rescaling/retuning to match unrelated size J-V. Project A GaN:C kept separate with same baseline controls.

## 2026-10-22 — JuSubin clarifies SWB staged serial execution for Project B (USER-REPORTED QUEUE INTENT)
- User clarifies copied SWB `/user/semi/semi437/CMP_B0/CMP_BASELINE_2.0.0_V2` is scheduled to run Bspan=0→1→3 sequentially. Earlier absence of `pp31_dvs.cmd` does NOT justify separately launching n31; likely next stage not yet reached. Do not claim live scheduler status or assured run from image alone; current actual n17 mesh and n24 iteration were observed.
- CORRECTED action: do not manually submit duplicate n31 or restart any SDevice. While SWB runs, **read-only inspect n17_msh.tdr in SVisual** for Bspan1 `Edge_QW1..4` AlGaN, `Clean_QW` & `Dmg_QW` InGaN, material/mesh and intact damage region. Prepare controlled comparison for Trap ON branches n6(Bspan0), n30(Bspan1), n44(Bspan3), and Trap OFF branches n2/n24/n38, with current-matched voltage, QW Rad/SRH/Auger, Dmg trap recomb, carrier/band profiles and changed QW active volume. No software/deck changes or new run by assistant.
- Pending user SVisual screenshot on existing `n17_msh.tdr`; no new TCAD results as of this note. Common Baseline physical freeze still provisional.

## 2026-10-22 — Kou full text Open Access and "no injection" wording corrected (SOURCE VERIFIED)
- User questioned Kou 4um size, paywall and meaning of "current injection not working." Independently opened Optica Publishing Group official full-text page https://doi.org/10.1364/OE.27.00A643; journal page explicitly marks **Open Access** and displays full Sections 1–4, figures/captions. No paid purchase required to read HTML full text; separate PDF direct-open not needed nor claimed.
- Kou 2019 Section2: nGaN **thickness**=4um; **4 quantum wells**; lateral chip sizes are 20x20,60x60,100x100 um², NOT 4um mesa. Our CMP intended representative mesa 4um (JBD pitch should not be equated to mesa width), Kou used as vertical epitaxy backbone; earlier reference-size correction stands.
- At **applied terminal voltage** V=3.6V, CMP V2.1 nonzero n2 current raw3.64728525e-8 and n6 raw9.21970771e-9; conditional planar J~1.824/0.461 A/cm². Kou Fig3 reports **20 A/cm²** at V3.23–3.48V for different-sized and different-model devices. Therefore at same order terminal bias CMP shows much lower normalized current; "전류 주입이 안 된다" wrongly suggests zero injection or a proven mechanism. Correct statement: model has measurable forward current and radiative recombination but **relative forward J is low**, while whether it reflects injection barriers, interface polarization, Mg hole activation, mobility/contact series resistance or geometric/trap-model differences remains **unresolved**.
- Distinguish terminal J(V) (total electrical conduction) from injection efficiency (portion of carriers entering/recombining in MQWs). Same terminal V need not result in same J if internal voltage drops/barriers/resistance and structure differ; terminal V is not direct voltage across wells. Lower terminal J alone is NOT direct evidence that carriers fail to enter wells nor proof of poor injection efficiency. Kou abstract and Sections3 indicate trap-caused carrier loss via sidewall SRH; their traps form leakage path (different direction than CMP ON current reduction), requiring matched current/physics audit.
- NEXT: compare same area-normalized J and evaluate injection through carrier currents/profile, bands/quasi-Fermi and per-QW radiative/sidewall traps; preserve V2.1 baseline. No simulations or code changed.
## 2026-10-22 — JuSubin Bspan3 immediate actionable gate after missing pp31
- Observed actual `grep: pp31_dvs.cmd: No such file or directory` in copied SWB folder. Because command used `&&`, n31 mesh check did NOT run; mesh absence is unverified. Prior SWB screenshot n31 white vs n17 yellow suggests n31 not completed.
- NOW directly inspect Bspan3 n31 SWB current state. If ready, run SDE branch n31 only, not full device; if queued/running, preserve. If failed, open run/preprocess log first. After SDE completion check `pp31_dvs.cmd` Bspan3 and `n31_msh.tdr`, then move to SVisual material and Bspan3 SDevice splits. No deck edits based on this symptom.

## 2026-10-22 — Literature benchmark discrepancy: next physical injection validation (Lee / Project A)
- Worker reaffirmed: **이택규 Project A (carbon-induced high-resistivity GaN:C sidewall edge)**; 주수빈 Project B (AlGaN). Prevent mixing user ownership or claiming both are completed.
- Primary reference Kou et al., *Impact of the surface recombination on InGaN/GaN-based blue micro-light emitting diodes*, Optics Express 27 A643-A653 (2019), DOI https://doi.org/10.1364/OE.27.00A643. Paper Section 2 vertical epitaxy: nGaN 4um donor 5e18 cm^-3, 4×In0.15Ga0.85N QW 3nm, barrier 22nm, EBL 26nm Al0.15Ga0.85N, pGaN 120nm, p-layer holes 3e17 cm^-3, p+ cap20nm, ~445nm. Most of intended V2.1 stack matches design dimensions, BUT actual pGaN free hole profile and optical ~445nm emission unverified; ours has changed contact/half setup and 4um nominal mesa.
- Paper's size models are **20x20, 60x60, 100x100 um²**, not 4um. Kou damaged **dead zone width 4um**; sidewall electron trap Ec−0.24eV density1e13 cm^-3 sigma3.4e−17cm²; hole trap Ev+0.46eV density1.6e13 cm^-3 sigma2.1e−15cm². Their numerical method APSYS, Auger coefficient1e−30 cm^6/s, SRH lifetime1e−7s; ours Sentaurus V2.1 Wu-inspired **5nm** damaged region acceptor trap Ev+0.75eV Nt=1e18cm^-3 sigma_n/p=1e−15cm² calibration starting values and Auger 5e−31 (reported pp2_des.par). DO NOT claim Kou's IQE/Trap parameter numerical replication. Wu et al. 2023 DOI https://doi.org/10.1016/j.micrna.2023.207542 uses 5nm sidewall acceptor-like traps, representative example 10um with 4 QWs In0.08, GaN barrier8nm (different epi).
- **Direct numeric benchmark Kou Fig.3:** At J=20 A/cm², forward voltage Trap-free (sizes 100/60/20um) 3.48/3.37/3.33V; defective counterparts 3.47/3.33/3.23V. Existing school-server V2.1 at 3.6V, using provisional 2D planar 2um×1um area, J_n2_OFF=1.823642625 A/cm² and J_n6_ON=0.4609853855 A/cm². Compared with paper's benchmark 20 A/cm² at LOWER 3.23–3.48V, ours at higher 3.6V is ~10.967× (OFF), ~43.385× (ON) less than 20 A/cm². This is a material mismatch/check flag, NOT conclusive physical error due to major size, geometry, trap, contacts, models, normalization differences. Do not extrapolate paper I-V to precisely 4um without new data.
- **Trap direction flag:** Kou Fig.3 trap-affected 20um device achieves J20 at 3.23V vs no trap 3.33V (leakage channel effect); ours at equal 3.6V ON/OFF current ratio0.2528 (Trap ON suppresses terminal I). Not directly comparable bias or material; warrants verifying actual sidewall depletion, terminal current path, trap recombination and leakage. Matched-J IQE and Project A high-resistance edge mechanism cannot be concluded from terminal current alone.
- Existing V2.1 n2 PLT QW4 contributes ~99.9688% of QW total radiative; Kou/Wu retrieved text does not provide identical per-QW 4um metric for quantitative validation. e/h-density 1D cut peaks deepest-highest, but does not establish 2D physical plausibility. Under provisional J_n2~1.824A/cm², QW Auger three-channel fraction27.53%; literature typical lower-current Auger smaller (https://pmc.ncbi.nlm.nih.gov/articles/PMC8175512/) -> investigation priority, NOT automatic model error because local carriers can accumulate strongly.
- **VERDICT:** Structural epitaxy broadly matched; qualitative sidewall damage reduces recombination in Wu/Kou and n6 relative to n2 (same 3.6V) aligns; V2.1 is NOT QUANTITATIVELY BENCHMARKED to Kou-level forward injection, not an independent calibrated IQE/EQE or 445nm proof; may not safely freeze baseline for final Project A claim.
- NEXT READ-ONLY: 1) use existing n2/n6 PLT to extract J-V at equal J within common range and modelled radiative/trap balance; verify exact 2D contact/current scaling and target current injection. 2) Inspect current active physics, EBL/hole injection and transport, EPI material settings and polarization against Kou assumptions—no speculative code editing. 3) Check QW4 99.97% and Auger share physical reason with spatial integrated data. 4) independent protected Full-vs-Half run for symmetry once Half audit passes. Existing V2.1 source and finished runs untouched. Project A may advance as isolated exploratory pilot but cannot make calibrated performance/efficiency claims before benchmark.
## 2026-10-22 — JuSubin Project B immediate scheduler gate
- Bspan1 SDE: pp17 confirms 1, n17_msh.tdr 2.0M Oct22 15:29; Bspan1 n24 Des logfile has Newton iteration through RHS2.00e4, no result/final voltage yet. n30/38/44 have no log, and Bspan3 n31 preprocessed file and mesh not visible. Do not rerun n24 or assume n31 failed.
- NOW: inspect copied SWB scheduler state for **n31 SDE**. If pending/queued/running, leave alone. Only if ready/never launched, select n31 alone and Run SDE. Capture error if aborted/failed. After it finishes check pp31_dvs.cmd Bspan3 and n31_msh.tdr, verify AlGaN Edge regions; then ON n44 if dependency clear and scheduler allows.
- Later review n24 successful 3.6V and baseline-controlled comparisons, current-matching, band and trap maps. Original root baseline remains protected.

## 2026-10-22 — JuSubin Project B Bspan 0/1/3 node matrix screenshot and RUN reported (USER OBSERVED/REPORTED; COMPLETION UNVERIFIED)
- User SWB screenshot header: `/user/semi/semi437/CMP_B0/CMP_BASELINE_2.0.0_V2` (separate visible path from older root `/user/semi/semi437/CMP_BASELINE_2.0.0_V2`; protect parent). User states already cloned, split and running Bspan=1/3; no proof of individual terminal solve success, so mark SWB setup OBSERVED and simulation launch USER-REPORTED.
- Screenshot shows one copied SWB project with 3 Bspan groups: `Bspan=0` SDE n1, SDevice Trap OFF n2 (NtSide=0), ON n6 (NtSide=1e18); `Bspan=1` SDE n17, OFF n24, ON n30; `Bspan=3` SDE n31, OFF n38, ON n44. `Wedge=0.1`, `PolAct=0.5`, `NCedge=0`, `V1=2.0`, `Vmax=3.6`, `NPlot=8` appear shared. Color cells in screenshot do NOT prove every run done; n31 SDE appears not yellow done; must verify actual preprocessed `pp17_dvs.cmd`, `pp31_dvs.cmd`, timestamp of `n17_msh.tdr`, `n31_msh.tdr`, and final SDevice logs n24/n30/n38/n44.
- **No source modification indicated/needed at first pass:** observed SDE in-Bspan? mapping prewires 1 & 3 lateral AlGaN replacements; SDevice AlGaN/GaN and AlGaN/InGaN Thermionic blocks and polarization already present. Don't edit protected original or copied *generated* pp*. If error occurs use actual log and minimal justified change in copied user project only. Do not launch duplicate RUN before inspecting jobs.
- NEXT: in screenshot-specific copied project folder read-only inventory + grep SDE parameter substitutions and n24/30/38/44 logs. Ensure Bspan1 and 3 use new meshes, verify region material/xMoleFraction/5nm Dmg and contacts. Once completed, current and matched-current QW/sidewall recombination analysis. Unresolved baseline physical freeze/2D current normalization and QW4 issue remain; result not publication-confirmed.

## 2026-10-22 — When reporting IQE distinguish QW-only and trap-inclusive full-device ratios
- Existing 3.6V QW-only three-channel radiative fractions are n2 66.9624%, n6 67.7744%; these are not absolute IQE. From n6 global Rad/SRH/Aug/Trap PLT integrals trap-inclusive Rad/(all)=44.40959%, model recombination fraction (conditional IQE proxy), with ~34.453% in Trap channel. n2 global integrals not directly extracted, proxy n2 ~66.95–66.96% (QW rates and near-zero trap), not exact global ratio.
- Do not claim trap causes an equal-current IQE reduction from equal-voltage 3.6V split. Further full-device physics/current verification and Full/Half baseline gate remain pending. Avoid computing new "IQE" from only QW three-channel ratio, or interpreting QW4 99.97% distribution as a percentage-point IQE loss. No TCAD source/run changes.

## 2026-10-22 — JuSubin fast Project B execution plan (USER AUTHORIZED, NOT RUN)
- SWB File > Save As V2.1 to new CMP_PROJECTB_1.0.0_ALBARRIER; confirm new active project and project name availability. In copied SWB parameter table only set Bspan=3; Wedge .1um, xAlB .15, Wdmg .005um, NtSide splits/physics unchanged. Do not edit generated pp1_dvs.cmd directly.
- Run NEW SDE node first; verify preprocessed pp1_dvs.cmd Bspan=3 and new n1_msh.tdr timestamp; in SVisual verify Edge_QW1..4 and Edge_B0..4 AlGaN and Clean/Dmg baseline material, unchanged contacts. Old copied results do not establish B pilot completion.
- After SDE passes choose actual new-project NtSide=1e18 Trap ON split (do not assume node number) and run unchanged SDevice ramp to 3.6V. Compare with baseline under same current after 2D normalization validation. No xAlB sweep.
- Detailed runbook CMP/members/JuSubin/PROJECT_B_IMPLEMENTATION_RUNBOOK_20261022.md. Baseline physics/freeze remains unverified; research pilot proceeds only by user scheduling assumption.

## 2026-10-22 — n2 eDensity same-cut QW-depth graph achieved; prioritize quantitative physics
- User SVisual same lateral Cutline_Y Y≈1.3um eDensity depth X≈0.14–0.29um now resolves four peaks ~0.19/.215/.24/.265um, deepest strongest visually, similar qualitative hDensity pattern. Exact peak-to-QW mapping and electron-hole spatial overlap unmeasured, QW4 radiative share 99.97% not causally explained.
- NEXT highest value: use existing QW-region definitions/integrals to verify physical region correspondence and broad reasonableness of extreme QW4 radiative localization, rather than repeat chart zoom/restarts. Existing n2/n6 3.6V PLT comparison and provisional planar J are available; separate protected 4um Full/2um Half comparator after Half physics gate. No current simulation rerun.

## 2026-10-22 — eDensity Cutline_Y exists; reset graph X range
- OBSERVED user SVisual screenshot `eDensity(C2(n2_end_des))` on Cutline_Y at lateral Y~1.3um. Switching scalar reset horizontal depth X plot window to 0..4.288um so QW region is compressed.
- NEXT: right XY plot horizontal X axis Fixed Min=0.14 and Max=0.29um. Inspect four-QW eDensity peak profile and compare with already acquired hDensity; do not interpret current full-depth eDensity graph as a resolved QW comparison. Existing Half calculations untouched.

## 2026-10-22 — 주수빈 Project B first nominal band-alignment preflight complete (OBSERVED+DERIVED; NO RUN)
- Actual V2.1 pp2_des.par: GaN Eg0/Chi0 = 3.4376/4.1000 eV, InGaN 2.8569/4.5065 eV; previous AlGaN 3.7564/3.8768 eV, all Tpar300K. Corresponding nominal affinity-rule GaN→AlGaN electron/hole barriers 0.2232/0.0956 eV; InGaN→AlGaN 0.6297/0.2698 eV. This ignores polarization, charge, actual bending, heterointerface effects and bias; not validated TCAD Ec/Ev.
- Initial Project B pilot geometry proposed after freeze: Bspan3, xAlB0.15, Wedge0.1um, Dmg0.005um unchanged; paired against same-Trap Bspan0 control at matched current. xAlB composition sweep deferred pending effective Eg/Chi model consistency. The 0.1um QW edge material-replacement portion is 5% of 2um half width.
- Project B design-preparation core inspection complete; next verify Lee's finished frozen-baseline source/mesh/provenance, then make separate versioned Project B clone → geometry/mesh/alloy smoke → 1 pilot electrical case and band/polarization/carrier/trap-region audit. Do not alter baseline. Detail in members/JuSubin/PROJECT_B_PLAN_20261022.md.

## 2026-10-22 — n2 hDensity four QW peaks now visible; eDensity is next single step
- User SVisual Cutline_Y at lateral Y~1.3um shows hDensity maxima at depth X~0.190/.215/.240/.265um for four QWs (plot estimates ~9e18, 1e19, 2e19, 8e19 cm^-3). The deepest QW4 is highest along this line; exact peak values not exported, and QW4 99.97% radiative integral remains distinct from this hDensity peak observation.
- NEXT use `eDensity` for n2_end_des along same constant Y~1.3um with depth X~0.14–0.29um; evaluate carrier overlap and whether electrons also localize strongly in QW4. Do not create new simulation, change physics or infer IQE from cutline alone. Future protected Full/Half comparison remains pending.

## 2026-10-22 — 주수빈 Project B AlGaN material / interface parameter block read (OBSERVED; sweep model warning)
- Source: user terminal `sed -n '108,176p' pp2_des.par` at school-server `CMP_BASELINE_2.0.0_V2` (existing Bspan=0 baseline). `Material="AlGaN"`: Bandgap `Eg0=3.7564eV`, `Chi0=3.8768eV`, `alpha=1.043e-3`, `beta=925`, `Tpar=300K`; ConstantMobility `mumax=300,10`; Scharfetter `taumin=0,0`, `taumax=1e-7,1e-7`, `Nref=1e16`, `gamma=1`; Radiative `C=2e-11`; Auger `A=5e-31,5e-31`; PDopant and pMagnesium ionization species definitions, each `E_0=0.2eV`; ThermionicEmission Formula1 specified for InGaN/GaN, AlGaN/GaN, AlGaN/InGaN interfaces. User text, not project B runtime evidence.
- INTERPRETATION: `Eg0` at `Tpar=300K` is reference-temperature parameter according to older Sentaurus UG; actual polarization, band offsets (Ec/Ev), and carrier injection are NOT validated from these scalars. Doping-dependent Scharfetter lifetime reduction cannot be inferred from parameters alone without enabled recombination dependence. `xAlB=0.15` was observed in pp1_dvs.cmd previously, but this par block shows only scalar Eg0/Chi0 and no explicit mole-fraction interpolation terms; **do not sweep xAlB and assume the material bandgap/affinity follow x** without checking effective per-region material parameters and SDevice material DB/interpolation method. Prioritize x=.15 fixed for initial structural pilot and verify parameterization before Al-fraction DOE.
- NEXT READ-ONLY: `sed -n '1,85p' pp2_des.par` to view GaN/InGaN bandgap/electron affinity and determine nominal heterointerface offsets and material assumptions. Confirm actual effective Ec/Ev using SVisual *after separately versioned Project B has run*. Existing baseline untouched; Project B runs only after Baseline verified freeze.

## 2026-10-22 — n2 hole-density depth cutline zoom succeeded; vertical y range clipping next
- User SVisual image: `n2_end_des` `hDensity(C2(...))` Cutline_Y at lateral Y≈1.3 µm. Depth horizontal X=0.14–0.29 µm as requested, with multiple QW-related oscillations. Right XY vertical log density axis top=1e17 cm^-3 visibly clips peaks; quantitative relative QW concentrations cannot be read yet.
- NEXT: select right cutline plot's vertical axis (not horizontal depth axis); fix log density Min=1e10, Max=1e20 cm^-3, retain current X zoom. Compare peak heights after screenshot; no extra SVisual zoom loop, no TCAD rerun. Do not assert QW4 cause from clipped plot.

## 2026-10-22 — JuSubin Project B SDevice physical-model declaration observed (READ ONLY)
- In original V2.1 `pp2_des.cmd` (Bspan=0 baseline), user confirmed `Piezoelectric_Polarization(strain activation=0.5)` and `Thermionic` blocks for InGaN/GaN, AlGaN/GaN and AlGaN/InGaN material interfaces. `pp2_des.par` contains AlGaN Bandgap block and `ThermionicEmission { Formula = 1 }` entries; content of Bandgap and full interface context not yet checked.
- NEXT: `sed -n '1,34p' pp2_des.cmd` and `sed -n '108,176p' pp2_des.par`, read-only. Presence of declarations is NOT proof lateral Bspan>0 interface validity/polarization physics or performance. Keep baseline intact.

## 2026-10-22 — n2 Cutline_Y created; XY depth-axis range now the only action
- User screenshot shows successfully generated `Cutline_Y Plot` / `hDensity(C2(n2_end_des))` at lateral Y~1.3um. Right XY x-axis still 0..4.288um, so four-QW carrier peaks are compressed at left edge. The Axis Properties panel already exposes fixed Min0 and Max4.288 for horizontal X axis.
- NEXT FIRST: change those fields to Min=0.14 and Max=0.29um, leave both Fixed checked, apply Enter. Send a screenshot of right XY plot, then compare hDensity peaks across QW1–4 and eDensity at the same cut only if needed. No new TCAD run.

## 2026-10-22 — Stop hDensity zoom loop; switch to MQW line profile
- n2_end_des hDensity screenshot now resolves QW1–QW4 bands geometrically, but enormous logarithmic legend and lateral crop Y~1.0–1.65um mean per-QW hole density and sidewall gradients not established. Do not infer carrier accumulation or mechanism.
- Next SVisual Select n2_end_des hDensity; choose Cut Y (constant lateral Y) around Y=1.3um, across X depth~0.14–0.29um; inspect resultant XY curve hole density vs depth for 4 wells. If needed display eDensity on same cut. Training source https://ghzphy.github.io/Sentaurus_Training/sv/sv_5.html. Preserve baseline.

## 2026-10-22 — n2 hDensity full view insufficient for QW-specific diagnosis
- Image OBSERVED: SVisual `n2_end_des` `hDensity` on log palette, max legend 8.2788e19 cm^-3, QW strata are too compressed vertically to distinguish/compare 4 wells. Do not infer QW4 carrier accumulation from palette.
- NEXT ONE ACTION: Plot Properties > Axes; narrow depth X 0.14–0.29um and lateral Y 0–2um; capture four QWs with hDensity log. Then consider matching eDensity/ROI cutline for quantitative mechanism check. Preserve TCAD runs.

## 2026-10-22 — JuSubin Project B active V2.1 Bspan/Edge code hooks verified (OBSERVED USER TERMINAL)
- User ran READ-ONLY `grep -nEi 'Bspan|Wedge|Wdmg|AlGaN|Aluminum|Edge_|Dmg_' sde_dvs.cmd pp1_dvs.cmd | head -n 140` in actual school server directory `/user/semi/semi437/CMP_BASELINE_2.0.0_V2`; source and preprocessed SDE printouts matched semantic definitions.
- OBSERVED `sde_dvs.cmd`: Wdmg=0.005um (line38); Wedge=`@Wedge@` line39; Bspan=`@Bspan@` line45; `Xd=Xs-Wdmg`, `Xe=Xd-Wedge` lines54–55. Actual `pp1_dvs.cmd` has Wedge=0.1um and Bspan=0 (lines39,45).
- OBSERVED documented mapping: `Bspan=0` baseline no new lateral AlGaN edge; Bspan1 -> Edge of QW1–4, Bspan2 -> Edge of QW1–4 plus B1–B3, Bspan3 -> Edge of QW1–4 plus B0–B4; explicit `in-Bspan?` function and conditional `AlGaN` material selection lines80–89. `MF_AlB` material profile for selected AlGaN edge referenced at line112; value/composition and actual geometric/electrical interpretation are UNVERIFIED. `Edge_`/`Dmg_` region dynamic names lines128–129; Edge keeps host doping by source comment at line133.
- INTERPRETATION: This is a PREWIRED lateral **material substitution** in QW and optionally GaN barrier EDGE regions, **not proof of a deposited outside coating**, unchanged active/emissive area, polarization consistency or viable physical performance. Baseline unchanged, no Bspan>0 preprocessing or RUN tested. Potential material-replacement/polarization/offset impacts are open review items.
- NEXT FIRST: read-only `sed -n '65,145p' pp1_dvs.cmd` to obtain `base-mat`, `in-Bspan?`, actual "MF_AlB" definition/use and `make-layer` region geometry; if Al mole fraction outside displayed block then grep `MF_AlB|MoleFraction|Aluminum|xAl` in pp1_dvs.cmd. Verify sidewall and vertical extents before choosing a Project B test condition. Do not edit V2.1 or start Project B runs pending frozen baseline.

## 2026-10-22 — Contact geometry relation validated enough for provisional 2D J; focus physical plausibility next
- User terminal `pp1_dvs.cmd` shows Wshelf0 Wedge0.1, Xs=Wm/2, Xd=Xs-Wdmg, Xe=Xd-Wedge, Xend=Xs+Wshelf. Prior n1_msh.log shows 2um lateral width and anode top segmented across [0,Xs]. Zero AreaFactor/Cylindrical matches in preprocessed pp2/pp6.
- Under 1um default planar depth from Sentaurus documentation, provisional 3.6V J_OFF~1.824, J_ON~0.461 A/cm2 (2um Half planar model only). No more repetitive grep required unless future contradictory data.
- NEXT fast read-only SVisual: `n2_end_des.tdr`, plot `hDensity` on logarithmic scale across four QWs and sidewall; use `eDensity` second only as needed to interpret whether QW4 high Radiative reflects carrier accumulation. Preserve exact field/ROI names, screenshots are qualitative, not proof of causality. Subsequently compare with broad model/experimental benchmark and separate protected 4um Full/2um Half reference.

## 2026-10-22 — JuSubin's immediate Project B-only track (USER-DEFINED OWNER SPLIT)
- 명시된 조건부 분업: Baseline freeze 이후 Lee→Project A, JuSubin→Project B. 이전 JuSubin A/B 동시 준비 제안을 JuSubin B-only 우선으로 대체. Lee의 직접 서면/채팅 승인 및 오늘 Baseline freeze 미확인.
- JuSubin NOW (no new run): read-only `CMP_BASELINE_2.0.0_V2/sde_dvs.cmd` and `pp1_dvs.cmd`: Bspan, Wedge, Wdmg, AlGaN and Edge/Dmg region material/geometry references; map sidewall relative to damaged 5nm strip and 4×QWs. Then review both electron/hole offsets, polarization orientation, transport, and build one-pilot + Al fraction/width DOE proposal in `members/JuSubin/PROJECT_B_PLAN_20261022.md`.
- Post-verified freeze: compare parent hashes, isolate `CMP_PROJECTB_1.0.0_ALBARRIER` candidate, preprocess/mesh smoke, run one case and same-current control metrics, then sweep. Existing baseline runs untouched.

## 2026-10-22 — Contact assignment source reviewed; get Xs then move forward
- pp1_dvs.cmd lines150-168 user output: anode top segments 0..Xe, Xe..Xd, Xd..Xs; bottom cathode at midpoint Xs/2 when Cath=0, Wshelf=0 (as previously observed). Exact span Xs numerical expansion pending; non-overlap/mesh result not established by code alone.
- NEXT FAST ONE-SHOT READ ONLY: inspect start of `pp1_dvs.cmd` for `Xs/Xe/Xd/Wmesa/Wshelf/Wedge` definitions and active parameter values. After check, label J as planar conditional and move to physical QW4/J-V plausibility and independent 4um Full/2um Half validation. Avoid rerunning converged Half.

## 2026-10-22 — Both 2D control decks have no explicit AreaFactor/Cylindrical settings (user report)
- `pp2_des.cmd pp6_des.cmd pp2_des.par pp6_des.par` grep yielded no matches for `AreaFactor|Cylindrical|CoordinateSystem`. Default planar 2D effective out-of-plane 1um appears applicable based on published Sentaurus training; do not confuse with `CurrentPlot` integration µm.
- Using 2um Half width gives conditional planar equivalent J at 3.6V n2 1.82364 A/cm², n6 0.46099 A/cm²; effective anode contact span and physical circular reference remain unverified.
- NEXT FAST: one read-only check of active SDE anode-contact edges/span. Then evaluate physical J regime and QW4 concentration; only after Half audit proceed with protected 4um Full baseline vs Half at equal inputs. No rerun current Half.

## 2026-10-22 — 주수빈 Project A/B 설계 준비 우선 작업 (PROPOSED; 기존 Baseline 보존)
- 주수빈은 별도 A/B 설계 준비를 시작함(사용자 선택). 이택규와의 독점 분담/승인으로 해석하지 말 것. 설계 문서: `members/JuSubin/PROJECT_AB_PREPARATION_20261022.md`.
- JuSubin NEXT FIRST: 서버 기존 `CMP_BASELINE_2.0.0_V2/sde_dvs.cmd` 및 `pp1_dvs.cmd`에서 Wedge/Bspan/Wdmg, Edge/Dmg regions/material assignments를 READ-ONLY 검증 → GaN:C 투입 가능 영역과 AlGaN lateral barrier 대상 정의 → C compensation/trap 모델 및 AlGaN band-offset/polarization 모델 검토 → 최소 DOE 설계.
- Gate: Baseline current normalization/Full-Half/mesh 물리 검증 전에는 A/B source를 임의 변경하거나 장시간 런, 절대 IQE 또는 개선 결론 확정 금지. 이택규 기존 n2/n6 트랙은 그대로 진행.

## 2026-10-22 — AreaFactor explicit grep negative; verify 2D default scaling and geometry
- OBSERVED n2/n6 logs line297 both say `Use length unit of micrometer during currentplot integration.`, and no `AreaFactor`/terminal A unit text was returned from the searched pp2 cmd/par and n2/n6 logs.
- NEXT read-only single check across `pp2_des.cmd pp6_des.cmd pp2_des.par pp6_des.par` for `AreaFactor|Cylindrical|CoordinateSystem` and if needed confirm 2D planar runtime, effective out-of-plane width and anode effective lateral contact span. Consult T-2022.03 manual; older official guide documents default 1um effective width but must not assume project or real circular mesa equivalent area from this grep.
- Preserve n2/n6 V2.1 outputs; no rerun. Only then report clearly labeled planar-equivalent conditional J, not validated circular microLED J.

## 2026-10-22 — n6 Radiative plot opened; controlled n2/n6 spatial comparison next
- OBSERVED user n6 SVisual screenshot: `n6_end_des`, RadiativeRecombination, x depth~0–0.45um and y lateral~1.2–2.0um, MQW horizontal bands, legend max 5.02e24 cm^-3 s^-1.
- NEXT FIRST: open/re-display n2 and n6 with identical ROI, plot field and shared logarithmic legend color limits. Do not infer intensity differences from two auto-scaled color palettes; rely on existing quantitative QW PLT outputs for magnitude ratios. If practical compare each QW region spatially, without claiming causal trap current suppression.
- Then read-only validate 2D terminal current scaling/AreaFactor using runtime/manual; after Half gate, independent preserved 4um Full-vs-2um Half comparator. No TCAD edits/re-runs at this step.

## 2026-10-21 n2 Radiative 화면 확인
- 사용자 SVisual n2_des RadiativeRecombination 측벽 근처 MQW 화면 확보. QW4 강한 띠는 기존 PLT n2 QW4 Rad 99.9688% 우세와 정성 일치; 이미지 색상만으로 전역 분포/정량 비율/최종 바이어스 확증 불가.
- NEXT: n6_end_des.tdr에서 같은 범위/스칼라 확인. Auto legend가 다르면 색의 절대 강도 직접 비교 금지. 그후 current normalization 확인 및 Full/Half.

## 2026-10-21 — Final TDR and SAV files confirmed; next MQW map, then Full comparison
- 실제 `find . -maxdepth 1 -name '*end*' -print` 결과 n2/n6 `end_des.tdr`, `end_des.sav`, `end_circuit_des.sav` 모두 존재. File existence only; restart and TDR contents not yet independently opened.
- 이미 두 condition PLT at 3.600V, terminal charge balance and whole-device recombination closure available. Do not rerun Half.
- NEXT: SVisual open n2_end_des.tdr then n6_end_des.tdr, check RadiativeRecombination field across QW1..4 and carrier distribution (the earlier total had extraordinary QW4 localization). Do brief unit/AreaFactor qualification before claiming J, and then build protected independent Full device for professor feedback. No code changes.

## 2026-10-21 — n2 OFF/ n6 ON Trap-output cross-check complete; next current scaling and broad physics
- n2 raw `IntegrTrap_all` 1.17883032026416e6 vs n6 1.98258247754075e22 at 3.6V; under provisional q×1e−12 conversion OFF trap contribution ~5.18e−18 of terminal current, ON ~34.453%. n6 whole-device Rad+SRH+Aug+Trap accounts for ~99.999% terminal current. ON/OFF input and output consistent; no re-run needed for this audit.
- NEXT read-only: verify effective 2D current units and AreaFactor against runtime/manual/current log; confirm J at 3.6V only after units. Then assess QW4 dominance and overall physical plausibility without over-focusing any one mesh issue. Half audit before Full reference run.

## 2026-10-21 — n6 3.6V channel current balance nearly complete, n2 Trap + units next
- OBSERVED n6 PLT final raw IntegrTrap_all=1.98258247754075e22, IntegrRad_all=2.55552035945039e22, IntegrSRH_all=4.32337288643595e21, IntegrAug_all=7.83993596604716e21. Under PLT×1e−12 and q conversion, recombination current equivalent: Rad+SRH+Aug 6.04317e−09 (65.546%), Trap 3.17645e−09 (34.453%), vs I_anode 9.21970771e−09; 99.999% closure. QW-only ~34.48% gap accounted numerically.
- NEXT: one read-only `n2_des.plt` last-row `IntegrTrap_all eGapStatesRecombination` and whole-device Rad/SRH/Aug, assess any trap baseline. Then confirm current unit/AreaFactor assumptions from SDevice 2D conventions and revisit physical model validity; no need overfocus mesh outlier. Full/Half after Half.

## 2026-10-21 — n6 3.6V 재결합 수지 closure 통과, 다음 n2 all channels/unit 확인
- 작업자 이택규가 학교 서버 n6_des.plt 마지막 행에서 직접 추출해 제공: bias=3.6V; IntegrTrap_all eGapStatesRecombination = 1.98258247754075e22, IntegrSRH_all srhRecombination = 4.32337288643595e21, IntegrRad_all RadiativeRecombination = 2.55552035945039e22, IntegrAug_all AugerRecombination = 7.83993596604716e21 (raw PLT integral data).
- 이전 같은 행 Ianode=9.21970771e-09, Icathode=-9.21970771e-09, displacement=0. Earlier n6 four-QW 3-channel sum raw Rad=2.55545394e22 SRH=4.31092452e21 Aug=7.83986116e21.
- DERIVED using q=1.602176634e-19 C and PLT raw recombination x 1e-12 numerical SVisual 2D conversion (unit conventions still need formal confirmation): Trap equivalent current=3.17644732e-09, =34.4528% of terminal current; total-device Rad=44.4092%, SRH=7.5130%, Auger=13.6240%. Four-channel all-device sum equivalent=9.21961925e-09, =**99.99904%** terminal current, residual 8.85e-14 =0.000959%. QW-only 3-channel =65.5233% terminal current, Trap=34.4528%, other-than-QW normal channels ~0.02292%; residual ~0.00096%.
- INTERPRETATION: numerical charge/recombination balance closes very tightly in n6 at final steady-state-like 3.6V and eGapStates recombination is substantial, consistent with active SideTrap in Dmg regions (EdgeTrap Conc0); not proven that this alone causes reduced terminal current, not matched-current IQE, not device physical calibration, not independent unit/AreaFactor confirmation. No need to pursue tiny mesh-angle without new evidence. `IntegrTrap_all` area attribution to sidewall can be checked with regionwise integrated values if needed.
- NEXT: read n2 all-device trap/channel totals for control/balance, check current units/AreaFactor and QW4-dominant spatial recombination physical plausibility as part of broader Half validation; then prepare professor-requested 4um Full vs 2um Half run on protected separate project. Existing TCAD code/runs untouched.

## 2026-10-21 — 이택규 V2.1 n2/n6 실제 3.6V 전류/QW 3채널 확보, 마지막 Trap 적분 확인
- 실제 PLT 추출: n2 anode 3.64728525e-08, n6 anode 9.21970771e-09 (3.6V, both balanced cathode, displacement0); QW raw Rad: n2 1.52410078e23 / n6 2.55545394e22, three-channel Rad percentages 66.9624 vs 67.7744. Under PLT*1e-12 vs SVisual and q conversion, 3-channel QW sum/I = 99.982% n2 vs 65.523% n6.
- n6 ~34.477% residual NOT YET ASSIGNED TO TRAP: next read final-row `IntegrTrap_all eGapStatesRecombination` and whole-device `IntegrRad_all`, `IntegrSRH_all`, `IntegrAug_all`, and verify against current balance/units.
- Read-only extraction, then assess physical interpretation and AreaFactor. Preserve Half run; professor Full/Half after Half audit.

## 2026-10-21 — V2.1: Stop header probing; parse existing n2/n6 PLT numeric data
- `n2_des.plt` Data block at line52 contains numerical scientific-notation values wrapped across lines; `tail` lines are NOT independently interpretable physical rows. n2/n6 datasets list already includes both contacts + full 4 QW Clean/Edge/Dmg radiative/SRH/Auger integrals.
- Immediate read-only extraction with Python from both DF-ISE files: validate numeric tokens divisible by number of dataset names, choose final saved 3.6V row, report anode/cathode electron/hole/displacement/total currents, sum QW Radiative/SRH/Auger by region and by QW; compare at equal voltage and avoid absolute IQE/J claims until units/AreaFactor and other physical checks are resolved. No new run.

## 2026-10-21 — n2/n6 DF-ISE PLT Data at line52, next inspect numeric layout before extraction
- Both n2_des.plt and n6_des.plt have Info line3, functions line28 and Data line52. n2 functions contain terminal V/e/h/displacement/total currents and QW radiative/SRH/Auger/trap integrated outputs, but actual numeric values/units not yet read.
- Fast read-only next: `sed -n '45,58p' n2_des.plt` and `tail -n 5 n2_des.plt | cut -c1-180` to identify block structure, then a one-pass read-only extraction for both n2/n6 at final matched 3.6V. Do not infer units or IQE before reviewing values.

## 2026-10-21 — Read existing .plt integrated recombination instead of re-running or manual SVisual
- OBSERVED `n2_des.plt` Info datasets include terminal voltage eCurrent/hCurrent/TotalCurrent/DisplacementCurrent and per-region MQW Radiative, SRH, Auger and trap-related integrals; actual data values/units still uninspected. Physics blocks confirmed, n2 and n6 thermionic runtime active.
- NEXT READ ONLY: `sed -n '28,48p' n2_des.plt` and `grep -nE '^(Data|Values|Info|[[:space:]]*functions|[[:space:]]*units)' n2_des.plt n6_des.plt | head -n 30` to inspect DF-ISE data layout/unit metadata. Then extract final-voltage terminal current and MQW sum for n2/n6, validate electrical/recombination consistency, avoid treating raw QW radiative fraction as physically calibrated IQE.

## 2026-10-21 — n2/n6 full .cmd+parameter diff gate PASS; move to I–V/units
- OBSERVED: `diff -u pp2_des.par pp6_des.par | head -n 80` no output, supporting identical preprocessed .par. Combined earlier 76-line .cmd diff indicates controlled 13 Dmg SideTrap OFF vs ON, with only files/prefixes otherwise changed.
- NEXT concise READ ONLY: inspect `n2_des.plt` dataset metadata/current units and active SDevice File/Electrode/AreaFactor context; verify n2/n6 accepted 3.6V currents and 2D width normalization, assess conduction/displacement where available, then n6 QW integrals. Do not repeat basic trap diff or overfocus mesh short edge. Full after Half validated.

## 2026-10-21 — n2/n6 full .cmd diff done, next parameter diff
- OBSERVED n2 versus n6 preprocessed SDevice .cmd differences limited to Dmg SideTrap concentration and node-specific file names/references. Both runtime logs confirm Thermionic electron/hole Formula1.
- NEXT READ ONLY: diff -u pp2_des.par pp6_des.par | head -n 80; check .par differences before concluding pure trap split. Then current scaling AreaFactor, saved final TDR bias, n6 QW results.

## 2026-10-21 — 다음: n2/n6 실제 diff hunk와 n6 thermionic 실행 확인
- OBSERVED: n2_des.log에서 electron/hole heterointerface thermionic emission, Formula1 실적용 출력. pp2/pp6 unified diff 총 76줄은 차이 개수 아님.
- READ ONLY 즉시: `diff -u pp2_des.cmd pp6_des.cmd | head -n 110`; `grep -niE 'Thermionic|AreaFactor' n6_des.log | head -n 25`. 확인 후 ON/OFF 물리 조건 동질성 판정과 2D AreaFactor/current units 검증 진행. 기존 소자 무수정.

## 2026-10-21 — 이택규 V2.1 effective SDevice n2/n6 비교 다음 단계
- OBSERVED `pp2_des.cmd`, `pp6_des.cmd`: n2 Dmg SideTrap Conc0 vs n6 Conc1e18 across 13 Dmg regions; EdgeTrap Conc0 both; global recombination SRH/Radiative/Auger, Mg+PDopant incomplete ionization and polarization activation0.5 shared.
- NEXT concise READ ONLY: `diff -u pp2_des.cmd pp6_des.cmd | head -n 100` to audit other meaningful differences; `sed -n '1,27p;145,215p' pp2_des.cmd` plus selected runtime `n2_des.log` model lines as needed to confirm thermionic treatment, current normalization / AreaFactor and solver. Missing AreaFactor/ThermionicEmission in keyword grep does not by itself prove wrong physics. Check I-V/3.6V end and matched-current comparisons later.
- User emphasis: do not fixate on single mesh angle, advance broad validation, Half first, then independent Full symmetric reference.

## 2026-10-21 — 폭넓은 Gate 검증 우선, Mesh 이상치 단독 추적 보류
- OBSERVED `n1_msh.log` grep warning/error/quality 검색에서 경고/오류 텍스트는 추가로 나오지 않고 minAngle0.0167024°, minEdge1.95312e-05um 등 기존 품질 통계만 나옴. 품질 이상치 원인과 수송 정확도 영향은 UNRESOLVED.
- 사용자 요청: 한 문제에 몰입하지 말고 빠르고 정확하게 전반적 물리/전기 검증으로 진행.
- NEXT read-only: preprocessed `pp2_des.cmd`/`pp6_des.cmd`의 AreaFactor/contacts/traps/polarization/SRH/Auger/thermionic 유효 설정, logs 및 current normalization 확인. Mesh sliver는 추후 mesh independence/convergence 이상 시 국소 점검. Half 검증 후 Full.

## 2026-10-21 — 다음: V2.1 Half mesh-quality 경고 국소 확인 후 Full 구조 준비
- Observed `n1_msh.log`: mesh saved; points 62529, elements 123917, minAngle0.0167024deg; minimum edge0.0195312nm near SDE coords depth0.0041875, lateral1.89501um (Clean/Edge boundary). Geometry/contact source inspected.
- NOW: `grep -niE 'warning|error|angle|quality|degenerate|sliver' n1_msh.log | tail -n 40` and SVisual `n1_msh.tdr` local mesh inspection around reported coordinates. Check whether extreme sliver isolated or prevalent; map to region boundary. Confirm generated contacts/interface and numerical quality, avoid unproven mesh-convergence claims.
- AFTER Half verification: create independent 4um Full reference with symmetric damage/contact settings and validate against 2um Half. User explicitly deferred Full run until current validation complete. Do not alter original successful Half run.

## 2026-10-21 — 우선순위 상향: 교수 피드백 Full(4um) vs Half(2um) 동등성 검증
- REQUIREMENT USER-REPORTED: 논문/발표의 Half-domain 근거로 독립 Full-domain reference 필요; 현 `V2_Copy`는 Full이 아님.
- OBSERVED `pp1_dvs.cmd`: Wshelf=0, Wedge=0.1um, Bspan=0, Cath=0. `n1_msh.tdr` 약 2.0MB 존재; mesh quality unknown.
- FAST GATE 1 (read only): `sed -n '55,170p' sde_dvs.cmd`; `tail -n 35 n1_msh.log`. Symmetry boundary/regions/contact, actual 2D units, active physics/mesh audit.
- GATE 2 (PROPOSED): 원본 half는 보존하고 별도 versioned Full symmetric SDE project 생성; 양 측벽에 동일 damage/edge/traps 적용, 동일 epitaxy/contacts/physics/mesh target; preprocess + geometry/contact/mesh inspection.
- GATE 3 (NOT RUN): 동일 모델/solver/전압에서 NtSide0 Full vs Half 3.6V J-V, I_full~2I_half conditional on units, recombination ratios & mirrored profile; 이어 NtSide1e18. Full/Half 비교 오차는 mesh convergence 수준 고려하여 판정.

## 2026-10-21 — 이택규 V2.1 Mesh 검증 다음 읽기 전용 단계
- OBSERVED `sde_dvs.cmd`: QW depth max 0.3nm, sidewall damaged 5nm width에서 lateral max 0.5nm, `Wshelf=0`, `Cath=0`; window `R_sh` 남아 있음. Mesh sizing source 검토는 진행되었으나 generated mesh geometry·품질·수렴성 검증은 아님.
- NEXT: `tail -n 35 n1_msh.log` 및 `grep -nE 'define Wedge|define Bspan|define Wshelf' pp1_dvs.cmd` (실제 syntax 맞는지 확인)로 생성 로그/활성 값 확인; 이후 SVisual `n1_msh.tdr`에서 QW/sidewall/mesa corner mesh와 contacts inspect. 동작 확인 이후에만 격리된 복사본에서 mesh-convergence test 결정. 원본 데크 무수정.

## 2026-10-15 — 주수빈 n6 GUI dataset/ROI 재선택 필요
- 새 Radiative 출력이 `n2_des`, Clean+Dmg 8개 2D ROI, Domain=0.02279999um², Total=1.447895e11로 나타나 n6 결과가 아님. 기존 n2 12ROI와의 차이≈Edge 4ROI 합.
- 다음: n6_des 로드 및 현재 Dataset 선택 확인 → 12개 Clean/Edge/Dmg QW1..4 적분, Total Domain 약 0.02399999um² 필수 확인. 기존 n2 3채널 결과 유지, n6 신규 측정 없음.

## 2026-10-15 — 주수빈 n2 3채널 확보 → n6 동일 QW 적분
- OBSERVED n2 12 QW ROIs 동일 Domain 2.399999e-02 um²: Radiative 1.524099e11, SRH 1.253894e10, Auger 6.265625e10 s^-1 um^-1. Derived modeled 3-channel radiative share=66.96243%, SRH 5.50908%, Auger 27.52849%.
- **NEXT:** n6_des.tdr 열기 → 실제 12개의 Clean/Edge/Dmg QW1..4와 3개 재결합 필드 확인 → n6 Rad, srhRecombination, Auger 적분 결과 전체 및 Domain(0.02399999 um²) 확보. n2/n6 동일전압 3.6V 전류가 달라 matched-current IQE 개선/손실 효과로 단정하지 않는다.
- **추가 audit:** n2 TDR가 3.6V 저장점인지, AreaFactor, QW4 주입 편중·Auger 파라미터, leakage/Trap recombination/charge balance 확인. 기존 소스/데이터 덮어쓰기 금지.

## 2026-10-15 — 주수빈 n2 MQW SRH 완료 → Auger 적분
- OBSERVED: n2_des srhRecombination 12 QW ROI 1.253894e10 s^-1 um^-1, Domain=0.02399999 um², 이전 Radiative 동일 Domain.
- 다음: n2_des에서 AugerRecombination을 같은 12 ROI로 적분하고 Total Integral, Domain 기록. 이후 세 채널로 모델 내 QW 방사 비율만 계산, n6에서 같은 영역/필드 반복. QW4 SRH 98.64% 원인, 누설, AreaFactor, TDR 3.6V 저장 시점 별도 검증. 기존 소스와 실행 변경 금지.

## 2026-10-15 — 주수빈 n2 MQW Radiative 적분 완료 후 다음 단계
- OBSERVED: n2 SVisual에서 Clean/Edge/Dmg × QW1..4 총 12개 RadiativeRecombination 적분 = 1.524099e11 s^-1 um^-1, Total Domain=0.02399999 um². QW4 비중 약 99.9688%; 원인/정상성 미확정.
- NEXT: 같은 12 regions에서 SRHRecombination 필드(실제 Scalars 이름 확인) 적분 → AugerRecombination 적분; 각 Total Domain이 0.02399999 um²인지 검사. 이후 n6에서 완전히 같은 ROI/필드 반복. 수치 합산 뒤 단일 전압 3.6V 3채널 비율 계산, IQE 해석 제한·matched-current 미확보 고지.
- TDR final-bias 및 유효 AreaFactor/활성 trap 모델은 별도 검증 유지. 원본 덱/결과 수정 없음.

## 2026-10-15 — 주수빈 n2 Radiative 필드 표시 확인, 적분이 다음
- SVisual `n2_des`에서 `RadiativeRecombination` 필드 활성화 및 최대 3.07538e25 cm^-3 s^-1 표시 관찰. 이는 공간 국소값이며 QW 재결합 총합 아님.
- 다음 SVisual **Field Integration** → Region/Material 탭에서 실제 확인되는 Clean_QW1..4/Edge_QW1..4/Dmg_QW1..4만 선택하고 Start Integration. 수치 Total Integral과 Domain 보존. 전체 구조/재료 기본 적분을 QW 적분으로 잘못 해석하지 않기. 이후 SRH/Auger 동일 ROI, n6에서도 반복.

## 2026-10-15 — 주수빈 V2.1 MQW ROI 이름 생성 코드 확인 완료 (OBSERVED)
- 실 서버 SDE grep: `QW1..4`, 3nm 각 well, `Wdmg=0.005µm`, `Wedge=@Wedge@`, `Edge_ + name`, `Dmg_ + name`을 확인. Clean/Edge/Dmg × 4 QW = 12 ROI 예상. 기존 exact-name grep no matches는 string-append 동적 명명 때문.
- 다음: SVisual Regions에서 실제 12개를 확인, 각 field Radiative/SRH/Auger가 존재하면 동일한 12 QW ROI로 적분. barrier/EBL/interface 선택 금지. n2/n6 동일 기준 유지, TDR final bias 검증은 별도.

## 2026-10-15 — 주수빈 V2.1 QW ROI 명칭 확인 필요
- 사용자의 SVisual 보고에서 `DmgL_QW1~4`가 없고 `Dmg_QW14` (정확 표기/범위 미확인) 및 `Edge_QW1~4`가 존재함. `Clean_QW1~4`는 이전 스크린샷에서 직접 관찰.
- V2.1 활성 SDE `sde_dvs.cmd` 및 `pp1_dvs.cmd`를 read-only grep으로 확인하기 전 Clean/Edge/Dmg QW를 합쳐 적분하거나 중복 제거 관계를 가정하지 않는다. 실제 소스 검증 후 동일 ROI의 Rad/SRH/Auger 적분.

## 2026-10-15 — 주수빈 SVisual n2 확인 후 적분
- 확인: Clean_QW1~4, AugerRecombination 필드, 화면 Elements=129404 Points=62529. 재결합 수치 아직 없음.
- 다음: Regions의 DmgL_QW 존재와 Scalars의 Radiative/SRH 필드 확인 → QW 영역별 적분, n6 반복. TDR 최종 3.6V 저장 여부는 별도 확인.

## 2026-10-15 — 주수빈 V2.1 실행 확인 통과 후 다음 물리 검증
- 완료된 확인(OBSERVED): `CMP_BASELINE_2.0.0_V2` n2/n6 status done, 마지막 anode 3.600V, n2 3.647e-08 / n6 9.220e-09 raw current, 두 노드의 TDR/PLT 파일 존재.
- 다음 READ-ONLY: SDevice active pp2/pp6 `Plot/Save` 및 `AreaFactor`/물리 설정 확인; SVisual에서 두 TDR가 최종 3.6V인지 및 QW 영역/필드 availability 확인 → 동일한 4QW(각 Clean/DmgL 실제 region 명칭 확인) Rad/SRH/Auger 적분 → 정의 명확한 QW 3채널 비율 산출. 동전압 Trap ON/OFF는 matched-current 효율 비교가 아님. 소스/실행은 수정하지 않음.

## 2026-10-15 — 주수빈 V2.1 물리 검증 시작 (PROPOSED; no new measurement)
- 주수빈은 기존 V2_Copy 수렴 진단 계획 대신 `CMP_BASELINE_2.0.0_V2` 안의 shelf 없는 **V2.1** 결과의 전류·MQW 재결합·IQE 검증을 맡기로 선택. 이택규의 실제 현재 작업/역할 합의는 미확인.
- **최우선 READ-ONLY:** 보고된 서버 경로에서 `n2_des.tdr/n6_des.tdr`, `n2_des.plt/n6_des.plt`, `n2_des.sta/n6_des.sta`, 로그 마지막 anode 3.6V 실제 값의 존재·완료 여부 확인. 검증 출력은 아직 사용자로부터 도착하지 않음.
- **다음:** 실제 공간 TDR이 최종 3.6V 시점인지 검증 → 같은 4QW Clean+DmgL ROI에 Rad/SRH/Auger 적분 → QW radiative share 및 IQE 정의 분리 → 전류밀도/누설·Trap ON/OFF matched-current 한계 검토. 원본 소스/기존 run 변경 금지.

## 2026-10-15 — Baseline V2.1 3.6V 도달 후 우선 실행 계획 (USER-REPORTED RUN → INDEPENDENT VERIFICATION PENDING)
1. **Read-only 최신 근거 확보:** 이택규/Claude가 수행했다고 보고한 V2.1 n2/n6 `n*_des.log`, `n*_des.plt`, active `pp*.cmd`/par, SDE `Wshelf=0`, cathode geometry, `AreaFactor`, mesh/contact; 각각 실제 accepted 최종 3.600V와 적용 물리 확인. source/hash 및 V2→V2.1 diff 보존.
2. **후처리 먼저 검증:** `bl2_check.py` 실제 `.plt` 필드/적분 영역/2D 정규화 확인 후 J–V, QW Rad/SRH/Auger, EBL/sidewall Trap/total, current continuity+leakage. `q∫R/I≈1`을 항상 통과 기준으로 강제하지 않으며 QW IQE vs whole-device recombination share를 구분. NtSide=1e18 n6에서 전류가 n2 25.3%로 감소하는 메커니즘을 trap charge/occupancy, e/h density/current 맵으로 확인.
3. **물리 성능:** 문헌 I–V/turn-on 대조. V2.1 shelf 제거와 bottom cathode 변경의 2D lateral current paths 및 Project A/B 해석 영향 검증, half/full·mesh test 일정 수립. 정식 Baseline freeze 보류.
4. **조건부 후속:** 위 통과 시 S3 `PolAct=1.0` 분극 대조→ Project A `GaN:C` (`NCedge`) 및 Project B `AlGaN` (`Bspan`) 별도 pilot, 공통 baseline과 동일 전류밀도 비교.
5. **필요시 확장:** 실제 유효한 `n@node@_end` Save/Load 여부를 확인한 복사본에서 4–5V; 원본 성공 run 훼손 금지.
- 근거: 이택규/Claude 보고 #02, [보존본](members/LeeTaekGyu/LOG_20261015_02_baseline_v2_1_shelf_removal.md). 3.6V 도달과 물리/논문 검증은 별개. 관련 이전 미해결 구 V2 진단 항목은 별도 히스토리로 보존.

## 2026-10-13 — V2 copied Run3 fast verification plan (PROPOSED)
- Run3 user reported PARDISO/ExtendedPrecision/Iterations20 change; no new log independently validated. Preserve running copies. First inspect active pp6 Math/Solve and latest accepted anode, fail markers, CNormPrint/MinStep logs. Quasistationary MaxStep normalized to bias span (2→3.6V, 0.01 => 0.016V). Before any more solver tuning isolate failing vertex/region, contact current, effective Mg ionization, polarization and mesh. Original user-uploaded T-2022.03 manual specific pages not directly opened this session.

## 2026-10-13 — Claude V2 n2 조기 종료 우선 진단 (UNRESOLVED)
- 재실행·코드변경 금지. 학교 서버 n2 `sed -n '175,215p' pp2_des.cmd`, `grep -niE 'break|stop|fail|minstep|abort|termination|quasistationary|goal' n2_des.log | tail -n 35`, `tail -n 65 n2_des.log` 출력 확보. 3.6V 목표 대비 2.070V 마지막 출력, 사용자 조기 종료 확인. n6 중단 금지.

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
- **Do not rewrite V2 SRH values solely due previous incorrect 0.05ns diagnosis**. First inspect active `Recombination(SRH Radiative Auger)` and verify τmax=100ns in S0 on T-2022.03. Obtain mesh and physics logs, 0V contacts/ionization/PE_Charge, currentplot field availability; verify MaterialInterface syntax when absent. Make postprocessing report separate QW IQE, recombination current fraction, electron/hole trap terms, leakage and contact current conservation. Use J=1A/cm2 only heuristic not strict gate. No original CAL/POL50 modifications.

## 2026-10-13 — 이택규 Claude Baseline V2 ZIP static audit (OBSERVED code / PROPOSED run / UNRESOLVED physics)
- Do **not** copy V2 over existing baseline. Decide and document fixed τ=100ns vs explicitly doping-dependent Scharfetter before running. If fixed 100ns intended, parameter model must be revised in a separate new candidate; ensure correct T-2022.03 effective values. Preserve 1.0 polarization control, 0.5 hypothesis. First run SDE region/mesh smoke and SDevice 0V–0.2V with postprocessed PP/par/log, then 3.6V QS only if S0 passes. Verify contact sign/units, 2D AreaFactor, carrier density, effective polarization, field and band edges, trap/whole-domain recombination field semantics, anode/cathode current/continuity & leakage. Use matched J for trap IQE split. No verified V2 simulation results yet.

## 2026-10-13 — 이택규 CAL 1.2.0 별도 4.207V 로그 검증 (OBSERVED / UNRESOLVED)
- 사용자 제공 실제 학교 서버 read-only 출력 `tail -n 20 ../CMP_BASELINE_1.2.0_CAL/n2_des.log`. CAL 1.2.0 마지막 표시된 완료 단계 anode Voltage `4.207E+00 V`, anode electron current `2.330E-17`, hole current `6.423E-14`, total current `6.429E-14` (raw solver output; 단위 정규화 미확정). 다음 계산 시도 `Computing BE-step from 0.841422 s to 0.841424 s (Stepsize 1.6305e-06 s)`; 뉴턴 반복 2 `|Rhs| = 1.39e-03`으로 threshold 1e-03 미달, 해당 단계의 성공/실패 아직 미확인. 직전 완료 단계 wallclock 8.03 s.
- 앞서 `/proc` cwd 실제 출력: PID 88354 -> `CMP_BASELINE_1.2.0_CAL`; PID 94012 -> `CMP_BASELINE_1.4.0_POL50`. POL50 이전 시도 시작 시각 0.572527s, ≈2.863V, stepsize 6.7501e-06 s, 반복 RHS 1.17e-03. 두 프로젝트 모두 매우 작은 adaptive step에서 느리게 진행함. 로그의 마지막 iteration 종료 여부만으로 job 실패/성공 판단 불가; 실제 CAL/POL50 log mtime 및 accepted step 후속 확인 필요.
- CAL 1.2.0 최근 완료 4.207V와 POL50 2.863V의 raw current를 공정한 민감도 비교로 취급하지 않음. 원래 CAL 1.2.0이 목표 5V인지, 현재 데이터를 보존하고 중단 가능한지 재확인 필요. 이미 독립 CAL4V 4V 결과는 GitHub에 user-reported 존재, 따라서 우선 목표는 POL50 동일 조건 4V 비교이지만 CPU 경합과 CAL 중단의 적절성은 UNRESOLVED.
- NEXT READ ONLY: `ps -p 88354,94012 -o pid,etime,time,pcpu,pmem,nlwp,stat,args` 와 `nproc` 출력으로 활성 프로세스의 자원 상태 파악; 필요시 `stat`와 `tail`로 각 로그의 실시간 시간 증가 검토. 원본 job의 무단 kill/restart 금지. 코드 수정 없음.

## 2026-10-13 — 이택규 CAL/POL50 active SDevice PID provenance confirmed (OBSERVED)
- 사용자 제공 live school server command `ls -l /proc/88354/cwd /proc/94012/cwd` 실제 결과: PID `88354` -> `/user/semi/semi437/tmp/myproject/CMP_BASELINE_1.2.0_CAL`; PID `94012` -> `/user/semi/semi437/tmp/myproject/CMP_BASELINE_1.4.0_POL50`. 앞선 `ps -fu semi437`는 두 프로세스가 각각 Oct10, Oct12 시작, 각각 `sdevice --max_threads 4 pp2_des.cmd`라고 표시했다. 이 PID 매핑은 직접 관찰된 사실이며 PID 88354는 CAL4V가 아니라 **1.2.0_CAL** 임을 유의.
- 최신 POL50 로그 발췌 t≈0.572527s (5V/s 기준 V≈2.862635V) 및 작은 Stepsize(~6.75e-06s), 반복 RHS 1.17e-03>1e-03은 이전 별도 기록. POL50 4V 완료는 미확인. 두 SDevice 프로세스의 동시 실행이 CPU/메모리 성능에 미치는 효과는 **미검증 가설**, 느린 원인을 확정하지 않는다.
- 다음 READ ONLY: 확인된 각 프로젝트의 log accepted time 변화와 `ps -p 88354,94012 -o pid,etime,pcpu,pmem,nlwp,stat,args`, `nproc` 등으로 현재 진행/자원 여부 점검. 기존 CAL이나 POL50 어느 프로세스도 임의 중단·재실행하지 않고 담당자 판단 후 조치. 소스 변경 없음.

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

## 2026-10-12 — JuSubin confirms exact half contacts
Read-only SDE: yL=0.500um; yDL=0.505um; yC=2.500um (W_mesa=4um, W_domain=5um, W_damage=0.005um). Top anode DmgL 0.005um + Clean 1.995um = 2um; bottom cathode spans numerical base 0..2.5um. Conditional using default 1um depth: n2 5V J=7.24008e-4 A/cm2 and n4 5V J=3.52506e-4 A/cm2. Verify current unit/effective AreaFactor against installed T-2022.03 before declaring J validated. No TCAD changes. Next check physical normalization and injection/SRH; preserve prior runs.

## 2026-10-12 — JuSubin 5V_TEST SDE top/bottom electrode selection read-only (OBSERVED)
- Worker 주수빈, AI ChatGPT. Real server stdout `sed -n '415,495p' pp1_dvs.cmd`, unchanged source.
- SDE `sdegeo:define-contact-set` names "anode"/"cathode". Top p-contact `sdegeo:set-contact` assigns TWO distinct edges by `find-edge-id(position x0 ((yL+yDL)/2) 0)` and `find-edge-id(position x0 ((yDL+yC)/2) 0)` to anode, covering DmgL and Clean pieces of top half-mesa edge (provided edge geometry actually spans respective y ranges).
- Bottom n-contact assigns ONE edge at `position xb (yC/2) 0` to cathode; source comment explicitly says half-domain numerical n-GaN base spans y=0...yC. `y=yC` is artificial mirror-symmetry boundary, NOT etched sidewall.
- From previous observed W_mesa=4.0um and W_domain=5.0um for left-half symmetric model, predicted upper physical mesa span 2.0um and numerical bottom base 2.5um IF variable definitions satisfy yL=0.5, yC=2.5um; numerical values of yL,yDL,yC,x0,xb and exact edge lengths still to be read directly. Do not use bottom numerical-contact width as LED emission area.
- Previous `AreaFactor` literal text check had no matches in pp2_des.cmd, pp4_des.cmd, FASTC1_pp6_des.par, n2/n4 logs; still NO independently established effective 2D raw-current unit/default or verified physical current density. Prior conditional J n2 ~7.24008e-4 A/cm2 and n4 ~3.52506e-4 at 5V require unit and width verification.
- NEXT READ ONLY inspect `pp1_dvs.cmd` numeric definitions `yL,yDL,yC,x0,xb,W_mesa,W_domain` with grep and ensure SDE actual edge spans; no TCAD code/run/result edits.

## 2026-10-12 — 이택규 CAL4V polarization 50% one-variable experiment (DECISION / PROPOSED; not yet run)
- User explicitly chooses an immediate isolated sensitivity test: clone current completed CAL4V, change ONLY effective polarization-charge activation 1.0 to 0.5 (after verifying the actual active Sentaurus T-2022.03 syntax/parameter scope). No assumption this is experimentally calibrated.
- Verify actual server parent input, pp2_des.cmd/.par, Physics scope, interface polarization charge and absence of independent overriding FixedCharge; clone and preserve parent TDR/log/mesh/results. Nominal Goal 4V, FinalTime 0.8s, 5V/s transient, contacts, geometry, doping, NtSide=0, SRH lifetime, traps, all other physics, material parameters, mesh, solver held fixed.
- Candidate name CMP_BASELINE_1.4.0_POL50, subject to server name collision and version policy check (physics change needs MINOR not PATCH). SWB native filenames unchanged; check original model actually applies activation 1 and where.
- Claude may prepare/run isolated clone after preprocessed one-factor diff and quick syntax smoke. No second factor or additional bias hold. Compare parent/new exact bias/time, anode/cathode currents, EBL/QW SRH+Radiative, e/h QF/density, actual PE_Charge distribution, geometry and unit consistency. Improvement proves sensitivity only, not polarization as sole cause.
- No school server execution or code edit by ChatGPT. JuSubin 5V_TEST unchanged; Claude/user must report actual simulation outcome and GitHub sync according to protocol. Prior CAL4V 99.77% EBL SRH user-reported, cause UNRESOLVED.

## 2026-10-12 — JuSubin 5V_TEST SDE Half-Mesa geometry read-only check (OBSERVED; J DERIVED CONDITIONALLY)
- Worker 주수빈. Screenshot of read-only `grep -niE 'mesa|half|domain|contact|electrode|cylindrical' pp1_dvs.cmd | head -n 80` in JUSUBIN_FAST_HALF_5V_TEST.
- SDE comments explicitly: simulate only LEFT HALF of mirror-symmetric full device; physical mesa width=4.0 um, simulated mesa width=2.0 um, 4um representative (not actual JBD mesa). Define W_mesa=4.000, W_domain=5.000; full left edge=(W_domain-W_mesa)/2, centerline=W_domain/2. No DmgR; half top contact DmgL+Clean. Numerical/contact extension domain is not automatically physical mesa width.
- Previously no textual `AreaFactor` found in pp2_des.cmd, pp4_des.cmd, FASTC1_pp6_des.par, n2_des.log, n4_des.log. IF raw 2D anode TotalCurrent is A per um depth with effective AreaFactor=1, and half-mesa lateral 2um width is appropriate, conditional J=I_2D/(2um)*1e8: n2 5V 7.24008230397915e-4 A/cm2, n4 5V 3.52505557243174e-4 A/cm2. These are CONDITIONAL derived values, not confirmed J; exact top-contact extent, actual effective 2D output convention, AreaFactor default, and transient steady-state must be checked before publication-grade current-density assertion.
- Next read-only `sed -n '65,85p;125,150p;410,455p;460,495p' pp1_dvs.cmd` for numeric y bounds and electrode geometry/contact spans (server actual file); no edits/reruns or modification to baseline.

## 2026-10-12 — JuSubin 5V_TEST AreaFactor text audit (OBSERVED)
- User provided actual terminal screenshot running `grep -ni 'AreaFactor' pp2_des.cmd pp4_des.cmd FASTC1_pp6_des.par n2_des.log n4_des.log | head -n 60` from JUSUBIN_FAST_HALF_5V_TEST. No matches printed, prompt returned. This confirms NO explicitly named `AreaFactor` text in these five files; it DOES NOT prove the effective 2D current unit, default scaling, or correct contact/device-area normalization. No error was reported.
- Prior n2 5V raw terminal TotalCurrent=1.44801646079583e-11, n4 5V=7.05011114486348e-12 (different injection). Physical J (A/cm²) remains UNRESOLVED pending mesh 2D planar geometry/active contact width, and Sentaurus T-2022.03 default 2D normalization verification. `COMMON_BASELINE.md` describes representative 4um mesa, 5um numerical domain, Cartesian 2D and no cylindrical symmetry; avoid equating pixel pitch, mesa area and model domain.
- Next read-only inspect n2 active SDevice File/Electrode/Math block and actual SDE dimensions/contact widths; do not assign an unverified current density. No TCAD source or simulation changed.

## 2026-10-12 — 이택규 CAL4V time-critical validation strategy (PROPOSED, not executed)
- Worker: 이택규. Decision-support review: sequential read-only diagnosis alone is too slow for deadline; propose parallel, versioned short *one-factor* physics sensitivity tests, with intact baseline and preserved parent outputs. These are diagnostic experiments, not baseline adoption.
- Preferred controlled variants after checking active material parameters and source lineage: (0) unchanged CAL4V 4V ramp then bias-hold to check temporal stability, (A) EBL AlGaN SRH lifetime only increased by 10x as an explicitly arbitrary sensitivity test, (B) polarization activation 1.0 vs 0.5 as a literature-motivated sensitivity, not a calibrated model. Separate NLM line/mass/syntax review and smoke test only after valid definition. Clone project and compare same bias/time/ramp/geometry/mesh/ROI; if resource/lifetime constraints run reference+EBL sensitivity first, polarization later. Save outputs QW Rad/SRH, EBL SRH, anode/cathode conduction/total, QF, densities, terminal charge, signs, and spatial currents. Do not use current increase alone as acceptance or claim the whole current residual is charging.
- Evidence: Claude user-reported whole domain 4V CAL4V EBL accounts for 99.767% of SRH, cause unproven; scientific examples show EBL/polarization influence injection (Physica E 77 2016 DOI 10.1016/j.physe.2015.10.036; JJAP 51 09MK03 DOI 10.1143/JJAP.51.09MK03). NLM V2 still held, missing mass/mesh concerns.
- No TCAD code or server run performed or authorized as completed by ChatGPT; plan PROPOSED. Need confirm compute licensing/simultaneous jobs and possible restart checkpoint provenance before initiating.

## 2026-10-12 — 주수빈 5V_TEST n2 matched-current-nearest PLT current decomposition (OBSERVED)
- Worker 주수빈. Terminal read-only parser output nearest recorded `n2_des.plt` point to n4 5V raw TotalCurrent target=7.05011114486348e-12: time=0.984673772998644s; anode OuterVoltage=4.92336886499322V; raw anode TotalCurrent=7.14463993632474e-12; DisplacementCurrent=3.0437121600456e-18; eCurrent=1.01944917915676e-13; hCurrent=7.0426919746969e-12.
- Target-current deviation of this DISCRETE point = +1.34081278% (n2 vs n4); not exactly matched. Displacement/Total at selected n2 bias = 0.0000426013%, confirming negligible final comparison-point capacitive component. n4 actual 5V final Displacement=3.38231191699972e-18, Total=7.05011114486348e-12, fraction=0.0000479753%.
- Previously two-point PLT interpolation gave n2 bias ~4.921801256V for exact n4 raw current and n4-minus-n2 +78.198744mV, but NO spatial TDR at that bias; 5V Radiative/SRH/Auger 4QW ratios cannot be interpreted as matched-current IQE. Neither negligible displacement nor electrode e/h fractions proves steady state or QW injection.
- NEXT: read-only audit effective AreaFactor/2D current normalization in n2/n4 preprocessed SDevice decks and output logs (e.g. grep AreaFactor), before physical current density comparison. No solver rerun, model, mesh or result edits.

## 2026-10-12 JuSubin matched-current voltage from 5V_TEST transient PLT
OBSERVED n2 data: V=4.91836886499322 I=6.84313365428304e-12, and V=4.92336886499322 I=7.14463993632474e-12. Target n4 final 5V raw I=7.05011114486348e-12. LINEAR INTERPOLATION gives n2 V=4.921801256006416, n4 needs 78.198744 mV more for same raw TotalCurrent on 5 V/s Transient. Not a DC steady-state resistance or equal-J MQW comparison. No TDR at n2 4.9218V, no corresponding ROI recombination measured. Next read-only current components/displacement near n2 target, 2D AreaFactor and saved snapshot needs. No solver files modified.

## 2026-10-12 — 이택규 CAL4V 전영역 EBL SRH 결과 (USER-REPORTED, DERIVED)
Claude 보고 수치: SRH 총 12294.2, EBL 12265.6, QW 5.134 [s^-1 um^-1]. EBL은 SRH의 99.7674%. q(R_SRH+R_rad+R_Auger)=1.96975e-15 A/um은 단자 total 3.498e-14의 5.6311%. **나머지 94.37%가 charging이라는 결론은 미확정**: 재결합 적분은 총 DC 단자 전류와 동일하지 않음. 사용자 제공 Claude 요약에 근거, 학교 raw TDR/PLT는 이 AI가 확인하지 못함. 다음: AlGaN SRH lifetime 파라미터·중앙 clean EBL/QW1 cutline e/hDensity/e/hCurrentDensity/QuasiFermi/Potential/SRH/PE_Charge 검증. 기존 소자 및 주수빈 5V_TEST 변경 없음.

## 2026-10-12 — JuSubin 5V_TEST project-wide TDR/SAV inventory (OBSERVED)
- Worker 주수빈; actual terminal screenshot command `find . -type f \( -name '*.tdr' -o -name '*.sav' \) | sort | head -n 100` from JUSUBIN_FAST_HALF_5V_TEST; only 10 matching entries displayed.
- TDR: n1_bnd.tdr, n1_msh.tdr, n2_des.tdr, n4_des.tdr. No intermediate-bias spatial TDR in this project inventory. n2/n4 final datasets previously verified as 5V.
- SAV: n2_5V_ckpt_circuit_des.sav, n2_5V_ckpt_des.sav, n2_smoke_ckpt_0p3V_circuit_des.sav, n2_smoke_ckpt_0p3V_des.sav, n4_5V_ckpt_circuit_des.sav, n4_5V_ckpt_des.sav. Saved-state files are NOT automatically visualization-ready intermediate spatial snapshots. Do NOT assume '0p3V' filename proves an actual 0.3V solve: prior QS trace only accepted around 0.019304636V before failure; provenance of these specific SAV files should be separately audited.
- Result boundary: already established n2 and n4 5V 4QW 3-channel recombination fractions stay OBSERVED; true matched-terminal-current spatial 3-channel comparison cannot be produced immediately from existing 5V TDR alone.
- Next: read-only parse 1023-point n2/n4 PLT I-V traces to locate overlapping current bias targets and assess stationarity/displacement; separate any future need for saved spatial TDR from existing checkpoint and request approval before additional simulation. No source/model/result edits.

## 2026-10-12 — JuSubin checks root-level 5V_TEST TDR snapshots (OBSERVED)
- Worker: 주수빈; actual SSH screenshot of `find . -maxdepth 1 -type f -name '*.tdr' | sort` inside JUSUBIN_FAST_HALF_5V_TEST lists only `./n1_bnd.tdr`, `./n1_msh.tdr`, `./n2_des.tdr`, `./n4_des.tdr`.
- Only root-level files were checked; presence or absence of intermediate-voltage spatial TDR in subdirectories is NOT established. n2_des/n4_des are previously verified final 5V SDevice TDR outputs, not demonstrated matched-current spatial snapshots.
- NEXT read-only recursively list project TDR and SAV snapshot files before deciding whether identical injected-current 4QW spatial recombination comparison can be done without new runs; then extract matching-current voltage from n2/n4 PLT. Preserve device files and runs.

## 2026-10-12 — 이택규 CAL4V Claude 19:30 재판단 전달 / ChatGPT 독립 검토 (USER-REPORTED / DERIVED / UNRESOLVED)
- SOURCE: 이택규가 Claude 작성 `CAL4V_LOWJ_LOWIQE_DIAGNOSIS.md` 텍스트를 현재 채팅에 제출. 이는 **Claude 보고서의 내용**이지 ChatGPT가 Sentaurus 학교 서버나 T-2022.03 원본 문서를 직접 검증한 결과가 아님. 기존 CAL4V 코드/실행 변경 없음.
- Reported CAL4V 4V: anode TotalCurrent=3.498e-14 A/um; QW integrals Rad=6.29e-4, SRH=5.13, Auger=2.13e-4 s^-1 um^-1. From these values, q*(Rad+SRH+Auger)=8.221e-19 A/um and ratio to anode total=2.350e-5 (0.002350%). This **does not itself prove** 98% charging current or hole-only starvation: QW-outside recombination, other leakage paths, transient charge and sign/normalization must be checked.
- Claude RETRACTED claims that 4V current is 98% charging, MQW QF jumps add up to 2V loss, or EBL band bending proves 1V electrostatic loss. Claude reported parent 5V displacement=3.29e-18 against total=1.448e-11 (different run/bias); cannot infer 4V CAL4V charging fraction from 5V parent electrode component. Earlier 4V I(V) plateau and tau-insensitive anode current are suggestive, not direct transient charging measurement.
- Claude also reported flat hQuasiFermi through EBL on user SVisual cutline, reducing evidential support for EBL as dominant **hole electrochemical potential drop**. QW1 radiative concentration alone cannot establish which carrier is limiting; inspect n, p, e/h current and QF across verified coordinates.
- Claude reported T-2022.03 UG text inspection: NonLocal keywords exist but proposed V2 has potential wrong mesh-side coverage and missing tunneling mass mt. Exact manual excerpts were not independently made accessible to this ChatGPT; no V2 deployment. Model choice (NLM/polarization/composition variation) UNRESOLVED, baseline protected.
- Important verification boundary: SDevice `anode Charge` is **electrode charge plus associated doping-well space charge**, not necessarily the device-wide stored-charge integral (O-2018.06 UG, Electrode Charge Calculation). Thus d(anode Charge)/dt / anode TotalCurrent near one is a diagnostic only, NOT a sufficient standalone confirmation that 90-100% of current is junction charging; require terminal signs/conservation, time/bias dependence and charge scope. 4V conduction-vs-charging remains unresolved.
- NEXT (READ-ONLY): inspect CAL4V `n2_des.plt` actual datasets and synchronized `anode/cathode Charge, TotalCurrent, DisplacementCurrent, eCurrent/hCurrent, time, bias`; estimate finite differences with units/signs and no sharp arbitrary thresholds. Then export verified central clean-region TDR cutline e/hQF, density, current, Ec/Ev, Potential, polarization fields; resolve actual NLM coverage/manual before any user-approved small-scale smoke. JuSubin 5V_TEST untouched.

## 2026-10-12 — Next for JuSubin 5V_TEST: n4 anode decomposition
- Read-only n2_des.plt parser succeeded (1023 records, 5V 1s): TotalCurrent 1.44801646079583e-11, DisplacementCurrent 3.29132361382365e-18; eCurrent 2.78143237811134e-13; hCurrent 1.42020180788235e-11. Displacement share ~0.00002273%. No DC/equal-J proof yet.
- NEXT run same read-only parser on n4_des.plt, compare terminal component shares, then inspect full I-V to locate equal current and existing bias-resolved TDR. No new long run or source edits.

## 2026-10-12 — JuSubin confirms n2 PLT DF-ISE text Data structure (OBSERVED)
- User screenshot shows `sed -n '1,28p' n2_des.plt` in 5V_TEST: `DF-ISE text`, `Info { version=1.0, type=xyplot, datasets=[time, electrode voltages and eCurrent/hCurrent/DisplacementCurrent/TotalCurrent/charge], functions=[...] }`, followed by `Data {` numeric entries wrapped over multiple lines. This is format inspection, not yet physical current extraction.
- Next read-only parse the data numeric stream as dataset ordered records; validate count and last voltage/time, then compare both n2 and n4 anode current decomposition. Avoid misreading line-wrapped numeric values as independent records; no rerun/code edit.

## 2026-10-12 — JuSubin 5V_TEST next: read-only PLT current decomposition
- `n2_des.plt` and `n4_des.plt` both contain anode/cathode OuterVoltage, eCurrent, hCurrent, DisplacementCurrent, TotalCurrent, Charge and time fields (OBSERVED in dataset declarations). 5V three-channel QW recombination integration already complete, but equal-current comparison and 2D normalization unresolved.
- Next inspect .plt Data section structure then reliably extract currents vs bias, especially displacement contribution; do not assume terminal TotalCurrent is pure conductive injection in Transient. Preserve previous runs.

## 2026-10-12 — JuSubin 5V_TEST n2/n4 eight-QW three-channel recombination comparison (OBSERVED)
- Worker 주수빈. Evidence: Sentaurus Visual Field Integration pasted outputs for RadiativeRecombination, srhRecombination, AugerRecombination on 8 distinct 2D regions Clean_QW1..4 + DmgL_QW1..4 (avoid '+' interface labels). Total Domain 0.02400002 um² for each node, units for all integrals s^-1 um^-1.
- n2 NtSide0: Radiative 40072.82; SRH 36562940; Auger 1599.707; 3-channel total 36604612.527; Radiative fraction 0.10947478264%; SRH share 99.88615498397%; Auger share 0.00437023339%.
- n4 NtSide1e18: Radiative 7056.261; SRH 14411700; Auger 265.2578; 3-channel total 14419021.5188; Radiative fraction 0.04893716949%; SRH share 99.94922319250%; Auger share 0.00183963801%. n4 Auger detailed Clean region sum (display rounded)=264.6098086; DmgL region sum=0.6480449636; rounded sum 265.25785356 (within display rounding of stated total).
- n4 relative to n2 at nominal 5V: Radiative -82.3914%; SRH -60.5839%; Auger -83.4184%; radiative fraction relative decrease 55.2982% (absolute -0.0605376 percentage points).
- Grouped 3-channel radiative shares from region-rounded sums: n2 Clean ~0.10984%, DmgL ~0.05195%; n4 Clean ~0.04909%, DmgL ~0.02484%. Regional fractions represent spatially integrated model channel ratios only.
- CRITICAL INTERPRETATION: these are 4QW modeled 3-channel recombination fractions, NOT measured EQE or independently validated whole-device IQE. n2 raw 5V current=1.4480164608e-11 vs n4=7.050e-12 (different injection), so fixed-voltage difference is not matched-current trap causal proof. TCAD 2D current AreaFactor, time-dependent/displacement contribution, QW hole injection and physical calibration still require validation. Node2 explicit 12 DmgL sidewall traps Conc=0 while global SRH is active. Dominant SRH is an observation, its microscopic cause is not established.
- NEXT: review n2/n4 electrode TotalCurrent vs DisplacementCurrent and normalized J from saved .plt; examine whether equal-current comparison is possible with existing saved intermediate 2D TDRs, else mark additional snapshot requirements before any new run. Do not modify baseline/code or rerun until plan approved.

## 2026-10-12 — JuSubin 5V_TEST n2 8-QW Auger integrated; 3-channel rad fraction established (OBSERVED)
- Worker: 주수빈; evidence: pasted SVisual Field Integration results `n2_des` / `AugerRecombination` for 8 separate 2D QW areas (Clean_QW1..4, DmgL_QW1..4), excluding '+' boundary entries.
- Auger total = 1.599707e+03 s^-1 um^-1; total domain = 2.400002e-02 um^2. Clean integrals [252.5448,1.736316,12.65704,1327.983] subtotal 1594.921156; DmgL integrals [2.309115,0.003800247,0.05774334,2.414354] subtotal 4.785012587. Rounded constituent sum=1599.706168587 vs display total 1599.707 (rounding).
- From same n2 8-region ROI: Rrad=40072.82, SRH=36562940, Auger=1599.707 s^-1 um^-1. Three-channel normalized shares: Rad=0.10947478264%, SRH=99.88615498397%, Auger=0.00437023339%. The bulk SRH channel dominates; Auger is not observed as the main efficiency-limiting recombination channel at this specific modeled bias.
- These are model internal QW 3-channel integration shares, NOT experimentally calibrated EQE or definitive whole-device IQE. Need check recombination sign conventions/current normalization, equal-current normalization, QW hole injection/physics and baseline validation.
- Next: obtain n4_des AugerRecombination integration over identical 8 2D QW regions; calculate both nodes' 3-channel shares, distinguish fixed-5V and equal-current comparisons. No model/source/run changes.

## 2026-10-12 — Read-only displacement and cutline validations before MQW nonlocal trial (OBSERVED user report / CRITICAL REVIEW / PROPOSED)
- 2026-10-12 18:23+ KST 이택규 supplied second Claude proposed CAL4V patch: SVisual center(? y=2.0um) x=0.10..0.30um QW band cutline shows sharp ~0.35-0.5eV jumps in electron/hole quasi Fermi across QW/Barrier interfaces, EBL bent Ev ~-4.0 to -5.05 and Ec~-0.3 to -1.55. Values are USER-REPORTED from SVisual, no raw screenshot/point data independently read; lateral y=2.0 may be edge depending half-device coordinate, so actual region/cutline must be checked. Critical physics review: across QWs BOTH eQF and hQF rise in same direction, so local F_n-F_p approximate QW1~1.95,QW2~1.90,QW3~1.75,QW4~1.45 eV; these splits are not voltage loss from 4V. QF jumps permitted at Thermionic heterojunction boundary, thus not proof of absent tunneling. EBL ~1eV band edge slope not equivalent direct electrostatic voltage drop without Potential/offset extraction. Capacitive equivalent thickness ~24nm near EBL26nm is NOT proof of voltage localization. Existing n2_des.plt true transient DisplacementCurrent not yet extracted; do not treat total as conduction nor 98% claim as verified. Important corrected external literature finding after reading primary full 11-page PDF: Rahman, Jamal-Eddine, Xia, Awwad, Armitage, Rajan, J Appl Phys 132:235702 (2022) DOI 10.1063/5.0125684 / arXiv 2211.05704 explicitly uses thermionic emission (TE), field emission (FE), and non-local quantum barrier tunneling (QB tunnel) across QWs/QBs in SILVACO TCAD (p3 lines 102-114); Fig3c p5 says including FE and QB transport improved forward-voltage trends; BUT even all relevant transport models uniform-well simulation overestimated turn-on, and actual key improvement was composition fluctuation low/high In lateral current path. Thus strong support to TEST a QB tunneling sensitivity as model physics, NOT proof Sentaurus T2022 source syntax or that QB tunneling alone fixes homogeneous CAL4V blue 4QWs. Older SDevice guide O-2018.06/H-2013.03 independently checked on web: global Math NonLocal named mesh supports reference MaterialInterface/RegionInterface/Electrode with Length/Permeation/Direction/MaxAngle; global Physics eBarrierTunneling meshname,hBarrierTunneling meshname; Plot eBarrierTunneling/hBarrierTunneling valid field rates (per cm3/s) with mesh dependence. The EXACT required T-2022.03 UG text reference/tcad_ug_text/sdevice_ug.txt is NOT present in connected CMP GitHub or available directly, so ALL EXACT VERSION SYNTAX compatibility explicitly unverified; user-reported T2022 line ranges 43563 etc cannot be independently crosschecked. Do not claim syntax has been verified T2022. New proposed NonLocal Math(MaterialInterface=InGaN/GaN Length=5e-7 cm Permeation=5e-7 cm Direction=(1 0 0) MaxAngle=5 degrees) may target material interfaces regardless clean/Dmg lateral branch if actual material identities appropriate; actual count 4 QW*2 vertical interfaces =8 vertical planes, each split into clean/damaged lateral segments. Count/lines require simulator log, not assumed. Direction x normal is conceptually consistent if actual mesh x growth (user-reported) but MaxAngle5 can suppress tilted paths. Length/Permeation 5nm are geometrical nonlocal mesh limits NOT necessarily physically calibrated spike thickness or tunnel through 22nm GaN quantum barriers; actual lines need inspect, potential risk double-count or unintended paths. Since QB22nm, 5nm likely insufficient as full interwell bridge, may still sample narrow interface spikes. e/h tunneling can increase compute time, user approval needed, no Run or code changed. Do not accept 'Goal3.5V total I>=1e-12A/um' as scientifically grounded pass/fail; if ramp same5V/s charging current may remain, total is not DC conduction; compare matched bias/current true conduction after ramp-hold/stationarity, QF discontinuity and QW n/p and recombination, inspect tunneling rates integrated/mesh dependence. Sequence: existing CAL4V PLT displacement current, QW band/charge/current cutlines in non-damaged central region; verify effective 2022.03 manual actual excerpts and NonLocal generated lines, THEN separate minimal test (1D-like 2D column not representative of sidewalls; prior QS failed); only after successful physics-sensitive trial consider versioned 2D half study and compare with saved untouched CAL4V. Polarization 50% literature-assumed sensitivity (Lu 2021 DOI 10.1186/s11671-021-03557-4; Yin 2024 DOI 10.1007/s12200-024-00111-9), not calibrated or a substitute for QB. No changes to JuSubin 5V_TEST and no scripts run. Scientific decision status: QB NLM is PROPOSED for independent test after proof of transport restriction, not baseline adopted. Main blocker physical low-J Gate0 remains.

## 2026-10-12 — JuSubin 5V_TEST n4 8-QW SRH integrated; 2-channel comparison (OBSERVED)
- Worker: 주수빈. User-provided Sentaurus Visual Field Integration exact result: dataset n4_des, field srhRecombination, 8 separate 2D QW regions Clean_QW1..4 and DmgL_QW1..4. Total Integral=1.441170e+07 s^-1 um^-1, Total Domain=2.400002e-02 um^2.
- n4 Clean_QW1=7.535253e4, QW2=2.335633e4, QW3=2.936031e5, QW4=1.392685e7; subtotal of region-rounded values=14,319,161.96. n4 DmgL_QW1=3.279025e2, QW2=8.810076e1, QW3=7.204654e2, QW4=9.139782e4; subtotal=92,534.28866. Rounded-entry sum=14,411,696.24866 vs displayed SVisual total=14,411,700, normal decimal rounding difference.
- Previously observed same 8-region n2 SRH total=3.656294e+07; n2/n4 Radiative totals=4.007282e4/7.056261e3 s^-1 um^-1. At nominal 5V, n4 SRH total lower by 60.5839%, while Radiative lower by 82.3914%.
- Two-channel Rad/(Rad+SRH) is n2 0.1094796%, n4 0.0489381% (n4 ~55.30% relatively lower). This is NOT final IQE; Auger integration incomplete, both 5V terminal currents differ and current-density normalization/physics remain unresolved. SRH falling with trap ON does not prove nonradiative trap effect absent: injection levels differ.
- NEXT: On n2 and n4 SVisual integrate AugerRecombination for same eight 2D QW regions, inspect signs, then calculate 3-channel radiative share; matched-current comparison separately. No solver rerun or TCAD code/mesh change.

## 2026-10-12 — Next for JuSubin 5V_TEST n2/n4 radiative fractions
- n2 eight-QW SRH integration done: 3.656294e7 s^-1 um^-1, Radiative=4.007282e4; Rad/(Rad+SRH)=0.10947957% is preliminary TWO-CHANNEL fraction, not IQE.
- NEXT: In SVisual integrate `srhRecombination` for n4_des using exact same Clean_QW1..4 + DmgL_QW1..4 eight 2D ROI; then integrate `AugerRecombination` for n2 and n4 before calculating final radiative fraction. Keep equal-5V and equal-current comparisons distinct and preserve existing files.

## 2026-10-12 — Prioritize PLT displacement-current measurement (REVIEW)
- 2026-10-12 18:23 KST, worker 이택규 shared Claude independent CAL4V low-J diagnosis for critical review. This is REVIEW, NOT actual new simulation evidence. 1. CAL4V 4V Transient ramp 5V/s, terminal total=3.498e-14 A/um. Claude says 98% displacement and conduction 0.7e-15 A/um. Actual charging fraction UNVERIFIED: plateau alone cannot decompose; inspect n2_des.plt anode DisplacementCurrent and TotalCurrent data at 4V. Current-density conversion remains conditional on 2D normalization. Output eCurrent~5.27e-20, hCurrent~3.498e-14, total~3.498e-14 should be identified carefully before claims. 2. With all current assumed capacitive, C'=I/(5V/s)=6.996e-15 F/um. eps_r 9.5 and 2um x1um assumed footprint give equivalent t~24.0nm near EBL 26nm; arithmetic correct but distributed capacitance cannot localize EBL voltage drop. Need actual Ec/Ev/Potential profile. 3. From Rrad/SRH ≈ B tau (n+p) with B=2e-10 cm3/s and tau=100ns, n+p≈6.12e12 cm-3 conditional on ideal Bnp, equal lifetimes, negligible SRH n1/p1, uniform carrier density; integrated 8-QW values and doping-dependent lifetime invalidate direct inference. Not proof of low hole density. 4. EBL hole barrier/polarization is scientifically plausible from published studies but causal ranking remains PROPOSED; alternative current normalization, contact injection, active hole doping, band offsets, distributed carrier density, missing calibrated transport physics remain. 5. Literature verified: Lu et al 2021 Nanoscale Research Letters 16:99 DOI 10.1186/s11671-021-03557-4 explicitly uses 50% polarization and 100ns SRH; Yin et al 2024 Frontiers of Optoelectronics 17:8 DOI 10.1007/s12200-024-00111-9 explicitly uses 50% polarization, 100ns and SRV=1e4 in different MIS microLED; Baek et al 2023 Nat Commun 14:1386 DOI 10.1038/s41467-023-36773-w is low-current QB/EBL engineering (not source for 50% polarization); Rahman et al 2022 JAP 132:235702 DOI 10.1063/5.0125684 explains composition fluctuations / limits 1D fixed-polarization models, not proof a specific Nonlocal tunneling keyword is mandatory. 6. Do not copy global eBarrierTunneling+hBarrierTunneling with NonLocal Barrier(Region=Clean_EBL Region=DmgL_EBL) Length=4e-6 into current model. Sentaurus documentation states Barrier(...) mesh configuration primarily for direct insulator barriers; AlGaN EBL is semiconductor, actual valid T2022.03 geometry and tunneling masses/method unknown. Turning polarization off only at AlGaN/GaN interfaces does NOT remove InGaN/GaN MQW QCSE. Polarization 0% and 50% allowed only as clear diagnostic/sensitivity hypothetical with original 100% controlled, no arbitrary recalibration. Next: inspect existing n2_des.plt dataset list for DisplacementCurrent/TotalCurrent and 4V values, then SVisual existing n2_4V_final_des.tdr vertical center cutline Ec/Ev, quasi Fermi, n/p, PiezoCharge and current density; ONLY then consider independently versioned 1D controlled stack or 2D half run. 1D loses mesa/sidewall and QS may not converge; no promise faster. Maintain JuSubin 5V_TEST split ownership. No simulation/TCAD source changed.

## 2026-10-12 — JuSubin next: 5V_TEST 8-QW SRH and Auger integrals (OBSERVED / NEXT)
- Radiative integration complete: n2 NtSide0 total 40072.82 vs n4 NtSide1e18 total 7056.261 s^-1 um^-1 (−82.3914%) at nominal 5V. Electrical current differs (-51.31%) and IQE has not been calculated.
- In SVisual integrate `SRHRecombination` and `AugerRecombination` for exactly eight separate Clean_QW1..4 and DmgL_QW1..4 2D regions, on each n2 and n4. If named fields differ, inspect actual Scalars. Do not select '+' boundary entries. Preserve full value/sign/units.
- Calculate Rrad/(Rrad+RSRH+RAuger) only once all channels and sign conventions checked. Compare matching injection current separately. No new run or source edit.

## 2026-10-12 — After CAL4V traps OFF, prioritize current normalization and bulk/QW physics (OBSERVED)
- 2026-10-12 이택규 read-only live CAL4V pp2_des.cmd grep confirms twelve explicit `Traps` blocks at 141/161/181/201/221/241/261/281/301/321/341/361, all corresponding `Conc=0` lines 145/165/185/205/225/245/265/285/305/325/345/365. Therefore 4V completed CAL4V n2 is **explicit NtSide trap OFF** (source preprocessing evidence), yet prior MQW 8-QW integrated recombination Rrad=6.286680e-4, SRH=5.134239, Auger=2.127778e-4 (s^-1 µm^-1), radiative fraction 0.01224261249% and SRH 99.98361378%. Those zero-concentration explicit sidewall traps cannot cause observed CAL4V SRH dominance, but unknown other SRV/interface or bulk SRH mechanisms cannot be excluded. Active global Physics contains SRH(), Auger(), Radiative, Fermi, Thermionic, Piezoelectric_Polarization(strain), custom referenced InGaN Scharfetter taumax=1e-7 s; physical carrier transport and 2D current normalization remain unverified. Hypotheses about bad contact, EBL/polarization or carrier imbalance remain UNRESOLVED, not findings. Next read-only inspect current-density normalization in SDevice output and available .plt or existing electron/hole densities in 4V final TDR, and possibly effective QW doping. No code or simulator change. Independent track from JuSubin 5V_TEST trap ON/OFF study.

## 2026-10-12 — CAL4V region Physics audit step (OBSERVED)
- 이택규 provided real CAL4V pp2_des.cmd read-only grep: global Physics line 50, Piezoelectric_Polarization(strain) 64, global SRH() 80; separate Physics(Region="Clean_pGaN") at 126 and 12 Physics(Region="DmgL_...") at 135,159,179,199,219,239,259,279,299,319,339,359. No separate Recombination/SRH declaration and no literal SurfaceRecombination, SurfaceTrap, Interface= matched in this search. Plot SRHRecombination et al at 398+ are output field names, not evidence of extra active recombination. IMPORTANT search omitted Traps, so region-specific explicit traps may still exist; absence of named surface keywords does not prove actual SRV=0. Existing CAL4V referenced InGaN Scharfetter taumax=1e-7s remains confirmed nominal. Root cause of low J/radiative fraction unresolved. NEXT perform read-only `grep -nEi 'Traps|Conc[[:space:]]*=' /user/semi/semi437/tmp/myproject/CMP_BASELINE_1.3.0_CAL4V/pp2_des.cmd | head -n 35` to check n2 trap concentrations. No model changes; separate JuSubin 5V_TEST split task unaffected.

## 2026-10-12 — Audit CAL4V QW doping and injection instead of retuning taumax (OBSERVED)
- 2026-10-12 이택규가 실서버 read-only grep 출력으로 CAL4V actual custom material parameter file `/user/semi/semi437/tmp/myproject/CMP_BASELINE_1.3.0_CAL4V/FASTC1_pp6_des.par`의 `Material="InGaN" { Scharfetter {...} }` 항목을 확인. pp2_des.cmd의 File Parameters가 바로 이 파일을 가리키고 Global Physics에서 SRH() 활성화. InGaN Scharfetter lines 47–53: `taumin = 0.0,0.0`, `taumax=1.0e-7,1.0e-7` seconds, `Nref=1.0e16,1.0e16` cm^-3, `gamma=1,1`, `Talpha=0.0,0.0`, `Tcoeff=0.0,0.0`. Therefore nominal maximum electron/hole lifetime 100ns actually PRESENT in referenced CAL4V custom .par, and missing-entry hypothesis weakens. Scharfetter is doping-dependent; 100ns is a maximum under this parametrization, NOT a verified spatially constant effective QW lifetime. QW doping/concentration and any Material/Region Physics/SRH overrides unknown. This does not solve extraordinarily low raw 4V terminal current or 8-QW 3-rate fraction 0.0122426%, and no rationale to tune params again. NEXT read-only inspect remaining pp2_des.cmd Physics blocks and interface SRV, QW doping and actual injection/2D current scaling, keeping JuSubin's separate NtSide 5V_TEST track untouched. OBSERVED source setting; effective per-point carrier lifetime and physical adequacy UNVERIFIED. No SDevice/model changes.

## 2026-10-12 — CAL4V next check active InGaN Scharfetter lifetime parameter
- 2026-10-12 이택규 CAL4V의 실제 `pp2_des.cmd` lines 14–90 read-only sed 출력 제공. File: Grid=n1_msh.tdr; Parameters=FASTC1_pp6_des.par; Plot=n2_des.tdr; Current=n2_des.plt; Output=n2_des.log. Electrode anode/cathode both initial Voltage=0.0. Global Physics: Temperature=300.0, Fermi, Thermionic, Piezoelectric_Polarization(strain), DefaultParametersFromFile, EffectiveIntrinsicDensity(NoBandgapNarrowing), Recombination(SRH(), Auger(), Radiative). 이 블록은 세 재결합 모델 활성화의 직접 증거지만 InGaN 유효 SRH tau=100ns 또는 국소 재결합 수치의 근거 자체는 아니다. 이전 whole pp2 grep에는 AreaFactor 미표시; 단자 전류 단위, 2D normalization 미확인. 다른 per-material/per-region Physics overrides, 명시적 surface recombination 설정 존재 여부도 아직 미확인. NEXT 별도 CAL4V custom active par `FASTC1_pp6_des.par`에서 InGaN Scharfetter/SRH tau 및 active material blocks 읽기전용 검사; 이후 pp2 global/local Physics 범위와 current scaling 검증. 서버 파일이나 계산 결과 변경 없음. 주수빈의 5V_TEST split parity/QW integration과 다른 독립 track 유지.

## 2026-10-12 — CAL4V read-only next inspect File/Electrode/Physics source (OBSERVED)
- 2026-10-12 ~17:xx KST 이택규가 CAL4V 전처리 입력 pp2_des.cmd에서 읽기전용 grep 실제 출력 제공: `20: Grid="n1_msh.tdr"`, `22: Parameters="FASTC1_pp6_des.par"`, `26: Current="n2_des.plt"`, `60: Thermionic`, `64: Piezoelectric_Polarization(strain)`, `462: PE_Polarization/vector`, `466: PiezoCharge`. 주어진 grep 정규식에 대한 `AreaFactor` 결과 없음. 이는 pp2_des.cmd 내 명시적 AreaFactor 항목이 없는 것으로 보인다는 관찰이며, 실제 terminal current A/µm/2D normalization 또는 활성 polarization 전하 크기가 정확하다는 뜻이 아님. Polarization 및 Thermionic 선언은 존재하나 정확한 Physics 범위, piezo activation, parameter value는 추가 확인 필요. 저주입/0.01224% 방사비율의 원인을 단정하지 않으며, 다른 연구원 주수빈이 맡도록 제안된 n2/n4 5V Trap-on/off 작업과 중복하지 않음. NEXT CAL4V pp2 `sed -n '14,90p'` 읽기 전용으로 File/Electrode/Physics/Math/계면 블록 범위 확인; 이후 active .par 및 n2_des.log 2D 단위/AreaFactor audit. 실행 코드 및 결과 변경 없음.

## 2026-10-12 — Proposed concurrent tasks: TaekGyu CAL4V / Subin NtSide split
- 2026-10-12 ~17:03 KST, current worker 이택규 says he is now working alongside 주수빈 and wants nonoverlapping tasks. Proposed coordination (not confirmed as accepted by 주수빈): 이택규 owns read-only physical Gate0/low-current audit in separate project `CMP_BASELINE_1.3.0_CAL4V` (2D terminal current units/AreaFactor, active InGaN SRH 100ns, QW injection/EBL/polarization) without source modifications; 주수빈 may own `JUSUBIN_FAST_HALF_5V_TEST` NtSide0 Node2 vs NtSide1e18 Node4 5V parity gate (pp2/pp4 deck and .par/mesh differ only trap) followed by paired MQW Rrad/SRH/Auger integrals, avoiding overlapping CAL4V. Both finished sources/results remain protected. Last user-provided `pp4_des.cmd` grep explicitly showed 12 Traps Conc=1e18, confirming planned NtSide1e18 actual preprocessing (pending pp2-vs-pp4 other-input parity). No fresh simulation or technical result here; this is a PROPOSED parallel work allocation. AI cannot directly send task to collaborator's separate chat; share via GitHub as a proposed handoff only.

## 2026-10-12 — Validate Node4 5V trap-ON pp4 deck before interpreting current
- 2026-10-12 현재 작업자 이택규가 SWB Node4 Explorer 실제 `/user/semi/semi437/tmp/myproject/JUSUBIN_FAST_HALF_5V_TEST/n4_des.out` 마지막 화면 제공. 노드 n4: 5.000E+00 V, electron current 7.534E-14, hole current 6.975E-12, total terminal current 7.050E-12 (log raw values; 2D units/AreaFactor unverified), successful `n4_5V_ckpt_des.sav` and `n4_des.tdr` writes, `Curve trace finished`, `Sentaurus Device simulation finished`, `Good Bye`. Finished Mon 2026-10-12 00:12:02 KST; wallclock 29806.55s (~8h16m46.55s), CPU total 80172.55s, peak memory 3.11GB. **CONFIRMED 5V SDevice n4 completion**, but screenshot does not show NtSide parameter: intended n4 NtSide1e18 split condition NOT CONFIRMED until pp4_des.cmd actual DmgL trap `Conc` audit and parent n2 input comparison. Previous 5V_TEST NtSide0 n2 terminal raw I2D~1.4480164608e-11, so n4 raw current ratio ~0.487; no trap-only causal claim without pp2/pp4 parity. CAL4V 100ns 4V MQW radiative fraction=0.0122426% remains distinct simulation and bias; do not confuse n4 5V with CAL n2 4V. GitHub COMMON_BASELINE.md explicitly says blue InGaN/GaN, xIn=0.15 4QW, nominal ~445nm; desired color BLUE not red, spectral peak not verified by EL. Researcher asks whether normal efficiency '0.1': distinguish fractional 0.1=10%, 0.1%=0.001 as fraction, 0.1 A/cm2 current density not an efficiency. None is default expected at arbitrary J; literature (Kou 2019 10.1364/OE.27.00A643; Baek 2023 10.1038/s41467-023-36773-w; Wang 2023 10.1038/s41467-023-43472-z) confirms blue microLED efficiency depends on J, fabrication and sidewalls. CAL 0.01224% is modeled MQW 3-mechanism radiative share, NOT observed experimental EQE, and physical low-J Gate0/2D current normalization still open. NEXT read-only `grep -nE 'Conc[[:space:]]*=' /user/semi/semi437/tmp/myproject/JUSUBIN_FAST_HALF_5V_TEST/pp4_des.cmd | head -n 16` to confirm actual trap concentrations. Further compare pp2/pp4 other physics/current and matched 5V QW recombination; preserve all existing outputs. No server code modified.

## 2026-10-12 — Prioritize normalized injection and effective SRH physics
- 2026-10-12 Research assessment (이택규 question whether CAL4V radiative fraction 0.01224% is typical): Treat result as unusually low vs peer-reviewed working MicroLEDs, NOT sufficient proof of a model defect. Evidence: CAL4V 4.000V 2D raw terminal current 3.498e-14 (assuming A/µm), conditional half width ≈2µm gives J=(3.498e-14/2)*1e8≈1.749e-6 A/cm²; current conversion/AreaFactor/actual injection/steady-state remains unverified. Thus this is ~0.01/1.749e-6 ≈5718x below a published low-J example 0.01 A/cm² and ~0.1/1.749e-6≈57176x below 0.1 A/cm² benchmark. Published 3.5µm NBE-etched blue MicroLED Nature Communications 2023 DOI 10.1038/s41467-023-43472-z reports peak EQE 37.5% around 3 A/cm² and at 0.01 A/cm² only ≈26% relative droop; Nature Communications 2023 DOI 10.1038/s41467-023-36773-w reports 10x10µm blue MicroLED EQE 3.00% at 0.1 A/cm². Neither EQE benchmark is directly comparable to this model's MQW three-rate radiative share due to injection, geometry, sidewall processing and extraction differences. SRH normally dominates extremely low-current regime (literature-supported), but here NtSide0 still high SRH implies bulk/volume SRH or injection bottleneck rather than explicit sidewall trap; cannot infer causal parameter without matching sample and checking effective par. Existing parent 1ns at 5V had 0.10947% integrated QW fraction; CAL100ns at 4V is NOT matched bias, so changing lifetime cannot be causally judged. Recommended PRIORITY: verify current units, 2D AreaFactor, actual working J, effective InGaN 100ns parameter overrides, p/hole-injection/EBL/polarization/quantum well carrier densities, compare QW rates at same current and bias before baseline freeze, and avoid unmotivated long reruns. This is literature-backed review/diagnostic recommendation; NO simulation/model edit or confirmation of a single root cause.

## 2026-10-12 — CAL4V eight-QW integrals ready; compare matched operating point
- 2026-10-12 이택규가 Sentaurus Visual 캡처 3장으로 완료된 `CMP_BASELINE_1.3.0_CAL4V` `n2_4V_final_des` (4.000V; custom InGaN 100ns Scharfetter taumax model) 8개 **2D** QW 영역 `Clean_QW1..4 + DmgL_QW1..4` 적분 결과를 제공. 세 필드 모두 정확히 동일 영역, Total Domain=2.400002e-02 µm². 전체 적분값 [s^-1 µm^-1]: RadiativeRecombination=6.286680e-04; srhRecombination=5.134239; AugerRecombination=2.127778e-04. 합=5.1350804458. Radiative/(Rrad+SRH+Auger)=0.01224261249%; SRH share=99.98361378%, Auger=0.004143612%. 여기서 방사비율은 해당 세 재결합 필드의 **MQW spatial integrated radiative fraction**이며, 100ns 모델 소자/실험 검증 IQE 또는 EQE가 아님. QW1 Clean+DmgL accounts for approx 98.78% all-4QW Rrad. DmgL 4QW only radiative ≈5.35942e-05 and SRH≈0.020185 (subtract clean 4QW totals; rounded), not independent lifetime physics validation. Preexisting 1ns parent result (NtSide0, **5V**) 4-QW Clean+DmgL Rrad=40072.8158452, SRH=36562944.9075, Auger=1599.706168587 and radiative fraction=0.1094747566%; because these are at DIFFERENT biases (100ns 4V, 1ns 5V), cannot attribute change to lifetime or claim 100ns improves/worsens IQE. Parent 4V near-terminal-current PLT exists but 4V TDR spatial map not yet established. Low-J Gate0 and current-normalization/physical validity still UNRESOLVED. Next inspect other user-reported completed NtSide1e18 split normal-finish log; for IQE causality compare same J/voltage/regions/geometry and effective .par, ideally reuse saved checkpoints, avoid rushing new multi-day run. No code/server run changed.

## 2026-10-12 — NEXT select DmgL QW1-4 and integrate full MQW
- 2026-10-12 이택규 provided THREE SVisual Field Integration screenshots for CAL4V final dataset `n2_4V_final_des`, 4.000V, selecting ONLY the four dimension-2 regions `Clean_QW1` through `Clean_QW4` (not damaged sidewall strips). Recombination integrals unit s^-1 um^-1, in QW1/QW2/QW3/QW4 order: Radiative [5.674131e-4, 7.202020e-6, 4.579290e-7, 8.117469e-10] (displayed total 5.750738e-4); srhRecombination [4.940556, 1.246185e-1, 4.882792e-2, 5.108214e-5] (displayed total 5.114054); Auger [2.045051e-4, 1.234635e-7, 1.495005e-8, 8.907546e-11] (displayed total 2.046436e-4). Four Clean QW total area 2.394002e-2 um2. With displayed rounded totals sum=5.1148337178 and eta_rad,clean=0.01124326%, eta_SRH,clean≈99.9848%; QW1 accounts ~98.67% of clean-QW Rrad, ~96.61% clean-QW SRH. This is CONFIRMED SCREENSHOT-BASED 4-CLEAN-QW regional recombination fraction, NOT the full MQW IQE: `DmgL_QW1..4` not selected, no 1ns matched bias / optical injection calibrated comparison. Do NOT compare raw 4V clean-QW value to earlier 1ns 5V full-Clean+DmgL MQW radiative fraction (0.10947%) as lifetime-causality. Next select the 4 additional `DmgL_QW1..4` true 2D regions (not `Clean_QW# + DmgL_QW#` interface rows), while keeping Clean_QW1..4, repeat three integrations, check exactly 8 regions and no other domains, then compare and validate AreaFactor/current. Low-J baseline gate remains UNRESOLVED; no model or server code modified.

## 2026-10-12 — Complete four-QW integration after clean QW1 result
- Observed CAL4V SVisual Clean_QW1 only at 4V: Radiative=5.674131e-04, SRH=4.940556, Auger=2.045051e-04 (s^-1 um^-1). Local 3-term radiative fraction=0.011483%; NOT whole MQW IQE.
- Next select dimension-2 Clean_QW1..4 and DmgL_QW1..4 (exclude plus-named interfaces) and repeat all three field integrals; collect Totals/area. Compare 1ns reference at matched bias and check 2D normalization. No new run now.

## 2026-10-12 — Extract CAL4V regional MQW recombination (next step)
- CAL4V n2_4V_final_des shown in SVisual: RadiativeRecombination, srhRecombination, AugerRecombination present. Spatial extrema: Rrad max 7.00132e13 and SRH max 2.98898e18 cm^-3 s^-1; ratio of maxima is NOT meaningful IQE because maxima can be in different locations.
- NEXT click Regions tab to validate actual QW region identifiers, then integrate each recombination rate over all four QWs (including damage-side QW sections, if applicable); compute QW radiative share only from consistent spatial integrals, compare with 1ns at near-identical bias/current. Check 2D units and baseline Gate0. No simulation restart.

## 2026-10-12 — CAL4V endpoint verified; next QW quantitative gate
- CONFIRMED: 100ns CAL4V node2 completed at time=0.8 s, anode=4.000V and last current-column=3.498e-14 (raw log value); earlier saved final TDR/SAV confirmed.
- **NEXT** read-only inspect effective 100ns par and exact 2D area normalization, analyze n2_4V_final_des.tdr QW1–QW4 Radiative/SRH/Auger integrals, compare with preserved 1ns 5V_TEST at matched bias/current (historical near-4V parent 4.003369V, 3.505521343e-14, not exact match).
- The 100ns run's unchanged near-4V raw current does not establish IQE behavior or solve Low-J Gate0. NtSide1e18 split still needs own normal-finish/physical-input comparison logs. Avoid reruns and original edits.

## 2026-10-12 — CAL4V 완료 이후 결과 검증 (UPDATED)
- 확인됨: CAL4V `n2_des.out` 종료/Plot/Save 정상, `n2_4V_final_des.tdr`, `n2_4V_ckpt_des.sav` 생성 (2026-10-12 01:12:13 KST).
- STEP 1: `CMP_BASELINE_1.3.0_CAL4V/n2_des.plt` 또는 `n2_des.log`에서 **실제 마지막 V/I 및 시간** 확인, `pp2_des.cmd` Goal4V/FinalTime0.8, 활성 .par 검증.
- STEP 2: `n2_4V_final_des.tdr`의 4QW별 Rrad, SRH, Auger (부피/단면 적분) 및 전하·전류 밀도 추출. 기존 1ns 5V_TEST 4V 부근 matched-bias/matched-current 자료와 비교; IQE 개념 혼동 금지.
- STEP 3: 사용자 보고된 NtSide1e18 split은 **별도 로그 및 node/goal/Trap/outputs** 확인 전 미검증.
- STEP 4: Low-J Gate0, physical baseline & Full/Half remains unresolved; avoid new high-cost runs and any source/parent changes.
- Evidence: 이택규가 공유한 Node 2 Explorer `n2_des.out` screenshot.

## 2026-10-12 — 완료 보고 이후 최우선 검증
- 1. 두 SWB 프로젝트/노드를 구분하고 사용자 보고된 완료를 실제 nN_des.log 정상 종료와 endpoint (CAL4V 4V, NtSide1e18 5V)로 검증.
- 2. 각 node의 ppN_des.cmd 및 par 비교: CAL4V InGaN 100ns, Goal4V, FinalTime0.8; split NtSide0/1e18의 유일한 물리 차이와 parent 5V input 확인.
- 3. 생성 PLT, final TDR/Save 존재 및 최종 전류 확인. CAL4V 100ns vs parent 1ns는 같은 V/J로 4QW Rrad/SRH/Auger를 비교. NtSide ON/OFF는 동일 물성, bias, mesh, temperature 조건 맞춘 뒤 비교.
- 4. Low-J Gate0 및 IQE/half-full validation 유지. **완료 보고만으로 baseline 확정/Project A-B 생산 실행 금지**.
- 근거: 이택규의 2026-10-12 사용자 발언. 두 작업 매칭/실제 종료 로그는 아직 제공되지 않음.

## 2026-10-11 — JuSubin reports 4V CAL4V Run initiated after FinalTime=0.8 check (USER-REPORTED; SOLVER START UNVERIFIED)
- Worker 주수빈 explicitly reports checking `FinalTime=0.8` in separately cloned `CMP_BASELINE_1.3.0_CAL4V/sdevice_des.cmd` and clicking SWB **Run** for the new CAL4V simulation. The previous screenshot independently verified this clone's `Goal anode Voltage=4.0`, post-transient `Plot(FilePrefix="n@node@_4V_final")` and `Save(FilePrefix="n@node@_4V_ckpt")`, and custom `FASTC1_pp6_des.par` InGaN Scharfetter `taumax=1.0e-7s` for electrons/holes. New `FinalTime=0.8` is **USER-CONFIRMED**, not in a new screenshot. This retains nominal 5V/s ramp 0→4V. Source editing DONE by user; SWB Run action USER-REPORTED.
- Do NOT claim run has entered SDevice, succeeded or finished; **no new generated `ppN_des.cmd`, `nN_des.log`, job status, process PID, PLT, spatial TDR or SAV supplied yet.** SWB may auto-preprocess on Run; verify actual preprocessed Goal=4.0 FinalTime=0.8 Plot/Save and parameter file, and initial log for syntax/error/accepted time steps. End-point Plot/Save created only after successful final solve. Do not promise it finishes tonight.
- NEXT short READ-ONLY run-health check in `/user/semi/semi437/tmp/myproject/CMP_BASELINE_1.3.0_CAL4V`: `ls -lt n*_des.log n*_des.err n*_des.out 2>/dev/null | head -n 12`; based on actual node filename, `tail -n 35 nN_des.log` and `grep -nE 'FinalTime|Voltage|4V_final|4V_ckpt|Parameters' ppN_des.cmd`; inspect SWB status screenshot if no logs yet. Leave existing 5V `CMP_BASELINE_1.2.0_CAL` and completed `JUSUBIN_FAST_HALF_5V_TEST` untouched; NtSide1e18 separate split status also not yet confirmed.
- Scope: exploratory SRH 100ns/4V sensitivity model. Prior low-J Gate0 and 5V_TEST physical baseline freeze unresolved. No ChatGPT access to school server, no direct run or code edit by assistant.

## 2026-10-11 17:39 KST — JuSubin confirms CAL4V clone still 5V source, before terminal patch (OBSERVED)
- User terminal screenshot directly shows normal shell read-only grep of `/user/semi/semi437/tmp/myproject/CMP_BASELINE_1.3.0_CAL4V/sdevice_des.cmd`: line 587 `FinalTime = 1.0`, line 597 `Voltage = 5.0`, line 608 `FilePrefix = "n@node@_5V_ckpt"`. There are also 0V initial electrodes at lines 38/43. No `3p8V`, `4V_final`, `4V_ckpt`. Confirms previous lengthy Python heredoc did NOT change this clone; no 4V simulation launched. Existing CAL5V remains separate active job.
- Decision: perform safe backup and short single-line shell sed edits in clone only. Replace FinalTime1.0→0.8, transient Goal Voltage5.0→4.0 (preserving 5V/sec rate), rename post-transient checkpoint to 4V, insert spatial Plot at 4V; optionally add intermediate t=.76 (~3.8V) Plot and Save once Solve shape checked. Do not touch 0V electrode defaults or custom CAL InGaN Scharfetter `taumax=1e-7`. Verify effective custom .par after clone; current `sdevice_des.cmd` grep alone does not prove clone's material params.
- NEXT: backup `sdevice_des.cmd` within `CMP_BASELINE_1.3.0_CAL4V`, use short commands in ordinary shell, grep/tail source after, SWB Preprocess only and check generated ppN/Plot/Save before RUN. This is a diagnostic 4V CAL, not frozen physical baseline. No remote edit performed by ChatGPT.

## 2026-10-11 ~17:30 KST — JuSubin reports repeated `?` continuation prompt, CAL4V terminal edit still BLOCKED
- User confirms shell remains stuck at `?` even after prior instruction; previous long Python heredoc did not show any `SUCCESS` or `STOP`. Do not treat code edit as applied. Most likely interactive csh/tcsh multiline/here-document handling, but exact syntax state unverified.
- Safe immediate action: terminal focus → Ctrl+C until normal `$`/`%` prompt → type `bash` as separate command → read-only `ls -l /user/semi/semi437/tmp/myproject/CMP_BASELINE_1.3.0_CAL4V/sdevice_des.cmd` to check whether separately cloned project actually exists. If absent, clone CAL in SWB before editing. After confirming prompt/target, use shorter Bash-compatible patch, backup before edits and grep source before SWB Preprocess. Do not retry multiline at `?`, do not touch live original CAL or finished 5V_TEST.
- Remaining blocker: new 4V CAL source change, SWB Preprocess/Run have not been verified. NtSide1e18 split plan is separate.

## 2026-10-11 17:20 KST — JuSubin confirms live CAL source Solve tail; 4V clone patch prepared (OBSERVED original / PROPOSED patch, NOT APPLIED)
- User screenshot of actual READ-ONLY `tail -n 65 /user/semi/semi437/tmp/myproject/CMP_BASELINE_1.2.0_CAL/sdevice_des.cmd`. Observed original post-initialization `Transient(InitialTime=0.0 FinalTime=1.0 InitialStep=1e-5 MinStep=1e-9 MaxStep=1e-3 Increment=1.2 Goal{Name="anode" Voltage=5.0}) {Coupled(Iterations=15){Poisson Electron Hole}}`, followed by `Save(FilePrefix="n@node@_5V_ckpt")`. A stale comment claims 0→0.3V smoke; actual Goal 5.0V. This explicitly resolves prior uncertainty about ramp and source placeholder syntax.
- Assistant supplied copy/paste replacement ONLY from stale smoke comment to end of `Solve` **in a newly cloned SDevice source**, with unchanged initial Coupled solves and 100ns InGaN custom parameter: `FinalTime=0.8`, `Goal{Name="anode" Voltage=4.0}` so same 5V/s ramp; other time-step/Newton unchanged. Include during Transient an optional-protection intermediate spatial `Plot(-Loadable FilePrefix="n@node@_3p8V" Time=(0.76))` and `Save(FilePrefix="n@node@_3p8V_ckpt" Time=(0.76))` (3.8V at t=.76 if voltage ramp linear); after normal end post-transient `Plot(FilePrefix="n@node@_4V_final")` and `Save(FilePrefix="n@node@_4V_ckpt")`. Verified command syntax against Sentaurus Training sd_8 and sd_4; must **preprocess and verify actual pp output** on local T-2022.03 before RUN.
- PROTECTION: do not edit active `CMP_BASELINE_1.2.0_CAL` folder or generated `pp2_des.cmd`; do not stop live n2 that already accepted ~4.179V. Do not mix parent `JUSUBIN_FAST_HALF_5V_TEST` 1ns SRH custom .par or planned NtSide=1e18 split into new 100ns CAL NtSide0 branch. Proposed name `CMP_BASELINE_1.3.0_CAL4V`, confirm unoccupied on remote server.
- Next SWB clone→edit `sdevice_des.cmd` source via Edit Input Commands→Preprocess only→read-only inspect generated ppN Goal/FinalTime/3.8/4V output and included custom `FASTC1_pp6_des.par` 100ns→RUN node→log/PLT/tdr file proof. No actual school-server edits or new run confirmed yet. New 4V branch needs hours to run and 4V completion not guaranteed today. Root physical low-J Gate0 unresolved.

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

## 2026-10-11 — Prior low-J audit already performed by LeeTaekGyu (HANDOFF CORRECTION)
- User JuSubin correctly pointed out historical sequence: Oct9 parent 5V_TEST 4QW regional Rrad/SRH/Auger integrals and actual InGaN.par Scharfetter 1ns maximum lifetime were inspected by LeeTaekGyu; excessive SRH from overly short lifetime became a **hypothesis**.
- Oct10 clone CAL custom .par **actually updated** to InGaN Scharfetter taumax=1e-7s (100ns both carriers) and saved on server (confirmed by tail; change should not be repeatedly questioned as though never made). Same geometry and numerics parent remained a numerical reference. 100ns max is not uniform effective lifetime or proof it fixes terminal low-J.
- At approx 4.0V, prior 5V_TEST I2D 3.505521343e-14 A/um at 4.003369V and CAL I2D 3.497895e-14 A/um at 3.999674V (~0.22% raw difference at slightly different bias), no observed improvement in electrical current at that comparison point. No CAL ~4V spatial QW IQE TDR yet; 5V CAL incomplete.
- Stop proposing to redo the **already completed** prior baseline SRH / MaterialDB investigation. Next question is whether 100ns affects recombination/IQE at matched injection, while isolating distinct carrier transport/current density normalization concern (Gate0). Preserve CAL and finished parent, no code/job action.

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

## 2026-10-10 ~22:25 KST — CAL n2_des.plt confirmed DF-ISE xyplot text with voltage and current datasets (OBSERVED screenshot; 4V record yet UNVERIFIED)

- Worker 주수빈 ran read-only `head -n 30 /user/semi/semi437/tmp/myproject/CMP_BASELINE_1.2.0_CAL/n2_des.plt` on live server. File starts `DF-ISE text`, `Info { version=1.0; type=xyplot; datasets=[...]; functions=[...]; }` followed by `Data {` with numeric rows. Dataset fields in written order: 1 `time`; 2–9 cathode OuterVoltage/InnerVoltage/QuasiFermiPotential/DisplacementCurrent/eCurrent/hCurrent/TotalCurrent/Charge; 10–17 anode OuterVoltage/InnerVoltage/QuasiFermiPotential/DisplacementCurrent/eCurrent/hCurrent/TotalCurrent/Charge. 17 numeric values per saved record (subject to file completion).
- This **confirms CAL transient output stores time, anode applied voltage, electron/hole/total and displacement current**, and can potentially extract anode I(V) at/near 4V. A head sample only covers initial zero-bias rows: **neither 4V point, its value, saved TDR state, final CAL progress, nor 5V endpoint are confirmed by this screenshot**.
- NEXT READ-ONLY: parse all available complete 17-field DF-ISE Data records with shell `python3 -c` and report nearest-4V and latest saved `time`, `anode OuterVoltage` (field index 9), `anode TotalCurrent` (index 15); note transient current includes displacement, cannot be treated blindly as steady-state J. Leave 100ns CAL running and separate baseline unchanged. If end record is being written, exclude incomplete record, do not interrupt.

## 2026-10-10 ~22:21 KST — JuSubin confirms CAL n2_des.plt exists (1.4MB) (OBSERVED via live terminal screenshot)

- Worker **주수빈** ran `ls -lh` for `/user/semi/semi437/tmp/myproject/CMP_BASELINE_1.2.0_CAL/n2_des.plt` (separate 100ns InGaN SRH-lifetime sensitivity CAL). **The intended file exists**: mode `-rw-r--r--`, user semi437, displayed size `1.4M`, modification time `Oct 10 21:30`. This is only a file-existence/mtime check; **contents, accepted 4V I-V history, complete 4V TDR/checkpoint, saved dataset completeness and current numerical status are NOT verified**.
- Screenshot also shows a `No such file or directory` from `n2_des.pltls` caused by typing two commands together (extra suffix `ls`), not a missing correct `n2_des.plt`, not a TCAD solver failure.
- Prior team live CAL log at ~22:11 KST accepted ~4.149V, not 5V, and reported severe high-bias step retries. File timestamp does not prove calculation progress to a newer accepted voltage; `n2_des.plt` can be updated during ongoing computation. Preserve running CAL and prior completed 5V_TEST parent, no Stop/Abort.
- NEXT read-only command: `head -n 30 /user/semi/semi437/tmp/myproject/CMP_BASELINE_1.2.0_CAL/n2_des.plt` to learn PLT format and dataset names; then inspect I(t)/V(t) at saved/accepted ~4V. Separately inspect `pp2_des.cmd` Save/Plot targets before any decision to shorten CAL. No SWB/source/job changes.

## 2026-10-10 — 5 V is not mandatory for real blue InGaN/GaN microLED; operating J is criterion (LITERATURE + DERIVED, NO CAL STOP)

- 이택규 질문: `굳이 5V까지 돌릴 필요 없다는 거지? 실제 LED에서는 5V 위에서 올라가?` Answer: blue µLED commonly exhibits injection/EL at lower bias (roughly 2.5–3.5V under many reported conditions), 5V is not a universal LED turn-on or nominal operating setpoint; at high current and/or series/contact resistance >5V may occur. **Source-based examples not direct matched device calibration**: Optics Express (2019) DOI 10.1364/OE.27.00A643 simulated InGaN blue microLEDs 3.23–3.48V at J=20A/cm²; Nature Communications 14,1386 (2023), DOI 10.1038/s41467-023-36773-w reports experimental operation and J-V variation around 2.2–3V, IQE/EQE current-domain performance as low as J=0.1A/cm². Journal paper [Investigation of Electrical Properties and Reliability of GaN-Based Micro-LEDs], Nanomaterials 10(4),689 (2020) demonstrates testing at 5V with high J dependent on pixel design. These sources DO NOT fix our operating-voltage cutoff or prove current data comparable without structure/normalization corrections.
- Latest actual CAL 4.149V accepted log anode total current 4.832e-14 (2D current units assumed A/µm); if width=2µm and AreaFactor=1, nominal J roughly (4.832e-14/2)*1e8=2.416e-6 A/cm². This illustrative conditional current density is far below J~0.1–20 A/cm² references, and CAL is under separate 100ns SRH lifetime at 4.149V; do not compare directly with parent NtSide0 5V current as matched-bias sweep.
- DECISION CRITERIA: 4V end point acceptable if credible J–V and active MQW radiative/total recombination, at least one physically representative J; A/B ultimately matched J with baseline controls. No fixed 5V baseline requirement, but STOP current CAL only once exact waveform history and reproducible TDR/checkpoint for 4V are verified, with user's explicit approval; stopping transient midrun could lose final spatial data. Existing CAL unchanged.

## 2026-10-10 after 22:11 KST — JuSubin asks whether slow 100ns CAL can be evaluated only through 4V (PROPOSED SCIENTIFIC CRITERIA, no run change)

- Worker **주수빈** raised same practical question as earlier 이택규 proposal: separate `CMP_BASELINE_1.2.0_CAL` (intended InGaN SRH tau 1ns→100ns, not a 100ns time step) becomes dramatically slow above 4V and asks whether 4V can substitute for 5V. No instruction to kill/change running job.
- Latest **shared GitHub 22:11 KST actual CAL log** recorded an accepted 4.149V at transient t≈0.829862s, 2D anode total current 4.832e-14 A/um. Next BE attempt oscillatory/nonconverged in visible portion; 5V completion unknown, no accurate ETA. Nominal J under previously documented half-width convention ~2.416e-6 A/cm2 (caution: transient current/displacement and normalization must be checked). Separate 5V_TEST parent successful at 5V but low nominal J~7.24e-4 A/cm2 and QW radiative share~0.1095%; this is the major Gate0 blocker.
- RESPONSE: 4V is acceptable **diagnostic or SRH sensitivity comparison at same voltage** and can support scientific A/B only if injection/current density, QW-recombination and IQE evaluated in physically relevant range at matched current density. 4V alone is not sufficient baseline acceptance, and voltage need not universally be 5V. At present low I/J, 4V termination is unlikely to resolve existing weak injection. To capture 4V, first inspect CAL `n2_des.plt` J–V history and actual `Plot/Save` coverage; **abort/stop cannot be assumed to leave a valid 4V TDR/IQE snapshot**, especially if Save only at 5V. Preserve ongoing CAL unless user explicitly decides after evidence; no new code, files, rerun or interruption.
- NEXT read only: inspect CAL `pp2_des.cmd` Save/Plot, `n2_des.plt` existence and 4.0V current history (do not change run). Compare old 1ns/100ns at same bias/J if data available. Coordinarily align with 이택규 to avoid duplicate or premature action.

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

## 2026-10-10 — 4 V can be a valid MicroLED baseline point; 5 V is not a mandatory target (SCIENTIFIC DECISION CRITERIA / PROPOSED)

- Worker 이택규 asked: Why must CAL reach 5V, could 4V suffice? Technical response: **Voltage alone is not the scientific acceptance criterion**. 4V or 5V can be characterized and reported, provided the device reaches meaningful injection/current-density regime and QW recombination/IQE, with A/B comparison at matched current density (or complete J–V / IQE–J curves). Published reference operating current or target J not yet selected; no arbitrary bias guarantee.
- Existing completed 5V_TEST NtSide0 5.0V nominal J≈7.24e-4 A/cm2 and QW radiative share≈0.1095% are concerns. An otherwise monotonic forward I–V at 4V likely gives smaller J than 5V; stopping at 4V **does not fix underlying low-injection baseline validity**. CAL 100ns SRH sensitivity may still be analyzable below 5V, but cannot be called verified baseline without actual J/radiative accounting and effective parameter check.
- CAL n2 user reports ~4.149V currently calculating (accepted step and 4V saved TDR not yet verified). Before any decision to stop at 4V, read only CAL n2_des.plt (J-V history) and n2_des.log to confirm accepted 4V values, output/checkpoint availability and intended study; never assume stopping running transient produces an at-4V saved TDR. Avoid interrupting CAL without explicit user approval and export/checkpoint plan. Candidate 4V baseline is PROPOSED, no study target changed or solver modified.


## 2026-10-10 22:04 KST — JuSubin independently confirms 5V_TEST n2 terminal completion (OBSERVED from screenshot; old job ended 2026-10-09 14:29:52 KST)

- Worker 주수빈 re-read existing `/user/semi/semi437/tmp/myproject/JUSUBIN_FAST_HALF_5V_TEST/n2_des.log` via grep/tail (two screenshots repeat identical output). Last accepted BE step: `0.999674 s -> 1.000000 s`. Terminal anode voltage `5.000E+00 V`; terminal electron current `2.781E-13`, hole current `1.420E-11`, total current `1.448E-11` in Sentaurus 2D current-per-length convention (A/um, not total measured 3D A). `Sentaurus Device simulation finished (Date: Fri Oct 9 14:29:52 2026 KST)` and `Good Bye!` show successful completion.
- This closes uncertainty about **solver log reaching 5V**, but does not yet prove specific opened `n2_des.tdr` snapshot was written at the final 5V state. Document provenance/time/Plot directive if required. Independently reported raw I2D ~1.44801646e-11 A/um / nominal J~7.24e-4 A/cm2 under documented width normalization and MQW Rrad share~0.1095% remain LOW-J GATE0 blocker; successful solver convergence is not physical baseline validation.
- A separate `n1_msh.tdr: Permission denied` arose because TDR binary/data file was typed as an executable in shell; **not a TCAD job failure**. Existing MgMinus ionization-field interpretation and EBL barrier causality also unresolved. CAL project status not updated and its running job must remain untouched.
- NEXT: prioritize quantitative low-current/injection Gate0 from existing outputs, verify TDR time-bias linkage if necessary, no repeated reruns or unsolicited code edits.

## 2026-10-10 — LeeTaekGyu decision: do not idle for CAL; parallel low-current baseline Gate0 using existing data (PROPOSED)

- 작업자 이택규가 `그냥 CAL 돌아가기 전까지 기다리는 게 나을까?` 요청. 답: CAL 100ns sensitivity is independent of physical baseline validity. Continue current CAL unchanged and periodically review **accepted** BE time/bias and cutbacks; do not abort/reset or run FAST again merely by schedule. CAL user last reported attempting ~4.144V, last provided actual accepted n2 log ~4.142V; no newer status in current chat.
- Existing completed 5V_TEST, model current ~1.448e-11 A/um, nominal J~7.24e-4 A/cm², MQW Rrad share ~0.1095%. EBL/transport injection and active operating-current range unresolved. More repetitive manual SVisual screenshots not needed; now prioritize quantitative assessment from already obtained band/quasi-Fermi and carrier density data before authorizing any new pilot or physics changes.
- **IMPORTANT freshly read collaborator JuSubin records** (~2026-10-10 21:57 KST): at `Clean_pGaN` (X=.05um,Y=1um), Ev=-5.130097037559 eV, EFp=-4.999999973858 eV, hDensity=3.00034279e17 cm^-3, EFp-Ev=.13009706 eV. At `Clean_EBL` (X=.13um,Y=1um), Ev=-5.252508407140 eV, EFp=-4.999999939039 eV, hDensity=5.787900714824e15 cm^-3, EFp-Ev=.25250847 eV. Ratio of holes ~51.84, local gap difference ~.1224114eV. These are **two local-point observations**, NOT EBL barrier height nor proof low-J cause. Avoid duplicating JuSubin's probe work. Both probes nominal 5V_TEST TDR; current-state proof for exact TDR saved bias per snapshot remains a separate validation check even though archival 5V log shows successful 5V endpoint.
- PROPOSED NEXT decision gate: cross-check archived n2 final bias/TDR state if needed, use existing Ev(x),EFp(x), carrier/current/polarization data to discriminate actual transport bottleneck. If existing data are insufficient, design a **separately cloned low-cost 1D or targeted pilot** with one physics variable at a time, user approval before Run and calibrated target J–V from literature. A/B full DOE remains NO-GO until physical operation established.
- No code/server job change. GitHub planning update only.

## 2026-10-10 — Confirm actual 5V endpoint before EBL conclusions
- JuSubin pGaN/EBL Ev EFp point comparison: local EFp-Ev 0.130097eV vs 0.252508eV, respectively (observed + derived). Difference 0.122411eV is not injection barrier. Previous n2 log screenshot anode 4.139V mid-transient; verify file n2_des end bias/status instead of assuming the TDR is converged at 5.0V. Continue region-aware spatial band/transport check afterward, read-only. No TCAD/CAL changes.

## 2026-10-10 — successful 5V_TEST Thermionic vs Piezo model log context inspected (OBSERVED; no physics bug proven)

- 이택규가 성공한 `JUSUBIN_FAST_HALF_5V_TEST/n2_des.log` lines 345–425 실제 서버 출력을 제공. 셸 첫 입력이 두 `sed` 명령이 합쳐져 `.../n2_des.logsed` 파일 에러를 출력했으나 **뒤따른 동일 출력으로 필요한 본문을 정상 확보**, TCAD 자체 오류와 무관.
- 실제 물리 모델 설명: `With Thermionic Emission at heterointerfaces for electrons and holes` 바로 아래 `Without Piezo`; 별도 항목 `Without polarization` (line373), `Piezoelectrice Activation = 1` (line379), `Piezoelectric polarization model: strain` (line416), `With default parameters from file`, 이어 `Clean_pGaN` region override `With incomplete ionization` (line425 onward). 또한 이전 grep line803 `ThermionicEmission: Formula = 1, instead of: 0 [1]`. **Formula1 인식/이종계면 thermionic 켜짐 확정.**
- `Without Piezo`는 ThermionicEmission 하위 옵션 문맥에 있고, `Without polarization`는 strain piezo 모델 자체 상태와 구별해야 하는 별도 물리 설정 출력으로 보임. **근거만으로 실제 interface polarization charge 분포가 올바르거나 전역 piezo가 OFF라는 결론 불가**. No Piezo file도 model OFF 증거가 아님. 파라미터/분극 값을 수정하지 말 것.
- 계산 성공한 5V_TEST의 low J (~7.24e-4 A/cm2 nominal) 물리 원인 remains UNRESOLVED. Alias Plot deprecation warnings nonfatal. Next rather than repetitive grep/screenshots, use existing band, quasi-Fermi & density observations to prioritize a targeted quantitative injection/transport audit (exact layer boundary/QF drops and effective polarization charge); new experiment only after validated causal hypothesis and user approval.
- No server/TCAD code/CAL job changes.

## 2026-10-10 — active model log clarifies Thermionic and leaves polarization scope pending (OBSERVED / READ-ONLY NEXT)

- 5V_TEST `n2_des.log`에서 Thermionic emission for both carriers at heterointerfaces, ThermionicEmission Formula=1 출력이 실제 확인되어 'Formula1 인식 실패' 가설 우선순위 해제. 이를 반복 점검하지 말 것.
- 다음 1회 읽기 전용 명령: `sed -n '345,425p' /user/semi/semi437/tmp/myproject/JUSUBIN_FAST_HALF_5V_TEST/n2_des.log` 로 `Without Piezo`, `Without polarization`, activation1/strain model이 각각 소속된 범위를 파악. 그 후 5V low-current Gate0의 실질 transport/band bottleneck 여부를 평가. NtSide0 완료 parent와 CAL 운용 수정 금지.

## 2026-10-10 ~21:51 KST — JuSubin Clean_EBL Ev versus EFp measured at same point (OBSERVED screen, derived difference; barrier cause UNRESOLVED)

- Worker 주수빈. Completed `JUSUBIN_FAST_HALF_5V_TEST/n2_des.tdr` NtSide=0 nominal 5V, SVisual Probe coordinates X=0.13um, Y=1.0um, Z=0, Zone `Clean_EBL(AlGaN)`. New screenshot directly shows `ValenceBandEnergy=-5.252508407140e+00 eV`. Previous directly observed at identical coordinates `hQuasiFermiEnergy=-4.999999939039e+00 eV` and `hQuasiFermiPotential=+4.999999939039 V`.
- DERIVED local separation `EFp-Ev = +0.252508468101 eV` (about 9.77 kBT at 300 K), compatible with locally suppressed mobile hole density under nondegenerate `p ~ Nv exp((Ev-EFp)/kBT)`. Prior same-point hDensity=5.787900714824e15 cm^-3 while EBL Acceptor=3.0e17, Doping=-3.0e17, Donor=0.
- CRITICAL: 0.2525 eV is **local Ev-to-EFp energy separation, NOT EBL hole-injection barrier height**, and by itself does not establish excessive barrier, net hole-current limitation or explain low device J. Need compare spatial Ev and EFp plus region boundaries, transport/current density and possibly EQ state before cause conclusion. pGaN MgMinus output interpretation remains separate unresolved concern.
- NEXT READ-ONLY: use SVisual Probe on same finished TDR at verified `Clean_pGaN(GaN)` X=0.05um Y=1.0um for numerical `ValenceBandEnergy` and `hQuasiFermiEnergy`; then compare regional gaps, and align Ev/QF spatial profiles. No SWB input, TCAD run, or CAL changes.

## 2026-10-10 ~21:48 KST — JuSubin Clean_EBL hole quasi-Fermi energy point probe (OBSERVED SVisual screenshot)

- Worker 주수빈: finished `JUSUBIN_FAST_HALF_5V_TEST/n2_des.tdr` (NtSide=0 nominal 5V), SVisual Probe at (X=0.13 um, Y=1.0 um, Z=0) in verified `Clean_EBL(AlGaN)`: `hQuasiFermiEnergy=-4.999999939039e+00 eV` and `hQuasiFermiPotential=+4.999999939039e+00 V` shown in Probe Var Values. These are opposite-sign representations; do not equate the absolute EFp value to hole barrier height.
- Previous identical point: `AcceptorConcentration=3.000000e17 cm^-3`, `DonorConcentration=0`, `DopingConcentration=-3.000000e17 cm^-3`, `hDensity=5.787900714824e15 cm^-3`.
- NEXT read-only: in same Probe coordinate and Clean_EBL Zone, scroll Var Values to `ValenceBandEnergy` and capture numerical eV value; then calculate `hQuasiFermiEnergy-ValenceBandEnergy` only as local energetic separation (not entire interfacial injection barrier). To evaluate EBL injection obstacle compare Ev and EFp across pGaN/EBL/MQW coordinates/cutline after alignment. No code, parameter, saved solver output, or CAL job changed.

## 2026-10-10 — 5V reference SVisual qualitative band/carrier screening completed; stop repetitive GUI work (OBSERVED / DECISION)

- Worker 이택규 submitted final SVisual screenshot of JUSUBIN_FAST_HALF_5V_TEST n2_des.tdr, existing C1 cutline at lateral Y≈2um, vertical X=0–0.4um. Two variables selected: eDensity and hDensity, simultaneously plotted log scale Y 1e6–1e20 cm^-3. p-side holes dominate (red), n-side electrons dominate (green), MQW multi-peak density profiles show both carriers in different narrow wells/regions. **Colors inferred from previously displayed hDensity, legend not visible; figures approximate.** These are expected general p/n trends and insufficient to identify injection bottleneck alone.
- Previous GUI session also recorded Ec, Ev, eQuasiFermiEnergy, hQuasiFermiEnergy in same cutline at 5V. User requested stopping repeated screen tasks ('언제까지 해야해'); AI agreed SVisual qualitative screening is **complete for now**, no more incremental GUI screenshots requested. This is not a validated physical baseline, nor proof of cause behind exceptionally low nominal 5V current density.
- Next decision work: summarize existing data, identify which exact numeric region/voltage-loss values would discriminate polarization/EBL/contact/MQW injection hypotheses; focus original 5V TDR and actual model. Avoid repetitive manual plotting, unnecessary long simulations, FAST rerun or CAL editing.

## 2026-10-10 ~21:43 KST — EBL Ev and EFp same-point probe next
- The saved 5V NtSide0 SVisual hQuasiFermiEnergy center C1 plot has been zoomed X=0–0.4um, multiple upper-stack energy steps OBSERVED. Next read-only: Tools→Probe on existing n2_des (not C1 curve), X=0.13um,Y=1.0um, verify Zone Clean_EBL(AlGaN), obtain exact hQuasiFermiEnergy and ValenceBandEnergy in Var Values at identical coordinates; then compare pGaN/EBL/MQW and model barrier, without equating local energy offset with transport activation energy. No source or CAL changes.

## 2026-10-10 — JuSubin upper-stack Ev cutline completed
- Observed 5V NtSide0 SVisual ValenceBandEnergy vertical C1 cutline zoomed to X=0–0.4 um; Ev is strongly nonuniform near Clean_EBL/MQW. Barrier magnitude and hole transport root cause are not yet established.
- Next read-only: retain screenshot, select C1 then hQuasiFermiEnergy, verify legend and 0–0.4um axis, capture graph. No TCAD edits or CAL interruption.

## 2026-10-10 ~21:36 KST — 5V ValenceBandEnergy C1 cutline plotted, awaiting upper-layer zoom (OBSERVED SVisual Screenshot)

- Worker: 주수빈. In saved completed NtSide=0 5V `JUSUBIN_FAST_HALF_5V_TEST/n2_des.tdr`, created existing-type vertical C1 line at internal Y≈1 um and confirmed right 1D `Cutline_Y Plot` legend **`ValenceBandEnergy(C1(n2_des))`**. Full-depth 1D X axis spans ~0–4.5 um, while upper-stack Ev varies sharply near X<0.3 um. The broad plot is not sufficiently resolved for EBL injection barrier assignment.
- NEXT read-only UI: right 1D plot X Axis Properties: Min=0 Fixed, Max=0.4 um Fixed, Log off; keep Energy/Y axis unchanged; capture pGaN/EBL/MQW resolved band edges, and then overlay/compare `hQuasiFermiEnergy` at same C1 to evaluate hole-transport barrier hypotheses. Do not infer barrier magnitude from screenshot before clear zoom and layer boundaries. Existing observation: EBL X=0.13 um/Y=1um 5V Acceptor=3e17, Donor=0, Net=-3e17, hDensity=5.787900714824e15 cm^-3; root cause remains UNRESOLVED.
- No SWB/SDE/SDevice file changes or live CAL job actions.

## 2026-10-10 ~21:33 KST — 5V ValenceBandEnergy 2D field visible; vertical cutline pending (OBSERVED SVisual screenshot)

- Worker 주수빈 opened existing finished `JUSUBIN_FAST_HALF_5V_TEST/n2_des.tdr` NtSide0 5V in SVisual, selected `ValenceBandEnergy` in Scalars and activated its 2D field. Color-bar range approximately -5.66219 to +0.421554 eV. The 2D cross-section contains near-top pGaN/EBL/MQW transitions, but this picture alone does **not** measure valence-band barrier height or establish cause of EBL hole deficit.
- Prior exact Clean_EBL(AlGaN) Probe X=0.13um, Y=1um: Acceptor=3e17, Donor=0, Doping=-3e17, hDensity=5.787900714824e15 cm^-3 at 5V. Distinct pGaN Mg ionized-field semantics remain unresolved.
- Next read-only GUI: create same center-interior vertical X-direction Cutline at Y=1.0um used previously, with `ValenceBandEnergy` field selected on C1 so 1D curve appears. Then X-axis range 0–0.4um and compare `hQuasiFermiEnergy` on same cutline. Need confirm band-edge peak, local coordinates and quasi-Fermi alignment before barrier physics interpretation. No TCAD code/results/jobs changed.

## 2026-10-10 ~21:29 KST — JuSubin 5V Clean_EBL net doping and donor Probe confirmed (OBSERVED, PHYSICS CAUSE UNRESOLVED)

- Worker 주수빈 provided SVisual Probe screenshot of saved, completed `JUSUBIN_FAST_HALF_5V_TEST/n2_des.tdr`, NtSide=0, 5V endpoint. Coordinates `X=0.13 um,Y=1.0 um,Z=0`; Zone `Clean_EBL(AlGaN)`.
- **New directly observed:** `DonorConcentration = 0.000000000000e+00 cm^-3`; `DopingConcentration = -3.000000000000e+17 cm^-3`. Prior screenshots **same point**: `AcceptorConcentration=3.000000000000e17 cm^-3`, `hDensity=5.787900714824e15 cm^-3`.
- EBL effective acceptor input and signed net doping agree with nominal acceptor=3e17 / donor=0. The local 5V mobile hole density is ~51.8x lower than effective acceptor doping, so this is NOT evidence that SDE EBL dopant is missing/misassigned. It may reflect a space-charge/polarization/heterojunction/bias effect; **no single mechanism or bad EBL design is proven from one local point**. Kou literature nominal hole concentration is not interchangeable with 5V local electron/hole density.
- Next **read-only** on same existing TDR: vertical cutline across pGaN/EBL/MQW (Y=1.0 um), inspect `ValenceBandEnergy` and `hQuasiFermiEnergy` plus local hole density to investigate effective hole-injection barrier. Start by checking availability of `ValenceBandEnergy` in Data Selection; no new solver jobs nor model changes. Existing MgMinus custom mapping versus effective net doping is a SEPARATE unresolved item.

## 2026-10-10 — EBL acceptor present, next check net doping
- Read-only next: on JuSubin 5V_TEST SVisual Clean_EBL X=0.13,Y=1.0um (Acceptor=3e17, hDensity≈5.7879e15), probe DopingConcentration and DonorConcentration. Do not change baseline or running CAL. Later 0V/band profile to assess hole injection.

## 2026-10-10 ~21:22 KST — JuSubin EBL dopant versus free-hole check
- Clean_EBL 5V SVisual Probe at X=0.13 µm Y=1.0 µm yielded hDensity 5.787900714824e15 cm^-3 (OBSERVED), about 52x under nominal literature reference 3e17. Before attributing to incorrect input doping, read `AcceptorConcentration`, `DopingConcentration`, `DonorConcentration` at same EBL position in existing 5V TDR; then inspect additional EBL points and band edge/polarization if needed. Preserve original and separate running CAL job.

## 2026-10-10 ~21:17 KST — Same-point n1 mesh vs 5V net doping directly compared (OBSERVED SVisual screenshots; ionization-field interpretation unresolved)

- Worker 주수빈 opened `JUSUBIN_FAST_HALF_5V_TEST/n1_msh.tdr` and used SVisual Probe at X=0.05 um, Y=1.0 um, Z=0; Zone `Clean_pGaN(GaN)`.
- **Direct initial mesh Probe**: `DopingConcentration = -9.590000000000e18 cm^-3`; `NDopantActiveConcentration = 0`; `PDopantActiveConcentration = 0` (Mg is a separate pMagnesium species). Two screenshots of identical panel provided; count as one observation.
- **Existing previous finished 5V n2 Probe at same coordinates**: `DopingConcentration≈-3.000317924998e17 cm^-3`; `hDensity≈+3.000342790006e17 cm^-3`; `pMagnesiumActiveConcentration=9.59e18 cm^-3`; `pMagnesiumMinusConcentration=9.59e18 cm^-3`; `AcceptorConcentration=9.59e18 cm^-3`; `DonorConcentration=0`.
- Initial nominal net doping and final effective net doping are demonstrably distinct, and SDevice log previously confirmed `IncompleteIonization` and explicit Nnet recomputation. The ratio |Nnet(final)|/|Nnet(mesh)|≈0.0313 is **NOT independently established as the Mg ionization fraction**, because exported MgMinus still equals MgActive while net doping is much lower. Actual species charge/output semantics need validation. Single-point target match is not spatial, EBL or 0V calibration.
- No SDE/SDevice codes, numerical parameters, or CAL job modified. Suggested next step: check whether effective ionized acceptor field `AccepMinusConcentration` can be obtained or verify custom pMagnesiumMinus output behavior in same saved 5V run; preserve this as UNRESOLVED. Optionally proceed to EBL point-by-point hole-density checks once scope clarified.

## 2026-10-10 ~21:15 KST — Initial mesh stores active Mg but not MgMinus (OBSERVED SVisual SCREENSHOT)

- Worker 주수빈 opened `JUSUBIN_FAST_HALF_5V_TEST/n1_msh.tdr` in SVisual. Shown scalar dataset fields: `DopingConcentration`, `NDopantActiveConcentration`, `PDopantActiveConcentration`, `X`, `Y`, `pMagnesiumActiveConcentration`, `xMoleFraction`. **No `pMagnesiumMinusConcentration` exists in the initial mesh field list.** The active Mg plot range reaches `9.59e18 cm^-3`. Mesh elements=138194, points=65513.
- This verifies nominal Mg input was propagated to initial mesh; one cannot calculate initial-to-final evolution of `MgMinus` because n1_msh does not contain that field. Absence of MgMinus on mesh does NOT itself indicate incomplete ionization disabled or incorrect.
- More direct next read-only test: SVisual Probe `DopingConcentration` on `n1_msh.tdr` at Clean_pGaN X=0.05um,Y=1.0um, compare signed net doping with already observed final n2_des at same point (≈-3.0003179e17 cm^-3). This specifically tests numerical Nnet recalculation through SDevice; does not by itself validate MgMinus output mapping. Also compare initial pMagnesiumActive at this coordinate if useful.
- Do not change TCAD source, mesh or running separate CAL model.

## 2026-10-10 ~21:10 KST — Mg ionized species mapping directly found in datexcodes (OBSERVED screenshot; SEMANTIC INCONSISTENCY UNRESOLVED)

- Worker 주수빈 obtained read-only datexcodes species configuration: `pMagnesiumConcentration, pMagnesiumChemicalConcentration` block contains `doping = acceptor( active = pMagnesiumActiveConcentration; ionized = pMagnesiumMinusConcentration )` (displayed near lines 13022–13034). `pMagnesiumMinusConcentration` label near 13037: “pMagnesium- concentration (incomplete ionization)”. Separate `pMagnesiumActiveConcentration` field label near 13011 says substitutional Mg concentration. Screenshot does not expose the filename header, so the exact searched file path/effective runtime mapping provenance is not yet individually established.
- Earlier completed 5V NtSide0 `JUSUBIN_FAST_HALF_5V_TEST/n2_des.tdr` Probe, Clean_pGaN X=0.05um,Y=1.0um: pMagnesiumActive=9.59e18, pMagnesiumMinus=9.59e18, AcceptorConcentration=9.59e18, DonorConcentration=0, DopingConcentration≈-3.0003179e17, hDensity≈3.0003428e17 cm^-3. These apparent mismatched magnitudes require explanation: `ionized` mapping identifies the intended field but alone cannot prove `pMagnesiumMinusConcentration` has been dynamically updated to the effective ionized-density value in exported 5V TDR. Cannot declare Mg 100% ionized, fraction 3.1%, or doping calibration confirmed.
- Next read-only check: compare same Mg Minus field in initial `n1_msh.tdr` versus final `n2_des.tdr` at identical Clean_pGaN point, if both are exposed; check whether solver's `AccepMinusConcentration` is available. If still unresolved, document blocker and separately validate EBL (candidate X≈0.135um Y=1.0um, confirm region). Do not modify baseline nor running CAL.

## 2026-10-10 ~21:09 KST — datexcodes check command shell mismatch
- JuSubin login shell rejects bash for-loop syntax (`for: Command not found`, `f: Undefined variable`). Re-run custom pMagnesium datexcodes search via single-line `bash -c '...'` wrapper to obtain actual file mappings. If blank, locate effective datexcodes file before any ionization interpretation. Do not modify SDevice inputs or the ongoing CAL job.

## 2026-10-10 — Mg ionized field mapping check
- Observed 5V_TEST n2 runtime Mg parameters (E_0=0.2 alpha=8e-9 g4 Xsec1e-14). Next read-only check project and system datexcodes mapping for pMagnesiumActive/Minus, and whether AccepMinusConcentration output exists. MgMinus interpretation unresolved. Do not change inputs or rerun.

## 2026-10-10 ~21:02 KST — Mg ionization region scopes verified, species semantics next
- OBSERVED: pp2_des.cmd confirms `IncompleteIonization` for `Clean_pGaN` and `DmgL_pGaN` with species `pMagnesiumActiveConcentration`; DmgL trap `Conc=0`; Plot explicitly requests pMagnesiumActive/Minus. Still unresolved: why exported MgMinus=9.59e18 but net doping/hDensity≈3e17 at single 5V pGaN point.
- NEXT READ ONLY: `sed -n '810,850p' /user/semi/semi437/tmp/myproject/JUSUBIN_FAST_HALF_5V_TEST/n2_des.log` to inspect species block, then inspect actual custom species mapping and potential `AccepMinusConcentration` output; no rerun or source edit.

## 2026-10-10 ~20:59 KST — n2 effective parameter file binding confirmed from pp2_des.cmd (OBSERVED TERMINAL SCREENSHOT)

- 작업자: 주수빈. Actual read-only grep of `JUSUBIN_FAST_HALF_5V_TEST/pp2_des.cmd` showed line 22 `Parameters = "FASTC1_pp6_des.par"`, line 68 `DefaultParametersFromFile`, lines 128-129 and 137-138 `IncompleteIonization( Dopants="pMagnesiumActiveConcentration" )`, and Plot lines 456/458 `pMagnesiumActiveConcentration` and `pMagnesiumMinusConcentration`.
- The previously inspected named `FASTC1_pp6_des.par` in the same working directory has a GaN Ionization Species pMagnesiumActiveConcentration block with `E_0=0.2`, `alpha=8e-9`, `g=4.0`, `Xsec=1e-14`. The effective Node2 SDevice input explicitly REFERENCES this file despite pp6 in the filename; runtime n2 log confirms Mg incomplete ionization is enabled and net doping is recalculated. File reference established; precise resolved parameter semantics/ionized-species output remain to be validated.
- Previously Clean_pGaN 5V Probe at X=0.05/Y=1um yielded hDensity≈3.00034e17, DopingConcentration≈-3.00032e17, Acceptor=MgActive=MgMinus=9.59e18, Donor=0 cm^-3. These values are not proof of correctly calibrated ionization physics; exported MgMinus and recalculated net-doping relation remains unresolved.
- NEXT read-only: inspect `sed -n '115,145p;450,465p' .../JUSUBIN_FAST_HALF_5V_TEST/pp2_des.cmd` for region-specific Mg ionization scope and Plot fields, then if needed cross-check T-2022.03 species mapping/ionized acceptor fields. Do not change current TCAD decks nor running separate CAL simulation.

## 2026-10-10 ~20:38 KST — Runtime Mg incomplete ionization confirmed; inspect effective log scope next

- In `JUSUBIN_FAST_HALF_5V_TEST/n2_des.log`, region selected pMagnesium with incomplete ionization (422–432), Mg acceptor species (2143), Nnet recalc warning (2148) observed. The active model is confirmed but why MgMinus=MgActive=9.59e18 while net doping and holes ~3e17 at one clean pGaN point remains unclear.
- Next read-only: `sed -n '410,445p;2138,2160p' /user/semi/semi437/tmp/myproject/JUSUBIN_FAST_HALF_5V_TEST/n2_des.log`. Then inspect active parameter/species mapping if required; do not modify running CAL nor existing parent.

## 2026-10-10 ~20:35 KST — Read-only audit of Mg species output meaning
- The completed NtSide0 5V pGaN Probe now has Acceptor=MgActive=MgMinus=9.59e18, Donor=0, net doping≈-3.00032e17, hDensity≈+3.00034e17 cm^-3 at Clean_pGaN X=0.05um,Y=1.0um. Target local hole density matches, but Mg incomplete ionization interpretation remains unresolved. NEXT: inspect `JUSUBIN_FAST_HALF_5V_TEST/pp2_des.cmd` effective region scope and parameter linkage, `FASTC1_pp6_des.par` Mg ionization block, `n2_des.log` activation and net doping recalculation; preserve model. Later verify pGaN spatial and 0V concentrations, EBL separately.

## 2026-10-10 — Claude v2 independent CMP audit submitted; low-current Gate 0 prioritized (DOCUMENT-BASED REVIEW / PROPOSED)

- 작업자 이택규가 Claude 작성 `CMP MicroLED TCAD — 독립 중간 기술감사 및 연구계획 재수립 (v2)` 전문을 채팅 업로드함. **Claude의 독립 감사 의견이며 이번 메시지는 새 실험/로그가 아님.** Claude는 GitHub 기록과 구 FAST 입력은 보았으나 5V_TEST/CAL 현재 실제 pp/log/TDR을 직접 읽지 못했다고 보고함.
- Claude의 핵심 의견: JUSUBIN_FAST_HALF_5V_TEST NtSide0 5V transient 성공(~10596.76s)에도 raw I2D=1.44801646e-11 A/um, half mesa width≈2um, assumed AreaFactor1이면 nominal J≈7.24e-4 A/cm²; QW Rrad share≈0.1095%. 충분한 구동 전류·주입·IQE 검증이 **Baseline freeze 이전 Gate 0**이 되어야 함. 수치는 기존 GitHub 감사 기반이며 새 측정 아님. `not turned on` 결론은 비교대상 J–V/전류 정규화 검증 전에는 물리 가설로 남김.
- 수용 가능한 점: 5V_TEST 계산 플랫폼 보존, high-bias FAST_C1 n6 ~4.801V step-size failure는 재실행 보류, CAL n2 100ns sensitivity current reported ~4.144V accepted unverified로 관찰·중단 사용자 승인 필수; A/B 동일 J·null controls, τ sensitivity, QW와 Cedge 총 비방사, transient trap DC check, stripe vs 3D 형상 한계 분리.
- 별도 검증 필수: Claude가 제시한 활성층 외 `2.9V drop`은 단일 QW n,p, ni 가정 기반 추정이지 밴드/준페르미 지도에서 측정된 전압 분배 아님. 분극 activation/thermionic/EBL를 저전류 확정 원인으로 판단 금지. FAST half/full ~1% 동일은 4.798 vs 4.801V 단일 단자전류의 근사 보정이므로 메쉬 수렴·공간발광 정확도는 미증명. 2D stripe perimeter/area가 4um square보다 2배 작은 기하학적 사실에서 실제 SRH 2배 과소평가를 단정할 수 없음. 1D pilot 분 단위/10월23일 초록 데드라인/수치 PASS 기준은 Claude의 제안이며 별도 확인 필요.
- 우선순위 제안: **S0 원본 5V_TEST 결과의 구동 전류/J 및 potential/band/quasi-Fermi 분포 점검(기존 TDR)** → **S1 EBL doping/polarization/thermionic interpretation 및 재결합 영역별 전류 회계** → 원인 가설이 분리되면 기존 소자 보존한 별도 소형 1D/pilot 설정 검토(사용자 승인 전 미실행) → NtSide0/1e18 동일 J → A/B. CAL은 보고서의 임의 시간·전압 임계치만으로 중단 결정하지 않음.
- 서버/SWB/코드/CAL 변화 없음. Claude에게 직접 메시지 보내지 않음.

## 2026-10-10 20:21 KST — Inspect pGaN Mg-minus exported species before declaring calibration

- At Clean_pGaN X=0.05,Y=1.0 um, Probe `hDensity=3.000342790006e17` whereas `pMagnesiumActiveConcentration=pMagnesiumMinusConcentration=9.59e18 cm^-3`. The one-point hole match is observed; physical incomplete Mg ionization is NOT verified by this match.
- Next READ ONLY: SVisual Probe same point for `DopingConcentration`, `AcceptorConcentration`, `DonorConcentration` and `eDensity` if present; inspect pMagnesium mapping in effective datexcodes and SDevice pp2 parameter/Physics output to resolve exported Minus field semantics. No code changes or rerun.

## 2026-10-10 — CAL n2 ~4.144 V calculating (USER-REPORTED / ACCEPTANCE UNVERIFIED)

- 작업자 이택규 직접 보고: `CMP_BASELINE_1.2.0_CAL`이 현재 약 **4.144 V 계산 중**. 직전 실제 공유 n2 로그에서 확인된 accepted 전압은 4.142 V; 이번 보고는 이전보다 약 0.002 V 높은 시도/진행으로 보이지만 **새 n2_des.log 스텝 수렴 결과는 제출되지 않아 4.144 V accepted라고 확정할 수 없음**. 5V/100ns effective 적용 모두 미확인.
- 시간당 속도, 최종 종료 예상, 근본적인 고전압 수렴 문제의 동일성은 아직 판단 불가. 현재/목표 전압 비율은 ≈82.88% *스윕 구간*일 뿐 시간 진행률 아님.
- NEXT: 기존 CAL 작업 그대로 보존, 현재/이후 `n2_des.log`의 accepted t/V, Newton 컷백, timestep, 최소 간격 경고 비교하는 읽기 전용 감시. CAL 임의 Abort·Reset·파라미터 수정하지 않음. 최근 FAST_C1 4.801 V MinStep 실패는 별도 사례.

## 2026-10-10 — Claude independent audit before CAL/FAST rerun decisions (PROPOSED)

- 이택규가 세 소자의 런타임·수렴성 차이에 대한 독립 감사와 중간 연구 로드맵 검토를 Claude에 요청할 프롬프트를 받아보려 함. Claude에 직접 보낸 것이 아니며, 사용자가 복사하여 전달할 예정.
- Claude 검토 범위: 성공한 5V_TEST(parent, 1ns), FAST_C1 n6(Failed 4.801V MinStep and Iterations15), CAL n2(100ns candidate unverified effective, last accepted ~4.142V), exact pp inputs and mesh/physics/contacts differences, GaN Mg ionization, 2D J / QW IQE physical realism, A/B prep gates.
- NEXT: audit verdict and user-supplied read-only exact active pp data reconcile first. No premature CAL Abort, FAST immediate rerun, code changes, or final physical calibration claims.

## 2026-10-10 — CAL 4V+ 수렴 불안정 우려에 따른 판단 보류 및 감시 계획 (PROPOSED)

- 작업자 이택규가 FAST_C1 n6의 약 4.801V 실패와 CAL n2의 약 4.142V 부근 반복 Newton 문제를 비교하면서 CAL 실패 위험에 대한 우려를 표시. 이후 즉시 contact 좌표 확인을 멈추고 CAL 리스크를 우선 재평가하기로 대화 방향 변경. **CAL 중단(Abort)은 요청·실행되지 않음.**
- 실제 확인: FAST_C1은 Iterations15, MinStep1e-9 하에서 Step-size too small로 실패; CAL은 최근 accepted anode 약 4.142V까지 전진했으며 후속 RHS 1.03e-3~1.09e-3 근방에서 수렴 기준 1e-3 위로 반복한 구간 관측. 이 두 계산의 근본 원인 동일 여부·CAL 최종 실패 여부·100ns 유효 적용 여부 불명.
- NEXT READ ONLY: CAL n2 실제 상태를 서로 시간 간격을 둔 두 로그로 비교. `anode` 마지막 accepted 전압뿐 아니라 BE pseudo-time, step size/retry 추세, log 수정 시각 및 solver running 여부 확인. 전진하면 유지, 정체 + 극소 스텝 반복이면 중단/짧은 pilot 분기 여부를 연구자가 결정. 5V parent를 별도 보존, FAST_C1 즉시 재실행 금지. TDR은 검증된 restart 체크포인트가 아님.

## 2026-10-10 — Half+Coarse completed 5V reference top/bottom contact placement logic verified from live pp1 (OBSERVED; actual mesh edge IDs pending)
- 작업자 이택규가 원본 `JUSUBIN_FAST_HALF_5V_TEST/pp1_dvs.cmd` lines 420–500을 실서버 출력으로 제공. SDE는 `sdegeo:define-contact-set "anode"` 및 `"cathode"`를 정의.
- Anode `sdegeo:set-contact`는 x=`x0`에서 y=`(yL+yDL)/2` 및 y=`(yDL+yC)/2`의 **두 top edge ID**를 동일 `"anode"`로 등록함. 소스 주석에 Half top consists of DmgL + Clean이라고 명시. Cathode는 x=`xb`, y=`yC/2`인 bottom n-GaN numerical/contact base edge를 `"cathode"`로 등록.
- 이 근거는 Half-device에도 양 전극이 남아 있고 top/bottom 전류 경로를 의도했음을 확인함. 하지만 `x0,xb,yL,yDL,yC` 실제 정의/수치, 접촉 edge 선택의 유효성, 기하학적 중앙대칭/측벽 위치, 최종 mesh/전류밀도 정규화는 **미검증**. 코드의 주석이나 `find-edge-id` 선언만으로 실제 경계검증 완료 주장 금지.
- 다음: `grep -nE 'define (x0|xb|yL|yDL|yC)' /user/semi/semi437/tmp/myproject/JUSUBIN_FAST_HALF_5V_TEST/pp1_dvs.cmd`의 실제 좌표 확인, SVisual 메쉬에서 contact 위치 확인. 시뮬레이션/입력 수정 없음.

## 2026-10-10 (user terminal capture, exact time unspecified) — Confirmed completed 5V half-device TDR exists (OBSERVED / READ-ONLY)

- 작업자 이택규가 실제 학교 서버에서 `ls -lh /user/semi/semi437/tmp/myproject/JUSUBIN_FAST_HALF_5V_TEST/n2_des.tdr` 실행. 출력: `-rw-r--r--. 1 semi437 semi437 16M Oct 9 14:29 .../JUSUBIN_FAST_HALF_5V_TEST/n2_des.tdr`. 완료된 NtSide=0 5V Half+Coarse baseline parent의 postprocessing 결과 파일 존재와 대략적인 크기/수정일만 **실제 확인**.
- 별도 과거 `n2_des.log`와 PLT 분석에서 해당 부모 5V Transient 종료까지 확인되었으나, **이번 ls 명령만으로 TDR 내부 데이터 완전성, electrode mesh, centerline symmetry, 5V steady state, 공정/물리 모델 타당성은 증명되지 않음**.
- NEXT (READ ONLY): 부모 `pp1_dvs.cmd`의 `sdegeo:*contact*`, `anode/cathode`, `pp2_des.cmd`의 Electrode 설정과 실제 `n1_msh.tdr`를 대조해 Half에서 양 전극 및 한쪽 sidewall과 중앙 대칭면이 존재하는지 검증. 이후 QW Rrad/RSRH/RAuger 전체 적분과 2D current normalization. 완료 parent TDR, FAST_C1 실패 로그, 실행 중 CAL 모두 원형 보존.
- GitHub 기록만 업데이트. 서버 코드 및 실행 변경 없음.

## 2026-10-10 — 이택규 Baseline-first / A·B stage-gated execution roadmap (PROPOSED; team approval pending)

- 작업자 요청: FAST_C1 실패·CAL 지연과 별도 완료된 5V Half+Coarse를 바탕으로 향후 연구 실행 계획 작성. **사용자 승인 전 계획안(PROPOSED)** 이며 소스/solver 변경 또는 연구 결론 확정 아님.
- P0 (즉시, 읽기 전용): `JUSUBIN_FAST_HALF_5V_TEST` 5V NtSide0 완성 파일/로그/원시 입력·해시/백업 보존. `GaN_PiN_Diode_FAST_C1` n6은 4.801V에서 15 Newton 회수·MinStep=1e-9로 실패: 재실행 보류, 기존 중간 TDR 활용/원인 비교. CAL n2는 마지막 실측 4.142V accepted, NtSide0 InGaN 100ns 후보: 원본 보존, 현재 상태·effective par·accepted step 추적.
- P1 (장시간 계산 전): Half-도메인 실제 anode/cathode/대칭면 및 측벽 메쉬 검토, 2D current→J 정규화, Mg/EBL 도핑과 hDensity 구분, 5V steady-state/초기입력, 극단적 낮은 전류 및 1ns QW SRH·B·C와 polarization 모델 물리성 점검. 기존 5V TDR에서 전체 QW별 Rrad/SRH/Auger와 sidewall SRH를 동일 도메인/단위로 적분해 IQE_rec workflow 입증.
- P2 (기준 소자 확정): 동일한 freeze physics+mesh에 NtSide=0 vs 1e18 defect ON/OFF 모델, 전류 인가·광재결합/전류 밀도 영향 비교; Full/Fine vs Half/Coarse 및 mesh/convergence/일반동작 확인. 100ns CAL은 자료기반의 **분리된 민감도 시험**이고 baseline 과학 검증을 대신하지 못함. 특성이 맞지 않으면 calibration gate NO-GO 유지.
- P3 (A/B): Common Baseline 동결 후 A carbon compensation edge 모델과 B localized lateral AlGaN heterobarrier를 분리 버전으로 설계. 두 프로젝트 각각 null control → SDE mesh → SDevice preprocess → short smoke/Save-Load → representative high-bias pilot → selective DOE. B vertical span/QW replacement과 2D geometry contact, A trap/compensation 정의 사전 확정. 전류밀도 동일 조건의 sidewall SRH, QW Rrad/SRH/Auger, injection/leakage, IQE_rec, Vf penalty 비교. A/B 후보를 baseline 확정 전 생산 스윕하지 않는다.
- P4: 검증을 통과한 후보만 full/fine 재검증 후 PPT/논문, 출처/수치·오류·한계·재현성 SWB-native SDE/SDevice/Parameter 입력 정리.
- 이택규 제안 역할: 수치 수렴·CAL 및 full/half 동등성/재현성, 주수빈 제안 역할: SVisual 도핑/재결합 적분과 출력 검증. **실제 분담 미확정**. 시간은 smoke/pilot wallclock 측정 이전 예측하지 않음.
- 근거: 사용자 제공 실제 pp6_des.cmd, n6 종료 로그, CAL n2 4.142V 로그; CMP/PROJECT_AB_PRE_RUN_AUDIT.md G1~G5 및 Modes 0~4, Issues #1~#6. 변경 사항: GitHub 계획 제안 기록뿐.

## 2026-10-10 (latest terminal result; exact capture time not given) — FAST_C1 n6 active MinStep/Iterations/RHSMin confirmed (OBSERVED)

- 이택규가 서버의 **실제 전처리 입력** `/user/semi/semi437/tmp/myproject/GaN_PiN_Diode_FAST_C1/pp6_des.cmd`에서 `grep -nE 'MinStep|Iterations|RHSMin'` 출력 제공. Line 766 `RHSMin=1e-3`, line 828 `Iterations=500`, line 839 `Iterations=100`, line 856 `MinStep=1e-9`, line 875 `Iterations=15`. Iterations=500/100은 별도 Solve 블록에 있으나 전체 문맥은 이번 grep만으로 직접 확인 불가. Transient BE step Newton 반복은 실제 실패 로그에서 15회 초과 후 cutback.
- FAST_C1 n6의 최종 시도 `Stepsize: 1.2174e-09 s`에 대해 Newton 실패 후 기존 로그 패턴상 0.5× cutback은 `6.087e-10 s`이며, 이는 확인된 `MinStep=1e-9 s`보다 작음. 따라서 `Step-size is too small` **수치 종료 조건은 확인됨**. 단 Newton 불안정의 근본 원인이 물성, 메쉬, Mg, 파라미터, 경계 조건 중 무엇인지는 여전히 UNRESOLVED.
- 종료 전 마지막 표기 anode=4.801E+00 V, target 5V 미도달, 2026-10-10 17:39:07 process exit. `n6_des.tdr` 생성됨에도 정상 목표 달성/재시작 checkpoint 아님. 이미 완료된 `JUSUBIN_FAST_HALF_5V_TEST` 별도 소자와 혼동 금지. CAL n2 최신 직접 기록 약 4.142V, 후속 결과 미확인.
- 다음: READ ONLY `sed -n '815,885p' /user/semi/semi437/tmp/myproject/GaN_PiN_Diode_FAST_C1/pp6_des.cmd`로 실제 Solve의 MinStep/Increment/Decrement/Iterations/Goal/Save를 정확히 구분하고, 후보 수정이나 재실행 이전에 전처리 입력과 실패 위치를 점검. 기존 FAST 및 CAL 계산파일 보존. 서버 변경 없음.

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

## 2026-10-10 — FAST_C1 min-step failure and CAL slow accepted steps (NEXT READ-ONLY)

- 작업자 이택규가 학교 서버 실제 터미널 로그 두 개 제공. FAST_C1 `GaN_PiN_Diode_FAST_C1/n6_des.log` (NtSide=0)는 반복 Newton 15회 초과 후 `Newton didn't converge, trying again with smaller timestep...` 그리고 `Finished, because... Step-size is too small.`가 나타남. 2026-10-10 17:39:07 KST 정상 프로그램 종료 메시지 `simulation finished`, `Good Bye !`, `n6_des.tdr` 쓰기 및 라이선스 반환이 있더라도 5V 목표 달성/물리적 성공이 아니라 **수치적 최소 time-step 실패**. Wallclock 525152.85s ≈145h52m32s, peak mem 5.94GB. 마지막 accepted voltage는 제공된 50줄에 없어 UNRESOLVED; 깊은 원인(물성/mesh/수치 설정) 역시 확정 불가.
- 별개 프로젝트 `CMP_BASELINE_1.2.0_CAL/n2_des.log`에서 t=0.828339→0.828343s BE step은 Newton 2회 후 `|RHS| less than 1e-3`로 accepted, 표기 anode=4.142E+00 V, total current=4.678E-14 raw. 기존 4.138V보다 약 0.004V 진전(4.142/5≈82.84% 전압 구간이지 walltime 아님). 후속 t=0.828343→0.828348s attempt은 Iteration 11까지 `RHS≈1.09e-03 >1e-03`; 스크린샷/로그가 중간에 끝나 아직 accepted/failure 미확인. 5V 완료·tau_max=100ns 실제 유효성·ETA 미확인.
- 변경: GitHub 진단 기록뿐. 학교 서버 소스, SWB, 실행 중 CAL, 완료된 `JUSUBIN_FAST_HALF_5V_TEST` 결과는 건드리지 않음.
- NEXT READ-ONLY: `grep -n 'anode ' /user/semi/semi437/tmp/myproject/GaN_PiN_Diode_FAST_C1/n6_des.log | tail -n 5` 로 FAST 마지막 성공 전압을 확인하고 n6_des.sta/err 및 버전 비교. CAL은 시간 경과 뒤 tail로 accepted t/V, `Newton didn't converge`, step-size, fatal/Good Bye 여부 확인. FAST n6 즉시 재실행 또는 MinStep/Iterations 임의 완화 금지.

## 2026-10-10 ~19:02 KST — 이택규 FAST_C1 n6 / CAL n2 로그 분리 진단 (READ ONLY)

1. 학교 서버에서 `tail -n 50 /user/semi/semi437/tmp/myproject/GaN_PiN_Diode_FAST_C1/n6_des.log`를 확인하고, failed 원인 판단이 부족하면 `n6_des.err`, `n6_des.sta`, SWB node output/exit status 확인. '빨강=failed' UI와 실제 solver fatal cause는 구분.
2. 별도로 `tail -n 50 /user/semi/semi437/tmp/myproject/CMP_BASELINE_1.2.0_CAL/n2_des.log`로 accepted t/V, cutback, job exit, Good Bye 확인. CAL status는 별도 프로젝트를 선택해 확인.
3. 로그 확보 전 두 프로젝트에서 Abort/Run/Reset/Preprocess/입력 수정 금지. 완료된 5V_TEST 기준 결과와 현재 실행 기록 보존. 이후 원인에 맞춰 하나씩 조치.

## 2026-10-10 ~18:08 KST — 주수빈 CAL n2 high-bias cutback 추적 (OBSERVED)

- 4.138V 부근 BE attempt에서 Newton 15회 후 RHS=1.21e-3>1e-3, `Newton didn't converge` 및 step cutback 확인. 새 시도 t=0.827672→0.827674 s, dt=2.8452e-6 s 시작만 확인; 전체 job failure 아님.
- PRIORITY: running source/solver/job 보존. 일정 시간 간격으로 `tail -n 40 .../CMP_BASELINE_1.2.0_CAL/n2_des.log` 비교하고 accepted t/V가 늘어나는지, reject 반복/MinStep/fatal/Good Bye 여부 확인. 출력 timestamp 및 process로 실행/정지 구분.
- 전압 82.8%가 곧 wallclock 82.8%라는 해석 금지. ETA 단정 금지, 100ns effective 적용 아직 입증 안 됨.

## 2026-10-10 ~18:07 KST — 주수빈 CAL 4.138 V 진행 인수인계 (OBSERVED)

- 최신 SWB n2 Output 화면에서 직전 accepted step 결과 anode 4.138 V(5 V 대비 전압 스윕 약 82.76%) 및 다음 BE attempt t=0.82766→0.827663 s 시작 확인. 5 V 완료 또는 다음 시도의 수렴은 미확인.
- 최우선: 진행 중 소자/설정 손대지 말고 `tail -n 40 /user/semi/semi437/tmp/myproject/CMP_BASELINE_1.2.0_CAL/n2_des.log`를 나중에 다시 확인해 accepted V·retry·fatal/Good Bye 및 종료 여부 기록.
- CAL 종료 후만: 100ns InGaN override 실제 적용증거 검증, 기준 1ns와 같은 조건 I(V)/QW SRH/Rrad/Auger 비교; 원본 및 CAL 소스 보존. 전압 진행률로 ETA 산출 금지.

## 2026-10-10 — 이택규 CAL SDevice log confirms 4.122V (OBSERVED)

- Live CAL `n2_des.log`: accepted BE step to t=0.824478s, V=4.122V, Newton RHS=7.30e-4 under threshold 1e-3, raw anode current 4.344e-14. Next BE attempt t=0.824487s only observed through iteration 5 (RHS=1.10e-3), not yet confirmed accepted. No 5V completion or actual InGaN 100ns model proof.
- Next: keep run intact; compare later log tail for progress/cutback; inspect parameter loading read-only. Do not infer remaining wallclock from ~82.45% voltage sweep.

## 2026-10-10 12:09 KST — CAL SDevice continues running in SWB (USER-REPORTED / LOG UNVERIFIED)

- Worker 이택규 reports that the previously launched `CMP_BASELINE_1.2.0_CAL` SDevice still appears **running** in SWB at ~12:09 KST on Oct 10, with no completion observed.
- Start time described as "어제 새벽 1~2시" (literally Oct 9 01:00–02:00), which would imply 34h09m–35h09m elapsed, but the same CAL project's SDE meshing was previously screenshot-confirmed completed **Oct 10 00:11:50 KST**. A **different interpretation of the date** (Oct 10 01:00–02:00) implies 10h09m–11h09m; therefore actual start date/time is **UNRESOLVED**, and must not be treated as known.
- **SWB running display is user-reported only**; there is no freshly supplied CAL `n2_des.log` or `n2_des.out`, no observed accepted BE steps/current voltage, no proof the 100ns material override was applied, and no reliable ETA. Do not call this a hang or success.
- Immediate next action **READ ONLY**: inspect `tail -n 40 /user/semi/semi437/tmp/myproject/CMP_BASELINE_1.2.0_CAL/n2_des.log` and the SWB job/experiment identity and start timestamp; compare changing accepted-voltage/current and Newton retry patterns. Keep existing run and original completed 5V parent intact; no parameter/source edits while it is running.

## 2026-10-10 — User priority: run current CAL first; defer native SWB parameter portability

- Decision by 이택규: **do not change** current CAL `Parameters="FASTC1_pp6_des.par"` to `@parameter@` yet. Perform this migration in the next new device/project for professor-facing copy/paste reproducibility. Keep already saved cloned InGaN Scharfetter 100ns custom .par.
- Immediate execute gate: in `CMP_BASELINE_1.2.0_CAL` single NtSide0 SWB experiment, run SDE to build mesh first (clone currently showed -- for tools); inspect SDE mesh/geometry success. Preprocess SDEVICE and confirm correct custom .par / InGaN lifetime override. Then run existing successful-style 0–5V Transient-BE (not failed QS), monitor convergence and verify actual log model coefficients. Existing 5V clone source is a FULL run, not a short smoke. No CAL run confirmed yet.
- Next model versions may use standard SWB SDEVICE `sdevice.par` and `@parameter@` after checking its contents. Keep current completed parent and results unchanged, check very low 2D current/J & QW recombination, eventually same-current sidewall/Full-Half validation.

## 2026-10-10 — CAL parameter integration into standard SWB editors (PROPOSED)

- For professor copy/paste reproducibility, migrate CAL cloned custom par into native `sdevice.par`, and cloned SDEVICE File entry to `Parameters="@parameter@"` only after inspecting any existing sdevice.par contents.
- Keep all custom GaN Mg, Thermionic, lattice and InGaN SRH blocks. Verify SWB preprocess ppN_des.par and effective models before short smoke; leave finished 5V parent untouched.
- Presentation handoff must contain SDE, SDEVICE, parameter inputs plus NtSide run conditions. Nothing migrated yet.

## 2026-10-10 — Separate CAL candidate ZIP created; next SWB clone and smoke (ACTIVE)

1. Download locally prepared private `CMP_BASELINE_1.2.0_CAL_INPUT_CANDIDATE.zip` via chat (only source + README; not on public GitHub). Static checked: SDE bytes identical to 5V_TEST parent; executable SDevice lines identical; GaN Mg/Lattice/Thermionic preserved; material InGaN Scharfetter tau_max electrons/holes changed to literature sensitivity 100ns. This zip is NOT an SWB importable project and is NOT Sentaurus-tested.
2. On user's workstation/SWB, use `Project > Save As > Clean Project` from completed `JUSUBIN_FAST_HALF_5V_TEST` to new `CMP_BASELINE_1.2.0_CAL`. This retains source and tool flow without copying old node outputs; preserve original project. Confirm location and tool flow.
3. Replace ONLY the new project's named `sde_dvs.cmd`, `sdevice_des.cmd`, `FASTC1_pp6_des.par` from ZIP. Check names, path, Fermi/Thermionic/Piezoelectric, NtSide=0 and param reference, SDE mesh. Do not generate `sdevice.par` from Silicon template and do not modify system MaterialDB.
4. Preprocess and audit pp deck; verify model parameter inheritance/actual changed InGaN Scharfetter logged. Make separate 0-0.3V Transient-BE smoke input from copied SDevice, since ZIP's actual Solve Goal=5.0V. Do not launch full 5V until smoke passes.
5. Then NtSide0 5V exploratory CAL sensitivity run, extract same-bias and eventually same-current charge/radiative/SRH/Auger/J; matched-condition NtSide1e18 follow-up only after its preprocess gate. Add validated intermediate spatial snapshots when going beyond the initial control.
6. Full/Half+coarse error, material realism, low J/injection, 5V steady status remain publication gates.

## 2026-10-10 — Actual 5V parent archive audit complete; CAL next experiment gate (ACTIVE)

- New detailed evidence: `CMP/reviews/BASELINE_1_2_0_CAL_AUDIT_20261010.md`. 5V parent HDF5 shows effective InGaN recombination B=2e-10 cm3/s, Auger=1e-30 cm6/s, SRH tau=1ns, exactly; Mg incomplete ionization valid in DopingConcentration via occupation factor. Raw terminal J/Areal normalization, steady-state, Full/Half/mesh and physical calibration remain unresolved.
- **FIRST read-only:** inspect local Sentaurus T-2022.03 MaterialDB `InGaN.par` recombination section and official SDevice material-specific parameter override syntax; preserve FASTC1 custom GaN Mg + lattice/thermionic definitions. Verify whether to override both Clean/DmgL InGaN regions in .par. Do not improvise syntax or mutate vendor MaterialDB.
- Then prepare *separate* `CMP_BASELINE_1.2.0_CAL` branch, isolate SRH lifetime sensitivity (100ns vs old 1ns as literature candidate, not physical fit), hold geometry/doping/polarization/Radiative/Auger/numerics and NtSide0, perform preprocess+short Transient BE smoke, then 5V run only on PASS. Check source/header discrepancy: old header falsely claims staged increments and 4/4.5/4.8/5V Saves, whereas executed deck had single Increment1.2 ramp and only final Save. Add validated within-sweep TDR snapshots/Save as needed for matched-current extraction.
- Finally make NtSide1e18 comparison at matched injected current, check current/J scaling and full/half numerical equivalence. No full A/B production before gates.

## 2026-10-09 — Naming policy confirmed; use CMP_BASELINE_1.2.0_CAL (ACTIVE)

- Naming standard: `CMP_<TYPE>_<MAJOR.MINOR.PATCH>_<TAG>`; `CMP/PROJECT_NAMING_CONVENTION.md`. Supersedes the earlier proposed `CMP_BASELINE_CAL_V1` candidate label; no SWB project renamed or created yet.
- All nine required private 5V_TEST files confirmed present by user `ls -lh`; next user action is to archive/share those actual files privately for code review (do not upload vendor source to public GitHub).
- Inspect effective InGaN recombination parameters, 2D current/AreaFactor/injection and physics before a new parameter-only branch; run short smoke before NtSide0/1e18 5V comparisons. Preserve Full/Half verification requirement and completed reference outputs.

## 2026-10-09 — CMP_BASELINE_CAL_V1 near-final candidate preparation (이택규, PROPOSED)

1. Do not delete or move the pre5V archive; user elected to retain it where it is. Preserve completed `JUSUBIN_FAST_HALF_5V_TEST` and full/fine FAST_C1 references.
2. Obtain the actual `JUSUBIN_FAST_HALF_5V_TEST` private SDE/SDevice input, effective parameter files, preprocessed decks, completed `n2_des.log` and mesh using a private chat attachment (do not upload vendor decks to public GitHub). Verify filenames/existence before archiving.
3. Read exact active physics/material mixing; verify effective InGaN SRH/Radiative/Auger parameters, current/AreaFactor convention, injection/QW carrier balance and 5V state. Continue MgMinus interpretation as an unresolved issue, not automatic proof of model failure.
4. Design `CMP_BASELINE_CAL_V1` as a distinct branch, keeping the known 5V-convergent Half+Coarse geometry, existing Mg/EBL/nGaN and trap-off references; propose only evidence-backed minimum recombination/injection-related changes. Literature sensitivity results are not experimental calibration.
5. Perform preprocess and short Transient-BE NtSide0 smoke, inspect current/recombination/numerical behavior, then run to 5V if passed. Repeat NtSide1e18 with identical calibrated physics and current conditions after trap-ON gate, maintaining same-current comparisons.
6. Before publication-grade freeze, verify Full/Half+Coarse and mesh-convergence errors, 2D current normalization, extraction robustness and steady-state adequacy. Broad Project A/B production remains NO-GO until additional gates pass.

## 2026-10-08 — 주수빈 accelerated Baseline QS smoke (PROPOSED)

1. Keep original full FAST_C1 reference runs untouched. For JUSUBIN_FAST_HALF_SWB, capture current n2 transient smoke output and if switching, stop **only** the old Node2 job in SWB.
2. Install private `sdevice_des_JUSUBIN_HALF_COARSE_QS_SMOKE.cmd` as `sdevice_des.cmd` after backup (QS anode 0→0.3 V; source SHA256 `a7281c79e7e440c6192726f4ce6edefb58f8d76ed30ec921900fee5ff5a5ec01`).
3. SWB preprocess only; verify pp2_des.cmd has `Quasistationary(`, Goal=0.3, Grid=n1_msh.tdr, NtSide=0, no executable DmgR, RHSMin=1e-3, Iterations=15.
4. Run QS 0.3V smoke; report normal completion, current consistency and wallclock. Source/static test does NOT guarantee convergence.
5. Only if QS speed/convergence are favorable, design validated staged 0→5V QS candidate and compare against full transient reference at identical bias/current including sidewall/QW recombination and trap state. Do not presume QS/transient numerical equivalence for non-equilibrium effects.

## 2026-10-08 — cmp216 Node6 terminal/runtime diagnosis (READ ONLY)

1. Verify process on current host (`ps -ef | grep '[s]device'`) and inspect relevant login history (`last -n 10 cmp216`); if SWB spawned remotely check its host/job details separately.
2. Inspect how the separate `FAST_C1_ACCOUNT_TEST` SDevice test was launched (`history | tail -n 25` where available) and logs for non-standard exit. Avoid asserting interruption cause without exit code/system evidence.
3. Do not overwrite existing log/PLT; do not stop semi437 reference runs. Decide on detached batch run only after root cause/provenance analysis.

## 2026-10-08 — 이택규 urgent optional half+bulk-coarse pilot (PROPOSED, parallel branch)

1. Without disturbing full/fine FAST_C1 references, obtain exact active SDE source (or pp1_dvs.cmd) plus copied active SDevice source / pp6_des.cmd and pp6_des.par from Workbench. Public CURRENT source may be stale.
2. Verify left/right symmetry of actual electrodes/doping/material/geometry and identify physical mesa center, full domain edge and DmgL/DmgR regions; do not guess the half-plane coordinate.
3. Create separate half-domain SDE, retaining **one intact 5nm damaged edge** and placing symmetry plane at center. Change only far-remote homogeneous n-GaN bulk/numerical n-base mesh spacing moderately (~1.5–2x candidate) while preserving MQW/EBL/heterointerface/damaged 5nm refinement.
4. SDE-only mesh + region/contact geometry check; compare current mesh element/point statistics (reference 290814 elements, 137831 points) and confirm all surviving SDevice region physics blocks are valid after removed-side region deletion.
5. Use copied baseline physics and numerical tolerances (Iterations=15, RHSMin unmodified). Run preprocess-only then short low-bias smoke; compare I_half×2 against full I at identical bias using the same depth convention, plus representative QW and edge fields. Note that combined domain/mesh branch is an exploratory speed experiment, NOT a proven numerical/physical equivalence.
6. Only if smoke is valid, run a longer pilot. Existing unresolved very-low-J and Save/Load/region-integration gates still must be resolved before publication-grade A/B production.

## 2026-10-07 — Before any Project A/B multi-day production run

1. Finish/freeze the FAST_C1 Common Baseline reference evidence.
2. Audit the exact active `pp1_dvs.cmd`, `ppN_des.cmd`, `ppN_des.par` that will be inherited by A/B; do not use stale public CURRENT as proof.
3. On an existing intermediate TDR, prove all required datasets and extraction: sidewall SRH, MQW Rrad/RAuger/IQE, carrier/current, crowding, lateral Ec/Ev, trap/polarization.
4. Confirm 2D current -> current-density normalization and freeze full-mesa area convention.
5. Project A: implement parameterized `Cedge_L/R`, explicit Cedge mesh, carbon parameters (with optional compensation slot), and a carbon-off null control.
6. Project B: decide exact AlBarrier vertical span first; then implement parameterized `AlBarrier_L/R`, xAl/wAl, lateral-interface mesh, and a clean null control.
7. Complete Save/Load smoke before relying on checkpoints.
8. Preprocess-only + short smoke for A and B.
9. Run exactly one representative pilot A and one representative pilot B; verify runtime, convergence, V(I), saved-state coverage and postprocessing.
10. Only then launch the broader DOE. See `CMP/PROJECT_AB_PRE_RUN_AUDIT.md`.

## 2026-10-06 — C2 smoke immediate handling

1. Check whether premature restart PIDs 14179/14180 are still alive; terminate them if so.
2. Keep smoke PID 13881 running.
3. Do not run Load test until smoke reaches the 0.2 V Save point and `c2smk_ckpt_0p2V*` exists.
4. Then launch exactly one check-only Load test and inspect its log.

## 2026-10-06 — D6 이후 다음 단계

1. 기존 C1 intermediate TDR restart 시도는 종료.
2. Node 6/12 reference run 유지.
3. `make_c2_smoke_deck.py`로 copied `pp6_des.cmd`에서 short smoke deck 생성.
4. smoke 조건: segment1 0→0.2 V, Increment=1.2, Iterations=15; Save checkpoint 생성; segment2 0.2→0.3 V, Increment=1.05, Iterations=15.
5. smoke 완료 후 Save-generated checkpoint 파일 존재 확인.
6. 그 checkpoint를 `make_restart_deck.py --mode check`로 Load-test.
7. Save/Load smoke가 통과한 뒤에만 production C2 preprocess/launch.

## 2026-10-06 — Next: D6 Node 6 4.7 V Load gate

1. Keep Node 6/12 running.
2. CPU headroom PASS; license headroom still unknown.
3. Run D6 only in a separate scratch directory using copies of n1_msh.tdr, pp6_des.par/cmd and n6_inter_0004_des.tdr.
4. Generate a check-only restart deck; do not continue bias yet.
5. Launch as a third short SDevice job and inspect immediately for license wait or Load syntax/data error.
6. If Load succeeds, compare steady re-solve anode current at 4.7 V with the reference current around 4.7 V before allowing Option 3.
7. Decision 0 J-window remains pending; current provisional J values are far below 0.1 A/cm2.

## 2026-10-06 — D3 next: extract I(V) / provisional J(V)

1. D2 exception check CLOSED: Node 12 13/15-iteration accepted steps are real and barely meet RHSMin.
2. D3 structural gate PASS: live .plt files exist, are current, contain anode TotalCurrent, and no explicit AreaFactor is present in pp cmd/par.
3. Copy live .plt files and run iv_window.py read-only.
4. Treat J values as provisional until exact T-2022.03 2D current normalization is verified; I(V) itself is directly usable.
5. Keep Decision 0 pending until I(V)/J(V) window is inspected.
6. In parallel, perform D4 progress snapshot and D5 resource check.

## 2026-10-06 — D2 complete; inspect Node 12 exceptions, then D3

1. D2 CLOSED: cap 8 and cap 10 are not safe universal C2 settings because Node 12 has accepted 13- and 15-iteration steps.
2. Extract the exact Node 12 accepted attempts with iterations >8 from the audit CSV and confirm their bias/time/final RHS.
3. First common C2 candidate: Iterations=15 retained; Increment=1.05 is the first runtime lever.
4. Do not execute the original cap-8 C2 deck as-is.
5. Then D3: verify .plt update plus AreaFactor/2D current normalization before using current-density windows.

## 2026-10-06 — D1 complete; D2 is next

1. D1 CLOSED: current Node 6 failure is not a GMRES maxit stall; keep linear solver unchanged for first C2 candidate.
2. D2 NOW: audit full current Node 6 and Node 12 logs for accepted Newton-iteration distribution and cap-8 false rejection risk.
3. Keep both live C1 reference runs running during the audit.
4. Only if D2 shows sufficient accepted-iteration margin may FAST_C2 retain high-bias Iterations=8; otherwise use 10 or keep 15.
5. After D2 proceed to D3 current-density normalization/window check.

## 2026-10-06 — FAST_C2 immediate validation sequence (PROPOSED)

1. Keep current FAST_C1 Node 6 and FAST_C1_Copy Node 12 running; do not stop for C2.
2. D1: inspect failed/success Newton table columns to diagnose dt* mechanism.
3. D2: audit current Node 6/12 accepted-iteration distribution; Iterations=8 is allowed as a candidate only if the observed accepted-step margin remains sufficient.
4. D3: inspect .plt update and verify AreaFactor/2D normalization before using current-density values.
5. D4: measure Node 6/12 progress over fixed 1–2 h windows.
6. D5: verify CPU/license headroom before launching smoke/C2 parallel work.
7. D6: test whether existing intermediate TDR can be loaded; Option 3 is blocked unless this passes.
8. Run C2 smoke test to verify segmented global time/Goal and Save/Load syntax.
9. Only after smoke/preprocess gates pass: launch NtSide=1e18 C2 first, then NtSide=0 if resources allow.
10. Validate C2 against C1 at matched bias/current including I-V/Vf, trap charge/occupancy, sidewall SRH, QW radiative/Auger and carrier distributions.
11. Decision 0 remains TEAM DECISION PENDING: J-window analysis endpoint. Do not change the protected 5 V baseline endpoint yet.

## 2026-10-06 — Immediate runtime-first branch: half + coarse mesh

1. Keep existing FAST_C1 full Node 6/12 untouched as reference evidence.
2. Create a separate half-domain candidate centered at the mirror plane; retain one physical sidewall and matching one-sided SDevice region references.
3. Coarsen only remote/global homogeneous bulk first; preserve MQW/EBL/heterointerface/5 nm damage refinement near current resolution.
4. Build SDE mesh before any long SDevice solve and record Elements/Points plus mesh screenshots around MQW, EBL, sidewall damage, and n-GaN bulk.
5. Runtime-oriented engineering target: reduce mesh substantially from 290,814 elements; do not claim a fixed target as validated physics.
6. If only one accelerated electrical case is launched first, prioritize the nominal damaged baseline NtSide=1e18 for mechanism-relevant preliminary A/B comparisons; keep NtSide=0 as control/reference when resources allow.
7. For half-domain comparison, compare 2×half terminal current with full current (or current density); IQE itself should not be multiplied by 2.
8. Treat this branch as preliminary/screening until full-vs-half/coarse equivalence is checked at matched bias/current.

## 2026-10-06 — Deadline triage for Oct 23 abstract

1. 현재 FAST_C1 Node 6/Node 12는 자원 충돌이 없으면 계속 유지하여 full-reference evidence를 확보한다.
2. 동시에 별도 copy에서 numerical-only accelerated C2 pilot를 만든다. 기존 physics/mesh/trap/contacts는 고정한다.
3. 첫 benchmark는 full 0→5 V가 아니라 동일 초기상태/대표 bias 구간에서 Transient C1 vs DC-oriented Quasistationary/staged sweep의 convergence/runtime/I-V equivalence를 비교한다.
4. PASS 기준을 먼저 정의: matched-bias I-V, Vf, carrier distribution, SRH/radiative/Auger 및 spatial profile이 reference와 허용오차 내 일치해야 한다.
5. accelerated method가 PASS하면 Common Baseline과 A/B screening에 사용하고, 최종 대표 case만 full validation한다.
6. 초록 제출 전 목표는 모든 parameter sweep 완료가 아니라, 검증된 Common Baseline + mechanism을 보여줄 최소 preliminary A/B evidence 확보로 설정한다.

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

## 2026-10-06 — Deadline-aware publication plan

1. Keep FAST_C1 Node 6 running as the full-reference NtSide=0 case.
2. Check server capacity; if sufficient, launch NtSide=1e18 in a separate clean FAST_C1 project in parallel.
3. Do not loosen RHSMin for the publication baseline without a dedicated sensitivity study.
4. Build the next acceleration test around safer numerical levers first: staged step-growth policy / thread count / checkpointing.
5. Define the scientific operating-current window from the validated baseline.
6. Use that reduced window for broad Project A/B screening.
7. Full 0–5 V validation only for baseline, best/representative/worst A/B cases, and cases needed to establish Vf/I–V limits.
8. Perform mesh-convergence on a small representative set, not every sweep point.
9. Final paper plots/tables must come only from validated full or explicitly convergence-checked runs.

## 2026-10-06 — Quantify FAST_C1 high-bias progress rate

1. Keep FAST_C1 Node 6 running for now; it is confirmed alive at ~4.682 V and C1 Iterations=15 is active.
2. Do not infer completion ETA from the 0→4.682 V average.
3. Use a fixed recent log window to measure:
   - pseudo-time / anode-voltage advance,
   - accepted attempts,
   - rejected attempts,
   - average accepted-step wallclock,
   - average rejected-step wallclock.
4. Recalculate mV/hour from that recent high-bias window.
5. Decide whether to continue to 5 V or redesign the numerical schedule based on the measured tail rate.
6. Preserve the current run and logs; no physics changes.

## 2026-10-06 — Immediate runtime check before waiting longer

1. FAST_C1 Node 6 has been running ~41 h 48 min without a completed node by user report.
2. Before simply waiting longer, inspect current process state and the tail of FAST_C1 n6_des.out.
3. Record latest pseudo-time/anode voltage and compare with the last known point to prove forward progress.
4. Confirm C1 rejected attempts report the 15-iteration cap; if 50 still appears, stop because the intended C1 cap is not active.
5. If progress is real, estimate mV/hour from recent log intervals rather than extrapolating from the old 65.4 h run.
6. If progress has stopped or repeated cutbacks dominate with no meaningful voltage advance, reassess numerics before investing another multi-day run.
7. Keep staged A/B screening strategy; do not brute-force every parameter case over full 0→5 V.

## 2026-10-04 — Revised immediate action and staged production plan

1. Do NOT discard the currently running FAST_C1 Node 6 yet.
2. While it runs, execute read-only preprocess equivalence gate on existing pp6_des.cmd/par.
3. PASS -> continue current Node 6 as B1; FAIL -> stop and correct.
4. After one full/validated FAST reference, define the matched-current operating window used for A/B scientific comparison.
5. Use reduced-window screening for broad A/B parameter exploration.
6. Full 0→5 V runs are reserved for baseline/final representative cases and any case needed to establish I–V/Vf limits.
7. Evaluate adding true `Save` checkpoints for long runs; current `Plot(-Loadable)` snapshots cannot be used as restart checkpoints.

## 2026-10-04 — Runtime-aware A/B rollout after baseline freeze

1. Freeze FAST C1 common baseline only after NtSide=0 and NtSide=1e18 validation.
2. Project A: run one representative GaN:C case first; measure runtime, cutbacks, convergence, I-V/Vf/SRH behavior before launching a parameter sweep.
3. Project B: same approach with one representative AlGaN barrier case.
4. Only after pilot runtime is known, launch independent parameter points in parallel where resources permit.
5. Do not reduce physical validation scope solely to meet runtime; optimize numerics and scheduling instead.

## 2026-10-04 — Baseline freeze criteria

1. Stop/hold any pre-gate FAST_C1 solve.
2. Run preprocess equivalence gate.
3. Run and validate NtSide=0 B1.
4. Then run NtSide=1e18 with the same frozen C1 setup.
5. Freeze FAST_C1 as common baseline only after both cases pass.
6. Use NtSide=0 as defect-free control and NtSide=1e18 as nominal defect baseline for subsequent Project A/B comparisons.

## 2026-10-04 — Stop accidental FAST_C1 solve and audit generated deck

1. In Workbench, stop only FAST_C1 Node 6 (NtSide=0) that launched at 15:46.
2. Do not kill/modify unrelated processes.
3. After stop, confirm no FAST_C1 `sdevice` remains.
4. Preserve generated `pp6_des.cmd` and `pp6_des.par`; they are the preprocess products needed for the gate.
5. Run read-only preprocess equivalence checks against Copy x8.
6. Restart NtSide=0 B1 only after gate PASS.

## 2026-10-04 — FAST_C1 preprocess-only next

1. 원래 Copy x8 live process PID 78941은 건드리지 않는다.
2. Workbench에서 FAST_C1 프로젝트를 별도로 열고 Node 6 (NtSide=0)만 Preprocess한다.
3. Run/Solve는 누르지 않는다.
4. preprocess 완료 후 `pp6_des.cmd`, `pp6_des.par` timestamp/hash를 확인한다.
5. `fast_preprocess_check.py`로 golden-vs-C1 gate 수행.
6. PASS 후에만 NtSide=0 B1 solve를 시작한다.

## 2026-10-04 — FAST_C1 source installed; inspect Workbench status before preprocess

1. Read `.status` and `gtree.dat` in FAST_C1.
2. Confirm Node 6 is NtSide=0 and Node 12 is NtSide=1e18.
3. Confirm copied execution state will not accidentally launch/resume a solve.
4. Then preprocess Node 6 only; do not run SDevice.
5. Run `fast_preprocess_check.py`.
6. Only after gate PASS start NtSide=0 B1.

## 2026-10-04 — B0 CLOSED; begin separate FAST C1 preprocess

1. Keep live x6/x7/x8 untouched.
2. Create a separate FAST C1 Workbench project/copy.
3. Generate/install the exact C1 source from the frozen x8 source with only the transient inner Coupled `Iterations=15` change.
4. Verify C1 source SHA-256 = `f62eab51816ba21a9fba6f9d26ef39606ea76b17c2a522153d4b45ed8cf27f93`.
5. Preprocess only.
6. Run the preprocess gate:
   - golden mesh/parameter provenance preserved
   - exactly one intended executable change in SDevice: `Iterations=15`
   - no physics/trap/geometry/step-control drift
7. Only after preprocess PASS: run NtSide=0 B1 benchmark with A1'/A1''.

## 2026-10-04 — Regenerate B0 CSV using explicit Stepsize

1. Download current `sdevice_newton_audit.py` from GitHub main.
2. Run `--selftest`.
3. Rerun the copied x8 log audit to regenerate `~/CMP_B0/x8_attempts.csv`.
4. Recompute `retry_dt / rejected_dt` across all 285 rejection/retry pairs.
5. Treat a tight cluster around 0.5 as confirmation of the fixed cutback rule; do not use the old 0.478–0.522 spread.

## 2026-10-04 — FAST C1 next action after B0 PASS

1. Claude B0 review complete: C1 source unchanged; `Iterations=15` retained.
2. Before/alongside B1, verify the full B0 CSV cutback ratio `retry dt / rejected dt` across all rejection pairs. Existing raw excerpts show ~0.5, but full-CSV constancy is still pending.
3. Create a **separate** Workbench project/copy for FAST C1. Do not modify/stop live x6/x7/x8.
4. Install the exact Claude C1 source locally and verify SHA-256 `f62eab51816ba21a9fba6f9d26ef39606ea76b17c2a522153d4b45ed8cf27f93`.
5. Preprocess only and run `fast_preprocess_check.py`.
6. Require: golden SDE/parameter equivalence + exactly one intended executable change (`Iterations=15`).
7. Run NtSide=0 C1 first.
8. Compare against Copy x8 using A1'/A1'':
   - accepted steps `(t0,t1,Newton count)` and rejection points `(t0,dt)` should match over the overlap
   - ~4.33 V is the first rejected attempt where Newton count is expected to change 50 -> 15, **not** a trajectory divergence
   - every C1 rejection must report `#iterations larger than 15.`; a 50-cap message means stop
   - I-V / matched-current Vf and available snapshots should match printed precision on the observed overlap; 1e-3 / 1 mV are outer limits
   - wallclock / mV-per-hour in the high-bias bottleneck
9. Do not declare FAST baseline CONFIRMED until numerical/physical equivalence and runtime criteria pass.

## 2026-10-04 — Rerun B0 with patched real-log parser

1. Re-download `CMP/tcad/tools/sdevice_newton_audit.py` from GitHub to `~/CMP_B0/`.
2. Run `--selftest`.
3. Re-run the x8 copied-log audit with `--raw 1` and CSV output.
4. Verify parsed first rejected/accepted attempt against raw log text.
5. Use the real accepted-step iteration distribution to decide whether C1 `Iterations=15` is safe.

## 2026-10-04 — Immediate B0 action: identify real x8 log syntax

1. Do not use the current audit statistics; parser matched zero attempts.
2. Inspect the raw x8 log for the exact transient step-start wording.
3. Patch `sdevice_newton_audit.py` to the actual T-2022.03 format.
4. Validate the patched parser by comparing parsed fields against raw log rows.
5. Only then evaluate accepted-step max iterations / false rejection for N=15.

## 2026-10-04 — B0 next: raw x8 n6_des.out audit

1. Copy live x8 `n6_des.out` to a safe home/bench location.
2. Download/run `CMP/tcad/tools/sdevice_newton_audit.py`.
3. First run `--selftest`.
4. Run x8 audit with `--raw 1` and CSV output.
5. Manually compare parser output with the raw Newton table.
6. Determine accepted-step max iteration and whether N=15 would create false rejections.
7. Send B0 output to Claude for independent interpretation before C1 execution.

## 2026-10-04 — FAST C1 immediate next action: B0 read-only audit

1. Do **not** launch FAST C1 yet.
2. Copy the active/reference x8 `pp6_des.cmd` and `n6_des.out` to a safe analysis location.
3. Inspect preprocessed settings:
   `grep -n -i "Iterations\\|RHSMin\\|CheckRhsAfterUpdate\\|NotDamped" pp6_des.cmd`
4. Run Claude `sdevice_newton_audit.py` on the copied x8 log with `--raw 1`.
5. Manually verify parser output against the raw Newton table before trusting any statistics.
6. Resolve why project records show ~50 Newton iterations while Synopsys 2022 training documents a default cap of 20 for ramped solves.
7. Confirm that no accepted x8 step requires >15 iterations.
8. Only after B0 passes: create/preprocess separate `GaN_PiN_Diode_FAST_C1`; keep live x6/x7/x8 untouched.
9. Acceptance targets remain provisional until baseline repeatability / actual A-B effect scale is known.

## 2026-10-04 — Immediate: hand golden source to Claude

1. Claude project에서 작업자 `이택규`로 시작.
2. exact file `Copy_x8_sd_fdiv_des.cmd` 첨부.
3. Claude에게 `CMP/prompts/CLAUDE_FAST_BASELINE_IMPLEMENTATION.md`를 읽고 그대로 구현 업무를 수행하도록 지시.
4. Claude는 attached source hash를 golden SHA-256과 확인.
5. Claude가 complete FAST_BASELINE source + diff + Workbench 적용법 + short benchmark plan을 작성.
6. live Copy x8은 수정하지 않음.
7. full proprietary source는 public GitHub에 commit하지 않음.

## 2026-10-04 — FAST v0.1 short benchmark

- Copy x8 live directory는 수정하지 않는다.
- 별도 Workbench copy/project에서 FAST v0.1을 시험한다.
- 첫 후보의 유일한 solver change는 transient inner Coupled `Iterations=15`.
- full DOE 전에 short benchmark로 다음을 비교:
  1. accepted/rejected Newton iterations
  2. high-bias timestep cutback pattern
  3. wallclock per accepted/rejected step
  4. I-V/current at matched bias
  5. spatial result availability
- 결과가 numerical tolerance 내에서 reference와 일치하면서 runtime이 개선될 때만 다음 후보로 채택.

## 2026-10-04 — CORRECTION: begin FAST code now; clean-account reproduction is a later freeze gate

- 작업자: 이택규
- 상태: DECISION / CORRECTION
- Copy x8 golden reference source/hash freeze가 완료되었으므로 numerical-only FAST_BASELINE 코드 작성과 short benchmark를 지금 시작한다.
- clean-account reproduction을 FAST 코드 작성 전 blocker로 두지 않는다.
- 올바른 순서:
  1. Copy x8 exact source/reference freeze
  2. separate FAST_BASELINE code/project 생성
  3. Newton iteration/cutback policy를 첫 numerical-only change로 short benchmark
  4. Copy x8과 결과 등가성 확인
  5. 필요 시 staged bias/MaxStep, ErrRef, far-field mesh를 하나씩 추가 benchmark
  6. 최종 FAST deck 후보가 확정되면 JuSubin/LeeTaekGyu clean-account reproduction gate 수행
  7. 그 뒤 Project A/B production runs 시작
- 기존 x6/x7/x8 live directories는 수정하지 않는다.
- Common Baseline physics/Nt/Et/sigma/5 nm damage width는 변경하지 않는다.

## 2026-10-04 — Next: clean-account reproduction gate

- Copy x8 golden snapshot/hash freeze 완료.
- 이제 이택규 clean account에서 새 Workbench project를 생성하고 exact frozen source를 가져온다.
- full multi-day solve는 아직 시작하지 않는다.
- preprocess / early initialization까지만 실행 후 golden reference와 비교:
  - sd_fdiv_des.cmd revision
  - pp1_dvs.cmd
  - pp6_des.cmd
  - pp6_des.par
  - n1_msh.tdr hash + mesh statistics
- unexplained difference가 하나라도 있으면 long run 시작 금지.
- 모두 일치/설명 가능할 때 numerical-only FAST baseline branch로 이동.

## 2026-10-04 — Immediate next action: finish Copy x8 golden reference package

- 작업자: 이택규
- 상태: ACTION READY
- 기존 local package `~/CMP_REFERENCE_20261004.tgz`에는 핵심 editable SDevice source `sd_fdiv_des.cmd`가 빠져 있음.
- 먼저 Copy x8 active directory에서 exact `sd_fdiv_des.cmd`를 reference snapshot에 포함하고 SHA-256 manifest를 다시 생성한다.
- 이후에만 이택규 clean account에서 새 Workbench project를 만들고 preprocess/init 단계까지만 실행한다.
- full multi-day solve 시작 전 필수 비교:
  - original editable source revision
  - `pp1_dvs.cmd`
  - `pp6_des.cmd`
  - `pp6_des.par`
  - `n1_msh.tdr` hash + mesh statistics
  - Workbench variables/tree/scenario context
  - Sentaurus executable path / 4-thread setting
- helper: `CMP/tcad/capture_reference_snapshot.sh`
- protocol: `CMP/FAST_BASELINE_REPRO_PROTOCOL.md`
- physics baseline은 이 단계에서 수정하지 않는다.

## 2026-10-04 — Decision: leave legacy runs untouched and build a new clean FAST baseline

- 작업자: 이택규
- 상태: DECISION
- 기존 Copy x6/x7/x8 active runs은 당장 중단하지 않고 reference/history 확보용으로 그대로 둔다.
- 새 baseline은 기존 live project를 수정하지 않고, exact Copy x8 golden pair를 기준으로 새 Workbench project에서 cleanly 재구성한다.
- 새 baseline 목표:
  1. Node6 NtSide=0 / Node12 NtSide=1e18 pair 유지
  2. 동일 geometry/physics/parameter/mesh intent 유지
  3. generated/stale/cached files에 의존하지 않는 clean reproduction
  4. numerical-only runtime optimization
  5. short preprocess/init benchmark 통과 후 full run
- Claude는 이 clean FAST_BASELINE branch/project만 수정 대상으로 삼고, 기존 Copy x6/x7/x8 live directories는 건드리지 않는다.

## 2026-10-03 — overnight execution plan

### Tonight
- Keep Copy x6 running as the historical v1.1 reference because it is currently the farthest progressed.
- Keep Copy x8 running as the preferred v1.2 reference with intermediate spatial TDR saves.
- Stop/retire Copy x7 through Workbench because it is semantically duplicate with x6 for the active v1.1 calculation and less progressed.
- Do not start a new full FAST baseline tonight before the exact x8 bundle is reviewed.
- Preserve/upload `CMP_Copy8_active_20261003.tgz` for tomorrow's code audit.

### Tomorrow
1. Review exact x8 source/preprocessed cmd/par/log.
2. Create a separate FAST_BASELINE branch/copy; never edit x8 live directory.
3. First benchmark only the highest-value numerical change: Newton iteration/cutback policy.
4. Then test staged bias/MaxStep and ErrRef one at a time.
5. Only after short benchmark equivalence is confirmed, launch full 0→5 V FAST baseline.
6. Split subsequent validated runs across JuSubin and LeeTaekGyu accounts.

## 2026-10-03 — CORRECTION: abstract deadline does NOT reduce baseline validation scope

- 작업자: 이택규
- 상태: DECISION
- 사용자 결정: 초록 마감이 있어도 Common Baseline 자체의 검증 강도는 낮추지 않는다.
- 따라서 abstract fast-track은 validation 항목 삭제가 아니라 runtime 최적화, 중복 run 제거, dual-account 병렬화로 시간을 줄이는 전략으로 수정한다.

### Baseline must-have before Project A/B main sweep
1. Exact baseline source freeze and provenance.
2. FAST numerical deck validated against Copy x8 reference.
3. Defect OFF vs nominal Defect ON physical trend.
4. NtSide sensitivity: 0 / 1e17 / 1e18 / 1e19.
5. Mesa-size sensitivity: 4 / 10 / 20 um.
6. Same-current comparison for I-V/Vf, sidewall SRH, MQW radiative/IQE proxy, spatial carrier/current distribution.
7. Mesh-convergence check around the chosen production mesh.
8. Reproducibility on JuSubin and LeeTaekGyu accounts using the same frozen baseline.

### Time compression strategy
- Stop duplicate runs.
- Optimize numerics without changing physics.
- Run short convergence benchmarks before full sweeps.
- Split independent validation cases across two accounts in parallel.
- Reuse already-completed trustworthy reference outputs where provenance is exact.

### Abstract strategy
Do not claim Project A/B final optimization until baseline gate is passed. If needed, submit an abstract centered on the validated baseline + initial mechanism results while full DOE continues, but baseline itself remains fully validated.

## 2026-10-03 — ABSTRACT-DEADLINE FAST TRACK

### Deadline context
논문 초록을 2026-10 내 제출해야 하므로 validation scope를 단계화한다.

### Phase 1 — Minimum defensible baseline (immediate priority)
Goal: scientific baseline + runtime reduction sufficient to start Project A/B.
Required before A/B:
- Copy x8 exact source bundle frozen.
- Duplicate x7 retired to free resources.
- One FAST numerical candidate benchmarked against Copy x8.
- Defect OFF vs nominal Defect ON trend confirmed.
- Same-current I-V / sidewall-SRH / MQW-radiative comparison available at representative bias/current.
Not required before abstract:
- full NtSide sweep 0/1e17/1e18/1e19
- mesa 4/10/20 um sweep
- full mesh-convergence campaign
- exhaustive A/B DOE

### Phase 2 — Abstract-supporting preliminary A/B
After FAST baseline freeze:
- Run one nominal Project A condition and one nominal Project B condition.
- Compare against Defect-ON baseline at same injected current.
- Minimum evidence: Vf, integrated sidewall SRH, MQW radiative/IQE proxy, spatial current/carrier redistribution.
- If one project is delayed, abstract can be framed around baseline + one demonstrated edge-access mechanism and the second as ongoing comparative extension only if wording is accurate.

### Phase 3 — Full paper validation after abstract
Perform NtSide, mesa scaling, A/B DOE, mesh convergence, robustness, dual-account reproduction.

### Operational principle
Do not spend the abstract window on exhaustive validation. Freeze a defensible baseline quickly, collect one clear mechanism result per project, then expand after abstract submission.

## 2026-10-03 — PROPOSED fast-baseline acceptance protocol

Runtime optimization must not be accepted solely because it is faster. Compare each candidate against the Copy x8 reference with frozen physics.

Proposed numerical-equivalence checks:
- same I-V / total current trend at matched bias/current
- target-current Vf difference preferably within ~10 mV
- integrated sidewall SRH difference preferably within ~2%
- MQW radiative/IQE-proxy difference preferably within ~2%
- no qualitative change in carrier/current spatial distribution
- identical conclusions for Defect OFF vs nominal Defect ON

These are project acceptance targets, not literature-standard universal tolerances, and may be tightened after the first benchmark.

First runtime target:
- reduce week-scale runs to <=24 h if possible without losing numerical equivalence.
- observed normal accepted steps are often ~25 s while rejected high-bias steps can exceed 1000 s, so Newton-failure handling is the highest-priority lever.

## 2026-10-03 — Baseline freeze + runtime acceleration plan

### Goal
Create a baseline that is both scientifically defensible and fast enough for repeated DOE/sweeps.

### Baseline reference
- Use Copy x8 as the preferred latest reference.
- Preserve its exact running source/preprocessed input before any edits.
- Keep geometry, epitaxy, contacts, trap model, Nt/Et/sigma, recombination models, Mg incomplete-ionization setup, heterojunction physics, and output definitions frozen during runtime optimization.

### Immediate actions
1. Stop/retire Copy x7 after preserving provenance, because x6/x7 are semantically duplicate active calculations.
2. Keep one v1.1 historical reference if desired (x6) and keep x8 as the latest v1.2 reference.
3. Build a separate FAST_BASELINE branch cloned from x8; never edit the live x8 directory.
4. Optimize numerics in controlled short benchmarks, one group at a time:
   A. Newton iteration/cutback policy
   B. bias-step strategy and staged ramp
   C. ErrRef / convergence tolerance sensitivity
   D. mesh reduction only outside MQW, 5 nm sidewall damage, and heterointerfaces
5. For each candidate, compare against x8 at the same bias/current:
   - I-V / Vf
   - total current
   - integrated sidewall SRH
   - MQW radiative recombination / IQE proxy
   - spatial carrier/current distribution
   - convergence failures / cutbacks
   - wallclock per accepted step
6. Accept a faster deck only if electrical/physical outputs remain within a predefined tolerance versus the reference.
7. Once accepted, run the frozen FAST_BASELINE independently on JuSubin and LeeTaekGyu accounts before Project A/B divergence.

### Current observed runtime bottleneck
- High-bias Newton stagnation near RHS ~1e-3 causes 40–50 iteration failures, >1000 s wasted per rejected step, followed by timestep cutback.
- This is the first optimization target; output TDR saving is secondary.

## 2026-10-03 — next actions after identifying Copy x8 as latest useful baseline revision

1. Preserve the exact Copy x8 active-run bundle before any edits:
   - sd_fdiv_des.cmd
   - pp6_des.cmd / pp6_des.par
   - n1_msh.tdr hash
   - n6_des.out/log/sta/err
   - intermediate n6_inter_*.tdr inventory
2. Confirm Copy x6 vs Copy x7 source differences to document prior-revision changes.
3. Treat Copy x8 as the preferred latest reference because x7/x8 have identical source/grid/par and x8 differs only by intermediate TDR saves.
4. Copy x7 is numerically redundant with x8 for device physics; after preserving provenance, consider stopping x7 to free compute/license resources while keeping x8 running.
5. Do not stop Copy x6 until its source/grid differences vs x7 are documented and its value as historical reference is decided.
6. Create a separate numerical-optimization branch from Copy x8 exact source; do not edit the running directory in place.
7. Benchmark runtime changes with frozen physics/geometry/traps before launching another multi-day full run.

## Lee Taek Gyu — runtime optimization before another full-week baseline run (2026-10-03)

1. Recover the exact SDevice source currently/routinely used by JuSubin (Final v1.1/v1.2); do not optimize the stale GitHub CURRENT deck.
2. Capture the latest active solver output: pseudo-time, accepted/rejected steps, Newton iteration counts, timestep and wallclock per step.
3. Keep physics/geometry/trap parameters frozen.
4. Make a numerical-only benchmark branch and test, one change group at a time:
   - bias step strategy / MaxStep and staged high-bias refinement,
   - Newton iteration limit around the documented 15–20 range where applicable,
   - III-nitride ErrRef sensitivity (current stale deck 1e4 vs Synopsys example scale 1e8),
   - mesh node-count reduction only away from MQW / 5 nm sidewall / heterointerfaces.
5. Use transient as the robustness reference; test Quasistationary as an acceleration branch and accept it only if final DC observables agree within a predefined tolerance.
6. Before committing to a multi-day full run, benchmark to an intermediate bias and compare wallclock/accepted-step/convergence behavior.

## 2026-09-29 — Ju Subin next check for active Node 6

1. Leave Node 6 running for now.
2. Reopen `n6_des.out` after additional runtime and confirm pseudo-time advances beyond ~0.93255.
3. Check whether timestep recovers after successful steps or continues shrinking toward `MinStep`.
4. If pseudo-time continues increasing, keep the run; this is slow convergence, not a hang.
5. If the same pseudo-time persists for many hours or timestep repeatedly collapses without accepted progress, then diagnose solver settings/resource state before restarting.
6. Do not change NtSide, Et, sigma, geometry, or other Common Baseline physics for this runtime symptom alone.

## 2026-09-29 — Ju Subin immediate run-status check

1. Select Node 19 (the branch that appears active) in Workbench.
2. Open **Job Log** and inspect the bottom for current state, host/job ID, exit/wait messages, or continuing SDevice output.
3. Open `n19_des.out` and inspect the last 30–50 lines; note the last BE-step/time/bias and whether the file timestamp is still updating.
4. If the log is still updating and BE-step/bias increases, leave it running; the other SDevice branch can remain `waiting` until resources free.
5. If the log timestamp has not changed for many hours and the same solve line is frozen, then diagnose scheduler/license/memory/hang before any restart.
6. Do not change baseline physics or abort both branches based only on the Workbench graph.

# Next Actions

## 2026-09-28 — Highest priority sync repair

1. Recover the exact full Final SDevice v1.1/v1.2 source from JuSubin's actual user-provided file/chat.
2. Re-read `CMP/tcad/CURRENT/sdevice2_defect_on.cmd` immediately before write.
3. Replace/update CURRENT only from that exact source; do not reconstruct from Issue summaries.
4. Verify v1.2 contains intermediate visualization TDR saves near 4.0–4.975 V while leaving physics/trap/solver/0→5 V ramp unchanged relative to v1.1.
5. Then preprocess both NtSide branches and confirm fair-comparison provenance.
6. Until step 3 is complete, treat `tcad/CURRENT/sdevice2_defect_on.cmd` as stale and not authoritative for the latest JuSubin run.

---


## Ju Subin — CES2027 selection presentation priority

1. Build the presentation around the weakness identified in week 1: make the TCAD implementation path for Project A/B concrete and testable.
2. Show only verified Common Baseline evidence as completed; label full same-revision NtSide=0 vs 1e18 electrical comparison as ongoing unless it actually finishes.
3. For Project A, specify the exact structural modification, TCAD region/material/doping/trap implementation, sweep variables, and expected observables.
4. For Project B, specify the exact localized AlGaN region, composition/width sweep, heterointerface physics, and expected band/carrier/recombination observables.
5. Define shared evaluation metrics before claiming improvement: same-current comparison, sidewall SRH, MQW radiative/Auger, IQE, Vf, current crowding, carrier/current maps.
6. Use the 1주차 발표 as context only; spend presentation time on progress, implementation specificity, evidence, and next-stage experiment design.

## Ju Subin — deadline-driven plan for today

1. Apply the final SDevice fix and preprocess both NtSide=0 and 1e18.
2. Verify generated PAR files are identical and CMD differs only in NtSide-controlled trap Conc.
3. Run NtSide=1e18 only long enough to verify initialization/initial Poisson-Coupled solve proceeds without the prior immediate exit.
4. Preserve historical completed NtSide=0 as reference evidence, but do not use it as final quantitative control against the new revision.
5. Build PPT today around:
   - baseline structure/parameter provenance
   - verified geometry/doping
   - finalized common SDevice model
   - historical successful 5 V control as implementation reference
   - current-revision NtSide=1e18 startup validation
   - full same-revision NtSide=0 vs 1e18 transient comparison marked ongoing.
6. Schedule full same-revision 0/1e18 runs after the presentation deadline.


## Ju Subin — exact code edit for Mg incomplete ionization

- Delete global:
```
IncompleteIonization(
  Dopants = "pMagnesiumActiveConcentration"
)
```
- Add region-scoped activation to `Clean_pGaN`, `DmgL_pGaN`, `DmgR_pGaN` only.
- Change nothing else before rerun.


## Ju Subin — freeze one baseline revision, then rerun both branches

1. Keep historical Node6 as a reference result only; do not treat it as the final control for current Node12.
2. Decide/freeze the intended final Mg incomplete-ionization formulation and parameter file.
3. Ensure the same SDevice source and same source parameter file generate both branches.
4. Preprocess NtSide=0 and NtSide=1e18 and diff CMD/PAR:
   - CMD should differ only in NtSide-controlled trap Conc.
   - PAR should be identical.
5. Then run both full simulations for the final baseline comparison.
6. A short Node12-only diagnostic run may still be used to test a crash fix, but it is not the final comparison dataset.


## Ju Subin — apply region-scoped Mg incomplete ionization

In the original SDevice source:

1. Remove from global `Physics`:
```
IncompleteIonization(
  Dopants = "pMagnesiumActiveConcentration"
)
```

2. Add to `Clean_pGaN`:
```
Physics (Region="Clean_pGaN") {
  IncompleteIonization(
    Dopants = "pMagnesiumActiveConcentration"
  )
}
```

3. In existing `DmgL_pGaN` and `DmgR_pGaN` Physics blocks, add the same `IncompleteIonization(...)` alongside the existing Traps block.

4. Do not change:
- NtSide
- Et=Ev+0.75 eV
- sigma_n=sigma_p=1e-15
- 5 nm damage geometry
- Thermionic
- Plot list

5. Re-preprocess Node12 and verify:
- no InGaN Mg incomplete-ionization missing-parameter messages
- SDevice enters initial Poisson solve.

6. If initialization succeeds, continue the 1e18 run. Final fair comparison still requires NtSide=0 and 1e18 from the same frozen source revision.


## Ju Subin — inspect Mg ionization parameter file before rerun

1. Do not rerun Node 12 again yet.
2. Open `pp12_des.par`.
3. Search for:
   - `Ionization`
   - `Magnesium`
   - `InGaN`
   - `GaN`
   - `AlGaN`
4. Capture every `Ionization { Species(...) { ... } }` block involving Mg and the material header above it.
5. Verify whether the species name is `MagnesiumActiveConcentration`, `pMagnesiumActiveConcentration`, or another internal species.
6. Verify whether InGaN has an Mg ionization parameter block.
7. Only after this, choose between:
   - correcting the selected Mg species name,
   - restricting incomplete ionization to materials with calibrated Mg parameters,
   - or adding a justified InGaN Mg ionization parameter if literature/source supports it.
8. For fair baseline comparison, once the physics deck is frozen, regenerate/rerun both NtSide=0 and 1e18 from that same source revision (or explicitly use the historical Node6 deck and reproduce its source exactly).


## Ju Subin — immediate action after reproducible Node 12 failure

1. Do not rerun Node 12 again yet.
2. Open original SDevice source `sd_fdiv_des.cmd` (not `pp12_des.cmd`).
3. Search for `NtSide`.
4. Around every match, capture any `#if/#else/#endif`, Tcl/preprocessor expression, or conditional insertion of:
   - `Thermionic`
   - `IncompleteIonization(Dopants=...)`
   - Mg Plot fields
5. Compare Node 6/12 Job Log preprocessing timestamps/source path to determine whether Node 6 is stale from an older source revision.
6. Once provenance is known, make the two branches truly identical except for trap `Conc`.


## Ju Subin — verify parameter-dependent preprocessing before any edit

1. Do **not** edit the physics yet.
2. Open the original SDevice source `sd_fdiv_des.cmd`.
3. Search for:
   - `NtSide`
   - `Thermionic`
   - `IncompleteIonization`
   - `Dopants`
   - `eQuasiFermiEnergy`
   - `pMagnesiumActiveConcentration`
   - `#if`, `#else`, `#endif` or other Workbench preprocessing expressions
4. Capture the relevant source block(s).
5. Confirm Node 6 and Node 12 Job Logs both preprocess the same source path and compare timestamps.
6. Only after identifying why NtSide changes unrelated preprocessed lines should a minimal fix be considered.


## Ju Subin — clean NtSide-only rerun (2026-09-26)

1. Edit the original SDevice source (not generated `pp12_des.cmd`).
2. Make global Physics identical to successful Node 6:
   - remove Node12-only `Thermionic` for this diagnostic rerun
   - replace `IncompleteIonization(Dopants="pMagnesiumActiveConcentration")` with plain `IncompleteIonization`
3. Make Plot identical to Node 6 by removing Node12-only:
   - `eQuasiFermiEnergy`
   - `hQuasiFermiEnergy`
   - `pMagnesiumActiveConcentration`
   - `pMagnesiumMinusConcentration`
4. Preserve trap model and keep the Workbench NtSide-controlled concentration at 1e18.
5. Re-preprocess and confirm the new 1e18 preprocessed deck differs from Node 6 only in trap `Conc`.
6. Rerun only the 1e18 branch.
7. If it still fails, then diagnose the nonzero trap interaction itself.


## Ju Subin — exact Node 6 vs Node 12 deck diff next

After capturing failed Node 12:
1. Obtain successful Node 6 corresponding sections from `pp6_des.cmd`.
2. Compare line-by-line:
   - global Physics (`Thermionic`, `IncompleteIonization` syntax)
   - every trap block and Conc
   - Plot block
3. Expected fair split: only NtSide-controlled trap concentration should differ.
4. If additional differences exist, restore a true NtSide-only split before rerunning.
5. Do not change Nt/Et/sigma based solely on the incomplete-ionization warning.


## Ju Subin — highest-priority deck diff (2026-09-26)

Before changing `IncompleteIonization`, trap parameters, or solver settings:

1. Compare `pp6_des.cmd` and `pp12_des.cmd`.
2. Compare `pp6_des.par` and `pp12_des.par`.
3. Expected fair-split difference: only `NtSide`-controlled trap `Conc` values (0 vs 1e18).
4. Pay special attention to:
   - global `IncompleteIonization`
   - QW/InGaN region-specific Physics blocks
   - Mg doping species references
   - parameter-file includes/overrides
   - trap blocks for DmgL/R_QW1~QW4
5. If CMD/PAR are otherwise identical, investigate why nonzero traps activate the InGaN incomplete-ionization failure path.
6. If additional differences exist, fix deck drift first.


## Ju Subin — compare failed Node 12 against successful NtSide=0 log (2026-09-26)

1. Open the successful `NtSide=0` SDevice node.
2. Open its `*_des.log`.
3. Search for `mMagnesiumActiveConcentration`.
4. Report whether the same incomplete-ionization messages for InGaN QW regions appear.
5. If they do, capture the lines immediately after them showing the successful run proceeding.
6. If they do not, compare failed/successful preprocessed parameter and command files around IncompleteIonization/material setup.
7. Use `n12_des.sta` only if the successful-log comparison is inconclusive.


## Ju Subin — after Find Error shows warnings only (2026-09-26)

1. Open Node 12 output file `n12_des.log`.
2. Go to the very bottom and capture the final 50–100 lines.
3. Search for `Error`, `Fatal`, `abort`, `exception`, `signal`, `trap`, `memory`.
4. If `n12_des.log` also ends without a clear cause, open `n12_des.sta`.
5. Keep Nt/Et/sigma/geometry unchanged until the first actual failure message is identified.


## Ju Subin — Node 12 SDevice exit(1) next step (2026-09-26)

Preprocessing succeeded and SDevice itself returned `exit(1)`.

Immediate diagnostic:
1. In Node 12 Job Log, click **Find Error**.
2. Capture the exact file/line/message Workbench jumps to.
3. If it does not jump to a useful line, search `n12_des.err` for: `Error:`, `Fatal`, `Unsupported`, `invalid`, `not found`, `cannot`.
4. Only after the first explicit error line is identified should code be changed.


## Ju Subin — Node 12 wrapper exit follow-up (2026-09-26)

`n12_local.err` only reports a generic child-process abnormal exit with status 1.

Next diagnostic order:
1. Node 12 **Job Log** tab → capture bottom ~30–50 lines including exit status/command.
2. If still generic, open `n12_des.job`.
3. Check `n12_des.sta` for last stage/status.
4. Search `n12_des.err` and `n12_des.out` for: `Fatal`, `Error`, `Segmentation`, `Killed`, `signal`, `memory`, `license`, `abort`.
5. Do not rerun or change baseline physics until the actual process-exit reason is found.


## Ju Subin — Node 12 immediate diagnostic refinement (2026-09-26)

The provided `n12_des.err` view contains warnings but no explicit fatal cause, while `n12_des.out` terminates before normal completion and no TDR/PLT is visible.

Immediate order:
1. Open `n12_local.err` and capture all contents.
2. If empty/non-diagnostic, open the Node 12 **Job Log** tab and capture the bottom section with exit status.
3. If still unclear, open `n12_des.job` and inspect wrapper/exit code.
4. Only after the exact exit reason is identified, modify the minimum necessary numerical/model setting.


## Priority 0 — Ju Subin NtSide=1e18 failure diagnosis (2026-09-26)

1. Workbench에서 `NtSide=1e18` failed scenario의 SDevice node를 선택.
2. 해당 node의 `*.err`를 열어 전체 또는 첫 error/fatal message를 확보.
3. `*.out` 맨 아래 50~100줄을 확보.
4. error가 convergence인지 syntax/parameter인지 resource/solver인지 분류.
5. 실제 원인에 맞는 최소 수정만 적용.
6. 수정 전 `NtSide=0` 성공 조건과 동일한 geometry/physics baseline은 유지.


## Priority 0 — 현재 blocker 해결

### Goal
SDevice2(Node 9)의 실제 TDR output을 확인하고 SVisual2(Node 10)가 정확히 그 파일을 읽도록 연결한다.

### Steps
1. Node 9 Explorer에서 `pp9_des.cmd` 열기
2. 맨 위 `File { ... }` 블록 확인
3. 특히 preprocessed:
   - `Grid =`
   - `Plot =`
   - `Current =`
   - `Output =`
   값 기록
4. Node 9 Output Files 전체 목록에서 `.tdr` 파일명 확인
5. 실제 TDR이 존재하면 `svisual2_maps.tcl`의 `tdrfile`을 그 이름에 맞춤
6. 실제 TDR이 없다면 SDevice2의 output 생성 조건을 별도로 진단

## Parallel track — Ju Subin Common Baseline pre-run validation

### Current state
공유 프로젝트의 주수빈 채팅에서, 메인 SDevice와 관련 코드를 최종 수정했다고 사용자 보고가 있었음. 아직 최신 전체 코드 및 실행 결과는 GitHub에서 직접 검증되지 않음.

### Next steps
1. 주수빈 측 최신 전체 코드 원문을 CMP에 동기화
2. Project A/B 공통 baseline 조건에 맞는지 정적/논리 검토
3. 계산 비용을 고려해 우선 `NtSide=0` 실행
4. 우선 `NtSide=1e18` 실행
5. 두 run의 로그/결과를 비교하고 GitHub에 기록
6. 이후에만 더 넓은 Nt sweep 여부 결정

## Priority 1 — mechanism validation

TDR linkage 해결 후 SVisual2에서:
- SRH / trap-assisted recombination 관련 실제 available scalar 확인
- RadiativeRecombination
- AugerRecombination
- eDensity
- hDensity
- Current / TotalCurrentDensity
- ConductionBandEnergy
- ValenceBandEnergy
- trap occupation / concentration 관련 실제 available field 확인

**필드 이름은 SVisual 실제 목록을 기준으로 사용. 추측 금지.**

## Priority 2 — Defect OFF vs ON

동일 bias에서:
- edge recombination OFF vs ON
- radiative recombination OFF vs ON
- carrier distribution OFF vs ON
비교.

## Priority 3 — Baseline validation completion

- Nt sweep: 0 / 1e17 / 1e18 / 1e19
- mesa sweep: 4 / 10 / 20 µm
- mesh convergence
- IQE definition/volume integration 검증
- 2D Cartesian current-density normalization 확인

## Priority 4 — Freeze then branch

Common Baseline Final 통과 후에만:
- Project A Carbon High-R Edge
- Project B Localized AlGaN Lateral Heterobarrier
로 분기.


## Ju Subin immediate runtime diagnostic

1. 현재 Node 6은 화면상 진행 중이므로 18시간 경과만으로 hang으로 판정하지 않음.
2. `pp6_des.cmd`의 `Solve { ... }`에서 현재 BE/transient 구간의:
   - 최종 목표 시간 또는 ramp goal
   - `InitialStep`
   - `MinStep`
   - `MaxStep`
   - `Increment`
   - 해당 구간의 bias/ramp 설정
   을 확인.
3. 현재 관찰된 약 3564 s/step과 실제 남은 step 수로 예상 총 runtime 계산.
4. 코드 최적화/step 조정은 전체 최신 deck 확인 뒤에만 제안. Nt/Et/sigma/5 nm damage width 등 Common Baseline physics는 runtime 문제 때문에 임의 변경하지 않음.


## Ju Subin — next numerical action after runtime diagnosis

1. 현재 `pp6_des.cmd` 자체를 수정하지 말고 원본 SDevice deck의 `Transient` block을 확인한다.
2. DC baseline I–V가 목적이라면, 5 mV 고정 수준의 최대 bias increment가 실제로 필요한지 검토한다.
3. `MaxStep` 확대 또는 DC용 `Quasistationary` 전환 여부는 최신 전체 deck과 원하는 I–V 해상도/수렴 안정성을 함께 검토한 뒤 결정한다.
4. numerical stepping을 바꾸면 NtSide=0/1e18 및 이후 Project A/B 모두에 동일하게 적용하고, coarse/fine step 비교로 결과 민감도를 검증한다.
5. Nt/Et/sigma/damage width/epitaxy/doping 등 Common Baseline physics는 runtime 때문에 변경하지 않는다.


## Ju Subin — compare against prior 3-day run

현재 코드를 바로 바꾸기 전에 과거 3일 run과 아래를 1:1 비교한다.
1. old/new `Transient`: InitialStep / MinStep / MaxStep / Increment / Goal
2. old/new mesh statistics: vertices/elements 또는 total grid points/unknowns
3. old/new Physics 및 Traps: 추가 모델, 적용 region, trap density/cross section 자체가 아니라 **적용 범위와 coupling 변화**
4. old/new Math: linear solver, Iterations, Method, damping/derivative 관련 옵션
5. old/new `.out`: accepted step 당 Newton iteration 수와 failed/retry/cutback 횟수

이 비교 전에는 MaxStep 확대를 확정 조치로 적용하지 않는다.


## Ju Subin — identical-bias slowdown follow-up

1. old/current `.out` 시작부의 mesh/grid/unknown statistics를 비교.
2. old/current `pp*_des.cmd`에서 Physics/Traps와 Math/Solver block을 diff.
3. 동일 0.3834 V step의 Newton iteration 수 및 linear iterative count/time을 비교.
4. 차이가 확인되기 전 numerical step size를 먼저 변경하지 않음.


## Ju Subin — identify slow stage inside current run

1. `pp6_des.cmd` 하단 검색창에서 `Transient(`를 검색하고 Search Fwd를 반복해 등장 횟수를 센다.
2. `n6_des.out`에서 `3563.68`을 검색해 느린 step 위치로 이동한다.
3. 그 위치에서 위로 20~40줄 정도 올려 다음을 함께 확인한다:
   - `Computing BE-step from ... to ...`
   - 직전/다음 contact voltage
   - 해당 solve stage 시작을 알리는 문구
   - `NewCurrentPrefix`, `Set`, `Load`, 다른 ramp/Transient 전환 여부
4. `0.0766738`을 검색해 같은 숫자가 output에 여러 번 등장하는지도 확인한다.
5. 이 stage 식별 전에는 MaxStep, mesh, physics를 변경하지 않는다.


## Ju Subin — corrected next action after old/current confirmation

1. 과거 3일 완료 run과 현재 run의 `pp*_des.cmd`를 1:1 비교한다.
2. 우선순위:
   - Math / linear solver block
   - Physics / Traps 적용 범위
   - mesh/grid/unknown statistics
   - 동일 0.3834 V step의 Newton/linear iteration 세부 비용
3. step-control 자체는 두 run에서 동일한지 확인하되, 현재 20.1× 차이는 per-step 비용 차이로 먼저 설명해야 한다.
4. 기존 "same-run repeated Transient stage" 확인은 우선순위에서 제외.


## Ju Subin — immediate old/current deck comparison

1. 현재 slow Node 6의 `pp6_des.cmd`에서 `Conc =`를 검색해 실제 NtSide가 0인지 1e18인지 확인.
2. current도 Conc=0이면 old/current full `pp6_des.cmd`를 diff:
   - Math / ILS
   - Physics / Mobility / Recombination
   - trap region list 및 syntax
3. old/current `.out` 시작부의 grid/vertex/element/equation/unknown 통계를 비교해 mesh 변화 여부 확인.
4. current가 Conc=1e18이면 old fast deck과 직접 속도 비교를 중단하고, current NtSide=0 node와 old NtSide=0을 비교.


## Lee Taek Gyu — FAST_C2 geometry/mesh acceleration candidate (2026-10-06)

1. 현재 Node 6/12 full-reference run은 중단하지 않는다.
2. 실제 실행 중인 SDE source를 확보하여 reflect 사용 여부, centerline 좌표, contacts, trap 적용 sidewall, refinement windows를 확인한다.
3. 좌우 대칭이 확인되면 별도 FAST_C2 branch에서 half-domain을 구성한다.
4. 5 nm sidewall damage, active/heterointerface/junction, depletion/high-field 및 relevant contact edge는 fine mesh를 유지한다.
5. 이 영역에서 충분히 떨어진 homogeneous bulk만 단계적으로 coarsen한다. abrupt mesh jump는 피한다.
6. short benchmark에서 full/fine vs half/selective mesh의 element/point count, wallclock/step, I-V/current normalization, SRH/radiative/carrier/field spatial metrics를 동일 bias/physics로 비교한다.
7. equivalence를 확인하기 전에는 Common Baseline final mesh로 교체하지 않는다.


## Project B — half-domain/selective mesh constraint (2026-10-06)

- symmetric AlBarrier_L/R 구조가 유지되면 B에도 half-domain 적용 가능.
- 계산 영역 가운데 mesh를 없애지 말고, remote homogeneous bulk만 coarsen.
- B 전용 fine zones: GaN/AlGaN lateral interfaces, MQW stack, sidewall 5 nm damage, barrier/MQW corner, high-field/contact edges.
- center MQW는 radiative recombination/current crowding 평가 때문에 fine/adequate resolution 유지.
- full/fine reference 대비 lateral Ec/Ev, I-V, SRH, Rrad, Jmax/Javg equivalence 검증 필수.


## Baseline half-domain validation path (2026-10-06)

1. Physical baseline definition remains W_mesa = 4.0 µm.
2. Recover actual running SDE source and confirm mirror symmetry of geometry, doping, contacts, sidewall traps, BCs, and reflect/centerline handling.
3. Build a separate half-domain candidate representing 2.0 µm of the 4.0 µm physical mesa.
4. First keep mesh philosophy as close as possible to the full reference; validate symmetry-only change.
5. Then apply selective coarsening only to remote homogeneous bulk.
6. Compare full/fine vs half candidate: I-V/Vf, IQE, integrated SRH/Radiative/Auger, current normalization, e/h density, current density, E-field; Project B additionally lateral Ec/Ev barrier.
7. If equivalent, use the half-domain model as the common production baseline for Baseline/A/B. Keep one full/fine model as publication/reference validation evidence.


## 2026-10-09 11:30 KST priority
1. Verify completed `JUSUBIN_FAST_HALF_SWB` terminal/log evidence: final 0.3 V, normal completion, no fatal/error, output files.
2. Extract total wallclock/runtime and I-V points from the completed half+coarse transient.
3. Check the `JUSUBIN_FAST_HALF_SWB_Copy` QS smoke status/result separately.
4. Compare Half+coarse transient vs QS Copy, then against full FAST_C1 reference before adopting the fast branch for production A/B.


## 2026-10-09 — QS Copy failed sweep verification first
1. In `JUSUBIN_FAST_HALF_SWB_Copy`, inspect `tail -n 20 n2_des.plt` to establish LAST accepted anode voltage; note goal 0.3V remains UNVERIFIED after MinStep stop.
2. Inspect `grep -nE 'Step-size less|Computing step from|Finished, because' n2_des.log | tail -n 15` and QS `.err` for step cutbacks, Newton failures and underlying cause.
3. Do not infer speedup from QS 5:06:57 vs original transient 6:56:59: QS did not complete a comparable 0.3V curve.
4. Preserve Common Baseline, original transient result and QS Copy, and avoid unverified solver edits.


## 2026-10-09 — QS Copy last accepted bias determined
- 작업자: 이택규. OBSERVED from user-provided `JUSUBIN_FAST_HALF_SWB_Copy/n2_des.plt` tail and `n2_des.log` grep.
- Last recorded QS pseudo-time: 6.43487876313307E-02; last anode OuterVoltage: 1.93046362893992E-02 V (0.0193046363 V; 19.3 mV, only ~6.435% of requested 0.3 V).
- Last log attempts at t=0.0643488 to 0.0643505 then terminated `Step-size less than MinStep (step-size = 8.3986e-07)`.
- QS runtime 18417.09 s but did NOT reach goal. Cannot compare as speedup to original transient that reached 0.3 V in 25019.43 s.
- Root numerical/physics trigger not yet established. Next: inspect QS log around lines 6900-7000 and `n2_des.err`; no blind MinStep or baseline modification.


## 2026-10-09 — Next gate after QS Newton diagnostic
- QS Copy: confirmed Newton failure after 15 iterations and repeated step reduction near 19.3 mV, stopping at MinStep. Do not change common physics/mesh or rerun without numerical cause review.
- Inspect actual QS `pp2_des.cmd` Math / Solve (`RHSMin`, `Digits`, `NotDamped`, `LineSearchDamping`, `Extrapolate`, `Coupled`, QS step settings) and original transient deck for controlled diff.
- Decide whether to prioritize original successful transient reference and higher-bias/physics checks versus separate numerical-only QS solver sensitivity pilot. No speedup claim allowed.


## 2026-10-09 — QS Copy active preprocess settings checked
- OBSERVED from semi437 `JUSUBIN_FAST_HALF_SWB_Copy/pp2_des.cmd` grep supplied by Lee Taekgyu: Quasistationary begins line 589 (InitialStep=0.03, MinStep=1e-6, MaxStep=0.15). QS Coupled has `Iterations=15` line 601; Math `RHSMin=1e-3` line 510. Earlier `Coupled(Iterations=500, LineSearchDamping=1e-2)` around 570-572 appears in initial solve, another initial Coupled Iterations=100 at line 578.
- OBSERVED final QS failed Newton after 15 iterations and rejected halved step below MinStep; 0.0193046363 V last accepted. Specific nonlinear divergence trigger remains UNRESOLVED.
- Need inspect full surrounding Math/Solve 505-610 before attributing nonconvergence to damping, iteration cap, or other solver options. Avoid changing frozen Common Baseline, preserved transient results, or rerunning blindly.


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


## 2026-10-09 — Original half smoke source/mesh files confirmed, 5V copy proposed
- 작업자: 이택규. User shell `ls -lh` verified in `/user/semi/semi437/tmp/myproject/JUSUBIN_FAST_HALF_SWB`: `sdevice_des.cmd` 5.9K (Oct 8 18:36), `sde_dvs.cmd` 20K (Oct 8 17:48), `pp2_des.cmd` 5.8K (Oct 8 18:44), `n1_msh.tdr` 1.6M (Oct 8 18:08). `du -sh .` = 23M.
- OBSERVED only: these four files exist. Content/provenance and suitability for high-bias 5V have not yet been fully reviewed. Background SVisual job reported Done (no simulation failure implied).
- PROPOSED (not yet executed by user): safely copy directory with guard to `JUSUBIN_FAST_HALF_5V_TEST`, check copied SDevice source with `cmp`; next verify actual SWB project association before changing any deck or launching.
- Do not assume filesystem copy automatically creates an independently recognized SWB project; original full reference and 0.3V smoke remain protected. Never blindly replace Goal without checking FinalTime/step controls and high-bias stability.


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


## 2026-10-09 — 5V test SWB flow screenshot inspected
- 작업자: 이택규; status OBSERVED from screenshot of SWB project table.
- Screenshot visibly contains SDE and SDEVICE tool columns, one scenario row, parameter NtSide=0, and `No Variables` section. SVisual node is not visible in the cropped image.
- Project name/title bar is not shown in this crop, so cannot yet independently verify screenshot refers to `JUSUBIN_FAST_HALF_5V_TEST`, despite user's prior report that copied project opened.
- No evidence of 5V code modifications or new node execution. Next: read copied `JUSUBIN_FAST_HALF_5V_TEST/sdevice_des.cmd` lines 565-620 from user's terminal, check the editable original Solve block and bias/ramp before safe separate 5V branch changes. Do not press F7 before verified preprocess.


## 2026-10-09 — Copied 5V_TEST SDevice source Solve confirmed (OBSERVED; 5V change PROPOSED)
- Worker 이택규 provided terminal `sed -n '565,620p' sdevice_des.cmd` from `/user/semi/semi437/tmp/myproject/JUSUBIN_FAST_HALF_5V_TEST`.
- Actual copied editable Solve source is still original 0.3V transient smoke: initial Poisson Coupled 500 iterations with `LineSearchDamping=1e-2`; initial Poisson/Electron/Hole Coupled 100; `Transient(InitialTime=0.0, FinalTime=0.06, InitialStep=1e-5, MinStep=1e-9, MaxStep=1e-3, Increment=1.2, Goal{Name=anode Voltage=0.3})` and inner `Coupled(Iterations=15)`; `Save(FilePrefix="n@node@_smoke_ckpt_0p3V")`.
- PROPOSED minimal 5V feasibility trial in copy only: preserve 5V/time-unit ramp (original 0.3/0.06=5) by considering FinalTime=1.0 alongside Goal=5.0 and distinct save suffix, leaving physics/mesh and numerical controls unchanged initially. This is not an approved or executed code modification or a demonstrated solver convergence strategy.
- Must back up copy source and preflight SWB re-preprocess before Run; high-voltage numerical and physical validation remain open. Original and separate QS Copy results protected. Important: Save can occur after unsuccessful sweep, so checkpoint name alone cannot confirm 5V.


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


## 2026-10-09 — 5V_TEST backup archive validated; SDevice launch now permitted
- 작업자: 이택규; 상태: CONFIRMED archive readability from user terminal.
- At `JUSUBIN_FAST_HALF_5V_TEST`, command `tar -tzf ../JUSUBIN_FAST_HALF_5V_TEST_pre5V_20261009.tar.gz > /dev/null` completed; C-shell `echo $status` returned `0`.
- Together with prior `ls` (12M archive present), this verifies archive tar listing/readability but not an independently completed restore test. Original `JUSUBIN_FAST_HALF_SWB` and QS Copy are preserved.
- Prior pp2 preflight checked Transient FinalTime 1.0, anode Goal 5.0V, `Grid=n1_msh.tdr`, NtSide=0 `Conc=0` replacements, RHSMin=1e-3, sweep Coupled Iterations=15.
- Next permitted action: in SWB `JUSUBIN_FAST_HALF_5V_TEST`, run SDevice Node2 ONLY (F7), not SDE. User has NOT yet provided evidence that 5V job was launched. Ask for Node2 View Output once started; confirm fresh log versus inherited Oct9 01:39 copied 0.3V outputs, monitor nonlinear convergence and bias progression. 5V success/high-bias physics/IQE validation remain unverified.


## 2026-10-09 — SWB copied 5V project GUI state ambiguous; do NOT clean node yet
- 작업자 이택규. OBSERVED screenshot: SWB title/path `/user/semi/semi437/tmp/myproject/JUSUBIN_FAST_HALF_5V_TEST` (T-2022.03), copied project selected in tree, SDE and SDEVICE stages present, NtSide=0, SDE/SDEVICE cells show `--` (no unambiguous running/completed status).
- User asks whether a job is already running and whether to Clean Up Node. No actual SDevice active-process, new log, or scheduler run evidence supplied. Inherited n2_des.* files are old 0.3V smoke results copied earlier.
- Guidance: hold Clean Up Node and F7 until check; cleanup can remove copied node outputs, possibly mesh/dependency and confuse active jobs. Ask user to run `ps -fu semi437 | grep '[s]device'`, `ls -lh --full-time n2_des.log`, `tail -n 12 n2_des.log` in 5V_TEST, then decide. Also if no sdevice process, SWB Scheduler could still have queued job; inspect scheduler status before cleanup.
- Archive tar integrity was confirmed (`tar -tzf`, status 0) and 5V preprocessed source verified, but run status currently UNKNOWN, not started claim.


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


## 2026-10-09 16:40 KST — 5V SDevice runtime estimate (INFERENCE; not a measured 5V duration)
- 이택규 asked expected completion time for running `JUSUBIN_FAST_HALF_5V_TEST` 5V Transient, SWB Node2 launched at 11:33:14 on Oct9.
- Earlier 0.3V smoke: FinalTime=0.06, MaxStep=1e-3, actual wallclock 25019.43s (6h56m59s). Copied 5V test: FinalTime=1.0, same MaxStep=1e-3; the ratio of minimum accepted steps is about 16.7x (60 -> 1000). Pure linear extrapolation yields ~116h = ~4.8-4.9 days, **NOT** a confirmed or reliable ETA. Offered rough multi-day planning range 3–7+ days with possibility of early convergence failure, and higher runtime given nonlinearity and concurrent pp6/pp12.
- At 16:40 KST about 5h07m elapsed since SWB launch. Current actual 5V solver progress and ongoing job liveness UNVERIFIED; must inspect `tail -n 30 n2_des.log` in copied test before updating ETA, and confirm fresh log timestamp/current voltage. Do not invent completion date or claim guaranteed success.


## 2026-10-09 — Concept-study focus: Baseline qualification and Project A Carbon implementation
- 작업자: 이택규; USER says hands-on TCAD temporarily unavailable and requests conceptual study. Existing 5V_TEST SWB Node2 launch was observed earlier, but no new log/process evidence of current progress; do NOT assume run stopped or completed.
- CONFIRMED from CMP/PROJECT_AB_PRE_RUN_AUDIT.md and JuSubin/TIMELINE.md: 5V arrival alone is NOT a publication-ready Common Baseline. Half+coarse NtSide=0 is trap-off control; final validation requires consistent NtSide=1e18 nominal damaged reference, full-vs-half mesh/geometry and convergence checks, unbiased same-current I/Vf, MQW Rrad/RSRH/RAuger, integrated sidewall SRH and IQE/injection/current-crowding, and 2D current normalization. Common baseline parent FAST_C1 usable candidate, Project A/B production still NO-GO until gates.
- Project A 1st-stage TCAD is NOT carbon implantation process simulation. Geometry defines GaN `Cedge_L/R` immediately inside preexisting 5nm Dmg_L/R region, first test upper n-GaN under MQW; SDevice implements distinct C-related deep acceptor/trap/compensation physics (nominal literature anchor C_N approx Ev+0.9eV with variable capture cross sections), donor/compensation slot, explicit GaN region boundary meshing, A-null carbon-off control. Half domain retains one physical sidewall and one center symmetry boundary, not two Cedge regions in half representation.
- Carbon ion implantation is a possible physical fabrication option BUT not decided as exact process route and requires separate depth/lateral profile, implantation damage/activation/recovery study; don't call current Stage1 model simulated implantation or proven fabrication. Hypothesis is steering current away from sidewall to reduce SRH and improve IQE; may also increase Vf/reduce injection, not demonstrated.
- NEXT while user studies: explain C incorporation vs ion implantation and electrically compensated semi-insulating GaN:C, distinguish A mechanism-screen from future SProcess/process-realistic study; no TCAD changes requested. Once TCAD accessible review actual 5V_TEST log and baseline comparator, not rerun/cancel based on conversational assumption.


## 2026-10-09 — Project A carbon location vs existing MQW edge traps clarified
- 작업자: 이택규; user concept question: Is C placed near n-GaN rather than MQW, and did MQW have traps?
- VERIFIED from `CMP/PROJECT_AB_PRE_RUN_AUDIT.md` §4 and JuSubin TIMELINE: Stage1 Project A Cedge region is localized GaN immediately inside preexisting 5 nm physical sidewall damage, first proposed in *upper n-GaN just below MQW* (not carbon implanted in entire MQW or across full n-GaN). It is a hypothesis/parameterized model, not an executed C-device result. In half-domain one retained physical sidewall Cedge only; symmetry center has no damage.
- VERIFIED baseline trap geometry: preprocessed half-domain has 12 DmgL regions (pGaN, EBL, Barrier0–4, QW1–4, nGaN); each is sidewall-damage region with acceptor trap parameterized by `@NtSide@`. Thus yes, QW1–4 have sidewall-edge trap definitions, but not distributed through the pristine central MQWs. `NtSide=0` means declared trap concentration 0 (5V_TEST branch); nominal `NtSide=1e18 cm^-3` activates damage traps, to be validated with proper same-source test.
- IMPORTANT physics distinction: Carbon C-related deep acceptor/compensation in Cedge is NOT the existing sidewall Dmg trap. Baseline Dmg trap nominal Et=Ev+0.75eV, e/h sigma=1e-15cm2; proposed C_N literature anchor near Ev+0.9eV is independent and must not be substituted as same species without model justification. Project A causal hypothesis is current steering to lower sidewall SRH, not yet proven; C-off null, trap-on damage case and matched-current IQE metrics required.
- No TCAD code changes, no new solver/output progress evidenced. Existing 5V_TEST startup remains last live evidence.

## 2026-10-09 — After confirmed Half+Coarse 5V_TEST completion (이택규)

1. **Do not rerun or cleanup** the finished `JUSUBIN_FAST_HALF_5V_TEST` Node2; preserve `n2_des.log`, `n2_des.plt`, `n2_des.tdr`, and both `n2_5V_ckpt*.sav` files. Keep unrelated pp6/pp12 runs unchanged.
2. First non-destructive check: verify `ls -lh n2_des.plt n2_des.tdr n2_5V_ckpt_des.sav n2_5V_ckpt_circuit_des.sav`, then inspect full voltage/current curves; do **not** interpret `1.448E-11` as A or J without verifying 2D units and AreaFactor.
3. Validate output physics: MQW radiative/SRH/Auger recombination, integrated IQE components, carrier distribution, contact e/h/displacement current, operating-current plausibility; check actual `pp2_des.cmd/par` and fields.
4. Compare half/coarse `NtSide=0` with original full/fine same-trap pristine reference at matched bias/current, with symmetry ×2 handling and mesh-convergence gates; investigate why measured 5V runtime 10596.76 s differs sharply from older 0.3V smoke 25019.43 s before claiming acceleration/equivalence.
5. Next separate **nominal damage** `NtSide=1e18` branch with exact physics/source verification and short preprocess/solver gates; compare same-current I(V), sidewall SRH, MQW recombination and IQE. Project A/B production remains blocked until pre-run audit gates pass.

Evidence: user-provided Oct9 completed `n2_des.log` (anode 5.000E+00; Curve trace finished; final TDR/checkpoints saved; normal completion at 14:29:52 KST). Previous instruction to simply check if Node2 is running has been superseded.

## 2026-10-09 — Next diagnostic after verified 5V file listing (이택규)

1. In copied `JUSUBIN_FAST_HALF_5V_TEST`, preserve all `n2_*` output and checkpoint files. No re-run or cleanup.
2. Read-only parse of `n2_des.plt` 17 datasets: count complete rows, first/last anode OuterVoltage and TotalCurrent, full 0–5V curve and numerical trends. File timestamp confirms write near successful finish but full data content is unparsed.
3. Investigate missing `pp2_des.par`: in `pp2_des.cmd`, inspect preprocessed File/Parameters linkage; list actual `*.par`. `grep AreaFactor` produced no `pp2_des.cmd` match; 2D current and mesa-width normalization remain NOT CONFIRMED.
4. After IV/units sanity gate, check `n2_des.tdr` radiative/SRH/Auger fields and integrate QW, then compare full/fine vs half/coarse NtSide=0 at same current and initiate controlled nominal damaged NtSide=1e18 branch. Publication-grade A/B remains NO-GO.

Evidence: user-provided Oct9 `ls -lh --full-time`, `head -n 30 n2_des.plt`, `grep -ni 'AreaFactor' pp2_des.cmd pp2_des.par`.

## 2026-10-09 — After 1023-point Half 5V I–V output (LeeTaekGyu)

1. Preserve `JUSUBIN_FAST_HALF_5V_TEST` final PLT/TDR/checkpoint. Parsed 1023 complete 17-column DF-ISE rows, V=0 to 5V, final raw anode TotalCurrent 1.44801646079583E-11; sample shows rise after ~4V. Do not infer absolute ampere/current density or normal LED behavior yet.
2. Actual `pp2_des.cmd` Parameters target is `FASTC1_pp6_des.par` and that file exists. Read full contents plus active Physics/Plot blocks and all AreaFactor references; investigate whether radiative recombination coefficient is nonzero for GaN/InGaN and output plots have required field data.
3. Resolve effective 2D depth/mesa width and contact vs carrier/displacement current; compare physical injection/recombination and full/fine pristine counterpart at matched V/J; follow G1–G5 of `PROJECT_AB_PRE_RUN_AUDIT.md`.
4. Only after current/physics/mesh checks, test separate nominal NtSide=1e18 damage reference then freeze common baseline. A/B production remains NO-GO.

Evidence: user Oct9 awk output and `sed -n '1,65p' pp2_des.cmd` plus `find . -maxdepth 1 -type f -name '*.par'`.

## 2026-10-09 — Next after 5V Anode currents and recombination declarations (LeeTaekGyu)

1. Preserve all `JUSUBIN_FAST_HALF_5V_TEST` files/checkpoints. Last PLT record: time=1.0 V=5.0; raw anode I_disp=3.29132361382365E-18, I_e=2.78143237811134E-13, I_h=1.42020180788235E-11, I_total=1.44801646079583E-11. Displacement minor, hole-dominated **at anode**; MQW injection still unverified.
2. Global Physics includes SRH/Auger/Radiative and Plot lists associated fields. `FASTC1_pp6_des.par` has Mg ionization, Thermionic, lattice but no explicit Radiative coefficient. Confirm effective GaN/InGaN radiative material parameters via actual SDevice log/material database or official T-2022.03 docs; a field declared in Plot does not prove emission.
3. Inspect final `n2_des.tdr` directly in SVisual: look for positive, physically located `RadiativeRecombination` in each clean InGaN QW; validate units, SRH/Auger/density, regional integration; separate LED luminescence from electrical I-V. Do not claim valid IQE until rates integrated/physical checks pass.
4. Resolve 2D current units, effective AreaFactor, and appropriate full-mesa vs half-domain normalization before absolute J and matched-current comparison. Then nominal NtSide=1e18 baseline separate controlled branch; A/B production still NO-GO.

Evidence: user's last-row DF-ISE awk and `cat FASTC1_pp6_des.par`, grep of executable `pp2_des.cmd`.

## 2026-10-09 — Immediate QW-location gate after 5V SVisual Radiative map

1. OBSERVED on `JUSUBIN_FAST_HALF_5V_TEST/n2_des.tdr`: `RadiativeRecombination` scalar colorbar max=7.483e19 and min≈-7.512e-34 cm^-3 s^-1, top thin layers colored and lower bulk near zero. This proves nonzero values exist in spatial output **somewhere**; not yet tied to any named InGaN Clean_QW region.
2. SVisual GUI next (no computation change): keep scalar checked; use Data Selection `Regions` to locate `Clean_QW1`–`Clean_QW4`, zoom the upper active stack, and Probe one or more points per clean QW with region and full Radiative field label visible. Screenshot for reproducible source evidence.
3. Subsequently compare SRHRecombination/AugerRecombination and carrier densities and integrate per-QW regions; confirm optical radiative coefficient source and full/half current normalization before quoting IQE or electroluminescence. Maintain NtSide=0 pristine status; A/B NO-GO.

## 2026-10-09 — After four 5V InGaN QW positive Rrad Probes (이택규)

1. User SVisual Probes **OBSERVED** `Clean_QW1=1.836010164996e13`, `Clean_QW2=3.558921779790e12`, `Clean_QW3=8.395713573050e14`, `Clean_QW4=7.094266327897e18` cm^-3 s^-1, each one *local point* (not per-well integrated or average) with corresponding x/y logged in LeeTaekGyu timeline.
2. First next GUI test (read-only): switch SVisual scalar to `SRHRecombination` and probe `Clean_QW4` at previous x=0.245093340874, y=0.58321731303, then `AugerRecombination` at the same coordinate, preserving the Rrad reference; repeat QW1–QW3 when workflow validated. Beware selection point may shift; verify Probe zone each time.
3. Then integrate Rrad/RSRH/RAuger over each full active QW using validated units/mesh, compute clearly labelled recombination-based `IQE_rec`, and cross-check electrical injection, 2D current/AreaFactor and full-vs-half mesh equivalence. Do not infer IQE from one point or claim QW4 dominates total photon production.
4. Preserve completed NtSide=0 5V_TEST results; nominal damaged NtSide=1e18 baseline and A/B production gates remain pending. No rerun, no file cleanup or code change.

## 2026-10-09 — 5V_TEST local SRH Probe in Clean_QW4 (OBSERVED; not co-located with earlier Rrad)

- 이택규 supplied SVisual Probe screenshot for `n2_des` 5V test: Zone `Clean_QW4(InGaN)`; selected field `srhRecombination`; (x,y,z)=(0.244864017914, 0.599783903626, 0); SRH = `1.681637512936e+22` cm^-3 s^-1 (field units refer to same SVisual recombination output convention).
- The previous QW4 local `RadiativeRecombination=7.094266327897e+18` was probed at (x,y,z)=(0.245093340874, 0.58321731303, 0). They are in the same named region but have **different coordinates**, especially lateral y. It is invalid to form a local loss ratio or IQE from the two values without co-locating them. The high SRH number is a measured point, not evidence of whole-QW dominance.
- NEXT: in SVisual use Probe At or coordinate entry to probe `SRHRecombination` at the exact earlier QW4 Rrad coordinates and verify zone. Then measure Auger at that same point; subsequently validate spatial integrals for IQE. Preserve outputs; no solver/source modifications.

## 2026-10-09 — SVisual Probe At decimal precision limitation and workaround (OBSERVED UI / PROPOSED NEXT)

- 작업자: 이택규 reports SVisual `Probe At...` input accepts only about five decimal places; exact earlier QW4 Radiative coordinate entry is impractical. This is a GUI limitation reported by user, not a solver/data failure. No new physics measurements or code edits.
- Preferred **test**: at existing QW4 probe position uncheck `Show Only Active Field` in Probe panel to see whether `RadiativeRecombination`, `srhRecombination`, and `AugerRecombination` appear at the same Probe point; verify screenshot before claiming UI successfully exposes all fields.
- Fallback: use rounded coordinates (x=0.24509, y=0.58322, z=0) consistently for *new* Radiative, SRH, Auger probes; inspect returned coordinates and zone each time. Cannot reuse prior 12-decimal Radiative value directly with a new rounded-coordinate SRH value as a fully co-located comparison. No IQE from point probes; eventual QW integration still required.

## 2026-10-09 — QW4 co-located radiative/SRH/Auger diagnostic: local nonradiative loss dominant

1. Preserve final 5V_TEST outputs. All co-located at Clean_QW4 x=0.244864017914, y=0.651958341615, z=0: Rrad=7.103015017104e18, SRH=1.681575471039e22, Auger=1.238545872618e15, Total=1.682285896396e22 cm^-3 s^-1. Pointwise Rrad fraction ≈0.0422%: **LOCAL ONLY, NOT DEVICE IQE**.
2. Do not claim caused by sidewall traps: NtSide=0 disables defined damaged-edge traps but SRH() remains active. Inspect spatial QW and Dmg rates, actual lifetime/material physics, electron/hole density and any band/profile artifacts before parameter changes.
3. Determine total and per-QW integrated Rrad/SRH/RAuger via validated SVisual integration, then recombination IQE, V(I), current normalization and half/full equivalence; QW1–QW3 local nonradiative probes may help establish spatial trends. Publication-ready baseline and Project A/B production still pending.
4. Keep copies/reference Node6/12 processes and checkpoints untouched. See LeeTaekGyu/TIMELINE and Issue #7 for evidence.

## 2026-10-09 — Project A fabrication route feasibility questions (PROPOSED; not selected)

- Distinguish as-grown electrically active GaN:C compensation from *implant-damage-based* resistive isolation. Published As/F microLED implantation does NOT prove implanted C_N creates the same trap/compensation physics; old experimental reports show implanted-C electrical activity may be absent or damage dominated.
- Examine two non-final routes against Stage1 Cedge upper-nGaN adjacent to mesa sidewall: (A) post-mesa selective nGaN sidewall C+ angled implantation requiring pGaN/MQW height-selective protection and low-thermal-budget damage handling; (B) pre-MQW patterned upper-nGaN carbon implantation or selective C-doped growth, followed by MQW epitaxy and later mesa alignment. Quantify shadowing, alignment, damage, profile and MQW thermal constraints before adoption.
- Only after a grounded process choice: plan TCAD geometry/profile link (including C straggle, activation fraction and residual damage separately), appropriate mask-off / anneal-only / inert-ion controls, and verification by depth-profile/structural/electrical/optical experiments. Do not alter Common Baseline or launch Stage1 A/B production based on this exploratory discussion.

## 2026-10-09 — SVisual region-integrated IQE gate prioritized over more point probes

1. QW3 point in 5V_TEST: Clean_QW3(InGaN), x=0.219173763524, y=0.555622585194, Rrad=8.333611568957e14, srh=5.390114530106e19, Auger=5.79338765299e8 (per cm3 second). These are single-point diagnostics only.
2. First verified operation: keep final `n2_des.tdr` open; choose RadiativeRecombination; SVisual Tools > Integrate (∫dr), Region/Material tab choose Clean_QW3 only, Full/Complete Domain, Start Integration; screenshot Integral AND Domain units. No code edit, cleanup or rerun.
3. After confirming SVisual's exact 2D output and region selector, integrate `srhRecombination` and `AugerRecombination` in the same QW, then QW1..4 and associated `DmgL_QW*` portions as intended by full-QW physical region definition. Check sign convention and physical current normalization.
4. Compute IQE_rec as sum of *integrals* of Rrad divided by sum of all three types of integrals; local point percentages, averaging local fractions and selecting only pristine Clean wells are not device IQE. Compare NtSide=0 and nominal damaged NtSide=1e18 at matched current after model validation.

## 2026-10-09 — SVisual Field Integration QW region scope clarified (PROPOSED, pending output)

- 이택규 screenshot shows choices `Clean_QW3` and `Clean_QW3+DmgL_QW3` in Field Integration selector. For full physical QW3 recombination accounting in current Half model, select `Clean_QW3+DmgL_QW3` as a single combined group, not both it and `Clean_QW3` (would double count).
- `Clean_QW3` alone excludes the QW3 damaged sidewall; still useful later for separate core-vs-edge attribution. `NtSide=0` deactivates parameterized sidewall traps but the DmgL_QW3 geometric region still exists.
- This is a selection decision, NOT an executed/verified integral. Next capture chosen field `RadiativeRecombination`, selected group, numerical Integral/Domain and actual 2D units; verify group region membership before claiming whole-well total. Repeat same group for SRH/Auger, and other QWs before IQE computation. Keep comparison scope consistent for full/fine and damaged NtSide=1e18 branches.

## 2026-10-09 — Next after Clean_QW3 region integral and ROI '+ label' correction

1. OBSERVED 5V_TEST SVisual `RadiativeRecombination` area integral Clean_QW3 alone = 2.657110e+02 [s^-1 um^-1], domain 5.985012e-03 [um^2]. This is not combined QW3.
2. **Do NOT rely on `Clean_QW3+DmgL_QW3` as a combined 2D volume/area; likely a lower-dimensional interface label.** Locate independent `DmgL_QW3` row in Regions list, select only this, press Start Integration. Verify output lists `DmgL_QW3` under Regions of Dimension 2, capture Integral and Domain. Add independent integrals from Clean_QW3 and DmgL_QW3 after confirming nonoverlap, rather than double-counting or trusting selection highlight.
3. For each QW1..4 integrate exact bulk Clean_QW + separate DmgL_QW (in full model add DmgR_QW), for Rrad, SRH, Auger, then compute IQE_rec from sums of like-normalized integrals. Record SVisual units per um depth; verify 2D thickness and current normalization for physical optical totals.
4. No SDE/SDevice rerun or cleanup. Correct prior log saying '+' item represented combined region; label remains UNRESOLVED pending dimensional confirmation.

## 2026-10-09 — After full QW3 Half-domain Radiative integral (OBSERVED)

1. User verified standalone 2D `DmgL_QW3` Rrad Integral=0.526818 [s^-1 um^-1], domain 0.00001500002 um²; prior standalone `Clean_QW3`=265.711 [s^-1 um^-1], domain 0.005985012 um². **Sum full QW3 half-domain Rrad=266.237818 [s^-1 um^-1]**, area=0.00600001202 um². This is integrated radiative only, not IQE.
2. Next read-only SVisual integration: field `srhRecombination`; integrate both *standalone* `Clean_QW3` and `DmgL_QW3` as two separate 2D regions, confirm each output line and Total Integral/Domain. Same process with `AugerRecombination`.
3. Repeat all three rates for QW1/QW2/QW4 using standalone Clean and DmgL. Compute `IQE_rec = ΣRrad_integral/(ΣRrad+ΣRSRH+ΣRAuger)` from consistent 2D normalized integrals; do NOT average probe ratios. Then validate absolute out-of-plane normalization, NtSide=1e18 and full/fine comparison.
4. Preserve finished Node2 results and original simulations. Avoid selecting plus-named interface instead of 2D Dmg region.

## 2026-10-09 — QW3 5V SRH Dmg edge integral confirmed

- New 2D SVisual `DmgL_QW3` SRH Integral=1.655249e3 [s^-1 um^-1], Domain=1.500002e-05 um²; compare same Dmg region Rrad=0.526818. NtSide=0 trap-off condition, generic SRH() active; no causal attribution. `Clean_QW3` SRH pending.
- **Next**: Field `srhRecombination` standalone `Clean_QW3` and Start Integration; send Region of Dimension 2, Integral, Domain. Then Auger for same standalone Clean and DmgL and sum; verify normalized 2D ratio before broader 4-QW IQE. Keep current data intact.

## 2026-10-09 — QW3 DmgL Auger spatial integral measured (OBSERVED)

- 이택규 supplied direct SVisual Field Integration screenshot for completed `JUSUBIN_FAST_HALF_5V_TEST/n2_des`: `AugerRecombination` `Regions of Dimension 2: DmgL_QW3 (InGaN)`; `Integral=5.774334e-02 [s^-1*um^-1]`, `Domain=1.500002e-05 [um^2]`.
- Prior directly observed same-region 2D Radiative `0.526818`, SRH `1655.249` [s^-1 um^-1] and same Domain. Therefore DmgL_QW3 has all 3 regional integrals and SRH dominates *this segment*. At `NtSide=0`, generic SRH remains active; do NOT attribute to parameterized edge traps or infer full QW/device IQE.
- The earlier request was `Clean_QW3` SRH; user instead measured DmgL_QW3 Auger, which is useful and preserved. Still missing standalone `Clean_QW3` SRH and Auger for full QW3 radiative-vs-nonradiative integration. Clean_QW3 Radiative=265.711 [s^-1 um^-1]. NEXT: switch field `srhRecombination` + select only standalone `Clean_QW3` + Start Integration, screenshot. Then `AugerRecombination` + standalone `Clean_QW3`, repeat. No code edits or rerun.

## 2026-10-09 — QW3 integrated recombination gate completed; next QW1/QW2/QW4

1. OBSERVED via SVisual Clean_QW3 2D Integral SRH=584161.1, Auger=12.65704, Rad=265.711; DmgL_QW3 SRH=1655.249, Auger=0.05774334, Rad=0.526818, units s^-1 um^-1. Full QW3 = Rrad 266.237818, SRH 585816.349, Auger 12.71478334. `IQE_rec,QW3=0.0454256871%` from integrals only, **NOT whole-device IQE**.
2. QW3 SRH Clean region ~99.717% of integrated QW3 SRH even at `NtSide=0`; do not attribute to sidewall traps without physical validation. Audit effective SRH lifetime parameters and radiative materials DB plus carrier profiles.
3. Repeat six 2D region integrals per remaining QW: independently `Clean_QWn` and `DmgL_QWn` for Rrad/SRH/Auger, check right pane `Regions of Dimension 2` and physical domains. Avoid plus-named interfaces. After four wells, calculate device recombination-based `IQE_rec` as `ΣRrad/(ΣRrad+ΣRSRH+ΣRAuger)`; compare same-current damaged NtSide=1e18 and full/fine after pre-run gates.
4. Keep completed `JUSUBIN_FAST_HALF_5V_TEST` result files/checkpoints and existing reference jobs unchanged. No numerical/physical-source edits until validation.

## 2026-10-09 — Immediate model plausibility audit after QW3 0.0454% radiative fraction

1. **Before labeling LED nonphysical or modifying parameters**: inspect LIVE active `JUSUBIN_FAST_HALF_5V_TEST/pp2_des.cmd` Physics, region traps, solve sections, `FASTC1_pp6_des.par` (seen no explicit radiative coefficients/lifetime), and `n2_des.log` for effective radiative/SRH lifetime/material DB values, warnings, convergence and any unit factors. Treat published default values as hypotheses until active parameters confirmed.
2. Confirm electrical J(V) using 2D contact normalization, half-domain physical width and any AreaFactor; raw final terminal current 1.448e-11 in plot units may be very low. Verify QW e/h distributions at matched current (QW3 point eDensity ~1.386e14, hDensity ~4.508e11 cm^-3, NOT region representative). Check polarity, polarization, EBL/injection and existing thermionic solver.
3. Continue separate 2D Rrad/SRH/Auger integrals for all 4 QWs (Clean+DmgL) then compute recombination-based full MQW IQE (do NOT treat QW3 0.0454257% as device IQE). Distinguish lateral mesa Dmg sidewall vs vertical QW/Barrier interface, and confirm if any real interface trap was configured before blaming boundary SRH.
4. Only after physics and injection gates, compare NtSide0 vs nominal damage NtSide1e18 and full/half mesh at matched bias and same current; production A/B NO-GO until verified. No code change requested this turn.

## 2026-10-09 — QW4 complete 2D Clean+DmgL integration result and follow-up

- OBSERVED from 6 distinct 2D field-region values: Clean_QW4 Rad=38746.96, SRH=35617690, Auger=1327.983; DmgL_QW4 Rad=98.768, SRH=226496.2, Auger=2.414354 [s^-1 um^-1]. Combined QW4 Rad=38845.728, SRH=35844186.2, Auger=1330.397354, fraction IQE_rec,QW4=0.1082525242% **QW4 only**. QW3 previously 0.0454256871%.
- NEXT: QW1 and QW2 six standalone-region (Clean and DmgL) 2D integrals each; then sum all 4 wells and calculate whole-MQW recombination ratio. Keep separate field Domain verification; do not use plus-named interfaces as 2D regions.
- Critical before final Baseline: effective SRH/radiative parameters, current-density normalization, physical injection/transient state, half/coarse vs full/fine and nominal NtSide1e18 damaged sidewall comparison. Preserve existing SDevice files and results.

## 2026-10-09 — After QW2 clean/edge full 2D integrations and pp2 model grep

- QW2 full 2D Half-domain: Clean [Rad=83.3149, SRH=54645.76, Auger=1.736316] + DmgL [Rad=0.1672872, SRH=141.6049, Auger=0.003800247], [s^-1 um^-1]. QW2 sum: Rrad 83.4821872; SRH 54787.3649; Auger 1.740116247; `IQE_rec,QW2 = 0.1521382378%`. Together with QW3 0.0454256871%, QW4 0.1082525242% these are independent *QW-only* ratios; QW1 missing.
- Immediate read-only next: SVisual `n2_des` standalone 2D `Clean_QW1` and `DmgL_QW1` Rrad, SRH, Auger integrals; record six values and Domains, then full four-well recombination-based IQE as ratio of summed integrals. Do not average QW efficiencies.
- Active physics grep: pp2:68 DefaultParametersFromFile; pp2:80 SRH(), :82 Auger(), :84 Radiative; no explicit Tau/Lifetime/coeff/AreaFactor in pp2_des.cmd and FASTC1_pp6_des.par. Material database and effective parameter sources need checking; 2D terminal current normalization and injection must be verified *before* final baseline / IQE interpretation. No edit/restart needed.

## 2026-10-09 — All four MQW area integrals complete; next validation is material physics/injection (no rerun)

- QW1 Clean 2D Rrad=857.9041, SRH=77658.39, Auger=252.5448; DmgL Rrad=19.46374, SRH=496.6036, Auger=2.309115 [s^-1 um^-1], domains Clean=5.985012e-3, Dmg=1.500002e-5 um². Full QW1 Rrad=877.36784, SRH=78154.9936, Auger=254.853915; QW1-only ratio=1.1065691%.
- Full four-well Half+Coarse NtSide=0 5V 2D sums: radiative=40072.8158452, SRH=36562944.9075, Auger=1599.706168587, total=36604617.4295138, MQW recombination-based radiative fraction **0.1094747566%**. QW4 provides ~96.93785% of summed radiative integral. Do not call this experimental IQE/EQE, or an accepted baseline.
- NEXT read-only: inspect *effective* material parameters used by active `pp2_des.cmd` / `FASTC1_pp6_des.par` and SDevice log (Radiative coefficient, e/h SRH lifetimes, trap contributions in InGaN); verify 2D current normalization and J-V, carrier injection, QW electric fields and mesh dependence. Compare matched-current damaged NtSide=1e18 and full/fine only after current reference audit. Preserve output and running Node6/12 jobs. No source edit/relaunch.

## 2026-10-09 — Literature-vs-model provenance and loaded material parameters audit

- Paper/source division **confirmed in documentation**: Kou 2019 four In0.15 QWs × 3nm, five GaN barriers ×22nm, nGaN4um, EBL26nm, pGaN120nm; Wu 2023 5nm acceptor-like damaged-edge concept; Chen 2024 demonstrates actual 4x4um class microLED; JBD official 4um PIXEL PITCH, *not* known mesa width. 4um TCAD mesa and numerical n-base/nitride are **representative modeling choices**, not literal JBD geometry. No new live SDE measurement; actual Half+Coarse boundaries remain to be verified.
- From active n2_des.log grep: SRH, Radiative, Auger and default-parameter loading confirmed; GaN.par and InGaN.par loaded. The values and interpolation behavior for SRH carrier lifetimes and Radiative coefficients remain unknown. `Use Si parameters` line cannot be assigned to InGaN without log context.
- Immediate (READ-ONLY): `sed -n '264,355p' n2_des.log` and `sed -n '940,975p' n2_des.log`, plus inspecting SRH/Radiative/Auger in actual T-2022.03 MaterialDB/GaN.par / InGaN.par / InN.par. Verify live pp1_dvs.cmd actual layer thickness/mesa before claiming exact coded match. Do not edit code or accept Baseline until low SRH/IQE and current normalization are understood.

## 2026-10-09 — Terminal shell mismatch during MaterialDB grep (OBSERVED / RESOLVED COMMAND SYNTAX)

- Worker: 이택규, active `JUSUBIN_FAST_HALF_5V_TEST`. User ran requested read-only `sed -n '330,350p' n2_des.log` successfully, output includes `Without incomplete ionization`, `Use Si parameters`, `With SRH-Recombination` (without field/doping/temperature-dependent lifetimes), `With Auger-Recombination`, `With Radiative Recombination`, `Without Surface-Recombination`.
- Earlier GPT incorrectly supplied a **bash-style** `DB=...; for m in ...; do ...; done` block while the terminal is very likely `csh/tcsh`: user output `DB=...: Command not found`, `for: Command not found`, `m: Undefined variable`, `DB: Undefined variable`. Thus none of the `InGaN.par`/GaN/InN grep lines executed. This is **shell syntax**, not a Sentaurus simulation/code failure. No file writes or device restart occurred.
- Corrected next READ-ONLY single command without variables/loops: `grep -niE 'SRH|Radiative|Auger|taun0|taup0|Scharfetter' /user/tools/synopsys/sentaurus/T-2022.03/tcad/current/lib/sdevice/MaterialDB/InGaN.par | head -n 70`. Wait for actual output before interpreting default InGaN Radiative coefficient or SRH lifetimes. Check the log's `Use Si parameters` in correct surrounding device/region context rather than assume Si physics applies to InGaN. No TCAD source edits.

## 2026-10-09 — Read-only InGaN.par recombination section located (OBSERVED, values not yet inspected)

- Worker 이택규 ran csh/tcsh-compatible command in the 5V_TEST directory:
  `grep -niE 'SRH|Radiative|Auger|taun0|taup0|Scharfetter' /user/tools/synopsys/sentaurus/T-2022.03/tcad/current/lib/sdevice/MaterialDB/InGaN.par | head -n 70`
- Actual output:
  `870:Scharfetter * relation and trap level for SRH recombination:`
  `883:Auger * coefficients:`
  `884:{ * R_Auger = ( C_n n + C_p p ) ( n p - ni_eff^2)`
  `893:RadiativeRecombination * coefficients:`
  `894:{ * R_Radiative = C (n p - ni_eff^2)`
- This confirms only the **section/comment locations** in InGaN.par, **not** any numerical SRH lifetimes or Auger/Radiative coefficients. No effective QW parameter values or physical cause of low MQW radiative ratio established. Avoid claiming that parameters are absent, zero or correct merely from these comment matches.
- NEXT READ-ONLY csh/tcsh-compatible command: `sed -n '855,925p' /user/tools/synopsys/sentaurus/T-2022.03/tcad/current/lib/sdevice/MaterialDB/InGaN.par`. Inspect comments, actual material coefficients, and presence of interpolation or inherited defaults. If material file is only a ternary placeholder, inspect InN.par and GaN.par plus effective SDevice log; compare bias/carrier injection before any correction. No code changes or rerun.

## 2026-10-09 — Next check before any Baseline rerun (physics and literature validation)
1. First read only actual active `pp2_des.cmd` global/region Physics, In composition, lifetime overrides and Solve; and `n2_des.log` material model loading context plus 2D current / AreaFactor. Terminal csh/tcsh: avoid Bash variables or for-loop syntax. Do not change DB files.
2. Verify exact In0.15Ga0.85N effective SRH and Radiative parameters; InGaN.par GaAs-derived vendor defaults (taumax 1ns, rad C 2e-10) require calibration. Paper anchor Kou 2019 DOI 10.1364/OE.27.00A643 has numeric SRH 1e-7 (original inverse-seconds typo), Baek 2023 DOI 10.1038/s41467-023-36773-w uses 100ns, rad 1e-10, Auger 1e-31 but different device structure. Do not silently assume 100ns is exact actual lifetime.
3. Normalize 5V NtSide0 I_2D 1.44801646079583e-11 using verified 2D units / Half mesa width from mesh (≈2um). Provisional J≈7.24e-4 A/cm2 under A/um no scaling, far from 0.1 A/cm2 literature comparator, NOT verified. Audit electron-hole injection, Mg incomplete ionization and effective polarization, and transient final vs steady.
4. If needed after audit, separate literature-calibrated parameter branch (sensitivity 1/10/100ns as proposals) while preserving current 5V full-QW IQE_rec 0.1094747566% and original source. Short pilot first, then defect NtSide0/1e18 matched-current and Full/Half/mesh validation. Only then long runs and Project A/B.

## 2026-10-09 — Next exact active-code inspection after live model grep

- New OBSERVED pp2 lines 128/137 region `IncompleteIonization`, lines 141-361 `Traps`, `Transient=BE` at 515, `Transient(` at 585. Actual scope and numerical `Conc` unspecified; need extract before calling defect-OFF true or active Mg ionization confirmed. Plot xMolefraction at 486 is output-only until SDE composition is checked.
- Immediate csh/tcsh compatible read-only commands: `sed -n '112,175p' pp2_des.cmd` then `sed -n '505,615p' pp2_des.cmd`. Inspect active concentration in all Dmg region traps (first + expanded rest when needed), material-ionization regions, transient goal/hold, terminal current scaling.
- Preserve 5V_TEST and reference sources, audit MaterialDB effective InGaN lifetime and actual 2D current injection, then decide calibrated separate-branch short pilot; no new long-run until pre-run gates.

## 2026-10-09 — SWB Material Parameter dialog handling and JuSubin handoff tasks

- **HOLD current GUI**: SWB screenshot is `JUSUBIN_FAST_HALF_SWB` original, `Create Parameter File: sdevice.par does not exist`; `Silicon` is new-file template default. **Cancel**, do not create file or overwrite original. Completed baseline proof is separate `JUSUBIN_FAST_HALF_5V_TEST`; its live pp2 used `FASTC1_pp6_des.par` and loaded actual InGaN/GaN MaterialDB. No reason to say 5V simulation was silicon simply from this GUI.
- Proposed NEW separate branch only after source backup: copy 5V_TEST under a distinct calibration name; compare `sdevice_des.cmd` File Parameters, `FASTC1_pp6_des.par`, preprocessed `pp2_des.cmd`/par and material defaults; then `Choose Materials` → GaN, InGaN, AlGaN, Nitride (include InN only if needed); inspect generated .par and merge needed preexisting custom physics; preprocess and diff, never launch full run before preflight.
- From JuSubin Oct8: Mg/p-GaN & n-GaN doping profile unverified; half+coarse 138194/65513 built but full 290814 reference equivalence not proven; QS copy Oct9 later failed at ~0.0193 V before 0.3 V target; NtSide1e18 accelerated trap-on validation remains undone, while separate NtSide0 5V and QW1..4 integrated values now successful. C2 Save/Load reference work not proven.
- Main physic gate: uncalibrated InGaN recombination materials originally borrowed from GaAs (1ns file tau max; Radiative C2e-10); published InGaN examples use alternate 100ns, yet effective parameter and electrode current normalization unknown. MatDB copy is not calibration; correct via hypothesis-controlled literature parameter branch after audit, preserve 5V_TEST reference. Dope/profile → material provenance and 2D J → Nt0 short stable pilot → Nt1e18 same-current → Half-Full mesh convergence → A/B no GO until validated.

## 2026-10-09 — Immediate next after original FASTC1 custom .par contents verified

- Original `JUSUBIN_FAST_HALF_SWB/FASTC1_pp6_des.par`: only lattice axes, Thermionic Formula 1, GaN pMagnesiumActiveConcentration Ionization E_0 .2eV, alpha 8e-9, g4, Xsec1e-14. No InGaN-specific SRH/Auger/Radiative custom values in this copy; default material database input has uncalibrated GaAs-derived rates. However check effective QW material mixing and any regional overrides separately; do not claim original and 5V_TEST par byte-identical yet.
- NEXT user terminal (read only): `sed -n '112,175p' /user/semi/semi437/tmp/myproject/JUSUBIN_FAST_HALF_5V_TEST/pp2_des.cmd`. Confirm Mg ionization Physics scope / actual trap concentration rather than assume activation. Keep original & completed 5V_TEST intact and proceed with independent calibration after doping/J checks. SWB popup Cancel and no new sdevice.par.

## 2026-10-09 — 5V_TEST confirmed region-specific Mg and NtSide=0 trap excerpts

이택규 directly inspected the active completed 5V_TEST `pp2_des.cmd` (lines 112–175): `Clean_pGaN` and `DmgL_pGaN` explicitly enable `IncompleteIonization(Dopants="pMagnesiumActiveConcentration")`; `DmgL_pGaN` and `DmgL_EBL` trap entries are `Acceptor Conc=0, EnergyMid=0.75 eV from valence, e/h cross-section=1e-15 cm²`. This verifies local Mg ionization *model declarations* and two explicit trap-OFF regions, NOT actual Mg free-carrier/donor doping profile. All other trap region concentrations require complete deck grep (prior audit indicated 12 zero). Global log 'Without incomplete ionization' cannot override observation of region-specific code without scoping analysis. No files altered, 5V results preserved. NEXT READ-ONLY `grep -nE 'Physics \(Region=|IncompleteIonization|Traps|Conc[[:space:]]*=' /user/semi/semi437/tmp/myproject/JUSUBIN_FAST_HALF_5V_TEST/pp2_des.cmd`, then SDE doping profile and physics/current density calibration. Publication-grade baseline validation still pending.

## 2026-10-09 — After 12/12 sidewall trap concentrations verified zero

- OBSERVED in completed `JUSUBIN_FAST_HALF_5V_TEST/pp2_des.cmd`: all twelve DmgL trap `Conc=0` (pGaN, EBL, Barrier0..4, QW1..4, nGaN); model Mg `IncompleteIonization` enabled specifically in Clean_pGaN and DmgL_pGaN. **NtSide0 trap off verification COMPLETE**; do not repeat this gate. Still need corresponding NtSide1e18 trap active test and physical compare.
- NEXT: check active `pp1_dvs.cmd` SDE doping declaration+placement for pMg and n donor. Suggested csh-safe read-only command `grep -niE 'define-constant-profile|define-analytical-profile|define-constant-profile-placement|define-constant-profile-region|pMagnesiumActiveConcentration|Doping|Donor|Phosphorus|SiliconActiveConcentration' /user/semi/semi437/tmp/myproject/JUSUBIN_FAST_HALF_5V_TEST/pp1_dvs.cmd | tail -n 100` then inspect ranges with `sed` and SVisual actual n1_msh.tdr (SDE may need mesh in Plot).
- Preserve working NtSide0 5V_TEST and source. Continue 2D J, InGaN effective recombination lifetime/rad calibration and transients before a separate pilot. No broad Project A/B production.

## 2026-10-09 — Active 5V_TEST SDE numeric doping constants observed (NOT an error conclusion)

- 이택규 ran `grep -nE -C 3 'N_Mg_p|N_A_EBL|N_D_n|x_Al_EBL' .../JUSUBIN_FAST_HALF_5V_TEST/pp1_dvs.cmd | head -n 100`. Live SDE shows `x_In=0.15` at line 100, `x_Al_EBL=0.15` at line 102, `N_Mg_p=9.59e18 cm^-3` at line 119, `N_A_EBL=3e17` at 121, `N_D_n=5e18` at 123, `N_D_bar=1e15` at 125. Prior lines 501-615 show these variables assigned to intended pGaN, EBL, nGaN/base regions.
- **Critical semantic distinction**: `CMP/COMMON_BASELINE.md` documents `p-GaN effective active acceptor≈3e17 cm^-3`, while SDE assigns **raw `pMagnesiumActiveConcentration`=9.59e18 cm^-3**, with specific GaN `IncompleteIonization` and E0=0.2eV etc in SDevice. This is NOT automatically an error: Mg dopant density ≠ actual ionized Mg acceptor concentration, hole density, or effective active acceptor density. But the intended correspondence to documented 3e17 target is NOT YET CALIBRATED/VERIFIED; do not call 9.59e18 physically valid just from ionization declaration. Very high Mg input may present compensation/solubility concerns needing later literature physical validation.
- `N_A_EBL=3e17, N_D_n=5e18, N_D_bar=1e15, x_In=0.15, x_Al_EBL=0.15` match nominal documented model values (subject to actual SDE material/profile assignment). No code or simulation errors in this grep, no need to rerun now.
- JuSubin TIMELINE earlier records a Half+Coarse `DopingConcentration` SVisual screenshot color scale near -9.59e18 to +5e18, suggestive of signed *input/net dopant profile* representation but no pointwise verified ionized Mg/free-hole density or across-layer cutline. Do not equate `DopingConcentration` with p or ionized Mg.
- NEXT read-only, csh-safe: `sed -n '105,128p' /user/semi/semi437/tmp/myproject/JUSUBIN_FAST_HALF_5V_TEST/pp1_dvs.cmd` (inspect inline comments on rationale for 9.59e18); then probe existing n2_des.tdr for `pMagnesiumMinusConcentration`, `hDensity`, `DopingConcentration` in central Clean_pGaN away from contacts and verify 3e17 target only if this is the intended metric. Later calibration/low-current analysis separately. Preserve all sources/data; no new run.

## 2026-10-09 — Verify carrier density after discovering prior Mg calibration comment

Live `pp1_dvs.cmd` comment states N_Mg_p=9.59e18 was calibrated previously for pGaN `hDensity ~ 3e17 cm^-3` at 300K with incomplete ionization; this is a COMMENT, not current measured output. NEXT: in SVisual load the already completed 5V `n2_des.tdr`, select `hDensity` and probe representative Clean_pGaN region bulk coordinate; record units, bias 5V, then if possible `pMagnesiumMinusConcentration` and 0V equilibrium comparison. DO NOT change Mg input just because raw dopant 9.59e18 differs from effective target 3e17. Keep sources/results and no new solver run.
