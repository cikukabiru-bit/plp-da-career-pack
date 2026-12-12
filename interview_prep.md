# Interview preparation

Prepared answers for a junior data analyst interview. Each technical answer gives a short definition, then an example from my own projects, because interviewers remember examples more than definitions.

---

## Part 1 · Technical questions

### 1. Explain a LEFT JOIN.

A `LEFT JOIN` returns **every row from the left table** and the matching rows from the right table. Where there is no match, the right table's columns come back as `NULL`. An `INNER JOIN`, by contrast, keeps only the rows that match in both tables.

**Example from my capstone:** to measure activation I joined `customers` (left) to `transactions` (right):

```sql
SELECT c.acquisition_channel,
       COUNT(DISTINCT c.customer_key)                                   AS customers,
       COUNT(DISTINCT CASE WHEN t.status = 'Success' THEN c.customer_key END) AS activated
FROM customers AS c
LEFT JOIN transactions AS t ON t.customer_key = c.customer_key
GROUP BY c.acquisition_channel;
```

An `INNER JOIN` would have silently dropped the customers who signed up but never transacted, which is exactly the group I needed to count. Social media customers turned out to have the lowest activation (65%).

**Common follow-up:** finding rows with *no* match, an "anti-join": `LEFT JOIN … WHERE right_table.key IS NULL`. I used this to count customers active in October who made no payment in November.

### 2. How do you handle missing data?

I follow four steps:

1. **Measure it first:** how many values are missing, in which columns, and whether the gaps are random or concentrated in one group (one branch, one month, one data source).
2. **Ask why it is missing:** a field that was never collected, a system error and "the answer is zero" need different treatment.
3. **Choose the treatment to fit the field and the decision:**
   * **Drop the rows** when the value cannot be estimated sensibly and the rows are few. Example: in my capstone, 0.4% of transactions had no amount, and I dropped them because a payment amount can't be guessed.
   * **Keep the row with a label** when the rest of the record is still useful. Example: customers with no county became "Unknown", so their transactions still counted towards revenue.
   * **Impute** when there is a defensible pattern. Example: one missing month of marketing spend was interpolated from the months either side and flagged with `spend_imputed = 1`.
4. **Document and test the effect:** I log every decision in a cleaning log and check whether the headline numbers change much with and without the affected rows.

### 3. When would you use the mean versus the median?

* The **mean** uses every value, so it suits roughly symmetric data and totals (for example, average revenue per customer when budgeting).
* The **median** is the middle value, so it is **robust to outliers and skew**. It is better for "typical" values when a few large values pull the mean up.

**Example:** payment amounts are strongly right-skewed. Airtime top-ups are typically about KES 100, while a few transfers run into tens of thousands. I reported medians and used log-scale charts for amounts, and used means only where the total matters, such as revenue per active customer. If the mean is far above the median, that tells me the distribution is skewed.

### 4. What does a p-value mean?

A p-value is **the probability of seeing a result at least as extreme as the one observed, if there were really no effect** (if the null hypothesis were true). A small p-value (below the chosen threshold, usually 0.05) means the result would be unlikely by chance alone, so we reject the null hypothesis.

What it is **not**:
* It is not the probability that the null hypothesis is true.
* It says nothing about how big or important the effect is. For that I report the effect size and a confidence interval.

**Example:** in my Week 5 A/B test, the simplified sign-up screen converted 13.8% of users against 10.5%, with a chi-square p-value of 0.006 and a 95% confidence interval of +1.0 to +5.7 percentage points. I explained it as "very unlikely to be chance, and even the low end of the range is worth having", and flagged that the test was under-powered, so the true lift is probably smaller than measured.

### 5. Sales dropped suddenly last week. How would you investigate?

I would work from "is it real?" to "where?" to "why?":

1. **Check the data first.** Is last week complete, or did a data feed fail, a report filter change or a public holiday fall in the week? Many "drops" are data or calendar problems.
2. **Size it.** Compare with the previous week, the same week last year and the normal range, so we know whether it is unusual.
3. **Break it down.** Split the change by region or branch, channel, product, customer type and new versus returning customers, and find which segment explains most of the drop.
4. **Look for causes in that segment:** stock-outs, price changes, a competitor promotion, a failed payment system, website downtime, a marketing campaign that ended.
5. **Confirm and recommend.** Talk to the team closest to that segment, test the explanation against the data, and recommend an action with the expected recovery.

**Example from my capstone:** revenue stopped growing in September. Breaking it down showed that sign-ups were steady but the mix had shifted to social media, whose customers lapse fastest, and that USSD payment failures were driving churn. Those findings led to the recommendation.

---

## Part 2 · Behavioural questions (STAR method)

### Story 1 · "Tell me about a time you worked with messy or unreliable data."

**Situation.** At the African Women Studies Centre (University of Nairobi), the Women in Leadership Programme ran a baseline survey in 2026. The raw survey export could not be analysed as it was: some variables were mislabelled and there were duplicate records.

**Task.** I was responsible for turning the raw data into a clean, organised dataset and producing the findings the programme team needed for its planning.

**Action.**
* I audited the export, found and removed duplicate records, and corrected the mislabelled variables against the questionnaire.
* I built an organised Excel workbook from the raw data, structured so that each programme theme could be analysed.
* I analysed the clean data and wrote four findings documents: demographics, childcare, kitchenette provision and feminist economics, each linked to the programme's intended learning outcomes. I also integrated qualitative data from key informant interviews and focus groups into a childcare findings document.

**Result.** The programme had a clean, deduplicated baseline of **1,334 respondents** and four findings documents its team could use to plan the childcare and workplace-support components. I also learned to document every cleaning decision, so that the baseline can be compared fairly with the follow-up survey.

### Story 2 · "Tell me about a time you had to coordinate data from many people under a deadline."

**Situation.** In June–August 2026 I was a research assistant on a supply chain Activity-Based Costing exercise for the Kenya Medical Supplies Authority (KEMSA). The costing depended on cost, staffing and activity data held by **nine different departments**, from Procurement and Warehousing to Finance and Security, each recording it differently.

**Task.** My job was to collect and validate the departmental data and turn it into costing sheets that management could trust.

**Action.**
* I worked with each department to collect its activity worksheets and cost-driver data, and cleaned and structured them in Excel to a common format.
* I reconciled the figures against source documents and cross-checked asset, fleet and insurance records, and flagged gaps back to the departments.
* I developed departmental costing sheets and a consolidated costing dashboard, and prepared status, reconciliation and source-cleanup reports so management could see progress and open issues.
* I also prepared the programme for the validation workshop where departments reviewed the results.

**Result.** All nine departments' data was brought into one consistent costing model with a consolidated dashboard, ready for validation with the departments. The exercise taught me to agree a common data template with stakeholders at the start, which saves days of reconciliation later.

---

## Quick reminders for the interview

* Lead with the answer, then the example, then stop.
* Use numbers from my projects: **7,000 customers, 66,000 transactions, 27-point retention gap, p < 0.001** (capstone); **13.8% vs 10.5% conversion, p = 0.006** (Week 5).
* Be ready to open the capstone repository and walk through `src/cleaning.py`, one SQL window function and the chi-square test.
