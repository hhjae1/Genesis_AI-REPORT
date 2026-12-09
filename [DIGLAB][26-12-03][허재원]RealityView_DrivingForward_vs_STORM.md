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

- 20~50 m 에서 차량 −35 %, 사람 −25 %. 0~20 m 사람만 +6 % (악화)

### 3.4 렌더링 결과 — 추격 시점 (낮)

| 합본 (왼 ① · 오 ④, 왼쪽 위 = 실제 앞 카메라) | ① latent 없음 | ④ latent 포함 |
|---|---|---|
| <a href="video_jw/rv_df_latent_cmp.mp4"><img src="images_jw/thumb_rv_df_latent_cmp.jpg" width="300"></a> | <a href="video_jw/rv_df_latent_no.mp4"><img src="images_jw/thumb_rv_df_latent_no.jpg" width="300"></a> | <a href="video_jw/rv_df_latent_yes.mp4"><img src="images_jw/thumb_rv_df_latent_yes.jpg" width="300"></a> |

- 같은 입력·같은 가상 카메라(자차 뒤 9 m · 위 4.5 m), 회색 상자 = 자차

---

## 4. 가우시안 디코더 ② — STORM

### 4.1 입력 (5캠 × 4시각)

<img src="images_jw/rv_storm_input.jpg" width="720">



### 4.2 렌더링 비교 — 낮 추격 30 fps (보정 전)

| 합본 (왼 ④ · 오 STORM) | ④ DrivingForward + latent | STORM |
|---|---|---|
| <a href="video_jw/rv_storm_vs_df_render.mp4"><img src="images_jw/thumb_rv_storm_vs_df_render.jpg" width="300"></a> | <a href="video_jw/rv_render30_df.mp4"><img src="images_jw/thumb_rv_render30_df.jpg" width="300"></a> | <a href="video_jw/rv_render30_storm.mp4"><img src="images_jw/thumb_rv_render30_storm.jpg" width="300"></a> |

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
| 낮 55ed3f9f | <a href="video_jw/rv_df_afx10_day_cmp.mp4"><img src="images_jw/thumb_rv_df_afx10_day_cmp.jpg" width="300"></a> | <a href="video_jw/rv_df_afx10_day_render.mp4"><img src="images_jw/thumb_rv_df_afx10_day_render.jpg" width="300"></a> | <a href="video_jw/rv_df_afx10_day_afx.mp4"><img src="images_jw/thumb_rv_df_afx10_day_afx.jpg" width="300"></a> |
| 밤 e39fe4a3 | <a href="video_jw/rv_df_afx10_night_cmp.mp4"><img src="images_jw/thumb_rv_df_afx10_night_cmp.jpg" width="300"></a> | <a href="video_jw/rv_df_afx10_night_render.mp4"><img src="images_jw/thumb_rv_df_afx10_night_render.jpg" width="300"></a> | <a href="video_jw/rv_df_afx10_night_afx.mp4"><img src="images_jw/thumb_rv_df_afx10_night_afx.jpg" width="300"></a> |
- 화면은 사진처럼 바뀌지만 **관측 내용을 바꾸는 경우 있음**: ④ 낮 결과에서 사람 삭제 3건·없는 차 생성 2건 (실제 사진·정답 상자로 확인), 밤 클립 초반 보행자와 앞 차량이 사라짐 -> 판단은 보정 전 출력으로

---

## 6. ④ vs STORM — 같은 조건 ArtiFixer 결과


### 6.1 영상

| 조건 | 디코더 | 합본 (왼 렌더 · 오 ArtiFixer) | 렌더 (보정 전) | ArtiFixer |
|---|---|---|---|---|
| 낮 · 10 fps · 추격 | ④ | <a href="video_jw/rv_df_afx10_day_cmp.mp4"><img src="images_jw/thumb_rv_df_afx10_day_cmp.jpg" width="240"></a> | <a href="video_jw/rv_df_afx10_day_render.mp4"><img src="images_jw/thumb_rv_df_afx10_day_render.jpg" width="240"></a> | <a href="video_jw/rv_df_afx10_day_afx.mp4"><img src="images_jw/thumb_rv_df_afx10_day_afx.jpg" width="240"></a> |
| 낮 · 10 fps · 추격 | STORM | <a href="video_jw/rv_storm_afx_s10d_chase.mp4"><img src="images_jw/thumb_rv_storm_afx_s10d_chase.jpg" width="240"></a> | <a href="video_jw/rv_storm_afx_s10d_chase_render.mp4"><img src="images_jw/thumb_rv_storm_afx_s10d_chase_render.jpg" width="240"></a> | <a href="video_jw/rv_storm_afx_s10d_chase_afx.mp4"><img src="images_jw/thumb_rv_storm_afx_s10d_chase_afx.jpg" width="240"></a> |
| 낮 · 30 fps · 추격 | ④ | <a href="video_jw/rv_df_afx30_chase_day.mp4"><img src="images_jw/thumb_rv_df_afx30_chase_day.jpg" width="240"></a> | <a href="video_jw/rv_df_afx30_chase_day_render.mp4"><img src="images_jw/thumb_rv_df_afx30_chase_day_render.jpg" width="240"></a> | <a href="video_jw/rv_df_afx30_chase_day_afx.mp4"><img src="images_jw/thumb_rv_df_afx30_chase_day_afx.jpg" width="240"></a> |
| 낮 · 30 fps · 추격 | STORM | <a href="video_jw/rv_storm_afx_s30d_chase.mp4"><img src="images_jw/thumb_rv_storm_afx_s30d_chase.jpg" width="240"></a> | <a href="video_jw/rv_storm_afx_s30d_chase_render.mp4"><img src="images_jw/thumb_rv_storm_afx_s30d_chase_render.jpg" width="240"></a> | <a href="video_jw/rv_storm_afx_s30d_chase_afx.mp4"><img src="images_jw/thumb_rv_storm_afx_s30d_chase_afx.jpg" width="240"></a> |
| 낮 · 30 fps · 시점 변환 | ④ | <a href="video_jw/rv_df_afx30_view_day.mp4"><img src="images_jw/thumb_rv_df_afx30_view_day.jpg" width="240"></a> | <a href="video_jw/rv_df_afx30_view_day_render.mp4"><img src="images_jw/thumb_rv_df_afx30_view_day_render.jpg" width="240"></a> | <a href="video_jw/rv_df_afx30_view_day_afx.mp4"><img src="images_jw/thumb_rv_df_afx30_view_day_afx.jpg" width="240"></a> |
| 낮 · 30 fps · 시점 변환 | STORM | <a href="video_jw/rv_storm_afx_s30d_view.mp4"><img src="images_jw/thumb_rv_storm_afx_s30d_view.jpg" width="240"></a> | <a href="video_jw/rv_storm_afx_s30d_view_render.mp4"><img src="images_jw/thumb_rv_storm_afx_s30d_view_render.jpg" width="240"></a> | <a href="video_jw/rv_storm_afx_s30d_view_afx.mp4"><img src="images_jw/thumb_rv_storm_afx_s30d_view_afx.jpg" width="240"></a> |
| 밤 · 10 fps · 추격 | ④ | <a href="video_jw/rv_df_afx10_night_cmp.mp4"><img src="images_jw/thumb_rv_df_afx10_night_cmp.jpg" width="240"></a> | <a href="video_jw/rv_df_afx10_night_render.mp4"><img src="images_jw/thumb_rv_df_afx10_night_render.jpg" width="240"></a> | <a href="video_jw/rv_df_afx10_night_afx.mp4"><img src="images_jw/thumb_rv_df_afx10_night_afx.jpg" width="240"></a> |
| 밤 · 10 fps · 추격 | STORM | <a href="video_jw/rv_storm_afx_s10n_chase.mp4"><img src="images_jw/thumb_rv_storm_afx_s10n_chase.jpg" width="240"></a> | <a href="video_jw/rv_storm_afx_s10n_chase_render.mp4"><img src="images_jw/thumb_rv_storm_afx_s10n_chase_render.jpg" width="240"></a> | <a href="video_jw/rv_storm_afx_s10n_chase_afx.mp4"><img src="images_jw/thumb_rv_storm_afx_s10n_chase_afx.jpg" width="240"></a> |
| 밤 · 30 fps · 시점 변환 | ④ | <a href="video_jw/rv_df_afx30_view_night.mp4"><img src="images_jw/thumb_rv_df_afx30_view_night.jpg" width="240"></a> | <a href="video_jw/rv_df_afx30_view_night_render.mp4"><img src="images_jw/thumb_rv_df_afx30_view_night_render.jpg" width="240"></a> | <a href="video_jw/rv_df_afx30_view_night_afx.mp4"><img src="images_jw/thumb_rv_df_afx30_view_night_afx.jpg" width="240"></a> |
| 밤 · 30 fps · 시점 변환 | STORM | <a href="video_jw/rv_storm_afx_s30n_view.mp4"><img src="images_jw/thumb_rv_storm_afx_s30n_view.jpg" width="240"></a> | <a href="video_jw/rv_storm_afx_s30n_view_render.mp4"><img src="images_jw/thumb_rv_storm_afx_s30n_view_render.jpg" width="240"></a> | <a href="video_jw/rv_storm_afx_s30n_view_afx.mp4"><img src="images_jw/thumb_rv_storm_afx_s30n_view_afx.jpg" width="240"></a> |

- ④ 10 fps 추격 합본만 왼쪽 위에 실제 앞 카메라 작은 창 있음 (5.2 PPT 판)

### 6.2 분홍 띠 — 30 fps 에서 ④ 만 생김

<img src="images_jw/rv_still_30fps_df_vs_storm.jpg" width="720">

- 분홍 띠 = ArtiFixer 출력에 분홍·자주빛 번진 띠가 생겨 블록이 지날수록 커지는 현상

- 원인 = **빈자리 많은 지도(④ opacity 0.55~0.75) × 30 fps 긴 이어 생성**. 빈·반투명 자리는 ArtiFixer 가 노이즈에서 새로 그리는 자리 -> 색이 붉게 쏠리고 다음 블록이 앞 블록 출력을 이어받아 커짐. 지도가 차 있으면(STORM 0.87~0.98) 30 fps 에서도 안 생김
