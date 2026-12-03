---
id: kb-20261130-train-infer-feature-parity
kind: permanent
status: evergreen
created: 2026-11-30
updated: 2026-11-30
aliases: [학습과 추론은 같은 특징 코드를 쓴다]
tags: [audio, training, deployment]
evidence:
  - pet-detect의 train.py는 특징을 Python으로 다시 구현하지 않고, 로봇과 같은 Rust 바이너리 pet-features로 뽑는다.
---

# 학습과 추론은 같은 특징 추출 코드를 써야 한다

## Sources
- [[01-welcome/_graph/20-workbench/literature/pet-detect-pipeline]]

## MOC
- [[01-welcome/_graph/index]]

## Claim
- 학습할 때와 로봇에서 추론할 때 특징(log-mel 등)을 같은 코드로 계산해야 한다. 증강도 특징이 아니라 파형 단계에서 하고, 그 결과를 같은 코드에 다시 넣는다.

## Why It Matters
Python(librosa 등)과 Rust로 log-mel을 따로 구현하면 필터뱅크, 창 함수, 로그 바닥값이 조금씩 달라진다. PC에서는 정확도가 높은데 로봇에서만 성능이 떨어지는 원인을 찾기가 매우 어렵다.

## Evidence
- `pet-detect/src/bin/features.rs`: "the Python training script extracts features THROUGH this binary".

## Connected Notes
- [[01-welcome/_graph/40-execution/runbooks/sound-model-training]]
