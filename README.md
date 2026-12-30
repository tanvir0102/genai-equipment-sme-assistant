# GenAI-Powered Equipment SME Assistant

![Solution architecture](image-1.png)

An AWS-based proof of concept that helps an equipment subject-matter expert (SME) quickly analyze wind-turbine incident logs and produce concise, actionable summaries.

This project was built as hands-on learning experience across Amazon Bedrock, foundation-model prompting, AWS Lambda, API Gateway, Streamlit, Bedrock Guardrails, and LLM-as-a-Judge model evaluation.

## Business Use Case

Large manufacturing and renewable-energy operations receive detailed field reports containing mechanical, electrical, sensor, maintenance, and operational data. A single incident may involve several technical systems, making manual analysis slow and increasing turbine downtime.

The POC gives an SME a simple interface for:

- Submitting consolidated incident logs
- Producing a short, structured summary
- Highlighting root-cause indicators and operational impact
- Receiving consistent output quickly for preliminary troubleshooting

The target outcome is faster triage and improved SME productivity, helping teams reduce wind-turbine downtime.

> [!IMPORTANT]
> This is a POC for learning and demonstration. It does not replace certified maintenance procedures, engineering decisions, or manufacturer guidance. GenAI responses should be reviewed by qualified personnel before operational use.

## POC Solution Architecture

![End-to-end user workflow](image.png)

1. A field technician submits an incident log to the Equipment SME.
2. The SME enters the log into the Streamlit application.
3. Streamlit sends the `prompt` to an AWS API Gateway endpoint.
4. API Gateway invokes the AWS Lambda function.
5. Lambda sends a system prompt and user prompt to Amazon Bedrock.
6. Amazon Nova Pro generates a concise incident summary.
7. Lambda returns the response through API Gateway to Streamlit.

### AWS Services Used

| Service | Purpose in the POC |
|---|---|
| Amazon Bedrock | Hosts and invokes the generative AI foundation model |
| Amazon Nova Pro | Generates incident-log summaries from structured and free-text prompts |
| Amazon Bedrock Guardrails | Applies policy controls and responsible-AI safeguards to model requests |
| AWS Lambda | Builds the Bedrock request, invokes the model, and extracts the generated text |
| Amazon API Gateway | Provides an HTTP API between Streamlit and the Lambda function |
| Amazon CloudWatch | Captures Lambda logs and Bedrock invocation details for monitoring |

## Repository Structure

```text
.
├── AWSLambda/
│   ├── lambda_function.py
│   ├── lambda_function_with_bedrock_guardrails(Use_after_guardrails_section).py
│   ├── example.prompt
│   └── sample_test_event.json
├── Model_Evaluation/
│   ├── CORS_Policy.txt
│   └── Model_eval_dataset_llm_as_judge.jsonl
├── Streamlit_UI/
│   └── streamlit_app.py
├── image.png
├── image-1.png
├── LICENSE
└── README.md
```

## Key Features

### Amazon Bedrock integration

The Lambda implementation uses the Bedrock Runtime `invoke_model` API with Amazon Nova Pro:

- Model ID: `amazon.nova-pro-v1:0`
- API format: Bedrock Messages API (`schemaVersion: messages-v1`)
- Separate system and user prompts
- JSON request and response handling
- Configurable inference parameters

### Prompt design

The system prompt assigns the model the role of a wind-turbine manufacturing assistant and requests a five-line summary. The user prompt contains the equipment incident details and the desired summary format.

Inference parameters demonstrated in the POC:

| Parameter | Value | Purpose |
|---|---:|---|
| `maxTokens` | 2500 | Limits the length of the generated response |
| `temperature` | 0.7 | Controls response creativity and variability |
| `topP` | 0.9 | Uses a constrained probability distribution for token selection |
| `topK` | 20 | Limits token selection to the top candidates |

### Serverless API

AWS Lambda:

- Reads `event["prompt"]`
- Builds the Bedrock Messages payload
- Invokes Amazon Nova Pro
- Reads the streaming response body
- Extracts `output.message.content[0].text`
- Returns an HTTP-compatible JSON response

API Gateway acts as the public HTTP entry point and forwards the prompt to Lambda.

### Streamlit user interface

The Streamlit application provides:

- A styled enterprise-style interface
- Equipment diagnostics, downtime, and AI insight summary cards
- A text area for pasted incident logs
- A **Summarize** action
- Loading, validation, API-error, and response states

The UI is designed to separate the frontend from Bedrock. Streamlit calls the API Gateway endpoint instead of exposing AWS credentials or model calls in the browser.

### Guardrails

The secondary Lambda file demonstrates an Amazon Bedrock Guardrail configuration:

```python
guardrailIdentifier='ilecfcii4uer'
guardrailVersion='1'
```

Replace these values with the identifiers and version created in your AWS account. An account-specific guardrail should be evaluated and tested before deployment.

### Model evaluation

`Model_eval_dataset_llm_as_judge.jsonl` contains example prompt, reference-answer, and category records for wind-turbine log summarization. The JSONL format can be used with an LLM-as-a-Judge or automated evaluation workflow to assess:

- Factual alignment
- Root-cause accuracy
- Conciseness
- Required summary length
- Consistency with the reference answer

The included CORS policy is suitable for POC testing but allows all origins and methods. Restrict both values before production deployment.

## AWS Learning Outcomes

Through this POC, I learned and practiced:

- Calling Amazon Bedrock foundation models with the AWS SDK for Python (`boto3`)
- Understanding Bedrock Runtime `invoke_model` request and response schemas
- Selecting Amazon Nova Pro and configuring Nova inference parameters
- Designing system prompts and user prompts for equipment-domain tasks
- Building a serverless orchestration layer with AWS Lambda
- Connecting an HTTP API through Amazon API Gateway
- Implementing Amazon Bedrock Guardrails for responsible AI controls
- Creating a Streamlit frontend for an AWS GenAI workflow
- Managing CORS between a web UI and AWS API
- Working with JSON and JSONL datasets for model evaluation
- Preparing LLM-as-a-Judge-style evaluation scenarios
- Observing Lambda and Bedrock behavior through logs and response metadata

## Running the POC

### Prerequisites

- An AWS account with access to Amazon Bedrock
- Amazon Nova Pro enabled in the selected AWS Region
- AWS Lambda configured with permission to call Bedrock Runtime
- API Gateway configured to invoke the Lambda function
- Python 3.9 or later
- Streamlit and `requests`

### 1. Deploy the Lambda function

Upload `AWSLambda/lambda_function.py` to a Lambda function or use it as the implementation in the AWS workshop workflow.

Grant the Lambda execution role permission to invoke the Bedrock model, for example through the Bedrock Runtime `InvokeModel` action. Also verify that the Lambda Region matches the Region where Amazon Nova Pro is enabled.

Test the function with:

```text
AWSLambda/sample_test_event.json
```

or:

```text
AWSLambda/example.prompt
```

### 2. Configure API Gateway

Create an HTTP or REST API that receives a JSON body containing `prompt`, invokes Lambda, and returns Lambda's response.

Example request:

```json
{
  "prompt": "Summarize this turbine incident: gearbox overheating, rotor vibration, and intermittent voltage fluctuation."
}
```

The function expects the prompt under the `prompt` key.

Apply CORS rules to the API so that your Streamlit origin can call it. For local development, the CORS policy in `Model_Evaluation/CORS_Policy.txt` can be used as a starting point.

### 3. Configure the Streamlit application

Replace the placeholder endpoint in `Streamlit_UI/streamlit_app.py`:

```python
"https://api.example.com/analyze"
```

Set it to the deployed API Gateway invocation URL.

Install and run the UI:

```bash
pip install streamlit requests
streamlit run Streamlit_UI/streamlit_app.py
```

Open the local URL printed by Streamlit, paste an incident log, and select **Summarize**.

## Example Input

The repository includes a detailed wind-turbine incident report as a Lambda test event. It covers:

- Vibration and thermal alerts
- Blade and gearbox observations
- Generator, yaw, cooling, brake, and sensor anomalies
- Operating conditions
- Maintenance history
- Potential root cause
- Operational impact
- Recommended actions

The model should return a concise summary that identifies the strongest incident indicators and system impact without inventing unsupported facts.

## Security and Production Considerations

Before moving from POC to production:

- Replace wildcard CORS origins and methods with approved origins and HTTP methods.
- Store configuration such as API URLs and guardrail IDs outside source code.
- Add authentication and authorization at API Gateway.
- Add request validation and payload-size limits.
- Redact sensitive operational, personal, and proprietary data.
- Use AWS Secrets Manager or environment configuration for managed settings.
- Apply a least-privilege IAM role for Bedrock invocation.
- Add CloudWatch alarms, AWS X-Ray tracing, structured logs, and cost monitoring.
- Verify guardrails with positive and negative test cases.
- Define human-review, escalation, and fallback processes.
- Establish model and prompt versioning.
- Evaluate retrieval needs if incident reports should be grounded in approved turbine manuals.

## POC to Production Roadmap

The current POC demonstrates direct foundation-model summarization. A production solution could add:

1. Retrieval-Augmented Generation with approved turbine manuals and maintenance records
2. Equipment-specific knowledge bases and access controls
3. Conversation history for follow-up technical questions
4. Structured summaries with severity, affected systems, confidence, and recommended checks
5. Integration with CMMS, SCADA, or incident-management systems
6. Automated model evaluations in CI/CD
7. Human feedback capture and continuous prompt optimization
8. Region-specific deployment, availability, and disaster-recovery controls

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
