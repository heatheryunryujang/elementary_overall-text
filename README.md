# 빈칸 암기장

글을 넣고 원하는 부분을 빈칸으로 만들어 외우는 웹앱입니다. 설치나 빌드 없이 브라우저에서 바로 실행됩니다.

- **빈칸 만들기**: 드래그하거나 단어를 눌러 빈칸을 만듭니다.
- **따라치기**: 흐리게 보이는 정답을 따라 칩니다.
- **첫 글자**: 빈칸의 첫 글자만 보고 채웁니다.
- **빈칸 시험**: 힌트 없이 채웁니다.
- 모든 연습은 끝나면 칸별 정오와 정답률이 나오고, 틀린 것만 다시 풀 수 있습니다.
- 표는 모양을 유지한 채 칸 안의 숫자와 글자만 빈칸으로 만듭니다. PDF의 표는 표로 가져오지 못합니다.
- TXT, MD, CSV, DOCX, HWPX, PDF에서 글을 불러옵니다. 파일은 브라우저 안에서만 읽습니다.

## 1. 깃허브에 올리기

1. 깃허브에서 새 저장소를 만듭니다. 무료 요금제에서 Pages를 쓰려면 공개(Public)로 만드세요.
2. 이 폴더 **안에 있는** 파일과 폴더를 모두 올립니다. `index.html`이 저장소 맨 위에 있어야 합니다.
3. 저장소의 **Settings > Pages**로 갑니다.
4. **Source**를 **Deploy from a branch**로 두고, 브랜치 `main`, 폴더 `/ (root)`를 골라 저장합니다.
5. 잠시 뒤 `https://깃허브아이디.github.io/저장소이름/`에서 열립니다.

여기까지만 하면 글은 각자의 브라우저에만 저장됩니다.

### 글 하나만 링크로 공유하기

Firebase 없이 됩니다.

1. 앱에서 글을 고르고 빈칸을 만든 뒤 **공유하기 > 파일 만들기**를 누릅니다.
2. 내려받은 `share.html`을 저장소의 `index.html` 옆에 올립니다.
3. 몇 분 뒤 `https://깃허브아이디.github.io/저장소이름/share.html` 주소를 보냅니다.

받는 사람에게는 그 글만 보입니다. 빈칸을 새로 만들 수 있고, 바꾼 빈칸은 그 사람의 기기에만 저장됩니다.
글을 고치면 같은 이름으로 다시 만들어 올리세요. 파일 이름을 다르게 하면 글마다 주소를 따로 만들 수 있습니다.
공개 저장소에 올린 글은 누구나 볼 수 있으니 개인정보나 허락받지 않은 교재 내용은 올리지 마세요.

## 2. Firebase 연결하기 (선택)

연결하면 Google 로그인 버튼이 생기고, 로그인한 사람의 글이 Firestore에 저장되어 다른 기기에서도 보입니다.
콘솔의 메뉴 이름은 바뀔 수 있습니다.

1. **프로젝트 만들기**: https://console.firebase.google.com 에서 새 프로젝트를 만듭니다.
2. **웹 앱 등록**: 프로젝트 개요에서 웹 아이콘(`</>`)을 누르고 별명을 적어 등록합니다. 화면에 `firebaseConfig` 값이 나옵니다.
3. **Google 로그인 켜기**: **Security > Authentication > Sign-in method**에서 Google을 켜고 저장합니다.
4. **도메인 승인**: Authentication의 **Settings > Authorized domains**에 `깃허브아이디.github.io`를 추가합니다. `https://`와 저장소 이름은 빼세요.
5. **데이터베이스 만들기**: **Databases & Storage > Firestore**에서 데이터베이스를 만듭니다. 에디션을 고르라고 하면 Standard, 시작 모드는 **프로덕션 모드**를 고릅니다. 위치는 나중에 바꿀 수 없으니 이용자와 가까운 곳(서울은 `asia-northeast3`)을 고르세요.
6. **보안 규칙 게시**: Firestore의 규칙(Rules) 탭 내용을 모두 지우고 `firestore.rules`의 내용을 붙여넣어 게시합니다.
7. **설정 넣기**: `firebase-config.js`의 `null` 자리에 2번에서 받은 값을 넣고 깃허브에 올립니다.

```js
window.FIREBASE_CONFIG = {
  apiKey: "...",
  authDomain: "내프로젝트.firebaseapp.com",
  projectId: "내프로젝트",
  appId: "..."
};
```

### 확인하기

Google 로그인을 누르고 글을 하나 저장했을 때 상단에 "내 계정에 저장됨"이 나오면 됩니다. Firestore의 데이터 탭에는 `users > (사용자 ID) > decks`가 생깁니다.

| 상단 문구 | 할 일 |
|---|---|
| 이 주소가 Firebase 승인된 도메인에 없습니다 | 4번을 확인하세요. |
| Firebase에서 Google 로그인을 켜 주세요 | 3번을 확인하세요. |
| Firestore 보안 규칙 때문에 막혔습니다 | 6번을 확인하세요. |
| Firebase에 연결하지 못했습니다 | 7번의 값과 인터넷 연결을 확인하세요. |

### 알아 둘 점

- `firebaseConfig`의 `apiKey`는 웹 앱에 공개되는 식별용 값이라 저장소에 올려도 됩니다. 글을 지키는 것은 보안 규칙이므로 6번을 꼭 하세요.
- **서비스 계정 키(JSON 파일)는 절대 올리지 마세요.** 이 앱에는 필요 없습니다.
- 로그인하기 전에 그 브라우저에서 만든 글은 처음 로그인한 계정으로 옮겨집니다. 여러 명이 쓰는 컴퓨터에서는 주의하세요.
- 다른 이용자의 글은 앱에서 보이지 않지만, Firebase 프로젝트 관리자는 콘솔에서 모든 글을 볼 수 있습니다. 여러 사람에게 공개한다면 개인정보 처리방침을 마련하세요.
- 두 기기에서 같은 글을 동시에 고치면 나중에 저장한 내용이 남습니다.

## 파일

| 파일 | 역할 |
|---|---|
| `index.html` | 앱 본체 |
| `cmaps-ko.json` | 한글 PDF용 글자표 |
| `firebase-config.js` | Firebase 설정값 |
| `firestore.rules` | Firestore 보안 규칙 |
| `licenses/` | 외부 구성요소의 라이선스 전문 |

## 외부 구성요소

| 구성요소 | 쓰는 곳 | 라이선스 |
|---|---|---|
| Adobe CMap Resources | `cmaps-ko.json` (pdfjs-dist 3.11.174의 한글 글자표를 base64로 변환) | `licenses/adobe-cmap.txt` |
| pdf.js 3.11.174 | PDF 읽기 (CDN) | Apache-2.0, `licenses/pdfjs.txt` |
| JSZip 3.10.1 | DOCX, HWPX 읽기 (CDN) | MIT 또는 GPLv3, `licenses/jszip.md` |
| Firebase JS SDK 13.5.1 | 로그인, 저장 (CDN) | Apache-2.0 |
| IBM Plex Sans KR | 글꼴 (Google Fonts) | SIL OFL 1.1 |

이 앱 자체의 라이선스는 아직 정하지 않았습니다. 다른 사람이 코드를 가져다 쓰게 하려면 `LICENSE` 파일을 추가하세요.
