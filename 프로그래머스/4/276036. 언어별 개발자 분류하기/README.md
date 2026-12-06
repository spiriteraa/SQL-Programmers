# [level 4] 언어별 개발자 분류하기 - 276036 

[문제 링크](https://school.programmers.co.kr/learn/courses/30/lessons/276036) 

### 구분

코딩테스트 연습 > GROUP BY

### 채점결과

합계: 100.0 / 100.0

### 제출 일자

2026년 12월 06일 20:54:57

> 출처: 프로그래머스 코딩 테스트 연습, https://school.programmers.co.kr/learn/challenges
>
> ### 메모
> 1. SELECT에 사용하고 싶은 다른 테이블의 컬럼을 CROSS JOIN으로 불러올수 있다
> 2. GRADE는 SELECT에서 선언할 컬럼이므로 WHERE절에서 쓸 수 없다(실행 순서: F - W - G - H - S - O)
> 3. 실행이 실패했던 이유는 F테이블의 CODE 때문: 프론트엔드 코드가 두 개여서 비트연산시에 행이 두 개로 나뉨 -> 만약 프론트엔드1만 있고 프론트엔드2가 없고 파이썬이 있다면 GRADE가 A인 행과 NULL인 행 두개로 쪼개지는거
> 4. 그 부분에 대해 NULL은 필터링으로 거르면 되겠네 했었는데 문제는 그게 아니었다
> 5. 만약 NULL인 사람이 C#도 있었으면 그 사람은 A가 아니니까 -> B 판단 후 B로 GRADE가 매겨짐 -> 걸러지지 않는 A, B인 행 두개가 생겨버리는거
> 6. 그래서 F테이블에 SUM(CODE)로 합쳐주면 해결되는 문제
