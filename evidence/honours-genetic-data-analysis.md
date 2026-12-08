# Honours research: analysing a 5-year genetic dataset on wild stingless bee nests

- **Employer / dates:** University of Sydney, Honours research, 2022 (dataset 2017–2022). Published as first author: Xia, E. et al. (2025), Austral Entomology, 64(3), e70014.
- **NSW capabilities (rough level):** Think and Solve Problems (Intermediate–Adept); Project Management (Intermediate, research and analysis); Technology (Intermediate); Communicate Effectively (Intermediate, written and graphs)
- **Skills / keywords:** data management, data analysis, integrating complex datasets, long-term monitoring data, genetic data, microsatellite genotyping, DNA barcoding (COI), species identification, Excel, GeneMapper, R, Fisher's exact test, statistics, probability of identity, graphs, data visualisation, scientific writing, first-author publication, conservative scoring of ambiguous data

## Situation
Two Australian stingless bee species, *Tetragonula carbonaria* and *T. hockingsi*, look almost identical and nest in the same forest. Little was known about how often their colonies change queens, get taken over by another colony, or die. Answering that needed long-term genetic data, because you can't see a queen change from outside the nest.

## Task
Build and analyse a long-term dataset to work out queen turnover, nest takeovers (usurpation), colony death and queen lifespan in wild nests of both species.

## Action
- Together with colleagues, collected about 1,000 bee samples from 58 wild stingless bee nests over 5 years of research (sampling in 2017, 2018, 2019 and 2022).
- Compiled the raw genetic data in Excel and visualised it in GeneMapper.
- Genotyped 12 workers per colony per sampling year at 8 microsatellite markers, and worked out the genotypes of each colony's queen and her mate from the worker genotypes.
- Identified species by DNA barcoding (COI sequencing), because the two species can't be reliably told apart by sight. All colonies were sequenced in the first year (n = 53) and the final year (n = 40), and colonies showing a queen change were sequenced in between (n = 21 in 2018, n = 17 in 2019).
- Combined the two datasets (genotypes and species IDs) to compare each nest across three sampling intervals and score it into one of five categories: no queen change, nest inherited by a daughter queen, nest inherited by a granddaughter queen, takeover by a colony of the same species, or takeover by the other species.
- Calculated the probability that a takeover could go undetected (probability of identity, ≤0.004 for both species), to show the method was reliable.
- Where the data were ambiguous (six nests in the final, 35-month interval), scored them conservatively as natural queen turnovers rather than takeovers, so the results didn't overstate takeovers.
- Estimated typical queen lifespan, using only colonies where daughter-queen turnovers were continuous.
- Ran Fisher's exact tests in R to compare the two species: which was more likely to take over the other's nests, whether colonies of each species were equally likely to survive the 5 years, and whether the species mix in the forest changed between 2017 and 2022.
- Analysed species composition, colony mortality and queen longevity, and presented the results in graphs.

## Result
- Turned a complex, multi-year dataset into clear findings on queen turnover, nest takeovers, colony death and queen lifespan in both species.
- Published as first author in Austral Entomology (2025).
- First Class Honours.
