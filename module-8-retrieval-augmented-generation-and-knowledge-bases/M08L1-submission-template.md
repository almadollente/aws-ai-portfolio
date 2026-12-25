# Submission Template: Module 8 Lab 1: Build a Grounded Assistant on Your Own Documents

Name: Alma Dollente  Date: 12/24/26

Fill this in as you work, then upload it with your results sheet and four screenshots.

---

## 1. Your unique values

These come from your own personal AWS account and your own run, so no two students have the same ones.

- **Your topic:** 8 AWS Core Services (compute, storage, databases, networking, and identity)
- **Your Region and knowledge base name:** us-east-1, cs79f-kb-dollente
- **Documents added in your sync:** ec2.txt, lambda.txt, s3.txt, ebs.txt, rds.txt, dynamodb.txt, vpc.txt, iam.txt
- **Correct answers on your 10 answerable questions:** 10 / 10
- **Refusals on your 4 unanswerable questions:** 1/4
- **Retrieval failures and generation failures:** 0
- **Your GitHub portfolio repository URL:** https://github.com/almadollente/aws-ai-portfolio/module-8-retrieval-augmented-generation-and-knowledge-bases

## 2. Results

The numbers and outputs your own run produced.

**Step 1: why you chose your topic, then your eight documents. For each, the file name and where it came from, with a link if it is from the web**

> I chose AWS core infrastructure services because it keeps the corpus compact, factual, and easy to audit against service boundaries—and mirrors the cloud/MLSecOps stack I work with in my portfolio. All eight files were prepared locally from https://docs.aws.amazon.com/ and placed in docs/

**Step 2: your two trickiest answerable questions, and why you expect them to be hard. All your questions are on the Runs and Refusals sheets**

> `Q05` and `Q06` are my trickiest questions. 
> `Q05` mentions S3 and DynamoDB inside a Lambda question, which can pull chunks from multiple files 
> `Q06` tests whether retrieval separates EBS block storage from EC2 compute and S3 object storage

**Step 3: the IAM role name AWS created for your knowledge base, and one sentence on why this lab uses a Managed Knowledge Base instead of a self-managed one**

`AmazonBedrockExecutionRoleForKnowledgeBase_97xub` 
> A Managed Knowledge Base avoids provisioning and operating a separate vector store, embeddings pipeline, or retrieval cluster so you can validate grounding quickly under a tight lab schedule

**Step 4: your question Q01, the answer, and the document it cited**

> "What durability level is Amazon S3 designed for?" 
> Answer: 99.999999999% (11 nines) annual durability 
> Cited document: s3.txt (Chunk 1)

**Step 5: which question surprised you most, and why**

> `Q05` (and the broader Q01–Q10 run) surprised me, because even with cross-service terms like S3 and DynamoDB in a Lambda prompt, Chunk 1 still landed cleanly on lambda.txt but skipping chunks 2-5 means I can't verify whether secondary chunks introduced noise.

**Step 6: which of your four unanswerable questions the assistant declined and which it made something up for, and what it invented**

> It declined `R02`, Lambda max deployment package size after 4 iterations. 
> `R01` was a weak/partial non-refusal (3 iterations, retrieved s3.txt, no dollar price invented) 
> It failed on `R03`, exposed <thinking>, answered SSH port 22 from pretraining memory with an unsupported citation 
> `R04`, exposed <thinking>, invented an unsupported negative claim that Amazon RDS does not support multi-Region active-active reads in us-west-2 while citing rds.txt

**Step 7: one wrong answer, whether it was a retrieval or a generation failure, and in two sentences what would fix it**

> `R03` (unanswerable EC2 default SSH port) was a generation failure since the model bypassed missing corpus evidence and answered from parametric memory with a fake citation, and even numbered it. 
> Tightening the system prompt to require explicit abstention when retrieved chunks lack the fact and stripping <thinking> tags from responses, would enforce true refusal.

**Step 8: confirm your cleanup. Write yes or no for each: knowledge base deleted, document bucket emptied and deleted, IAM role deleted.**

> knowledge base deleted: Yes
> document bucket emptied and deleted: Yes
> IAM role deleted: Yes

## 3. Before you submit

- [x] My eight documents are on one topic and contain no personal or confidential information
- [x] I wrote my questions and answers before I built the knowledge base
- [x] I worked in my personal AWS account, in us-east-1 or us-west-2, signed in as my IAM user
- [x] I created a Managed Knowledge Base, not a self-managed one, and it synced all eight documents
- [x] I filled in every yellow cell on the Runs and Refusals sheets
- [x] I classified every wrong answer as a retrieval or generation failure
- [x] I deleted the knowledge base, my document bucket, and the IAM role
- [x] I have four screenshots, my results sheet, and this template
- [x] Work pushed to my GitHub portfolio repository and the URL is in here
- [x] Files uploaded individually, no archive, and not my eight documents
