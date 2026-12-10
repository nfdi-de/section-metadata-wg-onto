---
layout: page
title: Simple Standard for Sharing Ontology Mappings (SSSOM)
permalink: /objective/B/standards/sssom
---

The Simple Standard for Sharing Ontology Mappings (SSSOM) is the recommended
format for entity mappings (e.g., between classes, named individuals, concepts,
predicates). Rather than creating duplicate documentation, Section Meta WG Onto
participates in the improvement of the SSSOM first-party documentation, which is
domain-agnostic:

- [Documentation](https://mapping-commons.github.io/sssom/)
- [Specification](https://mapping-commons.github.io/sssom/spec-intro/)
- [Training Material](https://mapping-commons.github.io/sssom/training/)
- [Community Use Cases](https://github.com/mapping-commons/sssom/discussions/318)
- [SSSOM videos on YouTube](https://www.youtube.com/results?search_query=sssom)
- [Discussion on WG Onto Issue Tracker](https://github.com/nfdi-de/section-metadata-wg-onto/issues/11)

### Publications

- [A Simple Standard for Sharing Ontological Mappings (SSSOM)](https://doi.org/10.1093/database/baac035)
  (initial publication in _Database_)
- [A Simple Standard for Ontological Mappings 2022: Updates of data model and outlook](https://zenodo.org/record/7672104)
  (paper and presentation at the Ontology Matching Workshop 2022)
- [A Simple Standard for Ontological Mappings 2023: Updates on data model, collaborations and tooling](https://zenodo.org/record/8202395)
  (paper and presentation at the Ontology Matching Workshop 2023)
- [A community framework for documenting, sharing, and reusing FAIR mapping specifications](https://arxiv.org/abs/2612.01680)
  (pre-print, submitted to _Scientific Data_, co-authored by Section Meta WG
  Onto)

### Key contacts in NFDI

- [Charles Tapley Hoyt](https://orcid.org/0000-0003-4423-4370) (NFDI4Chem; RWTH
  Aachen University; [@cthoyt](https://github.com/cthoyt))
- [Damien Goutte-Gattat](https://orcid.org/0000-0002-6095-8718) (NFDI4BIOIMAGE;
  German BioImaging e.V.; [@gouttegd](https://github.com/gouttegd))

Charlie created [`sssom-pydantic`](https://github.com/cthoyt/sssom-pydantic),
Damien created [`sssom-java`](https://github.com/gouttegd/sssom-java), and
together with Nico Matentzoglu (external to NFDI), they are responsible for the
SSSOM Specification and co-maintain
[`sssom-py`](https://github.com/mapping-commons/sssom-py).

### Caveats

SSSOM can be used in some cases for schema mappings, e.g., when mapping
predicates, however, SSSOM is not a generic tool for mapping schemas (e.g.,
mapping the contents of a first name and last name field in one schema to a full
name field in another).
