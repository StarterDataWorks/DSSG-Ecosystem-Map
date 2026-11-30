# Dataset Analysis Update: AI Adoption, Thematic Focus, Global Map & Project Lifecycles

This document updates our initial analysis of the `civictech_unified.parquet` dataset. It focuses on the temporal adoption of Artificial Intelligence, thematic applications, global spatial distribution, country-specific technology patterns, and project lifecycles.

---

## 1. Temporal Evolution of AI Technologies (2010–Present)

Analyzing the `start_year` of AI-related civic tech projects reveals distinct evolutionary phases in how teams adopt different AI subfields over time:

* **2010–2013:** Initial AI adoption begins at low volumes. Categories like General AI, Machine Learning, Computer Vision, Generative AI / LLMs, and Natural Language Processing (NLP) share a similar baseline.
* **2014:** A distinct growth spurt occurs in **Computer Vision**, reflecting increased adoption of image processing and spatial data tools.
* **2022–Present:** A massive surge occurs in broad **General AI** (unspecified AI in the dataset) and **Generative AI / LLMs**, while specialized fields like standalone NLP or traditional ML maintain a steadier, lower relative trajectory.

![AI Technologies Timeline](ai_technologies_timeline.png)

---

## 2. AI Technologies Applied by Issue & Theme

Incrossing AI subfields with specific project domain areas (`issues`) highlights clear functional pairings:

* **Natural Language Processing (NLP):** Used primarily for language analysis, moderation, and communication tasks—including **hate speech**, **free speech**, **anti-harassment**, and **peacebuilding**.
* **Generative AI / LLMs:** Applied mainly in **health**, **peacebuilding**, and addressing emerging digital phenomena like **AI slop** (low-quality auto-generated content).
* **Computer Vision:** Deployed for visual analysis, tracking, and image-based verification in **health**, **peacebuilding**, **human rights**, and **anti-harassment**.

![Cluster Timeline](cluster_timeline.png)

---

## 3. Global Spatial Distribution of AI Projects

The geographical distribution of AI-driven projects exhibits a clear regional imbalance:

* High concentration in the **United States**.
* Moderate density across **Europe**.
* Distinct clusters in **India**.

### Interactive Map
You can explore the global distribution interactively:
! [Open Interactive AI Projects Map (HTML)](ai_projects_by_theme_map.html)

---

## 4. Deep-Dive Focus: Germany & India

Analyzing technology choices in Germany and India confirms general global trends while revealing specialized local implementations:

* **Global Consistency:** Both countries heavily utilize **NLP** for text processing and **General AI** for baseline task automation.
* **India Agricultural Insight:** India shows a unique, targeted deployment of **Chatbots / Conversational AI** specifically applied to **agriculture**, facilitating direct conversational access for rural communities and farmers.

---

## 5. Project Lifecycles & Data Completeness

Examining `start_year` and `end_year` across active, completed, and abandoned projects highlights notable duration patterns:

* **Long-Term vs. Crisis Projects:**
  * **Long-term outlier:** An AIDS-related project spans from **1987 to 2024** (37 years of continuous activity).
  * **Emergency response:** COVID-19 response projects show an average active duration of approximately **5 years**, matching the primary pandemic emergency phase.
* **Data Completeness:** A significant number of records lack explicit start or end dates (`NaN`), showing that civic tech repositories often log point-in-time snapshots rather than complete historical lifecycles.

## 6. Geographical & Organizational Deep-Dive: Japan, USA, and UK

Cross-referencing top issues with organizations, cities, and start dates provides key insights into the drivers behind regional civic tech priorities.

### Key Analytical Findings

* **Organization Correlation & Large Tech Players:**
  * No strong correlation emerges between specific organizations and particular project topics.
  * A substantial portion of the `organization` field is logged as `Unknown` or unmapped.
  * Major global tech corporations (e.g., Google/Alphabet, Microsoft) do not account for a significant volume of projects in these regional buckets, indicating that civic tech initiatives are predominantly driven by local grassroots networks, non-profits, or public-sector efforts rather than large corporate entities.

* **Urban Concentration vs. Periphery:**
  * Project concentration is heavily tied to major metropolitan hubs rather than secondary or rural areas.
  * In the **USA** and **UK**, challenges related to **Housing** and **Labor Mobility** are overwhelmingly concentrated in tier-one financial and administrative capitals such as **London**, **Washington D.C.**, and **New York**.

* **Environmental & Demographic Drivers (Japan Focus):**
  * In **Japan**, the marked emphasis on **Urban Planning** and **Health** correlates directly with territorial vulnerability and high population density.
  * A qualitative review of project titles and descriptions reveals frequent references to natural disasters (earthquakes, tsunamis, and flooding), driving ongoing urban resilience planning in major cities.
  * The focus on **Health** is similarly reinforced by dense urban living conditions and recent **COVID-19** pandemic response initiatives.

* **Temporal Trends & External Data Limitations:**
  * Analyzing `start_year` against regional issue clusters shows no single dominant time window.
  * Fully explaining these regional variations requires enriching the dataset with external socio-economic, demographic, and healthcare datasets.

---

### Supporting Summary Tables

* 🔗 ![Organization vs. Issues Summary Table (HTML)](organization_issues_summary.html)
* 🔗 ![City vs. Issues Summary Table (HTML)](city_issues_summary.html)
* 🔗 ![UK & USA Organizations Focus (HTML)](uk_usa_organizations_summary.html)
* 🔗 ![UK & USA Cities Focus (HTML)](uk_usa_cities_summary.html)