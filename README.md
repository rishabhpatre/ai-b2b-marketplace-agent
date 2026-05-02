# AI Customer Support & Lead Qualification Agent

This project implements a hybrid conversational AI agent for a B2B marketplace, capable of handling ambiguous queries, providing recommendations, fetching pricing, and escalating complaints.

---

## How to Run the Agent

This project was developed and tested on a Jupyter Notebook environment (Vocareum).

---

### 1. Requirements

Install the required dependencies:

```
pip3 install langchain langchain-openai faiss-cpu pandas
```

---

### 2. API Key Setup

Set your OpenAI API key as an environment variable:

**Mac/Linux:**

```
export OPENAI_API_KEY=your_api_key
```

**Windows:**

```
setx OPENAI_API_KEY "your_api_key"
```

---

### 3. Running the Notebook

1. Open the notebook:

   ```
   phase9_evaluation.ipynb
   ```

2. Run all cells:

   ```
   Kernel → Restart & Run All
   ```

3. Test the agent:

   ```python
   production_agent("your query")
   ```

---

## Project Structure

```
agents/
  phase notebooks (phase1 to phase9)
  phase9_evaluation.ipynb
  Bearing_Guide.pdf
  bearing_price_sheet.csv

docs/
  problem_framing.pdf
  evaluation_report.pdf
  demo_script.pdf
  engineering_justification.pdf
  prompt_comparison.pdf
  demo_logs.txt
  README.md
```

---

## Key Features

* Hybrid architecture (RAG + tools)
* Accurate pricing using structured data
* Conversational memory for multi-turn queries
* Complaint escalation handling
* LLM-based evaluation with accuracy metrics
* Logging, latency tracking, and error handling

---

## Notes

* This project does not use a `.env` file as it was developed in Vocareum
* The API key must be set manually as shown above
* The knowledge base is static (PDF + CSV)

---

## Known Limitations

* Multi-intent queries are partially handled
* No real-time pricing updates
* Limited dataset coverage
* Evaluation is LLM-based and may have minor variability

---

## Future Improvements

* Multi-intent query decomposition
* Tool chaining and planning
* Integration with live supplier databases
* Enhanced memory and personalization
* Scalable deployment with monitoring

---

## Summary

This system demonstrates a production-style AI agent combining retrieval, tools, and evaluation to handle real-world conversational scenarios in a B2B context.
