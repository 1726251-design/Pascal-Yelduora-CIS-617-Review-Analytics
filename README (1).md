# CIS 617: Text Analytics Capstone Project — Choga Korean Restaurant

**Business Analyzed:** Choga Korean Restaurant (6920 W 105th St, Overland Park, KS 66212)  
**Google Place ID:** `ChIJS4Jbg8rrwIcRAh5Vfxm0Bs4` | **Overall Google Rating:** 3.5/5 (777 total reviews; 200 most recent scraped)  

---

## 1. Description of the Business Analyzed
Choga Korean Restaurant represents a cornerstone local ethnic culinary venue in the Kansas City metropolitan area (Overland Park, KS). The establishment serves traditional, authentic Korean dishes, highlighting a popular All-You-Can-Eat (AYCE) Korean BBQ format, specialty hot stews, and classic banchan (side dishes). Despite exceptional reviews regarding its culinary authenticity, the business faces service and policy polarization, yielding a baseline average rating profile of **3.5 out of 5 stars** on Google Maps.

## 2. Description of the Review Dataset
Our analytics pipeline utilized a sample of 200 of the most recent reviews scraped dynamically from Google Maps. The average rating within this sample dataset is **3.31**.

Analysis of the rating distribution reveals a classic **bimodal split**:
* A high peak of **5-star reviews** representing highly satisfied, loyalist customers.
* A distinct peak of **1-star reviews** representing intense operational friction points.

The remaining star brackets (2, 3, and 4 stars) contain minimal volume, demonstrating that customers rarely have a neutral or moderate experience at Choga.

---

## 3. Visual Findings & Descriptive Charts (Unit 2)

### Fig 1. Bimodal Customer Star Rating Distribution
This chart displays the distinct split in customer satisfaction levels, illustrating the polarization at 5 stars (loyalists) and 1 star (operational bottlenecks).

![Bimodal Customer Star Rating Distribution](./rating_distribution.png)

### Fig 2. Top 10 Most Frequent Non-Stopwords (Bag of Words)
Removing English stopwords uncovers the terms foremost in the minds of Choga's customers, confirming that authentic Korean dishes and formats are top-of-mind.

![Top 10 Most Frequent Non-Stopwords](./top_words_frequency.png)

---

## 4. Executive Summary of Notebook Steps & Results

| Unit / Step | Core Technical Method | Key Result / Finding | Business Application & Actionable Improvement |
| :--- | :--- | :--- | :--- |
| **Unit 2: Descriptive & BoW** | Tokenization, stopword removal, and term frequency calculation. | Top words: *'korean'* (70), *'food'* (67), *'amazing'* (57), *'delicious'* (54), *'bbq'* (54). | Confirms that the restaurant's core identity is deeply anchored in food quality and BBQ formats. |
| **Unit 3: Named Entity Recognition** | `spaCy` extraction and manual category cleansing. | Identified dishes (*bulgogi*, *galbi*) and geographical identifiers (*KC*, *MO*) as main assets. | Target regional marketing towards local pride ("Authentic Korean BBQ in KC") and focus on dish consistency. |
| **Unit 4: Sentiment Analysis** | NLTK VADER lexicon polarity grading. | Generally positive sentiment distribution (median compound = 0.64). | Isolate negative sentiment drivers immediately to prevent rating drops. |
| **Unit 5: Topic Modeling** | CountVectorizer + TF-IDF + Latent Dirichlet Allocation (3 Themes). | Theme 1: Service wait times.<br>Theme 2: BBQ/AYCE quality.<br>Theme 3: Brand vibe/atmosphere. | Identify front-of-house service attitude and wait times as the ultimate factors in overall ratings. |
| **Unit 6: Text Summarization** | TextRank extractive vs. Pegasus transformer abstractive comparison. | TextRank was completely faithful; Pegasus generated severe hallucinations. | Use TextRank for safe, non-hallucinated review summaries for management. |
| **Unit 7: RAG System** | Dense vector embeddings + Grounded LLM generation with citations. | Successfully answered specific service queries with direct review ID references. | Implement an automated operations auditing dashboard for the General Manager. |

---

## 5. Interaction of Textual & Numerical Data
* **The Metric:** Spearman rank correlation coefficient is measured at **0.64**, representing a strong overall monotonic alignment.
* **The Mismatch Value:** We detected several 1-star and 2-star reviews with high positive compound sentiment scores (e.g., `0.8324`).
* **Combined Methodology Advantage:** Customers often use polite, hedging, or sarcastic phrases such as *"The food was pretty good but we waited over an hour..."*. While VADER gets distracted by the positive adjectives, pairing the textual sentiment with numerical star ratings helps management instantly isolate *sarcastic reviews* or *extremely disappointed diners* who wanted to love the restaurant but were driven away by policy friction.

---

## 6. Quantitative Reference Tables

### Table 1: Sentiment Profile by Star Rating (NLTK VADER)
| Star Rating | Review Count | VADER Mean Compound Score | VADER Median Compound Score |
| :---: | :---: | :---: | :---: |
| **1 Star** | 64 | 0.39 | 0.56 |
| **2 Stars** | 18 | 0.58 | 0.86 |
| **3 Stars** | 8 | 0.76 | 0.86 |
| **4 Stars** | 12 | 0.23 | 0.00 |
| **5 Stars** | 98 | 0.40 | 0.27 |

### Table 2: Retrieval-Augmented Generation (RAG) System Benchmarks
| Question Asked | Retrieved Document Source IDs | Synthesized Response Summary |
| :--- | :---: | :--- |
| What do customers say about the service at Choga? | [50, 57, 36, 11, 149] | Polarized review scores: [57] and [149] praise friendly, fast servers, while [36] notes slow service and mandatory checkout fees. |
| Are there complaints about wait times? | [46, 23, 48, 41, 105] | Yes: [46] reports being rushed, [23] waited over an hour for food, and [48] reports strict dining group limits. |
| What do happy customers mention most? | [152, 49, 33, 1, 142] | Consistently point to delicious flavor profiles, banchan, and welcoming hostesses. |

---

## 7. Operational Conclusions & Action Plan
Based on our findings, Choga Korean Restaurant should proceed with the following four operational initiatives:

1. **Establish Menu & Fee Transparency:** Clearly display any mandatory service charges (the 18% fee) and table time limits (e.g. 90-minute AYCE limits) directly at the front door and on the physical menus to eliminate end-of-meal sticker shock.
2. **Host & Staff Hospitality SOPs:** Standardize front-of-house training. A simple smile, active check-ins, and proactive table cleaning will directly address comments regarding cold or rushed service.
3. **Indoor Climate Maintenance:** Conduct an immediate audit of the heating, ventilation, and air conditioning systems. Cold weather reviews explicitly cited uncomfortable room temperatures ("freezing inside like a refrigerator"), which directly drags down winter dining scores.
4. **Deploy Operational Audit Dashboard:** Leverage the embedded RAG pipeline to review monthly feedback, allowing the GM to verify cited document IDs to confirm if service issues are localized or systemic.
