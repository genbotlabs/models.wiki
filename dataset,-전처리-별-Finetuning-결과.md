# 1. No Preprocess
## 전처리
- None

## dataset
portion of [AI-Hub 저음질 전화망 음성인식 데이터](https://www.aihub.or.kr/aihubdata/data/view.do?pageIndex=1&currMenu=115&topMenu=100&srchOptnCnd=OPTNCND001&searchKeyword=%EC%A0%80%EC%9D%8C%EC%A7%88&srchDetailCnd=DETAILCND001&srchOrder=ORDER001&srchPagePer=20&aihubDataSe=data&dataSetSn=571)
- 총 데이터쌍 : 15,211쌍
- train/valid : 8:2

## 성능평가
- CER : 36.9%

![image](https://github.com/user-attachments/assets/43ef155a-ed97-41fb-9e15-6295c452cb07)

# 2. 06/24
## 전처리
### `.txt` 파일 전체 전처리
- 병기표현 (표현1)/(표현2) 중 택1
- 화자태그 (n/, o/, b/ 등) 제거

### parameter 수정
- train_batch_size = 4 (기존 : 64(cause : OOM))
- valid_batch_size = 4 (기존 : 32(cause : OOM))

- gradient_accumulation_steps = 16 (기존 : 1)
- fp16=True (기존 : bf16=True)

## dataset
- No preprocess 데이터셋 그대로 사용
- train/valid/test : 6:2:2

## 성능평가
- CER : 17.4%

![image](https://github.com/user-attachments/assets/d6d202e5-69f9-41d3-aeb7-4cb5168a548b)


# 3. 06/25
## 전처리
### parameter 수정
- train_batch_size = 8
- valid_batch_size = 8

- gradient_accumulation_steps = 8
- epoch : 7 (기존 : 3)

## dataset
- None

## 성능평가
- CER : 17.8%

![image](https://github.com/user-attachments/assets/5042cf5a-1983-4be4-83e8-aa25642ef772)


# 4. 06/26
## 전처리
- None (0625 결과와 비교 위해)

## dataset
- `.txt` 파일 내 음성 미인식 표현인 (()) 제거 (724개, 약 0.05%)
- 수정된 데이터셋 개수 : 14,487쌍

## 성능평가
- CER : 16%

![image](https://github.com/user-attachments/assets/34825325-f5ae-49aa-9f42-8b735f4ab1b9)
