# [SQL] Python개발자찾기 (Lv.1)

- **문제 링크:** [276013번 바로가기](https://school.programmers.co.kr/learn/courses/30/lessons/276013)
- **언어 / 유형:** SQL / SELECT
- **푼 날짜:** 2026-12-01
- **복습 상태:** 🔴 복습 대기 (2026-12-04 예정)
- **핵심 요약:** IN 연산자로 다중 컬럼 조건 조회

## 1. 굿노트 설계 요약
- DEVELOPER_INFOS 테이블에서 SKILL_1, SKILL_2, SKILL_3 중 하나라도 'Python'인 행을 필터링함.
- 문제 요구 순서에 맞춰 ID, EMAIL, FIRST_NAME, LAST_NAME 컬럼을 조회하고 ID 기준 오름차순(ASC)으로 정렬함.

## 2. 필기 vs 실제 코드 오차 분석 (Gap Analysis)
- 굿노트 손필기 생략 (코드 직구현 풀이)
- 테이블 정의 순서(FIRST_NAME, LAST_NAME, EMAIL)와 출력 요구 순서(ID, EMAIL, FIRST_NAME, LAST_NAME)가 다르므로 SELECT 절 컬럼 배치를 주의해야 함.

## 3. SQL 실전 개선 팁
- 여러 컬럼에서 동일 값을 찾을 때는 SKILL_1 = 'Python' OR SKILL_2 = 'Python' ... 대신 'Python' IN (SKILL_1, SKILL_2, SKILL_3)으로 작성하면 가독성이 높고 실수를 줄일 수 있음.
- SKILL_2나 SKILL_3에 NULL이 포함되어 있어도 IN 조건은 일치하는 값이 하나라도 있으면 TRUE를 반환하므로 별도 IS NOT NULL 처리가 필요 없음.

## 4. 최종 통과 코드 (SQL)
```sql
SELECT ID, EMAIL, FIRST_NAME, LAST_NAME
FROM DEVELOPER_INFOS
WHERE 'Python' IN (SKILL_1, SKILL_2, SKILL_3)
ORDER BY ID ASC;
```
