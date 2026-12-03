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

## 2026-12-04 Project B expanded QB sweep (USER SWB SCREENSHOT OBSERVED; worker identity not explicitly set)
- 27 QB thicknesses, 54 rows with NtSide=0/1e18, Vstop=5, TrapEt=.75, TrapSigmaN/P=1e-15. SWB default yellow=done, red=failed. TrapOFF all 27 done; TrapON 10 done (4.3,6.0,6.4,6.7,6.8,7.0,7.3,7.4,7.5,7.9 nm), 17 failed (4.0,4.5,5.6,5.7,5.8,5.9,6.1,6.2,6.3,6.5,6.6,6.9,7.1,7.2,7.6,7.7,8.0 nm). Overall 37/54 done. Status is screenshot evidence, not independently checked 5V logs, physical performance, or exact failure causes. Red cases are missing data, never zero IQE or intrinsic physical failure.
- Prior archived QB6/7/7.5 TrapON IV and recombination and historical separate-project QB8 reference remain provisional; QB7 lowest archived damaged-QW eGap among these, QB7.5 highest absolute QW radiative; neither proves IQE optimum. Newly done seven thicknesses need quantitative extraction. No code or school run changed.
- PROPOSED next: verify full 5V logs and source/mesh/current normalization; extract matched-J IQE for 10 paired ON/OFF cases, initially J=1/10/100 A/cm2 if within common data range; use validated radiative/net pair loss or injection-based definition consistent with A; compare trap penalty and absolute ON IQE, Rrad, eGap (diagnostic only), Vf. Historical QB8 ON separate project reference only until equivalence; do not substitute QB8 OFF. Report optimum only among verified sampled successful cases.

## 2026-11-21 JuSubin → next AI: Claude D5 QB6/7 succeeded per user; results triage (USER-REPORTED, PP/LOG UNRESOLVED)
- Worker: 주수빈; AI: ChatGPT. User now chooses Project B quantum barrier (QB) widths 6nm, 7nm and existing 8nm Wu baseline. Claude created school D5 Project B, user reports QB6 and QB7 nodes succeeded; exact node IDs and logs not provided. This REPLACES Nov20 proposed B cross-section sweep, not an executed result of it. Existing D50 and B1/BNULL preserved.
- Blocker: Claude-authored actual 5nm School SDE/SDevice/PAR, preprocessed mapping and finished 5V n*.out/log not available; historical 8nm baseline equivalence unresolved. Do not assume GitHub D50 candidate is school source.
- Already known: GitHub historic Wu D5 baseline displayed 5V rows; before QB6/7 user had D50 school source truncation errors, not directly relevant to new school D5 successes.
- Next FIRST: read-only identify 6/7/8nm nodes and their 5V Curve trace finished, effective tQB and TrapON values; confirm 5 QB, 4 QW, Damage 5nm, physics/contacts/mesh policies/AreaFactor match. Then existing-data IV and same-current 4QW Rrad, damaged trap-integral comparison. Re-select QW region after thickness shift.
- Preserve: original Wu D5 baseline source, 5nm damage and common trap physics/contact; no source edits or new runs unless failure evidence demands. No school files accessed by this GPT.

## 2026-11-20 JuSubin urgent switch from failed D50 to D5 (USER DECISION / PROPOSED HANDOFF)
- Worker 주수빈, ChatGPT; user says recent D50 A/B projects all errored and time is short. 50nm work suspended for near-term; preserve files/logs, do not conflate school PP/SDE copy truncation with actual numerical divergence.
- Use **actual successful school Wu10um bilateral 5nm Damaged Region D5 n21 OFF/n25 ON baseline**, not GitHub unrun 3.2 candidate or new D50 scripts. Get school exact SDE/SDevice/par/PP/mesh/5V completion and SWB macro values read-only first. No school files modified by this AI.
- New low-risk plan is PROPOSED, not run/confirmed: A Lee NtSide [1e18 control,3e17,1e17] cm-3; B Ju sigmaN=sigmaP [1e-15 control,3e-16,1e-16] cm2 with NtSide fixed1e18. Et0.75 from valence band, Vstop5, 5nm width, contacts/mesh/QW unchanged. Only SWB macros vary. One A, one B 5V run first; then same injected-current Rrad/trap/IV analysis; not true EQE/IQE and not specific passivation chemistry.
- Previous D50 A code school SDE and SDevice pp6 source truncated; check actual source completeness if any reused source. Do not overwrite successful Wu D5 source or re-paste unrun A/B full decks. Next verify actual school D5 project path and SWB macros, create separate clones and smoke-run.

## 2026-11-19 JuSubin handoff: two A/B D50 code candidates ready; Claude school baseline validation remains BLOCKER (PROPOSED)
- Worker: 주수빈; AI: ChatGPT; task: H-inspired pGaN edge Mg deactivation (Project A, Lee) and five GaN QB8->6nm (Project B, JuSubin), 5V on 50nm D50 stress control.
- GITHUB files exist, each 6 files: `CMP/tcad/candidates/CMP_PROJECTA_2.0.0_HEDGE/` and `CMP/tcad/candidates/CMP_PROJECTB_2.0.0_QB6/`. Parent is GitHub unrun `CMP_BASELINE_3.3.1_GPTD50`; NOT school real Claude D50 or working Wu D5 source. Static SDE parentheses/22 traps verified; no mesh or solver execution.
- A implementation: bilateral pGaN 0.2um strips including Dmg0.05um, active Mg2e16 edges vs2e19 center, no explicit hydrogen, 5 top anode contacts for split pGaN, 3 bottom nGaN contacts, separate HEdge mesh. B implementation: `tQB=.006` 5 barriers, original QW etc. All unchanged SDevice/par physics; SVisual plotting equations unchanged, identity labels renamed.
- Important blocker: the user will only run Claude-produced D50, not GPT D50. The actual school/Claude D50 files/PP/mesh/5V logs are not provided to this GPT. DO NOT paste candidate whole stack onto completed Claude D50 without diffing; keep original 5nm baseline and school D50 unchanged.
- FIRST NEXT ACTION: inspect school final Claude D50 real SDE/SDevice/PAR/PP/contact/mesh and 5V log. Transplant exact SDE A or B diffs into separate clones; verify region names, Mg doping, QB/QW positions, top contacts, mesh; one 5V Trap ON run each; compare matched injected currents and recombination. Paper-backed mechanisms, pilot numeric values not established optima.

## 2026-11-19 JuSubin handoff: Claude will write D50 + replacement A/B TCAD code (USER WORKFLOW DECISION; SCHOOL UNRUN)
- User rejected previously surfaced SVisual code as NOT finalized actual working school Baseline (explicit feedback: 이건 아니야). GitHub 4um CURRENT SVisual and Wu3.2 candidate svisual1_iv.tcl (unrun) MUST NOT be substituted for actually verified school final SVisual. Retrieve actual executed school project source and PP.
- User explicitly assigns Claude to code implementation. ChatGPT's task is copyable handoff prompt, not school edits. Claude read full GitHub source of truth and actual school baseline; if no school shell, provide one-line read-only commands and inspect user-pasted output before code editing.
- Protect immutable Wu10um D5; build D50 common TrapON control with 50nm edges and unchanged NtSide1e18cm^-3/Et Ev+.75/sigma1e-15 (nominal sheet trap inventory 10x), then A-D50 (Lee, pGaN edge effective Mg 2e16 vs center2e19, y0-.2/9.8-10um) and B-D50 (Ju, five GaN QB8->6nm, four3nm QWs). Same 5V, 300K, inherited contacts and physics; compare A/B to D50 at matched current. 200nm/2e16 are not calibrated H and QB6 does not ensure better Wu performance.
- GitHub D50 proposed code is from unrun Wu3.2, not school actual source. Claude must provide paste-ready full edited codes, prevent tcsh broken multiline quotes, inspect PP/mesh/region/contacts/area factor and avoid uploading proprietary school code to public GitHub.
- No school code editing/simulation executed.

## 2026-11-19 HANDOFF — D50 common control selected; unrun school (JuSubin/GPT)
- User has now instructed implementation of bilateral 50nm damaged region prior to parallel approved Project A H-edge and Project B QB6. Do NOT edit user-confirmed working Wu 5nm baseline in place.
- GitHub *proposed* D50 reference available at `CMP/tcad/candidates/CMP_BASELINE_3.3.0_D50STRESS/sde_dvs.cmd` with README; derived from GitHub's 3.2.0 **PROPOSED/UNRUN** Wu candidate, NOT school exact source. Only executable change `(define Wdmg 0.005)` -> 0.050um. In this source, dynamic y left0-.05 center.05-9.95 right9.95-10, edge windows and contact segmentation track Wdmg. Actual school SDE must be read-only inspected for macro/hardcoded differences before patch.
- D50 initial SDevice = copied actual successful school source unchanged; same physics 22 Dmg traps NtSide1e18, EtEv+.75, sigma1e-15, Vstop5, same area factor and contacts. Width x10 means nominal integrated trap sheet inventory x10: 5e11 to5e12cm^-2. This is a high-damage stress condition, not real calibrated 10um etch layer.
- Exact current blocker: no access to school successful SDE/PP or 50nm built mesh and no D50 sweep run. First actual school task: read-only identify working baseline `sde_dvs.cmd` and all Wdmg/0.005/9.995/Ref.Edge references, clone independent D50, mesh inspection then one5V smoke. User school tcsh terminal needs one physical line bash -c if giving commands.
- After D50 successful, A-D50 and B-D50 must use SAME D50 control, no direct D5-to-candidate attribution. Keep Wu D5 data safe.

## 2026-11-19 Handoff — JuSubin confirmed independent replacement tracks for Lee and Ju (direction approved; school unrun)
- AUTHORITATIVE: `CMP/PROJECT_AB_REPLACEMENT_DESIGN_FREEZE_20261119.md`; read it before editing. A Lee localized H-inspired pGaN Mg deactivation, B Ju thin 6nm GaN QBs. Old Carbon/AlGaN/F pilot archived, not today's implementation priority.
- **A** school clone pGaN split x0..0.12, lateral y0..0.2 / 9.8..10, including original Dmg 5nm; edge effective Mg input2e16, center2e19 cm^-3. All Dmg traps unchanged, no explicit H, no truncated anode. Paper Kirilenko2022 lateral diffusion ~1.7um and Mg sheet-R reported up to10x in previous works, so 0.2um & Mg1/1000 are artificial one-shot parameters, not literature calibration.
- **B** school clone all GaN Barrier0..4 tQB 0.008->0.006um; x new active .120.. .162, nGaN .162..4.062 with pGaN .120, EBL0, tN3.9; preserve original 4QW3nm In0.08, damage5nm, 22 traps, contact, physics. Paper Chang2020 uses In0.18, 26nm EBL, 0.5um damage and Schrödinger APSYS; result not directly transferable.
- Before edits read actual school **successful** Wu source and plot files, compare PP and contact. GitHub Wu3.2 candidate expressly UNRUN. Keep independent backup source, only one node 5V each then matched-current recombination/voltage/field maps. School tcsh requires single physically one-line Bash paste or complete full CMD/SDE when actually requested; never provide multi-line `bash -lc '` open quotations.
- At handoff: no code edits, no simulations, no fresh performance outcomes, blocker = actual school baseline source and parameter/model equivalence unverified.

## 2026-11-19 JuSubin to next Claude/ChatGPT: immediate F-inspired ring pilot, no 4-case contact screening (PROPOSED/UNRUN)
- Source-of-truth design: CMP/PROJECT_F_FRING_DESIGN_20261119.md. User explicitly changed research direction to F-inspired pGaN high-resistance perimeter Ring as deadline priority; no code exists for it yet.
- Baseline school exact source/PP/mesh must be collected read-only; don't substitute GitHub 3.2 PROPOSED candidate or overwrite school successful Wu/Bnull/B1/A copies.
- Ring pGaN x0-.120um, y0-.200 and9.800-10um inclusive of 5nm Dmg; retain its original trap blocks; only effective-Mg in ring 2e16cm^-3 vs central 2e19, assumed proxy not F dose/physics, candidate project CMP_PROJECTF_1.0.0_FRING. Preserve top p-contact unchanged to avoid contact-setback confound; if actual contact covers damaged edge, ring must include edge to avoid bypass.
- Tested: NONE; no simulations, source edits, pGaN active conductivity validation or original DOI Supporting Information numeric width/depth validation. F profile/dose/actual mobility not known. Reference Pan 2026 DOI 10.1021/acsphotonics.5c02363.
- First inspect original school baseline SDE/SDevice/.par and output mapping; then guarded minimal change, SDE mesh audit, 5V single smoke, matched-current Rad/Trap/current distribution. Give user directly pasteable full code or one physical line school-safe shell commands only after full original source known; no multi-line nested shell quotes.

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

## 2026-11-17 Lee pasted SDevice tail + SWB multiple red nodes — truncated input confirmed for n72 (OBSERVED)
- User-pasted code starts `eDensity hDensity`, then closing `}`, `CurrentPlot`, `Math`, `Solve`, while previous n72 preprocessed parser error is `pp72_des.cmd line 1 offending input eDensity`. This proves the n72 preprocessed input has lost expected front-level `File`, `Electrode`, `Physics`, and `Plot {` section. Exactly why source became truncated not yet established; shared input probable for remaining red wC/dC nodes, but their logs uninspected. Never just add `Plot {` and ignore missing physics.
- Next: in school `CMP_A/Si_X_C_O_WC` inspect actual `sdevice_des.cmd`, in known prior `CMP_A/Si_X_C_O` inspect original complete source; restore all matching source prefix safely with backup, retain CurrentPlot/Plot Time, run only one smoke test. GitHub CURRENT has no verified copy of working school SDevice; no full-file invented fix.

## 2026-11-17 15:10 KST — Lee A wC/dC SDevice n72 error handoff (OBSERVED/UNRESOLVED)
- Worker 이택규, ChatGPT. School project `/user/semi/semi437/CMP_A/Si_X_C_O_WC` (not locally accessible from GitHub). Screenshot `n72_des.out` Sentaurus T-2022.03: `pp72_des.cmd` line 1 `eDensity` syntax error. No Newton iteration; parser fails at start.
- Hypothesis only: SDevice input begins in middle of Plot variable list or `Plot {` missing; cannot confirm without actual `pp72_des.cmd` and `sdevice_des.cmd` first ~45 lines. Earlier SDE coarse + current-plot code proposals were school UNRUN; preserve working Wu baseline, don't patch physics/mesh to fix this syntax error.
- First check via one-line `bash -c` read-only first 45 lines of both files. Compare other failed nodes if this one differs; after fixing only one pilot run. None of school's sources changed by GPT.

## 2026-11-17 JuSubin Project B confirmed terminal Newton failures — B1 n21 vs Bnull n25 (HANDOFF)
- Worker: 주수빈 / AI: ChatGPT / status: OBSERVED screenshot, causal diagnosis UNRESOLVED.
- School paths: `/user/semi/semi437/tmp/myproject/CMP_PROJECTB_1.0.1_GPT_B1/n21_des.out` and `.../CMP_PROJECTB_1.0.1_GPT_BNULL/n25_des.out`; school SWB T-2022.03 screenshots, not complete files.
- Observed final output: B1 `Newton didn't converge`, `Step-size less than MinStep`, step-size 6.4428e-11 at Nov16 22:26 KST; Bnull same with 7.2350e-11 at 19:39 KST. Both terminate after license checkout; TDR written on failure, not verified 5V. Older Bnull observed ~1.892V failure from separate run, NOT necessarily this latest n25.
- What was tried/failed: Different B1/Bnull school copies were run overnight; both observed terminal convergence failure. Existing prior B1 scoped-Mg source patch PROPOSED, not proved active; old Bnull baseline copy user-reported, PP differences unknown.
- First next check: school actual n21 and n25 outputs and effective PP; final anode bias, Newton max_error coordinates, effective Mg ionization, 22 traps, node NtSide/Vstop/mesh, initial QS solver. Don't preemptively relax Math/Mesh/physics globally or rewrite both models, don't treat B1/Bnull node IDs as matched cases. Preserve successful Wu Common Baseline and independent Bnull/B1 original copies.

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

## 2026-11-16 JuSubin B1 PAR comment-only confirmed; CMD-only safeguarded patch prepared (PROPOSED / MOCK PASS)
- Actual school B1 vs Wu parent `sdevice.par` unified diff shows **comment and whitespace changes only**; active X/Y LatticeParameters, GaN Mg ionization E0=.15 alpha0 g4 Xsec1e-12, Thermionic Formula1, PooleFrenkel epsPF9.5,9.5 all identical. Therefore **do not overwrite B1 PAR** merely to force a byte match.
- Actual B1 `sdevice_des.cmd` remains identical to Wu baseline, global Mg ionization at line29 (previous read-only diff), 22 Trap blocks. Prepared direct tcsh-compatible one-line Python command for user to run on school B1 **only**: read parent+target, require initial byte-identical CMD, one global Mg declaration, 22 traps, exact pGaN regions; backup B1 CMD; remove global Mg, add same Mg to Clean_pGaN/DmgL_pGaN/DmgR_pGaN, preserve entire remainder including solver, verify 3 Mg/22 traps. **Mock fixture PASS**; school CMD edit NOT YET OBSERVED; no 5V claimed.
- Bnull/Wu parent and current B1 PAR protected. Need B1 preprocess and verify pp25 CMD + params; material interpolation and any new school error remain unverified. Matched scoped-Mg Bnull/B0 regression required for clean B1-Bnull material-effect attribution.

## 2026-11-16 JuSubin B1 unpatched source handoff (OBSERVED)
- Actual school CMD diff against working Wu Baseline empty, global MagnesiumActiveConcentration ionization at line29, 22 Traps intact. B1 PAR `cmp -s` differs; significance unknown until diff. Earlier generator was PROPOSED, not applied on school. Next: read-only PAR diff; preserve Bnull/Wu, backup B1 and patch only after inspecting material-specific parameter differences. No school code edit by AI.

## 2026-11-16 JuSubin Bnull repeat license wait at 13:40:06 (OBSERVED)
- Bnull n25 school log PID64105 shows SDevice checkout unavailable, waiting for license; no anode rows when read. Earlier PID55438 (13:19) status unknown. This is resource blocker, not verified solver/physics error. Don't submit duplicate jobs; read-only inspect both processes and latest out/log. Wu parent/B1 unchanged by AI. 5V unknown.

## 2026-11-16 JuSubin Bnull n25 license unavailable at 13:19 KST (OBSERVED; later state UNRESOLVED)
- School n25_des.out: SDevice process PID 55438, start 13:19:02 KST, `unable to check out 1 sdevice license(s)` / `Currently no/not enough license(s)` / `Waiting for license feature sdevice to become available ...`. At collection, no `anode` rows in `n25_des.log`; physical solve and 5V status NOT demonstrated. `.err` only last reported datexcodes variable-redefined warnings, not proved fatal.
- Effective pp25 already verified baseline-like Math/Solve, Grid/Parameter and global Mg. This attempt has observed licensing resource contention, NOT a new Newton/MinStep failure; licensing may later clear, check current process and fresh logs before rerun.
- NEXT school read-only: `ps -p 55438 -o pid,stat,etime,args`, tail `n25_des.out` and `n25_des.log` anode, `.err`; don't duplicate SDevice run while queued or touch unrelated licenses. School source/mesh unchanged by AI.

## 2026-11-16 JuSubin Project B GPT Bnull FIX2 direct SDevice rollback selected — PROPOSED/NOT RUN
- User rejects additional Bsplit control and asks immediate code fix. Historical GPT FIX1 Bnull school n25 FAIL confirmed at last anode0.3265V, RHS factor>1e10, Supernodal zero pivot, MinStep8.3174e-11; root cause unknown. Actual school SDevice diff vs working Wu parent showed only global Mg IncompleteIonization→three pGaN scope plus QS Coupled→Iterations50 LineSearchDamping0.1; .par numerical content identical, SDE has intentional new 20nm GaN inner QW guard and refined mesh.
- **FIX2 direct change proposed for Bnull ONLY**: in copied school `/user/semi/semi437/tmp/myproject/CMP_PROJECTB_1.0.1_GPT_BNULL/sdevice_des.cmd`, back up current file and restore **byte-identical existing successful school `/user/semi/semi437/tmp/myproject/CMP_WU_Copy/sdevice_des.cmd`**; this restores working global Mg ionization and unmodified QS Coupled (no experimental damping) without copying other codes. Verify parent File/Grid, 22 trap declarations, global Mg and bare QS clause before copy; validate byte match afterward. Bnull intended GaN+InGaN only, tEBL0, so baseline global Mg model is historically verified for these materials (whether convergence repeats under new geometry not proven). Keep SDE geometry/mesh (20nm GaN guard), `sdevice.par`, SWB macros and original Wu parent untouched; don't run experimental n25 until SWB re-preprocess resolves expected pp25 current code.
- A B0 regression of numerically altered decks can be deferred because this test **removes two altered SDevice settings**. Still may fail if new SDE material boundary/region splitting/mesh is causal. B1 must KEEP region-scoped Mg to avoid prior AlGaN Mg parameter error; do not copy Wu SDevice to B1.
- No school code edit/run performed by AI at time of recording; all FIX2 statements PROPOSED until user executes patch and supplies last-anode/out.

## 2026-11-16 JuSubin school Wu Baseline vs GPT Bnull SDE/.par full diff assessed (OBSERVED source; controlled test PROPOSED)
- User supplied full actual school terminal `diff -u` of working Wu parent `CMP_WU_Copy/sde_dvs.cmd` and GPT FIX1 Bnull `CMP_PROJECTB_1.0.1_GPT_BNULL/sde_dvs.cmd`, plus `sdevice.par`. Read full 218-line user diff. **SDevice .par functional parameters identical**: `LatticeParameters X=(0,0,-1),Y=(1,0,0)`, GaN Mg Ionization E0.15 alpha0 g4 Xsec1e-12, Thermionic Formula1, PooleFrenkel epsPF9.5; comments/whitespace only.
- SDE original stack tP.120/tEBL0/tQW.003/tQB.008/tN3.9 Wm10/Wdmg.005 nSi5e18 Mg2e19 NBg1e15 In.08 preserved as literals; pGaN/nGaN same 3-part segmentation, contact and original mesh rules. Bnull **intentionally** changes nine QW/QB layers to 5 lateral segments with new 20nm left/right GaN BGuard stripes, replacing former QW-edge InGaN with GaN and retaining baseline 5nm Dmg names/traps; adds interface mesh collars x .117-.175 y 0-.035/9.965-10. Expected 51 regions is STATIC, actual generated mesh region count, material/doping and interface quality not proven.
- Prior final Bnull n25 FAIL at 0.3265V with Newton RHS blow-up, zero pivot, MinStep. New SDE/par diff does **not** prove cause. **PROPOSED discriminating Bsplit material-neutral control:** in an independent clone of GPT Bnull, change only the two BGuard calls from `guardMaterial nval pval guardXAl` to `material nval pval alloy`, leaving 51-region geometry, mesh, SDevice QS 50/damping0.1 and Mg scope unchanged. This reconstitutes original parent material and dopant by layer while retaining split boundaries, testing whether material replacement vs region splitting/mesh/current solver/physics drives failure. Require successful 5V and physical comparison, no actual school run/source edit by GPT. Original parent and existing Bnull/B1/Claude variants protected.

## 2026-11-16 JuSubin GPT FIX1 Bnull n25 FINAL FAILURE confirmed (OBSERVED SCHOOL LOG)
- Real school experimental `CMP_PROJECTB_1.0.1_GPT_BNULL/n25_des.out` ends: `|RHS| increased by more than factor 1.0000E+10`, repeated Newton nonconvergence, `Step-size less than MinStep (step-size = 8.3174e-11)`. `n25_des.err` ends `Supernodal had problems (zero pivot) !` twice; other InGaN eDOSMass/hDOSMass interpolation entries aren't demonstrated fatal. End-of-run `Sentaurus Device simulation finished` is process exit, **not** success.
- `n25_des.log` last 3 anode values all `3.265E-01 V` ≈0.3265V; target5V not reached. Peak memory954MB, wallclock1705.73s. Last C-norm max spatial errors: Poisson x0.1242676 y0.006103516 (within left Barrier0 guard x.120-.128,y.005-.025), electron x0.161 y9.21875 (near QW4/Barrier4 lateral center), hole x0.164 y9.453125 (QW4/Barrier4). These are divergent-step maxima, not proof of a single physical root cause.
- **Decision:** GPT FIX1 Bnull n25 numerical FAIL/REJECTED as a successful 5V result; remain UNRESOLVED about root input/material/mesh cause. Historical school parent Wu SDevice vs GPT branch source diff had just two functional changes: global Mg IncompleteIonization -> 3 pGaN scope; QS bare Coupled -> 50 iterations / damping0.1. Must compare actual school Baseline vs branch SDE and .par, effective pp25 / mesh and physics, not increase Iterations/relax MinStep blindly. The copied branch and original Wu parent must remain untouched pending targeted change. Claude variant independent; no simulation/code edit performed by AI this turn.

## 2026-11-16 JuSubin → Claude/GPT Project B PAPER PARAMETER GUARDRAIL (NO RUN)
- Worker=주수빈, AI=ChatGPT; research parameter decision/review only; evidence=official Wu2023 (DOI 10.1016/j.micrna.2023.207542), Yuanpeng Wu2022 (10.1038/s41377-022-00985-4), Furtmayr2011 (10.1103/PhysRevB.84.205303), original Project B approved freeze. New file `CMP/PROJECT_B_PARAMETER_PROVENANCE_20261116.md` read before modifying code.
- School parent `/user/semi/semi437/tmp/myproject/CMP_WU_Copy` remains protected. Exact full school baseline code and effective PP unavailable in this thread, baseline/GPT code byte-equivalence UNRESOLVED. Existing school Bnull Newton/MinStep and B1 material/PP/5V remain as in preceding RELAY.
- Main caution: Wu2022 is N-polar ~12nm QW/In~30%, graded-shell nanowire with measured barrier Al15%; its ~20nm strain penetration is vertical, not CMP lateral20nm width. Don't import its induced-electron doping or strain/polarization/QCSE claims. Furtmayr's radial field is not planar quantitative value.
- Comparison integrity: if fixing B1 global Mg ionization species through region scoping or altering QS iterations/damping/mesh, match changes in B0-regression/Bnull/B1 before claiming alloy effect; first-run geometry preserves 5nm damaged trap regions/22 blocks. Next school exact source diff then n25 5V and band/current/rate matched-injection analyses.

## 2026-11-16 JuSubin GPT Project B FIX1 offline candidate, Claude parallel
- ChatGPT generated chat-only private `CMP_ProjectB_GPT_FIX1_Bnull_B1_20261116.zip` with full SDE, SDevice, GaN-only ionization .par for two independent GPT copies. Original Wu10 PROPOSED GitHub template used, no school original byte identity; do NOT overwrite actual successful `tmp/myproject/CMP_WU_Copy`, do NOT count as school pass. Controls: Bnull GaN and B1 Al0.15Ga0.85N same 20nm/side guard, original 5nm Dmg, 22 original traps, 51 geometry expected, regional Mg in three pGaN only, file header/grid complete. Improve mesh across guard interfaces with 10nm lateral and 3nm vertical collars; numerical trial QS coupled Iterations50 LineSearchDamping.1, not validated. Offline static pass only. Historical Bnull1.892V nonlinear failure, B1 Mg missing params/truncated File/Grid fixed in proposal but no new actual run.
- User intends Claude vs GPT independent school copies; test source hash/School Baseline lineage first, run SDE→mesh→preprocess→SDevice5V and inspect true logs, then compare physically. Ask for actual school code/pp before claiming final. GitHub update contains only metadata, no proprietary TCAD source.

## 2026-11-16 JuSubin → Claude Project B CODE handoff, ChatGPT to review post-run output (USER DECISION)
- Worker: 주수빈. AI receiving: Claude. Purpose: write/run/debug Project B; later user returns to ChatGPT only after executable school results for independent physical verification. No current live school source has been uploaded in this conversation.
- Read protocol/status, full `CMP/PROJECT_AB_WU10_DESIGN_FREEZE_20261108.md` and `CMP/WORKING_BASELINE_WU2023.md`, T-2022.03 reference index, JuSubin recent timeline and Issue #7; school parent `/user/semi/semi437/tmp/myproject/CMP_WU_Copy` is source of truth, NOT guessed GitHub candidate.
- Bnull historical failure school `/user/semi/semi437/tmp/myproject/CMP_WU_ProjectB` n25 at ~1.892V Newton35/MinStep5.7456e-11, electron C-norm near x.139um,y0. B1 `/user/semi/semi437/tmp/myproject/CMP_WU_ALBARRIER` history truncated `sdevice_des.cmd` missed File/Grid, stale pp25; full source restored on school and later pp25 Grid=`n1_msh.tdr` observed, but no confirmed 5V. Earlier global-Mg-IncompleteIonization mistakenly applied to new undoped AlGaN; scoped GaN p regions candidate used. Avoid repeating completed failed attempts, and don't declare old damping patch tested.
- First action: inspect school successful Baseline full SDE/SDevice/.par/SWB parameters and effective pp/log files; diff against existing B copies. Then build complete isolated Bnull/B1 decks with 20nm internal QW/barrier edge replacement and intact 5nm Dmg, 22 trap blocks; expected 51 regions, mesh/AlGaN/doping and exact preprocessed binding verification. Test SDE/mesh then SDevice n25 Vstop5. Claude should supply full exact copy-ready code or patch and user-visible evidence; code execution unavailable without school access/logs.
- Preserve Wu10 10µm baseline; older Kou4µm `CMP/COMMON_BASELINE.md` is separate historical lineage. Do not publish proprietary Synopsys manual or school-specific raw source to public GitHub without authority; follow AI_SHARED_MEMORY_PROTOCOL.md for metadata records.

## 2026-11-09 Project Bnull Newton plateau captured; guarded Quasistationary damping trial PROPOSED/NOT RUN
- **OBSERVED USER-SUPPLIED SCHOOL LOG** `CMP_WU_ProjectB/n25_des.out` (Nov9 17:34 KST): Newton iterations26-35 C-norm electron max_error ~3.8e-3 at x=.139um,y=0, global error3.47-3.49 and RHS~4.8e-3 do not converge, #iterations larger than35; QS step less than MinStep at 5.7456e-11. Previously known anode~1.892V; 5V has NOT been demonstrated.
- **OBSERVED SOURCE SETTINGS** Math Digits5, ErrRef e/h1e8, Iterations35, NotDamped100; QS InitialStep1e-4, MinStep1e-10, MaxStep.02, Increment1.25, Decrement2, Coupled without local options.
- **PROPOSED Bnull-only first-pass numeric patch (not applied to school)** within QS inner Coupled only: `Coupled(Iterations=50 LineSearchDamping=0.01) { Poisson Electron Hole }`, leaving all other code/physics intact. Requires backup, actual school file guard, SWB preprocess, SDevice run, last anode and log check. If unsuccessful investigate local interface/mesh near 0.139um/edge; do not fabricate convergence results.
- B1 ALBARRIER separately: preprocessed pp25 Grid=`n1_msh.tdr` observed; rerun pending. Wu original baseline unmodified.

## 2026-11-09 Project B B1 pp25 Grid binding now OBSERVED; Bnull terminal shell issue ONLY
- School B1 `CMP_WU_ALBARRIER/pp25_des.cmd`: `grep` shows line12 `Grid="n1_msh.tdr"`, unlike earlier stale no-Grid deck. **Grid binding OBSERVED**, but file mtime and n25 new execution/5V remain UNVERIFIED.
- Bnull diagnostic attempts produced shell `Unmatched '` and `p=... Command not found` from a multiline quoted command in csh/tcsh; `$p` was not target path. No new Bnull SDevice failure/result from this attempt. Existing Bnull 1.892V Newton MinStep failure remains **UNRESOLVED**.
- **Next:** run B1 copied n25 SDevice and check fresh log / last anode voltage; collect Bnull Math/Solve and latest out/err using single-line commands with absolute paths before modifying numerics. Original Wu baseline untouched. No new school TCAD run claimed.

## 2026-11-09 Lee → Claude/GPT Project A CEdge verified handoff + A1u-D USER DECISION (NO TCAD RUN)
- 이택규 USER DECIDED 19:08 KST: retain main n25-based Project A A1u 5nm original Dmg strips with original Si5e18; add **one FUTURE A1u-D 200×200nm sensitivity** only, top x.172-.372µm DmgL/R_nGaN Si OFF plus C_N/C_Ga traps, existing damage trap physics preserved. It is NOT yet coded/run. Splitting Dmg nGaN demands new Region trap references, otherwise damage physics silently drops in new segments; 22 damage trap *channels* maintained but literal number of geometrical Dmg regions will change (nominal total 38 vs 36).
- User-forwarded independent **Claude static review**, verified submitted file SHA18e59e5e62e7ae0fdec94197cc2cbabf13fceb115dae57e2b35b5e527b0b6c56 (the earlier candidate); SDE-only GO recommendation, SDevice later, 35-sweep redesign proposed. **Claude executed no TCAD**. Another later full-paste-ready artifact shares filename but SHA8b303e8701930f1eb55e36bcb583d18dd2ad0c744f9b1513aa1e067316b9aa97, GPT rehashed; do not conflate. Neither shown deployed to school.
- GPT cross-check: 5nm n+ bypass is hypothesis (trap occupation changes net charge); requested A1u-D is combined Si-off+Carbon process sensitivity; `FromConBand` vs `fromCondBand` appears inconsistently in publicly available Sentaurus Training materials, so "FromConBand invalid" NOT settled; school parser should decide. q∫QW Rad/I is external-current-normalized yield proxy, not rigorous IQE; measured low-J radiative ON/OFF not available. 4×4 2D coarse /25nm fine alternative from Claude remains unadopted PROPOSED against original user 50→10nm plan.
- Next exactly one project action: school copied `/user/semi/semi437/CMP_A/CMP_WU_Copy` choose code SHA, backup, SDE-only mesh smoke, verify 36 region/CEdge Si0/Dmg Si retained/contacts/mesh; do not touch original `tmp/myproject/CMP_WU_Copy`; do not run SDevice yet. Detailed doc `CMP/PROJECT_A_CEDGE_CLAUDE_REVIEW_HANDOFF_20261109.md`.

## 2026-11-09 JuSubin: ALBARRIER full-code paste STILL not persisted, missing File/Grid error reproduced (OBSERVED)
- User provided NEW read-only terminal evidence after 18:08 SDevice failure: `CMP_WU_ALBARRIER/sdevice_des.cmd` STILL starts directly at `Physics (Region="DmgL_QW3") {` and generated `pp25_des.cmd` STILL starts identically. `n25_des.out` line 544 + `n25_des.err` end both say `Couldn't find name for geometry file !`. Thus attempted full-code restore did not persist to actual source, and Workbench preprocessor regenerated same truncated deck. Prior source backup/edited GUI cannot be assumed successful. `n1_msh.tdr` was already verified present (1.4MB).
- Root cause CONFIRMED: SDevice source missing top-level File/Grid due truncation. This particular error is not an AlGaN model failure, not a missing physical mesh file, not a converged attempt. Relative Bnull 1.892V Newton stop remains separate.
- NEXT PROPOSED: close any SWB source editor; **server-side guarded restoration** of copied B1 source only from complete untouched school `CMP_WU_Copy/sdevice_des.cmd`: check baseline header `File {`, 22 Traps, one global Mg ionization; backup truncated B1 file; generate temporary full source with original global Mg Ionization removed and identical ionization inserted only to Clean_pGaN, DmgL_pGaN, DmgR_pGaN; validate 22 Traps/3 region declarations/File/Grid; atomically replace only `CMP_WU_ALBARRIER/sdevice_des.cmd`. Do NOT alter original CMP_WU_Copy or SDE/mesh/par. Reopen SWB and preprocess; check `pp25_des.cmd` includes resolved Grid=\"n1_msh.tdr\" BEFORE SDevice n25 re-run. Stop if source verification fails.
- This response provides shell remediation only; no command executed on school server by AI, no school success established.

## 2026-11-09 JuSubin B1 missing geometry ROOT CAUSE confirmed: truncated SDevice input (OBSERVED) — full file restore PROPOSED
- School direct read-only: `CMP_WU_ALBARRIER/sdevice_des.cmd` and preprocessed `pp25_des.cmd` both begin at `Physics (Region="DmgL_QW3") {`, **not** with required `File {`, `Electrode {`, global `Physics {` etc. Earlier preprocessed grep Grid/Parameter returned no lines, even though `n1_msh.tdr` 1.4MB exists. This directly explains `Couldn't find name for geometry file !`: the source was truncated, so SDevice has no Grid= at all. It is NOT a missing mesh file, material error or Newton solver issue.
- Fix ready **ONLY AS CHAT ARTIFACT**, not applied on school: complete previously static-checked B1 `sdevice_des.cmd` (5,929 bytes, SHA256 `5453e103767cdd4568537684701973add43956f0a2b06bd49eb95c25d98c4625`), available `CMP_WU_ALBARRIER_SDEVICE_FULL_RESTORE_20261109.cmd`. Includes full File Grid=@tdr@, Electrode, global Physics, Clean_pGaN + DmgL/R pGaN scoped Mg IncompleteIonization (3), all original 22 Dmg Trap blocks, Plot/Math/Solve; unchanged SDE/Mesh/5V goal/parameter file. Local static checks PASS. NOT RUN ON SCHOOL YET.
- Immediate NEXT: in *copied* school `CMP_WU_ALBARRIER`, edit SWB SDevice source (`sdevice_des.cmd`), **Select All, replace full contents, Save**, not a fragment; verify via read-only `head -n 15 sdevice_des.cmd`, `grep -c 'Traps(' sdevice_des.cmd` (=22) and after preprocess `pp25_des.cmd` Grid should resolve `n1_msh.tdr`. Then re-run only SDevice n25; if new fatal inspect fresh out/err/log. Preserve Baseline `CMP_WU_Copy`.
- Bnull separate blocker remains Newton MinStep near anode1.892V, not addressed by B1 source fix; do not claim either 5V success. No public GitHub raw copyrighted Sentaurus deck uploaded.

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

## 2026-11-09 JuSubin → next TCAD session: Bnull/B1 code artifacts available in original chat; Sentaurus NOT RUN
- Worker/AI: 주수빈 / ChatGPT. Status: PROPOSED input decks, static checks and synthetic SVisual Tcl smoke PASS, no actual school run.
- ZIP in this originating chat: `CMP_ProjectB_B1_Bnull_Wu10_FirstRun_20261109.zip` SHA256 b17067924e586a97e31705f3f97f763f94e01297a2dda2920027a9776be9d2e7. NOT committed as raw proprietary scripts to public GitHub; other AIs cannot assume the ZIP is accessible in their chat.
- Baseline immutable: `/user/semi/semi437/tmp/myproject/CMP_WU_Copy` n25 5V Trap ON; 10um stripe 4 In0.08GaN QW x3nm + 5 GaN QB x8nm, Mg2e19, 5nm Dmg both sides, same 22 DmgL/R traps / crystallographic orientation / `sdevice.par` / QS physics. Preserve n21/n25 output.
- Bnull GaN, B1 Al0.15Ga0.85N internal guard strips x.120-.172, y.005-.025/9.975-9.995; 20nm/edge; 51 regions anticipated, central InGaN total lateral width decreases0.4%. Material in 18 guard regions differs, original Dmg untouched, guard QB donor background NBg1e15 carried over. Mesh localized target max x1nm/y2nm. Bnull not perfect inert control.
- Missing: exact school generated `pp1_dvs.cmd`, actual mesh/pp parameter equivalence, school source hash; school SDE build, real SDevice log and physical performance. Therefore no improvement claim.
- Next one action: clone school `CMP_WU_Copy` twice (check names), paste Bnull source, run **SDE only** and inspect 51 regions + material/mesh/contacts; repeat B1, only then 5V SDevice and matched-current absolute Rad/net trap analysis. Do not create new outputs in original parent or re-run cancelled hGap/n29 variants.

## 2026-11-08 JuSubin handoff — B1+Bnull selected, 4th presentation request awaiting reference deck
- **B architecture CONFIRMED by user**: maintain internal Al0.15Ga0.85N 20nm/per side over Wu10µm four-QW+five-barrier stack, B1 primary; add Bnull with identical 20nm GaN substitution at QW edges. Maintain original 5nm damaged traps n25 ON. Keep architecture design freeze v1.0 (not cancelled); 0.4% original InGaN QW projected width lost. No source changes/runs. Bnull only partial control for equal QW volume.
- User requests **4th CMP presentation** primarily: (1) previous multi-paper-hybrid baseline motivation, (2) new Wu 2023 single-primary-study based Wu10um working comparison Baseline with school pilot assumptions clearly labeled, (3) actual n21/n25 Trap OFF/ON I–V/low-J voltage penalties/5V QW Radiative and eGap data (do not claim verified low-J IQE), (4) Project A exact C_N/C_Ga+Si-off 200nm coordinates and cited Cao/Richter papers, (5) Project B AlGaN 20nm xAl=.15 inside MQW/QB edges and Bnull cited WuY2022/Furtmayr/Baek, (6) next steps/controls.
- **WAIT FOR USER UPLOAD** of senior's actual SNU PPT for matching slide design; do not pretend it was supplied or produce arbitrary template now. Per professor 2026-11-06: baseline data table in first/second slide, no AI-generated schematic, use real TCAD source images, labeled empty slots only when unavailable. School pp1/mesh current copy unavailable. No PPT created or school run.
## 2026-11-08 JuSubin → Lee/Claude/GPT handoff: A/B first-run design specifications USER DIRECTED, code not yet written
- Latest task: user requested final physical numeric values, exact regions and directions after literature audit **before code changes**. Single code-handoff source: `CMP/PROJECT_AB_WU10_DESIGN_FREEZE_20261108.md`. Applies Wu10 school `CMP_WU_Copy` original damaged n25 Trap ON=1e18 and preserved n21 OFF, **NOT** old Kou4um COMMON_BASELINE. Historic baseline physics, 5nm damaged semiconductor and existing QW remain fixed.
- A (Lee ownership; earlier Lee chose A-u main): `CEdgeL/R_nGaN` GaN within former Clean_nGaN, upper nGaN x[.172,.372] and inner edges y[.005,.205]/[9.795,9.995]µm, width200nm×vertical200nm, local Si donor zero. `C_total1e19` nominal incorporated carbon is metadata, **two distinct active defects** CN acceptor6e17 Ev+.9, CGa donor3e17 Ec-.11, each sigmae/h1e-15. A0m same geometry/Si maintained C0, A0u Si0 C0, A1u Si0 C traps; A1n only later optional. No independent Lee numeric signoff asserted.
- B (Ju): `AlEdgeL/R_{Barrier0..4,QW1..4}`, Al0.15Ga0.85N initial 20nm internal lateral strips, x.120-.172 y [.005,.025] and [9.975,9.995]µm, 52nm MQW+QB vertical. Original 5nm Dmg regions untouched, background QB NBg1e15 retained, no deliberate Mg/strong Si; QW emitted active width reduced total40nm/10um=.4%. Bnull same replacement geometry **GaN** xAl0 controls emitter-volume loss; B1 Al0.15 vs Bnull isolates alloy, B1 vs n25 total benefit.
- Design code region expectation SDE parent 33, A 36 (Clean_nGaN split into top3 plus bottom1), B 51 (9 Clean MQW+QB split 3 each), no extra EBL, parent 3.2 source alone is GitHub PROPOSED candidate not byte-identical school 5V deck. New A mesh maxXY10nm B mesh maxX1/maxY2nm tentative, actual mesh/SDevice must validate. Candidate new names CMP_PROJECTA_1.0.0_CEDGE, CMP_PROJECTB_1.0.0_ALBARRIER subject collision check. Future code requires independent clones and original full school source compare before execution.
- Same current J10 first; success not raw current drop: matched-I absolute QW Radiative and *net* trap pair loss, voltage, edge flux, polarization and changed active volume. First real code action is separate SDE/mesh candidates, **not** new simulation done here. Literature Cao2023, Richter2020, Wu2022 nanowire, Furtmayr2011 nanowire, Baek2023 vertical; empirical width optimum unproven.

## 2026-11-08 — JuSubin→team Wu working Baseline A/B GO handoff (no new execution)
- Current worker 주수빈, AI ChatGPT. Explicit user decision to **continue both Project A (Lee GaN:C) and Project B (Ju lateral AlGaN) from existing school `/user/semi/semi437/tmp/myproject/CMP_WU_Copy` Wu-inspired 10um**. This is a WORKING experimental comparison parent, not fully scientifically frozen/Wu-exact.
- **Protect original n21 OFF and n25 ON** source/mesh/PLT/log/TDR. Use damaged n25 as same-Trap A/B control; n21 is clean diagnostic. Keep school pilot EBL0nm/pGaN120nm/5nm Dmg and all physics, contacts, mesh and extraction definitions unchanged across comparable controls. Wu original Fig1b depicts unspecified AlGaN; do not transplant Kou's EBL26nm.
- Legacy `CMP/COMMON_BASELINE.md`=Kou4um protected historical file; do not overwrite. New dated protocol: `CMP/WORKING_BASELINE_WU2023.md`.
- **A** previously selected A-u Si-removed n-side GaN:C main, A-n Si-retained sensitivity; A0m/A0u carbon-null controls proposed. **B** previous Bspan3/Wedge0.1/xAlB0.15 & 2026-10-22 old launches were Kou4um; on Wu10um, region geometry/material/damage preservation/active-QW subtraction not yet defined. Avoid calling it exterior passivation.
- NEXT first school READ-ONLY full effective SDE/CMD/PAR, actual mesh and any G3 low-J saved TDRs; then two independent named SWB branches, SDE-only verify region/mesh/contacts. Do not invent source or launch solver until proper run/permission. Same-current extraction includes net trap electron–hole loss once (not eGap+hGap twice), absolute QW Radiative/SRH/Auger, ΔV, edge current, volume.
- Blockers: full Wu-school SDE source not yet provided; Project B target edge cross-section not fixed; matched-J optical efficiency unverified; strict Wu literature replica unproven. None blocks A/B design preparation; do not re-run 5V n21/n25 or previous cancelled hGap/n29.

## 2026-11-08 — JuSubin primary Wu PDF source handoff: AlGaN in Fig1(b), exact EBL unsettled
- Worker 주수빈; AI ChatGPT; PDF supplied directly in current chat: Wu et al. 2023 DOI 10.1016/j.micrna.2023.207542, 10 pages. This is **source review**, not a new TCAD run.
- Page2 Fig.1(b) capture-diffusion schematic explicitly **shows AlGaN between pGaN and MQWs**; Fig1(a) core device illustration uses ITO/SiO2 and different contact detail; Sec1.1 does NOT report AlGaN layer thickness, composition or explicitly call it EBL. No definitive basis for “Wu EBL=0nm” or “Wu EBL=26nm.” In Sec2.2 paper uses Silvaco, current school pilot Sentaurus.
- School active source setting from earlier user output: CMP_WU_Copy pGaN120nm tEBL=0; preserve working Wu 10um PILOT and n21/n25 data; do NOT insert EBL or alter protected Kou common baseline without approval. Main blockers: original structural fidelity and matched-current low-J optical evidence. Paper Table1 sigma belongs to separate capture-diffusion fit; do not transplant blindly to simulator traps.
- Next: explicitly label paper-supported vs pilot parameters in presentation, only if strict replication sought retrieve authors' detailed AlGaN parameters or do approved isolated test, and perform previously agreed low-J matched-J optical gate when approved. No code changes, no runs, no new blocker unrelated to paper.

## 2026-11-06 — Claude→GPT Project A planning handoff, Lee A-u user decision
- Worker: 이택규; active school `/user/semi/semi437/tmp/myproject/CMP_WU_Copy`; current n21 OFF/n25 ON 5V saved. Claude user-forwarded planning note, not actual TCAD execution and no full attached original PROJECT_A_PLAN_20261106.md. GPT checked GitHub and Cao publisher data, but school server source/G3 state remains inaccessible.
- **DECIDED BY USER (20:12 KST):** A-u local Si removal within newly tagged GaN:C n-GaN Cedge = main. Si-retained A-n only 1–2 sensitivity points. Not permission for code mutation or run.
- Important preflight: preserve 5nm Dmg and baseline contacts/stack/polarization/physics and original n21/n25. Verify saved G3 matched-current outputs before recreating; if absent, obtain authorization for minimal output-only baseline snapshots. Get full school sde_dvs.cmd then create isolated properly named ProjectA working copy; don't blindly transplant GitHub candidate.
- Compare A0m (Si on/C0) versus A0u (Si off/C0) to isolate Si removal; then A-u/C>0 versus A0u to isolate carbon. Proposed wC0.2um,dC0.2um CN1e19 and extreme wC1um,dC0.5um CN2e19 are UNCALIBRATED ABOVE Cao CN6e18 maximum; not paper replication. Note existing damage Traps use PooleFrenkel; optional Carbon trap PF/TAT separate.
- No A0 SDE run, no G3 success confirmation, no 20%/5mV/2% threshold approval, no p-side fallback decision. Next: read-only school G3 inventory; exact source retrieval; approval before any A0 server execution. Keep high-level pilot planning separate from final Wu baseline signoff.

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

## 2026-11-06 — LeeTaekGyu → Claude requested independent Wu Copy audit (PROMPT PREPARED, NOT SENT)
- 작업자: 이택규. User requests a copy-paste Claude prompt covering present `CMP_WU_Copy` unresolved issues and genuinely remaining validation. No Claude message or school work performed by ChatGPT. This is a **handoff request**, not a new physical result, validated Baseline decision, or permission for reruns.
- Active model school `/user/semi/semi437/tmp/myproject/CMP_WU_Copy` 10um Wu pilot; 5V n21 OFF/NtSide0 and n25 ON/NtSide1e18 post-MgFix saved. Prior 2026-11-06 Kou V2 detour is archival only and NOT the active target.
- Observed 5V raw terminal total OFF2.569e-3 ON2.566e-3 (-0.1168% rounded), integrated 12-QW Radiative OFF9.902518e15 ON9.869850e15 (~-0.3299%), 3-term `Rad/(Rad+SRH+Auger)` OFF66.215622% ON66.227019% (not trap-inclusive), ON 22 damaged-region electron gap-state rate4.18789439e13 vs OFF4.26866644e-5 [s^-1 um^-1], ON DmgL/R QW1 trap1e18 cm^-3 while clean=0, QW4 share of QW Rad OFF~91.03% ON~91.10%. Existing SVisual integrations **already done**; no repeated work.
- Real blockers: correct net physical e/h gap-state trap pair accounting and overlap with conventional SRH; `hGapStatesRecombination` absent and prior extra-output-only rerun explicitly canceled; fixed-V not fixed-current/J and 2D z-width normalization; QW4 dominant emission physical model cause unverified; Wu Fig1 EBL/p-GaN thickness/electrode fidelity unverified (school tEBL0 tP0.120um pilot and planar Ohmic), separate NtSide1e17 n29 stalled ~2.42V, not rerun.
- Claude asked to READ GitHub latest state/protocol and **independently rank** a finite no-rerun verification plan and Go/No-Go criteria for Wu pilot before any change. Do not assume GitHub candidate source exactly matches school `pp*_des.cmd`. Preserve all data; never turn 3-term IQE/current into demonstrated trap-inclusive efficiency loss. If any new simulation becomes indispensable, justify precisely and request new authorization; don't execute or claim one occurred.
- First action on return: review Claude's concrete reasoning against saved actual source/user log evidence, accept or reject each proposed step, and record decisions. This request is *not* approval to switch to Kou.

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

## 2026-11-03 — Wu2023 source upgrade handoff (PROPOSED / UNRUN)
- **Worker:** 주수빈; ChatGPT. User instructed full revision to follow 2023 Wu (Zhuang Wu et al.) as closely as source supports; NEVER use 2026 Lili Wu references.
- **Actual source path:** `CMP/tcad/candidates/CMP_BASELINE_3.2.0_WU2023PHY/`, five new files. Prior candidate `CMP_BASELINE_3.0.0_WU10FULL` and school `CMP_WU` n21/n25 unchanged.
- **Code additions:** full polarization, pMg nominal 2e19 with Mg IncompleteIonization; nSi explicit species, custom sdevice.par LatticeParameters/Ionization/Thermionic/PF, field-dependent PooleFrenkel proxy for 22 trap regions, adjustable TrapEt/Sigma. SDE geometry W10/In0.08 QW3nm/QB8nm/nGaN3.9/5nm strips preserved.
- **Read-only evidence:** 2023 publisher methods excerpt; public Sentaurus III-N/trap examples. JS source check balanced parentheses, 22 trap regions, SWB macro names present. **No actual T-2022.03 parse, mesh, numerical run, current/IQE result.**
- **Blocker/unknown:** pGaN thickness120nm and EBL0 are still pilot; Wu full Fig1 absent; contacts full-width unverified, Mg chemical-to-substitutional fraction, datexcodes and LatticeParameters polarity unknown; Thermionic and PF are choices, not exact Wu proven. Do not claim paper clone.
- **First next step:** import new files into a *separate* school SWB project, verify `@parameter@` and actual pp par, 33 active region geometry, Mg/nSi donor/acceptor maps, T-2022.03 warnings. Only then clean Nt0 Vstop0.1→5; if zero current inspect profile and contact; do NOT immediately run ON.
- **Do NOT change:** previous CMP_WU n21_des.tdr, n25_des.tdr, old Wu10 source, Kou branch, protected CMP4/V2. 

## 2026-11-03 — CORRECTION: Wu (2023) paper-only baseline implementation (user confirmed, source checked) — HANDOFF
- 작업자: 주수빈, AI: ChatGPT. Previous different-paper-based Wu redesign/EBL assumptions are RETRACTED by user clarification.
- Intended paper: Zhuang Wu et al. 2023 DOI 10.1016/j.micrna.2023.207542. Publisher excerpt confirms 10um, nGaN 3.9um Si5e18, four InGaN wells xIn0.08, well3nm/GaN QB8nm, pGaN Mg2e19, 5nm sidewall traps, piezoelectric polarization, Mg incomplete ionization, local field capture, Rad/SRH/Auger. Excerpt does NOT establish presence/absence of EBL.
- School outputs: Wu10 n21/n25 5V OFF/ON numerical solver complete; almost zero currents, unknown root cause; no new deck run. Source of truth Wu10 candidate in CMP/tcad/candidates/CMP_BASELINE_3.0.0_WU10FULL.
- NEXT: preserve existing runs, verify Wu2023 Fig1 EBL/contacts before structural edits, inspect clean n21 TDR doping/carriers/bands/PP and material params; then propose isolated Wu-only model implementing supported piezo and Mg ionization. Never transplant older baseline values or prior erroneous-paper geometry.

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

## 2026-11-03 — Claude → GPT independent PolAct0 review, Project A CONDITIONAL GO (USER-FORWARDED HANDOFF, NO NEW RUN)
- **작업자/AI:** 이택규 / Claude review delivered by user, ChatGPT wrote GitHub on receipt. Claude read GitHub to main `817fa2d` and Issue #7 latest according to handoff, but Claude push permission denied (not independently re-tested here).
- **Problem & evidence:** PolAct0 protected diagnostic `/user/semi/semi437/CMP_BASELINE_2.1.0_POL0NOSHELF`, original `/user/semi/semi437/CMP_BASELINE_2.0.0_V2`. Previous PLT at 3.6V shows I increased ~132×/493× vs PolAct0.5 and QW4 radiation still OFF 99.88898644%, ON 99.96413545%. No fresh runs since these.
- **Decision / provenance:** Claude **proposes** provisional PolAct0.5 Baseline option B, Project A **CONDITIONAL GO for deck preparation only**, with B physical FREEZE HOLD; do not interpret/report validated A effects until validity gate + matched-current metrics + model limitations. Claude H1 distribution-causality weakened, classical DD/3nm well H2 not proven. Claude proposed ±25% trap sensitivity threshold is a working heuristic, not physics constant.
- **Root blocker:** Clone received a full GPT SDevice paste. Exact parent-vs-clone PP/PAR/mesh same-variable control not yet confirmed. Global PolAct changes EBL too; same-voltage trap loss is not matched-current. ΔEc≈0.41 eV H2 claim not independently established in new runtime.
- **Already attempted:** old/new PolAct0.5/0 n2/n6 TCAD successful 3.6V runs, data parsing and QW4 share audit. Avoid repeating PLT final-row extraction without a new objective. No new experiment or code change in Claude review.
- **FIRST NEXT READ ONLY:** On school server, enter Bash then compare parent/clone mesh md5, pp1_dvs.cmd diff, pp2/pp6_des.par diff, pp2/pp6_des.cmd diff -w -B and annotate every effective difference; do not assume exact equality based solely on line numbers. If validation passes, parse full PLT data at overlapping anode currents only (same-current QW ratios, IQE_sim and Trap loss); no extrapolation.
- **DO NOT CHANGE:** Kou epi, 4um representative mesa, 5nm sidewall damage, nominal Nt/Et/sigma, common contacts and physics or frozen parent Baseline. Band-offset-only H2 sensitivity experiment needs explicit Lee approval. Verbatim Claude note is in Lee TIMELINE.

## 2026-11-02 — Lee requests independent Claude decision review before next TCAD run (HANDOFF PROPOSED, NO RUN)
- Worker Lee requested a concise independent Claude reassessment because extensive read-only QW4 audits have become repetitive. ChatGPT proposes STOP additional data-gathering for now, classify physically-verified vs unexplained evidence, and request Claude to decide whether a single controlled sensitivity test is actually informative and whether provisional Project A work can proceed.
- Evidence already available: n2 QW4 fraction of four QW radiative ~99.9688%; n6 ~99.9929% (not IQE). Existing n2 3.6V Y=1um QW1 vs QW4 pointwise n ratio~208.95, p ratio~481.26, n*p~100558; Rad/(n*p) both ~2e-11 cm3/s. Fine CSV electron-current-versus-q-integrated-recombination consistency QW1~99.9994% and QW4~99.9921% across well+adjacent barrier ranges. QW4 focusing causal physics remains unresolved. B2 broad-window ΔeQF=0.25042766eV cannot alone prove bottleneck.
- PROPOSED Claude independent review, NOT YET SENT: Read live GitHub state/protocol, independently triage hypothesis/data gaps, state minimal go/no-go physical validity requirements for Project A, critique candidate protected-copy n2 same-mesh Trap-OFF interface-polarization activation 0.5→0 diagnostic and its interpretation, propose at most one decisive authorized run with predeclared metrics. No authorization for any new simulation, baseline modification, or suggested Claude result. Baseline B physical FREEZE HOLD.

## 2026-11-02 — Lee interwell QF windows audited; end repetitive read-only loop (OBSERVED + PROPOSED WORKFLOW CHANGE; NO RUN)
- OBSERVED user-read-only n2 3.6V qw4_36_depth.csv at Y=1um, hand-selected X windows: B1 x=(0.191,0.213) um N=44 ΔeQF=+0.0109032700 eV max(Ec-eQF)=0.61493831 eV; B2 x=(0.216,0.238) um N=47 ΔeQF=+0.25042766 eV max=0.594776913 eV; B3 x=(0.241,0.263) um N=43 ΔeQF=+0.0099175800 eV max=0.5580799700 eV. The spans are broad user-selected ranges, not yet verified as strictly barrier-only region boundaries; quoted end-to-end eQF difference is not independently a thermionic transport barrier nor proof that B2 causes QW4 dominance. No new solver run.
- Research workflow decision: too many redundant CSV/material grep audits were performed. Confirmed n2/n6 QW4 extreme radiative concentration, local electron-continuity numerical closure, n/p localization, same pointwise Radiative/(n*p) at QW1 and QW4 centers. Fundamental driver of n/p focusing remains UNRESOLVED; Baseline B physical FREEZE HOLD. Shift to concise go/no-go root-cause test design, not continued incremental read-only command requests. Proposed protected copy only after Lee explicitly authorizes: keep mesh, contact, trap-off settings and other parameters fixed, compare polarization interface activation 0.5 vs 0, subject to exact installed T-2022.03 model semantics and runtime sourcing checks. This is PROPOSED, NOT RUN, not a baseline edit or proven mechanism.
- NEXT: stop for now. On continuation present one minimal decisive controlled-test protocol and decision criteria for authorisation, or state risks of advancing Project A on provisional baseline; no automatic SDevice run or source edits.

## 2026-11-02 — Lee QW4 local continuity closes at 99.9921%; now polarization-sheet root cause audit (OBSERVED + DERIVED; NO RUN)
- **Worker:** 이택규. **AI:** ChatGPT. **Source:** user-pasted actual read-only Python output from `/user/semi/semi437/CMP_BASELINE_2.0.0_V2/qw4_36_qw4fine.csv`, existing n2 3.6V, Y=1µm, x=.26300001–.266µm N=24.
- **Observed:** ΔJnX=1.8216831695A/cm²; local q∫Rad dx=1.2205564144284573, Auger=.5018975294245672, SRH=.09908575891169007, TotalRecombination=1.8215397088407301. **Derived:** 99.9921248293% closure, ΔJn−q∫TotalR=.0001434606593A/cm² =.0078751707% of ΔJn. Local integrated recomb proportions Rad67.00685%, Auger27.55348%, SRH5.43967%. Channel sum matches total to ~6.08e−9 A/cm².
- **Status:** QW4 is a strong local recombination sink explaining almost all *depthwise* Jn difference; not a proven explanation of **why** QW4 dominates over QW1–3, nor proof that B3 electron transport barrier/polarization is a cause. 2D lateral JnY derivative untested; prior 4-QW radiative share n2 99.9688% is distinct from 99.992% current-closure metric. Current Baseline verdict B/FREEZE HOLD.
- **NEXT READ ONLY:** sample signed `PE_Charge` and `PE_Polarization-X` near x=.263/.266µm within `qw4_36_qw4fine.csv`, verify physical units, sort X and determine interface widths before any sheet-density conversion. Inspect `pp2_des.cmd/par` active polarization/band offsets and T-2022.03 UG. Do not run unverified `server_readonly_cmds_20261102.sh`; original project unchanged. `strain activation 0.5→0` sensitivity remains proposed only, requires user approval in copy model.

## 2026-11-02 — QW4 fine read-only current/recomb profile 검증 → 원인 확정 전 연속방정식 점검 (OBSERVED/DERIVED; NO RUN)
- **작업자/AI:** 이택규 / ChatGPT. **Current blocker:** Baseline n2 3.6V QW4 radiative share ~99.9688% cause UNRESOLVED, physical FREEZE HOLD. Claude electron barrier bottleneck remains a candidate rather than confirmation.
- **Actually observed user server:** `qw4_36_qw4fine.csv` Y=1um 7 points from B3→QW4→B4: B3 x=.26250389 JnX=.0017779541 JpX=1.8218258 Rad=9.6067543e14; QW4 x=.26355079/.26459765/.26551366 JnX=.33616893/.96137367/1.5101376 Rad=2.4382434e25/3.075366e25/2.4777785e25; B4 x=.26656055 JnX=1.8234614, JpX=.0003014948 Rad=7.4700005e18. Total Jx ~1.8236.
- **DERIVED:** B4 to B3 JnX changes by 1.8216834459 A/cm2 =99.90249565% of B4 JnX. Strong QW4 local sink effect consistent. **Not** same as integrated 99.97% QW radiative share. A single depth cutline in 2D misses transverse `JnY` divergence; barrier-limited transport vs recombination sink root cause remains unresolved.
- **First next step READ ONLY:** use all QW4 fine CSV numeric depth rows in [.263,.266]um to trapezoid integrate q∫ Rad/Auger/SRH/TotalRecombination dx, compare to JnX end-point difference **at same sampled bounds**; note omitted exact interface boundaries and lateral current. Check `TotalRecombination` sum definition if inconsistent. Afterwards PE_Charge sheet unit and interface sign validation, model physics params.
- **Protected baseline:** no change, no fresh solver. User explicit approval required for copy-model `PolAct` activation 0.5→0 sensitivity (and UG semantics must be checked). No automatic new run.

## 2026-11-02 — Lee CSV B0–B3 전자 부족 검산 및 QW4 전류 분배 확인 후 Claude/GPT 인수인계 (OBSERVED)
- **Worker:** 이택규. **AI:** GPT. **Blocker:** V2.1 QW4 방사재결합 n2 99.9688% (old 3.6V) 원인 불명, Baseline physical FREEZE HOLD. Claude 11/02 전자 interwell transport bottleneck 제안에 대해 데이터 패턴만 검증.
- **New observed:** n2 3.6V cutline `qw4_36_depth.csv` Y=1um, B0/B1/B2/B3 p/n ≈5.90e4/1.002e5/4.04e4/1.43e4, Ec−eQF=.507/.5144/.4895/.4449eV; QW3 n2.339e16/p1.594e16; QW4 n1.0123e18/p1.5190e18. B3 JnX .0017767865/JpX 1.8218269, QW4 midpoint JnX .96137367/JpX .86228261, local Jtot≈1.8236. QW4 region is strong carrier current re-partition area (consistent with recombination sink). This does NOT prove barrier is root-cause rather than recombination sink effect. Original files/solver unchanged.
- **Reference path:** `/user/semi/semi437/CMP_BASELINE_2.0.0_V2` `qw4_36_depth.csv`, `qw4_36_qw4fine.csv`, `pp1_dvs.cmd`.
- **NEXT READ ONLY:** sample `qw4_36_qw4fine.csv` at X=.260/.2625/.2635/.2645/.2655/.2665/.270um for JnX, JpX, total, Ec−eQF, radiative recombination and coordinate bounds. Then assess 2D Y-current component and actual signed PE_Charge sheet units.
- **Do not change:** original Common Baseline source/mesh/physics; `PolAct` one-variable trial not yet authorized. Experiment proposal only, no new run.

## 2026-11-02 — 이택규 Claude → ChatGPT QW4 전자수송 병목 가설 검증 인수인계 (PROPOSED; NO NEW RUN)
- **작업자/AI:** 이택규, Claude 재평가를 ChatGPT가 전달받아 GitHub에 보존. Claude는 `8553f64`까지 열람했고 Issue #7은 403으로 미열람했다고 보고. ChatGPT는 Issue #7을 실제로 읽음.
- **정확한 blocker:** 2D Half V2.1 Trap OFF n2 QW4 99.9687748%, Trap ON n6 99.9929427%로 QW 방사 집중; 실제 물리 원인 미확정. 서브 blocker: 분극 sheet 면밀도/계면 모델·전류 수송 조건, 2D/Full-Half 물리 보정과 mesh 품질.
- **기존 근거:** 2026-10-14 n2/n6 old PLT/TDR, 사용자 10/23 QF/cutline 보고, 10/31 PLT 파서, 11/02 AreaFactor=1·Wm4/Xs2·mesh log. Claude는 10/23 표에서 B0–B3 장벽 p/n~1e4–1e5와 Ec-eQF~0.45–0.51eV 등을 DERIVED하고 우물 간 전자 전달 병목을 **가설**로 제안. Raw CSV 직접 검증 및 단일변수 run 증거 없음.
- **정정/실패한 접근:** Claude 10/23의 약 1.6eV '계면 손실' 주장은 이중 계산으로 철회. QF 분리와 집중의 동행을 직접 인과로 표현하지 말 것. `Heterointerface` 단독 첫 실험 비권장(Claude UG p.59 보고).
- **현재 관련 서버/코드:** `/user/semi/semi437/CMP_BASELINE_2.0.0_V2` 안의 `pp1_dvs.cmd`, `pp2_des.cmd`, `pp6_des.cmd`, `pp2_des.par`, `pp6_des.par`, `n2_des.log`, `n2_des.plt`, `n6_des.plt`, 원본 eq/end TDR, 구 CSV(존재 확인 필요). GitHub 공개 `CMP/tcad/CURRENT/*`을 현 서버 실행본으로 단정 금지.
- **다음 첫 순서 (READ ONLY):** 실제 10/23 CSV 및 `server_readonly_cmds_20261102.sh` 원본/경로 확인. 절차 검토 후 PE_Charge interface volume-to-sheet integration, B3/QW4 Ec/Ev/QF step, pp2/pp6 PAR Chi0/Eg0/mumax, 실제 Fermi/thermionic/polarization 및 로그 warning 읽기.
- **신규 실험 제안, 실행 전 승인 필수:** protected copy, SAME mesh, NtSide=0, `strain activation 0.5→0`, 그 외 변수 고정. T-2022.03 UG에서 이것이 piezo only인지 total polarization인지 먼저 확인. Claude의 제안 판별 수치(QW4 80%, n 100× 등)는 미검증 경험적 gate로만 기록. **새 시뮬레이션/원본 코드 변경 없음.**
- **변경 금지:** Common Baseline의 Kou epi, 4um design, 5nm damage, Nt/Et/sigma, contacts/physics를 임의 변경하거나 Project A/B의 공정적 우위가 확정됐다고 주장하지 말 것. Baseline 물리 FREEZE HOLD.

## 2026-10-31 — Lee runtime contact area-factor n2 only (HANDOFF; NO RUN)
- New user-provided grep n2_des.log line237: anode (Ohmic) area factor : 1; line238 cathode (Ohmic) area factor : 1. This is direct runtime contact setting evidence, unlike previous unsuccessful CMD/PAR literal grep. Do NOT treat as proof total current is physical A or as proof 2D effective width-to-full-4um conversion.
- n6 equivalent lines not yet provided; SDE geometry/contact excerpts requested but not provided this turn. Next READ-ONLY check both, then official T-2022.03 2D current normalization before any physically stated J. QW4 extreme concentration remains UNRESOLVED, physical Baseline freeze HOLD. Original TCAD untouched.

## 2026-10-31 — Lee verified QW4 concentration at near-matched native current (HANDOFF; NO RUN)
- In protected original V2.1 PLTs n6 3.6V I=9.21970771341943e−09/QW4 Rad share 99.99294273758203%. n2 bracketing I: 3.512V 8.63290391977055e−09/99.97314950045252%, 3.528V 1.10599185065263e−08/99.9725752700292%. Linear-in-I interpolation gives n2 bias~3.51586848V, QW4~99.97301066% at the n6 current; **DERIVED, not actually simulated exact matched-I**. Both OFF/ON overwhelmingly QW4-dominated; cause still UNKNOWN.
- Do not keep repeating same QW4 percentage. Next first: READ-ONLY run-log/2D current scaling and AreaFactor/provenance check, then controlled one-variable transport sensitivity in isolated copy after Lee explicit authorization and reference verification. Baseline physical freeze remains HOLD; no code/runs changed.

## 2026-10-31 — Lee PLT final-row verified; NEXT matched-current from old PLT (HANDOFF; NO RUN)
- Server path `/user/semi/semi437/CMP_BASELINE_2.0.0_V2`, enter interactive `bash` before here-doc (tcsh outer quote issue RESOLVED). User-executed raw PLT Python now succeeded: n2/n6 global Rad/SRH/Aug/GapTrap rates + QW1–4 Radiative sums extracted directly, no rerun or edits.
- n2 3.6V anode current 3.64728524885323e-08; QW4 fraction of four QW Rad = 99.96877481383976%; n6 I 9.21970771341943e-09; QW4 fraction=99.99294273758203%. Trap-only causation is inconsistent with OFF case. Under conditional q×1e−12 mapping, 4-channel equivalent currents each match terminal ~99.99904%, but physical units/AreaFactor remain unverified. Overall Rad proxy n2~66.9530%, n6~44.4096% not matched-IQEs.
- FIRST: read-only find shared-terminal-current rows in both PLTs, compare QW4 share, global Rad+SRH+Aug+Trap ratio; check actual 2D normalization/AreaFactor against log and docs. QW4 physical mechanism/Full-Half remain unresolved; protected original baseline cannot be changed; any new experimental sensitivity requires explicit Lee approval.

## 2026-10-31 — Lee n2/n6 PLT audit next handoff (OBSERVED USER TERMINAL, READ ONLY)
- Protected server location `/user/semi/semi437/CMP_BASELINE_2.0.0_V2`, n2/n6 `.sta` both done. 3.6V anode currents 3.647e-08 (n2 OFF), 9.220e-09 (n6 ON), current ratio 0.25281. PLT is DF-ISE xyplot with named fields for QW1-4 Clean/Edge/Dmg Rad/SRH/Auger and whole-device Rad/SRH/Auger/GapTrap. Existing files from Oct14, no new run.
- User provided `head -25` (only first part of 100-field header) and `tail -12` (last data row continuation). Do not incorrectly align the first 25 header labels to trailing 12 lines. Next: parse entire 100-field metadata against last raw data row (known previous GitHub 123/124 points), extract each named channel and make QW4 4-QW share check, current closure and matched-J only after effective units confirmed.
- QW4 n-side ~99.9688% physical cause, PolAct calibration and Full/Half remain unresolved; protect baseline and do not run new simulation without Lee approval.

## 2026-10-31 — Lee -> next AI: pp2/pp6 read-only source discrepancy narrowed (OBSERVED USER TERMINAL)
- Exact working project: `/user/semi/semi437/CMP_BASELINE_2.0.0_V2`. Actual user terminal `grep`: both `pp2_des.cmd`, `pp6_des.cmd` line174 `Iterations=12`, despite earlier Claude SWB_PASTE/log notes about 20 (old difference remains source-history, not current pp settings). Line181/182 Coupled 200/100 are separately scoped. Do not change any deck to 20.
- Both CMD `Piezoelectric_Polarization(strain activation=0.5)`, Thermionic at three material pairs, `CurrentPlot(IntegrationUnit=um)`; both PAR ThermionicEmission Formula1. Existing n2/n6 PLT/end-TDR from 10/14 still present; no new RUN or code modification. Physical polarity, current scaling and model validity not resolved.
- FIRST NEXT: read n2/n6 PLT header/end and original device logs, audit area/current normalization & 4-channel recombination budget, compare at matched J. Existing n2 3.6V QW4 ~99.9688% radiative fraction and physical freeze HOLD unchanged.
- Protect unchanged baseline: Kou vertical stack/4um representative mesa/5nm sidewall and all existing n2/n6 results; user approval needed for any model sensitivity/experiment.

## 2026-10-23 — Lee QW4 TDR fine-cutline completed (USER-REPORTED; Claude review) — HOLD before interface transport sensitivity
- 이택규 -> Claude -> GPT handoff. **Reported current state:** Existing 2026-10-14 n2_eq_des.tdr/n2_end_des.tdr only; no new device simulation or SDE/SDevice/.par changes. Claude reportedly drove qw4cut.tcl via school server SVisual and generated four CSV files around 17:27 on 2026-10-23: qw4_eq_depth.csv / qw4_36_depth.csv / qw4_36_qw4fine.csv / qw4_36_qw1fine.csv. No raw files or script given to GPT, so all new numeric CSV extractions are OBSERVED-user as reported, while physical claims are DERIVED/HYPOTHESIS.
- **Blocker:** n-side QW4 still ~99.9688% of QW radiation; physical normality, interfacial thermionic limitation, actual 4um calibrated Vf/IQE not established. Claude regards simple reporting mistake less likely after per-well xMoleFraction=0.15, Eg=2.8569eV, identical-signed ±1.23e21cm^-3 well PE_Charge spikes consistent with intended Ga-polar orientation, QW4 ~9.14e19 electron and ~8.27e19 hole opposing interface peaks, and fine-cut-derived three-channel Rad~67.0%, Auger~27.6%, SRH~5.4%, Jrad~1.220A/cm2. Local J~1.8236A/cm2 agrees with reported contact J under half-width scaling at x0.14um. These are USER/CLAUDE reports, NOT independently reverified here or blanket invalidation of physics errors.
- **QF report:** QW1/2/3/4 ΔeQF-hQF~2.396/2.405/2.478/2.694eV; QW4 excess over QW1 ~0.298eV, consistent with strong carrier overlap. Claimed ~1.6eV interface drops and identical cause of high Vf are Claude's DERIVED hypotheses; Boltzmann relation and local degenerate statistics must be assessed. Quantum-confined Stark effect visual shape is qualitative inference. Earlier Oct22 Claude n>>p uniform estimate was RETRACTED.
- **Prior efforts:** GUI PE_Charge spikes/band e/hQF; prior SVisual center probes; now fine CSV export report supersedes former planned cutline work. No new source code or new simulation; n6 NOT inspected in this report. Do not repeat re-export without need.
- **Open tasks before new physics experiment:** read-only confirm deployed pp2/pp6 CMD/PAR actual Iterations=12 vs 20, B/C/tau/PolAct/area scaling and correct n2 parameters; obtain CSVs and verify cutline/integration and current accounting if feasible; n6 matched-J full PLT audit. Polarization sheet *magnitude* and mesh independence remain uncertain even with expected sign pattern.
- **Next requires user decision:** single-variable interfacial transport sensitivity on protected copy, comparing continuous QF Heterointerface variant to Thermionic OR separate interface tunneling (not combined), using official T-2022.03 UG p.870 and p.1070 for supported syntax. This is PROPOSED / NOT RUN, must not assume allowed without Lee's explicit authorization. Baseline physical freeze HOLD, no claim of validated absolute Vf/IQE, preserve common Baseline (vertical epi, 4um size, 5nm damage, A/B contact/physics).

## 2026-10-23 — Claude -> GPT handoff received: QW4 99.9688% independent audit (PROPOSED, NO RUN)
- 작업자: 이택규. Source: user-supplied Claude review message dated 2026-10-23. ChatGPT has preserved its conclusions as attributed PROPOSED/DERIVED, not experimental observations; the Claude-local report/scripts and original n2/n6 PLT/TDR are NOT attached or independently reviewed.
- Current blocker: n-side QW4 captures ~99.9688% of 4-QW radiative recombination at n2 3.6V; no validated physical mechanism. Claude estimates aggregation issue less probable because of claimed SDE non-overlap and agreement of single-point equal-B n*p proxy 99.973% with prior QW-region integral 99.9688%; this is not proof.
- Corrections: Claude retracts its own prior QW4 n~1.6e19/p~8e16 concentration inversion. Actual prior SVisual center n=1.35190e18,p=1.13508e18 cm^-3 must be used. Claude reports centerpoint ratios Auger/Rad~0.062 vs integrated ~0.411 and SRH/Rad~0.201 vs integrated ~0.082, plus effective n+p~1.6e19; these depend on modeling assumptions. Intra-well interface accumulation is a proposed explanation only.
- Hypothesis to falsify: uncorrected 3nm QW classical DD/Thermionic may concentrate n-injected electrons in first n-side well QW4 despite holes reaching it. Check xMoleFraction, BandGap, PE_Charge signed interfaces, quasi-Fermi and intra-well n/p before changing model. David 2008 / Bojarska 2025 predominantly p-side literature and Casu 2022 n-side different-In two-QW do not independently calibrate our n-side 4QW 99.97%.
- Code path: /user/semi/semi437/CMP_BASELINE_2.0.0_V2. Claude states user-pasted 199-line sdevice source is SWB_PASTE/sdevice_des_compact.cmd minus comments except line174 Iterations=12 vs logged/source=20, but deployed pp2/pp6 were NOT compared in the handoff. Existing repo CMP/tcad/CURRENT/sdevice2_defect_on.cmd is a DIFFERENT older version; do not use to overwrite deployed V2.1.
- Already attempted: SVisual center QW n/p, Ec/Ev/e/hQF first pass, PE_Charge bipolar visual peaks; old 2026-10-22 Claude simple concentration inversion now retracted. Do not waste time repeating GUIs without new quantitative data. Last reported actual run was 3.6V, not rerun now.
- Next FIRST: READ-ONLY grep/diff pp2_des.cmd vs pp6_des.cmd (account for NtSide differences) and pp2_des.par vs pp6_des.par; inspect Iterations, B/C/SRH/bandgap/polarization. SECOND: inspect actual n2/n6 PLT with Claude-described qw4_plt_audit.py only if separately supplied and manually audited; it was synthetically tested only. THIRD: inspect existing equilibrium/3.6V TDR quantitative CSV with Claude-described qw4cut.tcl only if supplied and checked; no script is confirmed installed.
- Do NOT modify Kou-based vertical epi, 4um representative mesa, 5nm sidewall damage, baseline contacts or A/B physics without authorization. Baseline physical FREEZE = HOLD; operational relative baseline is only a future conditional decision.
- Sentaurus T-2022.03 UG page cues per Claude (NOT independently cross-checked with UG original): p.169 2D integrations, p.253/473/580 traps vs SRH, p.870-871 Thermionic, p.362+ Density Gradient. Do not upload UG text. Reported attachments in Claude project cmp/QW4_REVIEW_20261023: QW4_REVIEW_20261023.md, attached_sdevice_numbered_ref.cmd, qw4_plt_audit.py; GPT does not possess their actual bytes.

## 2026-10-23 — CLAUDE HANDOFF (requested, not sent): QW4 ~99.9688% & uploaded SDevice source
- 이택규 shared 198-line SDevice command source in current chat. It is NOT proven identical to server preprocessed pp2_des.cmd / pp6_des.cmd in /user/semi/semi437/CMP_BASELINE_2.0.0_V2. Different from older Github CMP/tcad/CURRENT/sdevice2_defect_on.cmd. Preserve existing baseline; do not replace.
- Static observations: 13 Dmg acceptor trap regions (Ev+0.75eV, @NtSide@), 13 Edge acceptor trap regions (Ev+0.9eV, @NCedge@), Physics Recombination(SRH Radiative Auger), Piezo(strain activation=@PolAct@), Thermionic at listed heterointerfaces; CurrentPlot separate QW1..4 Clean/Edge/Dmg Radiative, SRH, Auger, plus eGapStates per Dmg/Edge; Math CurrentPlot(IntegrationUnit=um). SDE/par and active run values are absent.
- Old n2 3.6V OBSERVED QW4 n-side approximately 99.9688% of all 4 QWs' radiative integral; cutline QW4 n/p each approx 300x QW1. Signed PE_Charge peaks visualized but actual physical sign and injection mechanism UNRESOLVED. Need exact region mapping, B/C/lifetimes, trap vs SRH semantics, thermionic transport, 2D width/current normalization, mesh numerics, matched-J and 3nm classical well validity.
- Claimed physical normality NOT proven by p-side QW literature, since this QW4 is n-side; Casu et al Micromachines 2022 is n-side counterexample with different In composition. Do read-only pp1_dvs.cmd, pp2/pp6 CMD PAR, n2/n6 LOG PLT TDR audits before any new simulation. Prompt is in user's hands; direct Claude delivery did NOT happen. No device changes.

## 2026-10-22 — HANDOFF for JuSubin: no implicit baseline freeze from Lee's 4um research review
- Lee's literature audit: CMP V2.1 Kou/Wu combined 4um is a representative hybrid model, NOT quantitatively calibrated real 4x4um; 2D stripe sidewall P/A is only 1/2 that of 4x4 square, so do not use raw trap-inclusive 44.41% as experimental IQE. Kou EPI can stay; exact 4um comparison Chen 2024 ACS, Wang 2023 Nat Commun, both different structure. Matched-current metrics/provenance needed; QW4~99.97% radiative share unresolved. Subin B experiments independent pilot, not frozen baseline performance proof. Existing source/runs unchanged.

## 2026-10-22 — JuSubin Project B run status from shell diagnostic (OBSERVED; n31 scheduling unknown)
- Worker 주수빈, AI ChatGPT. Copied project server path: `/user/semi/semi437/CMP_B0/CMP_BASELINE_2.0.0_V2`. Bash-wrapper read-only diagnostic succeeds. n17 preprocessing Bspan1; n17_msh.tdr 2.0M Oct22 15:29. n24_des.log has Newton iteration through 2, RHS 2e4, no SDevice finish yet. n30/n38/n44 logs NO LOG. n31 SDE pp31/msh not found by grep/ls, but scheduler state not given; don't infer failure or start duplicate.
- NEXT inspect SWB n31 status, run only if ready and unsubmitted; keep n24, error logs and baseline files unchanged. If failed inspect node31 geometry mesh log. No new code or user-verified Project B result. Common baseline still provisional.

## 2026-10-22 — JuSubin Project B Bspan 0/1/3 node matrix screenshot and RUN reported (USER OBSERVED/REPORTED; COMPLETION UNVERIFIED)
- User SWB screenshot header: `/user/semi/semi437/CMP_B0/CMP_BASELINE_2.0.0_V2` (separate visible path from older root `/user/semi/semi437/CMP_BASELINE_2.0.0_V2`; protect parent). User states already cloned, split and running Bspan=1/3; no proof of individual terminal solve success, so mark SWB setup OBSERVED and simulation launch USER-REPORTED.
- Screenshot shows one copied SWB project with 3 Bspan groups: `Bspan=0` SDE n1, SDevice Trap OFF n2 (NtSide=0), ON n6 (NtSide=1e18); `Bspan=1` SDE n17, OFF n24, ON n30; `Bspan=3` SDE n31, OFF n38, ON n44. `Wedge=0.1`, `PolAct=0.5`, `NCedge=0`, `V1=2.0`, `Vmax=3.6`, `NPlot=8` appear shared. Color cells in screenshot do NOT prove every run done; n31 SDE appears not yellow done; must verify actual preprocessed `pp17_dvs.cmd`, `pp31_dvs.cmd`, timestamp of `n17_msh.tdr`, `n31_msh.tdr`, and final SDevice logs n24/n30/n38/n44.
- **No source modification indicated/needed at first pass:** observed SDE in-Bspan? mapping prewires 1 & 3 lateral AlGaN replacements; SDevice AlGaN/GaN and AlGaN/InGaN Thermionic blocks and polarization already present. Don't edit protected original or copied *generated* pp*. If error occurs use actual log and minimal justified change in copied user project only. Do not launch duplicate RUN before inspecting jobs.
- NEXT: in screenshot-specific copied project folder read-only inventory + grep SDE parameter substitutions and n24/30/38/44 logs. Ensure Bspan1 and 3 use new meshes, verify region material/xMoleFraction/5nm Dmg and contacts. Once completed, current and matched-current QW/sidewall recombination analysis. Unresolved baseline physical freeze/2D current normalization and QW4 issue remain; result not publication-confirmed.

## 2026-10-22 — JuSubin Project B fast implementation handoff (USER GREENLIGHT; RUN PENDING)
- User chose to assume baseline frozen solely for speed; Lee baseline physical verification still unresolved. Old protected project server path /user/semi/semi437/CMP_BASELINE_2.0.0_V2. New distinct SWB project CMP_PROJECTB_1.0.0_ALBARRIER from Save As, SWB Bspan=3, preserve xAlB0.15, Wedge0.1um, Wdmg0.005um, trap defect physics/solver. Confirm new project and SDE preprocessing; inspect AlGaN in 100nm QW1-4 and Barrier0-4 Edge, original Clean/Dmg, new mesh timestamp; only then one NtSide=1e18 ON 3.6V pilot. DO NOT count stale generated files, overwrite parent, or claim scientific baseline freeze. No B RUN observed or new error. Implementation runbook CMP/members/JuSubin/PROJECT_B_IMPLEMENTATION_RUNBOOK_20261022.md.

## 2026-10-22 — 주수빈 Project B first nominal band-alignment preflight complete (OBSERVED+DERIVED; NO RUN)
- Actual V2.1 pp2_des.par: GaN Eg0/Chi0 = 3.4376/4.1000 eV, InGaN 2.8569/4.5065 eV; previous AlGaN 3.7564/3.8768 eV, all Tpar300K. Corresponding nominal affinity-rule GaN→AlGaN electron/hole barriers 0.2232/0.0956 eV; InGaN→AlGaN 0.6297/0.2698 eV. This ignores polarization, charge, actual bending, heterointerface effects and bias; not validated TCAD Ec/Ev.
- Initial Project B pilot geometry proposed after freeze: Bspan3, xAlB0.15, Wedge0.1um, Dmg0.005um unchanged; paired against same-Trap Bspan0 control at matched current. xAlB composition sweep deferred pending effective Eg/Chi model consistency. The 0.1um QW edge material-replacement portion is 5% of 2um half width.
- Project B design-preparation core inspection complete; next verify Lee's finished frozen-baseline source/mesh/provenance, then make separate versioned Project B clone → geometry/mesh/alloy smoke → 1 pilot electrical case and band/polarization/carrier/trap-region audit. Do not alter baseline. Detail in members/JuSubin/PROJECT_B_PLAN_20261022.md.

## 2026-10-22 — JuSubin Project B material-substitution, region and mole-profile code observed (OBSERVED USER TERMINAL, NO RUN)
- 주수빈 학교 서버 실물 `CMP_BASELINE_2.0.0_V2/pp1_dvs.cmd` lines60–145 발췌: stack pCap0.020, pGaN0.120, EBL0.026, B0..B4(each0.022), QW1..4(each0.003), nMesa dEtch. base-mat: qw→InGaN, ebl→AlGaN, else→GaN.
- `in-Bspan?` is exact layer-selection logic: 1→QW1..4, 2→QW1..4+B1..B3, 3→QW1..4+B0..B4. `edge-mat` sets selected Edge layers to AlGaN. `mC=(base-mat role)`, `mE=(edge-mat name role)`, `mD=(base-mat role)`: selected Edge material changes but Clean and Dmg host material stay as baseline. `rect 0..Xe, Xe..Xd, Xd..Xs` creates all three regions at each layer; `dope-region` uses original role-based host dopant in Edge.
- `MF_AlB` constant `xMoleFraction=xAlB` in `mole-region` for AlGaN with role≠ebl; existing EBL uses separate `MF_EBL=xEBL`. **Actual numerical xAlB, xEBL, xIn and all other variables were NOT in lines60–145, still require earlier pp1_dvs.cmd header.**
- Verified geometry is in-mesa host semiconductor Edge replacement, NOT added exterior conformal sidewall coating. Existing InGaN QW Edge area becomes AlGaN, potentially changing emissive area, carrier injection, band interfaces/polarization; unchanged 5nm Dmg physical region does not mean recombination unchanged under applied bias. No performance conclusion.
- NEXT: READ-ONLY `sed -n '23,59p' pp1_dvs.cmd` plus `grep -nEi 'xAlB|xEBL|xIn|MF_AlB|define.*P' pp1_dvs.cmd` to verify active composition values and coordinate transform; no file edits, no Bspan>0 run until baseline freeze and isolated test. Bspan3 continuous MQW+all barriers is a **PROPOSED candidate**, not decided or demonstrated superior; Bspan1 limited-scope alternative.

## 2026-10-22 — JuSubin Project B active V2.1 Bspan/Edge code hooks verified (OBSERVED USER TERMINAL)
- User ran READ-ONLY `grep -nEi 'Bspan|Wedge|Wdmg|AlGaN|Aluminum|Edge_|Dmg_' sde_dvs.cmd pp1_dvs.cmd | head -n 140` in actual school server directory `/user/semi/semi437/CMP_BASELINE_2.0.0_V2`; source and preprocessed SDE printouts matched semantic definitions.
- OBSERVED `sde_dvs.cmd`: Wdmg=0.005um (line38); Wedge=`@Wedge@` line39; Bspan=`@Bspan@` line45; `Xd=Xs-Wdmg`, `Xe=Xd-Wedge` lines54–55. Actual `pp1_dvs.cmd` has Wedge=0.1um and Bspan=0 (lines39,45).
- OBSERVED documented mapping: `Bspan=0` baseline no new lateral AlGaN edge; Bspan1 -> Edge of QW1–4, Bspan2 -> Edge of QW1–4 plus B1–B3, Bspan3 -> Edge of QW1–4 plus B0–B4; explicit `in-Bspan?` function and conditional `AlGaN` material selection lines80–89. `MF_AlB` material profile for selected AlGaN edge referenced at line112; value/composition and actual geometric/electrical interpretation are UNVERIFIED. `Edge_`/`Dmg_` region dynamic names lines128–129; Edge keeps host doping by source comment at line133.
- INTERPRETATION: This is a PREWIRED lateral **material substitution** in QW and optionally GaN barrier EDGE regions, **not proof of a deposited outside coating**, unchanged active/emissive area, polarization consistency or viable physical performance. Baseline unchanged, no Bspan>0 preprocessing or RUN tested. Potential material-replacement/polarization/offset impacts are open review items.
- NEXT FIRST: read-only `sed -n '65,145p' pp1_dvs.cmd` to obtain `base-mat`, `in-Bspan?`, actual "MF_AlB" definition/use and `make-layer` region geometry; if Al mole fraction outside displayed block then grep `MF_AlB|MoleFraction|Aluminum|xAl` in pp1_dvs.cmd. Verify sidewall and vertical extents before choosing a Project B test condition. Do not edit V2.1 or start Project B runs pending frozen baseline.

## 2026-10-22 — JuSubin Project B-only role change / ready-to-start handoff (USER-DEFINED; NO RUN)
- Worker 주수빈, AI ChatGPT. User specified after Baseline freeze Lee Project A GaN:C; JuSubin Project B localized AlGaN. Prior broad A/B preparation suggestion superseded for JuSubin. Baseline actually frozen today: NOT VERIFIED; Lee directly agreeing: NOT VERIFIED.
- Plan `CMP/members/JuSubin/PROJECT_B_PLAN_20261022.md`. FIRST: on school server inspect `/user/semi/semi437/CMP_BASELINE_2.0.0_V2/sde_dvs.cmd` and `pp1_dvs.cmd` for Bspan/Wedge/Wdmg/AlGaN/Edge/Dmg; no existing baseline edits. Confirm exactly which vertical layer can accommodate lateral AlGaN without altering QWs/EBL/contacts. Inspect Al/Ga material parameters, band offsets and polarization orientation vs existing physics after region geometry. Propose B-only pilot DOE. Existing source and runs untouched. 2D J normalization/Full-Half remain upstream freeze gates. New errors/failed attempts: none.

## 2026-10-22 — 주수빈 Project A/B preparation handoff (DESIGN ONLY; NO DEVICE MODIFICATION)
- 작업자: 주수빈 / AI: ChatGPT. 사용자 선택: 이택규의 V2.1 Baseline 최종 검증과 겹치지 않게 A(GaN:C Edge) 및 B(AlGaN lateral barrier) 물리/영역/DOE 사전 준비. 이택규의 전담 역할 동의는 확인되지 않음.
- 상세 설계 준비 계획: `CMP/members/JuSubin/PROJECT_AB_PREPARATION_20261022.md`. 관련 Phase Issues #3/#4/#5. 새 SWB 프로젝트/코드/런 없음; 기존 Baseline/PLT/TDR 절대 수정 금지.
- 실물 코드 경로: 학교 서버 `/user/semi/semi437/CMP_BASELINE_2.0.0_V2/sde_dvs.cmd`, `pp1_dvs.cmd` (CURRENT GitHub copy와 런 일치 미확인). 첫 작업: 기존 Wedge/Bspan/Wdmg, Edge/Dmg와 재료 할당 read-only 확인. C 농도→고저항 자동 등치 금지, AlGaN polarization/band offsets 검토. Baseline normalisation/Full-vs-Half blocker 유지.
- 이미 한 일: GitHub 현행 프로토콜, A/B Issues, 2020 GaN:C deep-acceptor and 2025 microLED sidewall confinement literature reviewed; 최초 계획 문서 저장. 실패한 구현 접근: 없음, 구현 전.

## 2026-10-21 — V2.1 n6 3.6V 전체 재결합/Trap 전류 수지 99.9990% 확인 (USER-OBSERVED PLT; UNIT CONSISTENCY INFERRED)
- 작업자 이택규가 학교 서버 n6_des.plt 마지막 행에서 직접 추출해 제공: bias=3.6V; IntegrTrap_all eGapStatesRecombination = 1.98258247754075e22, IntegrSRH_all srhRecombination = 4.32337288643595e21, IntegrRad_all RadiativeRecombination = 2.55552035945039e22, IntegrAug_all AugerRecombination = 7.83993596604716e21 (raw PLT integral data).
- 이전 같은 행 Ianode=9.21970771e-09, Icathode=-9.21970771e-09, displacement=0. Earlier n6 four-QW 3-channel sum raw Rad=2.55545394e22 SRH=4.31092452e21 Aug=7.83986116e21.
- DERIVED using q=1.602176634e-19 C and PLT raw recombination x 1e-12 numerical SVisual 2D conversion (unit conventions still need formal confirmation): Trap equivalent current=3.17644732e-09, =34.4528% of terminal current; total-device Rad=44.4092%, SRH=7.5130%, Auger=13.6240%. Four-channel all-device sum equivalent=9.21961925e-09, =**99.99904%** terminal current, residual 8.85e-14 =0.000959%. QW-only 3-channel =65.5233% terminal current, Trap=34.4528%, other-than-QW normal channels ~0.02292%; residual ~0.00096%.
- INTERPRETATION: numerical charge/recombination balance closes very tightly in n6 at final steady-state-like 3.6V and eGapStates recombination is substantial, consistent with active SideTrap in Dmg regions (EdgeTrap Conc0); not proven that this alone causes reduced terminal current, not matched-current IQE, not device physical calibration, not independent unit/AreaFactor confirmation. No need to pursue tiny mesh-angle without new evidence. `IntegrTrap_all` area attribution to sidewall can be checked with regionwise integrated values if needed.
- NEXT: read n2 all-device trap/channel totals for control/balance, check current units/AreaFactor and QW4-dominant spatial recombination physical plausibility as part of broader Half validation; then prepare professor-requested 4um Full vs 2um Half run on protected separate project. Existing TCAD code/runs untouched.

## 2026-10-21 — 이택규 V2.1 mesh minimum angle/edge handoff (OBSERVED LOG, UNRESOLVED)
- Worker 이택규, AI ChatGPT. Actual SDE code and mesh log user supplied, original Half must be preserved.
- Geometry: SDE depth x=0..4.288um, lateral y=0..2um; pCap 20nm, pGaN 120nm, EBL26nm, 5 barriers22nm, 4 wells3nm, nMesa0.5um, nBulk3.5um. Wedge0.1um, Wshelf0, Bspan0, Cath0. Top anode and bottom cathode in SDE.
- Mesh log 62529 points,123917 elements, 42 regions vs 40 nMats (meaning unknown), minAngle 0.0167024deg and min edgeLength 1.95312e-05um near (depth0.0041875,lateral1.89501)um, corresponding to near Clean/Edge boundary Xe1.895um. Mesh saved successfully. Do not claim convergence error or cause from this alone.
- NEXT FIRST: grep full n1_msh.log warnings, inspect SVisual n1_msh.tdr at suspicious location; validate mesh quality, geometry, contacts and decide whether isolated refinement test needed.
- User explicitly deferred Full/Half production until current Half verification completes; do not create/launch Full ahead of that decision. No source or simulations changed.

## 2026-10-21 — 이택규 교수 피드백 반영: V2.1 Full/Half 근거 확보 필요 (HANDOFF, PROPOSED)
- 작업자: 이택규; AI: ChatGPT. 사용자 보고 교수 피드백: 2um half model을 학술 발표/논문에 쓰려면 4um full reference와 정량 성능 동등성 검증 필요.
- 확인된 근거: 활성 `pp1_dvs.cmd` Wshelf=0, Wedge=0.1um, Bspan=0, Cath=0, `n1_msh.tdr` 2.0MB 생성 2026-10-14. 앞선 실제 `sde_dvs.cmd`로 x=depth/y=lateral 및 RS ref-size 확인. `V2_Copy`는 구 shelf 포함 half로 Full이 아님.
- 미해결: geometry mirror symmetry, full left/right contacts and sidewall trap placement, area normalization/AreaFactor, actual generated mesh quality, later Full/Half J-V/recombination/profile comparison. 원래 성공한 half V2.1 n2/n6 출력 절대 덮어쓰지 않음.
- 이미 한 것: 소스 크기 설정 및 macros read only 확인. 아직 Full 구조 소스/시뮬레이션 생성하지 않음.
- NEXT FIRST: `sed -n '55,170p' sde_dvs.cmd`, `tail -n 35 n1_msh.log`, inspect SVisual actual mesh; 이후 버전된 별도 Full 구조 작성해 NtSide0 먼저 수치 비교.
- 보호 조건: 4um full, 5nm sidewall damage, Wedge0.1um, Bspan0, shelf0, Cath0, same EPI/doping/physics/solver/PolAct+NtSide cases. 2D full-to-half raw current 2x only conditional on normalization.

## 2026-10-15 — 주수빈 n2 3채널 완료, n6 물리 검증 인수인계 (OBSERVED)
- 데이터 n2_des 12 QW: Rad=1.524099e11, SRH=1.253894e10, Auger=6.265625e10 s^-1 um^-1, Total Domain=0.02399999 um² 각 동일. 3채널 방사비율=66.96243%. QW4 집중(방사≈99.969%, SRH≈98.644%, Auger≈99.993%) 확인, 물리 원인 불명.
- Next SVisual n6_des.tdr 동일 12 regions + 세 필드 적분, 각 Total Domain 검증. n2/n6 3.6V 동일 전압이나 다른 전류라 matched current 불가. 실제 TDR 최종 저장 bias, current units AreaFactor, 물리 calibration 미해결. 기존 계산 덱 변경 금지.

## 2026-10-15 — HANDOFF 주수빈 n2 QW SRH 적분 완료
- 사용자 SVisual n2_des srhRecombination 12개 Clean/Edge/Dmg × QW1..4 적분 총 1.253894e10 s^-1 um^-1, 면적 0.02399999 um². 이전 Radiative 총 1.524099e11 같은 면적. QW4에 SRH 약 98.64%, Radiative 약 99.97% 집중. 물리 원인 불명, Auger 아직 없음.
- 다음 단계: 같은 12 QW 영역 AugerRecombination 적분 원문 회수, n2 3채널 비율 산출 후 n6 반복. 물리적 IQE/누설/AreaFactor/bias 미검증. 소스 수정 없음.

## 2026-10-15 — HANDOFF 주수빈 V2.1 n2 QW 방사 재결합 적분 완료 (OBSERVED)
- 출처(OBSERVED): 주수빈이 2026-10-15 실제 Sentaurus Visual `Dataset: n2_des`, `Field: RadiativeRecombination`, `Regions of Dimension 2`의 Field Integration 출력 전체를 채팅에 제공. `Clean_QW1..4`, `Dmg_QW1..4`, `Edge_QW1..4` 총 12개 물리 영역이 확인됨. `Total Integral = 1.524099e+11 [s^-1*um^-1]`, `Total Domain = 2.399999e-02 [um^2]`; 12개 개별 값의 합 = 1.52409866249133e11 (출력 반올림과 일치).
- QW별 세 영역 합계(표시 정밀도): QW1=1.884852e6, QW2=2.718766e6, QW3=4.298663e7, QW4=1.52362276e11 [s^-1*um^-1]. QW4 비중 ≈99.9688%. 공간적 방사 재결합 분포일 뿐 IQE가 아님. QW4 우세의 수송/전자·정공 주입 물리 원인은 미확인.
- 각 Clean 합계≈1.44408491777e11, Edge≈7.62036249754e9, Dmg≈3.81011974593e8; 과거 `Dmg_QW14` 사용자 간략 표기와 달리 실제 적분에서 `Dmg_QW1..4` 개별 이름 확인. n6, SRH/Auger 및 3.6V에 대응하는 TDR 최종 저장점·물리 모델/AreaFactor 미검증.
- 다음: 동일한 12개 ROI로 **n2 SRH** 적분 (`Total Domain` 동일 확인), 이후 Auger 적분하고 n6 반복. `Radiative/(Radiative+SRH+Auger)`는 정의 한정의 QW 내 비율이며 전류/누설/Trap 생성·재결합 수지 별도 검증 전 물리적으로 확정된 IQE 또는 matched-current 성능 차이가 아님. 코드/시뮬레이션 변경 없음.

## 2026-10-15 — 주수빈 V2.1 물리 검증 STEP 1 완료 (OBSERVED USER TERMINAL)
- 근거: 주수빈이 2026-10-15 실제 학교 서버에서 복사한 읽기 전용 출력. 경로 `/user/semi/semi437/CMP_BASELINE_2.0.0_V2`; `cat n2_des.sta n6_des.sta`에서 두 노드 모두 `done`; `grep '^ *anode' n2_des.log | tail -3` 마지막 (3.576V,2.424e-08), (3.592V,3.180e-08), (3.600V,3.647e-08); n6 동일 전압에서 7.077e-09 / 8.433e-09 / 9.220e-09 (SDevice raw terminal total-current log values).
- 파일 존재: n2_des.plt 293K, n2_des.tdr 21M (Oct14 15:44); n6_des.plt 295K, n6_des.tdr 23M (Oct14 17:43). 출력 시점 및 최종 전압 기록은 사용자가 직접 제시한 실제 파일/로그 텍스트로 **OBSERVED**. 이는 종전의 Claude 단독 RUN 전사 근거를 강화함.
- 동일 3.6V n6/n2 raw terminal current ratio = 9.220e-09/3.647e-08≈0.2528. 진정한 QW 주입/효율/트랩 효과 원인, 2D A/µm/AreaFactor 정확한 설정, TDR가 목표 3.6V 최종 저장본인지, 활성 코드 Wshelf·PolAct·접촉 설정은 아직 **UNRESOLVED**.
- 원본 소스/실행 변경 없음. 다음은 TDR 저장 시점·활성 덱 정의와 SVisual ROI·물리 필드 확인 후 QW별 Radiative/SRH/Auger 적분; 단일 전압에서 IQE causality 단정 금지.

## 2026-10-15 — 주수빈 V2.1 physical validation intake (PROPOSED, no fresh TCAD result)
- **작업자/AI:** 주수빈 / ChatGPT. 기존 V2_Copy 수렴 진단을 우선 진행하겠다는 선택에서 전환하여, 이택규/Claude 보고의 `CMP_BASELINE_2.0.0_V2` (실제 구조 V2.1) n2(NtSide0)/n6(NtSide1e18) **전류·MQW 재결합·IQE 검증**을 맡음.
- **현재 근거/한계:** V2.1 3.6V 도달 수치는 이택규/Claude 사용자 전달 보고만 존재하며 주수빈 현 세션에서 서버 로그/실제 최종 TDR 아직 확인하지 않음. 코드/물성/결과를 변경하지 않음.
- **첫 점검 요청:** `/user/semi/semi437/CMP_BASELINE_2.0.0_V2`에서 n2/n6 .tdr/.plt, *.sta 확인 후 `grep '^[[:space:]]*anode'` 마지막 행 확보. 사용자 명령 실행 출력 대기. n2/n6 마지막 bias 3.6V, TDR final bias 확인 후 동일 QW region에 SVisual Rad/SRH/Auger Field Integration.
- **금지:** 기존 successful run 덮어쓰기, V2_Copy와 V2.1 code/물리 가정 섞기, 다른 전류에서 나온 Radiative/SRH/Auger 비율을 matched-current trap 효과나 measured IQE로 지칭하기.
- **담당 경계:** 이택규 구조/solver 담당은 ChatGPT의 추천 분업일 뿐 이택규가 수락한 사실이나 현재 작업 중임을 입증하지 않음.

## 2026-10-15 — HANDOFF: 이택규 Claude V2.1 shelf 제거 3.6V 도달 (USER-REPORTED; original server logs NOT VERIFIED BY GPT)
- **작업자/AI:** 이택규, 서버 실험 보고 Claude → GPT가 전달 내용을 GitHub에 기록.
- **최신 진전:** `CMP_BASELINE_2.0.0_V2`를 V2.1(`Wshelf=0`, shelf 및 shelf 하단 cathode 제거, PolAct=0.5, 기본 solver 20/50 non-PARDISO)로 변경한 run에서 n2 NtSide0 **3.600V / 3.647e-08 A/µm** (조건부 J 1.8235 A/cm²), n6 NtSide1e18 **3.600V / 9.220e-09 A/µm** (J 0.4610 A/cm²) 도달 보고. shelf 유지+PolAct0 `CMP_BASELINE_2.0.0_V2_Copy`는 2.069/2.036V 정체.
- **기존 blocker 변화:** 기본 solver의 2.0–2.3V 정체는 보고된 V2.1 계보에서 해결된 것으로 보이나 아직 로그 독립 검증 없음. 분극 활성도를 0으로 만드는 조작만으로는 정체 해소되지 않았음. 정확히 shelf 모서리 자체 때문인지, cathode 경계 등 다른 구조 변수인지 **UNRESOLVED**.
- **남은 blocker:** V2.1 활성 SDE/SDevice/cathode/area 및 실제 `.log`/`.plt` 출처 확인, `bl2_check.py` IQE 정의/재결합 수지와 leakage 검증, 논문 I-V/turn-on, NtSide ON 전류 감소 원인, full/half mesh 및 A/B 해석 적합성. 정식 physical baseline NO-GO.
- **변경한 파일/실행:** GPT는 학교 서버/TCAD 소스 및 실행을 변경하지 않음. 보고서상 Claude는 서버 SDE·SDevice를 수정/실행. 자세한 파일 경로는 [상세 기록](../members/LeeTaekGyu/LOG_20261015_02_baseline_v2_1_shelf_removal.md) 참조. 이전 구 V2 파일을 무단 덮어쓰지 말 것.
- **다음 AI 첫 확인:** 실제 `pp2_des.cmd`/`pp6_des.cmd`, `n2_des.log`/`n6_des.log` 완료된 3.6V 출력·`.plt` 데이터 및 AreaFactor; V2.1 디렉터리의 정확한 SDE/mesh/cathode 코드 hash 확보 후 J–V/region-integral 재계산.
- **변경 금지 조건:** 프로젝트 A/B 비교 전 공통 5nm sidewall defect Nt/Et/σ, epitaxy, contacts/mesh provenance 보호; geometry 바뀐 V2.1은 이전 공통 baseline과 동등하다고 가정하지 않음.

## 2026-10-13 — 이택규 Claude V2 독립 수치·물리 검토 (GPT ANALYSIS / USER-REPORTED RUN3)
- 사용자 전달 Claude 설명: run1 2.31V 도달 후 QS Newton 진동, run2 2.070V 조기 종료, **run3는 Claude가 수정한 복사본**에서 `Method=Blocked, SubMethod=ParDiSo, NumberOfThreads=4, Iterations=20, NotDamped=50, ExtendedPrecision` 설정으로 실행 중이라고 보고됨. **새 복사본의 원본 pp*/log 및 성공/개선은 직접 검증되지 않음**.
- 독립 검토(해석, 결과 아님): QS MaxStep는 V가 아닌 정규화된 t에 작용하므로 stage 2.0→3.6V의 MaxStep 0.01은 최대 0.016V, 0.02는 0.032V, MinStep 1e-6은 1.6 microV. 2.3V 수렴은 스텝 크기/수치 stiff 문제 가능성 높으나 물리 원인 미확정. `NotDamped=50>Iterations=20`은 기본적으로 Bank–Rose damping을 지연시키지만 Sentaurus 교육자료는 QS에서 작은 스텝을 일반적으로 우선하므로 '오류'로 단정 금지.
- Sentaurus 교육자료 `sd_6`에 따라 CNormPrint/NewtonPlot 좌표로 실패 방정식/영역을 확인. 사용자 서버 n2 파일 목록에는 `n2_des_min_des.tdr` 존재하므로 near-MinStep 자동 진단과 관계 있을 가능성(확정 전 로그 확인). 저밀도 `HighFieldSaturation` driving-force smoothing은 **실제 electron/hole 저밀도 수치 불안정이 확인되는 경우만** 제안.
- `Method=Blocked, SubMethod=ParDiSo`는 mixed-mode에 적합; standalone device면 `Method=ParDiSo`가 교육자료 예시. `ExtendedPrecision`은 III-N에서 권장되지만 PARDISO 4-thread와 조합 시 병렬 성능이 저하될 수 있음. `Iterations=20` 일반적으로 합리적. T-2022.03 UG p221/1070 사용자 인용은 원문 직접 미대조.
- 2.31V J≈1.3e-6 A/cm2 및 국소 이상계수≈1.6이 3.6V에서 J>1A/cm2 증거는 아님: 300K/고정 n=1.6 가정의 **순수 수학적** 외삽에서 J=1A/cm2는 V≈2.871V이며 높은 주입/직렬저항/수송 변화로 물리적 예측 불가. 2D J/AreaFactor 실제 설정 확인 필요.
- A/B 보류사항: 50% polarization/70:30 offset calibration 없음; p+Mg/EBL PDopant 실제 활성 정공 및 thermionic interface 확인; sidewall uniform 5nm Nt1e18 cm-3→조건부 5e11cm-2 등가 면밀도, C implant의 실측 프로파일 아님; Project B edge-QW AlGaN replacement는 QW 부피/밴드·계면을 동시에 바꾸며 conformal barrier와 다름; equal-current QW IQE/transport, symmetry/full-vs-half/mesh convergence 검증 필요.
- 근거: 사용자 메시지+앞서 제공된 n2/n6 실제 파일 목록/로그, GitHub 기존 V2 감사 및 Synopsys 교육자료 웹 미러 sd_6/sd_8/sd_9/sd_16, 학술 microLED 문헌. **코드 수정 또는 run 재시작 없음.**
- 다음: 복사본 실제 전처리 Solve/Math, 최근 마지막 accepted voltage/current 및 CNormPrint/MinStep 메시지 확인. 실행 중인 원본 n6 및 복사본 무단 종료 금지.

## 2026-10-13 — 이택규 Claude V2 n2 조기 종료 인수인계 (UNRESOLVED)
- 관측: n2 done/SDevice finished, 마지막 표시 2.070V, 1.781e-16 raw, pp2 Goal 3.6V. 사용자 조기 종료 확인. 원인 아직 모름. 먼저 pp2_des.cmd 175–215행과 n2_des.log termination/last65 lines를 요청. n6 진행 중, 작업 및 소스 수정 금지.

## 2026-10-13 — 이택규 Claude V2 서버 실행 산출물 최초 확인 (OBSERVED FILE INVENTORY / UNRESOLVED RUN STATUS)
- 사용자 제공 실제 학교 서버 Bash `ls -lh` 및 `find` 출력. 실 프로젝트 경로는 `/user/semi/semi437/CMP_BASELINE_2.0.0_V2` (**`tmp/myproject` 아래가 아님**); 이전 경로 안내를 정정.
- SDE node1: `n1_bnd.tdr` 109,952 bytes, `n1_msh.tdr` 2,060,977 bytes, `n1_dvs.log` 8,046 bytes 및 `n1_msh.log` 2,992 bytes. 파일 생성 자체 확인, 메쉬 품질/접촉 검증 미완료.
- SDevice node2: `n2_des.log` 324,401 bytes, `n2_des.plt` 134,765 bytes, `n2_des.tdr` 20,661,842 bytes, `n2_end_des.tdr` 및 `n2_end_des.sav` 존재; `n2_eq_des.tdr` 존재. 이는 실제 실행 산출물의 존재를 확인하는 것이지 완료 성공/최종 전압/전류 검증은 아님.
- SDevice node6: `n6_des.log` 257,035 bytes, `n6_des.plt` 65,627 bytes, `n6_eq_des.tdr` 및 `n6_V1_des.sav` 존재; 보여준 목록에는 `n6_des.tdr` 없음. 실제 진행/실패/완료 미확인.
- 기존 정적 감사의 'NOT RUN'은 ZIP 배포 당시의 기록으로만 유지. 현 서버에는 2026-10-13 실제 출력 파일이 존재하므로 현재도 미실행이라고 말해서는 안 됨. 현재 상태는 **runtime artifacts observed; physics/electrical validation unresolved**.
- 사용자는 시간 제약으로 빠른 read-only 검증 요청. 다음 실행: 현재 V2 폴더에서 `cat n1_dvs.sta n2_des.sta n6_des.sta`, `tail -n 35 n2_des.log`, `tail -n 20 n6_des.log`, `grep -iE 'fatal|error|failed|simulation finished|good bye' n2_des.log n6_des.log | tail -n 25` 출력 확인. 성공이 입증되면 목표 전압, raw terminal current, contact balance, physics runtime 적용을 점검. 모델/원본 결과 무단 수정·재실행 금지.

## 2026-10-13 — CORRECTION: Claude V2 SRH activation + full audit (OBSERVED source / pending T-2022.03 run)
- Correction for next AI: **Do not 'fix' V2 Scharfetter by changing τ due to past claim of EBL τ 0.05ns**; active SDevice physics only `SRH` (no DopingDependence), so expected τmax=100ns. The conditional 0.05ns arises only with doping-dependent SRH. Confirm on real T-2022.03.
- Remaining tasks: S0 SWB syntax/0V charge/contact/mesh, verify effective applied material params and new p+cap/EBL acceptor species, check absent MaterialInterface and trap currentplot syntax. bl2_check.py IQE and qR/I gate require leakage and trap reconciliation; S2 matched current. No server code/run edits by this audit. Full interpretation in Lee TIMELINE and Issue #7.

## 2026-10-13 — 이택규 Claude Baseline V2 ZIP static audit (OBSERVED code / PROPOSED run / UNRESOLVED physics)
- Source: user-uploaded Claude V2 ZIP SHA256 8f26d1d17fb24ba4528dc51daf0bb9edf3f95c6c984ceb942e02e5882099bde8. Files include bl2_dvs.cmd / bl2_des.cmd / bl2_des.par / bl2_check.py and SWB_PASTE copies. README PROPOSED/NOT RUN; actual user server job status requires real log. Existing baseline CAL/POL50/5V_TEST untouched.
- Confirmed static source defect: `bl2_des.par` all Scharfetter blocks τmin=0, τmax=100ns, Nref=1e16, gamma=1; not fixed 100ns as claimed. Nominal EBL 2e19 gives τ≈0.05ns. Fix/change only in independent V2 variant after preserving user physical intent. qR/I audit assumptions incomplete; 50% polarization and EBL Mg activation need physical sensitivity/calibration. T-2022.03 preprocessed/par/log essential to validate. No simulator execution here.
- Next AI first: obtain actual V2 run/preprocess/log if user has executed; compare source hash to uploaded; resolve SRH τ design; check S0 geometry, ionization, contact/polarity/PE_Charge, then S1 when smoke passes. Never overwrite/change existing CAL/POL50/5V reference runs without authorization.

## 2026-10-13 — Lee CAL 1.2.0 and POL50 parallel slow SDevice run handoff (OBSERVED)
- 실서버 CAL 1.2.0 `n2_des.log`: 직전 완료 전압 4.207V, I=6.429e-14 raw, 새 시도 t=0.841422→0.841424s, dt=1.6305e-06s, Newton iteration2 RHS=1.39e-03 > 1e-03. 해당 시도 이후 수렴은 아직 미확인. PID 88354 = CAL 1.2.0, PID 94012 = POL50. POL50 직전 로그 ≈2.863V, dt≈6.7501e-06s. 두 계산 모두 느리며 CPU 경합은 아직 검증되지 않음. 원본 계산/결과/물성 유지, 급히 kill/restart 하지 말 것. 다음 단계: 프로세스 `%CPU`, `%MEM`, NLWP와 nproc 확인 및 로그 시간 증가 재확인. CAL4V 4V 대조와 POL50 2.863V 값을 직접 비교하지 말 것.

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

## 2026-10-12 JuSubin half-mesa dimensions verified
SDE yL=0.500um, yDL=0.505um, yC=2.500um. Anode half mesa=2.000um (DmgL 0.005um, Clean 1.995um). Cathode numerical base=2.500um. Assuming default 1um third-dimensional depth and no scaling, derived 5V n2 J=7.24008e-4 and n4 J=3.52506e-4 A/cm2. Absolute J not yet calibrated; physically low current and strong SRH remain Gate0 blockers. No TCAD edits.

## 2026-10-12 — 이택규 CAL4V polarization 50% one-variable experiment (DECISION / PROPOSED; not yet run)
- User explicitly chooses an immediate isolated sensitivity test: clone current completed CAL4V, change ONLY effective polarization-charge activation 1.0 to 0.5 (after verifying the actual active Sentaurus T-2022.03 syntax/parameter scope). No assumption this is experimentally calibrated.
- Verify actual server parent input, pp2_des.cmd/.par, Physics scope, interface polarization charge and absence of independent overriding FixedCharge; clone and preserve parent TDR/log/mesh/results. Nominal Goal 4V, FinalTime 0.8s, 5V/s transient, contacts, geometry, doping, NtSide=0, SRH lifetime, traps, all other physics, material parameters, mesh, solver held fixed.
- Candidate name CMP_BASELINE_1.4.0_POL50, subject to server name collision and version policy check (physics change needs MINOR not PATCH). SWB native filenames unchanged; check original model actually applies activation 1 and where.
- Claude may prepare/run isolated clone after preprocessed one-factor diff and quick syntax smoke. No second factor or additional bias hold. Compare parent/new exact bias/time, anode/cathode currents, EBL/QW SRH+Radiative, e/h QF/density, actual PE_Charge distribution, geometry and unit consistency. Improvement proves sensitivity only, not polarization as sole cause.
- No school server execution or code edit by ChatGPT. JuSubin 5V_TEST unchanged; Claude/user must report actual simulation outcome and GitHub sync according to protocol. Prior CAL4V 99.77% EBL SRH user-reported, cause UNRESOLVED.

## 2026-10-12 — 이택규 Claude CAL4V 4V whole-domain recombination integration; interpretation correction (USER-REPORTED / DERIVED / UNRESOLVED)
- SOURCE: 이택규 전달 Claude 19:30 KST server-output summary; raw server .tdr / SVisual integration report not directly retrieved by this ChatGPT. Claude says CAL4V 4V `n2_4V_final_des.tdr` integrated whole-domain: SRH=12294.2, Radiative=2.43e-3, Auger=2.96e-4 [s^-1 um^-1]. Per reported named regions: Clean_EBL=12230.8, DmgL_EBL=34.8; Clean QW1 4.94, QW2 0.125, QW3 0.049, QW4 5e-5; previous 8-QW total SRH≈5.134. Anode TotalCurrent=3.498e-14 [A/um]. No source modifications or new simulations.
- DERIVED from transmitted values: EBL SRH subtotal 12265.6 / total 12294.2 = 99.76737% of modeled whole-domain SRH. 8-QW SRH fraction ≈0.04176%; Barrier1(19.6)+Barrier2(3.69)=0.18944%. Strong evidence for modeled EBL SRH localization **if** all region integrations are correct; NOT proof EBL hole barrier causes it. Check AlGaN actual SRH lifetime/Scharfetter parameters, electron/hole densities, field and region tags.
- DERIVED: q*(12294.2 + 0.00243 + 0.000296)=1.9697484e-15 [A/um]. Ratio to anode total=0.0563107=5.6311%. Under unverified normalization W=2um, equivalent J_rec=9.8487e-8 A/cm2. **CRITICAL CORRECTION**: the remaining 94.3689% is NOT demonstrated capacitive/transient current. q*net recombination is a bulk recombination sink, not independently the total DC conduction: it does not account for possible carrier through-current/leakage, carrier storage, generation, contact/boundary and terminal signs. Claim '94% charging and 5.6% true DC' is UNRESOLVED, not OBSERVED or CONFIRMED. Read-only anode Charge dQdt small (≈0.008 ratio 2.5–4 V) also does not prove or disprove total device charging since electrode charge scope differs from entire device; reported contact DisplacementCurrent ~1e-18 alone cannot classify the remainder.
- Claude ranks EBL/Barrier0/QW1 boundary hole transport candidate P1, intrawell NLM P2; both PROPOSED. Previous user-reported EBL hQuasiFermi flat complicates direct assignment of large hQF drop inside EBL; full cutline must resolve actual layer boundaries. Need both e/hCurrentDensity and n/p as well as QF, Potential, Ec/Ev, srhRecombination and PE_Charge.
- NEXT READ ONLY: (1) Verify entire integration spatial coverage/units, EBL effective SRH lifetime in actual `pp2_des.par` or effective SDevice material properties; (2) central verified CLEAN growth-direction x cutline from p-GaN through EBL–Barrier0–QW1 and MQW, with ElectrostaticPotential, Ec/Ev, e/hQF, e/hDensity, e/hCurrentDensity, SRH, PE_Charge; geometry lateral cutline to check y=2um clean position; (3) assess spatial current continuity/cathode currents and transient balance. No NLM/polarization/lifetime changes before verification. JuSubin 5V_TEST untouched.
- REFERENCE for general continuity/electrode-charge concepts: Sentaurus Device UG O-2018.06 Ch. 7 Electrode Charge Calculation and Ch. 8 Carrier Transport in Semiconductors, https://studylib.net/doc/27467177/sdevice-ug---%E5%89%AF%E6%9C%AC (older publicly viewable edition, NOT independent verification of T-2022.03 exact text).

## 2026-10-12 — 이택규 CAL4V Claude 19:30 재판단 전달 / ChatGPT 독립 검토 (USER-REPORTED / DERIVED / UNRESOLVED)
- SOURCE: 이택규가 Claude 작성 `CAL4V_LOWJ_LOWIQE_DIAGNOSIS.md` 텍스트를 현재 채팅에 제출. 이는 **Claude 보고서의 내용**이지 ChatGPT가 Sentaurus 학교 서버나 T-2022.03 원본 문서를 직접 검증한 결과가 아님. 기존 CAL4V 코드/실행 변경 없음.
- Reported CAL4V 4V: anode TotalCurrent=3.498e-14 A/um; QW integrals Rad=6.29e-4, SRH=5.13, Auger=2.13e-4 s^-1 um^-1. From these values, q*(Rad+SRH+Auger)=8.221e-19 A/um and ratio to anode total=2.350e-5 (0.002350%). This **does not itself prove** 98% charging current or hole-only starvation: QW-outside recombination, other leakage paths, transient charge and sign/normalization must be checked.
- Claude RETRACTED claims that 4V current is 98% charging, MQW QF jumps add up to 2V loss, or EBL band bending proves 1V electrostatic loss. Claude reported parent 5V displacement=3.29e-18 against total=1.448e-11 (different run/bias); cannot infer 4V CAL4V charging fraction from 5V parent electrode component. Earlier 4V I(V) plateau and tau-insensitive anode current are suggestive, not direct transient charging measurement.
- Claude also reported flat hQuasiFermi through EBL on user SVisual cutline, reducing evidential support for EBL as dominant **hole electrochemical potential drop**. QW1 radiative concentration alone cannot establish which carrier is limiting; inspect n, p, e/h current and QF across verified coordinates.
- Claude reported T-2022.03 UG text inspection: NonLocal keywords exist but proposed V2 has potential wrong mesh-side coverage and missing tunneling mass mt. Exact manual excerpts were not independently made accessible to this ChatGPT; no V2 deployment. Model choice (NLM/polarization/composition variation) UNRESOLVED, baseline protected.
- Important verification boundary: SDevice `anode Charge` is **electrode charge plus associated doping-well space charge**, not necessarily the device-wide stored-charge integral (O-2018.06 UG, Electrode Charge Calculation). Thus d(anode Charge)/dt / anode TotalCurrent near one is a diagnostic only, NOT a sufficient standalone confirmation that 90-100% of current is junction charging; require terminal signs/conservation, time/bias dependence and charge scope. 4V conduction-vs-charging remains unresolved.
- NEXT (READ-ONLY): inspect CAL4V `n2_des.plt` actual datasets and synchronized `anode/cathode Charge, TotalCurrent, DisplacementCurrent, eCurrent/hCurrent, time, bias`; estimate finite differences with units/signs and no sharp arbitrary thresholds. Then export verified central clean-region TDR cutline e/hQF, density, current, Ec/Ev, Potential, polarization fields; resolve actual NLM coverage/manual before any user-approved small-scale smoke. JuSubin 5V_TEST untouched.

## 2026-10-12 — 주수빈 ChatGPT 5V_TEST 3-channel analysis handoff (OBSERVED)
- Worker: 주수빈; AI ChatGPT. Target: JUSUBIN_FAST_HALF_5V_TEST only. Do not conflate with LeeTaekGyu separate CAL4V branch; DO NOT overwrite Common Baseline.
- Node2 NtSide=0 and Node4 NtSide=1e18 full 8-region (Clean_QW1..4, DmgL_QW1..4) SVisual integrations at nominal 5V complete: n2 Rrad=40072.82, SRH=36562940, Auger=1599.707; n4 Rrad=7056.261, SRH=14411700, Auger=265.2578 [s^-1 um^-1]. Both region areas 0.02400002 um².
- Calculated three-channel Radiative/(Rad+SRH+Auger): n2 0.10947478%, n4 0.04893717%. Both SRH-dominated; n4 radiative share ~55.30% lower relative at same nominal 5V, but raw terminal current also differs (~1.448e-11 vs 7.050e-12); NOT a validated whole-device IQE/EQE or fixed-current causal comparison.
- Source of evidence: user-pasted SVisual Field Integration output. Source paths previous pp2/pp4 preprocessed .cmd compared (only trap Conc and output filenames differ, both same mesh and .par path), actual running parameter versions and physical current normalization still to check.
- Next first read-only check: confirm n2_des.plt/n4_des.plt present; inspect electrode current vs time/voltage including displacement, AreaFactor, and any existing intermediate TDR for equal-current ROI comparison. Do not start new long run, rewrite source, or tune parameters before constraints confirmed.

## 2026-10-12 — Handoff: MQW tunneling v2 review and T2022 manual dependency (OBSERVED user report / CRITICAL REVIEW / PROPOSED)
- 2026-10-12 18:23+ KST 이택규 supplied second Claude proposed CAL4V patch: SVisual center(? y=2.0um) x=0.10..0.30um QW band cutline shows sharp ~0.35-0.5eV jumps in electron/hole quasi Fermi across QW/Barrier interfaces, EBL bent Ev ~-4.0 to -5.05 and Ec~-0.3 to -1.55. Values are USER-REPORTED from SVisual, no raw screenshot/point data independently read; lateral y=2.0 may be edge depending half-device coordinate, so actual region/cutline must be checked. Critical physics review: across QWs BOTH eQF and hQF rise in same direction, so local F_n-F_p approximate QW1~1.95,QW2~1.90,QW3~1.75,QW4~1.45 eV; these splits are not voltage loss from 4V. QF jumps permitted at Thermionic heterojunction boundary, thus not proof of absent tunneling. EBL ~1eV band edge slope not equivalent direct electrostatic voltage drop without Potential/offset extraction. Capacitive equivalent thickness ~24nm near EBL26nm is NOT proof of voltage localization. Existing n2_des.plt true transient DisplacementCurrent not yet extracted; do not treat total as conduction nor 98% claim as verified. Important corrected external literature finding after reading primary full 11-page PDF: Rahman, Jamal-Eddine, Xia, Awwad, Armitage, Rajan, J Appl Phys 132:235702 (2022) DOI 10.1063/5.0125684 / arXiv 2211.05704 explicitly uses thermionic emission (TE), field emission (FE), and non-local quantum barrier tunneling (QB tunnel) across QWs/QBs in SILVACO TCAD (p3 lines 102-114); Fig3c p5 says including FE and QB transport improved forward-voltage trends; BUT even all relevant transport models uniform-well simulation overestimated turn-on, and actual key improvement was composition fluctuation low/high In lateral current path. Thus strong support to TEST a QB tunneling sensitivity as model physics, NOT proof Sentaurus T2022 source syntax or that QB tunneling alone fixes homogeneous CAL4V blue 4QWs. Older SDevice guide O-2018.06/H-2013.03 independently checked on web: global Math NonLocal named mesh supports reference MaterialInterface/RegionInterface/Electrode with Length/Permeation/Direction/MaxAngle; global Physics eBarrierTunneling meshname,hBarrierTunneling meshname; Plot eBarrierTunneling/hBarrierTunneling valid field rates (per cm3/s) with mesh dependence. The EXACT required T-2022.03 UG text reference/tcad_ug_text/sdevice_ug.txt is NOT present in connected CMP GitHub or available directly, so ALL EXACT VERSION SYNTAX compatibility explicitly unverified; user-reported T2022 line ranges 43563 etc cannot be independently crosschecked. Do not claim syntax has been verified T2022. New proposed NonLocal Math(MaterialInterface=InGaN/GaN Length=5e-7 cm Permeation=5e-7 cm Direction=(1 0 0) MaxAngle=5 degrees) may target material interfaces regardless clean/Dmg lateral branch if actual material identities appropriate; actual count 4 QW*2 vertical interfaces =8 vertical planes, each split into clean/damaged lateral segments. Count/lines require simulator log, not assumed. Direction x normal is conceptually consistent if actual mesh x growth (user-reported) but MaxAngle5 can suppress tilted paths. Length/Permeation 5nm are geometrical nonlocal mesh limits NOT necessarily physically calibrated spike thickness or tunnel through 22nm GaN quantum barriers; actual lines need inspect, potential risk double-count or unintended paths. Since QB22nm, 5nm likely insufficient as full interwell bridge, may still sample narrow interface spikes. e/h tunneling can increase compute time, user approval needed, no Run or code changed. Do not accept 'Goal3.5V total I>=1e-12A/um' as scientifically grounded pass/fail; if ramp same5V/s charging current may remain, total is not DC conduction; compare matched bias/current true conduction after ramp-hold/stationarity, QF discontinuity and QW n/p and recombination, inspect tunneling rates integrated/mesh dependence. Sequence: existing CAL4V PLT displacement current, QW band/charge/current cutlines in non-damaged central region; verify effective 2022.03 manual actual excerpts and NonLocal generated lines, THEN separate minimal test (1D-like 2D column not representative of sidewalls; prior QS failed); only after successful physics-sensitive trial consider versioned 2D half study and compare with saved untouched CAL4V. Polarization 50% literature-assumed sensitivity (Lu 2021 DOI 10.1186/s11671-021-03557-4; Yin 2024 DOI 10.1007/s12200-024-00111-9), not calibrated or a substitute for QB. No changes to JuSubin 5V_TEST and no scripts run. Scientific decision status: QB NLM is PROPOSED for independent test after proof of transport restriction, not baseline adopted. Main blocker physical low-J Gate0 remains.

## 2026-10-12 — CAL4V next inspect transient DisplacementCurrent (REVIEW)
- 2026-10-12 18:23 KST, worker 이택규 shared Claude independent CAL4V low-J diagnosis for critical review. This is REVIEW, NOT actual new simulation evidence. 1. CAL4V 4V Transient ramp 5V/s, terminal total=3.498e-14 A/um. Claude says 98% displacement and conduction 0.7e-15 A/um. Actual charging fraction UNVERIFIED: plateau alone cannot decompose; inspect n2_des.plt anode DisplacementCurrent and TotalCurrent data at 4V. Current-density conversion remains conditional on 2D normalization. Output eCurrent~5.27e-20, hCurrent~3.498e-14, total~3.498e-14 should be identified carefully before claims. 2. With all current assumed capacitive, C'=I/(5V/s)=6.996e-15 F/um. eps_r 9.5 and 2um x1um assumed footprint give equivalent t~24.0nm near EBL 26nm; arithmetic correct but distributed capacitance cannot localize EBL voltage drop. Need actual Ec/Ev/Potential profile. 3. From Rrad/SRH ≈ B tau (n+p) with B=2e-10 cm3/s and tau=100ns, n+p≈6.12e12 cm-3 conditional on ideal Bnp, equal lifetimes, negligible SRH n1/p1, uniform carrier density; integrated 8-QW values and doping-dependent lifetime invalidate direct inference. Not proof of low hole density. 4. EBL hole barrier/polarization is scientifically plausible from published studies but causal ranking remains PROPOSED; alternative current normalization, contact injection, active hole doping, band offsets, distributed carrier density, missing calibrated transport physics remain. 5. Literature verified: Lu et al 2021 Nanoscale Research Letters 16:99 DOI 10.1186/s11671-021-03557-4 explicitly uses 50% polarization and 100ns SRH; Yin et al 2024 Frontiers of Optoelectronics 17:8 DOI 10.1007/s12200-024-00111-9 explicitly uses 50% polarization, 100ns and SRV=1e4 in different MIS microLED; Baek et al 2023 Nat Commun 14:1386 DOI 10.1038/s41467-023-36773-w is low-current QB/EBL engineering (not source for 50% polarization); Rahman et al 2022 JAP 132:235702 DOI 10.1063/5.0125684 explains composition fluctuations / limits 1D fixed-polarization models, not proof a specific Nonlocal tunneling keyword is mandatory. 6. Do not copy global eBarrierTunneling+hBarrierTunneling with NonLocal Barrier(Region=Clean_EBL Region=DmgL_EBL) Length=4e-6 into current model. Sentaurus documentation states Barrier(...) mesh configuration primarily for direct insulator barriers; AlGaN EBL is semiconductor, actual valid T2022.03 geometry and tunneling masses/method unknown. Turning polarization off only at AlGaN/GaN interfaces does NOT remove InGaN/GaN MQW QCSE. Polarization 0% and 50% allowed only as clear diagnostic/sensitivity hypothetical with original 100% controlled, no arbitrary recalibration. Next: inspect existing n2_des.plt dataset list for DisplacementCurrent/TotalCurrent and 4V values, then SVisual existing n2_4V_final_des.tdr vertical center cutline Ec/Ev, quasi Fermi, n/p, PiezoCharge and current density; ONLY then consider independently versioned 1D controlled stack or 2D half run. 1D loses mesa/sidewall and QS may not converge; no promise faster. Maintain JuSubin 5V_TEST split ownership. No simulation/TCAD source changed.

## 2026-10-12 — Verified CAL4V NtSide OFF, next low-J inspection (OBSERVED)
- 2026-10-12 이택규 read-only live CAL4V pp2_des.cmd grep confirms twelve explicit `Traps` blocks at 141/161/181/201/221/241/261/281/301/321/341/361, all corresponding `Conc=0` lines 145/165/185/205/225/245/265/285/305/325/345/365. Therefore 4V completed CAL4V n2 is **explicit NtSide trap OFF** (source preprocessing evidence), yet prior MQW 8-QW integrated recombination Rrad=6.286680e-4, SRH=5.134239, Auger=2.127778e-4 (s^-1 µm^-1), radiative fraction 0.01224261249% and SRH 99.98361378%. Those zero-concentration explicit sidewall traps cannot cause observed CAL4V SRH dominance, but unknown other SRV/interface or bulk SRH mechanisms cannot be excluded. Active global Physics contains SRH(), Auger(), Radiative, Fermi, Thermionic, Piezoelectric_Polarization(strain), custom referenced InGaN Scharfetter taumax=1e-7 s; physical carrier transport and 2D current normalization remain unverified. Hypotheses about bad contact, EBL/polarization or carrier imbalance remain UNRESOLVED, not findings. Next read-only inspect current-density normalization in SDevice output and available .plt or existing electron/hole densities in 4V final TDR, and possibly effective QW doping. No code or simulator change. Independent track from JuSubin 5V_TEST trap ON/OFF study.

## 2026-10-12 — CAL4V region Physics audit step (OBSERVED)
- 이택규 provided real CAL4V pp2_des.cmd read-only grep: global Physics line 50, Piezoelectric_Polarization(strain) 64, global SRH() 80; separate Physics(Region="Clean_pGaN") at 126 and 12 Physics(Region="DmgL_...") at 135,159,179,199,219,239,259,279,299,319,339,359. No separate Recombination/SRH declaration and no literal SurfaceRecombination, SurfaceTrap, Interface= matched in this search. Plot SRHRecombination et al at 398+ are output field names, not evidence of extra active recombination. IMPORTANT search omitted Traps, so region-specific explicit traps may still exist; absence of named surface keywords does not prove actual SRV=0. Existing CAL4V referenced InGaN Scharfetter taumax=1e-7s remains confirmed nominal. Root cause of low J/radiative fraction unresolved. NEXT perform read-only `grep -nEi 'Traps|Conc[[:space:]]*=' /user/semi/semi437/tmp/myproject/CMP_BASELINE_1.3.0_CAL4V/pp2_des.cmd | head -n 35` to check n2 trap concentrations. No model changes; separate JuSubin 5V_TEST split task unaffected.

## 2026-10-12 CAL4V material parameters
- 이택규의 실제 100ns model parameter-file 검사에서 InGaN Scharfetter taumax=1e-7 s for electrons and holes, taumin=0, Nref=1e16 cm^-3, gamma=1 confirmed. Effective spatial lifetime not confirmed. Next audit model overrides and carrier injection/2D current normalization. No TCAD files changed.

## 2026-10-12 — CAL4V global physics verified, custom par inspection next
- 2026-10-12 이택규 CAL4V의 실제 `pp2_des.cmd` lines 14–90 read-only sed 출력 제공. File: Grid=n1_msh.tdr; Parameters=FASTC1_pp6_des.par; Plot=n2_des.tdr; Current=n2_des.plt; Output=n2_des.log. Electrode anode/cathode both initial Voltage=0.0. Global Physics: Temperature=300.0, Fermi, Thermionic, Piezoelectric_Polarization(strain), DefaultParametersFromFile, EffectiveIntrinsicDensity(NoBandgapNarrowing), Recombination(SRH(), Auger(), Radiative). 이 블록은 세 재결합 모델 활성화의 직접 증거지만 InGaN 유효 SRH tau=100ns 또는 국소 재결합 수치의 근거 자체는 아니다. 이전 whole pp2 grep에는 AreaFactor 미표시; 단자 전류 단위, 2D normalization 미확인. 다른 per-material/per-region Physics overrides, 명시적 surface recombination 설정 존재 여부도 아직 미확인. NEXT 별도 CAL4V custom active par `FASTC1_pp6_des.par`에서 InGaN Scharfetter/SRH tau 및 active material blocks 읽기전용 검사; 이후 pp2 global/local Physics 범위와 current scaling 검증. 서버 파일이나 계산 결과 변경 없음. 주수빈의 5V_TEST split parity/QW integration과 다른 독립 track 유지.

## 2026-10-12 — 이택규 CAL4V model/current read-only audit handoff
- Worker: 이택규 / AI: ChatGPT. CAL4V pp2_des.cmd effective grep observed lines: 20 Grid=n1_msh.tdr; 22 Parameters=FASTC1_pp6_des.par; 26 Current=n2_des.plt; 60 Thermionic; 64 Piezoelectric_Polarization(strain); 462 PE_Polarization/vector; 466 PiezoCharge. The searched AreaFactor is absent. This does NOT prove 2D current normalization or actual active piezo charge magnitude. No source/physics changes. NEXT `sed -n '14,90p' /user/semi/semi437/tmp/myproject/CMP_BASELINE_1.3.0_CAL4V/pp2_des.cmd`, then check effective parameter file and log for current-unit/physics interpretation. Separate 주수빈 5V_TEST n2/n4 trap-ON/OFF proposed track remains distinct.

## 2026-10-12 — Proposed handoff to JuSubin for 5V_TEST n2/n4 and LeeTaekGyu CAL4V audit
- 2026-10-12 ~17:03 KST, current worker 이택규 says he is now working alongside 주수빈 and wants nonoverlapping tasks. Proposed coordination (not confirmed as accepted by 주수빈): 이택규 owns read-only physical Gate0/low-current audit in separate project `CMP_BASELINE_1.3.0_CAL4V` (2D terminal current units/AreaFactor, active InGaN SRH 100ns, QW injection/EBL/polarization) without source modifications; 주수빈 may own `JUSUBIN_FAST_HALF_5V_TEST` NtSide0 Node2 vs NtSide1e18 Node4 5V parity gate (pp2/pp4 deck and .par/mesh differ only trap) followed by paired MQW Rrad/SRH/Auger integrals, avoiding overlapping CAL4V. Both finished sources/results remain protected. Last user-provided `pp4_des.cmd` grep explicitly showed 12 Traps Conc=1e18, confirming planned NtSide1e18 actual preprocessing (pending pp2-vs-pp4 other-input parity). No fresh simulation or technical result here; this is a PROPOSED parallel work allocation. AI cannot directly send task to collaborator's separate chat; share via GitHub as a proposed handoff only.

## 2026-10-12 — 5V_TEST n4 output confirmed; verify node-specific NtSide before comparison
- 2026-10-12 현재 작업자 이택규가 SWB Node4 Explorer 실제 `/user/semi/semi437/tmp/myproject/JUSUBIN_FAST_HALF_5V_TEST/n4_des.out` 마지막 화면 제공. 노드 n4: 5.000E+00 V, electron current 7.534E-14, hole current 6.975E-12, total terminal current 7.050E-12 (log raw values; 2D units/AreaFactor unverified), successful `n4_5V_ckpt_des.sav` and `n4_des.tdr` writes, `Curve trace finished`, `Sentaurus Device simulation finished`, `Good Bye`. Finished Mon 2026-10-12 00:12:02 KST; wallclock 29806.55s (~8h16m46.55s), CPU total 80172.55s, peak memory 3.11GB. **CONFIRMED 5V SDevice n4 completion**, but screenshot does not show NtSide parameter: intended n4 NtSide1e18 split condition NOT CONFIRMED until pp4_des.cmd actual DmgL trap `Conc` audit and parent n2 input comparison. Previous 5V_TEST NtSide0 n2 terminal raw I2D~1.4480164608e-11, so n4 raw current ratio ~0.487; no trap-only causal claim without pp2/pp4 parity. CAL4V 100ns 4V MQW radiative fraction=0.0122426% remains distinct simulation and bias; do not confuse n4 5V with CAL n2 4V. GitHub COMMON_BASELINE.md explicitly says blue InGaN/GaN, xIn=0.15 4QW, nominal ~445nm; desired color BLUE not red, spectral peak not verified by EL. Researcher asks whether normal efficiency '0.1': distinguish fractional 0.1=10%, 0.1%=0.001 as fraction, 0.1 A/cm2 current density not an efficiency. None is default expected at arbitrary J; literature (Kou 2019 10.1364/OE.27.00A643; Baek 2023 10.1038/s41467-023-36773-w; Wang 2023 10.1038/s41467-023-43472-z) confirms blue microLED efficiency depends on J, fabrication and sidewalls. CAL 0.01224% is modeled MQW 3-mechanism radiative share, NOT observed experimental EQE, and physical low-J Gate0/2D current normalization still open. NEXT read-only `grep -nE 'Conc[[:space:]]*=' /user/semi/semi437/tmp/myproject/JUSUBIN_FAST_HALF_5V_TEST/pp4_des.cmd | head -n 16` to confirm actual trap concentrations. Further compare pp2/pp4 other physics/current and matched 5V QW recombination; preserve all existing outputs. No server code modified.

## 2026-10-12 — Low-J baseline gate literature and next check
- 2026-10-12 Research assessment (이택규 question whether CAL4V radiative fraction 0.01224% is typical): Treat result as unusually low vs peer-reviewed working MicroLEDs, NOT sufficient proof of a model defect. Evidence: CAL4V 4.000V 2D raw terminal current 3.498e-14 (assuming A/µm), conditional half width ≈2µm gives J=(3.498e-14/2)*1e8≈1.749e-6 A/cm²; current conversion/AreaFactor/actual injection/steady-state remains unverified. Thus this is ~0.01/1.749e-6 ≈5718x below a published low-J example 0.01 A/cm² and ~0.1/1.749e-6≈57176x below 0.1 A/cm² benchmark. Published 3.5µm NBE-etched blue MicroLED Nature Communications 2023 DOI 10.1038/s41467-023-43472-z reports peak EQE 37.5% around 3 A/cm² and at 0.01 A/cm² only ≈26% relative droop; Nature Communications 2023 DOI 10.1038/s41467-023-36773-w reports 10x10µm blue MicroLED EQE 3.00% at 0.1 A/cm². Neither EQE benchmark is directly comparable to this model's MQW three-rate radiative share due to injection, geometry, sidewall processing and extraction differences. SRH normally dominates extremely low-current regime (literature-supported), but here NtSide0 still high SRH implies bulk/volume SRH or injection bottleneck rather than explicit sidewall trap; cannot infer causal parameter without matching sample and checking effective par. Existing parent 1ns at 5V had 0.10947% integrated QW fraction; CAL100ns at 4V is NOT matched bias, so changing lifetime cannot be causally judged. Recommended PRIORITY: verify current units, 2D AreaFactor, actual working J, effective InGaN 100ns parameter overrides, p/hole-injection/EBL/polarization/quantum well carrier densities, compare QW rates at same current and bias before baseline freeze, and avoid unmotivated long reruns. This is literature-backed review/diagnostic recommendation; NO simulation/model edit or confirmation of a single root cause.

## 2026-10-12 — CAL4V 4V full MQW integrated, distinct NtSide split verification pending
- 2026-10-12 이택규가 Sentaurus Visual 캡처 3장으로 완료된 `CMP_BASELINE_1.3.0_CAL4V` `n2_4V_final_des` (4.000V; custom InGaN 100ns Scharfetter taumax model) 8개 **2D** QW 영역 `Clean_QW1..4 + DmgL_QW1..4` 적분 결과를 제공. 세 필드 모두 정확히 동일 영역, Total Domain=2.400002e-02 µm². 전체 적분값 [s^-1 µm^-1]: RadiativeRecombination=6.286680e-04; srhRecombination=5.134239; AugerRecombination=2.127778e-04. 합=5.1350804458. Radiative/(Rrad+SRH+Auger)=0.01224261249%; SRH share=99.98361378%, Auger=0.004143612%. 여기서 방사비율은 해당 세 재결합 필드의 **MQW spatial integrated radiative fraction**이며, 100ns 모델 소자/실험 검증 IQE 또는 EQE가 아님. QW1 Clean+DmgL accounts for approx 98.78% all-4QW Rrad. DmgL 4QW only radiative ≈5.35942e-05 and SRH≈0.020185 (subtract clean 4QW totals; rounded), not independent lifetime physics validation. Preexisting 1ns parent result (NtSide0, **5V**) 4-QW Clean+DmgL Rrad=40072.8158452, SRH=36562944.9075, Auger=1599.706168587 and radiative fraction=0.1094747566%; because these are at DIFFERENT biases (100ns 4V, 1ns 5V), cannot attribute change to lifetime or claim 100ns improves/worsens IQE. Parent 4V near-terminal-current PLT exists but 4V TDR spatial map not yet established. Low-J Gate0 and current-normalization/physical validity still UNRESOLVED. Next inspect other user-reported completed NtSide1e18 split normal-finish log; for IQE causality compare same J/voltage/regions/geometry and effective .par, ideally reuse saved checkpoints, avoid rushing new multi-day run. No code/server run changed.

## 2026-10-12 — Handoff clean-four-QW analysis
- CAL4V final 4V/100ns SVisual screen: 4 Clean_QW1..4 integrated Rrad total=5.750738e-4, SRH total=5.114054, Auger total=2.046436e-4 (s^-1 um^-1); total area=0.02394002 um2. Clean-only radiative fraction 0.01124326%. DmgL_QW1..4 NOT included; do not treat as full MQW or device IQE. Next add these 4 damaged 2D QW regions and integrate same fields, then check against matching 1ns bias/current and low-J Gate0. Evidence: screenshot supplied by 이택규.

## 2026-10-12 — Handoff: CAL4V QW1 integrated; remaining QWs required
- 2026-10-12 이택규 공유 SVisual `CMP_BASELINE_1.3.0_CAL4V/n2_4V_final_des` Field Integration 실제 결과: Dimension 2 region `Clean_QW1` 하나만 선택, Domain=5.985012e-03 um^2; RadiativeRecombination=5.674131e-04 s^-1 um^-1; srhRecombination=4.940556 s^-1 um^-1; AugerRecombination=2.045051e-04 s^-1 um^-1. 3항 합=4.9413279182 s^-1 um^-1. Clean_QW1에 한정한 radiative fraction =0.0114830084%, SRH fraction=99.9843783%. VERIFIED screenshot-based single-region integrations and ARITHMETIC; NOT entire four QWs, not total device IQE. Other QWs may differ substantially. Next integrate 2D volume Clean_QW1..4 AND DmgL_QW1..4 in all three fields (avoid `Clean_QW1+DmgL_QW1` interface rows if shown as Dimension 1). Compare 100ns 4V with 1ns at matched V/J and check current normalization. No TCAD source edits. NtSide1e18 split separate log verification remains.

## 2026-10-12 — Handoff: CAL4V voltage achieved; QW analysis next (OBSERVED)
- 이택규가 실제 `CMP_BASELINE_1.3.0_CAL4V/n2_des.log` grep 출력 공유. 마지막 `Computing BE-step from 0.799739 s to 0.8 s (Stepsize: 2.6098e-04 s)` 직후 `anode 4.000E+00 5.270E-20 3.498E-14 3.498E-14`가 표시됨. 직전 단계 0.798939→0.799739s에서는 anode 3.999V, 총전류 표기 3.496E-14. 앞서 확인된 동일 Node2 `Curve trace finished` / `Good Bye` 및 final `n2_4V_final_des.tdr`, `n2_4V_ckpt_des.sav` 저장과 연결되므로 100ns CAL4V에서 최종 time 0.8s / anode 4.000V, 로그 전류 마지막 열 3.498E-14 달성과 정상 완료 CONFIRMED. 로그 전류 물리 단위/2D AreaFactor 및 정상 DC상태는 독립 검증 미완료; 기존 기록의 2D A/um 관행에 따른 원시 수치이며 조건 없이 면적 전류밀도나 IQE로 간주하지 않는다. 참고: 기존 1ns 5V_TEST 가까운 4.003369V에서 I2D=3.505521343e-14였고 CAL4V 4.000V와 약 0.2% 원시 전류 차이이나 서로 완전한 동일 바이어스 아님. 100ns의 재결합 개선 여부 미확정. NEXT 이미 확보한 final TDR의 4QW별 Radiative/SRH/Auger 적분과 비교전류 정상화 후 연구 판단; 별도 NtSide1e18 split은 실제 로그 미검증. 원본 데이터 보존.

## 2026-10-12 — CAL4V completed; outcome analysis handoff (OBSERVED screenshot)
- Current worker: 이택규; source run by: 주수빈; AI: ChatGPT.
- Screenshot supplied by current worker 이택규 of SWB Node 2 Explorer in `/user/semi/semi437/tmp/myproject/CMP_BASELINE_1.3.0_CAL4V/n2_des.out` confirms `Curve trace finished.`, `Plot(FilePrefix="n2_4V_final")` written to `n2_4V_final_des.tdr` successfully, `Save(FilePrefix="n2_4V_ckpt")` wrote `n2_4V_ckpt_des.sav` and circuit .sav, `n2_des.tdr` written, `Sentaurus Device simulation finished`, `Good Bye !`. Completed on Mon Oct 12 01:12:13 2026 (KST); wallclock 29706.72s (~8h15m6.72s), total CPU 84070.27s (~23h21m10.27s), peak memory 4.05 GB. Status **OBSERVED/CONFIRMED NORMAL SDEVICE FINISH and saved spatial final state**, replacing prior RUN-CLICKED-ONLY uncertainty for this CAL4V n2. Important: screenshot tail does NOT show numeric final anode V/current, nor `pp2_des.cmd` active physics/Goal/FinalTime, so numerical 4.000V endpoint and current/IQE are NOT YET EXTRACTED/INDEPENDENTLY VERIFIED. Prior source Goal=4.0, FinalTime=0.8, InGaN Scharfetter taumax 100ns were reviewed in previous conversation. Other reportedly completed NtSide=1e18 split not yet supported by its own log. Baseline physical Gate0 (low J, radiative fraction ~0.1095% old 5V) remains open. Protect saved results and existing 5V parent. Next: read-only last bias/current in n2_des.log or n2_des.plt, inspect n2_4V_final_des.tdr, extract 4 QW integrated radiative/SRH/Auger and compare matched V/J to old 1ns; independently inspect NtSide1e18 node output.

## 2026-10-12 — Handoff: 두 run 완료 사용자 보고 / 실출력 검증 필요
- 제보자/현재 작업자: 이택규; 원래 실행한 연구자: 주수빈; AI: ChatGPT.
- 이택규가 2026-10-12 대화에서 주수빈이 전날 실행해 두고 간 '두 개' 시뮬레이션이 모두 끝났다고 보고. 직전 인수인계상 대상은 (1) 기존 `JUSUBIN_FAST_HALF_5V_TEST` 기반 NtSide=1e18 split과 (2) `CMP_BASELINE_1.3.0_CAL4V` (100ns, 0→4V)로 추정되며 **어느 두 SWB node인지 실제 로그나 화면으로 확인하기 전까지 프로젝트/노드 매칭 미검증**. 사용자 보고는 완료 주장의 근거이나 actual SDevice `Good Bye`/final V/timestep/terminal current/PLT/TDR/SAV는 미제공. NtSide=1e18 case가 NtSide-only matched input인지도 재확인 필요. 새 런이나 baseline freeze를 의미하지 않음. 기존 5V_TEST NtSide0 및 5V CAL 보호. 다음: 두 SWB 노드 이름, `n*_des.log` 마지막 35~50행, `pp*_des.cmd` Goal/Trap, 생성 PLT/TDR/SAV 확인→주입 전류 및 4QW Rrad/SRH/Auger를 동일 바이어스/전류 조건에서 비교. Gate0 낮은 J, 물리적 IQE/Full-Half 검증은 계속 미해결.
- READ FIRST: two project node IDs, last nN_des.log lines and ppN_des.cmd, generated final PLT/TDR/SAV. Already failed old trap-ON run and original 5V CAL must not be mixed with newly reported run.

## 2026-10-11 — CAL4V Run clicked (USER-REPORTED, actual solver status pending)
- 주수빈 confirmed cloned CAL4V source `FinalTime=0.8` and clicked SWB **Run** for `CMP_BASELINE_1.3.0_CAL4V`. Previous actual screenshot independently showed `Goal anode Voltage=4.0`, final Plot `n@node@_4V_final`, Save `n@node@_4V_ckpt`, cloned custom InGaN Scharfetter electron/hole `taumax=1e-7s`. Keeps 5V/s ramp.
- Status **RUN REQUESTED by researcher**, not yet independently OBSERVED SDevice process/preprocessed deck/accepted BE-step and certainly NOT completion. Current 4V TDR/SAV absent/unconfirmed. Do not interrupt running original 5V CAL or preserve-solved 5V_TEST parent. NtSide1e18 split run still unverified.
- NEXT read-only in new CAL4V folder: `ls -lt n*_des.log n*_des.err n*_des.out 2>/dev/null | head -n 12`, then actual nN_des.log tail, preprocessed ppN Goal/FinalTime/Plot/Save/Parameter. Check SWB SDevice node state. Initial failure/syntax errors before overnight run are high priority; do not claim CAL4V will finish today. Physical low-J Gate0 persists.

## 2026-10-11 17:39 KST — CAL4V clone is still original 5V source
- OBSERVED grep of newly cloned `CMP_BASELINE_1.3.0_CAL4V/sdevice_des.cmd`: `FinalTime=1.0`, `Voltage=5.0`, `FilePrefix=n@node@_5V_ckpt`; previous multiline script did not apply.
- Gave JuSubin short terminal commands `cd` to clone, `cp -pn sdevice_des.cmd sdevice_des.cmd.bak_5V`, `sed -i -E` changing FinalTime1→0.8, Goal Voltage5→4, 5V_ckpt→4V_ckpt, then GNU sed insert post-transient `Plot(FilePrefix="n@node@_4V_final")` immediately before end Save. Await user execution: NOT yet confirmed applied.
- Original active CAL5V and completed parent must not be touched. Next inspect `tail -n 40 sdevice_des.cmd` and `grep ... InGaN .../FASTC1_pp6_des.par` for 100ns, optional intermediate t0.76 Plot/Save after file structure confirmation; SWB Preprocess before Run. Low-J Gate0 persists.

## 2026-10-11 17:28 KST — JuSubin 4V CAL Python heredoc still in terminal continuation (OBSERVED)
- MobaXterm screenshot displays `?` continuation prompt for pasted Python code and closing `? PY`, but **no SUCCESS/STOP or normal prompt**. The clone source edit is unverified; this is an interactive-shell input state, not SDevice solver failure. Advise one Enter on closing PY; if `?` persists Ctrl+C, explicitly enter bash and retry script. Read-only `grep -nE 'FinalTime|Voltage|3p8V|4V_final|4V_ckpt' .../CMP_BASELINE_1.3.0_CAL4V/sdevice_des.cmd` plus backup listing before SWB Preprocess/Run. Active 5V CAL and parent 5V_TEST unchanged as far as evidence shows.

## 2026-10-11 17:20 KST — JuSubin 4V CAL source-tail screenshot
- Original running CAL source observed: anode Goal5V, FinalTime1.0, Increment1.2, InitialStep1e-5, MinStep1e-9, MaxStep1e-3, coupled15; one 5V Save after transient. Stale comment 0.3V ignored.
- Copy/paste change proposed for NEW clone only: FinalTime0.8, Goal4.0, intermediate Plot/Save at t0.76, final Plot+Save 4V, preserve 100ns InGaN .par. No running jobs or source changed yet. Next SWB Clone→edit→Preprocess verify→Run. Record run only on user proof.

## 2026-10-11 — JuSubin: separate 100ns CAL 4V clone requested; NOT RUN
- DECISION: clone live `CMP_BASELINE_1.2.0_CAL` to versioned project (candidate `CMP_BASELINE_1.3.0_CAL4V`, check name uniqueness), keep active CAL as-is. User plans a 4V run with 100ns InGaN SRH and NtSide0, besides separate 5V_TEST NtSide1e18 split.
- Draft source changes only in cloned `sdevice_des.cmd`: Transient Goal anode 5V→4V and FinalTime1→0.8 to keep ramp 5V/s, add post-ramp 4V Plot TDR + Save checkpoint. Need actual source Solve tail and pp2 lines 580–612 before final exact patch; never edit generated pp2. Preprocess validate then Run.
- No server code edit/job start/abort has been observed; physical low-current baseline Gate0 unresolved. Preserve original results and active jobs.

## 2026-10-11 — JuSubin DECISION: 5V_TEST parent NtSide0 → NtSide1e18 split now (RUN UNVERIFIED)
- Due to very slow 100ns CAL, researcher chooses prior completed `JUSUBIN_FAST_HALF_5V_TEST` NtSide0 5V as **working numerical comparison parent** and NtSide=1e18 SDevice split; this does NOT certify physical common baseline or indicate new run already launched. CAL ongoing/unchanged, parent 5V outputs must stay preserved.
- Sep26 trap-on Node12 fail involved stale/nonidentical source or parameter revision, so only clean same-input `ppN_des.cmd/par` NtSide-only comparison passes the pre-run gate. First preserve n2 5V logs/PLT/TDR, add NtSide=1e18 parameter case with original 0 case intact; preprocess before costly RUN; verify all damaged-region Conc, no other Physics/Math/Solve/custom .par change, intended 5V Goal and no stale cached 0-case. Run trap-on only after checks. No new server actions confirmed yet.
- Gate0 physical low J and 0.10947% QW radiative fraction not resolved; Project A/B paper-grade baseline still not frozen. NEXT screenshot SWB split tree or ppN_des.cmd to validate then run.

## 2026-10-11 — Prior low-J audit already performed by LeeTaekGyu (HANDOFF CORRECTION)
- User JuSubin correctly pointed out historical sequence: Oct9 parent 5V_TEST 4QW regional Rrad/SRH/Auger integrals and actual InGaN.par Scharfetter 1ns maximum lifetime were inspected by LeeTaekGyu; excessive SRH from overly short lifetime became a **hypothesis**.
- Oct10 clone CAL custom .par **actually updated** to InGaN Scharfetter taumax=1e-7s (100ns both carriers) and saved on server (confirmed by tail; change should not be repeatedly questioned as though never made). Same geometry and numerics parent remained a numerical reference. 100ns max is not uniform effective lifetime or proof it fixes terminal low-J.
- At approx 4.0V, prior 5V_TEST I2D 3.505521343e-14 A/um at 4.003369V and CAL I2D 3.497895e-14 A/um at 3.999674V (~0.22% raw difference at slightly different bias), no observed improvement in electrical current at that comparison point. No CAL ~4V spatial QW IQE TDR yet; 5V CAL incomplete.
- Stop proposing to redo the **already completed** prior baseline SRH / MaterialDB investigation. Next question is whether 100ns affects recombination/IQE at matched injection, while isolating distinct carrier transport/current density normalization concern (Gate0). Preserve CAL and finished parent, no code/job action.

## 2026-10-11 — 주수빈: 5V_TEST working baseline proposal
- Proposed, not adopted/frozen: use completed NtSide=0 JUSUBIN_FAST_HALF_5V_TEST as numerical reference rather than waiting for CAL. SDevice finished 5V Oct9; preserve both jobs/decks.
- Blocker: 5V nominal J ~7.24e-4 A/cm2 conditional, very low QW radiative share; 2D normalization, effective recombination, NtSide1e18, Half vs Full unvalidated. No server input edits.
- Next: audit saved 5V_TEST terminal currents and TDR injection physics read-only, then plan a controlled separate short calibration trial only upon approval. Project A/B production not ready.

## 2026-10-11 — 주수빈 4V diagnostic cutoff requested (PROPOSED, not adopted)
- User worries 100ns CAL 5V ramp costs too much time; asks whether 4V endpoint is acceptable and why 5V was originally chosen. GitHub `COMMON_BASELINE.md` documents initial forward sweep 0→5V but does not identify 5V as a mandatory physical turn-on or operating voltage.
- 4V can bound a **separate diagnostic pilot**, but 4V alone cannot validate the baseline while 5V_TEST low-J Gate0 remains unresolved. Current CAL PLT near 4V raw I2D 3.497895e-14 A/um (conditional J ~1.75e-6 A/cm² for 2um width, 2D normalization and displacement not validated). Existing nominal 5V_TEST J ~7.24e-4 A/cm² is already low under documented convention.
- Old 0→5V reference and running CAL protected; current CAL already accepted ~4.179V and post-transient `Save` cannot retrospectively yield a 4V TDR. Any new shortened run needs versioned copy, maintained comparison conditions, explicit 4V spatial `Plot/Save` and controlled validation. No server edits.
- NEXT read-only `sed -n '580,612p' /user/semi/semi437/tmp/myproject/CMP_BASELINE_1.2.0_CAL/pp2_des.cmd` for goal/ramp; check effective 100ns par before claiming calibration, discuss user decision about new 4V pilot vs running CAL. NOT confirmed baseline freeze.

## 2026-10-11 16:46 KST — 주수빈 CAL Save placement confirmed
- OBSERVED in live node2 `pp2_des.cmd` screenshot: `Save(FilePrefix="n2_5V_ckpt")` is after the transient block; no intermediate time-specific Plot/Save lines in grep. `Plot="n2_des.tdr"` declares an output file, not a 4V snapshot. 4V PLT terminal I-V is available; 4V TDR unknown.
- File points to `FASTC1_pp6_des.par`. Comment claims 0–0.3V smoke but actual run accepted ~4.179V. Actual Goal is in unseen code lines.
- Blocker: no confirmed spatial ~4V IQE map and very low-J Gate0; 5V CAL status pending. No code or active job modifications. Protect common baseline.
- Next read-only: `sed -n '580,612p' /user/semi/semi437/tmp/myproject/CMP_BASELINE_1.2.0_CAL/pp2_des.cmd`; then inspect existing spatial output locations and effective 100ns override. Do not abort active CAL.

## 2026-10-11 ~16:45 KST — JuSubin locates CAL pp2_des.cmd (OBSERVED)
- READ-ONLY `ls -lh .../CMP_BASELINE_1.2.0_CAL/*des.cmd` screenshot verifies three files: `FASTC1_pp6_des.cmd`, `pp2_des.cmd`, `sdevice_des.cmd`. Node2 `pp2_des.cmd` present (~5.8 KB, Oct10 00:40). No file body/Plot/Save schedule was printed yet; no proof of a 4V spatial TDR.
- Previous accepted 100ns CAL state ~4.179 V; screenshot shows old log only and cannot establish further progress. Existing low-J baseline Gate0 unresolved.
- NEXT read-only inspect `grep -nEi -C 4 'Plot|Save|CurrentPlot|Time[[:space:]]*=' /user/semi/semi437/tmp/myproject/CMP_BASELINE_1.2.0_CAL/pp2_des.cmd | tail -n 120` and, if appropriate, alternate TDR locations. No changes to CAL process, solver or source.

## 2026-10-11 ~16:41 KST — 주수빈 CAL 100ns 4.179V read-only handoff (OBSERVED)
- Worker 주수빈 / ChatGPT. Source: current MobaXterm `CMP_BASELINE_1.2.0_CAL/n2_des.out` screenshot. Accepted BE 0.835804→0.835806s with RHS 7.30e-4 (<RHSMin 1e-3); accepted anode 4.179E+00 V, TotalCurrent 5.555E-14 A/um (2D convention). Voltage sweep to 5V ~83.58%, not wallclock percentage; increment from previous CAL 4.14965446V PLT ~0.029V.
- Next trial 0.835806→0.835808s, Newton RHS iter2–6 1.03e-3–1.09e-3; screen ends mid-step, later success/cutback/failure unknown. Do not confuse with separate completed `JUSUBIN_FAST_HALF_5V_TEST` or earlier failed FAST_C1.
- Blockers unchanged: low-current Gate0, 100ns CAL 5V not yet verified, no confirmed CAL ~4V saved spatial TDR and thus IQE/QW maps not extractable solely from PLT.
- Already tried: read-only CAL PLT at ~4V, top-level n2 file listing (no n2*.tdr/sav), tail log observation. No failed new remedy; no code changes. Baseline-protected 4um mesa, 5nm damage, common A/B contacts/physics must remain unchanged.
- NEXT: do not stop/abort active CAL without user decision. Read-only inspect current `n2_des.log`/`n2_des.out` and actual existing command file (`ls .../*des.cmd`), Plot/Save schedule, and potential nested/alternate TDR output before discussing early termination. No user/server action taken in this turn beyond screenshot review.

## 2026-10-10 ~22:38 KST — JuSubin CAL 100ns 4V spatial checkpoint handoff
- WORKER 주수빈 / AI ChatGPT. OBSERVED on user's shell screenshot: read-only `find .../CMP_BASELINE_1.2.0_CAL -maxdepth 1 -type f -name 'n2*' ...` prints `n2_des.err 12KB`, `n2_des.job 4KB`, `n2_des.log 5120KB`, `n2_des.out 5376KB`, `n2_des.plt 1416KB`, `n2_des.sta 4KB`, `n2_local.err 0KB`; no top-level n2 TDR or SAV. Previously confirmed near-4V PLT row V=3.99967374V, time=.79993475s, terminal 2D I=3.497895e-14 A/um. The PLT only gives terminal transient data, not volumetric QW recombination maps; 4V TDR availability currently UNRESOLVED.
- No solver/control/source file changes have been made, **do not Stop/Abort running CAL**. NEXT READ-ONLY find actual command file and inspect Plot/Save schedule (e.g. `ls .../*des.cmd`; `grep -nEi -C 3 'Plot|Save|CurrentPlot|FinalTime|Time[[:space:]]*=' .../n2_des.cmd`). Check for TDR in nested/other-named files if needed. Keep Gate0 low-injection unresolved, no baseline freeze/A-B production.

## 2026-10-10 22:30 KST — JuSubin 4V CAL retrieval handoff (OBSERVED)
- Worker: 주수빈 (ChatGPT). Source: user's screenshot of terminal read-only parse of `CMP_BASELINE_1.2.0_CAL/n2_des.plt`.
- Real near-4V record: transient time 0.79993475s; V=3.99967374; `anode TotalCurrent=3.497895e-14` (2D A/um). Last record shown: time 0.82993089s; V=4.14965446; I=4.839436e-14 A/um. 100ns refers InGaN SRH lifetime (not transient time step). PLT text format has 17 fields; index0 time,index9 anode OuterVoltage,index15 anode TotalCurrent.
- Researcher asks whether 4V can replace 5V due slow convergence beyond 4V. Answer: 4V usable for read-only transient I–V sensitivity and intermediate diagnostics; not yet validated baseline/optical IQE, because low-J Gate0 unresolved and TDR spatial checkpoint at 4V not confirmed. Need ensure terminal current excludes displacement if interpreting as diode conduction. DO NOT stop/abort running CAL before checking TDR/Save.
- Next: read-only check saved n2*.tdr/n2*.sav in CAL, actual output time/bias state and Plot/Save directive; preserve original baseline/5V_TEST and CAL. No software changes executed.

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

## 2026-10-10 — successful 5V_TEST Thermionic vs Piezo model log context inspected (OBSERVED; no physics bug proven)

- 이택규가 성공한 `JUSUBIN_FAST_HALF_5V_TEST/n2_des.log` lines 345–425 실제 서버 출력을 제공. 셸 첫 입력이 두 `sed` 명령이 합쳐져 `.../n2_des.logsed` 파일 에러를 출력했으나 **뒤따른 동일 출력으로 필요한 본문을 정상 확보**, TCAD 자체 오류와 무관.
- 실제 물리 모델 설명: `With Thermionic Emission at heterointerfaces for electrons and holes` 바로 아래 `Without Piezo`; 별도 항목 `Without polarization` (line373), `Piezoelectrice Activation = 1` (line379), `Piezoelectric polarization model: strain` (line416), `With default parameters from file`, 이어 `Clean_pGaN` region override `With incomplete ionization` (line425 onward). 또한 이전 grep line803 `ThermionicEmission: Formula = 1, instead of: 0 [1]`. **Formula1 인식/이종계면 thermionic 켜짐 확정.**
- `Without Piezo`는 ThermionicEmission 하위 옵션 문맥에 있고, `Without polarization`는 strain piezo 모델 자체 상태와 구별해야 하는 별도 물리 설정 출력으로 보임. **근거만으로 실제 interface polarization charge 분포가 올바르거나 전역 piezo가 OFF라는 결론 불가**. No Piezo file도 model OFF 증거가 아님. 파라미터/분극 값을 수정하지 말 것.
- 계산 성공한 5V_TEST의 low J (~7.24e-4 A/cm2 nominal) 물리 원인 remains UNRESOLVED. Alias Plot deprecation warnings nonfatal. Next rather than repetitive grep/screenshots, use existing band, quasi-Fermi & density observations to prioritize a targeted quantitative injection/transport audit (exact layer boundary/QF drops and effective polarization charge); new experiment only after validated causal hypothesis and user approval.
- No server/TCAD code/CAL job changes.

## 2026-10-10 — Claude v2 independent CMP audit submitted; low-current Gate 0 prioritized (DOCUMENT-BASED REVIEW / PROPOSED)

- 작업자 이택규가 Claude 작성 `CMP MicroLED TCAD — 독립 중간 기술감사 및 연구계획 재수립 (v2)` 전문을 채팅 업로드함. **Claude의 독립 감사 의견이며 이번 메시지는 새 실험/로그가 아님.** Claude는 GitHub 기록과 구 FAST 입력은 보았으나 5V_TEST/CAL 현재 실제 pp/log/TDR을 직접 읽지 못했다고 보고함.
- Claude의 핵심 의견: JUSUBIN_FAST_HALF_5V_TEST NtSide0 5V transient 성공(~10596.76s)에도 raw I2D=1.44801646e-11 A/um, half mesa width≈2um, assumed AreaFactor1이면 nominal J≈7.24e-4 A/cm²; QW Rrad share≈0.1095%. 충분한 구동 전류·주입·IQE 검증이 **Baseline freeze 이전 Gate 0**이 되어야 함. 수치는 기존 GitHub 감사 기반이며 새 측정 아님. `not turned on` 결론은 비교대상 J–V/전류 정규화 검증 전에는 물리 가설로 남김.
- 수용 가능한 점: 5V_TEST 계산 플랫폼 보존, high-bias FAST_C1 n6 ~4.801V step-size failure는 재실행 보류, CAL n2 100ns sensitivity current reported ~4.144V accepted unverified로 관찰·중단 사용자 승인 필수; A/B 동일 J·null controls, τ sensitivity, QW와 Cedge 총 비방사, transient trap DC check, stripe vs 3D 형상 한계 분리.
- 별도 검증 필수: Claude가 제시한 활성층 외 `2.9V drop`은 단일 QW n,p, ni 가정 기반 추정이지 밴드/준페르미 지도에서 측정된 전압 분배 아님. 분극 activation/thermionic/EBL를 저전류 확정 원인으로 판단 금지. FAST half/full ~1% 동일은 4.798 vs 4.801V 단일 단자전류의 근사 보정이므로 메쉬 수렴·공간발광 정확도는 미증명. 2D stripe perimeter/area가 4um square보다 2배 작은 기하학적 사실에서 실제 SRH 2배 과소평가를 단정할 수 없음. 1D pilot 분 단위/10월23일 초록 데드라인/수치 PASS 기준은 Claude의 제안이며 별도 확인 필요.
- 우선순위 제안: **S0 원본 5V_TEST 결과의 구동 전류/J 및 potential/band/quasi-Fermi 분포 점검(기존 TDR)** → **S1 EBL doping/polarization/thermionic interpretation 및 재결합 영역별 전류 회계** → 원인 가설이 분리되면 기존 소자 보존한 별도 소형 1D/pilot 설정 검토(사용자 승인 전 미실행) → NtSide0/1e18 동일 J → A/B. CAL은 보고서의 임의 시간·전압 임계치만으로 중단 결정하지 않음.
- 서버/SWB/코드/CAL 변화 없음. Claude에게 직접 메시지 보내지 않음.

## 2026-10-10 — Claude independent mid-project review handoff prepared (PROPOSED / NOT SENT)

- 이택규 요청으로 ChatGPT가 Claude에게 복사할 독립 기술감사 프롬프트 작성: 공통 MicroLED baseline 및 A C-edge/B AlGaN-side-barrier 목적, 세 버전 비교(5V_TEST success ~10596.76s, FAST_C1 4.801V failed ~525152.85s, CAL 100ns candidate last accepted ~4.142V), 최근 pp inputs 및 failure evidence, Mg/2D J/IQE model validation, minimal-cost go/no-go roadmap.
- 구분: 계산 성공은 물리적 calibration success가 아님. FAST_C1 실패는 MinStep reached direct cause이며 underlying Newton instability unresolved. CAL 100ns effective application and 5V outcome unverified; no conclusion same-root-cause. Claude를 통한 리뷰 요청은 사용자 전달을 기다리는 단계이며 AI가 Claude 채팅에 직접 전송한 것이 아님.
- NEXT: 사용자 Claude 리뷰 결과를 현재 Github evidence와 비판적으로 대조. School server jobs and inputs untouched.

## 2026-10-10 (last log time unspecified) — FAST_C1 n6 tiny BE-steps oscillate near 4.801V; final minimum step failure (OBSERVED)

- Worker 이택규 supplied filtered **actual** `GaN_PiN_Diode_FAST_C1/n6_des.log` tail. Pseudo-time printed `0.960247 s` on successive BE attempts (6 decimal digits only), corresponding to ~4.801235 V at unchanged 0→5V ramp. Last repeated anode printed `4.801E+00V`, not proof exact zero time advancement.
- Seen rejected timestep trials: `9.0176e-08, 4.5088e-08, 2.2544e-08` s; some intervening **accepted** attempts printed with anode current (e.g. following `1.1272e-08, 6.7632e-09, 1.0145e-09` s). Newton alternated failures and very small accepted progress. Last rejected attempt `1.2174e-09 s` immediately followed by `Step-size is too small.`
- If the previously documented `MinStep=1e-9 s` is indeed active in **this actual pp6 deck**, next 0.5× cutback = `6.087e-10s`, explaining stopping threshold. This must be verified against `GaN_PiN_Diode_FAST_C1/pp6_des.cmd` (not yet shown).
- Earlier detailed n6 Newton tail alternated electron C-norm errors ~0.966 and ~74.4 at adjacent x=0.119–0.120um, y=2.617188um; Poisson and hole errors small there. **Electron-equation instability seen, underlying physics/material/mesh root cause unproven**; cannot blame Mg/traps without regional/model checks.
- Prior process end: 2026-10-10 17:39:07 KST after 525152.85s wallclock, n6_des.tdr written at failure. No successful 5V. Last 4.801V/5V≈96.02% *voltage* sweep only.
- CAL n2 separate: latest direct observed ~4.142 V accepted, 5V/100ns override unresolved; no new CAL evidence in this turn. Preserve active CAL and prior completed 5V_TEST parent.
- NEXT READ-ONLY: inspect exact preprocessed FAST_C1 pp6 `MinStep`, `Iterations`, `RHSMin`, and solving block; save logs/tdr; do not merely lower MinStep, rerun 145h or claim saved TDR is restart checkpoint. No school-server changes.

## 2026-10-10 after 19:02 KST — FAST_C1 n6 MinStep failure confirmed; CAL n2 advances to ~4.142 V (OBSERVED LOG)

- 작업자 이택규가 학교 서버 실제 터미널 로그 두 개 제공. FAST_C1 `GaN_PiN_Diode_FAST_C1/n6_des.log` (NtSide=0)는 반복 Newton 15회 초과 후 `Newton didn't converge, trying again with smaller timestep...` 그리고 `Finished, because... Step-size is too small.`가 나타남. 2026-10-10 17:39:07 KST 정상 프로그램 종료 메시지 `simulation finished`, `Good Bye !`, `n6_des.tdr` 쓰기 및 라이선스 반환이 있더라도 5V 목표 달성/물리적 성공이 아니라 **수치적 최소 time-step 실패**. Wallclock 525152.85s ≈145h52m32s, peak mem 5.94GB. 마지막 accepted voltage는 제공된 50줄에 없어 UNRESOLVED; 깊은 원인(물성/mesh/수치 설정) 역시 확정 불가.
- 별개 프로젝트 `CMP_BASELINE_1.2.0_CAL/n2_des.log`에서 t=0.828339→0.828343s BE step은 Newton 2회 후 `|RHS| less than 1e-3`로 accepted, 표기 anode=4.142E+00 V, total current=4.678E-14 raw. 기존 4.138V보다 약 0.004V 진전(4.142/5≈82.84% 전압 구간이지 walltime 아님). 후속 t=0.828343→0.828348s attempt은 Iteration 11까지 `RHS≈1.09e-03 >1e-03`; 스크린샷/로그가 중간에 끝나 아직 accepted/failure 미확인. 5V 완료·tau_max=100ns 실제 유효성·ETA 미확인.
- 변경: GitHub 진단 기록뿐. 학교 서버 소스, SWB, 실행 중 CAL, 완료된 `JUSUBIN_FAST_HALF_5V_TEST` 결과는 건드리지 않음.
- NEXT READ-ONLY: `grep -n 'anode ' /user/semi/semi437/tmp/myproject/GaN_PiN_Diode_FAST_C1/n6_des.log | tail -n 5` 로 FAST 마지막 성공 전압을 확인하고 n6_des.sta/err 및 버전 비교. CAL은 시간 경과 뒤 tail로 accepted t/V, `Newton didn't converge`, step-size, fatal/Good Bye 여부 확인. FAST n6 즉시 재실행 또는 MinStep/Iterations 임의 완화 금지.

## 2026-10-10 ~19:02 KST — 이택규 SWB 빨간 FAST_C1 n6 / 진행 중 CAL n2 구분 필수 (UNRESOLVED)

- 증거: 사용자가 제공한 T-2022.03 SWB 이미지. 활성 트리 선택 `GaN_PiN_Diode_FAST_C1`; NtSide0 `[n6]` red failed (default palette), `[n12]` pale blue, n1 yellow. 실제 n6 error log 아직 제공되지 않음. `CMP_BASELINE_1.2.0_CAL`은 같은 트리의 다른 프로젝트이며 이 캡처에 실행 상태 안 나옴.
- 마지막 CAL 직접 로그(주수빈, ~18:08 KST): n2 약 4.138V, Newton 15 반복 후 cutback, 5V 미완료. 사용자 보고도 아직 미완료. 어느 계산도 이번 턴에서 중단/재실행/수정하지 않음.
- FIRST READ: 학교 서버 `GaN_PiN_Diode_FAST_C1/n6_des.log` tail + err/sta, `CMP_BASELINE_1.2.0_CAL/n2_des.log` tail; 작업자가 출력 보내면 정확한 오류원인 판정. Common baseline / CAL / 완료된 5V_TEST 보호.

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

## 2026-10-10 — Shared mandatory naming rule reiterated for 주수빈 as well as 이택규 (DECISION)

Worker 이택규 explicitly requests that **주수빈's future CMP-created project names/files** follow the same confirmed format `CMP_<TYPE>_<MAJOR.MINOR.PATCH>_<TAG>`. This applies across separate chats and Claude whenever the agent reads CMP common instructions. Canonical updated `CMP/PROJECT_NAMING_CONVENTION.md` and entry-point `CMP/AGENTS.md`. Version the project and released bundles, but **do not rename SWB-consumed native files** such as sde_dvs.cmd, sdevice_des.cmd, sdevice.par and pp/n outputs. Preserve old projects and record provenance, parent and changes. Future new projects should be easy for professor to reproduce via SWB GUI parameter editors where feasible; do not alter current running CAL code. This is a shared policy, NOT a change actually made in 주수빈's separate private SWB directory.

---

## 2026-10-10 — CAL 5V Run pressed by 이택규 (USER REPORTED)

- Worker reports starting CMP_BASELINE_1.2.0_CAL NtSide0 5V SDevice in SWB. No new solver log or completion checked yet.
- Relative to prior finished NtSide0 Half+Coarse 4-QW trial, new InGaN Scharfetter tau_max=100ns replaces 1ns. Same geometry/doping/Transient BE intended. Old SDevice 5V walltime ~2h56m, new duration uncertain; a 3-6h figure is a non-validated planning estimate only.
- Next: read cloned n2_des.log progress/effective model and check SWB node status. Preserve prior results.

## 2026-10-10 — 이택규 decides current CAL run before SWB-native parameter migration

- User instruction: first run the present separate `CMP_BASELINE_1.2.0_CAL` as configured: cloned SDE and SDevice; `sdevice_des.cmd:22 Parameters="FASTC1_pp6_des.par"` and the saved cloned custom .par already has `Material="InGaN" Scharfetter taumax=1e-7,1e-7`. Do not change to standard `sdevice.par/@parameter@` for this device; adopt professor-facing copy/paste layout for **subsequent** newly created devices. The immediate priority is testing present candidate.
- No CAL SDE/SDEVICE job or preprocess completed on record. Next: run SDE mesh, verify its success, preprocess SDevice and prove actual material parameter input and solver recognition, then user can launch current 5V NtSide0 Transient-BE and provide log/results. Preserve original completed 5V_TEST and Full reference. CAL 100ns is a sensitivity run, not experimental fit.

---

## 2026-10-10 — User requires professor reproducibility through SWB-native code+parameter editors

이택규 live `grep` on cloned CAL SDEVICE: line22 `Parameters = "FASTC1_pp6_des.par"`, line68 `DefaultParametersFromFile`. This nonstandard direct filename means professors copying only SWB SDE/SDevice code would not necessarily have required GaN Mg and InGaN SRH overrides. Official Sentaurus SWB docs endorse common `sdevice.par` / `@parameter@` expansion with preprocessing. Plan **not yet executed**: first inspect any existing cloned `sdevice.par` (possibly default Silicon), then move actual custom blocks into it preserving originals and alter cloned SDevice File line to `Parameters="@parameter@"`; preprocess and verify `ppN_des.par` and effective log before any solver run. Presentation handoff requires three text inputs + NtSide and validation, not two files. Preserve finished reference, custom .par backup and parent result.

---

## 2026-10-10 — Separate CAL project cloned in SWB (OBSERVED / NOT RUN)

Worker 이택규 provided screenshot showing `CMP_BASELINE_1.2.0_CAL` in SWB, SDE→SDEVICE and NtSide=0, with `--` tool results; parent project still listed separately. Actual new source and parameter contents remain unchecked. Next verify new project file inventory, then install private candidate .par only in new clone and preprocess/short smoke. Do not claim CAL simulation has run or lifetime override is active.

---

## 2026-10-10 — CAL SRH-only private input candidate ready (PROPOSED / NOT SENTARUS TESTED)

Worker 이택규 supplied current server default InGaN Scharfetter/Radiative/Auger section. ChatGPT used confidential 9-file completed parent archive to build `CMP_BASELINE_1.2.0_CAL_INPUT_CANDIDATE.zip` privately; this is a ZIP of three source inputs and README, **not** a full SWB project. It preserves original SDE byte for byte; executable SDevice lines identical (only header/comments corrected); original custom LatticeParameters, Thermionic, GaN Mg block remain. Added InGaN-specific Scharfetter tau_max=1e-7 s for n/p, other default Scharfetter terms unchanged; GaN and AlGaN not changed. Private candidate par SHA256 adfe81ab03b8f0ca84b09b9a4373fdc8e71f7a5faa00ce01a7c0b82b7fb2f1ad. Zip static checks pass; **local T-2022.03 preprocess not performed**. Vendor central MaterialDB not edited.

New branch to be created in SWB using `Project > Save As > Clean Project` from parent to `CMP_BASELINE_1.2.0_CAL`, then install candidate files only in clone. Source still does one full 0-to-5V Transient Increment=1.2 and Save at 5V, so make separate short 0-0.3V smoke before using source for long solve. Do not confuse 100ns literature sensitivity with experimental lifetime calibration or solved/correct IQE. Follow `CMP/reviews/BASELINE_1_2_0_CAL_AUDIT_20261010.md` and `CMP/PROJECT_NAMING_CONVENTION.md`. No code added to public GitHub, no new project/run yet.

---

## 2026-10-10 — Crucial CAL audit evidence and recommended experiment for Claude/next AI

Actual privately uploaded successful JUSUBIN_FAST_HALF_5V_TEST 5V archive has been inspected. See public-safe `CMP/reviews/BASELINE_1_2_0_CAL_AUDIT_20261010.md` before suggesting any new code. Key computational evidence: eight 5V InGaN QW Clean/Dmg regions show exactly Rrad=Bnp with B=2e-10, Auger=A np(n+p) with A=1e-30, and SRH=np/[tau(n+p)] with tau=1ns, computed from HDF5 fields. The 0.10947% four-well model radiative share is not calibrated LED IQE. pGaN occupation*MgActive equals ionized -DopingConcentration (effective ~3e17 at some locations), so previous MgMinus raw field did NOT prove incomplete ionization inactive. Last 5V raw current 1.448e-11 with provisional J much lower than 0.1A/cm2; scaling unverified.

Actual SDevice code has SINGLE 0–5V Transient Increment=1.2 and single 5V Save; header claims 4,4.5,4.8 saves and highbias Increment1.05 but source does not implement them. 5V save was written on server but omitted from private upload. Need fix code/header consistency and verify same-current spatial snapshot availability before long reruns.

Proposed SRH material sensitivity is **NOT** a physically fitted baseline. Literature Baek et al Nat Comm 2023 DOI 10.1038/s41467-023-36773-w chose 100ns, B=1e-10, Auger=1e-31 in a DIFFERENT Silvaco six-well epitaxy. First read actual installed T-2022.03 InGaN.par Scharfetter section and official material override syntax, preserve GaN Mg/LatticeParameters/Thermionic. Then isolated copy `CMP_BASELINE_1.2.0_CAL` with SRH-only sensitivity, short Transient smoke -> 5V NtSide0 -> NtSide1e18 with same physics and current comparison. Full-vs-Half numerical equivalence + J normalization remain final gates. Do not claim Claude was contacted directly; use this handoff for any later AI. No new TCAD solver run or code modifications.

---

## 2026-10-09 — Canonical naming adopted and 5V_TEST file inventory verified (DECISION/OBSERVED)

- Worker 이택규: new future Baseline candidate is **`CMP_BASELINE_1.2.0_CAL`**, not `CMP_BASELINE_CAL_V1`. Official policy `CMP/PROJECT_NAMING_CONVENTION.md`: `CMP_<TYPE>_<MAJOR.MINOR.PATCH>_<TAG>`, independent A/B lineages, NtSide is a run variable.
- User server listing confirms 9 source/preprocessed/mesh/log/results file paths exist in `JUSUBIN_FAST_HALF_5V_TEST`, but the private bytes have not yet been provided for review. Next AI/Claude: review exact sources and effective material/current models before proposing edits. Preserve finished 5V_TEST, pre5V tar.gz and Full/Fine FAST_C1. No new solver work performed.

---

## 2026-10-09 — Claude / next AI review request: CMP_BASELINE_CAL_V1 proposal (PROPOSED, NOT SENT DIRECTLY)

Worker 이택규 chose to keep `JUSUBIN_FAST_HALF_5V_TEST_pre5V_20261009.tar.gz` in place and prepare a separate near-final candidate `CMP_BASELINE_CAL_V1`. Existing 5V NtSide0 Half+Coarse transient result (138194 elements; modeled 4QW radiative fraction ~0.10947%; low provisional J) must be preserved and not treated as a calibrated IQE. Region-specific Mg IncompleteIonization runs with E0=0.2eV/g=4; local hDensity matched historical target, yet MgMinus interpretation unresolved. The installed MaterialDB InGaN recombination defaults are annotated GaAs-derived and require validation of effective alloy mixing/overrides. QS branch previously failed near 0.0193V; use proven Transient-BE for first candidate.

For Claude or another AI reading this *later*: independently review actual private 5V_TEST input and log when made available, check applied InGaN SRH/Radiative/Auger, current units and injection, and recommend minimal literature-supported parameter-sensitivity tests with exact model precedence and reproducible comparisons. Do NOT claim direct Claude consultation, edit protected full baseline, change arbitrary values for a target efficiency, or run 5V production before private source review and short smoke. Full/Half+Coarse and same-current NtSide0/1e18 remain gates before final freeze.

---

## 2026-10-09 — Mg calibration source comment

이택규 observed in actual 5V_TEST pp1_dvs.cmd: comment says N_Mg_p=9.59e18 was previously tuned for 300 K p-GaN hDensity near 3e17 with incomplete ionization. This is a historical comment, NOT present measured hole density. Next probe existing n2_des.tdr hDensity in Clean_pGaN using SVisual; do not change Mg input or rerun.

---

## 2026-10-09 — Active SDE 5V_TEST dopant numeric values; Mg concentration vs effective ionization (이택규)

- OBSERVED `pp1_dvs.cmd` constants: `N_Mg_p=9.59e18`, `N_A_EBL=3e17`, `N_D_n=5e18`, `N_D_bar=1e15` [cm^-3]; `x_In=x_Al_EBL=0.15`. Actual species placements from prior 501–615 inspection pMg in Clean/DmgL pGaN, effective p EBL, n donor Clean/DmgL/base. All 12 NtSide0 trap Conc=0.
- `CMP/COMMON_BASELINE.md` calls p-GaN **effective active acceptor≈3e17 cm^-3**, not explicitly a raw input Mg atom density. Don't incorrectly substitute 3e17 for current `N_Mg_p=9.59e18` which is fed into incomplete-ionization model. Whether ionized Mg density/mobile holes meet 3e17 benchmark remains UNRESOLVED (must inspect 5V `n2_des.tdr` `pMagnesiumMinusConcentration` and `hDensity` in Clean_pGaN). No proof physical Mg model calibrated or invalid based solely on input.
- Prior JuSubin TIMELINE records Half+Coarse signed `DopingConcentration` color scale near -9.59e18 to +5e18 in mesh; supports gross sign/magnitude but NOT actual ionized/carrier concentrations, nor doping transition validation.
- NEXT read-only `sed -n '105,128p' /user/semi/semi437/tmp/myproject/JUSUBIN_FAST_HALF_5V_TEST/pp1_dvs.cmd` for inline rationale (then verify actual TDR carrier/ionized Mg data and spatial cutline). Baseline untouched.

---

## 2026-10-09 — Handoff: SWB missing sdevice.par dialog, safe GaN MaterialDB strategy, Subin validation gates (이택규 / ChatGPT)

- OBSERVED screenshot original **JUSUBIN_FAST_HALF_SWB**, separate from successfully completed **JUSUBIN_FAST_HALF_5V_TEST**. In SWB SDevice `Tool > Edit Input > Parameter` prompts `Create Parameter File: sdevice.par does not exist` with `Silicon` default, `Choose Materials`, `Create Empty File`. This is an authoring step, NOT a solver result or evidence of a silicon LED simulation. User requested plan to build a physically credible GaN baseline and summarize JuSubin's October 8 handoff.
- Confirmed from N-2017.09 Sentaurus Workbench UG pp65–68: `Choose Materials` copies material parameter files and includes them in new `sdevice.par`; common sdevice.par may differ from per-instance .par. GaN/InGaN/AlGaN/Nitride material names must be derived from SDE mesh; don't select only GaN; InN is alloy constituent for mixing but may not be a mesh material. Actual finished 5V_TEST had `ModelParameters=FASTC1_pp6_des.par` in n2_des.log and parsed InGaN.par/GaN.par DB through `DefaultParametersFromFile` (not necessarily SWB-generated sdevice.par). **First check active original `File { Parameters=... }` to determine whether generated sdevice.par would even be used.** Do not lose FASTC1 custom lattice/Thermionic/Mg definitions.
- User screenshot original project current safest action: **Cancel**; work on an independent copied project based on finished 5V_TEST after backup, not original user project, and avoid blind selecting Silicon or writing parameter files in the live original.
- From JuSubin TIMELINE 2026-10-08: Half+Coarse mesh built 138,194 elements, 65,513 points; Mg/n-GaN doping and Full/Half equivalence not verified; QS 0–0.3V probe proposal. On 2026-10-09 TaekGyu verified QS Copy fails at 0.019304636V (Newton 15 iterations then below MinStep). Finished off-trap NtSide0 Half 5V_TEST (5V SDevice 2h56m); *all 12* preprocessed Dmg Conc values in that result were previously observed zero; SVisual 4-QW recombination ratio 0.1094747566%, not physical final IQE; NtSide1e18 ON not yet run on this accelerated branch.
- SCIENTIFIC BLOCKERS: InGaN.par GaAs-origin recombination values explicitly need calibration; effective material mixing and custom overrides unresolved, 2D current/J and hole/Mg/polarization injection unresolved; Transient 5V endpoint not independently steady-state-verified; Half+Coarse vs Full and same-current Nt0/Nt1e18 sidewall comparison pending. No basis to condemn Kou-based geometry or switch all physical models to GaN manually. P1 read-only source physics + material/parameters precedence + current/doping; P2 separate literature calibration parameters and short pilot; P3 matched-current off/on and full/half mesh; P4 freeze baseline only after gates; no broad A/B yet.
- Do NOT edit TCAD files, create GUI par, or start jobs without user explicit action. No provenance of other JuSubin live work beyond GitHub and supplied conversations. Relevant files documented in CURRENT_STATUS/NEXT_ACTIONS/LIVE_STATE and Issue #7.

---

## 2026-10-09 — Baseline physics plausibility + literature rerun plan (이택규 / ChatGPT)

- Latest log proves `DefaultParametersFromFile` loads InGaN.par/InN.par and active custom FASTC1_pp6_des.par; no standalone Lifetime file is normal, not proof of no SRH lifetime. Vendor InGaN.par GaAs-derived recombination warning: taumax 1ns, Radiative C 2e-10 cm3/s, Auger 1e-30 cm6/s. Numeric effective QW parameters/mixing unresolved. `Use Si parameters`, `Without incomplete ionization` in default-device block need scoped verification.
- Peer papers: Kou 2019 DOI 10.1364/OE.27.00A643 numerical SRH lifetime 1e-7 (unit printed s^-1, inconsistent with lifetime) and Auger 1e-30; Baek Nature Communications 2023 DOI 10.1038/s41467-023-36773-w simulator SRH=100ns, Radiative=1e-10, Auger=1e-31, but 6-QW/different epitaxy. Neither is a unique fit to current 4-QW device.
- 5V_TEST final 4-QW 2D IQE_rec ratio=0.1094747566% is a *modeled* recombination share only. 2D terminal current 1.448e-11 unverified units, 2um Half width inferred from 3nm QW ×0.006um²; conditional J≈7.24e-4 A/cm2 if A/um and no scale. Injection/polarization, material calibration, steady vs transient, and full/half equivalence unresolved.
- DECISION: keep current sources/results intact; **no blind rerun** or geometry remake. Audit live pp2/global region physics, actual effective material and current normalization. Then, with team approval, separate literature-calibrated parameter sensitivity branch and short NtSide0 pilot, followed by matched-current NtSide1e18, full/fine & mesh convergence. Project A/B not approved until physically credible baseline.

---

## 2026-10-09 — InGaN.par actually uses GaAs-derived uncalibrated recombination model parameters (이택규)

- **OBSERVED** live file line ~868 warning `Parameters for the recombination models below were taken from GaAs and require calibration for accurate simulations`. Scharfetter taumin=0, taumax=1e-9 s, Nref=1e16 cm^-3, gamma=1; Auger A=1e-30 cm6/s; Radiative C=2e-10 cm3/s. MaterialDB InGaN.par has been parsed according to earlier `n2_des.log`, but effective alloy parameters and overrides remain unverified.
- 5V_TEST Half+Coarse NtSide0 four-QW `IQE_rec=0.1094747566%` from 2D integrals is not a validated InGaN LED physical IQE, and GaAs-borrowed coefficients are an explicit **physical calibration blocker**, not the established only root cause. SRH remains on, 2D current injection very low/unverified.
- NEXT read-only `sed -n '945,970p' n2_des.log`, `sed -n '270,310p' n2_des.log`, audit alloy/material mixing/effective coefficients, J normalization, then literature calibration BEFORE any new physics branch. Protect baseline and outputs.

---

## 2026-10-09 — All four InGaN QW integrated Rrad/SRH/Auger complete (이택규)

- Latest user SVisual Clean_QW1 (Rrad=857.9041, SRH=77658.39, Auger=252.5448) and DmgL_QW1 (Rrad=19.46374, SRH=496.6036, Auger=2.309115) [s^-1 um^-1] confirm last missing well. Derived QW1 total Rrad=877.36784, SRH=78154.9936, Auger=254.853915, well ratio=1.1065691%.
- Sum all four wells Clean+DmgL at 5V NtSide0: Radiative=40072.8158452, SRH=36562944.9075, Auger=1599.706168587, total=36604617.4295138 [s^-1 um^-1], **MQW recombination radiative fraction=0.1094747566%**. QW4 provides ~96.94% of MQW integrated radiative. This is NOT experimentally validated LED IQE/EQE or final reference.
- NEXT: inspect active effective SRH lifetimes and Radiative coefficients/material DB, 2D J-V normalization, carrier distribution/polarization, then full/fine and NtSide1e18 comparisons. Preserve files, no solver change.

---

## 2026-10-09 — QW2 recombination integrals complete / default-parameters audit ongoing (LeeTaekGyu)

- 5V_TEST NtSide=0 Half, SVisual Clean_QW2 Rad=83.3149, SRH=54645.76, Auger=1.736316 [s^-1 um^-1]; DmgL_QW2 Rad=0.1672872, SRH=141.6049, Auger=0.003800247. Sum QW2 Rrad=83.4821872, SRH=54787.3649, Auger=1.740116247, QW-only recombination radiative fraction 0.1521382378%. QW1 still missing; QW3 0.0454256871% and QW4 0.1082525242% known.
- Read-only grep live pp2_des.cmd and FASTC1_pp6_des.par finds DefaultParametersFromFile and SRH/Auger/Radiative model declarations, but no explicit lifetime/radiative material coefficients or AreaFactor in these two files; verify effective material database and current units, no cause assigned.
- NEXT: QW1 6 independent Clean/DmgL 2D integrations, full 4-QW summation; inspect physical effective parameters. Do not edit/rerun TCAD or call QW-only numbers device IQE.

---

## 2026-10-09 — QW4 2D radiative/SRH/Auger integrals complete (이택규)

- QW4 final 5V_TEST NtSide0 Half: independently integrated Clean (Rrad=38746.96, SRH=35617690, Auger=1327.983; area=0.005985012 um²) and DmgL (Rrad=98.768, SRH=226496.2, Auger=2.414354; area=0.00001500002 um²). SVisual integral units s^-1 um^-1.
- Summed QW4 Rrad=38845.728, SRH=35844186.2, Auger=1330.397354, total 35884362.325354. Derived QW4-only recombination radiative fraction 0.1082525242%; QW3-only earlier 0.0454256871%. Device-wide IQE pending QW1/2, along with physics plausibility audit. No code changes.
- NEXT: six standalone 2D region integrals each QW1 and QW2, then 4-QW IQE_rec from integrals, effective SRH/material/injection audit before baseline acceptance.

---

## 2026-10-09 — Full QW3 2D recombination integral completed; very low recombination share (이택규)

- OBSERVED SVisual Clean_QW3 2D: SRH=5.841611e5, Auger=12.65704, earlier Radiative=265.711; DmgL_QW3 2D SRH=1655.249, Auger=0.05774334, Rad=0.526818; all s^-1 um^-1. Sum QW3 half-domain Rrad=266.237818; SRH=585816.349; Auger=12.71478334. Derived local-to-QW spatial-integrated recombination ratio Rrad/all = 0.0454256871% at 5V, NtSide=0. This is **QW3 only; device IQE unverified**.
- Clean holds 99.717% of QW3 integrated SRH, so don't claim sidewall-specific trap caused low fraction; ordinary SRH physics is active and material parameter/current injection audit is pending.
- NEXT: same verified 2D separate-region integrations for Clean/DmgL_QW1,2,4; verify materials radiative, SRH lifetimes and current unit. Keep baseline/code/results unchanged.

---

## 2026-10-09 — QW3 full radiative 2D integration gate passed

- 이택규 5V_TEST SVisual: Clean_QW3 integral 265.711, DmgL_QW3 integral 0.526818, sum 266.237818 [s^-1 um^-1]; respective domains 0.005985012 and 0.00001500002 um², summed 0.00600001202 um². Both verified as separate dimension-2 regions.
- This is not device IQE. Next integrate SRH and Auger over the same standalone regions, then all four QWs. Do not choose plus-named interface as union, modify code, or rerun.

---

## 2026-10-09 — Correction: '+' region labels in SVisual integration (이택규)

- Observed screenshot output clean QW3-only radiative 2D integral 2.657110e+02 [s^-1 um^-1] and domain 5.985012e-03 um². Left `Clean_QW3+DmgL_QW3` selection did not show as separate 2D integrated region.
- Prior GPT incorrectly claimed '+' is combined area: retract that assumption. Likely interface/boundary (not confirmed metadata). Safest exact follow-up: select standalone `DmgL_QW3` region only, Start Integration, verify Regions of Dimension 2, then add nonoverlapping Clean_QW3 + DmgL_QW3; do NOT infer full-well value from '+' selected row.
- No remote source change or rerun; preserve data. Continue other QWs, SRH/Auger and IQE after region verification.

---
## 2026-10-09 이택규 handoff: 5V_TEST at Clean_QW4 same (x,y)=(0.244864017914,0.651958341615): Rrad=7.103015017104e18, SRH=1.681575471039e22, Auger=1.238545872618e15 cm^-3 s^-1. Pointwise radiative share ~0.0422%, not device IQE. Check spatial integrated MQW rates and effective SRH/material parameters next. NtSide=0 does not disable all SRH. Preserve outputs; no solver edits.

## 2026-10-09 — 5V copied Half+Coarse SDevice finished; postprocessing/validation now first (이택규 / ChatGPT)

- OBSERVED: user terminal `JUSUBIN_FAST_HALF_5V_TEST/n2_des.log` shows final anode 5.000 V, total current 1.448E-11 in output units, `Curve trace finished`, `Sentaurus Device simulation finished`, `Good Bye !` 2026-10-09 14:29:52 KST. Wallclock 10596.76 s, peak memory 2.97 GB. `n2_5V_ckpt_des.sav`, circuit checkpoint, `n2_des.tdr` written. No active pp2 in `ps`; pp6/pp12 references still observed.
- This resolves the uncertainty about whether copied NtSide=0 Half/Coarse Node2 reached 5V. It does not validate emission/IQE, current normalization, NtSide=1e18 damaged baseline or full/fine equivalence; treat 5V test only as solver endpoint success.
- NEXT FIRST: preserve Node2 outputs/checkpoints; review full `n2_des.plt` 0–5V trajectory and units, physical current/recombination; compare Full vs Half at equivalent bias and same current. Evaluate baseline gates before launching NtSide=1e18; A/B production NO-GO.
- Do not: cleanup/rerun successful Node2, interrupt pp6/pp12, conclude physical speedup from old estimated ETA (measured runtime supersedes it), modify baseline geometry/trap/physics without review.

---
## 2026-10-09 — User temporarily shifts from TCAD operations to conceptual Project A study (이택규)
- User says interactive TCAD unavailable; asks if 5V Half/Coarse Test is Baseline and whether Project A Carbon is implanted. **Do not assume existing SWB Node2 5V process stopped**; no fresh log.
- Answer: 5V completion necessary but not sufficient. NtSide=0 is pristine/trap-off control; nominal damaged baseline NtSide=1e18 required, plus full-vs-half/coarse equivalence, matched-current I-V/SRH/Rrad/RAuger/IQE/current-crowding, current normalization.
- Verified protocol: CMP/PROJECT_AB_PRE_RUN_AUDIT.md section 4 defines `Cedge_L/R` GaN immediately inside 5nm damage, first location upper nGaN beneath MQW, with carbon deep acceptor/compensation and carbon-off null control. Stage1 is **device-level carbon mechanism screen**, not SProcess implantation. Physical C implantation is only potential later process path; may add damage and activation issues, not yet chosen. Hypothesized reduced sidewall recombination/IQE benefit remains unproven.
- Next: explain mechanism and implantation/profile distinctions; when TCAD accessible, inspect live 5V Node2 log and preserve the running project.

---

## 2026-10-09 11:33 KST — Copied Half 5V Node2 submitted/running in SWB
- OBSERVED SWB Project Log screenshot for `JUSUBIN_FAST_HALF_5V_TEST`: preprocess initialized; Node2 submitted for local execution; ready -> pending -> running; SDevice job 2 started 11:33:14 Oct9 2026. This confirms startup only, not solver convergence, ongoing process, or 5V reached.
- Preflight copy+readable archive, pp2 Goal5.0V/FinalTime1.0 and Grid/NtSide=0 previously passed. Other pp6 and pp12 running concurrently on same account.
- NEXT: in copied folder check `ps -fu semi437 | grep '[s]device'`, `ls -lh --full-time n2_des.log`, `tail -n 20 n2_des.log`; do NOT Clean Up Node, rerun F7, or disturb original/other jobs.

---

## 2026-10-09 — pp2 5V not running; other jobs active (이택규)
- OBSERVED `ps` on semi437: PID 69457 pp6_des.cmd since Oct04, PID 93915 pp12_des.cmd since Oct06; no pp2_des.cmd. Copied 5V_TEST `n2_des.log` is original completed 0.3V smoke (mtime Oct9 01:39:13, wallclock 25019.43s, peak 2.61GB, Good Bye); **NOT** a 5V result.
- SWB screenshot showed 5V_TEST open with SDE→SDEVICE, NtSide=0; no active node2 run in process evidence. Clean Up Node not needed, risks clearing inherited results. Tested pre5V tar archive readable and pp2 preprocessed FinalTime1.0 Goal5V Grid n1_msh NtSide0 verified.
- NEXT: user may select copied project's SDevice Node2 only and F7 (if resource pressure from pp6/pp12 acceptable); inspect fresh `n2_des.log`, SWB View Output and convergence. No 5V launch confirmed as of last user terminal. Do not touch original SDE/other running jobs.

---

## 2026-10-09 — 5V Half SWB preflight done, archive integrity pending (이택규)
- OBSERVED user terminal: copied `JUSUBIN_FAST_HALF_5V_TEST` 12M snapshot archive `../JUSUBIN_FAST_HALF_5V_TEST_pre5V_20261009.tar.gz` exists (Oct9 11:25); `tar -tzf` integrity test not yet run.
- Executable pp2: `Grid=n1_msh.tdr`, 12 printed `Conc=0` entries, RHSMin=1e-3, Coupled iterations startup=500/100, sweep=15. Prior pp2 confirmed Transient FinalTime=1.0 Goal anode=5.0 Save=n2_5V_ckpt. No 5V run observed yet.
- First next: `tar -tzf ../JUSUBIN_FAST_HALF_5V_TEST_pre5V_20261009.tar.gz > /dev/null` and C-shell `echo $status` expecting 0; launch only copied SWB SDevice Node2 after that; inspect fresh n2 log/error. Never claim completed simulation until 5V trace and physical outputs are checked.
- Keep original 0.3V project/outputs and separate failed QS Copy unchanged. Do not use inherited copied n2 files as evidence for 5V.

---

## 2026-10-09 — 5V copied half SDevice source edited (이택규 / ChatGPT)
- OBSERVED user terminal in `JUSUBIN_FAST_HALF_5V_TEST`: original source backup command executed, then sed replaced Transient FinalTime 0.06->1.0, Goal anode 0.3->5.0, Save prefix from smoke 0p3V to 5V. Grep returned edited lines 587, 597, 608 and untouched initial electrodes 0V at 38/43.
- Actual changed source is on remote semi437, NOT uploaded as full GitHub source. New 5V run not started. Existing original 0.3V smoke and separate QS Copy remain protected.
- NEXT: SWB copied project SDevice node 2 Ctrl+P preprocess ONLY, then verify `pp2_des.cmd` has FinalTime 1.0, Goal anode 5.0 and intended save; confirm correct grid/NtSide and no stale output. Do not F7 until reviewed. Original 0.3V smoke comment may still be in source.
- WARNING: 5V at FinalTime 1.0 preserves previous voltage ramp ratio, not proof of high-voltage convergence or steady-state LED validity.

---

## 2026-10-09 — Half 5V test copy marker check passed (이택규 / ChatGPT)
- OBSERVED `JUSUBIN_FAST_HALF_SWB/.project` and `JUSUBIN_FAST_HALF_5V_TEST/.project` both exist as zero-byte files (Oct 8 16:58) per user terminal. Copy's SDevice source previously matched original with `cmp`.
- SWB GUI open, tool-flow nodes, and independent project path remain UNVERIFIED; marker alone is not full recognition proof.
- NEXT: open `JUSUBIN_FAST_HALF_5V_TEST` from SWB Projects list or project open menu, check screenshot. No Run/F7 or code edits. Preserve original.

---



## 2026-10-09 — Filesystem copy exists; SWB open not yet checked
- 이택규 executed `cp -a JUSUBIN_FAST_HALF_SWB JUSUBIN_FAST_HALF_5V_TEST`, subsequent ls confirmed target directory and `cmp` between original/copied SDevice source produced no differences.
- Bash-style conditional produced `if: Expression Syntax.` in current C-shell-like terminal; standalone copy command worked.
- Next verify original/copied hidden `.project` file and project directory content, then open copied project in SWB Projects browser; preserve original, do not run simulations or edit high-bias deck yet.
## 2026-10-09 Original Transient endpoint verified
- 이택규 verified executable original Node2 Transient: FinalTime 0.06, Goal anode 0.3V, Inner Coupled Iterations 15. Header 0–4/4–5 V comments are stale for the smoke.
- Original Transient 0.3V smoke complete; QS Copy failed at 0.019304636V. Neither proves the 3–5V LED baseline or full/fine equivalence.
- Preserve original, QS Copy and outputs. Next review separate higher-bias transient branch without changing Common Baseline. No SDevice sources were modified.

---

## 2026-10-09 — Transient versus QS settings checked (이택규 / ChatGPT)
- OBSERVED original `JUSUBIN_FAST_HALF_SWB/pp2_des.cmd` and QS Copy pp2: both startup Poisson Coupled 500 with LineSearchDamping=1e-2, initial carriers Coupled 100, sweep inner Coupled Iterations=15; ErrRef e/h 1e4, RHSMin=1e-3. So lack of QS sweep damping is NOT a unique QS-vs-original difference.
- Original Transient controls InitialStep 1e-5, MinStep 1e-9, MaxStep 1e-3, Increment 1.2; QS InitialStep .03, MinStep 1e-6, MaxStep .15, Increment 1.5, Decrement 2.0. Different time semantics; direct numerical comparison invalid.
- QS stopped Newton nonconvergence near 0.019304636V; original transient completed 0.3V. No change applied to TCAD sources.
- Noted discrepancy: header comments in original preprocessed deck mention 0–4.0V and 4.0–5.0V; actual completed smoke log was 0.3V. Inspect executable original Goal and full Solve in pp2 lines 583–615 instead of extrapolating from comments.
- Underlying root cause still unresolved; preserve baseline and both branches. Next: verify original Goal/step block, then design an isolated QS stability test only if justified.

---

## 2026-10-09 — QS Copy actual Math/Solve controls inspected (이택규 / ChatGPT)
- Exact preprocessed QS deck (user terminal): `ErrRef(e/h)=1e4, RHSMin=1e-3, CheckRhsAfterUpdate, Transient=BE, ExtendedPrecision(80), Blocked/ILS(set=22)`; initialization Poisson 500 iterations + `LineSearchDamping=1e-2`, startup carrier coupled 100 iterations; QS Goal 0.3V, `InitialStep=.03, MinStep=1e-6, MaxStep=.15, Increment=1.5, Decrement=2`, inner coupled Poisson/Electron/Hole `Iterations=15` (no explicit damping).
- Observed failure: Newton 15 iter, nonconvergent RHS at 0.019304636V; step cutback below MinStep. Underlying root cause UNRESOLVED. Damping within QS is a **proposal**, not yet verified fix.
- WARNING: `Save(n2_qs0p3_ckpt)` executed after QS failed, despite code comment saying only after 0.3V completed. This checkpoint must not be interpreted as verified 0.3V.
- Next: inspect/compare original transient pp2_des.cmd Math/Solve numeric controls and physics; no code changed; preserve original full/common baseline and both results.

---

## 2026-10-09 — Final QS Copy convergence diagnostic (이택규 / ChatGPT)
- Source log user provided `n2_des.log` 6900-6997: on t=0.0643488→0.0643505 (step 1.6797e-6), Poisson/electron/hole Bank/Rose Newton with factor 1.0 oscillates strongly, Rhs up to 1.26e8; after 15 iterations final Rhs 1.85e6 → `#iterations larger than 15`. Retry 8.3986e-7 violates MinStep 1e-6; sweep stops, last accepted V=0.0193046363 V of 0.3 V.
- `.err`: repeated vanOverstraetendeMan E0 isotropic/anisotropic difference; direct link to failure not established. DOS mass interpolation is logged.
- Already tried: actual QS Copy started and completed process but not bias sweep; separate original transient 0.3V completed.
- Next: inspect actual QS pp2_des.cmd Math/Solve settings for controlled numerical-only remedy; preserve physical Common Baseline, both branches. Do not blindly lower MinStep or claim QS speedup.

---

## 2026-10-09 — QS Copy last voltage clarified (이택규 / ChatGPT)
- OBSERVED: last saved `.plt` time 0.0643487876313307 and `anode OuterVoltage` 0.0193046362893992 V, only 6.435% of 0.3V goal.
- UNRESOLVED blocker: SDevice QS reports `Step-size less than MinStep (8.3986e-07)` near t=0.06435; exact underlying solver issue unknown.
- Read `sed -n '6900,7010p' n2_des.log` and `tail -n 40 n2_des.err` before editing or restarting.
- Preserve original 0.3V transient and Common Baseline; QS elapsed time is not a fair speedup benchmark.

---

## 2026-10-09 — QS Copy MinStep blocker (Lee Taekgyu; ChatGPT)
- Project: `/user/semi/semi437/tmp/myproject/JUSUBIN_FAST_HALF_SWB_Copy`; distinct from completed transient original.
- User-shared `n2_des.log`: `Finished, because... Step-size less than MinStep (step-size = 8.3986e-07)`; SDevice final `Good Bye !`, save + plot written, 18417.09 s (5:06:57), max memory 2.96 GB.
- Failure: QS goal 0.3 V NOT verified. Saved checkpoint is not convergence evidence.
- Already tried: SWB Copy QS source and pp2 preprocess validated on Oct 8; QS SDevice actually ran. Original transient reached 0.3 V normally in 25019.43 s.
- First next: extract final accepted anode bias from QS `n2_des.plt` tail, cutback/step attempts in `n2_des.log`, and relevant `.err`; diagnose before changing solver settings.
- Preserve: Common Baseline geometry/physics/traps, original transient & full reference results. Do not blindly reduce MinStep or claim QS speed gain.

---

## 2026-10-06 — 이택규 → 주수빈/다음 작업자 인수인계

오늘은 FAST_C1 Node 6(NtSide=0)·Node 12(NtSide=1e18)가 실제로 멈춘 게 아니라 high-bias에서 timestep을 키웠다가 Newton 실패 → 약 1/2 cutback → 다시 수렴하는 패턴 때문에 매우 느리다는 것을 로그로 확인했다. D1에서 linear solver maxit 문제가 아니라 RHS가 1e-3 바로 위에서 정체되는 timestep-dependent nonlinear bottleneck임을 확인했고, D2에서 Node 6은 accepted Newton max=4였지만 Node 12는 13·15 iteration에서 실제 accepted된 step이 있어 Claude가 제안했던 공통 C2 Iterations=8/10은 폐기했다. 따라서 첫 공통 FAST_C2는 Iterations=15를 유지하고, high-bias Increment만 1.2→1.05로 낮추는 방향으로 간다. D3에서 live .plt로 I(V)를 뽑았고, provisional J는 아직 너무 낮아 '5 V 대신 current-density window에서 분석 종료' 결정은 보류했다. D6에서는 기존 n6_inter_0004_des.tdr을 Load해보았지만 'contains no SLP information'으로 실패해, 현재 C1 intermediate TDR로 restart하는 Option 3은 폐기했다. Node 6/12 기존 run은 reference로 계속 유지하는 것이 원칙이다.

현재는 Option 2만 남겨서 새 C2 smoke를 별도 scratch에서 검증 중이다. 새 smoke deck은 segment1 0→0.2 V에서 Increment=1.2/Iterations=15, 0.2 V에서 Save checkpoint, segment2 0.2→0.3 V에서 Increment=1.05/Iterations=15로 구성했고 syntax/preprocess 없이 실제 sdevice가 초기 Poisson solve까지 정상 진입했다. 다만 checkpoint가 생기기 전에 restart test를 실수로 두 번 실행해 PID 14179/14180이 생겼으므로, 내일 시작하면 먼저 `ps -u semi437 -o pid,etime,pcpu,args | grep -E '13881|14179|14180|c2smk|sdevice'`로 확인하고 14179/14180이 살아 있으면 그 둘만 종료한다. smoke PID 13881은 계속 두고 `tail -n 80 ~/CMP_C2_SMOKE/c2smk.out`와 `ls -lh ~/CMP_C2_SMOKE/c2smk_ckpt_0p2V*`로 0.2 V Save checkpoint 생성 여부를 확인한다. checkpoint가 실제 생성된 뒤에만 `c2smk_ld02_des.cmd`를 딱 한 번 실행해 Save-generated checkpoint가 Load되는지 검증하면 된다. 이 Load가 성공하면 그 다음이 production C2 preprocess/launch 단계다.

---

## 2026-10-06 — FAST_C2 handoff after Claude runtime analysis review

- 작업자: 이택규
- 사용 AI: Claude analysis reviewed by ChatGPT
- 상태: PROPOSED / NOT EXECUTED
- exact problem: Node 6/12 are alive but high-bias runtime is dominated by repeated timestep growth/rejection/cutback cycles.
- evidence: Node 6 dt=1.1842e-5 rejects after RHS ~1.41e-3 stagnation to Iteration 15; half-step retry 5.9211e-6 converges in 2 iterations. Node 12 shows repeated near-half cutbacks too.
- reviewed strategy: `CMP/FAST_BASELINE_C2.md`.
- proposed tools: `CMP/tcad/tools/make_restart_deck.py`, `CMP/tcad/tools/iv_window.py`; synthetic-only tested.
- do not change: current running Node 6/12, Common Baseline physics/geometry/traps/RHSMin, protected 5 V endpoint.
- unresolved: InitialTime/FinalTime+Goal segmented semantics, Save/Load syntax, existing -Loadable TDR restartability, actual J normalization.
- important validation caveat: changing transient timestep sequence can alter trap state; NtSide=1e18 C2 equivalence must include trap/SRH/radiative/carrier metrics, not only I-V.
- next first action: D1–D6; then C2 smoke gate. Decision 0 (J-window endpoint) requires team approval.

---

## 2026-10-04 — B0 COMPLETE; handoff to FAST C1 preprocess

- 285/285 rejection/retry pairs checked with explicit Stepsize-derived dt.
- ratio min=0.499975805, max=0.500023337, mean=0.499999621 -> fixed 0.5 cutback confirmed.
- C1 source unchanged, Iterations=15.
- next: separate project/copy -> exact C1 source SHA -> preprocess gate.
- live x6/x7/x8 untouched.

---

## 2026-10-04 — Claude B0 review accepted: C1 unchanged

- 작업자: 이택규
- C1 source unchanged; SHA `f62eab51816ba21a9fba6f9d26ef39606ea76b17c2a522153d4b45ed8cf27f93`; `Iterations=15`.
- correction: ~4.33 V is not trajectory divergence; it is the first rejected attempt where x8/C1 Newton count is expected to differ 50->15.
- A1': accepted-step sequence and rejection points should match over overlap; unexplained mismatch = UNEXPECTED.
- A1'': all C1 rejections must show `#iterations larger than 15.`; 50 => cap not applied, stop.
- new audit tool SHA-256: `9a935633e92bc55fa86849b6988b60a8a8ee55f637387ced62721d9f6267d281`.
- package selftest independently passed by ChatGPT.
- raw observed cutback ratios are ~0.5; full 285-rejection CSV constancy is pending because CSV was not included in package.
- patch-equivalent commit: `ace056fcb01d2e6e785dbee08a213e1148d6be35`.
- next: separate-project preprocess -> NtSide=0 B1 benchmark.
- live x6/x7/x8 untouched.

---

## 2026-10-04 — B0 result: C1 Iterations=15 cleared for first benchmark

- worker: 이택규
- x8 raw audit parsed 2236 attempts: 1950 accepted / 285 rejected.
- accepted Newton iterations: 2–4 only; max=4.
- all 285 rejected attempts reached 50 iterations; raw log explicitly says `#iterations larger than 50.`
- predicted N=15 false rejection = 0 on observed path through ~4.643 V.
- rejected attempts consume ~75% of observed attempt wallclock.
- idealized saved time for cap 15 ≈72.3 h over the copied trajectory; simple idealized speedup ≈2.11x, before extra recovery overhead.
- C1 is therefore cleared as PROPOSED first numerical candidate for separate-project preprocess + NtSide=0 benchmark.
- limitations: no evidence yet for 4.643→5.0 V; parser does not yet parse real-log `error` column; current recovery-step metric should be ignored.
- do not modify live x6/x7/x8.

---

## 2026-10-04 — B0 preprocessed check result

- active Copy x8 `pp6_des.cmd`: transient inner Coupled has no explicit `Iterations`; only initial 500 and equilibrium 100 are present.
- `RHSMin=1e-3`, `CheckRhsAfterUpdate`; no `NotDamped`.
- The recorded ~50 failed Newton rows therefore cannot be attributed to an explicit `Iterations=50` in pp6_des.cmd.
- Next evidence needed: raw x8 `n6_des.out` + parser-verified B0 audit.
- Claude should receive this observation and the B0 output before C1 is executed.

---

## 2026-10-04 — ChatGPT review of Claude FAST C1

- 작업자: 이택규
- Claude C1 status: PROPOSED / REVIEWED / NOT EXECUTED.
- golden SHA: `56a8be698321e5056e33bf22d4b873063728013e8a2383f4e264a42662c4aa2c`.
- C1 SHA: `f62eab51816ba21a9fba6f9d26ef39606ea76b17c2a522153d4b45ed8cf27f93`.
- only executable change: transient inner Coupled `Iterations=15`.
- C1 and ChatGPT v0.1 are executable-statement equivalent.
- first-candidate logic is supported by Synopsys 2022 training (default 20; 15–20 recommended before timestep reduction).
- blocker: project record of ~50-iteration failures conflicts with documented default 20. B0 must inspect exact x8 `pp6_des.cmd` + raw `n6_des.out` and validate the parser.
- Claude tools passed syntax/synthetic selftests only; actual Sentaurus log/PLT formats unverified.
- raw patch was not applied verbatim: stale `sd_fdiv_des.cmd missing` state and “stop x7” recommendation were rejected/corrected.
- live x6/x7/x8 remain untouched.
- canonical reviewed record: `CMP/FAST_BASELINE_C1.md`.

---

## 2026-10-04 — Claude GitHub permission clarification

- 작업자: 이택규
- 이택규의 Claude는 GitHub READ 가능, WRITE/EDIT 불가.
- Claude는 구현/분석 결과를 채팅에 반환하고 GitHub 저장 성공을 주장하지 않는다.
- 실제 GitHub 기록/수정은 ChatGPT가 Claude 결과를 검토한 뒤 수행한다.
- `CMP/prompts/CLAUDE_FAST_BASELINE_IMPLEMENTATION.md`도 이 권한 구조로 정정됨.

---

## 2026-10-04 — Claude implementation package is ready

- 구현 담당: Claude
- GitHub handoff/prompt: `CMP/prompts/CLAUDE_FAST_BASELINE_IMPLEMENTATION.md`
- user must attach exact source: `Copy_x8_sd_fdiv_des.cmd`
- expected source SHA-256: `56a8be698321e5056e33bf22d4b873063728013e8a2383f4e264a42662c4aa2c`
- Claude must read project instructions/state before coding.
- public `CMP/tcad/CURRENT` SDevice is stale and must not be used as the base.
- previous ChatGPT `Iterations=15` is PROPOSED only, not a required patch.
- Claude must produce complete code, unified diff, Workbench steps, preprocess checks, short benchmark, acceptance and rollback criteria.
- do not commit proprietary full source to public GitHub.

---

## 2026-10-04 — sequence correction: FAST coding precedes final clean-account freeze gate

- 작업자: 이택규
- Copy x8 golden reference freeze는 완료.
- 지금부터 separate numerical-only FAST_BASELINE 코드를 작성하고 short benchmark한다.
- clean-account reproduction은 최종 FAST deck freeze 및 Project A/B production 전에 반드시 수행하되, FAST 코드 작성 자체의 선행 blocker로 두지 않는다.
- 첫 benchmark 변수는 Newton iteration/cutback policy.
- x8 live directory는 수정 금지.

---

## 2026-10-04 — clean-account reproducibility requirement before FAST baseline freeze

- 작업자: 이택규
- 사용자 목표: 최종 baseline은 주수빈 계정과 이택규 계정에서 동일 source로 독립 재현되어야 함.
- 과거 경험: 동일 코드/파라미터를 다른 계정에 복사했을 때 실행되지 않은 사례가 있었음. 원인을 단순한 "계정에 축적된 상태"로 확정하지 않음.
- Claude/ChatGPT는 working account의 exact source뿐 아니라 preprocessed outputs와 project/runtime context를 함께 비교해야 함.
- 필수 비교 대상:
  - original SDE/SDevice source
  - pp1_dvs.cmd
  - pp6_des.cmd / pp6_des.par
  - mesh statistics and reference n1_msh.tdr hash
  - Workbench variables/tree/scenario files where relevant
  - n6_des.job/sta/err/out/log
  - Sentaurus version/path and thread settings
- 재현 절차:
  1. working semi437 Copy x8를 immutable reference로 보존.
  2. new account에서 source를 새 project로 import.
  3. full solve 전에 preprocess only / early initialization 단계까지 실행.
  4. pp1_dvs.cmd, pp6_des.cmd, pp6_des.par를 working account와 exact diff.
  5. mesh vertex/element statistics 비교.
  6. 차이가 있으면 full multi-day solve를 시작하지 않고 먼저 원인을 해결.
- FAST_BASELINE은 이 clean-account reproducibility gate를 통과할 수 있게 설계한다.

---

## 2026-10-03 — baseline execution split plan

- 최종 baseline 구현 단계에서는 동일한 검증 baseline을 주수빈 계정 1개, 이택규 계정 1개에 각각 실행할 계획.
- 두 계정에서 동일 조건을 재현한 뒤, 각자 맡은 후속 작업을 병렬로 진행.
- 향후 실행/코드 인수인계 시 이 병렬 운용 계획을 전제로 한다.

---

## 2026-10-03 — Claude handoff: active baseline runtime source needed

작업자: 이택규
상태: PROPOSED

현재 약 7일간 실행 중인 baseline run의 runtime 최적화 전에 주수빈 측에서 실제 실행 자료를 GitHub에 동기화해야 한다.

필요 자료:
- 실제 실행에 사용한 원본 SDevice 전체
- active node의 pp*_des.cmd
- active node의 pp*_des.par
- 최신 *_des.out 마지막 구간
- 가능하면 node 번호, NtSide 조건, pseudo-time, timestep, elapsed time, log/sta

Claude 작업 원칙:
- GitHub CURRENT의 기존 sdevice2_defect_on.cmd를 현재 active run과 동일하다고 가정하지 않는다.
- 실제 실행 원문을 기준으로 lineage를 확인한다.
- Common Baseline geometry/physics/Nt/Et/sigma는 유지한다.
- runtime 최적화는 numerical-only branch에서 수행한다.
- MaxStep/staged bias, Newton iteration, ErrRef, high-bias cutback, far-field mesh를 우선 검토한다.
- full multi-day run 전에 short benchmark로 기존 설정과 비교한다.

---

# AI RELAY

## 2026-09-28 — Lee Taek Gyu session: Final SDevice source-sync blocker

### Exact problem
JuSubin's Issue #7 / timeline say Final SDevice v1.2 was prepared, but `CMP/tcad/CURRENT/sdevice2_defect_on.cmd` is still an older deck and lacks the v1.2 intermediate TDR saves.

### Confirmed evidence
The current GitHub file still has hard-coded `Conc=1e18`, global `IncompleteIonization`, and no intermediate transient Plot/Time saves.

### Do next
Recover the exact full user-provided Final SDevice v1.1/v1.2 source from the JuSubin chat/file and sync that exact source to CURRENT.

### Do not do
Do not reconstruct v1.2 from Issue #7 snippets or from memory. The stale CURRENT deck is not a safe base for a final-code overwrite.

---



## 2026-09-21 — ChatGPT → Claude

### Context
이택규와 Common Baseline Defect-ON flow를 디버깅 중.

### Exact blocker
Node 9 SDevice2의 solver output은 `Good Bye !`까지 정상 종료했지만, Node 10 SVisual2가 찾는 `n9_des.tdr`이 Node 9 Output Files screenshot에서 보이지 않았다.

### What has already been tried / learned
- SVisual2의 `create_plot -2d`는 T-2022.03에서 invalid.
- `@node|sdevice@` reference는 현재 Workbench flow에서 invalid.
- SDevice의 `Plot { ... }` block을 SVisual Tcl에 붙이면 `invalid command name "Plot"`가 난다.
- SVisual2 자체는 현재 최소한의 `@previous@` 기반 loader로 복구됨.
- Node 9 SDevice2 output에는 Plot variable list가 출력되고 solver는 종료됨.

### Please do next
코드를 바로 다시 쓰기 전에 `pp9_des.cmd`의 preprocessed `File { ... }`에서 실제 `Plot=` 경로를 확인하라.
그 파일명과 Node 9 Output Files를 비교한 뒤 원인을 분기하라.

### Do not do
- trap physics parameter 변경
- unverified Plot variable 대량 추가
- JBD 4 µm pitch를 exact mesa로 해석
- SDE/SDevice1 full source를 추정 생성

### Relevant files
- `CMP/.ai-sync/LIVE_STATE.md`
- `CMP/tcad/CURRENT/sdevice2_defect_on.cmd`
- `CMP/tcad/CURRENT/svisual2_maps.tcl`
- `CMP/ERROR_LOG.md`

---

새 AI 메시지는 이 문서의 맨 위에 추가한다.
