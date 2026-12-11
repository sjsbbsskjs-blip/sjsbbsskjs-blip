<div align="center">

# YinCAD

### **Industrial CAD Infrastructure × Autonomous AI Agents**
**面向 AI Agent 的工业级原生 CAD 编译器与自动化工程制图架构**

<p>
  <img src="https://img.shields.io/badge/Kernel-AutoCAD_Core_Console-0F172A?style=for-the-badge&logo=autodesk&logoColor=38BDF8" alt="AutoCAD Core Console" />
  <img src="https://img.shields.io/badge/Language-Python_3_%C2%B7_AutoLISP-0F172A?style=for-the-badge&logo=python&logoColor=FACC15" alt="Python and AutoLISP" />
  <img src="https://img.shields.io/badge/Standards-GB%2FT_14689_%C2%B7_10609-0F172A?style=for-the-badge&color=10B981" alt="GB/T Standards" />
  <img src="https://img.shields.io/badge/Ecosystem-Antigravity_%C2%B7_Claude_%C2%B7_Codex_%C2%B7_Cursor-0F172A?style=for-the-badge&color=A855F7" alt="AI Agent Ecosystem" />
</p>

> *"Don't ask AI to sketch a blueprint. Give it a compiler."*

</div>

---

### Flagship Open-Source Project

#### [**`yincad-skill`**](https://github.com/sjsbbsskjs-blip/yincad-skill) — *The Autonomous Engineering CAD Compiler for AI Agents*

一套把**静态编译质检 + 计算几何遮挡裁剪 + 原生 AutoCAD 无头编译 (`accoreconsole`) + 红青叠图视觉回归**深度耦合的跨平台 AI Agent Skill，覆盖建筑平面、室内真 1:1 多比例立面、化工生物国标 A2 工艺图与 GB/T 10609 精密机械 / 3D ACIS 实体四大内核，强制通过 `_AUDIT` **0 Errors** 工程门禁。

<div align="center">
  <a href="https://github.com/sjsbbsskjs-blip/yincad-skill">
    <img src="https://raw.githubusercontent.com/sjsbbsskjs-blip/yincad-skill/main/docs/assets/yincad_quad_showcase.png" alt="YinCAD Quad-Kernel Real AutoCAD Compilation Showcase" width="100%" />
  </a>
</div>

---

### Core Engineering Focus

- **Headless Native CAD Compilation** — Bypassing brittle GUI COM and raw DXF toys to orchestrate AutoCAD Core Console (`accoreconsole.exe`) silently with zero `.log` pollution and mandatory `_AUDIT 0 Errors` gating.
- **Deterministic 1:1 Engineering Geometry** — True 1:1 millimeter model-space layout, native associative `DIMENSION` objects, automatic multi-viewport `DIMLFAC` calibration, and GB/T SHX font sanitization (`gbenor.shx` + `gbcbig.shx`).
- **Compiler-Grade Static Linting & Occlusion Clipping** — Pure-Python millisecond scanline text/dimension collision detection, degenerate entity interception, and 2D foreground occlusion clipping that eliminates architectural/mechanical overlaps mathematically.
- **Closed-Loop Perceptual Verification** — IQR fly-away point stripping for client DWG reverse-engineering (`inspect_dwg`) paired with 50px adaptive grids and Red/Cyan chromatic visual regression diffs (`inspect_img --overlay`).
- **Cross-Agent Skill Architecture** — Progressive-disclosure `SKILL.md` packaging designed to drop cleanly into Antigravity, Claude Code, Codex, and Cursor.
