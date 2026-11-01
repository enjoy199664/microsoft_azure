# Azure Predictive Maintenance — Survival Analysis of Component Defects

Microsoft Azure 서버 장비에서 **부품 결함이 발생하기까지 걸리는 시간에 어떤 변수가 영향을 주는지** 확인하고, 기계 모델마다 시간이 지남에 따라 결함이 발생하는 양상이 다른지도 추가 검증한다. 

> 세부 테이블 설계, Cox/Weibull/AFT 결과 전체, 경쟁위험 분석 상세, 분석 설계 변경 내역은 [docs/DETAILED_ANALYSIS.md](docs/DETAILED_ANALYSIS.md) 참고

---

## 핵심 결과

### 부품별 결함 양상 (Kaplan-Meier)

| 부품 | 360일 시점 생존확률 | 결함 발생 기계 | 중도절단 |
|---|---|---|---|
| comp1 | 15% | 85대 | 15대 |
| comp2 | 8% | 92대 | 8대 |
| comp3 | 67% | 33대 | 67대 |
| comp4 | 51% | 49대 | 51대 |

- comp1, comp2는 대부분의 기계에서 결함이 발생했고, comp3, comp4는 절반 이상이 관측 기간 내내 버팀. comp3, comp4는 약 150일 이후 곡선이 거의 평평해져, 그때까지 버틴 기계는 이후에도 잘 고장나지 않음
- **기계 모델 간 결함까지 걸리는 시간의 차이는 comp1, comp2, comp4에서 확인되지 않음** (log-rank p = 0.23 / 0.54 / 0.19). comp3 결함은 model1, model2에서만 발생

### 결함 시간에 영향을 주는 변수 (Cox 비례위험 모형, 기계 모델로 층화)

| 부품 | 위험을 높이는 변수 | 위험을 낮추는 변수 |
|---|---|---|
| comp1 | 평균 volt (1 증가당 약 +50%, **비례위험 가정 위반**) | 에러 종류 수 (-68%) |
| comp2 | - | 평균 rotate (-19%), 에러 종류 수 (-68%) |
| comp3 | 평균 vibration (약 7.8배), 평균 pressure (+76%) | 에러 종류 수 (-73%) |
| comp4 | 평균 vibration (약 23.5배), 사용 연수 (1년당 +33%) | 에러 종류 수 (-62%) |

- comp3, comp4의 vibration은 방향은 확실하지만 **신뢰구간이 매우 넓음** (comp3 2.3~26.3, comp4 7.6~73.0) → 크기는 불확실
- Cox에서 유의했던 변수 대부분이 AFT 모형에서도 같은 방향으로 유의 (AFT에서만 유의한 변수: comp2의 vibration·volt, comp3의 기계 모델 번호)
- **에러 종류가 많을수록 결함 위험이 줄어드는 반직관적 결과가 모든 부품에서 나옴** — 원인 단정은 어려움(한계 참고)

### 시간에 따른 결함 위험 (Weibull)

| 부품 | rho | 95% 신뢰구간 | 해석 |
|---|---|---|---|
| comp1 | 0.70 | 0.57 ~ 0.82 | 초반에 위험이 몰리고 시간이 갈수록 줄어듦 |
| comp2 | 0.86 | 0.71 ~ 1.00 | 1보다 작은 경향이지만 경계선 (p = 0.06) |
| comp3 | 0.42 | 0.29 ~ 0.56 | 초반에 위험이 크게 몰림 |
| comp4 | 0.49 | 0.37 ~ 0.62 | 초반에 위험이 크게 몰림 |

### 첫 결함이 어느 부품에서 나는가 (경쟁위험 CIF, 360일 기준)

- 첫 결함 부품 비율: comp1 39%, comp2 31%, comp3 13%, comp4 15% (결함 없음 2%) — **comp1이 가장 많지만 압도적이지는 않음**
- 첫 결함까지 걸린 일수의 중앙값은 19.5일, 기계의 75%가 49일 안에 첫 결함을 겪음

| 기계 모델 | comp1 | comp2 | comp3 | comp4 |
|---|---|---|---|---|
| model1 (16대) | 31.3% | 18.8% | 31.3% | 18.8% |
| model2 (17대) | 5.9% | 35.3% | 47.1% | 11.8% |
| model3 (35대) | 42.9% | 37.1% | 0% | 17.1% |
| model4 (32대) | 56.2% | 28.1% | 0% | 12.5% |

→ **모델별로 약점 부품이 뚜렷하게 다름**: model4는 comp1, model2는 comp3·comp2, model1은 비교적 고르게 분포. model3·model4는 comp3 결함이 한 건도 없음

## 데이터

**Azure Predictive Maintenance** — [Kaggle 링크](https://www.kaggle.com/datasets/arnabbiswas1/microsoft-azure-predictive-maintenance)

기계 100대의 2015년 1년치 기록(센서, 에러, 정비, 고장). 원본 테이블 5개(`PdM_machines`, `PdM_telemetry`, `PdM_errors`, `PdM_failures`, `PdM_maint`)에서 분석용 테이블을 직접 설계했습니다.

| 분석 테이블 | 용도 | 핵심 컬럼 |
|---|---|---|
| comp1 ~ comp4 | 부품별 생존분석 (기계 100대 전체 1행씩) | day(첫 결함까지 일수, 없으면 360), is_defected, model, age, 센서 평균 4종, 에러 종류 수 |
| comp_risk | 경쟁위험 분석 | days_till_first_defect, status(0=중도절단, 1~4=첫 결함 부품), model |

컬럼 상세 설명은 [docs/DETAILED_ANALYSIS.md](docs/DETAILED_ANALYSIS.md)에 정리되어 있습니다.

## 파일 구성

| 파일 | 내용 |
|---|---|
| `00_data_to_google_console.ipynb` | CSV 5개를 Cloud Storage를 거쳐 BigQuery로 적재 |
| `01_SQL.txt` | BigQuery 분석 테이블 생성 쿼리 |
| `02_Survival_analysis.ipynb` | Kaplan-Meier, Cox, Weibull, AFT 분석 |
| `03_competing_risk.ipynb` | 경쟁위험(CIF) 분석 |

## 분석 흐름

1. 데이터 정제와 분석 테이블 생성을 위해 CSV 파일을 BigQuery로 적재
2. BigQuery에서 기계 100대 전체를 대상으로 분석 테이블 5개 생성 (부품별 4개, 경쟁위험 1개). 관측 기간(360일)과 타깃 변수도 SQL에서 부여
3. Kaplan-Meier 생존곡선으로 부품별 생존확률을 확인하고, log-rank 검정으로 기계 모델별 차이 확인
4. Cox 비례위험 모형(기계 모델로 층화)으로 결함 시간에 영향을 주는 변수 추출
5. 비례위험 가정을 점검하고, comp1은 volt를 4분위로 나눠 층화한 모형으로 추가 확인
6. Weibull 모형 적용 전 log-log 그래프로 적합성을 확인한 뒤, 시간에 따른 결함 위험의 증감 확인
7. AFT 모형으로 Cox에서 유의했던 변수가 AFT에서도 유의한지, 결함까지 걸리는 시간을 늘리는지 줄이는지 확인
8. 경쟁위험 분석(CIF)으로 첫 결함이 어느 부품에서 나는지, 기계 모델별로 다른지 확인

## 분석 설계 오류를 발견하고 처음부터 다시 한 과정

처음에는 결함이 발생한 기계만 추출해 분석 테이블을 만들고 중도절단일(150일/75일)을 나중에 지정했습니다. 그런데 이 방식은 **결함이 없던 기계가 데이터에서 빠져 생존시간이 짧은 쪽으로 쏠리는 구조**였고, 경쟁위험 테이블에서는 첫 결함 부품을 부품명 알파벳순으로 뽑아 **실제 첫 결함과 다르게 라벨링**되는 오류도 있었습니다. 이를 발견하고 분석 테이블을 기계 100대 전체에서 시작하도록 다시 설계(관측 기간 360일 고정, 결함 없으면 중도절단)한 뒤 전체 분석을 재수행했습니다. 

**설계 수정 이후 다시 한 과정은 notebooks_corrected, 설계 수정 전 괴정은 notebooks 폴더를 참고합니다. 코드에서 다른점이 없으나, 셀 결과에서 차이점이 있습니다**

| 분석 | 기존 | 현재 |
|---|---|---|
| 경쟁위험 CIF | 75일 기준 첫 결함이 comp1일 확률 79%로 압도적 | 360일 기준 comp1 39%로 압도적이지 않음 |
| Weibull rho | comp3, comp4가 1과 차이 없음 | 4개 부품 모두 1 미만 (comp2는 경계선) |
| comp4 Cox | 사용 연수 무관 | 사용 연수 1년당 위험 33% 증가 (새로 유의) |

전체 결과 변화는 [docs/DETAILED_ANALYSIS.md](docs/DETAILED_ANALYSIS.md)에 정리했습니다.

## 결론 및 한계

부품마다 결함 양상이 크게 달랐고(360일 시점 생존확률 8~67%), vibration이 높을수록 comp3·comp4의 위험이 크게 높아졌으며, 결함 위험은 모든 부품에서 시간이 갈수록 줄어드는 형태였습니다(comp2는 경계선). 첫 결함 부품은 기계 모델마다 뚜렷하게 달라 모델별 약점의 차이를 확인했습니다. 다만 다음 한계를 감안해야 합니다.

- **반직관적인 에러 종류 수 효과**: 에러 종류가 많을수록 위험이 줄어드는 결과가 모든 부품에서 나왔습니다. 에러 종류 수와 센서 평균을 결함 시점(없으면 관측 종료)까지 집계했기 때문에 **오래 버틴 기계일수록 에러 종류가 쌓이기 쉬운 구조**의 영향일 수 있고, 데이터에 없는 외부 요인일 수도 있어 원인을 단정할 수 없습니다.
- **비례위험 가정 위반**: comp1의 volt(p < 0.01), comp4의 사용 연수(p = 0.017)와 에러 종류 수(p = 0.049)는 가정을 위반해 해석에 주의가 필요합니다.
- **표본이 작음**: 기계 100대, comp3 결함은 33건뿐이라 vibration 위험비의 신뢰구간이 매우 넓습니다.
- **comp3의 모델 비교 한계**: model3, model4에 comp3 결함이 없어 모델 간 비교(log-rank p < 0.001)는 의미가 없고, AFT의 기계 모델 계수도 이 때문에 나온 결과입니다.
- **Weibull scale 불안정**: comp3, comp4는 절반 이상이 중도절단이라 scale 값이 관측 기간을 한참 벗어나게 추정되었으나 rho 해석에는 영향이 크지 않습니다.

## 프로젝트 구조

```
azure-pdm-survival/
├── README.md
├── requirements.txt
├── .gitignore
├── docs/
│   └── DETAILED_ANALYSIS.md      # 테이블 설계, Cox/Weibull/AFT/CIF 전체 결과, 설계 변경 내역
├── 01_sql/
│   └── 01_SQL.txt
├── notebooks/
│   ├── 00_data_to_google_console.ipynb
│   ├── 02_Survival_analysis.ipynb
│   └── 03_competing_risk.ipynb
```
