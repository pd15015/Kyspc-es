# KYSPC 한·스페인어 소통 (Kyspc-es)

목사님이 스페인어를 쓰는 교회 동료 **토마스(571-383-8851)** 와 바로 소통하도록 만든 웹앱입니다.

- 주소: **https://pd15015.github.io/Kyspc-es/**
- 저장소: `pd15015/Kyspc-es` (public)

## 무엇을 할 수 있나요

| 버튼 | 하는 일 |
| --- | --- |
| 🇰🇷 / 🇪🇸 방향 | 한국어 → 스페인어, 스페인어 → 한국어 |
| 🎤 말해서 번역 | 마이크로 말하면 받아쓰고, 말이 끝나면 자동 번역 (크롬·사파리) |
| 번역하기 | 직접 쓴 문장을 번역 |
| 🔊 듣기 | 번역문을 소리로 읽어 줌 (스페인어/한국어 음성) |
| 💬 문자 보내기 | 폰 문자 앱을 열고 번역문을 미리 채워 둠 (`sms:+15713838851?body=…`) |
| 📱 WhatsApp | 왓츠앱 대화를 열고 번역문을 미리 채워 둠 |
| 📋 복사 | 번역문을 클립보드에 복사 |
| 📷 사진 첨부 + 📤 함께 공유 | 사진을 고르고 번역문과 함께 공유 창(문자·왓츠앱)으로 넘김 |
| 자주 쓰는 문구 5개 | 누르면 바로 번역 (교회에서 자주 쓰는 문장) |
| 최근 기록 15개 | 이 기기(localStorage)에만 저장 |

받는 사람(연락처)은 오른쪽 위 이름을 눌러 바꾸고, 추가·삭제할 수 있습니다. 기본값은 **토마스 / 571-383-8851** 입니다.

## 백엔드 (번역)

- Google Apps Script (`pd@kychurch.com`) 프로젝트: **KYSPC 한·스페인어 번역**
- 웹앱 URL(`/exec`):
  `https://script.google.com/macros/s/AKfycbxQxyjFx95fiR67OVTtCETPXmeIyqrLnwgWtSFwxd_Bm-7pMHcSUXa7N2eP-d6whQDA/exec`
- 실행 계정: 나(pd@kychurch.com), 액세스: **Anyone**
- `LanguageApp.translate` 로 번역하고, 같은 문장은 6시간 캐시합니다.
- 부르는 방법
  - `GET /exec?q=안녕하세요&sl=ko&tl=es` (JSONP 는 `&callback=함수이름`)
  - `POST /exec` — `Content-Type: text/plain` 으로 `{"text":"…","sl":"ko","tl":"es"}`
  - 응답: `{"ok":true,"translated":"…","sl":"ko","tl":"es"}`

`index.html` 위쪽의 `var API = "…/exec"` 값이 백엔드 주소입니다. Apps Script를 고쳐 **배포 관리 → 수정 → 새 버전** 으로 올리면 `/exec` 주소는 그대로입니다.

## 고칠 때

1. `index.html` 은 파일 하나짜리 앱입니다(빌드 과정 없음). 고쳐서 이 저장소 `main` 에 올리면 1~2분 뒤 사이트에 반영됩니다.
2. GitHub Pages 설정: 저장소 **Settings → Pages → Source: Deploy from a branch → `main` / `(root)`**.
3. 아이폰 사파리·안드로이드 크롬 모두에서 동작합니다. 마이크 입력은 https 에서만 허용되므로 `file://` 로 열면 마이크가 막힙니다.

## 참고

- 사진은 서버로 올라가지 않습니다. 공유 창을 통해 문자·왓츠앱으로 바로 넘어갑니다.
- 기록·연락처는 그 기기의 브라우저 저장소에만 남습니다. 브라우저 기록을 지우면 함께 사라집니다.
