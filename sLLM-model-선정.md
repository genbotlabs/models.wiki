clova 1.5B 사용한 이유
1. https://clova.ai/tech-blog/ai-%EC%83%9D%ED%83%9C%EA%B3%84%EC%97%90-%EC%94%A8%EC%95%97%EC%9D%84-%EB%BF%8C%EB%A6%AC%EB%8B%A4-%EC%83%81%EC%97%85%EC%9A%A9-%EC%98%A4%ED%94%88%EC%86%8C%EC%8A%A4-ai-hyperclova-x-seed

상업적 클로바
2. https://contents.premium.naver.com/slownews/report/contents/250428181640209ed

양자화 선정
![image](https://github.com/user-attachments/assets/213293c5-512a-4297-92df-19db08eb8869)
8bit로 로드할 경우 hugging face 공식 peft에서 학습 불가

### 8bit 파인튜닝 시 생기는 문제
ValueError: Trying to train model with 8bit layers which do not support gradient updates
-> 8bit 구조가 학습에 적합하지 않아서 생기는 오류가 나옴## ❓ 8bit 양자화 vs 4bit 양자화 정리

| 질문 | 답변 |
|------|------|
| **8bit 써도 돼?** | ❌ 학습은 권장하지 않음 (inference 용도에 적합) |
| **8bit 학습하면 느려져?** | 약간 느리지만, 더 중요한 건 학습 자체가 안 되는 경우 많음 |
| **그럼 뭘 써야 해?** | ✅ `4bit` + `LoRA` or `DoRA` (→ `QLoRA`, `QDoRA` 등) |

> 💡 `8bit`는 `inference` 용도로는 괜찮지만, `gradient update`가 불가능한 구조이므로 대부분의 경우 **학습에 적합하지 않음**.
> 💡 **Gradient Update**: 모델이 오답을 기준으로 파라미터를 수정하여 더 정답에 가까워지도록 정습하는 과정**.
> 따라서 파인튜닝 시에는 반드시 `4bit` 양자화 + `LoRA` / `DoRA` 구조를 사용하는 것이 권장됩니다.
