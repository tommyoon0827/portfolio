# 김윤지 포트폴리오

한국어 | [English](README.en.md)

AI 엔지니어를 목표로 하고 있습니다.
**학습 때 점수가 좋던 모델이 운영 카메라 앞에서 전혀 다르게 동작하는 일을 몇 번 겪고 나서, 모델을 바꾸기 전에 데이터와 평가부터 다시 보는 편입니다.**

모델을 학습하고 평가하는 일부터, 그 모델이 쓸 데이터 파이프라인과 결과를 보여 줄 화면·서버까지 직접 만들어 운영에 올려 봤습니다.
학교에서는 LangChain과 GPT-4o-mini로 소아과 문진 에이전트와 RAG 육아 상담 챗봇을 만들었습니다.
인턴으로 일하면서는 CCTV 관제 시스템의 화면과 서버를 새로 만들고, 그 위에서 도는 비전 모델과 모델에 들어갈 학습 데이터 수집 플랫폼을 만들었습니다.
모델과 데이터는 Python으로, 서비스는 TypeScript와 Go로 만듭니다.
설계 아이디어를 적극적으로 제안하고, 구현에는 AI 코딩 도구를 활용합니다.

**학력** 한림대학교 데이터사이언스학부 데이터테크 전공 · 빅데이터 복수전공 · 2027.02 졸업 예정 · [블로그](https://velog.io/@rosyoon/posts)

회사 프로젝트는 코드 대신 화면과 결과로 정리했습니다.

## 경력

**시큐어시스템즈** · AI Vision Engineer 인턴 · 2026.07 ~ 현재
- 운영 CCTV 관제 시스템에 걷기·서기 판정, 객체 탐지, VLM 재판독 투입
- 평가 하네스와 학습 데이터 파이프라인 구축, 관제 시스템 화면·서버 재작성

**DASH Lab** · 학부 연구생 (AI Agent Developer) · 2025.10 ~ 2026.03
- 소아과 문진 지원 에이전트 개발 주도, 응급실 트리아지·병원 추천 프로토타입 1인 개발

**APC Lab** · 학부 연구생 (Deep Learning Researcher) · 2025.03 ~ 2025.08
- 화학정보학 기반 딥러닝 모델 연구, LLM 챗봇 개발

그 밖의 경험: 「생활 속의 통계학」 TA (2025.03\~12) · Claion AI Developer Intern (2025.01\~02) · ZIOVISION 데이터 라벨링 인턴 (2024.07)

## 대표 프로젝트

### [CCTV 흉기 탐지 VLM 2차 판독](vlm-weapon-verification/)
`Python` `Ollama` `Gemma 4 31B` `YOLO` · 2026.08 · 회사 인턴  
흉기 알람을 사내 VLM으로 다시 확인. 오탐 218건을 모두 걸러낸 결과를 그대로 믿지 않고 확인해 보니 진짜 칼도 하나도 잡지 못함(0/5). 원인을 스냅샷 저장 단계에서 찾아 원본 녹화로 칼 프레임 6/6 회수. 지금은 수동 실행(2026-11-20 기준).

### [CCTV 걷기·서기 판정](walk-stand-classification/)
`YOLO` `Python` · 2026.07 · 회사 인턴  
학습·평가 영상이 겹친 것을 찾아 라이브 영상으로 다시 재니 서기 재현율 96% → 31%. 전용 모델을 빼고 이동량으로 판정해 균형 정확도 75.5%(기준선 50%), 추가 연산 0. 지금은 운영 중단.

### [소아과 사전 문진 AI 에이전트](pediatric-previsit-agent/)
`LangChain` `GPT-4o-mini` `ChromaDB` `Streamlit` · 2025.10~11 · 학부 연구생  
나이별 문진, 답변별 LLM 안내, 의료진용 요약, RAG 육아 상담. LLM 안내를 병원 기준 80건으로 평가. 프롬프트를 고칠수록 오류가 자리만 옮기는 것을 보고, 선택형 문항은 병원 기준대로 판정해야 한다고 결론(앱에는 적용 전).

## 그 밖의 회사 프로젝트 (인턴, 2026)

### [학습 데이터 수집 기능](training-dataset-collection/)
`Nuxt 4` `TypeScript` `Prisma` `MariaDB` `ClamAV` · 2026.08~09  
모델 배포 플랫폼에 수집·자동 검사·검수·릴리스 추가. YARA 규칙 작동률 0.2% → 93.9%.

### [CCTV 라벨링 도구](cctv-labeling-tool/)
`Python` `Tkinter` `OpenCV` `YOLO12` · 2026.07~08  
영상 → YOLO 데이터셋 자동·수동 라벨링, 검수 모드. 걷기·서기 정답 2,818박스와 화분·방망이 평가셋 380프레임을 이 도구로 제작.

### [CCTV 관제 시스템 재작성](cctv-control-system/)
`Vue 3` `TypeScript` `Go` `PostgreSQL` · 2026.07~08  
기존 PHP 관제 시스템 대체용. 화면 41개, API 115개 1인 개발.

### [CCTV 화분·야구방망이 탐지](potbat-detection/)
`YOLO12n` `Python` · 2026.07  
2클래스 경량 모델, 1일 완료. 방망이 미탐률 44% → 14%.

## 그 밖의 학교 프로젝트 (2025)

### [쓰레기 분류·재활용 가이드 앱](waste-classification-app/)
`Python` `PyTorch` `ChromaDB` · 2025.03\~07  
3인 팀 중 데이터 담당. 15종 분류 데이터 약 14,600장 구축(약 1만 장 직접 재분류). 캡스톤 디자인 경진대회 동상, 이를 분리배출 안내 챗봇으로 발전시켜 춘천시 생성형 AI 아이디어 경진대회 장려상.

## 기술

| 분야 | 기술 | 쓴 곳 |
|---|---|---|
| LLM | LangChain · OpenAI API (GPT-4o-mini) · RAG · ChromaDB · Prompt Engineering · Streamlit | 소아과 문진 에이전트, 분리배출 챗봇 |
| ML · Vision | PyTorch · Ultralytics YOLO · EfficientNet · OpenCV · Ollama (VLM) | 걷기·서기 판정, 화분·방망이 탐지, VLM 2차 판독 |
| Language · Data | Python · R · Pydantic · 데이터 파이프라인 · 품질 검수 | 학습 데이터 수집 기능, 라벨링 도구, 데이터셋 14,600장 구축 |
| Web · Backend | TypeScript · Vue 3 · Nuxt · Go · PostgreSQL · MariaDB · OpenSearch | 관제 시스템 재작성, 학습 데이터 수집 기능 |

## 수상 · 활동

- **대상** — 한림대 현장실습학기제 우수 수기 공모전 (2026.10)
- **우수상** — 교양 교과목 개발 공모전, 프롬프트 엔지니어링 방법론 교양 설계 (2025.11)
- **장려상** — 춘천시 생성형 AI 아이디어 경진대회 (2025.07)
- **동상** — 한림대 캡스톤 디자인 경진대회 (2025)
- **Solverton New York (Impact Track)** — 뉴욕 현지 인터뷰를 바탕으로 RAG 기반 유학생 도우미 「Global Campus AI」 기획·영어 발표 (2026.01\~02)
- **학사경고자 멘토링 멘토** — 학사경고 후배 1:1 학습 전략 지도, 학기 중 8회 만남 (2025.03\~06)

자격증: MOS PowerPoint 2016, MOS Access 2016
