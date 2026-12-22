# Final AWS Cloud Deployment Project (Module 07)

A live full-stack serverless web application built and deployed by **Siya Sarate** integrating **5 AWS services** in the `ap-southeast-2` (Sydney) region for the **Codemax Cloud & DevOps Internship**.

## AWS Services Used
1. **Amazon S3:** Static frontend hosting (`siya-codemax-final-project-2026`).
2. **Amazon API Gateway (HTTP API):** Public HTTPS REST entry point with CORS configured (`codemax-serverless-api-API`).
3. **AWS Lambda:** Serverless Python backend (`codemax-serverless-api`) serving API status, module list, and custom greetings.
4. **AWS IAM:** Least-privilege Lambda execution role and read-only S3 bucket policy (`s3:GetObject`).
5. **Amazon CloudWatch:** Automatic request logs and Lambda execution metrics.

## Architecture Flow
`User Browser → Amazon S3 (Frontend) → Amazon API Gateway (HTTPS + CORS) → AWS Lambda (Python) → Amazon CloudWatch Logs`

## Live Links
- **Live Web Application (S3):** http://siya-codemax-final-project-2026.s3-website-ap-southeast-2.amazonaws.com
- **Live Serverless API (API Gateway):** https://326mddt8x0.execute-api.ap-southeast-2.amazonaws.com/default/codemax-serverless-api

## Verification
- Base status, `?action=modules`, and `?action=greet&name=Siya` endpoints verified live through the S3 frontend dashboard.
## Demo Video 
https://drive.google.com/file/d/1KDFQKLAF3iXaJk2tIfQ3EpzvFJnmOIN1/view?usp=sharing
