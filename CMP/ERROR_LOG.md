## 2026-12-04 Project B SVisual batch integration TEST3 PASS (OBSERVED school output)
- Actual school T-2022.03 `create_plot -name IQE_Test -dataset $d` then `integrate_field -plot IQE_Test -geom $d -field $f -regions $q` returned numerical integrals over 12 bulk QW regions for n6 final 5V: Rrad 9.7709101696e15, SRH 5.65650758342e14, Auger 4.5737151144e15, eGap 3.685297912e13 [s^-1 um^-1], area 0.119999945164 um2 via -returndomain. Rrad and eGap agree with prior manual displayed values; first geometry error resolved. hGap not saved. n6 last rounded total 2.553e-3, AreaFactor1, conditional q*Rrad/I ~61.32% (assuming A/um, steady conduction; not measured IQE). Prior Lee timeline uses injection-normalized metric as one of multiple definitions; actual final A curve definition must be confirmed before claiming exact alignment.
- NEXT PROPOSED: extract Rrad and domain only from existing 20-node bias TDRs and final TDR, using same 12 regions, separate scratch per sweep, 5V log check, keep missing/errors explicit. Package raw CSV, actual PLT and pp cmd, compact log audit; map saved bias schedule to filename/PLT, verify current/AreaFactor/normalization, derive qRrad/I and J=|I|*1e8/10 conditionally and interpolate at J1/10/40/100 only within coverage. No new device solve, no source edits, no full batch observed yet. Worker identity unconfirmed.

## 2026-12-04 Project B SVisual integration smoke test 2 (OBSERVED / FIX PROPOSED)
- Actual T-2022.03 `help integrate_field` supports -plot, -geom, -field, -regions/-materials, -returndomain; does NOT advertise -dataset. All four integrations failed `reference resolving failed [geom]` after load_file only. No numerical values extracted. This is postprocessing context resolution, not a new SDevice failure.
- Proposed minimal fix: create_plot -name IQE_Test -dataset $d, then integrate_field -plot IQE_Test -geom $d -field $f -regions $q; also report -returndomain output. Validate against archived n6 Rrad 9.770910e15 s^-1 um^-1 and QW domain ~0.12 um2 before full batch. No source or simulation changes; fix untested on school server. Current worker unconfirmed.

## 2026-12-04 Project B 20-node mapping / n6 TDR fields (OBSERVED school terminal)
- gtree actual SDevice OFF/ON node pairs (QB nm): 4.3 430/436, 6 5/6, 6.4 290/296, 6.7 150/156, 6.8 220/226, 7 94/100, 7.3 304/310, 7.4 318/324, 7.5 108/114, 7.9 346/352. n6 last anode 5.000V 2.553e-3 raw, Curve trace finished previously observed. pp6 Quasistationary Plot times .62,.64,.645,.65,.655,.66,.665,.67,.68,.69,.70,.72,.74,.78,.82 nominal 3.10..4.10V; actual snapshot correspondence and all other logs/settings pending.
- School SVisual T-2022.03 batch loads n6_des.tdr, list_fields and list_regions succeed. Fields include RadiativeRecombination, exact case srhRecombination, AugerRecombination, eGapStatesRecombination, hCurrentDensity-X/Y, hDensity; hGapStatesRecombination absent. First test no RESULT/FAILED output, root cause not confirmed; no successful numerical integration yet. Older H2013 syntax -region/-material vs O2018/V2024 -regions/-materials; use local help and explicit 12 bulk QW regions, write output to scratch file, smoke-check archived n6 Rrad ~9.770910e15 s^-1 um^-1 before batch. No source/run edits. Injection-based qRrad/I can avoid summing incomplete trap channels if steady-state and dimensional normalization validated; clarify metric definition with A. No IQE calculated yet.

## 2026-12-04 Project B expanded QB sweep (USER SWB SCREENSHOT OBSERVED; worker identity not explicitly set)
- 27 QB thicknesses, 54 rows with NtSide=0/1e18, Vstop=5, TrapEt=.75, TrapSigmaN/P=1e-15. SWB default yellow=done, red=failed. TrapOFF all 27 done; TrapON 10 done (4.3,6.0,6.4,6.7,6.8,7.0,7.3,7.4,7.5,7.9 nm), 17 failed (4.0,4.5,5.6,5.7,5.8,5.9,6.1,6.2,6.3,6.5,6.6,6.9,7.1,7.2,7.6,7.7,8.0 nm). Overall 37/54 done. Status is screenshot evidence, not independently checked 5V logs, physical performance, or exact failure causes. Red cases are missing data, never zero IQE or intrinsic physical failure.
- Prior archived QB6/7/7.5 TrapON IV and recombination and historical separate-project QB8 reference remain provisional; QB7 lowest archived damaged-QW eGap among these, QB7.5 highest absolute QW radiative; neither proves IQE optimum. Newly done seven thicknesses need quantitative extraction. No code or school run changed.
- PROPOSED next: verify full 5V logs and source/mesh/current normalization; extract matched-J IQE for 10 paired ON/OFF cases, initially J=1/10/100 A/cm2 if within common data range; use validated radiative/net pair loss or injection-based definition consistent with A; compare trap penalty and absolute ON IQE, Rrad, eGap (diagnostic only), Vf. Historical QB8 ON separate project reference only until equivalence; do not substitute QB8 OFF. Report optimum only among verified sampled successful cases.

## 2026-11-22 JuSubin Project B QB7.5 n114 wrong SVisual field: doping rather than radiative (OBSERVED)
- User-pasted `n114_des` Field Integration uses `DopingConcentration`, **NOT** `RadiativeRecombination`.
- All 12 QW regions Clean_QW1..4, DmgL_QW1..4, DmgR_QW1..4 selected; total domain `1.200002e-01 um^2` consistent with 4 × 3nm QWs × 10um lateral device. Total doping integral `0.000000e+00 um^-1`, NOT evidence of zero radiative recombination.
- Status: QB7.5 radiative integral pending correct field choice. QB7 n100 previously has same field mistake, QB6 n6 radiative total 9.770910e15 s^-1 um^-1 observed, QB8 historical Wu baseline radiative pending. Target TDR 5V must be checked. No school code or run changed.
- NEXT: Switch n114 (and n100) SVisual field to RadiativeRecombination, re-integrate same 12 regions and capture full 2D output [s^-1 um^-1].

## 2026-11-22 JuSubin ProjectB QB7 n100 SVisual extraction field mismatch (OBSERVED, RE-EXTRACT REQUIRED)
- User pasted actual SVisual output for dataset `n100_des` (user-labeled QB0.007um, Trap ON) but field is `DopingConcentration`, NOT requested `RadiativeRecombination`.
- All 12 QW regions present: Clean_QW1..4, DmgL_QW1..4, DmgR_QW1..4. Printed total domain 0.1199999um² matches 4×3nm×10um. DopingConcentration total integral=0um^-1; **this is not radiative recombination zero**, and no QB7 optical/recombination number is available yet.
- NEXT: user switches SVisual Field to RadiativeRecombination on same n100_des, keeps exact 12 selections, reruns Field Integration and sends integral values [s^-1*um^-1]. Verify 5V TDR bias; no code/simulation changes.

## 2026-11-22 JuSubin CSV packaging command fails due to tcsh multiline single-quote input (OBSERVED USER TERMINAL)
- User ran previously suggested multi-line python3 -c single-quoted script at school C-shell-like prompt. First line failed "Unmatched '."; subsequent Python lines were interpreted as shell commands, generating "Command not found", "Badly placed ()'s.", and "if: Expression Syntax."
- This is SHELL QUOTING/PRESENTATION issue, not a Sentaurus or CSV content failure. Four CSVs previously verified by shell find: Project B QB6 Node16, QB7 Node101, QB7.5 Node115, historical 8nm baseline Node16; paths distinct despite repeated node index.
- Revised plan delivered: one complete bash -lc line, cp original four distinct .csv into /users/student/team3/JSB/CMP_IV_4COND with unique names, python3 -m zipfile -c archive from that folder. Original CSV untouched. ZIP creation NOT yet observed; user to execute then upload.

## 2026-11-22 JuSubin QB8 TrapON n142 RED / 8nm control still missing (USER SWB SCREENSHOT OBSERVED)
- User says n142 (QB0.008um, NtSide1e18 Trap ON) ended in ERROR; SWB screenshot explicitly shows n142 RED. Earlier running state is superseded. Exact terminal n142_des.out/.err/.log cause and last accepted anode are not supplied yet. Do NOT assume MinStep, syntax, license, or intrinsic physical failure without log.
- Same grid maps TrapON QB0.006 to n6, QB0.007 to n100, QB0.0075 to n114; 0.008 TrapOFF n136 already verified 5V in 1454.46s, n128 QB0.0065 TrapON previously had MinStep failure. The non-red indicators of n6/n100/n114 are NOT independent verification of 5V Curve trace finished.
- Critical: cannot compare n136 Trap OFF to TrapON others as baseline. Fast decision tree: read-only verify n142 failure cause and 5V states of n6,n100,n114; if n142 not cheaply recoverable, first consider previously verified historical Wu QB8 TrapON only after effective SDE/SDevice/PP/mesh/trap/AreaFactor equivalence audit, else perform clearly labeled QB6/7/7.5 TrapON comparative trend with no 8nm baseline claim, or compare all four TrapOFF if finished. Preserve existing jobs and avoid unverified solver/model modification.
- Next read-only terminal status scan of n6 n100 n114 n142 (5V and Curve trace) plus tail n142_des.out and n142_des.err, last anode; do not rerun whole QB sweep.

## 2026-11-21 JuSubin school QB 6.5nm SDevice n128 Newton/MinStep failure (OBSERVED USER SCREENSHOT)
- User screenshot of actual school n128_des.log at ~lines 5786-5810 in project visible as ~/JSB/CMP_3V/CMP_B_5nm_3V (title path screenshot unclear; DO NOT infer fully qualified school path).
- SWB tQB=0.0065um, NtSide=1e18, n128 SDevice RED. Log: Finished, because... #iterations larger than 35; 'Newton didn't converge, trying again with smaller step...'; Finished, because... 'Step-size less than MinStep (step-size = 9.1004e-11).' A final n128_des.tdr is written but DOES NOT prove full 5V curve finished. Screenshot shows 35 iterations (log row) and 0.136um x-position diagnostic but no last anode/bias row.
- CONCLUSION OBSERVED: nonlinear solver did not converge on attempted step, cutback reached minimum step. Underlying mesh/physics/parameter trigger UNKNOWN; cannot infer device is physically impossible at 6.5nm. Not a Tcl SVisual syntax error. QB6, QB7, historical QB8 comparison unaffected except common model-equivalence/5V validation.
- Next if needed: read last anode voltage of n128_des.log and pp128_des.cmd MinStep controls, compare n122 trap OFF; but user's deadline priority is to avoid rerunning 6.5nm and analyze completed 6/7/8nm cases. School source and solver unmodified by GPT.

## 2026-11-21 JuSubin Project B 0.0065um SDevice red node n128 (SCREENSHOT OBSERVED / ROOT CAUSE UNRESOLVED)
- User corrected earlier mention 0.006um to **0.0065um (6.5nm)**. SWB screenshot shows tQB=.0065, NtSide=0 associated SDevice node n122 YELLOW, NtSide=1e18 associated node n128 RED (under last parameter column TrapSigmaP). Vstop5, TrapEt=.75, TrapSigmaN/P1e-15 shown. Display colors do not establish Newton/MinStep vs preprocessing/run failure; actual n128_des.{out,err,log} not yet supplied.
- User previously reports tQB=.006 and .007 cases successful and SVisual rerun success. Non-monotonic numerical convergence is a hypothesis, not root cause or intrinsic physical impossibility at 6.5nm.
- Next FIRST: read-only inspect n128_des.out/err/log tail and last anode voltage, n122 if needed; do not change solver/mesh or rerun valid 6/7/8nm cases. Current three-condition Project B remains 6/7/8nm. No school files changed by GPT.

## 2026-11-21 JuSubin QB6 SVisual .err/.out reported blank (USER-REPORTED GUI / FILE EXISTENCE UNVERIFIED)
- User states SWB error and output views for red QB6 SVisual node display nothing (empty). This is NOT yet proof that actual files exist and are zero bytes, nor that Tcl never started.
- Red SVisual status earlier seen for both QB=.006um NtSide=0/1e18, QB=.007um NtSide1e18 was yellow. SVisual1 code has no QW coordinates and reads PLT through @plot@.
- Root cause remains UNRESOLVED. First read-only inspect actual school Project B directory for n*_vis.* / pp*_vis.* file existence, sizes, recent timestamps, and n*_des.plt; then inspect SWB scheduler/job/preprocessing if no files or empty files. Keep SDE/SDevice unchanged. No new school run or code edit.

## 2026-11-21 JuSubin supplied actual SVisual1 Tcl text for QB6 red status (SOURCE OBSERVED / DIAGNOSIS UNRESOLVED)
- User pasted SVisual1 script headed CMP_BASELINE_3.2.0_WU2023PHY (10um 2D); text is consistent with GitHub candidate CMP/tcad/candidates/CMP_BASELINE_3.2.0_WU2023PHY/svisual1_iv.tcl. Actual PP and target node's runtime Tcl are not yet checked.
- Script does not contain tQB or any QW spatial coordinates. Therefore tQB-dependent hard-coded QW-coordinate failure is NOT supported for THIS SVisual1. Script uses #setdep @previous@, load_file "@plot@", get_variable_data "anode InnerVoltage" and "anode TotalCurrent", then J calculation and plots/CSV file exports.
- Red QB6 SVisual could stem from macro resolution to absent/wrong SDevice PLT, unavailable/missing variable or incomplete dataset, CSV write/export error, or other Tcl runtime causes; neither source text nor QB7 user-reported success identifies root cause.
- Next FIRST: obtain exact red QB6 node's SVisual first .err/.out exception and preprocessed Tcl/expanded plot path, confirm upstream SDevice PLT and successful 5V endpoint. No code/physics modified by assistant. J 2D A/um and AreaFactor=1 remain conditional assumptions, not established.

## 2026-11-21 JuSubin Claude D5 Project B QB6 SVisual red cells (OBSERVED SCREENSHOT / ROOT CAUSE UNRESOLVED)
- User SWB screenshot of parameter grid: tQB=0.006um (6nm), NtSide=0 row1 SVisual red; tQB=0.006um, NtSide=1e18 row2 SVisual red. Other rows include tQB=0.007um, NtSide=1e18 row14 SVisual yellow (not evidence of final success). Columns Vstop5, TrapEt0.75, TrapSigmaN/P1e-15 shown. SWB grid row indices are NOT tool node IDs.
- This screenshot supports SVisual failure/status indication, NOT SDevice numerical failure or specific cause. Need actual corresponding n*_vis.err/.out/pp script or SVisual Job Output first error and upstream SDevice n*_des.tdr/.plt existence. Possible Tcl stale dataset path/node macros/changed QW coordinates are hypotheses only.
- NO school code edited. Do not rerun SDE/SDevice before finding first SVisual error; first retrieve red SVisual node's log and effective Tcl.

## 2026-11-20 D50 revised A/B failed according to JuSubin; D5 rollback for deadlines (USER-REPORTED / ERROR DETAILS UNVERIFIED)
- User reports all newly changed A/B cases with 50nm sidewall Damage failed. No new full n*.err/out/log or ending bias shown for each project in this turn. Do not claim D50 geometry is inherently non-convergent or 50nm structurally unphysical. Earlier observed errors include incomplete pasted SDE and pp6_des.cmd truncated at EOF, i.e. source/preprocess defects.
- Decision: pause D50 runs; retain artifacts unchanged. Prior Wu10um 5nm TrapON/OFF school baseline had 5V results and will be near-term starting point. Proposed A/B minimal SWB-macro trap parameter sensitivity, not executed. Verify control completion again before comparisons.

## 2026-11-19 CMP_A_GPT SDevice pp6_des.cmd reaches EOF at line97; parser missing closing blocks (OBSERVED ROOT CAUSE PP, SCHOOL SOURCE UNCERTAIN)
- User terminal output: `sed -n "94,105{=;p;}" /users/student/team3/JSB/CMP_A_GPT/pp6_des.cmd` shows lines 94-96 `Acceptor Level ... EnergyMid=0.75`, `Conc=1e18 eXsection=1e-15 hXsection=1e-15`, `PooleFrenkel)`; line97 empty; **no line 98+ exists**. `sed -n "98p" ... | od` emits no bytes. Thus school preprocessed SDevice command is truncated in the middle of DmgR_Barrier1 `Traps(` block; prior parser `syntax error line98` occurs at EOF, not proof of a strange encoded byte on line98. The cause of truncation (truncated source vs preprocessing/run staging) is not yet proven.
- Full candidate `CMP/tcad/candidates/CMP_PROJECTA_2.0.0_HEDGE/sdevice_des.cmd` contains 22 trap-region Physics blocks and Math/Solve to end; compare the ACTUAL school `sdevice_des.cmd` word count/tail and pp6 file, then restore full correct input in SDevice editor and rerun preprocessing. Avoid editing `pp6_des.cmd` directly because SWB regenerates it. No physical physics/Solver change indicated.
- No school source edited by assistant; no SDevice numerical convergence attempted successfully. Next ask for `wc -l`/`tail` of school source and pp, then entire code if truncated and reprocess.

## 2026-11-19 JuSubin CMP_A_GPT pp6_des.cmd screenshot 38-97 (PARTIAL OBSERVED)
- User supplied editor screenshot showing pp6_des.cmd lines ~38-97 only; DmgR_Barrier1 Physics lines 92-96 appear syntactically normal, macros substituted NtSide=1e18, TrapEt=.75, SigmaN/P=1e-15. **Faulty line98 is NOT visible**, so no definitive offending-byte diagnosis. Editor indicates DOS line endings, which alone do not prove error.
- Still need pp6 line98 onward text and raw bytes via read-only command; avoid full SDevice or physics rewrites based on unshown line.

## 2026-11-19 JuSubin CMP_A_GPT SDevice pp6_des.cmd syntax error line98 (USER SCREENSHOT / UNRESOLVED)
- User screenshots `CMP_A_GPT` school SWB at `/users/student/team3/JSB/CMP_A_GPT` with node n6 output `n6_des.out`: **Error in "pp6_des.cmd" at line 98, offending input: [garbled/possibly non-ASCII sequence], syntax error !**. `n6_des.err` repeats the same error. `datexcodes.txt` variable redefined lines are also shown but not established as root cause. This is SDEVICE syntax preprocessing/parser failure, not evidence of SDE mesh failure or nonlinear solve nonconvergence.
- Corresponding GitHub unrun Project A SDevice full source line98 is `}` terminating DmgR_Barrier1 Physics block, no corruption observed in *GitHub* candidate at that line. Actual school `pp6_des.cmd` contents may differ and must be inspected before any repair.
- Next: read-only `nl -ba pp6_des.cmd | sed -n '88,108p'` plus `sed -n '98p' pp6_des.cmd | od -An -tx1 -c`, compare SDevice source lines, and verify SWB macro substitution. Only then repair actual offending lines; do not blindly change traps or solver. School files not edited by AI; run status failed syntax.

## 2026-11-19 JuSubin CMP_A_GPT SDE source truncated; exact blockage confirmed from user (OBSERVED / FIX PROPOSED)
- User confirms exact current school SDE source ends after `(sdegeo:create-rectangle (position xNow ya 0) (position xNext yb 0) "GaN" rname)` while still INSIDE `(define (add-pgan-with-edge-deactivation) ...)`. Scheme expression is not closed and there are no later top-level `(add-pgan-with-edge-deactivation)`, other layers, contacts, refinements, or `(sde:build-mesh "n@node@")` calls. SDE canvas blank, command prompt waiting is explained by incomplete input (not established mesh-related failure).
- Confirmed full parent candidate exists at `CMP/tcad/candidates/CMP_PROJECTA_2.0.0_HEDGE/sde_dvs.cmd` (GitHub SHA ec9a3472158470fdd1407648740dd97a3e48f3f8, 7450 chars). Static parentheses balanced and final mesh command present. Recommend replace truncated school SDE editor source completely with full file, save, rerun SDE fresh; DO NOT append to incomplete interactive prompt or overwrite successful old Baseline.
- School patch/run success NOT OBSERVED. Next inspect SDE actual `.out/.err`, mesh/contacts/doping only after re-execution, confirm 5V subsequent SDevice as separate step. No SDevice/par/physics changes required by this specific truncation.

## 2026-11-19 JuSubin CMP_A_GPT SDE GUI blank / apparent stop after function definitions (USER SCREENSHOT / UNRESOLVED)
- User screenshot shows school SWB at `/users/student/team3/JSB/CMP_A_GPT` and Sentaurus Structure Editor T-2022.03 with blank geometry canvas. Scheme Commands shows `define tQB .008`, `PMgEdge 2e16`, `PMgActive 2e19`, `define (seg-list)`, `define (place-field)`, `define (add-layer)` and a visible `>` command prompt; no visible call to `(add-pgan-with-edge-deactivation)` or `(sde:build-mesh ...)`. This is an observed screenshot window, not proof the script lacks later lines or proof of a mesh error.
- Could be script stopped before actual geometry creation, truncated copy/paste, parsing/evaluation error, or UI/processing lag. SDE error/out/preprocessed script and school actual source not yet provided; diagnosis UNRESOLVED. SWB column visibility shows NtSide/Vstop but other macros cannot be ruled out from screenshot (not relevant to SDE).
- Next: read-only inspect `sde_dvs.cmd` tail and grep pgan call/mesh call, `n*_dvs.err`, `n*_dvs.out`, `pp*_dvs.cmd`, and active processes; never overwrite original while debugging. If code incomplete, repaste complete verified SDE file in editor; if error, minimal targeted fix; if command executed and geometry blank, try fit view after verifying geometry creation.

## 2026-11-19 JuSubin Project B new-run log inspection command fails in school tcsh (OBSERVED / FIX PROPOSED)
- School terminal prompt `[team3@semicon4 ~]$` reported `Unmatched '` after a multi-line `bash -lc '` copy. Subsequent Bash `for/do/while/fi` lines were interpreted by tcsh, producing `Command not found`, `Missing }`, `Undefined variable`; this is a **terminal shell/quoting error, NOT SDevice numerical failure**. No school source files or simulation results were changed by these read-only commands.
- Previous assistant multi-line code block was not robust for school tcsh paste. Corrective command offered as one physical line starting `/bin/bash -c '...` and ending the single quote on the SAME line. It only reads new projects' `n*_des.log/out` and identifies final anode and `Finished, because`; **not yet user-tested**.
- Next: have user execute one-line command and return outputs; if no rows, locate actual project execution output directories before assessing B1/Bnull 5V. Preserve new and old project's source and data.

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

## 2026-11-17 Lee school SDevice stale active source proven by file head/timestamps (OBSERVED; NOT DEPLOYED)
- User ran read-only file timestamp/head check in `/user/semi/semi437/CMP_A/Si_X_C_O_WC`. Active `sdevice_des.cmd` modified 2026-11-17 14:49:58 KST and begins `eDensity hDensity` (missing File/Electrode/Physics/Plot prefix). Preprocessed `pp72_des.cmd` modified 14:50:06 KST also begins `eDensity hDensity`. `n72_des.out` modified 14:50:08 KST, matches line-1 parser error. Therefore current executed n72 definitely used **old truncated active source**, NOT previously created 335-line `sdevice_des_RESTORE_CANDIDATE.cmd` or later offered 328-line download proposal. Earlier assistant incorrectly inferred candidate creation constituted deployment; now corrected.
- Immediate action: one-line guarded `bash -c` backup active source and copy 335-line candidate over active `sdevice_des.cmd` once; verify cmp and first lines show file header/File {, then close/reopen SWB editor if needed and reprocess/re-run one node. `pp72_des.cmd` is generated; do not edit directly. Other error families remain unverified until re-run. At this time no user-reported actual deployment or new successful SDevice run.

## 2026-11-17 Lee Project A SDevice actual pasted tail confirms missing front block in node72 PP (OBSERVED; FULL SCHOOL SOURCE STILL UNREAD)
- User shows multiple red SDevice nodes in SWB; copied SDevice text begins literally with `eDensity hDensity` and closes a `Plot` block, followed by full `CurrentPlot` regional Integrate list, `Math`, `Solve`, ending file. This matches independently observed `pp72_des.cmd` parser failure at line 1 on `eDensity`. Provided content has **no preceding File/Electrode/Physics/Plot opener**, so source was likely truncated during editor paste or prior candidate integration. The missing prefix, not wC/dC numerical physics or mesh, explains the **confirmed n72 parser error**; other nodes' individual logs still unseen.
- Critical: adding ONLY `Plot {` would still omit File, Electrode, global/region/CEdge Physics and traps; cannot safely invent missing SDevice front half from GitHub baseline proposals. Preserve current `CurrentPlot` and QS Plot Time features; recover true complete school A1u `CMP_A/Si_X_C_O/sdevice_des.cmd` prefix through its original `Plot {` if scientifically compatible. First read-only inspect original full `File/Physics`, CEdge region names, Plot boundary and active new file, then preserve backups; repair only in independent clone, pilot one node and verify output.
- No actual SDevice school edit or simulation by AI. Source code comparison pending.

## 2026-11-17 Lee Project A Si_X_C_O_WC n72 SDevice parser error at pp72 line 1 (OBSERVED / ROOT CAUSE UNRESOLVED)
- User screenshot of school Node 72 Explorer file `/user/semi/semi437/CMP_A/Si_X_C_O_WC/n72_des.out`, Sentaurus Device T-2022.03, shows `Error in "pp72_des.cmd" at line 1, offending input: eDensity` then `syntax error !`. This is a **pre-solver input parser failure**, not evidence of mesh nonconvergence or Newton failure.
- Likely missing top-level `Plot {` / truncated or incorrectly pasted SDevice deck, but **actual school** `pp72_des.cmd` and `sdevice_des.cmd` have not been opened; do NOT assert the exact missing block or repair blindly. Other wC/dC nodes user reports failed but have no logs yet; no verified common error across all nodes.
- Read-only next: `bash -c 'd=/user/semi/semi437/CMP_A/Si_X_C_O_WC; for f in "$d/sdevice_des.cmd" "$d/pp72_des.cmd"; do echo "===== $f ====="; if [ -f "$f" ]; then sed -n "1,45p" "$f"; else echo MISSING; fi; done'`. Compare first lines / complete File, Electrode, Physics, Plot section; check node-specific expansion before any rerun. No user school code changed or solver rerun.
## 2026-11-17 JuSubin Project B B1 + Bnull screenshots show terminal Newton MinStep failures (OBSERVED / ROOT CAUSE UNRESOLVED)
- **Evidence/source:** Worker-uploaded 2026-11-17 SWB screenshots of school T-2022.03 output windows (not complete logs). B1 `/user/semi/semi437/tmp/myproject/CMP_PROJECTB_1.0.1_GPT_B1/n21_des.out` says `Newton didn't converge, trying again with smaller step`, `Finished, because... Step-size less than MinStep (step-size = 6.4428e-11)`, reported file end 2026-11-16 22:26:02 KST. Bnull `.../CMP_PROJECTB_1.0.1_GPT_BNULL/n25_des.out` says the same with `7.2350e-11`, ended 2026-11-16 19:39:51 KST. Both wrote `n*_des.tdr` on termination; output generation does NOT mean 5V achieved. Screenshots show user-reported red/failed nodes.
- **Interpretation:** Terminal numerical nonconvergence is now OBSERVED for these two **different nodes**. Their requested bias, effective NtSide / other SWB parameters, last successful anode voltage, PP source consistency, B1 scoped-Mg patch application, maximum-error location, grid quality and causal physical mechanism are NOT established from these screenshots. Bnull's failure precludes attributing both failures solely to B1 AlGaN; also does NOT prove common root cause. Visible `.err` warnings (Mg concentration redefinitions, InGaN DOS masses) cannot be classified as fatal from cropped images.
- **Next read-only capture:** For B1 n21 and Bnull n25, inspect latest `nNN_des.log/out/err` for final anode voltage, terminal failure and `max_error` coordinates, and `ppNN_des.cmd` for Grid/Parameter/IncompleteIonization/Solve, plus actual SWB node parameters. Do not adjust Math, physical models, mesh, or rerun multiple nodes before provenance and failure location are verified. Protect Wu parent, Bnull and separate B1 sources; no school code was modified by ChatGPT.

## 2026-11-16 Lee SVisual n73 failure root cause confirmed as missing X display (OBSERVED)
- User on `ssudisu3` read `/user/semi/semi437/CMP_A/CMP_WU_Copy_Copy_Copy/n73_vis.err`: exact `ERROR : No Display available.`; `n73_local.err`: `Job failed / Error: Unknown error: child process exited abnormally / gjob exits with status 1`; `n73_vis.out` empty. The preceding generated `n73_vis.tcl`, `pp73_vis.cmd`, `n73_vis.job` exist.
- Root cause of this SVisual **process** failure is failure to obtain graphical X11 DISPLAY; the abnormal exit is downstream wrapper. SDE/SDevice results are not invalidated by this message (user earlier reported completed). This log does not establish whether the SVisual Tcl script itself is valid after a display is available.
- Synopsys SVisual guide documents CLI `svisual -b` pure batch no DISPLAY and `-bx` virtual X for exports, and SWB GUI launch; GUI mode requires X11. On school environment prefer checking `n73_vis.job` and `pp73_vis.cmd` launch options and `DISPLAY` in actual SWB process, or MobaXterm Xserver/SSH X11 forwarding for GUI. Do not modify SDE/SDevice or rerun solved nodes; consider re-run SVisual only after display/launch mode fix.
- Immediate next diagnostic: one-line csh-safe `bash -c 'd=/user/semi/semi437/CMP_A/CMP_WU_Copy_Copy_Copy; echo "=== DISPLAY ==="; printenv DISPLAY || true; echo "=== VIS launch ==="; grep -nEi "svisual|display|batch|^\s*exec" "$d/n73_vis.job" "$d/pp73_vis.cmd" | head -n 35'` for read-only clarity. School actual launch command and GUI session environment still unverified.

## 2026-11-16 Lee reports all copied SDevice jobs completed; prior bash multiline failed under csh/tcsh (USER-REPORTED/OBSERVED SHELL ERRORS)
- User's school terminal at semi437@ssudisu3 printed `Unmatched '.`, `d=...: Command not found`, `d: Undefined variable`, `Missing }` and `done: Command not found` after pasting ChatGPT multi-line `bash -lc ' ... '` snippet. This demonstrates the interactive login shell parses lines as csh/tcsh-style syntax and pasted multi-line bash block does not survive; **a shell input error, not TCAD/SDevice error**. Assistant should only give **single-line, copy-once** `bash -c '...'` when using bash code in this environment, or actual csh syntax. Avoid multiline wrapper and avoid user confusion.
- User states explicitly `디바이스까지는 다 돌아갔어` for copied `CMP_WU_Copy_Copy_Copy`. Record as **user-reported SDevice completion** (do not certify 5V, normal solver exit or source provenance absent logs); the remaining user complaint is SVisual stage failed/not run.
- Previous SWB screenshot shows first SVisual at node n73 after first SDevice and before extra SDevice n74. Assistant supplied single-line read-only `bash -c 'd=/user/semi/semi437/CMP_A/CMP_WU_Copy_Copy_Copy; echo "=== SVisual files ==="; ls -1 "$d"/n73* "$d"/pp73* 2>/dev/null; for f in "$d"/n73*.err "$d"/n73*.out "$d"/n73*.log; do if [ -f "$f" ]; then echo "=== $f ==="; tail -n 25 "$f"; fi; done'` to discover exact SVisual errors. No SVisual log content yet; do not fabricate root cause or rewrite TcL until evidence.

## 2026-11-16 Lee license status command returned FlexNet -96,7 from SNU-named host while running at ssudisu3 (OBSERVED / ROOT CAUSE UNRESOLVED)
- User on `semi437@ssudisu3` executed `lmstat -a -f sdevice` at 2026-11-16 14:23, output `License server status: 27020@snu.polaris.09`; `License file(s) ... 27020@ryu_synop:27020@ssudisu3:27009@ssudisu3:`; `lmgrd is not running: License server machine is down or not responding. (-96,7:2 "No such file or directory")`. The hostname mentions SNU, **but the user states their school server is Soongsil**. This does not establish a 5-license occupancy condition; actual remote server/port reachable status and environment resolution need checking. A school account/server can use a separate central licensing host; do not conflate SSH host and license server or assert SNU settings incorrect.
- Authoritative references: Synopsys licensing guide: SNPSLMD_LICENSE_FILE preferred, LM_LICENSE_FILE also supported, colon-separated port@host when multiple servers (https://www.synopsys.com/support/licensing-installation-computeplatforms/licensing.html); FlexNet documented -96 unreachable/wrong host (https://docs.revenera.com/fnp/2025r2/LicAdmin_Guide/Content/helplibrary/Error_Code_Descriptions.htm).
- Read-only one-paste diagnostic supplied: display SNPSLMD_LICENSE_FILE, LM_LICENSE_FILE, SCL_LICENSE_FILE; loop `timeout 8s lmstat -a -f sdevice -c <each>` for exactly the three listed configured port@host servers `27020@ryu_synop`, `27020@ssudisu3`, `27009@ssudisu3` to distinguish reachability from usage. No changes to license config or code, keep running/queued jobs untouched. Next: user actual output, then select correct institution-authorized server only, no speculative port rewrites.

## 2026-11-16 Lee screenshot of SDevice license wait — execution BLOCKER OBSERVED
- User screenshot of school Sentaurus SDevice startup/status window: `Reached limit of 5 users/licenses to be displayed`, `For a full list of users, run the command: lmstat -a -f sdevice`, `Waiting for license feature sdevice to become available ...`. This is **an unavailable SDevice license / job waiting** message, not proof of code/mesh failure. Five refers only to truncated displayed list, **not proven number of total licenses/seats**. Actual license server usage/users and queue duration unknown. No evidence SDevice solver started or reached 5V. Existing jobs may consume licenses but cannot identify from screenshot.
- Next: preserve running original eight and queued copy, do not repeatedly restart or alter source due to license wait; optionally run school `lmstat -a -f sdevice` read-only to inspect allocation. Once license acquired, check PP, normal completion and anode 5V in log. 
## 2026-11-16 JuSubin B1 actual school CMD/PAR audit: proposed Mg patch NOT applied (OBSERVED)
- User-provided school bash diff of /user/semi/semi437/tmp/myproject/CMP_PROJECTB_1.0.1_GPT_B1/sdevice_des.cmd vs working CMP_WU_Copy/sdevice_des.cmd printed no differences (`diff -u | head -100`); B1 CMD is byte-identical under diff semantics to baseline text (no output), thus currently contains global Mg IncompleteIonization at line 29 rather than 3 region-scoped declarations. Current 22 Traps retained.
- `cmp -s` of B1 vs baseline sdevice.par returned PAR DIFFERENT; precise difference NOT YET inspected, so may be comments or physical numeric values. School B1 CMD timestamp 2026-11-16 13:09:38 +0900 and PAR 12:15:48 +0900.
- This directly establishes that prior proposed CMD/PAR baseline-derived B1 generator **was not applied to the live B1 CMD**. Prior proposal was not a verified school edit. B1 with AlGaN still risks historical global Mg ionization species error. Do not run B1 using current CMD or report 5V success.
- NEXT: backup independent B1 files, generate minimal guarded change from actual school Wu baseline: delete just global Mg ionization, insert identical Mg into Clean_pGaN/DmgL_pGaN/DmgR_pGaN, preserve original 22 traps, unchanged Math/Solve, copy actual school baseline PAR byte-for-byte; verify actual live source diffs and SWB preprocessed effective B1 output after user executes. Bnull/Wu parent unchanged. No school edit made by AI.

## 2026-11-16 JuSubin Bnull second school n25 license wait at 13:40:06 KST (OBSERVED / UNRESOLVED)
- User supplied actual school CMP_PROJECTB_1.0.1_GPT_BNULL/n25_des.out with new Process ID 64105, Date Mon Nov 16 13:40:06 2026 KST, unable to check out 1 sdevice license(s), Currently no/not enough license(s) of type sdevice available, Waiting for license feature sdevice to become available. At capture n25_des.log had no anode rows; .err tail only showed datexcodes variable-redefined warnings, no new demonstrated fatal. No Newton/5V/physics outcome.
- Prior attempt at 13:19 KST had PID 55438. The later PID indicates newer attempted process, but status of prior process not established. Avoid duplicate launches.
- NEXT: read-only ps -p 55438,64105 -o pid,stat,etime,args and latest n25_des.out/log, collect actual 5V if license becomes available. No school code/mesh altered by ChatGPT. Current blocker is license capacity, status may change later.

## 2026-11-16 JuSubin Bnull n25 blocked at SDevice license checkout (OBSERVED SCHOOL LOG / UNRESOLVED)
- User-provided school `CMP_PROJECTB_1.0.1_GPT_BNULL/n25_des.out`: process PID 55438, started `2026-11-16 13:19:02 KST`; exact diagnostic `unable to check out 1 sdevice license(s)`, `Currently no/not enough license(s) of type sdevice available`, `Waiting for license feature sdevice to become available ...`. `n25_des.log` had no anode rows **at the instant of log collection**. Thus Newton solve/5V convergence was not observed and prior FIX1 failure cannot be assigned to this restored-source attempt. `datexcodes.txt ... redefined` lines in `.err` are warnings, not evidenced causal stop.
- **Current blocker is license availability at captured timestamp**, not established geometry/solver numerical failure. Process may still be waiting or may later acquire a license; need fresh read-only process/log check before submitting duplicate job. Source/pp25 previous verification remains: Grid=n1_msh.tdr, single global Mg, baseline QS bare Coupled, Goal anode5V.
- NEXT: school read-only `ps -p 55438 -o pid,stat,etime,args` plus latest `tail n25_des.out`, last anode `n25_des.log`, `.err`; if still waiting preserve queue, if license acquired inspect solver and 5V. Don't kill another user's process or change physics/mesh to address licensing. No AI school file edit/run.

## 2026-11-16 JuSubin Bnull GPT solver guard STOP: no source modification (OBSERVED SCHOOL TERMINAL)
- User ran guarded command on `/user/semi/semi437/tmp/myproject/CMP_PROJECTB_1.0.1_GPT_BNULL/sdevice_des.cmd` intended to replace exact QS inner `Coupled(Iterations=50 LineSearchDamping=0.1) { Poisson Electron Hole }` with baseline `Coupled { Poisson Electron Hole }`, while retaining three scoped Mg declarations.
- Actual terminal printed `STOP: Solver 설정 확인 필요` (displayed shell escaped Korean). This is emitted when `grep -Fc` count of the exact old QS string is NOT 1. Script has `set -eu` and exited BEFORE Mg count guard, backup and `sed -i`; therefore this invocation did **NOT** modify SDevice or create its backup. Whether a prior FIX2 overwrite happened, or whitespace/command source differs, cannot be inferred.
- NEXT READ ONLY inspect actual live `Math {}` and `Solve {}` blocks, `grep -n IncompleteIonization`, and backup listing in Bnull source; do not rerun old patch or SDevice until actual target verified. Keep Wu original and B1/Claude branches unchanged. Last n25 FIX1 proven failed at 0.3265V Newton/MinStep/zero pivot.

## 2026-11-16 JuSubin GPT FIX1 Bnull n25 FINAL FAILURE confirmed (OBSERVED SCHOOL LOG)
- Real school experimental `CMP_PROJECTB_1.0.1_GPT_BNULL/n25_des.out` ends: `|RHS| increased by more than factor 1.0000E+10`, repeated Newton nonconvergence, `Step-size less than MinStep (step-size = 8.3174e-11)`. `n25_des.err` ends `Supernodal had problems (zero pivot) !` twice; other InGaN eDOSMass/hDOSMass interpolation entries aren't demonstrated fatal. End-of-run `Sentaurus Device simulation finished` is process exit, **not** success.
- `n25_des.log` last 3 anode values all `3.265E-01 V` ≈0.3265V; target5V not reached. Peak memory954MB, wallclock1705.73s. Last C-norm max spatial errors: Poisson x0.1242676 y0.006103516 (within left Barrier0 guard x.120-.128,y.005-.025), electron x0.161 y9.21875 (near QW4/Barrier4 lateral center), hole x0.164 y9.453125 (QW4/Barrier4). These are divergent-step maxima, not proof of a single physical root cause.
- **Decision:** GPT FIX1 Bnull n25 numerical FAIL/REJECTED as a successful 5V result; remain UNRESOLVED about root input/material/mesh cause. Historical school parent Wu SDevice vs GPT branch source diff had just two functional changes: global Mg IncompleteIonization -> 3 pGaN scope; QS bare Coupled -> 50 iterations / damping0.1. Must compare actual school Baseline vs branch SDE and .par, effective pp25 / mesh and physics, not increase Iterations/relax MinStep blindly. The copied branch and original Wu parent must remain untouched pending targeted change. Claude variant independent; no simulation/code edit performed by AI this turn.

## 2026-11-16 JuSubin GPT Project B Bnull SWB n25 failed (OBSERVED screenshot; fatal pending)
- Screenshot of school SWB /user/semi/semi437/tmp/myproject/CMP_PROJECTB_1.0.1_GPT_BNULL shows red failed n25 at NtSide=1e18, Vstop=5, TrapSigmaN=1e-15 experimental branch. SDE common node n1 yellow/done visible. Screenshot confirms job failure, NOT detailed fatal or exact final voltage.
- Previous same-school Bnull n25 read-only log last anode ~0.3265V, QS t~0.065291, Newton iterations>50 and step reductions. Current red status is consistent with eventual numerical failure, but final n25_des.out/.err/.log must be read before classifying its exact fatal/MinStep. No evidence of 5V success.
- NEXT: one read-only school terminal check tail n25_des.out/err, final n25_des.log anode, exact first fatal. Then inspect actual parent-vs-Bnull SDE/.par material/mesh diff; do not increase solver iterations blindly, preserve Wu parent and independent B1/Claude experiments. No school code edited by AI during this update.

## 2026-11-16 13:24+ KST JuSubin GPT Bnull FIX1 early n25 numerical stall confirmed by new school read-only log (OBSERVED)
- School `CMP_PROJECTB_1.0.1_GPT_BNULL/n25_des.log` last 3 `anode` rows all `3.265E-01` V (0.3265V), extremely small sign-changing raw currents. `n25_des.out` later Quasistationary steps near t=0.065291, repeated `Newton didn't converge`, `#iterations larger than 50`, with step reduced 6.9459e-07→3.4729e-07→2.1243e-07→1.0621e-07→5.3107e-08. Under Vstop5, t~0.065291 corresponds anode~0.326455V; **does not demonstrate 5V**. Last displayed iteration at new step starts; NO final `MinStep` or job termination shown, so final outcome remains UNRESOLVED.
- This direct evidence establishes recurring early-n25 numerical stalls despite GPT FIX1 local mesh-collar+QS 50/damping0.1, but **does not prove mesh/solver was the physical root cause** or invalidate baseline. Compare live school parent `CMP_WU_Copy` full SDE/SDevice/.par and pp25 vs GPT experimental source before modifying numerical limits; stop only experimental n25 if repeated stuck. Request short read-only failure-location/source comparison, protect original school parent. No school change made by GPT in this turn.

## 2026-11-16 13:24 JuSubin GPT FIX1 Bnull n25: repeated Newton failure at early bias (SCHOOL SCREEN OBSERVED, FINAL JOB STATUS UNKNOWN)
- Screenshot of school `CMP_PROJECTB_1.0.1_GPT_BNULL/n25_des.out`: `#iterations larger than 50.`, `Newton didn't converge, trying again with smaller step...`; `t=0.065284`, stepsize2.3903e-06; new coupled Newton trial displays very large residual/error. Assuming zero-to-five-volt QS t is normalized, this is ~0.326 V only.
- Prior old Bnull reached ~1.892V then MinStep; current GPT FIX1 may be stalling earlier but screenshots at different run stages are NOT proof of final outcome or relative performance. SDevice `.err` visible `datexcodes.txt ... redefined` warnings not the pictured fatal. Root cause and completed status UNRESOLVED.
- NEXT collect final last-anode in `n25_des.log`, final `n25_des.out` tail and failure-coordinate data, then reconcile live source/pp and original Wu baseline. Do not blindly increase iterations/reduce MinStep; no new patch yet.

## 2026-11-16 Lee Project A SDevice n21 stops at anode 2.336 V — Newton / MinStep (OBSERVED)
- Copied school `CMP_A/CMP_WU_Copy_Copy/n21_des.log` last three anode rows all `2.336E+00 V`, `2.624E-12` raw conduction current. `n21_des.out`: `#iterations larger than 35` repeated at `t=0.467166`, steps 8.6459e-10 down to 1.0807e-10, final `Step-size less than MinStep (5.4037e-11)`. With Vstop5 target, 0.467166×5=2.33583V. 5V **not** completed.
- `tail: 12bash: invalid number of lines` in latest terminal is accidental duplication/joining of two `bash -lc` commands; separate shell quoting issue, not SDevice fatal. `pp21_des.cmd` solver settings not yet returned.
- **UNRESOLVED:** mesh quality vs model physics/doping vs SDevice numerical settings; last error spatial location and effective Math/Solve/mesh unknown. Do not assert coarse mesh alone resolves failure. NEXT inspect exact `pp21_des.cmd`, failed max_error location and compare known working Wu baseline before solver modifications.

## 2026-11-16 Lee Project A n21 SDevice Newton/MinStep failure — ACTUAL SCHOOL LOG
- **OBSERVED** `CMP_A/CMP_WU_Copy_Copy/n21_des.out` ended 2026-11-13 15:52:25 KST: `#iterations larger than 35` then `Step-size less than MinStep (step-size = 5.4037e-11)`. `Sentaurus Device simulation finished` is termination, NOT successful target 5V. 38m19s wallclock. n21 screenshot parameter assignment NtSide=0, NCN=0, NCGa=0.
- **Observed stderr tail only**: isotropic-vs-anisotropic note and InGaN eDOSMass/hDOSMass computed from GaN/InN side materials. Not shown as fatal.
- **UNRESOLVED:** last converged voltage, failing spatial location, exact effective solver input, grid/mesh quality, whether other seven SDevice nodes share same fatal. Earlier observed SDE `tP` error is separate historical log; fresh SDE source/mesh status not proven by this snippet. Do not modify Newton/MinStep or carbon physics merely because n21 failed.
- **NEXT:** read final `n21_des.log` anode row, latest step in `n21_des.out`, and preprocessed `pp21_des.cmd` Grid/Math/Solve. Then choose minimal fix and test n21 only.

## 2026-11-13 Project A Lee SDE actual school fatal: unbound variable tP — DIAGNOSED, PATCH UNRUN
- **OBSERVED:** editable `/user/semi/semi437/CMP_A/CMP_WU_Copy_Copy` school `n1_dvs.out`: Sentaurus Structure Editor T-2022.03 `SCHEME COMMAND 4` followed by `*** Error sde:eval: unbound variable: tP`. Active `sde_dvs.cmd` starts at `(define (seg-list)`; old baseline definition header `(sde:clear)`, tP and other geometry/physics constants is absent. Project A SDE cannot build geometry/mesh yet; no evidence of solver/numerical convergence problem.
- **Incidental output:** `n1_dvs.err` datexcodes.txt magnesium/silicon species redefinition messages, `.out` license expiry in 18 days. Neither is the shown immediate fatal. Do not fix these instead of tP.
- **PROPOSED/NOT APPLIED:** restore only the missing SDE initialization header and A-u CEdge parameters `wC=dC=0.2um,NCEdge=0`, using documented Wu 3.2 candidate definitions (pilot values). Preserve original and template and back up edited experiment before changes; SDE-only rerun; check actual new output and mesh.

## 2026-11-09 Project Bnull school Newton stagnation diagnosed; QS damping-only trial PROPOSED/UNRUN
- **OBSERVED actual user school output, project `CMP_WU_ProjectB`**: `sdevice_des.cmd` Math = Extrapolate/Derivatives/RelErrControl/Digits5/ErrRef(Electron,Hole)=1e8/Iterations35/NotDamped100. Solve initial Poisson150, coupled150; Quasistationary InitialStep1e-4 MinStep1e-10 MaxStep.02 Increment1.25 Decrement2, Vstop goal, Coupled without local options.
- **OBSERVED solver `n25_des.out` 17:34:10 KST**: iterations26..35 error remains ~3.47-3.49 (>1) and RHS ~4.8e-3, electron C-norm max_error ~3.8e-3 at x=.139um,y=0, alternate updates; 35 iterations -> '#iterations larger than 35', then 'Step-size less than MinStep (5.7456e-11)'. 'simulation finished' is process exit, **NOT 5V success**. Prior n25 last-anode ~1.892V remains last known operating point.
- **PROPOSED minimal Bnull-only numeric trial**: preserve entire deck, original n21/n25 common Baseline, all 22 damage traps/physics/geometry/contacts and Math. Change ONLY the Quasistationary inner `Coupled { Poisson Electron Hole }` to `Coupled(Iterations=50 LineSearchDamping=0.01) { Poisson Electron Hole }`; backup source first, check exactly one matching line, regenerate SWB pp25, rerun n25 and verify last anode at 5V/done. No runtime result yet; if still fails inspect interface/mesh near x=.139/y=0. Source original NOT copied into public GitHub.
- B1 ALBARRIER separately has resolved `Grid="n1_msh.tdr"` in pp25 but still requires solver rerun/5V verification.

## 2026-11-09 Project B1 effective Grid now present; Bnull log collection shell issue (USER TERMINAL, OBSERVED)
- Actual school terminal under `/user/semi/semi437/tmp/myproject/CMP_WU_ALBARRIER`: `grep -nE 'Grid[[:space:]]*=' pp25_des.cmd` returned `12:  Grid="n1_msh.tdr"`. Unlike the earlier stale pp25 without File/Grid, current effective preprocessed deck has a resolved mesh path. This is **OBSERVED Grid binding only**, NOT proof that n25 was rerun or reached 5 V; updated file mtime not yet supplied.
- Subsequent attempted Bnull diagnostics via multiline `bash -lc '` failed in the current shell with `Unmatched '`, `p=...: Command not found`, and `$p` resolving to `/usr/sbin`. These are shell-command/quoting issues, NOT TCAD errors or new Bnull results. The old Bnull `CMP_WU_ProjectB` Newton/MinStep nonconvergence near 1.892 V remains UNRESOLVED.
- **NEXT:** B1 rerun copied SWB n25 only, inspect new n25_des.out/err/log for mesh read, fatal and last anode voltage; maintain original baseline. Bnull obtain read-only Math/Solve source and n25_des.out/err using individually entered full-path commands, then diagnose minimal convergence correction. No new TCAD code modified, no new simulation result observed.

## 2026-11-09 JuSubin B1 stale pp25 proven by filesystem timestamps; PREPROCESS-FIRST gate (OBSERVED)
- Actual school CMP_WU_ALBARRIER/sdevice_des.cmd: mtime 2026-11-09 18:16:28 +0900, size 6348 B; head starts full candidate header + File { Grid="@tdr@" } (lines11-12). Repaired source persisted.
- Actual CMP_WU_ALBARRIER/pp25_des.cmd: mtime 18:15:41 +0900, size 2425 B; begins Physics (Region="DmgL_QW3") and has NO File/Grid block. Preprocessed deck predates restored source by ~47 seconds. Corresponding 18:15:43 n25 run fatal Couldn't find name for geometry file ! came from OLD preprocessing, NOT proof current repaired source fails.
- Next: force SWB preprocessing using Project > Operations > Preprocess (Ctrl+P), or Editable run dialog Preprocess, then run (NOT Just run, do not preprocess). Check newly generated pp25_des.cmd timestamp and Grid="n1_msh.tdr" BEFORE invoking SDevice solver. If still no File/Grid check actual SWB input mapping and preprocessor.log; do not edit generated pp or original baseline.
- No new school preprocessing or solver result yet. Bnull CMP_WU_ProjectB 1.892V Newton MinStep separate blocker remains.

## 2026-11-09 JuSubin B1 ALBARRIER: restored SDevice but latest SWB n25 STILL missing Grid (OBSERVED)
- Actual school user terminal AFTER earlier guarded `RESTORE COMPLETE`: `grep -n "Grid=" CMP_WU_ALBARRIER/pp25_des.cmd` prints NO MATCH, `n25_des.log` has NO anode line, `n25_des.out` ends `Couldn't find name for geometry file !` at 18:15:43 KST. It is confirmed only that the **preprocessed deck still has no Grid**, not that the previously restored source still exists or not. Earlier restored `sdevice_des.cmd` did pass File/Grid/22Trap/3Mg checks before SWB reopening; cannot infer why SWB subsequently has a bad preprocessed deck without new source/header/mtime inspection.
- Root-cause fork: (A) actual `sdevice_des.cmd` reverted/truncated on SWB load/save, or (B) current source contains File/Grid but SWB preprocessing read a stale/different tool input or failed to update `pp25_des.cmd`. Workbench official docs: Tool > Edit Input > Commands chooses instance's command file; `@tdr@` should resolve to upstream mesh. Never edit generated `pp25_des.cmd` as permanent fix.
- NEXT read-only inspect `sdevice_des.cmd` and `pp25_des.cmd` timestamps/size/first 18 lines and count `File/Grid`; compare other `*des.cmd` candidates in this copied project. Then fix source selection/overwrite without changing device physics. No new SDE, physics, or SDevice success proven. Bnull 1.892V Newton issue remains separate.

## 2026-11-09 JuSubin B1 ALBARRIER SDevice full-source restoration COMPLETED ON SCHOOL (OBSERVED TERMINAL), solver rerun pending
- Worker pasted actual school terminal output from guarded Bash restore command. Input: untouched `CMP_WU_Copy/sdevice_des.cmd` as source, truncated `CMP_WU_ALBARRIER/sdevice_des.cmd` as destination, destination backup created with timestamp. Command returned `RESTORE COMPLETE`; output `RESTORED HEADER` begins with candidate comment then `File {` and `Grid="@tdr@"`. `grep -n "IncompleteIonization("` returned 3 region-scoped Mg declarations (lines 35,39,48). `grep -c "Traps("` returned 22. Script's guarded checks also passed (source File, baseline 22 traps/1 global ionization, generated full source File/Grid/22 traps/3 Mg).
- Thus **B1 actual school SDevice source was repaired**, unlike prior GUI paste attempts. Still NOT YET verified that Workbench preprocessing produced proper `pp25_des.cmd` Grid=`n1_msh.tdr`, that SDevice runs without new error, or that 5V was reached. School project folder names unchanged.
- NEXT: reopen school copied `CMP_WU_ALBARRIER`, avoid saving stale GUI editor buffer; run/preprocess n25 for NtSide1e18 Vstop5 and inspect `pp25_des.cmd` Grid and `n25_des.out`/log; do NOT claim successful simulation until 5V and done verified. Preserve original `CMP_WU_Copy` and Bnull separate Newton nonconvergence blocker (1.892V).

## 2026-11-09 JuSubin: ALBARRIER full-code paste STILL not persisted, missing File/Grid error reproduced (OBSERVED)
- User provided NEW read-only terminal evidence after 18:08 SDevice failure: `CMP_WU_ALBARRIER/sdevice_des.cmd` STILL starts directly at `Physics (Region="DmgL_QW3") {` and generated `pp25_des.cmd` STILL starts identically. `n25_des.out` line 544 + `n25_des.err` end both say `Couldn't find name for geometry file !`. Thus attempted full-code restore did not persist to actual source, and Workbench preprocessor regenerated same truncated deck. Prior source backup/edited GUI cannot be assumed successful. `n1_msh.tdr` was already verified present (1.4MB).
- Root cause CONFIRMED: SDevice source missing top-level File/Grid due truncation. This particular error is not an AlGaN model failure, not a missing physical mesh file, not a converged attempt. Relative Bnull 1.892V Newton stop remains separate.
- NEXT PROPOSED: close any SWB source editor; **server-side guarded restoration** of copied B1 source only from complete untouched school `CMP_WU_Copy/sdevice_des.cmd`: check baseline header `File {`, 22 Traps, one global Mg ionization; backup truncated B1 file; generate temporary full source with original global Mg Ionization removed and identical ionization inserted only to Clean_pGaN, DmgL_pGaN, DmgR_pGaN; validate 22 Traps/3 region declarations/File/Grid; atomically replace only `CMP_WU_ALBARRIER/sdevice_des.cmd`. Do NOT alter original CMP_WU_Copy or SDE/mesh/par. Reopen SWB and preprocess; check `pp25_des.cmd` includes resolved Grid=\"n1_msh.tdr\" BEFORE SDevice n25 re-run. Stop if source verification fails.
- This response provides shell remediation only; no command executed on school server by AI, no school success established.

## 2026-11-09 JuSubin B1 ALBARRIER SDevice n25 failed again after full-source replacement attempt — new fatal pending log
- User screenshot from actual school `CMP_WU_ALBARRIER` SWB shows 18:08 KST job n25 SDevice changed running → failed, `exited abnormally: exit()`, Scheduler `gsub exits with status 1`; dependent SVisual n26 not started. These are job-controller failure markers, NOT specific SDevice diagnostic.
- User reports replacing/pasting restored full SDevice source before rerun. Whether `sdevice_des.cmd` and `pp25_des.cmd` now actually contain `File { Grid=... }` is NOT verified from latest screenshot. No evidence yet whether prior truncated code is fixed or a new fatal error occurred.
- NEXT read-only: inspect latest school `n25_des.out` and `n25_des.err` error passages and effective `pp25_des.cmd` File Grid, alongside `sdevice_des.cmd` head and SDE mesh presence. Do NOT modify structural/physical parameters or claim solver fix without first fatal message. Existing source and original Wu baseline protected.

## 2026-11-09 JuSubin B1 missing geometry ROOT CAUSE confirmed: truncated SDevice input (OBSERVED) — full file restore PROPOSED
- School direct read-only: `CMP_WU_ALBARRIER/sdevice_des.cmd` and preprocessed `pp25_des.cmd` both begin at `Physics (Region="DmgL_QW3") {`, **not** with required `File {`, `Electrode {`, global `Physics {` etc. Earlier preprocessed grep Grid/Parameter returned no lines, even though `n1_msh.tdr` 1.4MB exists. This directly explains `Couldn't find name for geometry file !`: the source was truncated, so SDevice has no Grid= at all. It is NOT a missing mesh file, material error or Newton solver issue.
- Fix ready **ONLY AS CHAT ARTIFACT**, not applied on school: complete previously static-checked B1 `sdevice_des.cmd` (5,929 bytes, SHA256 `5453e103767cdd4568537684701973add43956f0a2b06bd49eb95c25d98c4625`), available `CMP_WU_ALBARRIER_SDEVICE_FULL_RESTORE_20261109.cmd`. Includes full File Grid=@tdr@, Electrode, global Physics, Clean_pGaN + DmgL/R pGaN scoped Mg IncompleteIonization (3), all original 22 Dmg Trap blocks, Plot/Math/Solve; unchanged SDE/Mesh/5V goal/parameter file. Local static checks PASS. NOT RUN ON SCHOOL YET.
- Immediate NEXT: in *copied* school `CMP_WU_ALBARRIER`, edit SWB SDevice source (`sdevice_des.cmd`), **Select All, replace full contents, Save**, not a fragment; verify via read-only `head -n 15 sdevice_des.cmd`, `grep -c 'Traps(' sdevice_des.cmd` (=22) and after preprocess `pp25_des.cmd` Grid should resolve `n1_msh.tdr`. Then re-run only SDevice n25; if new fatal inspect fresh out/err/log. Preserve Baseline `CMP_WU_Copy`.
- Bnull separate blocker remains Newton MinStep near anode1.892V, not addressed by B1 source fix; do not claim either 5V success. No public GitHub raw copyrighted Sentaurus deck uploaded.

## 2026-11-09 Lee school shell redirection syntax error in SDE path discovery — OBSERVED COMMAND ERROR, NO TCAD FAILURE
- 이택규 ran `find /user/semi/semi437 -type f -name sde_dvs.cmd 2>/dev/null | head -n 30` from school interactive `[semi437@ssudisu3 ~]$`, received `Ambiguous output redirect.`. This is consistent with active csh/tcsh parsing Bash-style separate stderr redirection; NO filesystem finding, source edit, mesh or SDevice run.
- Corrected one-line **PROPOSED, not yet user executed**: `bash -lc 'find /user/semi/semi437 -type f -name sde_dvs.cmd 2>/dev/null | head -n 30'`. Bash interprets the redirected stderr inside single quoted command. Previous narrow `grep project.?a|cedge` empty was only a filtered search result; do not infer missing Workbench project.
- Next read-only: inspect returned exact path and distinguish copied Project A Workbench experiment from original `CMP_WU_Copy`, before any SDE changes.

## 2026-11-09 Lee Project A source-location search returned empty — COMMAND FILTER LIMITATION, NO MODEL FAILURE
- 이택규 ran `find /user/semi/semi437/tmp/myproject -maxdepth 3 -type f -name sde_dvs.cmd | grep -Ei 'project.?a|cedge'`; output empty. This does **NOT** establish that the Project A Workbench project, copied experiment, or SDE input file is missing. Original screenshot showed SWB tree `CMP_A` with child `CMP_WU_Copy`; neither directory path nor input file path was independently verified.
- Previous command combined shallow search and restrictive path-name grep. Corrective next action READ-ONLY: `find /user/semi/semi437 -type f -name sde_dvs.cmd 2>/dev/null | head -n 30`; if ambiguous, inspect Workbench SDE node Input Editor/project path directly. Never modify original `CMP_WU_Copy`; no project code or solver changes.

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

## 2026-11-09 JuSubin Project B SVisual draft Tcl mock error FIXED LOCALLY (no school run)
- During local *synthetic Tcl* smoke of new B1/Bnull SVisual source, draft print string `puts "J assumption: I[A/um]..."` produced `invalid command name "A/um"` because Tcl treats square brackets in double quotes as command substitution. This was an assistant draft-only issue, NOT an observed error in the user's original SVisual or school Sentaurus.
- FIXED draft by replacing text with `I in A/um` (no brackets). Re-ran Tcl mock for both B1/Bnull: CSV export from synthetic 0/1/5V data succeeded. Regenerated and ZIP-CRC checked final chat artifact; no solver/mesh test performed.
- Baseline source/data unaffected. No public raw Sentaurus scripts committed. Next real error gate: school SDE-only build with copied SWB projects.

## 2026-11-06 Lee Wu PLT actual Data block wraps 17-value records across physical lines — OBSERVED; token-stream parser TESTED SYNTHETIC, school C1 PENDING
- Worker 이택규 pasted read-only school `sed -n '21,35p' n21_des.plt` from actual `CMP_WU_Copy`. First data record has 17 numeric fields **wrapped across five lines**: time scalar alone, then 5+5+5+1 scalars, repeated for the following record. This proves assistant's prior AWK `NF==17` physical-line assumption was wrong. No conclusion about low-J data absence can be drawn from zero parsed points.
- Header already inspected: 17 data fields, 1-indexed `time` #1, `anode OuterVoltage` #10, `anode TotalCurrent` #16. The sample values show initial negative anode terminal current; read-only I-V analysis will take its absolute magnitude for J.
- CORRECTION PROPOSED: use one-line AWK numeric **token-stream** accumulator, group every 17 numeric scalars, convert J=abs(anode total)*1e7 [A/cm²] conditional 2D current A/µm and lateral W10µm, compare interpolated same J=0.1,1,10,100,1000 A/cm², and fixed OFF-voltage relative current, print sample counts/ranges/last-point cross-check. This corrected parser was tested locally on SYNTHETIC, wrapped 17-value DF-ISE records and produced 12 OFF/12 ON and expected analytical differences; **NOT YET RUN ON ACTUAL SCHOOL FILES**.
- No SDevice run, school source edit or output overwrite. Existing n21/n25 saved, active Wu; Claude helper file school availability still unverified. NEXT receive actual corrected C1 output; if no rows, inspect only the formatting difference, not repeat device validations.

## 2026-11-06 Lee Wu Copy C1 AWK parser produced zero points — COMMAND/PARSER ERROR ONLY; low-J NOT ASSESSED
- Worker 이택규 at school `/user/semi/semi437/tmp/myproject/CMP_WU_Copy` ran assistant-provided one-line AWK intended to parse `n21_des.plt` Trap OFF and `n25_des.plt` Trap ON ASCII DF-ISE XY plot and compare equal-J voltage / fixed-V current at 0.1,1,10,100,1000 A/cm2. Output was `POINTS OFF=0 ON=0` and `NOT_COVERED` for all targets.
- **DIAGNOSIS:** AWK conditions (`d&&NF>=17`, stripping parentheses, exact NF17) matched NO lines. This is a parser/format error, not evidence of absent low-current data, invalid physics, bad 5V results, or any new simulation failure. The actual Data block format has not yet been observed in pasted terminal; don't invent a format.
- Second pasted command appears concatenated (`n25_des.pltawk ...`) without a resulting shell prompt in user message; its execution status is unknown. If still stuck in continuation press Ctrl+C before next action.
- **NEXT ONE READ-ONLY:** `sed -n '21,35p' n21_des.plt` from the existing CMP_WU_Copy folder to reveal actual first numeric Data entries and choose correct parser. No SDevice rerun, no file edits, no artificial NOT_COVERED conclusion. Preserve user trust by fixing parser rather than asking redundant physics validation.

## 2026-11-06 Lee csh/tcsh loop syntax mismatch during read-only Kou V2 inspection — OBSERVED; FIX PROPOSED, NOT YET EXECUTED
- Worker 이택규 pasted terminal in `~/CMP_BASELINE_2.0.0_V2`. Assistant-proposed multiline Bash `for n in 2 6; do ... done` was entered directly into a csh/tcsh prompt, producing `for: Command not found`, `do: Command not found`, `n: Undefined variable`, and `done: Command not found`. No grep results or node state were obtained.
- Cause: Bash loop syntax not accepted by the active interactive shell. This is a command/shell mismatch, NOT a solver fault and not file damage. All four files (pp2/pp6 cmd and n2/n6 end TDR) had separately been FOUND in the immediately prior check.
- FIX PROPOSED: use a single physical-line explicit `bash -lc 'cd "$HOME/CMP_BASELINE_2.0.0_V2" || exit; for n in 2 6; do echo "=== NODE $n ==="; grep -nE "Conc[[:space:]]*=|Piezoelectric_Polarization|PolAct" pp${n}_des.cmd | head -n 6; grep -E "^[[:space:]]*anode[[:space:]]+[0-9.E+-]+" n${n}_des.log | tail -n 1; done'`. Read only; no new simulation or source edits. Await actual output before evaluating OFF/ON state or physical baseline gate.

## 2026-11-04 JuSubin multiline AWK csh unmatched quote analysis attempt (OBSERVED COMMAND ERROR; NO DATA LOSS)
- Worker 주수빈 attempted multiline `awk -F, '` in school `CMP_WU_Copy` while analyzing already-exported `WU_n25_C1_QW_carrier_rad.csv`. Interactive csh/tcsh command input returned `Unmatched '.`, `NR: Command not found`, and `if: Expression Syntax` with continuing `else?` prompt; AWK script did not run and NO per-QW numeric results were produced. Existing CSV/TDR and completed n21/n25 remain unchanged as far as the supplied transcript shows.
- FIX (PROPOSED, not yet user executed): press Ctrl+C to terminate `else?` continuation, then paste a **single physical line** `awk -F, 'NR>2 {x=$1+0;q=(x>=.128&&x<.131)?1:(x>=.139&&x<.142)?2:(x>=.150&&x<.153)?3:(x>=.161&&x<.164)?4:0;if(q){n[q]++;e[q]+=$2;h[q]+=$3;r[q]+=$4;np[q]+=$2*$3}}END{for(q=1;q<=4;q++)if(n[q])printf "QW%d N=%d e=%.3e h=%.3e Rad=%.3e np=%.3e\\n",q,n[q],e[q]/n[q],h[q]/n[q],r[q]/n[q],np[q]/n[q];else printf "QW%d NO_DATA\\n",q}' WU_n25_C1_QW_carrier_rad.csv` (show in chat as one line). This only reads CSV; it does not run Sentaurus or edit code.
- NEXT obtain resulting 4 QW lines, avoid claiming actual result before observed. Prior no-hGap-rerun decision remains.

## 2026-11-04 — Wu post-Mg n21 advanced to 4.332V and hole current restored (PRIOR LOCAL NEWTON STALL RECOVERED; FINAL UNRESOLVED)
- Earlier t≈0.64 Newton step failed/reduced. New n21 tail shows progressed and converged at t=.866477/4.332V, error .24308<1, so earlier local stall is not terminal failure. 4.332V anode e=7.286e-5, h=1.415e-3, total1.488e-3 raw. Next t=.886477/4.432V in Newton iterations with no final result yet.
- n21_des.err tail InGaN e/h DOSMass 'computed by side materials GaN,InN': likely material interpolation notices, not evidence of fatal solver error. Earlier datexcodes species-redefined warnings and potential significance unresolved. Avoid editing files during solve.

## 2026-11-04 ~00:43 KST — Wu post-Mg SDevice n21 Newton step reduction screenshot (OBSERVED; NOT FINAL FAILED)
- New post-Mg n21 SWB SDevice screenshot: Newton 35 iterations exhausted; solver reports "Newton didn't converge, trying again with smaller step" at quasistationary t=0.637961 to0.642158 (stepsize0.004197), error still ~3.44e3 after iteration 5. SWB status running; no final error/5V output yet.
- n21_des.err bottom includes datexcodes variable redefined warnings MgActive, MgChemical, MgMinus, nSiliconActive after project-local full GaN example file was copied. Possible duplicate definitions, but cannot attribute nonlinear convergence failure to these warnings without evidence.
- NEXT: inspect live .out/.err final tail and .log, check whether t progresses/step collapses and first real fatal error. Do not edit active files; previous 5V n21/n25 outputs backed up.

## 2026-11-04 ~00:09 KST — Wu2023 SDE pGaN negative net doping verified after local Mg map (SDE MESH BLOCKER RESOLVED; SDEVICE UNRESOLVED)
- Prior error: MgActive 2e19 species in SDE mesh but pGaN DopingConcentration=0 and SDevice Acceptor=0. Default installed T-2022.03 ordinary magnesium acceptor mapping in lib/datexcodes.txt was commented. User added project-local datexcodes with active GaN Mg chemical→active mapping and reran SDE.
- User's new SVisual n1_msh signed DopingConcentration screenshot: top pGaN dark blue at legend -2e19 cm^-3, bottom nGaN red +5e18 cm^-3. Mesh-stage net doping issue now visually resolved. This does NOT confirm SDevice acceptor, ionization, free holes, or QW recombination; next preserve old outputs and test clean OFF SDevice against new mesh. No SDevice rerun reported.

## 2026-11-03 — Wu2023 school pp1_dvs MgActive-only confirmed: acceptor mapping gap (OBSERVED, root hypothesis strong)
- Actual school pp1_dvs.cmd grep line61 places MagnesiumActiveConcentration only, with PMgActive=2e19 and pGaN line68; no MagnesiumConcentration/PDopant entry in matching lines. Installed default datexcodes.txt ordinary Mg acceptor declaration is commented out ('!'), while installed GaN_AlGaN_Polarization example activates it.
- Existing n1_msh MgActive profile2e19 but pGaN DopingConcentration0 and SDevice AcceptorConcentration0 strongly match unrecognized Mg acceptor. Confirm effective runtime mapping and pp21_des.par before minimal local override; don't change global config. Existing n21/n25 numerical completion is NOT physical LED validation.

## 2026-11-03 ~23:19 KST — Wu2023PHY n1_msh net DopingConcentration pGaN ZERO while nGaN +5e18 (OBSERVED SVisual screenshot; Mg acceptor mapping defect strongly indicated)
- User screenshot explicitly titled `n1_msh`, Scalar `DopingConcentration`, linear legend min 0 to max +5.000e18 cm^-3. Top pGaN (x=0 to ~0.12um) is dark blue consistent with ZERO, nGaN below x~0.17um is red +5e18, MQW barrier regions green for low donor background. **No negative p-type net dopant exists in original SDE mesh**.
- PREVIOUS same mesh `MagnesiumActiveConcentration` field showed 2e19 cm^-3 pGaN correctly; this decisively separates *profile written* from *net doping conversion failed*. SDevice 5V `AcceptorConcentration` 0 and `hDensity` max~1 cm^-3 are consistent with missing active acceptor registration, but exact low-level root still needs `datexcodes.txt` read.
- Official Sentaurus Device III-N tutorial demonstrates project-specific `datexcodes.txt` `MagnesiumConcentration, MagnesiumChemicalConcentration { doping=acceptor(active=MagnesiumActiveConcentration ionized=MagnesiumMinusConcentration material=AlN, GaN, AlGaN, ... ) }`, and distinguishes chemical/active/ionized. It is unsafe to assume a custom file is loaded or to add conflicting local overrides until existing local/home/installed files are read. Sources: https://ghzphy.github.io/Sentaurus_Training/sd/sd_16.html ; https://ghzphy.github.io/Sentaurus_Training/smesh/smesh_04.html .
- **BLOCKER confirmed at MESH net doping:** NO p-type DopingConcentration in pGaN, despite positive MgActive species field. Do not interpret previously completed 5V clean/ON I-V as working LED or valid sidewall degradation, and do not alter Mg nominal chemical dose or EBL based on current evidence.
- **NEXT:** examine `./datexcodes.txt`, `$HOME/datexcodes.txt` and installed `/user/tools/synopsys/sentaurus/T-2022.03/tcad/T-2022.03/lib/datexcodes.txt` for magnesium declaration and active/ionized material mapping, then fix the smallest issue in *separate project*. Verify new SDE mesh net p doping is NEGATIVE before attempting new 5V SDevice. Existing n21/n25 outputs protected; no code/run this turn.

## 2026-11-03 ~23:00 KST — Wu2023PHY n21 AcceptorConcentration ZERO at clean 5V (OBSERVED screenshot / doping mapping blocker UNRESOLVED)
- User screenshot in Sentaurus Visual of `CMP_WU_Copy/n21_des.tdr`, vertical x 0..~0.2um near p-GaN and QWs, `AcceptorConcentration` selected. Entire map uniform blue with SVisual range **0 min, 0 max cm^-3**, no p-GaN acceptors reflected in SDevice output (assuming auto-range and no clamping). This accompanies prior n21 hDensity auto max 1 cm^-3 and 5V anode electron2.884e-5/hole3.696e-27 raw.
- **New confirmed physical blocker:** simulator does not represent any p-acceptor in `AcceptorConcentration` field of saved clean 5V TDR. Root cause UNRESOLVED; do NOT assume that Mg source concentration missing from SDE mesh solely from output. Candidate SDE writes `MagnesiumActiveConcentration` in pGaN at nominal2e19; SDevice incomplete ionization and installed `datexcodes.txt` dopant mapping must be differentiated.
- External source corroboration: Sentaurus Mesh training https://ghzphy.github.io/Sentaurus_Training/smesh/smesh_04.html explains active dopant naming and resulting net concentration; Sentaurus Device III-N training https://ghzphy.github.io/Sentaurus_Training/sd/sd_16.html explicitly shows Mg acceptor `datexcodes.txt` material mapping and incomplete-ionization species; Synopsys TCAD News Spring2013 describes dopant declaration through `datexcodes.txt`.
- **NEXT READ-ONLY GATE:** open `CMP_WU_Copy/n1_msh.tdr` (original SDE mesh, NOT n21_des.tdr), inspect `MagnesiumActiveConcentration` in top pGaN and SVisual min/max. If absent/zero, inspect actual `pp1_dvs.cmd` SDE profile placement/species; if present2e19, inspect `datexcodes.txt` acceptor mapping GaN/active species and `pp21_des.par` incomplete-ionization. Also compare donor/nSi and net `DopingConcentration` if needed. No code edits/trap ON or new run before gate.
- No school new run or file edits in this observation; preserve existing 5V TDR and I–V as numerically valid but **not** physically functioning LED baseline.

## 2026-11-03 21:45:44 KST — Wu2023PHY CMP_WU_Copy n21 SDevice stopped on MISSING PARAMETER FILE (OBSERVED / CAUSE CONFIRMED)
- User pasted exact `tail -n 100 CMP_WU_Copy/n21_des.log`: mesh successfully read and 33 semiconductor regions / 40006 triangle elements were enumerated, doping grid `n1_msh.tdr` successfully read. Immediately after `Reading parameter file 'pp21_des.par' ...` message `Cannot open parameter file 'pp21_des.par' !` causes SDevice exit. Log grep line808 shows same. **This is first confirmed blocker; not yet a physics/solver convergence problem**.
- Nonfatal Plot alias warnings: SRHRecombination and eAmorphousRecombination/eAmorphousTrappedCharge aliases in old runtime. They are unrelated to this stop.
- Current independent candidate `CMP_BASELINE_3.2.0_WU2023PHY/sdevice_des.cmd` declares `Parameter="@parameter@"`; `sdevice.par` is a separate newly added file. Workbench needs the first SDevice tool's Parameter input to contain the companion par text, set as shared sdevice.par or an individual file per tool so preprocessing generates `pp21_des.par`.
- **Suggested SWB fix (NOT executed):** select first SDevice tool icon -> Tool > Edit Input > Parameter (or right click icon -> Edit Input -> Parameter), choose empty/create file if needed, paste committed `sdevice.par` contents, save; confirm SDevice Tool Properties Common File vs Individual File as appropriate (two SDevice columns); verify `sdevice.par` and new `pp21_des.par` exist when preprocessing; then rerun failed SDevice only, not SDE. Further syntax/material/physics issues may still appear after this blocker; do not say fixed until new run.
- **Additional mesh caution:** reported min-angle 0.03724225° and worst quality ratio ~769; non-Delaunay elements0. Mesh generated/loaded but quality warrants later convergence validation, not the cause of missing par.
- Wu old baseline and current GitHub source remain unchanged. NO 5V result from Wu Copy has been observed.

## 2026-11-03 — CMP_WU_Copy n21 SDevice failure path isolated (OBSERVED USER TERMINAL / ROOT CAUSE UNRESOLVED)
- User's latest `find -mmin -60` output identifies the new school project at `/user/semi/semi437/tmp/myproject/CMP_WU_Copy`: latest `n21_des.log` (mtime 1793709944.632), earlier `n1_dvs.log` (1793709765.376), `n1_msh.log` (1793709765.298).
- SWB screenshot from same run reported n21 SDevice failed; SWB project window showed SDE node present. SDE log files existing does **not** establish successful mesh, exact node exit status, or physics validity.
- User's broad `find ... | xargs grep -niE 'error|fatal|undefined|unknown|failed|syntax|not found' | tail -n 40` produced many `Error smaller than 1` normal Newton convergence messages from **older CMP_WU**; only `CMP_WU_Copy/n21_des.log` lines 73/136/199/200/291 (`Absolute error`, `RelErrControl`, `Relative error`) appeared in this last-40 output. **This truncated grep is NOT evidence no fatal message elsewhere**. First failure text and end of n21 log still UNSEEN.
- Diagnostic command requested: `cd /user/semi/semi437/tmp/myproject/CMP_WU_Copy; tail -n 100 n21_des.log; ls -lh *21*des*; grep -niE 'error:|fatal|undefined|unknown|syntax|cannot|warning|abort|failed' n21_des.log | head -n 30`.
- Code correction pending exact first error; do not alter unrelated `CMP_WU` old n21/n25 runs or repeat 5V sweep. No fix/solver success can be claimed from current evidence.

## 2026-11-03 — Wu2023PHY direct 5V user-reported SWB error (UNRESOLVED)
- USER REPORTED execution with Vstop=5 after skipping standalone 0.1V run, then showed a screenshot indicating error. Exact first-error message, node/stage, school log, effective preprocessed inputs NOT yet independently inspected.
- No verified root cause, no server patch, no solver pass. Newly added Mg ionization/par, PooleFrenkel/Thermionic, dopant species and SWB substitution are diagnostic checks **only**, not proven causes.
- NEXT: get newest relevant n*_des.log/n*_dvs.log and pp*_des.cmd/par; extract first Error/FATAL/UNDEFINED with 15 nearby lines; only then modify one proven syntax/species and rerun.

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

## 2026-11-03 — Kou 원문 재현 후보에 CMP 4um/5nm 수치를 잘못 사용 (GPT RESEARCH DESIGN ERROR / CORRECTED CODE)
- Previous ChatGPT made new `CMP_BASELINE_3.1.0_KOU4FULL` with Wm=4um, Wdamage=5nm and disabled 26nm EBL, falsely serving a Kou-paper-code request. These are CMP target/synthetic values, NOT Kou original tested chip/damage geometry.
- User pointed out mismatch. Primary Kou 2019 Section 2: 20x20,60x60,100x100um2 chips; damaged border 4um. Created new separate `CMP_BASELINE_4.0.0_KOU20FULL3D` SDE and documented remaining assumptions; did not overwrite old code.
- Error corrected in new **PROPOSED code only**; no T-2022.03 parser or run validation. Existing old Kou4 SDevice incompatible. NEXT: school SDE-only geometry/mesh validation.

## 2026-11-03 — POL0NOSHELF Python here-document failed in tcsh prompt (OBSERVED; GPT INSTRUCTION ERROR)
- **OBSERVED:** 이택규는 `/user/semi/semi437/CMP_BASELINE_2.1.0_POL0NOSHELF` 에서 GPT가 준 `python3 - <<'PY'`와 다중행 Python 코드를 그대로 붙여넣었고, `tcsh/csh` 스타일 `?` continuation prompt가 모든 줄과 종결 `PY` 후에도 지속됨. 따라서 Python PLT 파서 **실행 완료/결과 출력 증거 없음**. 이는 SDevice solver 오류 또는 PLT 파일 손상 증거가 아님.
- **CAUSE/RESPONSIBILITY:** 과거 동일 `?`/here-doc 입력 문제를 기록했는데도 GPT가 Bash 셸 진입 확인 없이 Bash 지향 heredoc을 제공한 안내 오류. Python 구문 자체의 오류로 단정할 수 없음.
- **FIX GUIDANCE (NOT YET USER-VERIFIED):** `Ctrl+C`로 dangling shell 입력 취소, `bash` 단독 입력 후 Bash prompt를 확인. 다시 복잡한 parser를 무작정 실행하기 전에 `head -n 28 n2_des.plt; tail -n 8 n2_des.plt`로 실제 DF-ISE PLT 형태 확인하여 올바른 파서를 제공. 이후 Bash에서 heredoc 사용하거나 단순 호환 명령 제공.
- **NO TCAD CHANGE:** 기존 PolAct=0의 n2/n6 종료·pp activation=0/Iterations12 OBSERVED 상태 유지. QW 수치 아직 새로 얻지 않음.

## 2026-11-02 — Wrong shelf-retained V2_Copy apparently used for POL0DIAG (OBSERVED SCREENSHOT + USER REPORT; BLOCKER)
- Screenshot `n1_msh` in current POL0DIAG workflow shows n-GaN-like right-side ledge extending lateral beyond 2.0um (~2.5um), with 124583 elements / 60163 nodes. Existing accepted V2.1 source had `Wshelf=0` and half width `Xs=2um` (prior server output and GitHub notes); protrusion is incompatible with intended shelf-free geometry.
- 이택규 says he appears to have copied **`CMP_BASELINE_2.0.0_V2_Copy`** (shelf retaining old comparison), not the intended `CMP_BASELINE_2.0.0_V2`. This explains geometry qualitatively but must be confirmed with new SDE source/dataset provenance. Earlier GPT assertion that image was normal is **RETRACTED**. PolAct=0 cannot remove etched structural shelf.
- **Mitigation (pending):** stop present clone experiment, preserve existing outputs, re-clone proper `CMP_BASELINE_2.0.0_V2` original to distinct new SWB project; PolAct-only edit and pre-run mesh/source/pp verification. No model results validated; original protected.

## 2026-11-02 — ChatGPT bash for-loop incompatible with school csh/tcsh prompt (OBSERVED; GUIDANCE ERROR)
- 이택규가 `CMP_BASELINE_2.1.0_POL0DIAG` 터미널에서 ChatGPT 제공 Bash `for f in ...; do ...; done`을 실행: `for: Command not found.`, `do: Command not found.`, `f: Undefined variable.`, 이후 `else?` 보조 프롬프트. 이 서버 로그인 쉘은 csh/tcsh 계열 문법으로 관측됨; 당시 ChatGPT 명령어가 호환되지 않았음. **TCAD solver 오류 아님**, 파일/파라미터 변경 및 새 시뮬레이션 없음.
- CORRECTION: `Ctrl+C`로 미완성 `else?` 구문을 취소하고 정상 프롬프트 복귀. bash 문법 없이 읽기 전용 `find . -maxdepth 1 -name 'pp*_des.cmd' -print` 한 줄로 기존 전처리 파일 존재 여부 확인 요청. 결과 아직 미제공; 새 프로젝트 pp 파일 존재 여부 미확정.
- FUTURE: 학교 서버에서는 Bash 반복문, `$f` 확장을 가정하지 말 것. 필요한 쉘 종류 확인 후 해당 쉘 문법 또는 공통 POSIX 실행 파일 단일 명령 사용.

## 2026-11-02 — POL0DIAG live diff confirms unintended Math Iterations 20 (OBSERVED / PRE-RUN)
- 이택규 실제 서버 `diff -u` 출력: 원본 `CMP_BASELINE_2.0.0_V2/sdevice_des.cmd` `Iterations = 12` vs 새 `CMP_BASELINE_2.1.0_POL0DIAG/sdevice_des.cmd` `Iterations = 20`. 분극 매크로 `activation=@PolAct@`는 동일. 나머지 출력 차이는 주석/개행 및 Trap 구문의 멀티라인 포맷이며 실행 모델 차이로 단정할 근거 없음.
- **원인/상태:** 복제본이 원본과 byte-identical 코드가 아니라는 점 확인; 한 변수 실험 전 수정 필요. 솔버 오류 아님, 아직 새 실험 없음. **FIX PROPOSED (NOT APPLIED):** clone SDevice 파일 백업 후 원본 파일을 clone에 복사, `cmp` 및 preprocessed `pp`에서 Iterations=12/activation=0 검증. `PolAct=0`은 SWB table에 설정된 상태, 원본 유지.

## 2026-11-02 — Potential PolAct diagnostic copy config mismatch (20 vs 12) (PRE-RUN, UNRESOLVED)
- User-provided V2 SDevice text: source header `PROPOSED / NOT RUN` (2026-10-13); global Math `Iterations=20` at line275; `Piezoelectric_Polarization(strain activation=@PolAct@)` line38.
- GitHub historic direct server read-only (2026-10-31): original V2.1 `pp2_des.cmd` and `pp6_des.cmd` global `Iterations=12` at line174. **Risk:** if user copies older unexecuted template to new POL0DIAG project, more than polarization changes; invalidates one-variable comparison. No proof live clone actually contains 20.
- Resolution pending: compare actual old/new editable SDevice source and preprocessed values; enforce identical solver controls. This is **not a solver failure** and no new run is reported. Original Baseline B / FREEZE HOLD.

## 2026-11-02 — Lee MaterialDB env lookup used Bash substitution in csh-like shell (OBSERVED CMD ERROR; FIX PROPOSED)
- **Context:** 이택규, school server, `CMP_BASELINE_2.0.0_V2`; read-only checking `STROOT` and `STRELEASE` to locate material database.
- **Error OBSERVED:** `Bad : modifier in $ (-).` after `printf 'STROOT=%s\nSTRELEASE=%s\n' "${STROOT:-미설정}" "${STRELEASE:-미설정}"`. User pasted escaped Korean replacement text but the syntax failure itself concerns `:-`.
- **Cause/diagnosis:** Bash-style `${VAR:-fallback}` parameter substitution not accepted in csh/tcsh-style shell; shell family is a high-confidence interpretation of error message, not independently checked.
- **Fix PROPOSED NOT YET VERIFIED:** `env | grep -E '^(STROOT|STRELEASE)='` (does not use `${...}`). If no output, check executable path separately. Error is **not** TCAD solver/physical baseline failure; no simulation or files were modified.
- **Next:** user to return output from portable environment query, then inspect actual MaterialDB defaults without writing to source project.

## 2026-10-31 — RESOLVED: interactive Bash heredoc PLT parser succeeded (OBSERVED)
- Prior `Unmatched '.` and tcsh `?` continuation were purely shell input/quote issues. User entered `bash`, changed directory, ran `python3 - <<'PY'` and ended with standalone `PY`; parser successfully printed n2/n6 final PLT values, including QW4 fractions 99.96877481383976%/99.99294273758203%. The error did not affect SDevice and no file was modified.

## 2026-10-31 — Bash/Python heredoc quoted delimiter left tcsh continuation prompt (OBSERVED SHELL ERROR, NOT TCAD)
- Worker 이택규, AI ChatGPT. User school terminal showed `bash -lc 'cd /user/semi/semi437/CMP_BASELINE_2.0.0_V2 || exit 1` then `Unmatched '.` from interactive shell. Later `python3 - <<"PY"` started while still at home directory and the terminal printed repeated `?` continuation prompts; final delimiter entered `PY'` rather than exact `PY`, so block was not finished.
- Consequence: PLT parsing **NOT EXECUTED/NOT VERIFIED**; no evidence of SDevice, PLT, model, or mesh error; no original simulation/source modification.
- Remedy **PROPOSED, user confirmation pending**: `Ctrl+C`, run `bash` interactively and `cd /user/semi/semi437/CMP_BASELINE_2.0.0_V2`, then paste Python `python3 - <<'PY'` heredoc with terminating `PY` alone. This avoids nested outer shell quoting and tcsh interpolation problems. Await user's actual output before marking resolved.

## 2026-10-22 — Shell Bash for-loop diagnostic workaround verified (RESOLVED)
- Previous `for: Command not found.` occurred because command required Bash syntax, terminal shell likely csh/tcsh. User successfully reran exact read-only check with `bash -lc '...'`; output showed SDE n17 and Device n24. This was a shell-only issue, no TCAD code or run error. Do not repeat remediation.

## 2026-10-22 — Project B terminal diagnostic loop: `for: Command not found.`
- Worker: 주수빈. Status: OBSERVED shell error, probable csh/tcsh compatibility; no TCAD error, simulation unaffected.
- Server screenshot project: `/user/semi/semi437/CMP_B0/CMP_BASELINE_2.0.0_V2`. Bash `for n in ...; do ...; done` used in terminal; login shell emitted `for: Command not found.` before any intended loop checks.
- Correction: use a Bash wrapper `bash -lc '<read-only commands>'`, ASCII-only command. Proposed fix, not yet user verified. No SDE/SDevice edits/restarts; next inspect node 17/31 preprocess/mesh and 24/30/38/44 device logs.

## 2026-10-21 — V2.1 mesh-quality warning: extreme minimum triangle angle / short edge (OBSERVED LOG; ROOT CAUSE UNRESOLVED)
- `CMP_BASELINE_2.0.0_V2/n1_msh.log` user-provided: mesh generation succeeded and n1_msh.tdr saved; minAngle=0.0167024 degrees, maxAngle=128.367 degrees, min edgeLength=1.95312e-05 um (0.0195312nm) near (xdepth=0.0041875um, ylateral=1.89501um). `Xe=1.895um` in active Wedge0.1um, locating anomalously short edge near pCap Clean/Edge transition.
- Extremely narrow or nearly degenerate elements may cause conditioning/mesh-independence problems; this is **not a proven solver failure or exact origin of past convergence stalls**. No material/geometry/solver edits and no Full simulation.
- Next check read-only actual mesh location and surrounding triangles in SVisual, any warnings in full mesh log, source/refinement overlap, and run controlled refinement only if warranted. Keep existing converged V2.1 outputs untouched.

## 2026-10-15 — V2 shelf 부근 Newton stall: V2.1 구조 변경으로 목표 도달 보고 (USER-REPORTED RUN, mechanism UNRESOLVED)
- 기존 V2 shelf 보유 run은 2.0–2.3V 부근 정체. 이번 Claude 서버 결과 보고: shelf 제거+바닥 cathode 변경 V2.1(PolAct0.5) n2/n6 모두 3.6V 도달, `didn't converge` 0/1; shelf 유지+PolAct0 대조군은 2.069/2.036V 정체, 관련 카운트 17/23.
- **해결 범위:** 보고된 V2.1 구성에서는 이전 stall이 재현되지 않음. PolAct0만으로 해결 불가. **정확한 수치 불안정 메커니즘(270도 코너, 표면 캐리어 상대오차, 필드/경계조건/메쉬)은 검증되지 않음**; shelf·접촉 경계가 함께 바뀐 다변수 구조 변경임. 기존 V2와 기존 CAL/POL50의 모든 수렴 문제가 일반적으로 해결된 것은 아님.
- 다음: V2.1 원본 로그/활성 SDE·SDevice 파일 재검증, half geometry/cathode 정의 및 A/B 물리 영향 확인. [기록 #02](members/LeeTaekGyu/LOG_20261015_02_baseline_v2_1_shelf_removal.md).

## 2026-10-13 — CORRECTION: Claude V2 SRH activation + full audit (OBSERVED source / pending T-2022.03 run)
- **RETRACTION of previous source-level error designation**: It was wrong to state the current V2 EBL lifetime is 0.05ns. The deck declares `Recombination(SRH Radiative Auger)` (no `DopingDependence`); Sentaurus UG (earlier editions) specifies τ=taumax=100ns unless doping-dependent SRH is activated. Thus source-level false-positive, not proven active model error. This correction supersedes prior entry; confirm T-2022.03 runtime. Actual V2 smoke has not run, so no new runtime error confirmed. Remaining warnings: current balance qR/I universal pass and IQE label, omission of EBL trap/Auger, no explicit SUPER. 

## 2026-10-13 — 이택규 Claude Baseline V2 ZIP static audit (OBSERVED code / PROPOSED run / UNRESOLVED physics)
- **MODEL CONFIGURATION ERROR (source-level, not runtime failure)**: All `bl2_des.par` Scharfetter blocks use `taumin=0`, `taumax=1e-7`, `Nref=1e16`, `gamma=1` but documentation describes universal 100ns lifetimes. Standard doping-dependent Scharfetter gives nominal τ EBL 0.05ns, pGaN 0.166ns, nGaN 0.20ns, pCap 0.02ns, QW 90.91ns; verify effective values on target T-2022.03. This mismatch can heavily bias simulated EBL recombination. User ZIP contains no .log or numerical output. Fix intent before runtime smoke. Secondary analysis warnings: q(Rad+SRH+Aug+Trap)/I required ≈1 is not universal with leakage; double-counting/field naming unverified.

## 2026-10-10 22:04 KST — TDR file run as shell executable (non-TCAD error)
- OBSERVED in 주수빈 terminal: user entered `/user/semi/semi437/tmp/myproject/JUSUBIN_FAST_HALF_5V_TEST/n1_msh.tdr` at shell prompt and received `Permission denied`. Cause is execution attempt on non-executable TDR data file; not a simulator convergence, mesh, permissions-to-read or file content failure.
- Same screenshot shows separate `n2_des.log` final t=1s anode 5.000V and Sentaurus Device finished/Good Bye (completed previous day). No remedial code changes required; view TDR through SVisual, not shell execution.

## 2026-10-10 — successful 5V_TEST Thermionic vs Piezo model log context inspected (OBSERVED; no physics bug proven)

- 이택규가 성공한 `JUSUBIN_FAST_HALF_5V_TEST/n2_des.log` lines 345–425 실제 서버 출력을 제공. 셸 첫 입력이 두 `sed` 명령이 합쳐져 `.../n2_des.logsed` 파일 에러를 출력했으나 **뒤따른 동일 출력으로 필요한 본문을 정상 확보**, TCAD 자체 오류와 무관.
- 실제 물리 모델 설명: `With Thermionic Emission at heterointerfaces for electrons and holes` 바로 아래 `Without Piezo`; 별도 항목 `Without polarization` (line373), `Piezoelectrice Activation = 1` (line379), `Piezoelectric polarization model: strain` (line416), `With default parameters from file`, 이어 `Clean_pGaN` region override `With incomplete ionization` (line425 onward). 또한 이전 grep line803 `ThermionicEmission: Formula = 1, instead of: 0 [1]`. **Formula1 인식/이종계면 thermionic 켜짐 확정.**
- `Without Piezo`는 ThermionicEmission 하위 옵션 문맥에 있고, `Without polarization`는 strain piezo 모델 자체 상태와 구별해야 하는 별도 물리 설정 출력으로 보임. **근거만으로 실제 interface polarization charge 분포가 올바르거나 전역 piezo가 OFF라는 결론 불가**. No Piezo file도 model OFF 증거가 아님. 파라미터/분극 값을 수정하지 말 것.
- 계산 성공한 5V_TEST의 low J (~7.24e-4 A/cm2 nominal) 물리 원인 remains UNRESOLVED. Alias Plot deprecation warnings nonfatal. Next rather than repetitive grep/screenshots, use existing band, quasi-Fermi & density observations to prioritize a targeted quantitative injection/transport audit (exact layer boundary/QF drops and effective polarization charge); new experiment only after validated causal hypothesis and user approval.
- No server/TCAD code/CAL job changes.

## 2026-10-10 — Thermionic Formula=1 not silently ignored in completed 5V_TEST (HYPOTHESIS CHECK RESOLVED)

- 이택규 실제 성공 5V_TEST `n2_des.log` grep: line354 `With Thermionic Emission at heterointerfaces for electrons and holes`, line803 `ThermionicEmission: Formula = 1, instead of: 0 [1]`. Claude audit에서 제기한 par section-name 불일치로 Formula1 미인식 가능성은 실행 로그 근거상 현재 5V_TEST에 대해 해소됨. 이는 물리적 저전류 해결이나 터널링 포함의 증거 아님.
- 분극 로그 문맥은 UNRESOLVED: 355 `Without Piezo`, 373 `Without polarization` 대 379 activation1, 416 Piezo strain model. 정확히 어떤 물성/모델 하위 섹션인지 확인 전 오류로 분류하지 말 것.
- 기타 Plot alias 경고와 Nnet incomplete ionization 재계산은 비치명적인 정보/호환성 알림으로 보이며 별도 조사에 우선순위 낮음. 변경 및 재실행 없음.

## 2026-10-10 ~21:17 KST — Same-point n1 mesh vs 5V net doping directly compared (OBSERVED SVisual screenshots; ionization-field interpretation unresolved)

- Worker 주수빈 opened `JUSUBIN_FAST_HALF_5V_TEST/n1_msh.tdr` and used SVisual Probe at X=0.05 um, Y=1.0 um, Z=0; Zone `Clean_pGaN(GaN)`.
- **Direct initial mesh Probe**: `DopingConcentration = -9.590000000000e18 cm^-3`; `NDopantActiveConcentration = 0`; `PDopantActiveConcentration = 0` (Mg is a separate pMagnesium species). Two screenshots of identical panel provided; count as one observation.
- **Existing previous finished 5V n2 Probe at same coordinates**: `DopingConcentration≈-3.000317924998e17 cm^-3`; `hDensity≈+3.000342790006e17 cm^-3`; `pMagnesiumActiveConcentration=9.59e18 cm^-3`; `pMagnesiumMinusConcentration=9.59e18 cm^-3`; `AcceptorConcentration=9.59e18 cm^-3`; `DonorConcentration=0`.
- Initial nominal net doping and final effective net doping are demonstrably distinct, and SDevice log previously confirmed `IncompleteIonization` and explicit Nnet recomputation. The ratio |Nnet(final)|/|Nnet(mesh)|≈0.0313 is **NOT independently established as the Mg ionization fraction**, because exported MgMinus still equals MgActive while net doping is much lower. Actual species charge/output semantics need validation. Single-point target match is not spatial, EBL or 0V calibration.
- No SDE/SDevice codes, numerical parameters, or CAL job modified. Suggested next step: check whether effective ionized acceptor field `AccepMinusConcentration` can be obtained or verify custom pMagnesiumMinus output behavior in same saved 5V run; preserve this as UNRESOLVED. Optionally proceed to EBL point-by-point hole-density checks once scope clarified.

## 2026-10-10 ~21:10 KST — Mg ionized species mapping directly found in datexcodes (OBSERVED screenshot; SEMANTIC INCONSISTENCY UNRESOLVED)

- Worker 주수빈 obtained read-only datexcodes species configuration: `pMagnesiumConcentration, pMagnesiumChemicalConcentration` block contains `doping = acceptor( active = pMagnesiumActiveConcentration; ionized = pMagnesiumMinusConcentration )` (displayed near lines 13022–13034). `pMagnesiumMinusConcentration` label near 13037: “pMagnesium- concentration (incomplete ionization)”. Separate `pMagnesiumActiveConcentration` field label near 13011 says substitutional Mg concentration. Screenshot does not expose the filename header, so the exact searched file path/effective runtime mapping provenance is not yet individually established.
- Earlier completed 5V NtSide0 `JUSUBIN_FAST_HALF_5V_TEST/n2_des.tdr` Probe, Clean_pGaN X=0.05um,Y=1.0um: pMagnesiumActive=9.59e18, pMagnesiumMinus=9.59e18, AcceptorConcentration=9.59e18, DonorConcentration=0, DopingConcentration≈-3.0003179e17, hDensity≈3.0003428e17 cm^-3. These apparent mismatched magnitudes require explanation: `ionized` mapping identifies the intended field but alone cannot prove `pMagnesiumMinusConcentration` has been dynamically updated to the effective ionized-density value in exported 5V TDR. Cannot declare Mg 100% ionized, fraction 3.1%, or doping calibration confirmed.
- Next read-only check: compare same Mg Minus field in initial `n1_msh.tdr` versus final `n2_des.tdr` at identical Clean_pGaN point, if both are exposed; check whether solver's `AccepMinusConcentration` is available. If still unresolved, document blocker and separately validate EBL (candidate X≈0.135um Y=1.0um, confirm region). Do not modify baseline nor running CAL.

## 2026-10-10 ~21:09 KST — datexcodes check command shell mismatch
- JuSubin GUI terminal csh/tcsh shell error on AI-provided bash for-loop: `for: Command not found`; `f: Undefined variable`; `do: Command not found`. This is a command-shell mismatch and NOT simulation crash. Replaced with `bash -c` single-line wrapper as read-only check. No datexcodes.txt values confirmed yet.

## 2026-10-10 ~20:38 KST — Mg incomplete ionization physically unresolved, despite runtime activation (OBSERVED)

- `JUSUBIN_FAST_HALF_5V_TEST/n2_des.log` has `With incomplete ionization`, selected pMagnesium and Nnet recalc warning; this confirms activation rather than a solver runtime failure. Outstanding issue is interpreting exported pMagnesiumMinus=9.59e18, MgActive=9.59e18 vs net doping≈-3e17 and hole≈3e17 (5V Clean_pGaN). Do not conflate ionization activation with calibration correctness; inspect effective log/parameters/species mapping read-only.

## 2026-10-10 ~20:35 KST — Mg Acceptor/Minus vs NetDoping output relation unresolved (OBSERVED DATA / MODEL AUDIT)
- Additional direct 5V NtSide0 Clean_pGaN Probe shows AcceptorConcentration=9.59e18 cm^-3 (X=0.05,Y=1.0um); matching MgActive=MgMinus=9.59e18, but Donor=0 and signed Doping≈-3.00032e17, hDensity≈+3.00034e17 cm^-3. Current interpretation of active ionization, net doping recalc and species fields needs verification. This is not a simulation crash nor grounds for blind code edits. Next read actual pp2/n2 ionization and parameter binding read-only, then determine meaning from T-2022.03 references.

## 2026-10-10 — Mg Minus equals Mg Active in Clean_pGaN (UNRESOLVED interpretation)

- Screenshot, worker 주수빈, `JUSUBIN_FAST_HALF_5V_TEST/n2_des.tdr` 5V NtSide0, (X=0.05,Y=1.0 um) Clean_pGaN: pMagnesiumActive and pMagnesiumMinus both 9.59e18 cm^-3; hDensity 3.000342790006e17 cm^-3. This is an *interpretation/validation blocker*, **not a runtime crash**. Sentaurus species naming links Minus to ionized acceptor; confirm effective output semantics and charge balance before concluding Mg ionization/compensation.
- Read-only next: probe DopingConcentration, AcceptorConcentration, DonorConcentration, eDensity in same zone; inspect actual custom species definitions and material ionization. Do not infer hDensity/total Mg equals ionized fraction.

## 2026-10-10 ~19:43 KST — SVisual Cutline signed net-doping graph successfully restored (OBSERVED screenshot)

- 작업자 주수빈. 완료된 `JUSUBIN_FAST_HALF_5V_TEST/n2_des.tdr` (NtSide=0, 5 V) `DopingConcentration` `Cutline_Y Plot`에서 Y-axis 수동 범위 설정 후 음·양 signed net-doping plot 전체가 다시 표시되는 것을 직접 확인.
- Current screenshot: p-side upper region roughly −3e17 cm^-3; shallow stacked EBL/MQW region shows multiple transitions; long n-GaN body has near-constant +5e18 cm^-3. Values are approximate visual readings, not separately extracted exact layer-point quantities. Underlying constant-profile SDE model is consistent; do not extrapolate to measured SIMS/MOCVD dopant grading or claim free holes equal net doping.
- **GUI issue resolved**: previous `Axis Properties` Y-Min/Max both Fixed at approx 1e-20 erroneously clipped curve; manually entered sensible linear signed Y-range (~−4e17 to +6e18), now displays step-like complete-depth plot. Only view settings changed, no TCAD code/data nor live CAL job affected.
- Next: on the **right 1D graph X axis** double-click axis tick, Axis Properties Main set fixed Min=0 and Max=0.4 μm (Log Scale off), keep fixed linear Y bounds unchanged, share zoomed plot for pGaN/EBL/MQW doping interpretation; later compare `hDensity`, pMg species in identical cutline.

## 2026-10-10 ~19:37 KST — SVisual Y-axis fixed-range root cause confirmed (OBSERVED GUI; remedy not yet tested)

- 작업자: 주수빈. 완료된 `JUSUBIN_FAST_HALF_5V_TEST/n2_des.tdr`에서 `DopingConcentration` / `Cutline_Y Plot` 표시 이상을 조사.
- 제공된 T-2022.03 SVisual `Axis Properties > Main` 직접 캡처에서 **Y축 Min = 9.9927e-21, Max = 1.00073e-20** 및 양쪽 **Fixed 체크**를 확인. `Log. Scale`은 해제되어 있음.
- 확정된 GUI 원인: 잘못 저장된 극히 좁은 Y축 고정 범위가 10^17~10^18 cm^-3 수준 signed DopingConcentration 데이터를 가림. 이는 원래의 도핑 입력이나 TCAD 계산에 대한 오류 증거가 아님. 과거 'log axis 때문에 보이지 않는다' 해석은 이 최신 화면에 대해서는 정정됨.
- 제안한 복구(아직 실행결과 미확인): `Axis Properties`의 Min/Max 양쪽 `Fixed` 해제, `Log. Scale` 해제 유지, 1D cutline 자동 축으로 복원되는지 확인 후 QW/EBL 인접 깊이 구간 분석.
- 소스·파라미터·결과 파일·실행 중인 별도 CAL job 수정 없음. 후속 스크린샷으로 표시 복구 검증 필요.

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

## 2026-10-10 — FAST_C1 n6 numerical termination: Step-size is too small (OBSERVED LOG)

- 작업자 이택규가 학교 서버 실제 터미널 로그 두 개 제공. FAST_C1 `GaN_PiN_Diode_FAST_C1/n6_des.log` (NtSide=0)는 반복 Newton 15회 초과 후 `Newton didn't converge, trying again with smaller timestep...` 그리고 `Finished, because... Step-size is too small.`가 나타남. 2026-10-10 17:39:07 KST 정상 프로그램 종료 메시지 `simulation finished`, `Good Bye !`, `n6_des.tdr` 쓰기 및 라이선스 반환이 있더라도 5V 목표 달성/물리적 성공이 아니라 **수치적 최소 time-step 실패**. Wallclock 525152.85s ≈145h52m32s, peak mem 5.94GB. 마지막 accepted voltage는 제공된 50줄에 없어 UNRESOLVED; 깊은 원인(물성/mesh/수치 설정) 역시 확정 불가.
- 별개 프로젝트 `CMP_BASELINE_1.2.0_CAL/n2_des.log`에서 t=0.828339→0.828343s BE step은 Newton 2회 후 `|RHS| less than 1e-3`로 accepted, 표기 anode=4.142E+00 V, total current=4.678E-14 raw. 기존 4.138V보다 약 0.004V 진전(4.142/5≈82.84% 전압 구간이지 walltime 아님). 후속 t=0.828343→0.828348s attempt은 Iteration 11까지 `RHS≈1.09e-03 >1e-03`; 스크린샷/로그가 중간에 끝나 아직 accepted/failure 미확인. 5V 완료·tau_max=100ns 실제 유효성·ETA 미확인.
- 변경: GitHub 진단 기록뿐. 학교 서버 소스, SWB, 실행 중 CAL, 완료된 `JUSUBIN_FAST_HALF_5V_TEST` 결과는 건드리지 않음.
- NEXT READ-ONLY: `grep -n 'anode ' /user/semi/semi437/tmp/myproject/GaN_PiN_Diode_FAST_C1/n6_des.log | tail -n 5` 로 FAST 마지막 성공 전압을 확인하고 n6_des.sta/err 및 버전 비교. CAL은 시간 경과 뒤 tail로 accepted t/V, `Newton didn't converge`, step-size, fatal/Good Bye 여부 확인. FAST n6 즉시 재실행 또는 MinStep/Iterations 임의 완화 금지.

## 2026-10-10 ~19:02 KST — FAST_C1 n6 red Failed status screenshot (OBSERVED UI / ROOT CAUSE UNRESOLVED)

- 이택규 SWB 캡처: 선택 프로젝트 `GaN_PiN_Diode_FAST_C1`, row NtSide=0 SDevice `[n6]` 빨간색. SWB 기본 색상은 `failed=#FF0000`, 따라서 실패 상태로 해석하되 custom node-color 여부 및 실행 종료 로그 미확인. 이 화면 자체는 `CMP_BASELINE_1.2.0_CAL`의 상태를 보여주지 않음.
- 원인, 마지막 accepted voltage, 재시작 가능성, 5V 도달 여부 전부 UNRESOLVED. CAL은 별도 n2로 마지막 직접 로그 ~4.138 V cutback 및 5V 미확인.
- Next READ ONLY: `GaN_PiN_Diode_FAST_C1/n6_des.log` tail 및 `n6_des.err/.sta` 확인, `CMP_BASELINE_1.2.0_CAL/n2_des.log` tail 비교; 변경/중단/재실행 금지.

## 2026-10-10 — Outdated SDevice comments falsely advertise numerical ramp/Save schedule (OBSERVED)

- Source: private `CMP_BASELINE_1.2.0_CAL_AUDIT.tar.gz` inspection of successful 5V_TEST `sdevice_des.cmd` vs `pp2_des.cmd` and `n2_des.log`. Header claims 0–4V Increment1.2, 4–5V Increment1.05, Save at 4.0/4.5/4.8/5V; mid-Solve comment claims short 0–0.3V smoke. Actual executable has single 0–5V Transient Increment1.2 and Save at 5V only. Solver completed, so this is a **documentation/extraction/checkpoint-plan mismatch**, not a simulation failure. Intermediate 4–5V TDR coverage absent in active command. No source edited. Correct in a separate future CAL branch after preserving originals and verifying exact syntax.

## 2026-10-08 — cmp216 FAST_C1_ACCOUNT_TEST n6 logging stopped during new BE-step (OBSERVED / TERMINATION CAUSE UNRESOLVED)

- OBSERVED incomplete log, **not a confirmed software error**: next BE-step printed iteration header but no iterations; subsequent grep found no `fatal`, `killed`, `aborted`, `signal`, `good bye`, or `simulation finished` report. Earlier grep `license` shows successful checkout Oct 7 16:22.
- Status UNRESOLVED: possible OS/session termination or other interruption requires evidence; do not assign root cause without exit code/system logs.
- Next: review login history and launch method/job state on ssudisu2; preserve existing simulation files.

## 2026-10-04 — B0 CSV ratio check command quoting error under csh/tcsh

- 작업자: 이택규
- 상태: OBSERVED / RESOLVED COMMAND SYNTAX
- multiline `python3 -c '...'` command was pasted into csh/tcsh and split across prompts, causing `Unmatched '`, `Badly placed ()'s`, and globbing errors.
- no file/simulation change occurred.
- correction: use a single-line awk command for the CSV retry-dt/rejected-dt ratio check.

## 2026-10-04 — Root cause of failed BE-step parser patch: regex escaping error

- 작업자: 이택규
- 상태: FIXED / B0 PENDING
- commit `c9e5804...` still failed its real-line regression selftest.
- direct source inspection found the regex contained raw-string tokens like `\\\\s` instead of `\\s`, so it searched for a literal backslash+s rather than whitespace.
- actual fix committed as:
  - `a0ff43f2aff4b76ed390dcd6831e3ebeba6cb366`
- GitHub source was reread after the write and now contains single-backslash regex tokens such as `Computing\\s+BE-step`.
- next: download commit-pinned script, run selftest, then rerun B0.
- no TCAD simulation/source deck modified.

## 2026-10-04 — Correction: previous BE-step parser patch had not changed RE_STEP; fixed at commit c9e5804

- 작업자: 이택규
- 상태: FIXED / PROPOSED TOOL
- user reran the supposed patched parser and still got attempts=0.
- direct GitHub inspection showed `RE_STEP` was still the old `Computing step from t=...` regex.
- prior statement that the BE-step parser patch was applied was incorrect.
- actual fix now committed:
  - commit `c9e5804ba0d84e424fcde6f4fd83bb4a04cd686a`
  - recognizes observed `Computing BE-step from <t0> s to <t1> s (Stepsize: <dt> s)` syntax
  - adds a regression selftest using the exact observed x8 line.
- next: download the commit-pinned script, rerun selftest and B0 audit.
- no simulation/source deck was modified.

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

## 2026-10-04 — B0 parser mismatch on real x8 SDevice log

- 작업자: 이택규
- 상태: OBSERVED / UNRESOLVED TOOLING
- `sdevice_newton_audit.py --selftest` passed on synthetic data.
- Real Copy x8 log audit returned:
  - attempts=0
  - no wallclock found
  - `NO "Computing step from t=... to t=..." lines found`
- Interpretation: actual T-2022.03 `n6_des.out` format does not match the parser's assumed step-start regex.
- B0 scientific conclusion is therefore still pending; no claim about accepted/rejected iteration distribution or Iterations=15 is valid yet.
- Next: inspect raw x8 log wording around "Computing", "Rhs", "step", and transient time, then patch the parser to the actual format and rerun B0.

## 2026-10-04 — B0 audit script missing locally

- 작업자: 이택규
- 상태: OBSERVED / RESOLVED PATH ISSUE
- x8 log copy succeeded:
  - `~/CMP_B0/x8_n6_des_20261004_1335.out`
  - size ≈ 3.4M
- csh/tcsh `LOG` variable setup succeeded.
- audit command failed only because `~/CMP_B0/sdevice_newton_audit.py` was not present:
  - `python3: can't open file ... [Errno 2] No such file or directory`
- no simulation/source modification occurred.
- next: download the GitHub tool to `~/CMP_B0/`, run `--selftest`, then execute B0 audit.

## 2026-10-04 — semi437 shell syntax mismatch during B0 log copy

- 작업자: 이택규
- 상태: OBSERVED / RESOLVED
- command `cp n6_des.out ~/CMP_B0/x8_n6_des_$(date +%Y%m%d_%H%M).out` returned `Illegal variable name.`
- interpretation: login shell behaves as csh/tcsh, where bash-style `$(...)` command substitution is invalid.
- correction: use backticks for command substitution, e.g. `x8_n6_des_`date +%Y%m%d_%H%M`.out`.
- no simulation/source files were modified; only the attempted copy command failed.
- next B0 commands should use csh/tcsh-compatible syntax.

## 2026-09-26 — Project Log does not expose root cause

Project Log shows:
- Node 12 SDevice starts normally.
- It exits abnormally shortly afterward.
- Scheduler marks node failed.
- `gsub exits with status 1`.

This is a wrapper/scheduler-level symptom, not the internal SDevice root-cause message.

Combined with prior evidence, the strongest current root-cause candidate remains the Mg incomplete-ionization parameter/material-scope mismatch in InGaN, but this Project Log alone does not prove it.

---

## 2026-09-26 — Existing Node6 vs current Node12 is not an apples-to-apples baseline comparison

New evidence:
- Node6 `pp6_des.par`: GaN Ionization uses PDopantActiveConcentration and NDopantActiveConcentration.
- Node12 `pp12_des.par`: GaN Ionization uses pMagnesiumActiveConcentration.

Thus the generated parameter files are from different model revisions.

Consequence:
- Do not use current Node12 (even if fixed) against historical Node6 for final NtSide effect quantification.
- Node12-only fixes may be used for crash diagnosis only.
- Final comparison must rerun NtSide=0 and NtSide=1e18 from one frozen source/PAR revision.

Status: **COMPARISON INVALIDATED / ROOT CAUSE DIAGNOSIS CONTINUES**

---

## 2026-09-26 — Mg incomplete-ionization parameter scope mismatch

Evidence:
- `pp12_des.par` defines:
  - `Material="GaN"`
  - `Ionization { Species("pMagnesiumActiveConcentration") { E_0=0.2, alpha=8e-9, g=4.0, Xsec=1e-14 } }`
- No InGaN Ionization block is present.
- Failed Node 12 log reports missing incomplete-ionization parameters for an Mg-related species in InGaN QW regions immediately before SDevice exits.
- Current source activates `IncompleteIonization(Dopants="pMagnesiumActiveConcentration")` globally.

Most likely cause:
Incomplete ionization is being invoked in InGaN regions without material/species ionization parameters.

Proposed fix:
Remove the global incomplete-ionization activation and enable it only in p-GaN regions where the GaN Mg ionization parameters apply.

Status: **CAUSE STRONGLY IDENTIFIED / FIX PROPOSED; requires rerun confirmation**

---

## 2026-09-26 — Current source has no NtSide conditional; Node 6 is stale relative to current source

Confirmed from full current SDevice source:
- `@NtSide@` is used only as trap `Conc`.
- No `#if/#else/#endif` or other NtSide-dependent insertion controls `Thermionic`, `IncompleteIonization`, or Plot fields.
- Current source always contains:
  - `Thermionic`
  - `IncompleteIonization(Dopants="pMagnesiumActiveConcentration")`
  - Mg/quasi-Fermi extra Plot fields.

Consequence:
The successful pp6 deck lacking these items cannot have been generated from the current source revision. Node 6 is a stale/historical generated deck relative to the current source.

Current Node 12 failure candidate:
Mg incomplete ionization is selected explicitly, and Node12 log terminates after reporting missing incomplete-ionization parameters in InGaN QW regions.

Required next evidence:
Inspect `pp12_des.par` for `Ionization`, `Magnesium`, and `InGaN` parameter definitions before changing the physical model.

Status: **ROOT CAUSE NARROWED / NOT YET CONFIRMED**

---

## 2026-09-26 — Node 12 rerun reproduces exit failure

Observed:
- Node 12 rerun alone.
- Failure reproduced.

Interpretation:
- Reproducible, not obviously a one-off execution glitch.
- Given same-source NtSide split, focus shifts to parameter-dependent preprocessing or stale generated-node provenance.
- pp6 vs pp12 differences remain diagnostic evidence but not proof of manual source differences.

Next:
- Inspect original source conditionals around NtSide.
- Verify whether Node 6 was preprocessed from the same current source revision as Node 12.

Status: **REPRODUCIBLE / ROOT CAUSE UNRESOLVED**

---

## 2026-09-26 — Correction to Node 6/12 deck-drift interpretation

User confirmed:
- Same original SDevice code was used.
- Only Workbench parameter `NtSide` was split into 0 and 1e18.

Correction:
The pp6/pp12 differences do **not** prove that the user manually changed Physics/Plot between branches. They may be generated by parameter-dependent preprocessing or node/version behavior.

Do not apply the previously proposed removal of `Thermionic`, species-selected `IncompleteIonization`, or extra Plot fields until the original source is inspected.

Next:
1. Inspect original `sd_fdiv_des.cmd` for `@NtSide@` and preprocessor conditionals.
2. Search source for `Thermionic`, `IncompleteIonization`, `Dopants`, `eQuasiFermiEnergy`, Mg Plot fields.
3. Compare Node 6/12 Job Log source path/timestamps and input-file provenance.

Status: **UNRESOLVED / PRIOR FIX RETRACTED**

---

## 2026-09-26 — Root-cause confounder identified: Node 6/12 are not NtSide-only decks

Exact preprocessed diff:
- Node 12 only: `Thermionic`
- Node 12: `IncompleteIonization(Dopants="pMagnesiumActiveConcentration")`
- Node 6: `IncompleteIonization`
- Node 12 only Plot fields: `eQuasiFermiEnergy`, `hQuasiFermiEnergy`, `pMagnesiumActiveConcentration`, `pMagnesiumMinusConcentration`
- Intended trap difference remains `Conc=0` vs `Conc=1e18`

Consequence:
The Node 12 exit(1) cannot be attributed to NtSide=1e18 alone because physics/output configuration drift is present.

Proposed minimal diagnostic fix:
Restore Node 12 source Physics/Plot to the successful Node 6 configuration and keep only NtSide=1e18 as the changed parameter. Rerun only the 1e18 branch.

Status: **PROPOSED FIX / ROOT CAUSE NOT YET CONFIRMED**

---

## 2026-09-26 — Node 12 deck-drift suspicion

New evidence from failed Node 12 preprocessed deck:
- global `Thermionic` present
- `IncompleteIonization(Dopants="pMagnesiumActiveConcentration")`
- expanded Plot output set
- NtSide trap Conc=1e18 throughout DmgL/R sidewall regions

This differs from the synchronized baseline/old successful-deck record, which used plain `IncompleteIonization` and did not record `Thermionic`.

Interpretation:
- The failed branch may contain deck drift beyond NtSide.
- This is not yet the proven crash cause.
- Exact successful Node 6 pp6_des.cmd comparison is required before modifying physics.

Status: **UNRESOLVED**

---

## 2026-09-26 — Successful Node 6 lacks Node 12 Mg incomplete-ionization message

New evidence:
- Successful NtSide=0 Node 6 reaches 5 V and normal completion.
- User searched successful `n6_des.log`: no `mMagnesiumActiveConcentration` message.
- Failed Node 12 shows repeated `mMagnesiumActiveConcentration` incomplete-ionization messages in InGaN immediately before exit.

Interpretation:
- This message is now a strong failure-correlated difference.
- However, root cause is not yet proven because Node 6 and Node 12 may have preprocessed deck/parameter differences beyond NtSide.

Required next comparison:
1. `pp6_des.cmd` vs `pp12_des.cmd`
2. `pp6_des.par` vs `pp12_des.par`
3. Confirm whether the only intended CMD difference is trap `Conc=0` vs `Conc=1e18`.

Status: **UNRESOLVED**

---

## 2026-09-26 — Node 12 log terminates after incomplete-ionization messages

Observed:
- `n12_des.log` ends immediately after repeated messages that `mMagnesiumActiveConcentration` has no incomplete-ionization parameters in InGaN QW regions.
- The tool then checks licenses back in.
- No normal solver start/completion sequence is visible.

Interpretation: **UNRESOLVED**.
This message can no longer be assumed harmless solely from formatting; its causal role must be tested against the successful NtSide=0 branch.

Highest-value comparison:
- Search the successful NtSide=0 node's `*_des.log` for `mMagnesiumActiveConcentration`.
- If identical messages occur and the successful run proceeds, they are not the failure root cause.
- If absent in the successful branch, investigate parameter/material setup differences in the failed branch.

---

## 2026-09-26 — Node 12 Find Error contains warnings only

Observed:
- Workbench `Find Error` reaches `**** End`.
- Visible entries are model/material warnings only:
  - vanOverstraetendeMan E0 isotropic vs anisotropic values.
  - missing incomplete-ionization parameters for `mMagnesiumActiveConcentration` in InGaN QW regions.
- No explicit `ERROR` / `FATAL` root-cause line is visible.

Interpretation:
- These warnings are not yet proven to be the cause of `sdevice exit(1)`.
- The actual SDevice log file `n12_des.log` is now the highest-priority evidence source.

Next:
1. Open `n12_des.log`, inspect the last 50–100 lines.
2. Search there for error/fatal/abort/exception/signal.
3. If non-diagnostic, inspect `n12_des.sta`.

Status: **UNRESOLVED**

---

## 2026-09-26 — Node 12 SDevice exit(1) after successful preprocessing

Job Log evidence:
- Preprocessor successfully initialized.
- `pp12_des.cmd` and `pp12_des.par` were generated.
- Node dependency on node 1 was resolved.
- SDevice launched as:
  `sdevice --max_threads 4 pp12_des.cmd`
- SDevice then terminated with:
  `sdevice exited abnormally: exit(1)`

Interpretation:
- Workbench preprocessing/dependency failure is not the primary blocker.
- The failure occurs inside SDevice after launch, likely during deck/model/material initialization before normal solve completion.
- Exact root cause still requires the first explicit SDevice error/fatal message.

Next:
1. Use Node 12 Job Log **Find Error**.
2. Search `n12_des.err` for `Error:`, `Fatal`, `Unsupported`, `not found`, `invalid`, `cannot`.
3. If needed inspect `n12_des.sta`.

Status: **UNRESOLVED**

---

## 2026-09-26 — Node 12 gjob abnormal child exit

Observed in `n12_local.err`:
```text
Job failed
Error: Unknown error: child process exited abnormally
gjob exits with status 1
```

Meaning:
- Workbench wrapper confirms the SDevice child process exited abnormally.
- This is **not yet the root cause**; it is a generic wrapper-level failure report.

Next:
1. Inspect Node 12 Job Log bottom section.
2. Inspect `n12_des.job` if Job Log is non-diagnostic.
3. Inspect `n12_des.sta` for the last tool stage/status.
4. Search `n12_des.err` / `n12_des.out` for segmentation, killed, memory, fatal, abort, license, or signal text.

Status: **UNRESOLVED**

---

## 2026-09-26 — NtSide=1e18 Node 12 early termination evidence

Observed from Node 12:
- `n12_des.err`: E0 anisotropy and incomplete-ionization parameter warnings are visible; no explicit fatal line in the provided view.
- `n12_des.out`: output ends after material/reference-potential initialization and license check-in.
- Missing normal terminal text: `Sentaurus Device simulation finished`, `Good Bye !`.
- No visible `.tdr` / `.plt` output in the Node Output Files list.

Interpretation: **UNRESOLVED**, but the failure appears to occur before normal solve/output completion rather than as an observed late transient convergence failure.

Next evidence:
1. `n12_local.err`
2. Workbench Job Log
3. `n12_des.job` if needed
4. Search `n12_des.err` for `Error`, `Fatal`, `abort`

Do not alter Nt/Et/sigma/geometry until the process exit reason is known.

---

## 2026-09-26 — NtSide=1e18 baseline split-run failed

Observed:
- Sentaurus Workbench split run에서 `NtSide=0`은 완료.
- `NtSide=1e18`은 failed 상태.

Cause: **UNRESOLVED**

Required evidence:
1. failed 1e18 SDevice node의 `*.err`
2. 해당 `*.out` 마지막 50~100줄
3. 가능하면 failed node 번호와 preprocessed `pp*_des.cmd`

Do not change baseline trap density/energy/cross section or geometry before identifying the actual first failure message.

Status: **UNRESOLVED**

---

# Error Log

## 2026-09-21 — SVisual1 Tcl title

Error:
```text
invalid command name "v"
```

Cause:
Tcl에서 `[V]`가 command substitution으로 해석됨.

Fix:
```tcl
-title {Anode Voltage [V]}
-title {Anode TotalCurrent [raw 2D output]}
```

Status: **Resolved**

---

## 2026-09-21 — SVisual1 fit command

Error:
```text
invalid command name "fit_plot"
```

Cause:
현재 Sentaurus Visual T-2022.03 환경에서 해당 Tcl command가 유효하지 않음.

Status: **Resolved/removed from active script**

---

## 2026-09-21 — SVisual2 invalid create_plot option

Error:
```text
create_plot: "-2d" is not a valid property
```

Cause:
SVisual Tcl에 잘못된 `create_plot -2d` 사용.

Status: **Resolved by minimal dataset-based plot script**

---

## 2026-09-21 — Workbench reference macro

Error:
```text
ERROR: @node|sdevice@: tool instance 'sdevice' doesn't exist
```

Cause:
현재 Workbench flow에서 `@node|sdevice@` reference가 유효하지 않음.

Fix:
바로 앞 SDevice를 `@previous@`로 참조하도록 변경.

Status: **Resolved**

---

## 2026-09-21 — SVisual2 cannot load TDR

Current error:
```text
File 'n9_des.tdr' could not be loaded.
```

Known facts:
- Node 10 = SVisual2
- Node 9 = SDevice2
- Node 9 solver output에는 `Sentaurus Device simulation finished`, `Good Bye !`가 기록됨
- Node 9 Explorer Output Files 화면에서 `n9_des.tdr`이 확인되지 않음
- SVisual2는 현재 `n9_des.tdr`을 hard reference함

Status: **UNRESOLVED**

Next diagnostic:
1. `pp9_des.cmd`의 preprocessed `File { ... }` 블록에서 실제 `Plot = "..."` 값 확인
2. Node 9 Output Files 전체 목록에서 실제 TDR 이름 확인
3. `@tdrdat@` macro가 어떤 파일명으로 치환되는지 확인
4. 필요 시 SVisual2를 실제 output filename에 맞춤

Do not change baseline physics parameters while diagnosing this.


## 2026-10-09 — QS Copy sweep stopped below minimum step (UNRESOLVED)

- Work session: 이택규, inspecting JuSubin's separate `JUSUBIN_FAST_HALF_SWB_Copy` QS smoke.
- Evidence (`n2_des.log` tail, user-provided): `Finished, because... Step-size less than MinStep (step-size = 8.3986e-07)`.
- SDevice wrote `n2_qs0p3_ckpt_des.sav`, circuit `.sav`, and `n2_des.tdr`, then `Good Bye !` at 2026-10-09 00:28:10 KST; wallclock 18417.09 s (5:06:57), peak 2.96 GB.
- Interpretation: QS sweep did not complete normally at goal; `Good Bye` and saves are not proof of reaching 0.3 V. Last accepted voltage/underlying Newton or cutback failure is **not yet verified**.
- Contrast: original half+coarse transient reached 0.3 V, wallclock 25019.43 s. Run durations are NOT a valid speed benchmark with different end conditions.
- Next: inspect QS last accepted anode bias in final `n2_des.plt` record, repeated rejected steps in `n2_des.log`, and the full `.err` output. Preserve both branches and Common Baseline before proposing solver changes.


## 2026-10-09 — QS Copy last accepted bias determined
- 작업자: 이택규. OBSERVED from user-provided `JUSUBIN_FAST_HALF_SWB_Copy/n2_des.plt` tail and `n2_des.log` grep.
- Last recorded QS pseudo-time: 6.43487876313307E-02; last anode OuterVoltage: 1.93046362893992E-02 V (0.0193046363 V; 19.3 mV, only ~6.435% of requested 0.3 V).
- Last log attempts at t=0.0643488 to 0.0643505 then terminated `Step-size less than MinStep (step-size = 8.3986e-07)`.
- QS runtime 18417.09 s but did NOT reach goal. Cannot compare as speedup to original transient that reached 0.3 V in 25019.43 s.
- Root numerical/physics trigger not yet established. Next: inspect QS log around lines 6900-7000 and `n2_des.err`; no blind MinStep or baseline modification.


### 2026-10-09 confirmed failure mechanism (OBSERVED) — QS Copy
- Final failed QS step t=0.0643488 to 0.0643505 (1.6797e-6): Newton Bank/Rose `Coupled` Poisson+electron+hole factor=1, |Rhs| nonmonotonic (from 3.80e1, peaks to 1.26e8, last 1.85e6); `#iterations larger than 15` after 208.16 s (assembly 41.26, solve 161.58). Then half-step retry proposed at 8.3986e-7, smaller than MinStep 1e-6; QS stops.
- `.err` contains `vanOverstraetendeMan` E0 isotropic 1 vs anisotropic 4e5 mismatch; only isotropic value used. No basis to attribute QS Newton failure to this warning. Also InGaN region DOS mass material interpolation lines.
- CONFIRMED immediate cause: Newton not converged at iteration limit and next cutback below MinStep. UNRESOLVED root cause of poor conditioning/divergence. No evidence that blindly lowering MinStep fixes issue.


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

## 2026-10-09 — Correction: wrongly interpreted SVisual '+' group as combined QW bulk (GPT guidance error)

- User screenshot of SVisual Field Integration `RadiativeRecombination` with `Clean_QW3` and `Clean_QW3+DmgL_QW3` highlighted displays output ONLY for `Regions of Dimension 2: Clean_QW3`, Integral 2.657110e+02 [s^-1 um^-1], Domain 5.985012e-03 [um^2].
- GPT earlier incorrectly stated `Clean_QW3+DmgL_QW3` was guaranteed combined whole-QW ROI; current evidence does NOT support that and likely represents a boundary/interface label (exact '+' metadata unconfirmed). Do not claim total QW3 integral from this selection.
- Safe fix (read-only): independently integrate `Clean_QW3` and *standalone* `DmgL_QW3` using SVisual's `Regions of Dimension 2` pane to verify each result and sum their integrals (avoid overlapping selections or confusing interface). No user computation or device source needs rerun, no data was deleted or changed.

## 2026-10-09 — Shell syntax mistake in supplied MaterialDB inspection command (RESOLVED GUIDANCE)

- Assistant provided Bash assignment `DB=/...` and Bash `for m in ...; do` while user's current shell reports C-shell-family errors (`Command not found`, `Undefined variable`). Read-only `sed -n '330,350p' n2_des.log` worked. No MaterialsDB parameter values were retrieved; no simulation/model/source error from this incident.
- Corrected with one literal-path C-shell-compatible command `grep -niE 'SRH|Radiative|Auger|taun0|taup0|Scharfetter' /user/tools/synopsys/sentaurus/T-2022.03/tcad/current/lib/sdevice/MaterialDB/InGaN.par | head -n 70`. After output verify effective parameter selection/material DB and exact status of `Use Si parameters`. Do not rerun/modify TCAD.

## 2026-11-04 02:26 KST — Wu CMP_WU_Copy n29 NtSide1e17 convergence hotspot — numerical failure after 2.420V (OBSERVED / UNRESOLVED)
- Wu post-Mg school project `/user/semi/semi437/tmp/myproject/CMP_WU_Copy`, node n29, SWB NtSide=1e17 (user screenshot). Last accepted anode 2.420E+00 V, pseudo-time t=0.484021. 35 coupled Newton iterations repeated while 3.77-6.00 error oscillated; further bias-step halving continued until below MinStep at 7.9926e-11. NOT a successful 5V run.
- Hotspots: hole max C-norm at (0.161~0.1615,9.995117) um; poisson/electron at (0.1650273,10.0) um. GitHub candidate SDE maps to QW4 start/Barrier4 at right 5nm damaged stripe but exact school PP geometry remains to be verified.
- Hypotheses not proven: carrier/trap/stiff nonlinear transport near QW4-sidewall, junction mesh/interface. Explicitly no claim that trap strength itself alone causes nonconvergence. `n29_des.err` not supplied. No code edits/rerun.
- NEXT: inspect school `pp29_des.cmd` `pp1_dvs.cmd` and `n29_des.err`, then if desired isolated numerical-only solver test; preserve n21/n25 outputs.


## 2026-11-08 — Project A 예상 그림의 GaN:C 영역 위치 오류 (ILLUSTRATION ONLY / CORRECTED)
- **발견**: 채팅용 Project A / B 스타일 도식 이미지에서 A의 주황 표시가 MQW 노란색/녹색 영역 `x=.120–.172um`을 덮음. 승인된 A 설계는 **MQW 바로 아래 clean n-GaN `x=.172–.372um`**이므로 오류.
- **원인**: 기존 B 측벽 확대 이미지를 기반으로 A의 200nm×200nm 영역을 표시하면서 화면에 보이는 MQW를 잘못 사용함. B 확대 화면은 x≈0.22um까지만 보여 A의 200nm 전체 수직 범위를 표시하기에 부족함.
- **정정**: 실제 Baseline 전체 구조 10um SDE 캡처의 축과 `CMP/PROJECT_AB_WU10_DESIGN_FREEZE_20261108.md`의 좌표를 대응한 정확한 2개 사각형 overlay PNG 제작. 좌측 x=.172-.372,y=.005-.205um / 우측 x=.172-.372,y=9.795-9.995um, original Dmg5nm 보존. 이미지파일: `ProjectA_정확한위치_실제Baseline_사진기반.png` (채팅 제공).
- **연구 영향**: 학교 TCAD 파일/공식 프로젝트 설계 수치 변경 없음. 이전 생성 이미지 및 이전 그림이 삽입된 PPT는 이 교정본으로 대체해야 함. **제안 영역 표시이지 실제 Project A 실행 결과 아님**.


## 2026-11-09 — Final 4th-report PPT slide 18 Project B parameter row/value mismatch (PRESENTATION ERROR, UNRESOLVED)
- OBSERVED from user-uploaded 24-slide final PPT: slide 18 table has 'Guard Height = 4 QWs + 5 QBs', 'Existing Damage Width = 52 nm', 'QW Active Width Reduction = 5 nm/side'. The latter two are incorrect semantic mappings. Correct design (from approved CMP/PROJECT_AB_WU10_DESIGN_FREEZE_20261108.md): Guard Height = 52 nm (=4QW3nm+5QB8nm); existing Damage Width = 5 nm/side preserved; QW projected InGaN active-width reduction = 0.4% (total 40nm/10um).
- Additional caution: slide 15 Project A illustrative orange GaN:C region can look overlapping MQW instead of x=.172-.372 um clean nGaN; slide 19 B illustrative AlGaN appears vertically beyond x=.120-.172um MQW. Illustration only, not actual school A/B TCAD SDE results. Original speaker notes from unrelated CT-DRAM remain in slide 1/13/17 and visual slide/Fig numbering differs from actual 24 slide order.
- Error found while creating a user-requested 24-slide Word speaking script on 2026-11-09. Document flags corrections; PPT not changed in this turn. No project design or TCAD outcome change.
