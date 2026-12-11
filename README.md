# 거꾸로 선생님

5학년 1학기 「자연수의 혼합 계산」 단원 웹앱입니다. AI 학생 **별이**가 틀린 풀이를 보여 주면, 학생이 처음 틀린 줄을 찾아 왜 틀렸는지 설명합니다.

## 구성

```
reverse-teacher/
├─ server.js           웹 서버 + AI 호출(/api/judge, Google Gemini API)
├─ public/
│  ├─ index.html       화면 전체(HTML, CSS, 자바스크립트)
│  └─ problems.json    문제 13개. 브라우저와 서버가 같은 파일을 사용
├─ render.yaml         Render 배포 설정
├─ package.json
└─ .env.example        환경변수 목록
```

AI 키는 서버에만 있습니다. 브라우저는 문제 번호와 학생이 쓴 설명만 서버로 보내고, 서버가 문제 정보를 자기 파일에서 찾아 AI에게 묻습니다. 학생 이름은 서버로 보내지 않고 저장하지도 않습니다.

AI 키가 없거나 AI 호출이 실패해도, 앱은 미리 정해 둔 질문으로 계속 진행됩니다.

## 먼저 읽어 주세요: Gemini API 약관

Gemini API 추가 이용약관(2026-04-28 갱신본 기준)에는 다음 내용이 있습니다.

- 만 18세 이상만 API를 사용할 수 있고, **18세 미만을 대상으로 하거나 18세 미만이 이용할 가능성이 높은 웹사이트·앱에 서비스를 쓰는 것**을 금지합니다.
- 무료(Unpaid) 이용분의 입력과 출력은 **사람이 읽고 제품 개선에 쓸 수 있고**, 개인정보를 넣지 말라고 안내합니다.

이 앱은 초등학생이 쓰는 앱이어서, 학생이 직접 쓰는 수업에 AI 키를 연결하기 전에 약관(https://ai.google.dev/gemini-api/terms)과 학교 규정을 확인해 주세요. 확신이 서지 않으면 `GEMINI_API_KEY`를 설정하지 않으면 됩니다. 그러면 AI 없이 정해 둔 질문으로 모든 기능이 동작합니다.

## 내 컴퓨터에서 실행

Node.js 18 이상이 필요합니다.

```bash
npm install
GEMINI_API_KEY=여기에키 npm start
```

브라우저에서 http://localhost:3000 을 엽니다. 키 없이 `npm start`만 해도 앱은 열립니다.

## GitHub에 올리기

1. GitHub에서 **New repository**로 새 저장소를 만듭니다. 이름은 `reverse-teacher`처럼 정하고, Public이나 Private 모두 괜찮습니다.
2. 이 폴더의 파일을 올립니다. 올리는 방법은 둘 중 하나를 고르세요.
   - **웹에서 올리기**: 저장소 화면의 **uploading an existing file**을 누르고, 압축을 푼 폴더 **안의 파일과 폴더**(`public`, `server.js`, `package.json`, `package-lock.json`, `render.yaml`, `README.md`)를 끌어다 놓습니다. 이어서 **Commit changes**를 누릅니다.
   - **명령어로 올리기**:

```bash
git init
git add .
git commit -m "거꾸로 선생님 첫 버전"
git branch -M main
git remote add origin https://github.com/내아이디/reverse-teacher.git
git push -u origin main
```

API 키는 GitHub에 올리지 않습니다. 코드에 키가 들어 있지 않으니 그대로 올려도 됩니다.

## Render에 배포하기

1. https://render.com 에서 GitHub 계정으로 가입합니다.
2. **New → Web Service**를 누르고, GitHub 저장소 `reverse-teacher`를 연결합니다.
3. 설정을 다음처럼 입력합니다.
   - Language(Runtime): `Node`
   - Branch: `main`
   - Build Command: `npm install`
   - Start Command: `npm start`
   - Instance Type: `Free`
4. **Environment Variables**에 다음을 추가합니다.
   - `GEMINI_API_KEY` = 발급받은 키
   - (선택) `GEMINI_MODEL` = `gemini-3.5-flash-lite`
5. **Deploy**를 누릅니다. 몇 분 뒤 `https://서비스이름.onrender.com` 주소가 생깁니다.
6. 확인합니다.
   - `https://서비스이름.onrender.com/healthz` 를 열어 `ok`가 보이는지 봅니다.
   - 앱에서 문제를 하나 풀고 설명을 보내 봅니다.
   - Render의 **Logs**에 `AI 사용: 모델이름`이 보이면 키가 연결된 것입니다.

## Gemini API 키 받기

Google AI Studio(https://aistudio.google.com)에 Google 계정으로 로그인해서 API 키를 만듭니다(메뉴 이름은 `Get API key`처럼 보일 수 있습니다). 키는 비밀번호처럼 다루고, 채팅이나 GitHub에 붙여 넣지 마세요. 사용 한도(분당·하루 요청 수)는 모델과 계정에 따라 달라서 AI Studio의 rate limit 화면에서 직접 확인합니다.

## 환경변수

| 이름 | 기본값 | 뜻 |
|---|---|---|
| `GEMINI_API_KEY` | 없음 | 없으면 AI 없이 정해 둔 질문으로 진행 |
| `GEMINI_MODEL` | `gemini-3.5-flash-lite` | 모델 이름. Google 모델 목록(https://ai.google.dev/gemini-api/docs/models)에서 현재 이름을 확인 |
| `GEMINI_THINKING_LEVEL` | 비어 있음 | 응답이 느릴 때 `low`로 시도. 모델에 따라 지원이 다를 수 있음 |
| `DAILY_CAP` | `1000` | 하루에 AI를 부르는 최대 횟수. 넘으면 그날은 정해 둔 질문으로 진행 |
| `RATE_LIMIT_PER_MIN` | `60` | 같은 IP에서 1분에 보낼 수 있는 요청 수 |

## 알아 둘 점

- **무료 Render 플랜**: Render 문서에 따르면 15분 동안 접속이 없으면 서버가 잠들고, 다시 깨어나는 데 1분쯤 걸립니다. 한 달 750시간까지 무료이고, 운영용으로는 권장하지 않는다고 적혀 있습니다. 시연이나 수업 시작 전에 한 번 열어 두세요.
- **같은 와이파이의 학급**: 학교는 여러 학생이 한 IP를 씁니다. 1분에 60회를 넘기면 그 순간에는 정해 둔 질문으로 진행됩니다. 한 반이 동시에 쓰면 `RATE_LIMIT_PER_MIN`을 올리세요.
- **AI가 안 나올 때**: Render **Logs**에 `Gemini API error: 상태코드 이름`이 남습니다. 400이나 404면 모델 이름, 401·403이면 키, 429면 사용 한도를 먼저 확인하세요.

## 문제 바꾸기

`public/problems.json`을 고치면 됩니다. 서버를 다시 시작하면 반영됩니다.

| 항목 | 뜻 |
|---|---|
| `lv` | 난이도 1(쉬움)~3(어려움) |
| `kind` | 실수 유형. `order` `mul` `paren` `slip` `build` `miss` `goal` 중 하나(`index.html`의 `KINDS`와 같아야 함) |
| `expr` / `story` | 식만 있는 문제는 `expr`, 문장제는 `story` |
| `ai` | 별이가 쓴 풀이 줄. 문제를 옮겨 쓴 첫 줄은 넣지 않습니다 |
| `first` | 처음 틀린 줄의 위치(0부터) |
| `fix` | 별이가 다시 푼 풀이 |
| `why` | 정답 기준 이유. AI가 학생 설명을 판단할 때 기준이 됩니다 |
| `hint` | 두 번 틀리면 보여 주는 힌트 |
| `keys` | AI를 쓸 수 없을 때 학생 설명을 검사하는 키워드(정규식 문자열, 모두 들어 있어야 통과) |
| `ok`, `ask` | AI 없이 진행할 때 별이가 하는 말과 되묻는 질문 |

틀린 줄 앞의 줄은 정답과 같은 값, 틀린 줄부터는 틀린 값이 이어져야 합니다.
