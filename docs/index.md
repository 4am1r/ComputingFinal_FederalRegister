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

**Research question:** How does the language used to describe artificial intelligence in Federal Register documents differ across presidential administrations and governmental agencies, and does it lean more toward regulating AI or promoting it?

As AI grows in usage, its implementation raises core concerns. As a key regulating authority, the federal government plays a central role in deciding how these concerns are addressed, and that role can shift when a new administration takes office. (EXPLAIN CONCEPT OF FEDERAL REGISTER). Therefore, we seek to investigate the language in the Federal Register documents to determine whether federal policymakers under the Trump and Biden administrations prioritize mitigating AI’s negative impacts on people or facilitate AI’s continued expansion in the private and public sectors.

## Data

- **Source:** Federal Register API (official record published by the National Archives), metadata and full text retrieved through Python using the public API
- **Unit of analysis:** Individual Federal Register document
- **Coverage:** Documents (Jan 2017 - Oct 2026) containing at least one phrase regarding artifical intelligence
- **Access and ethics:** Publicly available government documents (with many open to public comment) so there are limited ethical concerns with collecting and processing data and minimal personal or private information. However, incomplete datasets and analyses may bias the end product and lead to non-comprehensive conclusions, so we describe differences between administrations and agencies rather than claim causes.

[Describe important collection and cleaning decisions. Do not publish private
or restricted data.]

## Methods

We used LLM as a judge, where Gemini read the passages around each artificial intelligence mention in a rule and gave one label from a codebook. We also read and manually labelled a sample of the same rules to verify Gemini’s labels.

## Findings

### Finding 1: [Descriptive title]

[Add a readable figure or table and explain what it shows. Include units,
sample sizes, or evaluation metrics when relevant.]

### Finding 2: [Descriptive title]

[Add another result only if it helps answer the research question.]

## Interpretation and limitations

- **Strongest claim supported:** [What can you conclude from the evidence?]
- **Claim not supported:** [What tempting conclusion should readers avoid?]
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

[List data sources, research literature, software, and other material cited on
this page. Include links where appropriate.]
