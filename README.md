# Pascal-Yelduora-CIS-617-Review-Analytics
Final project of units 1 -7
1. CIS 617: Text Analytics Capstone Project
Business Analyzed: Choga Korean Restaurant, Overland Park, KS

Prepared for: Final Project Submission

1. Description of the Business Analyzed
Choga Korean Restaurant, located at 6920 W 105th St, Overland Park, KS 66212, is an authentic ethnic venue specialized in classic Korean culinary profiles. Features include a popular All-You-Can-Eat (AYCE) Korean BBQ, traditional hot soups/stews, and key banchan side dishes. Despite stellar food satisfaction, operational bottlenecks keep the overall Google Maps profile polarized around a 3.5 out of 5 stars benchmark.
2. Description of the Review Dataset
The analyzed sample comprises 200 of the newest Google reviews (average rating: 3.31). As visualized in the chart below, our dataset is heavily bimodal. It is defined by strong loyalist engagement at 5 stars alongside operational/policy friction at 1 star.

3. Embedded Visual Findings & Charts
Fig 1. Rating Distribution and Bag of Words Term Frequency
Rating and Word Count Charts
5. Executive Summary of Notebook Steps & Results
Unit	Technical Method	Key Metric / Finding	Business Application
Unit 2	Bag-of-Words & Descriptive Stats	Top Words: 'korean' (70), 'food' (67), 'amazing' (57)	Validates high consumer focus on cuisine authenticity and menu formats.
Unit 3	spaCy Named Entity Recognition (NER)	Dish references (bulgogi, galbi) parsed successfully	Incorporate signature dish names into local digital marketing campaigns.
Unit 4	NLTK VADER Sentiment Analysis	Spearman rank correlation: 0.64	Validates a strong, reliable statistical mapping between ratings and text.
Unit 5	LDA Topic Modeling (3 Latent Themes)	Themes: Service friction vs. AYCE Quality vs. Brand Atmosphere	Pinpoint 'front-of-house hospitality speed' as the ultimate swing factor.
Unit 6	Text Summarization	TextRank (highly faithful) vs. Pegasus (news-biased hallucinations)	Prefer extractive text ranking to avoid dangerous hallucinated details in reporting.
Unit 7	Retrieval-Augmented Generation (RAG)	Embedded semantic retrieval Q&A	Implement citation-backed manager auditing interfaces.
6. Interaction of Textual & Numerical Data
Combined Methodology Advantage: By correlating textual sentiment compound scores alongside numerical star ratings (Spearman = 0.64), the pipeline flagged critical mismatches. These mismatches revealed polite sarcasm (e.g., highly positive words mask extremely low satisfaction). Pairing these dimensions guarantees that management flags operational service gaps that sentiment scoring alone would miss.

7. Quantitative Findings Table
Star Rating	Count	VADER Mean Compound Score	VADER Median Compound Score
1 Star	64	0.39	0.56
2 Stars	18	0.58	0.86
3 Stars	8	0.76	0.86
4 Stars	12	0.23	0.00
5 Stars	98	0.40	0.27
8. Operational Conclusions & Action Plan
Establish Complete Fee Transparency: Print mandatory dining time thresholds and the 18% service charge clearly on menus to avoid check-out disputes.
Warm Welcome SOPs: Train hosts and staff to proactively smile and greet diners to reverse negative impressions on entry.
Audit Climate Systems: Repair internal heating systems during winter periods to address explicit customer reviews mentioning cold room temperatures.
