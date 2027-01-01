# FakeGuard — AI 음성·이미지·동영상 위조 탐지

> **"귀를 속이는 목소리도, 눈과 프레임을 속이는 것도 신호·픽셀·프레임으로 읽어냅니다."**
> Apex Core Industries (에이펙스 코어 인더스트리) 제1호 제품 · 1차 시제품 **v0.3** · 기준일 2027-01-01

- GitHub 저장소: `nec7900/apex-fakeguard`
- 라이브 URL: https://apex-fakeguard.vercel.app/ — **현재 라이브는 v0.3** (2027-01-01 22:47 KST Vercel 배포 완료 · 22:48 KST 라이브 스모크 30/30 · 커밋 `bbf196f`)
- **v0.3 상태: 실배포 완료** — GitHub `nec7900/apex-fakeguard` main 푸시(커밋 `bbf196f4f90347e363ccab20926b956f48410005`) → Vercel 자동 배포(2027-01-01 22:47:36 KST) → 라이브 검증(2027-01-01 22:48:53 KST · 30/30)
  - 라이브 검증: `/` HTTP 200 · sha256 `50453253567a46b1bc82486e10a80ac3b87e3c093d41f48378c4041161fadb0c` 로컬 v0.3과 일치 · `/og-image.png` HTTP 200 `image/png` 1200×630 · 헤드리스 스모크 30/30(콘솔/페이지 에러 0, 외부 요청 0)
  - v0.2 백업: `_backup_v02/` (`index.html`, `README.md`, `COMPANY.md`)

---

## 1. 제품 정의

**FakeGuard**는 음성·이미지·동영상 파일의 **주파수·픽셀·프레임 흔적**을 브라우저 안에서 직접 분석해, **AI 딥페이크·보이스피싱·합성/편집 이미지·편집/합성 동영상(릴스) 의심 신호**를 0~100% 위험도와 근거 4~6줄로 보여 주는 **브라우저 기반 멀티모달 1차 탐지 엔진**이다.

- **3개 실드 + 비교**: ① **Audio Shield** (음성) ② **Image Shield** (이미지·캡처) ③ **Video Shield** (동영상·릴스) + ④ **A/B Compare** (두 결과 나란히 비교)
- **핵심 차별점**: 가짜 점수가 아니라 **실제 연산**. 음성은 Web Audio API FFT, 이미지는 Canvas 픽셀 연산, 동영상은 `<video>`+`<canvas>` 키프레임 픽셀 연산과 프레임 간 변화량을 계산하고 결정론적 가중 합산으로 위험도를 산출한다.
- **프라이버시**: 분석은 **전부 사용자의 브라우저 안에서** 실행된다. 어떤 파일도 서버로 전송되지 않는다(네트워크 요청 0건, 외부 CDN·라이브러리 0개, 단일 HTML 파일).

### 1차 시제품의 정직한 한계 (UI·리포트·문서 공통 표기)

> **브라우저 내 실제 신호·픽셀·프레임 연산 기반 1차 판별이며 법적 증거가 아닙니다. 클라우드 AI 딥러닝 모델 연동은 추후 예정입니다.**

- 이 엔진은 "신호·픽셀·프레임 흔적 기반 1차 스크리닝"이며, 판별 정확도를 보장하지 않는다. 결과는 법적 증거가 아니다.
- 고급 AI 음성은 고주파·배경음을 자연스럽게 복원할 수 있고, SNS·메신저를 거친 이미지·영상은 메타데이터가 지워지며 재인코딩으로 미세 노이즈가 사라진다. 따라서 **"안전" 판정이 '진짜'를 보장하지 않는다**.
- 반대로 전화망(300~3,400Hz)·노이즈 캔슬링 마이크·저화질 압축 영상은 원래 고주파·미세 노이즈가 적어 위험 신호가 과하게 나올 수 있다 — 그래서 결과는 항상 "의심 신호"로 표현한다.
- 이미지 메타데이터 스캔은 파일 **앞 256KB**만 실제 바이트에서 문자열로 탐색한다. 동영상은 파일 메타데이터를 스캔하지 않고 키프레임 픽셀·시간 변화만 본다.
- 동영상은 영상 길이에 걸쳐 **균등 간격 8~12개 키프레임**만 샘플링한다(전체 프레임 검사가 아니다). 키프레임 사이의 짧은 편집은 놓칠 수 있다.

---

## 2. v0.3 핵심 업그레이드 (v0.2 → v0.3)

### 2.1 Video Shield (신규) — 동영상·릴스 키프레임 포렌식

- **입력**: `.mp4 .webm .mov`(브라우저가 디코딩 가능한 형식, 최대 **80MB**, 최소 0.2초). 30초 제한 없음(키프레임만 샘플링).
- **키프레임 추출**: HTML5 `<video>`를 영상 길이에 걸쳐 균등한 시각(4%~96%)으로 시크하며 `<canvas>`에 캡처. 개수 `n = clamp(8 + floor(길이/2), 8, 12)` (긴 영상일수록 12개에 가까움). 작업 해상도는 긴 변 480px 이하.
- **프레임별 실제 연산**: 각 키프레임을 JPEG quality 0.85로 재인코딩해 비교(Image Shield와 동일한 `computePixelForensics` 공용 엔진).

| # | 지표 | 실제 계산 | 위험 계수 변환 (0~1) |
|---|---|---|---|
| 01 | **프레임 ELA 재압축 편차** | 키프레임별 ELA(재인코딩 후 픽셀 절대차) 위험 계수를 평균. 평균/최대 ELA 편차·핫스팟 비율 표시. ELA 히트맵은 프레임별로 생성해 클릭 시 표시 | 이미지 ELA와 동일식(핫스팟 비율/8%, p95−중앙값/25) → 프레임 평균 |
| 02 | **프레임 라플라시안 노이즈 분산** | 그레이스케일 3×3 라플라시안 평균 절대값과 16×12 블록 변동계수 → 프레임 평균 | 이미지 노이즈와 동일식(매끄러움 80% + 불균일 45%) → 프레임 평균 |
| 03 | **프레임 RGB 엔트로피·클리핑** | 채널별 셰넌 엔트로피 평균·클리핑 비율 → 프레임 평균 | 이미지 RGB와 동일식(엔트로피 70% + 클리핑 30%) → 프레임 평균 |
| 04 | **프레임 간 변화량 일관성 (신규)** | 연속 키프레임의 그레이스케일 평균 절대차 `delta_i`(% of full range, 0~100) → 중앙값 `dMed`, 최대 `dMax`, `jumpRatio = dMax / max(dMed, 0.35)`, `jumpRisk = clamp((jumpRatio−2.0)/3.0)`, `flatRisk = clamp(0.6×clamp((0.35−dMed)/0.35) + 0.4×clamp((frozenFrac−0.35)/0.5))`, `temporalRisk = clamp(0.55×jumpRisk + 0.45×flatRisk)`. 정지 프레임 = `delta < 0.25%` | temporalRisk |
| 05 | **프레임 간 위험도 불일치 (신규)** | 프레임별 로컬 위험도(`0.40×ELA + 0.35×노이즈 + 0.25×RGB`)의 표준편차·범위 | `mixRisk = clamp(0.6×clamp((σ−0.05)/0.20) + 0.4×clamp((범위−0.25)/0.45))` |

- **위험도 산출식 (결정론적, 랜덤 요소 없음)**
```
위험도 = clamp( 100 × (0.20×ELA + 0.24×노이즈 + 0.12×RGB + 0.32×변화량일관성 + 0.12×불일치)
                + (5개 중 하나라도 위험계수 ≥ 0.65 이면 +15점), 0, 100 )
등급: 0~34 안전(Safe) · 35~64 주의(Caution) · 65~100 위험(Danger)
프레임별 표시 위험도_i = clamp(100 × (0.46×로컬위험_i + 0.28×temporalRisk + 0.26×jumpFactor_i), 0, 100)
  jumpFactor_i = clamp((delta_i / max(dMed, 0.35) − 2.0) / 3.0)   (i=0은 delta_0 사용)
```
- **시각화**: ① **프레임별 위험도 타임라인 Canvas**(0/35/65/100 임계 밴드, 위험도 곡선·프레임 점, TOP 프레임 강조, 하단 반투명 막대 = 프레임 간 변화량) ② **가장 의심스러운 프레임 썸네일 스트립**(위험도 내림차순 정렬, TOP·순위 배지, 시간·위험도 표시, 클릭 시 선택) ③ **선택한 프레임 원본 + ELA 열화 히트맵** 나란히 표시.
- **내장 데모 2종**(파일 없이 즉시 체험, 브라우저에서 실시간 생성하는 400×225 캔버스 12프레임 시퀀스):
  - **DEMO A — 자연스러운 연속 변화**: 부드럽게 팬·이동하는 풍경 + 프레임마다 변하는 센서성 그레인 → **3% 안전** (프레임 위험 2~3%).
  - **DEMO B — 인위적 점프·평탄·혼합**: 좁은 색 범위의 무노이즈 평탄 그라디언트 정지 구간 + 갑작스러운 컷 점프(노이즈 프레임) + 복제 정지 프레임 → **75% 위험** (temporal 0.956, jumpRatio 103.4×, 정지 8건, 프레임 위험 최고 75% @ #6).
- **업로드 실측(VP9 WebM 5초 480×270, 10키프레임)**: `natural_motion.webm` **4% 안전** vs `spliced_mixed.webm` **81% 위험** (temporal 0.973, jumpRatio 124.9×, 정지 7건).
- **오류 처리**: 비동영상(`err.vidType`) · 80MB 초과(`err.vidSize`) · 0.2초 미만(`err.vidShort`) · 디코드 실패/손상(`err.vidDecode`) · 내장 데모 실패(`err.vidSample`).
- 결과: 결정론적 위험도·등급·근거 5줄·한계 배너 + 원본 미리보기/ELA 히트맵/타임라인/**썸네일 strip** + 복사·JSON·인쇄(PDF)·공유 카드·이력 저장.

### 2.2 A/B 비교 모드 (신규)

- 분석기 탭에 **⚖️ A/B 비교 (Compare)** 추가. 탭 뱃지에 담긴 슬롯 수(`0/2`·`1/2`·`2/2`) 표시.
- **슬롯 A / 슬롯 B**: 각 결과 화면의 **[A에 담기] / [B에 담기]** 버튼으로 현재 결과 스냅샷(위험도·등급·근거·지표 위험 계수)을 담는다. 슬롯 카드에는 유형·파일명·점수·등급·상위 3개 지표 미니 바가 표시된다.
- **빠른 채우기 프리셋 3종**(내장 샘플 즉시 비교):
  - 🔊 음성 샘플 A(0%) vs B(98%) → **Δ +98%p**
  - 🖼️ 이미지 샘플 A(11%) vs B(43%) → **Δ +32%p**
  - 🎬 동영상 데모 A(3%) vs B(75%) → **Δ +72%p**
- **비교 결과**: ① 슬롯 A/B 점수와 **Δ 위험도 차이**(`+32%p`/`−98%p`, 어느 쪽이 얼마나 위험한지 문장) ② **지표별 A vs B 막대 차트 Canvas**(같은 유형이면 지표별 위험 계수 0~100%를 A 시안·B 핑크 막대로 나란히, 각 행에 Δ %p 표시) ③ 서로 다른 유형(음성↔이미지 등)은 Δ만 비교하고 안내 문구 표시.
- **조작**: A ↔ B 바꾸기(Δ 부호 반전) · 슬롯 비우기 · 초기화 · 비교 결과 복사(텍스트).
- 비교 계산은 모두 브라우저 로컬·결정론적이며, 프리셋 분석은 로컬 이력에 저장하지 않는다.

### 2.3 공유용 PNG 판별 요약 카드 (신규)

- Audio·Image·Video 결과 화면의 **공유 카드 저장 (PNG)** 버튼 → Canvas로 **1080×1080** 다크 리포트 카드를 실제 렌더링해 `fakeguard-share-<audio|image|video>-<YYYYMMDD-HHmmss>.png`로 다운로드.
- 카드 구성: FakeGuard·Apex Core Industries 브랜드 + 일시 + 엔진 표기(AUDIO/IMAGE/VIDEO SHIELD) · **위험도 게이지(0~100%)** · 등급 배지 · 판정 제목 · 입력 파일명 · **핵심 근거 TOP 3**(지표명·값·설명 한 줄) · **한계 문구 박스** · `apex-fakeguard.vercel.app`.
- 현재 UI 언어(KR/EN)에 맞춰 카드 문구도 함께 전환된다(영문 모드 한글 0자).
- 링크 미리보기용 **OG 이미지 1200×630**은 `og-image.png`(KR)·`promo/og-image_en.png`(EN)로 생성했다. `og-image.png`는 v0.3 배포 때 `index.html`과 같은 폴더(저장소 루트)에 올라갔고 `https://apex-fakeguard.vercel.app/og-image.png`로 라이브 연결돼 있다(HTTP 200 · `image/png` · 1200×630 · 921,975B).

### 2.4 SEO·Open Graph·Twitter Card·파비콘

- `<title>`, `<meta name="description">`, `canonical`, `robots`, Open Graph(`og:type=website`, `og:site_name`, `og:title`, `og:description`, `og:url=https://apex-fakeguard.vercel.app/`, `og:locale`, `og:image` 1200×630), Twitter Card(`summary_large_image`, `twitter:title`, `twitter:description`, `twitter:image`, `twitter:url`) 추가.
- **인라인 SVG 파비콘**(`data:image/svg+xml`) 유지 — 외부 URL 의존 없음. `KR | EN` 전환 시 `document.title`·`meta description`·OG/Twitter 문구도 함께 전환된다.

### 2.5 KR | EN 완전 동기화

- 새로 추가된 Video Shield · Compare · 공유 카드 · 안내·오류·토스트·이력 문구까지 전부 `KR | EN` 실시간 전환에 포함(신규 키 약 120개, `I18N.ko`/`I18N.en` 동시 정의).
- 영문 모드에서 화면에 보이는 본문(정적 문구 + 동적 결과·지표명·판정·한계·비교 설명·차트 라벨·공유 카드) **한글 0자**를 QA로 검증.

### 2.6 기존 v0.2 기능 무손상 (회귀 검증)

- Audio Shield(6지표 + 스펙트로그램 + 마이크), Image Shield(4지표 + ELA 히트맵 + 256KB 태그 스캔 + RGB 히스토그램), 로컬 이력(최대 30건 · 이제 **동영상** 유형 추가 · 4필터), 텍스트 복사·JSON·인쇄/PDF, API Docs 모달(클라우드 API 미리보기 — video 엔드포인트 예시 추가), 도입 문의 폼 모두 유지.
- 픽셀 포렌식 계산부를 `computePixelForensics()`로 공용화했으나 결과식·가중치는 v0.2와 동일 — **Audio 샘플 A 0% / B 98%, Image 샘플 A 11% / B 43% 그대로**임을 재측정으로 확인.
- 버전 표기 `v0.3`, 리포트 헤더·한계 문구를 "…1차 판별이며 법적 증거가 아닙니다. 클라우드 AI 딥러닝 모델 연동은 추후 예정입니다."로 통일.

---

## 3. QA 검증 (v0.3)

- 재현 가능한 Playwright Chromium QA: `qa/run_qa_v3.py` → **63 / 63 시나리오 통과**, 콘솔 에러 0건, 페이지 에러 0건, 외부 네트워크 요청 0건, alert/confirm 0건 (소요 76.5초).
- 결과 원시 데이터: `qa/qa_results_v3.json` · 보고서: `qa_simulation_report_v3.md` · 스크린샷: `qa/screenshots_v3/` (15장)
- 동영상 업로드 픽스처: `qa/video_v3/` (`make_video_fixtures_v3.py`로 로컬 생성 — VP9 WebM 2종 + 오류용 4종, 네트워크 사용 없음)

### 대표 측정 수치 (내장 샘플·픽스처 실측)

| 대상 | 위험도 | 등급 | 핵심 수치 |
|---|---|---|---|
| Audio 샘플 A 자연 목소리 | **0%** | 안전 | v0.2와 동일 |
| Audio 샘플 B AI 합성 의심 | **98%** | 위험 | v0.2와 동일 |
| Image 샘플 A 자연 텍스처 | **11%** | 안전 | v0.2와 동일 |
| Image 샘플 B 평탄 그라디언트 | **43%** | 주의 | v0.2와 동일 |
| Video 데모 A 자연스러운 연속 변화 | **3%** | 안전 | 12키프레임, 프레임 위험 2~3%, 점프비 1.1×, 정지 0 |
| Video 데모 B 인위적 점프·평탄·혼합 | **75%** | 위험 | 12키프레임, temporal 0.956, 점프비 103.4×, 정지 8건, 최고 프레임 #6 75% |
| Video 업로드 natural_motion.webm | **4%** | 안전 | 10키프레임, 480×270, 5.0초 |
| Video 업로드 spliced_mixed.webm | **81%** | 위험 | 10키프레임, temporal 0.973, 점프비 124.9×, 정지 7건 |
| Compare 음성 A vs B | 0% vs 98% | Δ **+98%p** | 6지표 정렬 |
| Compare 이미지 A vs B | 11% vs 43% | Δ **+32%p** | 4지표 정렬 |
| Compare 동영상 A vs B | 3% vs 75% | Δ **+72%p** | 5지표 정렬 |
| 공유 카드 PNG (video/audio/image) | 1080×1080 | — | 실제 다운로드 PNG 1.43MB·1.41MB·1.43MB, 색상 1,500+ |

### 스크린샷 (`qa/screenshots_v3/`)

- `desktop_hero_v3.png` · `desktop_audio_v3.png` · `desktop_image_v3.png`
- `desktop_video_shield.png` (데모 B 결과: 타임라인+썸네일 스트립) · `desktop_en_v3.png`
- `desktop_compare.png` · `desktop_compare_chart.png`
- `share_card_sample.png` (실제 다운로드한 1080×1080 동영상 공유 카드) · `share_card_image.png`
- `mobile_v3.png` · `mobile_v3_top.png` · `mobile_v3_video_input.png` · `mobile_v3_video_strip.png` · `mobile_v3_compare.png` · `mobile_v3_compare_chart.png`

---

## 4. 타겟 고객

| 우선순위 | 세그먼트 | 왜 필요로 하는가 | 사용 시나리오 |
|---|---|---|---|
| **1차 (수익화)** | 금융권 (은행·증권·보험) 정보보호팀·임원실·고객센터 | 고객·임원 사칭 보이스피싱, 내부 송금 지시 사기, 위조 캡처·영상 | 의심 통화 녹음 1차 확인, 내선 안내용 탐지 도구, 사칭 릴스 확인 |
| **1차 (수익화)** | 일반 기업 임원실·보안팀·재무팀·마케팅 | CEO 사칭 메일·전화, 거래처 사칭, 합성 캡처·편집 릴스 증빙 | 임직원 교육용 시연, 의심 음성·이미지·영상 확인 |
| **2차 (확산)** | 개인·가족 (학생·학부모·시니어 가족) | 부모·자녀를 사칭한 전화, 합성 사진, 얼굴 합성 릴스 | 무료 체험·공유 카드로 인지도 확산 |
| **2차** | 크리에이터·SNS 운영자·팩트체크·언론 | 편집·합성 릴스, 재활용 영상 확인 | 릴스 업로드 전 셀프 체크, 의심 영상 1차 스크리닝 |
| **2차** | 보안·IT 서비스 리셀러, 통신사 부가서비스 | 기존 보안 제품에 탐지 기능 추가 | 클라우드 API 연동 (추후) |

---

## 5. 로드맵

| 버전 | 핵심 내용 | 상태 |
|---|---|---|
| v0.1 | 브라우저 내 Web Audio FFT 기반 4지표 음성 1차 판별, 마이크, 랜딩·요금·데모 폼 (27개 QA) | ✅ 완성 · Vercel 실배포 (백업: `_backup_v01/`) |
| v0.2 | Audio 6지표+스펙트로그램, Image Shield 4지표(ELA·라플라시안·메타·RGB), KR\|EN, 이력 30건, 복사·JSON·PDF, API Docs (67/67 QA) | ✅ Vercel 실배포 완료 (2027-01-01 22:21 KST · 커밋 `56f5a88`) (백업: `_backup_v02/`) |
| **v0.3 (현재)** | **Video Shield(키프레임 8~12개·ELA/노이즈/엔트로피/변화량/불일치·타임라인·의심 프레임 스트립·ELA 히트맵·내장 데모 2종), A/B 비교(슬롯·Δ·지표별 바 차트·프리셋), 1080 공유 카드 PNG, SEO/OG/Twitter 메타·OG 이미지, KR\|EN 전면 동기화** | ✅ **v0.3 실배포 완료 (2027-01-01 22:47 KST Vercel 배포 · 22:48 KST 라이브 스모크 30/30 · 커밋 `bbf196f`) · 로컬 QA 63/63** |
| v0.4 | 정식 클라우드 AI 딥러닝 판별 모델(스펙트로그램·이미지·프레임 분류) + `POST /v2/analyze/audio · image · video` API 실연동, 계정·팀 좌석 | 계획 |
| v1.0 | 기업 대시보드, 내선 전화·콜센터 녹음 연동, 실시간 통화 경고, 오탐/미탐 리포트, 보안 인증·계약 체계 | 계획 |

---

## 6. 폴더 구조

```
work/ai-company/
├── COMPANY.md                          # 회사 운영 문서 (조직·원칙·승인 규칙)
└── fakeguard/
    ├── README.md                       # 이 문서 (v0.3 제품 정의·지표·로드맵)
    ├── index.html                      # 시제품 웹앱 v0.3 (단일 파일, 외부 요청 0)
    ├── og-image.png                    # 링크 미리보기 1200×630 (KR) — index.html과 같은 폴더에 배포
    ├── qa_simulation_report.md         # v0.1 QA 보고서 (27 시나리오)
    ├── qa_simulation_report_v2.md      # v0.2 QA 보고서 (67 시나리오)
    ├── qa_simulation_report_v3.md      # v0.3 QA 보고서 (63 시나리오)
    ├── _backup_v01/                    # v0.1 백업 (index.html·README·COMPANY)
    ├── _backup_v02/                    # v0.2 백업 (index.html·README·COMPANY)
    ├── marketing/launch_pack.md        # v0.1 기준 콜드 메일·쇼츠 대본·런칭 글
    ├── promo/
    │   ├── PROMO_KIT.md                # v0.3 쇼츠/릴스 20초 대본 2편 + Product Hunt·커뮤니티 문구 KR/EN (초안, 게시 미실행)
    │   ├── og-image.png                # OG 이미지 KR 사본
    │   └── og-image_en.png             # OG 이미지 EN
    └── qa/
        ├── run_qa.py                   # v0.1 QA 스크립트
        ├── run_qa_v2.py                # v0.2 QA 스크립트 (67 시나리오)
        ├── run_qa_v3.py                # v0.3 QA 스크립트 (63 시나리오)
        ├── make_video_fixtures_v3.py   # v0.3 동영상 픽스처 생성기 (ffmpeg VP9, 로컬)
        ├── verify_live_v02.py          # v0.2 라이브(Vercel) 스모크 검증
        ├── verify_live_v03.py          # v0.3 라이브(Vercel) 스모크 검증 (HTTP·sha256·OG·스모크·스크린샷)
        ├── qa_results.json / qa_results_v2.json / qa_results_v3.json
        ├── live_v02_check.json         # v0.2 라이브 검증 결과 (16/16)
        ├── live_v03_check.json         # v0.3 라이브 검증 결과 (30/30 · 2027-01-01 22:48:53 KST)
        ├── audio_v2/ · images/         # v0.2 픽스처 (v0.3 회귀에 재사용)
        ├── video_v3/                   # v0.3 동영상 픽스처 (WebM 2종 + 오류용 4종)
        ├── screenshots/ · screenshots_v2/
        └── screenshots_v3/             # v0.3 스크린샷 15장 + 공유 카드 PNG + 라이브 화면 live_v03.png
```

---

## 7. 실행 방법

```bash
# 방법 1: 로컬 서버 (권장)
python3 -m http.server 8000 --directory work/ai-company/fakeguard
# → 브라우저에서 http://localhost:8000/

# 방법 2: index.html 파일을 브라우저로 직접 열기 (외부 라이브러리·네트워크 없음)

# v0.3 QA 재현 (이 컨테이너에서는 Chromium 런타임 라이브러리 경로 지정)
LD_LIBRARY_PATH=/workspace/build/libs python3 work/ai-company/fakeguard/qa/run_qa_v3.py

# v0.3 라이브(Vercel) 스모크 검증 — HTTP 200·sha256·OG 이미지·4탭 스모크·스크린샷
LD_LIBRARY_PATH=/workspace/build/libs python3 work/ai-company/fakeguard/qa/verify_live_v03.py

# 동영상 픽스처만 다시 만들기 (ffmpeg 필요)
python3 work/ai-company/fakeguard/qa/make_video_fixtures_v3.py --force
```

- 외부 CDN·폰트·라이브러리를 쓰지 않는 **단일 HTML 파일**이라 오프라인에서도 동작한다.
- `qa/run_qa_v2.py`는 v0.2 시점 고정 검증(버전 문자열 `0.2`, v0.2 문구 기대값)이라 v0.3 빌드에서는 그대로 통과하지 않는다. v0.2 기능 회귀는 `run_qa_v3.py`에 포함되어 있다.

---

## 8. 컴플라이언스·윤리 원칙

- **탐지만 한다**: 합성 음성·이미지·영상 제작, 동의 없는 복제, 사기 시연 도구는 만들지 않는다.
- **시연 동의**: 기업 시연에서 임원 목소리·캡처·영상을 쓰려면 사전 **서면 동의서**를 받고, 시연 후 즉시 폐기한다. 내장 데모는 전부 절차적 캔버스 생성물이다.
- **개인정보**: v0.3도 파일을 서버로 보내지 않으며, 동영상 분석은 `<video>`/`<canvas>` 로컬 처리 후 object URL을 즉시 해제한다. 이력에는 원본 바이트·프레임 이미지를 저장하지 않는다.
- **표현의 정직성**: "100% 판별", "완벽 차단" 같은 표현을 쓰지 않는다. 항상 "의심 신호", "1차 판별"로 표현하고, 한계 문구를 UI·리포트·공유 카드·홍보 문구에 일관되게 표기한다.
- **미성년 창업 제약**: 사업자 등록·PG·정산·계약은 성인(보호자) 명의 협조와 대표 승인 뒤에만 진행한다.

---

## 9. 현재 상태 / 대표 결정 필요

| 항목 | 상태 | 필요한 것 |
|---|---|---|
| v0.3 로컬 제작·QA | ✅ 완료 (63/63 · 콘솔/페이지 에러 0 · 외부 요청 0) | — |
| **v0.3 GitHub 푸시 · Vercel 재배포** | ✅ **v0.3 실배포 완료** — 커밋 `bbf196f` (2027-01-01 22:47:36 KST Vercel 자동 배포 · 22:48:53 KST 라이브 검증 30/30 · 라이브는 v0.3) | — (다음: 홍보 문구 검토·게시 승인) |
| 홍보 문구·쇼츠 대본 v0.3 | 초안 완성 (`promo/PROMO_KIT.md`) | 대표 검토·승인, 게시 계정·일정 |
| B2B 메일 발송 | v0.1 초안 (`marketing/launch_pack.md`) | 발신 이메일·수신처 — 대표 승인 후 발송 |
| 정식 AI 판별 모델·클라우드 API | v0.4 계획 | API 예산·키 및 백엔드 결정 |
