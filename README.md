# Week 7 – LLM News Article Summarization

## Project Overview

This project explores the use of Large Language Models (LLMs) for automated news article summarization using Azure OpenAI and GPT-4.1 mini.

The main objective is to investigate how different prompt designs affect the structure, clarity, and consistency of generated responses while maintaining structured JSON outputs using Pydantic.

## Objectives

- Integrate an LLM using Azure OpenAI API.
- Apply prompt engineering techniques.
- Generate structured JSON responses using Pydantic.
- Compare different prompt versions.
- Monitor input, output, and total token consumption.
- Investigate the effect of conflicting prompt instructions.

## Technologies and Libraries

- Python
- Jupyter Notebook
- Azure OpenAI
- GPT-4.1 mini
- Pydantic
- Pandas
- Python-dotenv
- JSON

## Project Workflow

### 1. Environment Setup and API Integration

Configured the Azure OpenAI client and securely loaded API credentials using environment variables.

Sensitive information is stored locally in a `.env` file and excluded from version control using `.gitignore`.

### 2. Dataset Preparation

Loaded the news article dataset and selected a reproducible random sample of 20 articles for experimentation.

The original article text is used as input to preserve its context and meaning.

### 3. Structured Output Generation

Defined a Pydantic model to specify the expected response structure:

- `summary`: A textual summary of the article.
- `key_points`: A list of important points.
- `keywords`: A list of relevant keywords.

The model is used with the OpenAI SDK to generate structured JSON responses.

### 4. Prompt Engineering

Three prompt versions were developed and tested on the same news article.

| Prompt | Description |
|---|---|
| Prompt V1 | Baseline prompt with basic summarization instructions. |
| Prompt V2 | Improved prompt with detailed instructions and explicit output requirements. |
| Prompt V3 | Experimental prompt containing conflicting instructions to test structured output behavior. |

### 5. Prompt Comparison

The generated responses were compared based on:

- Prompt length.
- Response length.
- Summary length.
- Number of key points.
- Number of keywords.
- Output structure and instruction adherence.

Token consumption was also monitored during API calls.

## Initial Findings

- Detailed prompts produced more controlled and concise responses in the initial experiment.
- Structured outputs maintained the required JSON structure despite conflicting prompt instructions.
- The model returned an empty keywords list when instructed to ignore keywords, while preserving the required field.
- Basic Pydantic validation ensures structural consistency but does not independently guarantee factual accuracy or summarization quality.

These findings are based on an initial single-article experiment and require further evaluation across the selected dataset.

## Security

API credentials are not included in this repository. Environment variables are used to protect sensitive configuration, and the `.env` file must remain excluded from version control.

## Project Status


In Progress — Week 7
