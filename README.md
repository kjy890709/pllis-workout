# Pllis Workout Calendar

세 사람이 한 달 운동 일정을 함께 보는 공유 달력.

- `index.html`: 사이트 전체 (GitHub Pages로 배포)
- `firestore.rules`: Firebase Firestore 보안 규칙 (Firebase 콘솔 → Firestore → 규칙에 붙여넣기)

구글 로그인으로 들어오며, `firestore.rules`에 적은 세 사람의 이메일만 일정을 보고 쓸 수 있다. 각자 이름과 색을 프로필에서 정한다.
