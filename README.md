# smhrd-stockpanzee

![image](https://github.com/user-attachments/assets/0c33dd71-d7a5-4d0b-8d5f-e70fc1c6aba3)



# RAG, LLM 기반 투자 정보 제공 서비스

 **실시간 뉴스 수집 · AI 요약 · 감정 분석 · 커뮤니티 여론 반영까지 한 번에!**

---

## 프로젝트 개요

본 프로젝트는 `RAG(Retrieval-Augmented Generation)` 및 `LLM(Large Language Model)` 기술을 활용하여,
실시간 투자 정보(뉴스, 공시, 차트 등)를 수집, 요약, 분석하여 개인 투자자에게 빠르고 정확한 의사결정을 지원하는 통합 웹 서비스입니다.

- **뉴스 및 공시 요약**
- **감정 분석 및 시장 심리 평가**
- **관심 종목 기반 실시간 알림**
- **주가 차트 및 기업 정보 시각화**
- **커뮤니티 여론 분석 (Reddit)**
- **RAG 기반 챗봇 서비스**

---

## 주요 기능

| 기능 | 설명 |
|------|------|
| 회원가입 / 로그인 | 이메일 기반 계정 생성 및 인증 |
| 뉴스 보기 | 실시간 수집된 뉴스 요약 및 감정 분석 결과 표시 |
| 실시간 주식 차트 | TradingView API 연동 |
| 관심 종목 알림 | 키워드/종목 기반 맞춤형 알림 설정 |
| 커뮤니티 여론 분석 | Reddit 기반 투자 심리 추정 |
| 원문 링크 및 기업 정보 제공 | 뉴스 원문, 시가총액, 재무정보 등 부가 데이터 제공 |
| 챗봇 서비스 제공 | RAG 기반 사용자 질문에 대한 투자정보제공 | 

---

## 🛠️ 사용 언어 및 도구

| 구분                   | 기술 스택                                                                                             |
|------------------------|--------------------------------------------------------------------------------------------------------|
| **사용 언어**            | ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)        |
| **라이브러리 / 프레임워크** | ![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black) ![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white) ![TailwindCSS](https://img.shields.io/badge/TailwindCSS-06B6D4?logo=tailwindcss&logoColor=white) ![Express.js](https://img.shields.io/badge/Express.js-000000?logo=express&logoColor=white) |
| **인증 / 보안**          | ![JWT](https://img.shields.io/badge/JWT-000000?logo=JSON%20web%20tokens&logoColor=white)             |
| **개발 도구**            | ![VSCode](https://img.shields.io/badge/VSCode-007ACC?logo=visual-studio-code&logoColor=white)       |
| **서버 환경**            | ![Node.js](https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white) ![WebSocket](https://img.shields.io/badge/WebSocket-010101?logo=websocket&logoColor=white) |
| **데이터베이스**         | ![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)  [![PGVector](https://img.shields.io/badge/PGVector-PostgreSQL%20Vector%20Extension-blue)](https://github.com/pgvector/pgvector)                     |
| **협업 도구**            | ![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white) ![Notion](https://img.shields.io/badge/Notion-000000?logo=notion&logoColor=white) ![Figma](https://img.shields.io/badge/Figma-F24E1E?logo=figma&logoColor=white) ![Hancom](https://img.shields.io/badge/Hancom_Docs-0078D4?logo=microsoftword&logoColor=white) |
| **배포 / 인프라**        | ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![Naver Cloud](https://img.shields.io/badge/Naver_Cloud_Platform-03C75A?logo=naver&logoColor=white) [![Linux](https://img.shields.io/badge/Linux-lightgrey?logo=linux)](https://www.kernel.org/) |




### 외부 API (데이터 수집)
- 국내 : 네이버 오픈 API, 네이버 금융 크롤링
- 해외 : Finnhub Stock API, Alpha Vantage API, Polygon API, 크롤링
- 암호화폐 : CoinDesk API, CoinGecko API
- 차트정보 : TradingView API, 한국투자증권 Open API
- 커뮤니티 반응 : Reddit API
- LLM 모델 : OpenAI API - Model: GPT-4.1mini

---

## 실행 방법

### 사전 준비
- `.env` 파일에 API 키, DB 정보 등을 등록
- docker.desktop 설치

### 로컬 실행
VSCode로 실행시
```bash
npm install
cd backend/
npm install
cd ../
cd frontend/
npm install
cd ../
docker-compose up -d --build
```
---
```
개발 일정
기간	내용
5/21 ~ 5/27	기획 및 요구사항 분석
5/28 ~ 6/15	데이터 구조 설계 및 UI 프로토타입 제작
6/16 ~ 6/30	기능 구현 (API 연동, 분석 모델 적용 등)
7/01 ~ 7/04	통합 테스트 및 오류 수정
7/05 ~ 7/08	최종 발표 준비 및 시연
```
---
```
팀 소개 - 팬지's(Panzee's)
이름	역할
조성근	PM, 서버배포, 산출문서
김현우	해외 파트, Full Stack, DB
서강산  암호화폐 파트, Full Stack, Git관리
주재건	국내 파트, Full Stack, 발표
```
---
```
기대 효과
투자 정보 격차 해소 및 투자자 보호
간편한 UI/UX
커스터마이징된 실시간 투자 알림 제공
RAG기반 투자정보 챗봇 서비스 제공
프리미엄 정보 구독 서비스로 수익화 가능
```
---
<img width="1300" height="1256" alt="시스템아키텍처" src="https://github.com/user-attachments/assets/3f209f2f-d0ac-4b8a-804e-8f3914745e77" />
<img width="1906" height="1080" alt="메인사진3" src="https://github.com/user-attachments/assets/6f8345f1-919b-49a7-8d42-23ac1bb26c59" />
<img width="1902" height="1080" alt="메인사진2" src="https://github.com/user-attachments/assets/e6f8ada2-f324-4125-8d74-552a89ed3b3b" />
<img width="1906" height="1080" alt="메인사진1" src="https://github.com/user-attachments/assets/899a3123-4cce-4150-a7d7-ec28a9d4b7e9" />
<img width="1920" height="1080" alt="서브사진7" src="https://github.com/user-attachments/assets/a72bf11a-3468-4224-963a-f03c7d318af8" />
<img width="1904" height="1080" alt="서브사진6" src="https://github.com/user-attachments/assets/23f2d89c-3776-476d-9d62-920dfb52d734" />
<img width="1904" height="1080" alt="서브사진5" src="https://github.com/user-attachments/assets/7645a6e2-2249-4d31-bf64-a01732b6c5cd" />
<img width="1902" height="1080" alt="서브사진4" src="https://github.com/user-attachments/assets/2bbcb2b6-3e28-476a-80a4-3fdb12dcc195" />
<img width="1904" height="2021" alt="서브사진3" src="https://github.com/user-attachments/assets/4e5d294b-e740-4109-b76b-039e499e44c0" />
<img width="1900" height="1080" alt="서브사진2" src="https://github.com/user-attachments/assets/acc0716b-97a2-4b47-9ce2-d4c9517cb0cc" />
<img width="654" height="914" alt="서브사진1" src="https://github.com/user-attachments/assets/7d953a88-e7f6-4116-9cb9-2ffeb97aec37" />

---
```
라이선스
본 프로젝트는 MIT License를 따릅니다.
```





