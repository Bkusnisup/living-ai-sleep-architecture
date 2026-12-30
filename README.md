# Living AI Architecture: Dual Memory & Sleep Consolidation

![Living AI Architecture](living_ai_architecture_en.svg)

[Vector source (SVG)](living_ai_architecture_en.svg)

A practical blueprint for personal AI assistants that actually *adapt in their weights* over time instead of just reading notes out of RAG — while staying reversible, migratable, and immune to fast self-collapse.

The core ingredients already exist in the literature (Complementary Learning Systems, sleep-time consolidation, replay buffers, teacher-curated distillation). The goal here is to lay out the **clean engineering split** that makes it viable for personal and local setups:

## 1. Two Fully Decoupled Models
Not a LoRA adapter bolted onto the teacher — two separate models:
- **Student (active weights `vN`):** a standalone personal model (local, home server, or private cloud). It doesn't need to outsmart frontier models; its job is to internalize the user's habits, tone, and boundaries directly in weights.
- **Teacher ("hippocampus"):** a separate, stronger frozen frontier model. It never shares weights with the student, so you can swap or upgrade it anytime without breaking compatibility.

## 2. Day Loop (Awake, Frozen Weights)
- During active use, student weights stay frozen.
- All raw dialogue, corrections, and implicit "hit / miss" reactions accumulate in the fast context buffer (RAM). Cheap, instant, and reversible.

## 3. Night Loop (Sleep Consolidation on a Background Copy)
- Triggered when the context fills up, on an idle night schedule, or manually.
- The teacher filters out noise, typos, and student hallucinations, structuring what matters into two streams: **facts/decisions** and **`style -> reaction` pairs**.
- Curated episodes are appended to a **model-agnostic Clean Experience Archive** (the real long-term asset, indexed by date/ID).
- The student fine-tunes offline on the new batch mixed with older anchor episodes (**replay**) to prevent catastrophic forgetting and collapse.
- On wake, `vN` swaps cleanly to `vN+1` and the context buffer clears.

## 4. Checkpoints, Privacy & Migration (Weights Like Git)
- **Full wipe (GDPR):** delete the student weights, archive, and snapshots (`rm -rf`), hand back base `v0` instantly.
- **Partial forget / persona rollback:** restore a checkpoint saved *before* the unwanted episode, prune those IDs from the archive, and replay forward.
- **Student migration:** when the base student model ages out, spin up a newer generation and replay the full clean archive — the persona carries over intact.

## Open Question
The hardest part isn't the fine-tuning loop itself anymore — it's keeping curation sharp enough that rare personal nuances survive filtering without letting subtle teacher blind spots bake into the weights over months.

Feedback, critiques, and links to similar local setups (e.g. nightly Unsloth/LoRA runs over curated JSONL logs with sparse weight snapshots) are welcome in Issues / Discussions.
