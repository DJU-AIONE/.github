<div align="center">

<img src="../assets/banner.png" alt="AIONE LAB Official Logo" width="220" />

# AIONE LAB

**대전대학교 컴퓨터공학과 AI 전공 연구실**  
*Artificial Intelligence Operation for Network and Energy · Since 2023*

<br />

[![Official Website](https://img.shields.io/badge/Official_Website-AIONE_LAB-0F172A?style=for-the-badge&logo=googlechrome&logoColor=38BDF8)](https://sites.google.com/view/aionelab/education?authuser=0)
[![Apply / Lab Info](https://img.shields.io/badge/Apply_%2F_Lab_Info-%EC%A7%80%EC%9B%90%EC%84%9C-2563EB?style=for-the-badge&logo=rocket&logoColor=white)](https://och7905.github.io/AIONE_LAB/)

</div>

---

## 🔬 연구실 소개 (About AIONE LAB)

**AIONE LAB**(*Artificial Intelligence Operation for Network and Energy*)은 **대전대학교 컴퓨터공학과 AI 전공 연구실**로, 단순한 이론 습득을 넘어 최신 SOTA(State-of-the-Art) 모델을 분석하고 독자적인 아키텍처를 설계·개선하는 **실전 중심 인공지능 연구실**입니다.

산업 현장, 의료, 미래 모빌리티 및 지능형 네트워크·에너지(IoT) 환경에 즉시 적용 가능한 융합 AI 솔루션을 연구하며, 학부연구생과 대학원생이 함께 성장할 수 있는 체계적인 연구 인프라를 제공합니다.

| 구분 | 세부 내용 |
| :--- | :--- |
| **지도교수** | **전승현 교수** (대전대학교 컴퓨터공학 · 사물인터넷 전공, `creemur@dju.kr`) |
| **연구실 위치** | 대전광역시 동구 대학로 62 대전대학교 **융합과학관 217호** (학생 연구실) / **330호** (교수 연구실) |
| **컴퓨팅 인프라** | 연구원 전원 **1:1 독립 GPU 클러스터 계정** 발급<br>• Workstation Server: `NVIDIA RTX PRO 6000 Blackwell (96GB VRAM)` / `Intel Xeon w5-3433` / `64GB ECC`<br>• Linux Cluster Server: `Dual NVIDIA RTX A4000` / `AMD EPYC 9124` / `128GB ECC` |
| **연구 및 성장 지원** | 1:1 선배 멘토링, 방학 집중 AI 세미나, KCI/SCIE 논문 투고 및 산학협력 R&D 프로젝트 수행 |

---

## 🧠 주요 연구 분야 (Research Areas)

AIONE LAB은 **AI, 컴퓨터 비전(Computer Vision), 멀티모달(Multimodal) 학습**을 기반으로 다음 핵심 트랙을 연구합니다.

| 연구 트랙 | 주요 연구 내용 | 핵심 키워드 |
| :--- | :--- | :--- |
| **1. AI 예지 보전**<br>*Predictive Maintenance* | 산업 설비 및 에너지 시스템 고장 사전 예측, 시계열 센서 데이터 기반 음향·진동 이상 탐지 및 설비 잔여 수명(RUL) 예측 | `Time-Series` `Anomaly Detection` `RUL Prediction` |
| **2. 의료 AI & 컴퓨터 비전**<br>*Medical AI & Vision* | 의료 영상(X-ray, CT, MRI) 판독 및 병변 분할, 생체 신호(ECG/PPG) 딥러닝 분석, 임상 의사결정 보조 시스템(CDSS) | `Computer Vision` `Medical Imaging` `Segmentation` `Bio-Signals` |
| **3. 자율주행 & 멀티모달**<br>*Autonomous Driving* | LiDAR·Radar·Camera 다중 센서 융합, 3D 객체 인식, 주행 경로 예측 및 실시간 엣지 임베디드 주행 제어 최적화 | `Multimodal` `Sensor Fusion` `3D Vision` `Path Planning` |
| **4. AI 플랫폼 & 엣지 최적화**<br>*Edge AI & MLOps* | GPU 클러스터 기반 분산 학습, 엣지 디바이스용 모델 경량화 및 실시간 IoT AI 서빙 파이프라인 구축 | `GPU Cluster` `TensorRT` `Pruning & Quantization` `MLOps` |

---

## 🤝 연구실 협업 규칙 (GitHub Collaboration Rules)

`DJU-AIONE` Organization 내 모든 저장소(Repository)는 투명하고 재현 가능한 연구 협업을 위해 아래 원칙을 준수합니다.

### 1. `main` 브랜치 직접 `push` 금지
- `main` 브랜치는 항상 **안정적이고 재현 가능한 코드 상태**를 유지해야 합니다.
- 사소한 수정이라도 `main` 브랜치에 직접 커밋·푸시하지 않습니다.

### 2. 작업 브랜치 생성 후 PR 및 코드 리뷰 진행
- 새로운 기능 개발, 실험, 버그 수정 시 반드시 목적에 맞는 작업 브랜치를 생성합니다.
  - 브랜치 네이밍 예시: `feat/model-architecture`, `exp/ablation-study`, `fix/dataloader-bug`, `docs/update-readme`
- 작업 완료 후 **Pull Request(PR)**를 생성하여 변경 사항과 실험 결과를 요약하고, **최소 1명 이상의 랩원 코드 리뷰(Code Review) 및 승인(Approve)**을 거쳐 `main`에 병합합니다.

### 3. Issues & README 문서화 원칙
- **GitHub Issues 활용:** 새로운 연구 아이디어, 실험 태스크, 버그 리포트는 Issue로 등록하여 진행 현황을 공유합니다.
- **README 문서화:** 모든 프로젝트 저장소의 `README.md`에는 **연구 목적, 개발 환경(Dependencies), 데이터셋 구조, 실행 및 재현 방법(How to Run)**을 반드시 명시합니다.

---

<div align="center">

**Interested in joining AIONE LAB?**  
학부연구생 및 대학원(석사/석박통합) 진학 문의는 [지원서 및 모집 안내 페이지](https://och7905.github.io/AIONE_LAB/)를 확인해 주세요.

</div>
