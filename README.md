# 내 방 홈페이지 (GitHub Pages용)

이 폴더의 파일 3개를 GitHub에 올리면 바로 홈페이지가 됩니다.

| 파일 | 하는 일 |
|---|---|
| `index.html` | 화면과 동작 (평소에는 고칠 필요 없음) |
| `content.json` | 이름, 프로필, 일정, 캘린더, 노래, 좋아하는 것, 메모 내용 (**내용은 이 파일만 고치면 됨**) |
| `README.md` | 이 안내문 |

## 1. 처음 올리기

1. https://github.com 에 가입하고, **2단계 인증을 꼭 켭니다** (Settings → Password and authentication → Two-factor authentication, 또는 Passkey).
   - 이 사이트의 보안은 GitHub 계정이 지켜 줍니다. 계정만 안전하면 다른 사람은 내용을 바꿀 수 없어요.
2. 오른쪽 위 **+ → New repository**
   - Repository name: `아이디.github.io` (예: 아이디가 `boseong` 이면 `boseong.github.io`)
   - **Public** 선택 → **Create repository**
3. 만들어진 저장소 화면에서 **uploading an existing file** 을 누르고, `index.html`, `content.json`, `README.md` 를 끌어다 놓은 뒤 **Commit changes**.
4. 저장소의 **Settings → Pages** 에서
   - Source: **Deploy from a branch**
   - Branch: **main**, 폴더 **/(root)** → **Save**
5. 1~2분 뒤 `https://아이디.github.io` 로 들어가면 홈페이지가 보입니다.

> 저장소 이름을 다른 이름(예: `myroom`)으로 하면 주소가 `https://아이디.github.io/myroom/` 이 됩니다.

## 2. 사이트 안 관리페이지로 고치기 (추천)

비밀번호 대신 **GitHub 토큰**으로 로그인해요. 고친 내용은 GitHub의 `content.json`에 바로 기록돼서 1~2분 뒤 모든 방문자에게 보여요.

### 토큰 만들기 (처음 한 번)

1. GitHub에 로그인한 채로 https://github.com/settings/personal-access-tokens/new 에 들어갑니다.
   (Settings → Developer settings → Personal access tokens → **Fine-grained tokens** → Generate new token)
2. **Token name**: 아무 이름 (예: `내 방 관리`)
3. **Expiration**: 90일 정도를 추천해요. 기간이 끝나면 새로 만들면 돼요.
4. **Repository access**: **Only select repositories** → 이 사이트 저장소 하나만 고릅니다.
5. **Permissions → Repository permissions → Contents**: **Read and write**
6. **Generate token** → `github_pat_...` 로 시작하는 토큰을 복사합니다. (이 화면을 닫으면 다시 볼 수 없어요)

### 로그인하고 고치기

1. 사이트에서 **♥ 시작 → 로그인** (또는 관리페이지) → 토큰 붙여넣기 → **들어가기**
2. 관리 메뉴에서 고칠 곳을 골라 고치고 **저장**
3. 자기 기기에서만 "이 기기에서 로그인 유지"를 체크하세요. 체크하지 않으면 브라우저 탭을 닫을 때 로그아웃돼요.

### 토큰 안전하게 쓰기

- 토큰은 비밀번호와 같아요. 남에게 보여 주거나 카톡 등에 붙여넣지 마세요.
- 다른 사람 컴퓨터에서 썼다면 꼭 **로그아웃**을 누르세요.
- 토큰이 새어 나간 것 같으면 GitHub의 Fine-grained tokens 화면에서 **Delete** 하면 바로 못 쓰게 돼요.
- 잘못 고쳤으면 관리 메뉴의 **GitHub 수정 기록 보기**에서 예전 내용을 확인하고 되돌릴 수 있어요.

## 3. GitHub에서 직접 고치기

1. GitHub 저장소에서 `content.json` 을 누르고 오른쪽 위 연필 아이콘(Edit)을 누릅니다.
2. 내용을 고친 뒤 **Commit changes** 를 누르면 1~2분 뒤 사이트에 반영됩니다.
3. 잘못 고쳤으면 **History** 에서 예전 버전으로 되돌릴 수 있어요.

### 고칠 때 주의할 점 (JSON 형식)

- 글자는 항상 `"큰따옴표"` 안에 씁니다.
- 항목과 항목 사이에는 쉼표 `,` 를 넣고, **마지막 항목 뒤에는 쉼표를 넣지 않습니다.**
- 줄바꿈은 `\n` 으로 씁니다.
- 저장 후 사이트에 "content.json을 읽지 못했어요"가 뜨면 쉼표나 따옴표가 빠진 것입니다. https://jsonlint.com 에 붙여넣으면 어디가 틀렸는지 알려 줘요.

### 항목별 설명

```json
"name": "최보성",                       // 창 제목, 시작 메뉴, 페이지 제목에 쓰여요
"profile": ["최보성", "ISTJ", ...],      // 프로필 창의 ♥ 목록 (한 줄에 하나)
"intro": "오늘도 천천히,\n...",          // 프로필 아래 소개 문구

"week": { "월": "저녁 8시 방송", "화": "쉬는 날", ... },
                                         // 일정표 (매주 반복). 비우면 "일정 없음"
                                         // "휴"나 "쉬"가 들어가면 노란색으로 표시

"events": [
  {"date": "2026-12-24", "text": "연말 특집 방송", "color": "보라"}
],                                       // 캘린더 날짜별 일정

"dayColors": { "2026-12-24": "분홍" },   // 캘린더 날짜 칸 배경색

"songs": [
  {"link": "https://www.youtube.com/watch?v=영상ID"},
  {"link": "https://youtu.be/영상ID", "title": "제목 직접 지정", "artist": "가수 직접 지정"}
],                                       // 유튜브 링크만 넣으면 제목·가수·시간은 자동으로 채워져요
                                         // 자동으로 가져온 게 마음에 안 들면 title, artist 를 직접 적으면 그게 우선이에요

"likes":  ["딸기 우유", "고양이"],        // 좋아해요
"lately": ["뜨개질"],                     // 요즘 빠진 것
"memo": "오늘의 한마디\n..."              // 메모장의 처음 내용 (방문자가 쓴 메모는 그 사람 브라우저에만 저장)
```

(위 `//` 설명은 이해를 돕기 위한 것이에요. 실제 `content.json` 에는 `//` 를 쓰면 안 돼요.)

**색 이름**: 민트, 분홍, 노랑, 보라, 하늘, 살구

## 4. 알아 두기

- 주말과 공휴일 글자색, 공휴일 이름은 자동이에요. 공휴일 자료는 2025~2027년까지 들어 있고, 2028년부터는 신정·삼일절처럼 날짜가 고정된 공휴일만 표시돼요.
- 유튜브에서 다른 사이트 재생을 막아 둔 영상은 재생되지 않아요. 그럴 땐 같은 노래의 다른 영상(공식 음원 "- Topic" 채널 등)을 넣어 보세요.
- 관리페이지 화면은 누구나 열어 볼 수 있지만, 저장은 GitHub가 토큰을 확인한 뒤에만 돼요. 페이지 코드에는 비밀번호나 토큰이 들어 있지 않아요. GitHub 계정의 2단계 인증과 토큰 관리가 곧 사이트 보안이에요.
- 공개 사이트이니 실명, 생일처럼 본인 확인에 쓰일 수 있는 정보는 꼭 필요한 만큼만 올리세요.
- `index.html` 을 컴퓨터에서 더블클릭해서 열면 `content.json` 을 읽지 못해요. 꼭 GitHub Pages 주소로 확인하세요.
