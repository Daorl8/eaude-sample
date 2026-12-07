# STRUCTURE · eaude-sample (v0.1 · 원페이지 · Clinical Ivory)

```
eaude-sample/
├─ index.html                          단일 파일(CSS · JS 인라인) · lang="ko"
├─ wrangler.toml                       name = eaude-sample → eaude-sample.lgt3232.workers.dev
├─ .assetsignore                       img/ · _old/ · 문서 · _deploy 배포 제외 (레포에 꼭 있어야 함 · R-86)
├─ eds-cormorant-v01.woff2             영문(Cormorant Garamond 300–500 · 라틴만)
├─ eds-cormorant-italic-v01.woff2      영문 이탤릭(300–500 · 라틴만)
├─ eds-gowunbatang-v01.woff2           한글 강조 줄(Gowun Batang 400 · 페이지 글자만)
├─ eds-pretendard-v01.woff2            본문 · 한글(Pretendard 300–600)
├─ eds-curtain.webp · eds-kit.webp     히어로 · About 사진(4:5)
├─ eds-ampoule.webp                    Care 와이드(1000×530)
├─ og-eds-v01.jpg · favicon-v01.png
├─ img/                                인스타 원본 86장 + _원문.md (배포 제외)
└─ CHANGELOG.md / STRUCTURE.md (레포에 안 올림 · R-38)
```

## 섹션 순서 (스탠다드형)
헤더(Eau de Skin · About · Concerns · Care · Visit · 카카오톡 예약 · `.snav`에 Booking 추가) → 히어로(2열: 문구 + 버튼 2 / 커튼 액자) → `#about`(모래 · 문장 + 이력 3 / 키트 액자) → `#concerns`(6칸 표 · 모바일 2열 · 700↑ 3열) → `#care`(모래 · 앰플 와이드 + 관리 3줄) → `#booking`(다크 · 예약제 / 원문 안내 + 버튼 2) → `#visit`(정보 + 버튼 3 / 지도) → 마무리(모래 · 워드마크 · 원문 슬로건 · 버튼 2) → 푸터 + `.quick`(카카오톡 예약 · 전화 · 길찾기).

## 규칙
- 색: 종이 #FAF6F0 · 모래 #F2EAE0 · 에스프레소 #2A1D16 · 갈색 #6B4331 · 보조 #6A5C52 · 선 #E2D6C8 · 금선 #B79473(장식만) · 번호 #98724F · 다크 글자 #F4ECE2 / #CDBDAE · 크림 버튼 #F1E4D3.
- 모서리 2px(R-20) · 사진 액자 = 사진 뒤 16px 어긋난 금선(`.frame::before`).
- 글꼴: 영문 제목 Cormorant 300(「de」 등 이탤릭) · 한글 강조 Gowun Batang 400(h3 굵기 400 명시 · R-58) · 본문 Pretendard. 번호는 `lining-nums`(R-87).
- 히어로 h1 nowrap · 모바일 16vw / PC 6.4vw(900–1024에서 두 줄 꺾임 방지).
- 템플릿 기본 `figure{margin:0}`(R-84) · 인쇄 리빌 `transition:none`(R-85) · `p:not([class])`(R-62/64) · 헤더 불투명(R-61) · 앵커 112/80(R-60) · `.snav`(R-59) · `is-in`(R-57) · R-25 앵커(R-68) · 899.98(R-70) · 시간 범위 nw(R-74) · @핸들 nw(R-82).

## 링크
- 카카오톡 채널 pf.kakao.com/_huebn(메인 · 예약/문의) · 전화 010-7463-9461(사인 · 확인 필요 1) · 네이버 지도 place 1298046013 · 인스타 @eaude_skin
