# Independent Tests of AI Models for Biology and Medicine: Peer-Reviewed Studies, 2018 to 2026

40 peer-reviewed studies in which others than the makers tested AI models for biology and medicine. Each row has the study's PubMed ID, DOI, journal and year, which models of our list it tested, and what came out, only as far as the abstract of the paper says it.

## Version 2.1.0 adds one study

December 28, 2026: PRIME (`10.1186/s12864-026-12976-5`), a test by Los Alamos National Laboratory of ESM-2 and ESM-C on mutation sites kept out of training. Nothing else changed.

## Version 2.0.0 corrects version 1.0.0

Please use version 2.0.0 or later. Version 1.0.0 listed 50 entries. On December 26, 2026 we compared every summary with the abstract of its paper and found that:

- summaries said more than the abstracts do, and one (DeepSeek, `10.1038/s41591-025-03727-2`) said the opposite. All of them are rewritten.
- studies were listed under models they had not tested, some of them older than the model. A model is named now only where the study tested it.
- 11 entries were not outside tests and are gone: five reporting guidelines or tools (CONSORT-AI, SPIRIT-AI, DECIDE-AI, TRIPOD+AI, PROBAST), three opinion pieces, two studies by a model's own makers (Flamingo-CXR, ArteraAI) and one paper without an abstract to check against.

The summaries were written by AI and compared with the abstracts by AI. Where it matters, read the paper.

## Check it yourself (Python 3.9+, standard library only)

```bash
python3 verify_audits.py --summary   # counts by year and model, offline
python3 verify_audits.py             # every PubMed ID and DOI against Europe PMC
```

## The studies

| Year | Study | Journal | PMID | DOI | Models of our list it tested |
|---|---|---|---|---|---|
| 2024 | PoseBusters: physical validity and generalisation of docking methods | Chem Sci | [38425520](https://europepmc.org/article/MED/38425520) | `10.1039/d3sc04185a` | DiffDock |
| 2026 | CASP16 assessment of protein complex prediction | Proteins | [41170922](https://europepmc.org/article/MED/41170922) | `10.1002/prot.70068` | AlphaFold 3 |
| 2026 | CASP16 assessment of nucleic acid structure prediction | Proteins | [41165252](https://europepmc.org/article/MED/41165252) | `10.1002/prot.70072` | AlphaFold 3 |
| 2025 | FoldBench: benchmark of all-atom structure prediction | Nat Commun | [41345395](https://europepmc.org/article/MED/41345395) | `10.1038/s41467-025-67127-3` | AlphaFold 3; Boltz-1; Chai-1; Protenix |
| 2026 | Evaluation of Boltz-2 structure and binding affinity prediction | J Chem Theory Comput | [42579383](https://europepmc.org/article/MED/42579383) | `10.1021/acs.jctc.6c01334` | Boltz-2 |
| 2026 | Boltz-2 binding classification of virtual screening hits | J Chem Inf Model | [41592323](https://europepmc.org/article/MED/41592323) | `10.1021/acs.jcim.5c02630` | Boltz-2 |
| 2026 | AlphaFold 3 and Boltz-2 on PROTAC and molecular glue complexes | Arch Pharm (Weinheim) | [41831109](https://europepmc.org/article/MED/41831109) | `10.1002/ardp.70225` | AlphaFold 3; Boltz-2 |
| 2024 | AlphaFold 3 complexes for predicting mutation effects on binding | J Chem Inf Model | [39116039](https://europepmc.org/article/MED/39116039) | `10.1021/acs.jcim.4c00976` | AlphaFold 3 |
| 2026 | OpenCRISPR-1 genome and prime editing compared with Cas9 | Genome Med | [42192532](https://europepmc.org/article/MED/42192532) | `10.1186/s13073-026-01682-2` | OpenCRISPR-1 |
| 2025 | Deep learning versus simple baselines for perturbation prediction | Nat Methods | [40759747](https://europepmc.org/article/MED/40759747) | `10.1038/s41592-025-02772-6` | scGPT; Geneformer |
| 2025 | Zero-shot evaluation of single-cell foundation models | Genome Biol | [40251685](https://europepmc.org/article/MED/40251685) | `10.1186/s13059-025-03574-x` | Geneformer; scGPT |
| 2026 | Pretraining data size and diversity in single-cell foundation models | Nat Methods | [42265208](https://europepmc.org/article/MED/42265208) | `10.1038/s41592-026-03120-y` | others |
| 2025 | BindCraft for generative design of peptide binders | ACS Chem Biol | [41251237](https://europepmc.org/article/MED/41251237) | `10.1021/acschembio.5c00774` | BindCraft |
| 2024 | AlphaMissense performance by protein group and structural context | Sci Data | [38744964](https://europepmc.org/article/MED/38744964) | `10.1038/s41597-024-03327-8` | AlphaMissense |
| 2024 | AlphaMissense and rare variant association with common disease | Eur J Hum Genet | [39097650](https://europepmc.org/article/MED/39097650) | `10.1038/s41431-024-01675-y` | AlphaMissense |
| 2024 | Structural modelling of ion channels with AlphaFold2 and others | Channels (Austin) | [38445990](https://europepmc.org/article/MED/38445990) | `10.1080/19336950.2024.2325032` | AlphaFold 2; RoseTTAFold; ESMFold |
| 2025 | Testing whether co-folding models learn protein-ligand physics | Nat Commun | [41053181](https://europepmc.org/article/MED/41053181) | `10.1038/s41467-025-63947-5` | AlphaFold 3; RoseTTAFold All-Atom |
| 2026 | Open-source co-folding models on antibody-antigen complexes | mAbs | [43018143](https://europepmc.org/article/MED/43018143) | `10.1080/19420862.2026.2760737` | AlphaFold 3; Protenix; ESMFold |
| 2026 | Benchmark of 10 deep learning RNA structure prediction methods | Nucleic Acids Res | [42635124](https://europepmc.org/article/MED/42635124) | `10.1093/nar/gkag813` | AlphaFold 3; Boltz-1 |
| 2023 | Genomic deep learning models and personal transcriptome variation | Nat Genet | [38036790](https://europepmc.org/article/MED/38036790) | `10.1038/s41588-023-01574-w` | Enformer |
| 2023 | Deep neural networks predicting personal gene expression from DNA | Nat Genet | [38036778](https://europepmc.org/article/MED/38036778) | `10.1038/s41588-023-01524-6` | Enformer |
| 2021 | External validation of the Epic Sepsis Model (38,455 hospitalizations) | JAMA Intern Med | [34152373](https://europepmc.org/article/MED/34152373) | `10.1001/jamainternmed.2021.2626` | others |
| 2024 | Randomized trial of LLM access and physician diagnostic reasoning | JAMA Netw Open | [39466245](https://europepmc.org/article/MED/39466245) | `10.1001/jamanetworkopen.2024.40969` | others |
| 2025 | Randomized trial of GPT-4 assistance in clinical management reasoning | Nat Med | [39910272](https://europepmc.org/article/MED/39910272) | `10.1038/s41591-024-03456-y` | others |
| 2023 | MASAI randomized trial of AI-supported mammography screening | Lancet Oncol | [37541274](https://europepmc.org/article/MED/37541274) | `10.1016/s1470-2045(23)00298-x` | MASAI Mammography AI |
| 2025 | PRAIM observational study of AI in German mammography screening | Nat Med | [39775040](https://europepmc.org/article/MED/39775040) | `10.1038/s41591-024-03408-6` | others |
| 2026 | Runs N' Poses: generalisation of protein-ligand cofolding | Nat Struct Mol Biol | [42103936](https://europepmc.org/article/MED/42103936) | `10.1038/s41594-026-01797-5` | AlphaFold 3; Boltz-1; Chai-1; Protenix |
| 2024 | Demographic bias in computational pathology models | Nat Med | [38641744](https://europepmc.org/article/MED/38641744) | `10.1038/s41591-024-02885-z` | UNI |
| 2021 | Site-specific signatures in digital histology deep learning | Nat Commun | [34285218](https://europepmc.org/article/MED/34285218) | `10.1038/s41467-021-24698-1` | others |
| 2025 | Data-poisoning attacks on medical large language models | Nat Med | [39779928](https://europepmc.org/article/MED/39779928) | `10.1038/s41591-024-03445-1` | others |
| 2024 | Large language models in simulated clinical decision-making | Nat Med | [38965432](https://europepmc.org/article/MED/38965432) | `10.1038/s41591-024-03097-1` | others |
| 2025 | DeepSeek models on clinical decision support tasks | Nat Med | [40267970](https://europepmc.org/article/MED/40267970) | `10.1038/s41591-025-03727-2` | others |
| 2019 | Racial bias in a population health management algorithm | Science | [31649194](https://europepmc.org/article/MED/31649194) | `10.1126/science.aax2342` | others |
| 2021 | Underdiagnosis bias in chest X-ray AI | Nat Med | [34893776](https://europepmc.org/article/MED/34893776) | `10.1038/s41591-021-01595-0` | others |
| 2023 | CASP15 assessment of protein-ligand complex prediction | Proteins | [37795762](https://europepmc.org/article/MED/37795762) | `10.1002/prot.26601` | others |
| 2020 | Hidden stratification in medical imaging machine learning | Proc ACM Conf Health Inference Learn | [33196064](https://europepmc.org/article/MED/33196064) | `10.1145/3368555.3384468` | others |
| 2026 | PRIME: protein language models on unseen mutation sites of the SARS-CoV-2 spike | BMC Genomics | [42215857](https://europepmc.org/article/MED/42215857) | `10.1186/s12864-026-12976-5` | others |
| 2020 | Systematic review of 232 COVID-19 prediction models | BMJ | [32265220](https://europepmc.org/article/MED/32265220) | `10.1136/bmj.m1328` | others |
| 2020 | Systematic review of deep learning versus clinicians in imaging | BMJ | [32213531](https://europepmc.org/article/MED/32213531) | `10.1136/bmj.m689` | others |
| 2018 | Generalisation of a chest X-ray pneumonia model across hospitals | PLoS Med | [30399157](https://europepmc.org/article/MED/30399157) | `10.1371/journal.pmed.1002683` | others |

## More

- 40 model-against-model tables: `data/head_to_head_comparisons.csv`, and at https://newscience.ac/compare
- Cite: [`10.5281/zenodo.25651927`](https://doi.org/10.5281/zenodo.25651927) (all versions)
- The same list, kept current: https://newscience.ac/audits (`GET https://newscience.ac/api/v1/audits`)
- What happened to drugs and methods after their papers: https://newscience.ac/after-the-paper
- What AI did for each drug in human trials: https://newscience.ac/ai-designed-drugs (`10.5281/zenodo.25650586`)

License: CC BY 4.0.
## Companion Open Datasets and Live Alerts (NewScience)

- **Announced Clinical Trial Readouts (306 results, 169 drugs):** [newscience.ac/outcomes](https://newscience.ac/outcomes?utm_source=github&utm_medium=repo) | [GitHub](https://github.com/founden-bot/clinical-trial-readouts) | [Zenodo DOI 10.5281/zenodo.25668741](https://doi.org/10.5281/zenodo.25668741)
- **AI-Designed Drugs Primary-Source Attribution (38 of 141 AI-designed):** [newscience.ac/ai-designed-drugs](https://newscience.ac/ai-designed-drugs?utm_source=github&utm_medium=repo) | [GitHub](https://github.com/founden-bot/ai-designed-drugs-clinical-evidence)
- **FDA PDUFA Decision Calendar (82 waiting, 26 decided):** [newscience.ac/pdufa-calendar](https://newscience.ac/pdufa-calendar?utm_source=github&utm_medium=repo) | [GitHub](https://github.com/founden-bot/pdufa-calendar)
- **FDA Complete Response Letters (339 applications, 454 letters):** [newscience.ac/complete-response-letters](https://newscience.ac/complete-response-letters?utm_source=github&utm_medium=repo) | [GitHub](https://github.com/founden-bot/fda-complete-response-letters)
- **After the Paper (what happened after landmark drug and AI-bio papers):** [newscience.ac/after-the-paper](https://newscience.ac/after-the-paper?utm_source=github&utm_medium=repo)
- **Free weekly email alerts (up to 5 drugs or FDA dates):** click **Follow by email** on any page. For same-day alerts, full 8-dataset CSV/JSON downloads, sourced dossiers on all 731 drugs, and API keys/webhooks, see [Researcher Pro ($49/mo) and Institutional Feed ($299/mo)](https://newscience.ac/pricing?utm_source=github&utm_medium=repo).
- **MCP Server (11 read-only tools, no API key required):** `https://newscience.ac/api/mcp`
