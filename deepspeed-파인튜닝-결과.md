## 🎯 학습 조건 (`TrainingArguments`)
이 설정은 **대규모 언어모델(10B 이상)**을 제한된 GPU 메모리에서 효율적으로 파인튜닝하고자 할 때 적합합니다.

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

✅ **W&B에서 확인 가능한 항목**

| 항목             | 설명                                                                 |
|------------------|----------------------------------------------------------------------|
| `accuracy`       | `accuracy_metric` 으로 계산한 정답률                                |
| `bertscore_f1`   | `bertscore_metric` 에서 계산된 F1 (정확도 + 일관성 측정)             |
| `rougeL`         | 요약 품질 평가에 자주 쓰이는 `ROUGE-L` 지표                         |
| `length_ratio`   | 생성된 답변의 길이와 정답의 길이 비율 (너무 짧거나 긴 응답 여부 파악 가능) |
| `loss`           | 학습 손실 값 (`Trainer` 자동 로깅)                                  |
| `eval_loss`      | 검증 손실 값 (500스텝마다)                                          |
| `learning_rate`  | 현재 스텝 기준 학습률                                                |
| `train/val steps`| 진행 스텝 수 및 예측                                                 |
| `GPU 사용량`     | W&B Agent + `wandb.init()` 가 켜져 있다면 GPU 메모리, 사용률 등도 기록 가능 (선택) |


## 📊 학습 로그 요약 (Epoch별 Loss, Grad Norm, Learning Rate)

### 📝 설명
- **Loss**: 학습 손실 값이며, 점진적으로 감소 → 모델이 학습 중 수렴 중임을 의미
- **Grad Norm**: 그래디언트의 노름 값으로, 폭발하거나 소실되지 않고 안정적임
- **Learning Rate**: 학습률이 점차 줄어드는 schedule 사용 (예: linear decay)
- **Epoch**: 총 1.22 에폭까지 진행된 학습 단계
![image](https://github.com/user-attachments/assets/de2483b4-2741-4766-9560-65d1a4a3f189)

| Epoch | Loss   | Grad Norm | Learning Rate       |
|-------|--------|-----------|----------------------|
| 0.12  | 1.2702 | 0.6935    | 0.0002820731707317073 |
| 0.24  | 1.0165 | 0.7369    | 0.0002637804878048780 |
| 0.37  | 0.9816 | 0.6830    | 0.0002454878048780487 |
| 0.49  | 0.9576 | 0.5906    | 0.0002271951219512195 |
| 0.61  | 0.9169 | 0.6022    | 0.0002089024390243902 |
| 0.73  | 0.9225 | 0.6346    | 0.0001906097560975609 |
| 0.85  | 0.9071 | 0.5530    | 0.0001723170731707317 |
| 0.98  | 0.8918 | 0.6173    | 0.0001540243902439024 |
| 1.10  | 0.8603 | 0.6036    | 0.0001357317073170732 |
| 1.22  | 0.8424 | 0.5984    | 0.0001174390243902439 |


