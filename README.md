# 안녕, 바이브코딩! 👋

바이브코딩 입문자를 위한 간단한 HTML 인사 페이지입니다.

## 📖 프로젝트 소개

HTML, CSS, JavaScript의 기초를 배우는 학습자를 위한 인터랙티브 웹페이지입니다.  
단일 HTML 파일로 구성되어 있어 초보자도 쉽게 이해하고 수정할 수 있습니다.

## ✨ 주요 기능

### 1. 실시간 시계 ⏰
- 현재 시간을 초 단위로 실시간 업데이트
- `setInterval`을 활용한 JavaScript 타이머 구현

### 2. 개인화된 인사말 👤
- 이름(닉네임) 입력 기능
- 입력한 이름으로 맞춤형 인사말 표시
- Enter 키로도 제출 가능

### 3. 오늘의 목표 🎯 **(NEW!)**
- 하루의 학습 목표를 입력할 수 있는 입력 칸
- **로컬스토리지 자동 저장**: 입력 후 0.5초 뒤 자동 저장
- **영구 저장**: 페이지를 닫았다가 다시 열어도 목표가 유지됨
- **디바운스 처리**: 입력 중 과도한 저장 방지로 성능 최적화
- 입력 칸 포커스 해제 시에도 자동 저장

### 4. 다크모드 / 라이트모드 🌙
- 원클릭 테마 전환 기능
- 시스템 선호도 자동 감지 (`prefers-color-scheme`)
- 로컬스토리지에 테마 저장 (다음 방문 시 유지)
- CSS 변수를 활용한 효율적인 스타일 관리

### 5. 반응형 디자인 📱
- 모바일, 태블릿, 데스크톱 모든 화면 크기에 대응
- `clamp()`, `grid`, `flexbox` 활용

## 🛠 기술 스택

- **HTML5**: 시맨틱 마크업, 접근성 (ARIA 속성)
- **CSS3**: CSS 변수, Grid, Flexbox, 그라데이션, 트랜지션
- **JavaScript (Vanilla)**: DOM 조작, 이벤트 처리, 로컬스토리지 API

## 🚀 실행 방법

### 1. 파일 열기
```bash
# 브라우저에서 직접 열기
open index.html

# 또는 파일 탐색기에서 index.html을 더블클릭
```

### 2. 라이브 서버 사용 (권장)
```bash
# VS Code Live Server 확장 사용
# 또는 Python 내장 서버
python -m http.server 8000
# 브라우저에서 http://localhost:8000 접속
```

## 📂 파일 구조

```
vibe-1105-grm-vbc-01-hello/
├── index.html          # 메인 페이지 (HTML + CSS + JavaScript 포함)
└── README.md          # 프로젝트 설명서
```

## 🎓 학습 포인트

### HTML
- 시맨틱 태그 사용 (`<header>`, `<section>`, `<footer>`)
- 폼 요소와 접근성 (`<label>`, `for` 속성)
- ARIA 속성으로 스크린 리더 지원

### CSS
- CSS 변수(Custom Properties)로 테마 관리
- 반응형 레이아웃 (Grid, Flexbox)
- `clamp()`로 유동적인 폰트 크기
- 다크모드 구현 (클래스 기반)

### JavaScript
- DOM 선택 및 조작 (`getElementById`, `querySelector`)
- 이벤트 리스너 (`click`, `input`, `blur`, `keydown`)
- 로컬스토리지 API (`localStorage.getItem/setItem`)
- 타이머 함수 (`setInterval`, `setTimeout`)
- 디바운스 패턴 구현

## 🔧 커스터마이징

### 색상 변경
CSS `:root` 섹션에서 변수 수정:
```css
:root {
  --bg: #f7fafc;        /* 배경색 */
  --fg: #1a202c;        /* 텍스트 색 */
  --accent: #2563eb;    /* 강조 색 */
}
```

### 새로운 기능 추가
JavaScript 섹션에 원하는 기능을 추가하세요:
```javascript
// 예: 버튼 클릭 카운터
let clickCount = 0;
button.addEventListener('click', () => {
  clickCount++;
  console.log(`클릭 횟수: ${clickCount}`);
});
```

## 💡 개선 아이디어

- [ ] 목표 완료 체크박스 추가
- [ ] 여러 개의 목표 리스트 관리
- [ ] 달성률 진행바 표시
- [ ] 동기부여 명언 API 연동
- [ ] 타이머/뽀모도로 기능 추가

## 📝 최근 업데이트

### 2025-11-05
- ✨ **오늘의 목표** 입력 기능 추가
- 💾 로컬스토리지 자동 저장/불러오기 구현
- 🎨 디바운스 패턴으로 성능 최적화

## 📄 라이선스

© 2025 Vibe Coding · 구름 과정 데모

---

**Happy Coding! 즐거운 코딩 되세요! 🚀**

