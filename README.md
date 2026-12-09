# Lead Quality Analysis

**Marketing Analytics | Lead Generation | Conversion Optimization**

A business-focused analysis of lead quality and conversion performance for a debt-settlement advertising publisher. This case study examines 3,021 leads generated between April and September 2009 to identify acquisition and customer segments associated with stronger outcomes.

## Business Objective

Assess lead-quality patterns, identify factors associated with stronger conversion outcomes, and evaluate opportunities to improve the closed-lead rate from approximately **8.1% to a 9.6% target**.

The case study also evaluates a proposed cost-per-lead (CPL) increase from **$30 to $33**. This represents a **10% increase in CPL**. Improving the closed rate from 8.0% to 9.6% would represent a **20% relative increase** in the closed rate.

## Dataset

- **Leads:** 3,021
- **Columns:** 24
- **Period:** April–September 2009
- **Business domain:** Debt-settlement lead generation and advertising

Lead dispositions were grouped into:
- **Good:** Closed, EP Sent, EP Received, EP Confirmed
- **Bad:** Unable to Contact, Invalid Profile, Doesn't Qualify
- **Unknown:** Remaining dispositions without a definitive good/bad outcome

The source workbook, `Analyst_case_study_dataset.xls`, is kept in the local `data/` folder for analysis. It is not committed to this public repository because it may contain personal or confidential information.

## Analysis Workflow

1. Review the dataset, business context, and advertiser call-status definitions.
2. Classify lead dispositions into Good, Bad, and Unknown categories.
3. Analyze the overall quality distribution and call-status composition.
4. Examine monthly lead volume, good-quality rate, and closed rate.
5. Use linear regression to assess the monthly good-quality-rate trend.
6. Compare results across advertiser campaigns, publisher campaigns, traffic partners, debt levels, and phone-verification scores.
7. Translate the findings into acquisition and optimization recommendations.

## Key Findings

- **245 of 3,021 leads were closed**, resulting in an overall closed rate of approximately **8.1%**.
- **393 leads (13.0%)** were classified as Good, **488 (16.2%)** as Bad, and **2,140 (70.8%)** as Unknown.
- The monthly good-quality rate ranged from approximately **9.2% to 16.9%**.
- Linear regression estimated a monthly trend of approximately **+0.43 percentage points**, but it was **not statistically significant (p = 0.606)**.
- Among selected advertiser campaigns, BlueMeter 1DC had an observed closed rate of **14.1%**, Head2 1DC **12.4%**, and Head3 1DC **5.3%**.
- Call Center leads had an observed closed rate of approximately **9.6%**, compared with approximately **8.0%** for Online leads.
- The **$70,000–$90,000 debt** segment had an observed closed rate of approximately **13.7%**.

These are observational comparisons. They do not establish that a campaign, channel, or customer attribute caused better outcomes. Validate findings with sample-size checks and controlled tests before making major targeting or budget changes.

## Visualizations

### Lead quality and call outcomes

![Lead quality distribution](visuals/Lead%20Quality%20Distribution.png)

![Leads by call status](visuals/Leads%20by%20Call%20Status.png)

### Monthly trends

![Monthly lead volume by quality](visuals/Monthly%20Lead%20Volume%20by%20Quality.png)

![Monthly quality rate trends](visuals/Monthly%20Quality%20Rate%20Trends.png)

### Campaign and acquisition performance

![Advertiser campaign](visuals/Advertiser%20Campaign.png)

![Publisher campaign: Online vs Call Center](visuals/Publisher%20Campaign(Online%20vs%20Call%20Center).png)

![Traffic partner](visuals/Traffic%20Partner.png)

### Lead-quality indicators

![Quality rate by debt level](visuals/Quality%20Rate%20by%20Debt%20Level.png)

![Quality by phone verification score — available for recent leads only](visuals/quality-by-phone-verification-score.png)

![Additional analysis](visuals/new.png)

## Recommendations

1. **Test stronger-performing campaigns:** Run controlled scale-up tests for campaigns with higher observed closed rates, while monitoring lead volume and acquisition cost.
2. **Review traffic-partner performance:** Evaluate partners using closed rate, volume, and CPL together rather than conversion rate alone.
3. **Compare acquisition channels:** Test whether Call Center performance advantages persist after accounting for differences in lead mix and cost.
4. **Validate debt-level patterns:** Investigate higher-performing debt segments as potential targeting signals; avoid excluding other segments without testing the impact.
5. **Assess phone verification:** Evaluate verification scores as a potential quality signal, noting that the score is available only for a subset of recent leads.
6. **Improve disposition tracking:** Reduce the proportion of Unknown outcomes through more complete and timely advertiser feedback.

## Repository Structure

```text
Lead-quality-analysis/
├── README.md
├── .gitignore
├── data/
│   ├── Analyst_case_study_dataset.xls  # local source file; not committed publicly
│   └── Directives.pdf
├── reports/
│   └── lead quality analysis.pdf
└── visuals/
    ├── Advertiser Campaign.png
    ├── Lead Quality Distribution.png
    ├── Leads by Call Status.png
    ├── Monthly Lead Volume by Quality.png
    ├── Monthly Quality Rate Trends.png
    ├── Publisher Campaign(Online vs Call Center).png
    ├── Quality Rate by Debt Level.png
    ├── Traffic Partner.png
    ├── quality-by-phone-verification-score.png
    ├── new.png
    └── lead quality analysis.pdf
```

The Excel workbook is part of the local project structure but is intentionally excluded from the public GitHub repository to avoid exposing personal or confidential data.
## Project Files

- [Case study report](reports/lead%20quality%20analysis.pdf)
- [Assignment brief](data/Directives.pdf)

The source workbook `Analyst_case_study_dataset.xls` is kept locally in `data/` and is excluded from the public repository because it may contain personal or confidential information.

## Limitations

- The data covers one publisher and one advertiser over a historical six-month period.
- **70.8% of leads** were classified as Unknown, limiting definitive quality assessment.
- Phone-verification scores were available only for a subset of recent leads.
- Segment-level comparisons are observational and do not prove causation.
- Findings from this historical dataset may not generalize to current campaigns or markets.

## Author

**Rishav Sagar**  
Data Analytics | Marketing Analytics | Business Intelligence
