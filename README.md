# 🧠 Algo-PS-Agent (코딩테스트 & SQL 오차 분석 · 복습 자동화)

굿노트(iPad) 손필기 설계와 실제 구현 코드(C++, Java, Python, C, SQL) 사이의 **문법·쿼리·예외 처리 괴리**를 AI로 분석하고, **3일 망각곡선 기반 백지 재풀이**를 강제하는 학습 파이프라인입니다.

---

## 📊 학습 현황 & AI 취약점 진단

- **총 해결 문제:** `21문제` (`C++` 9 · `SQL` 7 · `Python` 5)
- **유형별 분포:** `Implementation` 9 · `SELECT` 7 · `Brute_Force` 3 · `String` 2
- **현재 취약 영역 TOP 2:** **C++-Implementation** (14pt), **SQL-SELECT** (14pt)
- **마지막 동기화:** `2026-12-22`

### ⏰ 3일 주기 백지 재풀이 알리미
- 🎉 현재 밀린 복습 대기가 없습니다.

---

## 📝 문제 풀이 아카이브

| 언어 | 유형 | 난이도 | 문제 | 상세 리뷰 | 핵심 한 줄 요약 (Comment) | 푼 날짜 | 복습 상태 |
| :---: | :--- | :---: | :--- | :---: | :--- | :---: | :---: |
| SQL | SELECT | Lv.1 | [어린동물찾기](https://school.programmers.co.kr/learn/courses/30/lessons/59037) | [리뷰](./sql/SELECT/어린동물찾기_59037_sql.md) | Aged 제외 조건 조회 및 정렬 | 2026-12-18 | 🟢 완료 |
| C++ | Brute_Force | Lv.1 | [두개뽑아서더하기](https://school.programmers.co.kr/learn/courses/30/lessons/68644) | [리뷰](./solutions/Brute_Force/두개뽑아서더하기_68644_cpp.md) | set으로 두 수의 합 중복 제거 | 2026-12-17 | 🟢 완료 |
| SQL | SELECT | Lv.1 | [이름이있는동물의아이디](https://school.programmers.co.kr/learn/courses/30/lessons/59407) | [리뷰](./sql/SELECT/이름이있는동물의아이디_59407_sql.md) | IS NOT NULL 조건 필터링 | 2026-12-14 | 🟢 완료 |
| C++ | Implementation | Lv.1 | [내적](https://school.programmers.co.kr/learn/courses/30/lessons/70128) | [리뷰](./solutions/Implementation/내적_70128_cpp.md) | 두 배열 원소 곱 누적합 계산 | 2026-12-11 | 🟢 완료 |
| SQL | SELECT | Lv.1 | [상위n개레코드](https://school.programmers.co.kr/learn/courses/30/lessons/59405) | [리뷰](./sql/SELECT/상위n개레코드_59405_sql.md) | 보호 시작일 정렬 후 LIMIT 1 | 2026-12-11 | 🟢 완료 |
| C++ | Implementation | Lv.1 | [로또의최고순위와최저순위](https://school.programmers.co.kr/learn/courses/30/lessons/77484) | [리뷰](./solutions/Implementation/로또의최고순위와최저순위_77484_cpp.md) | 0 개수와 일치 수 기반 순위 계산 | 2026-12-11 | 🟢 완료 |
| C++ | Implementation | Lv.1 | [이웃한칸](https://school.programmers.co.kr/learn/courses/30/lessons/250125) | [리뷰](./solutions/Implementation/이웃한칸_250125_cpp.md) | 4방향 델타 탐색 인접 칸 비교 | 2026-12-10 | 🟢 완료 |
| SQL | SELECT | Lv.1 | [과일로만든아이스크림고르기](https://school.programmers.co.kr/learn/courses/30/lessons/133025) | [리뷰](./sql/SELECT/과일로만든아이스크림고르기_133025_sql.md) | JOIN 후 조건 필터링 및 정렬 | 2026-12-09 | 🟢 완료 |
| SQL | SELECT | Lv.1 | [조건에부합하는중고거래댓글조회하기](https://school.programmers.co.kr/learn/courses/30/lessons/164673) | [리뷰](./sql/SELECT/조건에부합하는중고거래댓글조회하기_164673_sql.md) | JOIN 및 날짜 포맷 조건 조회 | 2026-12-08 | 🟢 완료 |
| C++ | Implementation | Lv.1 | [추억점수](https://school.programmers.co.kr/learn/courses/30/lessons/176963) | [리뷰](./solutions/Implementation/추억점수_176963_cpp.md) | 해시맵 점수 매핑 및 사진별 합산 | 2026-12-07 | 🟢 완료 |
| C++ | Implementation | Lv.1 | [가장많이받은선물](https://school.programmers.co.kr/learn/courses/30/lessons/258712) | [리뷰](./solutions/Implementation/가장많이받은선물_258712_cpp.md) | 2차원 배열 선물 지수 시뮬레이션 | 2026-12-06 | 🟢 완료 |
| SQL | SELECT | Lv.1 | [특정형질을가지는대장균찾기](https://school.programmers.co.kr/learn/courses/30/lessons/301646) | [리뷰](./sql/SELECT/특정형질을가지는대장균찾기_301646_sql.md) | 비트 연산(&)으로 형질 필터링 | 2026-12-04 | 🟢 완료 |
| C++ | Implementation | Lv.1 | [달리기경주](https://school.programmers.co.kr/learn/courses/30/lessons/178871) | [리뷰](./solutions/Implementation/달리기경주_178871_cpp.md) | 해시맵 등수 매핑 및 스왑 구현 | 2026-12-02 | 🟢 완료 |
| SQL | SELECT | Lv.1 | [Python개발자찾기](https://school.programmers.co.kr/learn/courses/30/lessons/276013) | [리뷰](./sql/SELECT/Python개발자찾기_276013_sql.md) | IN 연산자로 다중 컬럼 조건 조회 | 2026-12-01 | 🟢 완료 |
| C++ | Implementation | Lv.0 | [저축](https://school.programmers.co.kr/learn/courses/30/lessons/250130) | [리뷰](./solutions/Implementation/저축_250130_cpp.md) | 구간별 while문 누적합 구현 | 2026-11-30 | 🟢 완료 |
| Python | Brute_Force | Lv.1 | [공원](https://school.programmers.co.kr/learn/courses/30/lessons/340198) | [리뷰](./solutions/Brute_Force/공원_340198_python.md) | 내림차순 정렬 후 정사각형 탐색 | 2026-11-29 | 🟢 완료 |
| Python | Implementation | Lv.1 | [유연근무제](https://school.programmers.co.kr/learn/courses/30/lessons/388351) | [리뷰](./solutions/Implementation/유연근무제_388351_python.md) | 분 단위 변환 및 주말 제외 탐색 | 2026-11-28 | 🟢 완료 |
| Python | Implementation | Lv.1 | [택배상자꺼내기](https://school.programmers.co.kr/learn/courses/30/lessons/389478) | [리뷰](./solutions/Implementation/택배상자꺼내기_389478_python.md) | 지그재그 열 좌표 계산 카운트 | 2026-11-27 | 🟢 완료 |
| Python | String | Lv.1 | [중요한단어를스포방지](https://school.programmers.co.kr/learn/courses/30/lessons/468370) | [리뷰](./solutions/String/중요한단어를스포방지_468370_python.md) | 구간 인덱스 매핑 및 공개순 판별 | 2026-11-26 | 🟢 완료 |
| Python | Brute_Force | Lv.1 | [노란불신호등](https://school.programmers.co.kr/learn/courses/30/lessons/468371) | [리뷰](./solutions/Brute_Force/노란불신호등_468371_python.md) | 주기 최소공배수 범위 완전탐색 | 2026-11-25 | 🟢 완료 |
| C++ | String | Lv.1 | [신규아이디추천](https://school.programmers.co.kr/learn/courses/30/lessons/72410) | [리뷰](./solutions/String/신규아이디추천_72410_cpp.md) | 정규표현식 활용 7단계 문자열 처리 | 2026-11-24 | 🟢 완료 |

---

## ⚙️ 시스템 아키텍처 (Why & How)

1. **문제 해결 배경:** 코테 입문 단계에서 손코딩 반복의 비효율을 줄이고, 설계 단계에서 놓친 언어별 문법·쿼리 예외 실수를 데이터로 누적하기 위해 구축했습니다.
2. **파이프라인 흐름:** `GoodNotes 설계(PDF)` + `통과 코드` → `Gemini Custom Skill (Structured JSON)` → `Markdown 리뷰 & stats.json 생성` → `GitHub Actions 대시보드 자동 갱신`
3. **학습 검증 루프:** 강의를 참고한 문제는 자동으로 `🔴 복습 대기(D+3)` 상태로 분류되며, 3일 뒤 백지 상태에서 재풀이 통과 후 `--review-done` 플래그로 검증을 마쳐야 `🟢 완료`로 전환됩니다.
