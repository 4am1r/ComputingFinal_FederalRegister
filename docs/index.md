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

In examining rules regarding artificial intelligence in the Federal Register, we find observable differences across presidential administrations and federal agencies in whether they promote or regulate AI. However, we present this finding as an associational rather than a causal claim, as many factors can influence the passage of AI policy at a given time.

## Research question and motivation

**Research question:** How does the language describing artificial intelligence in rules in the Federal Register differ across presidential administrations and federal agencies, and does it lean more toward regulating or promoting AI?

As AI grows in usage, its implementation raises core concerns. As a key regulating authority, the federal government plays a central role in deciding how these concerns are addressed, and that role can shift when a new administration takes office. The Federal Register exists for executive agencies to propose and issue rules at the federal level. At the start of its term, an administration nominates the heads of most major executive agencies, subject to Senate confirmation. Consequently, these agencies’ rules are heavily influenced by the policy sentiment of the current president and their administration. Therefore, we seek to investigate the language in the Federal Register documents to determine whether federal policymakers under the Trump and Biden administrations prioritized mitigating AI’s impacts or facilitating AI’s continued expansion in the private and public sectors.

## Data

- **Source:** Federal Register API (official record published by the National Archives)[^1], metadata and full text retrieved through Python using the public API
- **Unit of analysis:** Individual Federal Register rule
- **Coverage:** Rules (January 2017 - October 2026) containing at least one phrase regarding artificial intelligence
- **Access and ethics:** Publicly available government documents (with many open to public comment) so there are limited ethical concerns with collecting and processing data and minimal personal or private information. However, incomplete datasets and analyses may bias the end product and lead to non-comprehensive conclusions, so we describe differences between administrations and agencies rather than claim causes.

We obtained our data by creating a GET request[^2] and accessing the API by filtering for terms relating to AI. These include "artificial intelligence," "machine learning," "automated decision," "deep learning," and "large language model." We then extracted the sentence(s) from each rule mentioning AI, as well as 500 characters preceding and following each mention. We also labeled each rule with the administration it was enacted under. No data cleaning was necessary.

## Methods

1. **Validated GET request accuracy.** We read a sample of the documents to make sure GET request extracted rules properly, as well as determining how AI was generally discussed in the context of these rules.
2. **Defined labels.** We identified and defined in a codebook three clear categories that each rule could be classified under:
   - **Regulate**: The rule adds limits, oversight, or protections for AI (for example: addressing risks, harms, bias, safety, or privacy, or setting rules for how AI may be used).
   - **Promote**: The rule encourages more use of AI (for example: funding AI, or pointing to its benefits, efficiency, or innovation) or demonstrates how federal agencies are already using or plans to use AI in the future.
   - **Passing mention**: The rule mentions AI without imposing or lifting government restrictions and passing any positive / negative use of AI (for example: listing AI among other technologies or acknowledging a public comment regarding AI).
3. **Used LLM-as-judge.** Gemini read the passages in which the rules mentioned AI and identified each as either "promoting," "regulating," or having a "passing mention" of AI[^3].
4. **Validated the results.** We read and manually labeled a sample of the same rules to verify Gemini’s labels[^4].

## Findings

### **How is AI being mentioned at the federal scale?**

![Plot 1](assets/graphs/plot1.png)

After running LLM as a judge, Gemini determined 137 of 223 (61%) rules mentioning artificial intelligence having only a passing mention of AI, while 49 (22%) were identified as promoting AI and 37 (17%) as regulating it.

![Plot 2](assets/graphs/plot2.png)

Of the 137 rules labeled as having a passing mention of AI, 80 of them (58%) were identified as responding to a public comment. Ultimately, 36% of the rules mentioned AI primarily in addressing a public comment.

### **How do presidential administrations differ in AI policy?**

![Plot 3](assets/graphs/plot3.png)

Since 2016, each administration continues to publish final rules that mention Artificial Intelligence and related key words. During the Biden Administration, the number of final rules tripled compared to Trump I. With half the term remaining, the second Trump Administration has published 81 final rules, on track to potentially double the count of the Biden Administration.

![Plot 4](assets/graphs/plot4.png)

Across all three presidential administrations, roughly 58% to 66% of federal Final Rules referencing AI or other relevant key words include only a "passing mention" rather than substantive policy (promote or regulate), when labeled using Gemini. When rules do take a substantive stance, both Trump administrations heavily favor promoting AI over regulating it, whereas the Biden administration is the only one with a higher share of regulatory rules (23.0%) than promotional ones (18.6%).

![Plot 5](assets/graphs/plot_admin.png)

While passing mentions make up the bulk of AI-related rules (137 total), substantive rulemaking splits sharply along administrative lines. The Biden administration accounts for the overwhelming majority of regulatory rules, whereas Trump II leads in rules which "promote" AI despite having far less time in office. To further investigate how each administration approaches AI policy, we used TF-IDF to identify the distinct terminology that defines their respective attitudes towards AI.

| Trump I      | Biden + Trump II |
| :----------- | :--------------- |
| cpt          | ai               |
| cost         | data             |
| findings     | agency           |
| learning     | public           |
| applications | energy           |
| disclosure   | advanced         |
| available    | commenter        |
| asserted     | act              |
| process      | training         |
| code         | commission       |
| hospitals    | research         |
| proposed     | military         |
| commenters   | assessment       |
| department   | cybersecurity    |
| time         | content          |

Federal rulemaking around AI in Trump I is characterized by sector-specific terminology / jargon whereas the other administrations' words are more general. For example, the terms, cpt, hospitals, code, and cost all seem to relate to hospital billing and pricing. Moreover, in Trump I, there is also a cluster of words seemingly related to education or research such as findings, learning, application. These contrast with the leans_b column of Biden / Trump II which are characterized by more 'controversial' terms related to AI like data, training, energy, military, and cybersecurity.

| Biden         | Trump I + II |
| :------------ | :----------- |
| data          | energy       |
| advanced      | commenters   |
| research      | priority     |
| cybersecurity | proposed     |
| systems       | demand       |
| credit        | training     |
| military      | order        |
| institute     | analysis     |
| disclosures   | language     |
| open          | final        |
| prc           | department   |
| bis           | adjustment   |
| consumer      | device       |
| commission    | employment   |
| capabilities  | hhs          |

Biden-era AI rulemaking has a clear cluster on key areas of AI regulation like national security, export controls, and AI safety / oversight via words like cybersecurity, military, prc, bis, consumer, and disclosures. In contrast, both Trump administrations emphasize words that might indicate an incorporation of AI in the workplace / labor market such as demand, training, and employment. Lastly, in contrast to biden administration rules, Trump I and Trump II have a higher rate of addressing commenters. This could be because the shift in public perception in AI and more concerted effort by citizens to leave public comments that the rulemaker must address in final rules.

| Trump II    | Trump I + Biden |
| :---------- | :-------------- |
| energy      | advanced        |
| demand      | consumer        |
| training    | products        |
| order       | data            |
| ai          | research        |
| priority    | systems         |
| executive   | cybersecurity   |
| employment  | criteria        |
| electricity | learning        |
| centers     | section         |
| coal        | capabilities    |
| act         | sharing         |
| commercial  | authorization   |
| final       | credit          |
| education   | institute       |

The second Trump administration hard pivots into discussing the infrastructure around Artificial Intelligence and its economic value as evidenced through words like energy, demand, training, priority, executive, employment, electricity, centers, coal, and commercial. The Trump I and Biden rules lean more into more traditional data regulatory terms like cybersecurity, consumer, systems, etc.

### **How do federal agencies differ in AI policy?**

Overall, 29 federal agencies published rules in the Federal Register that, in some way, mentioned AI. We took a closer look at the top 3: the Departments of Health and Human Services, Commerce, and Homeland Security.

![Plot 7](assets/graphs/plot7.png)

The Department of Health and Human Services is a significant outlier in its count of rules mentioning AI at 65 rules, compared to the Department of Commerce (28) and Homeland Security (16).

![Plot 8](assets/graphs/plot8.png)

While the Department of Health and Human Services contained the most rules with text pertaining to artificial intelligence, most of its rules had only a passing mention of AI. In contrast, most of the rules regarding AI from the Department of Commerce had the effect of regulating its processes. We ran TF-IDF to see what differentiates rules by the Department of Commerce to rules from the other agencies in the top 3.

| Commerce  | HHS + DHS  |
| --------- | ---------- |
| advanced  | data       |
| items     | commenters |
| military  | proposed   |
| entities  | commenter  |
| bis       | comments   |
| computing | algorithms |
| ear       | based      |
| security  | code       |
| license   | available  |
| entity    | stated     |
| china     | cms        |
| ics       | cpt        |
| list      | analysis   |
| weapons   | order      |
| prc       | agency     |

Most of the Commerce Department's references to artificial intelligence seems to pertain to limiting foreign adversaries' access to algorithmic models used for weaponry. Commonly used words like "military", "security", and "weapons", references to China, and the high level of rules regulating artificial intelligence support this claim.

### **Validation**

| Comparison       | Rater Pair          | Raw Agreement | Cohen's κ |
| ---------------- | ------------------- | ------------- | ---------- |
| Human vs. Human  | Coder 1 vs. Coder 2 | 80.0%         | 0.691      |
| Human vs. Human  | Coder 1 vs. Coder 3 | 73.3%         | 0.581      |
| Human vs. Human  | Coder 2 vs. Coder 3 | 76.7%         | 0.605      |
| Human vs. Gemini | Coder 1 vs. Gemini  | 60.0%         | 0.381      |
| Human vs. Gemini | Coder 2 vs. Gemini  | 66.7%         | 0.425      |
| Human vs. Gemini | Coder 3 vs. Gemini  | 80.0%         | 0.615      |

The human labelers agreed most of the time, ranging between 73-80%. The agreement looked the best between Coder 1 and Coder 2 (agreement = 0.8, kappa = 0.69) and Coder 3 and Gemini (agreement = 0.8, kappa = 0.62). Gemini didn't do as well with the other two coders, agreeing 60-67% of the time (kappa = 0.38-0.43).

| Metric                          | Value  |
| ------------------------------- | ------ |
| Majority Baseline               | 44.8%  |
| Gemini Accuracy                 | 72.4%  |
| Difference                      | +27.6% |
| Cohen's κ (vs. Human Majority) | 0.532  |

Guessing "passing mention" every time will get an accuracy of 44.8% (13/29). Gemini instead will get it right 72.4% of the time, with kappa = 0.532.

| **Human Majority / Gemini Label** | **Passing mention** | **Promote** | **Regulate** |
| --------------------------------------- | ------------------------- | ----------------- | ------------------ |
| **Passing mention**               | 13                        | 0                 | 0                  |
| **Promote**                       | 3                         | 7                 | 1                  |
| **Regulate**                      | 3                         | 1                 | 1                  |

Gemini correctly classified all passing mention labels (recall = 1). However, it overclassified them, appearing to be overly conservative with the promote and regulate labels (passing mention precision = 0.68). You can see the confusion table with a stacked bar chart.

![Plot 9](assets/graphs/plot9.png)

## Interpretation and limitations

- **Strongest claim supported:** There are observable differences in how artificial intelligence is described among agencies. A majority of the Department of Commerce's policies passed regarding AI are a means to regulate its development, a characteristic not shared among all agencies.
- **Claim not supported:** As AI rapidly advances in its development and capability, the policy distinctions between presidential administrations may be better explained by AI's stage of development at the time, rather than each administration's actual sentiment toward AI. More analysis outside of Federal Register rules is needed to determine the differing sentiments of presidential administrations on AI (for instance, through presidential speeches).
- **Important limitations:** The strict filtering in keyword searching may miss rules that do not contain our chosen keywords, yet still have implications for AI policy as a whole. Furthermore, since we only extracted 500 characters preceding and following each keyword, a rule labeled as a “passing mention” may still impact AI policy if the actual regulatory decision occurs several paragraphs after the keyword reference.
- **Social-science implications:** At the onset of the artificial intelligence age, it's important to examine how the government is responding to AI's growth, either by surrounding it with safeguards or facilitating its rollout. We find that a majority of rules mentioning AI merely reference it without promoting or regulating it, showing how federal rulemaking remains largely incremental even as AI adoption accelerates outside of government. 36% of Federal Register rules mention AI only by means of a public comment, showing how citizens are main drivers of the federal conversation around AI.

## Reproducibility

- **Repository:** [https://github.com/4am1r/ComputingFinal_FederalRegister](https://github.com/4am1r/ComputingFinal_FederalRegister)
- **Environment:** Run `uv sync --frozen` from the repository folder.
- **Run order:** Numbered in *scripts* folder in repository:
  1. *01_getrequest*, to obtain data from the Federal Register API
  2. *02_llmlabelrun*, to clean data and run LLM-as-judge labeling using Gemini
- **Data access:** The data for this analysis were last accessed on November 16, 2026, consisting of all records from January 2017 to October 2026 that included our keywords ("artificial intelligence," "machine learning," "automated decision," "deep learning," and "large language model") in their body text. Reconstructing the data involves following the *scripts* folder in the repository (creating a GET request, filtering by the keywords, and extracting the sentence(s) containing each keyword, as well as 500 characters preceding and following them).

[^1]: [Federal Register Documents API](https://www.federalregister.gov/api/v1/documents.json)
    
[^2]: [01_getrequest.ipynb — Data Collection Script](https://github.com/4am1r/ComputingFinal_FederalRegister/blob/main/scripts/01_getrequest.ipynb)
    
[^3]: [02_llmlabelrun.ipynb — LLM Classification Script](https://github.com/4am1r/ComputingFinal_FederalRegister/blob/main/scripts/02_llmlabelrun.ipynb)
    
[^4]: [final_validation.csv — Validation Dataset](https://github.com/4am1r/ComputingFinal_FederalRegister/blob/main/data/final_validation.csv)
