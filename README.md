# Build-a-Serverless-AI-Chatbot-using-Amazon-Bedrock-Lambda-API-Gateway
This project demonstrates building and deploying a fully functional AI Chatbot using Amazon Bedrock and AWS Lambda. It features a REST API with proper CORS handling, connected to Amazon Bedrock's model, deployed with a responsive HTML/JavaScript frontend using S3 static website hosting.


# ? Serverless AI Chatbot using Amazon Bedrock, AWS Lambda & API Gateway

A production-ready, fully serverless generative AI chatbot powered by **Amazon Bedrock (Nova 2 Lite)**, **AWS Lambda**, **Amazon API Gateway**, and **Amazon S3**. This project demonstrates how to build, secure, and deploy an end-to-end conversational AI web application without managing any backend infrastructure.

---

## ?￯ﾸﾏ Architecture Diagram

GitHub natively renders [Mermaid](https://mermaid.js.org/) diagrams directly in `README.md` files:

```mermaid
flowchart LR
    User([? User / Browser])
    S3[? Amazon S3<br/>Static Website Hosting<br/>HTML/CSS/JS Frontend]
    APIGW[? Amazon API Gateway<br/>REST API /dev/chat<br/>CORS Enabled]
    Lambda[⚡ AWS Lambda<br/>Python 3.14<br/>Backend Orchestrator]
    Bedrock[? Amazon Bedrock<br/>Nova 2 Lite Model]
    CW[? Amazon CloudWatch<br/>Execution Logs]

    User -- "1. Loads Chat UI (HTTPS)" --> S3
    S3 -- "2. Returns index.html" --> User
    User -- "3. POST /dev/chat (JSON)" --> APIGW
    APIGW -- "4. Lambda Proxy Integration" --> Lambda
    Lambda -- "5. Invokes Model" --> Bedrock
    Bedrock -- "6. AI Response" --> Lambda
    Lambda -. "Writes Logs" .-> CW
    Lambda -- "7. Returns JSON" --> APIGW
    APIGW -- "8. Displays Reply" --> User
✨ Features
Zero Server Management: Built entirely on AWS serverless primitives that automatically scale with demand and incur costs only during active requests. 
Generative AI Powered: Integrates with Amazon Bedrock using the Amazon Nova 2 Lite foundation model for real-time natural language responses. 
Secure REST API: Uses Amazon API Gateway with Lambda Proxy Integration and properly configured CORS (Cross-Origin Resource Sharing) headers. 
Lightweight Frontend: Pure HTML5, CSS3, and vanilla JavaScript (index.html) hosted globally via Amazon S3 Static Website Hosting. 
Observability: Integrated with Amazon CloudWatch for execution logging and debugging. 
?￯ﾸﾏ Tech Stack & AWS Services
Component
Service / Technology
Role in Architecture
Foundation Model
Amazon Bedrock (Nova 2 Lite)
Generates intelligent, real-time conversational responses
Compute
AWS Lambda (Python 3.14)
Processes incoming user prompts, maintains context, and invokes Bedrock
API Layer
Amazon API Gateway (REST API)
Exposes a public HTTPS POST /chat endpoint with CORS enabled
Frontend Hosting
Amazon S3
Hosts the static index.html chat interface
Frontend UI
HTML5 / CSS3 / JavaScript
Responsive browser-based chat interface using the fetch API
Security & Logging
AWS IAM & CloudWatch
Manages least-privilege execution roles and monitors function logs
(Note: Summarized from the project documentation.) 

? Prerequisites
Before deploying this project, ensure you have:

1. An active AWS Account with permissions to manage IAM, Lambda, API Gateway, S3, and Bedrock. 
2. Amazon Bedrock Model Access enabled in your target region (e.g., us-east-1) for the Amazon Nova 2 Lite model. 
3. (Optional) Postman or curl for testing the REST API endpoint independently of the UI. 
? Deployment Guide
1. Create the AWS Lambda Function
1. Open the AWS Lambda Console in us-east-1 (N. Virginia) and click Create function. 
2. Choose Author from scratch, name the function chatbotlambda, and select Python 3.14 as the runtime. 
3. Paste your Bedrock invocation handler code into lambda_function.py and click Deploy. 
4. Navigate to Configuration → Permissions, open the function's Execution Role in IAM, and attach the required permissions to invoke Bedrock (AmazonBedrockFullAccess or a scoped bedrock:InvokeModel policy) and write logs (CloudWatchLogsFullAccess). 
2. Configure Amazon API Gateway
1. Open the API Gateway Console and create a new REST API (e.g., chatbot-api). 
2. Create a new resource named /chat and check Enable API Gateway CORS. 
3. Under /chat, create a POST method:
Integration type: Lambda Function 
Lambda Proxy integration: Enabled 
Lambda Function: chatbotlambda 
4. Click Deploy API, create a new stage named dev, and copy the resulting Invoke URL (https://<api-id>.execute-api.us-east-1.amazonaws.com/dev/chat). 
3. Configure & Host the Frontend on Amazon S3
1. Open index.html and replace the placeholder API endpoint URL with your API Gateway Invoke URL (ending in /dev/chat). 
2. Open the Amazon S3 Console and create a new general-purpose bucket with a globally unique name. 
3. Uncheck Block all public access and acknowledge the public access warning. 
4. Upload index.html to the root of the bucket. 
5. Under the bucket's Properties tab, enable Static website hosting and set the Index document to index.html. 
6. Under the Permissions tab, add a Bucket Policy granting public s3:GetObject read access: 
JSON
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
    }
  ]
}
7. Open the Bucket website endpoint URL from the Static website hosting section to start chatting! 
? Testing the API
You can verify the backend directly using curl or Postman by sending a POST request to your /dev/chat endpoint: 

Bash
curl -X POST https://<your-api-id>[.execute-api.us-east-1.amazonaws.com/dev/chat](https://.execute-api.us-east-1.amazonaws.com/dev/chat) \
  -H "Content-Type: application/json" \
  -d '{
    "message": "What is Machine Learning?",
    "history": []
  }'
Expected Response:

JSON
{
  "response": "Machine Learning (ML) is a subset of artificial intelligence (AI)..."
}
(Adapted from.) 

? Preview
Tip: Upload a screenshot of your working chat UI (like your browser test) to a docs/ folder in your repository and embed it here:

Markdown
![AI Chatbot UI Preview](docs/chatbot-preview.png)
? Troubleshooting
Blank messages in the UI: Verify that the API URL inside index.html includes the /dev/chat path and that your Lambda execution role has Bedrock permissions.
CORS Policy Error in Browser Console: Ensure CORS is enabled on the /chat resource in API Gateway and re-deploy the API to the dev stage.
502 Bad Gateway: Confirm Lambda Proxy Integration is enabled on the POST method and check CloudWatch Logs for Python runtime or indentation errors.
404 NoSuchKey on S3: Verify that your uploaded file is named index.html (all lowercase) and matches the Index document setting in S3 Static Website Hosting.
? Cleanup
To avoid ongoing AWS charges after testing, delete the created resources: 
1. Amazon S3: Empty the bucket, then delete the bucket. 
2. Amazon API Gateway: Delete the chatbot-api REST API[cite: 1].
3. AWS Lambda: Delete the chatbotlambda function (and its associated CloudWatch log group)[cite: 1].
