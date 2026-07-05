# LLM Zoomcamp 2026 - Homework 3: AI Orchestration with Kestra

Solution for Module 3 homework of [LLM Zoomcamp 2026](https://github.com/DataTalksClub/llm-zoomcamp/) by DataTalksClub.

## What this covers

- Context engineering and why it matters for AI reliability
- RAG vs no-RAG comparison using Kestra flows
- Running AI agents and observing token usage in execution logs
- Modifying flow prompts and measuring the effect on output tokens
- When to use agents vs deterministic task-based workflows

## Setup

**1. Install Docker Desktop**

Download from: https://www.docker.com/products/docker-desktop/

**2. Clone the course repo**

```bash
git clone https://github.com/DataTalksClub/llm-zoomcamp.git
cd llm-zoomcamp/03-orchestration
```

**3. Export API keys and start Kestra**

```bash
export GEMINI_API_KEY="your-key"
export SECRET_GEMINI_API_KEY=$(echo -n $GEMINI_API_KEY | base64)
export SECRET_OPENAI_API_KEY=$(echo -n "your-openai-key" | base64)
docker compose up -d
```

**4. Import flows**

```bash
curl -X POST -u 'admin@kestra.io:Admin1234!' http://localhost:8080/api/v1/flows/import -F fileUpload=@flows/1_chat_without_rag.yaml
curl -X POST -u 'admin@kestra.io:Admin1234!' http://localhost:8080/api/v1/flows/import -F fileUpload=@flows/2_chat_with_rag.yaml
curl -X POST -u 'admin@kestra.io:Admin1234!' http://localhost:8080/api/v1/flows/import -F fileUpload=@flows/3_rag_with_websearch.yaml
curl -X POST -u 'admin@kestra.io:Admin1234!' http://localhost:8080/api/v1/flows/import -F fileUpload=@flows/4_simple_agent.yaml
curl -X POST -u 'admin@kestra.io:Admin1234!' http://localhost:8080/api/v1/flows/import -F fileUpload=@flows/5_web_research_agent.yaml
curl -X POST -u 'admin@kestra.io:Admin1234!' http://localhost:8080/api/v1/flows/import -F fileUpload=@flows/6_multi_agent_research.yaml
```

**5. Open Kestra UI**

Go to http://localhost:8080 - Flows - zoomcamp namespace

## Notes

This homework has no Python script. All answers come from observing execution logs in the Kestra UI. Token counts are read from the `log_token_usage` task after each flow execution.

## Observed Token Logs

**Q3: summary_length = short**
Multilingual Agent: - Input tokens: 282 - Output tokens: 71 - Total tokens: 353
English Brevity Agent: - Input tokens: 86 - Output tokens: 30 - Total tokens: 116

**Q4: summary_length = long**
Multilingual Agent: - Input tokens: 282 - Output tokens: 169 - Total tokens: 451
English Brevity Agent: - Input tokens: 184 - Output tokens: 45 - Total tokens: 229

**Q5: summary_length = long, english_brevity changed to 3 sentences**
Multilingual Agent: - Input tokens: 282 - Output tokens: 201 - Total tokens: 483
English Brevity Agent: - Input tokens: 216 - Output tokens: 90 - Total tokens: 306

## Answers

| Q | Question | Answer |
|---|----------|--------|
| Q1 | Why does AI Copilot generate better Kestra flows than ChatGPT? | **AI Copilot has access to current Kestra plugin documentation** |
| Q2 | Non-RAG response about Kestra 1.1 features? | **Vague, generic, or fabricated — the model guesses from training data** |
| Q3 | Output tokens for multilingual_agent (summary_length = short)? | **60-100 tokens** (observed: 71) |
| Q4 | How many more tokens with long vs short? | **2-5x more** (observed: 169 vs 71 = 2.4x) |
| Q5 | english_brevity output tokens: 3 sentences vs 1 sentence? | **2-4x more** (observed: 90 vs 45 = 2x) |
| Q6 | Best approach for deterministic, compliant production workflows? | **Use traditional task-based workflows for predictability and auditability** |