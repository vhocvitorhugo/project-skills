# Conteúdo modularizado

    revision = dataset_revision,
    split = "train[:5000]",
)
dataset = standardize_data_formats(dataset)
# Inspect the pinned dataset columns first; this example requires conversations.
if "conversations" not in dataset.column_names:
    raise ValueError("Expected normalized conversations; adapt the pinned dataset schema")
def render_batch(batch):
    return {"text": [tokenizer.apply_chat_template(c, tokenize=False, add_generation_prompt=False)
                     for c in batch["conversations"]]}
dataset = dataset.map(render_batch, batched=True)
split = dataset.train_test_split(test_size=0.05, seed=3407)

trainer = SFTTrainer(
    model = model,
    processing_class = tokenizer,
    train_dataset = split["train"],
    eval_dataset = split["test"],
    args = SFTConfig(
        per_device_train_batch_size = 2,
        gradient_accumulation_steps = 8,
        num_train_epochs = 1,
        learning_rate = 2e-4,
        optim = "adamw_8bit",
        output_dir = "outputs",
        dataset_text_field = "text",
        max_length = 2048,
        eval_strategy = "steps",
        eval_steps = 50,
        report_to = "none",
    ),
)
trainer = train_on_responses_only(
    trainer,
    instruction_part = "<|im_start|>user\n",
    response_part = "<|im_start|>assistant\n",
)
trainer.train()

model.save_pretrained_gguf("qwen3-tuned", tokenizer, quantization_method = "q4_k_m")
```

### Example 2: GRPO with vLLM-backed generation

GRPO samples several completions per prompt at every step, so generation dominates step time.
Load with `fast_inference=True` to route sampling through vLLM in the same process.

```python
import unsloth
import os
import re
from unsloth import FastLanguageModel
from trl import GRPOTrainer, GRPOConfig

def reviewed_revision(variable):
    revision = os.environ.get(variable, "")
    if re.fullmatch(r"[0-9a-fA-F]{40}", revision) is None:
        raise RuntimeError(f"{variable} must be a reviewed full 40-character Hub commit SHA")
    return revision.lower()

model_revision = reviewed_revision("UNSLOTH_MODEL_REVISION")
model, tokenizer = FastLanguageModel.from_pretrained(
    model_name = "unsloth/Qwen3-4B",
    revision = model_revision,
    max_seq_length = 1024,
    load_in_4bit = True,
    fast_inference = True,       # vLLM sampling backend
    max_lora_rank = 32,          # must be >= the r used below
    gpu_memory_utilization = 0.6,
)
model = FastLanguageModel.get_peft_model(model, r = 32, lora_alpha = 32)

# Define an approved dataset with a prompt column before this illustrative trainer.
# Reward length is a plumbing demonstration, not a useful task objective.
def reward_length(completions, **kwargs):
    texts = [c if isinstance(c, str) else "".join(m.get("content", "") for m in c)
             for c in completions]
    return [min(len(text) / 200.0, 1.0) for text in texts]

trainer = GRPOTrainer(
    model = model,
    processing_class = tokenizer,
    reward_funcs = [reward_length],
    train_dataset = dataset,
    args = GRPOConfig(
        per_device_train_batch_size = 1,
        gradient_accumulation_steps = 8,
        num_generations = 8,
        use_vllm = True,
        vllm_mode = "colocate",
        report_to = "none",
        max_prompt_length = 256,
        max_completion_length = 512,
        learning_rate = 5e-6,
        output_dir = "grpo-outputs",
    ),
)
trainer.train()
```

`gpu_memory_utilization` splits VRAM between vLLM's KV cache and training. Raise it if
generation is the bottleneck, lower it if training OOMs. `max_lora_rank` is fixed at load time
and must be at least the `r` passed later, or adapter loading fails.

GRPO learning rates sit roughly two orders of magnitude below SFT. Reward functions receive
`completions` plus any dataset columns as keyword arguments, and return one float per completion.

Examples use current TRL `processing_class`/SFTConfig conventions; pin a mutually compatible Unsloth, TRL, Transformers, PEFT, PyTorch/CUDA environment and verify signatures before use. In the step-by-step fragments, `dataset` and then `trainer` must already exist; apply response-only masking after constructing the trainer and before training. In Example 1, inspect one tokenized batch: labels must mask user/system text and retain at least one assistant token; truncation and Qwen thinking delimiters can change that result. Keep a separate held-out test set beyond the training/evaluation split, and test exported inference with the same chat template and EOS rules. The GRPO fragment is not standalone: provide a prompt dataset and a verified task reward before launching; length alone encourages reward hacking.

## Best Practices

- ✅ Set `random_state` so a promising run can be reproduced.
- ✅ Log peak VRAM on the first run and reuse it to size later jobs on the same hardware.
- ✅ Evaluate the exported artifact, not just the adapter — quantization shifts behaviour.
- ❌ Don't change `max_seq_length` between training and export; the GGUF inherits it.
- ❌ Don't tune hyperparameters before the loss mask has been verified once.

## Limitations

- The VRAM figures above are planning heuristics, not benchmarks. Confirm on target hardware.
- Architecture support changes between releases. Check upstream before assuming a model works.
- Unsloth's speed and memory claims are the project's own published figures, measured on their
  own benchmarks; they are not independently verified here.
- This skill does not replace environment-specific validation, testing, or expert review.
- Stop and ask for clarification if the GPU, model, dataset format or export target is unknown —
  every step above depends on those four.

## Security & Safety Notes

- Training commands are long-running and hold the GPU exclusively. Confirm before launching on
  a shared or remote machine.
- `push_to_hub_gguf` and `push_to_hub_merged` publish weights to a public Hub repo by default.
  Confirm intent and pass `private=True` when the model is not meant to be public.
- Read Hugging Face tokens from the environment (`HF_TOKEN`), never inline in a script. A
  leaked token exposes whatever scope was granted; prefer a fine-grained token restricted to the intended repository.
- Fine-tuning reproduces the training data's content and biases in the weights. Confirm the
  dataset is licensed for training and free of secrets before starting.
- Pin every Hub model and dataset to a reviewed full commit SHA, obtain approval before changing
  either revision, and record both values with the training artifact. Prefer the verified local
  cache for repeat runs instead of re-resolving network defaults.
- GGUF export builds llama.cpp from source on first use, compiling third-party code and
  requiring network access. Before the first export, identify and review the exact llama.cpp
  revision that will be built; do not permit an unattended moving-revision fetch. Prefer a
  user-approved, full-commit-pinned local toolchain and cache.
- Check the license of the exact core package, optional components, base model and dataset before redistribution; the source_repo attribution is not a license audit of every component.

## Common Pitfalls

- **Problem:** Trained model ignores stop tokens or echoes the prompt format.
  **Solution:** Wrong chat template, or `train_on_responses_only` was never applied. Verify the
  mask on a decoded batch before blaming hyperparameters.

- **Problem:** CUDA OOM partway through the first epoch rather than at step 0.
  **Solution:** A long sample exceeded the activation budget. Lower `max_seq_length` or filter
  outliers — peak memory tracks the longest sequence, not the mean.

- **Problem:** Training runs, but at ordinary unaccelerated speed.
  **Solution:** `transformers` or `trl` was imported before `unsloth`, so the patches never
  applied. Move `import unsloth` to the top of the file.

- **Problem:** `save_pretrained_gguf` appears to hang on first call.
  **Solution:** It is building llama.cpp. Ensure a compiler and network access are available, or
  export `merged_16bit` and convert separately.

- **Problem:** GRPO fails with a LoRA rank mismatch.
  **Solution:** `max_lora_rank` at `from_pretrained` is below the `r` given to `get_peft_model`.
  Raise it to match.

- **Problem:** Loss collapses to near zero within a few hundred steps.
  **Solution:** Overfitting a small dataset, or the loss mask is leaking the answer into the
  prompt. Check dataset size against epoch count, then re-verify masking.

## Related Skills

- `@trl-training` - Use for the TRL CLI, multi-GPU runs, or architectures Unsloth lacks.
- `@hugging-face-model-trainer` - Use for managed training on Hugging Face Jobs instead of local hardware.
- `@local-llm-expert` - Use to serve the exported GGUF via Ollama, llama.cpp or vLLM.

## Additional Resources

- [Unsloth documentation](https://unsloth.ai/docs)
- [Reinforcement learning guide (GRPO, DPO)](https://unsloth.ai/docs/get-started/reinforcement-learning-rl-guide)
- [Saving to GGUF](https://unsloth.ai/docs/basics/inference-and-deployment/saving-to-gguf)
- [unslothai/unsloth on GitHub](https://github.com/unslothai/unsloth)
