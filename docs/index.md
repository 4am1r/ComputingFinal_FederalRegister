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

We obtained our data by creating a GET request[^2] and accessing the API by filtering for terms relating to AI. These include "artificial intelligence," "machine learning," "automated decision," "deep learning," and "large language model." We then extracted the sentence(s) from each rule mentioning AI, as well as the sentences preceding and following each mention[^3]. No data cleaning was necessary.

## Methods

Upon obtaining our data, we read through a sample of the documents to determine how AI was generally discussed in the context of these rules. We identified and defined in a codebook three clear categories that each rule could be classified under: promoting the usage and implementation of AI, regulating AI's rollout and development, and merely mentioning AI with no clear policy decision being taken[^4]. We used an LLM as a judge, where Gemini read the passages in which the rules mentioned AI and identified each as either "promoting," "regulating," or having a "passing mention" of AI[^5]. We also read and manually labelled a sample of the same rules to verify Gemini’s labels[^6].

## Findings

### How is AI being mentioned as a whole?

![Plot 1](assets/graphs/plot1.png)

After running LLM as a judge, Gemini determined 137 of 223 (61%) rules mentioning artificial intelligence having only a passing mention of AI, while 49 (22%) were identified as promoting AI and 37 (17%) as regulating it.

![Plot 2](assets/graphs/plot2.png)

Of the 137 rules labeled as having a passing mention of AI, 80 of them (58%) were identified as responding to a public comment. Ultimately, 36% of the rules mentioned AI primarily in addressing a public comment.

### How do presidential administrations differ in AI policy?

![Plot 3](assets/graphs/plot3.png)

Since 2016, each administration continues to publish final rules that mention Artificial Intelligence and related key words. During the Biden Administration, the number of final rules tripled compared to Trump I. With half the term remaining, the second Trump Administration has published 81 final rules, on track to potentially double the count of the Biden Administration.

![Plot 4](assets/graphs/plot4.png)

Across all three presidential administrations, roughly 58% to 66% of federal Final Rules referencing AI or other relevant key words include only a "passing mention" rather than substantive policy (promote or regulate), when labeled using Gemini. When rules do take a substantive stance, both Trump administrations heavily favor promoting AI over regulating it, whereas the Biden administration is the only one with a higher share of regulatory rules (23.0%) than promotional ones (18.6%).

![Plot 5](assets/graphs/plot_admin.png)

While passing mentions make up the bulk of AI-related rules (117 total), substantive rulemaking splits sharply along administrative lines. The Biden administration accounts for the overwhelming majority of regulatory rules, whereas Trump II leads in rules which "promote" AI despite having far less time in office.

TF-IDF

### How do federal agencies differ in AI policy?

Overall, 29 federal agencies published rules that, in some way, mentioned AI; we took a closer look at the top 3: the Departments of Health and Human Services, Commerce, and Homeland Security.

![Plot 7](assets/graphs/plot7.png)

The Department of Health and Human Services is a signficant outlier in its count of rules mentioning AI at 65 rules, compared to the Department of Commerce (28) and Homeland Security (16).

![Plot 8](assets/graphs/plot8.png)

While the Department of Health and Human Services contained the most rules with text pertaining to artificial intelligence, most of its rules had only a passing mention of AI. In contrast, most of the rules regarding AI from the Department of Commerce had the effect of regulating its processes. We ran TF-IDF to see what differenciates rules by the Department of Commerce to rules from the other agencies in the top 3.

TF-IDF

Most of the Commerce Department's references to artifical intelligence seems to pertain to limiting foreign adversaries' access to algorithimic models used for weaponry. Commonly used words like "military", "security", and "weapons", references to China, and the high level of rules regulating artifical intelligence support this claim.

### Validation

(Cohen's kappa chart)

The human labelers agreed most of the time, ranging between 73-80%. The agreement looked the best between label_coder1 and label_coder2 (agreement = 0.8, kappa = 0.69) and label_coder3 and gemini (agreement = 0.8, kappa = 0.62)! Gemini didn't do as well with the other two coders, agreeing 60-67% of the time (kappa = 0.38-0.43).

(guessing passing mention chart)

Guessing "passing mention" every time will get an accuracy of 44.8% (13/29). Gemini instead will get it right 72.4% of the time, with kappa = 0.532!

(confusion matrix)

Gemini correctly classified all passing mention labels (recall = 1). However, it overclassified them, appearing to be overly conservative with the promote and regulate labels (passing mention precision = 0.68). You can see the confusion table below a stacked bar chart.

![Plot 9](assets/graphs/plot9.png)

## Interpretation and limitations

- **Strongest claim supported:** There are observable differences in how artificial intelligence is described among agencies. A majority of the Department of Commerce's policies passed regarding AI are a means to regulate its development, a characteristic not shared among all agencies.
- **Claim not supported:** It's difficult to generalize differences by administration; as AI grows rapidly in its development and capability, the policy distinctions between presidential administrations may be better explained by where AI had developed to at the times, rather than the actual sentiments surrounding AI of the administrations. More analysis is needed outside of Federal Register rules to determine the differing sentiment of presdiential administrations on AI (for instance, in presidential speeches).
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
