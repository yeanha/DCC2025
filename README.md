# [K-ICT, 2025] Data Creator Camp

## 📂 Dataset

본 프로젝트는 AI-Hub에서 제공하는 대기오염 배출원 공간분포 데이터를 기반으로 진행하였습니다.

- Sentinel-2 위성 이미지 (RGB, NIR)
- GEMS 월별 NO₂ 데이터
- Air Pollution 월별 대기오염 데이터 (NO₂, SO₂, CO)

[AI-Hub: 대기오염 배출원 공간분포 데이터](https://www.aihub.or.kr/aihubdata/data/view.do?currMenu=115&topMenu=100&dataSetSn=71805)

---

## 📊 Performance Summary

| 예선 | [Mission 1](https://github.com/yeanha/DCC2025/tree/d0f0bab93558a5e157221dcd7a2c8140e1eb25df/Mission1) | 굴뚝 위치 탐지 (Object Detection) | mAP@0.5 | **0.9941** |

| 예선 | [Mission 2](https://github.com/yeanha/DCC2025/tree/d0f0bab93558a5e157221dcd7a2c8140e1eb25df/Mission2) | 굴뚝 높이 추정 (Regression) | RMSE | **4.4457** |

| 예선 | [Mission 3](https://github.com/yeanha/DCC2025/tree/d0f0bab93558a5e157221dcd7a2c8140e1eb25df/Mission3) | 산업단지 영역 분할 (Semantic Segmentation) | mIoU | **0.9567** |

| 본선 | [Mission 4](https://github.com/yeanha/DCC2025/tree/d0f0bab93558a5e157221dcd7a2c8140e1eb25df/Mission4) | 다중모달 융합 (Multimodal Fusion) | mIoU | **0.9831** |

- 예선 산업단지 영역 분할 mIoU: 95.67%
- 본선 다중모달 융합 mIoU: 98.31%
- 예선 대비 본선 mIoU 차이: +2.64%p

※ 상기 성능 지표는 팀 전체의 실험 결과이며, 예선과 본선은 사용 데이터 및 모델 구조에 차이가 있습니다.

---

### Presentation

- [[예선 최종 발표 자료 (PDF)]](https://github.com/yeanha/DCC2025/blob/be996a5438ca46467030e228cda2a8ae68901e63/PPT/%EA%B0%99%EC%9D%B4DATA_%EC%98%88%EC%84%A0PPT.pdf)
  
- [[본선 최종 발표 자료 (PDF)]](https://github.com/yeanha/DCC2025/blob/be996a5438ca46467030e228cda2a8ae68901e63/PPT/%EA%B0%99%EC%9D%B4DATA_%EB%B3%B8%EC%84%A0PPT.pdf)


---
