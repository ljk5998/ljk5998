# 이신혁 · 데이터 분석과 AI 실험

Python으로 데이터 처리와 AI 시스템의 동작을 측정합니다. 같은 입력에서 한 가지 조건을 바꿔 보고, 그 차이가 결과를 어떻게 바꾸는지 기록합니다.

## [VRAM Lab](https://github.com/ljk5998/vramlab) · 개인 프로젝트

**데이터 1,000행을 읽으면 서버는 얼마나 보낼까?** WSL2에서 Hugging Face Datasets의 로딩 방식과 캐시 상태를 바꿔 가며 독립 Python 프로세스 60개로 실험했습니다. 같은 1,000행을 기본 설정으로 스트리밍했을 때, 로컬 서버가 전송을 마친 응답 본문은 CSV **5.25 MiB**, Parquet **36.02 MiB**였습니다. [실험 방법](https://vramlab.com/posts/hf-datasets-streaming-cache-wsl2/) · [측정값 60건](https://github.com/ljk5998/vramlab/blob/main/static/data/hf-streaming-20261002.csv)

Qwen3-8B 추론 실험에서는 Windows 여유 메모리가 2 GiB 아래로 떨어져 측정을 중단했습니다. 사전 측정 6건과 본실험 유효 결과 0건을 구분해 기록했습니다. [중단 판단과 메모리 기록](https://vramlab.com/posts/qwen3-8b-context-wsl2-host-ram-stop/)

## [시흥 교통관제 시제품](cases/siheung-traffic.md) · 팀 프로젝트

**차량 수가 같아도 신호 운영안의 우열이 바뀔까?** 저는 같은 차량 도착 기록으로 두 운영안을 비교하는 시뮬레이션과 테스트를 작성했습니다. 둔대교차로 관측 자료로 만든 모형에서 신호별로 통과를 허용하는 방향을 바꾸자, 자동 배분 방식의 시간당 평균 통과 대수 차이가 고정 신호 대비 **−179대에서 +476대**로 바뀌었습니다. [가정별 결과와 재현 방법](cases/siheung-traffic.md) · [내가 추가한 코드](https://github.com/ukj-luke/sisilji_traffic/commit/940649da3e55ed4a56b0a65b0458fe1a7db5b5c4)

## 사용 기술

- **Python · Hugging Face Datasets · PyArrow**로 데이터 로딩과 전송량을 비교합니다.
- **WSL2 · llama.cpp** 환경에서 호스트 메모리와 GPU 메모리를 추적합니다.
- **unittest**로 교통 모형에서 차량 수가 보존되고 결과가 재현되는지 확인합니다.
- **Hugo · GitHub Actions**로 VRAM Lab 실험 보고서를 발행합니다.
