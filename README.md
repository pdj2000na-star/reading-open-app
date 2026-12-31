# 읽고 열기 — 온라인 데이터 연동 시제품

짧은 글을 읽고 주관식 퀴즈 2개를 맞혀야 통과하는 화면입니다.
글 데이터는 HTML 안에 넣지 않고, 실행할 때 `data/` 폴더의 JSON을
`fetch`로 불러옵니다. 그래서 글을 추가·수정할 때는 JSON만 바꾸면 됩니다.

## 폴더 구조

```
reading-app-online/
├── index.html            # 화면 + 규칙 (데이터 주소 설정은 맨 위 DATA_BASE_URL)
├── README.md
├── illustrations/        # 삽화 300장 (수준별 100장, illustrations/<id>.webp)
└── data/
    ├── manifest.json     # 수준별 파일 이름·개수·버전·업데이트일
    ├── elementary3.json  # 초3 글 모음
    ├── elementary5.json  # 초5 글 모음
    └── middle2.json      # 중2 글 모음
```

실행 순서: `data/manifest.json` → 선택한 수준의 `data/*.json` →
안 읽은 글 중 하나를 랜덤으로 표시합니다.
읽은 글 기록과 선택한 수준은 브라우저 `localStorage`에 남습니다
(키: `readingApp.readIds.v1`, `readingApp.level.v1`).
한 수준의 글을 다 읽으면 기록을 비우고 처음부터 다시 섞습니다.

데이터를 불러오지 못하면(오프라인, 주소 오류 등) 안내 문구와 함께
`index.html`에 내장된 샘플 글 1개로 체험할 수 있습니다.

## GitHub Pages 배포

1. 이 폴더(`index.html`, `data/`, `README.md`)를 GitHub 저장소에 올립니다.
   - 저장소 루트에 올리거나, `reading-app-online/` 폴더째 올려도 됩니다.
2. 저장소 **Settings → Pages**에서 배포 소스를 고릅니다.
   - Source: `Deploy from a branch`
   - Branch: 올린 브랜치(예: `main`), 폴더는 루트(`/`) 또는 올린 위치에 맞게 선택
3. 잠시 뒤 `https://사용자이름.github.io/저장소이름/` 주소로 열립니다.
   폴더째 올렸다면 `https://사용자이름.github.io/저장소이름/reading-app-online/` 입니다.

이 경우 `index.html`과 `data/`가 같은 곳에 있으므로
아래 `DATA_BASE_URL`은 기본값 `''` 그대로 두면 됩니다.

## DATA_BASE_URL 설정법

`index.html`의 `<script>` 맨 위에 있습니다.

```js
const DATA_BASE_URL = '';
```

- **같은 폴더의 data/ 사용 (기본값)**: `''` 그대로 둡니다.
  상대경로로 `data/manifest.json`을 불러옵니다.
- **데이터를 다른 GitHub Pages 주소에 따로 올린 경우**:
  그 주소를 넣으면 화면 파일이 어디에 있든 그쪽 데이터를 불러옵니다.

  ```js
  const DATA_BASE_URL = 'https://사용자이름.github.io/데이터저장소이름/';
  ```

  - 끝에 `/`가 없어도 자동으로 붙여 줍니다.
  - 데이터 쪽에도 `data/manifest.json`과 수준별 JSON이 같은 구조로 있어야 합니다.
  - GitHub Pages는 다른 출처에서의 `fetch`를 허용하므로(CORS `*`)
    화면과 데이터 저장소가 달라도 동작합니다.

## 데이터 형식

`data/manifest.json`:

```json
{
  "version": "2026-12-30.1",
  "updated_at": "2026-12-30",
  "levels": {
    "elementary3": { "label": "초3", "file": "elementary3.json", "count": 100 },
    "elementary5": { "label": "초5", "file": "elementary5.json", "count": 100 },
    "middle2":     { "label": "중2", "file": "middle2.json",     "count": 50 }
  }
}
```

- `version`을 바꾸면 수준별 JSON을 `?v=버전`으로 다시 불러와
  브라우저 캐시에 남은 옛 글을 피합니다. 글을 고칠 때마다 올려 주세요.

수준별 파일은 `{ "level": ..., "label": ..., "count": ..., "stories": [...] }`
형태이고, 글 하나는 아래 필드를 씁니다.

| 필드 | 뜻 |
|---|---|
| `id` | 글 고유 번호 (읽은 기록에 사용) |
| `title`, `body` | 제목과 본문 (본문 문단은 빈 줄로 구분) |
| `quiz1`, `quiz2` | 주관식 문제 2개 |
| `answer1_keywords`, `answer2_keywords` | 채점 키워드 목록. 공백을 지운 답에 키워드(공백 제거) 중 하나라도 들어 있으면 정답 |
| `answer1_display`, `answer2_display` | 정답 공개 때 보여줄 문장. 2번 객관식 선택지에도 사용 |
| `hints1`, `hints2` | 문제별 힌트 목록. 그 문제를 2회 틀린 뒤부터 차례로 표시 |
| `illustration_prompt` | 삽화 생성용 메모. 화면에는 표시하지 않음 |
| `illustration_file` | 삽화 파일 경로 (`illustrations/<id>.webp`, 300편 전부). 앱은 내장 assets를 먼저 쓰고, 웹은 이 폴더에서 불러옴. 로드 실패 시 삽화 영역 숨김 |
| `illustration_url` (선택) | 삽화 이미지 주소. 있으면 `illustration_file`보다 먼저 사용. 상대경로면 `DATA_BASE_URL` 기준으로 불러옴 |

## 규칙 요약

- 수준 선택: 초3 / 초5 / 중2. 안 읽은 글 중 랜덤 표시.
- 주관식 퀴즈 2개. 빈 답이나 같은 답을 그대로 다시 낸 경우는 틀린 횟수에 넣지 않음.
- 힌트는 문제별로 2회 오답부터, 틀릴수록 다음 힌트.
- 글로 돌아가 다시 보기는 한 번만 가능.
- 총 6회 오답이면 1분 쉼 → 글부터 다시 읽고, 2번이 객관식으로 바뀜
  (선택지: 정답 `answer2_display` + 다른 글의 `answer2_display` 2개, 순서 섞음).
- 모두 맞히면 정답을 공개하고 7초 기다린 뒤 통과 버튼이 열림.

## 로컬에서 확인하기

`fetch`는 `file://`로 연 파일에서는 동작하지 않으므로(그때는 샘플로 폴백)
간단한 서버로 열어 보세요.

```bash
cd reading-app-online
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000 열기
```
