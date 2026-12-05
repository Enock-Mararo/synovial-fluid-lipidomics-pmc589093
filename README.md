# Synovial Fluid Lipid Remodeling in RA and OA (PMC5890938)

- **Live HTML Report:** [View via GitHub Pages](https://enock-mararo.github.io/synovial-fluid-lipidomics-pmc589093/PMC5890938_RA_OS_Sf.html)
- **Repository HTML File:** [PMC5890938_RA_OS_Sf.html](PMC5890938_RA_OS_Sf.html)

## Paper Source

- **PubMed Central:** [PMC5890938](https://pmc.ncbi.nlm.nih.gov/articles/PMC5890938/)
- **Cohort:** Human synovial fluid untargeted LC-MS profiling across rheumatoid arthritis (RA), osteoarthritis (OA), and healthy controls (small group sizes, including RA n = 3 and Healthy n = 5).

## Source File

- **Workbook:** NIHMS954572-supplement-2.xlsx (kept locally rather than re-uploaded).
- **Tabs parsed:**
  - Supp Table 2: Pre-filtered volcano features (|FC| > 2, p < 0.05) across RA vs. Healthy and OA vs. Healthy, with 15 ppm METLIN candidate matches and IMPaLA pathway tables.
  - Supp Table 3 and Supp Table 4: High-AUC (> 0.9) METLIN candidate lists for OA vs. Healthy (91 rows) and RA vs. Healthy (118 rows).

## Why This Analysis Was Done

This screen tests whether synovial fluid lipid remodeling in inflammatory (RA) and degenerative (OA) joint disease mirrors or diverges from skeletal muscle and plasma ageing benchmarks (MTBLS12824 and old-vs-young cohorts). Ordering synovial fluid headgroups to match the skeletal muscle layout sets a baseline for interpreting upcoming old-vs-young murine synovial fibroblast lipidomics (4 old vs. 3 young) alongside OA-grade synovial fluid (PMC6646055).

## Caveats

- NIHMS954572-supplement-2.xlsx contains MS1 15 ppm METLIN candidate hits rather than MS/MS-confirmed species, so one m/z peak often expands into multiple isomer rows.
- Supp Table 2 exports pre-filtered features only; # denotes subset Benjamini-Hochberg adjusted p < 0.10 after collapsing by m/z, not a full-lipidome FDR or Wilcoxon class test.

## Figures

### High-AUC (>0.9) METLIN Lipid Candidate Breakdown
![PMC5890938 High-AUC Lipid Categories](figures/PMC5890938_AUC09_lipid_categories.png)

### Synovial Fluid Headgroup Dot Plot (Skeletal Muscle Order)
![PMC5890938 Headgroup Dot Plot (Muscle Order)](figures/PMC5890938_Headgroup_DotPlot_MuscleOrder_660dpi.jpg)
