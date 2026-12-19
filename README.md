<h1 align="center">이신혁</h1>

<p align="center">
  <strong>데이터 분석 · AI 시스템 · 컴퓨터 비전</strong>
</p>

<p align="center">
  AI 추론 속도와 메모리 사용량을 측정합니다.<br>
  실험 결과는 <a href="https://vramlab.com/"><strong>VRAM Lab</strong></a>에 공개합니다.
</p>

## 💻 Projects

<table>
  <thead>
    <tr><th width="112">프로젝트</th><th>맡은 일</th></tr>
  </thead>
  <tbody>
    <tr>
      <td><a href="https://github.com/ljk5998/vramlab"><strong>VRAM Lab</strong></a><br>개인 프로젝트</td>
      <td><a href="https://vramlab.com/posts/hf-datasets-streaming-cache-wsl2/">포맷별 전송량 비교</a> · <a href="https://vramlab.com/posts/llama-cpp-mixed-kv-cache-rtx-5060-ti/">LLM 추론 병목 분석</a></td>
    </tr>
    <tr>
      <td><a href="https://github.com/ljk5998/ljk5998/blob/main/cases/siheung-traffic.md"><strong>시흥 교통관제</strong></a><br>팀 프로젝트</td>
      <td>신호 운영안 비교용 <a href="https://github.com/ukj-luke/sisilji_traffic/commit/940649da3e55ed4a56b0a65b0458fe1a7db5b5c4">시뮬레이션과 테스트</a> 구현</td>
    </tr>
  </tbody>
</table>

<details>
<summary><strong>실험 결과와 재현 자료</strong></summary>

- **데이터 전송량** — Hugging Face Datasets의 기본 스트리밍 설정으로 같은 1,000행을 읽었을 때 로컬 서버가 전송을 마친 응답 본문은 CSV **5.25 MiB**, Parquet **36.02 MiB**였습니다. [전체 측정값 60건](https://github.com/ljk5998/vramlab/blob/main/static/data/hf-streaming-20261002.csv)
- **메모리 한계** — Qwen3-8B 추론 중 Windows 여유 메모리가 2 GiB 아래로 떨어져 실험을 중단했습니다. [중단 기준과 메모리 기록](https://vramlab.com/posts/qwen3-8b-context-wsl2-host-ram-stop/)
- **시흥 교통관제** — 같은 차량 도착 기록으로 고정 신호와 자동 배분 신호를 비교했습니다. 모형에서 신호별 통행 허용 방향만 바꾸자 시간당 평균 통과 대수 차이(자동 배분 − 고정)가 **−179대에서 +476대**로 바뀌었습니다. [네 가지 가정과 재현 방법](https://github.com/ljk5998/ljk5998/blob/main/cases/siheung-traffic.md)

</details>

## 🎓 Research

- [**AI Safety · 학부연구**](https://github.com/ljk5998/ljk5998/blob/main/cases/ai-safety.md) — 데이터셋이 바뀔 때 유해 텍스트 분류기의 판정 기준이 F1에 미치는 영향을 비교했습니다.
- [**컴퓨터 비전 · 졸업작품**](https://github.com/ljk5998/ljk5998/blob/main/cases/vision.md) — CNN과 Transformer를 이용한 사위 선별 시제품에서 영상 수집·선별·라벨링을 맡았습니다.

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
