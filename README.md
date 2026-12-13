# 신용카드 고객의 다음 달 연체 예측

고객 정보와 최근 6개월의 결제 기록으로 다음 달 연체 여부(0 = 정상, 1 = 연체)를 예측합니다.

## 파일 구성 (데이터 위치)

별도의 데이터 폴더 없이 모든 파일이 저장소 최상위 폴더에 있습니다.

| 파일 | 설명 |
| --- | --- |
| `credit_default.ipynb` | 전체 코드 (데이터 탐색, 전처리, 모델 학습, 성능 개선, 결과 비교) |
| `default of credit card clients.xls` | 데이터 (최상위 폴더) |

## 실행 방법 (Google Colab)

1. 아래 링크를 눌러 노트북을 Colab에서 엽니다. (Google 계정 로그인 필요)
   https://colab.research.google.com/github/dae0123/credit-default/blob/main/credit_default.ipynb
2. 상단 메뉴에서 **런타임 → 모두 실행**을 누릅니다.
3. "Google에서 작성하지 않은 노트북"이라는 경고가 뜨면 **무시하고 계속하기**를 누릅니다.

- 데이터는 코드가 이 저장소에서 바로 읽어오므로 **다운로드하거나 업로드할 필요가 없습니다.**
- 필요한 패키지(xlrd, catboost)는 노트북 안에서 설치합니다.
- 하이퍼파라미터 튜닝(GridSearchCV) 셀은 몇 분 정도 걸릴 수 있습니다.

## 데이터 출처

Yeh, I. (2009). Default of Credit Card Clients [Dataset]. UCI Machine Learning Repository.
https://doi.org/10.24432/C55S3H (CC BY 4.0)
