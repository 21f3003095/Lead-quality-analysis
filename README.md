# Lead Quality Analysis

**Marketing Analytics | Lead Generation | Conversion Optimization**

A business-focused analysis of lead quality and conversion performance for a debt-settlement advertising publisher. The project examines 3,021 leads generated between April and September 2009 to identify segment-level opportunities for improving the closed-lead rate.

## Business Objective

Evaluate whether lead quality changed over time, identify the acquisition and customer attributes associated with stronger outcomes, and assess opportunities to improve the closed-lead rate from approximately **8.1% to the 9.6% target**.

The case study also considers a proposed CPL change from **$30 to $33**. This is a 10% increase in CPL, while moving from an 8.0% to 9.6% closed rate is a 20% relative improvement in the closed rate.

## Dataset

- **Records:** 3,021 leads
- **Fields:** 24 columns
- **Period:** April–September 2009
- **Domain:** Debt-settlement lead generation and advertising

Lead dispositions were grouped as Good (Closed, EP Sent, EP Received, EP Confirmed), Bad (Unable to Contact, Invalid Profile, Doesn't Qualify), and Unknown (remaining dispositions without a definitive good/bad signal).

The raw Excel workbook is intentionally excluded because it contains personal information. See [data/README.md](data/README.md).

## Analysis Workflow

1. Understand the dataset, business context, and advertiser call-status definitions.
2. Classify advertiser dispositions into Good, Bad, and Unknown lead-quality groups.
3. Explore overall lead-quality distribution and call-status composition.
4. Analyze monthly lead volume, good-quality rate, and closed rate.
5. Apply linear regression to test the monthly good-quality-rate trend.
6. Compare performance across advertising creatives, publisher campaigns, traffic partners, debt levels, and phone-verification scores.
7. Translate segment-level findings into practical acquisition and optimization recommendations.

## Key Findings

- **3,021** leads were analyzed; **245** were closed, giving an overall closed rate of approximately **8.1%**.
- **393 (13.0%)** leads were classified as Good, **488 (16.2%)** as Bad, and **2,140 (70.8%)** as Unknown.
- The monthly good-quality rate varied from approximately **9.2% to 16.9%**.
- Linear regression estimated a monthly slope of approximately **+0.43 percentage points**, but the trend was **not statistically significant (p = 0.606)**.
- Selected creative-level results showed higher observed closed rates for BlueMeter 1DC (**14.1%**) and Head2 1DC (**12.4%**) than for Head3 1DC (**5.3%**).
- Call Center leads recorded approximately **9.6%** closed rate compared with approximately **8.0%** for Online leads.
- The $70,000–$90,000 debt segment recorded an observed closed rate of approximately **13.7%**.

These are observational segment comparisons, not proof of causation. Sample sizes and controlled experiments should be considered before changing traffic allocation or lead filters.

## Visualizations

### Lead quality overview

![Lead quality distribution](visuals/lead-quality-distribution.webp)

![Leads by call status](visuals/leads-by-call-status.webp)

### Monthly trends

![Monthly lead volume by quality](visuals/monthly-lead-volume-by-quality.webp)

![Monthly quality rate trends](visuals/monthly-quality-rate-trends.webp)

### Acquisition and campaign performance

![Advertiser campaign performance](visuals/advertiser-campaign-performance.webp)

![Publisher campaign: Online vs Call Center](visuals/publisher-campaign-online-vs-call-center.webp)

![Traffic partner performance](visuals/traffic-partner-performance.webp)

### Lead-quality drivers and opportunities

![Quality rate by debt level](visuals/quality-rate-by-debt-level.webp)

![Quality by phone verification score](visuals/quality-by-phone-verification-score.webp)

![Opportunity matrix: segment volume vs closed rate](visuals/opportunity-matrix-segment-volume-vs-closed-rate.webp)

## Recommendations

1. Run controlled scale-up tests for creatives with stronger observed closed rates, including BlueMeter 1DC and Head2 1DC.
2. Evaluate traffic-partner allocation using conversion rate, volume, and acquisition economics together.
3. Test channel-level changes for Call Center versus Online acquisition.
4. Investigate debt-level segments as targeting signals; do not exclude segments without validating volume and downstream impact.
5. Evaluate phone-verification scores as a quality signal, accounting for their availability only on a subset of recent leads.
6. Monitor unknown dispositions and advertiser follow-up so that lead quality is not judged only on incomplete outcomes.

## Repository Structure

```text
Lead-quality-analysis/
├── README.md
├── .gitignore
├── data/
│   └── README.md
├── reports/
│   └── lead-quality-analysis-report.pdf
└── visuals/
    ├── advertiser-campaign-performance.webp
    ├── lead-quality-distribution.webp
    ├── leads-by-call-status.webp
    ├── monthly-lead-volume-by-quality.webp
    ├── monthly-quality-rate-trends.webp
    ├── opportunity-matrix-segment-volume-vs-closed-rate.webp
    ├── publisher-campaign-online-vs-call-center.webp
    ├── quality-by-phone-verification-score.webp
    ├── quality-rate-by-debt-level.webp
    └── traffic-partner-performance.webp
```

## Report

The full case-study report is available at [reports/lead-quality-analysis-report.pdf](reports/lead-quality-analysis-report.pdf).

## Limitations

- The dataset represents one publisher and one advertiser over a historical six-month period.
- 70.8% of leads were classified as Unknown.
- Phone-verification scores were available only for a subset of recent leads.
- Segment-level rates are observational and do not establish causation.
- Historical findings may not generalize to current campaigns or markets.

## Author

**Rishav Sagar**  
Data Analytics | Marketing Analytics | Business Intelligence
