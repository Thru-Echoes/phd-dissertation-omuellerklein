# What the Record Leaves Out: Decisions, Silences, and Voices in AI-Assisted Environmental Science

The PhD dissertation of Oliver Muellerklein, filed with the Department of Environmental Science, Policy, and
Management at the University of California, Berkeley, in December 2026. Each chapter's code, data, and decision log
are in its own repository. This repository gives the abstract, links the chapters, and holds the decision log of the
dissertation as a whole.

## Abstract

Until late 2022, the AI tools used in research were each built for one job, and researchers made the analytical decisions. Large language models (LLMs) changed this with the introduction of ChatGPT. A single autonomous model can now write the code, choose the statistical method, interpret the results, and then validate the results all on its own. Decisions that researchers once wrote into their methods now exist in the non-persistent model context of a running language model, and often cannot be regenerated. This is analogous to research in environmental science, where field conditions cannot be replicated and the bottleneck has moved from collecting data to analyzing and interpreting them. LLMs now also search, summarize, and synthesize the published literature. Thus, a decision missing from one paper may become an unstated premise of the next paper. Further, the ways research is documented do not record these decisions. This dissertation asks how AI can be brought into the production of knowledge in a way that researchers can understand and verify. I identify three choices that shape findings and that a researcher cannot see, quantify each one, and show how to make it visible and transparent.

First, in Chapter 1, I asked whether the published record lets a reader tell which decisions were made by AI and which by the researchers. I surveyed environmental science researchers at UC Berkeley, audited 92 environmental science papers that used LLMs, and analyzed 288 archived versions of their journals' AI-use policies. The model's tasks were fully described in 70 of 92 papers (76%), whereas which decisions came from the model were fully documented in only 14 (15%). None of the journals' policies asked which decisions were made by AI. Of the 78 papers whose journal had an AI-use requirement, 59 met everything the requirement asked for, and only 11 of those fully documented which decisions came from the LLM. Current disclosure requirements cannot make AI-assisted research traceable. I designed a five-part record of each consequential decision that supplies what disclosure leaves out, applied it to this dissertation, and recommend that journals and reporting-guideline groups adopt it.

Second, in Chapter 2, I asked where the environmental language of S&P 500 companies retreated and where it held as the US presidency changed, and whether such a comparison across sources can be made so that it does not depend on one run of the analysis. No study to date had compared how companies' earnings calls and sustainability reports changed from one US president to the next. From Biden's term to Trump's second, the change in companies' spoken and written environmental language moved in different directions. The environment's share of sustainability reports stayed about the same while its share of earnings calls fell by half (3.7% to 1.9% of passages). Climate change as a global problem, a subject shared by the language of the Obama and Biden administrations, made up half of the decline on the calls. In sustainability reports, the term ESG (environmental, social, and governance) was used three quarters less often. I call this pattern, selective by record, by subject, and by vocabulary, *selective silence*. Environmental language on the calls overall more than doubled from Obama's second term to Trump's first, although Trump said as little about the environment then as in his second term. I argue that the campaign against ESG and what the second administration has done, including ending several clean-energy tax credits early, help explain the difference. To compare subjects across sources, I developed REAP (Reproducible Embedding via Averaged Projection), the first method to combine a reference map that is stable across random seeds with the projection of other sources onto that map and a screening step for fit. On a fixed reference map, what a source leaves out can be counted along with what it includes. Thus, REAP is used to identify instances of selective silence and semantic compression.

Third, in Chapter 3, we asked whether public discourse about a group can be trusted to carry what the group itself says. Creating a reference map of over a decade of public discourse about generative AI and art and then projecting artists' own perspectives onto the map, we found semantic compression of artists' voices in the public conversation. We found that 94.9% of the language passages from 252 artists were assigned to two of 20 topics of public discourse, despite artists having a much wider and more nuanced set of perspectives than those represented in the public space. Fifteen topics, which held 58.2% of the public passages, received no artist passage, and six of those topics were about artists or artists' rights. Put plainly, artists are largely missing from the public conversation about how generative AI affects them. Further, all 252 of the artists' passages on their perspectives on issues of ownership were assigned to one topic about aesthetic authenticity, where artists who would freely license their work to generative AI sat beside artists who rejected property frameworks altogether. The concentration persisted when we matched public passages to the writing style of the survey answers, showing that this pattern was not an effect of how artists write.

Together, the results show that a record can look complete and still leave out what a reader needs, and that what is missing shows only when the record is compared with something outside it. Papers described what their models did but rarely recorded which decisions the models made. Companies' written sustainability reports gave the environment as large a share as before, while their spoken earnings calls halved it. Public discourse about generative AI and art had six topics about artists or their rights, and not one passage from its primary stakeholders, the artists themselves, was assigned to any of them. Anyone who treats one record as the whole picture, whether a researcher, an agency, or an LLM, reasons from what was left in. In AI-assisted research, what the record leaves out most are the decisions. A reader can reproduce every number in such a study without knowing who chose the method behind it. Reproducibility is necessary but no longer sufficient. The decision is the next part of the scientific record and needs a new layer for documentation. As science rapidly evolves toward an autonomous agentic future, every reader, human or machine, will depend on the record of who decided what, and science will only be as trustworthy as that record.

## Chapters

| Chapter | Title | Repository |
|---|---|---|
| 1 | AI use is disclosed but its decisions are not: an audit of environmental science papers and journal policies | [github.com/Thru-Echoes/llm-decision-records-audit](https://github.com/Thru-Echoes/llm-decision-records-audit) |
| 2 | Selective silence: the environmental language of S&P 500 companies from Obama to Trump | [github.com/Thru-Echoes/selective-silence-sp-500](https://github.com/Thru-Echoes/selective-silence-sp-500) |
| 3 | When Algorithms Meet Artists: Semantic Compression and Stakeholder Marginalisation in Public AI-Art Discourse (2013-2025) | [github.com/AArtist1/When-Algorithms-Meet-Artists](https://github.com/AArtist1/When-Algorithms-Meet-Artists), with its decision log in `trace_logs/` |

Software used by the chapters:

- REAP (Reproducible Embedding via Averaged Projection), version 0.2.0:
  [github.com/Thru-Echoes/REAP](https://github.com/Thru-Echoes/REAP), doi:10.5281/zenodo.21198427.
- TRACE, the open-source protocol and tools with which the decisions were logged:
  [github.com/Thru-Echoes/TRACE](https://github.com/Thru-Echoes/TRACE), doi:10.5281/zenodo.21711455.

## The decision log

`log/` holds the decision log of the dissertation as a whole: the plan, the chapters, the introduction and discussion, and the reviews of the drafts, recorded as the work was done with
[TRACE](https://github.com/Thru-Echoes/TRACE), an open-source protocol for recording decision provenance. Each entry
records a step or decision, who proposed it (the author or an AI model), and who accepted or revised it. The log is
readable by people and by software, and `log/README.md` describes its form and how entries are selected.

## Citation

Cite the dissertation as given in `CITATION.cff` (GitHub shows it under "Cite this repository").

## License

CC BY 4.0.
