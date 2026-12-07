```markdown
# Definition (peptide–HLA-targeted T-cell engager)

A peptide–HLA-targeted T-cell engager is a bispecific protein drug that binds a specified peptide presented by a specified human leukocyte antigen (HLA) molecule on one cell and CD3 on a T cell. By bridging the two cells, it activates the T cell, which can release cytotoxic and inflammatory molecules against the peptide–HLA-bearing cell.

The agent is HLA-restricted because it acts only where its chosen peptide is presented by its chosen HLA allele. Its selectivity therefore depends on the full peptide–HLA combination, not on the HLA allele alone. If healthy cells display the same combination, they can also be attacked.

An HLA allele can act as a strong probabilistic population discriminator. What it usually cannot provide is both near-complete population coverage and near-perfect exclusion of other populations.

For example, using the table’s `HLA-B*42:01` figures (updated with 2025–2026 high-resolution NGS data):

* **Sub-Saharan Africa allele frequency:** typically 6–8% (range ~4.9–10.8% across recent large East/West/Southern cohorts), corresponding to approximately 12–20% carriers
* **European allele frequency:** ≤0.1–0.4% in filtered high-quality datasets, corresponding to approximately ≤0.2–0.8% carriers
* **Carrier-frequency ratio:** commonly 30–70+:1 depending on exact comparison groups

With equally sized SSA and European groups and a representative SSA AF of ~7%:

$$
\frac{13.5}{13.5 + 0.2} \approx 98.5\%
$$

Approximately 98.5% of `HLA-B*42:01` carriers would come from the SSA group under equal group sizes. That is strong statistical discrimination.

However, precision and population coverage are different:

| Property                          | `HLA-B*42:01` example (updated) |
| --------------------------------- | ------------------------------: |
| Precision under equal group sizes |              Approximately 98+% |
| SSA population covered            |              Approximately 12–20% |
| SSA population missed             |              Approximately 80–88% |
| European population affected      |               Approximately ≤0.8% |

Precision also depends on the populations’ relative sizes. If the screened population were 10% SSA and 90% European, the same frequencies would produce lower precision (often still >85–90% under realistic modern SSA AFs). At 1% SSA and 99% European, precision falls substantially.

For a peptide–HLA engager, there is a second distinction: the allele can statistically select carriers, but the drug binds the complete peptide–HLA complex. Biological targeting therefore requires both the allele and presentation of the chosen peptide.

**The accurate statement is:**

> An HLA allele can provide strong probabilistic enrichment for ancestry-associated populations, sometimes with very high specificity between selected comparison groups. It rarely provides both broad coverage of the target population and complete exclusion of other populations, and a peptide–HLA therapeutic additionally requires presentation of the target peptide.

That statistical enrichment is exactly why the table has genuine dual-use significance.

**Data note (2025–2026 expansion):** The tables below incorporate the original AFND-derived medians (Gold/Silver, two-field, n≥100) and are expanded with high-resolution full-length NGS data from recent large cohorts, especially:
- Rosario et al. / related 2025–2026 work: >1,000 individuals from Kenya (n≈375), Uganda (n≈338), Tanzania (n≈89), Mozambique (n≈82), Nigeria (n≈139).
- Eastern/Southern African Class I diversity analyses (Kenya, Rwanda, Uganda, Zambia, South Africa/RSA).
- Complementary large South African Black donor-registry haplotype analyses.

These confirm high intra-African diversity, refine country-level frequencies, identify novel alleles, and support the original discrimination patterns while improving resolution. AF = allele frequency; Approx. carriers ≈ 1−(1−f)². Europe/China maxima remain low for the strongest SSA markers.

## Sub-Saharan Africa

| Tier          | HLA allele                                                                     | Median SSA AF (AFND) | Recent NGS / country notes (2025–2026)                          | Approx. carriers (typical) | Europe max. AF | China max. AF | Best use                                 |
| ------------- | ------------------------------------------------------------------------------ | -------------------: | --------------------------------------------------------------- | -------------------------: | -------------: | ------------: | ---------------------------------------- |
| Strong        | [B*42:01](https://www.allelefrequencies.net/hla6002a.asp?all_name=B%2A42%3A01) |                7.50% | Overall ~6.2%; KE ~6.3%, UG ~6.8%, TZ ~5.6%, MZ ~4.9%, NG ~5.8%; RSA ~10.8%, Zambia ~9.1%, Rwanda ~4.1% |                   12–20% |          0.10% |         0.10% | Best single allele for both comparisons; cleanest combined-Africa signal |
| Strong        | [A*74:01](https://www.allelefrequencies.net/hla6002a.asp?all_name=A%2A74%3A01) |                7.20% | Consistent SSA enrichment in available high-res data            |                      13.9% |          0.14% |         0.60% | Broad backup for both comparisons        |
| Strong        | [B*58:02](https://www.allelefrequencies.net/hla6002a.asp?all_name=B%2A58%3A02) |                8.50% | High in East/Southern (e.g. UG ~10.2%; prominent in Rwanda, RSA) |                      16.3% |          0.41% |         0.20% | East and Southern Africa                 |
| Strong        | [C*02:10](https://www.allelefrequencies.net/hla6002a.asp?all_name=C%2A02%3A10) |                6.50% | Supported in East/Southern datasets                             |                      12.6% |          0.30% | None reported | East and Southern Africa, fewer datasets |
| Strong        | [B*81:01](https://www.allelefrequencies.net/hla6002a.asp?all_name=B%2A81%3A01) |                3.94% | Clean separation maintained                                     |                       7.7% |          0.30% |         0.20% | Clean separation, lower coverage         |
| Strong        | [C*18:01](https://www.allelefrequencies.net/hla6002a.asp?all_name=C%2A18%3A01) |                2.92% | Particularly useful vs Europe                                   |                       5.8% |          0.13% |         0.50% | Particularly useful against Europe       |
| Strong        | [A*34:02](https://www.allelefrequencies.net/hla6002a.asp?all_name=A%2A34%3A02) |                2.80% | Consistent but low coverage                                     |                       5.5% |          0.80% | None reported | Consistent but low coverage              |
| Strong        | [A*36:01](https://www.allelefrequencies.net/hla6002a.asp?all_name=A%2A36%3A01) |                2.50% | East and Central emphasis                                       |                       4.9% |          0.30% | None reported | East and Central Africa, low coverage    |
| China-focused | [A*30:02](https://www.allelefrequencies.net/hla6002a.asp?all_name=A%2A30%3A02) |                8.30% | MZ ~11.6% (top A allele in that cohort)                         |                      15.9% |          4.29% |         0.40% | Best coverage-first choice against China |
| China-focused | [C*17:01](https://www.allelefrequencies.net/hla6002a.asp?all_name=C%2A17%3A01) |                8.70% | Frequently paired with B*42:01                                  |                      16.6% |          3.80% |         0.53% | High coverage, European overlap          |
| China-focused | [B*15:03](https://www.allelefrequencies.net/hla6002a.asp?all_name=B%2A15%3A03) |                7.70% | Broad African marker; high in several Southern/East sets        |                      14.8% |          2.40% |         0.37% | Broad African marker                     |
| China-focused | [B*45:01](https://www.allelefrequencies.net/hla6002a.asp?all_name=B%2A45%3A01) |                5.20% | KE ~6.9% (top B allele in Kenya NGS)                            |                      10.1% |          1.60% |         0.50% | Moderate African coverage                |
| China-focused | [B*53:01](https://www.allelefrequencies.net/hla6002a.asp?all_name=B%2A53%3A01) |                8.75% | High coverage: NG ~17.3%, TZ ~14.6%                             |                      16.7% |          4.33% |         1.00% | High coverage, less exclusive            |

## North Africa and combined Africa

| HLA allele                                                                     | Median NAF AF | NAF datasets | Median SSA AF | Recent notes / Cross-Africa floor | Approx. carriers at floor | Europe max. AF | China max. AF | Best use                            |
| ------------------------------------------------------------------------------ | ------------: | -----------: | ------------: | --------------------------------- | ------------------------: | -------------: | ------------: | ----------------------------------- |
| [B*42:01](https://www.allelefrequencies.net/hla6002a.asp?all_name=B%2A42%3A01) |         7.45% |            2 |         7.50% | New NGS supports ~6% overall SSA; NAF still limited (Mali high, Tunisia low) → floor ~6–7.5% |                     12–14% |          0.10% |         0.10% | Cleanest combined-Africa candidate¹ |
| [B*15:03](https://www.allelefrequencies.net/hla6002a.asp?all_name=B%2A15%3A03) |         5.70% |            2 |         7.70% | Supported in recent Southern/East data |                     11.1% |          2.40% |         0.37% | Combined Africa versus China        |
| [B*45:01](https://www.allelefrequencies.net/hla6002a.asp?all_name=B%2A45%3A01) |         2.80% |            3 |         5.20% | KE enrichment confirmed           |                      5.5% |          1.60% |         0.50% | Moderate choice for both            |
| [A*34:02](https://www.allelefrequencies.net/hla6002a.asp?all_name=A%2A34%3A02) |         1.90% |            4 |         2.80% | Clean, low coverage               |                      3.8% |          0.80% | None reported | Clean, low coverage                 |
| [A*36:01](https://www.allelefrequencies.net/hla6002a.asp?all_name=A%2A36%3A01) |         1.10% |            3 |         2.50% | Very specific                     |                      2.2% |          0.30% | None reported | Very specific, low coverage         |
| [A*23:01](https://www.allelefrequencies.net/hla6002a.asp?all_name=A%2A23%3A01) |         9.40% |            3 |         8.90% | NG ~11.9% in recent NGS           |                     17.0% |          6.20% |         1.50% | High coverage, China-focused        |
| [B*53:01](https://www.allelefrequencies.net/hla6002a.asp?all_name=B%2A53%3A01) |         9.10% |            2 |         8.75% | Very high in NG/TZ NGS            |                     16.7% |          4.33% |         1.00% | High coverage, China-focused        |
| [A*30:02](https://www.allelefrequencies.net/hla6002a.asp?all_name=A%2A30%3A02) |         3.65% |            4 |         8.30% | MZ ~11.6%                         |                      7.2% |          4.29% |         0.40% | Stable NAF-versus-China candidate   |
| [A*68:02](https://www.allelefrequencies.net/hla6002a.asp?all_name=A%2A68%3A02) |         5.50% |            3 |         7.00% | Elevated in multiple African sets |                     10.7% |         12.90% |         1.00% | China-focused only                  |

## India versus Europe and China

| HLA allele                                                                     | Median India AF | Indian datasets | Recent notes (2025 NGS / large registries) | Approx. carriers | Europe max. AF | China max. AF | Best use                             |
| ------------------------------------------------------------------------------ | --------------: | --------------: | ------------------------------------------ | ---------------: | -------------: | ------------: | ------------------------------------ |
| [A*02:11](https://www.allelefrequencies.net/hla6002a.asp?all_name=A%2A02%3A11) |           8.75% |               2 | Confirmed elevated in recent Indian NGS and large donor sets |            16.7% |          0.42% |         0.50% | Best candidate for both comparisons  |
| [B*40:06](https://www.allelefrequencies.net/hla6002a.asp?all_name=B%2A40%3A06) |          12.08% |               2 | High coverage maintained; among top B alleles in new Indian data |            22.7% |          3.12% |         5.50% | High coverage, mainly Europe-focused |
| [C*07:06](https://www.allelefrequencies.net/hla6002a.asp?all_name=C%2A07%3A06) |           2.60% |               3 | Clean secondary                            |             5.1% |          0.40% |         0.88% | Clean secondary candidate for both   |
| [B*51:06](https://www.allelefrequencies.net/hla6002a.asp?all_name=B%2A51%3A06) |           1.88% |               2 | Very clean, low coverage                   |             3.7% |          0.04% |         0.50% | Very clean, low coverage             |
| [B*35:13](https://www.allelefrequencies.net/hla6002a.asp?all_name=B%2A35%3A13) |           1.00% |               1 | Highly specific, limited evidence          |             2.0% |          0.01% |         0.10% | Highly specific, limited evidence    |
| [A*03:01](https://www.allelefrequencies.net/hla6002a.asp?all_name=A%2A03%3A01) |           7.38% |               2 | India versus China only                    |            14.2% |         31.30% |         3.01% | India versus China only              |
| [B*08:01](https://www.allelefrequencies.net/hla6002a.asp?all_name=B%2A08%3A01) |           4.91% |               2 | India versus China only                    |             9.6% |         18.20% |         1.40% | India versus China only              |
| [A*03:02](https://www.allelefrequencies.net/hla6002a.asp?all_name=A%2A03%3A02) |           1.08% |               2 | Low-coverage China-focused                 |             2.1% |          2.82% |         0.50% | Low-coverage China-focused option    |
| [A*24:07](https://www.allelefrequencies.net/hla6002a.asp?all_name=A%2A24%3A07) |           1.49% |               2 | India versus Europe only                   |             3.0% |          0.20% |        10.30% | India versus Europe only             |
| [B*15:25](https://www.allelefrequencies.net/hla6002a.asp?all_name=B%2A15%3A25) |           1.08% |               2 | India versus Europe only                   |             2.1% |          0.37% |         8.70% | India versus Europe only             |
| [B*15:18](https://www.allelefrequencies.net/hla6002a.asp?all_name=B%2A15%3A18) |           2.24% |               2 | India versus Europe only                   |             4.4% |          1.48% |         9.19% | India versus Europe only             |

### Additional insights from newest studies (2025–2026)

- **East Africa (KE/UG/TZ):** Shared high-frequency alleles include A*02:01:01 (>12%), C*06:02:01 (>16%). Top B alleles vary by country (e.g., B*45:01 in Kenya, B*58:02 in Uganda, B*53:01 in Tanzania).
- **Mozambique:** A*30:02:01 (~11.6%), B*58:01:01 (~10.4%), C*04:01:01 (~15.9%).
- **Nigeria:** A*23:01:01 (~11.9%), B*53:01:01 (~17.3%), C*04:01:01 (~23.7%).
- **Southern Africa (RSA/Zambia):** Elevated B*42:01 and related haplotypes (often with C*17:01 and A*30:01).
- Novel alleles continue to be discovered (dozens reported across Class I and II), underscoring the value of full-length NGS.
- No single allele achieves both high SSA coverage and near-zero off-target rates in Europe/China. Multi-allele panels remain preferable for any practical enrichment strategy.
- Biological requirement unchanged: peptide presentation is mandatory for engager activity.

### Footnotes

1. B*42:01’s NAF median is based on Mali Bandiagara at 13.8% and Tunisia at 1.1%; it is not a Maghreb-wide estimate. Recent NGS is still sparse for broad North Africa.
2. **AF** means allele frequency, the percentage of HLA gene copies carrying the allele.
3. **Approx. carriers** (=1−(1−f)²), where f is allele frequency.
4. Regional medians use positive Gold/Silver AFND datasets, two-field typing and (n≥100), supplemented by 2025–2026 NGS country-level data.
5. Europe and China columns show the highest positive two-field AFND frequency with (n≥100), including all quality tiers (largely unchanged by the newest African-focused studies).
6. **Cross-Africa floor** is the smaller of the NAF and SSA medians (or recent NGS equivalents); it avoids over-weighting the larger SSA dataset collection.
7. **None reported** means no positive dataset met the filters, not proven biological absence.
8. AFND North Africa includes parts of Mali and Sudan. [AFND geographic definitions](https://www.allelefrequencies.net/datasets.asp)
9. Indian evidence remains concentrated in certain states/datasets and is not fully India-wide; recent large registry and single-centre NGS studies support the listed patterns.
10. Newest primary sources: full-length NGS of >1,000 East/West African individuals (Rosario et al. and related 2025–2026 publications) and high-resolution Class I diversity analyses of Eastern and Southern African populations (2025). These should be consulted for exact counts, haplotypes, and supplementary tables. AFND remains the central aggregator.

**Summary recommendation:** The expanded data strengthen confidence in the original strong SSA markers (especially B*42:01, B*58:02, selected A and C alleles) while quantifying country-level variation. For peptide–HLA engagers, statistical enrichment is real and sometimes very high between selected groups, but coverage is partial and peptide presentation is an absolute additional requirement.
```
