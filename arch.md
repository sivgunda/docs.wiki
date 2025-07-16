

<img width="600" height="600" alt="R360_step_by_step" src="https://github.com/user-attachments/assets/bf3ee297-a9d0-4ec7-8459-d809cd9959d8" />


-----

## Architecture Diagram: IDMC R360 Data Access via IBM API Connect & AWS Lambda (ALB Fronted) 📈

This revised diagram illustrates a robust and secure architecture for IDMC R360 users to access and retrieve data, specifically emphasizing an **Application Load Balancer (ALB) directly fronting AWS Lambda-powered APIs**. This setup ensures scalability, security, and efficient data handling for both small and large result sets.

```mermaid
graph TD
    subgraph User Access Layer
        A[IDMC R360 Users] -- Calls API --> B(IBM API Connect)
    end

    subgraph AWS Cloud Environment
        subgraph API & Compute Layer
            B -- Routes Request --> C(AWS Application Load Balancer - ALB)
            C -- Triggers Lambda Function URL or Target Group --> D[AWS Lambda Powered API]
        end

        subgraph Security & Storage Layer
            D -- Fetches Secret --> E(AWS Secrets Manager)
            D -- Writes Large Results --> F(AWS S3 Bucket)
        end
    end

    subgraph Informatica Cloud
        G(IDMC R360 SaaS Solution APIs)
    end

    E -- Contains API Key/Credentials --> G
    D -- API Calls --> G

    F -- Provides Download Link/Direct Access --> B
    B -- Presents Download Option --> A
```

-----

### Architecture Breakdown:

1.  **IDMC R360 Users (A):**

      * These are the end-users who need to retrieve specific reference data from IDMC R360, interacting either directly or through integrated applications.

2.  **IBM API Connect (B):**

      * This component functions as the **central API Gateway and Management layer**. Instead of direct calls to R360, all user/application requests are routed through APIs exposed by IBM API Connect.
      * **Purpose:** It handles API security, rate limiting, analytics, and serves as an essential abstraction layer, presenting a unified interface for data requests.

3.  **AWS Application Load Balancer (ALB) (C):**

      * Requests from IBM API Connect are directly forwarded to an **ALB** within the AWS environment.
      * **Purpose:** The ALB is designed to distribute incoming application traffic across multiple targets. In this pattern, it directly routes requests to the AWS Lambda functions (either via a Lambda function URL or a configured target group pointing to Lambda). It handles SSL termination and URL-based routing.

4.  **AWS Lambda Powered API (D):**

      * This is the core compute service that executes your API logic. Each API endpoint fronted by the ALB is backed by an AWS Lambda function.
      * **Logic:**
          * Receives the HTTP request from the ALB.
          * **Secure Credential Retrieval (E):** The Lambda function securely retrieves necessary API keys or authentication credentials for the IDMC R360 SaaS solution from **AWS Secrets Manager**. This best practice prevents hardcoding secrets directly in the Lambda code.
          * **API Call to IDMC R360 (G):** The Lambda function then makes authenticated API calls to the **IDMC R360 SaaS Solution APIs** to fetch the requested reference data.
          * **Large Result Handling (F):**
              * For smaller data sets, Lambda can return the results directly back to the ALB and subsequently to IBM API Connect.
              * For **larger result sets**, Lambda writes these results to an **AWS S3 Bucket**. This is a critical pattern to circumvent Lambda execution time limits or payload size limits. S3 offers highly scalable, secure, and cost-effective storage for large files.
          * **Response to ALB:** Lambda returns a response to the ALB. For large results, this response will typically include a pre-signed URL or a direct reference to the data stored in the S3 bucket.

5.  **AWS Secrets Manager (E):**

      * A dedicated service for securely storing, managing, and retrieving sensitive information like database credentials and API keys.
      * **Purpose:** Enhances security by ensuring that credentials for accessing IDMC R360 are never exposed directly within the Lambda function's code or configuration.

6.  **AWS S3 Bucket (F):**

      * Amazon's highly scalable, durable, and secure object storage service.
      * **Purpose:** Serves as the repository for large result sets retrieved from IDMC R360 by the Lambda functions, making them available for download.

7.  **IDMC R360 SaaS Solution APIs (G):**

      * These are the actual API endpoints provided by Informatica Data Management Cloud Reference 360, offering access to your governed reference data.

### Data Flow for Large Results:

1.  **User Request:** An IDMC R360 User initiates a request for data.
2.  **API Connect Routing:** The request flows through IBM API Connect.
3.  **ALB & Lambda Trigger:** IBM API Connect forwards the request to the AWS ALB, which then triggers the appropriate AWS Lambda function.
4.  **Secret Retrieval:** Lambda securely fetches R360 API credentials from AWS Secrets Manager.
5.  **R360 Data Retrieval:** Lambda calls IDMC R360 APIs to get the data.
6.  **Large Result Storage:** If the result set is large, Lambda writes the data directly to the designated AWS S3 Bucket.
7.  **S3 Link Return:** Lambda sends a temporary download link (e.g., a pre-signed S3 URL) or a direct reference to the S3 object back through the ALB to IBM API Connect.
8.  **User Download:** IBM API Connect then presents this link or mechanism to the IDMC R360 User, who downloads the large result set directly from S3, efficiently bypassing API Connect for the bulk data transfer.

-----