# MY ROSTER Web 0.14
PRODUCED BY SLIM · Less Input. More Convenience.

v0.13 기반. 스케줄 및 비행지원 백업 후 기존 GitHub Pages 저장소에 전체 파일을 덮어쓰세요. 기존 저장 키 유지, 서비스워커 캐시 014.

- 근무 기준 버튼 간격 8px, 터치 높이 44px 유지.
- 탑승 폼 날짜 및 RAMP 입력 폭 제한, iOS 날짜 컨트롤 스타일 조정.
- OUTBOUND LO: FUEL UNIT / ORDER / REF 숨김, 기종 선택 유지, 기존 값 보존.
- 메인 캘린더 선택 날짜 재터치 시 비행지원, 빠른 입력 중 제외.
- 동료 캘린더 선택 날짜 재터치 시 근무자 현황. 일반 코드별, 탑승 목적지별, 교육, 휴무/연차/비번 통합, 미등록 별도. 원본 변경 없음.
- v0.13의 FUEL 제한(사용자 정의 자동 배분 및 탑승 단위 설정 미구현)은 그대로 유지.

검증: 모든 JS 문법 검사, 근무자 분류 Node 테스트, 독립 Chromium 375px 화면에서 날짜 재터치, LO 숨김/복원, 빠른 입력 팝업 차단 및 탑승 입력 폭 확인. 실제 iOS/Android, GitHub Pages 배포, 서비스워커 갱신 및 백업 복원은 미검증.
