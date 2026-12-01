# ? Serverless AI Chatbot using Amazon Bedrock, AWS Lambda & API Gateway
A production-ready, fully serverless generative AI chatbot powered by **Amazon Bedrock (Nova 2 Lite)**, **AWS Lambda**, **Amazon API Gateway**, and **Amazon S3**. This project demonstrates how to build, secure, and deploy an end-to-end conversational AI web application without managing any backend infrastructure.

# Hi there, I'm Anthony Jennings 👋

### Cloud Architect | Generative AI Engineer | Python Developer

I architect, build, and deploy serverless generative AI applications and Retrieval-Augmented Generation (RAG) systems on AWS. My work centers on bridging scalable cloud infrastructure, least-privilege security, and foundation models to deliver production-ready AI solutions.

---

💬 *Always open to collaborating on serverless cloud architectures, Amazon Bedrock implementations, and Python automation.*

    ## 🏗️ Architecture Diagram

```mermaid
flowchart LR
    User([👤 User Browser]) -->|1. Loads Static UI| S3[(🪣 Amazon S3\nStatic Website Hosting\nindex.html)]
    User -->|2. POST /dev/chat\nJSON Payload| APIGW[🚪 Amazon API Gateway\nREST API + CORS]
    APIGW -->|3. Lambda Proxy\nIntegration| Lambda[λ AWS Lambda\nPython 3.14 / ARM64\nchatbotlambda]
    Lambda -->|4. InvokeModel API| Bedrock[🧠 Amazon Bedrock\nNova 2 Lite]
    Bedrock -->|5. AI Response| Lambda
    Lambda -.->|Logs & Metrics| CW[📊 Amazon CloudWatch]
    IAM[🔐 AWS IAM\nLeast-Privilege Execution Role] -.->|Authorizes| Lambda
    Lambda -->|6. JSON Response| APIGW
    APIGW -->|7. HTTPS Response| User
```

---

### 🚀 Featured Projects

* **[Serverless AI Chatbot on AWS](https://github.com/ajennings5/Build-a-Serverless-AI-Chatbot-using-Amazon-Bedrock-Lambda-API-Gateway)**
  * Architected a fully serverless conversational AI web application powered by **Amazon Bedrock (Nova 2 Lite)**, **AWS Lambda (Python 3.14 / ARM64)**, **Amazon API Gateway**, and **Amazon S3** static hosting with CORS and least-privilege IAM policies.
* **End-to-End AWS RAG System & Gradio UI**
  * Built a full-stack conversational Q&A pipeline using **Amazon Bedrock** (Nova Micro & Titan Embeddings), **FAISS** vector search, and **LangChain**, augmented with live Wikipedia, YouTube, and web search tools inside an interactive **Gradio** web interface.
* **Multi-Agent GenAI Infrastructure**
  * Designed event-driven AI workflows combining **Amazon Bedrock Agents**, **OpenSearch Service** vector datastores, **AWS Lambda**, and Model Context Protocol (MCP) integrations.

---

### 🛠️ Tech Stack & Cloud Ecosystem

| Domain | Technologies & Services |
| :--- | :--- |
| **Cloud & Serverless** | AWS (Bedrock, SageMaker AI, Lambda, API Gateway, S3, IAM, OpenSearch, EC2, VPC) |
| **AI / ML & RAG** | Amazon Nova, Titan Embeddings, LangChain, FAISS, Gradio, Model Context Protocol (MCP) |
| **Languages & Data** | Python, JSON, SQL, HTML/CSS, Pandas, NumPy |
| **DevOps & Security** | Least-Privilege IAM Policies, REST APIs, JupyterLab, Git, Linux/Windows System Administration |

---

### 📊 GitHub Stats

![Anthony's GitHub Stats](https://github-readme-stats.vercel.app/api?username=ajennings5&show_icons=true&theme=tokyonight&hide_border=true)
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=ajennings5&layout=compact&theme=tokyonight&hide_border=true)

---

### 📫 Connect With Me

* **GitHub:** [github.com/ajennings5](https://github.com/ajennings5)
* **LinkedIn:** www.linkedin.com/in/anthony-jennings-306a65157

](https://linkedin.com/in/your-profile)
* **Portfolio / Website:** [yourwebsite.com](https://yourwebsite.com)
* **Email:** your.email@example.com





