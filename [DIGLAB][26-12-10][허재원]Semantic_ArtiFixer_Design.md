# Reality View — ArtiFixer 에 semantic map 추가: 설계와 학습 계획

## 1. 개요

| 항목 |  |
|---|---|
| 목표 | 1단계: Tesla FSD v14 수준으로 주변 물체가 확실히 인식되어 보이는 화면. 2단계: Reality View 수준 화질 |
| 이번 작업 | 1단계용. ArtiFixer 보정 화면에서 주변 차·사람이 빠지지 않도록 reference 이미지의 semantic map 을 같이 입력 |
| 현재 문제 | 공개 ArtiFixer 보정 후 사람 누락률 42\~84 %, 차 누락률 25\~48 % (2절) |
| 학습 | 공개 ArtiFixer S1(1.3B) fine-tuning. 예: RTX PRO 6000 27\~40 h·$35\~53, H100 17\~21 h·$50\~62 (5절) |
| S1 | ArtiFixer 3단계 학습 중 1단계 모델. 실시간 아님 → 이번 학습은 효과 확인용, 실시간용은 2·3단계 추가 학습 필요 (4절) |
| 결정 필요 | 7절 |

---

## 2. 목표와 현재 문제

Reality View 흐름: 카메라 6대 사진 → STORM 3D 지도 → 차 밖 시점 렌더 → ArtiFixer 보정(reference 이미지 12장 참고)

| 단계 | 목표 | 상태 |
|---|---|---|
| 1 | 주변 차·사람이 빠짐없이 제 위치에 보임 (Tesla FSD v14 수준 인식) | 이번 작업 |
| 2 | Reality View 수준의 사실적인 화질 | 1단계 이후 |

공개 ArtiFixer 실시간용 모델(S3, 4절 표)을 그대로 돌려 측정(26-12-10). 누락률 = 보여야 하는 물체 중 화면에서 찾을 수 없는 비율

| 클립 | 시점 | 사람 누락률 (렌더 → 보정 후) | 차 누락률 (렌더 → 보정 후) |
|---|---|---|---|
| 55ed3f9f 낮 | 앞 카메라 위치 | 40 → 42 % | 43 → 25 % |
| | 차 뒤 | 66 → 66 % | 60 → 39 % |
| e39fe4a3 밤 | 앞 카메라 위치 | 50 → 84 % | 21 → 42 % |
| | 차 뒤 | 82 → 76 % | 44 → 48 % |

```보여야 하는 물체 = 3D box + LiDAR 로 판정(높이 40 px 이상, 40 m 안). 찾을 수 없음 = SegFormer 가 물체 화소를 15 % 미만으로 찾음. 실제 사진에서의 오검출 0~5 %```

- 렌더 단계 누락 원인: 움직이는 차·사람이 3D 지도에 없음
- 보정 후: 낮에는 차를 일부 복원하고 사람은 복원 못 함. 밤에는 사람·차를 더 지움
- reference 이미지(실제 카메라 사진)에는 이 차·사람이 찍혀 있음. 하지만 어디가 차·사람인지 알려 주는 입력이 없음 → semantic map 으로 알려 줌
- 앞 카메라 위치는 실제 사진이 있어 정답으로 학습 가능. 여기서도 같은 누락이 나오므로 학습으로 개선 가능

---

## 3. 설계

![](images_jw/rv_sem_design.png)

```ArtiFixer 논문 Fig. 3 기준. 분홍 = 추가, 흐린 부분 = 변경 없음```

| 항목 | 선택 | 이유 |
|---|---|---|
| 입력 위치 | reference 이미지 쪽 | 렌더 쪽 semantic map 은 3D 지도로 만들어서 빠진 물체가 똑같이 빠짐. reference 이미지는 실제 사진이라 물체가 있음 |
| 결합 방식 | patch_embedding 직후 reference token 에 더함 | S1 가중치를 그대로 로드 가능. 추가 연산은 reference 이미지가 바뀔 때 1번 |
| adapter | Wan-Fun SimpleAdapter + zero-init Linear, 48.8M | zero-init 이라 학습 시작 시 출력이 S1 과 동일(ControlNet §3.1) |
| 채널 | 10 = class 9 one-hot + instance 경계 1 | class: Cityscapes 19종을 9개로 묶음(InfiniCube 부록 B.1 방식). 경계: 붙어 있는 차를 구분 |
| 변경 없음 | camera ray, opacity 입력 | — |

선행 연구

| 연구 | 넣는 것 | 우리와 차이 |
|---|---|---|
| InfiniCube, Cosmos-Transfer1 | 생성할 화면의 semantic map (3D 지도에서 렌더) | 3D 지도에서 빠진 물체는 semantic map 에도 없음 |
| GSFixer (3DGS 렌더 보정) | reference 이미지의 DINOv2·VGGT feature. semantic map 아님 | class 라벨 없음. DINOv2 feature 를 빼면 PSNR 16.72 → 16.48 dB (표 4) |
| 우리 | reference 이미지의 semantic map | — |

- DINOv2 feature: 사진을 작은 patch 로 나눠 patch 마다 숫자 벡터로 바꾼 것. 라벨 없이 대량의 사진으로 학습한 이미지 모델(Meta)의 출력. 비슷하게 생긴 물체는 비슷한 벡터가 되지만 '차'·'사람' 같은 class 이름은 없음
- VGGT feature: 여러 장의 사진에서 카메라 위치·깊이·3D 점을 추정하는 모델(Meta·Oxford)의 중간 출력. 3D 형상 정보
- reference 이미지의 semantic map 을 넣은 연구는 찾지 못함 → 직접 선례 없음, 효과는 학습으로 확인

### segmentation 모델

조건: 차량 칩에서 ArtiFixer 와 함께 실행. 필요 처리량 최대 초당 약 4장

| 용도 | 선택 | 파라미터 | 성능 | 제외한 후보 |
|---|---|---|---|---|
| class | SegFormer-B0 | 3.8M | Cityscapes mIoU 76.2 % | SegFormer-B5: mIoU 82.4 %, 84.7M(22배) |
| instance | RTMDet-Ins-tiny | 5.6M | COCO mask AP 35.4 | YOLO26-N-Seg(AGPL), RF-DETR-Seg-N(33.6M), Mask2Former(비상업 가중치) |

- 한계 1: 밤 성능 미검증. 밤 클립에서 하늘 일부를 vegetation 으로 분류
- 한계 2: SegFormer 가중치와 Cityscapes 는 비상업 라이선스 → 제품화 시 교체 필요

---

## 4. 학습 계획

| 항목 | 내용 |
|---|---|
| 시작 가중치 | 공개 ArtiFixer S1 (1.3B) |
| 학습 범위 | transformer 전체 + adapter. AdamW, lr 1e-5 (논문 §5.1 과 같음) |
| 데이터 | PhysicalAI-AV train split 400 클립 × 구간 2개. 구간 = 81 frame, 1152×432 |
| 입력 | 앞 카메라 위치 렌더. 차 밖 시점 렌더와 같은 번짐·구멍을 넣음 |
| 정답 | 실제 앞 카메라 사진 |
| batch × step | 8 × 750 = 6,000 sample |
| validation | 학습에 안 쓴 16 장면, 125 step 마다 |
| 평가 | 2절 장면 8개(낮·밤 × 앞·뒤·옆·위), S1 과 비교 |
| 메모리 | 추정 45\~55 GB → GPU 메모리 80 GB 이상 필요 |

- 참고: 논문 S1 은 batch 128 × 15,000 step(H100 128장), GSFixer 는 batch 8 × 10,000 step

ArtiFixer 학습 순서 (HF model card, 논문 §5.1)

| 학습 단계 | 출발 모델 | 하는 일 | 결과 (공개 가중치) | 차량 실시간 |
|---|---|---|---|---|
| 1 | Wan2.1-1.3B (일반 영상 생성 모델) | 렌더 artifact 보정 학습. 영상 구간 전체를 한 번에 봄(bidirectional), 15,000 iteration | S1 = teacher, 50 step (artifixer-s1-1.3b) | 불가 |
| 2 | S1 | 앞 프레임만 보고 이어서 생성하도록 변경(causal, diffusion forcing), 5,000 iteration | S2 (공개 안 됨) | — |
| 3 | S2, teacher S1 | S1 결과를 4 step 으로 내도록 학습(DMD distillation), 2,000 iteration | S3, 4 step (artifixer-1.3b) | 목표 |

- S1·S3 모두 1.3B. distillation 은 모델 크기가 아니라 생성 step 수를 줄임(50 → 4). 같은 장면 실측 S1 285 s, S3 59 s
- 지금까지 본 ArtiFixer 결과(26-11-30 \~ 26-12-10)는 모두 S3
- 이번 학습: S1 에 semantic map 을 넣어 효과만 확인
- 효과가 있으면 2·3단계를 다시 학습해 실시간용 모델 생성 (논문 §5.1: 2단계 5,000 + 3단계 2,000 iteration). 별도 비용
- 2절 기준 수치는 S3 로 측정. 학습 결과는 같은 1단계 모델인 S1 과 비교

---

## 5. GPU 별 예상 시간·비용

vast.ai 26-12-11 조회 최저가, GPU 1장

| GPU | 메모리 | $/h | 매물 수 | 속도 (H100 = 1) | 예상 시간 | 예상 비용 |
|---|---|---|---|---|---|---|
| B200 | 179 GB | 7.50 | 3 | 1.5\~2.0 | 9\~14 h | $68\~107 |
| H100 SXM | 80 GB | 3.00 | 5 | 1 | 17\~21 h | $50\~62 |
| H200 NVL | 140 GB | 3.47 | 10 | 0.85\~1.0 | 17\~24 h | $57\~83 |
| RTX PRO 6000 | 96 GB | 1.33 | 18 | 0.5\~0.6 | 27\~40 h | $35\~53 |
| A100 | 80 GB | 1.07 | 8 | 0.35\~0.4 | 39\~56 h | $42\~60 |

```예상 시간 = 설치 1.5 h + GPU 작업 ÷ 속도. GPU 작업 = 데이터 생성 3~5 h + 학습 10~12 h + validation 1 h + 평가 1 h (H100 기준 15~19 h). 속도는 bf16 연산 사양으로 잡은 추정```

- 제외: H200·H100 NVL·H100 PCIe 는 H100 SXM 보다 비싸거나 느림. L40S($0.76)·RTX 6000 Ada($0.53)는 메모리 48 GB 로 부족
- 가격은 매일 바뀜: H100 SXM 최저가 26-12-10 $2.40 → 26-12-11 $3.00
- 시작 직후 실제 속도를 재서 예상 시간을 다시 계산. 정한 상한을 넘으면 학습 전에 중단

---

## 6. 검토 후 변경 제안

| 제안 | 이유 | 추가 시간 |
|---|---|---|
| step 750 → 1,500 (batch 8 → 4) | ControlNet Fig. 4: zero-init 조건은 학습 중 어느 순간 갑자기 반영되기 시작하고, 보통 10,000 step 안(예: 6,133 step). 750 step 은 반영 전에 끝날 수 있음 | 없음 (sample 수 같음) |
| semantic map 만 10 % 확률로 빼고 학습 | 같은 모델에서 semantic map 있음/없음 비교가 가능해짐 → semantic map 효과를 따로 확인. InstructPix2Pix §3.2.1 방식 | 평가 약 25분 (H100 기준) |
| 클립 400 → 667 | 장면당 반복 횟수 7.9 → 4.7회 | 데이터 생성 약 1.3 h (H100 기준) |

- 코드는 준비됨. 승인 시 설정값만 변경

---

## 7. 결정 필요

| 번호 | 항목 | 추천 |
|---|---|---|
| 1 | 학습 진행 | 진행 |
| 2 | GPU | RTX PRO 6000 (비용 최저, 매물 18개). 결과가 빨리 필요하면 H100 SXM |
| 3 | step 1,500 (batch 4) | 변경 |
| 4 | semantic map 10 % 빼고 학습 | 적용 |
| 5 | 클립 667 | 적용 |

성공 기준(제안): S1 대비

| 지표 | 기준 |
|---|---|
| 사람·차 누락률 (앞 카메라 위치) | 10 %p 이상 감소 |
| 사람·차 누락률 (차 뒤·옆·위) | 감소 |
| 없는 사람·차 생성 | 증가 없음 |
| PSNR (앞 카메라 위치) | 하락 없음 |
| semantic map 을 뺀 같은 모델 대비 | 누락률이 더 낮아야 semantic map 효과로 판단 |
