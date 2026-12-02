# 🧠 Algo-PS-Agent (코딩테스트 & SQL 오차 분석 · 복습 자동화)

굿노트(iPad) 손필기 설계와 실제 구현 코드(C++, Java, Python, C, SQL) 사이의 **문법·쿼리·예외 처리 괴리**를 AI로 분석하고, **3일 망각곡선 기반 백지 재풀이**를 강제하는 학습 파이프라인입니다.

---

## 📊 학습 현황 & AI 취약점 진단

- **총 해결 문제:** `9문제` (`Python` 5 · `C++` 3 · `SQL` 1)
- **유형별 분포:** `Implementation` 4 · `String` 2 · `Brute_Force` 2 · `SELECT` 1
- **현재 취약 영역 TOP 2:** **Python-Implementation** (8pt), **Python-Brute_Force** (6pt)
- **마지막 동기화:** `2026-12-02`

### ⏰ 3일 주기 백지 재풀이 알리미
- 🚨 **오늘 복습!** | [신규아이디추천](https://school.programmers.co.kr/learn/courses/30/lessons/72410) (`C++` / `String`) — 통과 후 `python run.py 72410 --review-done`
- 🚨 **오늘 복습!** | [중요한단어를스포방지](https://school.programmers.co.kr/learn/courses/30/lessons/468370) (`Python` / `String`) — 통과 후 `python run.py 468370 --review-done`
- 🚨 **오늘 복습!** | [택배상자꺼내기](https://school.programmers.co.kr/learn/courses/30/lessons/389478) (`Python` / `Implementation`) — 통과 후 `python run.py 389478 --review-done`
- 🚨 **오늘 복습!** | [유연근무제](https://school.programmers.co.kr/learn/courses/30/lessons/388351) (`Python` / `Implementation`) — 통과 후 `python run.py 388351 --review-done`
- 🚨 **오늘 복습!** | [공원](https://school.programmers.co.kr/learn/courses/30/lessons/340198) (`Python` / `Brute_Force`) — 통과 후 `python run.py 340198 --review-done`
- 📅 2026-12-04 예정 | [Python개발자찾기](https://school.programmers.co.kr/learn/courses/30/lessons/276013) (`SQL` / `SELECT`) — 통과 후 `python run.py 276013 --review-done`
- 📅 2026-12-05 예정 | [달리기경주](https://school.programmers.co.kr/learn/courses/30/lessons/178871) (`C++` / `Implementation`) — 통과 후 `python run.py 178871 --review-done`

---

## 📝 문제 풀이 아카이브

| 언어 | 유형 | 난이도 | 문제 | 상세 리뷰 | 핵심 한 줄 요약 (Comment) | 푼 날짜 | 복습 상태 |
| :---: | :--- | :---: | :--- | :---: | :--- | :---: | :---: |
| C++ | Implementation | Lv.1 | [달리기경주](https://school.programmers.co.kr/learn/courses/30/lessons/178871) | [리뷰](./solutions/Implementation/달리기경주_178871_cpp.md) | 해시맵 등수 매핑 및 스왑 구현 | 2026-12-02 | 🔴 대기 (12-05) |
| SQL | SELECT | Lv.1 | [Python개발자찾기](https://school.programmers.co.kr/learn/courses/30/lessons/276013) | [리뷰](./sql/SELECT/Python개발자찾기_276013_sql.md) | IN 연산자로 다중 컬럼 조건 조회 | 2026-12-01 | 🔴 대기 (12-04) |
| C++ | Implementation | Lv.0 | [저축](https://school.programmers.co.kr/learn/courses/30/lessons/250130) | [리뷰](./solutions/Implementation/저축_250130_cpp.md) | 구간별 while문 누적합 구현 | 2026-11-30 | ⚪ 자력 |
| Python | Brute_Force | Lv.1 | [공원](https://school.programmers.co.kr/learn/courses/30/lessons/340198) | [리뷰](./solutions/Brute_Force/공원_340198_python.md) | 내림차순 정렬 후 정사각형 탐색 | 2026-11-29 | 🔴 대기 (12-02) |
| Python | Implementation | Lv.1 | [유연근무제](https://school.programmers.co.kr/learn/courses/30/lessons/388351) | [리뷰](./solutions/Implementation/유연근무제_388351_python.md) | 분 단위 변환 및 주말 제외 탐색 | 2026-11-28 | 🔴 대기 (12-01) |
| Python | Implementation | Lv.1 | [택배상자꺼내기](https://school.programmers.co.kr/learn/courses/30/lessons/389478) | [리뷰](./solutions/Implementation/택배상자꺼내기_389478_python.md) | 지그재그 열 좌표 계산 카운트 | 2026-11-27 | 🔴 대기 (11-30) |
| Python | String | Lv.1 | [중요한단어를스포방지](https://school.programmers.co.kr/learn/courses/30/lessons/468370) | [리뷰](./solutions/String/중요한단어를스포방지_468370_python.md) | 구간 인덱스 매핑 및 공개순 판별 | 2026-11-26 | 🔴 대기 (11-29) |
| Python | Brute_Force | Lv.1 | [노란불신호등](https://school.programmers.co.kr/learn/courses/30/lessons/468371) | [리뷰](./solutions/Brute_Force/노란불신호등_468371_python.md) | 주기 최소공배수 범위 완전탐색 | 2026-11-25 | ⚪ 자력 |
| C++ | String | Lv.1 | [신규아이디추천](https://school.programmers.co.kr/learn/courses/30/lessons/72410) | [리뷰](./solutions/String/신규아이디추천_72410_cpp.md) | 정규표현식 활용 7단계 문자열 처리 | 2026-11-24 | 🔴 대기 (11-27) |

---

## ⚙️ 시스템 아키텍처 (Why & How)

1. **문제 해결 배경:** 코테 입문 단계에서 손코딩 반복의 비효율을 줄이고, 설계 단계에서 놓친 언어별 문법·쿼리 예외 실수를 데이터로 누적하기 위해 구축했습니다.
2. **파이프라인 흐름:** `GoodNotes 설계(PDF)` + `통과 코드` → `Gemini Custom Skill (Structured JSON)` → `Markdown 리뷰 & stats.json 생성` → `GitHub Actions 대시보드 자동 갱신`
3. **학습 검증 루프:** 강의를 참고한 문제는 자동으로 `🔴 복습 대기(D+3)` 상태로 분류되며, 3일 뒤 백지 상태에서 재풀이 통과 후 `--review-done` 플래그로 검증을 마쳐야 `🟢 완료`로 전환됩니다.
