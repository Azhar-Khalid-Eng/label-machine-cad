# Tabletop Label Dispenser & Applicator — Mechanical CAD (SOLIDWORKS)

Multi-subassembly mechanical design of a tabletop **label dispensing and sticker applying machine**, modeled in **SOLIDWORKS 2024** with full metric fasteners, bearing-supported spool/rollers, hinged top work deck, and peel-blade dispensing mechanism.

![Label Machine 3/4 Isometric View](images/hero_3quarter.png)

---

## Key Specifications

| Parameter | Value |
| :--- | :--- |
| **CAD Software** | SOLIDWORKS 2024 (MMGS units) |
| **Overall Envelope (W × H × L)** | `250.0 × 368.6 × 400.0 mm` |
| **Total Part Instances** | 181 components across 50 unique parts & 10 subassemblies |
| **Total Solid Volume** | `1,447 cm³` |
| **Native Assembly Integrity** | 0 rebuild errors · 0 missing references |
| **Neutral Export** | ISO 10303-214 `.STEP` (`AP214`) included in `exports/` |

---

## Multi-Angle & Cross-Section Views

![6-Angle Orthographic & Isometric Views](images/orthographic_6view.png)

![3-Plane Cross-Section Cutaways](images/section_cutaways.png)

---

## Mechanical Architecture & Subassemblies

```mermaid
flowchart LR
    Spool["Dual-Disk Label Spool<br/>(Clear_Disk ×2 + Bearings)"] --> Guides["Silicone Guide Rollers<br/>(Pole_Guide_ASM ×3)"]
    Guides --> Blade["Peel Blade Module<br/>(T_Blade_ASM)"]
    Blade --> Push["Sticker Push & Slide Deck<br/>(Mecha_Push_ASM + Push_Box_ASM)"]
    Top["Hinged Top Plate & Feed Roller<br/>(Top_Plate_Complete_ASM + 90° Hinges)"] --> Push
    Frame["Main Housing & Flanged Legs<br/>(Complete_Main_Body_ASM + Complete Leg_ASM)"] --> Spool
    Frame --> Top
```

| Subassembly | Folder | Function |
| :--- | :--- | :--- |
| **Top-Level Assembly** | `cad/Final_ASM/Final_AMS.SLDASM` | Integrates housing, legs, top deck, spool, guides, peel blade, and push mechanism |
| **Main Housing & Label Spool** | `cad/Main_Body_Component_Folder/` | Enclosure plates, solid tie bar, bearing-mounted dual transparent `Clear_Disk` label reel |
| **Base Support Legs** | `cad/Leg_Component_Folder/` | Flanged bottom leg frame (`Bottom Legs`, `legs` ×4) fastened with M4 hardware |
| **Hinged Top Plate & Roller** | `cad/Top_plate_Component_Folder/` | Hinged work deck (`90_hinge_male/female_v2`, `Hinge_V2`) with curved tilt-adjustment slot, silicone feed roller, and bearings |
| **T-Blade Peel Module** | `cad/Mecha_Push_Sticker_Component_Folder/T_Blade_Component/` | Peel edge (`Blade`, `T_blade`, `Blade_holder`) separating stickers from backing liner |
| **Push Box & Slide** | `cad/Mecha_Push_Sticker_Component_Folder/Push_Box_component/` | Guided sticker push box (`Push_Box`, `Push_Slide`, `Slide_Stop`, `Top_small_Box`) |
| **Push Mechanism & Silicone T** | `cad/Mecha_Push_Sticker_Component_Folder/Mecha_Push_Component/` & `Silicon_T_Component/` | Sticker pressing plates (`Plate_Push_Sticker` ×2), diamond-cut pusher, and silicone contact pads |
| **Guide Rollers & M4 Clamps** | `cad/Mecha_Push_Sticker_Component_Folder/Pole_Guide_Component/` & `Claimb_M4/` | Three silicone-sleeved guide shafts (`Pole_Guide_ASM` ×3) and two M4 thumb-clamp assemblies (`Claimb_M4_ASM` ×2) |

---

## Hardware & Fastener Summary (BOM Extract)

| Component | Qty | Standard / Notes |
| :--- | :---: | :--- |
| Countersunk Socket Screw M4×8 | 36 | ISO 10642, A2 Stainless |
| M4 Hex Nut (`m4 nut v3`) | 29 | M4 fastening across housing, legs & subassemblies |
| Countersunk Socket Screw M2×12 | 19 | ISO 10642, A2 Stainless |
| Socket Head Cap Screw M2×8 | 9 | DIN 912, A2 Stainless |
| Countersunk Socket Screw M2×8 | 8 | ISO 10642, A2 Stainless |
| Silicone Guide Sleeves (`Silicon_Guide`) | 6 | Label liner routing & friction control |
| Metric Nuts & M4×20 Hex Bolts | 8 | 4× `METRIC NUT`, 4× `m4x20_Hex` |
| Radial Ball Bearings | 5 | 3× `Bearing` (spool/main), 2× `Bearing_L` (top roller) |
| 90° Hinge Pairs | 2 pairs | `90_hinge_male_v2` & `90_hinge_female_v2` |
| Transparent Spool Disks (`Clear_Disk`) | 2 | Side-mounted label roll carrier |

---

## Repository Structure

```text
label-machine-cad/
├── README.md
├── .gitignore
├── images/
│   ├── hero_3quarter.png
│   ├── isometric_top.png
│   ├── orthographic_6view.png
│   └── section_cutaways.png
├── cad/                          # Native SOLIDWORKS 2024 project tree (60 files)
│   ├── Final_ASM/Final_AMS.SLDASM
│   ├── Leg_Component_Folder/
│   ├── Main_Body_Component_Folder/
│   ├── Mecha_Push_Sticker_Component_Folder/
│   └── Top_plate_Component_Folder/
└── exports/
    └── Label_Machine_Assembly.step  # Neutral AP214 STEP for any CAD viewer
```

## How to Open

- **In SOLIDWORKS (2024 or newer):** Clone the repository keeping the `cad/` folder tree intact, then open `cad/Final_ASM/Final_AMS.SLDASM`.
- **In any other CAD tool (Onshape, Fusion, FreeCAD, Creo, NX):** Import `exports/Label_Machine_Assembly.step`.

---

**Author:** Azhar Khalid — B.Eng. Robotics & Automation Engineering, CamTech University  
**GitHub:** [github.com/Azhar-Khalid-Eng](https://github.com/Azhar-Khalid-Eng)
