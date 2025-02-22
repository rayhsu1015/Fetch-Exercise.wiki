Are there any data quality issues present?
Ans: There are multiple missing values within each file that would cause some issues in running SQL queries on these files:
  PRODOCUTS_TAKEHOME.csv
    - Category_1 field has 111 missing values
    - Category_2 field has 1,424 missing values.
    - Category_3 field has 60,566 missing values.
    - Category_4 field has 778,093 missing values.
    - Manufacturer and Brand fields have over 220,000 missing values
    - Barcode field has 4,025 values
  TRANSACTIONS_TAKEHOME.csv
    - Barcode field has 5,762 missing values
  USER_TAKEHOME.csv
    - Birth_Date field has 3,675 missing values
    - STATE field has 4,812 missing values
    - LANGUAGE field has 30,508 missing values.
    - GENDER has 5,892 missing values

Are there any fields that are challenging to understand?
  - BARCODE is stored as a float which can lead to precision issues.
  - The date fields (CREATED_DATE, BIRTH_DATE in the USER_TAKEHOME) include time components (.000 Z), which may need to be parsed out or kept as a separate column in a TIMES format.
  - In the TRANSACTION_TAKEHOME file, FINAL_QUANTITY has entries like "zero" instead of numerical values. This can cause calculation issues when aggregating this field. This is also kept as a string instead of numerical 0.

Provide SQL Queries:
- What are the top 5 brands by receipts scanned among users 21 and over?
    WITH UserAge AS (
        SELECT ID, 
               DATE_PART('year', AGE(CURRENT_DATE, CAST(BIRTH_DATE AS DATE))) AS AGE
        FROM USER_TAKEHOME
    ),
    FilteredUsers AS (
        SELECT ID FROM UserAge WHERE AGE >= 21
    )
    SELECT P.BRAND, COUNT(T.RECEIPT_ID) AS RECEIPT_COUNT
    FROM TRANSACTION_TAKEHOME T
    JOIN PRODUCTS_TAKEHOME P ON T.BARCODE = P.BARCODE
    JOIN FilteredUsers U ON T.USER_ID = U.ID
    WHERE P.BRAND IS NOT NULL
    GROUP BY P.BRAND
    ORDER BY RECEIPT_COUNT DESC
    LIMIT 5;

Results:
1. Coca-cola
2. Pepsi
3. Lays
4. Cheetos
5. Hersheys

- Which is the leading brand in the Dips & Salsa category?
SELECT P.BRAND, SUM(CAST(T.FINAL_SALE AS NUMERIC)) AS TOTAL_SALES
FROM TRANSACTION_TAKEHOME T
JOIN PRODUCTS_TAKEHOME P ON T.BARCODE = P.BARCODE
WHERE P.CATEGORY_2 = 'Dips & Salsa'
GROUP BY P.BRAND
ORDER BY TOTAL_SALES DESC
LIMIT 1;

Results:
Tostitos with 5834 transactions with Pace in close second with 5810 transactions.

- Who are Fetch’s power users?
Assumptions: Assuming that power users are Fetch's users with the highest number of scanned receipts.
SELECT USER_ID, COUNT(RECEIPT_ID) AS RECEIPT_COUNT
FROM TRANSACTION_TAKEHOME
GROUP BY USER_ID
ORDER BY RECEIPT_COUNT DESC
LIMIT 10;

Results: Top 10 User_Id and the count of their receipt id.
USER_ID	           Count of Receipt ID
64e62de5ca929250373e6cf5	22
604278958fe03212b47e657b	20
62925c1be942f00613f7365e	20
64063c8880552327897186a5	18
609af341659cf474018831fb	14
60a5363facc00d347abadc8e	14
61d5f5d2c4525a3a478b386b	14
624dca0770c07012cd5e6c03	14
6327a07aca87b39d76e03864	14
5c8fdcc79d47895c54a6fe22	12

- Email to stakeholders for the following questions:
  - Key data quality issues and outstanding questions about the data
  - One interesting trend in the data
    - Use a finding from part 2 or come up with a new insight
  - Request for action: explain what additional help, info, etc. you need to make sense of the data and resolve any outstanding issues

Subject: Data Investigation Summary – Key Findings & Next Steps

Hi [Stakeholder],

I’ve completed an initial analysis of our transaction, product, and user data, and here are some key findings:

Data Quality Issues & Outstanding Questions
- Some user birthdates and account creation dates appear to be missing or incorrect, which could impact age-based and account tenure-based insights.
- There are inconsistencies in product categorization, particularly in the Health & Wellness and Dips & Salsa categories. Can we confirm if these product mappings are accurate?
- A few transactions have null or non-numeric final sale values—do we have a standard process for handling these?

Interesting Trend
- Fetch’s most engaged users ("power users") scan significantly more receipts than the average user. This suggests an opportunity to better understand their behavior and potentially design loyalty incentives to drive broader engagement.

Next Steps & Request for Action
1. Data Cleanup – Can we work with the data team to address missing birthdates, incorrect dates format, and standardize product categories? There are also a lot of missing values under several fields.
2. Context on Power Users – Do we have qualitative insights (e.g., surveys, app usage data) that explain why certain users scan more receipts?
3. Validation of Growth Data – The year-over-year growth analysis shows a trend, but I’d like to confirm the methodology aligns with our business reporting.

Would love to discuss this further and refine the approach—let me know your thoughts!

Regards,
Raymond Hsu
Senior Data Analyst - Fetch
