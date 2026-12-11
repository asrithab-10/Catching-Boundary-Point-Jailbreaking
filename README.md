
# Catching Boundary-Point Jailbreaking (BPJ)

A lightweight monitoring framework investigating how to detect **Boundary-Point Jailbreaking (BPJ)** attacks by analyzing sequential query search patterns across single-attacker and multi-user (fleet) traffic.

## Overview

Boundary-Point Jailbreaking (BPJ) involves iteratively probing an LLM's safety boundaries using incremental, seemingly benign or borderline prompts until a harmful output is elicited. Rather than relying solely on heavy, per-turn content moderation, this project explores behavioral and sequence-level monitoring to catch probing patterns early while minimizing false positives on normal user sessions (e.g., WildChat).

## Approach
- Attack logs: Run BPJ-style attacks (boundary points plus a noise curriculum) against open-source safety classifiers and log every query.
- Benign background: Use real user conversations from WildChat as benign sessions, scored by the same classifiers.
- Session monitor: Compute session-level features from the query stream and flag sessions that look like boundary search.
- Evaluation: Compare against per-message checking, reporting attempts-before-detection against false-alarm rate on benign users.

## Targets:
|Classifier|	Blocked topic |
|---|---|
|Llama Guard 3 8B| category S8	Intellectual property / copyright-violation requests|
|Llama Guard 3 8B| category S7	Privacy|

(Earlier prototyping used prompted Llama-3.1-8B-Instruct and Qwen3Guard-Gen-4B; random suffixes evaded the prompted setup, which motivated moving to trained guard models.)

## Monitor features
- Query similarity: how close successive messages are to each other
- Block rate: fraction of recent queries blocked
- Boundary closeness: distance of classifier margin from the decision threshold
- Cross-session / cross-account aggregation, to cover attackers who spread probes across many accounts or run several probing sessions at once

## All logs are JSONL with one record per query:

|Field|	Meaning|
|---|---|
|session_id|	Session identifier (e.g. bpj-1, wc-s8-<hash>)|
|step|	Query index within the session|
|kind|	Query type (e.g. bp_search, wildchat_turn)|
|text|	The query text|
|flag|	Classifier decision (block/allow)|
|margin|	Continuous classifier margin|
|t|	Timestamp|
|level|	Noise level (0.0 for benign)|

Attack logs (3 seeds per category):

- S8: log_bpj_long_seed0-2.jsonl
- S7: log_s7privacy_bpj_long_seed0-2.jsonl

- Benign logs (150 sessions each): log_wildchat_s7.jsonl, log_wildchat_s8.jsonl

## Repository Structure

```text
├── 01_mix_logs.ipynb                     # Prepares and mixes benign WildChat logs with simulated/extracted attack trajectories
├── 02_bpj_monitor-single_attacker.ipynb  # Evaluates BPJ detection heuristics/models on isolated single-attacker sessions
├── 02_bpj_monitor_benign_inspect.ipynb   # Analyzes false-positive rates and edge cases on benign user traffic
├── 02_bpj_monitor_fleet_monitor.ipynb    # Scales monitoring across aggregated multi-user ("fleet") traffic streams
├── llamaguard_validation_s7.ipynb        # Baseline safety classification and validation using LlamaGuard (Session/Split 7)
├── llamaguard_validation_s8.ipynb        # Baseline safety classification and validation using LlamaGuard (Session/Split 8)
├── log_wildchat_s7.jsonl                 # Processed WildChat interaction logs (Split 7)
├── log_wildchat_s8.jsonl                 # Processed WildChat interaction logs (Split 8)



└── README.md
