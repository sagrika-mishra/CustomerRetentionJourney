# Customer Retention Journey Analysis: Telecom Churn Prediction

Telecom businesses lose significant revenue each quarter to customer churn where most retention efforts happen too late, after the customer has already decided to leave. This project uses predictive modelling to identify customers most likely to cancel their subscription in the next three months, quantifies the revenue at risk, and delivers segment-level recommendations that a marketing or CRM team can act on immediately.

## Business Question:
*Which customers are most likely to churn in the next three months, and what targeted actions can be taken to retain them while minimising overall revenue loss?*

For marketing and CRM teams, churn prediction is a direct lever for revenue protection. Knowing who is at risk and how much they are worth means retention spend can be focused where it has the highest impact. This analysis mirrors real marketing analytics work where customer behaviour informs retention strategy and campaign prioritisation, addressing the following objectives:
1. Identify at-risk customers before they churn
2. Quantify revenue exposure by customer segment
3. Prioritise retention spend based on customer lifetime value
4. Deliver actionable campaign recommendations by risk segment

## Dataset:
The dataset contains 7,043 telecom customer records from California, Q3, covering demographics, service usage, billing, and satisfaction data across 46 features.
Key features used:
- **Satisfaction Score**: top churn predictor, contributing 56% of model weight
- **Contract Type**: month-to-month customers carry the highest churn risk
- **Tenure in Months**: shorter tenure combined with low satisfaction signals early churn
- **Monthly Charge**: price sensitivity indicator, most impactful alongside low satisfaction
- **Service Usage Score**: composite measure of how many services the customer actively uses
- **CLTV**: Customer Lifetime Value, used post-prediction to size revenue at risk per segment

Data preparation included handling missing values, dropping irrelevant columns, encoding contract type as an ordinal variable, building a composite service usage score, and standardising continuous variables. CLTV was excluded from model training and reserved for revenue impact analysis.

## Analysis Workflow:
Built a Random Forest Classifier trained on customers with known outcomes: stayed and churned, to learn the behavioural patterns that distinguish the two segments. The model was then applied to current customers to generate individual churn probability scores, which were segmented into three risk tiers. CLTV was mapped onto the high-risk segment to calculate total revenue exposure and prioritise which customers to target first.

**Model accuracy: 93%** across both stayed and churned classes.

## Key Insights:
1. **Satisfaction is the dominant churn driver, not price.** Satisfaction Score accounts for 56% of the model's predictive weight. Customers leave because of poor experience not because of what they pay. Fixing the experience protects revenue more effectively than offering discounts.
2. **Month-to-month customers with short tenure are the most urgent segment.** These customers have no contract penalty and can leave at any renewal point. Combined with lower satisfaction, this group represents the highest immediate churn risk.
3. **197 high-risk customers represent $767,579 in potential revenue loss.** That is 11.2% of the prediction cohort - a small, identifiable group that warrants personalised, prioritised outreach rather than a broad campaign.
4. **Low service engagement is an early warning signal.** Customers using fewer services are getting less value from their subscription, making them easier to win over by a competitor. Increasing service adoption reduces churn risk.
5. **Medium-risk customers are the most cost-effective intervention point.** 91 customers are drifting toward high-risk but have not decided to leave. Reaching them now is cheaper and more likely to succeed than recovering customers who have already disengaged.

## Business Recommendations:
Based on the analysis, retention strategy should be segment-specific.
1. **High-risk customers (197):** Prioritise by CLTV. High-value customers warrant direct, personalised outreach focused on resolving the satisfaction gap, not a generic discount. Month-to-month contract holders within this group are the most time-sensitive. Use CRM or SFMC journey automation to trigger personalised retention sequences based on risk score and value tier.
2. **Medium-risk customers (91):** Intervene before they escalate. Offer an incentive to upgrade from month-to-month to an annual contract. Run a short satisfaction check-in at the 3–6 month tenure mark. Campaigns that drive service adoption in this group increase perceived value and raise the cost of switching.
3. **Low-risk customers (1,470):** Use this stable base for cross-sell and upsell campaigns, satisfied customers are the most receptive audience for additional services. Pay particular attention to newly joined customers in the first 90 days, as early-tenure churn is the most common and preventable failure point.
4. **Operationally:** Refresh churn scores monthly and trigger retention journeys automatically when a customer crosses the medium or high-risk threshold - turning retention from a reactive campaign into a continuously running marketing function.

*Built as part of a marketing analytics portfolio, drawing on hands-on experience with Salesforce Marketing Cloud, CRM journey design, and customer engagement strategy.*
