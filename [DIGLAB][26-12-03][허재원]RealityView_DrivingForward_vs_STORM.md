# Reality View — 가우시안 디코더 DrivingForward vs STORM

## 1. 개요

| 항목 |  |
|---|---|
| 이번 | Alpamayo latent 로 만드는 Reality View 화면(26-11-30 발표 PPT 내용) 정리 + 가우시안 디코더 자리에 **DrivingForward(④, latent 포함)** 대신 **STORM** 을 넣은 결과 비교 |
| 데이터 | PhysicalAI-AV 클립 55ed3f9f (낮, 독일 주택가 직진 17.5 s), e39fe4a3 (밤, 미국 교차로 17.4 s). 두 클립 모두 디코더 학습에 안 씀 |
| 디코더 | ④ = DrivingForward(AAAI 2025) + Alpamayo latent, 우리 데이터 629 클립으로 미세조정 / STORM = NVIDIA STORM(ICLR 2025), 연구실 동료가 알파마요 데이터 약 250 클립·5캠으로 미세조정한 가중치 (latent 없음) |
| 생성형 보정 | NVIDIA ArtiFixer(SIGGRAPH 2026) 1.3B, 4단계, 글 조건 없음(빈 문장), RTX 4090 1장 |
| 가상 카메라 | 추격 = 자차 뒤 9 m · 위 4.5 m / 시점 변환 = 추격 → 항공(26 m) → 옆 → 추격, 17.5 s 동안 이어서 |
| 표기 | `④` DrivingForward + latent, `STORM` 동료 미세조정 STORM, `opacity`(가우시안이 화면을 덮은 정도, 0~1) |

---

## 2. 전체 구조

```mermaid
flowchart TB
    subgraph TOP[" "]
        direction LR
        CAM["카메라 6대"] --> ALP["알파마요 2 Edge"] --> TRJ["주행 궤적 (원래 역할)"]
    end
    TOP --> LAT["latent (언어 모델 8층)"]
    LAT --> B1
    LAT --> B2
    subgraph B1["① 지도 갈래 — 판단용"]
        direction TB
        M1["latent → 항공뷰 지도<br/>(차량·사람 위치, 깊이)"] --> M2["안전 shield 판단"]
    end
    subgraph B2["② 렌더링 갈래 — 화면용"]
        direction TB
        R1["영상(+ latent) → 주변 3D 장면 만들기<br/>가우시안 디코더: DrivingForward 또는 STORM ✓"] --> R2["원하는 시점에서 그리기<br/>(차 뒤·위 3인칭 / 주차용 위에서 보기) ✓"] --> R3["생성형 보정 (ArtiFixer) ✓"] --> R4["Reality View 화면"]
    end
    classDef dark fill:#000,stroke:#000,color:#fff
    classDef gray fill:#666,stroke:#666,color:#fff
    class ALP,R4 dark
    class CAM,TRJ,LAT,M1,M2,R1,R2,R3 gray
    style TOP fill:none,stroke:none
    style B1 fill:#fff,stroke:#000,stroke-width:2px
    style B2 fill:#fff,stroke:#000,stroke-width:2px
```

- ✓ = 지금까지 만든 것 (우리 렌더링 결과: 3~6절)

- 알파마요가 이미 만든 latent 하나를 **판단용 지도**와 **화면용 3D 재구성** 두 갈래로 나눠 씀. 이번 보고서는 ② 렌더링 갈래
- **가우시안 디코더 자리는 바꿔 끼울 수 있음**: 출력이 3D 가우시안(위치·크기·회전·opacity·색)이면 그 뒤 렌더링·ArtiFixer 는 그대로

| 디코더 자리 | ④ DrivingForward + latent | STORM |
|---|---|---|
| 입력 | 카메라 6대 × 1시각 + latent | 카메라 5대(왼뒤·왼·앞·오·오뒤) × 4시각(0.5 s 간격) |
| 입력 크기 | 카메라별 f-theta 원본 비율 | 핀홀로 편 뒤 가운데만 잘라 240 × 160 (가로 약 59°) |
| 가우시안 | 픽셀마다 1개 (깊이 × 광선) | 패치 토큰마다 (ViT-B/8) + 하늘 token · 노출 affine token · 움직임 token |
| 학습 | 공개 가중치(nuScenes) → 우리 629 클립 3만 스텝 | Waymo 재현 가중치 → 동료 약 250 클립 7,000 스텝, 밤·악천후 클립 제외 |
| 디코더 시간 (RTX 5070 Ti) | 97 ms | 약 145 ms |
| latent | 포함 | 없음 |

---

## 3. 가우시안 디코더 ① — DrivingForward (④)

### 3.1 원래 하는 일 — 카메라 6대(한 프레임) → 어느 시점에서든 그릴 수 있는 3D 장면

| ① 입력 사진 (앞 광각) | ② 픽셀마다 깊이 추정 | ③ 픽셀마다 가우시안 1개 | ④ 원하는 시점에서 그리기 |
|---|---|---|---|
| <img src="images_jw/rv_df_step1_input.jpg" width="220"> | <img src="images_jw/rv_df_step2_depth.jpg" width="220"> | <img src="images_jw/rv_df_step3_points.jpg" width="220"> | <img src="images_jw/rv_df_step4_render.jpg" width="220"> |
| 실제 사진 | 가까울수록 밝게, 회색 = 자차 | 위치 = 깊이 × 광선 → 3D 점 | 자차 뒤 9 m · 위 4.5 m |

- feed-forward(한 번 계산으로 장면 생성, 장면마다 최적화 없음), 공개 코드

### 3.2 우리가 추가·바꾼 것

| 항목 | 내용 |
|---|---|
| f-theta 광각 카메라 | 120° 광각 왜곡에 맞게 깊이·투영·렌더링 재작성 |
| 라이다 깊이 보조 학습 | 학습 때만 깊이 정답, 차·사람 점 가중치 ×5. 추론은 카메라만 |
| 알파마요 latent (④) | 언어 모델 8층 latent 를 깊이·가우시안 특징에 더함 |
| 우리 데이터 미세조정 | 공개 가중치(nuScenes)에서 시작, 학습 클립 629개 · 3만 스텝 |

<img src="images_jw/rv_df_lidar_aux.jpg" width="420">

- 라이다 점(깊이 색)을 앞 카메라에 투영한 학습 정답 예

### 3.3 latent 효과 (학습에 안 쓴 클립 221개)

| 지표 | ① latent 없음 | ④ latent 포함 | 변화 |
|---|---|---|---|
| 화질 PSNR (dB) ↑ | 21.07 | **21.48** | +0.41 |
| 화질 SSIM ↑ | 0.733 | **0.744** | +0.010 |
| 화질 LPIPS ↓ | 0.425 | **0.405** | −0.020 |
| 차량 위치 오차 (m) ↓ | 3.52 | **2.67** | −24 % |
| 사람 위치 오차 (m) ↓ | 3.82 | **3.55** | −7 % |
| 깊이 오차 AbsRel ↓ | 0.282 | **0.257** | −9 % |
| 디코더 시간 (ms) | **92** | 97 | +5 |

- PSNR·SSIM·LPIPS = DrivingForward 논문과 같은 지표 (0.5 s 앞·뒤 시점에서 그린 화면 vs 실제 사진)
- 위치 오차·깊이 = latent 효과를 보려고 추가 (라이다·정답 상자 기준)

<img src="images_jw/rv_df_latent_pos_err.png" width="460">

- 20\~50 m 에서 차량 −35 %, 사람 −25 %. 0\~20 m 사람만 +6 % (악화)

### 3.4 렌더링 결과 — 추격 시점 (낮)

| 합본 (왼 ① · 오 ④, 왼쪽 위 = 실제 앞 카메라) | ① latent 없음 | ④ latent 포함 |
|---|---|---|
| <a href="https://github.com/user-attachments/assets/dccc12bf-9e05-4b08-8926-d204360dd935"><img src="images_jw/thumb_rv_df_latent_cmp.jpg" width="300"></a> | <a href="https://github.com/user-attachments/assets/92ae747a-54cd-4a5d-b209-420658b1c569"><img src="images_jw/thumb_rv_df_latent_no.jpg" width="300"></a> | <a href="https://github.com/user-attachments/assets/15505806-1a05-4c18-adf5-f23e25e19d6c"><img src="images_jw/thumb_rv_df_latent_yes.jpg" width="300"></a> |

- 같은 입력·같은 가상 카메라(자차 뒤 9 m · 위 4.5 m), 회색 상자 = 자차

---

## 4. 가우시안 디코더 ② — STORM

### 4.1 입력 (5캠 × 4시각)

<img src="images_jw/rv_storm_input.jpg" width="720">



### 4.2 렌더링 비교 — 낮 추격 30 fps (보정 전)

| 합본 (왼 ④ · 오 STORM) | ④ DrivingForward + latent | STORM |
|---|---|---|
| <a href="https://github.com/user-attachments/assets/38640b7d-ec1a-45e9-afbe-f0929d254d6b"><img src="images_jw/thumb_rv_storm_vs_df_render.jpg" width="300"></a> | <a href="https://github.com/user-attachments/assets/3e17d664-da5f-4dd3-999f-7e3e5595ab79"><img src="images_jw/thumb_rv_render30_df.jpg" width="300"></a> | <a href="https://github.com/user-attachments/assets/0ca51ac0-6a3e-4e5f-abad-7c12365fee87"><img src="images_jw/thumb_rv_render30_storm.jpg" width="300"></a> |

- 같은 가상 카메라(자차 뒤 9 m · 위 4.5 m)

---

## 5. 생성형 보정 — ArtiFixer

### 5.1 설정

| 항목 | 값 |
|---|---|
| 모델 | ArtiFixer 1.3B (Wan2.1 기반), 4단계 |
| 이어 보정 | 클립 전체를 블록(잠재 7장 = 원본 28장) 단위로 이어서 생성. 블록 사이는 앞 블록 기억(KV cache) 사용 |
| 참고 사진 | 블록마다 **그 시점까지 찍힌** 실제 사진 12장만 (미래 사진 안 씀 = 실제 차 조건) |
| 참고 사진 고르기 (`va`) | 가상 화면 깊이 점을 후보 사진에 투영해 실제로 덮는 범위가 큰 순 + 최신 우대 |
| 자차 | 벤츠 S클래스 W222 3D 모델 (수집 차 치수 6개 일치), 보정 뒤 깊이 가림으로 얹음 |
| 블록당 시간 (RTX 4090) | ④ 6.6 s / STORM 7.1 s. 실시간 예산 = 30 fps 0.93 s, 10 fps 2.8 s |


### 5.2 PPT 결과 — ④, 10 fps 추격 (낮·밤)

| 클립 | 합본 (왼 보정 전 · 오 ArtiFixer, 왼쪽 위 = 실제 앞 카메라) | 보정 전 ④ 렌더 | ArtiFixer |
|---|---|---|---|
| 낮 55ed3f9f | <a href="https://github.com/user-attachments/assets/5af044dc-e68e-4c75-a7b8-b4ae7a8e6ec0"><img src="images_jw/thumb_rv_df_afx10_day_cmp.jpg" width="300"></a> | <a href="https://github.com/user-attachments/assets/e8a2fb8c-772d-403c-a648-9e449106aece"><img src="images_jw/thumb_rv_df_afx10_day_render.jpg" width="300"></a> | <a href="https://github.com/user-attachments/assets/286acf5a-168e-458e-bd77-1176ba3db503"><img src="images_jw/thumb_rv_df_afx10_day_afx.jpg" width="300"></a> |
| 밤 e39fe4a3 | <a href="https://github.com/user-attachments/assets/4bcc9839-c315-448e-b4ec-c7ffe7b1189f"><img src="images_jw/thumb_rv_df_afx10_night_cmp.jpg" width="300"></a> | <a href="https://github.com/user-attachments/assets/bb844f25-e162-4ed0-8a8e-85c8c8de3370"><img src="images_jw/thumb_rv_df_afx10_night_render.jpg" width="300"></a> | <a href="https://github.com/user-attachments/assets/9b24b836-ab21-448b-892d-e3f2ffa8baba"><img src="images_jw/thumb_rv_df_afx10_night_afx.jpg" width="300"></a> |
- 화면은 사진처럼 바뀌지만 **관측 내용을 바꾸는 경우 있음**: ④ 낮 결과에서 사람 삭제 3건·없는 차 생성 2건 (실제 사진·정답 상자로 확인), 밤 클립 초반 보행자와 앞 차량이 사라짐 -> 판단은 보정 전 출력으로

---

## 6. ④ vs STORM — 같은 조건 ArtiFixer 결과


### 6.1 영상

| 조건 | 디코더 | 합본 (왼 렌더 · 오 ArtiFixer) | 렌더 (보정 전) | ArtiFixer |
|---|---|---|---|---|
| 낮 · 10 fps · 추격 | ④ | <a href="https://github.com/user-attachments/assets/5af044dc-e68e-4c75-a7b8-b4ae7a8e6ec0"><img src="images_jw/thumb_rv_df_afx10_day_cmp.jpg" width="240"></a> | <a href="https://github.com/user-attachments/assets/e8a2fb8c-772d-403c-a648-9e449106aece"><img src="images_jw/thumb_rv_df_afx10_day_render.jpg" width="240"></a> | <a href="https://github.com/user-attachments/assets/286acf5a-168e-458e-bd77-1176ba3db503"><img src="images_jw/thumb_rv_df_afx10_day_afx.jpg" width="240"></a> |
| 낮 · 10 fps · 추격 | STORM | <a href="https://github.com/user-attachments/assets/f4bc7d10-1364-4e10-aa50-224359883966"><img src="images_jw/thumb_rv_storm_afx_s10d_chase.jpg" width="240"></a> | <a href="https://github.com/user-attachments/assets/5d4e8725-8984-459c-84b6-cbb20891cdcb"><img src="images_jw/thumb_rv_storm_afx_s10d_chase_render.jpg" width="240"></a> | <a href="https://github.com/user-attachments/assets/0399179b-d3fe-4279-bf3c-4a748724e9f0"><img src="images_jw/thumb_rv_storm_afx_s10d_chase_afx.jpg" width="240"></a> |
| 낮 · 30 fps · 추격 | ④ | <a href="https://github.com/user-attachments/assets/082733f3-07a6-4516-bd31-b56400b790f6"><img src="images_jw/thumb_rv_df_afx30_chase_day.jpg" width="240"></a> | <a href="https://github.com/user-attachments/assets/c19d2ca0-05d3-40b9-9422-1681798b5aac"><img src="images_jw/thumb_rv_df_afx30_chase_day_render.jpg" width="240"></a> | <a href="https://github.com/user-attachments/assets/0c78bf74-a8d3-49b1-b8f7-e1a9be849003"><img src="images_jw/thumb_rv_df_afx30_chase_day_afx.jpg" width="240"></a> |
| 낮 · 30 fps · 추격 | STORM | <a href="https://github.com/user-attachments/assets/bc5940b0-72ba-4ec2-9f3e-037a3eee66ea"><img src="images_jw/thumb_rv_storm_afx_s30d_chase.jpg" width="240"></a> | <a href="https://github.com/user-attachments/assets/a6f039d9-e16b-4b43-badb-881d2a99527f"><img src="images_jw/thumb_rv_storm_afx_s30d_chase_render.jpg" width="240"></a> | <a href="https://github.com/user-attachments/assets/65ffaa3e-9873-4bc0-bd82-dff12de21406"><img src="images_jw/thumb_rv_storm_afx_s30d_chase_afx.jpg" width="240"></a> |
| 낮 · 30 fps · 시점 변환 | ④ | <a href="https://github.com/user-attachments/assets/0630a29d-1d73-449c-a94c-f0dd2d9566c3"><img src="images_jw/thumb_rv_df_afx30_view_day.jpg" width="240"></a> | <a href="https://github.com/user-attachments/assets/4acbeaa2-e359-4139-829b-b868b2042123"><img src="images_jw/thumb_rv_df_afx30_view_day_render.jpg" width="240"></a> | <a href="https://github.com/user-attachments/assets/edce4bc5-cf84-4804-bb7d-2a71375681f5"><img src="images_jw/thumb_rv_df_afx30_view_day_afx.jpg" width="240"></a> |
| 낮 · 30 fps · 시점 변환 | STORM | <a href="https://github.com/user-attachments/assets/b4596045-7b96-41fd-92b7-a1fadbcaf2a0"><img src="images_jw/thumb_rv_storm_afx_s30d_view.jpg" width="240"></a> | <a href="https://github.com/user-attachments/assets/fba77246-b885-48d6-819d-d214b8d71cf3"><img src="images_jw/thumb_rv_storm_afx_s30d_view_render.jpg" width="240"></a> | <a href="https://github.com/user-attachments/assets/1307b6cf-23a0-4345-a430-b4bee8d5e5d6"><img src="images_jw/thumb_rv_storm_afx_s30d_view_afx.jpg" width="240"></a> |
| 밤 · 10 fps · 추격 | ④ | <a href="https://github.com/user-attachments/assets/4bcc9839-c315-448e-b4ec-c7ffe7b1189f"><img src="images_jw/thumb_rv_df_afx10_night_cmp.jpg" width="240"></a> | <a href="https://github.com/user-attachments/assets/bb844f25-e162-4ed0-8a8e-85c8c8de3370"><img src="images_jw/thumb_rv_df_afx10_night_render.jpg" width="240"></a> | <a href="https://github.com/user-attachments/assets/9b24b836-ab21-448b-892d-e3f2ffa8baba"><img src="images_jw/thumb_rv_df_afx10_night_afx.jpg" width="240"></a> |
| 밤 · 10 fps · 추격 | STORM | <a href="https://github.com/user-attachments/assets/8ed60fca-859d-4b57-8392-a6be92ad0d45"><img src="images_jw/thumb_rv_storm_afx_s10n_chase.jpg" width="240"></a> | <a href="https://github.com/user-attachments/assets/c6a3c78a-a83a-4317-8f31-6ad5638982b9"><img src="images_jw/thumb_rv_storm_afx_s10n_chase_render.jpg" width="240"></a> | <a href="https://github.com/user-attachments/assets/73df0196-726c-4b24-9154-e504a8a35e00"><img src="images_jw/thumb_rv_storm_afx_s10n_chase_afx.jpg" width="240"></a> |
| 밤 · 30 fps · 시점 변환 | ④ | <a href="https://github.com/user-attachments/assets/b4e3c2a3-4453-45df-b01a-3e6490ec32f5"><img src="images_jw/thumb_rv_df_afx30_view_night.jpg" width="240"></a> | <a href="https://github.com/user-attachments/assets/9f34c1c0-a4f6-4f15-ab0c-7a244905ea11"><img src="images_jw/thumb_rv_df_afx30_view_night_render.jpg" width="240"></a> | <a href="https://github.com/user-attachments/assets/3046c61f-bb03-46c1-8233-71a1b605d564"><img src="images_jw/thumb_rv_df_afx30_view_night_afx.jpg" width="240"></a> |
| 밤 · 30 fps · 시점 변환 | STORM | <a href="https://github.com/user-attachments/assets/b233ed22-48f3-414e-b32c-613f671fae0c"><img src="images_jw/thumb_rv_storm_afx_s30n_view.jpg" width="240"></a> | <a href="https://github.com/user-attachments/assets/39eba68a-9d36-46d6-9bc3-98c10edd8983"><img src="images_jw/thumb_rv_storm_afx_s30n_view_render.jpg" width="240"></a> | <a href="https://github.com/user-attachments/assets/cfccf689-f65b-47cd-a6df-2cac3f2c18da"><img src="images_jw/thumb_rv_storm_afx_s30n_view_afx.jpg" width="240"></a> |

- ④ 10 fps 추격 합본만 왼쪽 위에 실제 앞 카메라 작은 창 있음 (5.2 PPT 판)

### 6.2 분홍 띠 — 30 fps 에서 ④ 만 생김

<img src="images_jw/rv_still_30fps_df_vs_storm.jpg" width="720">

- 분홍 띠 = ArtiFixer 출력에 분홍·자주빛 번진 띠가 생겨 블록이 지날수록 커지는 현상

- 원인 = **빈자리 많은 지도(④ opacity 0.55~0.75) × 30 fps 긴 이어 생성**. 빈·반투명 자리는 ArtiFixer 가 노이즈에서 새로 그리는 자리 -> 색이 붉게 쏠리고 다음 블록이 앞 블록 출력을 이어받아 커짐. 지도가 차 있으면(STORM 0.87~0.98) 30 fps 에서도 안 생김
