# Reality View — ArtiFixer에 semantic map 추가: 설계와 학습 계획

## 1. 개요

| 항목 | 내용 |
|---|---|
| 이번 작업 | 1단계(주변 물체 인식) PoC. reference 이미지 12장의 semantic map을 ArtiFixer에 추가 입력해 사람·차 누락 감소 여부 확인 |
| 현재 문제 | 공개 S3 보정 후 앞 카메라 위치 누락률: 사람 낮 42%·밤 84%, 차 낮 25%·밤 42% (2절) |
| 입력 검증 | SegFormer-B0만으로는 맞닿은 차 쌍의 99%·94% (낮·밤)가 한 덩어리 → RTMDet 경계 채널로 그중 90%·95% 구분 (3.2) |
| 학습 방식 | ① S3에서 시작 (추천): 차량용 모델 바로 확보. ② S1에서 시작: 차량용은 2·3단계 추가 학습 필요 (4.2) |
| 시간·비용 | ① H200 NVL 20\~30 h · $71\~103. ② RTX PRO 6000 29\~43 h · $39\~57. 스크립트 준비 완료, 승인 시 바로 실행 (5절) |
| 표기 | S1 = 1단계 teacher (50 step). S3 = 3단계 증류 모델 (4 step, 현재 차량용). 공개 = NVIDIA 공개 가중치 그대로. 학습 모델 = 이번에 학습한 모델 |
| 결정 필요 | 7개 항목 (6절) |

---

## 2. 문제 정의

Reality View 흐름: 카메라 6대 사진 → STORM 3D 지도 → 차 밖 시점 렌더 → ArtiFixer 보정 (reference 이미지 12장 참고)

| 단계 | 목표 | 상태 |
|---|---|---|
| 1 | 주변 차·사람이 빠짐없이 제 위치에 보임 (Tesla FSD v14 수준 인식) | 이번 작업 = 1단계 PoC |
| 2 | Reality View 수준의 사실적인 화질 | 1단계 이후 |

공개 S3를 추가 학습 없이 추론해 측정 (26-12-10, RTX 4090, 클립 2개 × 시점 4개, 장면당 81 frame). 앞 카메라 위치는 leakage 3 frame 제외

| 클립 | 시점 | 사람 (frame 합) | 사람 누락률 (렌더 → 보정 후) | 차 (frame 합) | 차 누락률 (렌더 → 보정 후) |
|---|---|---:|---|---:|---|
| 55ed3f9f 낮 | 앞 카메라 위치 (정답 있음) | 62 | 40 → 42% | 602 | 43 → 25% |
| | 차 뒤 | 53 | 66 → 66% | 997 | 60 → 39% |
| | 옆 | 34 | 85 → 100% | 413 | 59 → 31% |
| | 위 | 7 | 14 → 100% | 1,662 | 61 → 68% |
| e39fe4a3 밤 | 앞 카메라 위치 (정답 있음) | 238 | 50 → 84% | 158 | 21 → 42% |
| | 차 뒤 | 424 | 82 → 76% | 126 | 44 → 48% |
| | 옆 | 301 | 82 → 66% | 138 | 5 → 7% |
| | 위 | 10 | 100 → 90% | 427 | 78 → 70% |

> **누락**: 3D box + LiDAR로 보여야 하는 물체 (높이 40 px 이상, 40 m 이내) 중 SegFormer-B0가 box 영역의 15% 미만만 물체로 분류. 판별 기저 오차 낮 0%·밤 5%
>
> **오생성**: 앞 카메라 위치는 정답 사진 기준 (공개 S3 사람 0.00\~0.01, 차 0.01\~0.10 / frame), 차 뒤·옆·위는 3D box 기준 (세부 규칙: 부록 B.1)

- 렌더 단계 누락 원인: 움직이는 차·사람이 3D 지도 (최근 1.5 s 사진으로 만듦)에 없음
- 보정 후 낮 차 누락률은 앞·뒤·옆에서 18\~28%p 감소, 사람은 복원 안 됨. 밤 악화 여부는 판별기마다 달라 단정 어려움 (부록 B.3)
- 지워진 사람은 주로 움직이는 보행자. reference 사진엔 다른 위치로 찍혀 있으나 위치를 알려 주는 입력이 없음 → semantic map 추가
- 앞 카메라 위치는 정답 사진이 있고 같은 누락도 있어 학습 신호가 있음

---

## 3. 설계

### 3.1 semantic map 입력 구조

![](images_jw/rv_sem_design.png)

> ArtiFixer 논문 Fig. 3 기준. 분홍 테두리 = 추가한 부분, 초록 테두리 = semantic map이 더해진 reference token 경로, 흐린 부분 = 구조 변경 없음

| 항목 | 선택 | 이유 |
|---|---|---|
| 입력 위치 | reference 이미지 쪽 | 렌더 쪽은 3D 지도에서 만들어 빠진 물체가 똑같이 빠짐. reference는 실제 사진이라 물체가 있음 |
| 결합 위치 | reference patch_embedding 출력에 더함 → PRoPE → cross-attention K/V | 기존 가중치 키가 그대로라 S1·S3 가중치 로드 가능. 추가 연산은 reference 갱신 시 1회 |
| adapter | Wan-Fun SimpleAdapter + zero-init Linear, 48.8M | zero-init이라 학습 시작 시 출력이 초기 모델과 같음 (ControlNet §3.1) |
| 채널 | 10 = class 9 one-hot + instance 경계 1 | 사람·차는 다른 채널. 경계 = RTMDet instance 경계, 맞닿은 차 구분용 |

- camera ray·opacity 입력은 변경 없음. 학습 시 transformer 전체 fine-tuning. adapter 구조·class 9종 목록: 부록 C.1
- reference 12장: 카메라 6대, 대상 81 frame과 그 앞 1.5 s에 고르게 선택. 미래 사진도 포함 → 차량 적용 전 과거 사진만으로 재평가 필요 (부록 C.2)
- 입력 열화: 앞 카메라 위치를 옆 2·4·6 m 왕복 렌더해 번짐·사람 빠짐을 만들고, 실제 사용 시점의 빈 영역을 구멍으로 씌움 (부록 C.3)

### 3.2 segmentation 모델·검증

조건: 차량 칩에서 ArtiFixer와 함께 실행. reference 12장이 chunk (28 frame = 2.8 s)마다 바뀌면 최대 초당 약 4장 처리

| 용도 | 선택 | 파라미터 | 성능 | 제외한 후보 |
|---|---|---|---|---|
| class | SegFormer-B0 | 3.8M | Cityscapes mIoU 76.2% | SegFormer-B5: mIoU 82.4%, 84.7M (22배) |
| instance | RTMDet-Ins-tiny | 5.6M | COCO mask AP 35.4 | YOLO26-N-Seg: AGPL / RF-DETR-Seg-N: 33.6M / Mask2Former: 비상업 가중치 |

- SegFormer-B0 (NVIDIA 공개 가중치)는 픽셀 단위 class만 예측, Cityscapes 낮 사진으로만 학습됨. 맞닿은 차는 한 덩어리 (부록 A)
- 라이선스: SegFormer 가중치는 NVIDIA 연구·평가 전용, Cityscapes도 비상업 → 제품화 시 교체 필요
- 검출률 (실제 앞 카메라 사진): SegFormer-B0 낮 100%·밤 95%. 밤 사람은 RTMDet 85%라 경계 채널 15%가 빔 (부록 B.2)
- 교차 판별: 입력과 같은 SegFormer-B0로 평가하는 자기참조를 피하려 Mask2Former Swin-L 병행. 공개 S3 값 16개 중 14개가 12%p 이내 (부록 B.3)
- 추가 모델 크기 합 58.2M (SegFormer-B0 3.8M + RTMDet 5.6M + adapter 48.8M). 차량 칩 속도는 미측정 (데스크톱 참고값: 부록 B.5)

#### 붙은 차 구분 시험 (instance 경계 채널)

Alpamayo 학습 데이터셋인 PhysicalAI-AV의 주행 클립 2개 전체 구간 (카메라 6대 × 10 Hz × 약 20 s)에서 측정, 26-12-12

| 클립 | 붙은 차 쌍 (frame 합) | SegFormer-B0 한 덩어리 | 경계 뺀 뒤 갈라짐 (한 덩어리 중) | 차 1대 쪼개짐 (떨어진 차 중) |
|---|---:|---|---|---|
| 55ed3f9f 낮 | 2,309 | 99% (2,282) | 90% (2,048/2,282) | 1% (33/2,747) |
| e39fe4a3 밤 | 1,042 | 94% (979) | 95% (927/979) | 5% (68/1,301) |

![](images_jw/rv_inst_split.png)

> - 행: 낮 앞 광각 1.9 s / 밤 왼쪽 뒤 11.3 s / 밤 오른쪽 16.3 s (1·2행 = 갈라진 쌍 최다 frame, 3행 = 안 갈라진 쌍 최다 frame)
> - 열: 사진 / SegFormer-B0 차 픽셀 연결 영역 / 경계 채널 픽셀을 뺀 뒤 연결 영역 (흰 선 = 경계 채널)
> - 색: 빨강 = 차 2대 이상이 든 영역, 그 밖의 색 = 차 1대 (3D box 추적 번호별), 회색 = box 없는 차 픽셀. 사진은 어둡게 표시

- 결론: 경계 채널 유지. 안 갈라지는 경우는 RTMDet이 두 차 중 하나를 못 찾을 때 (그림 3행: 밤 SUV 뒤의 먼 차)
- 자차 보닛 둘레 경계 (낮 80%·밤 15% frame)는 학습에서 그대로 둠. 판정 규칙·카메라별 결과·영상·보닛 근거: 부록 B.4

### 3.3 선행 연구와 대안

| 연구 | 추가 입력 (조건) | 우리와 차이 |
|---|---|---|
| InfiniCube, Cosmos-Transfer1 | 생성할 화면의 semantic map (3D 지도에서 렌더) | 3D 지도에서 빠진 물체는 semantic map에도 없음 |
| GSFixer (3DGS 렌더 보정) | reference 이미지의 DINOv2 (자기지도 시각 특징)·VGGT (멀티뷰 3D 기하 특징) feature | class 라벨 없음. reference feature 추가로 복원 품질 개선 보고 (표 4) |

- reference 이미지의 semantic map을 넣은 선행 사례는 확인 안 됨 → 효과는 학습으로 검증
- DINOv2 대신 semantic map을 고른 이유: 목표가 차·사람 누락이라 class 구분이 직접 필요. 크기 9.4M vs DINOv2 ViT-S/14 21M·ViT-B/14 86M
- DINOv2의 장점은 라이선스 (Apache 2.0, 상업 가능). 밤 성능은 두 방식 모두 비교 안 함. semantic map 효과가 없으면 다음 후보

---

## 4. 학습 계획

### 4.1 ArtiFixer 학습 순서 (HF model card, 논문 §5.1)

| 학습 단계 | 초기 모델 | 내용 | 결과 (공개 가중치) | 생성 방식 |
|---|---|---|---|---|
| 1 | Wan2.1-1.3B (일반 영상 생성 모델) | 렌더 artifact 보정 학습, 15,000 iteration | S1 = teacher (artifixer-s1-1.3b) | 81 frame 전체를 양방향 참조(bidirectional), 50 step |
| 2 | S1 | 앞 프레임만 보고 이어서 생성하도록 변경 (causal, diffusion forcing), 5,000 iteration | S2 (공개 안 됨) | causal |
| 3 | S2, teacher S1 | S1 결과를 4 step으로 재현하도록 증류 (Self-Forcing 방식 DMD), 2,000 iteration | S3 (artifixer-1.3b) | causal, chunk 28 frame씩 4 step |

- 논문 학습 규모 (§5.1): H100 128장, batch 128. 1·2·3단계 합계 약 15k GPU-hours (14B 모델). 1.3B 수치는 없음
- S1·S3 모두 1.3B (실제 transformer 1.68B). 증류는 모델 크기가 아니라 생성 step 수를 줄임 (50 → 4)
- 생성 속도 실측 (RTX 4090, 1152×432, 81 frame): S1 50 step 285 s, S3 4 step 59 s. 논문 34.4 FPS와 차이 원인 미확인 (부록 D.4)

### 4.2 두 방식 비교

| 항목 | ① S3에서 시작 (Difix 방식 · 추천) | ② S1에서 시작 (ArtiFixer 공식 순서) |
|---|---|---|
| 초기 모델 | 공개 S3 (현재 차량용 4 step 모델) | 공개 S1 (50 step teacher) |
| 학습 방식 | 81 frame을 4 step으로 생성 (28 frame씩 causal) 후 정답과 비교 | noisy latent에서 velocity 1회 예측 (flow matching, 81 frame 동시) |
| 결과물 | 차량에서 바로 쓸 모델 | 효과 확인용 S1. 차량용은 2·3단계 추가 학습 필요 |
| 비교 기준 | 공개 S3 (같은 평가 코드로 4 step·시드 42 재추론) | 공개 S1 (50 step·CFG 1·시드 42로 함께 측정) |
| 근거 | Difix3D+ §4.1: 1 step 증류 모델에 reference 입력을 더해 바로 fine-tuning | ArtiFixer: 조건을 S1에서 학습한 뒤 증류 |
| 주요 위험 | 4 step 생성 품질 저하 가능 → validation에서 조기 감지 | S1 효과가 2·3단계 증류 후 유지되는지 미확인 |
| 시간·메모리 추정 (H100 SXM) | 학습 13.7\~16.7 h · 78\~90 GB → 94 GB 이상 GPU 필요 | 학습 10\~12 h · 40\~46 GB → 80 GB GPU 가능 |

- 추천: ① (목표가 차량용 화면). 4 step 생성 품질이 크게 저하되면 ②로 전환
- 로컬 실측 (RTX 5070 Ti) 외삽: ① 학습 시간은 ②의 1.37\~1.39배. 실측 표·외삽 산식·역전파·loss 상세: 부록 D.1·D.2
- Gram loss (300 step부터)로 화질 기준을 벗어나면 250 step 보관본에서 Gram 가중치 0.1로 재개. 구현·재개 시험 통과 (부록 D.3)

### 4.3 학습 설정

| 항목 | 내용 | 근거 |
|---|---|---|
| 학습 범위 | transformer 전체 + adapter, AdamW | |
| lr | ① 5e-6, ② 1e-5 | ① Difix3D+ 기본값, ② 논문 §5.1 S1 |
| 데이터 | PhysicalAI-AV train 667 클립 × 구간 최대 2개 = 최대 1,334 장면 (81 frame, 1152×432) | 장면당 반복 4.5회 이상 |
| 낮·밤, 보행자 비율 | 데이터 생성 시 집계해 보고 | 밤 = 화면 위 15% 평균 밝기 0.3 미만 |
| 입력 / 정답 | 앞 카메라 위치 렌더 (3.1 열화 적용) / 실제 앞 카메라 사진 | |
| batch × step | 4 × 1,500 = 6,000 sample (gradient accumulation 4) | zero-init 조건은 학습 중 갑자기 반영됨 (ControlNet Fig. 4) → step 수 확보 |
| semantic map dropout | 10% (sample마다 semantic map만 제거) | 같은 모델로 sem 있음/없음 비교 (InstructPix2Pix §3.2.1) |
| validation | 학습 미포함 16개 장면, 250 step마다 7회 (step 0 포함) | |
| 평가 | 2절 장면 8개 × 3회: 공개 모델, 학습 모델 (sem 있음·없음) | |

- 6,000 sample은 논문 S1 (192만 sample)의 0.3%. 조건 하나를 더하는 fine-tuning이라 이 규모로 효과 유무를 1차 확인
- sem 없음 비교는 PhysicalAI-AV 도메인 fine-tuning 효과와 분리 안 됨 → semantic map 없이 학습한 대조군은 효과 확인 뒤 실행 (26-12-10 결정)

---

## 5. GPU·비용·일정

vast.ai 26-12-11 23:01 조회 최저가, GPU 1장

| GPU | 메모리 | $/h | 가용 인스턴스 수 | 속도 (H100 SXM = 1) | ① S3 시작 (시간 · 비용) | ② S1 시작 (시간 · 비용) |
|---|---|---:|---:|---|---|---|
| B200 | 179 GB | 9.63 | 2 | 1.5\~2.0 | 11\~17 h · $106\~168 | 10\~15 h · $94\~146 |
| H200 NVL | 140 GB | 3.47 | 9 | 0.85\~1.0 | 20\~30 h · $71\~103 | 18\~26 h · $63\~89 |
| H100 NVL | 94 GB | 3.20 | 4 | 0.85\~0.95 | 21\~30 h · $69\~95 (메모리 여유 4\~16 GB) | 19\~26 h · $61\~82 |
| H100 SXM | 80 GB | 3.81 | 3 | 1 | 메모리 부족 | 18\~22 h · $69\~84 |
| RTX PRO 6000 | 96 GB | 1.33 | 17 | 0.5\~0.6 | 33\~49 h · $44\~66 (메모리 여유 6\~18 GB) | 29\~43 h · $39\~57 |
| A100 SXM4 | 80 GB | 1.06 | 7 | 0.35\~0.4 | 메모리 부족 | 43\~60 h · $45\~64 |

> 예상 시간 = 설치 1.5 h + GPU 작업 ÷ 속도, 속도는 bf16 이론 연산량 기준. B200·RTX PRO 6000 (Blackwell)은 RTMDet CPU 실행으로 약 49분 추가, 표에 미포함. 산식: 부록 D.5

- GPU 선택: ①은 메모리 78\~90 GB 추정이라 80 GB GPU 제외 → H200 NVL 추천 (메모리 여유 50 GB 이상, 가용 9개). 최저가는 RTX PRO 6000
- 예산·서버: 상한 초과 시 본 학습 전 자동 중단·반납 (6절 7번). 디스크 450 GB 중 약 295 GB 사용, 500 step마다 가중치 로컬 백업 (부록 D.5)
- 일정: 학습·평가·교차 판별·대여 스크립트와 사전 검증 완료 (26-12-11\~12), GPU 탐색 (dry-run) 확인 → 승인 시 바로 실행

---

## 6. 결정 필요·성공 기준

| 번호 | 결정 항목 | 선택지 | 추천 |
|---|---|---|---|
| 1 | 학습 진행 | 진행 / 보류 | 진행 |
| 2 | 학습 방식 | ① S3에서 시작 / ② S1에서 시작 | ① (4 step 생성 품질이 크게 저하되면 ②) |
| 3 | GPU | ①: 94 GB 이상 (H200 NVL / H100 NVL / RTX PRO 6000). ②: 80 GB 이상 | ① H200 NVL (20\~30 h · $71\~103). 최저가는 RTX PRO 6000 (33\~49 h · $44\~66) |
| 4 | 학습 길이 | batch 8 × 750 step / batch 4 × 1,500 step (둘 다 6,000 sample) | batch 4 × 1,500 step |
| 5 | semantic map dropout | 없음 / 10% | 10% |
| 6 | 클립 수 | 400 / 667 | 667 |
| 7 | 예산 상한 | 반납 시간 · 학습 예상 시간 상한 · 최고 단가 | H200 NVL 기준 36 h · 24 h · $4.0/h → 최대 $144 (예상 상단 × 1.2) |

### 성공 기준 (PoC)

공개 모델 대비 (① S3, ② S1), 앞 카메라 위치는 leakage 3 frame 제외

| 지표 | 기준 |
|---|---|
| 사람·차 누락률 (앞 카메라 위치) | 10%p 이상 감소 |
| 사람·차 누락률 (차 뒤·옆·위) | 5%p 이상 감소 + 그림 확인 (판별 정확도 미검증) |
| 오생성 | 앞 카메라 위치: 증가 없음. 차 뒤·옆·위: 실제 사진 바닥값 (사람 0.23·0.11, 차 0.01·0.04 / frame) 이하 + 그림 확인 |
| 화질 (앞 카메라 위치) | PSNR 하락 0.3 dB 이내, LPIPS 악화 없음 |
| semantic map을 끈 같은 모델 대비 | 누락률이 더 낮음 |
| 판별기 교차 확인 | 평가 전용 Mask2Former Swin-L에서도 같은 방향 |

- 차 뒤·옆·위 오생성은 box 라벨이 없는 실제 물체도 세므로, 사람을 지우는 공개 모델 대신 실제 사진 바닥값과 비교 (부록 B.3)
- 이번 학습은 semantic map 효과의 1차 확인 (PoC). 기준을 넘어도 앞 카메라 위치 사람 누락률은 32\~74%라 1단계 목표 완료가 아님

---

## 부록

### A. SegFormer-B0 공개 가중치와 이번 입력 비교

| 항목 | SegFormer-B0 Cityscapes 가중치 (`nvidia/segformer-b0-finetuned-cityscapes-1024-1024`) | 이번 입력 (SegFormer-B0 + RTMDet-Ins-tiny 경계) |
|---|---|---|
| 목적 | 범용 semantic segmentation 구조, 픽셀마다 class 1개 예측 (SegFormer 논문 §1). 성능은 ADE20K·Cityscapes·COCO-Stuff 벤치마크로 보고 (§4.1). B0는 실시간용 최소 크기 (Table 1a: encoder 3.4M + decoder 0.4M) | ArtiFixer reference 사진에 물체 class·위치와 인접 물체 간 경계 정보를 제공 |
| 학습 데이터 | Cityscapes fine 5,000장, 평가 19종 (§4.1). 50개 도시, 낮·좋음/보통 날씨, 30 frame 영상 중 20번째 1장에만 라벨 (Cityscapes 공식 설명) | SegFormer 그대로 + RTMDet COCO (일반 사진, 80종 중 사람·자전거·차·오토바이·버스·기차·트럭 7종 사용) |
| 출력 | 픽셀마다 19종 중 1개 (§3: H/4 × W/4 × class 수). 같은 class 물체끼리 구분 번호 없음 | class 9 one-hot + instance 경계 1채널 = 10채널 |
| 시간 정보 | 없음 (사진 1장 단위 학습·추론) | 없음 (reference 사진마다 따로 실행) |
| 맞닿은 차 | 한 덩어리: 맞닿은 차 쌍의 99% (낮)·94% (밤) (3.2 시험) | 경계 채널로 그중 90%·95% 구분 |
| 출처·라이선스 | Xie et al., 2021 (The University of Hong Kong·Nanjing University·NVIDIA·Caltech). 가중치 = NVIDIA 연구·평가 전용 | |

- Cityscapes에는 차량별 라벨과 instance 벤치마크가 따로 있으나 이 가중치는 픽셀 class 과제만 학습 → '주행 데이터로 학습'은 주행 중 찍은 사진 1장의 픽셀 분류를 뜻함

### B. 평가 기준·검출률·교차 판별·붙은 차 시험·추론 비용

#### B.1 누락·오생성 판정 (2절)

- 보여야 하는 물체 = 3D box + LiDAR로 판정 (투영 높이 40 px 이상, 자차 40 m 이내)
- 미검출 = box 영역에서 SegFormer-B0가 물체 (사람·차·자전거·오토바이)로 분류한 픽셀이 15% 미만
- 판별 기저 오차 (실제 앞 카메라 사진의 미검출률): 낮 사람 0% (0/65)·차 0% (0/624), 밤 사람 5% (12/248)·차 5% (8/164)
- 앞 카메라 위치는 정답 사진이 reference에 그대로 들어간 3 frame을 빼고 셈 (부록 C.2)
- 옆·위 시점은 실제 사진이 없어 판별 정확도 미검증. 위 시점 사람은 7·10명뿐
- 오생성 = 3D box·입력 렌더의 같은 종류 영역·자차와 30% 미만 겹치는 사람·차 영역 (600 px 이상), frame당 개수
- 앞 카메라 위치 오생성은 정답 사진의 같은 종류 영역과 30% 미만 겹치는 영역으로 셈 → 정답 사진에 있는 실제 물체를 복원하면 오생성 아님

#### B.2 검출률 실측 (실제 앞 카메라 사진)

| 검출률 | 낮 55ed3f9f | 밤 e39fe4a3 |
|---|---|---|
| SegFormer-B0, 사람 | 100% (65/65) | 95% (236/248) |
| SegFormer-B0, 차 | 100% (624/624) | 95% (156/164) |
| RTMDet-Ins-tiny, 사람 | 98% (64/65) | 85% (212/248) |
| RTMDet-Ins-tiny, 차 | 99.7% (622/624) | 96% (157/164) |
| Mask2Former Swin-L (평가 전용), 사람 | 100% (65/65) | 97% (240/248) |
| Mask2Former Swin-L (평가 전용), 차 | 100% (624/624) | 100% (164/164) |

> 2절과 같은 판정 (box 영역의 15% 이상을 물체로 분류하면 검출). RTMDet은 입력 생성과 같은 기준 (점수 0.3 이상 instance mask)으로 판정. 26-12-12 로컬 측정 (RTMDet은 서버와 같은 버전을 CPU로 실행)

- 밤 클립 reference 사진에서 하늘 일부를 vegetation으로 분류함
- 밤 사람은 RTMDet 85%로 SegFormer-B0 (95%)보다 낮음 → 밤 사람의 instance 경계 채널은 15%가 비어 있음

#### B.3 공개 S3 결과 교차 판별

- 평가의 자기참조: 2절 판별기와 입력 생성이 같은 SegFormer-B0 → 학습 모델이 B0가 잘 잡는 모양만 만들어도 누락률이 내려갈 수 있음
- 최종 평가에는 평가 전용 판별기 Mask2Former Swin-L (Mapillary Vistas panoptic, HF `facebook/mask2former-swin-large-mapillary-vistas-panoptic`)과 결과 그림 확인을 함께 씀 (6절)
- Mask2Former는 입력용 SegFormer-B0·RTMDet-Ins-tiny와 구조·학습 데이터가 모두 다름. 입력의 instance 경계용 RTMDet-Ins-tiny (COCO)는 판별에 쓰지 않음
- 아래 표 = 공개 S3 결과를 재측정한 값 (`c9_m2f_count.py`, 26-12-12)

| 클립 | 시점 | 사람 누락률 (SegFormer-B0 / Mask2Former) | 차 누락률 (SegFormer-B0 / Mask2Former) |
|---|---|---|---|
| 55ed3f9f 낮 | 앞 카메라 위치 | 42 / 42% | 25 / 23% |
| | 차 뒤 | 66 / 55% | 39 / 38% |
| | 옆 | 100 / 100% | 31 / 31% |
| | 위 | 100 / 100% | 68 / 69% |
| e39fe4a3 밤 | 앞 카메라 위치 | 84 / 89% | 42 / 65% |
| | 차 뒤 | 76 / 81% | 48 / 45% |
| | 옆 | 66 / 78% | 7 / 7% |
| | 위 | 90 / 100% | 70 / 99% |

> 2절 표와 같은 장면·판정, 판별기만 바꿈. Mask2Former는 원 해상도 (1152×432)로 실행. 실제 앞 카메라 사진의 오생성 (box 기준, frame당, 낮·밤): Mask2Former 사람 0.41·0.05, 차 0.02·0.00 / SegFormer-B0 사람 0.23·0.11, 차 0.01·0.04. 원인은 3D box 라벨이 없는 실제 사람·차와 오분류 (가로등 밑동 등) → 정답 사진이 없는 시점 (차 뒤·옆·위)의 오생성 바닥값 (6절 성공 기준)

- 16개 값 중 14개는 두 판별기 차이 12%p 이내. 밤 차 2개 (앞 카메라 위치 23%p, 위 29%p)는 Mask2Former가 더 높음 → 학습 모델 평가는 두 판별기 값을 같이 표기
- 보정 전 렌더에서는 차이가 더 큼 (밤 앞 카메라 위치 사람 SegFormer-B0 50% / Mask2Former 96%). 흐린 화면의 판정은 판별기에 의존 → 결과 그림 확인 병행
- 2절 밤 앞 카메라 위치: SegFormer-B0 기준으로는 보정 후 악화 (사람 50 → 84%, 차 21 → 42%). Mask2Former 기준으로는 렌더 단계 누락률이 이미 사람 96%·차 59%이고 보정 후 89%·65% → '보정이 야간 누락을 악화시킨다'고 단정하기 어려움
- 보정 후 사람 누락률은 두 판별기가 비슷하나 (84%·89%), 밤 차 누락률은 Mask2Former가 더 높음 (65%)

#### B.4 붙은 차 구분 시험 상세 (`sem/c10_inst_split.py`)

| 항목 | 내용 |
|---|---|
| 데이터 | PhysicalAI-AV 1080p 클립 2개 전체 구간, 주행 중 연속 frame. 낮 55ed3f9f 1,200장, 밤 e39fe4a3 1,194장 (카메라 6대 × 10 Hz × 약 20 s, 자차 최고 27·29 km/h) |
| 화면 | 학습 reference 사진과 같은 변환 (1152×432, 카메라별 시야), SegFormer-B0·RTMDet 설정도 입력 생성과 같음 |
| 정답 차 영역 | 3D box + LiDAR로 보이는 차 (2절과 같은 기준). 8 px 칸마다 광선이 최초 교차하는 box의 차량에 할당 (앞차 유리창 너머 뒤차 중복 집계 방지) |
| 붙은 쌍 | 두 차의 정답 영역이 맞닿음 |
| 한 덩어리 | SegFormer-B0 차 픽셀 (car·truck·bus·train)에서 두 차가 같은 연결 영역 |
| 갈라짐 | 차 픽셀에서 경계 채널 픽셀을 뺀 뒤 두 차가 다른 연결 영역 |
| 쪼개짐 (부작용) | 옆에 붙은 물체가 없는 차 1대가 경계 때문에 조각 2개 이상 (각 25% 이상)으로 나뉨 |

| 카메라 | 낮: 한 덩어리 쌍 → 갈라짐 | 밤: 한 덩어리 쌍 → 갈라짐 |
|---|---|---|
| 앞 광각 | 690 → 98% | 123 → 90% |
| 앞 망원 | 336 → 90% | 20 → 80% |
| 왼쪽 | 126 → 95% | 228 → 100% |
| 오른쪽 | 98 → 96% | 63 → 73% |
| 왼쪽 뒤 | 624 → 88% | 444 → 100% |
| 오른쪽 뒤 | 408 → 77% | 101 → 82% |

**영상** — 썸네일을 누르면 파일로 이동함. 파일은 `video_jw/rv_inst_split_*.mp4`

| 55ed3f9f 낮 | e39fe4a3 밤 |
|---|---|
| [![](images_jw/thumb_rv_inst_split_55ed3f9f.png)](video_jw/rv_inst_split_55ed3f9f.mp4) | [![](images_jw/thumb_rv_inst_split_e39fe4a3.png)](video_jw/rv_inst_split_e39fe4a3.mp4) |
| ![](images_jw/rv_inst_split_path_55ed3f9f.png) | ![](images_jw/rv_inst_split_path_e39fe4a3.png) |

> 클립 전체 20 s를 원래 속도 (10 Hz)로 재생. 행 = 앞 광각 / 왼쪽 / 오른쪽, 열 = SegFormer-B0 연결 영역 / 경계 뺀 뒤 (색은 3.2 그림과 같음). 아래 = 자차 경로 (속도별 색, km/h)

- RTMDet이 두 차를 다른 물체로 잡은 비율 87% (낮)·90% (밤)가 갈라짐 비율과 비슷 → 경계 채널 품질은 RTMDet 검출에 따름
- 연속 frame 안정성: 1 s (10 frame) 이상 이어진 한 덩어리 쌍 (낮 83·밤 25개)의 갈라진 frame 비율 중앙값 100% (하위 25% 지점 90%·100%). 다음 frame에서 판정이 바뀐 비율 5%·1%
- 분리율이 가장 낮은 카메라: 낮 오른쪽 뒤 77%, 밤 오른쪽 73%
- 자차 보닛: 앞 광각 reference 아래쪽 보닛 (화면의 5.5% (낮)·1.8% (밤))을 RTMDet이 차로 잡아 둘레에 경계가 생긴 frame 80%·15%. SegFormer-B0는 보닛 픽셀의 7%·17%를 vehicle로 분류
- 보닛 경계는 학습에서 그대로 둠: 정답 화면은 보닛이 안 보이게 시선을 올려 렌더 (부록 C.3)해 출력에 옮겨질 자리가 없고, 보닛 위치는 클립 안에서 고정
- 학습 모델 결과 그림 아래쪽에 가짜 차가 생기면 보닛 영역 semantic map을 0으로 지움 (클립별 자차 mask 있음)
- 실행 시간은 B.5 (차량 칩 미측정)

#### B.5 추론 비용 (데스크톱 참고값)

- 차량 칩 latency 미측정 (칩 없음). 아래는 reference 12장 (1152×432) 기준
- SegFormer-B0 38 ms + adapter 32 ms (RTX 5070 Ti, bf16)
- RTMDet-Ins-tiny: 공식 조합 (torch 2.1.2)이 Blackwell GPU를 지원하지 않아 CPU 8 스레드로만 측정. 12장 2.22 s (장당 185 ms)
- RTMDet-Ins-tiny 공식 GPU 값: 장당 1.70 ms (RTX 3090, TensorRT FP16, 640×640, 후처리 포함; RTMDet README)
- 필요 처리량 (초당 약 4장 = 12장 / 2.8 s) 충족 여부는 차량 칩 측정 뒤 판단
- 차량 인지 모델 출력을 대신 쓸 수 있는지는 미검토

### C. 입력 구조·reference 12장·열화 생성 상세

#### C.1 adapter·class

| 항목 | 내용 |
|---|---|
| adapter 구조 | 그림의 SimpleAdapter = PixelUnshuffle 8 → Conv 2×2 stride 2 → ResBlock 1 → Linear. reference 12장을 이미지마다 2D로 따로 처리 (시간 축 conv 없음) |
| 격자 | 1152×432 → 72×27 = reference token 격자 (VAE 8배 × patch 2). PixelUnshuffle은 16×16 픽셀을 모두 채널로 옮겨 얇은 경계도 버려지지 않음 |
| adapter 크기 | 48.8M 중 87% (42.5M)가 ResBlock (3×3 conv 2개, 1536 채널). Wan-Fun 기본 구조 그대로, 크기를 줄인 비교는 안 함. 과적합은 validation loss로 확인 |
| 결합 | PRoPE = 카메라 위치 반영. 렌더 쪽 token은 그대로 |
| 경계 채널 | RTMDet mask의 instance 경계를 3×3 확장 (1152×432에서 약 3 px). 인접·겹친 차량 instance 구분용 |

- class 9종 (Cityscapes 19종을 InfiniCube 부록 B.1 방식으로 묶음): road / sidewalk / building (building·wall·fence) / pole / sign (traffic light·traffic sign) / vegetation (vegetation·terrain) / **person (person·rider·motorcycle·bicycle)** / **vehicle (car·truck·bus·train)** / sky
- 사람과 차는 다른 채널, 같은 채널 안의 종류 (car·truck·bus 등)는 구분 안 함

#### C.2 reference 12장 구성 (학습·평가 공통)

| 항목 | 규칙 |
|---|---|
| 카메라·장 수 | 앞 광각 4, 앞 망원 2, 왼쪽 2, 오른쪽 2, 왼쪽 뒤 1, 오른쪽 뒤 1 |
| 시각 | 대상 81 frame (8.1 s, 10 Hz)과 그 앞 1.5 s를 합친 구간에 고르게. 뒤쪽 2대는 마지막 frame. 대상 frame에서 가장 가까운 앞 광각 사진까지 최대 1.6 s |
| 정답 사진 포함 (leakage) | 앞 광각·망원 사진과 같은 시각의 대상 frame은 정답이 reference에 그대로 있음: 81 frame 중 3 frame. 학습에서는 빼지 않고 기록만 함 (실제 사용에서도 가장 최근 앞 사진을 옮겨 쓰는 것이 목표). 평가 누락률에서는 제외 |
| 복사 가능 frame | 인접 frame도 내용이 비슷해 복사로 맞출 수 있는 frame은 더 많을 수 있음 (미측정) → 복사만 배웠는지는 정답 없는 시점 (차 뒤·옆·위) 평가로 확인 |
| 동적 물체 | 시각 정보 입력은 없음 (PRoPE는 카메라 위치·내부 파라미터만 반영). 움직인 사람·차는 reference에 다른 위치로 찍혀 있어 모델이 위치를 옮겨야 함 → 가능 여부는 학습으로 확인 |
| 학습·추론 차이 | 대상 구간의 뒤쪽 (미래) 사진도 reference에 포함. 공개 ArtiFixer 추론 기본 (evenly spaced)과 같은 규칙이라 공개 모델과의 비교는 같은 조건. 차량 실시간 사용에서는 과거 사진만 가능 → 차량 적용 전 과거 사진만 쓰는 규칙으로 재평가 필요 |

#### C.3 입력 열화 (번짐·구멍) 생성: 학습 데이터 생성 코드 `d1_gen.py`

1. 3D 지도: 대상 frame까지 최근 1.5 s (4시점) 카메라 사진으로 STORM 지도 생성. 앞 카메라 사진도 들어가므로 앞 카메라 위치를 바로 렌더하면 정답과 거의 같음
2. 옆 왕복 (Difix3D+ §4.1 cycle 방식): 옆 2·4·6 m (구간마다 무작위) 궤적으로 렌더 → 그 렌더로 두 번째 3D 지도 생성 → 앞 카메라 위치 렌더. 번짐·늘어짐·움직이는 사람 빠짐이 생김
3. 구멍: 같은 시각 실제 사용 시점 (차 뒤·옆·위 중 무작위) 렌더의 빈 영역 (opacity < 0.1) 모양을 그대로 씌움 (테두리 16 px 부드럽게). 그 영역은 렌더·opacity 모두 0 → opacity 입력에도 반영
4. 앞 카메라 시선: 보닛·고정 모자이크가 정답에 안 보이도록 클립마다 위로 올림 (9.5° 넘는 클립은 제외)

- 실제 사용 렌더와 비교 (클립 12개): 반투명 영역 비율은 12개 모두 실제 범위 안, 빈 영역 비율은 5개에서 학습 쪽이 많음

### D. ① 구현·로컬 실측·Gram 대응·비용 산식

#### D.1 두 방식 구현 상세

| 항목 | ① S3에서 시작 | ② S1에서 시작 |
|---|---|---|
| 학습 경로 | 공식 S3 추론 경로 (KV cache, chunk 28 frame × 3, attention window 21 latent frame)를 학습 모드로 실행. 공식 DMD 학습 코드 (`trainers/dmd.py`)의 Self-Forcing rollout 사용 | 노이즈가 추가된 latent에서 velocity를 1회 예측 (flow matching, 공식 학습 코드) |
| 역전파 범위 | 4 step 중 chunk 공통으로 무작위 1 step (exit step)만 gradient, 앞 step은 no_grad. chunk 사이 K/V gradient 유지 (공식 기본). block마다 gradient checkpointing | 1회 예측 전체. block마다 gradient checkpointing |
| loss | latent L2 (81 frame 전체) + 픽셀 L2·LPIPS·Gram (무작위 latent 1 frame = 4 frame만 VAE decode, Gram은 학습 20% 이후). 가중치 = latent L2 1 + 픽셀 L2·LPIPS·Gram 1:1:1 (픽셀 3항은 Difix3D+ `train_difix.py` 기본값) | flow matching MSE |
| 시간 일관성 | 픽셀 loss가 4 frame에만 걸려 frame 간 깜빡임·oversmoothing 위험 → latent L2를 81 frame 전체에 걸고, validation에서 4 step 영상을 frame 순서대로 확인 | 공식 학습과 같음 |
| 생성 방식 | 앞 frame만 참조, 28 frame씩 4 step (차량과 같음) | 81 frame 동시 (bidirectional), 50 step |
| 비교 기준 상세 | 2절 수치와 평가 코드 차이를 없애려 동일 평가 파이프라인에서 재추론. DMD 모델이라 CFG 없음 | 공개 S1은 정량 누락률 미측정. 공식 기본 CFG 5는 고정 문장 조건을 증폭해 다른 거리를 그려서 CFG 1 사용 (26-12-10 확인) |
| 2·3단계 규모 | 없음 | 논문 §5.1: causal 5,000 + DMD 2,000 iteration, H100 128장. DMD는 generator·real score·fake score 3개 모델을 함께 올림. 공식 코드 있음, 1.3B 비용 미산정 |
| 근거 상세 | Difix3D+ §4.1: 1 step 증류 모델 (SD-Turbo)에 reference 이미지 입력을 더해 바로 fine-tuning | ArtiFixer: opacity·camera ray 조건을 S1에서 학습한 뒤 증류 |
| 코드 | 작성 완료 (26-12-11, `t_train_s3.py`, 공식 rollout 사용). 서버 스크립트 연결·4 step 평가 경로·교차 판별 완료 (26-12-12) | 준비됨 (공식 학습 코드와 대조 완료) |
| 학습 시간 근거 | ② × 1.37\~1.39 (D.2 실측 비율) | bf16 이론 연산량 기준 추정 |

- ②는 50 step teacher (S1)에서 효과가 나와도 2·3단계 (causal·4 step 증류)에서 효과가 유지되는지 차량용 모델에서 다시 확인해야 함

#### D.2 로컬 실측 (26-12-11, RTX 5070 Ti 16 GB)

81 frame·1152×432는 ①·② 모두 16 GB를 넘어, chunk 수와 화면 크기를 나눠 측정

| 조건 | ② 표본당 | ① 표본당 | ① / ② |
|---|---:|---:|---:|
| 25 frame (chunk 1개), 1152×432 | 13.60 s | 18.94 s (rollout·역전파 16.77 s + 픽셀 loss 2.17 s) | 1.39 |
| 81 frame (chunk 3개), 512×192 | 5.42 s | 7.45 s | 1.37 |

> 무작위 가중치, bf16, weight gradient는 계산 후 버림 (optimizer 없음). ① 시간 = exit step 1\~4 평균. 원 해상도 픽셀 loss는 VAE decode 단독으로 16 GB를 넘어, 640×240·512×192 측정값을 픽셀 수에 비례해 늘린 값. 더하기 확인 (25 frame, 512×192): 픽셀 loss 켬 3.2 s ≈ 끔 2.8 s + 픽셀 loss 단독 0.37 s. 실제 공개 S3 가중치로 다시 잰 표본은 시간·메모리 같음, adapter gradient 0이 아님 (1.3e-2\~1.0)

> 메모리 추정: 로컬 최대 메모리 (① 25 frame 원 해상도 13.3 GB, 81 frame 512×192 픽셀 loss 끔 12.1 GB·켬 13.4 GB, VAE decode 단독 6.8 GB)를 픽셀 수에 비례해 늘린 뒤, bf16 가중치 3.5 GB 대신 fp32 가중치·gradient·AdamW 27.6 GB (16 B/param)를 더함. 서버 학습은 mixed precision (fp32 master weight + bf16 autocast)이라 activation dtype은 로컬 실측과 같음. autocast의 bf16 가중치 사본 (약 3.5 GB)은 rollout 동안만 있고 최대 메모리 시점 (픽셀 loss의 VAE decode) 전에 해제됨 (코드 확인). 상단 +15%는 픽셀 수 비례 외삽 오차 여유

#### D.3 loss 크기·Gram 대응·재개 시험

- 실제 S3 출력의 loss 항별 크기 (81 frame, 512×192, 표본 4개): latent L2 0.18\~0.33, 픽셀 L2 0.04\~0.07, LPIPS 0.50\~0.66, Gram 4.9\~13.3. Gram이 합의 약 90%
- 픽셀 3항 가중치 1:1:1·Gram crop 400·학습 20% 이후 Gram은 Difix3D+ 기본값과 같아 그대로 둠. 학습 기록 (`log.jsonl`)에 표본별 항별 loss, validation에 latent L2·PSNR·LPIPS 기록
- Gram은 300 step (1,500 × 20%)부터 켜짐. 켜기 전 마지막 학습 상태 (250 step)를 `state_pregram.pt`로 따로 보관 (코드 반영)
- Gram을 켠 뒤 첫 validation (500 step)에서 4 step 출력이 성공 기준의 화질 조건 (공개 S3 대비 PSNR 하락 0.3 dB 이내, LPIPS 악화 없음)을 벗어나고 250 step에서는 지켰으면, Gram 가중치를 0.1로 낮춰 250 step 보관본에서 다시 학습 (추가 250 step, 학습 시간의 약 17%, 예산 상한 안)
- 재개 경로 시험 (26-12-12, 로컬 RTX 5070 Ti, block 2개·512×192 축소 모델): 보관본 저장 → `--w_gram 0.1`로 재개 → 5개 판정 (보관 시점·재개 step·loss·Gram 가중치·내보내기) 통과
- 재개 직후 step loss가 중단 없이 연속 학습한 경우와 동일 (차이 0). 서버 시험 단계에서 실제 S3·원 크기로 1회 더 자동 실행

#### D.4 4.1·4.3 보충

- 생성 속도: 논문 부록 C 표 7은 1.3B·GPU 1장·4 step 34.4 FPS (GPU 종류·해상도 미기재). 우리 측정은 81 frame 장면 1개·모델 로드 제외, S3는 초당 1.4 frame
- lr ①은 Difix3D+ `train_difix.py` 기본값
- 데이터: 400 클립이면 800 장면·장면당 7.5회. pitch 9.5° 초과 등 제외 장면 수는 데이터 생성 시 확정
- 밤 판정 규칙은 C.3 입력 열화 생성과 같은 규칙
- batch × step: gradient accumulation 4라 sample당 시간 같음. ControlNet Fig. 4에서 zero-init 조건이 반영된 예는 6,133 step
- step 수를 늘려 조건 반영 전에 학습이 끝날 위험을 줄임. 1,500 step에서도 반영 안 될 수 있음 → validation의 sem 있음/없음 차이로 확인
- validation 7회는 기존 계획 (125 step × 750 step)과 같은 횟수
- 6,000 sample = 논문 S1 batch 128 × 15,000 step (192만 sample)의 0.3%
- 대조군 실행에 대비해 학습 데이터 목록·시드·설정을 저장
- 학습 메모리 (추정): ① 78\~90 GB, ② 40\~46 GB (D.2에서 외삽)

#### D.5 시간·비용·디스크 산식 (5절)

- 예상 시간 = 설치 1.5 h + GPU 작업 ÷ 속도. H100 SXM 기준 GPU 작업:
  - ② = 데이터 생성 4.3\~6.3 h (400 클립 3\~5 h + 667 클립 추가분 1.3 h) + 학습 10\~12 h + validation 1 h + 평가 1.25 h (3회) = 16.6\~20.6 h
  - ① = 데이터 생성 같음 + 학습 13.7\~16.7 h (D.2 실측 비율) + validation 0.2 h (4 step, RTX 4090 추론 시간 비 59/285) + 평가 0.75 h (3회) = 19.0\~23.9 h
- 속도는 bf16 이론 연산량 (TFLOPS) 기준 추정. 조회 조건 = 대여 스크립트 조건 (디스크 450 GB, RAM 64 GB, 내려받기 500 Mbps 이상 등)
- 메모리: ① 추정 78\~90 GB → 80 GB GPU (H100 SXM·A100) 제외. ② 추정 40\~46 GB → 80 GB GPU 가능
- Blackwell GPU (B200·RTX PRO 6000): RTMDet 공식 조합 (torch 2.1.2)이 GPU를 지원하지 않아 서버 스크립트가 CPU로 실행 → 학습 장면 reference 16,008장 (1,334 × 12)에 약 49분 추가 (장당 185 ms 기준, B.5). H200 NVL·H100 (Hopper)은 GPU 실행
- 서버 디스크 (450 GB, ①): 학습 장면 약 183 GB (장면당 137 MB × 1,334, PNG 크기 실측) + 받은 원본 최대 36 GB (대기 80 클립 × 450 MB, 장면 생성 후 삭제) + 학습 상태 최대 62 GB + 내보낸 가중치 14 GB = 약 295 GB
- 학습 상태 62 GB = `state.pt` 1개를 125 step마다 덮어씀, 쓰는 동안 2개 + Gram 켜기 전 보관본 1개 (각 20.7 GB). 내보낸 가중치 14 GB = 시험 학습·500·1,000·1,500 step (각 3.5 GB). 남는 약 155 GB에 설치 환경·모델 가중치 (미측정)
- 제외: H200 SXM·H100 PCIe·RTX PRO 6000 Server·A100 PCIe는 같은 계열보다 비싸거나 느림. 메모리 48 GB 이하 GPU는 메모리 부족. 단가는 조회 시점마다 바뀜 (H100 SXM 최저가 같은 날 22:12 $1.73 → 23:01 $3.81)
- 예산 상한: 대여 스크립트가 반납 시간 (TIMER_H), 서버 시험 학습 속도로 계산한 학습 예상 시간 상한 (TRAIN_MAX_H), 최고 단가 (MAXDPH)를 넘으면 본 학습 전에 중단·반납. 서버 시험 학습에서 실제 메모리·속도를 다시 측정. 값은 6절 7번
- 사전 구현·검증 (26-12-11\~12): ① 학습 코드·로컬 실측, 서버 스크립트 (학습·4 step 평가·재개 시험), 대여 스크립트 기본값 (6절 3·7번), 교차 판별 (Mask2Former), 붙은 차 구분 시험 (3.2)
- 대여 스크립트의 GPU 탐색 (dry-run) 동작 확인 완료 (26-12-12 02:09 H200 NVL $3.32/h, 대여 안 함)
- vast.ai 위험: on-demand 대여 (입찰 대여와 달리 선점 없음). 데이터는 서버가 HF에서 직접 받음 (로컬 업로드 약 0.94 GB)
- 학습 상태 (20.7 GB)는 서버 디스크에만 저장 → 호스트 장애 대비로 대여 스크립트가 500 step마다 내보낸 가중치 (각 3.5 GB)를 로컬로 복사 (구현 완료)
