# Mock interview reflection

## The mock interview

| | |
|---|---|
| **Interviewer** | Wilmar Achieng, a colleague |
| **Date and length** | [Day] December 2026, about 20 minutes |
| **Format** | Video call (Google Meet) |
| **Role we practised for** | Junior Data Analyst at a Kenyan fintech company |
| **Questions asked** | 1. Tell me about yourself. 2. Walk me through your capstone project. 3. Explain the difference between a LEFT JOIN and an INNER JOIN. 4. How do you handle missing data? 5. What does a p-value tell you? 6. Tell me about a time you worked with messy data. 7. Do you have any questions for us? |

## What went well

* **I told the capstone story clearly and with numbers.** I opened with the business problem (revenue had stalled even though about 640 people were signing up every month) and backed it up with the key finding: 68% of referral customers were still active after 60 days, against 41% of social media customers. Wilmar said it was easy to follow and sounded like a real business recommendation, not a class exercise.
* **My research background came across as a strength.** In the messy-data question I used the Women in Leadership baseline survey, where I removed duplicate records and fixed mislabelled variables to get a clean dataset of 1,334 respondents. Because it was real work, I answered confidently and could handle the follow-up questions.
* **The missing-data answer was structured.** I measured the gaps first, explained why they mattered, then gave three treatments with an example of each (dropping amounts that can't be estimated, labelling unknown counties, interpolating one month of spend). Wilmar liked that I explained *why* I chose each treatment.

## What I will improve

* **My answers were too long.** "Tell me about yourself" ran to almost three minutes, and I spent too long on my academic background before mentioning data analysis. I need a 60–90 second version that leads with "I'm an economist turned data analyst" and ends with the capstone.
* **I hesitated when explaining the code.** When asked how my cleaning function works, I described what it does but struggled to walk through the code step by step. I need to be able to explain `clean_pesapap()`, one SQL window function and the chi-square test line by line, because the Demo Day panel and real employers will ask.
* **The p-value answer was not precise.** I first said the p-value is "the probability that the result is true", then corrected myself. I need to practise the exact definition (the probability of a result at least this extreme if there were no real effect) and to add effect size and confidence intervals without being prompted.
* **I didn't have good questions for the interviewer.** I only asked about the team size. I should prepare two or three thoughtful questions, for example how the team measures success in the first 90 days and which tools the analysts use day to day.

## Interviewer's feedback

> "Your business story is strong and your numbers are memorable. Shorten your introduction, get more comfortable talking through your own code, and practise the stats definitions until they're automatic."

## Practice plan for the next two weeks

| When | What I will do | How I will know it worked |
|---|---|---|
| Daily, 15 minutes | Answer one technical question from `interview_prep.md` out loud, timed to 90 seconds, and record it on my phone | Answers fit in 90 seconds and include one example |
| Daily for one week | Practise a 60–90 second "tell me about yourself" until it flows | I can give it in under 90 seconds without notes |
| Twice a week | Open the capstone repository and explain `src/cleaning.py`, one SQL window function and the chi-square cell out loud, line by line | I can walk through all three in 3 minutes without reading from the screen |
| Twice a week | Write one SQL query (JOIN, `GROUP BY … HAVING`, window function) on the capstone database from memory | Each query runs correctly on the first or second attempt |
| Before the next interview | Prepare three questions to ask an interviewer | I have them written down and can ask them naturally |
| In two weeks | A second mock interview with a different interviewer | The four improvement points above no longer come up |
