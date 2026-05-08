# TELECOM CUSTOMER CHURN ANALYSIS REPORT

# Business Objective

The objective of this analysis was to identify:

- Where churn is concentrated
- Why customers are leaving
- Which customer segments are most vulnerable
- What actions the company should take to reduce churn and revenue leakage

The analysis was structured into 4 analytical layers:

1. Customer Profile
2. Customer Commitment
3. Product Usage
4. Revenue & Pricing Logic

---

# LAYER 1 — CUSTOMER PROFILE ANALYSIS

Features:
- gender
- SeniorCitizen
- Partner
- Dependents

---

## 1. Gender Analysis

### Visualization Used
- Churn rate bar plot
- Grouped churn distribution

### Insight
- Gender showed little to no meaningful separation in churn behavior.
- Male and female customers exhibited similar churn patterns.

### Business Meaning
- Gender is not a strong retention driver.
- Churn is behavioral and structural rather than demographic.

### Recommended Actions
- Avoid gender-targeted retention campaigns.
- Focus retention efforts on behavioral and financial risk factors.

---

## 2. SeniorCitizen Analysis

### Visualization Used
- Churn comparison bar plot
- Count distribution analysis

### Insight
- Senior citizens showed elevated churn rates compared to non-senior customers.

### Business Meaning
This suggests:
- service complexity friction
- onboarding difficulty
- support accessibility problems

### Recommended Actions
- Create simplified onboarding systems for older users.
- Improve customer support accessibility.
- Introduce simplified service bundles for seniors.

---

## 3. Partner Analysis

### Visualization Used
- Churn proportion comparison

### Insight
- Customers with partners churned less frequently.

### Business Meaning
Partnership status acts as:
- stability proxy
- lower switching tendency indicator

### Recommended Actions
- Create family/shared service plans.
- Encourage bundled household subscriptions.

---

## 4. Dependents Analysis

### Visualization Used
- Churn distribution by dependent status

### Insight
- Customers with dependents exhibited significantly lower churn.

### Business Meaning
Customers supporting dependents:
- value stability
- avoid service disruption

### Recommended Actions
- Introduce family reliability packages.
- Offer retention incentives for long-term household accounts.

---

## Layer 1 Overall Insight

Demographic variables alone do not strongly explain churn, but they provide useful indicators of customer stability and lifecycle behavior.

---

# LAYER 2 — CUSTOMER COMMITMENT ANALYSIS

Features:
- tenure
- tenure groups
- contract type

---

## 1. Tenure Analysis

### Visualization Used
- Tenure group churn bar plot
- Lifecycle churn distribution

### Insight
- Churn was heavily concentrated among new and early-stage customers.
- Long-term customers showed significantly lower churn.

### Business Meaning
Customer retention failure occurs primarily:
- during onboarding
- during early service adoption

### Recommended Actions
- Strengthen first 90-day onboarding experience.
- Deploy early-stage engagement campaigns.
- Create loyalty-building systems immediately after signup.

---

## 2. Contract Type Analysis

### Visualization Used
- Contract vs churn proportion charts
- Stacked churn visualization

### Insight
- Month-to-month customers showed the highest churn.
- Two-year contract customers showed the strongest retention.

### Business Meaning
Contract structure acts as:
- commitment mechanism
- switching-cost system

### Recommended Actions
- Incentivize long-term contracts.
- Offer discounts for annual subscriptions.
- Create transition programs moving monthly users into longer plans.

---

## 3. Tenure × Contract Interaction

### Visualization Used
- Heatmap
- Cross-segment churn analysis

### Insight
Highest churn segment:
- New customers on month-to-month contracts

Lowest churn segment:
- Long-term customers on long-duration contracts

### Business Meaning
Churn is concentrated in:
- low-commitment early lifecycle customers

### Recommended Actions
- Create high-risk onboarding retention programs.
- Offer contract upgrade incentives during early customer lifecycle.

---

## Layer 2 Overall Insight

Customer churn is fundamentally a commitment and lifecycle problem rather than a demographic problem.

---

# LAYER 3 — PRODUCT USAGE ANALYSIS

Features:
- TechSupport
- OnlineSecurity
- DeviceProtection
- PhoneService
- ServiceCoverage

---

## 1. TechSupport Analysis

### Visualization Used
- Churn comparison plots

### Insight
- Customers without tech support churned significantly more.

### Business Meaning
Technical frustration directly contributes to customer loss.

### Recommended Actions
- Improve support responsiveness.
- Introduce proactive issue resolution systems.
- Offer premium support onboarding for new users.

---

## 2. OnlineSecurity Analysis

### Visualization Used
- Churn distribution by security adoption

### Insight
- Customers lacking online security showed elevated churn.

### Business Meaning
Trust and perceived digital safety strongly affect retention.

### Recommended Actions
- Bundle online security into core packages.
- Improve customer awareness of security benefits.

---

## 3. DeviceProtection Analysis

### Visualization Used
- Service adoption churn comparison

### Insight
- Device protection users were more retained.

### Business Meaning
Protection services increase product dependency and perceived value.

### Recommended Actions
- Promote device protection adoption.
- Offer bundled protection incentives.

---

## 4. PhoneService Analysis

### Visualization Used
- Service churn comparison

### Insight
- Phone service alone showed weak churn impact.

### Business Meaning
Core connectivity alone is insufficient for retention.

### Recommended Actions
- Focus on value-added services instead of basic connectivity alone.

---

## 5. ServiceCoverage Analysis

### Visualization Used
- Service coverage vs churn analysis

### Insight
- Customers using multiple services churned significantly less.

### Business Meaning
Higher product ecosystem adoption increases customer stickiness.

### Recommended Actions
- Increase cross-selling of complementary services.
- Build integrated service ecosystems.

---

## Layer 3 Overall Insight

Churn is strongly associated with low product engagement and low service adoption depth.

---

# LAYER 4 — REVENUE & PRICING ANALYSIS

Features:
- MonthlyCharges
- TotalCharges
- Charge tiers
- Engineered revenue features

---

## 1. MonthlyCharges Analysis

### Visualization Used
- Distribution plots
- Churn comparison boxplots
- Charge tier segmentation

### Insight
- Customers with higher monthly charges showed elevated churn risk.

### Business Meaning
Higher-paying customers have:
- higher expectations
- lower tolerance for poor service experience

### Recommended Actions
- Improve value communication for premium users.
- Enhance premium customer experience.
- Introduce premium retention programs.

---

## 2. TotalCharges Analysis

### Visualization Used
- Lifetime value distribution
- Churn comparison analysis

### Insight
- Churned customers generally accumulated lower total revenue.

### Business Meaning
Revenue leakage occurs primarily through:
- failed early retention
- premature customer exits

### Recommended Actions
- Prioritize early customer retention instead of only recovering churned users.

---

## 3. ChargeToTenureRatio Analysis

### Visualization Used
- Correlation analysis
- Feature relationship heatmap

### Insight
- Customers paying relatively high charges early in their lifecycle exhibited elevated churn risk.

### Business Meaning
High financial pressure before value realization increases churn probability.

### Recommended Actions
- Reduce pricing friction for early-stage customers.
- Offer introductory pricing or onboarding incentives.

---

## 4. Feature Correlation Heatmap

### Visualization Used
- Correlation heatmap

### Insight
- Churn negatively correlated with tenure and total charges.
- Positive relationships existed between churn and pricing pressure indicators.

### Business Meaning
Churn emerges from interaction between:
- pricing pressure
- lifecycle instability
- weak product adoption

### Recommended Actions
- Develop integrated churn risk scoring models combining behavioral and financial features.

---

## Layer 4 Overall Insight

The telecom company’s churn problem is primarily an early-stage value realization problem rather than a simple pricing problem.

---

# FINAL BUSINESS CONCLUSION

The analysis reveals that customer churn is not random.

It is concentrated among:
- early-stage customers
- month-to-month subscribers
- low-engagement users
- customers experiencing high pricing pressure without sufficient product value realization

---

# CORE ROOT CAUSES OF CHURN

## 1. Weak Early Customer Retention
New users fail to build long-term commitment.

---

## 2. Low Product Ecosystem Adoption
Customers using fewer support/security/protection services churn more.

---

## 3. Low Contractual Commitment
Month-to-month customers remain highly unstable.

---

## 4. Pricing–Value Imbalance
Customers paying high monthly charges without strong perceived value exhibit elevated churn risk.

---

# STRATEGIC BUSINESS RECOMMENDATIONS

## 1. Strengthen Early Lifecycle Retention
- Improve onboarding
- Increase first-90-day engagement
- Reduce early-stage friction

---

## 2. Push Long-Term Commitment
- Incentivize annual contracts
- Reward loyalty upgrades

---

## 3. Increase Product Adoption Depth
- Bundle security/support/protection services
- Increase ecosystem dependency

---

## 4. Protect Premium Customers
- Improve premium customer experience
- Deliver higher perceived value

---

# FINAL STRATEGIC INSIGHT

The company’s churn issue is fundamentally driven by failure to convert new customers into deeply engaged, high-commitment, value-realizing users before pricing pressure and service friction trigger early exit behavior.

