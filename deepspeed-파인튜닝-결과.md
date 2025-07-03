## 🎯 학습 조건 (`TrainingArguments`)

Hugging Face `transformers` 라이브러리의 `TrainingArguments`를 기반으로 설정된 파인튜닝 조건

| 항목 | 값 | 설명 |
|------|----|------|
| `output_dir` | `./solar10_7B` | 모델 출력 디렉토리 경로 |
| `per_device_train_batch_size` | `1` | 각 GPU 디바이스별 배치 크기 |
| `gradient_accumulation_steps` | `16` | 그래디언트를 누적하여 실제 배치 크기를 늘림 (1 × 16 = 16) |
| `num_train_epochs` | `2` | 전체 학습 반복 횟수 |
| `learning_rate` | `3e-4` | 초기 학습률 |
| `bf16` | `True` | bfloat16 정밀도 사용 (AMP 활용) |
| `logging_steps` | `50` | 학습 중 로그를 출력하는 주기 |
| `save_steps` | `500` | 체크포인트 저장 주기 (스텝 기준) |
| `save_total_limit` | `3` | 최대 저장할 체크포인트 개수 (이후는 순환 삭제) |
| `report_to` | `"wandb"` | 학습 로그를 Weights & Biases에 기록 |
| `run_name` | `"solar10_7B"` | W&B 대시보드에서 보여질 실험 이름 |
| `logging_dir` | `"./logs"` | TensorBoard 로그 디렉토리 경로 |
| `remove_unused_columns` | `False` | 사용하지 않는 데이터셋 컬럼 제거 여부 |
| `deepspeed` | `"ds_config.json"` | DeepSpeed 설정 파일 경로 |
| `do_eval` | `True` | 평가(validation) 수행 여부 |

---

## 🧪 학습 구성 요약

- **기반 모델**: `upstage/SOLAR-10.7B-Instruct-v1.0`
- **양자화 방식**: 4bit (`bnb_4bit`, `nf4`, `torch.float16`)
- **PEFT**: LoRA 기반 파인튜닝 적용
  - `r=16`, `alpha=8`, `dropout=0.05`
  - 타겟 모듈: `["q_proj", "v_proj"]`
- **Tokenizer 특수 토큰 추가**:
  - `<|user|>`, `<|assistant|>`

---

## 🚀 최종 결과

- 학습 완료 후 모델은 `./solar10_7B` 디렉토리에 저장됨
- Hugging Face Hub로 업로드 가능 (`push_to_hub()` 사용)
- 학습 과정 및 성능 지표는 **W&B 대시보드**에서 시각적으로 확인 가능
- DeepSpeed Stage 2 설정을 활용해 대규모 모델 학습을 안정적으로 수행

---

✅ 이 설정은 **대규모 언어모델(10B 이상)**을 제한된 GPU 메모리에서 효율적으로 파인튜닝하고자 할 때 적합합니다.

