<h1 align="center">이신혁</h1>

<p align="center">
  <strong>AI 시스템 · 데이터 분석 · 컴퓨터 비전</strong>
</p>

<p align="center">
  Python으로 AI 시스템의 성능을 측정하고 데이터를 분석합니다.<br>
  입력 형식이나 평가 기준을 바꿔 결과가 달라지는 이유를 확인합니다.
</p>

## 💻 Projects

### [VRAM Lab](https://github.com/ljk5998/vramlab) · 개인 프로젝트

**같은 1,000행을 읽으면 전송량도 같을까?**  
WSL2에서 Hugging Face Datasets의 기본 스트리밍 설정으로 같은 1,000행을 읽었습니다. 로컬 서버가 전송을 마친 응답 본문은 CSV **5.25 MiB**, Parquet **36.02 MiB**였습니다.

[실험 설계와 해석](https://vramlab.com/posts/hf-datasets-streaming-cache-wsl2/) · [측정표 60건](https://github.com/ljk5998/vramlab/blob/main/static/data/hf-streaming-20261002.csv) · [LLM 추론 병목 분석](https://vramlab.com/posts/llama-cpp-mixed-kv-cache-rtx-5060-ti/)

### [시흥 교통관제](https://github.com/ljk5998/ljk5998/blob/main/cases/siheung-traffic.md) · 팀 프로젝트

**신호 시간을 자동으로 배분하면 더 많은 차가 통과할까?**  
동일한 차량 도착 기록으로 두 신호 운영안을 비교하는 시뮬레이션과 테스트를 구현했습니다. 모형에서 자동 배분 방식의 시간당 평균 통과 대수는 고정 신호보다 **179대 적었지만**, 신호별 허용 방향만 바꾸자 **476대 많아졌습니다**.

[네 가지 가정과 재현 방법](https://github.com/ljk5998/ljk5998/blob/main/cases/siheung-traffic.md#결과-재현) · [기여 커밋](https://github.com/ukj-luke/sisilji_traffic/commit/940649da3e55ed4a56b0a65b0458fe1a7db5b5c4)

## 🎓 Research

**[차폐검사 영상으로 사위 선별하기](https://github.com/ljk5998/ljk5998/blob/main/cases/vision.md) · 컴퓨터 비전 졸업작품**  
CNN과 Transformer를 결합한 팀 시제품에서 영상 수집·선별·라벨링·전처리를 맡았습니다. 참여자별 분류 라벨을 만들고 이미지 **300장**에 눈 영역의 경계를 직접 그렸습니다.

**[유해 텍스트 분류기의 판정 기준 평가](https://github.com/ljk5998/ljk5998/blob/main/cases/ai-safety.md) · AI Safety 학부연구**  
**48개 조건**에서 고정 기준(0.5)과 점수 중앙값을 비교했습니다. 중앙값을 쓸 때는 유해한 글이 절반이라고 가정했습니다. 한 데이터셋 조합에서는 중앙값을 쓰면 F1이 올랐지만, 학습용과 평가용 데이터를 맞바꾸자 F1이 낮아졌습니다.

## 🛠️ Tech Stack

<p>
  <strong>Data Processing</strong><br>
  <img height="26" alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&amp;logo=python&amp;logoColor=white">
  <img height="26" alt="NumPy" src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&amp;logo=numpy&amp;logoColor=white">
  <img height="26" alt="PyArrow" src="https://img.shields.io/badge/PyArrow-2E7574?style=for-the-badge&amp;logo=apachearrow&amp;logoColor=white">
  <img height="26" alt="HF Datasets" src="https://img.shields.io/badge/HF%20Datasets-FFD21E?style=for-the-badge&amp;logo=huggingface&amp;logoColor=18181B">
</p>

<p>
  <strong>Machine Learning &amp; Vision</strong><br>
  <img height="26" alt="PyTorch" src="https://img.shields.io/badge/PyTorch-D44424?style=for-the-badge&amp;logo=pytorch&amp;logoColor=white">
  <img height="26" alt="Transformers" src="https://img.shields.io/badge/Transformers-FFD21E?style=for-the-badge&amp;logo=huggingface&amp;logoColor=18181B">
  <img height="26" alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-17628B?style=for-the-badge&amp;logo=scikitlearn&amp;logoColor=white">
  <img height="26" alt="OpenCV" src="https://img.shields.io/badge/OpenCV-4E42CD?style=for-the-badge&amp;logo=opencv&amp;logoColor=white">
</p>

<p>
  <strong>Inference &amp; Tools</strong><br>
  <img height="26" alt="llama.cpp" src="https://img.shields.io/badge/llama.cpp-324156?style=for-the-badge">
  <img height="26" alt="CUDA" src="https://img.shields.io/badge/CUDA-507700?style=for-the-badge&amp;logo=nvidia&amp;logoColor=white">
  <img height="26" alt="WSL2" src="https://img.shields.io/badge/WSL2-373737?style=for-the-badge&amp;logo=linux&amp;logoColor=white">
  <img height="26" alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-145FC8?style=for-the-badge&amp;logo=githubactions&amp;logoColor=white">
  <img height="26" alt="Hugo" src="https://img.shields.io/badge/Hugo-B50072?style=for-the-badge&amp;logo=hugo&amp;logoColor=white">
</p>
