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

- **2개 장르 · 15편** — 2026-12-30 기준(《닫힌 문》·《거꾸로 쓴 모자》 폐기): 📖 `4컷 만화` 14편 · ☂️ `감성 단편` 1편
- **📖 4컷 만화**(`fourcut`, `#F59E0B`) — 책장 순서:
  1. **《첫 비행》**(`first-flight-01`, 뮤즈 · 4컷 만화 1호) — 800×800 · 4번째 칸 `톡!` · 기존 BGM · **대표 배너(hero)**
  2. **《충전 완료(?)》**(`charger-off-01`, 뮤즈 · 4컷 만화 13호) — 1000×1000 · 4번째 칸 `톡!` · AI BGM ① · 일상 네컷(2026-12-29 신규) · **4컷 회상 엄마 `딸깍` 수정본**(2026-12-29)
  3. **《2호선 잠실》**(`line2-jamsil-01`, 뮤즈 · 4컷 만화 14호) — 1000×1000 · 4번째 칸 `톡!` · AI BGM ① · 일상 네컷(2026-12-29 신규) · **2컷 말풍선 제거 → 만화 의성어** `덜컹덜컹! 끼이이익—!`(2026-12-29)
  4. **《트리플 클릭의 비애》**(`double-click-01`, 비서 · 4컷 만화) — 1000×1000 · 4번째 칸 `톡!` · AI BGM ① · 일상 네컷 · **4R 대결 비서판 v3**(2026-12-30 · 통통한 만화 말풍선·꼬리 경계선 0% 리터치) · 교훈 `급할수록 확인 필수.`
  5. **《안 보이는 뿌리》**(`hidden-roots-01`, 뮤즈 · 4컷 만화 3호) — 800×800 · AI BGM ②
  6. **《눈사람의 봄》**(`snowman-spring-01`, 뮤즈 · 4컷 만화 4호) — 800×800 · AI BGM ② · **배너 카드**
  7. **《세상에서 제일 무서운 괴물》**(`scariest-monster-01`, 비서 · 4컷 만화) — 1000×1000 · 4번째 칸 `톡!` · 기존 BGM
  8. **《작은 별의 길》**(`little-star-path-01`, 뮤즈 · 4컷 만화 5호) — 800×800 · AI BGM ④
  9. **《짝 잃은 양말》**(`single-sock-01`, 뮤즈 · 4컷 만화 6호) — 800×800 · AI BGM ④ · **v18 일상 버전 교체**(2026-12-29)
  10. **《무거운 집》**(`heavy-house-01`, 뮤즈 · 4컷 만화 7호) — 800×800 · AI BGM ②
  11. **《뒤집힌 우산》**(`flipped-umbrella-01`, 뮤즈 · 4컷 만화 9호) — 800×800 · AI BGM ①
  12. **《놓친 풍선》**(`lost-balloon-01`, 뮤즈 · 4컷 만화 10호) — 800×800 · AI BGM ③
  13. **《모래성》**(`sandcastle-01`, 뮤즈 · 4컷 만화 11호) — 787×786 · AI BGM ①
  14. **《반딧불 전등》**(`firefly-lamp-01`, 뮤즈 · 4컷 만화 12호) — 784×780 · AI BGM ④
- **☂️ 감성 단편**(`emotional`, `#E5675C`):
  - **《빨간 우산》**(`red-umbrella-01`, 뮤즈 · 터치툰 1호) — 세로형 5컷(1260×1260) · 2컷 `탁!`(`umbrella-tap`, x 59.0 · y 57.5 · r 12) 우산 터치(시작 `cut2_start.webp` → `over` `cut2_end.webp`) + AI BGM(`demo/red_umbrella/bgm.mp3`) + 우산 펴기 효과음(`sfx_umbrella_open.mp3`) + 빗소리(`sfx_rain.mp3`) · **배너 카드**
- **공통 4컷 스키마** — `kind: animated` · 4장면(800×800급) · 4번째 칸 `cut4_q.webp`(무드별 `?` 카드) → `over` `cut4.webp` · `fx: umbrella-tap` · `handle: { x: 50, y: 50, r: 22, word: "톡!" }` · `sfx`: 각 폴더 `sfx_reveal.mp3`(첫 비행과 동일 파일) · `bgmVolume: 0.4`
- **대표 배너**(`banner`·`banners`, 3개): 《첫 비행》(hero) → 《눈사람의 봄》 → 《빨간 우산》
- **AI BGM 4무드**(새 11편 공유, 54.2~55.0초 · 모노 44.1kHz · 96kbps · **-19.5 LUFS** · 2초 페이드 인/아웃 · 앞머리 무음 없음)
  - ① 밝고 발랄한 낮 — 《뒤집힌 우산》·《모래성》·《충전 완료(?)》·《2호선 잠실》·《트리플 클릭의 비애》
  - ② 잔잔한 피아노·하프 — 《안 보이는 뿌리》·《눈사람의 봄》·《무거운 집》
  - ③ 감동 스트링스+피아노 — 《놓친 풍선》
  - ④ 별밤 오르골 녹턴 — 《작은 별의 길》·《짝 잃은 양말》·《반딧불 전등》
- **커버 선택** — 반전을 아끼려고 《안 보이는 뿌리》·《눈사람의 봄》·《작은 별의 길》·《놓친 풍선》·《모래성》·《반딧불 전등》·《짝 잃은 양말》(v18: `cover-v18`은 바닥에 떨어진 양말이 반전을 드러내 `panel1` 사용)은 `panel1`을, 《무거운 집》·《뒤집힌 우산》은 스포일러 없는 `cover-v1.jpg`를, 《충전 완료(?)》는 제목 카드가 얹힌 `cover-v1.jpg`를, 《2호선 잠실》은 제목 카드가 얹힌 `cover-v4.jpg`를 커버로 씁니다.

### 보류·정리된 작품

- **《닫힌 문》**(`closed-door-01`, 뮤즈 · 4컷 만화 8호) — **폐기(removed)**(2026-12-29, 사용자 요청). 원본 work 객체는 `archive/closed-door-01.removed.json`의 `work`에, 직전 대표 배너는 같은 파일의 `previousBanner`에 그대로 있습니다. 복원은 `genres[fourcut].works.insert(0, work)` 후 배너 복원. 에셋 폴더 `demo/closed_door/`는 손대지 않고 유지합니다.
- **《거꾸로 쓴 모자》**(`upside-down-hat-01`, 뮤즈 · 4컷 만화 2호) — **폐기(removed)**(2026-12-29, 사용자 요청). 원본 work 객체는 `archive/upside-down-hat-01.removed.json`의 `work`에 그대로 있습니다. 복원은 `genres[fourcut].works.insert(6, work)`. 에셋 폴더 `demo/upside_down_hat/`는 손대지 않고 유지합니다.
- **《네온 루프탑》**(`neon-01`, 액션 · 판타지) — **보류(비노출)**. 애니메이션 다듬기 전까지 `catalog.json`에서 뺐습니다. 원본 JSON은 `archive/neon-01.hold.json`의 `work`에 그대로 있고, 복원은 `genres[action].works.insert(0, work)` 한 줄이면 됩니다. 에셋 폴더 `demo/neon/`는 손대지 않고 유지합니다.
- **《그녀의 부드러운 머릿결》**(`rom-hair-01`) + 레거시 더미 19편(`act-02~04`, `rom-01~04`, `mys-01~04`, `com-01~04`, `sfi-01~04`) — **정리 보관**(2026-12-29 감동·터치감 14편 개편). 원본 work 객체 20개가 `archive/legacy_removed.json`의 `works` 배열에 `{ genreId, genreName, index, work }`로 남아 있고, 복원하려면 해당 장르의 `works`에 `work`를 넣으면 됩니다.
- **《동백꽃》**(`camellia-01`) — **완전 삭제**(2026-12-29). 원화는 저장소 밖 Drive 직링크였고 `catalog.json`에서 빠졌습니다. 앱 호환용 연출 이름 `camellia-poke`·`camellia-flap`·`camellia-tumble`과 소리 파일 이름만 아래 표에 남아 있습니다.

## 구조 (schema 1)

```jsonc
{
  "schema": 1,
  "app": "터치툰",
  "slogan": "구경꾼에서 주인공으로",
  "updatedAt": "2026-12-29T10:07:33+09:00",   // 저장할 때마다 자동 갱신
  "banner":  { "workId": "first-flight-01", "eyebrow": "…", "title": "…", "subtitle": "…", "cta": "1화 바로 보기" },
  "banners": [ { "workId": "first-flight-01", … }, { "workId": "snowman-spring-01", … }, … ],
  "genres": [
    {
      "id": "fourcut", "name": "4컷 만화", "icon": "📖", "accent": "#F59E0B",
      "works": [
        {
          "id": "first-flight-01",        // 고유 id (중복 금지)
          "title": "첫 비행",
          "author": "뮤즈 · 4컷 만화 1호",
          "badges": ["터치 인터랙션", "4컷", "AI 음악"],
          "synopsis": "…",
          "cover": { "from": "#F7DDAE", "to": "#8E5A2B", "accent": "#FFE9B0", "pattern": "rays", "glyph": "🚪",
                     "image": "demo/first_flight/cover.webp" },
          "genre": "fourcut",
          "preview": false,               // true 면 '미배포' — 관리자 앱 검수 중인 작품
          "episodes": [
            {
              "id": "first-flight-01-ep1", "no": 1, "title": "첫 비행", "kind": "animated",
              "sub": "4컷 만화 · 4번째 칸 톡 눌러 확인 · AI BGM",
              "palette": ["#F2C57C", "#FFE9B0", "#8E5A2B"],
              "bgm": "demo/first_flight/bgm.mp3", "bgmVolume": 0.4,      // 선택 · 없으면 BGM 없음
              "scenes": [
                { "t": "image", "src": "demo/first_flight/cut1.webp", "w": 800, "h": 800, "alt": "…" },
                { "t": "image", "src": "demo/first_flight/cut4_q.webp", "over": "demo/first_flight/cut4.webp",
                  "w": 1016, "h": 1016, "fx": "umbrella-tap",              // 효과 연출 이름
                  "handle": { "x": 50, "y": 50, "r": 22, "word": "톡!" }   // 터치 핸들 (x·y 는 그림 기준 %)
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
| `umbrella-tap` | `demo/red_umbrella/sfx_umbrella_open.mp3` (장면 `sfx` 로 직접 지정 — 4컷 만화 12편은 각 폴더의 `sfx_reveal.mp3`) |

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
