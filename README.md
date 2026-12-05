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

<img width="1145" height="467" alt="image" src="https://github.com/user-attachments/assets/292d47e3-8b80-4e3d-94f3-551928471de2" />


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

> Standalone block verification, full standalone test suite, Caravel integrated tests, and verification-flow documentation.

Documentation and proofs: [`Week-3/`](./Week-3)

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

## Repository Structure

```
VSDSQUADRON_RTL2GDS/
├── README.md
├── Week-1/
├── Week-2/
│   ├── README.md
│   └── images/
│       ├── 01_codespaces_tool_versions.png
│       ├── 02_cloud_synthesis.png
│       ├── ...
│       └── 24_local_finish_power.png
├── Week-3/
├── Week-4/
├── Week-5/
└── Week-6/
```

## References

- ORFS testcase repository — https://github.com/vsdip/vsd-scl180-orfs
- Official OpenROAD — https://github.com/The-OpenROAD-Project/OpenROAD
- OpenROAD Flow Scripts — https://github.com/The-OpenROAD-Project/OpenROAD-flow-scripts
- Target SoC — https://github.com/vsdip/vsdsquadron-soc
