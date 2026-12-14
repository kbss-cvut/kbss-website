---
title: "Upcoming Open Mic - OG-RAG: Ontology-grounded RAG for LLMs"
categories: [Open Mic Announcement, Open Mic]
---

On Friday 18 December 2026 at 10:00 [Miroslav Blaško](https://kbss.felk.cvut.cz/web/team#miroslav-blaško) is going to
present the paper OG-RAG, which uses a domain ontology to choose what context a language model gets when answering
a question.
Join the session at [this link](https://meet.jit.si/open-mic-kbss).

##### Abstract

Retrieval-augmented generation (RAG) gives a language model passages of text that are similar to the question. In
specialised domains, the facts needed for one answer are often spread over several documents, and similarity
search alone misses some of them. The paper
[OG-RAG: Ontology-Grounded Retrieval-Augmented Generation For Large Language Models](https://arxiv.org/abs/2412.15235)
by Kartik Sharma, Peeyush Kumar and Yunqing Li (Microsoft Research, 2024) grounds the retrieval in a domain ontology.

First, a language model maps the documents onto the ontology and writes the result as JSON-LD. Each group of related
facts then becomes a hyperedge of a hypergraph whose nodes are attribute–value pairs. For a question, OG-RAG finds
the nodes most similar to it and greedily picks the hyperedges that cover as many of them as possible.
These clusters of facts are the context the model answers from. The authors compare OG-RAG with
plain RAG, RAPTOR and GraphRAG on documents about agriculture (soybean and wheat cultivation) and on news articles,
using four language models. They report 55% higher recall of the relevant facts, 40% more correct answers, 30% faster
attribution of answers to the context and 27% better accuracy in fact-based reasoning.

In the talk, I will go through the method and its evaluation, and we will discuss how it is relevant for research at KBSS.


###### Further reading:
* [OG-RAG on arXiv](https://arxiv.org/abs/2412.15235) – the paper
* [RAPTOR on arXiv](https://arxiv.org/abs/2401.18059) – tree-organized retrieval, one of the baselines
* [GraphRAG on arXiv](https://arxiv.org/abs/2404.16130) – graph-based RAG from Microsoft, one of the baselines
