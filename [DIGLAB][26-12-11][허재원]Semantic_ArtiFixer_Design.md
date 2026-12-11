# Reality View — ArtiFixer 에 semantic map 추가: 설계와 학습 계획

## 1. 개요

| 항목 |  |
|---|---|
| 목적 | 차량용 실시간 Reality View 에 쓰는 ArtiFixer 의 보정 성능 개선 |
| 문제 | 3D 지도에 없는 보행자를 ArtiFixer 가 복원하지 못함. 밤 사람 삭제율 렌더 50 % → 보정 후 84 % |
| 방법 | reference 이미지 12장의 semantic map 을 ArtiFixer 에 같이 입력 |
| 학습 | 공개 ArtiFixer S1(1.3B) fine-tuning. vast.ai H100 1장, 17~21 h, $41~50 |
| 결정 필요 | 6절 4건 |

---

## 2. 문제

Reality View 흐름: 카메라 6대 사진 → STORM 3D 지도 → 차 밖 시점 렌더 → ArtiFixer 보정(reference 이미지 12장 참고)

공개 ArtiFixer 그대로 측정(26-12-10):

| 클립 | 시점 | 사람 삭제율 (렌더 → 보정 후) |
|---|---|---|
| 55ed3f9f 낮 | 앞 카메라 위치 | 40 → 42 % |
| | 차 뒤 | 66 → 66 % |
| e39fe4a3 밤 | 앞 카메라 위치 | 50 → 84 % |
| | 차 뒤 | 82 → 76 % |

```사람 삭제율 = 3D box + LiDAR 로 보여야 하는 사람 중 SegFormer 가 찾지 못한 비율. 실제 사진에서의 오검출 0~5 %```

- 지워지는 사람 = 움직이는 보행자. 3D 지도에 없어서 렌더에도 없음. reference 이미지에는 찍혀 있음
- ArtiFixer 는 reference 이미지에서 어디가 사람인지 따로 알지 못함 → semantic map 으로 알려 줌
- 앞 카메라 위치는 실제 사진(정답)이 있어서 학습 가능. 여기서도 같은 문제가 나오므로 학습으로 개선 가능

---

## 3. 설계

![](images_jw/rv_sem_design.png)

```ArtiFixer 논문 Fig. 3 기준. 분홍 = 추가, 흐린 부분 = 변경 없음```

| 항목 | 선택 | 이유 |
|---|---|---|
| 입력 위치 | reference 이미지 쪽 | 렌더 쪽 semantic map 은 3D 지도로 만들어서 빠진 보행자가 똑같이 빠짐. reference 이미지는 실제 사진이라 보행자가 있음 |
| 결합 방식 | patch_embedding 직후 reference token 에 더함 | S1 가중치를 그대로 로드 가능. 추가 연산은 reference 이미지가 바뀔 때 1번 |
| adapter | Wan-Fun SimpleAdapter + zero-init Linear, 48.8M | zero-init 이라 학습 시작 시 출력이 S1 과 동일(ControlNet §3.1) |
| 채널 | 10 = class 9 one-hot + instance 경계 1 | class: Cityscapes 19종을 9개로 묶음(InfiniCube 부록 B.1 방식). 경계: 붙어 있는 차를 구분 |
| 변경 없음 | camera ray, opacity 입력 | — |

- 선행 연구: GSFixer 가 reference 이미지의 DINOv2·VGGT feature 를 조건으로 넣음. 이 feature 를 빼면 PSNR 0.24 dB 하락(표 4)
- class segmentation 을 reference 이미지 쪽에 넣은 연구는 찾지 못함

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
| 시작 가중치 | 공개 ArtiFixer S1 (1.3B, bidirectional) |
| 학습 범위 | transformer 전체 + adapter. AdamW, lr 1e-5 (논문 §5.1 과 같음) |
| 데이터 | PhysicalAI-AV train split 400 클립 × 구간 2개. 구간 = 81 frame, 1152×432 |
| 입력 | 앞 카메라 위치 렌더. 차 밖 시점 렌더와 같은 번짐·구멍을 넣음 |
| 정답 | 실제 앞 카메라 사진 |
| batch × step | 8 × 750 = 6,000 sample |
| validation | 학습에 안 쓴 16 장면, 125 step 마다 |
| 평가 | 2절 장면 8개, S1 과 비교 |
| GPU·비용 | H100 1장, 17~21 h, $41~50. 시작 직후 속도를 재서 학습이 13 h 를 넘을 것 같으면 학습 전에 중단 |

- 참고: 논문 S1 은 batch 128 × 15,000 step(H100 128장), GSFixer 는 batch 8 × 10,000 step

---

## 5. 검토 후 변경 제안

| 제안 | 이유 | 추가 비용 |
|---|---|---|
| step 750 → 1,500 (batch 8 → 4) | ControlNet Fig. 4: zero-init 조건은 학습 중 어느 순간 갑자기 반영되기 시작하고, 보통 10,000 step 안(예: 6,133 step). 750 step 은 반영 전에 끝날 수 있음 | 없음 (sample 수 같음) |
| semantic map 만 10 % 확률로 빼고 학습 | 같은 모델에서 semantic map 있음/없음 비교가 가능해짐 → semantic map 효과를 따로 확인. InstructPix2Pix §3.2.1 방식 | 평가 약 $1 |
| 클립 400 → 667 | 장면당 반복 횟수 7.9 → 4.7회 | 약 $3 |

- 코드는 준비됨. 승인 시 설정값만 변경

---

## 6. 결정 필요

| 번호 | 항목 | 추천 |
|---|---|---|
| 1 | 학습 진행 (H100 1장, 17~21 h, $41~50) | 진행 |
| 2 | step 1,500 (batch 4) | 변경 |
| 3 | semantic map 10 % 빼고 학습 | 적용 |
| 4 | 클립 667 | 적용 |

성공 기준(제안): S1 대비

| 지표 | 기준 |
|---|---|
| 사람 삭제율 (앞 카메라 위치) | 10 %p 이상 감소 |
| PSNR (앞 카메라 위치) | 하락 없음 |
| 사람·차 삭제율 (차 뒤·옆·위) | 감소 |
| 없는 사람·차 생성 | 증가 없음 |
| semantic map 을 뺀 같은 모델 대비 | 더 좋아야 semantic map 효과로 판단 |
