# DoneFlow Firebase Calendar To-Do

Firebase Google 로그인 + Cloud Firestore 기반 달력형 할일 관리 웹앱입니다.

## 실행

압축을 풀고 `index.html`을 브라우저에서 여세요.

인터넷 연결은 필요합니다. Firebase SDK를 CDN에서 불러오고, 데이터는 Firestore에 저장됩니다.

> Google 로그인은 브라우저/Firebase 보안 정책상 `file://` 환경에서 막힐 수 있습니다. 이 경우 Firebase Hosting, GitHub Pages, Vercel 같은 HTTPS 배포 환경에서 실행하세요.

## Firebase Console 설정

1. Authentication > Sign-in method에서 Google을 활성화합니다.
2. Authentication > Settings > Authorized domains에 실행 도메인을 추가합니다.
3. Firestore Database를 생성합니다.
4. `firebase/firestore.rules` 내용을 Firestore Rules에 적용합니다.

## 구현 기능

- Google 계정 전용 로그인 / 로그아웃
- 이메일/비밀번호 로그인 UI 제거
- 로그인 사용자별 Firestore 데이터 분리
- 월간 달력 UI
- 날짜 칸에서 바로 할일 추가
- 날짜별 할일 목록
- 할일 추가, 수정, 완료 체크, 삭제
- 기본 카테고리 포함 카테고리 추가, 삭제, 색상 구분
- 검색, 상태 필터, 카테고리 필터, 정렬
- 주간/월간 완료율 통계 차트
- 마감 임박 목록
- 브라우저 알림
- JSON 백업/복원
- 라이트/다크 모드

## 카테고리 삭제 동작

- 기본 카테고리도 삭제할 수 있습니다.
- 삭제한 카테고리를 사용하는 할일이 있으면 남은 첫 번째 카테고리로 자동 이동합니다.
- 남은 카테고리가 없고 해당 카테고리에 할일이 있으면 `미분류` 카테고리를 자동 생성한 뒤 할일을 이동합니다.
- 카테고리가 하나도 없으면 새 할일을 추가하기 전에 카테고리를 먼저 추가해야 합니다.

## Firestore 구조

```text
users/{uid}
users/{uid}/categories/{categoryId}
users/{uid}/tasks/{taskId}
```

## 제외한 기능

- 이메일 알림 발송 기능
- 이메일/비밀번호 로그인
- 데모 계정
- 샘플 할일 데이터
- PWA service worker
- 서버 실행 스크립트
