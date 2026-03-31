# SelfCurate AI

A Python prototype for a model that can review its own training data, score data quality, filter or reweight the dataset, retrain on the curated result, and repeat the process in iterative rounds.

This repository is a practical scaffold for experiments in:

- data quality estimation
- self-curation and dataset filtering
- pseudo-labeling and iterative retraining
- curriculum-style training loops
- self-improvement via better data selection rather than unrestricted self-modification

The project is intentionally lightweight so it can run on a laptop for small experiments, while still leaving clear extension points for larger models.

## What this repo does

The pipeline in this repo follows four steps:

1. **Load data** from JSONL files.
2. **Score each example** with a quality scorer.
3. **Filter or reweight** examples by score.
4. **Train a simple downstream model** on the curated data.
5. **Repeat** for multiple rounds if desired.

The default implementation uses a fast heuristic scorer. Optional integrations are included for transformer-based scoring and more advanced training.

## Why this is useful

Real training data often contains:

- duplicates
- malformed text
- low-information samples
- noisy or off-topic examples
- contradictory labels
- spam-like or synthetic junk

A curation loop helps reduce the influence of low-value samples and can improve model behavior without changing the model architecture.

## Repository layout

```text
self-curation-ai/
├── configs/
│   └── example.yaml
├── data/
│   └── sample/
│       └── toy_dataset.jsonl
├── scripts/
│   └── run_pipeline.py
├── src/
│   └── self_curation_ai/
│       ├── __init__.py
│       ├── cli.py
│       ├── config.py
│       ├── filtering.py
│       ├── pipeline.py
│       ├── scoring.py
│       └── training.py
├── tests/
│   └── test_scoring.py
├── Makefile
├── pyproject.toml
├── requirements.txt
└── README.md
```

## Quick start

### 1) Create a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate
```

### 2) Install dependencies

```bash
make install
```

### 3) Run the demo pipeline

```bash
make run-demo
```

The demo reads `data/sample/toy_dataset.jsonl`, scores the rows, filters the lowest-quality items, and trains a small text classifier if labels are present.

## Data format

The pipeline expects **JSON Lines** files, one record per line.

Minimal schema:

```json
{"text": "Climate anxiety affects many young people.", "label": 1}
{"text": "asdf qwerty 123 !!!", "label": 0}
```

Supported fields:

- `text` (required): the content to score
- `label` (optional): integer or string label for supervised training
- `source` (optional): source name or dataset identifier
- `id` (optional): stable row identifier

## Scoring strategies

### Heuristic scorer

The default scorer assigns a quality score using signals such as:

- length
- alphabetic character ratio
- repetition
- excessive punctuation
- obvious noise markers
- simple toxic-word penalties

This is not meant to be perfect. It is a bootstrap mechanism.

### Transformer scorer

A transformer-based scorer can be added later, for example by using:

- per-token negative log likelihood
- perplexity under a frozen language model
- reward-model style judgments

The repo includes a clean interface so you can swap in a stronger scorer without changing the pipeline.

## Self-improvement loop

The pipeline supports a simple iterative loop:

1. Score the full dataset.
2. Keep the top portion.
3. Train a model on the curated set.
4. Optionally use prediction confidence to pseudo-label unlabeled rows.
5. Merge high-confidence pseudo-labeled rows back into training data.
6. Repeat.

This is a safe and practical form of “teaching itself” because the model still relies on explicit objectives and validation, rather than unconstrained self-modification.

## Example usage

### Run from the command line

```bash
python -m self_curation_ai.cli \
  --input data/sample/toy_dataset.jsonl \
  --output-dir outputs/demo \
  --rounds 2 \
  --keep-fraction 0.8
```

### Run via the helper script

```bash
python scripts/run_pipeline.py
```

## Configuration

An example YAML config is provided in `configs/example.yaml`. You can use it as a starting point for your own experiments.

## Testing

```bash
make test
```

## Code quality

```bash
make format
make lint
```

## Notes and limitations

- The heuristic scorer is intentionally simple.
- The training loop is designed for small experiments, not production-scale LLM pretraining.
- Self-filtering can bias the dataset if used carelessly, so keep a held-out validation set and inspect what gets removed.
- For large-scale use, add diversity constraints, audit logs, and external evaluation metrics.

## Extending the repo

Common next steps:

- add a real transformer scorer
- add embedding-based duplicate detection
- add active learning or uncertainty sampling
- add diversity-preserving selection
- add experiment tracking with MLflow or Weights & Biases
- add dataset versioning with DVC

## License

This project is licensed under the MIT License.

See the [LICENSE](LICENSE) file for details.
