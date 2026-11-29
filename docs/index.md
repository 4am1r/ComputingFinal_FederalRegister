---
layout: default
title: "Governing the Algorithm: How U.S. Federal Agencies and Administrations Frame Artificial Intelligence"
---
<!--
This website is public. Do not include private data, credentials, identifying
information, or material that you do not have permission to share.
-->

# Governing the Algorithm: How U.S. Federal Agencies and Administrations Frame Artificial Intelligence

**Team:** Aamir Haq, Angela (AJ) Jiang, Jasmeet Khamba

[In two or three sentences, state what you studied and the main result.]

## Research question and motivation

**Research question:** How does the language describing artificial intelligence in rules in the Federal Register differ across presidential administrations and federal agencies, and does it lean more toward regulating or promoting AI?

As AI grows in usage, its implementation raises core concerns. As a key regulating authority, the federal government plays a central role in deciding how these concerns are addressed, and that role can shift when a new administration takes office. The Federal Register exists for executive agencies to propose and issue rules at the federal level. At the start of its term, an administration nominates the heads of most major executive agencies, subject to Senate confirmation. Consequently, these agencies’ rules are heavily influenced by the policy sentiment of the current president and their administration. Therefore, we seek to investigate the language in the Federal Register documents to determine whether federal policymakers under the Trump and Biden administrations prioritized mitigating AI’s impacts or facilitating AI’s continued expansion in the private and public sectors.

## Data

- **Source:** Federal Register API (official record published by the National Archives)[^1], metadata and full text retrieved through Python using the public API
- **Unit of analysis:** Individual Federal Register document
- **Coverage:** Documents (Jan 2017 - Oct 2026) containing at least one phrase regarding artifical intelligence
- **Access and ethics:** Publicly available government documents (with many open to public comment) so there are limited ethical concerns with collecting and processing data and minimal personal or private information. However, incomplete datasets and analyses may bias the end product and lead to non-comprehensive conclusions, so we describe differences between administrations and agencies rather than claim causes.

We obtained our data by creating a GET request and accessing the API by filtering for terms relating to AI. These include "artificial intelligence," "machine learning," "automated decision," "deep learning," and "large language model." We then extracted the sentence(s) from each rule mentioning AI, as well as the sentences preceding and following each mention. No data cleaning was necessary.

## Methods

Upon obtaining our data, we read through a sample of the documents to determine how AI was generally discussed in the context of these rules. We identified and defined in a codebook three clear categories that each rule could be classified under: promoting the usage and implementation of AI, regulating AI's rollout and development, and merely mentioning AI with no clear policy decision being taken. We used an LLM as a judge, where Gemini read the passages in which the rules mentioned AI and identified each as either "promoting," "regulating," or having a "passing mention" of AI. We also read and manually labelled a sample of the same rules to verify Gemini’s labels.

## Findings

### Finding 1: [Descriptive title]

![Plot 1](assets/graphs/plot1.png)



### Finding 2: [Descriptive title]

[Add another result only if it helps answer the research question.]

## Interpretation and limitations

- **Strongest claim supported:** There are observable differences in how artificial intelligence is described among agencies. A majority of the Department of Commerce's policies passed regarding AI are a means to regulate its development, a characteristics not shared among all agencies.
- **Claim not supported:** It's difficult to generalize differences by administration; as AI grows rapidly in its development and capaibility, the policy distinctions between presidential administrations may be better explained by where AI had developed to at the times, rather than the actual sentiments surrounding AI of the administrations. More analysis is needed to determine how presdiential administrations address AI outside Federal Register rules (for instance, in presidential speeches).
- **Important limitations:** [Where can the data or method fail?]
- **Social-science implications:** [Why do the findings matter in context?]

## Reproducibility

- **Repository:** [Link to the project repository.]
- **Environment:** Run `uv sync --frozen` from the repository folder.
- **Run order:** [List the notebooks and scripts in the order a reader should
  run them, or link to the complete run order in the README.]
- **Data access:** [Explain how an authorized reader can obtain or reconstruct
  the data.]

## References

[^1]: `https://www.federalregister.gov/api/v1/documents.json`
