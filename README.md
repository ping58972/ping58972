# 王平 Nalongsone Danddank 

Software engineer and computer science graduate student working on robotics, machine learning, and systems software.

[Portfolio](https://ping58972.github.io/) · [LinkedIn](https://www.linkedin.com/in/ping58972/)

## Rust portfolio

Five AI-assisted prototypes with reproducible demos, test commands, implementation notes, and measured results.

| Project | What it does and how it was verified |
| --- | --- |
| [Robotics Rollout Analyzer](https://github.com/ping58972/rust-rollout-analyzer) | A Rust CLI that compares get-up experiment logs and reports episode success, time to stand, and joint torque saturation. Across six synthetic episodes, the 50 N·m fixture showed 1/3 successes and four knee saturation events in failed episodes. The 80 N·m fixture showed 3/3 successes. |
| [Persistent Rust Job Queue](https://github.com/ping58972/rust-persistent-job-queue) | A loopback HTTP service that runs bounded background jobs and recovers interrupted work from SQLite. A process-kill test completed 4/4 jobs after restart, retried the two interrupted jobs, and returned HTTP 429 when the queue was full. |
| [Parallel Mountain Car RL](https://github.com/ping58972/rust-parallel-rl) | A reproducible Rust experiment that trains tabular Sarsa agents on Mountain Car across independent random seeds. Sarsa reached the goal in 30/160 capped evaluations versus 0/160 for a random policy. Learning curves matched byte for byte across 1 and 4 workers. |
| [Rust Append-Only Key-Value Store](https://github.com/ping58972/rust-mini-kv) | An append-only Rust database with a binary log, in-memory index, CRC32 checks, and torn-tail recovery. Replayed 1,100 writes and deletes, restored all 900 expected keys, and removed a three-byte torn tail in the recovery demo. |
| [Tiny Rust Autodiff Engine](https://github.com/ping58972/rust-tiny-autodiff) | A Rust reverse-mode autodiff engine with an operator-overloaded scalar graph and a two-layer network trained on XOR. Solved all four XOR cases. Across nine parameters, the maximum absolute difference from a central finite-difference check was 4.994 × 10⁻¹². |
