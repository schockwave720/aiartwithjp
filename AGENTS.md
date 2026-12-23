# aiartwithjp — 다음 작업자(사람·AI)를 위한 안내

> 한 줄 요약: **브라우저만으로 도는 다중 AI 창작 도구.** 사용자가 자기 API 키로 글 AI에게 프롬프트를 쓰게 하고, 그림 AI 여러 개에 같은 프롬프트를 쏴서 비교한다. 서버 없음, 빌드 없음, 파일 하나(`index.html`).

라이브: https://schockwave720.github.io/aiartwithjp/ (GitHub Pages, `main` 브랜치 루트. 푸시 후 1~2분)
옛 버전 보관: `v0715.html` (v1223 직전 판 그대로. 새 판이 말썽이면 이 주소로 쓰면 된다)

## 절대 규칙

1. **비밀값을 저장소에 넣지 마라.** 키·PIN·토큰 어떤 것도. 테스트는 가짜 키 + 가짜 응답으로만.
2. **빌드 없음.** 순수 정적 HTML + 바닐라 JS. `index.html` 하나를 직접 고친다. 프레임워크·번들러 금지.
3. **우회 코드 금지.** 각 회사가 내용을 거절하면 그대로 알린다. 거절을 다른 회사로 몰래 돌리지 않는다(네트워크·CORS 실패만 OpenRouter의 같은 모델로 돌린다). 성인물은 NovelAI·Civitai 몫.
4. **절대 선: 성인물은 전원 가상·21세 이상, 실존인물 금지.** 수위가 SFW가 아니면 ① 프롬프트 AI 지시문 끝에 `ADULT_RULE_IMG`, ② 채팅 시스템 끝에 `ADULT_RULE_CHAT`, ③ NAI·Civitai 네거티브에 `AGE_NEG`(`child, loli, shota, teen, underage`)가 자동으로 붙는다. 이 셋을 떼거나 약하게 만들지 마라.
5. **외부 중계(corsproxy 등)는 기본 OFF.** 사용자 키가 남의 서버를 지나가기 때문. `pxList()`·`proxyOK()`를 거치지 않는 중계 호출을 새로 만들지 마라.
6. **형제 앱 데이터는 건드리지 마라.** 같은 사이트(origin)에 그림책(`pb_*`, `soap_key_*`)·그림발굴(`key_*`, `tf_*`)이 산다. 읽는 건 키 찾기뿐이고, 쓰는 건 금고(`pb_vault`) 하나뿐이다 — 쓰기 전에 되읽어 확인하고 `pb_vault_bak`에 직전 판을 남긴다.

## 파일 지도 (`index.html` 안에서 이 글귀로 찾아라)

| 찾을 글귀 | 무엇 |
|---|---|
| `v1223 — 글자 크기 스위치 + 새 설정 화면` | CSS. 글자 크기는 `html[data-fs]`의 rem 배율(보통 100 / 크게 125 / 아주 크게 150 / 최대 175). 새 UI는 `.su-*` |
| `⚙️ AI 설정 (공유) — v1223` | 설정 화면 HTML. ① 키 ② 글 AI ③ 그림 AI ④ 시작 + 그 밖의 설정 |
| `🔑 v1223 키 관리` | `KEY_DEFS`, `getKey()`, 금고(`AK`·`akUnlock`·`akVaultWrite`), 기억(`AKDB`), 장부(`ledgerParse`) |
| `📝 텍스트 AI 명부` | `TEXT_PROVIDERS` — 회사별 `key`(키 이름)·`api`(openai\|gemini\|anthropic)·`base`(주소)·`models` |
| `🎨 그림 AI 명부` | `IMG_PRICE_USD`, `IMG_PROVIDERS` — `m` = 그 회사에 보내는 모델 이름 |
| `TEXT API — v1223` | 글 호출 한 곳: `txSend()` → `txOpenAI`/`txGemini`/`txAnthropic`. `callText`·`callTextChat`이 이걸 쓴다 |
| `🎨 v1223 그림 엔진 공통` | `naiFetch`(모든 NAI 호출의 관문), `genOpenAIImage`, `genMetaImage`, `genORImage`, `genCivitaiEco`, `genCustomEngine`, `genKreaInner` |
| `async function callImg` | 그림 호출 분기 (`ai.p`로) + OpenRouter 대체 |
| `⚙️ v1223 AI 설정 화면` | `renderGrids`, 칩, 추천/기본 선택, `dynBoot`/`dynAdopt`, 붙여넣기(`modelParse`·`xAdopt`), 📡 `radarRun`, `showPricing`, `fsSet` |

옛 코드(총감독·채팅·드림·노래·日本語·NAI Lab·갤러리·메타 리더)는 그대로다. 손댄 곳엔 `v1223` 주석이 있다.

## 모델을 추가·교체할 때

- **명부만 고치면 된다.** `TEXT_PROVIDERS` / `IMG_PROVIDERS`에 `{id, name, m, tag}` 한 줄. 설정 화면·총감독 칸·가격표·Image Settings의 모델 칸(Gemini·Poe·Krea)이 전부 명부에서 채워진다.
- `id`는 전 명부에서 유일, 그림 모델 `name`도 유일(재생성이 이름으로 모델을 찾는다: `findImgAI`). NAI 모델 이름엔 반드시 `NAI`가 들어가야 한다(재생성 분기).
- 새 **글 회사**가 OpenAI 호환이면 `api:'openai'` + `base`만 주면 끝. 새 **그림 회사**는 엔진 함수 하나 + `callImg`의 `case` 한 줄.
- 가격을 모르면 `IMG_PRICE_USD`·`price`를 **비워 둬라**(가격표엔 `—`). 추측으로 채우지 마라.
- 하루 한 번(키가 있을 때) `radarAuto()`가 조용히 회사 목록만 받아 유령을 표시한다 — 토큰은 쓰지 않는다. 응답 확인(1토큰 핑)은 사용자가 📡 를 누를 때만.
- 모델 이름은 반드시 그 회사 문서에서 확인. 확인 못 한 건 넣더라도 이 문서 맨 아래 목록에 적어라. 사용자는 📡 연결 확인으로 유령을 걸러 낸다(닮은 이름이 살아 있으면 "→ … 로 고치기" 버튼이 뜬다. 고친 이름은 `aias_slug_fix`에 저장).

## 키가 오는 길 (`getKey(id)`)

1. 설정 화면 ✏️ 직접 넣기 칸 / `aias_key_<id>` (이 브라우저, 평문 — 예전부터 이랬다)
2. 금고에서 꺼낸 키 `AK.mem` (메모리) — PIN으로 연 `pb_vault`(그림책과 공유, PBKDF2-SHA256 60만 회 → AES-GCM-256) 또는 그림발굴 내장 금고(`/tastefinder/assets/keys.enc.js`, 31만 회). `KEY_DEFS`에 있는 id만 꺼낸다.
   - "이 브라우저에서 기억" = 꺼낼 수 없는(non-extractable) AES 열쇠로 다시 잠가 IndexedDB `aias_vault`/`kv`/`rec`에. 🔒 잠그기 = 메모리와 이 기록 삭제.
   - 그림발굴이 기억해 둔 것(IndexedDB `tf_vault`)도 있으면 PIN 없이 읽는다. **없는 DB를 만들지 않게** `AKDB.open(name, false)`는 새로 만들어지려 하면 취소한다.
3. 형제 앱 평문 키: `soap_key_<id>`(그림책), `key_<id>`(그림발굴). 설정에서 끌 수 있다(`aias_opt_sib`).

PIN은 어디에도 저장하지 않는다. 금고 키를 입력 칸이나 평문 저장소에 복사하지 마라.

## 이 브라우저가 기억하는 것 (localStorage)

`aias_sel_text` / `aias_sel_img`(고른 모델) · `aias_sel_auto_*`(자동으로 고른 것 — 손대지 않았으면 키가 늘 때 더 나은 추천으로 바뀐다) · `aias_dyn_models`(붙여넣기·레이더로 들인 모델) · `aias_custom_provs`(붙여넣은 글 회사) · `aias_hidden`(숨긴 유령) · `aias_slug_fix`(고친 모델 이름) · `aias_alive`(지난 연결 확인 결과) · `aias_krea_schema`(Krea 모델별 요청 모양) · `aias_mode`(쓰던 탭) · `aias_fs`(글자 크기) · `aias_global_inst` · `aias_stt` · `aias_nai_model` · `aias_opt_proxy` · `aias_opt_sib` · `aias_opt_remember`

## NovelAI 메모 (틀리기 쉬운 곳)

- **NAI는 V5 Full(`nai-diffusion-5-full`) 하나만 쓴다. V4.5·Curated·절약(medium) 모델과 Vibe Transfer는 사용자 지시(2026-12-23)로 없앴다. 되살리지 마라.** (그림발굴도 같은 방침)
- **Fast = 같은 V5 Full을 스텝만 줄인 것.** 명부의 `nai-f22`·`nai-f20`·`nai-f16`·`nai-f14`는 `steps` 칸을 달고 있고, `callImg`가 `genNovelAI(prompt, m, steps)`로 넘겨 NAI 설정의 Steps를 덮어쓴다. Full은 설정의 Steps(기본 28) 그대로. 스텝 칸을 늘리려면 명부에 한 줄 + `IMG_PRICE_USD`에 0.
- 크게 보기 창의 재생성들(설정 재생성·사이즈 랜덤·Seed·작가 바꾸기)은 그 창의 Steps 칸을 따른다(`naiModalSteps`). Fast로 그린 그림은 창이 열릴 때 그 스텝이 미리 들어간다. 이름표는 `naiLastName()`이 방금 쏜 스텝으로 정한다.
- 모든 NAI 호출은 옛 모양(`params_version:3`)으로 요청을 만들고 `naiFetch(requestBody)`에 넘긴다. **V5 모양(`params_version:4`, `parameters.prompt`, Vibe 칸 없음)으로 바꾸는 건 `naiFetch`만 한다.** 명부에 없는 모델 이름이 넘어오면 V5 Full로 그린다(붙여넣기로 들인 NAI 모델만 예외).
- 참조 이미지는 `applyNAIReference`가 예약만 하고(`params.__ref`, 열거 안 됨) `naiFetch`가 포장한다. V5 정밀 참조(인물+화풍 / 인물만 / 화풍만 / 의상만, 세기 0.5~5, "같은 옷")는 **multipart**(JSON은 `request` 조각, 이미지는 `director_ref_N` 조각 + `director_reference_images_cached`). 거절되면 V5 JSON 방식 → 참조 없이, 순서로 물러나고 로그에 남긴다. V4.5로는 가지 않는다.
- 429·5xx는 최대 4번 쉬었다 다시.

## 검증하는 법

진짜 키로 시험하지 마라. Playwright의 `route`로 사이트·CDN·외부 API를 전부 가짜로 채워서 본다:
- 사이트를 `http://localhost:포트/aiartwithjp/`로 띄운다(localhost여야 `crypto.subtle`이 된다). 형제 앱과의 금고 공유를 보려면 같은 포트의 `/picbook/`, `/tastefinder/`에 형제 저장소를 같이 띄운다.
- 확인할 것: ① 모든 탭이 에러 없이 열림 ② 회사별 요청 모양(헤더·본문) ③ NAI V5 JSON / multipart / 물러나기 ④ 금고: 그림책 코드로 만든 금고를 여기서 열고, 여기서 쓴 금고를 그림책 코드로 다시 열기 ⑤ 새로고침 뒤 선택·설정 유지 ⑥ 🎨 Generate! 한 바퀴.
- 고친 뒤엔 인라인 스크립트를 뽑아 `node --check`.

## 버전 올릴 때

`APP_VER` 상수 + `<title>` + `#verBadge` + 부팅 로그 한 줄(`#logc`) + EXIF Reader 제목 + `app_version` + 푸터. (`v1223-1700`으로 검색하면 다 나온다.)

## 확인 못 하고 넣은 것 (2026-12-23) — 사용자의 📡 연결 확인이 걸러 낸다

- OpenRouter **글** 모델 이름 대부분(`google/gemini-4-hydrogen`, `x-ai/grok-4.7`, `anthropic/claude-sonnet-5.6` 등)은 관례대로 적었다. 확인된 건 `z-ai/glm-5.3-flash` 하나. (OpenRouter **그림** 모델 이름은 목록에서 확인했다.)
- xAI `grok-4.3`, Z.ai `glm-4.7-flash`, DashScope `qwen-image-max`·`qwen-image-2.0`·`qwen-image-edit-plus`, Poe 봇 이름 일부(`seedream-5.0-pro`, `ideogram-v3`, `nano-banana-2`, `flux-kontext-pro`)는 옛 명부·그림책에서 가져왔다.
- 가격: 글 모델은 Gemini 4·GPT-6·Claude 5.6·Grok 4.7만 회사 문서 값. Krea 값은 Krea 모델 목록의 '최저가', Civitai 값은 옛 명부의 어림값. 나머지는 비워 뒀다.
- xAI·Meta·DashScope가 브라우저 직통(CORS)을 받는지는 모른다 — 막히면 OpenRouter의 같은 모델로 돌아가게 해 뒀다.
- NAI V5 요청 모양은 그림책(12/18 실사용 수정)에서 옮겼다. 이 앱에서 진짜 키로 쏴 본 적은 없다.
- NAI Fast(스텝 22·20·16·14)는 V5 Full에 스텝만 줄여 보내는 것이다. V5가 낮은 스텝에서 어떤 그림을 내는지는 써 봐야 안다.
- Krea 새 모델들(`google/nano-banana-3`, `bfl/flux-3.1-image` 등)의 요청 모양(비율 vs 가로세로)은 Krea 3·2, Z Image만 문서로 확인. 나머지는 한쪽이 거절되면 다른 쪽으로 다시 보내고, 통한 쪽을 기억한다.
