<div align="center">

# 트윈 캐러밴

**코디와 이야기가 담긴 물건을 주고받는 모바일 웹앱**

<p>
<a href="https://twin-caravan.vercel.app"><img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/chip-try-demo.png" alt="바로 체험하기" width="149"></a> &nbsp; <a href="https://twin-caravan.github.io/.github/"><img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/chip-watch-demo.png" alt="시연영상 보기" width="146"></a> &nbsp; <a href="https://github.com/twin-caravan/backend#새-클론에서-시작하기"><img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/chip-run-locally.png" alt="로컬에서 실행하기" width="170"></a>
</p>

<a href="https://drive.google.com/file/d/1XLKf_YP75uGbz_8IQ0Gugec4HUj6IcoI/view?usp=sharing"><b>서비스 소개서 보기 (PDF)</b></a>

<a href="https://twin-caravan.github.io/.github/"><img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/merchant-play.jpg" width="850" alt="상인 루미와 로아가 있는 모바일 웹앱 시연영상. 누르면 재생돼요."></a>

여행자가 맡긴 물건은 그 사람의 코디와 이야기를 품고 상인의 가방을 거쳐 다음 여행자에게 건너가요.<br>
마음에 드는 물건은 내 물건과 바꾸거나 데모 코인으로 살 수 있어요.

</div>

## 시연 한눈에 보기

<p align="center">
<img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/screens.png" width="850" alt="1 발견: 상인의 가방에서 카드 10장 중 5장만 열 수 있어요. 2 이야기: 판매자가 공개한 코디와 사연을 루미와 로아의 소개와 함께 읽어요. 3 연결: Gemini가 내 코디를 읽고 고른 물건이 어떻게 어울릴지 알려줘요.">
</p>

## 이렇게 만들었어요

<p align="center">
<img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/features.png" width="850" alt="공개는 판매자가 정해요: 소개, 사연, 코디 이미지를 따로 고르고 언제든 철회할 수 있어요. 거래는 한 번만 처리돼요: 응답이 끊겨 다시 보내도 재화와 물건은 한 번만 움직여요. AI가 멈춰도 이어져요: 모델이 실패하면 준비된 문구로 같은 화면을 그대로 보여줘요.">
</p>

## 구조

<p align="center">
<img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/arch.png" width="850" alt="웹앱(React, TypeScript)이 REST로 백엔드(FastAPI, SQLite)를 호출하고, 백엔드가 내부 API로 AI 서버를 호출하고, AI 서버가 Gemini 또는 Ollama를 호출해요. 모델이 실패하면 AI 서버가 템플릿 문구로 대신 응답해요.">
</p>

## 바로 써 보기

설치 없이 [웹 데모](https://twin-caravan.vercel.app)에서 써 볼 수 있어요. 화면 위쪽 **데모 계정**에서 판매자와 구매자를 바꿔 가며 등록부터 교환까지 해 보세요. 모든 방문자가 같은 데모 데이터를 함께 써요.

서비스 기획부터 구조, 트러블슈팅까지 16장으로 정리한 [서비스 소개서](https://drive.google.com/file/d/1XLKf_YP75uGbz_8IQ0Gugec4HUj6IcoI/view?usp=sharing)도 있어요.

## 로컬에서 실행하기

**Python 3.11 이상 · Node.js 22.18 이상**

1. 세 저장소를 같은 폴더에 클론하고 Python 의존성을 설치해요. 명령은 [백엔드 README](https://github.com/twin-caravan/backend#새-클론에서-시작하기)에 있어요.
2. `backend`에서 `bash scripts/local.sh demo`를 실행해요. API 키가 없어도 준비된 문구(템플릿 모드)로 동작해요.
3. `frontend`에서 `npm ci`와 `npm run dev -- --strictPort`를 실행하고 [웹앱](http://127.0.0.1:5173)을 열어요.

실제 AI 응답을 보려면 본인의 Gemini API 키로 실행해요. [Gemini 실행 가이드](https://github.com/twin-caravan/backend/blob/main/docs/rehearsal.md#gemini-api로-촬영)

## 프로젝트 구성

<p align="center">
<a href="https://github.com/twin-caravan/frontend"><img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/repo-frontend.png" alt="프론트엔드 · React 및 TypeScript · 모바일 웹앱, 등록과 거래" width="274"></a> &nbsp;<a href="https://github.com/twin-caravan/backend"><img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/repo-backend.png" alt="백엔드 · FastAPI 및 SQLite · 재고 예약, 공개 동의, 정산" width="274"></a> &nbsp;<a href="https://github.com/twin-caravan/ai"><img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/repo-ai.png" alt="AI · Gemini 및 Ollama · 코디 분석과 상인 멘트" width="274"></a>
</p>
