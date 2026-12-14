---
layout: default
title: "MeaningSpace: Keep Every Word, Load Only the Meaning — paper"
description: "Paper (draft v0.4, 2026-12-15) by Koji Okuda. MS4: a lossless conversational memory whose meaning layer is written during the conversation, with crystallization that calls no language model."
citation_title: "MeaningSpace: Keep Every Word, Load Only the Meaning — A lossless conversational memory whose meaning layer is written during the conversation — three levels of vectors over a line-numbered log, crystallization without a language model, and a future axis"
citation_authors:
  - "Okuda, Koji"
citation_date: "2026/12/15"
citation_doi: "10.5281/zenodo.25202748"
citation_institution: "SubtractLab"
citation_pdf: "/papers/meaningspace-okuda-2026-v0.4.pdf"
---

<script type="application/ld+json">
{
 "@context": "https://schema.org",
 "@type": "ScholarlyArticle",
 "@id": "https://doi.org/10.5281/zenodo.25202748",
 "headline": "MeaningSpace: Keep Every Word, Load Only the Meaning",
 "name": "MeaningSpace: Keep Every Word, Load Only the Meaning — A lossless conversational memory whose meaning layer is written during the conversation — three levels of vectors over a line-numbered log, crystallization without a language model, and a future axis",
 "author": {
  "@type": "Person",
  "@id": "https://subtractlab.com/#koji-okuda",
  "name": "Koji Okuda",
  "identifier": "https://orcid.org/0009-0003-9251-8455",
  "sameAs": [
   "https://orcid.org/0009-0003-9251-8455",
   "https://www.wikidata.org/wiki/Q142259383"
  ],
  "affiliation": {
   "@id": "https://subtractlab.com/#subtractlab"
  }
 },
 "publisher": {
  "@id": "https://subtractlab.com/#subtractlab"
 },
 "datePublished": "2026-12-15",
 "version": "0.4",
 "inLanguage": "en",
 "license": "https://creativecommons.org/licenses/by/4.0/",
 "identifier": [
  {
   "@type": "PropertyValue",
   "propertyID": "DOI",
   "value": "10.5281/zenodo.25202748"
  },
  {
   "@type": "PropertyValue",
   "propertyID": "DOI (concept)",
   "value": "10.5281/zenodo.24388335"
  }
 ],
 "sameAs": [
  "https://doi.org/10.5281/zenodo.25202748",
  "https://zenodo.org/records/25202748",
  "https://www.wikidata.org/wiki/Q142259391"
 ],
 "url": "https://subtractlab.com/papers/meaningspace.html",
 "encoding": {
  "@type": "MediaObject",
  "contentUrl": "https://subtractlab.com/papers/meaningspace-okuda-2026-v0.4.pdf",
  "encodingFormat": "application/pdf"
 },
 "keywords": [
  "AI memory",
  "LongMemEval",
  "conversational memory",
  "LLM agents",
  "MeaningSpace"
 ],
 "about": {
  "@type": "SoftwareApplication",
  "name": "MeaningSpace",
  "url": "https://subtractlab.com/meaningspace"
 },
 "hasPart": [
  {
   "@type": "CreativeWork",
   "name": "AI Native Groupware: a dated design record",
   "sameAs": "https://doi.org/10.5281/zenodo.24388288"
  },
  {
   "@type": "CreativeWork",
   "name": "Threshold Skills: a dated design record",
   "sameAs": "https://doi.org/10.5281/zenodo.24388292"
  },
  {
   "@type": "CreativeWork",
   "name": "Progress Map: a dated design record",
   "sameAs": "https://doi.org/10.5281/zenodo.24388290"
  },
  {
   "@type": "CreativeWork",
   "name": "MeaningSpace: a dated design record",
   "sameAs": "https://doi.org/10.5281/zenodo.24388285"
  }
 ]
}
</script>

# MeaningSpace: Keep Every Word, Load Only the Meaning

**A lossless conversational memory whose meaning layer is written during the conversation — three levels of vectors over a line-numbered log, crystallization without a language model, and a future axis**

Koji Okuda · SubtractLab · ORCID [0009-0003-9251-8455](https://orcid.org/0009-0003-9251-8455)

Draft v0.4 — 2026-12-15 — not peer reviewed

- **PDF:** [meaningspace-okuda-2026-v0.4.pdf](/papers/meaningspace-okuda-2026-v0.4.pdf)
- **DOI:** [10.5281/zenodo.25202748](https://doi.org/10.5281/zenodo.25202748) (all versions: [10.5281/zenodo.24388335](https://doi.org/10.5281/zenodo.24388335))
- **Design record of MS4:** [github.com/subtractlab/meaningspace-ms4](https://github.com/subtractlab/meaningspace-ms4)
- **Every answer of the December 2026 comparison:** [Results](/meaningspace-benchmark-2026-12.html)
- Earlier versions: [v0.3 PDF](/papers/meaningspace-okuda-2026-v0.3.pdf), DOI [10.5281/zenodo.24895350](https://doi.org/10.5281/zenodo.24895350) · [v0.2 PDF](/papers/meaningspace-okuda-2026-v0.2.pdf), DOI [10.5281/zenodo.24388336](https://doi.org/10.5281/zenodo.24388336)

## Abstract

Assistants that work with a person every day forget everything between sessions. The common remedies either summarize the history and discard the original, or reload and search the raw history on every question. **MeaningSpace** is a local memory layer that takes a third path: the full conversation log is kept as an immutable, line-numbered *ground* (CIT), and a *meaning layer* is placed on top of it, every unit of which carries an outcome (*decided / overturned / open*) and the line addresses it came from.

Version 0.3 of this report described the third generation of the system (MS3), in which a language model re-read each finished conversation to cut it into sections and write their summaries. This version describes the fourth generation, **MS4** (in use since 2026-12-12), which removes that step. In MS4 the assistant itself marks where the topic changes while the conversation is still going on: each reply ends with one line naming the current topic (a *talk line*), and when the topic changes it writes a short closing record of the section it just left — the outcome, what was decided, what went wrong and what went right. Crystallization then only collects those records; it calls no language model. Retrieval runs on three levels of vectors — one per talk line, one per turn, and one per line of the log (*row*) — and returns original lines with their addresses. A *landing* step reads the result as present, past and future, where the future is a small, editable axis of vision, projects and tasks.

We report: (1) crystallization in MS4 made 0 language-model calls in 119 of 119 successful runs (2026-12-13 to 2026-12-15), with a median of 4.55 s per conversation, against about 180–205 s and 0.43–1.28 M tokens per conversation in MS3 — about 40 times faster, with tokens reduced to zero; (2) on the public benchmark **LongMemEval-S (all 500 questions, one run)**, MS4 answered **78.8 % (394/500)** with 0 language-model tokens spent on building memory, a Claude Haiku 5.5 answerer and a Claude Sonnet 5.5 judge using the official grading prompt; LongMemEval-S is a public benchmark [Wu et al. 2025], so readers can set this figure against other systems under conditions they choose; (3) the measurements of v0.3 on MS3, kept unchanged. A design for who/where tags and several users, dated 2026-12-15, is given in its own section and is not yet running. All data come from one builder.

## Cite

Okuda, K. (2026). *MeaningSpace: Keep Every Word, Load Only the Meaning — A lossless conversational memory whose meaning layer is written during the conversation — three levels of vectors over a line-numbered log, crystallization without a language model, and a future axis* (Draft v0.4). SubtractLab. https://doi.org/10.5281/zenodo.25202748

## Design records

- AI Native Groupware: a dated design record — [10.5281/zenodo.24388288](https://doi.org/10.5281/zenodo.24388288)
- Threshold Skills: a dated design record — [10.5281/zenodo.24388292](https://doi.org/10.5281/zenodo.24388292)
- Progress Map: a dated design record — [10.5281/zenodo.24388290](https://doi.org/10.5281/zenodo.24388290)
- MeaningSpace: a dated design record — [10.5281/zenodo.24388285](https://doi.org/10.5281/zenodo.24388285)

---

[Back to MeaningSpace](https://subtractlab.com/meaningspace)
