<!-- Generated from Ready Tensor lesson yWdBelxB. Edit the converter, not this file. -->

# SageMaker LLM Inference: Deploy vLLM Endpoints on AWS

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 9 - LLM Production Deployment](./README.md) · Lesson 4 of 6  
**Authors:** Ready Tensor · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![sagemaker-hero.png](./images/04-sagemaker-hero.png)

---

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - Runpod Serverless](./03-runpod-serverless-deploy-vllm-endpoints-without-code.md)

➡️ [**Next** - Amazon Bedrock](./05-amazon-bedrock-the-easiest-path-from-hugging-face-to.md)

---

> [!NOTE]
>
> **Lesson 3: AWS SageMaker — Enterprise ML Deployment**
>
> Modal and Runpod are great for getting started fast. But what if you're in an enterprise environment? What if you need IAM policies, VPC isolation, compliance certifications, and integration with the rest of AWS?<br><br>
>
> You already used SageMaker for fine-tuning in a previous unit. Now we'll use it for inference — deploying your models as production endpoints.<br><br>
>
> By the end of this lesson, you'll deploy a vLLM-powered inference endpoint on SageMaker using AWS's managed containers — with just three CLI commands.

---

# From Training to Inference

In a previous unit, you used SageMaker to [fine-tune LLMs](../07-unit-6-aws-foundations-for-llm-engineering/08-sagemaker-llm-training-how-to-fine-tune-models-on-aws.md). You learned how SageMaker handles training jobs — provisioning hardware, running your script, and saving artifacts to S3.

Inference on SageMaker follows a similar philosophy: you define what you want, AWS handles how. But instead of ephemeral training jobs, you get persistent endpoints that serve requests in real-time.

<h2>Why SageMaker for LLM Inference</h2>

**AWS-native integration**: SageMaker integrates with CloudWatch, IAM, VPC, S3, and the rest of AWS. If your organization is already on AWS, SageMaker fits naturally.

**Pre-built vLLM containers**: AWS provides optimized containers with vLLM, continuous batching, and OpenAI-compatible APIs. No Dockerfiles to write.

**Enterprise features**: IAM roles, VPC endpoints, encryption at rest and in transit, CloudWatch logging — all the features compliance teams care about.

**Multiple deployment patterns**: Real-time endpoints, async inference, batch transform, multi-model endpoints — SageMaker supports various patterns for different use cases.

---

# How SageMaker Inference Works

<h2>Models, Configs, and Endpoints</h2>

SageMaker uses a three-step deployment model:

1. **Model**: Defines the container image and model artifacts
2. **Endpoint Configuration**: Specifies instance types and scaling settings
3. **Endpoint**: The actual running inference service

```
Model → Endpoint Config → Endpoint
```

This separation lets you update models without recreating endpoints, or test different instance types with the same model definition.

<h2>Container Architecture</h2>

SageMaker runs your model in a container. AWS provides two paths:

**Pre-built containers**: AWS maintains optimized containers for popular frameworks (PyTorch, TensorFlow, Hugging Face, vLLM). You specify the model; AWS handles the container.

**Custom containers**: You provide a Docker image that follows SageMaker's contract (specific endpoints for health checks and inference).

For vLLM deployment, AWS's pre-built vLLM container is the easiest path — it's optimized for SageMaker and supports features like continuous batching out of the box.

<h2>Instance Types</h2>

SageMaker offers GPU instances for inference:

| Instance          | GPU     | VRAM  | Best For                          |
| ----------------- | ------- | ----- | --------------------------------- |
| `ml.g4dn.xlarge`  | T4      | 16GB  | Small models, testing             |
| `ml.g5.xlarge`    | A10G    | 24GB  | 7B models, good price/performance |
| `ml.g5.2xlarge`   | A10G    | 24GB  | 7B models, more CPU/RAM           |
| `ml.g6.2xlarge`   | L4      | 24GB  | Latest gen, efficient inference   |
| `ml.p4d.24xlarge` | 8x A100 | 320GB | Large models, high throughput     |

For a 1-3B model like Llama-3.2-1B, `ml.g5.xlarge` or `ml.g6.2xlarge` is plenty. For 7B+ models, consider larger instances.

> [!WARNING]
>
> **CUDA Driver Compatibility**
>
> Different instance families have different NVIDIA driver versions, which affects CUDA compatibility:
>
> | Instance Family | NVIDIA Driver | CUDA Version |
> | --------------- | ------------- | ------------ |
> | `ml.g5.*`       | 470           | 11.4         |
> | `ml.g6.*`       | 535           | 12.2         |
> | `ml.p5.*`       | 535           | 12.2         |
>
> If you use a container image built for CUDA 12.x (like `cu129` in the image tag) on `ml.g5.*` instances, deployment will fail with:
>
> <br>
>
> ```
> CannotStartContainerError. Please ensure the model container for variant AllTraffic starts correctly when invoked with 'docker run <image> serve'
> ```
>
> **No CloudWatch logs will appear** because the container crashes before the serving process starts.
>
> **Solution**: Match your instance type to the container's CUDA version. For CUDA 12.x containers (like the vLLM image we use), choose `ml.g6.*` instances. For `ml.g5.*` instances, use a CUDA 11.4-compatible image.
>
> See [AWS GPU Driver Documentation](https://docs.aws.amazon.com/sagemaker/latest/dg/inference-gpu-drivers.html) for the full compatibility matrix.

<h2>Scaling</h2>

SageMaker supports autoscaling based on metrics:

- **Target tracking**: Scale to maintain a target metric (e.g., invocations per instance)
- **Step scaling**: Scale based on CloudWatch alarms
- **Scheduled scaling**: Scale based on time patterns

Unlike serverless platforms, SageMaker doesn't scale to zero by default. You pay for running instances, but you get consistent latency without cold starts.

---

# Key Features for LLM Serving

<h2>vLLM Container</h2>

AWS provides a managed vLLM container optimized for SageMaker. It includes:

- vLLM with continuous batching
- OpenAI-compatible API endpoint
- Automatic model downloading from Hugging Face
- Support for gated models with HF tokens

You specify the model ID and environment variables; the container handles everything else.

For more details, see the [AWS Deep Learning Containers for vLLM on SageMaker documentation](https://docs.aws.amazon.com/deep-learning-containers/latest/devguide/dlc-vllm-sagemaker.html). To find the latest container image URIs and tags, check the [AWS Deep Learning Containers releases on GitHub](https://github.com/aws/deep-learning-containers/releases).

<h2>Environment Variables</h2>

The vLLM container is configured through environment variables:

| Variable                       | Description                           |
| ------------------------------ | ------------------------------------- |
| `SM_VLLM_MODEL`                | Hugging Face model ID to load         |
| `HUGGING_FACE_HUB_TOKEN`       | Token for gated models                |
| `SM_VLLM_MAX_MODEL_LEN`        | Maximum sequence length               |
| `SM_VLLM_TENSOR_PARALLEL_SIZE` | Number of GPUs for tensor parallelism |

<h2>IAM Roles</h2>

You'll use the same execution role you created for training. If you need a refresher on IAM roles and permissions, refer back to the [SageMaker training lesson](../07-unit-6-aws-foundations-for-llm-engineering/08-sagemaker-llm-training-how-to-fine-tune-models-on-aws.md).

Here's the IAM policy attached to the execution role:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "S3BucketAccess",
            "Effect": "Allow",
            "Action": [
                "s3:GetObject*",
                "s3:GetBucket*",
                "s3:List*",
                "s3:DeleteObject*",
                "s3:PutObject",
                "s3:PutObjectLegalHold",
                "s3:PutObjectRetention",
                "s3:PutObjectTagging",
                "s3:PutObjectVersionTagging",
                "s3:Abort*"
            ],
            "Resource": [
                "arn:aws:s3:::sagemaker-llm-training-us-east-1",
                "arn:aws:s3:::sagemaker-llm-training-us-east-1/*"
            ]
        },
        {
            "Sid": "ECRAccess",
            "Effect": "Allow",
            "Action": [
                "ecr:GetAuthorizationToken",
                "ecr:BatchCheckLayerAvailability",
                "ecr:GetDownloadUrlForLayer",
                "ecr:BatchGetImage",
                "ecr:DescribeRepositories",
                "ecr:ListImages"
            ],
            "Resource": "*"
        },
        {
            "Sid": "CloudWatchLogsAccess",
            "Effect": "Allow",
            "Action": [
                "logs:CreateLogGroup",
                "logs:CreateLogStream",
                "logs:PutLogEvents",
                "logs:DescribeLogStreams",
                "logs:GetLogEvents"
            ],
            "Resource": "arn:aws:logs:*:*:log-group:/aws/sagemaker/*"
        },
        {
            "Sid": "SageMakerAccess",
            "Effect": "Allow",
            "Action": [
                "sagemaker:CreateTrainingJob",
                "sagemaker:DescribeTrainingJob",
                "sagemaker:StopTrainingJob",
                "sagemaker:ListTrainingJobs",
                "sagemaker:AddTags",
                "sagemaker:CreateModel",
                "sagemaker:DescribeModel"
            ],
            "Resource": "*"
        },
        {
            "Sid": "CloudWatchMetrics",
            "Effect": "Allow",
            "Action": [
                "cloudwatch:PutMetricData",
                "cloudwatch:GetMetricData",
                "cloudwatch:GetMetricStatistics"
            ],
            "Resource": "*"
        },
        {
            "Sid": "EC2NetworkAccess",
            "Effect": "Allow",
            "Action": [
                "ec2:CreateNetworkInterface",
                "ec2:CreateNetworkInterfacePermission",
                "ec2:DeleteNetworkInterface",
                "ec2:DeleteNetworkInterfacePermission",
                "ec2:DescribeNetworkInterfaces",
                "ec2:DescribeVpcs",
                "ec2:DescribeDhcpOptions",
                "ec2:DescribeSubnets",
                "ec2:DescribeSecurityGroups"
            ],
            "Resource": "*"
        },
        {
            "Sid": "PassRoleToSageMaker",
            "Effect": "Allow",
            "Action": "iam:PassRole",
            "Resource": "*",
            "Condition": {
                "StringEquals": {
                    "iam:PassedToService": "sagemaker.amazonaws.com"
                }
            }
        }
    ]
}
```

This policy grants permissions for S3 access (model artifacts), ECR (container images), CloudWatch (logging and metrics), SageMaker operations, EC2 networking (for VPC deployments), and the ability to pass the role to SageMaker.

<h2>VPC Configuration</h2>

For production deployments, you can run endpoints in your VPC:

- Isolate inference traffic from the public internet
- Use VPC endpoints for AWS service access
- Apply security groups for network control

This is optional but recommended for sensitive workloads.

---

# Deploying vLLM on SageMaker

Let's deploy a vLLM-powered endpoint using AWS CLI. This approach gives you full control and works in any environment.

<h2>Prerequisites</h2>

Before starting, ensure you have:

1. **AWS CLI installed and configured** (from the [SageMaker training lesson](../07-unit-6-aws-foundations-for-llm-engineering/08-sagemaker-llm-training-how-to-fine-tune-models-on-aws.md))

2. **An IAM execution role** — use the same `SageMakerTrainingRole` you created for fine-tuning

3. **Your Hugging Face token** (for gated models like Llama)

<h2>The Three Commands</h2>

SageMaker deployment requires three CLI commands: create the model, create the endpoint configuration, and create the endpoint.

**Step 1: Create the Model**

```bash
aws sagemaker create-model \
    --model-name llama-vllm-model \
    --primary-container '{
        "Image": "763104351884.dkr.ecr.us-east-1.amazonaws.com/vllm:0.11-gpu-py312-cu129-ubuntu22.04-sagemaker-v1",
        "Environment": {
            "SM_VLLM_MODEL": "moo3030/Llama-3.2-1B-Summarizer-merged",
            "HUGGING_FACE_HUB_TOKEN": "your-hf-token-here"
        }
    }' \
    --execution-role-arn arn:aws:iam::YOUR_ACCOUNT_ID:role/SageMaker-Execution-Role
```

This command:

- Names the model `llama-vllm-model`
- Uses AWS's managed vLLM container from ECR
- Sets environment variables for the model ID and HF token
- Associates your IAM execution role

**Step 2: Create the Endpoint Configuration**

```bash
aws sagemaker create-endpoint-config \
    --endpoint-config-name llama-vllm-config \
    --production-variants "[{
        \"VariantName\": \"AllTraffic\",
        \"ModelName\": \"llama-vllm-model\",
        \"InstanceType\": \"ml.g6.2xlarge\",
        \"InitialInstanceCount\": 1,
        \"ContainerStartupHealthCheckTimeoutInSeconds\": 900
    }]"
```

This command:

- Creates a configuration named `llama-vllm-config`
- Routes all traffic to a single variant
- Uses `ml.g6.2xlarge` instance (L4 GPU with 24GB VRAM)
- Starts with 1 instance
- Allows 15 minutes for container startup (LLMs take time to load)

**Step 3: Create the Endpoint**

```bash
aws sagemaker create-endpoint \
    --endpoint-name llama-vllm-endpoint \
    --endpoint-config-name llama-vllm-config
```

This command creates the actual endpoint. SageMaker will:

1. Provision the specified instance
2. Pull the container image
3. Start the container with your environment variables
4. Download the model from Hugging Face
5. Load the model into GPU memory
6. Begin serving requests

<h2>Monitoring Deployment</h2>

Endpoint creation takes 5-15 minutes. Check status with:

```bash
aws sagemaker describe-endpoint --endpoint-name llama-vllm-endpoint
```

Look for `EndpointStatus`:

- `Creating`: Still provisioning
- `InService`: Ready to serve requests
- `Failed`: Check CloudWatch logs for errors

---

# Testing the Endpoint

Once `InService`, test with the AWS CLI or SDK.

<h2>Using AWS CLI</h2>

```bash
aws sagemaker-runtime invoke-endpoint \
    --endpoint-name llama-vllm-endpoint \
    --content-type application/json \
    --body '{"messages": [{"role": "user", "content": "Hello, how are you?"}], "max_tokens": 100}' \
    output.json

cat output.json
```

<h2>Using Python (boto3)</h2>

```python
import boto3
import json

ENDPOINT_NAME = "llama-vllm-endpoint"

runtime = boto3.client("sagemaker-runtime")

payload = {
    "messages": [{"role": "user", "content": "Hello, how are you?"}],
    "max_tokens": 100,
    "temperature": 0.7,
}

response = runtime.invoke_endpoint(
    EndpointName=ENDPOINT_NAME,
    ContentType="application/json",
    Body=json.dumps(payload),
)

result = json.loads(response["Body"].read().decode())
print(result["choices"][0]["message"]["content"])
```

The vLLM container exposes an OpenAI-compatible API, so the request/response format follows the OpenAI chat completions schema.

---

# Cost Management

SageMaker billing works differently from serverless platforms.

<h2>Understanding Costs</h2>

You pay for:

- **Instance hours**: Per-hour billing for running instances
- **Data transfer**: Minimal for most workloads
- **Storage**: If using S3 for model artifacts

You don't get:

- Pay-per-second billing
- Automatic scale-to-zero

This means SageMaker costs more for bursty, low-traffic workloads but can be cost-effective for steady traffic.

<h2>Cost Optimization Strategies</h2>

**1. Right-size instances**

Don't use `ml.p4d.24xlarge` for a 1B model. Match instance size to model requirements.

**2. Use autoscaling**

Scale down during low-traffic periods:

```bash
aws application-autoscaling register-scalable-target \
    --service-namespace sagemaker \
    --resource-id endpoint/llama-vllm-endpoint/variant/AllTraffic \
    --scalable-dimension sagemaker:variant:DesiredInstanceCount \
    --min-capacity 1 \
    --max-capacity 4
```

**3. Delete idle endpoints**

Development endpoints should be deleted when not in use:

```bash
aws sagemaker delete-endpoint --endpoint-name llama-vllm-endpoint
aws sagemaker delete-endpoint-config --endpoint-config-name llama-vllm-config
aws sagemaker delete-model --model-name llama-vllm-model
```

**4. Consider Savings Plans**

For production workloads, AWS Savings Plans can reduce costs by 20-30%.

---

# Cleanup

To avoid ongoing charges, delete resources in reverse order:

```bash
# Delete endpoint first
aws sagemaker delete-endpoint --endpoint-name llama-vllm-endpoint

# Wait for endpoint deletion, then delete config
aws sagemaker delete-endpoint-config --endpoint-config-name llama-vllm-config

# Finally delete model
aws sagemaker delete-model --model-name llama-vllm-model
```

> [!WARNING]
>
> **Don't Forget to Clean Up**
>
> SageMaker endpoints incur charges as long as they're running. A `ml.g6.2xlarge` instance costs several dollars per hour. Delete endpoints when you're done testing.

---

<h1> 🎥 Deploy a Fine-Tuned LLM to SageMaker with vLLM </h1>

In this video, you’ll learn how to deploy a fine-tuned large language model from Hugging Face to AWS SageMaker using the vLLM serving framework, create a managed endpoint, and interact with it from a client application.\
Video walkthrough of deploying vLLM on SageMaker using AWS CLI commands, testing the endpoint, and cleanup.

[![Watch on YouTube: Title](https://img.youtube.com/vi/pzs3UgR6gpk/hqdefault.jpg)](https://www.youtube.com/watch?v=pzs3UgR6gpk)

---

# Key Takeaways

**SageMaker is for enterprise deployments.** If you need IAM, VPC isolation, compliance features, and AWS integration, SageMaker is the right choice.

**Three commands to deploy.** Create model, create endpoint config, create endpoint. That's it. AWS handles the rest.

**Pre-built vLLM containers simplify deployment.** No Dockerfiles, no container registries. Specify your model ID and go.

**Costs are per-hour, not per-second.** This favors steady traffic over bursty workloads. Scale appropriately and delete idle resources.

**It integrates with everything AWS.** CloudWatch for monitoring, IAM for access control, VPC for network isolation. Enterprise features that serverless platforms don't offer.

---

# What's Next

You've deployed LLMs on serverless platforms (Modal, Runpod) and enterprise infrastructure (SageMaker). But what if you don't want to manage any infrastructure at all?

In Lesson 4, we'll explore Amazon Bedrock — AWS's fully managed LLM API service. No containers, no instances, no endpoints to manage. Just API calls to hosted foundation models.

Time to go fully managed.

---

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - Runpod Serverless](./03-runpod-serverless-deploy-vllm-endpoints-without-code.md)

➡️ [**Next** - Amazon Bedrock](./05-amazon-bedrock-the-easiest-path-from-hugging-face-to.md)

## Resources

- [Unit 9 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week9)

---

[⬅️ Previous: Runpod Serverless: Deploy vLLM Endpoints Without Code](./03-runpod-serverless-deploy-vllm-endpoints-without-code.md) · [📚 Contents](../README.md) · [Next: Amazon Bedrock: The Easiest Path from Hugging Face to Production ➡️](./05-amazon-bedrock-the-easiest-path-from-hugging-face-to.md)
