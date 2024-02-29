Welcome to the direct-preference-optimization wiki!
```
Loading HH dataset (test split) from Huggingface...
wandb: Waiting for W&B process to finish... (failed 1). Press Control-C to abort syncing.
wandb: 🚀 View run anthropic_dpo_pythia28 at: https://wandb.ai/jonathancolacocarr/direct-preference-optimization/runs/cavugbub
wandb: Synced 5 W&B file(s), 0 media file(s), 2 artifact file(s) and 0 other file(s)
wandb: Find logs at: .cache/jonathan.colaco-carr/wandb/run-20240229_102759-cavugbub/logs
Error executing job with overrides: ['model=pythia28', 'datasets=[hh]', 'loss=sft', 'exp_name=anthropic_dpo_pythia28', 'gradient_accumulation_steps=2', 'batch_size=64', 'eval_batch_size=32', 'trainer=FSDPTrainer', 'sample_during_eval=false', 'model.fsdp_policy_mp=bfloat16']
Traceback (most recent call last):
  File "train.py", line 111, in main
    mp.spawn(worker_main, nprocs=world_size, args=(world_size, config, policy, reference_model), join=True)
  File "/home/mila/j/jonathan.colaco-carr/courses/c597/direct-preference-optimization/venv/lib/python3.8/site-packages/torch/multiprocessing/spawn.py", line 239, in spawn
    return start_processes(fn, args, nprocs, join, daemon, start_method='spawn')
  File "/home/mila/j/jonathan.colaco-carr/courses/c597/direct-preference-optimization/venv/lib/python3.8/site-packages/torch/multiprocessing/spawn.py", line 197, in start_processes
    while not context.join():
  File "/home/mila/j/jonathan.colaco-carr/courses/c597/direct-preference-optimization/venv/lib/python3.8/site-packages/torch/multiprocessing/spawn.py", line 160, in join
    raise ProcessRaisedException(msg, error_index, failed_process.pid)
torch.multiprocessing.spawn.ProcessRaisedException: 

-- Process 0 terminated with the following error:
Traceback (most recent call last):
  File "/home/mila/j/jonathan.colaco-carr/courses/c597/direct-preference-optimization/venv/lib/python3.8/site-packages/torch/multiprocessing/spawn.py", line 69, in _wrap
    fn(i, *args)
  File "/home/mila/j/jonathan.colaco-carr/courses/c597/direct-preference-optimization/train.py", line 42, in worker_main
    trainer = TrainerClass(policy, config, config.seed, config.local_run_dir, reference_model=reference_model, rank=rank, world_size=world_size)
  File "/home/mila/j/jonathan.colaco-carr/courses/c597/direct-preference-optimization/trainers.py", line 438, in __init__
    super().__init__(policy, config, seed, run_dir, reference_model, rank, world_size)
  File "/home/mila/j/jonathan.colaco-carr/courses/c597/direct-preference-optimization/trainers.py", line 179, in __init__
    self.eval_batches = list(self.eval_iterator)
  File "/home/mila/j/jonathan.colaco-carr/courses/c597/direct-preference-optimization/preference_datasets.py", line 320, in get_batch_iterator
    for prompt, data in get_dataset(name, split, silent=silent, cache_dir=cache_dir).items():
  File "/home/mila/j/jonathan.colaco-carr/courses/c597/direct-preference-optimization/preference_datasets.py", line 168, in get_dataset
    data = get_hh(split, silent=silent, cache_dir=cache_dir
```