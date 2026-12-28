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

- **6개 장르 · 25편** — 장르: `액션 · 판타지` · `로맨스 · 드라마` · `4컷 만화` · `미스터리 · 스릴러` · `일상 · 개그` · `SF · 단편 실험작`
- 대표작 **《동백꽃》**(`camellia-01`, 로맨스 · 드라마 맨 앞) — 세로형 2:3(832×1248) 6컷 · 의성어 핸들 3단
  - 2컷 `툭!` (`camellia-poke`, x 60.3 · y 58.4)
  - 4컷 `퍼덕!` (`camellia-flap`, x 50.0 · y 37.0)
  - 5컷 `와락!` (`camellia-tumble`, x 51.0 · y 81.0)
  - 원화는 `https://lh3.googleusercontent.com/d/<ID>=w1280` 주소를 씁니다(Drive 공개 파일 직링크).
- **《네온 루프탑》**(`neon-01`) — 4컷 인터랙티브 원화(`neon-dash` · `neon-wire` · `neon-zip` · `neon-land`) + BGM(`demo/neon/bgm.mp3`) + 효과음 4종
- **《그녀의 부드러운 머릿결》**(`rom-hair-01`) — 순정만화 4컷 · 2컷 `슥`(`hair-stroke`) 핸들
- **《빨간 우산》**(`red-umbrella-01`, 로맨스 · 드라마) — 세로형 5컷(1260×1260) · 2컷 `탁!`(`umbrella-tap`, x 59.0 · y 57.5 · r 12) 우산 터치(시작 `cut2_start.webp` → `over` `cut2_end.webp`) + AI BGM(`demo/red_umbrella/bgm.mp3`) + 우산 펴기 효과음(`sfx_umbrella_open.mp3`) + 빗소리(`sfx_rain.mp3`)
- **《첫 비행》**(`first-flight-01`, `4컷 만화` — 📖 `#F59E0B`) — 4컷 만화(800×800) · 4번째 칸 `톡!`(`umbrella-tap`, x 50 · y 50 · r 22, 시작 `cut4_q.webp` → `over` `cut4.webp`) + AI BGM(`demo/first_flight/bgm.mp3`) + 공개 효과음(`sfx_reveal.mp3`)
- **《세상에서 제일 무서운 괴물》**(`scariest-monster-01`, `4컷 만화`) — 4컷 만화(1000×1000) · 4번째 칸 `톡!`(`umbrella-tap`, x 50 · y 50 · r 22, 시작 `cut4_q.webp` → `over` `cut4.webp`) + AI BGM(`demo/scariest_monster/bgm.mp3`) + 공개 효과음(`sfx_reveal.mp3`)
- 나머지 19편 — 데모·모션 패널·원고 슬롯(`placeholder`)

## 구조 (schema 1)

```jsonc
{
  "schema": 1,
  "app": "터치툰",
  "slogan": "구경꾼에서 주인공으로",
  "updatedAt": "2026-12-23T18:34:36+09:00",   // 저장할 때마다 자동 갱신
  "banner":  { "workId": "neon-01", "eyebrow": "…", "title": "…", "subtitle": "…", "cta": "1화 바로 보기" },
  "banners": [ { "workId": "rom-hair-01", … } ],
  "genres": [
    {
      "id": "romance", "name": "로맨스 · 드라마", "icon": "💌", "accent": "#FF375F",
      "works": [
        {
          "id": "camellia-01",            // 고유 id (중복 금지)
          "title": "동백꽃",
          "author": "김유정 (원작 · 1936 · Public Domain)",
          "badges": ["터치 인터랙션", "단편", "고전 명작"],
          "synopsis": "…",
          "cover": { "from": "#F6D77A", "to": "#7A9A55", "accent": "#FFD44D", "pattern": "bokeh", "glyph": "🌼",
                     "image": "https://lh3.googleusercontent.com/d/…=w1280" },
          "genre": "romance",
          "preview": false,               // true 면 '미배포' — 관리자 앱 검수 중인 작품
          "episodes": [
            {
              "id": "camellia-01-ep1", "no": 1, "title": "동백꽃", "kind": "animated",
              "sub": "세로형 6컷 · 의성어 3단 핸들 (툭! · 퍼덕! · 와락!)",
              "palette": ["#5a3a1e", "#ffd44d", "#8fae55"],
              "bgm": "demo/neon/bgm.mp3", "bgmVolume": 0.4,      // 선택 · 없으면 BGM 없음
              "scenes": [
                { "t": "image", "src": "…", "w": 832, "h": 1248, "alt": "…" },
                { "t": "image", "src": "…", "w": 832, "h": 1248, "alt": "…",
                  "fx": "camellia-poke",                           // 효과 연출 이름
                  "handle": { "x": 60.3, "y": 58.4, "word": "툭!" } // 터치 핸들 (x·y 는 그림 기준 %)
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
| `fx` | `touch` · `hair-stroke` · `neon-dash` · `neon-wire` · `neon-zip` · `neon-land` · `camellia-poke` · `camellia-flap` · `camellia-tumble` · `umbrella-tap` |
| `handle` | `{ "x": 0~100, "y": 0~100, "word": "툭!", "r": 8 }` — `x`·`y` 는 컷 그림 기준 백분율, `r` 은 터치 반경(그림 폭 기준 %, 없으면 8) |
| `done` | 핸들을 다 만졌을 때 보여 줄 한 줄 안내 (선택) |
| `alt` | 그림 설명(접근성) (선택) |

### 효과음

| fx | 효과음(앱 자산) |
| --- | --- |
| `neon-dash` · `neon-wire` · `neon-zip` · `neon-land` | `demo/neon/sfx_rev.mp3` · `sfx_cling.mp3` · `sfx_zip.mp3` · `sfx_thud.mp3` |
| `camellia-poke` · `camellia-flap` · `camellia-tumble` | `demo/camellia/sfx_poke.mp3` · `sfx_flap.mp3` · `sfx_tumble.mp3` |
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
