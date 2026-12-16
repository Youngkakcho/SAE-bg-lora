---
license: cc-by-nc-sa-4.0
base_model:
- Wan-AI/Wan2.1-T2V-1.3B-Diffusers
- black-forest-labs/FLUX.2-klein-base-4B
tags:
- lora
- art
- video
library_name: ai-toolkit
---

# sae_bg LoRA v1 · 비운 이후 스튜디오 배경 영상 LoRA 2종

비운 이후 스튜디오 / Studio After Empty · by SINMAECHE (a.k.a. Youngkak Cho)

![sae_bg_wan13b_v1 체크포인트별 샘플](docs/images/lora_wan_samples.jpg)

〈비운 이후 스튜디오〉의 실시간 생성 배경 영상에 쓰는 LoRA 2종입니다. 서울을 다룬 작가 아카이브 생성 이미지(src_kr 180장)와 추상 모션 그래픽 프레임(src_bp 108장)을 함께 학습해, 두 계열이 섞인 화면을 만듭니다. 2026 아트코리아랩 AI-창제작(고도화) 1차년도 결과물입니다.

| 파일 | 기반 모델 | 크기 | 쓰는 곳 |
|---|---|---:|---|
| `sae_bg_wan13b_v1.safetensors` | Wan2.1-T2V-1.3B | 87,564,552 B | LongLive 1.3B 실시간 영상(전시 운용) |
| `sae_bg_klein4b_v1.safetensors` | FLUX.2-klein-base-4B | 92,426,696 B | FLUX.2 klein 4B 마디 단위 이미지(비교 시험) |

- SHA-256: `sae_bg_wan13b_v1` 8faca7307bcfcf1394c38300b7d236b8b8176352ada48f9ecacb6568fa5faa1a / `sae_bg_klein4b_v1` 1d28558c1fe4c96ec41f3db8d45449ad1a0cd0d84d995f7359f51eb698ff8d2b
- 트리거: `sae_bg`, `src_kr`, `src_bp`. 예: `sae_bg, src_kr, src_bp, cinematic film still, Seoul, abstract motion graphics, ...`
- 학습: AI Toolkit, LoRA rank 32 · alpha 32, 3,000스텝, 학습률 1e-4. 실제 설정은 `configs/`
- 사용: 실시간 생성 영상 프로그램 v0.4(SAE-realtime-generative-video)의 `TUTORIAL.md`. 가중치는 이 저장소에서 받아 `C:\sae_gen\models\lora`에 복사

## 문서

- [모델 문서](docs/ARCHITECTURE.md): 역할, 학습 데이터, 학습 설정, 결과와 평가, 사용 방법, 한계

## 라이선스

[CC BY-NC-SA 4.0](LICENSE.md) · © 2026 SINMAECHE (a.k.a. Youngkak Cho). 학습 데이터 src_bp는 Beeple(Mike Winkelmann)이 Creative Commons로 공개한 VJ 클립의 프레임이며, AI 학습 허용 여부를 따로 밝힌 문구는 없습니다.
