# Hubs Tree Charts

Each pack will have last hub on each leaf node with name of hub, for example: `Anubs`, `Leito`, `Nibbles`, etc...

## TT FM

```mermaid
---
config:
  flowchart:
    curve: basis
---
graph LR
    classDef root fill:#E75473,stroke:#c03558,color:#fff,font-weight:bold
    classDef mid  fill:#475490,stroke:#2d3a6b,color:#fff
    classDef leaf fill:#1e2d5c,stroke:#0d1a40,color:#fff
    classDef regular fill:#E8845A,stroke:#E8845A,color:#fff
    classDef dom fill:#3D8B8B,stroke:#3D8B8B,color:#fff
    classDef bigguy fill:#E6AF2E,stroke:#E6AF2E,color:#fff
    classDef spawned fill:#1A936F,stroke:#1A936F,color:#fff
    
    linkStyle default stroke:#E75473,stroke-width:2px

    OStim2PStandingApartMF:::root
    OStim2PBothLyingMF:::root
    TT_FM["TT FM"]:::mid
    OStim2PStandingApartMF --> TT_FM
    OStim2PBothLyingMF --> TT_FM
    TT_FM --> Regular["Regular"]:::regular
    Regular --> NS["Non Sexual"]:::leaf
    Regular --> FP["Foreplay"]:::leaf
    Regular --> BJ["Blowjob"]:::leaf
    Regular --> CL["Cunnilingus"]:::leaf
    Regular --> MS["Missionary"]:::leaf
    Regular --> SP["Spoon"]:::leaf
    Regular --> CG["Cowgirl"]:::leaf
    Regular --> RC["ReverseCowgirl"]:::leaf
    Regular --> LP["Lap (seated)"]:::leaf
    Regular --> DG["Doggy"]:::leaf
    Regular --> PR["Prone"]:::leaf
    Regular --> ST["Standing"]:::leaf
    Regular --> VP["Vampire"]:::leaf
    TT_FM --> FD["Female Dom"]:::dom
    TT_FM --> MD["Male Dom"]:::dom
    TT_FM --> BG["Big Guy"]:::bigguy
    TT_FM --> SF["Spawned Furniture"]:::spawned
    SF --> SF_Chair["Chair"]:::mid
    SF_Chair --> SF_Chair_Reg["Regular"]:::leaf
    SF_Chair --> SF_Chair_FD["Female Dom"]:::leaf
    SF_Chair --> SF_Chair_MD["Male Dom"]:::leaf
    SF --> SF_Table["Table"]:::mid
    SF_Table --> SF_Table_Reg["Regular"]:::leaf
    SF_Table --> SF_Table_FD["Female Dom"]:::leaf
    SF_Table --> SF_Table_MD["Male Dom"]:::leaf
    SF --> SF_Bed["Bed"]:::mid
    SF_Bed --> SF_Bed_Reg["Regular"]:::leaf
    SF_Bed --> SF_Bed_BG["Big Guy"]:::leaf
    SF --> SF_Bench["Bench"]:::mid
    SF_Bench --> SF_Bench_Reg["Regular"]:::leaf
    SF_Bench --> SF_Bench_BG["Big Guy"]:::leaf
    SF --> SF_Other["Other"]:::mid
    SF_Other --> SF_Other_Reg["Regular"]:::leaf
    SF_Other --> SF_Other_FD["Female Dom"]:::leaf
    SF_Other --> SF_Other_MD["Male Dom"]:::leaf
```

---

## TT FM Chair

```mermaid
graph TD
    classDef root fill:#E75473,stroke:#c03558,color:#fff,font-weight:bold
    classDef mid  fill:#475490,stroke:#2d3a6b,color:#fff
    classDef furniture fill:#C84B31,stroke:#C84B31,color:#fff

    OStimChair2PSittingStandingMF:::root
    OStimChair2PStandingSittingMF:::root
    TT_FM_Chair["TT FM Chair\n(furniture: chair)"]:::furniture
    OStimChair2PSittingStandingMF --> TT_FM_Chair
    OStimChair2PStandingSittingMF --> TT_FM_Chair
    TT_FM_Chair --> Reg["Regular"]:::mid
    TT_FM_Chair --> FD["Female Dom"]:::mid
    TT_FM_Chair --> MD["Male Dom"]:::mid
    TT_FM_Chair --> BG["Big Guy"]:::mid

    linkStyle default stroke:#E75473,stroke-width:2px
```

---

## TT FM Bed

```mermaid
graph TD
    classDef root fill:#E75473,stroke:#c03558,color:#fff,font-weight:bold
    classDef mid  fill:#475490,stroke:#2d3a6b,color:#fff
    classDef furniture fill:#C84B31,stroke:#C84B31,color:#fff

    OStim2PBothLyingMF:::root
    OStim2PStandingApartMF:::root
    TT_FM_Bed["TT FM Bed\n(furniture: bed)"]:::furniture
    OStim2PBothLyingMF --> TT_FM_Bed
    OStim2PStandingApartMF --> TT_FM_Bed
    TT_FM_Bed --> Reg["Regular"]:::mid

    linkStyle default stroke:#E75473,stroke-width:2px
```

---

## TT FM Bench

```mermaid
graph TD
    classDef root fill:#E75473,stroke:#c03558,color:#fff,font-weight:bold
    classDef mid  fill:#475490,stroke:#2d3a6b,color:#fff
    classDef furniture fill:#C84B31,stroke:#C84B31,color:#fff

    OStimBench2PBothSittingMF:::root
    TT_FM_Bench["TT FM Bench\n(furniture: bench)"]:::furniture
    OStimBench2PBothSittingMF --> TT_FM_Bench
    TT_FM_Bench --> Reg["Regular"]:::mid

    linkStyle default stroke:#E75473,stroke-width:2px
```

---

## TT FM Table

```mermaid
graph TD
    classDef root fill:#E75473,stroke:#c03558,color:#fff,font-weight:bold
    classDef mid  fill:#475490,stroke:#2d3a6b,color:#fff
    classDef furniture fill:#C84B31,stroke:#C84B31,color:#fff

    OStimTable2PBehindMF:::root
    OStimTable2PStandingLeaningMF:::root
    OStimTable2PStandingSittingMF:::root
    TT_FM_Table["TT FM Table\n(furniture: table)"]:::furniture
    OStimTable2PBehindMF --> TT_FM_Table
    OStimTable2PStandingLeaningMF --> TT_FM_Table
    OStimTable2PStandingSittingMF --> TT_FM_Table
    TT_FM_Table --> Reg["Regular"]:::mid

    linkStyle default stroke:#E75473,stroke-width:2px
```

---

## TT FM Wall

```mermaid
graph TD
    classDef root fill:#E75473,stroke:#c03558,color:#fff,font-weight:bold
    classDef mid  fill:#475490,stroke:#2d3a6b,color:#fff
    classDef furniture fill:#C84B31,stroke:#C84B31,color:#fff
    
    OStimWall2PStandingLeaningMF:::root
    TT_FM_Wall["TT FM Wall\n(furniture: wall)"]:::furniture
    OStimWall2PStandingLeaningMF --> TT_FM_Wall
    TT_FM_Wall --> Reg["Regular"]:::mid
    TT_FM_Wall --> FD["Female Dom"]:::mid
    TT_FM_Wall --> MD["Male Dom"]:::mid
    TT_FM_Wall --> BG["Big Guy"]:::mid

    linkStyle default stroke:#E75473,stroke-width:2px
```

---

## TT FM Shelf

```mermaid
graph TD
    classDef root fill:#E75473,stroke:#c03558,color:#fff,font-weight:bold
    classDef mid  fill:#475490,stroke:#2d3a6b,color:#fff
    classDef furniture fill:#C84B31,stroke:#C84B31,color:#fff

    OStimShelf2PBehindMF:::root
    TT_FM_Shelf["TT FM Shelf\n(furniture: shelf)"]:::furniture
    OStimShelf2PBehindMF --> TT_FM_Shelf
    TT_FM_Shelf --> Reg["Regular"]:::mid
    TT_FM_Shelf --> FD["Female Dom"]:::mid
    TT_FM_Shelf --> MD["Male Dom"]:::mid

    linkStyle default stroke:#E75473,stroke-width:2px
```

---

## TT F

```mermaid
graph TD
    classDef root fill:#E75473,stroke:#c03558,color:#fff,font-weight:bold
    classDef mid  fill:#475490,stroke:#2d3a6b,color:#fff
    classDef solo fill:#3D405B,stroke:#3D405B,color:#fff

    OStim1PStandingF:::root
    OStim1PSittingF:::root
    TT_F["TT F"]:::solo
    OStim1PStandingF --> TT_F
    OStim1PSittingF --> TT_F
    TT_F --> Reg["Regular"]:::mid
    TT_F --> SF["Spawned Furniture"]:::mid

    linkStyle default stroke:#E75473,stroke-width:2px
```

---

## TT F Chair

```mermaid
graph TD
    classDef root fill:#E75473,stroke:#c03558,color:#fff,font-weight:bold
    classDef mid  fill:#475490,stroke:#2d3a6b,color:#fff
    classDef furniture fill:#C84B31,stroke:#C84B31,color:#fff

    OStimChair1PSittingF:::root
    TT_F_Chair["TT F Chair\n(furniture: chair)"]:::furniture
    OStimChair1PSittingF --> TT_F_Chair
    TT_F_Chair --> Reg["Regular"]:::mid

    linkStyle default stroke:#E75473,stroke-width:2px
```

---

## TT FF

```mermaid
graph TD
    classDef root fill:#E75473,stroke:#c03558,color:#fff,font-weight:bold
    classDef mid  fill:#475490,stroke:#2d3a6b,color:#fff
    classDef lesbian fill:#C65D7B,stroke:#C65D7B,color:#fff

    OStim2PStandingCloseFF:::root
    OStim2PKneelingLyingFF:::root
    TT_FF["TT FF"]:::lesbian
    OStim2PStandingCloseFF --> TT_FF
    OStim2PKneelingLyingFF --> TT_FF
    TT_FF --> Reg["Regular"]:::mid
    TT_FF --> SF["Spawned Furniture"]:::mid

    linkStyle default stroke:#E75473,stroke-width:2px
```

---

## TT FF Table

```mermaid
graph TD
    classDef root fill:#E75473,stroke:#c03558,color:#fff,font-weight:bold
    classDef mid  fill:#475490,stroke:#2d3a6b,color:#fff
    classDef furniture fill:#C84B31,stroke:#C84B31,color:#fff

    OStimTable2PBehindFF:::root
    OStimTable2PStandingLeaningFF:::root
    OStimTable2PStandingSittingFF:::root
    TT_FF_Table["TT FF Table\n(furniture: table)"]:::furniture
    OStimTable2PBehindFF --> TT_FF_Table
    OStimTable2PStandingLeaningFF --> TT_FF_Table
    OStimTable2PStandingSittingFF --> TT_FF_Table
    TT_FF_Table --> Reg["Regular"]:::mid

    linkStyle default stroke:#E75473,stroke-width:2px
```

---

## TT FF Wall

```mermaid
graph TD
    classDef root fill:#E75473,stroke:#c03558,color:#fff,font-weight:bold
    classDef mid  fill:#475490,stroke:#2d3a6b,color:#fff
    classDef furniture fill:#C84B31,stroke:#C84B31,color:#fff
    
    OStimWall2PStandingLeaningFF:::root
    TT_FF_Wall["TT FF Wall\n(furniture: wall)"]:::furniture
    OStimWall2PStandingLeaningFF --> TT_FF_Wall
    TT_FF_Wall --> Reg["Regular"]:::mid

    linkStyle default stroke:#E75473,stroke-width:2px
```

---

## TT FFF

```mermaid
graph TD
    classDef root fill:#E75473,stroke:#c03558,color:#fff,font-weight:bold
    classDef mid  fill:#475490,stroke:#2d3a6b,color:#fff
    classDef lesbian fill:#C65D7B,stroke:#C65D7B,color:#fff

    OStim3PStandingFFF:::root
    OStim3PLyingFFF:::root
    TT_FFF["TT FFF"]:::lesbian
    OStim3PStandingFFF --> TT_FFF
    OStim3PLyingFFF --> TT_FFF
    TT_FFF --> Reg["Regular"]:::mid

    linkStyle default stroke:#E75473,stroke-width:2px
```

---

## TT FFM

```mermaid
graph TD
    classDef root fill:#E75473,stroke:#c03558,color:#fff,font-weight:bold
    classDef mid  fill:#475490,stroke:#2d3a6b,color:#fff
    classDef group fill:#7B2D8B,stroke:#7B2D8B,color:#fff

    OStim3PStandingMFF:::root
    OStim3PLyingMFF:::root
    TT_FFM["TT FFM"]:::group
    OStim3PStandingMFF --> TT_FFM
    OStim3PLyingMFF --> TT_FFM
    TT_FFM --> Reg["Regular"]:::mid
    TT_FFM --> FD["Female Dom"]:::mid
    TT_FFM --> MD["Male Dom"]:::mid
    TT_FFM --> BG["Big Guy"]:::mid
    TT_FFM --> SF["Spawned Furniture"]:::mid

    linkStyle default stroke:#E75473,stroke-width:2px
```

---

## TT FFM Bed

```mermaid
graph TD
    classDef root fill:#E75473,stroke:#c03558,color:#fff,font-weight:bold
    classDef mid  fill:#475490,stroke:#2d3a6b,color:#fff
    classDef furniture fill:#C84B31,stroke:#C84B31,color:#fff

    OStim3PLyingMFF:::root
    OStim3PStandingMFF:::root
    TT_FFM_Bed["TT FFM Bed\n(furniture: bed)"]:::furniture
    OStim3PLyingMFF --> TT_FFM_Bed
    OStim3PStandingMFF --> TT_FFM_Bed
    TT_FFM_Bed --> Reg["Regular"]:::mid

    linkStyle default stroke:#E75473,stroke-width:2px
```

---

## TT FFM Chair

```mermaid
graph TD
    classDef root fill:#E75473,stroke:#c03558,color:#fff,font-weight:bold
    classDef mid  fill:#475490,stroke:#2d3a6b,color:#fff
    classDef furniture fill:#C84B31,stroke:#C84B31,color:#fff

    OStimChair3PSittingStandingMFF:::root
    TT_FFM_Chair["TT FFM Chair\n(furniture: chair)"]:::furniture
    OStimChair3PSittingStandingMFF --> TT_FFM_Chair
    TT_FFM_Chair --> Reg["Regular"]:::mid

    linkStyle default stroke:#E75473,stroke-width:2px
```

---

## TT FFMM

```mermaid
graph TD
    classDef root fill:#E75473,stroke:#c03558,color:#fff,font-weight:bold
    classDef mid  fill:#475490,stroke:#2d3a6b,color:#fff
    classDef group fill:#7B2D8B,stroke:#7B2D8B,color:#fff

    OStim4PStandingMMFF:::root
    OStim4PLyingMMFF:::root
    TT_FFMM["TT FFMM"]:::group
    OStim4PStandingMMFF --> TT_FFMM
    OStim4PLyingMMFF --> TT_FFMM
    TT_FFMM --> Reg["Regular"]:::mid

    linkStyle default stroke:#E75473,stroke-width:2px
```

---

## TT FMM

```mermaid
graph TD
    classDef root fill:#E75473,stroke:#c03558,color:#fff,font-weight:bold
    classDef mid  fill:#475490,stroke:#2d3a6b,color:#fff
    classDef group fill:#7B2D8B,stroke:#7B2D8B,color:#fff

    OStim3PStandingMMF:::root
    OStim3PLyingMMF:::root
    TT_FMM["TT FMM"]:::group
    OStim3PStandingMMF --> TT_FMM
    OStim3PLyingMMF --> TT_FMM
    TT_FMM --> Reg["Regular"]:::mid
    TT_FMM --> FD["Female Dom"]:::mid
    TT_FMM --> MD["Male Dom"]:::mid
    TT_FMM --> BG["Big Guy"]:::mid
    TT_FMM --> SF["Spawned Furniture"]:::mid

    linkStyle default stroke:#E75473,stroke-width:2px
```

---

## TT FMM Chair

```mermaid
graph TD
    classDef root fill:#E75473,stroke:#c03558,color:#fff,font-weight:bold
    classDef mid  fill:#475490,stroke:#2d3a6b,color:#fff
    classDef furniture fill:#C84B31,stroke:#C84B31,color:#fff

    OStimChair3PSittingStandingMMF:::root
    TT_FMM_Chair["TT FMM Chair\n(furniture: chair)"]:::furniture
    OStimChair3PSittingStandingMMF --> TT_FMM_Chair
    TT_FMM_Chair --> Reg["Regular"]:::mid

    linkStyle default stroke:#E75473,stroke-width:2px
```

---

## TT FMM Bench

```mermaid
graph TD
    classDef root fill:#E75473,stroke:#c03558,color:#fff,font-weight:bold
    classDef mid  fill:#475490,stroke:#2d3a6b,color:#fff
    classDef furniture fill:#C84B31,stroke:#C84B31,color:#fff

    OStimChair3PSittingStandingMMF:::root
    TT_FMM_Bench["TT FMM Bench\n(furniture: bench)"]:::furniture
    OStimChair3PSittingStandingMMF --> TT_FMM_Bench
    TT_FMM_Bench --> Reg["Regular"]:::mid

    linkStyle default stroke:#E75473,stroke-width:2px
```

---

## TT FMMM

```mermaid
graph TD
    classDef root fill:#E75473,stroke:#c03558,color:#fff,font-weight:bold
    classDef mid  fill:#475490,stroke:#2d3a6b,color:#fff
    classDef group fill:#647C74,stroke:#647C74,color:#fff

    OStim4PStandingMMMF:::root
    OStim4PLyingMMMF:::root
    TT_FMMM["TT FMMM"]:::group
    OStim4PStandingMMMF --> TT_FMMM
    OStim4PLyingMMMF --> TT_FMMM
    TT_FMMM --> Reg["Regular"]:::mid

    linkStyle default stroke:#E75473,stroke-width:2px
```
