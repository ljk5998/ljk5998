# 같은 교통량으로 두 신호 운영안을 비교한 방법

시흥시 교통관제 시제품을 만든 팀에서 저는 신호 운영안을 비교하는 Python 모형, 현장 자료 대조 코드와 테스트를 추가했습니다. 둔대교차로 자료로 실험해 보니 **어느 방향의 차량이 어느 신호에 움직일 수 있는지**에 따라 통과 대수 차이의 부호까지 바뀌었습니다. [팀 시제품](https://github.com/ukj-luke/sisilji_traffic/blob/main/system/README.md) · [기여 커밋](https://github.com/ukj-luke/sisilji_traffic/commit/940649da3e55ed4a56b0a65b0458fe1a7db5b5c4)

## 두 방식에 같은 차량을 도착시켰다

신호 운영안마다 차량을 새로 생성하면 도착 시각의 차이가 신호 효과에 섞입니다. 그래서 2024년 3월 29일 둔대교차로에서 관측한 15분 단위 방향별 통과 대수를 유지하고, 구간 안의 도착 시각을 생성해 두 방식에서 함께 썼습니다.

오전 7–8시 자료로 같은 출발 대기열을 만든 뒤, 8–9시 한 시간 동안 고정 신호와 직전 주기의 관측에 따라 녹색 시간을 조정하는 방식을 비교했습니다. 각 시나리오에서 난수 시드 42–61로 20쌍을 만들었습니다. [시뮬레이션 코드](https://github.com/ukj-luke/sisilji_traffic/blob/main/system/backend/dundae_case.py)

## 공개 자료에서 확인할 수 없는 조건을 바꿔 봤다

공개표에 있는 통과 대수와 신호 시간만으로는 각 신호에 어떤 이동 방향을 연결할지, 방향별로 몇 차로를 쓸지 확정하기 어려웠습니다. 표의 차이는 **자동 배분 통과 대수 − 고정 신호 통과 대수**입니다. 양수면 모형에서 자동 배분 쪽이 더 많은 차량을 통과시켰습니다.

| 가정 | A에서 바꾼 조건 | 한 시간 평균 차이 | 95% 신뢰구간 |
| --- | --- | ---: | ---: |
| A | 기준 신호 배정과 차로 수 | −178.65대 | [−186.07, −171.23] |
| B | 차로 수를 유지하고 두 신호 구간의 허용 방향을 맞바꿈 | +475.80대 | [+470.53, +481.07] |
| C | 신호 배정을 유지하고 두 방향의 차로 수를 각각 4개에서 3개로 줄임 | +4.70대 | [−0.28, +9.68] |
| D | 오전 7시대의 각 15분 통과량을 수용할 최소 차로 수를 방향별로 계산 | +75.70대 | [+68.77, +82.63] |

신뢰구간에는 각 15분 안에서 도착 시각을 다르게 뽑았을 때 생기는 변동만 들어갑니다. A와 B의 차이를 보면 현장 적용을 판단하려면 실제 신호별 허용 방향과 차로 수를 먼저 확인해야 합니다. 이 수치가 설명하는 범위는 네 가지 가정 아래의 시뮬레이션입니다. [원본 결과의 각 시나리오에서 paired.served 항목 보기](https://github.com/ukj-luke/sisilji_traffic/blob/main/system/data/dundae-results.json)

## 결과 재현

팀 저장소의 `c62876fc935ff34fe6032842017a7d835b2a452c` 버전에서 확인했습니다. 저장소 루트에서 Python 3.12로 실행하면 새 결과 파일을 만들고 공개 결과와의 일치 여부를 포함한 테스트 6개를 실행할 수 있습니다.

```sh
python -m system.backend.dundae_case --output dundae-recheck.json
python -m unittest discover -s system/backend/tests -p "test_dundae_case.py"
```

테스트는 구간별 도착 대수, 신호가 끝나는 경계 시각, 대기 차량과 통과 차량의 합계를 확인합니다. 별도로 만든 가상 교차로 평가에서는 세 운영안에 같은 차량 도착 기록을 적용해 대기 시간을 비교했습니다. [둔대교차로 테스트](https://github.com/ukj-luke/sisilji_traffic/blob/main/system/backend/tests/test_dundae_case.py) · [가상 교차로 평가](https://github.com/ukj-luke/sisilji_traffic/blob/main/system/backend/engine/evaluation.py) · [평가 테스트](https://github.com/ukj-luke/sisilji_traffic/blob/main/system/backend/tests/test_evaluation.py)
