# pliis-workout

세 사람이 한 달 운동 일정을 함께 보는 공유 달력.

- `index.html`: 사이트 전체 (GitHub Pages로 배포)
- `firestore.rules`: Firebase Firestore 보안 규칙 (Firebase 콘솔 → Firestore → 규칙에 붙여넣기)

일정은 Firebase Firestore에 저장되고, 링크 끝 `#코드`(입장 코드)를 아는 사람만 같은 달력을 볼 수 있다.
