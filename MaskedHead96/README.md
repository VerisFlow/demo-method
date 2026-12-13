<div align="center">

# 🧪 Masked Head96 Pipetting for Hamilton Venus

**Hybrid pipetting on the Hamilton Microlab STAR: the 8 independent channels shape a tip mask, then the CO-RE 96 head transfers everything that is left in one stroke.**

![Platform](https://img.shields.io/badge/platform-Hamilton%20ML__STAR-0a5ea8)
![Software](https://img.shields.io/badge/Venus-4.5-1f8a70)
![Head](https://img.shields.io/badge/CO--RE%2096%20%2B%208%20channels-hybrid-8a1030)
![Status](https://img.shields.io/badge/demo-tested%20in%20simulation%20only-orange)

</div>

<div align="center">

<a href="https://youtu.be/ryMojlm22sA"><img src="docs/video_thumbnail.jpg" alt="Watch the demo on YouTube" width="640"></a>

**▶ [Watch the 75-second demo on YouTube](https://youtu.be/ryMojlm22sA)**

</div>

> [!NOTE]
> **This is a demo for learning and exchange.** All methods were tested only in **Venus 4.5 simulation mode**. They have not been run on a real instrument.

---

## Table of Contents

- [Why tip masking?](#-why-tip-masking)
- [How it works](#-how-it-works)
- [Methods](#-methods)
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

The CO-RE 96 head is fast but works on all 96 wells at the same time and with one volume. Many real workflows need **almost** a full-plate transfer:

| Application | What the mask does |
|---|---|
| **Monoclonal clone expansion / passaging** | Skip empty or contaminated wells, give slow-growing clones a different volume |
| **NGS library pooling** | Exclude failed libraries, adjust volume for under-represented samples |
| **Hit picking after a screen** | Transfer only selected wells while the rest stay untouched |
| **Plate reformatting with exceptions** | Copy a plate but leave controls or blanks out |

Tip masking combines the two pipetting arms. The 8 independent channels **physically remove tips** from the tip rack at the positions that must not be transferred by the 96 head. The 96 head then picks up the **remaining** tips, so it only touches the wells that should be transferred.

---

## ⚙️ How it works

Each row of the worklist gives one well one of three states:

| Status | Handled by | Result in the destination well |
|---|---|---|
| `Keep` | CO-RE 96 head | Fixed volume (50 µL) |
| `Use` | Independent channels | Individual volume from the worklist |
| `Remove` | Independent channels (tip only) | Nothing: the well stays empty |

For every plate pair the method runs three phases:

```mermaid
flowchart LR
    A[Worklist CSV<br/>selected in dialog] --> B[Validate<br/>& build masks]
    B --> C

    subgraph P[For each plate pair 1 to 5]
        direction LR
        C["① Remove<br/>8 channels pick up<br/>Remove tips<br/>→ Waste or recycle rack"]
        D["② Use<br/>8 channels pick up<br/>Use tips → aspirate →<br/>dispense → Waste"]
        E["③ Keep<br/>96 head picks up the<br/>remaining tips → 50 µL<br/>full-plate stamp"]
        C --> D --> E
    end
```

> [!IMPORTANT]
> The 96 head picks up **every tip that is physically present** in the rack. The mask only works if the independent channels empty the `Remove` and `Use` positions first. For this reason the 96 head also gets a matching 96-character `ChannelPattern` that is built from the worklist, as a second safeguard.

### Plate-pair mapping

| Plate pair | Source | Destination | Mask tip rack (must be **full**) |
|:---:|:---:|:---:|:---:|
| 1 | `Plate_1` | `Plate_6` | `Tip300F_16` |
| 2 | `Plate_2` | `Plate_7` | `Tip300F_17` |
| 3 | `Plate_3` | `Plate_8` | `Tip300F_18` |
| 4 | `Plate_4` | `Plate_9` | `Tip300F_19` |
| 5 | `Plate_5` | `Plate_10` | `Tip300F_20` |

A pair that is not in the worklist is skipped. Each source well goes to the **same** well position in the destination plate.

---

## 📦 Methods

There are two methods. Both handle 1–5 plate pairs, run the 8 independent channels **in parallel** (up to 8 positions per cycle), start with a custom dialog that has a **file browser** for the worklist, and check the worklist before any pipetting. They differ only in what happens to the unused `Remove` tips.

| Method | `Remove` tips go to | `Remove` limit | Use it when |
|---|---|:---:|---|
| [`CloneExpansion_MaskedHead96_Multi8Ch`](methods/CloneExpansion_MaskedHead96/CloneExpansion_MaskedHead96_Multi8Ch.med) | Waste | none | ⭐ Default. Large masks such as the pattern worklists |
| [`CloneExpansion_MaskedHead96_Multi8Ch_Recycle`](methods/CloneExpansion_MaskedHead96/CloneExpansion_MaskedHead96_Multi8Ch_Recycle.med) | **Empty rack `Tip300F_15`** | 96 in total | You want to keep the unused tips |

<details>
<summary><b>Details: <code>_Multi8Ch_Recycle</code></b></summary>

- `Remove` tips are unused and clean, so instead of going to waste they are placed in the empty rack `Tip300F_15`, filling positions 1, 2, 3 … across all plate pairs.
- The method counts all `Remove` rows before it starts and **aborts if there are more than 96**, the capacity of one rack.
- The worklist dialog shows a red warning: **`Tip300F_15` must be an EMPTY tip rack.**
- `Use` tips are still discarded, because they have been in contact with liquid.

</details>

---

## 📄 Worklists

| Worklist | Rows | Plate pairs | Keep / Use / Remove | Purpose |
|---|:---:|:---:|:---:|---|
| [`CloneExpansionMask_Multi.csv`](worklists/CloneExpansionMask_Multi.csv) | 288 | 1, 2, 4 | 258 / 11 / 19 | Clone expansion demo. Pairs 3 and 5 are skipped on purpose |
| [`CloneExpansionMask_Multi_NoDiscard.csv`](worklists/CloneExpansionMask_Multi_NoDiscard.csv) | 480 | 1–5 | 460 / 20 / 0 | No `Remove` wells, so no tips are wasted |
| [`Pattern_Pipette.csv`](worklists/Pattern_Pipette.csv) | 480 | 1–5 | 171 / 20 / 289 | 🎨 Draws a pipette across 5 plates |
| [`Pattern_Giraffe.csv`](worklists/Pattern_Giraffe.csv) | 480 | 1–5 | 182 / 12 / 286 | 🎨 Draws a giraffe across 5 plates |
| [`Pattern_TestTube.csv`](worklists/Pattern_TestTube.csv) | 480 | 1–5 | 82 / 71 / 327 | 🎨 Draws a test tube across 5 plates |

### Compatibility

| Worklist ↓ / Method → | `_Multi8Ch` | `_Multi8Ch_Recycle` |
|---|:---:|:---:|
| `CloneExpansionMask_Multi` | ✅ | ✅ |
| `CloneExpansionMask_Multi_NoDiscard` | ✅ | ✅ |
| `Pattern_*` | ✅ | ❌ |

✅ supported  ❌ rejected by the method: more than 96 `Remove` wells

---

## 🎨 Pattern gallery

The three pattern worklists turn the five destination plates into a **40 × 12 pixel canvas**. Place `Plate_6` … `Plate_10` in a column, as they stand on the carrier, and look at them from the front of the instrument. Use a dyed liquid in the source plates.

<div align="center">
<img src="docs/pattern_previews.png" alt="Pattern previews: pipette, giraffe, test tube" width="720">
</div>

| Pixel | Status | Volume | Effect |
|:---:|---|:---:|---|
| ⚫ | `Keep` (96 head) | 50 µL | Main shape |
| 🔘 | `Use` (channels) | 20 µL | Lighter details: display window, giraffe spots, liquid in the tube |
| ⚪ | `Remove` | — | Empty background, eyes and bubbles |

Together these demos use all three states of the mask. The background is carved out by the independent channels, the shape is stamped by the 96 head, and the shading comes from the individual volumes of the channels.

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

Deck: **`DeckDemoTips.lay`** (ML_STAR). It is shipped **in the same folder as the methods**, so the folder is self-contained.

| Track | Carrier | Sites 1 → 5 (back → front) |
|:---:|---|---|
| 0 | `TIP_CAR_300F_1` | `Tip300F_01` … `Tip300F_05` |
| 6 | `TIP_CAR_480BC_STF_A00_0001` | `Tip300F_06` … `Tip300F_10` |
| 12 | `TIP_CAR_480BC_STF_A00_0002` | `Tip300F_11` … `Tip300F_14`, **`Tip300F_15`** (recycle rack, empty) |
| 18 | `TIP_CAR_480BC_STF_A00_0003` | **`Tip300F_16` … `Tip300F_20`** (mask racks, full) |
| 24 | `PLT_CAR_Plate_1` | `Plate_1` … `Plate_5` (sources) |
| 30 | `PLT_CAR_Plate_2` | `Plate_6` … `Plate_10` (destinations) |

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
| Instrument configuration | Microlab STAR (`ML_STAR`) with a **CO-RE 96 head** and **8 independent 1000 µL channels** |

### What is *not* in this repository

The repository only contains files that were created for this project: the methods, the deck layout `DeckDemoTips.lay`, the worklists and the images. **Standard Hamilton files that ship with Venus are not included.** Venus finds them in its own installation folders, so they must exist on your system:

| Not included | Used by this project |
|---|---|
| **Labware definitions** (racks, carriers, tips) | 300 µL filter tips (`MlStar300ulStandardVolumeTipWithFilter`) and their tip racks and carriers, the 96-well plates and plate carriers, the waste block and the CO-RE 96 slide waste referenced by `DeckDemoTips.lay` |
| **Liquid classes** | `StandardVolumeFilter_Water_DispenseSurface_Empty` (channels) and `StandardVolumeFilter_96COREHead_Water_DispenseSurface_Empty` (96 head) |

If a labware definition or liquid class from this list is not available on your system:

- **Labware:** replace it in the Deck Editor with equivalent labware that you have. Other labware can differ in geometry (heights, well positions, tip type), so check the deck and the pipetting steps again after the change.
- **Liquid classes:** select another liquid class that exists on your system in the pipetting steps of the method. A different liquid class changes the pipetting parameters, so check that it suits your tips and liquid.

---

## 🚀 Getting started

1. **Copy the folder** `methods/CloneExpansion_MaskedHead96` (both methods plus `DeckDemoTips.lay`) to your Venus methods directory.
2. **Check the deck link.** Open each method in the Venus Method Editor and confirm that it uses the `DeckDemoTips.lay` from the same folder.
3. **Prepare the deck:**
   - mask racks `Tip300F_16`–`Tip300F_20`: **full**, one for each plate pair you use
   - `Tip300F_15`: **empty**, only for `_Recycle`
   - source plates `Plate_1`–`Plate_5` with liquid, destination plates `Plate_6`–`Plate_10`
4. **Run the method.** Start it in Run Control, browse to a worklist in the dialog and confirm. The methods were tested in simulation mode only.
5. **Check the trace.** Every channel pickup should match a `Remove` or `Use` position, and every 96-head step should only use the `Keep` channels.

---

## ✅ Validation status

| Method | Worklist | Simulation | Checked in trace |
|---|---|:---:|---|
| `_Multi8Ch` | `CloneExpansionMask_Multi_NoDiscard` | ✅ | 8-channel parallel transfer, volume per channel, source and destination wells |
| `_Multi8Ch_Recycle` | `CloneExpansionMask_Multi` | ✅ | `Use` wells and volumes; 19 `Remove` tips recycled to `Tip300F_15` positions 1–19, continuous across pairs |
| `_Multi8Ch` | `Pattern_Pipette` | ✅ | 289 `Remove` tips → Waste; 20 `Use` transfers with correct wells and volumes |
| `_Multi8Ch` | `Pattern_Giraffe` | ✅ | 286 `Remove` tips → Waste; 12 `Use` transfers with correct wells and volumes |
| `_Multi8Ch` | `Pattern_TestTube` | ✅ | 327 `Remove` tips → Waste; 71 `Use` transfers with correct wells and volumes |

Earlier development versions (a single-plate method and a one-channel-at-a-time multi-plate method) passed the same checks, including a 96-head `ChannelPattern` that matched the `Keep` set exactly.

> [!WARNING]
> **Simulation only.** None of these methods has been run on a real instrument. Physical behaviour (tip pickup from partly emptied racks, the masking itself, liquid handling) has not been checked. The project is shared as a demo for learning and exchange, not as a validated method for laboratory work.

---

## 🚧 Known limitations

- The 96-head volume is fixed at **50 µL**. Only `Use` wells can have individual volumes.
- There is no custom error recovery. Venus default error handling applies, so the operator chooses *Cancel* to abort.
- `Well` and `Position` are not checked against each other. Make sure they match (see [format](#-worklist-format)).

---

## 📁 Repository structure

```
.
├── README.md
├── methods/
│   └── CloneExpansion_MaskedHead96/
│       ├── DeckDemoTips.lay                                 ← shared deck layout
│       ├── CloneExpansion_MaskedHead96_Multi8Ch.med / .hsl / .sub / .stp
│       └── CloneExpansion_MaskedHead96_Multi8Ch_Recycle.med / .hsl / .sub / .stp
├── worklists/
│   ├── CloneExpansionMask_Multi.csv
│   ├── CloneExpansionMask_Multi_NoDiscard.csv
│   ├── Pattern_Giraffe.csv
│   ├── Pattern_Pipette.csv
│   └── Pattern_TestTube.csv
└── docs/
    ├── pattern_previews.png
    └── video_thumbnail.jpg
```

---

## 🛠️ How this project was made

| Part | How it was produced |
|---|---|
| **Methods** | Generated as Venus methods with **VerisFlow**, an AI-assisted tool that generates Hamilton Venus methods, driven from a conversation with **Claude** (Anthropic). Each feature was added step by step: the worklist file dialog, the 96-head channel mask, multi-plate support, 8-channel parallel handling and tip recycling. After each change the method was deployed and run in Venus Run Control simulation, and its trace was checked against the worklist. |
| **Manual edits** | Done in the Venus Method Editor: methods and deck moved into one folder, deck layout reference changed to the relative `DeckDemoTips.lay`, development versions removed. |
| **Worklists** | `CloneExpansionMask_*` are small hand-designed demo cases for clone expansion (a few wells to skip or to give an individual volume). The `Pattern_*` worklists were generated by a Python script from 40 × 12 pixel drawings (5 plates × 8 rows × 12 columns): shape → `Keep`, details → `Use` (20 µL), background → `Remove`. The script converts each pixel to the tip position (column-wise numbering) and the plate well, then rebuilds the picture from the CSV to check it. |
| **Images** | `docs/pattern_previews.png` is drawn directly from the CSV files by a script. It is a diagram, not a photo of a run. |
| **Validation** | Simulation runs were checked by parsing the Venus trace files: tip positions, wells, plates and volumes compared with the worklist for every channel action (see [Validation status](#-validation-status)). |

> [!NOTE]
> The methods were generated with AI assistance and checked only in simulation. Read them in the Method Editor before you use or adapt them.

---

<div align="center">

Methods generated with **VerisFlow** and **Claude** · tested in Hamilton Venus 4.5 simulation mode.
*Hamilton, Microlab and Venus are trademarks of Hamilton Company. This project is not affiliated with or endorsed by Hamilton.*

</div>
