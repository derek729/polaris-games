# 와치독postgres감시 기획서 v1 (BACKLOG #88)

- 작성: 2026-12-06 기획팀 (자체 승인 — POLICY §1 기획 규모 S, 감시 확장)
- 근거: #86에서 postgres를 호스트 네트워크 모드로 전환하며 price-mall의
  단일 장애점이 되었으나, 감시는 그를 따라오지 않았다. 실측: mall-postgres
  Docker 재시작 정책 `no`(크래시 시 자동복구 없음)·와치독 ⑤는 dev 서버
  (3199) 죽음만 감시 — **DB 사망은 어디에도 걸리지 않는다.** dev 재시작으로는
  DB가 살아나지 않으므로 ⑤의 재기동 위임으로도 커버되지 않는 갭.
- 참고: docker-autoheal(willfarrell/docker-autoheal ★2037, 신규 수집 →
  01-research/references/도커감시). 배운 점: 자가치유의 표준 패턴은
  HEALTHCHECK 라벨 감시를 별도 상시 데몬으로 수행하는 것 — 의도는 같되
  docker.sock passthrough 컨테이너 하나를 더 띄우는 수단은 우리 단일
  watchdog.sh 아키텍처보다 무겁다. 같은 자가치유를 기존 루프에 내장한다.
  또한 autoheal 생태계의 "restart-loop protection"(연속 재시작 스래싱 방지)
  아이디어를 쿨다운 가드로 이식한다.

## 1. 목표

watchdog.sh에 ⑥ postgres 감시를 추가해 mall-postgres 크래시를 5분 내 감지·
자동 재기동한다. #86 우회 상태에서 스토어프론트의 유일한 DB 단일 장애점을
와치독 권 내로 들인다.

## 2. 명세

### 2-1. 감시 ⑥ (07-ops/watchdog.sh)
- 프로브: `pg_isready -h 127.0.0.1 -p 5432 -t 5`(호스트 모드 5432 직접) —
  실패 시 DETECT.
- 재기동: `docker start mall-postgres`(정책 no라 수동 start 필요) →
  5초 간격 최대 6회 pg_isready 재확인.
- 스래싱 방지: 재시작 시도(성공·실패 무관)마다 타임스탬프 기록 —
  10분 내 재시작 이력이 있으면 재시작 보류 + ALERT(수동 점검 유도).
  docker-autoheal 생태계 restart-loop protection 이식.
- 경보 가시성(#82 관례): RECOVER/ALERT마다 log_event 피드 1줄 — DETECT는
  ①~⑤ 기존 관례에 맞춰 와치독 로그 전용(감지 결과인 RECOVER·ALERT는 항상
  피드 도달).
- 헤더 주석 정비: "3종" 잔존 서술을 6종 실제 목록으로 정정(#87 리뷰 계열 —
  도구의 자기서술과 동작 정합).

### 2-2. 감시 대상 아님 (기록)
- 호스트 redis 6379: systemd(redis-server.service) 감독 — 별도 와치독 불요.
- mall-redis(6383 브릿지): #85 블랙홀로 미사용(.env는 호스트 6379).

## 3. 수용기준
1. `docker stop mall-postgres` 후 watchdog 1회 실행 → 자동 재기동·
   pg_isready 통과·/api/health db:up 복귀 (E2E 실측).
2. 정상 상태에서 watchdog 실행 → 무동작 (오탐 0).
3. bash -n 통과·기존 ①~⑤ 무변경.

## 4. QA 계획
- 수용기준 1·2 실측 후 기록. 릴리스: 제품 기획서 push(HQ 스크립트는 Drive
  미러) — 코드·태그 불요.
