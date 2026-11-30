---
title:  "Czech Core Metadata Model: From Specification to Metadata"
categories: [Open Mic Session, Open Mic]
excerpt: "How the Czech Core Metadata Model for research data was built from requirements in Dataspecer, the tools around it, and a piveau-based catalogue as a first step towards RDF-native metadata publishing."
---

On Friday 27 November 2026 [Michal Med](https://kbss.felk.cvut.cz/web/team#michal-med) held an Open Mic session with the topic \"Czech Core Metadata Model: From Specification to Metadata\".

{% include video id="LzP0nObrJps" provider="youtube" %}

The recording is also available [on YouTube](https://youtube.com/live/LzP0nObrJps).

##### Abstract

The Czech Core Metadata Model (CCMM) is a metadata model for describing research datasets in the Czech national open science infrastructure, developed with the EOSC CZ Metadata Working Group. Its version 2.0.0 was released on 1 October 2026. The talk followed a journal paper in preparation: how the requirements were gathered, why existing profiles were not enough, how the model was designed in Dataspecer, and which tools help to publish and transform CCMM metadata.

###### Requirements

A metadata model for research data has to meet two sets of requirements at once. The FAIR Guiding Principles and EOSC policies give 12 requirements on a metadata model, such as persistent identifiers with their scheme, harvestable records, controlled vocabularies identified by IRIs, qualified links and provenance. The research communities add 21 more, collected by the National Library of Technology (NTK) in a 2024 survey of 82 researchers from 26 institutions; the highest priority went to dataset identifiers, descriptions, creators with their roles, typed dates, versioning, access rights, licences and related resources.

Evaluated against these requirements, DataCite 4.7 and DCAT-AP 3.0.1 mirror each other. DataCite lacks formal semantics, code lists with IRIs, access rights, and files with checksums. DCAT-AP does not require an identifier with its scheme, has no qualified links to agents and resources, and has no research code lists for dates, access rights or resource types. Neither can record both the publishing institution and the repository as publisher, and neither has structured provenance.

###### The profile

CCMM is therefore a new profile built on both: a profile of DCAT-AP 3.0.1 that reuses DataCite terms through DataCite Linked Data, other established vocabularies such as PROV-O, ADMS, FOAF and OWL-Time, and its own CCMM Vocabulary only where nothing else exists. Version 2.0.0 has 49 classes (12 main and 37 supportive) and 136 properties. Its design follows twelve principles in three groups: semantic foundation (e.g. reuse before invention, semantics first and serialisation second), structure of the model (e.g. qualified, typed relations, separation of concerns between the dataset and its metadata record) and use and governance (e.g. lossless alignment with both ecosystems, an extensible core).

{% include figure image_path="/assets/images/posts/2026-11-27_new_profile.png" alt="New profile build on the existing vocabularies." %}{: .post-image }

The model is maintained in [Dataspecer](https://github.com/mff-uk/dataspecer). From one conceptual model it generates, for each class, an XML Schema, JSON Schema, JSON-LD context, lifting and lowering XSLT and an example record, and, for the whole profile, a DSV description, SHACL shapes and the specification in English and Czech. Values come from 13 controlled vocabularies, e.g. OECD FORD subjects, COAR access rights and resource types, and DataCite description and relation types. Some requirements, however, remain only in the usage notes: Dataspecer captures cardinalities but not required values, so rules such as "at least one creator", "a subject from OECD FORD" or "access rights from COAR" are not yet checked by the generated XSD or SHACL.

Research groups can extend CCMM with domain profiles: they keep the core, extend rather than redefine it, reuse existing terms and state the CCMM version they build on. Because everything derives from one conceptual model, the metadata can be transformed for each task: registering a DOI with DataCite, the OpenAIRE Graph, DCAT catalogues, the National Metadata Directory, or describing domain-specific data.

###### Tooling

Supporting tools are published in [CCMM-utils](https://github.com/techlib/CCMM-utils): flattening the multi-file schema into one, drawing diagrams with the mandatory parts highlighted, converting records between versions 1.1.0 and 2.0.0, and lifting XML records into RDF/XML, Turtle and JSON-LD, whose equivalence is checked with RDF canonicalization (RDFC-1.0). XSLT crosswalks in [CCMM-DataCite-mappings](https://github.com/techlib/CCMM-DataCite-mappings) convert CCMM to DataCite 4.7 and back; OpenAIRE harvests DataCite, so it builds on the same mapping. DataCite cannot hold every CCMM class and property, so details such as the metadata record as an object of its own, or distributions with their files and checksums, are lost. DCAT-AP gaps are closed by a mapping rather than by changing the model.

###### An RDF-native catalogue?

The session ended with an open question: should CCMM metadata be kept in an RDF-native catalogue that maps to the other formats? As a first answer, [ccmm-catalogue](https://github.com/MichalMed/ccmm-catalogue) puts a CCMM gateway in front of a [piveau](https://www.piveau.de) DCAT-AP catalogue. The gateway lifts and validates incoming CCMM records, adds a reversible DCAT-AP bridge and serves the records as RDF, CCMM XML and JSON, and DataCite XML. piveau itself is not lossless, as it renames IRIs and drops the metadata record and the original repository, so the gateway keeps the canonical CCMM copy as the master.

The presentation slides are available [at this link](https://drive.google.com/file/d/1JetdAvUJ9n4nQjAGKXdrKZalj30Tv9S6/view?usp=drive_link).

###### Further reading:
* [CCMM on GitHub](https://github.com/techlib/CCMM)
* [CCMM-utils](https://github.com/techlib/CCMM-utils)
* [CCMM-DataCite-mappings](https://github.com/techlib/CCMM-DataCite-mappings)
* [ccmm-catalogue](https://github.com/MichalMed/ccmm-catalogue)
* [Dataspecer](https://github.com/mff-uk/dataspecer)
