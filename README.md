# Materials_HZO_Analysis

HZO(Hafnium Zirconium Oxide) 강유전체 공정-물성 데이터 분석 프로젝트

## 개요

문헌 기반 HZO 강유전체 데이터(2,282건)를 대상으로, 비지도학습과 설명 가능한 ML 기법을 활용하여 공정 변수와 성능 지표 간의 관계를 분석합니다.

## 종속변수 (4종)

| 변수 | 설명 | 최적화 방향 |
|------|------|-------------|
| Pr (uC/cm²) | 잔류분극 | 최대화 |
| Ec (MV/cm) | 항전계 | 최소화 |
| Endurance (log10 cycles) | 내구성 | 최대화 |
| Leakage (log10 A/cm²) | 누설전류 | 최소화 |

## 독립변수 (52개, 공정 단계별)

| 공정 단계 | 변수 수 |
|-----------|---------|
| 1. Substrate | 1 |
| 2. Bottom Electrode (BE) | 10 |
| 3. Ferro — Common | 8 |
| 3. Ferro — ALD | 11 |
| 3. Ferro — PVD | 7 |
| 4. Top Electrode (TE) | 11 |
| 5. Annealing | 4 |

## 분석 구성

### Part A. Unsupervised — 클러스터링 & 패턴 탐색
- **A-1.** 종속변수 4종 분포
- **A-2.** PCA + K-Means 클러스터링
- **A-3.** 클러스터별 종속변수 프로파일 (ANOVA 검정 포함)
- **A-4.** 클러스터별 공정 조건 비교
- **A-5.** Pareto Front — 시기별 기술 발전

### Part B. Explainable — 변수 중요도 & 효과 분석
- **B-1.** Feature Matrix 구성 (52개 변수)
- **B-2.** Random Forest Feature Importance (종속변수 4종)
- **B-3.** Feature Importance 히트맵
- **B-4.** Decision Tree 시각화
- **B-5.** SHAP 분석 — 변수별 영향 방향
- **B-6.** 공정 단계별 범주형 변수 vs 종속변수
- **B-7.** 공정 단계별 수치형 변수 vs 종속변수

## 실행 환경

```
pip install numpy pandas scikit-learn matplotlib seaborn shap koreanize-matplotlib openpyxl
```

## 데이터

보안상 실제 데이터 파일(`.xlsx`)은 포함되어 있지 않습니다. 노트북 실행을 위해서는 동일 디렉토리에 원본 Excel 파일이 필요합니다.

## 파일 구조

```
Materials_HZO_Analysis/
├── HZO_analysis_notebook.ipynb   # 메인 분석 노트북
└── README.md
```
