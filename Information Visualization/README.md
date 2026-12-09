# Medallion Architecture

## Business Problem & Data Model: 
Briefly state what dataset you used and what the Gold tables answer. Include a small Markdown table or Mermaid ERD showing how the schema evolves from raw JSON/CSV in Bronze to partitioned Parquet in Gold.

## Proof of Execution (Crucial for torn-down AWS projects): 
Add a /docs/screenshots/ folder and embed 3–4 crisp screenshots directly in the README:

- A successful GitHub Actions CI/CD run (passing unit tests + cdk synth).

- The deployed AWS CloudFormation stack or S3 bucket showing your partitioned folder structure (year=2026/month=12/).

- An Amazon Athena query running against your Gold table with execution time and data scanned visible.

##  Engineering Decisions & Trade-offs: 
Add a short bulleted section explaining why you built it this way—this is what separates mid-level engineers from juniors. Highlight your use of C# AWS CDK for type-safe Infrastructure as Code, IAM least-privilege roles, Parquet/Snappy compression to cut Athena scan costs, and idempotency (what happens if a batch job runs twice).

## How to Run / Teardown:
Provide the exact CLI commands (cdk bootstrap, cdk deploy, cdk destroy) and note the expected AWS cost ($0–$5) so anyone reviewing it sees you understand FinOps and reproducibility.
