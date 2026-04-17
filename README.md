[README.md](https://github.com/user-attachments/files/26805108/README.md)
# Object Finder 🎯

카메라로 주변을 비추다가 사용자가 입력한 사물을 찾으면 **녹색 박스 + 정확도(%) + "Found it!" 음성**으로 알려주는 웹앱입니다.

- 🌐 **웹앱** — 설치 불필요, 스마트폰 브라우저에서 바로 실행
- 🇰🇷 한국어 입력 → 자동 영어 변환
- 🧠 TensorFlow.js + COCO-SSD (80개 사물 인식)
- 🔒 100% 클라이언트 실행 — 카메라 영상이 서버로 전송되지 않음
- 🎨 터미널/HUD 스타일 UI

---

## 🚀 GitHub Pages 배포 방법 (5분)

### 1단계: GitHub 저장소 만들기

1. https://github.com 에 로그인
2. 오른쪽 위 **`+` → New repository** 클릭
3. 설정:
   - **Repository name**: `object-finder` (원하는 이름)
   - **Public** 선택 (무료 GitHub Pages는 public 저장소에서만 동작)
   - **Add a README file** ✅ 체크
4. **Create repository** 클릭

### 2단계: `index.html` 업로드

1. 생성된 저장소 화면에서 **`Add file` → `Upload files`** 클릭
2. `index.html` 파일을 드래그&드롭
3. 페이지 아래 **Commit changes** 클릭

> 💡 `README.md`도 함께 올리면 저장소 설명이 보기 좋게 표시돼요.

### 3단계: GitHub Pages 활성화

1. 저장소 상단 **Settings** 탭 클릭
2. 왼쪽 사이드바에서 **Pages** 클릭
3. **Source** 섹션에서:
   - **Branch**: `main` 선택
   - Folder: `/ (root)` 선택
   - **Save** 클릭
4. 1~2분 기다리면 페이지 상단에 녹색 박스로 주소가 뜹니다:
   ```
   ✅ Your site is live at https://사용자명.github.io/object-finder/
   ```

### 4단계: 스마트폰에서 접속

- 위 주소를 스마트폰 Chrome 또는 Safari에서 열기
- 검색창에 `컵`, `물병`, `노트북` 같은 한국어 입력
- **START SCAN** 탭 → **카메라 권한 허용**
- 찾으려는 사물을 카메라로 비추기!

### (선택) 홈 화면에 추가하면 앱처럼 동작

- **Android Chrome**: 주소창 오른쪽 `⋮` → **홈 화면에 추가**
- **iOS Safari**: 하단 공유 버튼 → **홈 화면에 추가**

---

## 📱 사용 방법

1. 웹페이지 열기 (모델 로딩 5~15초, 최초 1회만)
2. 검색창에 찾을 사물 한국어 입력 (예: `물병`, `노트북`)
3. **START SCAN** 탭 → 카메라 권한 **허용**
4. 카메라로 주변을 비추면:
   - 모든 사물이 흐린 박스로 표시됨 (전체 인식 확인용)
   - 찾으려는 사물이 나타나면 → **두꺼운 녹색 박스 + 네 모서리 마크**
   - 박스 위/아래에 **정확도(%) 표시**
   - **"Found it!"** 영어 음성 안내 (2.5초마다 한 번)
5. **STOP** 버튼으로 카메라 종료

---

## 🔍 인식 가능한 사물 (80개)

**사람/동물**: 사람, 새, 고양이, 강아지, 말, 양, 소, 코끼리, 곰, 얼룩말, 기린

**탈것**: 자전거, 자동차, 오토바이, 비행기, 버스, 기차, 트럭, 보트

**주방용품**: 병/물병, 컵/머그, 와인잔, 포크, 나이프, 숟가락, 그릇

**음식**: 바나나, 사과, 샌드위치, 오렌지, 브로콜리, 당근, 핫도그, 피자, 도넛, 케이크

**가구**: 의자, 소파, 화분, 침대, 식탁, 변기

**전자제품**: TV, 노트북, 마우스, 리모컨, 키보드, 휴대폰

**가전**: 전자레인지, 오븐, 토스터, 싱크대, 냉장고

**기타**: 책, 시계, 꽃병, 가위, 곰인형, 헤어드라이어, 칫솔, 가방, 우산, 핸드백, 넥타이, 여행가방, 공, 스케이트보드, 서핑보드, 테니스라켓, 신호등, 소화전, 정지표지, 벤치 등

---

## ⚙️ 기술 스택

- **TensorFlow.js 4.10** — 브라우저에서 신경망 실행
- **COCO-SSD** — 구글이 제공하는 사전 학습된 객체 탐지 모델
- **Web Speech API** — TTS 음성 출력
- **MediaDevices API** — 카메라 스트림
- **Canvas 2D** — 박스 오버레이 그리기
- 외부 라이브러리 없이 순수 HTML/CSS/JS · 단일 파일

---

## 🛠 트러블슈팅

| 증상 | 해결 |
|---|---|
| "Failed to fetch" 모델 로드 실패 | 인터넷 연결 확인 후 새로고침 (최초 1회만 약 20MB 다운로드) |
| 카메라 권한 거부됨 | 주소창 옆 🔒 아이콘 → 카메라 허용 → 새로고침 |
| 음성이 안 나옴 (iOS Safari) | START SCAN을 직접 탭해야 음성이 활성화됨 (자동 재생 불가) |
| "UNKNOWN" 표시됨 | COCO 80개 클래스 외의 사물. 위 인식 목록 참고 |
| 인식이 느림/끊김 | 저사양 폰이면 정상. 최신 폰에서 약 10~20 FPS |
| 전면 카메라로 켜짐 | `facingMode: 'environment'` 요청했지만 일부 폰은 무시함. 폰 설정에서 기본 카메라 확인 |

---

## 📄 라이선스

MIT License — 자유롭게 사용/수정/재배포 가능

---

## 🙏 크레딧

- 객체 탐지 모델: [TensorFlow COCO-SSD](https://github.com/tensorflow/tfjs-models/tree/master/coco-ssd)
- 폰트: [JetBrains Mono](https://www.jetbrains.com/lp/mono/), [Major Mono Display](https://fonts.google.com/specimen/Major+Mono+Display)
