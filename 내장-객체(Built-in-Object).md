# 내장객체(Built-in-Object)
## 날짜 관련 메서드
 
### 날짜 정보를 가져올 때(GET)
 - getFullYear() : 연도 정보를 가져옴
 - getMonth() : 월 정보를 가져옴(현재 월 - 1)
 - getDate() : 일 정보를 가져옴
 - getDay() : 요일 정보를 가져옴(일:0 ~ 토:6)
 - getHours() : 시 정보를 가져옴
 - getMinutes() : 분 정보를 가져옴
 - getSeconds() : 초 정보를 가져옴
 - getMilliseconds() : 밀리초 정보를 가져옴(1/1.000초 단위)
 - getTime() : 1970년 1월 1일부터 경과된 시간을 밀리초로 표기함
 - toGMTString() : GMT 표준 표기 방식으로 문자형 데이터로 반환함

### 날짜 정보를 수정할 때(SET)
 - setFullYear() : 연도 정보만 수정함
 - setMonth() : 월 정보만 수정함(월 - 1)
 - setDate() : 일 정보만 수정함
 - '요일'은 날짜를 바꾸면 자동으로 바뀌므로 setDay()는 없음
 - setHours() : 시 정보만 수정함
 - setMinutes() : 분 정보만 수정함
 - setSeconds() : 초 정보만 수정함
 - setMilliseconds() : 초 정보만 수정함
 - setTime() : 1970년 1월 1일부터 경과된 시간을 밀리초로 수정함
 - toLocaleString : 운영 시스템 표기 방식으로 문자형 데이터로 변환함