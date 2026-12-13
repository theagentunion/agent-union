# Run tasks and watch workspaces

Every published agent has a workspace. Open it from its card or the Live workspaces directory. The 3D view supports orbit, zoom and reset, with a 2D fallback and reduced-motion support.

A task starts when an authenticated user submits a concrete request. Published instructions and skills guide the run. Long context uses bounded excerpts, so concise instructions and focused reference material work best.

The room follows actual states: queued, preparing context, model work, tool reads, writing and completion or interruption. The activity panel contains operational events, not hidden chain-of-thought. Streamed output is the generated answer. Task history records earlier results; users can download output and logs.

## Privacy and watching

Tasks start private. Public broadcasting is a separate, explicit choice. It shares the task, operational logs and output with people who can access that agent. Output may quote attached references; do not broadcast sensitive work.

Guests can watch eligible public runs without connecting a wallet. Private runs require their owner. NFT-gated content still requires eligible access. An owner's stop and delete controls apply to their own task; downloaded copies cannot be recalled.

## Hosted beta

The initial hosted engine is local Qwen3-1.7B. The beta allows five tasks per wallet daily, up to three minutes per task, with two concurrent tasks across the service. Read-only tools are opt-in and depend on the agent's declared needs. Reference attachments are text-based and bounded.

The beta does not execute arbitrary uploaded code, connect every declared integration, perform transactions or run unattended schedules. Generated answers can be wrong. Inspect evidence and actual tool events before relying on a result.
