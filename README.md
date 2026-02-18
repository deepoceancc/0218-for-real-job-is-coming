# 0218-for-real-job-is-coming
Current status
You are on Day 4 of the Python/Pandas weekly plan.
You have practiced:
Reading CSVs
Counting / summarizing values
Groupby basics
You have foundation skills, but not yet confident to take full freelance jobs.
You are motivated to start small, even for low pay, as long as it becomes real.

2️⃣ Goals for this week (Wed–Sun)
Primary goal: Prepare to apply for entry-level freelance data tasks
Secondary goal: Build confidence and real examples you can show clients
Steps:
Wed–Thu: Consolidate basic Pandas
Practice realistic tasks:
Clean messy CSVs (remove duplicates, handle missing data)
Summarize sales or orders per country
Export cleaned/aggregated data to Excel
Build 1 small sample project in a notebook
Example: Take a messy dataset → clean → summarize → output table or chart
This gives you portfolio material.
# # Remove extra spaces in all string cells
df = df.applymap(lambda x: x.strip() if isinstance(x, str) else x)
applymap() → applies a function to every cell in the dataframe.
lambda x: x.strip() if isinstance(x, str) else x → checks if the cell is a string.
If yes → strip() removes spaces at the start and end.
If not (like a number) → leaves it as is.
##
for col in df.select_dtypes(include='object').columns:
    df[col] = df[col].map(lambda x: x.strip().lower())

    ##Step 4: Clean column content (remove spaces, standardize text)

    Step 4 – Clean Column Content (Text inside columns)
# Step 4: Clean text inside columns
# Select only text columns
Step 5: Mini Project – Summarize Orders by Country
Export it for a client:
country_summary.to_csv('country_summary.csv')
