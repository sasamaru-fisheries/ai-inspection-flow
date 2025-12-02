## AI Inspection Flow

This project demonstrates a hybrid inspection workflow that combines:

- Deterministic rule-based checks for clear-cut cases
- An LLM-powered review node for nuanced decisions
- LangGraph for orchestration and state management
- A human-in-the-loop handoff when confidence is low

### Workflow (Mermaid)

```mermaid
flowchart TD
    Start([Inspection Received]) --> Rules[Rule-based Checks]
    Rules -->|Reject| FinalizeRule[Finalize (Rule Rejection)]
    Rules -->|Manual Review| Human[Human Review Queue]
    Rules -->|Clear Pass| Decision{LLM enabled?}
    Decision -->|No| FinalizeAuto[Finalize (Auto Approval)]
    Decision -->|Yes| LLM[LLM Analysis]
    LLM -->|Escalate| Human
    LLM -->|Approve| FinalizeAI[Finalize (AI Approval)]
    Human --> FinalizeHuman[Finalize (Waiting on Reviewer)]
```

The LangGraph implementation mirrors the diagram: rule processing dominates, with the LLM node invoked only when explicitly requested (via CLI flag or metadata).

### Installation

```bash
pip install -e .
```

Set your OpenAI API key if you intend to exercise the LLM node:

```bash
export OPENAI_API_KEY="sk-your-key"
```

### Usage

Run the workflow from the command line using the bundled Typer app:

```bash
ai-inspection-flow run --comment "Customer is satisfied with the product." --age 32 --use-llm
```

You can also supply a JSON payload:

```bash
ai-inspection-flow run --json-path sample_inspection.json
```

Example payload (`sample_inspection.json`):

```json
{
  "inspection": {
    "subject_id": "user-123",
    "age": 18,
    "metadata": {
      "region": "JP",
      "needs_ai": true
    },
    "comment": "Found a minor issue but resolved quickly."
  }
}
```

LLM analysis runs when either `--use-llm` is passed or the inspection metadata contains `needs_ai/use_llm: true`.

### How to Use This Repository

1. **Install dependencies**  
   Run `pip install -e .` from the repository root (ideally inside a virtual environment or uv/pipx managed environment).

2. **Configure credentials** (optional)  
   If you plan to use the LLM path, export your OpenAI key:  
   `export OPENAI_API_KEY="sk-your-key"`

3. **Prepare inputs**  
   - Quick run: supply comment, age, etc. via CLI flags.  
   - Bulk runs: create JSON payloads matching `sample_inspection.json`.

4. **Execute workflow**  
   - Rule-only path: omit `--use-llm` and leave metadata without `needs_ai`.  
   - Hybrid path: pass `--use-llm` or set `"needs_ai": true` in metadata.  
   Example:  
   ```bash
   ai-inspection-flow run --comment "Looks compliant." --age 45 --use-llm
   ```

5. **Inspect output**  
   Results are emitted as JSON, containing the final decision, notes, rule outcome, and (when applicable) the LLM analysis string.

### Extending the Workflow

- Modify `ai_inspection_flow/rules.py` to add or adjust deterministic checks.
- Replace or augment the AI node in `ai_inspection_flow/workflow.py` to support different providers.
- Plug additional nodes or alternate decision routes into the LangGraph builder to reflect your organization's policy.


https://mermaid.live/