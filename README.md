# 터치툰 — 서버 카탈로그 (`catalog.json`)

**터치툰**(`구경꾼에서 주인공으로`) 앱이 실행될 때마다 읽어 가는 작품 목록입니다.
앱을 다시 올리지 않아도 이 파일 하나만 고치면 앱의 홈·작품 상세·회차·컷·터치 핸들이 바뀝니다.

## 읽는 주소

- **raw.githubusercontent**
  `https://raw.githubusercontent.com/1bandit-coder/touchtoon-catalog/main/catalog.json`
- **raw 주소 (jsDelivr 미러)**
  `https://cdn.jsdelivr.net/gh/1bandit-coder/touchtoon-catalog@main/catalog.json`

앱은 두 주소가 모두 안 될 때(오프라인 등) 기기에 받아 둔 캐시 → 앱에 내장한 사본 순서로 그대로 동작합니다.

## 지금 들어 있는 것

- **6개 장르 · 23편** — 장르 순서: 📖 `4컷 만화`(맨 앞 책장) · `액션 · 판타지` · `로맨스 · 드라마` · `미스터리 · 스릴러` · `일상 · 개그` · `SF · 단편 실험작`
  - 장르별 편수: `4컷 만화` 2 · `액션 · 판타지` 3 · `로맨스 · 드라마` 6 · `미스터리 · 스릴러` 4 · `일상 · 개그` 4 · `SF · 단편 실험작` 4
- **《그녀의 부드러운 머릿결》**(`rom-hair-01`) — 순정만화 4컷 · 2컷 `슥`(`hair-stroke`) 핸들
- **《빨간 우산》**(`red-umbrella-01`, 로맨스 · 드라마) — 세로형 5컷(1260×1260) · 2컷 `탁!`(`umbrella-tap`, x 59.0 · y 57.5 · r 12) 우산 터치(시작 `cut2_start.webp` → `over` `cut2_end.webp`) + AI BGM(`demo/red_umbrella/bgm.mp3`) + 우산 펴기 효과음(`sfx_umbrella_open.mp3`) + 빗소리(`sfx_rain.mp3`)
- **《첫 비행》**(`first-flight-01`, `4컷 만화` — 📖 `#F59E0B`, 장르 맨 앞·대표 배너) — 4컷 만화(800×800) · 4번째 칸 `톡!`(`umbrella-tap`, x 50 · y 50 · r 22, 시작 `cut4_q.webp` → `over` `cut4.webp`) + AI BGM(`demo/first_flight/bgm.mp3`) + 공개 효과음(`sfx_reveal.mp3`)
- **《세상에서 제일 무서운 괴물》**(`scariest-monster-01`, `4컷 만화`) — 4컷 만화(1000×1000) · 4번째 칸 `톡!`(`umbrella-tap`, x 50 · y 50 · r 22, 시작 `cut4_q.webp` → `over` `cut4.webp`) + AI BGM(`demo/scariest_monster/bgm.mp3`) + 공개 효과음(`sfx_reveal.mp3`)
- **대표 배너**(`banner`·`banners`, 4개): 《첫 비행》 → 《세상에서 제일 무서운 괴물》 → 《빨간 우산》 → 《그녀의 부드러운 머릿결》
- 나머지 19편 — 데모·모션 패널·원고 슬롯(`placeholder`)

### 보류·정리된 작품

- **《네온 루프탑》**(`neon-01`, 액션 · 판타지) — **보류(비노출)**. 애니메이션 다듬기 전까지 `catalog.json`에서 뺐습니다. 원본 JSON은 `archive/neon-01.hold.json`의 `work`에 그대로 있고, 복원은 `genres[action].works.insert(0, work)` 한 줄이면 됩니다. 에셋 폴더 `demo/neon/`는 손대지 않고 유지합니다.
- **《동백꽃》**(`camellia-01`) — **완전 삭제**(2026-12-29). 원화는 저장소 밖 Drive 직링크였고 `catalog.json`에서 빠졌습니다. 앱 호환용 연출 이름 `camellia-poke`·`camellia-flap`·`camellia-tumble`과 소리 파일 이름만 아래 표에 남아 있습니다.

## 구조 (schema 1)

```jsonc
{
  "schema": 1,
  "app": "터치툰",
  "slogan": "구경꾼에서 주인공으로",
  "updatedAt": "2026-12-29T08:26:04+09:00",   // 저장할 때마다 자동 갱신
  "banner":  { "workId": "first-flight-01", "eyebrow": "…", "title": "…", "subtitle": "…", "cta": "1화 바로 보기" },
  "banners": [ { "workId": "first-flight-01", … }, { "workId": "scariest-monster-01", … }, … ],
  "genres": [
    {
      "id": "fourcut", "name": "4컷 만화", "icon": "📖", "accent": "#F59E0B",
      "works": [
        {
          "id": "first-flight-01",       // 고유 id (중복 금지)
          "title": "첫 비행",
          "author": "뮤즈 · 4컷 만화",
          "badges": ["터치 인터랙션", "4컷", "AI 음악"],
          "synopsis": "…",
          "cover": { "from": "#9BD3F0", "to": "#F6D9A8", "accent": "#FFE9B0", "pattern": "bokeh", "glyph": "🐦",
                     "image": "demo/first_flight/cover.webp" },
          "genre": "fourcut",
          "preview": false,               // true 면 '미배포' — 관리자 앱 검수 중인 작품
          "episodes": [
            {
              "id": "first-flight-01-ep1", "no": 1, "title": "첫 비행", "kind": "animated",
              "sub": "4컷 만화 · 4번째 칸 톡 눌러 확인 · AI BGM",
              "palette": ["#7FB8DC", "#FFE9B0", "#F6D9A8"],
              "bgm": "demo/first_flight/bgm.mp3", "bgmVolume": 0.4,      // 선택 · 없으면 BGM 없음
              "scenes": [
                { "t": "image", "src": "demo/first_flight/cut1.webp", "w": 800, "h": 800, "alt": "…" },
                { "t": "image", "src": "demo/first_flight/cut4_q.webp", "over": "demo/first_flight/cut4.webp",
                  "w": 800, "h": 800, "fx": "umbrella-tap",               // 효과 연출 이름
                  "handle": { "x": 50, "y": 50, "r": 22, "word": "톡!" } // 터치 핸들 (x·y 는 그림 기준 %)
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

### 장면(`scenes[].t`)과 핸들

| 항목 | 값 |
| --- | --- |
| `t` | `title` · `image` · `motion` · `speech` · `preview` · `video` |
| `fx` | `touch` · `hair-stroke` · `umbrella-tap` (앱 호환용으로 보류·삭제 작품의 연출 이름 `neon-*` · `camellia-*`도 남아 있음) |
| `handle` | `{ "x": 0~100, "y": 0~100, "word": "툭!", "r": 8 }` — `x`·`y` 는 컷 그림 기준 백분율, `r` 은 터치 반경(그림 폭 기준 %, 없으면 8) |
| `done` | 핸들을 다 만졌을 때 보여 줄 한 줄 안내 (선택) |
| `alt` | 그림 설명(접근성) (선택) |

### 효과음

| fx | 효과음(앱 자산) |
| --- | --- |
| `neon-dash` · `neon-wire` · `neon-zip` · `neon-land` (보류) | `demo/neon/sfx_rev.mp3` · `sfx_cling.mp3` · `sfx_zip.mp3` · `sfx_thud.mp3` |
| `camellia-poke` · `camellia-flap` · `camellia-tumble` (삭제) | `demo/camellia/sfx_poke.mp3` · `sfx_flap.mp3` · `sfx_tumble.mp3` |
| `umbrella-tap` | `demo/red_umbrella/sfx_umbrella_open.mp3` (장면 `sfx` 로 직접 지정 — 《첫 비행》·《세상에서 제일 무서운 괴물》은 각 폴더의 `sfx_reveal.mp3`) |

장면에 `sfx` 주소(`sfx_*.mp3`)를 직접 넣으면 그 파일을 그대로 씁니다.
《빨간 우산》 1컷에는 잔잔한 빗소리 루프 `demo/red_umbrella/sfx_rain.mp3`(8초)를 `sfx`로 넣어 두었습니다.

## 고치는 방법 — `터툰 관리자` 앱

`터툰 관리자`(Android · 패키지 `com.bandit.apptoon.admin`) 앱이 이 저장소의 `catalog.json` 을 고칩니다.

1. 앱의 ⚙ **GitHub 토큰 설정**에 Fine-grained 토큰을 한 번 넣습니다.
   - **Repository access**: `touchtoon-catalog` 하나만
   - **Permissions → Repository permissions → Contents**: **Read and write**
2. 작품 목록에서 `전체` / `미배포` / `공개` 탭, ▲▼ 순서, 공개 토글을 다룹니다.
3. 작품을 열어 컷 원화 위의 핸들 핀을 끌어 `x`·`y`·`r`·의성어·FX·안내 문구를 고칩니다.
4. **[☁️ 서버에 저장]** → 바뀐 내용(diff)을 확인하고 저장하면 이 파일에 새 커밋이 생기고 `updatedAt` 이 자동으로 바뀝니다.
   직전 원본은 앱 기기 안에도 백업됩니다.

토큰은 앱 기기 안에만 저장되며, 이 저장소에는 들어 있지 않습니다.
