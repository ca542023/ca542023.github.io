# Jaewon Choi — Interactive Web CV (`reports/jaewon-web-cv/`)

정적·무의존성(single-page, no CDN, no webfont) 인터랙티브 영문 웹 CV.  
레퍼런스 `https://winnybeenie01.github.io/`의 에디토리얼 화이트 시트(좌측 사이드바 + 우측 메인 타임라인) 양식을 기본 골격으로 유지하고, 아래 인터랙션을 더했습니다.

## 파일 구성

```
reports/jaewon-web-cv/
├── index.html                  # 페이지 전체 (HTML + CSS + JS 내장, 외부 요청 없음)
├── og-image.png                # 1200×630 LinkedIn/OG 미리보기 카드
├── README.md
└── assets/
    ├── profile.jpg             # reports/jaewon-cv/profile.jpg 원본 (1240×1532)
    ├── waymo-hyundai-ioniq5.jpg # 현대 아이오닉 5 × 6세대 Waymo 드라이버 (1600×900, Waymo media resources)
    ├── hyundai.svg             # Hyundai Motor Company 워드마크 (Wikimedia Commons)
    ├── etas.svg                # ETAS 워드마크 (Wikimedia Commons, Etas-logo-blue-new.svg)
    ├── yonsei.png              # YONSEI UNIVERSITY 워드마크 (Wikimedia Commons, Yonsei_University_Logo.png)
    └── polyu.png               # The Hong Kong Polytechnic University 워드마크 (seeklogo, 여백 crop + 투명 처리)
```

## 인터랙션

| 기능 | 동작 |
|---|---|
| 상단 sticky 툴바 | 도메인 필터 칩 `All / Robotaxi & Pentest / ECU & Reversing / CSMS & TARA / Research`, `KO/EN` 언어 토글, `Copy Email`(토스트), `Print / PDF`(`@media print` 전용 레이아웃) |
| 도메인 필터 | 카드의 `data-domains`와 칩의 `data-match` 교집합으로 필터링. 필터 바에 활성 조건·결과 개수 표시, `Clear ✕`로 초기화, 결과 0건이면 empty state |
| 스킬 태그 필터 | 사이드바 `Core Skills` 태그(15개)와 카드 내 미니 태그가 동기화. 클릭 시 `data-skills` 매칭 카드만 페이드인, 같은 태그 재클릭 시 해제. 도메인 필터와 AND 결합 |
| Deep Dive 아코디언 | 경력 4건 + 연구/프로젝트 2건에 기술 상세 패널. `grid-template-rows: 0fr → 1fr` 애니메이션, `aria-expanded`/`aria-controls` 연결, `Expand all details` 버튼으로 일괄 펼침/접기 |
| 기술 상세 콘텐츠 | UDS 0x29 APCE 양방향 인증 흐름, SHE M1–M5 키 주입, SFA 무결성 증명, SecOC PDU/MAC/FV, ECU 테스트 매트릭스, IVN 퍼싱 파이프라인, HW/FW 리버싱, ISO/SAE 21434 V-모델·TARA 5단계, CIB(CAN PHY-Layer MitM) 비트 타임 SVG 다이어그램 |
| KO / EN | `data-i18n` 88개 키. 한국어 모드에서 헤드라인·요약·경력·연구·자격증·필터 UI가 한국어로 전환되고, 기술 상세(Deep Dive) 본문은 영문 유지(안내 문구 표시) |
| 기타 | 스크롤 진행 바, IntersectionObserver 페이드인, 커버 이미지 클릭 시 라이트박스(ESC/배경 클릭 닫기), 이메일 클릭 복사(clipboard API + `execCommand` fallback), 모바일 반응형(≤920 / ≤760 / ≤560px), `prefers-reduced-motion` 대응 |

## 인쇄 / PDF

브라우저 인쇄 시 툴바·필터 UI·토글 버튼은 숨겨지고 2단 시트가 A4에 맞게 재배치됩니다. 필터로 숨긴 카드도 인쇄에서는 모두 표시되며, **펼쳐 둔 Deep Dive는 인쇄에 포함**됩니다. 외부 링크 URL은 인쇄에서 각주 형태로 병기됩니다.

## GitHub Pages 배포 시 할 일

1. 저장소에 `reports/jaewon-web-cv/` 내용을 루트(또는 `/docs`)로 올리고 Pages를 켭니다.
2. `index.html`의 OG 메타 태그 두 곳을 절대 URL로 바꿉니다.
   - `og:image` / `twitter:image`: `https://<계정>.github.io/<저장소>/og-image.png`
   - `og:url` 추가: `https://<계정>.github.io/<저장소>/`
3. 배포 후 LinkedIn 프로필에 링크를 추가합니다.

## 이미지 출처

- Robotaxi 이미지: Waymo Media Resources (`https://waymo.com/media-resources/`) — press/educational 용도, 캡션에 `Image: Waymo media resources` 명기.
- 로고: 각 사·대학 상표로, 개인 이력 식별 목적의 사용. Wikimedia Commons 파일(CC0/상표 표기 정책) 및 PolyU 로고.
- 프로필 사진: 재원 님 제공 (`reports/jaewon-cv/profile.jpg`).
