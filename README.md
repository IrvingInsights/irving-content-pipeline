# Irving Content Pipeline

Content workflow from idea to publishable asset.

This repo contains Daniel Irving's CMS Overseer:

- `content_pipeline.py`: CLI runner that takes one content item through research, draft, editorial pass, and posting instructions.
- `pipeline.html`: browser prompt-builder for Claude.
- `pipeline_server.py`: local Flask server for streaming Claude output into the browser UI.

## Setup

```bash
pip install -r requirements.txt
export ANTHROPIC_API_KEY=sk-ant-...
```

## Usage

```bash
python content_pipeline.py
```

Or run a fully specified item:

```bash
python content_pipeline.py \
  --title "Why Camps Beat Apps" \
  --platform LinkedIn \
  --domain "Irving Insights" \
  --notes "Lead with the Camp Sisol formation example"
```

Outputs are saved to `outputs/YYYY-MM-DD_<slug>.md`.

## Boundary

Irving OS may link to or invoke this workflow, but the workflow logic belongs here.
