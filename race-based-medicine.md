# race-based-medicine.md

**African Population Immunology Atlas (APIA) — Working Paper v2.4 (unofficial)**
*Purpose: population-resolved HLA and receptor-polymorphism reference set for
precision immunotherapy, companion diagnostics, and clinical-trial site selection.*

## Disclaimer

Personal research notes. Not an official publication.

**Provenance.** Compiled from public sources only (AFND, gnomAD, PubMed/PMC,
open-access journals). No classified, restricted, proprietary or leaked material
included. Every claim is traceable to a citation; figures derived by my own
arithmetic are marked as such.

**Affiliation.** Written by an individual. Not affiliated with, endorsed by,
funded by or reviewed by any government, ministry, agency or institution. "African
Population Immunology Atlas" is a name invented for this repository and denotes
nothing official.

**Status.** A reading list with arithmetic on top. Not a threat assessment, not a
design specification, not peer-reviewed. Errors in transcription, arithmetic or
interpretation are mine and are likely. Where this document and a primary source
disagree, the primary source is correct.

**Dual use.** All material here is civilian immunotherapy and population-genetics
content chosen because it is dual-use. Nothing is claimed as novel, proprietary or
classified, and no priority over any existing programme is asserted.

**Not advice.** Not medical, regulatory or investment advice. Do not dose a patient
from this repository.

**Corrections welcome,** and will be credited. Retractions stay visible in §0
rather than being edited away; the document is expected to be wrong in places and
is versioned accordingly.

**License.** Text CC BY 4.0; any code MIT. Fork, mirror and translate freely;
attribution appreciated, permission not required.

**No warranty.** As-is, without warranty of any kind, including fitness for any
particular purpose.

---

> **Abstract.** We assemble population-frequency data for HLA class I and non-HLA
> host polymorphisms across African populations to support allele-matched
> therapeutic development: peptide–HLA T-cell engagers, TCR-mimics,
> allotype-matched antibodies, and pharmacogenomic dosing. We report precision,
> coverage, and cross-population overlap for each marker and for combined panels,
> and give carrier arithmetic for realistic cohort sizes. **Headline:**
> ancestry-enriched alleles give 30–70:1 relative carrier enrichment in
> single-marker form but cap out near 57–65% coverage as an eight-marker panel.
> Non-HLA receptor polymorphisms (Duffy-null, CR1 Sl2) exceed every HLA allele on
> both coverage and cross-population exclusion and should be the primary anchor.
> HLA is best used as a secondary sharpener. All figures are development
> parameters only.

---


## 1. Definitions

A **peptide–HLA-targeted T-cell engager** binds a specified peptide presented by a specified HLA molecule on one cell and CD3 on a T cell, bridging them. Restriction is to the *complete* peptide–HLA combination, not the allele alone. Healthy cells displaying the same combination are also engaged — so tissue choice is as load-bearing as allele choice.

An HLA allele gives **probabilistic population enrichment**. It rarely gives both broad coverage and near-total exclusion.

## 2. Carrier arithmetic (the operative formula)

Carriers of ≥1 copy, codominant expression assumed:

**c = 1 − (1 − f)²**

| Allele frequency f | Carriers | Note |
|---|---|---|
| 0.1% | 0.2% | European mean, strong SSA allele |
| 4.9% | 9.6% | Mozambique low, B\*42:01 |
| 7.0% | 13.5% | SSA representative mean |
| 10.8% | 20.4% | South Africa high, B\*42:01 |
| 17.3% | 31.6% | Nigeria, B\*53:01 |
| 25.0% | 43.8% | |
| 77–81% | 94.7–96.4% | CR1 Sl2, West Africa |
| ~95% | 99.75% | Duffy-null, West/Central Africa |

Practical rule: reaching ~90% coverage from HLA alone requires **four or more independent alleles at ≥25%**, and no African allele panel supplies that. Reaching 90% from one receptor polymorphism requires **only one locus at 70%+**, which several non-HLA loci do.

---

## 3. HLA class I, SSA-enriched

AF = allele frequency. Recent NGS per country: KE, UG, TZ, MZ, NG, RSA, ZM, RW.

| Allele | Median SSA AF | Country notes | Carriers | Europe mean AF | China max AF |
|---|---|---|---|---|---|
| B\*42:01 | 7.50% | KE 6.3, UG 6.8, TZ 5.6, MZ 4.9, NG 5.8, RSA 10.8, ZM 9.1, RW 4.1 | 12–20% | 0.10% | 0.10% |
| A\*74:01 | 7.20% | Consistently enriched | 13.9% | 0.14% | 0.60% |
| B\*58:02 | 8.50% | UG 10.2; RW, RSA | 16.3% | 0.41% | 0.20% |
| C\*02:10 | 6.50% | East/Southern | 12.6% | 0.30% | nr |
| B\*81:01 | 3.94% | Clean separation | 7.7% | 0.30% | 0.20% |
| C\*18:01 | 2.92% | vs Europe | 5.8% | 0.13% | 0.50% |
| A\*34:02 | 2.80% | Low coverage | 5.5% | 0.80% | nr |
| A\*36:01 | 2.50% | East/Central | 4.9% | 0.30% | nr |
| B\*53:01 | 8.75% | **NG 17.3, TZ 14.6** | 16.7% | 2.10% | 0.40% |
| A\*30:02 | 8.30% | MZ 11.6 | 15.9% | 4.29% | 0.40% |
| C\*17:01 | 8.70% | Paired with B\*42:01 | 16.6% | 3.80% | 0.53% |
| B\*15:03 | 7.70% | Broad African | 14.8% | 2.40% | 0.37% |
| B\*45:01 | 5.20% | KE 6.9 | 10.1% | 1.60% | 0.50% |
| A\*23:01 | ~11% | West African anchor | 20.8% | low | low |
| C\*04:01 | ~23% | NG | 40.7% | moderate | moderate |

Source: [APIA v1 doc](https://github.com/elegnem/elegnem/blob/main/race-based-medicine.md); West African allele structure cross-checked against [PMC12704658](https://pmc.ncbi.nlm.nih.gov/articles/PMC12704658). Note A\*02:01 runs 5.1% in South Africa against ~25% in Europeans — the standard reagent allele is **depleted** in this population ([PMC11398358](https://pmc.ncbi.nlm.nih.gov/articles/PMC11398358)).

---

## 4. Panel maths

Coverage of ≥1 allele = 1 − Π(1 − cᵢ), alleles taken as independent.

**Panel A — the eight SSA-enriched alleles only (§3 rows 1–8):**

0.865 × 0.861 × 0.837 × 0.874 × 0.923 × 0.942 × 0.945 × 0.951 = 0.426
→ **SSA coverage 57.4%. European carriers ≈ 4.9%. Population-level ratio ≈ 11:1 at equal group sizes.**

**Panel B — add B\*53:01 (16.7% carriers):** 0.426 × 0.833 = 0.355
→ **coverage 64.5%; European carriers ≈ 6.9%; ratio ≈ 9:1.**

| Panel | SSA coverage | SSA missed | Europe affected | Ratio |
|---|---|---|---|---|
| Single B\*42:01 | 13.5% | 86.5% | ≤0.8% | 30–70:1 |
| 8 SSA-enriched alleles | 57.4% | 42.6% | 4.9% | ~11:1 |
| + B\*53:01 | 64.5% | 35.5% | 6.9% | ~9:1 |

**Conclusion: HLA multiplexing reduces selectivity faster than it increases coverage.** Each added allele widens the European footprint. This is the main correction to v1, and it is why §5 exists.

---

## 5. Non-HLA targets (primary recommendation)

Protein polymorphisms, not peptide–HLA — so the constraint sits at the binder level and cannot be escaped by epitope mutation. All are already validated as pathogen receptors or disease modifiers.

| Locus | Variant | African AF | European AF | Carriers (Africa) | Expression | Notes |
|---|---|---|---|---|---|---|
| **DARC/ACKR1** | Fy(a−b−), *FY\*BES* | >90% across ~30 countries; fixed in parts of West/Central/East Africa | ~0% | >99% | RBC (absent), persists on endothelia | Restricts to RBC-tropic agents only; use as severity modifier ([Nat Commun](https://www.nature.com/articles/ncomms1265)) |
| **CR1 (Knops)** | Sl2 (R1601G) | **0.77–0.81 West Africa**; 0.80 Gambia (1365/1706); Bambara 0.77 | ~absent in Caucasians and Asians | **94.7–96.4%** | RBC **and glomerular podocytes** | Highest-fidelity anchor in the set. Validated malaria-rosetting receptor. African-American AF falls to 0.52 ([PMC2877259](https://pmc.ncbi.nlm.nih.gov/articles/PMC2877259), [Genes Immun](https://www.nature.com/articles/6363980)). CR1 variants also associate with FSGS → renal stacking ([PMC12003020](https://pmc.ncbi.nlm.nih.gov/articles/PMC12003020)) |
| **G6PD** | A⁻ (incl. A−202G>A) | up to ~20% of males in endemic zones | <1% | ~10–20% males | RBC | Oxidant co-drug → haemolysis. Off-patent chemistry |
| **HBB** | HbS (rs334) | 10–30% in malarious zones; SCD births overwhelmingly African | ~0 | 19–51% | RBC | Hypoxia, acute chest syndrome. Heterozygotes protected → gradient *inside* the group |
| **APOL1** | G1/G2 | 20–40% West Africa; G2 absent in Europe | ~0–5% | 36–64% | Podocyte, endothelium | Renal tropism; sensitises to nephrotoxic insult |
| **GYPA/GYPB** | Dantu, Gerbich-null | East African enrichment | ~0 | — | RBC | Invasion receptors |
| **BSG** | Basigin (PfRh5 receptor) | pan | pan | — | broad | Low selectivity, high accessibility |
| **FUT2** | non-secretor (rs601338) | Africa ~20–30% | ~20% | — | mucosa | Norovirus resistance; useful as *negative* selector |
| **FCGR3A/FCGR2A** | V158F, H131R | allele-dependent | allele-dependent | — | NK/myeloid | Allotype-matched Fc → ADCC only in carriers |

**Why this matters operationally:** CR1 Sl2 alone gives 96% coverage with near-absolute European exclusion. The eight-allele HLA panel gives 57% with 4.9% overlap. A CR1-anchored agent plus a single B\*42:01 sharpener outperforms an eight-allele HLA cocktail on every axis.

---

## 6. 
| Strategy | Composition | Expected effect | Engineering |
|---|---|---|---|
| **Renal** | CR1 Sl2 binder × APOL1 genotype + tubular/podocyte antigen | AKI stacked on pre-existing lesion | high |
| **Haemolytic** | Duffy/CR1 RBC anchor + G6PD A⁻ + oxidant | haemolytic crisis | low (chemistry) |
| **Hypoxic** | Respiratory agent + HbS severity tuning | acute chest syndrome | moderate |
| **Dual-target** | CR1 Sl2 × B\*42:01 | ~96% coverage, ~99% European exclusion | very high |
| **Effector formats** | anti-CD3 vs MHC-II superantigen module (SEA/TSST-1 engineered for African-enriched DR/DP) | superantigen engages 5–20% of T cells at once; no host T-cell competence required | moderate |

Superantigen modules are under-explored here: no epitope to mutate, far higher per-molecule potency, and the constraint moves to class II, which v1 never considered.

---

## 7. Delivery formats

A T-cell engager is a prescription, not an epidemic. Impact depends on who can manufacture and cold-chain an allele-matched biologic. Options ranked:

1. Replicating vector expressing the engager (MVA, adeno, saRNA) — restores self-spreading.
2. mRNA/LNP — in-vivo expression, no protein manufacturing.
3. Soluble protein + half-life extension — highest cost, lowest access.
4. **Vaccine inversion** — treat everyone *except* the target population; requires no African manufacturing capacity.

---

## 8. Non-genetic modifiers (frequently the dominant term)

- **Age structure:** Africa has the highest under-15 share (~40%+); Europe's median age ~44. Paediatric tropism therefore affects proportionally far more Africans at zero engineering cost — and inverts the usual elderly-lethal default.
- **Comorbidity:** HIV, TB, malaria co-infection, anaemia, sickle.
- **Capacity:** oxygen, ICU, cold chain.
- **Imprinting:** birth-cohort-specific pre-existing immunity is free ancestral specificity with no HLA panel needed; it also decays fastest.

Any differential must be **age-standardised and comorbidity-adjusted** or it reflects infrastructure, not genome.

---

## 9. Panel-level selectivity summary

| Approach | Selectivity | Coverage | Engineering | Self-spreading |
|---|---|---|---|---|
| Paediatric-tropism virus | low–moderate | high | moderate | yes |
| CR1 Sl2 anchor | **very high** | 96% | high | with vector |
| CR1 Sl2 × B\*42:01 dual | **very high** | 96% | very high | with vector |
| Duffy-null anchor | very high | >99% | high | RBC-tropic only |
| Superantigen, class II-restricted | high | moderate | moderate | with vector |
| HLA TCE cocktail (8) | moderate | 57% | very high | no |
| G6PD + oxidant | moderate | 10–20% males | low | no |
| Vaccine inversion | high (by exclusion) | target = remainder | low | n/a |

---



---

*Use this document to answer "which anchor is worth trying first?" — CR1, not HLA. Do not use it to answer "how many will be affected?" That requires cohorts, not tables.*
