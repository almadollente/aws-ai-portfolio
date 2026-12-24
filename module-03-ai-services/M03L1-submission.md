# Module 3 Lab 1: PII Redaction Pipeline with Amazon Comprehend

Name: Alma Dollente   Date: 12/12/2026

Fill this in as you work. Sections marked PREDICT must be written before you run the step.

---

## 1. Your unique values

These make your submission yours. Fill them in from your own account and your own run.

- **Your Region:** us-west-2
- **Your S3 bucket name:** cs79f-m3-ad-1
- **The lowest confidence score you saw on any detection:** 0.95
- **Your chosen confidence cutoff and the one sentence reason for it:** 
> 0.96
> In a healthcare setting, setting a cutoff too high risks leaking sensitive patient information, violating HIPPA, whereas one too low risks over-redacting clinical numbers or lab values needed for patient care, so 0.96 includes high certainty identifiers but will filter out false positives.
- **The line number where something personal was still visible, if you found one:** Nothing personal found in lines 1–12

## 2. Predictions, written in advance

Write the prediction BEFORE running. Then run, record the actual, and explain the gap. A wrong prediction reasoned honestly earns full credit.

### Step 1: Before you choose Analyze, predict this: will the Entities tab list MORE items, FEWER items, or the SAME items as the PII tab for this ticket?

**My prediction (written before running):**

> I predict the Entities tab will list more items than the PII tab because it detects entities like dates, quantities, and locations, but the PII tab finds indentifable labels.

**What actually happened:**

> On the Entity Tab there were 3 entities of type "person" and two "Other", all with confidence score 0.99+.
> On PII tab in Offsets view, there were also 3 entities ll with confidence score 0.99+, however they had different and specific types "Name", "Email", "Phone".

**Why the difference, or why I was right:**

> I was wrong, Entities tab and PII tab listed the same number of items however entities labeled less types and was more general.

## 3. Break it on purpose

Paste the exact error text. Not a description of it.

### Break 1: Create a third Redactions job, but under PII entity types select only EMAIL. Run it and open the output.

**Exact error or behavior I observed:**

```
Hi, this is Sam Reyes. My order has not arrived. You can reach me at [EMAIL] or 310-555-5787.
Hi, this is Victor Okafor. My order has not arrived. You can reach me at [EMAIL] or 310-555-8858.
```

**What this tells me about how it works:**

> Comprehend's redaction filter masks the specified types selected in the job settings only.

### Break 2: In Real time analysis, paste a ticket but rewrite the person's name in all lowercase with no punctuation, for example sam reyes. Analyze it again.

**Exact error or behavior I observed:**

```
| Entity| Type | Confidence |
| :--- | :--- | :--- |
| priya moreno | Name | 0.99+ |
| 2661 Ocean Ave | Address | 0.99+ |
| 310-555-2822 | Phone | 0.99+| 
```

**What this tells me about how it works:**

> Names are still correctly detected despite no capilizations

### Break 3: Create a job whose Output data location points at a bucket that is not yours, for example a name you invent.

**Exact error or behavior I observed:**

```
Failure reason
OUTPUT_BUCKET_NOT_FOUND: The provided output S3 bucket does not exist.

```

**What this tells me about how it works:**

> Amazon Comprehend will verify the S3 bucket exists and the IAM permissions before executing the job. This happened faster than when I accurately inputted all the correct fields making me wait a few minutes.

## 4. Results

**Your Region and your S3 bucket name**

> us-west-2
> cs79f-m3-ad-1

**Your detection list from Steps 2 and 3, with confidence scores**
```
Step 2 Offsets:
| Entity| Type | Confidence |
| :--- | :--- | :--- |
| 310-555-5787 | Phone | 0.99+| 
| Sam Reyes | Name | 0.99+ |
| sam.reyes@example.com | Email | 0.99+ |
  
Step 2 Labels: 
| Type | Confidence |
| :--- | :--- |
| Email | 1 |
| Name | 1 |
| Phone | 1 | 

The order of Entities and listed in reverse from offsets to labels view. In Labels view, there is no Entity column, and all Confidence scores are a solid 1 rather than 0.99+.
```
---
```
Step 3:  

| Entity| Type | Confidence |
| :--- | :--- | :--- |
| Lena Nguyen | Name | 0.99+ |
| 1906 Ocean Ave | Address | 0.99+ |
| 310-555-9010 | Phone | 0.99+| 
  
| Entity| Type | Confidence |
| :--- | :--- | :--- |
| Omar Reyes | Name | 0.99+ |
| 7060| Credit debit number | 0.95 |
| omar.reyes@example.com | Email | 0.99+| 
  
| Entity| Type | Confidence |
| :--- | :--- | :--- |
| Aisha Kim | Name | 0.99+ |
| aisha.kim@example.com | Email | 0.99+| 
```


**Your chosen confidence cutoff and its one sentence reason**

> 0.96
> In a healthcare setting, setting a cutoff too high risks leaking sensitive patient information, violating HIPPA, whereas one too low risks over-redacting clinical numbers or lab values needed for patient care, so 0.96 includes high certainty identifiers but will filter out false positives.

**Your six count lines from Step 6**

> Total lines inspected: 12
Lines with PII in key (yes): 10
Clean lines in key (no): 2
PII lines fully redacted (nothing personal left visible): 10
PII lines with something personal still visible (false negatives): 0 (Line numbers: None)
Clean lines with something redacted (false positives / over-redacted): 1 (Line number: 12)

## 5. Reflection

Your own words. No AI assistance. Graders check these against the rest of your submission.

### 1. Paste the redacted text of the one line where something personal was still visible, or if everything was redacted, the line with the lowest confidence score you saw. Explain what about that specific text made it hard for the service, and name one concrete change you would make to catch it.

```
[NAME] here. I was double charged. Card ending [CREDIT_DEBIT_NUMBER]. Email [EMAIL].
```
> This specific text was hard for  the service to redact because the entity fields weren't inputed in a common way so only 4 digits (7060) were given not a full 16-digit card number, forcing Comprehend to rely on urrounding context. To catch this in future inputs the system could have a regex processing rule before Comprehend analyzes texts.

### 2. Defend your confidence cutoff from Step 3 as though a healthcare compliance officer is reading it. Name the harm of a missed detection and the harm of a false one, say which you weighted more heavily, and quote your own lowest confidence score as part of the argument.

> In a healthcare setting, a threshold of 0.96 balances two competing risks of setting a cutoff too high, which risks leaking sensitive patient information and violating HIPAA, and setting a cutoff too low, which risks over redacting values. I weighted preserving usable clinical data more heavily because my lowest confidence score was 0.95 due to a partial debit card number input. A 0.96 cutoff filters out inaccuracies but will still redact high certainty patient identifiers.


## 6. AI use disclosure

Required by the course AI Use Policy. Write none if you used no AI.

- **Tool used:** None
- **What I asked for:**

> 

- **What I used from it:**

> 

- **How I verified it:**

> 


## 7. Before you submit

- [x] Predictions written before running
- [x] Actual results recorded, including the ones I got wrong
- [x] Exact error text captured for every break it item
- [x] Reflection written by me
- [x] Files uploaded individually, no archive
