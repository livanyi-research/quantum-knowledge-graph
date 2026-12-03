# Quantum Knowledge Graph 1.0

## Moduljegyzék / Module Index

**Version / Verzió:** 0.1 · 2026-12-03

Forrás / Source: `quantum-knowledge-graph-main.zip`.

## Projekt / Project

- [Interaktív tudásgráf / Interactive knowledge graph](https://livanyi-research.github.io/quantum-knowledge-graph/)
- [Forráskód / Source code](index.html)
- [Projektleírás / Project description](README.md)

## 1. Kvantumalapok / Quantum Foundations

| Node ID | Magyar | English |
|---|---|---|
| `linear` | Lineáris algebra | Linear algebra |
| `operator` | Operátorok és mérés | Operators and measurement |
| `gates` | Kvantumkapuk és rotációk | Quantum gates and rotations |
| `entanglement` | Összefonódás és rendszerek | Entanglement and systems |

## 2. Kvantumkémia / Quantum Chemistry

| Node ID | Magyar | English |
|---|---|---|
| `molecule` | Molekula és elektronok | Molecule and electrons |
| `hamilton` | Hamilton-operátor | Hamiltonian operator |
| `jordan` | Jordan–Wigner és Pauli-tagok | Jordan–Wigner and Pauli terms |
| `vqe` | VQE – H₂ / LiH | VQE – H₂ / LiH |
| `water` | Víz – H₂O | Water – H₂O |
| `ice` | Jég – hidrogénkötések | Ice – hydrogen bonds |
| `diamond` | Gyémánt – kristályrács | Diamond – crystal lattice |

## 3. Hidrogénkötés és rezgések / Hydrogen Bonds and Vibrations

| Node ID | Magyar | English |
|---|---|---|
| `hydrogen` | Hidrogénkötés – kölcsönhatás | Hydrogen-bond interaction |
| `potential` | Potenciál és egyensúly | Potential and equilibrium |
| `vibration` | Rezgések és kvantálás | Vibrations and quantization |
| `wavefunction` | Hullámfüggvény és sűrűség | Wave function and density |

## 4. Meglévő részletes modul / Existing detailed module

- [Tetraéderes geometria – víz, jég és gyémánt / Tetrahedral geometry – water, ice and diamond](modul-tetraeder-viz-gyemant.md)
- [Vízmolekula ábrája / Water molecule illustration](vizmolekula.png)
- Kapcsolódó csomópontok / Related nodes: `water`, `ice`, `diamond`.

A modul tartalmazza a 109,47°-os ideális tetraéderes szöget, a víz 104,5°-os kötésszögét és egy tervezett energiaminimum-vizsgálatot.

The module includes the ideal tetrahedral angle of 109.47°, the water bond angle of 104.5°, and a proposed energy-minimum study.

## 5. Gráfkapcsolatok / Graph connections

Az irányok a forráskód sorrendjét követik, nem feltétlenül fizikai ok-okozati viszonyok. / Directions follow source-code ordering and do not necessarily imply physical causation.

- `linear` → `operator` → `gates` → `entanglement`
- `molecule` → `hamilton` → `jordan` → `vqe`
- `hydrogen` → `potential` → `vibration` → `wavefunction`
- `operator` → `hamilton` (subtle)
- `wavefunction` → `hamilton` (subtle)
- `vibration` → `molecule` (subtle)
- `molecule` → `water`
- `water` → `ice`
- `water` → `diamond` (subtle)
- `vibration` → `water`

## 6. Állapot és hiányok / Status and gaps

- 15 csomópont, 16 kapcsolat, 3 témakör / 15 nodes, 16 connections, 3 tracks.
- A csomópontok forrásellenőrzésre váró vázlatok / Nodes are drafts pending original-source verification.
- `MENTESI_JEGYZEK.md` és `research-inbox.md`: hivatkozott, de az archívumban hiányzó fájlok / Referenced files absent from the archive.
- Az eredeti modulszámok nem találhatók a forrásban / Original module numbers are not present in the source.
- Önálló Python- vagy notebook-fájl nincs az archívumban / No standalone Python or notebook files are present in the archive.

## 7. Következő lépések / Next steps

- [ ] Eredeti modulok visszakeresése / Recover original modules.
- [ ] Hiányzó archívumfájlok helyreállítása / Restore missing archive files.
- [ ] Képletek és kísérletek ellenőrzése / Validate equations and experiments.
- [ ] H₂ és LiH kísérletek archiválása / Archive H₂ and LiH experiments.
- [ ] A víz kötésszögének energiafüggése – tervezett kísérlet / Water bond-angle energy dependence – proposed experiment.
- [ ] Új kutatási irányként a folyékony víz hidrogénkötés-dinamikája 37 °C-on / Proposed research direction: liquid-water hydrogen-bond dynamics at 37 °C.

---
Quantum Knowledge Graph 1.0 – Research and Education
