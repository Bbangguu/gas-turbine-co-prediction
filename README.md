# 가스터빈 운전 센서를 활용한 CO 농도 예측

UCI **Gas Turbine CO and NOx Emission Data Set**의 2011~2015년 자료로 CO 농도를 예측하는 기계학습 회귀 프로젝트입니다.

## Google Colab 실행 방법

**실행 환경:** Google Colab (Python 3, 인터넷 연결 필요)

1. [Google Colab에서 노트북 열기](https://colab.research.google.com/github/Bbangguu/gas-turbine-co-prediction/blob/main/gas_turbine_co_prediction.ipynb)
2. 상단 메뉴에서 **런타임 → 모두 실행**을 선택합니다.
3. 첫 번째 셀에서 GitHub 저장소를 다운로드하고, 두 번째 셀에서 `data` 폴더의 CSV 파일을 자동으로 불러옵니다.
4. 모든 셀의 실행이 완료되면 마지막 셀에서 최종 예측 결과를 확인할 수 있습니다.

**데이터 폴더:** `/content/gas-turbine-co-prediction/data/`

**데이터 구성**
- `gt_2011.csv` ~ `gt_2013.csv`: 학습
- `gt_2014.csv`: 검증
- `gt_2015.csv`: 테스트

별도의 Google Drive 연결이나 데이터 파일 업로드는 필요하지 않습니다.

**주의:** 처음부터 순서대로 실행해야 하며, GridSearchCV 학습에는 시간이 걸릴 수 있습니다.

## GitHub 파일 구성

```text
gas-turbine-co-prediction/
├── README.md
├── requirements.txt
├── gas_turbine_co_prediction.ipynb
└── data/
    ├── gt_2011.csv
    ├── gt_2012.csv
    ├── gt_2013.csv
    ├── gt_2014.csv
    └── gt_2015.csv
```

## 실험 내용

- 입력: 주변 환경·터빈 출력 4개 변수(`TEY`, `AT`, `AP`, `AH`), 또는 이들과 운전 관련 변수 5개(`AFDP`, `GTEP`, `TIT`, `TAT`, `CDP`)를 합친 9개 변수
- 예측 대상: 일산화탄소 농도 `CO`
- 학습(2011~2013), 검증(2014), 테스트(2015) 연도별 분리
- 모델: Linear Regression, Random Forest, CatBoost
- 온도 차이 특성공학: `TIT - TAT`를 추가하거나 기존 `TIT`를 대체
- GridSearchCV: `PredefinedSplit`으로 2014년 검증 기간 고정, 최적 모델은 2011~2014년 데이터로 재학습
- 평가 지표: MAE(낮을수록 좋음), RMSE, R² 및 고농도 구간 MAE

## 기존 Colab 실행에서 확인한 결과

| 모델 | 4개 입력: 2014년 MAE | 9개 입력: 2014년 MAE |
| --- | ---: | ---: |
| Linear Regression | 1.0177 | 0.9190 |
| Random Forest | 0.8710 | 0.8611 |
| CatBoost | 0.8379 | 0.8660 |

- CatBoost의 `TIT`를 온도 차이로 대체한 2014년 MAE: **0.6998**
- GridSearchCV 최적 파라미터: **depth=6, iterations=300, learning_rate=0.03**
- GridSearchCV 검증 MAE: **0.5957**
- 2015년 최종 테스트: **MAE 1.0454 / RMSE 1.5962 / R² 0.4898**

위 수치는 Colab에 기록되어 있던 실행 결과를 기준으로 작성했습니다.

## 데이터 출처

[UCI Machine Learning Repository – Gas Turbine CO and NOx Emission Data Set](https://archive.ics.uci.edu/dataset/551/gas+turbine+co+and+nox+emission+data+set)
