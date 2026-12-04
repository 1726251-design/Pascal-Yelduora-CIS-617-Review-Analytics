# Pascal-Yelduora-CIS-617-Review-Analytics
Final project of units 1 -7
1. Description of the Business
Choga Korean Restaurant is a well-known, family-owned eatery in Overland Park, Kansas, celebrated for its authentic Korean cuisine and barbecue. Over decades, it has developed a loyal following but has seen its reputation change with shifts in ownership and menu offerings.
2. Description of the Review Dataset
•	Source: 200 most recent Google Maps reviews (out of 777 total on Google).
•	Collected via: Apify and Google Colab.
•	Period analyzed: Primarily the last months of 2023.
•	Structure: Each review included a rating (1–5 stars), review text (“snippet”), and review date.
•	Word count (excerpt): 157 reviews with text (mean = 10.27 words per review).
•	Average rating: 3.25 for the analyzed sample.
3. Executive Summary of Project Steps, Results, and Their Business Implications
Unit 2: Data Collection & Descriptive Statistics
•	Goal: Assemble recent reviews, examine rating/length distributions, and analyze top keywords.
•	Findings: Reviews focus heavily on “Korean”, “food”, “authentic”, “service”, “bbq”, and “AYCE”. The business earns polarized review scores, mostly 5 or 1 star.
•	Application: The management should focus messaging on authenticity/BBQ and pay close attention to service, which is frequently flagged.
Unit 3: Named Entity Recognition (NER)
•	Technique: spaCy NER and manual label auditing.
•	Findings: Signature dishes (galbi, bulgogi), Korean cultural identity, and local pride (“KC”, “MO”) are strong positive signals; several mentions of wait times or percentage surcharges (e.g., “18%”) represent service bottlenecks.
•	Application: Market signature dishes and local roots; investigate and clarify any consistently negative operational terms.
Unit 4: Sentiment Analysis
•	Technique: NLTK VADER (neg, neu, pos, compound) with correlation to star ratings.
•	Findings: Most reviews are neutral or strongly (bimodally) positive/negative, with a notable cluster near +1.0 or –1.0 compound scores. Spearman correlation between star rating and compound sentiment is strong (0.64), but certain reviews display sarcastic or hedged language that sentiment models misinterpret (e.g., polite phrasing with low ratings).
•	Application: Star ratings generally align with sentiment; use this for automated tracking, but supplement with manual review for outliers.
Unit 5: Topic Modeling
•	Technique: Bag of Words, TF-IDF, and Latent Dirichlet Allocation (LDA) (3 themes).
•	Findings:
o	Theme 1: Food quality and authenticity dominates.
o	Theme 2: BBQ format, all-you-can-eat (AYCE), and dining experience.
o	Theme 3: Service quality, billing friction.
o	For negative reviews: complaints about service, wait, strict rules, and fees. For positive: praise for taste/warmth.
•	Application: Staff training and transparent communication of dining policies will directly impact customer experience.
Unit 6: Text Summarization
•	Technique: Extractive (TextRank/pyTextRank) vs. Abstractive (Pegasus-XSum).
•	Findings: TextRank faithfully reproduces main review ideas, while Pegasus frequently hallucinated off-topic details (e.g., “dinner in NYC”), likely due to being pre-trained on non-restaurant content.
•	Application: Use extractive summarization for reliable operational summaries; do not rely solely on generic transformer models for qualitative review tracking.
Unit 7: Retrieval-Augmented Generation (RAG)
•	Technique: Embedding-based semantic search (MiniLM) and RAG Q&A (Qwen2.5-3B) with citation-mining.
•	Findings: Able to answer targeted business questions (“Are there complaints about wait times?”), surfacing relevant, verified reviews and quantifying issues (e.g., “42/157 reviews mention price dissatisfaction”), but is less reliable for full statistical aggregation.
•	Application: Enables managers to quickly pinpoint and verify major sources of praise or concern, improving responsiveness to trends.
4. Example: Interaction of Text Analytics and Statistical/Numerical Analysis
•	Sentiment Analysis and Ratings: VADER sentiment scores (from text) were directly analyzed alongside star ratings (numerical), showing a strong statistical relationship (Spearman = 0.64). This allows the business not only to interpret what is said, but how it correlates to concrete operational outcomes like average ratings, enabling targeted improvements.
•	Benefit: Combining text and numerical analysis highlights critical focus areas (like service and authenticity) and quantifies the impact of negative experiences on overall ratings, guiding where changes will be most effective.
5. Conclusion and Recommended Operational Steps
Based on this multi-faceted text analytics project, the following operational steps are advised:
•	Staff Training: Prioritize hospitality, attentiveness, and policy transparency to address recurring service complaints.
•	Communication: Post clear explanations of grill limits, dining time policies, and any mandatory service fees.
•	Menu & Marketing: Highlight praised dishes and authenticity; use positive feedback as promotional material.
•	Ongoing Review Monitoring: Employ extractive text summarization and RAG tools for efficient feedback review and verification of recurring issues or successes.
•	Manual Spot Checks: Supplement automated analysis with periodic manual review of edge cases (polite but negative reviews, sarcastic comments, etc.).
•	Data Expansion: Consider adding internal feedback channels (website, reservation notes, direct emails) to get a more comprehensive view.
Implementing these recommendations will help Choga Korean Restaurant act on customer insights, improve service, and strengthen its reputation as a leading destination for Korean dining in Kansas City.

