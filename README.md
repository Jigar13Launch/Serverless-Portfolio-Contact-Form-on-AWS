<div align="center">

# Serverless Portfolio Contact Form on AWS

**A serverless contact form backend built with Amazon API Gateway, AWS Lambda, and Amazon DynamoDB.**

A responsive HTML, CSS, and JavaScript portfolio frontend sends contact submissions to an HTTP API. AWS Lambda validates each request and stores accepted submissions in DynamoDB.

[![AWS](https://img.shields.io/badge/AWS-Cloud-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)](https://aws.amazon.com/)
[![API Gateway](https://img.shields.io/badge/Amazon-API_Gateway-8C4FFF?style=for-the-badge&logo=amazonapigateway&logoColor=white)](https://aws.amazon.com/api-gateway/)
[![Lambda](https://img.shields.io/badge/AWS-Lambda-FF9900?style=for-the-badge&logo=awslambda&logoColor=white)](https://aws.amazon.com/lambda/)
[![DynamoDB](https://img.shields.io/badge/Amazon-DynamoDB-4053D6?style=for-the-badge&logo=amazondynamodb&logoColor=white)](https://aws.amazon.com/dynamodb/)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)

[![Stars](https://img.shields.io/github/stars/Jigar13Launch/Serverless-Portfolio-Contact-Form-on-AWS?style=flat&logo=github)](https://github.com/Jigar13Launch/Serverless-Portfolio-Contact-Form-on-AWS/stargazers)
[![Forks](https://img.shields.io/github/forks/Jigar13Launch/Serverless-Portfolio-Contact-Form-on-AWS?style=flat&logo=github)](https://github.com/Jigar13Launch/Serverless-Portfolio-Contact-Form-on-AWS/network/members)
[![Issues](https://img.shields.io/github/issues/Jigar13Launch/Serverless-Portfolio-Contact-Form-on-AWS?style=flat&logo=github)](https://github.com/Jigar13Launch/Serverless-Portfolio-Contact-Form-on-AWS/issues)
[![Last Commit](https://img.shields.io/github/last-commit/Jigar13Launch/Serverless-Portfolio-Contact-Form-on-AWS?style=flat&logo=git)](https://github.com/Jigar13Launch/Serverless-Portfolio-Contact-Form-on-AWS/commits/main)
[![Repo Size](https://img.shields.io/github/repo-size/Jigar13Launch/Serverless-Portfolio-Contact-Form-on-AWS?style=flat&logo=github)](https://github.com/Jigar13Launch/Serverless-Portfolio-Contact-Form-on-AWS)

</div>

---

## Overview

This project implements a serverless contact form backend for a personal portfolio website using AWS managed services.

The frontend sends a JSON request to an Amazon API Gateway HTTP API. API Gateway invokes an AWS Lambda function, which validates the submitted name, email, and message before storing the accepted submission in an Amazon DynamoDB table.

**Project:** Project 1 — Serverless Portfolio Contact Form on AWS  
**AWS Region:** `ap-south-1` (Asia Pacific — Mumbai)  
**Status:** Backend and frontend integration tested successfully. S3 static hosting and CloudFront distribution were intentionally postponed.

## Architecture

```mermaid
flowchart LR
    Visitor["Portfolio visitor"] --> Form["HTML / CSS / JavaScript contact form"]
    Form -->|"HTTPS · POST /contact · JSON"| API["Amazon API Gateway<br/>HTTP API"]
    API -->|"Lambda integration"| Lambda["AWS Lambda<br/>Python 3.11"]
    Lambda -->|"Validate and PutItem"| DB[("Amazon DynamoDB<br/>PortfolioSubmissions")]
    Lambda -->|"HTTP response"| API
    API -->|"Success / error response"| Form
```

### Request flow

1. A visitor fills in the contact form on the portfolio website.
2. JavaScript sends a `POST` request containing JSON to API Gateway.
3. API Gateway invokes the `ProcessPortfolioContact` Lambda function.
4. Lambda parses and validates the submitted fields.
5. For a valid request, Lambda generates a unique submission ID and UTC timestamp.
6. Lambda stores the submission in DynamoDB using `PutItem`.
7. API Gateway returns the Lambda response to the frontend.
8. The frontend displays success or error feedback.

## AWS resources

| Resource | Name / configuration |
|---|---|
| AWS Region | `ap-south-1` (Mumbai) |
| DynamoDB table | `PortfolioSubmissions` |
| DynamoDB partition key | `SubmissionID` (`String`) |
| Lambda function | `ProcessPortfolioContact` |
| Lambda runtime | Python 3.11 |
| Lambda environment variable | `TABLE_NAME=PortfolioSubmissions` |
| Lambda IAM permission | `dynamodb:PutItem` on the target table |
| API Gateway | `PortfolioAPI` (HTTP API) |
| API route | `POST /contact` |
| API stage | `$default` |
| Deployment | Auto-deploy enabled |

## API endpoint

**Method:** `POST`

```text
https://emyt2wv7ei.execute-api.ap-south-1.amazonaws.com/contact
```

**Request header:**

```http
Content-Type: application/json
```

**Example request body:**

```json
{
  "name": "Jane Developer",
  "email": "jane@example.com",
  "message": "I would like to discuss a project."
}
```

Use fictional test data in public examples and screenshots. Do not publish real contact details or customer submissions.

## Technology stack

- **Cloud platform:** Amazon Web Services (AWS)
- **API:** Amazon API Gateway — HTTP API
- **Compute:** AWS Lambda
- **Runtime:** Python 3.11
- **Database:** Amazon DynamoDB
- **Frontend:** HTML5, CSS3, JavaScript
- **Testing:** Postman and browser Developer Tools
- **Region:** Asia Pacific (Mumbai), `ap-south-1`

## Prerequisites

Before building the project, you need:

- An AWS account.
- An IAM identity with permission to create and manage the resources used in this lab.
- AWS Console access.
- A browser and a code editor such as Visual Studio Code.
- Optional: AWS CLI and Postman for testing.

Avoid using the AWS root user for routine work. Use an IAM identity with appropriately scoped permissions.

Check AWS CLI installation and configuration:

```powershell
aws --version
aws sts get-caller-identity
aws configure list
```

Set the region for the current PowerShell session:

```powershell
$env:AWS_DEFAULT_REGION = "ap-south-1"
```

If you use a named AWS CLI profile:

```powershell
$env:AWS_PROFILE = "YOUR_PROFILE_NAME"
aws sts get-caller-identity
```

Never commit access keys, secret keys, session tokens, `.env` files, or account-sensitive credentials to GitHub or screenshots.

## Build and configuration

### 1. Create the DynamoDB table

In the AWS Console:

1. Open **DynamoDB → Tables → Create table**.
2. Set the table name to `PortfolioSubmissions`.
3. Set the partition key to `SubmissionID`.
4. Select **String** as the partition key type.
5. Choose **On-demand** capacity for this learning project.
6. Create the table and wait until its status is **Active**.

Optional CLI verification:

```powershell
aws dynamodb describe-table `
  --table-name PortfolioSubmissions `
  --region ap-south-1
```

### 2. Create the Lambda function

In the AWS Console:

1. Open **Lambda → Create function**.
2. Choose **Author from scratch**.
3. Set the function name to `ProcessPortfolioContact`.
4. Select the **Python 3.11** runtime.
5. Create or select an execution role for the function.
6. Create the function.
7. Add the application code and deploy it.

The Lambda handler should:

- Parse the incoming JSON body.
- Validate `name`, `email`, and `message`.
- Reject missing or invalid fields with HTTP `400`.
- Generate a unique submission ID and UTC timestamp.
- Store accepted submissions in `PortfolioSubmissions`.
- Return HTTP `200` for successful submissions.
- Return HTTP `500` for unexpected server errors.

Set this Lambda environment variable:

| Key | Value |
|---|---|
| `TABLE_NAME` | `PortfolioSubmissions` |

### 3. Grant Lambda permission to write to DynamoDB

Attach a least-privilege IAM policy to the Lambda execution role.

The policy should allow only:

```text
dynamodb:PutItem
```

on the `PortfolioSubmissions` table.

Find the table ARN in **DynamoDB → Tables → PortfolioSubmissions → Overview** and use that exact ARN in the policy. Avoid broad administrator permissions.

### 4. Create the API Gateway HTTP API

In the AWS Console:

1. Open **API Gateway → Create API → HTTP API**.
2. Set the API name to `PortfolioAPI`.
3. Add a Lambda integration targeting `ProcessPortfolioContact`.
4. Create the route `POST /contact`.
5. Use the `$default` stage and enable auto-deploy.
6. Configure CORS to allow the frontend origin, the `POST` method, and the `content-type` header.

The initial learning test used `*` as the allowed origin. Before production, replace it with the exact deployed website origin. Do not enable credentialed CORS with a wildcard origin.

Copy the API invoke URL and append `/contact` to it.

### 5. Create the frontend contact form

Create an `index.html` page with:

- Name, email, and message fields.
- Client-side required-field checks.
- A JavaScript `fetch()` POST request to the API endpoint.
- A JSON request body and `Content-Type: application/json` header.
- Success and error feedback for the visitor.

Example request logic:

```javascript
const API_URL =
  "https://emyt2wv7ei.execute-api.ap-south-1.amazonaws.com/contact";

async function submitContact(formData) {
  const response = await fetch(API_URL, {
    method: "POST",
    headers: {
      "Content-Type": "application/json"
    },
    body: JSON.stringify({
      name: formData.name,
      email: formData.email,
      message: formData.message
    })
  });

  const result = await response.json();

  if (!response.ok) {
    throw new Error(result.message || "Unable to submit the form");
  }

  return result;
}
```

Adapt the field names and response handling to match the actual Lambda implementation.

## Testing and verification

### Test 1 — Valid request with Postman

| Setting | Value |
|---|---|
| Method | `POST` |
| URL | `https://emyt2wv7ei.execute-api.ap-south-1.amazonaws.com/contact` |
| Header | `Content-Type: application/json` |
| Body | Raw JSON with valid name, email, and message |

**Expected result:** HTTP `200` and a success response containing the submission identifier, depending on the Lambda response implementation.

### Test 2 — Invalid request

Send a request with a required field missing or an empty message.

**Expected result:** HTTP `400`.

### Test 3 — Browser frontend

1. Open the local `index.html` in a browser or serve it from a local development server.
2. Fill out the contact form with test data.
3. Submit the form.
4. Confirm that the success message appears.
5. Open browser Developer Tools → **Network** and inspect the POST request and response.

### Test 4 — Verify DynamoDB records

For this small learning table, verify stored records with:

```powershell
aws dynamodb scan `
  --table-name PortfolioSubmissions `
  --region ap-south-1
```

For a production application, use paginated queries where appropriate and never expose table data publicly. The scan command is included here only for a small learning table.

## Screenshots

Create a folder named `screenshots/` in your repository and add genuine screenshots from your own deployment.

| Filename | What to capture |
|---|---|
| `01-dynamodb-table.png` | DynamoDB table overview and partition key |
| `02-lambda-function.png` | Lambda function name and Python runtime |
| `03-lambda-environment-variable.png` | `TABLE_NAME` environment variable (no secrets) |
| `04-lambda-iam-policy.png` | Restricted `dynamodb:PutItem` permission |
| `05-api-gateway-route.png` | `POST /contact` route and Lambda integration |
| `06-api-cors.png` | CORS configuration and allowed origin |
| `07-postman-success.png` | Valid POST request with HTTP 200 |
| `08-postman-validation-error.png` | Invalid POST request with HTTP 400 |
| `09-frontend-contact-form.png` | Portfolio contact form in the browser |
| `10-frontend-success.png` | Successful form submission |
| `11-dynamodb-items.png` | DynamoDB test records using fake data |
| `12-browser-network.png` | Browser Network tab showing POST request and response |

Only add screenshots you actually captured. Do not fabricate screenshots or include AWS access keys, secret keys, session tokens, private customer data, or sensitive account information.

## Repository structure

```text
Serverless-Portfolio-Contact-Form-on-AWS/
├── README.md
├── index.html
└── screenshots/
    ├── 01-dynamodb-table.png
    ├── 02-lambda-function.png
    ├── 03-lambda-environment-variable.png
    ├── 04-lambda-iam-policy.png
    ├── 05-api-gateway-route.png
    ├── 06-api-cors.png
    ├── 07-postman-success.png
    ├── 08-postman-validation-error.png
    ├── 09-frontend-contact-form.png
    ├── 10-frontend-success.png
    ├── 11-dynamodb-items.png
    └── 12-browser-network.png
```

## Cleanup and cost control

The project was tested successfully, but deletion of its AWS resources was **not confirmed**.

If you no longer need the project, identify and delete the resources you created:

1. Remove the API Gateway HTTP API `PortfolioAPI`.
2. Delete the Lambda function `ProcessPortfolioContact`.
3. Delete the DynamoDB table `PortfolioSubmissions` only if you no longer need its data.
4. Review the Lambda CloudWatch log groups and delete them if no longer required.

Before deleting the DynamoDB table, export or back up any records you want to keep. Check the AWS Billing console for remaining charges after cleanup.

## Security considerations

- Apply least-privilege IAM permissions to the Lambda execution role.
- Restrict CORS to the exact deployed frontend origin before production.
- Validate all request fields on the server; frontend validation alone is not sufficient.
- Do not expose DynamoDB access directly to the browser.
- Avoid logging unnecessary personal information from contact submissions.
- Consider API throttling, AWS WAF, monitoring, and retention controls before production use.
- Never commit credentials, tokens, or sensitive configuration files.

## What I learned

- Serverless architecture and event-driven request processing.
- Creating and configuring an Amazon DynamoDB table.
- Writing a Python AWS Lambda handler.
- Applying least-privilege IAM permissions.
- Integrating Lambda with API Gateway HTTP API.
- Configuring CORS for browser-based frontend requests.
- Testing HTTP endpoints with Postman and browser Developer Tools.
- Verifying persisted records in DynamoDB.
- Understanding serverless deployment and operational cost considerations.

## Future improvements

- Host the frontend in a private S3 bucket and distribute it through CloudFront using Origin Access Control (OAC).
- Restrict CORS to the exact CloudFront website origin.
- Add AWS WAF, request throttling, and stronger server-side validation.
- Add automated deployment and monitoring.
- Add retention and backup policies for stored submissions.
- Add alerting for Lambda errors and API failures.

## Author

**Jigar Kalariya**

- GitHub: [@Jigar13Launch](https://github.com/Jigar13Launch)
- LinkedIn: [Jigar Kalariya](https://www.linkedin.com/in/jigar-kalaria-b364ab76/)

---

<div align="center">

**If you found this project useful, consider giving it a ⭐ on GitHub.**

</div>
