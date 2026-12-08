# 세계 여행 일정 설계기 (Gemini · Google 검색 · 다구간)

여행지를 콤마(,)로 구분해 입력하면 Gemini가 Google 검색으로 최신 환율·항공·숙박·입장료를 확인해
날짜별 추천 일정표와 예상 비용을 작성하는 웹앱입니다.

- 바로 사용: https://mcjyb1-droid.github.io/world-trip-planner/
- 여러 나라·지역 입력, 나라별 통화 환율 자동 검색
- 왕복 / 다구간(입국·출국 공항 다름) 항공 일정
- 추가 요청(쇼핑, 리조트, 올인클루시브, 온천호텔, 료칸, 전통시장, 크리스마스 마켓 등) 반영
- 엑셀(.xlsx)·인쇄·JSON 저장

## 사용 방법
1. https://aistudio.google.com/apikey 에서 Gemini API 키 발급
2. 화면 왼쪽 위 [Gemini API 설정]에 키 입력 (키는 사용자 브라우저에만 저장)
3. 여행지·날짜·인원 입력 후 [검색해서 일정표 작성]

자세한 내용은 `사용설명서.txt`를 참고하세요.

Code & Design by mcjyb1@gmail.com
