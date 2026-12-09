# Lead Quality Analysis

**Marketing Analytics | Lead Generation | Conversion Optimization**

## Overview

This project analyzes lead quality and conversion performance for a debt-settlement advertising publisher. Using advertiser call dispositions and acquisition attributes, the analysis identifies segments associated with stronger lead outcomes and develops data-driven recommendations to improve conversion performance.

The dataset contains **3,021 leads generated between April and September 2009**. The business objective is to assess opportunities to improve the closed-lead rate from approximately **8.1% to 9.6%**, supporting a proposed increase in Cost Per Lead (CPL) from **$30 to $33**.

## Business Questions

1. Did lead quality improve or decline over the six-month period, and was the trend statistically significant?
2. Which factors—ad creative, traffic partner, acquisition channel, consumer debt level, and verification score—were associated with different lead outcomes?
3. What practical changes could help reach the 9.6% closed-rate target?

## Dataset Overview

The dataset contains 3,021 lead records and 24 columns. Important variables include:

| Variable | Description |
|---|---|
| CallStatus | Advertiser's final disposition for each lead |
| WidgetName | Advertising creative and form design |
| PublisherZoneName | Placement of the advertisement |
| PublisherCampaignName | Online or Call Center acquisition channel |
| AdvertiserCampaignName | Branded or generic advertising campaign |
| Partner | Traffic acquisition partner |
| DebtLevel | Consumer debt amount |
| PhoneScore / AddressScore | Contact and identity verification indicators |
| Lead Created Date | Used for monthly trend analysis |

### Lead Quality Classification

Lead dispositions are grouped into three categories:

| Group | Included outcomes |
|---|---|
| **Good** | Closed, EP Sent, EP Received, EP Confirmed |
| **Bad** | Unable to Contact, Contacted – Invalid Profile, Contacted – Doesn't Qualify |
| **Unknown** | Remaining outcomes without a definitive good/bad signal |

Unknown outcomes are kept separate rather than being treated as good or bad.

## Analytical Workflow

1. **Data understanding:** Review the business context, variables, and advertiser disposition definitions.
2. **Data preparation:** Prepare lead records and classify call outcomes into quality groups.
3. **Exploratory analysis:** Examine overall quality distribution and call-status composition.
4. **Trend analysis:** Evaluate monthly lead volume, good-quality rate, and closed rate.
5. **Statistical analysis:** Apply linear regression to test the monthly good-rate trend.
6. **Segmentation:** Compare performance across creatives, publisher channels, advertiser campaigns, traffic partners, debt levels, and verification scores.
7. **Recommendations:** Translate the findings into acquisition and optimization actions.

## Key Findings

### 1. Overall Lead Outcomes

- **3,021** total leads analyzed.
- **245** closed leads, representing an **8.1%** closed rate.
- **393** good-quality leads (**13.0%** of all leads).
- **488** bad-quality leads (**16.2%**).
- **2,140** unknown-quality leads (**70.8%**).

Among the 881 leads with a definitive good or bad signal, 44.6% were classified as good and 55.4% as bad.

### 2. Lead Quality Trends

The monthly good-quality rate varied from approximately **9.2% to 16.9%**. Linear regression estimated a slope of about **+0.43 percentage points per month**, but the trend was **not statistically significant (p = 0.606)**.

**Business insight:** The observed fluctuations do not establish a consistent upward or downward trend. Changes in traffic mix and advertiser follow-up are plausible factors to investigate.

### 3. Advertising Creative Performance

| Creative | Closed rate |
|---|---:|
| BlueMeter 1DC | 14.1% |
| Head2 1DC | 12.4% |
| Standard 1DC | 9.2% |
| CreditSolutions 1DC | 7.8% |
| Head3 1DC | 5.3% |

BlueMeter 1DC and Head2 1DC exceeded the 9.6% target in the observed data, while Head3 1DC was the weakest of these listed creatives.

### 4. Acquisition Channel and Traffic Partner

- Call Center leads recorded a **9.6%** closed rate, compared with approximately **8.0%** for online leads.
- AdKnowledge recorded approximately **12.3%** closed rate.
- Yahoo recorded approximately **7.7%** closed rate.

**Business insight:** Higher-performing traffic partners and the Call Center channel are candidates for measured scale-up tests. Segment rates should be considered alongside sample sizes.

### 5. Consumer Debt Level

- The **$70,000–$90,000** debt segment recorded a closed rate of approximately **13.7%**.
- The **$10,000–$15,000** segment also performed relatively well.
- The **$7,500–$10,000** segment recorded approximately **5.0%**.
- The **greater-than-$100,000** segment recorded approximately **3.7%**.

### 6. Phone Verification

Phone verification scores were available only for a subset of more recent leads. The report found that Score 5 had a **16.16% good-quality rate** and an **8.72% closed rate**. Score 4 and Score 2 showed lower observed closed rates.

**Business insight:** Verification scores may be useful quality indicators, but their coverage and predictive value should be validated before they are used as hard filtering rules.

## Recommendations

1. **Test scaling BlueMeter 1DC and Head2 creatives.** Both exceeded the target closed rate in the observed sample.
2. **Test increased allocation to AdKnowledge.** Its observed closed rate was stronger than Yahoo's.
3. **Evaluate a minimum debt threshold.** The lower-debt segment underperformed, but monitor lead volume and downstream impact before excluding leads.
4. **Pilot phone verification as a quality signal.** Validate score coverage and incremental conversion impact before using it as a rejection rule.
5. **Expand the Call Center channel through a measured test.** Its observed closed rate reached the 9.6% target.
6. **Review low-performing creatives such as Head3 1DC** and redirect traffic only after validating the result with an experiment.

## Revenue Opportunity

The analysis evaluates a target improvement from an **8.0% baseline closed rate to 9.6%**. The proposed CPL change from **$30 to $33** is a **10% increase in revenue per lead**, while the change from 8.0% to 9.6% is a **20% relative improvement in the closed rate**.

The recommendations are optimization hypotheses, not a guarantee of achieving the target. A controlled rollout with ongoing measurement is needed to establish actual impact.

## Project Assets

Suggested repository organization:

- `reports/` — final analytical report.
- `visuals/` — supporting charts and figures.
- `notebooks/` — analysis notebook, if included.
- `data/README.md` — dataset documentation.

## Limitations

- The dataset covers one publisher and one advertiser over April–September 2009.
- A large share of outcomes (**70.8%**) are classified as unknown.
- Verification scores are not available for the full date range.
- Segment-level rates are observational and do not establish causation.
- Historical results may not generalize to current campaigns or markets.

## Data Privacy

The source data includes personal information such as names and email addresses. **The raw dataset should not be published.** Only include a properly anonymized dataset when you have permission to share it.

## Author

**Rishav Sagar**  
Data Analytics | Marketing Analytics | Business Intelligence
