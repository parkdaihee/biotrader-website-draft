BioTrader 사이트 — 폴더 구조 안내
=================================

new/  (이 폴더를 VS Code에서 "폴더 열기"로 엽니다)
├─ index.html              ← 메인(홈) 페이지
├─ css/
│   └─ style.css           ← 모든 페이지가 공유하는 스타일(색·폰트 여기서 수정)
├─ pages/                  ← 메뉴 항목을 누르면 열리는 별도 페이지(총 18개)
│   ├─ [Tour]      overview.html · inventory.html · requests.html · shop.html · integrations.html
│   ├─ [Pricing]   plans.html · compare.html · quote.html
│   ├─ [Suppliers] distributors.html · become-supplier.html
│   ├─ [Resources] resources.html · events.html · customer-stories.html · blog.html · roadmap.html
│   └─ [Sector]    life-sciences.html · academic.html · university.html
└─ assets/
    └─ images/             ← 사진 파일 보관

[확인 방법]
1) VS Code에서 이 폴더(new)를 엽니다 (File > Open Folder)
2) index.html 을 열고 마우스 오른쪽 > Open with Live Server
3) 상단 메뉴(Tour/Pricing/Suppliers/Resources/Sector)에 마우스를 올리고
   드롭다운 항목을 클릭하면 각각의 페이지로 이동합니다.

[경로 규칙 — 중요]
- index.html(루트)에서 서브페이지로:  pages/plans.html
- 서브페이지(pages/)끼리 이동:         compare.html  (같은 폴더라 파일명만)
- 서브페이지에서 홈으로:               ../index.html
- 서브페이지에서 CSS로:               ../css/style.css
  ("../" = 한 단계 위 폴더로)

[메뉴-페이지 연결 위치]
- 메뉴 링크는 index.html 과 각 서브페이지의 <nav class="nav-menu"> 안에 있습니다.
- 메뉴 내용을 바꾸면 모든 파일에서 똑같이 바꿔야 합니다(아직 공통 분리 전).
