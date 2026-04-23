# 🏥 임상시험 성공 예측 통합 플랫폼 (Clinical Trial Predictor)

본 프로젝트는 **HINT(Deep Learning)** 모델과 **ML(Logistic Regression / XGBoost)** 모델을 결합하여  
임상시험의 성공 가능성을 다각도로 분석하는 통합 예측 서비스입니다.

---

## ⚠️ 라이선스 안내 (Attribution & License)

`app_fastapi/` 폴더의 HINT 모델 코드는 아래 원본 레포지토리를 기반으로 합니다.

> **원본 레포**: [futianfan/clinical-trial-outcome-prediction](https://github.com/futianfan/clinical-trial-outcome-prediction)  
> **논문**: HINT: Hierarchical Interaction Network for Clinical Trial Outcome Prediction  
> **저자**: Tianfan Fu, Kexin Huang, Cao (Danica) Xiao, Lucas M. Glass, Jimeng Sun  
> **라이선스**: **Non-Commercial Use Only** (학술 연구 및 비상업적 교육 목적에 한해 사용 가능)

본 프로젝트는 비상업적 포트폴리오 및 학습 목적으로 제작되었으며, HINT 모델을 FastAPI 백엔드로 래핑하여 Streamlit UI와 통합하였습니다.  
`app_streamlit/`의 데이터 전처리, ML 모델 학습, SHAP 분석 코드는 직접 개발한 코드입니다.

---

## 📂 프로젝트 구조

```
Clinical-Trial-Prediction-App/
│
├── app_fastapi/                        # HINT 딥러닝 모델 기반 FastAPI 백엔드
│   ├── app.py                          # FastAPI 서버 (예측 API 엔드포인트)
│   ├── HINT/                           # HINT 모델 원본 코드 (출처: futianfan)
│   │   ├── model.py
│   │   ├── dataloader.py
│   │   ├── icdcode_encode.py
│   │   ├── molecule_encode.py
│   │   ├── protocol_encode.py
│   │   └── ...
│   ├── save_model/                     # 사전 학습된 모델 가중치
│   │   ├── phase_I.ckpt
│   │   ├── phase_II.ckpt
│   │   ├── phase_III.ckpt
│   │   └── admet_model.ckpt
│   ├── benchmark/                      # 데이터셋 전처리 스크립트
│   ├── requirements.txt
│   └── conda.yml
│
├── app_streamlit/                      # ML 모델 기반 Streamlit 프론트엔드 (직접 개발)
│   ├── merge_app.py                    # HINT + ML 통합 메인 앱
│   ├── app.py                          # ML 단독 앱
│   ├── Preprocessing/                  # 데이터 전처리 및 모델 학습 노트북
│   │   ├── EDA/                        # 탐색적 데이터 분석
│   │   ├── df_*.ipynb                  # 각 테이블별 전처리
│   │   ├── model_logreg.ipynb
│   │   ├── model_xgb.ipynb
│   │   └── shap.ipynb
│   ├── results/                        # 모델 성능 결과 및 시각화
│   │   ├── model_logreg/
│   │   ├── model_xgb/
│   │   └── shap_outputs/
│   ├── models/                         # 학습된 ML 모델 파일 (.pkl, .joblib)
│   └── requirements_ml.txt
│
└── README.md
```

---

## 🛠 Tech Stack

| 분류 | 기술 |
|------|------|
| 백엔드 API | FastAPI, Uvicorn |
| 프론트엔드 | Streamlit |
| 딥러닝 (HINT) | PyTorch, HuggingFace Transformers |
| 머신러닝 | Scikit-learn (Logistic Regression), XGBoost |
| 모델 해석 | SHAP |
| 데이터 처리 | Pandas, NumPy |
| 시각화 | Matplotlib, Seaborn |
| 데이터 출처 | AACT (ClinicalTrials.gov) |

---

## ✨ 주요 기능

### 🤖 1. HINT 모델 (Deep Learning)
- 임상시험 프로토콜 텍스트, 타겟 질병(ICD-10 코드), 약물 분자 구조(SMILES)를 계층적 융합 분석
- Phase I / II / III 각 단계별 사전 학습 모델 제공
- FastAPI 서버를 통해 REST API로 호출 가능

### 📊 2. ML 모델 (Logistic Regression / XGBoost)
- AACT(ClinicalTrials.gov) 데이터베이스 기반 직접 전처리 및 학습
- 임상 설계 특성 변수 (Phase, Allocation, Masking, 등록 수, 기간 등) 입력
- Youden's J 기반 최적 임계값 적용

### 🔍 3. SHAP 해석
- 각 변수별 예측 기여도 시각화 (Bar Plot, Summary Plot, Waterfall Plot)
- 성공/실패 케이스별 SHAP Waterfall 비교

### 💬 4. 통합 Streamlit UI
- HINT 모델과 ML 모델을 사이드바에서 선택하여 전환
- 직접 임상 설계 데이터를 입력하여 실시간 예측 및 시뮬레이션

---

## 🚀 실행 방법

본 프로젝트는 **두 개의 가상환경**이 필요합니다.

### 1. 백엔드 (FastAPI + HINT 모델)

```bash
# 가상환경 생성 (Python 3.7 필수)
conda create -n hint_env python=3.7
conda activate hint_env
conda install -c rdkit rdkit
pip install -r app_fastapi/requirements.txt

# 서버 실행
cd app_fastapi
uvicorn app:app --reload --port 8000
```

API 문서 확인: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

### 2. 프론트엔드 (Streamlit + ML 모델)

```bash
# 가상환경 생성 (Python 3.11 권장)
conda create -n ct_study python=3.11
conda activate ct_study
pip install -r app_streamlit/requirements_ml.txt

# 앱 실행
cd app_streamlit
streamlit run merge_app.py
```

> HINT 예측 기능을 사용하려면 백엔드 서버(`http://127.0.0.1:8000`)가 먼저 실행 중이어야 합니다.

---

## 📈 ML 모델 성능

AACT(ClinicalTrials.gov) 데이터 기반 임상시험 완료 여부 이진 분류 (테스트셋: 55,753건)  
Youden's J 기반 최적 임계값 적용 기준

| 모델 | ROC-AUC | Accuracy | F1 (weighted) | Precision (class 1) | Recall (class 1) |
|------|---------|----------|----------------|----------------------|------------------|
| Logistic Regression | **0.860** | 0.85 | 0.86 | 0.95 | 0.88 |
| XGBoost | **0.885** | 0.83 | 0.85 | 0.95 | 0.85 |

> class 1 = 임상시험 완료(성공), class 0 = 중단/실패  
> 상세 결과는 `app_streamlit/results/` 폴더의 classification report 및 ROC curve 참조

---

## 📞 HINT 원본 문의

HINT 모델 자체에 대한 문의는 원저자에게 연락하세요.  
📧 futianfan@gmail.com  
🔗 [원본 GitHub](https://github.com/futianfan/clinical-trial-outcome-prediction)
