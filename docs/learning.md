# Learning engine

Store approved experiences, not every raw prompt. Inference alone does not update model weights. Distinguish memory, retrieval, workflow feedback, supervised fine-tuning, preference learning and continued pretraining.

Pipeline: consented task -> inference -> verification -> curated dataset -> held-out evaluation -> training candidate -> registry -> approved deployment -> rollback.

Record task ID, input/output references, model and revision, prompt version, evidence, corrected output, reviewer authority, data classification, license, timestamps and retention. Deduplicate; split train/validation/test by source/time/entity to reduce leakage. Never train on unverified generated outputs as ground truth. Keep changing facts in database/RAG, stable skills in training examples. Protect secrets and personal records; minimize collection, encrypt storage, enforce deletion and access control. No real data in public Git.

For small-model pilot use MLX-LM quantized LoRA on Apple Silicon, batch 1, short context, small layer count, measure memory and accuracy. Validate supported model and training CLI first. PyTorch/PEFT/TRL optional on compatible GPU; Pascal training support limited. Save base revision, adapter, dataset hash, hyperparameters and evaluation. Adapters are not portable across arbitrary base versions. Serve a fused or adapter-aware artifact only after compatibility testing.

Frontier-assisted review is optional. Verify provider terms before using generated outputs for training or distillation; favor human-verified owned data and properly licensed open models. Do not export confidential data without authorization.

Benchmark schema validity, field-level accuracy, hallucination, abstention, latency, cost per accepted job, regression and human review effort. Compare baseline RAG versus fine-tuned candidate; do not auto-promote. Use reproducible test fixtures and canary deployment.
