---
title: "Research"
permalink: /research/
author_profile: true
redirect_from:
- /publications/
- /publications.html
---

## Working papers

**[Hard Facts or Cheap Talk? Strategic Communication and Policy Change in Regulatory Rulemaking](https://bradhackinen.ca/files/HCTT_Dec24_2026.pdf)**\
(with Giuseppe Carenini, Jean Tirole, and Francesco Trebbi)\

*Abstract:* This paper presents a theory and an empirical investigation of strategic communication between stakeholders and policymakers in rulemaking, the process through which government agencies make regulations. It highlights the different empirical implications of models based on hard (verifiable) and soft (cheap talk) information in shaping agency policy. Using thousands of rules and millions of pages of public comments directed at U.S. federal regulatory agencies, we show that theories based on purely hard or purely soft information fail to match key moments in the data. Hybrid theories, based on combinations of hard and soft information, show promise.

*Data and methods:* The empirical work relies on a custom NLP pipeline covering all U.S. federal rules published from 2008 to 2022 and about 8.5 million comment letters from Regulations.gov. Fine-tuned transformer classifiers and LLM-assisted annotation extract agency responses from rule text, detect policy changes, and link individual comments to the responses that address them. Commenting organizations are linked to lobbying, financial, and ideology data with neural name matching.

## Publications

**[Hall of Mirrors: Corporate Philanthropy and Strategic Advocacy](https://bradhackinen.ca/files/BBFHT05July2021.pdf)**\
(with Marianne Bertrand, Matilde Bombardini, Raymond Fisman, and Francesco Trebbi)\
*Quarterly Journal of Economics*, November 2021, 136(4): pp. 2413-2465.

*Abstract:* Information is central to designing effective policy, and policymakers often rely on competing interests to separate useful from biased information. We show how this logic of virtuous competition can break down, using a new and comprehensive dataset on U.S. federal regulatory rule-making for 2003-2016. For-profit corporations and non-profit entities are active in the rule-making process and are arguably expected to provide independent viewpoints. Policymakers, however, may not be fully aware of the financial ties between some firms and non-profits – grants that are legal and tax-exempt, but hard to trace. We document three patterns which suggest that these grants may distort policy. First, we show that, shortly after a firm donates to a non-profit, that non-profit is more likely to comment on rules on which the firm has also commented. Second, when a firm comments on a rule, the comments by non-profits that recently received grants from the firm's foundation are systematically closer in content to the firm's own comments, relative to comments submitted by other non-profits. Third, the final rule's discussion by a regulator is more similar to the firm's comments on that rule when the firm's recent grantees also commented on it.

## Natural language processing

**[Tracing Influence at Scale: A Contrastive Learning Approach to Linking Public Comments and Regulator Responses](https://arxiv.org/pdf/2311.14871.pdf)**\
(with Linzi Xing and Giuseppe Carenini)\
*Presented at NLLP Workshop 2023*

**[Improving Context Modeling in Neural Topic Segmentation](https://arxiv.org/pdf/2010.03138.pdf)**\
(with Linzi Xing, Giuseppe Carenini, and Francesco Trebbi)\
*Presented at AACL-IJCNLP 2020*


<!--
{% if author.googlescholar %}
  You can also find my articles on <u><a href="{{author.googlescholar}}">my Google Scholar profile</a>.</u>
{% endif %}

{% include base_path %}

{% for post in site.research reversed %}
  {% include archive-single.html %}
{% endfor %} -->
