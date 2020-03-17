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

## 수학 객체
### 수학 객체의 메서드 및 상수
 - Math.abs(숫자) : 숫자의 절대값을 반환합니다
 - Math.max(숫자 1, 숫자 2, 숫자 3, 숫자 4) : 숫자 중 가장 큰 값을 반환합니다
 - Math.min(숫자 1, 숫자 2, 숫자 3, 숫자 4) : 숫자 중 가장 작은 값을 반환합니다
 - Math.pow(숫자 제곱값) : 숫자의 거듭제곱값을 반환합니다
 - Math.random() : 0 ~ 1 사이의 난수를 반환합니다
 - Math.round(숫자) : 소수점 첫째 자리에서 반올림하여 정수를 반환합니다
 - Math.ceil(숫자) : 소수점 첫째 자리에서 무조건 올림하여 정수를 반환합니다
 - Math.floor(숫자) : 숫자의 제곱근값을 반환합니다
 - Math.sqrt(숫자) : 숫자의 제곱근값을 반환합니다
 - Math.PI : 원주율 상수를 반환합니다

