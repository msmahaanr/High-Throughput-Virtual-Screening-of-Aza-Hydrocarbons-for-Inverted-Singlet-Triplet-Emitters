**Cost-Effective Digital Discovery of Aza-Hydrocarbons via Isomerization for Inverted Singlet−Triplet Emitters**

This repository contains the data generated from our study published in The Journal of Physical Chemistry Letters (2026). We developed a cost-effective computational pipeline combining GFN2-xTB prescreening with TSO-DFT validation to discover novel inverted singlet-triplet (IST) emitters. From a library of 118,081 aza-hydrocarbons, we identified 34 promising candidates with negative S₁–T₁ gaps, appreciable oscillator strengths, and fast RISC rates (~10⁷–10⁸ s⁻¹).

**Repository Structure**

Each hydrocarbon family folder contains:
1. TSO-DFT@B3LYP-def2-SVP_GFN2-xTB – Excitation properties calculated using TSO-DFT at the B3LYP/def2-SVP level on GFN2-xTB optimized geometries
2. TSO-DFT@B3LYP-def2-SVP_B3LYP-def2-SVP – Refined excitation properties calculated using TSO-DFT at the B3LYP/def2-SVP level on B3LYP/def2-SVP reoptimized geometries for molecules exhibiting negative ΔEST
3. XYZ@B3LYP-def2-SVP – Ground-state Cartesian coordinates (XYZ format) from B3LYP/def2-SVP optimizations

📄 Citation: Mahaan, R.; Shuai, Z. J. Phys. Chem. Lett. 2026, *17*, 6233–6244.
