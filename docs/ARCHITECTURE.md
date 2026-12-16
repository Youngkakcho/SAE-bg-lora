# 배경 영상 LoRA 2종 모델 문서

## 1. 개요

〈비운 이후 스튜디오〉의 실시간 생성 영상(배경 영상)에 작품 고유의 화풍을 입히기 위해 학습한 LoRA 2종입니다. 같은 학습 데이터와 캡션으로, 영상 생성 모델(Wan2.1 1.3B, LongLive가 쓰는 기반 모델)용과 이미지 생성 모델(FLUX.2 klein 4B)용을 각각 만들었습니다.

| 항목 | sae_bg_wan13b_v1 | sae_bg_klein4b_v1 |
|---|---|---|
| 기반 모델 | Wan2.1-T2V-1.3B (Wan-AI) | FLUX.2-klein-base-4B (Black Forest Labs) |
| 쓰는 곳 | 실시간 생성 영상 v0.4(LongLive 스트리밍 영상 생성). 전시 운용 | 마디 단위 이미지 생성(klein live) 비교 시험, 프롬프트 뱅크 미리보기 |
| 파일 | `sae_bg_wan13b_v1.safetensors` 87,564,552바이트 | `sae_bg_klein4b_v1.safetensors` 92,426,696바이트 |
| 학습 완료 | 2026.10.25 (3,000스텝, 약 21분) | 2026.10.26 (3,000스텝, 약 2시간 30분) |
| 학습 장비 | RTX 4090 PC | R5080(RTX 5080 PC) |
| 트리거 | `sae_bg`, `src_kr`, `src_bp` | 같음 |
| 라이선스 | CC BY-NC-SA 4.0 (9절) | 같음 |

## 2. 작품 안에서의 역할과 전체 구성

![〈비운 이후 스튜디오〉 1차년도 프로토타입 구성. 주황 칸이 이 문서의 대상입니다.](images/system.png)

- 생성 영상은 작품의 배경 영상입니다. FUNCTION ENGINE이 보내는 신호(섹션·트랙 전환, 누름, 박·마디·에너지)에 맞춰 프롬프트가 바뀌고, LoRA는 그 프롬프트가 어떤 화면으로 나오는지의 화풍을 정합니다.
- 두 계열의 이미지(서울을 다룬 작가 아카이브 생성 이미지, 추상 모션 그래픽)를 함께 학습해, 프롬프트에서 두 계열의 비율(30:70~70:30)을 바꾸며 언제나 섞인 화면을 만들도록 했습니다.
- 교부신청서는 LoRA 학습 데이터를 「시뮬레이션 환경에서 절차적으로 생성된 데이터셋」으로 적었으나, 생성 영상의 역할을 배경 영상으로 정함에 따라 아래 3절의 데이터로 학습했습니다. 시뮬레이션 절차 생성 데이터셋은 로봇 정책·접촉 판별용(VLA·VLM 데이터셋 v0)으로 따로 구축했습니다. 이 차이는 실적보고서에 적었습니다.

## 3. 학습 데이터

| 구분 | 장수 | 크기 | 내용 |
|---|---:|---|---|
| `src_kr` | 180 | 1456×816 | 작가 아카이브 생성 이미지(2023, 한국 사회 주제 10가지 × 18장: 기후, 문화, 디지털, 교육, 소득, 남북, 정치, 인구, 부동산, 청년) |
| `src_bp` | 108 | 1280×720 | 외부 작가 Beeple(Mike Winkelmann)이 Creative Commons로 공개한 VJ 클립 28개에서 뽑은 프레임 |

- 캡션은 트리거로 시작합니다. `src_kr`: `sae_bg, src_kr, cinematic film still, Seoul, ...` / `src_bp`: `sae_bg, src_bp, abstract motion graphics, ...`
- 인물 사진, 인간 안무 영상, 개인을 식별할 수 있는 자료는 쓰지 않았습니다.
- 학습 이미지 자체는 이 저장소에 넣지 않았습니다. 캡션 목록과 데이터셋 설정은 실시간 생성 영상 저장소의 `training/`에 있습니다.
- `src_bp`의 원 클립은 출처 표기 조건(Creative Commons)으로 공개된 자료이며, AI 학습 허용 여부를 따로 밝힌 문구는 없습니다. 출처를 밝히고 비상업 조건으로 공개합니다.

## 4. 학습 설정

학습 도구는 AI Toolkit(ostris/ai-toolkit, MIT)입니다.

| 설정 | sae_bg_wan13b_v1 | sae_bg_klein4b_v1 |
|---|---|---|
| 방식 | LoRA, rank 32, alpha 32 | LoRA, rank 32, alpha 32 |
| 정밀도·양자화 | BF16 | BF16, 변환기·텍스트 인코더 qfloat8, Low VRAM |
| 스텝 | 3,000 (500마다 저장) | 3,000 (250마다 저장) |
| 최적화 | AdamW8bit, 학습률 1e-4, 배치 1 | AdamW8bit, 학습률 1e-4, 가중치 감쇠 1e-4, 배치 1 |
| timestep | sigmoid | weighted |
| 해상도 버킷 | 512(16:9 이미지는 약 672×384) | 512, 768 |
| 반복(src_kr : src_bp) | 3 : 3 (실효 540 : 324) | 3 : 5 (실효 540 : 540) |
| 기타 | 잠재 캐시, 뒤집기 끔, 캡션 드롭아웃 0.05 | 잠재 캐시, 텍스트 임베딩 캐시, 뒤집기 끔 |

## 5. 결과와 평가

- sae_bg_wan13b_v1
  - 체크포인트(500~3,000스텝) 샘플을 비교해 작가가 최종(3,000스텝)을 골랐습니다. src_kr은 스텝이 오를수록 필름 스틸 색조와 군중 밀도가 강해지고, src_bp는 단순한 네온 선에서 각진 기하 구성으로 바뀌었습니다.
  - LongLive에 붙였을 때 300개 층에 병합되고(로드 0.33초), RTX 4090, 640×320에서 초당 11.8~12.0프레임으로 LoRA가 없을 때(10.6)보다 느려지지 않았습니다. 강도 0.6~1.6 사이 체감 차이가 없어 1.0을 씁니다.
  - R5080 실행(실시간 생성 영상 v0.2, 31분): 초당 약 11.9프레임, VRAM 최대 13.54GB.
  - 학습 loss는 500스텝 구간 평균 0.127~0.137로 거의 평탄해 품질 지표가 되지 않았으며, 샘플과 실제 생성 화면으로 판단했습니다.
- sae_bg_klein4b_v1
  - 증류 모델(FLUX.2 klein 4B, 4스텝)에 직접 병합: 100개 모듈, 최대 상대 변화 2.6%, 0.31초.
  - R5080, 768×432 생성 평균 0.671초, VRAM 최대 8.53GB.

## 6. 사용 방법

- LongLive(실시간 생성 영상 v0.4): `sae_bg_wan13b_v1.safetensors`를 `C:\sae_gen\models\lora`에 두면 `--lora auto`가 찾아 붙입니다(강도 1.0, 영구 병합). 설치 파일은 작가의 Hugging Face 저장소(`youngkak/sae-bg-lora`)에서 받도록 만들어져 있으나, 가중치는 GitHub 저장소(https://github.com/youngkakcho/SAE-bg-lora)로 공개했으므로 여기서 받아 직접 복사합니다.
- FLUX.2 klein 4B: 실시간 생성 영상 저장소의 `scripts/prompt_bank/klein_lora.py`로 증류 모델(4스텝)에 직접 병합해 씁니다.
- 프롬프트: 세 트리거를 모두 앞에 두고, 서울 구절과 그래픽 구절을 비율대로 섞습니다(예: `sae_bg, src_kr, src_bp, cinematic film still, Seoul, abstract motion graphics, ...`). 120줄 혼합 프롬프트 뱅크가 실시간 생성 영상 저장소에 있습니다.

## 7. 학습과 생성 자료

![sae_bg_wan13b_v1 체크포인트별 샘플(같은 시드, 832×480 1프레임).](images/lora_wan_samples.jpg)

![AI Toolkit 학습 작업 화면(sae_bg_wan13b_v1, 3,000스텝 완료)과 체크포인트 목록.](images/lora_aitk.jpg)

![Scope의 LongLive 파이프라인에 sae_bg_wan13b_v1을 붙여 생성한 화면(그래픽 계열 프롬프트).](images/lora_scope.jpg)

![같은 화면에서 두 프롬프트(서울 장면, 추상 그래픽)를 섞어 생성한 결과(LoRA 강도 1.0).](images/lora_mix.jpg)

![실시간 생성 영상에서 저장한 프레임 모음(덩어리 번호 100~1,300).](images/lora_frames.jpg)

## 8. 한계

- 학습 데이터의 외부 클립(`src_bp`)에는 AI 학습 허용 문구가 없습니다. 출처를 밝히고 비상업 조건(CC BY-NC-SA 4.0)으로만 배포합니다.
- 캡션에 스타일 문구가 들어 있어, FLUX.2 klein 학습 권장(장면 내용 서술)과는 다릅니다. 2차년도에 캡션을 다시 쓰고 비교합니다.

## 9. 라이선스

- LoRA 가중치와 문서: CC BY-NC-SA 4.0(`LICENSE.md`). © 2026 SINMAECHE (a.k.a. Youngkak Cho), 비운 이후 스튜디오 / Studio After Empty.
- 기반 모델은 각자의 라이선스를 따릅니다: Wan2.1-T2V-1.3B(Apache 2.0), FLUX.2-klein-base-4B(Apache 2.0). 이 저장소에는 기반 모델을 넣지 않았습니다.
- 학습 데이터 `src_bp`: Beeple VJ 클립(Creative Commons, 출처 표기).

## 부록. 저장소 구조

```
SAE-bg-lora/
├── README.md                    모델 카드
├── LICENSE.md                   CC BY-NC-SA 4.0 전문
├── sae_bg_wan13b_v1.safetensors     Wan2.1 1.3B용
├── sae_bg_klein4b_v1.safetensors    FLUX.2 klein 4B용
├── configs/                     AI Toolkit 학습 설정 2개(실제 학습에 쓴 값)
└── docs/
    ├── ARCHITECTURE.md          이 문서
    └── images/
```
