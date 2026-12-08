
![Shot_1](media/Banner.png)

# re-ALPHA

**Half-Life Alpha 0.52 reverse engineering / decompilation project** — focused on reconstructing the early GoldSrc-era engine code.

> **Status:** Released
> 
> **Build:** Visual Studio **2026** (MSVC **v145**)  
> **Primary target:** `enginegl.exe`

---

## What this is?

re-ALPHA is a reverse engineering + decompilation effort targeting **Half-Life Alpha 0.52**. The goal is to rebuild a readable, maintainable codebase that matches the original engine behavior closely.

---

## Notes

Remove the Opengl32.dll packaged with the Half-Life Alpha or else it won't work!

Bugs from original Half-Life Alpha is not fixed purposefully. Such as, VIS issues, flashing decals, NPC movement issues etc...

However there are some minor fixes, such as: Fixing save/load system, console/text scaling issue when HUD is on

---

## Scope / Targets

| Component | Purpose | Status |
|---|---|---|
| **enginegl.exe** | OpenGL engine | **Decomped** |
| **engine.exe** | Software engine | Planned |
| **hl.dll** | Game/server-side logic | **Decomped** |


---

## Tools

We also created tools for Half-Life Alpha:

| Tool           | Purpose         | Notes |
|----------------|-----------------|-------|
| **StudioMDL.exe** | MDL Compiler     |  ✅     |
| **MDLDec.exe**    | MDL Decompiler   |    ✅   |


## Credits

- Project author: **reBlackShadow**

---


Shots:

![Shot_1](media/Shot1.png)
![Shot 2](media/Shot2.png)
![Shot 3](media/Shot3.png)
![Shot 4](media/Shot4.png)


