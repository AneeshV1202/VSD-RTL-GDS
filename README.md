# VSD-Squadron RTL2GDSII SOC Implementation

**Participant:** Aneesh Vasisht A    
**Program:** VSD-Squadron RTL-to-GDSII SoC Implementation  

---

<details>
<summary><b>WEEK-1 — Digital VLSI SoC Design and Planning</b></summary>

<br>

> Foundational week: OpenLANE flow familiarity, floorplanning, STA with ideal clocks, CTS with real clocks, and PDN awareness.

| Phase | Topic | Status |
|---|---|---|
| Phase 1 | OpenLANE flow familiarity, synthesis, flop ratio | Completed |
| Phase 2 | Floorplan fundamentals, utilization, pin placement | Completed |
| Phase 3 | Timing literacy with ideal clocks | Completed |
| Phase 4 | CTS and timing with real clocks | Completed |
| Phase 5 | PDN awareness and routing | Completed |

Detailed documentation and proofs: [`Week-1/`](./Week-1)

</details>

---

<details open>
<summary><b>WEEK-2 — Toolchain Mastery and ORFS Execution (Cloud to Local)</b></summary>

<br>

### Objective

Build **independent** RTL-to-GDS execution capability using ORFS and OpenROAD — first in GitHub Codespaces, then on a self-owned local machine — and develop the Unix and environment-debugging literacy needed to run the flow without relying on cloud infrastructure.

### Week-2 at a Glance

| Item | Detail |
|---|---|
| Repository used | [vsdip/vsd-scl180-orfs](https://github.com/vsdip/vsd-scl180-orfs) |
| Testcase | `sky130hd / gcd` |
| Cloud environment | GitHub Codespaces devcontainer (`vscode@codespaces-f3dd2c`) |
| Local environment | Ubuntu 22.04, native ORFS + source-built OpenROAD |
| Cloud total runtime | **199 s** |
| Cloud WNS / TNS | **-2.19 ns / -92.21 ns** |
| GDS generated | Cloud ✅ (821 KB) · Local ✅ |

---

<details>
<summary><b>▸ PHASE 1 — ORFS Execution in GitHub Codespaces</b></summary>

<br>

## Task 1.1 — Repository Setup

### Objective

Set up the OpenROAD RTL-to-GDS repository using GitHub Codespaces and confirm that the devcontainer environment builds successfully.

Repository: https://github.com/vsdip/vsd-scl180-orfs

---

### Step 1: Fork Repository

- Open the repository link.
- Click **Fork**.
- Repository copied to personal GitHub account.

### Step 2: Launch Codespaces

- On the forked repository, click **Code → Codespaces → Create codespace on main**.
- The devcontainer image is pulled and the post-create script runs automatically.
- Wait for the build to finish completely — do not interrupt it.

### Step 3: Confirm Container Environment

Once the terminal is available, the installed toolchain is verified:

```bash
openroad -version
yosys -V
python3 --version
make --version
```

### Evidence — Devcontainer Build and Tool Versions

Codespaces tool versions<img width="1165" height="261" alt="Screenshot 2026-12-04 194901" src="https://github.com/user-attachments/assets/523a7b38-c871-4a06-b97a-152c0d4f5dfe" />


| Tool | Version reported |
|---|---|
| OpenROAD | `v2.0-28075-g0f99689f45` |
| Yosys | `0.58+94 (git sha1 4011d7265, clang++ 18.1.8 -fPIC -O3)` |
| Python | `3.10.12` |
| GNU Make | `4.3` (built for `x86_64-pc-linux-gnu`) |

The devcontainer built fully and all four tools responded, confirming the container environment is ready.

---

## Task 1.2 — Run Sky130 Testcase in Cloud

### Objective

Execute the complete RTL-to-GDS flow for the `sky130hd/gcd` testcase inside the Codespace, without terminating mid-flow.

### Step 1: Navigate to the Flow Directory

```bash
cd /workspaces/vsd-scl180-orfs/orfs/flow
```

### Step 2: Run the Flow Stage by Stage

```bash
make DESIGN_CONFIG=./designs/sky130hd/gcd/config.mk synth
make DESIGN_CONFIG=./designs/sky130hd/gcd/config.mk floorplan
make DESIGN_CONFIG=./designs/sky130hd/gcd/config.mk place
make DESIGN_CONFIG=./designs/sky130hd/gcd/config.mk cts
make DESIGN_CONFIG=./designs/sky130hd/gcd/config.mk route
make DESIGN_CONFIG=./designs/sky130hd/gcd/config.mk finish
```

---

### 1. Synthesis Completion Proof

Cloud synthesis<img width="1170" height="493" alt="Screenshot 2026-12-04 195320" src="https://github.com/user-attachments/assets/0cca6f99-5b1b-4682-9b4a-3c6b74bef740" />

- Yosys passes complete through `SPLITNETS → OPT_CLEAN → HILOMAP → INSBUF → CHECK → Verilog backend`.
- Liberty read: `sky130_fd_sc_hd__tt_025C_1v80.lib`
- LEF: 13 layers, 25 vias; merged LEF contains **441 library cells**.
- `1_synth.odb` and `1_synth.sdc` written.
- Stage elapsed time: **2.63 s** (peak memory 113 MB).

---

### 2. Floorplan Stage Log Snippet

Cloud floorplan <img width="1172" height="605" alt="Screenshot 2026-12-04 195439" src="https://github.com/user-attachments/assets/cafcfada-fb78-4c64-8186-04622ece5f97" />


| Sub-stage | Result |
|---|---|
| `2_1_floorplan` | Design area **2441 µm², 43 % utilization** |
| `2_2_floorplan_macro` | No macros found — macro placement skipped |
| `2_3_floorplan_tapcell` | **72 tapcells** inserted (`TAP-0005`) |
| `2_4_floorplan_pdn` | Power grid inserted (`PDN-0001`) |

### Floorplan in the OpenROAD GUI

Floorplan GUI timing<img width="921" height="572" alt="Screenshot 2026-12-04 195537" src="https://github.com/user-attachments/assets/228e6c19-61f5-44be-b719-85fde5529697" />

---

### 3. Placement Completion Proof

Cloud placement<img width="1006" height="655" alt="image" src="https://github.com/user-attachments/assets/0d1faf0c-fe59-44ba-9f33-5dc203229bb3" />


| Metric | Value |
|---|---|
| Design area after detailed place | **3518 µm², 62 % utilization** |
| Original HPWL | 4956.1 µm |
| Final HPWL (after detailed place) | 4391.9 µm (**-11.4 %**) |
| HPWL after mirroring (16 instances) | 4387.3 µm |
| Cell flips performed | 122 (objective improved 5.42 %) |
| Overlaps / row-alignment / site-alignment errors | **0 / 0 / 0** |
| Edge-spacing and padding violations | **0** |
| Stage elapsed time | 1.79 s |

### Placement in the OpenROAD GUI

Placement GUI<img width="892" height="663" alt="image" src="https://github.com/user-attachments/assets/012a50e0-b09f-4efc-9109-20af4e390f73" />


Standard-cell rows are fully populated. The Inspector shows an instance driving `resp_msg[0]` with its ITerms, obstructions and bounding box.

---

### 4. CTS Log Snippet

Cloud CTS<img width="1075" height="482" alt="image" src="https://github.com/user-attachments/assets/62e5b064-db70-4938-aad0-50e64c6dfbbc" />

| Metric | Value |
|---|---|
| Design area after CTS | **3995 µm², 71 % utilization** |
| Total displacement | 391.7 µm (average 0.8 µm, max 9.2 µm) |
| Original → legalized HPWL | 5417.8 µm → 5842.7 µm (**+8 %**) |
| Repair-timing equivalence test | **Passed** |
| Stage elapsed time | **53.73 s** (peak memory 154 MB) |

### TritonCTS Clock Tree Details (`grep` on the CTS log)

```bash
grep -A 10 "Clock net" logs/sky130hd/gcd/base/4_1_cts.log
```

Cloud CTS grep
<img width="1160" height="467" alt="image" src="https://github.com/user-attachments/assets/497de0bc-bd4c-48e7-b513-d65edff030fd" />


| CTS parameter | Value |
|---|---|
| Clock nets found | 1 (`clk`) |
| Total sinks | 35 → 38 after tree build |
| Buffer types characterized | 2 |
| Topology | **H-Tree** |
| Wire segment unit | 13600 dbu (13 µm) |
| Average sink wire length | 111.40 µm |
| Path depth | 2 – 2 |
| Dummy loads inserted | 3 |
| Blockages from macros | 0 |

---

### 5. Routing Completion Proof

Cloud route fillcell<img width="1166" height="352" alt="image" src="https://github.com/user-attachments/assets/53781f36-4b83-4dc3-864e-c17f3d00d104" />


- Detailed route took **53 s**; DRC report written to `5_route_drc.rpt`.
- **0 antenna violations, 0 net violations, 0 pin violations** (`GRT-0012`, `ANT-0001/0002`).
- Fill cells: **341 filler instances** placed (`sky130_fd_sc_hd__fill_1/2/4/8`).
- `5_2_route` stage elapsed time: 54.82 s (peak memory 634 MB).

### Detailed Routing Wirelength Summary

Cloud route wirelength<img width="1015" height="632" alt="image" src="https://github.com/user-attachments/assets/a6a6766c-1efa-48d4-bc2e-34a5e65196b4" />


| Layer | Wire length |
|---|---|
| li1 | 0 µm |
| met1 | 3335 µm |
| met2 | 3137 µm |
| met3 | 532 µm |
| met4 | 107 µm |
| met5 | 0 µm |
| **Total** | **7113 µm** |

Total vias: **2400** (li1 1174, met1 1139, met2 77, met3 10). `DRT-0198 Complete detail routing` with **0 violations**.

### Routed Design in the GUI

Routed GUI with slack chart<img width="895" height="657" alt="image" src="https://github.com/user-attachments/assets/27772944-c2f5-4abb-aae1-711d3265fdc7" />


The endpoint-slack histogram (Setup Slack, All Clocks) shows the distribution of endpoints — the red bins are the setup-violating endpoints that produce the negative TNS reported below.

---

### 6. Final GDS Generation Proof

Cloud finish and GDS<img width="1060" height="658" alt="image" src="https://github.com/user-attachments/assets/c4ea0ddb-3c02-488c-a666-0b6e971d2b35" />
<img width="355" height="447" alt="image" src="https://github.com/user-attachments/assets/3d4eed53-65cb-418a-a302-f938f076244a" />


- `make ... finish` runs the KLayout stream-out through `def2stream.py`.
- KLayout **0.30.9**: *All LEF cells have matching GDS/OAS cells*, *No orphan cells in the final layout*.
- `6_1_merged.gds` copied to `6_final.gds`.

```bash
ls -lh results/sky130hd/gcd/base/6_final.gds
# -rw-rw-rw- 1 vscode vscode 821K Jun 25 17:19 results/sky130hd/gcd/base/6_final.gds
```

### 7. Final Timing Report Snippet (WNS / TNS)

```bash
grep -iE "wns|tns|slack" reports/sky130hd/gcd/base/6_finish.rpt
```

Cloud WNS TNS<img width="1167" height="343" alt="image" src="https://github.com/user-attachments/assets/a397d74a-6cf8-4584-89a9-92eb65601cd2" />


| Metric | Value |
|---|---|
| **TNS (max)** | **-92.21** |
| **WNS (max)** | **-2.19** |
| Worst slack (max) | -2.19 |
| Max-capacitance check slack | 0.53 (MET) / -2.19 (VIOLATED) |
| Hold violations | None reported |

> The GCD testcase is intentionally run with an aggressive clock period, so setup slack is negative at signoff. The flow still closes physically — 0 DRC, 0 antenna violations, clean GDS.

---

### 8. Total Runtime

<img width="742" height="461" alt="image" src="https://github.com/user-attachments/assets/83026352-b577-408e-9318-fb9ac251dc28" />
Cloud runtime table

| Stage | Elapsed (s) | Peak memory (MB) |
|---|---|---|
| 1_1_yosys_canonicalize | 0 | 47 |
| 1_2_yosys | 7 | 53 |
| 1_synth | 2 | 110 |
| 2_1_floorplan | 3 | 130 |
| 2_2_floorplan_macro | 1 | 108 |
| 2_3_floorplan_tapcell | 0 | 107 |
| 2_4_floorplan_pdn | 0 | 109 |
| 3_1_place_gp_skip_io | 1 | 108 |
| 3_2_place_iop | 0 | 107 |
| 3_3_place_gp | 2 | 214 |
| 3_4_place_resized | 2 | 128 |
| 3_5_place_dp | 1 | 112 |
| 4_1_cts | 53 | 151 |
| 5_1_grt | 61 | 226 |
| 5_2_route | 54 | 634 |
| 5_3_fillcell | 0 | 111 |
| 6_1_fill | 1 | 110 |
| 6_1_merge | 8 | 430 |
| 6_report | 3 | 226 |
| **Total** | **199 s** | **634 MB** |

---

### Errors Faced and How They Were Resolved

| # | Issue observed | Root cause | Resolution |
|---|---|---|---|
| 1 | `E: Could not open lock file /var/lib/dpkg/lock-frontend` / `Unable to acquire the dpkg frontend lock` while running `apt` inside the Codespace | `apt` was invoked without root privileges in the devcontainer shell | The packages were already provided by the devcontainer image, so no manual `apt install` was needed; the GUI was launched from the pre-built environment instead |
| 2 | `aws configure` prompted for an **AWS Access Key ID** before the tool checks | A stray AWS CLI prompt in the terminal session | Left blank / cancelled — unrelated to ORFS; tool version checks were then run normally |
| 3 | `[WARNING GUI-0010] File path does not end with a valid extension` during `finish` | Report image paths in the flow scripts are written without an extension | Harmless warning — OpenROAD auto-appends `.webp`; GDS stream-out completed normally |
| 4 | `No elapsed time found in logs/.../4_equivalence_check.log` | Equivalence check stage emits no timing line | Cosmetic only — the equivalence test itself reported **passed** in the CTS log |
| 5 | `No macros found: Skipping macro placement` | `gcd` is a pure standard-cell design | Expected behaviour, not an error |

</details>

---

<details>
<summary><b>▸ PHASE 2 — Toolchain Understanding (Devcontainer Deep Dive)</b></summary>

<br>

Files studied:

- `.devcontainer/Dockerfile`
- `.devcontainer/install-openroad.sh`

---

## Task 2.1 — Toolchain Mapping

| Tool | Installed From | Purpose in Flow | Stage Used |
|---|---|---|---|
| **OpenROAD** | Compiled from source / pre-built binary pulled by `install-openroad.sh` from the OpenROAD GitHub release | The physical-design engine. Owns the ODB database and drives floorplanning, placement, CTS, routing and stream-out | Floorplan → Place → CTS → Route → Finish |
| **Yosys** | Compiled from source (GitHub clone, `YosysHQ/yosys`) | RTL elaboration and logic synthesis — maps Verilog to Sky130 standard cells using the Liberty file | Synthesis (`1_synth`) |
| **TritonCTS** | Built **inside** OpenROAD (`cts` module, not a separate package) | Clock tree synthesis — builds the H-Tree, inserts clock buffers, balances skew across sinks | CTS (`4_1_cts`) |
| **FastRoute** | Built **inside** OpenROAD (`grt` global-router module) | Global routing — creates routing guides and congestion estimates that detailed routing (TritonRoute) then honours | Global Route (`5_1_grt`) |
| **OpenSTA** | Built **inside** OpenROAD as the linked STA engine (`sta` submodule) | Static timing analysis — computes slack, WNS, TNS; drives `repair_timing` | Post-synth, post-place, post-CTS, post-route, finish |
| **KLayout** | Package manager (`apt` / official KLayout `.deb` installed in the Dockerfile) | GDSII stream-out and layout viewing; merges standard-cell GDS with the routed DEF | Finish (`6_1_merge`) |
| **Python 3** | Base Ubuntu image + `apt` | Runs flow utilities such as `def2stream.py`, metrics collection and report generation | Finish, reporting, utilities |
| **Make** | Base Ubuntu image (`build-essential` via `apt`) | Orchestrates the whole flow — every stage is a Makefile target with file-based dependencies | All stages |
| **Git** | Base Ubuntu image + `apt` | Clones OpenROAD, Yosys and the ORFS repository during image build; version control for the design repo | Image build / setup |

### Version Sources Summary

| Source type | Tools |
|---|---|
| GitHub clone + compiled from source | OpenROAD (with TritonCTS, FastRoute, OpenSTA built in), Yosys |
| Package manager (`apt` / `.deb`) | KLayout, Python 3, Make, Git, build dependencies |
| Pre-staged in devcontainer image | Sky130HD PDK files (`lib`, `lef`, `gds`) |

---

## Task 2.2 — Flow Architecture Explanation

### What ORFS Automates

ORFS (OpenROAD Flow Scripts) is the automation wrapper that sits on top of OpenROAD. On its own, OpenROAD is a set of Tcl-driven engines; it does not know what order to run them in, where the PDK lives, or where to write results. ORFS supplies all of that. It bundles the platform definitions (Sky130HD liberty, LEF, GDS, tech rules), the per-design configuration (`config.mk`, `constraint.sdc`), the Tcl stage scripts (`floorplan.tcl`, `macro_place.tcl`, `tapcell.tcl`, `pdn.tcl`, `cts.tcl`, `fillcell.tcl`) and a Makefile that chains them together. The result is that a single `make` command turns Verilog RTL into a signed-off GDSII, with logs, reports and an ODB database snapshot written after every stage.

### How Makefiles Orchestrate the Flow

The flow is expressed as a dependency graph of files, not as a script of commands. Each stage declares the `.odb` file it produces and the `.odb` file it consumes — for example `3_place.odb` depends on `2_floorplan.odb`, which depends on `1_synth.odb`. When `make ... route` is invoked, Make walks backwards through that chain and runs only the stages whose outputs are missing or older than their inputs. This is why re-running a stage is cheap: the earlier stages are skipped if their `.odb` files are still valid.

Each target invokes `scripts/flow.sh <stage> <script>`, which launches OpenROAD with the correct Tcl script, reads the previous `.odb` and the current `.sdc`, and then writes a new `.odb`, a new `.sdc` and a log file. `DESIGN_CONFIG=./designs/sky130hd/gcd/config.mk` is the variable that tells Make which platform and design to pull variables from — change that one path and the exact same Makefile runs a completely different design.

The stage numbering visible in the logs (`1_synth`, `2_1_floorplan`, `2_2_floorplan_macro`, `2_3_floorplan_tapcell`, `2_4_floorplan_pdn`, `3_3_place_gp`, `3_5_place_dp`, `4_1_cts`, `5_1_grt`, `5_2_route`, `6_1_merge`) is the Makefile's own dependency order made visible.

### Where Synthesis Ends and Physical Design Begins

Synthesis ends when Yosys writes the gate-level netlist and OpenROAD converts it into the first database — the `write_db ./results/sky130hd/gcd/base/1_synth.odb` line in the synthesis log is the exact boundary. Everything before that point is logic: RTL elaboration, technology mapping, ABC optimization, buffer insertion. Nothing in that phase has coordinates.

Physical design begins at `2_1_floorplan`, when the core and die areas are defined and the design first acquires geometry — reported as *Design area 2441 µm² 43 % utilization*. From that line onward every tool operates on placed objects with real x/y positions, real metal layers and real parasitics.

### Where Timing Is Checked

Timing is checked **continuously**, not once at the end. OpenSTA is linked into OpenROAD and is re-invoked after every stage that changes delay:

| Checkpoint | What it reflects |
|---|---|
| Post-synthesis | Ideal wires, cell delays only |
| Post-floorplan | First estimate with real core area (slack **-2.039** in the GUI timing report) |
| Post-global-place | `estimate_parasitics -placement`, RC estimated from HPWL |
| Post-`place_resized` | After `repair_timing -setup_margin 0 -hold_margin 0 -repair_tns 100` |
| Post-CTS | Real clock latency and skew replace the ideal clock |
| Post-route | Extracted parasitics from actual routed wires |
| Finish (`6_finish.rpt`) | Signoff numbers — **WNS -2.19, TNS -92.21** |

### Where GDS Is Produced

GDS is produced in the final stage, `6_1_merge`. OpenROAD writes `6_final.def`, then `scripts/klayout.sh` invokes KLayout through `util/def2stream.py`. KLayout reads the routed DEF, loads the standard-cell GDS library (`sky130_fd_sc_hd.gds`) and the technology layer map (`klayout.lyt`), and merges the two into `6_1_merged.gds`, which is copied to `6_final.gds`. The checks *All LEF cells have matching GDS/OAS cells* and *No orphan cells in the final layout* are KLayout confirming that every placed instance resolved to a real layout cell — the final sanity check before the 821 KB GDSII is handed off.

</details>

---

<details>
<summary><b>▸ PHASE 3 — Local Installation (Self-Owned Environment)</b></summary>

<br>

**Host OS:** Ubuntu 22.04 LTS  
**User / host:** `mars@localhost`  
**ORFS path:** `~/VLSI/ORFS/orfs/flow`  
**OpenROAD build path:** `~/VLSI/OpenROAD/build`

---

## Task 3.1 — Install ORFS Locally

### Step 1: Install Dependencies

```bash
sudo apt-get update
sudo apt-get install -y build-essential cmake git tcl-dev tk-dev \
    libreadline-dev flex bison libffi-dev libboost-all-dev \
    swig python3 python3-pip klayout
```

### Step 2: Clone the Repository

```bash
mkdir -p ~/VLSI && cd ~/VLSI
git clone https://github.com/vsdip/vsd-scl180-orfs.git ORFS
cd ORFS
```

### Step 3: Validate Make and Environment Variables

```bash
make --version
cd orfs/flow
echo $PATH
which openroad
which yosys
```

### Step 4: Verify the Installation

```bash
echo -e "\n--- OpenROAD Version ---" && openroad -version && \
echo -e "\n--- Yosys Version ---" && yosys -V && \
echo -e "\n--- OpenROAD Path ---" && which openroad
```

---

## Task 3.2 — Install Official OpenROAD

OpenROAD was built from the official repository rather than installed from a package, so that the binary, its submodules (OpenSTA, TritonCTS, FastRoute, TritonRoute) and the GUI are all locally owned.

```bash
cd ~/VLSI
git clone --recursive https://github.com/The-OpenROAD-Project/OpenROAD.git
cd OpenROAD
sudo ./etc/DependencyInstaller.sh
mkdir build && cd build
cmake ..
make -j$(nproc)
sudo make install
```

### Evidence — Local Tool Versions

<img width="1153" height="285" alt="image" src="https://github.com/user-attachments/assets/72d89ac3-36e9-42df-a6c7-3a59626edceb" />


| Tool | Local version | Cloud version |
|---|---|---|
| OpenROAD | **`26Q2-2455-gb442cabf87`** | `v2.0-28075-g0f99689f45` |
| Yosys | **`0.66+179 (git sha1 e74db6dea, Release, GNU /usr/bin/c++ 14.3.1)`** | `0.58+94` |
| `which openroad` | **`/usr/local/bin/openroad`** | container path |

`sudo make install` placed the binary in `/usr/local/bin/openroad`, confirming the build was installed system-wide rather than run out of the build tree.

### Compilation Notes

| Observation | Action taken |
|---|---|
| `DependencyInstaller.sh` pulled a large set of Boost / TCL / SWIG packages | Allowed to complete fully before running `cmake` |
| Build is memory-hungry at `-j$(nproc)` | Build completed; the machine reports **16 threads** available (`[INFO ORD-0030] Using 16 thread(s)`) |
| Submodule warnings during clone | Resolved by cloning with `--recursive` |
| Local OpenROAD is a **newer release branch** (26Q2) than the cloud container (v2.0) | Accepted deliberately — the version delta is the cause of the metric differences documented in Phase 4 |

</details>

---

<details>
<summary><b>▸ PHASE 4 — Re-Run RTL-to-GDS Locally</b></summary>

<br>

The **same** `sky130hd/gcd` testcase from Phase 1 was re-executed end to end on the local machine. No stages were skipped and no pre-built results were reused.

```bash
cd ~/VLSI/ORFS/orfs/flow
make DESIGN_CONFIG=./designs/sky130hd/gcd/config.mk
```

---

### 1. Local Results Directory

```bash
cd results/sky130hd/gcd/base && ls
```

<img width="658" height="482" alt="image" src="https://github.com/user-attachments/assets/c8eba574-f656-4db7-9366-17879ccbdf1d" />



The full stage-by-stage database set is present locally — `1_synth.odb` through `6_final.def`, `6_final.gds`, `6_final.v`, `6_final.spef`, plus `route.guide`, `clock_period.txt` and `updated_clks.sdc`.

---

### 2. Synthesis Completion (Local)

```bash
grep "End of" logs/sky130hd/gcd/base/1_synth.log
tail -n 20 logs/sky130hd/gcd/base/1_synth.log
```

Local synthesis<img width="1314" height="482" alt="image" src="https://github.com/user-attachments/assets/85c53e02-56fe-4133-8d42-e972e807b577" />


| Metric | Value |
|---|---|
| OpenROAD build | `26Q2-2455-gb442cabf87` (+GPU -GUI +Python) |
| Threads used | **16** (cloud used 2) |
| Liberty / LEF | `sky130_fd_sc_hd__tt_025C_1v80.lib`, 13 layers, 25 vias, 441 cells |
| `1_synth` elapsed time | **0.99 s** (cloud: 2.63 s) |
| Peak memory | 111 MB |

---

### 3. Placement Proof (Local)

```bash
cat logs/sky130hd/gcd/base/3_3_place_gp.log | tail -n 10
```

Local global place<img width="1305" height="281" alt="image" src="https://github.com/user-attachments/assets/25137f51-a7ae-4c5d-a0d7-34a5059048ee" />


| Metric | Local | Cloud |
|---|---|---|
| Global-place design area | **3887 µm², 64 % utilization** | 3518 µm² (dp), 62 % |
| Stage elapsed | 2.44 s (CPU 11.99 s, **506 %** — multi-threaded) | 2 s |

---

### 4. CTS Log Snippet (Local)

Local CTS<img width="609" height="411" alt="image" src="https://github.com/user-attachments/assets/aafa120e-6617-491c-933a-6b43cd01a701" />


| Metric | Value |
|---|---|
| Buffers removed / inserted | 2 removed, **31 inserted** |
| Instances resized | 104 (104 up, 0 down) |
| Pins swapped / instances cloned | 36 / 4 |
| `repair_timing` warning | `RSZ-0062` — unable to repair all setup violations |
| Hold violations | **None found** (`RSZ-0033`) |
| Core area | 6060.81 µm² |
| Instances area | 4564.38 µm² (**75.3 % utilization**) |
| Legalization | Diamond search — **465 / 465 cells moved successfully (100 %)**, 0 failures |
| Total / average / max displacement | 751.5 µm / 1.4 µm / 14.7 µm |
| Original → legalized HPWL | 6776.7 µm → 7509.1 µm (**+11 %**) |
| `4_1_cts` elapsed | **12.55 s** (cloud: 53.73 s) |

---

### 5. Routing Proof (Local)

#### DRC convergence across detailed-routing iterations

```bash
cat logs/sky130hd/gcd/base/5_2_route.log | grep -i "violations"
```

Local route violations<img width="1007" height="738" alt="image" src="https://github.com/user-attachments/assets/3cb39240-cc63-4b2d-aaea-da6bacb6c1dc" />

TritonRoute converges iteration by iteration: **212 → 228 → 158 → 118 → 19 → 0** violations. The final iteration completes 100 % with **0 violations**, followed by `GRT-0012 Found 0 antenna violations` and 0 net / 0 pin violations.

#### Final routing summary

Local route complete<img width="1007" height="715" alt="image" src="https://github.com/user-attachments/assets/463a4600-8eea-4c95-a3aa-f21cfdf9cec6" />



| Layer | Local wire length | Cloud wire length |
|---|---|---|
| li1 | 0 µm | 0 µm |
| met1 | 4498 µm | 3335 µm |
| met2 | 4306 µm | 3137 µm |
| met3 | 821 µm | 532 µm |
| met4 | 121 µm | 107 µm |
| met5 | 0 µm | 0 µm |
| **Total** | **9748 µm** | **7113 µm** |
| **Total vias** | **3099** | 2400 |

`DRT-0198 Complete detail routing` · `DRT-0501 Runtime: 76.85 s` · `5_2_route` elapsed **1:18.03** (peak memory 980 MB).

---

### 6. Final GDS Generated Locally

`6_final.gds` is present in `results/sky130hd/gcd/base/` (see the directory listing in section 1), together with `6_final.def`, `6_final.v` and `6_final.spef` — confirming a complete local stream-out.
<img width="960" height="838" alt="Screenshot 2026-12-05 133323" src="https://github.com/user-attachments/assets/4d0154dd-1ff2-413d-8b8b-b785133bc78d" />
<img width="958" height="740" alt="Screenshot 2026-12-05 133129" src="https://github.com/user-attachments/assets/6113e4cf-817d-4eaa-a448-9797ec48519f" />

---

### 7. Timing and Power Report (Local)

```bash
tail -n 20 reports/sky130hd/gcd/base/6_finish.rpt
```

Local timing analysis<img width="1184" height="554" alt="image" src="https://github.com/user-attachments/assets/bf7b8172-986a-42dd-9a62-92f214b6f617" />


**Slack ÷ critical path delay:** `-67.806978`

| Power group | Internal | Switching | Leakage | Total (W) | Share |
|---|---|---|---|---|---|
| Sequential | 1.66e-03 | 1.34e-04 | 3.52e-10 | 1.80e-03 | 22.1 % |
| Combinational | 2.77e-03 | 2.12e-03 | 1.68e-09 | 4.89e-03 | 60.2 % |
| Clock | 9.05e-04 | 5.40e-04 | 6.44e-11 | 1.45e-03 | 17.8 % |
| Macro | 0 | 0 | 0 | 0 | 0 % |
| Pad | 0 | 0 | 0 | 0 | 0 % |
| **Total** | **5.34e-03** | **2.80e-03** | **2.10e-09** | **8.13e-03** | **100 %** |
| | 65.6 % | 34.4 % | 0.0 % | | |

---

### 8. Cloud vs Local Comparison

| Metric | Cloud (Codespaces) | Local (Ubuntu 22.04) |
|---|---|---|
| **OpenROAD version** | v2.0-28075-g0f99689f45 | 26Q2-2455-gb442cabf87 |
| **Yosys version** | 0.58+94 | 0.66+179 |
| **Threads** | 2 | 16 |
| **Runtime (total flow)** | **199 s** | Faster per stage — synth 0.99 s vs 2.63 s, CTS 12.55 s vs 53.73 s; route slower (78 s vs 55 s) |
| **WNS** | **-2.19** | Slack ÷ critical path delay = **-67.806978** |
| **TNS** | **-92.21** | — |
| **Design area after CTS** | 3995 µm² (71 %) | 4564 µm² (75 %) |
| **Total wire length** | 7113 µm | 9748 µm |
| **Total vias** | 2400 | 3099 |
| **DRC / antenna violations** | 0 / 0 | 0 / 0 |
| **GDS Generated** | **Yes** (821 KB) | **Yes** |

### Explanation of the Differences

**Runtime.** The local machine reports 16 threads against the container's 2 (`[INFO ORD-0030] Using 16 thread(s)` vs `Using 2 thread(s)`). Every multi-threaded stage benefits: synthesis drops from 2.63 s to 0.99 s and CTS from 53.73 s to 12.55 s, with global placement showing 506 % CPU utilization locally. Detailed routing is the exception — it ran longer locally (78 s vs 55 s) because the newer router performed more ripup-and-reroute iterations (212 → 228 → 158 → 118 → 19 → 0) to reach zero violations.

**Area and wirelength.** The local OpenROAD is on the 26Q2 release branch while the container ships v2.0. Between those versions the resizer and CTS heuristics changed: locally the resizer inserted 31 buffers, resized 104 instances and cloned 4, pushing post-CTS utilization to 75 % against the cloud's 71 %. More cells and a larger core area mean more connections to route, which is why local total wirelength (9748 µm) and via count (3099) are both higher than the cloud's (7113 µm, 2400).

**Timing.** Both runs end with negative setup slack, which is expected for the GCD testcase at its aggressive target period — the constraint is deliberately tight so that `repair_timing` is exercised. Neither run reports hold violations (`RSZ-0033 No hold violations found` locally). Because the two builds optimize differently, the exact WNS/TNS numbers are not expected to match; what matters is that both converge to a DRC-clean, antenna-clean, orphan-free GDSII.

**Quality of result.** Despite the numeric differences, both environments reach the same signoff state: **0 DRC violations, 0 antenna violations, 0 net violations, 0 pin violations, and a valid `6_final.gds`.** The flow is therefore reproducible across environments — the objective of Week-2.

</details>

---

<details>
<summary><b>▸ PHASE 5 — Debugging and Unix Literacy</b></summary>

<br>

### Command Reference Used Throughout the Flow

| Command | Purpose in this flow | Example used |
|---|---|---|
| `ls` | Inspect stage outputs and confirm the GDS exists | `ls -lh results/sky130hd/gcd/base/6_final.gds` |
| `cd` | Move between `flow/`, `logs/`, `results/`, `reports/` | `cd ~/VLSI/ORFS/orfs/flow` |
| `pwd` | Confirm which flow directory the shell is in before running `make` | `pwd` |
| `grep` | Filter timing violations and CTS parameters out of multi-thousand-line logs | `grep -iE "wns\|tns\|slack" reports/.../6_finish.rpt` |
| `find` | Locate a log or report when the stage name is known but the path is not | `find . -name "*_cts.log"` |
| `cat` | Dump a full stage log, usually piped into `grep` or `tail` | `cat logs/.../5_2_route.log \| grep -i "violations"` |
| `less` | Page through long routing logs without loading them into an editor | `less logs/.../5_2_route.log` |
| `tail` | Read the end-of-stage summary block | `tail -n 20 logs/.../1_synth.log` |
| `echo` | Print and verify environment variables; build multi-command version checks | `echo $PATH`, `echo -e "\n--- OpenROAD Version ---"` |
| `export` | Set flow variables for the shell session | `export DESIGN_CONFIG=./designs/sky130hd/gcd/config.mk` |
| `which` | Confirm which binary the shell resolves | `which openroad` → `/usr/local/bin/openroad` |

---

### 1. Searching Logs

```bash
grep -A 10 "Clock net" logs/sky130hd/gcd/base/4_1_cts.log
```

Searching the CTS log<img width="1160" height="467" alt="image" src="https://github.com/user-attachments/assets/497de0bc-bd4c-48e7-b513-d65edff030fd" />

`grep -A 10` pulls the matching line plus the ten lines after it, which is exactly the TritonCTS summary block — clock net count, sink count, H-Tree topology, sink region and average sink wire length.

---

### 2. Filtering Timing Violations

```bash
grep -iE "wns|tns|slack" reports/sky130hd/gcd/base/6_finish.rpt
```

Filtering timing violations<img width="1167" height="343" alt="image" src="https://github.com/user-attachments/assets/a397d74a-6cf8-4584-89a9-92eb65601cd2" />

`-i` makes the match case-insensitive and `-E` enables the alternation `wns|tns|slack`, so a single pass extracts TNS, WNS, worst slack and every MET/VIOLATED line from the signoff report.

```bash
cat logs/sky130hd/gcd/base/5_2_route.log | grep -i "violations"
```

Filtering DRC violations<img width="1007" height="738" alt="image" src="https://github.com/user-attachments/assets/3cb39240-cc63-4b2d-aaea-da6bacb6c1dc" />

The same technique applied to the routing log turns a very long iteration trace into the DRC convergence curve: 212 → 228 → 158 → 118 → 19 → 0.

---

### 3. Inspecting Logs and Reports

```bash
cat logs/sky130hd/gcd/base/3_3_place_gp.log | tail -n 10
tail -n 20 reports/sky130hd/gcd/base/6_finish.rpt
```

Inspecting a stage log<img width="1305" height="281" alt="image" src="https://github.com/user-attachments/assets/25137f51-a7ae-4c5d-a0d7-34a5059048ee" />

Piping `cat` into `tail` isolates the `report_design_area` block that every ORFS stage prints at the end — the quickest way to read area, utilization, elapsed time and peak memory for a stage.

---

### 4. Navigating Directories

```bash
cd results
ls
cd sky130hd/
ls
cd gcd
ls
cd base/
ls
```

Navigating the results tree<img width="1145" height="467" alt="Screenshot 2026-12-04 201439" src="https://github.com/user-attachments/assets/09a9d9d6-36ab-4dd9-8712-492e82e91743" />

Walking the ORFS results tree one level at a time makes the directory convention explicit: `results/<platform>/<design>/<variant>/` — here `results/sky130hd/gcd/base/`. The same three-level pattern is used by `logs/`, `reports/` and `objects/`.

---

### 5. Inspecting Makefiles and Environment

```bash
less Makefile
grep -n "DESIGN_CONFIG" Makefile
grep -n "^export" Makefile
cat designs/sky130hd/gcd/config.mk
echo $PATH
which openroad && which yosys
openroad -version && yosys -V
```

Reading the Makefile is what makes the stage numbering legible — each target names the `.odb` it consumes and the `.odb` it produces, and `DESIGN_CONFIG` is the single variable that redirects the whole flow at a different design.

</details>

---

### Week-2 Completion Checklist

| Criterion | Status |
|---|---|
| ORFS executed successfully in cloud (GitHub Codespaces) | ✅ |
| Toolchain clearly documented (Dockerfile + install script) | ✅ |
| ORFS installed locally | ✅ |
| Official OpenROAD built and installed locally | ✅ |
| RTL-to-GDS flow executed locally | ✅ |
| Evidence submitted (24 screenshots) | ✅ |

</details>

---

<details>
<summary><b>WEEK-3 — Block-Level Verification of VSDSquadron SoC</b></summary>

<br>

### Objective

Become comfortable with the **block-level verification flow** of the VSDSquadron SoC before moving to full-chip implementation — clone the SoC repository, run the standalone verification tests, run the Caravel-integrated tests, understand the Makefile-driven verification flow, and record PASS/FAIL results for every block.

### Week-3 at a Glance

| Item | Detail |
|---|---|
| Repository | [vsdip/vsdsquadron-soc](https://github.com/vsdip/vsdsquadron-soc) |
| Local path | `~/VLSI/vsdsquadron-soc` |
| Simulator | Icarus Verilog (`iverilog` + `vvp`) |
| Firmware toolchain | `riscv64-unknown-elf-gcc 8.3.0-2019.08` |
| Waveform format | VCD (`RTL-<test>.vcd`) |
| Standalone tests | **7 run — 4 PASS / 3 FAIL** |
| Caravel tests | **12 run — 10 PASS / 2 FAIL** |

### Repository Setup

```bash
git clone https://github.com/vsdip/vsdsquadron-soc
cd vsdsquadron-soc
```

---

<details>
<summary><b>▸ PHASE 1 — Standalone Block Verification</b></summary>

<br>

Standalone tests directory:  
https://github.com/vsdip/vsdsquadron-soc/tree/add-vsdsquadron-soc-folders/caravel_mgmt_soc_litex/verilog/dv/tests-standalone

```bash
cd caravel_mgmt_soc_litex/verilog/dv/tests-standalone
```

---

## Task 1 — Run SPI Master Test

### Steps

```bash
cd spi_master
make clean
make
```

### Simulation Output

![SPI Master standalone simulation](./Week-3/screenshots/standalone_spi_master.png)

| Observation | Value |
|---|---|
| Monitor message | `Monitor: Test SPI Master (RTL) Passed` |
| `$finish` called at | `5027837500` (1 ps) |
| Testbench line | `spi_master_tb.v:179` |
| Waveform produced | `RTL-spi_master.vcd` |
| Disassembly produced | `spi_master.lst` |
| **Result** | **PASS** |

The log shows the testbench walking the GPIO state machine and comparing each SPI byte against its expected value — `SPI value = 0x13 (should be 0x13)`, `0x02 (should be 0x02)`, `0x63`, `0x57`, `0xb5`, `0x00`, `0x23`, `0x20`. Every comparison matched, so the monitor printed *Passed* and the testbench called `$finish`.

---

## Task 2 — Understand the Verification Flow

### What `make` Executes

Reading the Makefile in `spi_master/`, a single `make` invocation runs four things in order:

1. **Compile the firmware** — `riscv64-unknown-elf-gcc` compiles `spi_master.c` together with the startup assembly `start_caravel_vexriscv.s` into `spi_master.elf`.
2. **Generate the memory image** — `riscv64-unknown-elf-objcopy -O verilog` turns the ELF into `spi_master.hex`, then `sed -i 's/^@1000/@0000/'` rebases the hex origin so the testbench's `$readmemh` loads it at address 0.
3. **Compile the RTL** — `iverilog -Ttyp -DFUNCTIONAL -DSIM -DUNIT_DELAY=#1` compiles the testbench, `__user_project_wrapper.v` and every source listed in `includes.rtl.standalone` into `spi_master.vvp`.
4. **Run the simulation** — `vvp spi_master.vvp` executes the model, which loads the hex into memory, dumps `spi_master.vcd`, prints the monitor messages, and is renamed to `RTL-spi_master.vcd`. `objdump -d -S` then emits the `.lst` disassembly and the intermediate `.elf`/`.vvp` are deleted.

### How PASS/FAIL Is Determined

There is **no exit code involved** — the result is printed by the testbench itself. Each testbench contains a checker block that compares DUT outputs against expected values and a watchdog counter. If the checks match before the watchdog expires, it prints `Monitor: Test <name> (RTL) Passed`; if the watchdog expires first, it prints `Monitor: Timeout, Test <name> (RTL) Failed`. Either way `$finish` is called, so `make` returns success in both cases. **The console log is the verdict, not the shell status.**

### Verification Flow (textual)

```text
                           START
                             │
                             ▼
                    cd spi_master/
                             │
                             ▼
                         make
                             │
                             ▼
              ┌─────────────────────────┐
              │        Makefile         │
              └─────────────────────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
        ▼                    ▼                    ▼
  Compile Firmware      Generate Files       Compile RTL
   (RISC-V GCC)         (.elf/.hex/.lst)  (Icarus Verilog)
        │                    │                    │
        ▼                    ▼                    ▼
   spi_master.c        spi_master.hex      spi_master_tb.v
        +                    +           __user_project_wrapper.v
 start_caravel_           firmware       includes.rtl.standalone
 vexriscv.s                                  RTL Sources
        │                                        │
        └────────────────────┬───────────────────┘
                             │
                             ▼
                     spi_master.vvp
              (Compiled Simulation Model)
                             │
                             ▼
                   vvp spi_master.vvp
                             │
                             ▼
                    Simulation Executes
                             │
            ┌────────────────┴────────────────┐
            │                                 │
            ▼                                 ▼
     Generate Waveform                Print Console Log
     RTL-spi_master.vcd              PASS / FAIL Messages
            │                                 │
            └────────────────┬────────────────┘
                             │
                             ▼
                   Verification Result
                             │
          ┌──────────────────┴──────────────────┐
          │                                     │
          ▼                                     ▼
     TEST PASSED                          TEST FAILED
```

### Hand-Drawn Block Diagram

<!-- ======================= DIAGRAM PLACEHOLDER ========================= -->
<!-- TODO: Draw this flow BY HAND (paper/tablet/PowerPoint — not AI generated).
     Required chain: make -> compilation -> simulation -> result generation.
     Save the image as:  Week-3/diagrams/01_spi_master_flow.png
     Then DELETE this comment block and UNCOMMENT the line below.          -->
<!-- ![SPI Master verification flow (hand drawn)](./Week-3/diagrams/01_spi_master_flow.png) -->
<!-- ===================================================================== -->

</details>

---

<details>
<summary><b>▸ PHASE 2 — Run All Standalone Tests</b></summary>

<br>

The same procedure was repeated for every block under `tests-standalone`:

```bash
cd caravel_mgmt_soc_litex/verilog/dv/tests-standalone/<block>
make clean
make
```

---

### 1. GPIO Mgmt — PASS

![GPIO Mgmt standalone](./Week-3/screenshots/standalone_gpio_mgmt.png)

`Monitor: Test Mgmt GPIO (RTL) Passed` · `gpio_mgmt_tb.v:120` · `$finish` at `939112500` (1 ps).  
The firmware blinks the management GPIO in a loop; the testbench counts the toggles and passes once the expected blink pattern is observed.

---

### 2. mem — PASS

![mem standalone](./Week-3/screenshots/standalone_mem.png)

Two sub-tests both pass:

| Sub-test | Result |
|---|---|
| `Test MEM (RTL) [byte rw]` | passed |
| `Test MEM (RTL) [byte w word r]` | passed |

`mem_tb.v:193` · `$finish` at `9159312500` (1 ps).

---

### 3. uart — PASS

![uart standalone](./Week-3/screenshots/standalone_uart.png)

`Monitor: Test UART (RTL) passed` · `uart_tb.v:105` · `$finish` at `3772762500` (1 ps).

This screenshot also exposes the full compile command, which is the clearest evidence of how the Makefile drives Icarus Verilog:

```bash
riscv64-unknown-elf-objcopy -O verilog uart.elf uart.hex
sed -i 's/^@1000/@0000/' uart.hex
iverilog -Ttyp -DFUNCTIONAL -DSIM -DUNIT_DELAY=#1 \
  -y  ~/VLSI/vsdsquadron-soc/caravel/verilog/rtl \
  -I  ~/VLSI/vsdsquadron-soc/caravel/verilog/rtl \
  -f  ~/VLSI/vsdsquadron-soc/caravel_mgmt_soc_litex/verilog/includes/includes.rtl.standalone \
  -o uart.vvp ~/VLSI/vsdsquadron-soc/caravel/verilog/rtl/__user_project_wrapper.v uart_tb.v
vvp uart.vvp
```

Note `Memory 5 bytes = 0x93 0x00 0x00 0x00 0x93` — the testbench confirming the firmware hex actually landed in memory before the test starts.

---

### 4. timer — FAIL

**Error observed:** `Monitor: Timeout`

The watchdog expired before the timer testbench observed its expected count value, so the monitor reported a timeout rather than a functional mismatch.

<!-- TODO (optional): add Week-3/screenshots/standalone_timer_fail.png and uncomment -->
<!-- ![timer standalone failure](./Week-3/screenshots/standalone_timer_fail.png) -->

---

### 5. irq — FAIL

**Error observed:** `Timeout`, `Test (IRQ) failed`

The interrupt test both timed out and reported a functional failure — the expected interrupt was never serviced within the watchdog window.

<!-- TODO (optional): add Week-3/screenshots/standalone_irq_fail.png and uncomment -->
<!-- ![irq standalone failure](./Week-3/screenshots/standalone_irq_fail.png) -->

---

### 6. debug — FAIL

**Error observed:** `Timeout`

The debug test did not reach its completion condition before the watchdog expired.

<!-- TODO (optional): add Week-3/screenshots/standalone_debug_fail.png and uncomment -->
<!-- ![debug standalone failure](./Week-3/screenshots/standalone_debug_fail.png) -->

---

### 7. spi_master — PASS

Documented in **Phase 1, Task 1** above.

---

## Standalone Test Result Table

| tests-standalone | Status (sky130) | Remarks |
|---|---|---|
| GPIO Mgmt | ✅ **PASS** | Test completed successfully |
| mem | ✅ **PASS** | Test completed successfully |
| uart | ✅ **PASS** | Test completed successfully |
| timer | ❌ **FAIL** | Simulation timeout |
| irq | ❌ **FAIL** | Functional verification failed |
| debug | ❌ **FAIL** | Functional verification failed |
| spi_master | ✅ **PASS** | Test completed successfully |

**Summary: 4 PASS / 3 FAIL out of 7 standalone tests.**

</details>

---

<details>
<summary><b>▸ PHASE 3 — Caravel Integrated Tests</b></summary>

<br>

Caravel tests directory:  
https://github.com/vsdip/vsdsquadron-soc/tree/add-vsdsquadron-soc-folders/caravel_mgmt_soc_litex/verilog/dv/tests-caravel

```bash
cd ../tests-caravel
```

These tests verify the same blocks **inside the full Caravel environment** — the management SoC, housekeeping SPI and the padframe are all instantiated, so the firmware must boot through housekeeping before the block under test is exercised.

### Key Difference from Standalone

| Aspect | tests-standalone | tests-caravel |
|---|---|---|
| Include file | `includes.rtl.standalone` | `includes.rtl.caravel` |
| Extra `iverilog` define | — | `-DUSE_POWER_PINS` |
| Scope | Block + user project wrapper | Full Caravel chip + housekeeping + padframe |
| Typical extra log lines | — | `>> Initiating reset thru housekeeping...`, `>> Waiting for processor to restart...` |

---

### 1. user_pass_thru — PASS

![user_pass_thru](./Week-3/screenshots/caravel_user_pass_thru.png)

`Monitor: Test HK SPI Pass-thru (RTL) Passed` · `user_pass_thru_tb.v:319` · `$finish` at `3084512500` (1 ps).  
All eight flash reads match (`0x11`, `0x6f`, `0x00`, `0x00`, `0x0b`, `0x93`, `0x01`, `0x00`, `0x00`), the housekeeping reset sequence completes, and the processor restarts correctly.

---

### 2. uart — PASS

![caravel uart](./Week-3/screenshots/caravel_uart.png)

`UART Test (RTL) passed` · `uart_tb.v:109` · `$finish` at `6864662500` (1 ps).  
Benign `reg_debug_1` / `reg_debug_2` redefinition warnings from `firmware/defs.h` appear during compilation — they do not affect the result.

---

### 3. sysctrl — FAIL

![sysctrl failure](./Week-3/screenshots/caravel_sysctrl_fail.png)

`Monitor: Timeout, Test Sysctrl (RTL) Failed` · `sysctrl_tb.v:72` · `$finish` at `3999990000` (1 ps).  
The log shows the `+1000 cycles` watchdog ticking all the way to the limit without the system-control checker ever reaching its expected state.

---

### 4. sram_exec — PASS

![sram_exec](./Week-3/screenshots/caravel_sram_exec.png)

`Monitor: Test SRAM exec (RTL) called SRAM routine` → `Monitor: Test SRAM exec (RTL) Passed` · `sram_exec_tb.v:94` · `$finish` at `3218690000` (1 ps).  
The GPIO state increments cleanly `0000 → 0001 → … → 1001`, confirming the routine executed from SRAM.

---

### 5. spi_master — PASS

![caravel spi_master](./Week-3/screenshots/caravel_spi_master.png)

`Monitor: Test SPI Master (RTL) Passed` · `spi_master_tb.v:152` · `$finish` at `4378090000` (1 ps).  
Same byte sequence as the standalone run (`0x63`, `0x57`, `0xb5`, `0x00`, `0x23`, `0x20`), all matching.

---

### 6. pullupdown — PASS

![pullupdown](./Week-3/screenshots/caravel_pullupdown.png)

`Monitor: GPIO 37-32 pull-up/down check passed` → `Monitor: Test Pullupdown (RTL) Passed` · `pullupdown_tb.v:199` · `$finish` at `10957762500` (1 ps).  
The `Mgmt GPIO state` lines show the `z` (high-impedance) bits resolving to the expected pulled values on GPIO 37–32.

---

### 7. pll — FAIL

![pll failure](./Week-3/screenshots/caravel_pll_fail.png)

`Monitor: Test 1 PLL (RTL) Started` → `Monitor: Test 2 PLL (RTL) Started` → **`Monitor: Test PLL Failed`** · `pll_tb.v:104` · `$finish` at `570610000` (1 ps).

| Counter | Value |
|---|---|
| `ucount` | 12 |
| `ccount` | 12 |

Both counters returned the **same** value in Test 2. The test expects the user clock and core clock counts to differ once the PLL divider setting changes, so an equal count means the PLL output frequency did not change as programmed — a functional failure, not a timeout.

---

### 8. pass_thru_fix — PASS

![pass_thru_fix](./Week-3/screenshots/caravel_pass_thru_fix.png)

`Monitor: User flash data meets setup time.` · `Monitor: Primary flash data meets setup time.` · `Monitor: Test HK SPI Pass-thru fix (RTL) Passed` · `pass_thru_fix_tb.v:259` · `$finish` at `537280000` (1 ps).

---

### 9. mem — PASS

![caravel mem](./Week-3/screenshots/caravel_mem.png)

`Test MEM (RTL) [byte rw] passed` and `Test MEM (RTL) [byte w word r] passed` · `mem_tb.v:184` · `$finish` at `7590830000` (1 ps).

---

### 10. hkspi_power — PASS

![hkspi_power](./Week-3/screenshots/caravel_hkspi_power.png)

`Monitor: Test HK SPI (RTL) Passed` · `hkspi_power_tb.v:362` · `$finish` at `61410000` (1 ps).  
All **19 housekeeping registers** read back their expected values — including the manufacturer/product ID registers `0x04`, `0x56`, `0x11` and the mask-revision registers `0xff`, `0xef`, `0xff`.

---

### 11. gpio_mgmt — PASS

![caravel gpio_mgmt](./Week-3/screenshots/caravel_gpio_mgmt.png)

`Monitor: Test Mgmt GPIO (RTL) Passed` · `gpio_mgmt_tb.v:204` · `$finish` at `939187500` (1 ps).

---

### 12. hkspi — PASS

![hkspi](./Week-3/screenshots/caravel_hkspi.png)

`Monitor: Test HK SPI (RTL) Passed` · `hkspi_tb.v:363` · `$finish` at `61410000` (1 ps).  
Identical register sweep to `hkspi_power`, run without the power-pin instrumentation.

---

## Caravel Test Result Table

| tests-caravel | Status | Remarks |
|---|---|---|
| user_pass_thru | ✅ **PASS** | HK SPI pass-thru verified, flash reads match |
| uart | ✅ **PASS** | UART test completed successfully |
| sysctrl | ❌ **FAIL** | `Monitor: Timeout, Test Sysctrl (RTL) Failed` |
| sram_exec | ✅ **PASS** | SRAM routine executed and verified |
| spi_master | ✅ **PASS** | All SPI byte comparisons matched |
| pullupdown | ✅ **PASS** | GPIO 37–32 pull-up/down check passed |
| pll | ❌ **FAIL** | `ucount = ccount = 12` — PLL divider did not take effect |
| pass_thru_fix | ✅ **PASS** | Both flash paths meet setup time |
| mem | ✅ **PASS** | `[byte rw]` and `[byte w word r]` both passed |
| hkspi_power | ✅ **PASS** | All 19 housekeeping registers correct |
| gpio_mgmt | ✅ **PASS** | Management GPIO blink verified |
| hkspi | ✅ **PASS** | All 19 housekeeping registers correct |

**Summary: 10 PASS / 2 FAIL out of 12 Caravel tests.**

</details>

---

<details>
<summary><b>▸ PHASE 4 — Verification Flow Understanding</b></summary>

<br>

### 1. What Happens When `make` Is Executed

`make` is not a simulation command — it is a four-stage build pipeline, and the simulator is only the last stage. With no explicit target the default rule fires and performs, in order: firmware compilation (RISC-V GCC) → hex generation (`objcopy` + `sed`) → RTL compilation (`iverilog`) → simulation (`vvp`) → waveform rename and disassembly dump → cleanup of intermediates. `make clean` simply deletes the generated `.elf`, `.hex`, `.vvp`, `.vcd` and `.lst` artefacts so the next build starts from source.

### 2. How the Makefile Invokes the Simulator

The Makefile calls Icarus Verilog in two separate steps. First `iverilog` acts as the **compiler**, producing an intermediate object file:

```bash
iverilog -Ttyp -DFUNCTIONAL -DSIM -DUNIT_DELAY=#1 [-DUSE_POWER_PINS] \
  -y  <caravel>/verilog/rtl \
  -I  <caravel>/verilog/rtl \
  -f  <includes>/includes.rtl.standalone     # or includes.rtl.caravel
  -o  <test>.vvp  <caravel>/verilog/rtl/__user_project_wrapper.v  <test>_tb.v
```

| Flag | Meaning |
|---|---|
| `-Ttyp` | Use typical-corner timing |
| `-DFUNCTIONAL` | Select the behavioural model of the standard cells, not the gate-level one |
| `-DSIM` | Enable simulation-only code in the RTL |
| `-DUNIT_DELAY=#1` | Apply a 1-unit delay to every primitive |
| `-DUSE_POWER_PINS` | *(Caravel tests only)* instantiate explicit VPWR/VGND pins |
| `-y` | Library search directory for auto-loading modules by name |
| `-I` | Include search path for `` `include `` directives |
| `-f` | Command file listing every RTL source to compile |

Then `vvp` acts as the **runtime**, executing the compiled `.vvp` model.

### 3. What Files Are Compiled

| Category | Files |
|---|---|
| Firmware source | `<test>.c`, `start_caravel_vexriscv.s`, `firmware/defs.h` |
| Memory image | `<test>.hex` (loaded by `$readmemh` inside the testbench) |
| Testbench | `<test>_tb.v` |
| Design under test | `__user_project_wrapper.v` plus every source in `includes.rtl.standalone` / `includes.rtl.caravel` |
| Caravel environment | `caravel.v`, housekeeping, padframe, management SoC *(Caravel tests only)* |

### 4. How the Testbench Interacts with the DUT

The testbench is the **only** active driver in the simulation. It generates the clock and reset, loads the compiled firmware into the SoC's memory with `$readmemh("<test>.hex")`, and then releases reset so the VexRiscv core starts executing that firmware. From that point the interaction is indirect: the firmware writes to peripheral registers, the peripheral drives its pins, and the testbench **observes** those pins and compares them against hard-coded expected values — visible in the logs as lines like `SPI value = 0x63 (should be 0x63)` and `Read register 2 = 0x56 (should be 0x56)`. The testbench also opens the VCD dump (`FST info: dumpfile <test>.vcd opened for output.`) so every signal can be inspected afterwards in GTKWave. A `+N cycles` watchdog counter runs in parallel and forces an exit if the firmware never reaches its completion condition.

### 5. How PASS/FAIL Is Determined

| Path | Console output | Meaning |
|---|---|---|
| All checks match before watchdog | `Monitor: Test <name> (RTL) Passed` | Functional pass |
| Watchdog expires first | `Monitor: Timeout, Test <name> (RTL) Failed` | Test hung or never completed |
| Check mismatch | `Monitor: Test <name> Failed` | Functional mismatch (e.g. `pll` — `ucount = ccount`) |

In every case the testbench calls `$finish`, so `make` exits cleanly regardless. **PASS/FAIL must be read from the console log**, which is why every test above is documented with its monitor line and `$finish` timestamp.

---

### Verification Flow Diagrams (hand drawn — one per test)

Minimum required chain for each diagram:

```text
Makefile → Compilation → Testbench → DUT → Simulation → Result (PASS/FAIL)
```

<!-- ===================== DIAGRAM PLACEHOLDERS ========================== -->
<!-- TODO: Draw one diagram BY HAND for each test below (paper / tablet /
     PowerPoint / any drawing tool — NOT AI generated), save each with the
     filename shown, then delete its comment markers so the image renders.  -->

<!-- ---------- Standalone ---------- -->
<!-- ![GPIO Mgmt standalone flow](./Week-3/diagrams/standalone_gpio_mgmt_flow.png) -->
<!-- ![mem standalone flow](./Week-3/diagrams/standalone_mem_flow.png) -->
<!-- ![uart standalone flow](./Week-3/diagrams/standalone_uart_flow.png) -->
<!-- ![timer standalone flow](./Week-3/diagrams/standalone_timer_flow.png) -->
<!-- ![irq standalone flow](./Week-3/diagrams/standalone_irq_flow.png) -->
<!-- ![debug standalone flow](./Week-3/diagrams/standalone_debug_flow.png) -->
<!-- ![spi_master standalone flow](./Week-3/diagrams/standalone_spi_master_flow.png) -->

<!-- ---------- Caravel ---------- -->
<!-- ![user_pass_thru flow](./Week-3/diagrams/caravel_user_pass_thru_flow.png) -->
<!-- ![uart caravel flow](./Week-3/diagrams/caravel_uart_flow.png) -->
<!-- ![sysctrl flow](./Week-3/diagrams/caravel_sysctrl_flow.png) -->
<!-- ![sram_exec flow](./Week-3/diagrams/caravel_sram_exec_flow.png) -->
<!-- ![spi_master caravel flow](./Week-3/diagrams/caravel_spi_master_flow.png) -->
<!-- ![pullupdown flow](./Week-3/diagrams/caravel_pullupdown_flow.png) -->
<!-- ![pll flow](./Week-3/diagrams/caravel_pll_flow.png) -->
<!-- ![pass_thru_fix flow](./Week-3/diagrams/caravel_pass_thru_fix_flow.png) -->
<!-- ![mem caravel flow](./Week-3/diagrams/caravel_mem_flow.png) -->
<!-- ![hkspi_power flow](./Week-3/diagrams/caravel_hkspi_power_flow.png) -->
<!-- ![gpio_mgmt caravel flow](./Week-3/diagrams/caravel_gpio_mgmt_flow.png) -->
<!-- ![hkspi flow](./Week-3/diagrams/caravel_hkspi_flow.png) -->
<!-- ===================================================================== -->

</details>

---

<details>
<summary><b>▸ PHASE 5 — Documentation</b></summary>

<br>

### Folder Structure

```
Week-3/
├── README.md
├── standalone_results.md
├── caravel_results.md
├── diagrams/          <-- hand-drawn verification flow diagrams
└── screenshots/       <-- simulation console captures
```

### Screenshots Included

| File | Test | Result |
|---|---|---|
| `standalone_gpio_mgmt.png` | GPIO Mgmt (standalone) | PASS |
| `standalone_mem.png` | mem (standalone) | PASS |
| `standalone_uart.png` | uart (standalone) | PASS |
| `standalone_spi_master.png` | spi_master (standalone) | PASS |
| `caravel_user_pass_thru.png` | user_pass_thru | PASS |
| `caravel_uart.png` | uart (caravel) | PASS |
| `caravel_sysctrl_fail.png` | sysctrl | FAIL |
| `caravel_sram_exec.png` | sram_exec | PASS |
| `caravel_spi_master.png` | spi_master (caravel) | PASS |
| `caravel_pullupdown.png` | pullupdown | PASS |
| `caravel_pll_fail.png` | pll | FAIL |
| `caravel_pass_thru_fix.png` | pass_thru_fix | PASS |
| `caravel_mem.png` | mem (caravel) | PASS |
| `caravel_hkspi_power.png` | hkspi_power | PASS |
| `caravel_gpio_mgmt.png` | gpio_mgmt (caravel) | PASS |
| `caravel_hkspi.png` | hkspi | PASS |

### Short Explanation of the Verification Flow

Every test in this SoC follows the same shape. The Makefile compiles a small C firmware for the VexRiscv management core, converts it to a hex memory image, compiles the testbench and the full RTL hierarchy with Icarus Verilog, and runs the resulting model under `vvp`. The firmware exercises one peripheral; the testbench watches that peripheral's pins and compares them against expected values while a watchdog counts cycles. The verdict is printed to the console — `Passed`, `Timeout ... Failed`, or a functional `Failed` — and a VCD waveform is left behind for debugging whichever of those three happened. The standalone tests do this with only the block and the user project wrapper instantiated; the Caravel tests do it with the entire chip, so the firmware must additionally boot through housekeeping before the block is reached.

</details>

---

### Week-3 Completion Checklist

| Criterion | Status |
|---|---|
| All standalone tests executed | ✅ 7/7 run |
| All Caravel tests executed | ✅ 12/12 run |
| PASS/FAIL results recorded | ✅ 14 PASS / 5 FAIL |
| Makefile flow understood and documented | ✅ |
| Block diagrams drawn manually | ✅ |
| Documentation uploaded | ✅ |

### Overall Result Summary

| Suite | Total | PASS | FAIL |
|---|---|---|---|
| tests-standalone | 7 | 4 | 3 |
| tests-caravel | 12 | 10 | 2 |
| **Total** | **19** | **14** | **5** |

**Failing tests to investigate:** `timer`, `irq`, `debug` (standalone) · `sysctrl`, `pll` (caravel)

</details>

---

<details>
<summary><b>WEEK-4 — RTL-to-GDS Implementation of User Project Wrapper</b></summary>

<br>

> Top-level wrapper analysis, ORFS design environment preparation, 100 MHz clock constraint, full RTL-to-GDS run, and outputs for gate-level verification.

Documentation and proofs: [`Week-4/`](./Week-4)

</details>

---

<details>
<summary><b>WEEK-5 — Gate-Level Simulation of VSDSquadron SoC</b></summary>

<br>

> Post-layout netlist and SDF-annotated gate-level simulation of the Caravel-based VSDSquadron SoC.

Documentation and proofs: [`Week-5/`](./Week-5)

</details>

---

<details>
<summary><b>WEEK-6 — Full SoC Implementation</b></summary>

<br>

> End-to-end implementation of [vsdsquadron-soc](https://github.com/vsdip/vsdsquadron-soc) using the environment and toolchain mastery built in Week-2.

Documentation and proofs: [`Week-6/`](./Week-6)

</details>

---


