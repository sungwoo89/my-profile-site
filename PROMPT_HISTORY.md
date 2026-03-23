# Claude에게 요청한 내역

## 2026-03-24

### 프로필 사이트 최초 생성
- 검정 배경, cyan 포인트 컬러 기반의 다크 테마 프로필 사이트 제작 요청
- Tailwind CSS CDN 사용 (빌드 도구 없이 바로 실행 가능)
- 반응형 레이아웃 (모바일/데스크탑)

**구현된 섹션:**
- Header/Navigation: 고정 상단 네비게이션, 모바일 햄버거 메뉴
- Hero: 이름(swy), 직함(풀스택 개발자), 소개 문구, CTA 버튼
- About Me: 8년차 스타트업 풀스택 개발자 소개
- Tech Stack: JAVA, Spring Boot, HTML, JavaScript, React, Next.js, MySQL 등
- Projects: 이커머스 플랫폼, 실시간 알림 시스템, 데이터 분석 대시보드 (카드 hover 애니메이션)
- Contact: 이메일(sungwoo9026@naver.com), GitHub/LinkedIn 아이콘
- Footer

**적용된 기능:**
- 카드 hover 시 shake + scale + glow 애니메이션
- Intersection Observer 기반 스크롤 fade-in 애니메이션
- 부드러운 스크롤(scroll-behavior: smooth)

---

### Git 초기화 및 설정
- Git 저장소 초기화 요청
- .gitignore 파일 생성 요청 (OS, 에디터, 로그, node_modules, 환경변수, 빌드 결과물 제외)
- 요청 내역 파일(PROMPT_HISTORY.md) 생성 요청
- "Initial commit : Add profile website" 메시지로 최초 커밋 요청

---

### GitHub 원격 저장소 연결 및 푸시
- PROMPT_HISTORY.md 업데이트 후 커밋 요청
- 원격 저장소(origin) 추가 요청: https://github.com/sungwoo89/my-profile-site.git
- main 브랜치로 푸시 요청
