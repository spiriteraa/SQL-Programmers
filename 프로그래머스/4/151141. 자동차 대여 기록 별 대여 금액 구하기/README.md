# [level 4] 자동차 대여 기록 별 대여 금액 구하기 - 151141 

[문제 링크](https://school.programmers.co.kr/learn/courses/30/lessons/151141) 

### 구분

코딩테스트 연습 > String, Date

### 채점결과

합계: 100.0 / 100.0

### 제출 일자

2026년 12월 07일 18:14:58

> 출처: 프로그래머스 코딩 테스트 연습, https://school.programmers.co.kr/learn/challenges
>
> ### 메모
> 1. WITH절에서 7일 이상인 것들만 분류했으니까 DISCOUNT PLAN과 그냥 JOIN치면 7일 미만인 데이터들은 사라져버림
> 2. 그래서 LEFT JOIN & IFNULL 이용해야된다
