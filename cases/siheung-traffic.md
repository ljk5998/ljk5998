시흥시 교통관제 시제품 · 팀 프로젝트

# 같은 차량이 도착해도 신호 운영안의 우열이 바뀔까?

신호 시간을 자동으로 배분하면 더 많은 차가 통과할지 확인했습니다. 둔대교차로 모형에서 차로 수와 차량 도착 기록을 그대로 두고 **어느 신호에 어느 방향의 차가 움직일 수 있는지**만 바꾸자, 자동 배분과 고정 신호의 우열이 뒤집혔습니다.

**제가 맡은 일**은 팀의 신호 제어기를 이용해 두 방식을 공정하게 비교하는 Python 모형과 테스트를 만들고, 결과를 React 화면에 연결하는 일이었습니다. 별도의 가상 교차로 평가와 관측 CSV 대조를 위한 FastAPI 기능도 구현했습니다.

[기여 커밋](https://github.com/ukj-luke/sisilji_traffic/commit/940649da3e55ed4a56b0a65b0458fe1a7db5b5c4) · [팀 시제품](https://github.com/ukj-luke/sisilji_traffic/blob/c62876fc935ff34fe6032842017a7d835b2a452c/system/README.md#현장-자료와-실험) · [결과 재현](#결과-재현)

![둔대교차로 모형에서 자동 배분의 한 시간 평균 통과 대수는 고정 신호보다 가정 A에서 178.65대 적고, B에서 475.80대 많았습니다.](figures/dundae-comparison.svg)

**B의 +475.80대는 B 안에서 두 운영안을 비교한 값입니다.** B의 자동 배분 통과 대수는 A의 자동 배분보다 오히려 164.90대 적었습니다. 신호 배정을 바꾸면 고정 신호의 통과 대수도 달라지기 때문에, 현장에서 476대를 더 통과시킬 수 있다고 해석할 수 없습니다.

## 어떤 차이가 결과를 바꿨나

[조사표](https://github.com/ukj-luke/sisilji_traffic/blob/c62876fc935ff34fe6032842017a7d835b2a452c/system/data/dundae-survey.json#L35-L49)에는 녹색 시간이 기록돼 있지만, 신호별로 허용되는 진행 방향을 확정하기 어려웠습니다. 그래서 2·8번 방향과 4·10번 방향에 배정한 **52초와 35초를 맞바꿔** 비교했습니다. 번호는 조사표의 진행 방향 코드입니다.

오전 8–9시 모형에 투입한 5,748대 중 2,012대가 8번 방향이었습니다. 이 방향의 변화를 따로 보니 전체 차이가 왜 뒤집혔는지 드러났습니다.

| 8번 방향 | 고정 녹색 | 자동 평균 녹색 | 통과 대수 차이 |
| --- | ---: | ---: | ---: |
| A · 기준 배정 | 52초 | 45.8초 | −215.95대 |
| B · 허용 방향 교환 | 35초 | 42.3초 | +291.10대 |

A에서 자동 배분은 이 방향의 녹색 시간을 줄였고 B에서는 늘렸습니다. 시작 대기열과 도착 대수가 같은 두 방식에서는 오전 9시에 남은 차량 수의 차이로도 통과 대수 차이를 확인할 수 있습니다. [방향별 집계 코드](https://github.com/ukj-luke/sisilji_traffic/blob/c62876fc935ff34fe6032842017a7d835b2a452c/system/backend/dundae_case.py#L191-L211) · [계산에 사용한 결과](https://github.com/ukj-luke/sisilji_traffic/blob/c62876fc935ff34fe6032842017a7d835b2a452c/system/data/dundae-results.json)

## 비교 조건을 어떻게 맞췄나

1. **도착 기록** — 2024년 3월 29일 조사표의 12개 방향별 15분 통과 대수를 모형의 도착 대수로 가정했습니다. 구간 안의 시각은 균등하게 무작위로 뽑아 두 방식에 같은 기록을 사용했습니다.
2. **출발 조건** — 각 가정에서 오전 7–8시를 고정 신호로 먼저 계산했습니다. 오전 8시의 대기열과 첫 신호 계획은 그 가정 안에서 두 방식이 공유합니다. 가정이 바뀌면 시작 대기열도 달라질 수 있습니다.
3. **비교** — 오전 8–9시의 180초 주기 20개를 계산했습니다. 자동 배분은 직전 주기까지 관측한 정보만 사용합니다. 시드 42–61에서 각각 자동 배분값과 고정 신호값의 차이를 구했습니다.

[도착 시각 생성](https://github.com/ukj-luke/sisilji_traffic/blob/c62876fc935ff34fe6032842017a7d835b2a452c/system/backend/dundae_case.py#L82-L100) · [두 방식의 공통 입력과 결과 집계](https://github.com/ukj-luke/sisilji_traffic/blob/c62876fc935ff34fe6032842017a7d835b2a452c/system/backend/dundae_case.py#L214-L245) · [시나리오 전환 화면](https://github.com/ukj-luke/sisilji_traffic/blob/c62876fc935ff34fe6032842017a7d835b2a452c/system/frontend/src/DundaeModel.tsx#L121-L146)

<details>
<summary><strong>차로 수를 바꾼 가정까지 포함한 전체 결과</strong></summary>

차이는 모두 자동 배분에서 고정 신호를 뺀 수치입니다. 평균 대기 차량 수는 한 시간 동안 줄을 서 있던 차량 수의 시간 평균입니다.

| 가정 | 통과 대수 차이 | 통과 대수 차이의 95% 신뢰구간 | 평균 대기 차량 수 차이 |
| --- | ---: | ---: | ---: |
| A · 기준 배정 | −178.65대 | −186.07 ~ −171.23 | +109.36대 |
| B · 허용 방향 교환 | +475.80대 | +470.53 ~ +481.07 | −213.04대 |
| C · 2·8번 방향을 4차로에서 3차로로 | +4.70대 | −0.28 ~ +9.68 | +20.77대 |
| D · 7시대 통과량에 맞춘 최소 환산 차로 수 | +75.70대 | +68.77 ~ +82.63 | −53.51대 |

C의 통과 대수 차이는 신뢰구간에 0이 포함되고 평균 대기 차량 수는 늘었습니다. 평가 지표를 하나만 보면 이 차이를 놓치게 됩니다.

각 가정의 [대응표본 t 신뢰구간](https://github.com/ukj-luke/sisilji_traffic/blob/c62876fc935ff34fe6032842017a7d835b2a452c/system/backend/engine/evaluation.py#L224-L231)은 15분 구간 안에서 도착 시각을 무작위로 바꾼 20쌍의 변동만 반영합니다. 조사일, 실제 차로 수, 신호 배정의 불확실성은 포함하지 않습니다.

</details>

## 현장에 적용하기 전에 확인할 것

조사 시점과 일치하는 대기열 관측값을 확보하지 못해 [현장 대기열 오차](https://github.com/ukj-luke/sisilji_traffic/blob/c62876fc935ff34fe6032842017a7d835b2a452c/system/data/dundae-survey.json#L3059-L3065)는 계산하지 못했습니다. 실제 신호별 허용 방향, 차로 수, 같은 시간대의 시작·종료 대기열을 먼저 확인해야 합니다.

이 검증에 필요한 입력을 점검할 수 있도록 **별도의 4방향 모형**에 CSV 대조 기능을 만들었습니다. 시작 대수와 도착 대수의 합이 통과 대수와 종료 대수의 합과 다르면 입력을 거부합니다. 유효한 자료에서는 예측과 관측의 종료 대기 대수를 비교해 평균 절대오차와 방향별 편향을 계산합니다. 제공하는 예시는 합성 자료입니다.

[CSV 검증 코드](https://github.com/ukj-luke/sisilji_traffic/blob/c62876fc935ff34fe6032842017a7d835b2a452c/system/backend/field_validation.py#L19-L93) · [FastAPI 요청 처리](https://github.com/ukj-luke/sisilji_traffic/blob/c62876fc935ff34fe6032842017a7d835b2a452c/system/backend/web.py#L138-L162) · [React 입력 화면](https://github.com/ukj-luke/sisilji_traffic/blob/c62876fc935ff34fe6032842017a7d835b2a452c/system/frontend/src/FieldValidation.tsx#L35-L55)

## 결과 재현

[팀 저장소의 검증 버전](https://github.com/ukj-luke/sisilji_traffic/tree/c62876fc935ff34fe6032842017a7d835b2a452c)에서 Python 3.12를 사용했습니다. 저장소 루트에서 아래 명령을 실행하면 기존 결과를 덮어쓰지 않고 다시 계산할 수 있습니다.

```sh
python -m system.backend.dundae_case --output dundae-recheck.json
python -m unittest discover -s system/backend/tests -p "test_dundae_case.py"
python -m unittest discover -s system/backend/tests -p "test_evaluation.py"
```

[둔대교차로 테스트 6개](https://github.com/ukj-luke/sisilji_traffic/blob/c62876fc935ff34fe6032842017a7d835b2a452c/system/backend/tests/test_dundae_case.py)에서 방향별 차량 수 보존, 녹색 종료 경계, 공개 JSON과의 일치를 확인합니다. [가상 교차로 테스트 14개](https://github.com/ukj-luke/sisilji_traffic/blob/c62876fc935ff34fe6032842017a7d835b2a452c/system/backend/tests/test_evaluation.py)는 고정·시간대별·자동 배분의 별도 평가 모형을 다룹니다.

---

[프로필로 돌아가기](https://github.com/ljk5998)
