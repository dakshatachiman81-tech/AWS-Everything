# AWS Lambda

<p align="center">
  <img src="https://img.shields.io/badge/AWS-Lambda-orange?style=for-the-badge&logo=awslambda&logoColor=white" />
  <img src="https://img.shields.io/badge/Serverless-Computing-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Event--Driven-Architecture-white?style=for-the-badge&labelColor=232F3E" />
</p>

## Overview

**AWS Lambda** is a serverless compute service that allows you to run code without provisioning or managing servers.

Lambda automatically manages the underlying infrastructure, scales applications based on incoming requests, and charges based on the compute time consumed.

It supports multiple programming languages and integrates with various AWS services to build event-driven applications.

## 1. AWS Lambda Architecture

```mermaid
flowchart TD
    A["Event Source"] --> B["AWS Lambda"]
    B --> C["Execute Function"]
    C --> D["Process Event"]
    D --> E["Return Result"]

    B --> F["Amazon CloudWatch"]
    F --> G["Logs and Metrics"]

    B --> H["Other AWS Services"]

    style B fill:#FF9900,color:#fff,stroke:#232F3E
    style F fill:#232F3E,color:#fff
```

### Key Components

| Component       | Description                                                  |
| --------------- | ------------------------------------------------------------ |
| Lambda Function | Code executed in response to an event.                       |
| Event Source    | Service or application that triggers a function.             |
| Runtime         | Environment used to execute the function.                    |
| Handler         | Entry point that processes incoming events.                  |
| Execution Role  | IAM role that defines AWS permissions.                       |
| CloudWatch      | Collects logs, metrics, and monitoring information.          |
| Layers          | Reusable libraries and dependencies shared across functions. |

## 2. How AWS Lambda Works

Lambda follows an event-driven execution model.

```mermaid
sequenceDiagram
    participant S as Event Source
    participant L as AWS Lambda
    participant R as Runtime
    participant C as CloudWatch

    S->>L: Trigger event
    L->>R: Initialize execution environment
    R->>R: Execute handler
    R-->>L: Return response
    L->>C: Send logs and metrics
    L-->>S: Execution result
```

### Execution Workflow

1. An event occurs in an integrated AWS service or application.
2. The event triggers the Lambda function.
3. Lambda prepares an execution environment.
4. The configured runtime executes the function handler.
5. The function processes the event and returns a result.
6. Lambda publishes logs and metrics to CloudWatch.

## 3. Lambda Invocation Types

Lambda supports different invocation models.

| Invocation Type | Description                               | Example               |
| --------------- | ----------------------------------------- | --------------------- |
| Synchronous     | Caller waits for the function response.   | API Gateway           |
| Asynchronous    | Event is queued and processed separately. | Amazon S3 events      |
| Poll-based      | Lambda polls an event source for records. | SQS, DynamoDB Streams |

```mermaid
flowchart TD
    A["Lambda Invocation"] --> B["Synchronous"]
    A --> C["Asynchronous"]
    A --> D["Poll-based"]

    B --> E["Immediate Response"]
    C --> F["Event Queue"]
    D --> G["Event Source Mapping"]

    style A fill:#FF9900,color:#fff
```

## 4. Lambda Supported Runtimes

Lambda supports multiple programming language runtimes.

| Language       | Runtime        |
| -------------- | -------------- |
| Python         | Python         |
| Java           | Java           |
| Node.js        | Node.js        |
| .NET           | .NET           |
| Ruby           | Ruby           |
| Go             | Custom runtime |
| Custom Runtime | Runtime API    |

Runtime availability and supported versions can change. Always verify the current AWS documentation before selecting a runtime.

## 5. Lambda Triggers and Integrations

Lambda integrates with several AWS services to execute code automatically.

| AWS Service              | Use Case                                                   |
| ------------------------ | ---------------------------------------------------------- |
| Amazon S3                | Process uploaded files.                                    |
| Amazon API Gateway       | Build serverless APIs.                                     |
| Amazon EventBridge       | Execute functions based on scheduled or event-based rules. |
| Amazon SQS               | Process queued messages.                                   |
| Amazon SNS               | Process notifications.                                     |
| DynamoDB Streams         | Process database changes.                                  |
| Amazon CloudWatch Events | Trigger scheduled tasks through EventBridge.               |

### Example: S3 to Lambda Integration

```mermaid
flowchart LR
    A["User Uploads File"] --> B["Amazon S3 Bucket"]
    B --> C["S3 Event Notification"]
    C --> D["AWS Lambda"]
    D --> E["Process Uploaded File"]
    E --> F["Store Processing Result"]

    style D fill:#FF9900,color:#fff
    style B fill:#232F3E,color:#fff
```

**Example use case:** When a user uploads an image to an S3 bucket, Lambda automatically processes the image and generates a thumbnail.

## 6. Lambda with API Gateway

API Gateway provides an HTTP endpoint that invokes a Lambda function.

```mermaid
flowchart TD
    A["Client / Browser"] --> B["Amazon API Gateway"]
    B --> C["AWS Lambda Function"]
    C --> D["Business Logic"]
    D --> E["Amazon DynamoDB"]
    E --> C
    C --> B
    B --> A

    style C fill:#FF9900,color:#fff
    style B fill:#232F3E,color:#fff
```

### Request Workflow

1. Client sends an HTTP request.
2. API Gateway receives the request.
3. API Gateway invokes the Lambda function.
4. Lambda executes the application logic.
5. Lambda interacts with DynamoDB or another backend service if required.
6. API Gateway returns the response to the client.

## 7. Lambda Configuration

Important configuration options for a Lambda function:

| Configuration         | Description                                           |
| --------------------- | ----------------------------------------------------- |
| Function Name         | Unique name of the Lambda function.                   |
| Runtime               | Programming language environment.                     |
| Handler               | Function entry point.                                 |
| Memory                | Memory allocated to the function.                     |
| Timeout               | Maximum execution duration.                           |
| Environment Variables | Configuration values available to the function.       |
| Execution Role        | IAM permissions assigned to the function.             |
| VPC Configuration     | Network connectivity to selected VPC resources.       |
| Concurrency           | Number of function executions running simultaneously. |

### Memory and Timeout

- Memory allocation also determines the available CPU capacity.
- Timeout defines the maximum time Lambda can run before stopping execution.
- Functions should be configured according to workload requirements.

## 8. Lambda Scaling and Concurrency

AWS Lambda automatically scales function execution based on incoming events and available concurrency capacity.

```mermaid
flowchart TD
    A["Incoming Events"] --> B["AWS Lambda"]
    B --> C["Execution Environment 1"]
    B --> D["Execution Environment 2"]
    B --> E["Execution Environment 3"]
    B --> F["Additional Environments"]

    C --> G["Process Requests"]
    D --> G
    E --> G
    F --> G

    style B fill:#FF9900,color:#fff
```

### Types of Concurrency

| Type                    | Description                                                                   |
| ----------------------- | ----------------------------------------------------------------------------- |
| Unreserved Concurrency  | Uses the account's shared concurrency pool.                                   |
| Reserved Concurrency    | Reserves concurrency for a specific function and sets its concurrency limit.  |
| Provisioned Concurrency | Keeps execution environments initialized and ready to reduce startup latency. |

**Important:** Lambda concurrency is affected by account-level quotas, function-level settings, and event source behavior.

## 9. Lambda Deployment Workflow

Lambda functions can be deployed through the AWS Management Console, AWS CLI, SDKs, infrastructure as code, and CI/CD pipelines.

```mermaid
flowchart LR
    A["Developer"] --> B["GitHub Repository"]
    B --> C["CI/CD Pipeline"]
    C --> D["Build and Test"]
    D --> E["Deploy Lambda Function"]
    E --> F["AWS Lambda"]
    F --> G["CloudWatch Monitoring"]

    style F fill:#FF9900,color:#fff
    style C fill:#232F3E,color:#fff
```

### Deployment Options

- AWS Management Console
- AWS CLI and SDKs
- AWS SAM
- AWS CloudFormation
- Terraform
- GitHub Actions

## 10. Hands-on: Create an AWS Lambda Function

### Objective

Create a simple Lambda function using the AWS Management Console and test its execution.

### Step 1: Open AWS Lambda

1. Sign in to the AWS Management Console.
2. Search for **Lambda**.
3. Open the Lambda service.
4. Select **Create function**.

### Step 2: Configure the Function

Select:

- Author from scratch
- Function name: `hello-world-lambda`
- Runtime: Python
- Architecture: x86_64
- Execution role: Create a new role with basic Lambda permissions.

Select **Create function**.

### Step 3: Add Function Code

Use the following Python code:

```python
import json

def lambda_handler(event, context):
    return {
        "statusCode": 200,
        "body": json.dumps({
            "message": "Hello from AWS Lambda!"
        })
    }
```

### Step 4: Deploy the Function

1. Select **Deploy**.
2. Wait for the deployment to complete.
3. Select **Test**.
4. Create a test event.
5. Execute the test.

### Step 5: Verify Execution

Expected response:

```json
{
  "statusCode": 200,
  "body": "{\"message\": \"Hello from AWS Lambda!\"}"
}
```

The function executes successfully and returns the configured response.

## 11. Monitoring and Logging

AWS Lambda integrates with Amazon CloudWatch for monitoring and troubleshooting.

| Metric                | Description                                                                 |
| --------------------- | --------------------------------------------------------------------------- |
| Invocations           | Number of times a function is invoked.                                      |
| Duration              | Time taken to execute the function.                                         |
| Errors                | Number of failed executions.                                                |
| Throttles             | Number of invocation requests rejected due to concurrency limits.           |
| Concurrent Executions | Number of function instances executing simultaneously.                      |
| Iterator Age          | Age of the last record processed from supported stream-based event sources. |

### Monitoring Architecture

```mermaid
flowchart TD
    A["AWS Lambda Function"] --> B["Amazon CloudWatch"]
    B --> C["CloudWatch Logs"]
    B --> D["CloudWatch Metrics"]
    B --> E["CloudWatch Alarms"]
    E --> F["Amazon SNS Notification"]

    style A fill:#FF9900,color:#fff
    style B fill:#232F3E,color:#fff
```

## 12. Security Best Practices

- Follow the principle of least privilege using IAM execution roles.
- Avoid hardcoding AWS credentials in function code.
- Use AWS Secrets Manager or Systems Manager Parameter Store for sensitive configuration.
- Encrypt environment variables containing sensitive information.
- Configure VPC access when private resource connectivity is required.
- Enable appropriate logging and monitoring.
- Keep runtimes and dependencies updated.
- Validate incoming event data.
- Use resource-based policies carefully to control who can invoke functions.

## 13. Cost Optimization

AWS Lambda pricing is primarily based on the number of requests and compute duration, with memory allocation affecting the compute charge.

### Cost Optimization Practices

- Allocate appropriate memory.
- Optimize function execution time.
- Avoid unnecessary function invocations.
- Monitor invocation count and duration.
- Use efficient code and dependencies.
- Review provisioned concurrency requirements.
- Configure appropriate log retention periods.

## 14. Common Issues and Troubleshooting

| Issue              | Possible Cause                              | Resolution                                                    |
| ------------------ | ------------------------------------------- | ------------------------------------------------------------- |
| Access Denied      | Missing IAM permissions.                    | Review the execution role and resource policies.              |
| Function Timeout   | Long-running execution.                     | Optimize code and review timeout configuration.               |
| Out of Memory      | Insufficient memory allocation.             | Increase memory or optimize application logic.                |
| Throttling         | Concurrency limits reached.                 | Review concurrency settings and account quotas.               |
| Invocation Failure | Incorrect event configuration.              | Verify the trigger and invocation permissions.                |
| Missing Logs       | Logging permissions or configuration issue. | Verify CloudWatch Logs permissions and configuration.         |
| Cold Start Latency | New execution environment initialization.   | Optimize initialization and evaluate provisioned concurrency. |

## 15. AWS Lambda Best Practices

- Keep functions focused on a single responsibility.
- Use environment variables for non-sensitive configuration.
- Reuse SDK clients and database connections where appropriate.
- Implement error handling and retry strategies.
- Use dead-letter queues or destinations for appropriate asynchronous failure handling.
- Monitor performance through CloudWatch.
- Use infrastructure as code for repeatable deployments.
- Test functions before production deployment.
- Apply least-privilege IAM permissions.
- Design functions to handle duplicate event processing where applicable.

## 16. Official AWS Documentation

| Resource               | Documentation                                                          |
| ---------------------- | ---------------------------------------------------------------------- |
| AWS Lambda             | https://aws.amazon.com/lambda/                                         |
| Lambda Developer Guide | https://docs.aws.amazon.com/lambda/latest/dg/welcome.html              |
| Lambda Pricing         | https://aws.amazon.com/lambda/pricing/                                 |
| Lambda Security        | https://docs.aws.amazon.com/lambda/latest/dg/lambda-security.html      |
| Lambda Monitoring      | https://docs.aws.amazon.com/lambda/latest/dg/monitoring-functions.html |
| Lambda Event Sources   | https://docs.aws.amazon.com/lambda/latest/dg/lambda-services.html      |

---

<p align="center">
  <b>☁️ AWS Lambda – Serverless Compute | Event-Driven Applications</b>
</p>
