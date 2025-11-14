# 🚀 llmsDeployAws — Deploying Falcon-40B-Instruct on Amazon SageMaker

This project demonstrates how to deploy the **Falcon-40B-Instruct** large language model on **Amazon SageMaker** using the SageMaker Python SDK, run inference at scale, and apply the model to real-world NLP tasks such as **question answering**, **sentiment analysis**, **prompt engineering**, **one-shot learning**, and **few-shot learning**.  
It serves as an end-to-end example of deploying modern LLMs in the cloud using AWS-native services.



## 📌 Overview

Falcon-40B-Instruct is a powerful open-source LLM optimized for instruction-following and conversational tasks.  
This project walks through:

- Setting up a SageMaker session and container image  
- Deploying **Falcon-40B-Instruct** to a multi-GPU endpoint  
- Running inference with custom prompts  
- Using the model for Q&A, sentiment analysis, structured prompting, one-shot and few-shot tasks  
- Cleaning up all deployed resources automatically

The notebook provides a **complete, production-aligned LLM deployment pipeline**.

---

## 🧰 Key Features

### ✔ Fully Managed Deployment on AWS
- Deployment via `HuggingFaceModel()`  
- HuggingFace LLM DLC pulled using:  
```python
  get_huggingface_llm_image_uri()
```
- Distributed model loading across GPUs
- Tensor parallelism and automatic sharding

### ✔ Production-Ready Inference API

Once deployed, inference is run via:
```python
llm.predict({"inputs": prompt, "parameters": {...}})
```

### ✔ Real Use-Case Demonstrations

The deployed endpoint supports multiple NLP workloads:

- Question answering
- Sentiment analysis
- Summarization-style reasoning
- Structured / unstructured prompting
- Text classification & rewriting
- One-shot prompting
- Few-shot prompting

## 🧱 Architecture Summary

```java
Local Notebook (SageMaker Studio / Notebook Instance)
        |
        V
SageMaker SDK → Retrieve HuggingFace LLM container
        |
        V
HuggingFaceModel() → Load Falcon-40B-Instruct
        |
Deploy to managed endpoint → Multi-GPU accelerated inference
        |
        V
Invoke endpoint (Q&A, sentiment, structure-based prompts, few-shot tasks)
```

## 🧪 Running Inference

### Example prompt:
```python
prompt = """
You are a helpful assistant. Can you explain what large language models are?
"""
```

### Invoke endpoint:

```python
response = llm.predict({
    "inputs": prompt,
    "parameters": {
        "max_new_tokens": 200,
        "temperature": 0.1,
        "do_sample": False
    }
})
```

### Sample output:

```bash
"Large language models are neural models trained on huge amounts of text,
designed to generate human-like responses..."
```

### 🧹 Cleaning Up Resources

To prevent ongoing AWS charges:

```python
llm.delete_endpoint()
llm.delete_model()
```


## 🏗 Project Structure
```
llmsDeployAws/
│── falcon40B-instruct-notebook-full.ipynb   # Full deployment & inference workflow
│── README.md                                 # Project 
```

## 🌟 Why This Project Matters

This project demonstrates a true production deployment of a 40B-parameter LLM on AWS.
It shows:
- How to deploy large models without having local hardware
- How to scale inference using cloud infrastructure
- How prompt engineering influences model output
- How a single endpoint can serve multiple NLP tasks

It is a valuable blueprint for anyone learning LLM deployment, cloud AI engineering, or building AI-powered applications.

## 🧰 Tech Stack

- Amazon Bedrock
- AmazonSageMaker
- AWS IAM, ECR, S3
- Falcon-40B-Instruct
- HuggingFace LLM DLC
- Python (boto3, sagemaker)
- Tensor Parallel Inference


💬 Contact

For questions or suggestions, feel free to reach out or open an issue.
