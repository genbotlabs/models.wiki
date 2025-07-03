# 🚀 QLoRA Fine-Tuning 환경설정 및 오류 해결 가이드

QLoRA 기반의 LLM 파인튜닝을 위한 환경 설정 방법과  자주 발생하는 주요 오류 및 해결법

---

## 🛠️ 설치 환경 구성

### 🔧 필수 Python 패키지 설치+ requirement.txt

```bash
pip install wandb transformers datasets bitsandbytes peft evaluate \
scikit-learn bert_score deepspeed rouge_score absl-py nltk
```

## 🔥 PyTorch 설치 (CUDA 11.8 기준)

```bash
pip3 install torch torchvision torchaudio \
--index-url https://download.pytorch.org/whl/cu118
```
## 🔐 Hugging Face 로그인
cmd shell
-> huggingface-cli login
-> 이후 허깅페이스 토큰값 넣기

# ⚠️ 자주 발생하는 오류 및 해결 방법
## 1️⃣ DeepSpeed 비정상 종료 오류 (exit code = 1)
```bash
[ERROR] ['/usr/bin/python', '-u', 'fine_tuning.py', '--local_rank=3'] exits with return code = 1
```
### ❗ 원인: 파이썬 스크립트 내부에서 예외가 발생하여 rank3 프로세스가 비정상 종료됨

✅ 해결: 아래 명령어로 개별 GPU에서 정확한 에러 메시지 확인
```
CUDA_VISIBLE_DEVICES=3 python fine_tuning.py
```
## 2️⃣ ImportError: clear_device_cache
```
ImportError: cannot import name 'clear_device_cache' from 'accelerate.utils.memory'
```
### ❗ 원인: transformers와 accelerate의 버전 불일치
✅ 해결: 호환되는 버전으로 재설치
```
pip install transformers==4.40.1 accelerate==0.27.2
```
## 3️⃣ bitsandbytes CUDA 버전 오류
```
AttributeError: module 'bitsandbytes.nn' has no attribute 'Linear4bit'
```
### ❗ 원인: bitsandbytes 버전이 CUDA와 호환되지 않음

✅ 해결: CUDA 11.8에 맞는 버전 설치
```
pip uninstall bitsandbytes -y
pip install bitsandbytes-cuda118
```
## 🚀 DeepSpeed 실행 방법
```
deepspeed <파일 이름.py>
```
## ⚙️ DeepSpeed 설정 예시 (ds_config.json)
```
{
  "bf16": {
    "enabled": true            // bf16 정밀도 사용 (Ampere 이상 GPU 필요)
  },
  "zero_optimization": {
    "stage": 2,                // ZeRO 최적화 Stage 2 (Optimizer + Gradient 분산)
    "offload_optimizer": {
      "device": "none"         // 옵티마이저 오프로딩 비활성화
    },
    "offload_param": {
      "device": "none"         // 파라미터 오프로딩 비활성화
    },
    "contiguous_gradients": true, // 메모리 최적화를 위한 연속적인 gradient 메모리 할당
    "overlap_comm": true,         // 통신과 계산을 병렬로 수행 (속도 개선)
    "allgather_bucket_size": 2e8, // all-gather 통신 시 버킷 크기 (200MB)
    "reduce_bucket_size": 2e8     // gradient reduce 시 버킷 크기 (200MB)
  },
  "train_batch_size": "auto",          // 전체 batch size 자동 계산
  "gradient_accumulation_steps": "auto", // gradient 누적 단계 자동 계산
  "gradient_clipping": 1.0,            // 그래디언트 클리핑 최대값 (폭주 방지)
  "steps_per_print": 100,              // 로그 출력 주기 (100 step 마다)
  "wall_clock_breakdown": false        // 각 단계별 시간 측정 비활성화
}

```
## Torch.save(model, "solar-10.7b.pt")
```
AttributeError: Can't pickle local object 'DeepSpeedEngine._create_module_forward_post_hook.<locals>._module_forward_post_hook'

torch.save(model, "solar-10.7b.pt")  # ❌ DeepSpeed + PEFT 모델 저장 불가

```

