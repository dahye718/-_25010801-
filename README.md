# 소득·대출 정보 기반 채무불이행 예측

기계학습실습 개별 프로젝트 — 강다혜

대출자의 소득·신용 정보와 대출 조건을 이용하여
채무불이행 여부를 분류합니다.
전처리, 모델 비교, 그리드서치, Voting을 적용했습니다.

## 파일 구성

- baseline.ipynb: 초기 로지스틱 회귀 실험
- main.ipynb: 전처리·모델 비교·튜닝·Voting·최종 평가
- data.csv: 원본 데이터

## 데이터

- 출처: https://www.kaggle.com/datasets/laotse/credit-risk-dataset
- 신용정보를 모사한 데이터이며 라이선스는 CC0입니다.
- 32,581행, 입력 11개, 정답 1개, 약 1.80MB
- 정답: loan_status — 0 정상 상환 / 1 채무불이행

## Google Colab 실행 방법

1. main.ipynb와 data.csv를 다운로드합니다.
2. https://colab.research.google.com/ 에 접속합니다.
3. 파일 → 노트북 열기 → 업로드에서 main.ipynb를 엽니다.
4. 왼쪽 파일 메뉴에서 data.csv를 업로드합니다.
   기본 폴더인 /content에 두고 파일명은 변경하지 않습니다.
5. 런타임 → 모두 실행을 선택합니다.
6. 마지막 셀에서 튜닝한 GB와 Voting의 테스트 결과를 확인합니다.

GPU와 Google Drive 연결은 필요하지 않습니다.
baseline.ipynb도 같은 방법으로 독립 실행할 수 있습니다.
런타임 초기화 후에는 data.csv를 다시 업로드해야 합니다.

## 실행 환경

Python 3, pandas, NumPy, Matplotlib, scikit-learn을 사용합니다.
Colab 기본 환경에서 실행하며, 라이브러리가 없다면 다음을 실행합니다.

%pip install pandas numpy matplotlib scikit-learn

## 결과

- 튜닝한 GB: 테스트 정확도 0.9340, F1 0.8261
- 튜닝한 Voting: 테스트 정확도 0.9331, F1 0.8222

상세 실험 과정과 한계는 노트북 및 발표 자료에 정리했습니다.