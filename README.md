---
license: apache-2.0
base_model: Qwen/Qwen3-14B
pipeline_tag: text-generation
library_name: transformers
model_type: qwen3
tags:
  - qwen3
  - text-generation
  - chat
  - awq
  - korean
---

# Qwen3-14B Korean Polite-Tone (LoRA + AWQ)

한국어 존댓말 톤과 안전한 응답 스타일에 맞춰 미세 조정한 Qwen3-14B 파생 모델입니다. 소량 ORPO 데이터로 톤만 조절하고, AWQ W4A16으로 추론 비용을 줄인 것이 특징입니다.

emotlink 프로젝트 용 로컬 모델로 사용하기 위해 튜닝했습니다.

- **Base model**: `Qwen/Qwen3-14B`
- **Task**: Korean chat / assistant (polite style)
- **Method**: LoRA SFT + AWQ (W4A16)
- **Artifacts**: merged full model, AWQ-compressed model

---

## Model Description

- **문제 정의**
  - 범용 LLM(Qwen3-14B)은 한국어에서도 강력하지만, 기업 서비스에 바로 쓰기에는
    - 존댓말 일관성 부족
    - 응답 톤의 편차(너무 친근하거나, 과도하게 직설적)
    - 안전/보수적인 응답 스타일 부족
    가 문제였습니다.

- **목표**
  - **기존 Qwen3-14B의 지식·추론 능력을 유지**하면서,
  - **320개 수준의 소량 데이터로 한국어 존댓말 톤과 안전한 응답 스타일만 미세 조정**하는 "톤 전용 SFT"를 설계합니다.
  - 운영 환경에서의 비용을 고려해, 최종적으로 **AWQ W4A16 양자화로 추론 비용을 줄이되 톤 변화와 응답 품질은 유지**하는 것을 목표로 합니다.

---

<img width="512" height="351" alt="image" src="https://github.com/user-attachments/assets/a1c88374-6fab-49bc-b213-4b03fc599fd1" />

>> 쓰러가보기 : https://emotlink.com


## Model Download

- https://huggingface.co/aniris/Qwen3-14b-tunetunning_AWQ/edit/main/README.md
