# LLM Creativity Analysis with GPT-4o

Quick experiment testing 6 prompt engineering techniques against each other using embedding-based divergence as a creativity score. Constraint induction won. Divergent thinking lost. Costs ~$0.07 to run.

## Overview

Six creativity techniques — each grounded in cognitive science research — are applied to four diverse prompts. We measure how much GPT-4o's response diverges from the original prompt using cosine similarity on OpenAI embeddings. Lower similarity = more creative output.

The techniques tested: divergent thinking, forced analogy, constraint induction, concept blending, lateral thinking, and abstraction shift.

## Setup

**Requirements:**
- Python 3.8+
- OpenAI API key

```bash
git clone <repo>
cd python_scripts
pip install -r requirements.txt
export OPENAI_API_KEY="your-key-here"
jupyter notebook prompt_analysis_gpt4o.ipynb
```

## Results

- 24 samples (4 prompts × 6 techniques)
- Constraint induction and forced analogy consistently produced the most divergent outputs
- Divergent thinking — the most intuitive technique — ranked last
- Output length does not predict creativity

Heatmaps and ranked results are in the notebook.

## Limitations

- Only four prompts — more would improve generalization
- Semantic similarity is a proxy, not a ground truth measure of creativity
- Tested on GPT-4o only; no human evaluation

## License

MIT License
