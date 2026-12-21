<div align="center">

# 🧪 Masked Head96 Pipetting for Hamilton Venus

**Hybrid pipetting on the Hamilton Microlab STAR: eight independent channels handle individual wells, the 96 head performs one masked transfer.**

![Platform](https://img.shields.io/badge/platform-Hamilton%20ML__STAR-0a5ea8)
![Software](https://img.shields.io/badge/Venus-4.5-1f8a70)
![Head](https://img.shields.io/badge/96%20head%20%2B%208%20channels-hybrid-8a1030)
![Status](https://img.shields.io/badge/demo-tested%20in%20simulation%20only-orange)

</div>

<div align="center">

<a href="https://youtu.be/ryMojlm22sA"><img src="docs/video_thumbnail.jpg" alt="Watch the hybrid pipetting demo on YouTube" width="420"></a>
<a href="https://youtu.be/qZPQozgpRCo"><img src="docs/planqueue_thumbnail.jpg" alt="Watch the PlanQueue demo on YouTube" width="420"></a>

**▶ [Watch the original 75-second hybrid pipetting demo](https://youtu.be/ryMojlm22sA)**

**▶ [Watch the 50-second PlanQueue demo on requeuing deferred work](https://youtu.be/qZPQozgpRCo)**

</div>

> [!NOTE]
> **Demo for learning and exchange.** The results reported here come from **Venus 4.5 simulation mode**. They do not establish performance on a physical instrument.

---

**New in [PlanQueue](#planqueue-and-requeuing)** · Choose stages for each plate pair, set the order and defer a Head96 step while the rest of the queue continues. A later round picks up the unfinished work within the same run.

## Table of Contents

- [Why tip masking?](#-why-tip-masking)
- [How it works](#-how-it-works)
- [Methods](#-methods)
- [PlanQueue and requeuing](#planqueue-and-requeuing)
- [Worklists](#-worklists)
- [Pattern gallery](#-pattern-gallery)
- [Worklist format](#-worklist-format)
- [Deck layout](#-deck-layout)
- [Requirements](#-requirements)
- [Getting started](#-getting-started)
- [Validation status](#-validation-status)
- [Known limitations](#-known-limitations)
- [Repository structure](#-repository-structure)
- [How this project was made](#-how-this-project-was-made)

---

## 💡 Why tip masking?

The 96 head is fast but works on all 96 wells at the same time and with one volume. Many real workflows need **almost** a full-plate transfer:

| Application | What the mask does |
|---|---|
| **Monoclonal clone expansion / passaging** | Skip empty or contaminated wells, give slow-growing clones a different volume |
| **NGS library pooling** | Exclude failed libraries, adjust volume for under-represented samples |
| **Hit picking after a screen** | Transfer only selected wells while the rest stay untouched |
| **Plate reformatting with exceptions** | Copy a plate but leave controls or blanks out |

The independent channels handle the exceptions and shape the tip pattern. The 96 head picks up the tips present in the rack, so the pattern decides which wells take part in the common transfer.

---

## ⚙️ How it works

Each row of the worklist gives one well one of three states:

| Status | Handled by | Result in the destination well |
|---|---|---|
| `Keep` | 96 head | Fixed volume (50 µL) |
| `Use` | Independent channels | Individual volume from the worklist |
| `Remove` | Excluded from the mask | No transfer to this well |

The original `_Multi8Ch` and `_Multi8Ch_Recycle` methods process each plate pair in a fixed sequence. The independent channels handle up to eight positions in parallel.

```mermaid
flowchart LR
    A["Remove unused tips"] --> B["Transfer individual Use wells"]
    B --> C["Transfer Keep wells with Head96"]
```

[PlanQueue](#planqueue-and-requeuing) uses the same worklist and tracks three stages per plate pair: **Channels**, **Pattern** (mask prep) and **Head96**.

> [!IMPORTANT]
> The 96 head picks up every tip present in the rack. A software channel pattern alone cannot exclude an extra tip. PlanQueue therefore shows the expected rack map at the **96-Head Mask Rack Check**, and the operator compares it with the rack on deck.

### Plate-pair mapping

| Plate pair | Source | Destination | Mask tip rack |
|:---:|:---:|:---:|:---:|
| 1 | `Plate_1` | `Plate_6` | `Tip300F_16` |
| 2 | `Plate_2` | `Plate_7` | `Tip300F_17` |
| 3 | `Plate_3` | `Plate_8` | `Tip300F_18` |
| 4 | `Plate_4` | `Plate_9` | `Tip300F_19` |
| 5 | `Plate_5` | `Plate_10` | `Tip300F_20` |

A pair that is not in the worklist is skipped. Each source well goes to the **same** well position in the destination plate.

---

## 📦 Methods

All three methods share the same plate-pair mapping and CSV format.

| Method | What it demonstrates | How the run is organized |
|---|---|---|
| [`_Multi8Ch`](methods/CloneExpansion_MaskedHead96/CloneExpansion_MaskedHead96_Multi8Ch.med) | Hybrid transfer with unused `Remove` tips going to waste | Fixed sequence for each pair |
| [`_Multi8Ch_Recycle`](methods/CloneExpansion_MaskedHead96/CloneExpansion_MaskedHead96_Multi8Ch_Recycle.med) | Collection of up to 96 unused `Remove` tips in `Tip300F_15` | Fixed sequence with one shared collection rack |
| [`_Multi8Ch_PlanQueue`](methods/CloneExpansion_MaskedHead96/CloneExpansion_MaskedHead96_Multi8Ch_PlanQueue.med) | Selection, ordering and requeuing of unfinished stages | Operator-defined rounds with a shared tip inventory |

<details>
<summary><b>How the Recycle variant handles unused tips</b></summary>

`_Multi8Ch_Recycle` collects unused `Remove` tips in the empty rack `Tip300F_15`. It counts these rows across all pairs before starting and rejects worklists that exceed the rack's capacity of 96. `Use` tips are discarded after liquid contact.

</details>

---

## PlanQueue and requeuing

**What happens if Pair 2 is ready except for its Head96 step?** The operator can choose **Defer** at the rack check. Pair 2 keeps its completed work, the queue moves on to the next pair, and Head96 stays open for a later round.

### How a round works

| Control | Effect |
|---|---|
| **Run Plan** | The checkboxes select the stages for each pair. **Channels** handles individual `Use` transfers, **Pattern** prepares the mask rack and **Head96** includes the rack check before the masked transfer. |
| **Order** | Sets the order of eligible pairs. With only Pairs 1 and 2 selected, `21345` produces **2 → 1**. |
| **Defer (back to plan)** | Leaves Head96 open and keeps completed work. The current round continues with the remaining queue. |
| **Round Result** | Shows `done` or `open` for all three stages of every pair. **Plan open steps** opens a new plan. **Finish run** ends the run even if work remains open. |

```mermaid
flowchart TD
    P["Run Plan"] --> Q["Build this round's queue"]
    Q --> N{"Another pair?"}
    N -->|Yes| S["Handle Channels and Pattern as planned"]
    S --> H{"Head96 pending and selected?"}
    H -->|No| N
    H -->|Yes| C{"Mask rack check"}
    C -->|Defer| D["Leave Head96 open"]
    C -->|Confirm| F["Complete Head96"]
    D --> N
    F --> N
    N -->|No| R["Round Result"]
    R -->|Plan open steps| P
    R -->|Finish run| E["End"]
```

**Requeuing happens between rounds.** A deferred pair is not moved to the end of the current queue. The next plan pre-selects the open stages, and the operator can adjust them.

**Mask preparation.** The Pattern stage prepares the mask rack from the recorded tip inventory: extra tips are moved into empty `Keep` positions, remaining gaps are refilled from donor racks and leftover tips are discarded. The rack map is then checked against the pattern in software before the operator's rack check.

### A two-round example

All five pairs entered the queue and Pair 2 ran first. The operator deferred its Head96 step, then let Pairs 1, 3, 4 and 5 finish.

| Pair 2 checkpoint | Channels | Pattern | Head96 |
|---|:---:|:---:|:---:|
| Before round 1 | open | open | open |
| After Defer in round 1 | done | done | open |
| After round 2 | done | done | done |

In round 2 the plan selected Pattern and Head96, because Head96 always includes a pattern check. With the inventory unchanged, the second rack map matched the first at all 96 positions, and the 12 individual transfer records stayed unchanged.

---

## 📄 Worklists

All three methods read the same [CSV format](#-worklist-format). Use one of the examples below or your own worklist.

| Worklist | Rows | Plate pairs | Keep / Use / Remove | Purpose |
|---|:---:|:---:|:---:|---|
| [`CloneExpansionMask_Multi.csv`](worklists/CloneExpansionMask_Multi.csv) | 288 | 1, 2, 4 | 258 / 11 / 19 | Clone expansion demo. Pairs 3 and 5 are skipped on purpose |
| [`CloneExpansionMask_Multi_NoDiscard.csv`](worklists/CloneExpansionMask_Multi_NoDiscard.csv) | 480 | 1–5 | 460 / 20 / 0 | Example with `Keep` and `Use` wells only |
| [`Pattern_Pipette.csv`](worklists/Pattern_Pipette.csv) | 480 | 1–5 | 171 / 20 / 289 | 🎨 Draws a pipette across 5 plates |
| [`Pattern_Giraffe.csv`](worklists/Pattern_Giraffe.csv) | 480 | 1–5 | 182 / 12 / 286 | 🎨 Draws a giraffe across 5 plates |
| [`Pattern_TestTube.csv`](worklists/Pattern_TestTube.csv) | 480 | 1–5 | 82 / 71 / 327 | 🎨 Draws a test tube across 5 plates |

### Choosing a worklist

The Recycle variant collects at most 96 `Remove` tips across the whole worklist. Both `CloneExpansionMask_*` examples fit that limit; the three `Pattern_*` examples exceed it.

---

## 🎨 Pattern gallery

The three pattern worklists turn the five destination plates into a **40 × 12 pixel canvas**. Each preview shows `Plate_6` through `Plate_10` in a column, viewed from the front of the simulated deck.

<div align="center">
<img src="docs/pattern_previews.png" alt="Pattern previews: pipette, giraffe, test tube" width="720">
</div>

| Pixel | Status | Volume | Effect |
|:---:|---|:---:|---|
| ⚫ | `Keep` (96 head) | 50 µL | Main shape |
| 🔘 | `Use` (channels) | 20 µL | Lighter details: display window, giraffe spots, liquid in the tube |
| ⚪ | `Remove` | — | Empty background, eyes and bubbles |

The background is carved out by the independent channels, the shape is stamped by the 96 head, and the shading comes from the individual channel volumes.

---

## 🧾 Worklist format

Comma-separated, with a header row.

```csv
PlatePair,Position,Well,Status,Volume_uL
1,1,A1,Keep,50
1,8,H1,Remove,0
1,22,F3,Use,40
```

| Column | Description |
|---|---|
| `PlatePair` | `1`–`5`, see [plate-pair mapping](#plate-pair-mapping) |
| `Position` | Tip-rack position `1`–`96`, **column-wise**: A1 = 1, H1 = 8, A2 = 9 … H12 = 96 |
| `Well` | Plate well `A1`–`H12`. Must match `Position` |
| `Status` | `Keep`, `Use` or `Remove` |
| `Volume_uL` | Used for `Use` rows only. `Keep` is fixed at 50 µL by the 96 head |

> [!NOTE]
> Tip racks are addressed by **numeric** position IDs and plates by **alphanumeric** well IDs. Every plate pair must list all 96 positions exactly once.

---

## 🗺️ Deck layout

All three methods use **`DeckDemoTips.lay`** (ML_STAR), stored alongside the method files.

| Track | Carrier | Sites 1 → 5 (back → front) |
|:---:|---|---|
| 0 | `TIP_CAR_300F_1` | `Tip300F_01` … `Tip300F_05` |
| 6 | `TIP_CAR_480BC_STF_A00_0001` | `Tip300F_06` … `Tip300F_10` |
| 12 | `TIP_CAR_480BC_STF_A00_0002` | `Tip300F_11` … `Tip300F_14`, `Tip300F_15` |
| 18 | `TIP_CAR_480BC_STF_A00_0003` | **`Tip300F_16` … `Tip300F_20`** (mask racks) |
| 24 | `PLT_CAR_Plate_1` | `Plate_1` … `Plate_5` (sources) |
| 30 | `PLT_CAR_Plate_2` | `Plate_6` … `Plate_10` (destinations) |

**Rack assumptions differ by method.** The original two methods assume full mask racks, and only the Recycle variant reserves `Tip300F_15` as an empty collection rack. PlanQueue records the occupancy of all 20 racks, including partially filled racks. Between rounds, **Confirm tip inventory** offers **Keep current inventory** or **Edit tips**.

| Resource | Value |
|---|---|
| Tips | 300 µL filter tips |
| Channel liquid class | `StandardVolumeFilter_Water_DispenseSurface_Empty` |
| 96-head liquid class | `StandardVolumeFilter_96COREHead_Water_DispenseSurface_Empty` |
| Channel waste | `ML_STAR.Waste` |
| 96-head waste | `ML_STAR.core96slidewaste_0001` |

---

## 🧰 Requirements

| Item | Details |
|---|---|
| Software | **Hamilton Venus 4.5** (tested in simulation mode only) |
| Instrument configuration | Microlab STAR (`ML_STAR`) with a **96 head** and **8 independent 1000 µL channels** |

### What is *not* in this repository

Only files created for this project are included: the methods, `DeckDemoTips.lay`, the worklists and the images. **Standard files that ship with Venus are not included** and must exist on your system:

| Not included | Used by this project |
|---|---|
| **Labware definitions** | 300 µL filter tips (`MlStar300ulStandardVolumeTipWithFilter`) with their racks and carriers, the 96-well plates and plate carriers, the waste block and the 96-head slide waste referenced by `DeckDemoTips.lay` |
| **Liquid classes** | The two liquid classes listed under [Deck layout](#-deck-layout) |

If one of these is missing, replace it with an equivalent that exists on your system, then check the deck and the pipetting steps again: other labware can differ in geometry, and another liquid class changes the pipetting parameters.

---

## 🚀 Getting started

1. Copy `methods/CloneExpansion_MaskedHead96/` with the method files and `DeckDemoTips.lay`. Check the layout reference in the Venus Method Editor.
2. Open the desired method in **Venus Run Control simulation mode** and select a [worklist](#-worklists).
3. For PlanQueue, review the tip inventory and choose the stages and **Order** in **Run Plan**. The [two-round example](#a-two-round-example) shows how a deferred step carries over.
4. Compare the trace with the expected worklist behavior. For PlanQueue, also compare **Round Result** with the stages selected for that round.

---

## ✅ Validation status

| Method | Examples used in the documented runs | What the runs demonstrated |
|---|---|---|
| `_Multi8Ch` | `CloneExpansionMask_Multi_NoDiscard.csv`, `Pattern_Pipette.csv`, `Pattern_Giraffe.csv`, `Pattern_TestTube.csv` | Parallel channel transfers, individual volumes and three different masks |
| `_Multi8Ch_Recycle` | `CloneExpansionMask_Multi.csv` | Collection of unused tips across plate pairs |
| `_Multi8Ch_PlanQueue` | `Pattern_Giraffe.csv` | Ordering, deferral across rounds and selection of a subset of pairs |

### PlanQueue example

Both runs used the giraffe pattern so that only the plan selection changed.

| Check | What we observed |
|---|---|
| Deferral and continuation | The first round ran **2 → 1 → 3 → 4 → 5**. Pair 2 Head96 remained open. The next round completed it, bringing all 15 stages to `done`. |
| Inventory and repeat transfers | The five rack maps agreed with the trace across 480 positions. The trace grew from 128 to 132 actions in round 2. The 12 individual transfer records stayed unchanged. |
| Selection | With Pairs 1 and 2 selected and **Order** set to `21345`, the queue ran **2 → 1**. Pair 1 finished, Pair 2 Head96 was deferred and the nine stages for Pairs 3–5 stayed `open`. |
| Trace comparison | The selection run matched the first 50 actions of the five-pair run. Neither trace reported an error. |

### Trace details for the original methods

| Method | Example worklist | Simulation | Checked in trace |
|---|---|:---:|---|
| `_Multi8Ch` | `CloneExpansionMask_Multi_NoDiscard` | ✅ | 8-channel parallel transfer, volume per channel, source and destination wells |
| `_Multi8Ch_Recycle` | `CloneExpansionMask_Multi` | ✅ | `Use` wells, volumes and 19 `Remove` tips recycled to `Tip300F_15` positions 1–19, continuous across pairs |
| `_Multi8Ch` | `Pattern_Pipette` | ✅ | 289 `Remove` tips → Waste and 20 `Use` transfers with correct wells and volumes |
| `_Multi8Ch` | `Pattern_Giraffe` | ✅ | 286 `Remove` tips → Waste and 12 `Use` transfers with correct wells and volumes |
| `_Multi8Ch` | `Pattern_TestTube` | ✅ | 327 `Remove` tips → Waste and 71 `Use` transfers with correct wells and volumes |

> [!WARNING]
> **Simulation only.** These checks cover software behavior in the simulator. Physical tip pickup, masking and liquid handling remain outside the scope of the reported tests.

---

## 🚧 Known limitations

- The 96-head volume is fixed at **50 µL**. Only `Use` wells can have individual volumes.
- **Defer** applies to an open Head96 stage within the current run. Recovery after an abort, a restart or an instrument error was not tested.
- The documented PlanQueue runs used full racks and an unchanged inventory. Mask-rack repair (moving extra tips into holes, refilling from donor racks) is part of the method but was not exercised in these runs.
- The original methods do not cross-check `Well` against `Position`. The two fields must agree with the [worklist format](#-worklist-format).

---

## 📁 Repository structure

```
.
├── README.md
├── methods/
│   └── CloneExpansion_MaskedHead96/
│       ├── DeckDemoTips.lay                                 ← shared deck layout
│       ├── CloneExpansion_MaskedHead96_Multi8Ch.med / .hsl / .sub / .stp
│       ├── CloneExpansion_MaskedHead96_Multi8Ch_Recycle.med / .hsl / .sub / .stp
│       └── CloneExpansion_MaskedHead96_Multi8Ch_PlanQueue.med / .hsl / .sub / .stp
├── worklists/
│   ├── CloneExpansionMask_Multi.csv
│   ├── CloneExpansionMask_Multi_NoDiscard.csv
│   ├── Pattern_Giraffe.csv
│   ├── Pattern_Pipette.csv
│   └── Pattern_TestTube.csv
└── docs/
    ├── pattern_previews.png
    ├── planqueue_thumbnail.jpg
    └── video_thumbnail.jpg
```

---

## 🛠️ How this project was made

| Part | How it was produced |
|---|---|
| **Methods** | The original two methods were generated with **VerisFlow** and **Claude** (Anthropic). PlanQueue extends `_Multi8Ch` with per-pair stage selection, ordering, inventory tracking and deferral across rounds. The methods and deck were then grouped in one folder in the Venus Method Editor, with a relative deck reference. |
| **Worklists** | `CloneExpansionMask_*` are small hand-designed clone-expansion cases. The `Pattern_*` worklists were generated by a Python script from 40 × 12 pixel drawings (shape → `Keep`, details → `Use` at 20 µL, background → `Remove`), and the picture was rebuilt from each CSV as a check. |
| **Images** | `docs/pattern_previews.png` is drawn from the CSV files by a script. It is a diagram, not a photo of a run. |
| **Validation** | The original checks compared Venus traces with the CSV worklists. The PlanQueue checks compared dialog states, rack maps and trace records across rounds and runs. |

> [!NOTE]
> Review each method in the Method Editor before adapting it.

---

<div align="center">

Demo methods · simulation results from Hamilton Venus 4.5.

*Hamilton, Microlab and Venus are trademarks of Hamilton Company. This project is not affiliated with or endorsed by Hamilton.*

</div>
