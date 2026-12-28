# HPO integration in CALIGO — detailed research notes

## Establish LIRICAL feasibility and evaluate patient-specific gene prioritization

## Finished when
- [x] Install LIRICAL 2.4.2, Java 17 and Exomiser 2406 GRCh38 reference resources on OMICS.
- [x] Implement reproducible installation, reference validation and automatic resource download retries.
- [x] Validate patient-specific HPO mappings against the installed HPO ontology release of 2026-12-09.
- [x] Verify patient identity and corresponding singleton SNV/indel VCF pairing through existing VariantPiper manifests.
- [x] Execute combined phenotype and genotype analysis through CALIGO's existing Snakemake and SLURM infrastructure.
- [x] Extract disease rankings, phenotype likelihood ratios, genotype likelihood ratios and listed variant evidence.
- [x] Establish initial variant-level overlap against existing CALIGO prioritized results.
- [x] Complete a multi-patient pilot covering eight eligible patients with one to six HPO terms and one missing-HPO control.
- [x] Quantify patient-specific gene overlap with the curated 44-gene DSD panel.
- [x] Verify independent execution reproducibility and summarize initial scientific findings.

## Completed activities

- Establish an isolated CALIGO HPO development workspace and implement the optional LIRICAL installation procedure (2026-12-21).
- Install and validate LIRICAL and the required reference databases on OMICS (2026-12-21).
- Complete the first combined HPO and VCF analysis through the lirical_only Snakemake target (2026-12-22).
- Implement reusable evidence parsing and independent variant-overlap benchmarking (2026-12-22).
- Investigate phenotype and genotype evidence independently and evaluate existing CALIGO exclusion criteria (2026-12-22).
- Validate 25 HPO term assignments and verify eight eligible patient–VCF pairings (2026-12-22).
- Submit the multi-patient LIRICAL pilot using the existing CALIGO SLURM controller (2026-12-22).
- Confirm successful completion of all eight patient analyses and all 24 expected report files (2026-12-23).
- Quantify DSD gene-panel overlap and phenotype-supported shortlist reduction across the pilot cohort (2026-12-23).
- Confirm identical phenotype-supported panel gene sets across three patients with identical recorded HPO profiles (2026-12-23).
- Establish reproducibility across two independent executions of the same pilot sample (2026-12-23).

## Experimental findings

- Successfully completed eight patient analyses in 22 minutes and 20 seconds of controller elapsed time using two concurrent analyses.
- Reduced the exploratory phenotype-supported DSD gene shortlist from 44 genes to an average of 18.75 genes.
- Observed a mean hypothetical gene-panel reduction of 57.39%, ranging from 50.00% to 72.73%.
- Identified six curated DSD genes consistently absent from the extracted LIRICAL gene results.
- Identified seven DSD genes with positive phenotype evidence across every pilot patient.
- Identified additional combined phenotype and genotype-supported genes outside the curated panel in six of eight patients.
- Confirmed identical 22-gene phenotype-supported panel shortlists across three patients with identical HPO profiles, with pairwise Jaccard similarity of 1.00.
- Achieved 98.91% exact allele matching against CALIGO in the initial variant-level experiment, matching 14,434 of 14,593 unique LIRICAL-listed alleles.
- Confirmed that 45 LIRICAL-listed alleles overlapped existing tiered candidates in the initial sample, although none were associated with positive phenotype likelihood evidence.
- Demonstrated that a highly phenotype-supported disease model can be associated exclusively with matched Tier 0 alleles under the historical CALIGO thresholds.

## Reproducibility assessment

Two independent runs of the same pilot sample produced the following results.

- 6,395 identical disease–gene associations.
- Zero differences in reconstructed phenotype likelihood ratios.
- Zero differences in genotype and composite likelihood ratios.
- Zero differences in post-test probabilities within a numerical relative tolerance of 1e-10.
- Identical disease rankings, including the top five and top ten.
- Identical listed variant evidence.
- Identical 102 TSV data rows.

## Milestone completion decision

LIRICAL is technically feasible and reproducible within CALIGO for the tested samples. Patient-specific phenotype evidence can be extracted independently from combined phenotype and genotype runs.

Retain the complete curated DSD gene panel during subsequent development. Use phenotype information as an additional candidate prioritization mechanism.

Avoid hard gene exclusion based on absent or weak phenotype evidence, given incomplete representation of curated genes and variable phenotyping completeness.

Preserve the distinction between disease-level evidence, gene-level support and individual variant evidence.

The observed 57.39% gene shortlist reduction is an exploratory feasibility result. Diagnostic sensitivity, causal variant retention and reduction in clinical review workload remain unvalidated.

## Integrate optional phenotype-informed prioritization into CALIGO

## Finished when
- [x] Implement the independently executable lirical_only Snakemake target.
- [x] Reuse existing CALIGO SLURM submission, preflight and resource management infrastructure.
- [x] Implement patient-specific phenotype mapping and manifest-based VCF resolution.
- [x] Implement reusable LIRICAL JSON and TSV evidence parsing.
- [x] Validate disease identifier matching and reconstruct phenotype likelihood ratios.
- [x] Implement exact chromosome, position, REF and ALT matching, including chromosome-prefix normalization.
- [x] Implement an independent lirical_benchmark target that reuses completed LIRICAL results.
- [x] Implement initial synthetic parser and benchmarking tests.
- [ ] Investigate unmatched alleles and implement robust equivalent allele and indel normalization.
- [ ] Investigate consistently unrepresented DSD genes, gene aliases and disease-model coverage.
- [ ] Distinguish phenotype-supported, evaluated without positive support and unrepresented genes.
- [ ] Establish individual variant evidence eligibility and prevent automatic promotion of every allele listed for a disease.
- [ ] Implement configurable phenotype-informed review prioritization for up to five eligible candidates.
- [ ] Integrate LIRICAL as an optional component of the standard CALIGO workflow.
- [ ] Preserve original SNV_TIER, SNV_INHERITANCE and all existing candidates without duplication.
- [ ] Retain standard CALIGO results for missing HPO information, unmatched samples or failed LIRICAL execution.
- [ ] Provide explicit status and warning flags for unavailable or unsuccessful phenotype analysis.
- [ ] Add regression tests for enabled, disabled, missing-HPO and failed-analysis configurations.

## Completed activities

- Implement standalone LIRICAL Snakemake execution and SLURM integration (2026-12-22).
- Implement reusable disease evidence parsing and variant-level overlap benchmarking (2026-12-22).
- Validate the implementation through successful multi-patient execution (2026-12-23).

## Implementation decision

Reuse the independently validated LIRICAL infrastructure within the standard CALIGO analysis.

Keep benchmarking optional and independently executable.

Maintain existing genetic tier assignments and introduce phenotype evidence as a separate review-prioritization dimension.

Do not finalize the default clinical ranking policy before evaluating candidate retention and displacement.

## Integrate HPO evidence into the existing clinical report

## Finished when
- [ ] Display phenotype-informed prioritization within the existing CALIGO variant table.
- [ ] Display associated disease names, disease ranks and relevant phenotype evidence.
- [ ] Distinguish disease-level, gene-level and exact allele-level associations.
- [ ] Display up to five eligible phenotype-supported candidates according to the selected review strategy.
- [ ] Preserve all unmatched variants and original tier-based sorting options.
- [ ] Provide clinician-accessible phenotype filtering and sorting.
- [ ] Handle missing HPO information and unsuccessful LIRICAL runs transparently.
- [ ] Synchronize IGV variant selection with the integrated review ordering.
- [ ] Align TSV export with the HTML review ordering.
- [ ] Validate consistency across HTML, TSV and IGV outputs.

## Design decision

Maintain a single clinician-facing variant review workflow.

Avoid introducing an additional phenotype-specific report tab that requires clinicians to manually reconcile independent candidate lists.

Do not force five promoted variants when fewer candidates satisfy the eligibility criteria.

## Benchmark phenotype-informed prioritization and candidate retention

## Finished when
- [x] Establish initial CALIGO candidate counts and tier distribution.
- [x] Implement independent phenotype and genotype evidence extraction.
- [x] Establish initial exact allele overlap against existing CALIGO results.
- [x] Quantify exploratory DSD gene-panel overlap across eight eligible patients.
- [x] Evaluate phenotype-supported gene sets across different HPO profile sizes.
- [x] Investigate initial Tier 0 findings and existing exclusion criteria.
- [x] Verify reproducibility of the underlying LIRICAL execution.
- [ ] Compare original and phenotype-informed variant review rankings across representative patients.
- [ ] Compare global top-five promotion, within-tier prioritization and protected Tier 1 prioritization.
- [ ] Quantify displacement of existing Tier 1 findings.
- [ ] Evaluate retention of known causal variants and molecularly diagnosed cases where available.
- [ ] Quantify additional candidate recovery and changes in clinician review burden.
- [ ] Assess phenotype-supported findings outside the existing curated DSD panel.
- [ ] Evaluate sensitivity to incomplete and overlapping HPO terms.
- [ ] Validate missing-HPO fallback and failed-analysis behavior.
- [ ] Evaluate the separate CADD threshold revision independently to distinguish its effects from phenotype prioritization.
- [ ] Recommend and document the default phenotype-informed prioritization strategy.

## Completed activities

- Complete initial variant-level overlap benchmarking (2026-12-22).
- Investigate Tier 0 exclusion criteria for a phenotype-supported disease model (2026-12-22).
- Complete exploratory eight-patient gene-panel overlap and reproducibility assessment (2026-12-23).

## Evaluation criteria

Prioritize diagnostic sensitivity, retention of genetically important findings, reproducibility and clinically meaningful reductions in review workload.

Avoid selecting a prioritization strategy solely because it produces the smallest candidate list.

## Finalise documentation, report regeneration and production integration

## Finished when
- [ ] Document LIRICAL installation, software versions and reference database requirements.
- [ ] Document patient phenotype mapping, ontology validation and VCF pairing requirements.
- [ ] Document standalone execution, benchmarking and integrated CALIGO configurations.
- [ ] Document the selected phenotype-informed prioritization strategy and supporting validation evidence.
- [ ] Document missing-data handling, fallback behavior and known limitations.
- [ ] Define eligibility criteria for regenerating existing reports.
- [ ] Update CALIGO README and Read the Docs documentation.
- [ ] Consolidate the experimental methodology, findings and reproducibility assessment in CodeNote under the LIRICAL HPO pilot research note.
- [ ] Review regression tests and preserve benchmark evidence.
- [ ] Prepare the HPO integration pull request once validated.
- [ ] Record any outstanding external review or integration dependencies separately.
- [ ] Finalise the research summary and record the production integration decision.

## Contingency period

Reserve 05–15 January 2027 for supervisor feedback, validation follow-up, unexpected implementation issues and review dependencies.
