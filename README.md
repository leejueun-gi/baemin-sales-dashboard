# 제너럴아이디어 배민스토어 실시간 매출 대시보드

`index.html` 하나로 동작하는 정적 웹페이지입니다. 외부 스크립트·폰트·이미지 없이 단독으로 열립니다.

- 집계: 매일 11:00 / 13:00 / 15:30 / 18:00 / 22:00
- 표시: 운영 5개 지점 매출·주문수, 10~22시 2시간 구간별 매출, 월별 추이, 시간대별 주문 내역, 업데이트 기록
- 고객 개인정보(이름·주소·전화번호·이메일)는 포함하지 않습니다.
- 검색엔진 색인 방지: `<meta name="robots" content="noindex,nofollow">`

수치는 `index.html` 안의 `DEFAULT_LATEST` · `DEFAULT_DAILY` · `DEFAULT_SLOTS` · `DEFAULT_ORDERS` · `DEFAULT_HISTORY` 상수를 갱신해 반영합니다.
