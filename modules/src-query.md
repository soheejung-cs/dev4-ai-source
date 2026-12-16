# src/query

> 기준: upstream/develop 95b79e7ed (2026-08-27)

## 1. 소스 목적 및 사용처 (함수별)

서버 측. 역직렬화된 XASL 플랜 실행. 핵심: `query_executor.c`(~27K, XASL 트리 워커),
`scan_manager.c`(힙·인덱스·리스트·셋·메서드 스캔), `fetch.c`(REGU_VARIABLE 평가),
`string_opfunc.c`(~28K)·`arithmetic.c`·`query_opfunc.c`(함수·집계 구현),
`xasl_to_stream.c`(클라: 직렬화)/`stream_to_xasl.c`(서버: 역직렬화), `list_file.c`(중간 결과 임시 파일),
`xasl_cache.c`(XASL 캐시), `vacuum.c`(MVCC GC). `parallel/` 하위에 병렬 실행(px 스캔·해시조인·쿼리실행·정렬,
코어는 `px_parallel.hpp`·`px_worker_manager.hpp`).

| 함수 | 파일 | 목적 | 주요 사용처(호출자) |
|---|---|---|---|
| `qexec_execute_query` | query_executor.c:17097 | 쿼리 실행 최상위 진입점 — XASL 트리 + 호스트변수 → 결과 리스트 파일 | query_manager.c:1232 |
| `qexec_execute_mainblock` | query_executor.c:15664 | XASL 트리 워커 — PROC 타입별(BUILDLIST/BUILDVALUE/UNION/SCAN…) 디스패치 | qexec_execute_query, px_query_task.cpp:136, xasl.h:588 매크로 |
| `qexec_execute_scan` | query_executor.c:8483 | 현재 spec의 스캔을 1스텝 진행하고 조인/술어 판정 | query_executor.c:8456(qexec_next_scan_block 계열), 조인 루프 재귀 |
| `scan_open_heap_scan` / `scan_open_index_scan` | scan_manager.c:3242 / :3457 | 힙/인덱스 스캔 오픈(SCAN_ID 초기화) | query_executor.c:7528·:7553, px_scan_task.cpp:201·:224 |
| `scan_next_scan` | scan_manager.c:7833 | 스캔 커서 전진(타입별 next 디스패치) | query_executor.c:8522·:9416·:10473 등 |
| `eval_pred` | query_evaluator.c:1666 | PRED_EXPR 제네릭 재귀 평가 | query_executor.c(after_join_pred :8589 / if_pred :8604), fetch.c:2584, px_scan_task.cpp:671·:691 |
| `eval_fnc` | query_evaluator.c:2590 | 술어 형태별 특수화 커널(PR_EVAL_FNC) 선택 | scan_manager.c:3283·:3342·:3633 등(호출부 전부 scan_manager 계열) |
| `eval_data_filter` | query_evaluator.c:2907 | 힙 행 데이터 필터 평가(attr 읽기+술어) | scan_manager.c, px_scan_slot_iterator.cpp:121 |
| `fetch_peek_dbval` | fetch.h:56(inline)/fetch.c | REGU_VARIABLE 값 페치(빌린 포인터 반환) | 실행기 전 경로 |
| `fetch_peek_arith` | fetch.c:85 | 산술식 REGU 평가 — T_* 434-case 스위치, 행마다 재귀 | fetch_peek_dbval 경유 전 실행 경로 |
| `qdata_add_dbval` | query_opfunc.c:2438 | 덧셈/SUM 누산(타입쌍 스위치) | query_aggregate.cpp, fetch.c |
| `qdata_generate_tuple_desc_for_valptr_list` | query_opfunc.c:625 | 출력 리스트용 튜플 디스크립터 생성 | query_executor.c:976, px_scan_result_handler.cpp:883 |
| `qdata_copy_db_value_to_tuple_value` | query_opfunc.c:356 | DB_VALUE → 튜플 값 기록 | list_file.c:1705·:3291, query_executor.c:3882 |
| `qfile_open_list` | list_file.c:1207 | 리스트 파일(중간 결과) 생성 | 호출부 41곳 — query_executor, px_hash_join.cpp:333, px_scan_result_handler.cpp:246 등 |
| `qfile_generate_tuple_into_list` | list_file.c:1852 | 튜플 디스크립터 내용으로 리스트 파일에 튜플 생성 | query_executor.c:1237, query_aggregate.cpp:2541, px_scan_result_handler.cpp:961 |
| `mht_get_hash_number` | base/memory_hash.c:2339 (모듈 외부지만 query 해시 경로 핵심) | DB_VALUE 해시값 계산 | memoize.cpp:673, query_aggregate.cpp:2316, query_hash_scan.c:297, subquery_cache.c:236, partition.c:1254 |
| `xcache_find_xasl_id_for_execute` | xasl_cache.c:969 | 실행 시 XASL_ID로 캐시 엔트리+클론 확보 | query_manager.c:1380, px_scan_task.cpp:579 |
| `xcache_insert` | xasl_cache.c:1465 | prepare 결과 스트림을 캐시에 등록 | query_manager.c:1116 |
| `hjoin_merge_tuple` / `hjoin_merge_tuple_to_list_id` | query_hash_join.c:4313 / :4247 | 해시조인 outer+inner 튜플 병합 후 결과 리스트에 기록 | query_hash_join.c, px_hash_join_task_manager.cpp:1129·:1384·:1505·:1563 |
| `parallel_query::compute_parallel_degree` | parallel/px_parallel.cpp:36 | 페이지 수/타입 기반 병렬도 결정 | query_executor.c:16249, px_scan.cpp:418·:883, optimizer/histogram/histogram_sampler_sr.cpp:1031 |
| `parallel_query::worker_manager::try_reserve_workers` | parallel/px_worker_manager.cpp | 워커 풀 예약(실패 시 nullptr → 직렬 폴백) | query_executor.c:16260, px_scan.cpp:427·:892·:1415 |
| `parallel_query::make_parallel_query_executor_recursively` | parallel/px_query_execute/px_query_executor.cpp | 서브쿼리 병렬 실행기 구성 | query_executor.c:16261 부근 |
| `new_memoize_storage` | memoize.cpp:1044 | XASL 노드에 memoize 스토리지 부착 | px_scan_task.cpp:364 |
| `scan_check_parallel_scan_possible` | parallel/px_scan/px_scan_checker.cpp | XASL 의 스캔마다 병렬 가능 여부를 판정해 CANNOT_PARALLEL_SCAN 등을 세운다 — **클라이언트 코드**(cs·sa 라이브러리, 서버 타깃에 없음; `582fa3941`) | xasl_generation.c:20612·20852·22457·27458·31265 |

## 2. 분석 내용 (함수별)

> 항목은 함수 단위로 기술한다 — 각 항목의 제목/선두가 함수·파일명이다. 새 분석도 함수명을 앞세워 추가할 것.

### 모듈 일반

- XASL 직렬화는 클라이언트/서버 간 **정확히 일치**해야 함 — 버전 불일치는 크래시.
  XASL 구조 변경 시 `xasl_to_stream.c`와 `stream_to_xasl.c`가 대칭으로 수정됐는지 볼 것.
- 리스트 파일 I/O가 주요 병목이 될 수 있음 — 큰 결과는 임시 파일이 디스크를 친다.
- 새 함수 추가는 `string_opfunc.c` 또는 `arithmetic.c` 구현 + `fetch.c` 배선.
- `THREAD_ENTRY *thread_p` 첫 파라미터, 접두사 `qexec_`/`scan_`/`qfile_`.
- 함수 구현은 `DB_VALUE *` 인자를 받아 `DB_VALUE *`에 결과를 쓴다. 집계 상태는 XASL 노드의
  `AGGREGATE_TYPE` 연결 리스트.
- ✅ **리뷰 체크포인트**: 스캔 open/next/close가 짝을 이루고 에러 경로에서도 close되는가?
- ✅ **리뷰 체크포인트**: 함수 결과 `DB_VALUE`의 정리(need_clear) 책임이 명확한가?
- ✅ **리뷰 체크포인트**: 대량 결과 경로에서 불필요한 리스트 파일 materialize를 만들지 않는가?

(원본: src/query/AGENTS.md)

- 구현 불필요 판정 2건: order by 식의 컴파일은 이미 발화함을 `;trace`로 확인해 불필요 판정,
  리스트 간 프로그램 공유는 XASL position 공유와 tuple descriptor의 `pr_share_value`(develop
  query_executor.c:4672·:4781, fetch.c:4922)가 이미 존재해 중복 평가가 발생하지 않아 불필요 판정.
- ✅ **리뷰 체크포인트**: '식이 두 번 평가된다'는 의심이 들면 XASL position 공유 / tpldesc `pr_share_value`가 이미 처리하는 경우인지부터 `;trace`로 확인할 것.

### qexec_execute_mainblock (query_executor.c:15664)

- 진입 직후 `static int max_recursion_sql_depth = prm_get_integer_value(...)`(:15673) —
  PRM_USER_CHANGE 파라미터를 프로세스 수명 동안 캐시(경미). `eval_pred`(query_evaluator.c:1676)와
  동일 패턴이고, scan_manager.c:4968·:6626도 같은 static-PRM 캐시 관용구다(그쪽은
  PRM_ID_MAX_PAGES_IN_TEMP_FILE_CACHE — develop 확인).
- ✅ **리뷰 체크포인트**: 재귀 평가 경로에 깊이 제한/스택 고려가 있는가?

- **BUILDVALUE 의 출력 목록은 스캔이 닫힌 뒤 val_list 슬롯을 읽는다** (.51, develop `1684945ed`(#8196 머지 `309265e6d` 포함), 2026-11-02): `qexec_execute_mainblock_internal ()` 이 블록의 스캔을 모두 `qexec_end_scan ()`·`qexec_close_scan ()` 한 다음 `qexec_end_mainblock_iterations ()` → `qexec_end_buildvalueblock_iterations ()` 가 출력을 계산한다. 그래서 집계 옆 숨은 컬럼(ODKU 가 읽는 소스 컬럼 — src-parser §2 「pt_to_insert_xasl」)의 값은 행 루프가 마지막으로 필터를 통과한 행에서 읽어 둔 값이다(WHERE·GROUP BY 없음: 마지막 행, GROUP BY 가 있으면 그룹의 첫 행). 이 값을 채우지 않는 경로는 §3(CBRD-27870). — 정소희(.50) 2026-11-03
- **BUILDVALUE 의 집계 빠른 길 둘은 행 루프를 건너뛴다(#8196 이전부터)** (.52, develop `ef2c78cda` · #8196 직전 `ad7a255c5`, 2026-11-03): `qexec_intprt_fnc ()`(query_executor.c, BUILDVALUE 갈래)는 `qexec_evaluate_aggregates_optimize ()` 가 MIN/MAX/COUNT(*) 를 통계·인덱스로 끝내면 `is_scan_needed = false` 로 스캔 전에 `return S_SUCCESS` 하고, COUNT(*) 하나 + 데이터 필터 없는 인덱스 스캔은 `need_count_only` 로 키를 돌지 않는다 — 어느 쪽이든 행 루프·`qexec_end_one_iteration ()` 이 불리지 않는다. 계층 질의(CONNECT BY)는 이미 둘 다 끈다. 그래서 비는 숨은 컬럼은 §3(CBRD-27870). — 정소희(.52) 2026-11-09
- **BUILDVALUE 의 출력이 스캔 컬럼을 읽으면 행을 집계할 때마다 그 컬럼을 노드에 복제해 둔다 — PR#8364(CBRD-27870) 머지본** (.51 정적, develop `2dd94e32a`(머지 2026-11-10); 줄은 .52 재확인 2026-11-10): `pt_buildvalue_output_reads_scan ()`(xasl_generation.c:21460)가 출력 목록이 자기 스캔의 값 슬롯을 읽는지 보고 `pt_to_buildvalue_proc ()` 이 `XASL_OUTPUT_READS_SCAN`(xasl.h:605, `0x1 << 30`)을 세운다(xasl_generation.c:21697). 그 블록은 페이지 배치를 받지 않는다(`qexec_batch_eligible ()`, query_executor.c:13121-13128). 행 루프가 행을 집계할 때마다 `qexec_end_one_iteration ()`(:1322, 호출 :1521)이 `qexec_keep_last_row ()`(:20883)로 스캔 컬럼을 노드의 `last_row`(xasl.h:372, 직렬화 안 함)에 복제하고, `qexec_end_buildvalueblock_iterations ()`(:21006, 호출 :21018)가 출력 계산 직전 `qexec_restore_last_row ()`(:20950)로 값 목록에 돌려놓는다 — 통과한 행이 없으면 NULL.
  - 행 루프 없이 끝나는 블록(통계·인덱스로 답하는 집계, COUNT(*) 의 count-only 인덱스 스캔, 병렬 `gather: buildvalue`)은 develop·#8196 이전처럼 숨은 컬럼이 NULL 이다(xasl_generation.c:21448-21457 주석) — §3. 병렬 검사기는 이 표시를 읽지 않는다. 행 단위 병렬(`gather: row by row`)은 리더가 행마다 집계하므로 복제한다.
  - 리뷰(xmilex T5~T7) 전 헤드 `bfc323a9a` 는 이 블록에서 빠른 길 둘도 껐으나, 100만 행 MAX ODKU 에서 2.72G instructions 회귀·임의 행 값으로 develop 대로 되돌려 머지됐다. — 정소희(.52) 2026-11-10

### qexec_execute_scan (query_executor.c:8483)

- 플랜상수 XASL 필드 11개(6캐시라인, 1320B)를 행마다 재로드 — PLT 호출이 CSE를 차단(디스어셈블 확인).
- after_join_pred(:8589)·if_pred(:8604)는 행마다 **제네릭 `eval_pred`**를 탄다(실측 2.84%,
  특수화 커널 적용 시 프로파일은 부재) — 아래 eval_fnc 절 참조.

### eval_pred / eval_fnc (query_evaluator.c:1666 / :2590)

- eval_pred 특수화 미적용: `eval_fnc()`가 고르는 특수화 커널(PR_EVAL_FNC)의 호출부 17개는 전부
  scan_manager 계열 — query_executor.c의 after_join_pred/if_pred는 행마다 제네릭 `eval_pred`
  (실측 2.84%, 특수화 커널은 프로파일 부재).
- eval_pred :1676: `static int max_recursion_sql_depth` — PRM_USER_CHANGE 파라미터를 프로세스
  수명 캐시(경미). scan_manager.c:4968·:6626 동일 패턴.
- `REGU_VARIABLE`/PRED_EXPR 평가는 재귀 — 깊은 식은 스택 오버플로 가능.

### fetch_peek_dbval / fetch_peek_arith (fetch.c)

- 행당 식 평가 병목의 실체 ①: `fetch_peek_arith()`(fetch.c:85)가 T_* 케이스 434개짜리 스위치를
  **행마다 재귀적으로** 타는 구조. TPC-H Q1 30.9s 중 ~27s가 집계·식 평가였고 스캔 자체는 q6 기준
  3.3s — 즉 스캔이 아니라 식 평가가 지배한다. (설계문서 `/home/cubrid/dev/expr-compile-design.md`)
- 컴파일이 얹힐 수 있는 기존 XASL 지형: `ARITH_TYPE.value`는 노드별 결과 슬롯이 이미 존재하고,
  `original_domain` 필드는 **clone 실행 시 도메인이 재확정된다는 증거**다. regu 트리 순회 워커는
  `regu_variable_node::map_regu()`(regu_var.hpp:213, `map_regu_and_xasl()`은 :215)이고,
  `REGU_VARIABLE_FAST_PEEK`(regu_var.hpp:174 정의 — "inline fetch_peek_dbval () may return its
  value pointer directly", 설정은 fetch.c:4635)는 같은 방향의 선행 흔적이다. (원 메모의
  fetch.c:4597은 행 번호 확인 필요 — 현재 소스와 불일치)
  — `original_domain` 은 develop `be683e04c`([CBRD-27510] #8022, 2026-10-11)가 "clone-domain restoration" 과 함께 없앴다:
  도메인은 이제 실행 전 `qexec_resolve_domains ()` 가 실행당 1회 정한다(아래 「식 컴파일 머지본 재확인」 절). — 정소희(.50) 2026-10-28
- ✅ **리뷰 체크포인트**: regu 트리를 새로 순회·변형하는 코드가 `map_regu()`를 재사용했는지, 결과를 `ARITH_TYPE.value` 외 임시 슬롯에 쓰면서 소유권이 흐려지지 않았는지 확인할 것.
- **리스트 파일 값 읽기(`TYPE_POSITION`)도 peek 다** (.52, `a7a1db84b`, 2026-09-16; develop `2d925cb86` 재확인 2026-10-28):
  `fetch_peek_dbval` 이 `qfile_locate_tuple_value` 뒤 `data_readval(…, false /* Don't copy */)`(fetch.c:4726-4737). develop 은 리스트 파일
  튜플 형식 교체([CBRD-27365] `453da49c8`, 2026-09-29) 뒤 `qfile_slot_read_column_value (…, false /* Don't copy */ …)`(fetch.c:1781-1782
  `fetch_peek_dbval_slow`, :2394-2395 `fetch_peek_dbval_pos`)로 읽지만 peek 인 것은 같다. 행당 강제 복사는 XASL 블록 출력의 튜플 조립
  (`qfile_generate_tuple_into_list`, develop list_file.c:1805) 한 번이다 — `a7a1db84b` 의 형식은 값당 8B 헤더 + 8B 튜플 길이(query_list.h:229-236)
  였고, `453da49c8` 이 도메인 기반 compact 형식(고정폭 값은 정렬해 그대로, 가변 길이는 짧은 길이 헤더, NULL 이 있을 때만 비트맵 —
  `qfile_tuple_layout.h/.c`, 커밋 메시지 기준)으로 바꿨다. — 정소희(.50) 2026-10-28

### qdata_add_dbval (query_opfunc.c:2438)

- 행당 식 평가 병목의 실체 ②: 행마다 타입조회 → ENUM 특례 →
  `prm_get_bool_value(PRM_ID_PLUS_AS_CONCAT)` 파라미터 조회(:2501) → NULL 검사 → 피연산자 순서
  행렬 → cast 준비 → 타입쌍 스위치를 전부 반복하는 구조.
- ✅ **리뷰 체크포인트**: 행당 경로(`fetch_peek_arith` / `qdata_*`)에 파라미터 조회·타입 재판정·cast 준비 같은 '매행 반복 가능한 준비 작업'이 새로 들어가지 않았는지 확인할 것.

### qdata_generate_tuple_desc_for_valptr_list / qdata_copy_db_value_to_tuple_value (query_opfunc.c:625 / :356)

- 튜플 크기 2회 계산(~2.75%): `qdata_generate_tuple_desc_for_valptr_list`(:625)가 계산한 크기를
  버림 → `qdata_copy_db_value_to_tuple_value`(:356)+`pr_data_writeval_disk_size`가 재계산.
  `QFILE_TUPLE_DESCRIPTOR`에 f_size 배열이면 끝.

### mht_get_hash_number (base/memory_hash.c:2339)

- `key % ht_size`가 div 4개. 실측 당시 호출부 10곳이 UINT_MAX(항등)로 호출 — 단 전부는 아님:
  subquery_cache·query_aggregate·partition 쪽은 실제 버킷 수를 넘긴다. JOB 0.40%, TPC-H에서 유의미.
- develop 95b79e7ed 확인: src 전체 호출부 6곳 — UINT_MAX는 memoize.cpp:673 1곳,
  subquery_cache.c:236 · query_aggregate.cpp:2316(`qdata_hash_agg_hkey`, "hash table size (in
  buckets)") · query_hash_scan.c:297(`qdata_hash_scan_key`) · partition.c:1254·:1305는 실제 버킷
  수. (원 메모의 subquery_cache.c:227 · query_aggregate.cpp:2306은 행 번호 확인 필요 — 현재
  소스와 불일치)
- **출력을 바꾸면 기존 HASH 파티션 테이블의 행 배치가 바뀐다** (.51, develop `569f3cad6`, 2026-11-12 — CBRD-27798): partition.c 가 이 함수로 HASH 파티션 번호를 정한다(위 호출부 :1254·:1305, `mht_get_hash_number (hash_size, key)`). 이 함수나 그 정규화(`float_numeric_normalize_for_hash ()`)의 출력을 바꾸면 이미 저장된 행이 다른 파티션을 가리키게 된다. ✅ 리뷰: 해시 결함은 이 함수 밖(해시를 쓰는 자리)에서 고친다 — PR#8414 가 공용 정규화를 두고 해시 리스트 스캔·해시 조인 쪽에서 고친 이유. — 정소희(.51) 2026-11-12

### resolve_domains_on_list_scan (scan_manager.c:8216)

- 구조상 행마다 재순회지만 JOB 실측 0.00% — list scan 비임계.

### xcache 계열 — xcache_find_sha1 / xcache_insert (xasl_cache.c:872 / :1465)

- 통계·히스토그램을 갱신해도 **기존 캐시 플랜을 계속 사용** — 플랜 A/B 비교는 서버 재시작 또는
  쿼리 텍스트 변형으로. 주석은 캐시 키에서 정규화로 제거되므로 **주석 변경으로는 캐시를 우회할 수
  없다**(별칭을 바꿔야 함).
  `UPDATE STATISTICS` 를 커밋한 뒤에도 같은 SQL 은 캐시된 구 플랜(iscan card 100)을 그대로 쓰고, `/*+ RECOMPILE */` 또는 서버 재시작
  뒤에만 새 플랜(sscan card 99004)이 나왔다(.51, PR#7900 빌드, 2026-09-09 실측 — develop `620ceaf6a` 이전). develop `2d925cb86` 정적
  재확인 2026-10-28: statistics_sr.c·statistics_cl.c·schema_manager.c 에 XASL 캐시 무효화 호출이 없다. 바뀐 점: `620ceaf6a`(CBRD-27490)부터
  바인드 변형 대상 질의(실클래스 spec 2개 이상·MCV 컬럼·유니크 키 고정 없음인 SELECT·서버측 UPDATE/DELETE — 커밋 메시지 기준)는 바인드
  지문마다 최대 `plan_cache_bind_variants`(기본 5)개 플랜을 각자 별도 엔트리로 두므로, 같은 SQL 텍스트라도 바인드 값에 따라 다른 플랜을 쓸
  수 있다 — A/B 때는 바인드 값도 고정할 것(규칙은 src-compat §2 「do_replan_statement_with_bind_peek …」). — 정소희(.50) 2026-10-28
- **XASL 캐시 키(SHA1) 계산 지점은 5곳이고 `PT_PRINT_DIFFERENT_SYSTEM_PARAMETERS` 는 `do_prepare_select` 에만 있다**
  (.50, `87b25579e`, 2026-09-22; develop `2d925cb86` 재확인 2026-10-28): execute_statement.c 의 `do_prepare_update`(:9954/:9962)·
  `do_prepare_delete`(:11352/:11360)·`do_prepare_insert_internal`(:12029/:12032)·`do_prepare_select`(:15376/:15385)·`do_prepare_merge`
  (:18476/:18478). 출력 플래그는 모두 `CUSTOM_PRINT_4_SHA_COMPUTE | PT_PRINT_LOWER`(:109)이고 select 만 `PT_PRINT_DIFFERENT_SYSTEM_PARAMETERS`
  를 더해, `parser_print_tree` 가 `?` 뒤에 `sysprm_print_parameters_for_qry_string ()` 출력을 붙인다(parse_tree_cl.c:3119-3124). 따라서
  `PRM_FOR_QRY_STRING` 파라미터(`cost_*` — [CBRD-27126] `fa551431b`, `max_hash_list_scan_size`, `memoize_memory_limit` 등)는
  **UPDATE/DELETE/INSERT/MERGE 서버측 플랜의 캐시 키에 반영되지 않는다** → §3. (`87b25579e` 에도 MERGE 포함 5곳 — 처음 기록의 "4곳"은
  MERGE 누락.) develop `620ceaf6a`([CBRD-27490] #8013, 2026-10-21)부터 select·update·delete 는 SHA1 직전에 바인드 변형 키를 해시 텍스트
  뒤에 붙여(`do_append_bind_variant_key ()` :15279, 호출 :9956·:11354·:15379) 변형마다 별도 캐시 엔트리가 된다(insert·merge 는 붙이지 않음;
  지문·변형 규칙은 src-compat §2 「do_replan_statement_with_bind_peek …」). 짝: src-base §2 「sysprm_print_parameters_for_qry_string」 끝 줄
  (출력 플래그를 켜는 곳은 `do_prepare_select` :15376 하나). — 정소희(.50) 2026-10-28
- **⚠ 측정 함정 — 서버 XASL 캐시 키는 클라이언트가 만든 문자열이라, 기본 파라미터면 다른 빌드의 클라이언트도 같은 캐시 엔트리를 쓴다** (.52, develop `ef2c78cda`, 2026-11-03): 빌드 간 플랜·trace 비교는 `/*+ RECOMPILE */` 로. — 정소희(.52) 2026-11-09

### XASL clone 보관·폐기와 clear 표시 규칙 — 플랜 캐시 세 모양·px 워커 트리·메모리 래퍼·trace·NULL 순서 (xasl_cache.c / query_executor.c / stream_to_xasl.c)

> 출처: .52, 기준 `baa9ba017`(feature/expression-compile) / develop `a0c1b6c41` 머지본, 2026-09-17 — CBRD-27215 작업 중 확인한 엔진 쪽 계약.
> "develop" 이라고 적은 줄 번호·차이는 develop `2d925cb86`(PR#7658 머지 `b8199438e` 이후)로 재확인 2026-10-28. — 정소희(.50) 2026-10-28

#### 메모리 래퍼 — `malloc` 은 SERVER_MODE 에서 추적된다

`src/base/memory_cwrapper.h:186-190`(develop :201-205)이 SERVER_MODE 에서 `malloc`/`calloc`/`realloc`/`strdup` 을
`cub_alloc (…, __FILE__, __LINE__)` 계열로, `free` 를 `cub_free` 로 `#define` 치환한다. 그래서 소스에 raw `malloc` 을 써도
`cubrid memmon` 이 **파일:줄 단위**로 집계한다(통계 이름은 basename 이 아니라 마지막 `/src/` 이후 경로 — `memory_monitor_sr.hpp` 의
`m_target_pos`). 조건: 그 파일이 `memory_wrapper.hpp` 를 **마지막에** include 해야 하고 CI(`.github/workflows/check.yml`)가 이를 강제한다.
**`posix_memalign` 은 치환 목록에 없다** — 정렬 할당은 `cub_aligned_alloc ()`([CBRD-26964] `b646647ec`, `memory_cwrapper.h:202`; develop :208-245)를
써야 추적된다. 추적 밖 블록을 `cub_free` 로 놓아도 오계상은 없다: `memory_monitor_sr.hpp` 의 `sub_stat ()`(develop :267-292)이 metainfo 의
magic number 를 대조해 불일치면 아무것도 빼지 않는다.

#### 플랜 캐시는 세 모양이고 트리 폐기 주체가 서로 다르다

| 설정 | 트리 | 폐기 주체 |
|---|---|---|
| 기본 | clone 을 캐시에 보관·재사용 | `xcache_clone_decache ()` — 플래그 세우고 `qexec_clear_xasl ()` |
| `max_plan_cache_clones=0` | `xcache_uses_clones ()` 가 거짓 → 실행마다 `stx_map_stream_to_xasl (…, use_xasl_clone=false, …)` 로 새 트리 | `xcache_retire_clone ()` 의 꼬리 — 원래 `free_xasl_unpack_info` 만 했다 |
| `max_plan_cache_entries=0` | 캐시 비활성(`xcache_Soft_capacity <= 0` → `xcache_Enabled=false`), 원샷 | `qmgr_process_query ()` |

develop: `xcache_uses_clones ()` = `xcache_Max_clones > 0`(xasl_cache.c:2906), 비활성 판정 :344. PR#7658 머지 뒤로 `xcache_retire_clone ()`
꼬리(:2518-2527)와 `qmgr_process_query ()`(query_manager.c:1270-1281)가 둘 다 `XASL_DECACHE_CLONE` 를 세운 `qexec_clear_xasl ()` 를 한 번 더
돌려 컴파일된 식 프로그램까지 놓는다(아래 clear 규칙의 2패스).

#### clear 루틴은 플래그에 따라 표시를 **반대로** 읽는다

`qexec_clear_regu_var ()` TYPE_CONSTANT(`query_executor.c:1551-1566`; develop :1588-1605) 와 `qexec_clear_agg_list ()`(develop :2328-2361)
— `qexec_clear_access_spec_list ()` 의 `clear_value_at_clone_decache`(develop :1940-1955)도 같은 규칙이다:
- `XASL_DECACHE_CLONE` **있음** → `CLEAR_AT_CLONE_DECACHE` 표시가 **있는** 값만 `pr_clear_value`
- **없음** → 표시가 **없는** 값만

`use_xasl_clone=false` 로 푼 트리는 그 표시가 하나도 없다(`stream_to_xasl.c` 의 `4770`·`5716`·`5736`·`6024`·`6043`·`3633` 이 전부
`use_xasl_clone` 가드 아래; develop :3706·:4873·:5864·:5884·:6171·:6190). 따라서 **표시 없는 트리에 플래그를 세운 단일 패스는 값을 하나도
해제하지 않는다.** 원샷 경로가 2패스(무플래그 최종 clear → 플래그 pass)인 이유가 이것이다.

#### px 워커는 자기 트리를 갖는다

`px_scan_task.cpp` 의 `clone_xasl ()`(develop :631) 이 `m_uses_xasl_clone` 이면 `xcache_find_xasl_id_for_execute ()` 로 자기 clone 을,
아니면 `stx_map_stream_to_xasl ()` 로 자기 트리를 푼다. 이어서 `m_xasl = xasl_find_by_id (…)`, `m_scan_id = &m_xasl->spec_list->s_id`(:675).
따라서 워커 간 `PRED_EXPR` 공유가 없다(`scan_prog` 레이스 없음). develop 은 clone 이 아닌 워커 트리도 `finalize ()` 에서 같은 2패스로
정리한다(px_scan_task.cpp:563-577).

#### trace 포맷 두 갈래

`qdump_print_expr_compile_text ()` 를 부르는 곳은 `qdump_print_stats_text ()` 하나다. JSON 쪽 `qdump_print_stats_json ()` 에는 대응 절이 없다.
CCI 인터페이스는 JSON trace 를 쓰므로 `.answer_cci` 에는 EXPR_COMPILE 줄이 나오지 않는다(CCI 26건 실행으로 확인). develop 에서는 호출처가
하나 늘었다 — px 워커의 `trace_handler::add_expr_compile_dump ()`(px_scan_trace_handler.cpp:120-151, 태그 " [px worker]"). JSON 은 직렬
`qdump_print_stats_json ()`(query_dump.c:3679)에 여전히 절이 없고, 병렬 노드의 `parallel` 객체에만 `expr_compile` 문자열이 붙는다
(px_scan_trace_handler.cpp:550-552) — 병렬 플랜의 CCI 답에 나오는지는 미확인.

#### 산술 커널의 NULL 처리 순서

`EXPR_ARITH_PROLOGUE` 가 두 피연산자의 NULL 을 **타입 가드(`EXPR_ARITH_REQUIRE_TYPE`)보다 먼저** 걸러 `PRIM_SET_NULL (step->out)` 후
반환한다(develop expr_compile.c:338-345 → :358). 커널 선택만 타입으로 하고 실행은 NULL 을 이미 다룬다. 호스트 변수의 타입은
`expr_leaf_type ()` 이 바인딩된 값에서 얻으므로 NULL 바인딩은 `DB_TYPE_NULL` 이 되고 `expr_arith_kernel ()` 에 항목이 없어 거절된다
(→ CBRD-27455). develop 에서는 산술 커널의 타입이 바인딩 값이 아니라 resolve_domains 의 number plan(`expr_arith_number_plan ()` 의
`plan->arith.type`, :5036-5068)에서 오고, (opcode, 타입) 칸이 없으면 거절 대신 `expr_compile_generic ()` 으로 간다; 해석 결과가
'값 없음'(`DB_TYPE_NULL`)인 노드는 거절한다(:2414-2422 머리 주석, :2488). CBRD-27455 키의 커밋은 develop 에 없다.

#### 해석 경로의 NULL 시맨틱·오류 순서 (csql 실측)

산술만 전파: `a*?`·`a+?`·`a/?` → NULL (`a / NULL` 은 0 나누기 오류가 아니다).
비전파: `nvl(?, a)`·`coalesce(?, a)`·`nullif(a, ?)` → a 값, `case when a > ?` → else 분기, `a > ?` → NULL.
오류 순서: `(a / (a-10)) * ?` (?=NULL) → **0 나누기 오류**(왼쪽 먼저 평가) / `? * (a / (a-10))` → **NULL**(왼쪽이 NULL 이라 오른쪽 미평가).

### hjoin_merge_tuple (query_hash_join.c:4313)

- 소스/목적지 비중첩을 암묵 전제로 한다(self-overwrite + realloc UAF). 진입점은
  `hjoin_merge_tuple_to_list_id`(:4247 → :4281). 소스 튜플의 컬럼을 순차로 읽어가며 목적지 버퍼에
  `memcpy`한다(:4398). 소스와 목적지가 같은 메모리면 아직 읽지 않은 소스 컬럼 헤더가 덮여 깨지고
  value 길이 체인 워크가 튜플 끝을 넘어간다(코어 시점: pos_index=3, value_index=4, offset=72).
  게다가 :4387-4390에서 `qfile_reallocate_tuple`로 목적지 버퍼가 realloc되면 소스 포인터가
  dangling되어 use-after-free까지 난다 — 주석은 "overflow_record is managed and cleaned up by the
  caller."로만 적혀 있고 비중첩 요구는 명시돼 있지 않다. (원 메모의 :4229, :4221은 행 번호 확인
  필요 — 현재 소스와 불일치)
- ✅ **리뷰 체크포인트**: 이 계열 호출부는 소스/목적지 버퍼 비중첩을 호출 규약으로 명시·검증하고, realloc 이후 소스 포인터를 재사용하는 코드가 없는지 함께 볼 것.
- 증상 매핑: release 빌드 `ER_TF_BUFFER_OVERFLOW`("Object buffer overflow while writing"), debug
  빌드 그 직전 `assert (false)`로 cub_server abort — 현재 소스 :4371(assert)·:4372(에러 설정),
  주석 `/* impossible case */`(원 메모의 :4202/:4203은 행 번호 확인 필요 — 현재 소스와 불일치).
  실제 원인은 그 지점이 아니라 앞서 손상된 튜플 헤더 때문에 value 길이 워크가 튜플 경계를 넘은 것.
- ✅ **리뷰 체크포인트**: 이 에러가 보고되면 버퍼 크기 계산을 키우는 식으로 덮지 말고 소스 튜플이 이미 손상됐는지(버퍼 앨리어싱)부터 확인할 것.

### px_hash_join probe/merge overflow (parallel/px_hash_join/px_hash_join_task_manager.cpp)

- probe overflow 버퍼 앨리어싱 — 원인과 수정 형태(현재 소스에는 수정 반영됨): probe 태스크가
  overflow 튜플을 조립한 `QFILE_TUPLE_RECORD`를 그대로 merge 결과용 스크래치 버퍼로도 넘겨 merge의
  소스와 목적지가 같은 메모리가 되는 버그(코어 덤프로 확정: `outer_record->tpl ==
  overflow_record.tpl == 0x1338a510`). 수정은 **버퍼 분리** — 현재 소스는
  `probe_overflow_record`(조립용)와 `overflow_record`(merge 스크래치)를 별도 선언한다
  (:898-899·:1193-1194, 조립 :993/:1291, 대입 :1001/:1299, merge 호출 :1129/:1384/:1505/:1563,
  해제 :1176-1183/:1604-1611). 수정 커밋 `5795b1ab6`([CBRD-26900] PR#7269)이 현재 HEAD에 포함.
  (원 메모의 :1104-1119, :1217은 행 번호 확인 필요 — 현재 소스와 불일치)
- ✅ **리뷰 체크포인트**: 해시조인 경로에서 `QFILE_TUPLE_RECORD`를 넘길 때 소스로 쓰이는 레코드와 결과/스크래치로 쓰이는 레코드가 같은 인스턴스가 아닌지 확인할 것.
- overflow 튜플 대입 시 `tuple_record.size`가 0으로 남는 부분 초기화 상태: probe 경로는
  `probe->tuple_record.tpl = probe_overflow_record.tpl`처럼 **`tpl` 포인터만 대입하고 `size`는
  갱신하지 않는다**(:1001, :1299; 비병렬 대응 관용구는 :289). 코어에서 `outer_record.size == 0`이
  정상 경로로 흘러가는 것이 확인됐고, build(inner) 튜플은 size 정상(56B)이었다. 따라서
  `QFILE_TUPLE_RECORD.size`를 버퍼 용량이나 튜플 길이로 신뢰하는 코드는 overflow 경로에서 오동작한다.
- ✅ **리뷰 체크포인트**: `size`를 용량 판단(예: realloc 필요 여부)에 쓰는 코드가 overflow 조립 경로에서 size=0으로 들어올 수 있는지 확인하고, 포인터만 대입하는 관용구가 보이면 size 동기화 누락을 의심할 것.
- 옵티마이저 변경이 새 해시조인 플랜 형태를 만들면 실행기 버그를 밟을 수 있다(JOB 7c 사례):
  `qo_iscan_cost` fanout 수정(`c31d3b2f6` [CBRD-26936])으로 JOB 7c가 "Object buffer overflow
  while writing"으로 **실행 실패**. 트리거는 새 해시조인 플랜 형태(빌드 측 = movie_link, 프로브 측
  = 깊은 NL 체인)였고 옵티마이저 결함이 아니라 위 probe overflow 버퍼 앨리어싱이라는 실행기
  버그였다 — 당시 develop 머지(`5dc7be6f8`) 후에도 7c는 ERR로 남아 있었으며, 근본 수정은 이후
  `5795b1ab6`에서 들어갔다.
- ✅ **리뷰 체크포인트**: 옵티마이저 변경이 새로운 조인 플랜 형태를 만들면 실행 오류(ERR) 쿼리가 늘지 않았는지 반드시 확인하고, 'Object buffer overflow while writing'이 나오면 옵티마이저가 아니라 해시조인 버퍼 취급을 의심할 것.

### px_scan_slot_iterator (parallel/px_scan/px_scan_slot_iterator.cpp)

- **버그(수정됨: `6663cd894` CBRD-27604, 2026-10-15)**: 예전에는 `qualified_rows++`가 `if (ev_res != V_TRUE) continue`
  **앞**에 있어(develop 95b79e7ed :125) 병렬 heap 스캔의 qualified==read가 항상 성립했다 → SET TRACE ON 선택도가 무의미.
  develop `2d925cb86` 에서는 `continue`(:136) 뒤 `if (m_on_trace)` 안(:139-141)으로 옮겨져 직렬(scan_manager.c)·병렬
  LIST 와 같다. — 정소희(.50) 2026-10-28

### result_handler (parallel/px_scan/px_scan_result_handler.hpp / .cpp)

- **의심(작성자 확인 필요)**: `is_list_id_domain_resolved`(hpp:97; 원 메모 :96) — 워커 공유
  플래그가 워커 전용 `tl.writer_result_p` 도메인 보정을 가드(cpp:885-888). A가 뒤집으면 B가 자기
  보정을 건너뜀.
- TLS 폭풍: `result_handler<MERGEABLE_LIST>::write` 행당 TLS init 가드 47 + `__tls_get_addr` 9.
  원인: `thread_local static tls tl`(hpp:81)의 동적 초기화. 진입 시 참조 1회로 47→1.

### memoize::storage::get (memoize.cpp)

- 외부 행마다 `storage::get()`이 get_entry×4 + heap 전환×3 + 키 할당/해제 1쌍(memoize.cpp:812-890).
  per-worker 분리 → 병렬화 시 예산 N배 + 히트율 희석 → 1000프로브 후 히트율<0.5면 영구
  자기비활성(원 메모 L907; develop에서 자기비활성 분기는 :900대 초반으로 확인). 직렬 기준
  캘리브레이션이라 병렬에서 조용히 꺼질 수 있음. TRACE hit/miss로 확인.

### qexec_next_scan_block_renew_memoize (query_executor.c:8600)

- **row memo 는 그것을 채운 scan block 에만 유효하고, 갱신은 chain block 반복기가 *파티션된* inner 를 다음 block 으로 옮길 때만 한다**
  (develop `2d925cb86` 정적 확인 2026-10-28 — .52 PR#8009 head `616c704bd` 리뷰(2026-09-29)의 서술을 머지본 기준으로 고쳐 씀):
  `qexec_next_scan_block_renew_memoize ()`(query_executor.c:8600-8615)가 `qexec_next_scan_block ()` 성공 뒤 `memoize_storage &&
  spec_list->parts != NULL && !XASL_IS_PER_OUTER_ROW (xasl)` 일 때만 `clear_memoize_storage`+`new_memoize_storage` 하고, 이것을 부르는 곳은
  `qexec_next_scan_block_iterations ()`(:8624-8796) 뿐이다. 파티션 안 된 inner 는 block 이 하나라 반복기가 재시작만 하고 memo 를 유지한다
  (갱신하면 outer block 마다 키를 다시 읽고 hit/miss 가 리셋된다 — 머리 주석 :8581-8598). SEMI/ANTI inner 는 반복기가 block 으로 쪼개지
  않는다 — 파티션 순회가 outer 행 하나의 프로브라 match memo 가 전 파티션에 유효하고([CBRD-27465] `64516d22e`), 그 뒤 following join 의
  row memo 도 그 순회 전체에 걸친다([CBRD-27493] `88c88d359`). 행 단위 되감기 `qexec_reset_sa_inner_scan_block ()`(:8813)가 이 둘 전용이다
  (`XASL_IS_PER_OUTER_ROW`, xasl.h:567). PR head 의 "`qexec_next_scan_block ()` 세 지점(되감기·파티션 전진·spec 전진)에서 clear+new" 는
  머지본 [CBRD-27484] `15e7dc8b5` 에 들어가지 않았다(머지 커밋이 #7991 통합 뒤 중복 reset 제거를 명시). — 정소희(.50) 2026-10-28

### px_scan_task (parallel/px_scan/px_scan_task.cpp)

- 인터럽트 검사는 페이지 단위로 올바름(:840). `shared_ptr`는 src/query 전체 0건.
- **`ACCESS_SPEC_TYPE.btid` 는 언팩 때 `indexptr->btid` 를 백업한 컴파일 시점(부모 클래스) BTID 이고, 파티션 프루닝 뒤 `indexptr->btid` 를
  원상 복원하는 원본이다** (.52, PR#8009 head `616c704bd`, 2026-09-29; 머지 [CBRD-27484] `15e7dc8b5`, develop `2d925cb86` 재확인 2026-10-28):
  stream_to_xasl.c:4752 "backup index id"(당시 :4634). 직렬은 `qexec_close_scan ()` 이 `parts != NULL` 일 때 복원하고(query_executor.c:8344-8354,
  당시 :8086), 병렬 워커는 `initialize ()` 에서 `indexptr->btid` 를 파티션 BTID 로 덮어쓴 뒤(px_scan_task.cpp:199-206) `finalize ()` 에서 이
  필드로 **parts 와 무관하게** 복원한다(:535-543). 머지 전에는 `parts != NULL` 일 때만 복원해, 프루닝하지 않은 clone 에 남은 파티션 BTID 가
  XASL cache clone 풀로 새고 그 clone 을 집은 리더가 파티션 BTID 로 프루닝하다 -495(`ER_PT_EXECUTE`) 레이스를 냈다
  (`heap_get_indexinfo_of_btid ()` 가 에러 설정 없이 거절 — 머지본 주석). — 정소희(.50) 2026-10-28
- **병렬 스캔 워커(MERGEABLE_LIST/BUILDVALUE_OPT)가 clone 위에서 연 스캔은 `finalize ()` 의 `qexec_clear_xasl ()` 이 닫는다 — `curr_spec` 이
  NULL 로 남던 구멍은 [CBRD-27485] `f1bd99ed4` 가 막았다** (수정됨: `f1bd99ed4` CBRD-27485 — .52 PR#8009 head `616c704bd` 2026-09-29 의 정적
  의심 "워커 경로에서 `scan_close_scan ()` 을 못 찾았다"를 develop `2d925cb86` 에서 정적 재확인 2026-10-28): 워커가 `scan_close_scan ()` 을
  직접 부르는 것은 XASL_SNAPSHOT 뿐이지만(px_scan_task.cpp:553-559), `finalize ()` 끝의 `qexec_clear_xasl ()`(:574·:577)이 BUILDLIST/
  BUILDVALUE/SCAN_PROC 의 `curr_spec` 을 `scan_end_scan`+`scan_close_scan` 하고(query_executor.c:2563-2567·:2665-2669·:2689-2693) scan_ptr
  체인으로 내려간다(:2466). 비커버링 인덱스 워커가 잡는 oid 버퍼(`scan_alloc_iscan_oid_buf_list ()`, scan_manager.c:3422)와 key_vals·copy_buf 는
  `scan_close_scan ()`(:5242-5269)만 놓고 `qexec_clear_access_spec_list ()` 는 놓지 않으므로, 마지막 파티션을 지나 `curr_spec` 이 NULL 이 된
  파티션 SEMI/ANTI inner 는 닫히지 않던 자리다 — `f1bd99ed4` 가 `finalize ()` 에서 `curr_spec` 을 `spec_list` 로 되돌린다(px_scan_task.cpp:522-528 — 그 뒤 [CBRD-27493] `88c88d359` 가 following join 까지 넓힘).
  — 정소희(.50) 2026-10-28
- **병렬 워커는 부모 트랜잭션의 `tran_index` 를 복사해 쓴다** — CBRD-25447 병렬 힙 스캔(2025-05-21)부터. "트랜잭션 = 스레드 하나" 를
  전제한 TDES 하위 상태(대기 시간·잠금 대기 등)가 여러 스레드에 공유되며 깨진 결함 계열이 CBRD-26571·27308·27198·27183/27486 이다 —
  TDES 필드를 새로 읽고 쓰는 변경은 워커 스레드에서도 불리는지 본다(src-thread §2 「entry_manager::retire_context / recycle_context」,
  src-transaction §2 대기 시간 조회) (.52, PR#8034 리뷰, 2026-10-01). — 정소희(.50) 2026-10-28

### scan_next_heap_scan (scan_manager.c:5683)

- **힙 스캔의 기본은 PEEK 이고 술어 평가 뒤 페이지 LSA 가 바뀌면 COPY 로 재시도한다** (.52, `a7a1db84b`, 2026-09-16; develop `2d925cb86`
  재확인 2026-10-28): `scan_next_heap_scan` 이 `is_peeking = scan_id->fixed`(= `ACCESS_SPEC_TYPE.fixed_scan`, xasl.h:1104 → develop :1131;
  `grouped` 면 PEEK)로 `heap_next` 를 부르고, `eval_data_filter` 뒤 `PGBUF_IS_PAGE_CHANGED (page_watcher.pgptr, &ref_lsa)` 면
  `is_peeking = COPY` 로 같은 OID 를 다시 읽는다(scan_manager.c:5905-5989 → develop :5719·:5796-5802; rest 값·레코드 정보를 읽은 뒤에도 같은
  재시도 :5975-6036). 병렬 슬롯 반복기도 같은 재시도를 따로 갖고 있다(px_scan_slot_iterator.cpp:127-133). 실행기가 pgbuf LSA 를 직접 보는
  자리 — 경계 누수. ✅ 스캔 매니저에 pgbuf/RECDES 타입을 더 노출하는 변경은 이 자리를 넓힌다. — 정소희(.50) 2026-10-28

### scan_next_scan_local — NL semi/anti inner 의 첫 매치 정지 (`QPROC_SINGLE_INNER`, scan_manager.c:7550)

- **`QPROC_SINGLE_INNER` 게이트는 배치를 다 읽은 뒤에야 듣는다 — 그래서 [CBRD-27465] `64516d22e`(PR#7991)가 NL semi/anti inner 인덱스
  스캔에 key limit 1 을 건다** (.51, PR#7991 head, 2026-09-22; 머지 `64516d22e`, develop `2d925cb86` 재확인 2026-10-28): 게이트
  (scan_manager.c:7550-7570)는 `single_fetched` 뒤의 **재진입**만 S_END 로 막는다. 인덱스 접근은 `scan_get_index_oidset ()`(:2430)이 OID
  배치를 채우고 `curr_oidp` 로 훑으므로 `next_scan` 1회가 이미 배치 하나를 읽는다. 머지본은 optimizer 쪽 `add_semi_anti_key_limit ()`
  (optimizer/plan_generation.c:923-939, 주석 "the join-level first-match gate (QPROC_SINGLE_INNER) does not stop the btree: it only stops
  re-entry after the batch is read")를 `mark_access_as_semi_anti_join ()`(:1027)에서 부르되, inner XASL 에 `if_pred`·`after_join_pred`·
  `bptr/dptr/fptr` 가 없고 spec 에 `where_pred` 가 없을 때 ISS·loose scan 이 아닌 `ACCESS_METHOD_INDEX` 에만 건다(:1039-1063).
  — 정소희(.50) 2026-10-28
- **힙(순차) inner 는 게이트만으로 끊긴다** (.51, `CBRD-27251` 로컬 트리, 2026-09-22 — 코드 판독, 실측 재확인 안 함; develop `2d925cb86`
  재확인 2026-10-28): `S_HEAP_SCAN → scan_next_heap_scan ()` 은 자격 행 하나마다 `S_SUCCESS` 를 돌려주므로(scan_manager.c:6043) 배치 초과
  읽기가 없다 — key limit 이 인덱스 접근에만 붙는 것(plan_generation.c:1054-1055)과 일관된다. — 정소희(.50) 2026-10-28
- **key limit 은 outer 행마다 재무장된다** (.51, PR#7991 head, 2026-09-22; develop `2d925cb86` 재확인 2026-10-28): `scan_reset_scan_block ()`
  (scan_manager.c:4683) → `scan_init_index_key_limit ()`(:4764, 당시 :4944). 그래서 상수 1 로 충분하고 조인 결과가 1행으로 잘리지 않는다
  (머지본 `add_semi_anti_key_limit ()` 머리 주석도 같은 근거). `key_limit_reset` 플래그는 **다른 축**이다 — 한 스캔 안에서 range 마다 다시
  줄지 여부(`scan_get_index_oidset ()` :2746·:2779·:2819·:2899). 사용자 KEYLIMIT 이 이미 있으면 LEAST() 로 합치고 `key_limit_reset` 은
  건드리지 않는다(plan_generation.c:935-936 주석). — 정소희(.50) 2026-10-28
- **해시조인 SEMI/ANTI 의 프로브는 첫 매치에서 build 체인 훑기를 멈춘다** (수정됨: [CBRD-27379] `8ea02c8e8`(#8001, 2026-10-16) — .51
  2026-09-22 에 "미확인·미조사"로 남긴 질문을 develop `2d925cb86` 에서 정적 확인 2026-10-28): 직렬 query_hash_join.c:3633-3637(SEMI — 매치
  1건을 결과에 쓴 뒤 `qfile_slot_reset` + break)·:3939-3946(ANTI — during-join 술어를 통과한 매치 1건이면 break, 그 행은 억제), 병렬
  px_hash_join_task_manager.cpp:1085-1087·:1438-1440 이 같은 형태다. NL 경로는 `mark_access_as_semi_anti_join ()` 이 inner scan proc 의 spec
  전부에 `QPROC_SINGLE_INNER` 를 다므로(plan_generation.c:1049-1052) 리스트 inner(해시 리스트 스캔 포함)도 같은 게이트를 지난다(정적 판독,
  실측 미확인). — 정소희(.50) 2026-10-28

### qmgr_get_new_page (query_manager.c:2922)

- **리스트 파일은 `QMGR_TEMP_FILE.membuf` 메모리 페이지를 먼저 쓰고 `membuf_npages` 를 넘으면 임시 볼륨 페이지로 간다** (.52, `a7a1db84b`,
  2026-09-16; develop `2d925cb86` 재확인 2026-10-28): `qmgr_get_new_page`(query_manager.c:2870-2882 → develop :2933-2939, 소진되면 그때
  `file_create_temp` :2941~), 크기 파라미터 `temp_file_memory_size_in_pages`(system_parameter.c:238 → develop :237). 중간 결과는 처음부터
  파일 페이지 형식이다. — 정소희(.50) 2026-10-28

### float_numeric_db_value_sub / float_numeric_normalize_for_hash (numeric_opfunc.c:2820 / :4117)

- **float NUMERIC 의 뺄셈은 scale 을 `MAX (scale1, scale2)` 로 두고 precision 을 결과 자릿수로 다시 세므로, 음수 scale 과 작은 precision 의
  표현 `(계수 1, p1, s−2)` 가 생기고 float NUMERIC 열이 그대로 저장한다** (.50, `89722cf4e`, 2026-10-27 단위 실측; develop `2d925cb86` 까지
  numeric_opfunc.c 변경 없음): numeric_opfunc.c:2857 `result_scale = MAX (scale1, scale2)`, :2927-2929 "check and recalculate precision/scale
  of the subtraction result"(`float_numeric_get_decimal_digit`). 41자리 이상 정수 리터럴은 p40·s<0 으로 들어온다(:5453-5458 Case 1-B).
  42자리 리터럴 두 개의 뺄셈 → (1, p1, s−2), float NUMERIC 열 캐스트가 유지. 같은 값에 `(1,p1,s−2)`·`(100,p3,s0)` 두 표현이 공존하므로
  해시·같음 키는 `float_numeric_normalize_for_hash ()`(:4117)의 정규화 이미지로 만들어야 한다 — 그 함수는 음수 scale 을 계수에
  10^MIN(−s, 40−p) 를 곱해 없앤다(:4175-4190, 남는 scale = s + MIN(−s, 40−p)). — 정소희(.50) 2026-10-28

### float_numeric_db_value_div — 나눌 수 0 을 검사하지 않는다 (numeric_opfunc.c:3940)

- **피제수 0 만 보고, 나눌 수 0 은 호출자가 막는다고 가정한다** (.51, develop `e30370dc0`, 2026-11-10 — 0 나눗셈 스윕): 주석 "already handled in parsing". 호출자 6곳 중 파서 상수 접기·`qdata_number_numeric` 2곳·expr_compile NUMERIC 나눗셈 커널·WIDTH_BUCKET 첫 나눗셈(버킷 수 ≥ 1)이 막고, WIDTH_BUCKET 두 번째 나눗셈만 막지 않는다(§3 CBRD-28024). 0 이 들어오면 `float_numeric_div_fast ()`(:2037)의 128비트 나눗셈이 SIGFPE 다. ✅ 리뷰: 새 호출자는 나눌 수 0 을 먼저 막는다. — 정소희(.51) 2026-11-10
- **WIDTH_BUCKET 은 인자가 모두 상수여도 서버가 계산한다** (.51, CBRD-28020 브랜치 `fc05df9ff`, CS core 로 확인): 표 없는 `SELECT WIDTH_BUCKET (…)` 의 core 스택이 `fetch_op_width_bucket ()` ← `expr_k_generic ()` — 파서 상수 접기로 클라이언트에서 끝나지 않는다. — 정소희(.51) 2026-11-10
- **정수 나눗셈의 0·MIN/−1 은 §3 의 자리 말고는 막혀 있다** (.51, `e30370dc0`, 스윕): src/query·base·parser·optimizer·storage·transaction 의 정수 나눗셈·나머지 약 1,400 토큰 중 나눌 수가 변수인 약 230곳을 읽었다 — 0 검사·상수·구조상 0 불가. MIN/−1 은 MOD·`/`·DIV·컴파일된 식·집계식 융합·파서 상수 접기 모두 검사한다(CBRD-27229·27255). 시리얼 증분 0 은 카탈로그가 갱신 불가라 닿지 않는다(`db_serial` 은 갱신 불가 뷰, `_db_serial` 은 DBA 도 UPDATE 권한 없음). FP 예외를 켜는 코드가 없어 실수 0 나눗셈은 트랩이 아니다. 요약·재현 claude-workspace `projects/CBRD-28024/스윕/`. — 정소희(.51) 2026-11-10

### do_update_stats / update_or_drop_histogram_helper (execute_statement.c:4815 / execute_schema.c:4399)

- **컬럼 순회가 서버 왕복을 가로질러 `SM_ATTRIBUTE` 를 들고 있으면 부분 롤백의 decache 로 SIGSEGV 가 난다 — 지금은 위치 기반 순회 +
  이름을 지역 버퍼로 복사한다** (.50, 동적 gdb, 2026-09-18; 수정됨: 브랜치 `2d5a35d24` → [CBRD-27369] `0d0809963`(PR#7900), develop
  `2d925cb86` 재확인 2026-10-28): `tran_abort_upto_system_savepoint` 가 클래스를 decache 하면 `db_get_attributes_force` 로 받은 목록이
  해제된다 — 당시 `execute_schema.c:4408 TP_DOMAIN_TYPE (att->domain)` 에서 6세션 중 5 크래시. develop 은 :4495-4517(주석 "Walk the attributes
  by position, re-reading the list each time, and keep the name in a local buffer"). `do_update_stats ()` 도 같은 이유로 `class_mop->object`
  를 직접 읽지 않고 `au_fetch_class_force ()` 로 다시 받는다(execute_statement.c:4930-4939, [CBRD-26959] `532ce4b6d`, 주석의 CI 크래시
  bug_bts_14492). ✅ 이 경로의 순회·참조는 서버 왕복 사이에 스키마 포인터(`SM_ATTRIBUTE`·`SM_CLASS`)를 들면 안 된다. — 정소희(.50) 2026-10-28
- **문장 시작에 잡아 커밋까지 쥐는 클래스 게이트는 전수 스캔까지 직렬화한다** (.50, 동적, 3회 median, 2026-09-18 — PR#7900 의 설계 대안
  실측; 머지본 `0d0809963`·develop `2d925cb86` 에는 게이트가 없다): 같은 폭풍(80워커×20회)이 게이트+수집 생략 26초, **게이트만 291초(11배)**,
  둘 다 없음 28초. 게이트만 남긴 판에서는 분 단위로 깊어진 대기 줄에서 문장이 `ER_LK_OBJECT_DL_TIMEOUT_SIMPLE_MSG`(-966) 로 간헐 실패(3/4800).
  데드락 제거 자체는 `_db_histogram` 행 X-first(속성 순서)만으로 충분하다 — 게이트 없이 폭풍 3회·ALL CLASSES 8×5 모두 0(develop 의 X-first
  경로는 `db_find_multi_unique_for_update ()`, compat/db_obj.c:1252). — 정소희(.50) 2026-10-28

### `;trace`·플랜 덤프 읽는 법 — JOB 측정에서 확인한 카운터 의미 (query_dump.c / optimizer.h)

> 전제 — 측정 계약 `AK-par4`(.52, develop `07480dfd1` release, 2026-09-18): JOB 113질의(DB `joinorder`), `parallelism=4`·`data_buffer_size=16G`·`taskset -c 0-15`, 21테이블 `UPDATE STATISTICS … WITH FULLSCAN, 300 BUCKETS` 뒤 서버 재기동, recompile 없이 warmup 1패스로 XASL 을 채운 정상상태. 카디널리티는 별도 `qref` 레인(직렬 + 전 스텝 `NO_USE_HASH` + `memoize_memory_limit=0`).

- **`SET OPTIMIZATION LEVEL 514` 는 플랜만 찍고 실행을 건너뛴다** (.52, `07480dfd1`, 2026-09-18): `PLAN_DUMP_ENABLED(level) = level >= 0x100`,
  `OPT_LEVEL(level) = level & 0xff`(`optimizer.h:82-84`, develop 같음). 실측 — 무힌트 19.7초짜리 `16b` 가 **0.017초·0 row** 로 끝나고
  `Query plan:` 블록이 나온다. ✅ 플랜 검증·이웃 열거를 **실행 비용 0** 으로 할 수 있다. 단 `SELECT COUNT(*) FROM t`(무술어)는 아예 플랜을
  생성하지 않고 메타데이터로 답한다(0.85ms vs 술어 있으면 110ms) — 항진 술어(`id IS NOT NULL`)도 제거되어 같은 fast path 로 간다.
  — 정소희(.50) 2026-10-28
- **trace 는 병렬 노드의 실제 수치를 본 줄이 아니라 이어지는 줄에 워커별 범위로 준다** (.52, `07480dfd1`, 2026-09-18):
  `SCAN (table: dba.keyword), (heap time: 10600, fetch: 0, ioread: 0, readrows: 0, rows: 0)` 다음 줄에 `(parallel workers: 2, heap time:
  13..10600, readrows: 61257..72913, rows: 61257..72913, gather: buildvalue)`. 본 줄 카운터가 **0** 이므로 이 줄을 안 읽으면 "실제 0행"이라는
  거짓을 쓰게 된다. 워커 2개면 min+max 가 곧 두 워커 값이라 정확하다(61,257+72,913 = 134,170 = `keyword` 전체 행수). ✅ — 정소희(.50) 2026-10-28
- **실현 병렬도가 trace 텍스트에 찍힌다 — 설정값이 아니라 실제로 쓴 스레드 수다** (.52, `07480dfd1`): `query_dump.c:3855`
  `fprintf(fp, ", parallel workers: %d)\n", xasl_p->executed_parallelism)`(develop :4520), 값의 출처는 `query_hash_join.c:197/:215`(develop
  :194/:212)의 `manager.num_parallel_threads`. 조건은 `stats_group.status == HASHJOIN_STATUS_PARALLEL && executed_parallelism > 1`. 병렬 스캔은
  `query_dump.c:3737` 의 `dump_stats_text`. ✅ 병렬도는 힌트로 못 박지 못하지만 **관측해서 리비전 간 달라지면 무효 표시**할 수 있다.
  — 정소희(.50) 2026-10-28
- **해시조인 플랜의 trace 는 구조가 다르다 — HASHJOIN / BUILD / PROBE / SUBQUERY 노드가 있고 중첩 SELECT 가 나온다** (.52, `07480dfd1`):
  `BUILD (time, fetch, ioread, rows, method: memory)` 가 **빌드 측 행수와 방법**을 준다. ⚠ 루트 SELECT 는 **첫 번째**다 — 중첩 SUBQUERY 안에도
  SELECT 가 있어 마지막을 집으면 서브질의 시간을 전체 시간으로 오인한다(`8c` 가 15,885ms 인데 19ms 로 잘못 읽혔다). ✅ — 정소희(.50) 2026-10-28
- **`memoize_memory_limit=0` 이면 MEMOIZE 가 꺼지고, 세션에서 바꿀 수 있다** (.52, `07480dfd1`): `memoize.cpp:1046-1050`
  `if (storage_size == 0) return NO_ERROR;`(develop :1346). 파라미터 플래그는 `PRM_USER_CHANGE | PRM_FOR_CLIENT | PRM_FOR_SERVER |
  PRM_FOR_SESSION | PRM_FOR_QRY_STRING | PRM_SIZE_UNIT`(`system_parameter.c:5418-5419`, 기본 2MB) — `PRM_FOR_QRY_STRING` 이라 세션에서 바꾸면
  SELECT 의 XASL 캐시 키도 달라진다(위 「xcache 계열」). ✅ MEMOIZE 가 켜져 있으면 작은 차원 테이블의 PK 룩업이 히트로 걷혀 스캔의 `rows` 가
  조인 출력보다 작게 나온다(`1a`: hit 145 / miss 2) — 스텝별 카디널리티 오차가 `÷18267`, `×31071` 처럼 허위로 튄다. 카디널리티 검증에는
  반드시 꺼야 한다. — 정소희(.50) 2026-10-28
- **인덱스 스캔 리프의 감소는 4단계이고 각 단계가 다른 trace 카운터로 나온다** (.52, `07480dfd1`): ① 키레인지(조인 술어) = `readkeys`
  ② 키 필터 = `readkeys → filteredkeys` ③ 힙 lookup = `btree rows` ④ 데이터 필터 = `btree rows → lookup rows`. ✅ "필터 선택도가 틀렸다"를
  판정할 때 ②와 ④를 합쳐 보면 안 되고, 조인 선택도를 계산할 때는 ②④를 **모두 나눠 빼야** 한다(안 빼면 그 감소가 조인 오차로 잘못 찍힌다 —
  `16a` `mc` 가 ÷11.72 로 보였지만 빼면 ÷2.65). — 정소희(.50) 2026-10-28
- **이너 리프의 필터 선택도는 무조건부가 아니다** (.52, `07480dfd1`): left-deep 에서 첫 테이블(구동 리프)만 전수 스캔되고 나머지는 조인 키로
  프로브된 행만 읽는다. 따라서 이너 리프의 측정 통과율은 **그 조인 키에 조건부**이고 옵티마이저의 테이블 전체 기준 `sel` 과 같은 것을 재는
  게 아니다. `16a` `t`: 추정 2.70e-02 vs 측정 3.49e-03(÷7.75) — 필터가 진짜 선택적인지 조인이 유별난 부분집합을 데려온 것인지 이 값만으로는
  못 가른다. ✅ — 정소희(.50) 2026-10-28
- **JOB 워크로드는 AK-par4 계약에서 IO bound 가 아니라 CPU·버퍼풀 bound 다** (.52, `07480dfd1`, 2026-09-18): 113질의 중 루트 `ioread > 0` 이
  11개, 스캔 노드 977개 중 26개뿐. 스캔 `fetch`(논리 페이지) 총합은 2억 322만. `data_buffer_size=16G` + warmup 1패스면 작업 집합이 버퍼풀에
  올라간다. ✅ 비용모델의 IO 항이 사실상 무력한 상태에서 CPU 항만으로 비용이 결정된다 — src-optimizer §3 의 행수 의존 항 결함을 해석할 때
  전제. — 정소희(.50) 2026-10-28

### expr_compile 계열 (**develop `b8199438e` 에 머지됨 — PR#7658 squash, 2026-10-16**; 아래 서술은 브랜치 시절 리비전 기준)

> 아래 항목의 심볼(`expr_compile.c`/`.h`, `expr_scan_pred_compile`, `expr_k_fallback`,
> `EXPR_ARG_ENCODE`, 캐리어 필드 `eval_prog`/`operand_prog`/`scan_prog`/`acc_kernel`/`sum_state`,
> `qdata_numeric_sum_flush`, `EXPR_COMPILE` trace 덤프)은 **develop 95b79e7ed에 존재하지 않는다**
> (git grep 0건 확인). PR#7658 / CBRD-27215의 식 컴파일 작업은
> `feature/expression-compile`(당시 head `3dad3ba82`)에만 있다. 행번호·수치는 기준: CBRD-27094
> @ faf5a3b2a(행번호 재검증됨) 또는 해당 브랜치.

#### 브랜치 한정 지형

브랜치 diff는 신규 `src/query/expr_compile.c`(3,006 LOC) + `src/query/expr_compile.h`(243 LOC)에
기존 18파일 수정, 총 20파일 +4,876/−53이며, 부수적으로 `src/storage/heap_file.c`(+417)와
`src/query/numeric_opfunc.c`(+186)까지 건드린다. `expr_compile`는 `cubrid/`(SERVER)와 `sa/`
CMakeLists에만 등록되고 `cs/`에는 없다.
- ✅ **리뷰 체크포인트**: 이 모듈 관련 지적을 받으면 먼저 어느 브랜치 기준인지 확인할 것 — develop 기준 리뷰라면 해당 코드 자체가 없다.

#### 커널은 인터프리트 원본과 **coercion mode**까지 맞춰야 한다 (.50 실측 2026-08-27)

식 컴파일 커널이 인터프리트 경로를 "미러링"할 때, 같은 이름의 함수를 부르는 것만으로는 부족하다.
`tp_value_cast()` / `tp_value_cast_force()`처럼 **모드만 다른 쌍**이 있고, 어느 쪽을 쓰느냐가
결과를 바꾼다.

- `object_domain.c:10081` `tp_value_cast()` = `TP_EXPLICIT_COERCION`
- `object_domain.c:10090` `tp_value_cast_force()` = `TP_FORCE_COERCION`
- 갈리는 지점은 **절단(truncation)** 하나다. `object_domain.c:9097 / :9162 / :9198` 세 곳 모두
  `data_stat == DATA_STATUS_TRUNCATED && coercion_mode != TP_FORCE_COERCION && (…)`
  → `DOMAIN_OVERFLOW` → `object_domain.c:11612`에서 `ER_IT_DATA_OVERFLOW (-427)`.
  FORCE면 조용히 자르고 끝난다.

인터프리트 원본(`fetch.c` T_CAST / T_CAST_WRAP arm)의 규칙:
```c
if (REGU_VARIABLE_IS_FLAGED (regu_var, REGU_VARIABLE_STRICT_TYPE_CAST)
    && arithptr->opcode == T_CAST_WRAP)
  dom_status = tp_value_cast (…);          /* 이 한 조합만 비-force */
else
  dom_status = tp_value_cast_force (…);    /* 사용자가 쓴 명시적 CAST는 항상 이쪽 */
```
즉 **비-force는 `STRICT_TYPE_CAST`가 붙은 `T_CAST_WRAP` 전용**이고, 그 opcode는 애초에 컴파일
대상이 아니다(컴파일러의 T_CAST arm은 `opcode == T_CAST`만 받는다).

실제 사고: `expr_k_cast()`가 `tp_value_cast()`를 불러 **잘리는 CAST 전부**가 -427로 깨졌다.
BIT 한정처럼 보였으나(`cast('00001111' as bit(8))`) 실제로는 축소 VARCHAR/CHAR
(`cast('abcdef' as char(2))`, ENUM→CHAR 절단)도 같이 깨진 광범위한 회귀였다. 안 잘리는
CAST(`bit(64)` 등)는 두 모드가 같은 값을 내 정상으로 보여 증상이 좁아 보였다.

- ✅ **리뷰 체크포인트**: 커널이 인터프리트 경로를 미러링한다고 주장하면, 호출 함수 이름이 같은지가
  아니라 **인터프리트 쪽의 분기 조건 전체**(플래그·opcode)를 옮겼는지 확인할 것. 특히
  `_force` 접미사 쌍은 실패 모드가 "에러 vs 조용한 절단"으로 갈려 정상 케이스 테스트를 통과한다.
- ✅ **리뷰 체크포인트**: "잘리지 않는 입력"만 테스트하면 이 부류는 안 잡힌다. CAST 커널 검증에는
  **타깃 도메인보다 긴 입력**을 반드시 넣을 것.
- ⚠ **같은 arm의 미러링 갭 2건 (미수정, 현재는 결과 동일)**:
  ① `fetch.c`는 `REGU_VARIABLE_APPLY_COLLATION`이 서면 CAST를 **하지 않고** `pr_clone_value()` +
  `db_string_put_cs_and_collation()`만 하는데, 컴파일 쪽은 이 플래그를 검사하지 않는다.
  ② 도메인 출처가 인터프리트는 `arithptr->domain`, 커널은 `regu->domain`이다.

#### 엔진 쪽 훅은 전부 동일한 3-상태 lazy 패턴 (컴파일 실패 = 영구 인터프리터 폴백)

프로그램 상태는 `0 = untried / 1 = active / 2 = disabled`이고, 컴파일에 실패하면 `state = 2`로
두어 이후 영구히 인터프리터로 떨어진다(재시도 없음). 훅 위치는
`query_evaluator.c:2964-2976`(scan filter, `expr_scan_pred_compile`/`expr_scan_pred_eval`),
`query_opfunc.c:493-517`(프로젝션 `qdata_valptr_prog_ensure`), `query_aggregate.cpp:1074-1078`
(집계 operand), `px_scan_result_handler.cpp:1971-1989`(병렬 BUILDVALUE), 해제는
`query_executor.c:1784`(scan_prog)와 `:2303`(operand_prog) 두 곳, 덤프는
`query_dump.c:3761-3821`이다. 단 예외가 하나 있다 — 호스트변수 도메인 시그니처가 어긋나면
(`expr_prog_signature_ok`) `state`를 0으로 되돌려 **1회 재컴파일**한다(`query_opfunc.c:507-513`,
`px_scan_result_handler.cpp:1978-1986`).
- ✅ **리뷰 체크포인트**: 새 훅이 추가되면 실패→state=2 영구 폴백인지, 시그니처 불일치→state=0 1회 재컴파일인지 두 전이를 구분해 보고, `query_executor.c`의 해제 경로가 짝을 이루는지 확인할 것.

#### 컴파일 산출물 캐리어 필드는 전부 `void*`라 XASL 헤더에 의존이 생기지 않는다

`regu_var.hpp`의 `void *eval_prog` / `int *eval_prog_idx` / `int eval_prog_state`,
`xasl_aggregate.hpp`의 `void *operand_prog` / `operand_prog_idx` / `operand_prog_state` /
`operand_prog_base` / `void *acc_kernel` / `void *sum_state`, `xasl_predicate.hpp`의
`void *scan_prog` / `int scan_prog_state`가 모두 `void*`로 선언되어 세 헤더가 `expr_compile.h`를
include하지 않는다. 주석에 "server-side runtime state, never serialized"가 명시돼 있듯 직렬화
대상이 아니다.
- ✅ **리뷰 체크포인트**: 캐리어 필드를 구체 타입으로 바꾸는 변경이 오면 XASL 헤더 3종에 새 헤더 의존이 생기는지, 직렬화(`xasl_to_stream`/`stream_to_xasl`)에 실려 들어가지 않는지 확인할 것.

#### expr_compile.c는 엔진 표준 할당자를 쓰지 않아 restrack 가시성 밖이다

`expr_compile.c`에는 `db_private_alloc` 호출이 0회이고 raw `malloc` 15회, `posix_memalign`
1회(slot 배열 캐시라인 정렬)를 쓴다. 즉 이 모듈의 할당은 엔진 자원 추적기(restrack)가 잡아주지
않으므로 누수·이중해제를 자동 검출에 기댈 수 없다.
develop `2d925cb86`(머지본) 재확인 2026-10-28: `db_private_alloc` 0곳·raw `malloc` 20곳·`posix_memalign` 0곳 — slot 배열은
`cub_aligned_alloc ()`(:5383)로 잡고 `memory_wrapper.hpp` 를 마지막(:59)에 include 하므로, SERVER_MODE 에서는 memmon 이 이 파일의 할당을
파일:줄로 집계한다(래퍼 규칙은 위 「XASL clone 보관·폐기와 clear 표시 규칙」 절의 메모리 래퍼). — 정소희(.50) 2026-10-28
- ✅ **리뷰 체크포인트**: 엔진 코드에서 raw malloc/posix_memalign을 쓰는 신규 모듈은 (a) 왜 `db_private_alloc`이 아닌지 근거, (b) 해제 경로가 전부 짝지어졌는지를 수동으로 대조할 것.

#### 컴파일된 경로는 엔진 인터프리터로 역방향 재진입한다 (단방향 호출이 아님)

`expr_compile.c`는 폴백 스텝과 미커버 술어 항에서 `fetch_peek_dbval`(4곳) /
`fetch_peek_arith`(3곳) / `eval_pred`·`eval_pred_comp0/1/3`(20여 곳, 상당수는 미러링 설명 주석)
계열을 다시 호출한다. 대표 지점은 `expr_compile.c:1012`(comp 리프)과
`:1031-1035`(`expr_k_fallback`)이다. 따라서 컴파일된 경로 안에서도 인터프리터의 peek 수명(빌린
포인터)과 thread/스캔 컨텍스트 전제가 그대로 적용된다.
- ✅ **리뷰 체크포인트**: 재진입 지점마다 peek 반환값을 컴파일 프로그램 슬롯에 저장·재사용하며 수명을 넘기지 않는지 확인할 것.

#### 컴파일 시점과 수명: XASL clone 첫 실행 lazy, decache 시 해제

프로그램은 **XASL clone의 첫 실행 시점에 lazy로** 컴파일된다 — 호스트 변수 타입이 확정된 뒤여야
한다는 게 설계의 핵심 제약이다. 술어 프로그램(`pred_root->scan_prog`)은 클론당 1회 지연 생성되고,
해제는 `qexec_clear_pred()`의 `is_final || XASL_IS_FLAGED (xasl_p, XASL_DECACHE_CLONE)` 분기에서만
한다(브랜치 query_executor.c:1784, 주석: "a clone kept cached keeps its compiled tree"). 캐시에
남는 클론은 컴파일 트리를 유지하는 게 의도된 동작이다. clone 이 아닌 트리(`max_plan_cache_clones=0`·원샷·px 워커)가 프로그램까지
놓는 2패스 규칙은 위 「XASL clone 보관·폐기와 clear 표시 규칙」 절. — 정소희(.50) 2026-10-28
- ✅ **리뷰 체크포인트**: 컴파일 산출물 해제가 clone decache / `qexec_clear_pred(is_final||DECACHE)` 경로에 빠짐없이 걸려 있는지, 호스트변수 타입이 바뀐 재실행에서 옛 프로그램이 재사용되지 않는지 확인할 것.

#### 안전장치는 프로그램 전체 포기가 아니라 노드 단위 폴백(`k_fallback`)

컴파일 화이트리스트 밖 노드는 프로그램을 통째로 버리지 않고 `expr_k_fallback`
(`expr_compile.c:1031`) 스텝이 기존 `fetch_peek_dbval` 경로를 호출한다. 프로젝션에서는 커버되지
않는 컬럼의 `eval_prog_idx` 항목을 −1로 두어 그 컬럼만 인터프리트로 돌린다(`regu_var.hpp` 주석).
술어도 같은 모델로 미커버 항을 interp 리프(`eval_pred_comp0`/`eval_pred`)로 항 단위 폴백한다.
온오프 시스템 파라미터 게이트는 두지 않기로 결정됐다.
- ✅ **리뷰 체크포인트**: 새 노드 타입을 화이트리스트에 넣을 때 폴백 스텝이 여전히 결과 슬롯·도메인 규약을 컴파일 스텝과 동일하게 지키는지 확인할 것.

#### cell-0 인코딩 크래시: `EXPR_ARG_ENCODE`는 1-based여야 한다

커밋1에 잠복해 있던 크래시로, materialize 단계의 NULL 가드가 cell 0을 미변환 상태로 통과시켜
커널이 NULL을 역참조하고 cub_server가 죽었다(재현식 `sum(b+b)`, BUILDVALUE 플랜). 원인은 인자
인코딩이 0을 유효 인덱스와 '미설정' sentinel로 동시에 쓴 것이고, 현재 브랜치 소스는
`#define EXPR_ARG_ENCODE(cell_idx) ((DB_VALUE **) (intptr_t) ((cell_idx) + 1))`
(`expr_compile.c:63`)로 1-based다.
- ✅ **리뷰 체크포인트**: 인덱스 인코딩에 0을 sentinel과 유효값으로 겸용하는 곳이 없는지, materialize/NULL 가드가 모든 cell을 빠짐없이 변환하는지 확인할 것.

#### Codex 봇 P1 2건: 서브쿼리 TYPE_CONSTANT 배선 금지, SA_MODE 집계 필드 미초기화

커밋 `a045e6c88`("review: exclude linked-subquery constants; init SA aggregate fields")이 두 건을
함께 고쳤다. ① 서브쿼리 결과가 담기는 `TYPE_CONSTANT`를 컴파일 타임 wired 상수로 배선하면 실행
시 채워지는 값을 반영하지 못하므로 컴파일 대상에서 제외했다. ② SA_MODE 경로에서 집계 관련 필드가
초기화되지 않은 채 사용되어 `regu_init`을 추가했다.
- ✅ **리뷰 체크포인트**: `TYPE_CONSTANT`를 '값이 고정된 상수'로 취급하는 코드가 서브쿼리/외부 참조 유래 상수까지 삼키지 않는지, 서버 모드에서만 초기화되는 필드가 SA_MODE(csql -S, loaddb)에도 초기화되는지 확인할 것.

#### NUMERIC 중간 도메인은 컴파일 시점 고정 — 정합 기준은 TPC-H 22종 결과 byte 동일

NUMERIC 연산의 중간 도메인(정밀도/스케일)을 컴파일 시점에 확정하는 설계라 인터프리트 경로와 중간
도메인이 어긋나면 결과가 미세하게 달라질 수 있다. 그래서 정합 판정을 '값 근사'가 아니라 **TPC-H
22종 결과 byte 동일**로 잡았고(`/home/cubrid/dev/q22_pass.sh`,
`/home/cubrid/dev/q22_compiled/`·`q22_develop/`), 불일치 패턴이 나오면 그 패턴을 폴백시키는
방침이다. 22/22 byte 동일이 여러 차례 재검증됐다.
- ✅ **리뷰 체크포인트**: NUMERIC이 섞인 식의 중간 도메인 결정 로직을 바꿨다면 22종 byte 동일 재검증 없이는 통과시키지 말 것.

#### P1(식 스텝 엔진)만으로는 이득이 안 난다 — 지배 비용은 operand당 `pr_clone_value`와 행당 `qdata_add_dbval`

커밋1만으로 Q1은 중립(−2.6%)이었고, 게다가 BUILDLIST의 operand가 `TYPE_CONSTANT`라 wired-only
허용이 없어 사실상 no-op 측정이었다. 남는 지배 비용은 ① operand마다 `pr_clone_value`(Q1 기준
7회/행, db_values 벡터로) ② accumulator 가산이 행마다 다시 `qdata_add_dbval`을 타는 것(집계
8개/행)이었다. 그래서 P3(accumulate 타입 커널 + 포인터 직결)가 본게임이었고, acc 커널
4종(generic/sum_bigint/sum_double/sum_numeric) + `acc_kernel` 필드 + resolve + 스플라이스로 Q1
31.87→25.58s(−19.7%, byte 동일)를 얻었다(WIP `8580b0466`).
- ✅ **리뷰 체크포인트**: 집계 경로 변경 시 커널이 붙었는데도 operand 복사(`pr_clone_value`)나 행당 `qdata_add_dbval`이 남아 이득을 상쇄하지 않는지 확인할 것.

#### P1 빠른 개선 2가지: 프롤로그 리터럴 coerce 승격, 에필로그 coerce 스킵

① 리터럴 상수를 프롤로그에서 1회만 coerce한다(예: `1 - l_discount`의 INT 1이 행마다 numeric으로
변환되던 것을 컴파일 타임으로 승격). ② 결과 도메인이 이미 일치하면 에필로그 coerce를 스킵한다 —
INT/BIGINT/DOUBLE은 정적 판정 가능, NUMERIC은 제외. `tp_value_cast`가 동일 타입이면 즉시
리턴한다는 점은 실측 검증됐으므로 스킵 이득은 호출 오버헤드 제거 수준이다.
- ✅ **리뷰 체크포인트**: 상수 피연산자가 행당 변환되는 자리가 남았는지, 에필로그 coerce 스킵 조건이 NUMERIC까지 잘못 포함하지 않는지 확인할 것.

#### 커밋2 범위: CASE/IF 지연 분기, 3치 Kleene 비교, T_PREDICATE, IFNULL/COALESCE

커밋 `04ebb8706`("commit2 WIP: CASE-family and comparison-predicate kernels")에서 CASE/IF의
**지연 분기**(선택되지 않은 분기를 평가하지 않는 가드 패턴), 비교 6종의 3치 Kleene 논리,
T_PREDICATE, IFNULL/COALESCE를 지원했다. 소스에도 규약이 주석으로 남아 있다 —
`expr_compile.c:621`("a NULL side is V_UNKNOWN before any comparison"), `:834`("Kleene AND with
immediate exit on V_FALSE/V_ERROR"), `:927`("V_FALSE and V_UNKNOWN both select the ELSE side, as
in fetch_peek_arith ()"). TPC-H 시간은 예상대로 중립인데 q8/q12의 CASE 식이 스캔으로 이동해
프로젝션 훅 영역에 속하기 때문이다.
- ✅ **리뷰 체크포인트**: CASE/IF 스텝이 미선택 분기를 평가하지 않는지(부작용·에러 발생 차이), 비교의 NULL 처리가 인터프리트 경로와 동일한 3치 논리인지 확인할 것.

#### 스캔 필터 술어 컴파일의 2대 함정: TYPE_POS_VALUE 자동 파라미터화, DATE 리프 부재

커밋 `99cf8d90b`("compile scan-filter predicates once per clone")은 PRED_EXPR → 컴파일 술어
트리를 클론당 1회 생성하고 (타입×연산자) 리프로 디스패치하며, 호스트변수 쪽만 런타임 타입 가드를
둔다. 1차 시도에서 걸린 함정 둘: ① **자동 파라미터화된 리터럴은 `TYPE_POS_VALUE`**라서 이를
제외하면 술어 커버리지가 전멸한다, ② **DATE 리프가 없으면 q12가 +10% 순회귀** — 폴백 오버헤드가
이득을 넘긴다. 미커버 항은 interp 리프(`eval_pred_comp0`/`eval_pred`)로 항 단위 폴백하며, 소스
주석에도 "IS NULL / EXISTS / NULLSAFE / set and list relations keep eval_pred ()"
(`expr_compile.c:1357`), "linked subqueries evaluate through eval_pred_comp3 (); interpreted"
(`:1363`)로 남아 있다.
- ✅ **리뷰 체크포인트**: 술어에 새 타입/연산자를 넣을 때 (타입×연산자) 조합에 구멍이 생겨 자주 쓰이는 술어가 폴백으로 떨어지지 않는지 확인할 것 — 부분 커버리지는 오히려 회귀를 만든다.

#### p2 백로그 4커밋: EXTRACT/NULLIF/DECODE, px BUILDVALUE_OPT 훅, exec-prologue, NUMERIC fixed64

`c009c3c5e`(LIKE) 이후 ff-머지된 4커밋: `05a792536`(EXTRACT over TIME/DATETIME/TIMESTAMP +
NULLIF/DECODE, TORDER 술어 포함), `33687714a`(px BUILDVALUE_OPT 훅 — 병렬 실행 경로의 공백 해소),
`221a3a11e`(**exec-prologue = 호스트변수 관련 준비를 실행당 1회**로), `dcc4c98d2`(NUMERIC 곱셈
single-word/fixed64 경로). 검증은 22/22 byte ×4패스, demodb 벤치 md5 5/5 ×2. TPC-H는 중립이나
demodb 합성벤치(GROUP BY 없는 형태)에서 Q1 −29% / Q2 −15%로 px 공백 해소가 실증됐다.
- ✅ **리뷰 체크포인트**: exec-prologue에 올린 작업이 정말 실행당 불변인지(호스트변수 재바인딩·재실행 시 갱신되는지), NUMERIC fixed64 경로가 오버플로/스케일 경계에서 기존 경로와 결과가 같은지 확인할 것.

#### 감사 잔여분: 죽은 필드 arg3p, `EXPR_BUILD_CTX` 20KB 스택 프레임, px gather alloc 실패

커밋 `3dad3ba82`("audit leftovers: dead step field, oversized stack frame, alloc check")에서 ①
죽은 필드 `arg3p` 제거, ② `EXPR_BUILD_CTX`를 약 20KB 스택 프레임에서 힙으로 이전, ③ px gather
버퍼 alloc 실패 시 size=0으로 자가치유하도록 수정했다. 한편 ALLOC-08(문자열 CAST 결과 슬롯)은
재검토 결과 per-row clear + `prog_free` 시 슬롯 클리어로 인터프리트 경로와 동일한 소유권 모델이라
조치 불요로 판정됐다.
- ✅ **리뷰 체크포인트**: 빌드/컴파일 컨텍스트 구조체를 수 KB 이상 스택에 잡지 말 것, 가변 길이 결과 슬롯은 per-row clear + prog_free 클리어 규약을 지키는지 확인할 것.

#### px 미완 과제 3건 — acc 커널 배선 시 `write_finalize` 앞에 `qdata_numeric_sum_flush`가 선행돼야 한다

남은 병렬 실행 과제: ① acc 커널을 px에 배선하려면 `result_handler<>::write_finalize`(원 메모
px_scan_result_handler.cpp:342; develop에서는 :361 — 행 번호 확인 필요) **앞에**
`qdata_numeric_sum_flush`(브랜치 query_aggregate.cpp:644)가 선행돼야 한다 — NUMERIC 누산기의
지연 캐리를 비워야 부분 결과가 올바르다. ② px가 thread_local을 반복 조회해 ~2.8%를 소모하므로
핸들러에 ctx를 전달하는 구조 개편이 필요하다. ③ px 래치/gather 경합(q21, q18 84s)은 설계 논의가
필요하다.
- ✅ **리뷰 체크포인트**: px 부분 집계 결과를 내보내는 자리에서 NUMERIC 누산기 flush가 선행하는지, thread_local 조회가 행당/호출당 반복되지 않는지 확인할 것.

#### 지연 캐리(`sum_state`)는 value 대신 pending sum을 들고 있다 — 모든 소비자가 flush 후 읽어야 한다

CBRD-27178의 지연 캐리 NUMERIC 누산이 브랜치에 통합돼 `xasl_aggregate.hpp`에 `void *sum_state`가
추가됐고, 주석에 규약이 명시돼 있다 — "While non-NULL it holds the pending sum INSTEAD of value;
every consumer of value materializes it first through `qdata_numeric_sum_flush ()` (finalize,
accumulator merge, hash spill, clear)". 실제로 브랜치 `query_aggregate.cpp:214`(merge),
`:791`/`:832`, `:1803`(finalize), `:2947`/`:3024`(hash spill·clear)에서 flush가 호출된다. 필드가
`curr_cnt` 옆에 배치된 것도 acc 커널이 value/curr_cnt/sum_state를 한 캐시라인에서 읽게 하려는
의도다.
- ✅ **리뷰 체크포인트**: `accumulator.value`를 새로 읽는 코드를 추가하면 그 앞에 `qdata_numeric_sum_flush`가 있는지 반드시 확인할 것.

#### 디버그 빌드 restrack abort — 컴파일된 집계 피연산자의 에러 이탈 경로가 1순위 용의자

PR#7658 head(`dc2a93b4e`, 로컬 미보유)의 `/run all`에서 cub_server가
`src/base/resource_tracker.hpp:455`의 `assert (cond)`(restrack_assert 본체)로 반복 abort했다 —
test_medium 608실패 / test_sql 433실패 / test_shell 199실패 + core 87개. 첫 abort 지점이
`_07_aggregate_functions/_02_var_pop/cases/example.sql` 직전인데 var_pop 계열은 CHAR/BIT 등
비수치 컬럼을 집계해 **타입 에러를 유발**하는 케이스다. 1순위 가설은 컴파일된 집계 피연산자
프로그램이 에러로 이탈할 때 page fix나 추적 할당을 해제하지 않고 빠져나간다는 것이며, 같은 시기
타 PR 기준선은 전부 녹색이라 환경 탓이 아니다.
- ✅ **리뷰 체크포인트**: 식/술어 커널의 **에러 리턴 경로**마다 그 시점까지 잡은 page fix·추적 할당이 해제되는지 한 줄씩 대조할 것 — 정상 경로만 보면 놓친다.

#### 컴파일 여부·폴백 판정은 추측하지 말고 `;trace`의 EXPR_COMPILE 덤프로 확인한다

브랜치의 `query_dump.c`가 `;trace`에 컴파일 상태를 찍는다 — `"EXPR_COMPILE (aggregate operands):
active / interpreted (not covered)"`(`:3765`, `:3769`), `"EXPR_COMPILE (data filter):
active|interpreted"`(`:3793`), 프로젝션은 `"EXPR_COMPILE (%s): active, columns covered %d/%d"`
(`:3819`)로 커버 컬럼 수까지 나온다. 누수 실증도 완료돼 RECOMPILE 400회 반복에서 RSS가 안정이었다.
- ✅ **리뷰 체크포인트**: '이 식이 컴파일됐다/폴백했다'는 주장은 `;trace` 덤프 근거를 요구할 것, 재컴파일 반복에서 RSS 증가가 없는지 회귀 확인할 것.

#### `NULLIF(expr, NULL)` 항등 래핑 A/B 기법은 p2 이후 무효화됐을 수 있다

같은 빌드에서 비컴파일 경로를 강제하려고 `NULLIF(expr, NULL)` 항등 래핑을 A/B 대조군으로
썼는데(래핑 자체 오버헤드가 있어 **상한 대조군**), p2 커밋 `05a792536`이 NULLIF/DECODE를 컴파일
지원 목록에 넣었으므로 이 래핑이 더 이상 인터프리트를 강제하지 못할 수 있다. 순정 대조는 stash +
재빌드가 정확한 방법이다(`/home/cubrid/dev/p3_verify.sh`).
- ✅ **리뷰 체크포인트**: '컴파일 off' 대조군을 만들 때 그 구문이 지금도 화이트리스트 밖인지 `;trace`로 확인할 것 — 화이트리스트가 넓어지면 옛 A/B 트릭이 조용히 무효가 된다.

#### 프로그램 상한·지연 영역·타입 가드 — 2026-09-03 리뷰 대응 후의 컴파일러 계약 (expr_compile.c, 브랜치 `65c0ea90d`)

> **지연 영역 서술은 09-08 `afeda4806`에서 점프 스텝으로 대체됐다** — 아래 "조건부 평가 — 지연 영역에서 점프 스텝으로" 절이 현재 계약. 상한·타입 가드·T_MUL 미러 항목은 유효.

[출처 .50, feature/expression-compile `4aeeae07b`→`65c0ea90d`, PR#7658 HyunukLee 리뷰 5건]

- **스텝/셀 상한 `EXPR_MAX_STEPS`(128)**: 스텝과 셀은 `expr_new_step_with_cell()`로 **함께** 확보한다(셀 먼저, 스텝 실패 시 셀 반납). 루트가
  중간에 거절되면(`expr_compile_node()` < 0) 루트 루프가 `expr_build_rewind()`로 steps/cells/cse/slots를 스냅샷으로 되감고 스텝 소유
  pred를 해제한다 — 이전에는 `cell < 0 || step == NULL` 검사 순서 때문에 커널만 바인드된 반초기화 스텝이 남아 materialize가
  `&cells[-1]`에 쓰고 커널이 NULL 역참조로 죽었다(64+ 표현식 컬럼 SIGSEGV). 상한을 넘은 루트는 fallback 스텝(인터프리트) 또는 프로그램
  전체 포기.
- **지연 영역은 이제 중첩된다**: `EXPR_STEP.region_depth`(0 = 메인 루프, n = n중 영역 안). `expr_run_region(prog,start,n,ctx,depth)`는
  자기 depth의 스텝만 실행하고 안쪽 영역은 그 소유 커널이 돈다. CASE 분기는 `region_depth+1`로 실행.
- **rhs 지연(fetch_peek_arith 단락 미러)**: 이항 산술(ADD/SUB/MUL/DIV)·NULLIF의 rhs는 lhs가 NULL이면, NVL/IFNULL/COALESCE의 rhs는
  lhs가 NULL일 때만 평가된다. 컴파일러는 rhs 서브트리에 **실패 가능 스텝**(`expr_kernel_may_fail()`: leaf_fetch·hostvar·
  coerce_numeric·nvl·extract_* 이외 전부)이 있을 때만 `expr_make_rhs_lazy()`로 그 스텝들을 한 단계 깊은 영역으로 밀고 prologue
  호이스팅을 끄고 CSE 엔트리를 버린 뒤, 노드 커널을 래퍼 `expr_k_lazy_arith / _nullif / _nvl`(영역 [t_start,t_start+t_n) 실행 후
  `step->inner` 호출)로 바꾼다. rhs가 리프/호스트변수/coerce만이면 eager 그대로(결과 동일, 호이스팅 유지) — `a + b`, `n1 * ?` 는 변화 없음,
  `a + b/c`, `l_extendedprice * (1 - l_discount)` 류는 지연. **AND/OR rhs 항**은 피연산자 스텝에 실패 가능 스텝이 있으면 술어 전체를
  거절(인터프리트)한다 — 컴파일된 술어 트리는 피연산자 지연 평가가 없다. 트레이스: `[D n] …` + 노드 줄 `lazy rhs=[a..b)`.
- **T_MUL NUMERIC 미러**: 인터프리트 `qdata_multiply_numeric_to_dbval()`은 SHORT/INT/BIGINT 쪽을 `qdata_multiply_numeric()`(coerce →
  **plain** `numeric_db_value_mul`)으로, NUMERIC×NUMERIC만 `float_numeric_db_value_mul()`로 보낸다(이 함수는 non-NUMERIC 인자를
  `ER_OBJ_INVALID_ARGUMENTS`로 거절). 컴파일러도 혼합이면 coerce 스텝 + `expr_k_mul_numeric_plain`, 순수면 `expr_k_mul_numeric`(fixed64
  fast path 포함). 예전 "곱셈은 모든 조합에서 float, raw 정수 투입" 주석은 틀렸었다(`SUM(n1 * ?)` INT 바인드가 OVERFLOW 에러).
- **타입 드리프트 가드**: 산술 커널의 `EXPR_ARITH_REQUIRE_TYPE`와 같은 검사를 비교 리프(`EXPR_PRED_CMP_LEAF(name,get,op,dbtype)` →
  어긋나면 `expr_pred_cmp_values()` generic), `R_EQ_TORDER` fast path, EXTRACT 커널(`EXPR_EXTRACT_PROLOGUE(src,dbtype)` → 행 단위
  `expr_arith_row_interp`)에 둔다. 근거: 재귀 CTE 앵커/재귀 분기 타입 불일치(`aa82c07d1`).
- **`REGU_VARIABLE_APPLY_COLLATION`** 플래그가 있는 노드는 `expr_compile_node()` 진입에서 거절 — 인터프리트는 cast 대신
  `pr_clone_value` + `db_string_put_cs_and_collation`을 한다(fetch.c T_CAST arm, `fetch_peek_dbval` 후처리).
- ✅ **리뷰 체크포인트**: 새 arm을 추가하면 ① `expr_new_step_with_cell()`만 쓰고 ② rhs가 있으면 lhs→(lhs coerce)→rhs→(rhs coerce)
  순서로 emit해 rhs 범위가 연속되게 하고 `expr_make_rhs_lazy()`를 거치고 ③ 새 커널을 `expr_kernel_may_fail()` 화이트리스트 관점에서
  분류하고 ④ 커널 이름 표(`expr_kernel_name`)에 넣을 것(빠지면 트레이스에 `?`).

### 식 컴파일(expr_compile.c) 리뷰 2차에서 확정된 사실 (.52, PR#7658 be75c0b3a 기준)

- **`TYPE_CONSTANT` 는 plan 상수가 아니다** — 다른 블록 value list 의 `dbvalptr`(fetch.c 에서 `REGU_VARIABLE_FETCH_NOT_CONST`).
  재귀 CTE 는 앵커 도메인(INTEGER) 슬롯을 count() 의 BIGINT 로 다시 채우므로, 타입을 컴파일 시점에 고정하는 코드는
  `TYPE_CONSTANT`/`TYPE_POSITION`/`TYPE_POS_VALUE` 피연산자에 런타임 타입 가드를 둬야 한다. `TYPE_ATTR_ID`·`TYPE_DBVAL` 만 고정.
- **정렬 GROUP BY 는 집계 리스트를 `memcpy` 로 차원별 복사**(`qexec_gby_init_group_dim`) — AGGREGATE_TYPE 에 런타임 소유 포인터를
  추가하면 복사 직후 초기화 + `qexec_gby_clear_group_dim` 해제를 같이 넣어야 한다(해시→정렬 하이브리드는 헤드가 이미 컴파일된 상태로 복사됨).
- **컴파일 산출물 수명은 실행당 1회**: 모든 `qexec_clear_xasl()` 호출자가 `is_final=true` 라 `XASL_DECACHE_CLONE` 조건은 dead.
  준비문 2000회 반복 벤치에서 실행당 컴파일 비용은 측정 한계 이하(1행 형상에서도 PR 이 더 빠름).
- **`eval_pred()` 의 fetch 순서**: 비교 항은 좌항 NULL 이면 우항 미fetch(R_EQ_TORDER·NULLSAFE_EQ 제외), LIKE 는 src NULL 이면 pattern/escape 미fetch,
  AND/OR 는 단락. 컴파일 경로가 이를 미러하려면 우항 스텝이 실패 가능할 때 거절/지연해야 한다.
- **디스크 NUMERIC 헤더 상수 `NUMERIC_HEADER_SIZE`(3)** 는 object_primitive.h 로 export 됨 — heap 디코드 커널과 공유.
- 인터프리터 `qdata_add_int/_bigint`·`qdata_subtract_int/_bigint` 는 wrap-then-check(UB)였고 `OR_ADD/SUB_OVERFLOW` builtin 으로 전환됨.

### 식 컴파일 후속 — 가드 태그 CSE·리터럴 값 CSE·px trace (.52, 2026-09-08, `beedad3e4` 로컬 커밋, PR#7658 미푸시)

- **CSE는 두 곳에서 새고 있었다.** ① 리터럴 CSE 키가 `&regu->value.dbval` 주소라, 플랜에 등장 위치마다 따로 있는
  `TYPE_DBVAL` 노드(`1 - disc`, `1 + tax`의 `1`)가 매번 새 셀이었다 → 그 위에 얹힌 모든 서브식이 CSE 미스.
  ② `expr_build_defer_region()`이 지연 영역의 CSE 엔트리를 `n_cse = cse_mark`로 버렸다.
  TPC-H q1 출력 리스트에서 `ep*(1-disc)`가 두 번(6스텝) 계산된 원인. 수정: 정확 타입 리터럴(SHORT/INT/BIGINT/FLOAT/DOUBLE/
  NUMERIC 동일 p,s/DATE/TIME/TIMESTAMP/DATETIME, NULL 제외)은 `EXPR_CSE_LITERAL`(opcode −3) 엔트리로 **값 비트 비교**
  공유; CSE 엔트리에 `guard` 필드(0 = 무조건 유효, n = `guards[n-1]` = (parent, lhs cell, kind) 트라이 id)를 두고
  `expr_cse_find()`는 `guard == 0 || guard == cur_guard`만 매칭. rhs 컴파일은 `expr_rhs_begin()`/`expr_rhs_end()`로
  감싸고(kind: `EXPR_GUARD_LHS_NOT_NULL` 산술·NULLIF, `EXPR_GUARD_LHS_NULL` NVL), eager로 남은 rhs의 엔트리는
  둘러싼 가드로 재태깅. 결과 q1 4스텝, root[1]의 lhs = root[0]의 결과 셀. 안전 근거: 같은 가드의 영역은 정확히 같은
  행에서 돌고 생산자가 스텝 순서상 앞. CASE 분기는 종전대로 `n_cse` 리셋(분기 간 공유 없음).
- ✅ **리뷰 체크포인트**: CSE 엔트리를 새로 만드는 arm은 `guard`를 넘겨야 한다 — 와이어드 셀(상수·호스트변수)은 0, 스텝 결과는
  `bctx->cur_guard`. 가드 테이블이 가득 차면(`expr_rhs_begin() < 0`) 노드를 거절한다.
- **float NUMERIC `+ - *`는 실질적으로 실패하지 않는다** — `float_numeric_check_overflow_and_adjust_scale()`은 정밀도 > 40이면
  스케일을 줄이고 `scale < DB_MIN_NUMERIC_SCALE(−214)`일 때만 에러, `float_numeric_round_and_pack()`도 같은 조건. 기본
  정밀도(`DB_DEFAULT_NUMERIC_PRECISION`=40) 도메인으로의 coerce는 `numeric_coerce_num_to_num()`이 값을 그대로 둔다.
  38자리 × 38자리 × 38자리도 에러 없이 값(스케일 음수)이 나온다(TC `cbrd_27215_numeric_eager_rhs`). 따라서 lazy 영역의
  실질 효용은 나눗셈·정수 오버플로·CAST 쪽이다. "오버플로 불가 증명으로 eager 전환" 안은 서버측 컬럼 참조가 `TYPE_CONSTANT`
  (드리프트 가능)라 채택하지 않았다.
- **px 실행의 `;trace`에는 EXPR_COMPILE 절이 없었다** — 프로그램은 워커 클론 소유·해제라 코디네이터 XASL은 state 0.
  수정: `px_scan_task.cpp`의 on_trace 블록(`merge_xasl_tree` 직후, `qexec_clear_xasl` 전)에서
  `trace_handler::add_expr_compile_dump(m_xasl)` → `open_memstream` + `qdump_print_expr_compile_text(fp, xasl, 0, " [px worker]")`
  (query_dump.c에서 export, tag 인자 추가) → 첫 워커 것만 보관 → `accumulative_trace_storage::add_stats`가 복사 →
  `dump_stats_text`가 "(parallel workers …)" 줄 아래 같은 indent로 출력, JSON은 `expr_compile` 문자열.
  워커 프로그램 포인터를 코디네이터로 옮기는 방식은 불가 — 셀이 워커 클론 메모리(`dbvalptr`)에 배선돼 있어 클론 해제 후 dangling.
- ✅ **리뷰 체크포인트**: 병렬 플랜의 컴파일 여부 판정은 `[px worker]` 태그 절로 한다. 절이 없으면 워커가 0행이었거나 trace off.

### 스캔 필터 확장 — 피연산자 스텝 컴파일·리터럴 고정·필터→소비자 공유 (.52, 2026-09-08, `f97766b6f`)

- **필터 트리가 프로그램을 소유한다**: `expr_scan_pred_compile(thread, pr, vd)`(vd 인자 추가)가 `EXPR_BUILD_CTX`를 만들어
  `expr_scan_pred_build(bctx, …, shareable)`로 트리를 짓고, 비교 리프의 산술 쪽은 `expr_scan_side_compile()`이
  `expr_compile_node()`로 컴파일한 뒤 `expr_build_defer_region()`으로 **리프별 지연 영역**(가드 `EXPR_GUARD_SCAN_SIDE`,
  키 `-(++scan_side_seq)` → 리프 간 CSE 없음)으로 만든다. `expr_prog_finish(bctx, roots, n_roots, vd, extra_pred)`가
  compile_roots_impl에서 분리돼 루트 0개 프로그램을 만들고 `expr_pred_materialize(pred, prog, remap)`로 리프의
  `lhs/rhs_start`를 remap한다. 평가는 `expr_scan_pred_eval()` → `expr_prog_prepare()`(프롤로그만) → 리프에서
  `expr_scan_side_value()`가 `expr_run_region(depth 1)` 또는 기존 fetch. 해제 `expr_scan_pred_free()`가 prog·share 해제.
- **리터럴 고정(`rhs_pinned`/`pinned_rhs`)**: `t1 != t2`이고 우항이 non-NULL `TYPE_DBVAL`이면 `eval_value_rel_cmp()`의
  상수측 규칙(수치×수치 & `tp_more_general_type(t1,t2) > 0` → `tp_domain_resolve_default(t1)`; 날짜형 vs 문자열 → 좌항 날짜형)을
  컴파일 시 `tp_value_coerce()`로 1회 적용, `fetched2 = &pinned_rhs`. 해석 경로는 첫 행에 리터럴 DB_VALUE를 **in-place**로 바꾸는데
  그 노드는 등장마다 별개라 관측 차이 없음. 좌항이 덜 일반적(INT vs NUMERIC 리터럴)·문자열 vs 수치는 종전대로 해석.
- **공유 레지스트리**: `EXPR_PRED.share[]`(regu, slot) — `expr_scan_pred_share_build()`가 AND/NOT 경로(`shareable` 전파:
  AND 자식·NOT 자식은 유지, OR 자식은 false)의 리프에서 컴파일된 **슬롯 소유 노드**(`bctx->node_cells[]`에 기록, `out != NULL`)만
  등록. 소비자: `expr_prog_compile_roots(…, share_spec)`에 `ACCESS_SPEC_TYPE*`를 넘기면 `expr_share_attach()`가
  `where_pred->scan_prog`(state 1, n_share>0)를 붙이고, `expr_compile_node()` 래퍼가 INARITH 노드마다 `expr_share_find()`
  → `expr_share_same()`(구조 비교; `TYPE_CONSTANT`↔`TYPE_ATTR_ID`는 `expr_share_slot_attr()`이 spec의
  `cls_regu_list_pred/rest`에서 `vfetch_to == dbvalptr`인 ATTR_ID의 id로 대응)로 히트하면 필터 슬롯 주소로 **와이어드 셀**
  (`cell_shared[]`, `prog->n_shared`). `only_compute_roots`의 has_compute와 `qdata_valptr_prog_compile`의 `n_compute==0` 폐기
  조건이 shared를 계산으로 인정.
- **spec 전달**: 캐리어 필드 `valptr_list_node.eval_prog_share_spec`, `aggregate_list_node.operand_prog_share_spec`(헤드).
  `qexec_set_expr_share_spec(xasl, spec)`(query_executor.c, export)이 `xasl->spec_list == spec && spec->next == NULL &&
  scan_ptr == NULL && TARGET_CLASS && where_pred` 일 때 BUILDLIST→`outptr_list`, BUILDVALUE→`agg_list`에 세팅. 호출:
  `qexec_open_scan()` 진입부, px `px_scan_task.cpp` 클론 셋업(`m_scan_id` 직후). **BUILDVALUE의 outptr_list는 제외**(스캔 후
  평가라 마지막 행 값이 됨).
- ✅ **리뷰 체크포인트**: 공유 셀의 유효성은 "통과 행은 AND/NOT 경로 리프를 전부 평가했다"에만 기댄다 — 필터를 우회해 행이 소비자에
  도달하는 경로(예: where_pred가 key filter로 옮겨진 커버링 인덱스)가 생기면 `qexec_set_expr_share_spec` 조건을 다시 봐야 한다.
  검증: 이전 head와 54문장 결과·에러 위치 동일, TPC-H q1/q6/q14/q19 동일(상수는 자동 파라미터화돼 필터 프로그램은 비어 있음).
- **공유 적중은 칸 하나와 `n_shared` 하나를 짝으로 만든다 — `37182deba` 까지 되감기는 그 짝을 몰랐고, PR#8469(develop `52adc0eca`, 2026-11-12)부터 함께 되돌린다** (.51, develop `37182deba`, 2026-11-10 — CBRD-27994):
  - `expr_compile_node_arith ()`(expr_compile.c:5325-5339)가 필터 등록부에서 같은 식을 찾으면 `expr_new_cell (…, EXPR_CSRC_SHARE, …)` 로 필터 결과 슬롯에 이은 칸 1개를 만들고 `cell_shared[cell] = true`·`bctx->n_shared++` 한다. `EXPR_CSRC_SHARE` 칸을 만드는 자리는 여기 하나다(grep). `expr_prog_finish ()`(:6482)가 `prog->n_shared = bctx->n_shared` 로 옮긴다(:6495).
  - `expr_build_mark ()`·`expr_build_rewind ()`(:2043-2083)는 steps·cells·cse·slots·guards·node_cells·cur_guard·in_branch 만 기록·복원한다. `n_cells` 가 줄어드는 자리는 되감기 하나이고, 호출자는 루트 거절(`expr_prog_compile_roots_impl ()` :6679)·하위 트리(`expr_compile_node ()` :4751)·필터 쪽(`expr_scan_side_compile ()` :2830 — 공유 칸이 생기지 않음) 셋.
  - 그래서 공유 적중 뒤 그 식이 거절되면 `n_shared` 가 남고(칸 수보다 클 수 있다), 같은 번호로 다시 만든 칸이 낡은 `cell_shared` 표시를 물려받는다 — `only_compute_roots` 가 fetch·VALUE 만 하는 루트를 계산으로 본다(:6660).
  - 이미지 리더 `expr_image_get_prog ()`(:8642)는 `n_shared` 를 `[0, n_cells]` 로 읽어(:8665) 어긋남을 거절한다. 투영 목록 이미지(`expr_valptr_prog_image_at_generation ()`)와 집계 피연산자 이미지(`expr_agg_prog_image_at_generation ()`)가 같은 빌드 코드를 쓰므로 둘 다 해당 — debug 는 서버 대조 assert(`expr_valptr_prog_settle ()` :9156, `expr_agg_prog_settle ()`), release 는 그 목록을 해석 실행으로 둔다(결과는 같다).
  - 식 컴파일 절은 csql `;plan detail` 세션의 CS 트레이스에만 찍힌다(`qdump_print_expr_compile_text ()` — `trace_plan_detail`), SA 의 SHOW TRACE 는 NULL.
  - ✅ **리뷰 체크포인트**: 빌드 문맥(`EXPR_BUILD_CTX`)에 카운터·표시를 더하는 변경은 `expr_build_mark ()`/`expr_build_rewind ()` 가 그것도 되감는지 본다 — 결함은 §3(CBRD-27994, 해소됨). — 정소희(.52) 2026-11-10
- **필터의 공유 목록(`EXPR_PRED.share[]`)은 공유 가능한 노드마다 한 줄이라, 줄 수가 프로그램 칸 수를 넘을 수 있다** (.51, develop `a7f220d5d` debug SA gdb, 2026-11-12 — CBRD-28049):
  - `expr_scan_pred_share_build ()` 는 `node_cells[]` 의 shareable·슬롯 소유 노드를 모두 등록한다. CSE 가 같은 식의 두 노드에 한 칸을 주면(`CASE x WHEN x` 의 x — `expr_cse_find ()`, 교환 짝 `a+b`/`b+a` — `expr_cse_find_commuted ()`) 두 줄이 같은 칸·슬롯을 가리킨다. 예: x = `CAST(CAST(t0.c0 AS BIGINT) AS DOUBLE)` 이면 node_cells 5(칸 1,2,1,2,3), 프로그램 칸 4.
  - ✅ **리뷰 체크포인트**: 이미지 리더의 공유 목록 상한은 칸 수가 아니라 쓰는 쪽 `node_cells[]` 크기(`EXPR_MAX_STEPS`)다 — 칸 수로 읽던 결함은 §3(CBRD-28049). — 정소희(.51) 2026-11-12

### 조건부 평가 — 지연 영역에서 점프 스텝으로 (.52, 2026-09-08, `afeda4806`; 09-03 절의 "지연 영역" 서술을 대체)

- **단일 루프 `expr_run_range(prog, start, end, ctx)`**: `steps[i].kernel()`이 `EXPR_JUMPED`(=1)를 돌려주면 `i = ctx->jump`, 아니면 `i++`.
  `expr_prog_eval()`은 `[row_start, n_steps)`를, 스캔 필터 리프는 자기 피연산자 구간을 같은 함수로 돈다. 점프는 **앞으로만** 간다.
- **스텝 필드**: `t_start/t_n/f_start/f_n/deferred/region_depth/inner` 삭제, `jump_to`(구간 경계 인덱스)·`alias_of`(결과 슬롯을 빌려 올
  스텝 인덱스) 추가. `expr_prog_finish()`의 alias 패스가 `steps[i].out = steps[alias_of].out`으로 슬롯을 공유시킨다.
- **점프 커널**: `expr_k_jump_null_arith / _nullif`(lhs NULL → `alias_of` 슬롯을 NULL로 발행, `jump_to`로), `expr_k_jump_notnull_nvl`
  (lhs non-NULL → lhs 발행, rhs 구간 건너뜀), `expr_k_case_branch`(`step->pred` 평가, TRUE 아니면 ELSE 시작으로), `expr_k_jump`(무조건),
  `expr_k_case_pub_select / _cast`(분기 결과를 공통 슬롯으로 발행). trace 표기 `jump_null c0 -> c4 (slot) (slot of [2]) else -> [3]`.
- **끼워 넣기 `expr_build_insert_step(bctx, pos, kernel, cell)`**: 산술 arm은 자식을 다 emit한 뒤 rhs 시작 위치에 검사 스텝을 끼운다.
  기존 스텝의 인덱스가 밀리므로 `jump_to`는 **`> pos`**일 때만 +1(`== pos`는 "끼운 스텝 앞까지" 경계라 끼운 스텝을 포함해야 함),
  `alias_of`는 **`>= pos`**면 +1(밀려난 스텝 자신). 이 둘을 같은 규칙으로 하면 바깥 산술의 NULL 점프가 안쪽 산술의 검사 스텝을 뛰어넘는다
  — `(a*(1-b))*(1+c)`, a NULL 행에서 실측. TC `cbrd_27215_lazy_chain`. P/E/행 재배열 뒤 `jump_to`·`alias_of`를 remap, 배열 끝을 넘는
  `jump_to`는 `n_steps`.
- **CASE 배치**: `case_branch(pred, jump_to=ELSE)` / THEN 스텝 / `case_pub(alias 없음, 슬롯 소유)` / `jump(jump_to=END)` / ELSE 스텝 /
  `case_pub(alias_of=THEN pub)`. 분기 안 CASE 중첩 거절(`in_branch`)은 그대로.
- **가드 CSE와의 관계**: 가드 id 트라이(`parent, lhs cell, kind`)는 그대로다 — 가드는 "이 구간이 도는 조건"이지 실행 방식이 아니므로
  점프 모델에서도 같은 가드 아래 rhs만 재사용한다. `n_compute`는 점프 스텝을 세지 않는다(Q1: `steps: 6 … compute: 4`).
- **검증**: 이전 head 대비 54+12문장 결과·에러 위치 동일, TPC-H q1/q6/q14/q19 동일, CTP `cbrd_27215_*` 14/14 + `lazy_chain`.

### 식 컴파일 머지본 재확인 — 호이스팅 오류 순서·점프 경계·호스트 변수 키·도메인 해석 (.52 2026-09-16 → develop `2d925cb86` 재확인 2026-10-28)

> PR#7658 은 [CBRD-27215] `b8199438e`(2026-10-16)로 머지됐다. 아래 넷은 브랜치(`2628b943d`~`9a13c297d`) 시절 확인한 사실을 develop 에서 다시
> 본 것 — 넷째는 머지본이 다른 방식이라 develop 기준으로 고쳐 썼다.

- **실패 가능 스텝의 호이스팅 조건은 "메인 루프 + 앞에 실패 가능한 행 스텝 없음"** (.52, `9a13c297d`, 2026-09-16; develop expr_compile.c:1812-1853
  재확인): 끌어올린 스텝은 첫 행의 모든 행 스텝보다 먼저 돌므로 `select cast(s as int), 1 / ?`(`'abc'`, 0)에서 두 오류 중 해석 경로가 먼저 내는
  것(cast)을 유지하려면 뒤의 `1/?` 를 행 루프에 남겨야 한다. `expr_step_hoist ()` 가 빌드 순서상 앞 스텝을 `expr_step_is_fallible ()`(:2015)로
  검사하고, 실패 가능 스텝은 가드된 rhs(`cur_guard != 0`)와 CASE 분기 안에서는 끌어올리지 않는다. A/B(develop `519cc1a43` SA 모드) 오류 순서
  프로브 6건 byte 동일, TC `cbrd_27215_hoist_chain` h8~h13. — 정소희(.50) 2026-10-28
- **점프 경계는 `remap[]` 이 아니라 `remap_boundary[]`(그 위치 이후의 첫 행 스텝)로 되메운다** (.52, `2628b943d`, 2026-09-16; develop
  expr_compile.c:5445-5475 재확인): lazy 노드의 NULL 검사 점프가 프롤로그로 올라간 스텝(E 프롤로그의 호스트 변수 읽기)을 가리키면 행 루프가 뒤로
  뛰어 무한 루프 — `a + (? + 1), (? - 1) * n` 은 그 앞 head `68909640f` 에서도 재현된 기존 결함이었다(머지본 주석이 같은 예를 든다).
  — 정소희(.50) 2026-10-28
- **호스트 변수는 위치로 키가 잡힌다 — 값 공유 대상이 아니다** (.52, 2026-09-16 trace 실측; develop `2d925cb86` 재확인): `sum(a*?), sum(a*?)` 는
  셀 두 개 — CSE 키가 `(TYPE_POS_VALUE, 값 인덱스)` 다(expr_compile.c:4559·:4575, 공유 비교 :1719-1720). 리터럴 값 공유(`expr_literal_same ()`,
  :2190)는 NUMERIC 에서 `DB_VALUE_NUMERIC_IS_VALUE_NEGATIVE` 도 비교해야 한다(:2210-2218) — 빠뜨리면 `n * 1.5` 와 `n * -1.5` 가 한 셀(전체 CTP 로
  발견, TC `cbrd_27215_literal_sign`). — 정소희(.50) 2026-10-28
- **호스트 변수가 든 투영·필터의 도메인은 실행 전 resolve_domains 게이트가 정하고, 프로그램은 그 뒤에 lazy 컴파일된다** (develop `2d925cb86`
  정적 확인 2026-10-28 — .52 `2628b943d` 의 브랜치 사실을 머지본 기준으로 고쳐 씀): 컴파일러는 값이 타입을 정하는 노드를 `DB_TYPE_VARIABLE` 로
  두고, `qexec_resolve_domains ()`(query_executor.c:18354-18356, [CBRD-27510] `be683e04c`)가 실행당 1회 main block 전에 해석해 XASL_STATE 에
  넣는다. 프로그램은 그 뒤 첫 행에서 컴파일돼 해석 경로와 같은 해석을 읽고, 게이트가 못 정했거나 '값 없음'(전 행 NULL)으로 정한 노드는 거절한다
  (expr_compile.c:2414-2422 머리 주석, :2488). 브랜치 시절에는 `DB_TYPE_VARIABLE` 도메인이라 호스트 변수가 든 투영·필터가 컴파일되지 않다가
  (D26 이전), 한 행(`EXPR_DOMAIN_DEFER_ROWS`)을 해석 경로에 넘겨 도메인을 받은 뒤 컴파일하고 재실행 때 `qdata_valptr_prog_resolve_domains`·
  `qexec_clear_regu_var` 의 `original_domain` 복원으로 다시 정했다 — 이 세 심볼은 머지본 `b8199438e` 에 없다(git grep 0건).
  — 정소희(.50) 2026-10-28

### scan_check_parallel_scan_possible — 병렬 스캔 판정은 XASL 생성 단계(클라이언트)에서 (parallel/px_scan/px_scan_checker.cpp)

- **병렬 스캔 검사기는 클라이언트에서 돈다** (.51, develop `1684945ed`, 2026-11-02; .50 `582fa3941` 재확인 2026-11-03 — cs/CMakeLists.txt:434·sa/CMakeLists.txt:407 에만 있다): `scan_check_parallel_scan_possible ()` 은 `xasl_generation.c` 가 XASL 을 만든 뒤 부르고, 판정은 XASL 플래그로 서버에 간다. 서버 전용 `query_executor.h` 를 넣으면 CS 빌드가 `#error Belongs to server module` 로 깨진다. 검사기와 실행기가 같은 판정을 써야 하면 XASL 플래그로 넘긴다(`XASL_NO_FIXED_SCAN` 선례). — 정소희(.50) 2026-11-03
- **스캔 식에 세션 변수 읽기가 있으면 병렬 스캔을 하지 않는다** (.50, develop `582fa3941` 소스 + 100만 행 실측, 2026-10-30): 검사기(px_scan_checker.cpp:371)가 T_EVALUATE_VARIABLE·T_DEFINE_VARIABLE(T_TRACE_STATS·T_CURRENT_VALUE·T_NEXT_VALUE 도)에 CANNOT_PARALLEL_SCAN 을 세우고, 주석이 옵티마이저 `qo_check_serial_block_expr ()`(query_planner.c)와 짝임을 밝힌다. 실측: 인덱스 1095쪽에서 `count(*) … c1 > @v` 는 직렬, 같은 모양의 리터럴은 parallel workers 4. 그래서 옵티마이저가 그 항에 `QO_TERM_SEL_FROM_HISTOGRAM` 을 세우더라도 병렬로 가지 않는다(CBRD-27144 자기 리뷰 G1-01). 대기소 처음 기록은 이 검사기를 서버 쪽으로 적었다 — 위 항목대로 클라이언트다. — 정소희(.50) 2026-11-03

### 분할 가지치기 — partition.c (develop `d6ca98121`, PR#8213 리뷰)

- **식 분할의 함수 가지치기는 `partition_supports_pruning_op_for_function` 이 허용하는 opcode 만 탄다 — `k mod 3`(연산자 `mod`·`%`, PT_MOD)은 `T_INTMOD` 로 컴파일되는데 허용 목록에는 `T_MOD`(MOD() 함수)만 있어 가지치기하지 않는다** (.52, develop d6ca98121 xasl_generation.c:8437-8438 PT_MOD→T_INTMOD; PR#8213 head 96776158e debug gdb 로 supports(op=PO_IN, opcode=T_INTMOD) 가 거절함을 확인, 2026-10-28): partition.c 의 같은 함수(2631-). **미수정**(성능 — 후보 F5). — 정소희(.50) 2026-11-03
- **`k in (상수 목록)` 은 OR 로 풀린 비교 항(T_PRED B_OR + T_COMP_EVAL_TERM)으로 가지치기에 오고, `k = any {집합}` 은 ALSM(F_SOME) 항으로 남는다** (.52, PR#8213 head 96776158e debug gdb, 2026-10-28; #8213 은 `52193efa9` 로 머지 — 머지 뒤 develop 에서 다시 보지는 않았다). — 정소희(.50) 2026-11-03

### 결과 캐시(`/*+ QUERY_CACHE */`)가 켜지는 조건 — qfile_initialize (list_file.c:1066)

- **결과 캐시가 켜지려면 `max_query_cache_entries > 0` 과 `query_cache_size_in_pages > 0` 이 둘 다 필요하다 — 후자 기본값 0 이면 `qfile_Is_list_cache_disabled`; `query_cache_mode` 기본 2(SELECTIVELY_ON — 힌트 있는 문장만)** (.52, develop `d6ca98121`·PR#8213 head, list_file.c `qfile_initialize` 1066-1069, system_parameter.c 의 두 파라미터 기본값, query_manager.c `qmgr_is_allowed_result_cache`, 2026-10-28). SA 모드에서는 `qfile_List_cache.n_hts == 0` 이라 조회 경로(`qfile_lookup_list_cache_entry`)를 타지 않았다. — 정소희(.50) 2026-11-03

### 페이지 배치 실행(expr_batch) 프로파일 — CBRD-27361 (PR#8196, develop `309265e6d` 머지)

> 측정 (.51, 2026-10-31): PR#8196 헤드 `46fd2be49`, release(RelWithDebInfo `-O2 -finline-functions -g`, GCC 8.5), `perf record -F 997 -g` 를 cub_server 전 스레드에(dev4 `tools/perf/perf_attach.sh`), 직렬(parallelism=0), node0 핀, TPC-H SF10 lineitem 6천만 행·JOB. 머지된 코드에도 해당한다(.52 post-merge 확인). 같은 측정의 힙 레코드 첫 접근은 src-base §2 「or_mvcc_get_repid_and_flags」, 페이지 고정은 src-storage §2 「pgbuf_search_hash_chain」.

- **배치 NUMERIC 산술은 표현 변환과 행마다 호출이 비용이다** — Q1(직렬 18.4초): 벡터는 부호 있는 `__int128`, `numeric_agg_expr_add/mul ()` 은 부호·크기 구조체라 행마다 `eb_num_get ()`·`eb_num_put ()` 변환(`expr_batch_run` 21.4% 안의 최대 줄 `out->coefficient = (uint128_t) ((c < 0) ? -c : c)` 20.9%) + out-of-line 호출 `numeric_agg_expr_add` 9.7%·`mul` 2.5%. 같은 질의 GROUP BY 키 경로 합 약 14%(`qexec_batch_gby_consume_chunk` 7.9%·`expr_batch_key_bytes` 3.6%·`qexec_batch_gby_flush` 2.7%), NUMERIC 디코드 `eb_extract` 13.6%. — 정소희(.50) 2026-11-03
- **배치 비교 리프의 NUMERIC 경로는 스택 구조체 왕복에서 멈춘다** — F01 의 `eb_raw_kid ()` 29.3% 중 15.9% 가 `eb_cell_num ()` 이 `NUMERIC_AGG_EXPR_VAL` 에 쓴 직후 `an = nv.is_negative ? … : nv.coefficient` 의 16바이트 load(`movdqa -0x50(%rbp)`)에 몰린다(store-to-load forwarding 실패로 보임), `batch->sel[n++] = r` 의 `batch->sel` 재로드 7.7%. 레코드 바이트 load(NUMERIC 첫 바이트·오프셋 테이블) 약 10%p. — 정소희(.50) 2026-11-03

### 해시 조인 런타임 필터·해시 선계산과 병렬 부질의 실행기 — `!xasl->px_executor` (query_executor.c:22289, parallel/px_query_execute/px_query_executor.cpp:343)

- **런타임 필터(`hjoin_rtf_*`, PR#8196 `309265e6d`)·해시 선계산·빈 입력 지름길은 병렬 부질의 실행기가 붙은 블록에서 돌지 않는다** (.51, develop `a7f220d5d` 소스 읽기, 2026-11-13; 10-22 CS trace 실측 — `/*+ parallel(0) */`·`NO_PARALLEL_SUBQUERY` 에서만 `RUNTIME FILTER` 줄):
  - `qexec_execute_mainblock_internal ()` 의 `if (xptr->type == HASHJOIN_PROC && !xasl->px_executor)`(query_executor.c:22289) 안에 `hjoin_prehash_arm ()`·`hjoin_rtf_first_input ()`·`hjoin_rtf_build ()` 가 다 있고, 아래 aptr 루프의 "한쪽 입력이 비면 다른 쪽 aptr 생략" 도 같은 조건이다(`merge_infop && !xasl->px_executor`, :22326).
  - 병렬 부질의 실행기는 BUILDLIST·BUILDVALUE·UNION·INTERSECTION·DIFFERENCE·HASHJOIN·MERGELIST 블록에서 `XASL_LINK_TO_REGU_VARIABLE`·`XASL_NO_PARALLEL_SUBQUERY` 가 아닌 aptr 가 둘 이상이면 붙는다(px_query_executor.cpp:343~371). 해시 조인의 두 입력이 그 aptr 둘이라, 병렬이 켜진 서버에서는 해시 조인 블록에 늘 붙고 두 입력이 job 으로 동시에 돌아 필터를 만들어 줄 "먼저 끝난 입력" 이 없다.
  - 질의 단위로는 `NO_PARALLEL_SUBQUERY` 힌트(xasl_generation.c:21152 → 블록 플래그)로 돌아온다. 병렬 힙 스캔 워커는 리더가 만든 필터를 읽게 돼 있다(px_scan_task.cpp:121 주석 — 실행 확인 안 함).
  - ✅ **리뷰 체크포인트**: 해시 조인 최적화의 이득을 잴 때 병렬 기본 설정이면 이 경로가 꺼져 있다 — 측정 조건에 `parallelism`·힌트를 적는다. 병렬 경로를 다룬 시도(입력 직렬화 JOB +2.8%, 늦게 도착하는 필터 JOB −0.5%·TPC-H q18 −6.4%·q21 −16%)는 Bloom 시제품 CBRD-27659(PR#8192, 미머지) 기록. — 정소희(.51) 2026-11-13

### UPDATE·INSERT…SELECT 의 대입 값 — qexec_execute_update / fetch_peek_dbval_pos (query_executor.c, fetch.c)

- **단일 표·조인 안쪽 대상 UPDATE 는 락 대기 뒤에도 MVCC 재평가 대입(`locator_mvcc_reev_cond_assigns`)을 타지 않는다 — 선택 단계가 대상 행을 잠그고(`instances_locked`, query_executor.c:22015·22041) 최신 버전을 읽어 리스트에 넣는다** (.50, c5a9c9d7b 서버 모드 + gdb, 2026-11-03): 세션 A 가 행을 바꾸고 4초 뒤 커밋, 세션 B `update r set c1 = c2 where id = 1`·`update /*+ ORDERED */ s, r set r.c1 = upper (r.c2) …` 가 3.3초 기다린 뒤 대입 — 모든 `heap_attrinfo_set_converted ()` 호출자가 `qexec_execute_update`, 값은 이미 새 버전. 재평가 경로를 재현하려면 선택 단계가 행을 잠그지 못하는 플랜(LOCATOR_LOCK_AT_FORCE)이 필요하다 — 그 플랜에서도 재평가는 XASL 생성에서 꺼져 있다(src-parser §2 「pt_to_update_xasl / pt_to_delete_xasl」). — 정소희(.52) 2026-11-09
- **INSERT…SELECT·UPDATE 의 대입 값은 리스트 튜플을 가리키는 비소유 DB_VALUE 다 — 식 결과(`upper (c2)`)도 리스트를 거쳐 need_clear=0 으로 온다. 리스트에서 압축이 풀린 문자열(255바이트 이상)만 소유(need_clear=1·compressed_need_clear=1)** (.50, 1802aa581, gdb `heap_file.c:12900`, 2026-11-03): `fetch_peek_dbval_pos ()` 의 `qfile_slot_read_column_value (…, false /* Don't copy */)`(fetch.c:2306). 이 값을 속성 값이 빌리는 조건은 src-storage §2 「heap_attrinfo_set_converted」. — 정소희(.52) 2026-11-09

### db_string_concatenate / GROUP_CONCAT — 문자열 이어 붙이기와 집계 경로 (string_opfunc.c, query_aggregate.cpp)

- **`db_string_concatenate ()` 결과의 정밀도는 최대값으로 정해진다** (.52, develop `0661d2c12` 정적·단위, 2026-11-06): 결과를 `db_make_varchar`/`db_make_varbit` 로 만들 때 `db_value_domain_init ()` 이 부동 정밀도 -1 을 최대 정밀도로 바꾼다(db_macro.c — src-compat §2 「db_value_domain_init」). — 정소희(.52) 2026-11-09
- **GROUP_CONCAT 은 해시 GROUP BY·병렬 GROUP BY 에 들어가지 않는다** (.52, 정적 — PR#8398 head `ea06eca48` 에서 읽음(줄 번호도), develop `0661d2c12` 도 같은 관문, 2026-11-06): xasl_generation.c:3986, query_aggregate.cpp:1802 assert, 병렬 GROUP BY 리더(query_executor.c:7083-7088)·skip(px_scan_checker.cpp:164-189·208-211, query_executor.c:27942). — 정소희(.52) 2026-11-09
- **GROUP_CONCAT 누산기는 자기 버퍼에 이어 붙이고, 버퍼 용량을 집계 노드에 기록한다 — PR#8398(CBRD-27926) 머지본** (.52, develop `2ce17bfe8`(머지 2026-11-09) 정적, 2026-11-10):
  - `db_string_append ()`(string_opfunc.c:1360)가 string1 의 버퍼에 string2 를 붙이고 넘칠 때만 버퍼를 키운다. 결과는 `db_string_concatenate (string1, string2, string1)` 이 남기는 값과 같다 — 부동 정밀도는 최대로 바꾼다(리뷰 헤드 `ea06eca48` 는 -1 을 남겼고, 리뷰 G34-F2 뒤 `327e3d759` 로 맞췄다).
  - 버퍼 주소·용량은 XASL 집계 노드의 `info.group_concat {buf, capacity}`(xasl_aggregate.hpp:59-63, 0 = 모름)에 둔다. 버퍼가 바뀌었을 수 있는 자리에서 용량을 0 으로 되돌린다: 언팩(stream_to_xasl.c:7879)·그룹 시작·첫 값(query_aggregate.cpp:255·4133·4178)·병렬 rehome·첫 복제(px_scan_result_handler.cpp:1338·2560)·`db_string_append ()` 의 두 교체(string_opfunc.c:1395·1479).
  - 잘림은 `qdata_concatenate_dbval ()`(query_opfunc.c:2748)가 `db_string_limit_size_string ()` 뒤 `qdata_append_chars_to_dbval ()`(:2703)로 붙이고, 잘린 다중 바이트 문자의 남는 바이트는 누산기 안에 0 으로 둔다(`db_string_append_zero_bytes ()`).
  - 병렬 경로(병렬→직렬→병렬 파티션·병합 중 크기 초과)가 develop 과 같은 결과·오류이고 assert·core 가 없음은 리뷰 헤드 `ea06eca48` 에서 실측했다(CS + `parallel_scan_page_threshold=32`·`use_system_malloc=yes`·`MALLOC_CHECK_=3`). 머지본은 병합 쪽 NULL 구분자 처리를 바꿨다(`5d9afc902`) — 머지본 실측은 미확인. — 정소희(.52) 2026-11-10

### 환류 2026-11-18 — 대기소(staging)에서 옮긴 사실
- **[src-query §2] 페이지 배치의 열 대 상수 잎은 리터럴 DOUBLE 과 바인드 값(호스트 변수)만 상수로 받는다** (.52, PR#8474 debug gdb, 2026-11-17): `eb_load_leaf_constants`(expr_batch.c:3990~)가 `lsrc` 의 셀·값에서 `leaf->k.d` 를 채운다. `CAST ('nan' AS DOUBLE)`·`CAST ('inf' AS DOUBLE)` 리터럴 꼴은 배치가 받지 않아 행 경로로 가고, `PREPARE … d < ?` + `EXECUTE … USING @k` 는 NaN·±inf 를 그대로 배치에 넣는다(42문장 × gdb `dprintf eb_raw_kid` 로 k 값 확인). 배치의 NaN 상수 가지를 TC 로 지키려면 바인드 값이어야 한다. — 정소희(.52 환류) 2026-11-18
- **[src-query §2] CONNECT BY 의 사이클 검사는 해시가 같은 경로 노드만 값으로 비교한다 — 해시는 "비교가 같으면 같다" 를 지켜야 하는 사전 거름이다** (.52, PR#8474 `4cfc56430`, 2026-11-17): `qexec_connect_by_hash_from_valptr ()`·`_from_tuple ()` 가 열마다 `qexec_connect_by_hash_column ()` 을 접고, 경로 색인(`path_index`)·단일 자식 지름길(`R_hash == child_hash`)이 해시가 같을 때만 `qexec_compare_valptr_with_tuple ()` 을 부른다(query_executor.c 23880~·24600~). PR#8474 는 이 함수가 NULL·컬렉션·JSON 밖의 값을 `qdata_hash_scan_value (dbval, UINT_MAX)` 로 해시하게 해 해시 조인과 같은 ±0·NaN 접기를 쓴다(그 전에는 ±0 만 따로 접어 부호가 다른 NaN 행을 사이클로 못 잡음). 사이클 비교는 출력 목록의 모든 사용자 열이라, 열 하나만 같고 다른 열이 다르면 사이클이 아니다. 머지 전 — PR#8474. — 정소희(.52 환류) 2026-11-18
- **[query §2] 한 OR 항 안의 갈래 순서는 실행기가 지키지만 AND 항 사이 순서는 develop 도 보장하지 않는다** (.52, 41ca53ce7, 2026-11-17): plan_generation.c:1925-1946 이 CNF 항을 pred_order·선택도·rank 로 다시 정렬한다 — `b <> 0 and 10 / b > 1` 같은 항 사이 가드는 원래도 순서 보장이 없고, `(b = 0 or 10 / b > 1)` 같은 한 항 안의 OR 가드는 `eval_pred ()` 의 단락(query_evaluator.c:2096·2129)으로 지켜진다. CASE 의 WHEN 사이 가드는 WHEN 마다 술어가 따로라 안전. — 정소희(.52 환류) 2026-11-18

### 환류 2026-11-20 — 대기소(staging)에서 옮긴 사실
- **[src-query §2] trace 의 EXPR_COMPILE 구간과 스캔 줄의 batch 표시는 세션이 플랜을 자세히 요청할 때만 찍힌다** (.51, `2e67e1d94`, 2026-11-18): `qdump_print_expr_compile_text ()`(query_dump.c:4271)가 `thread_get_thread_entry_info ()->trace_plan_detail`(csql `;plan detail`)을 보고, 없으면 필터가 컴파일돼 돌아도 아무 줄도 쓰지 않는다. 새 DB 2,000행 표에 같은 `SET TRACE ON` 을 `;plan detail` 없이·있이 돌려 확인(없으면 `SCAN` 줄에 batch 표시도 없음). 컴파일 여부를 trace 로 판정하는 TC·재현은 `;plan detail` 을 먼저 켠다 — CTP sql(JDBC) TC 로는 가리지 못해 shell TC 를 쓴다(CBRD-28165 TC, .51 2026-11-20). — 정소희(.51 환류) 2026-11-20
- **[src-query §2] 스캔 필터 비교의 피연산자는 각자 guard 에서 컴파일되어 실패 가능 step 은 prologue 로 끌어올려지지 않는다** (.51, `2e67e1d94`, 2026-11-18): `expr_scan_side_compile ()` 이 쪽마다 `expr_rhs_begin (…, EXPR_GUARD_SCAN_SIDE, …)` 을 열고(그 쪽의 step 은 eval_pred () 가 그 쪽을 읽을 때만 도는 범위), `expr_step_hoist ()` 는 `cur_guard != 0` 에서 실패 가능 step 을 끌어올리지 않는다. 그래서 `col LIKE ?` 의 범위 경계(generic step)는 실행당 상수인데도 행마다 돈다 — 끌어올리면 앞 항이 거짓이라 인터프리터가 그 쪽을 안 읽는 실행에서도 첫 행에 계산해 오류를 새로 낼 수 있다. **미수정** — 수정 PR#8623(CBRD-28120, 머지 전: step 을 제자리에 두고 실행당 한 번 계산). — 정소희(.51 환류) 2026-11-20
- **[src-query §2] 한 실행 안에서 산술 노드 값(`arithptr->value`)을 지우는 자리는 `BUILD_SCHEMA_PROC` 반복 시작뿐이고, 상관 부질의 되감기는 리스트 파일만 지운다** (.51, `2e67e1d94`, 2026-11-18, 정적): `qexec_start_mainblock_iterations ()` 의 `qexec_clear_regu_list (…, outptr_list->valptrp, true, false)`(query_executor.c:21162)는 `BUILD_SCHEMA_PROC` 갈래(:21132~21165) 안이고, 상관 부질의를 다시 돌릴 때는 `qexec_clear_head_lists ()` 로 리스트 파일만 지운다. 나머지는 실행 끝(is_final) 정리다. 대기소에 처음 '상관 부질의를 다시 돌릴 때 출력 목록 값이 지워진다' 로 적었다가 PR#8623 독립 리뷰 F5 가 짚어 정정했다. — 정소희(.51 환류) 2026-11-20
- **[src-query §2] 필터의 공유 목록에 페이지 배치가 싣지 못하는 타입의 슬롯이 오르면 배치를 포기한다** (.51, `2e67e1d94`, 2026-11-18, 동적): `expr_scan_pred_share_build ()` 는 슬롯을 가진 step 의 셀을 공유하고, 배치는 공유 값의 타입을 못 실으면 `a shared value of a type the batch does not carry`(expr_batch.c:2312·5101)로 거절한다. VARCHAR 결과 슬롯 하나가 40만 행 스캔을 `batch pages` 에서 행 경로로 돌렸다(CBRD-28120 구현 중 실측). — 정소희(.51 환류) 2026-11-20
- **[src-query §2] T_CONCAT 의 generic 피연산자 규칙은 oracle_style_empty_string 이 꺼져 있으면 `L?r` 이다** (.51, `2e67e1d94`, 2026-11-18): `expr_generic_operand_spec ()` — 왼쪽이 NULL 이면 오른쪽을 읽지 않으므로 확인 step(`EXPR_KID_jump_skip_generic`, `alias_of` 로 generic step 을 가리키고 out_cell 이 같은 셀)이 앞에 붙는다. 셀의 생산 step 을 out_cell 로 찾을 때 이 확인 step 을 건너뛰어야 한다. — 정소희(.51 환류) 2026-11-20
- **[src-query §2] 페이지 배치의 프로그램 번역에서 generic step 은 `EXPR_STEP_OTHER`(행 경로)다** (.51, `2e67e1d94`, 2026-11-18, 정적): `expr_prog_step_info ()` 의 분류. 데이터 필터의 배치는 행마다 kernel 을 부른다(perf: `expr_batch_run → expr_scan_pred_eval_kid → expr_run_range → expr_k_generic`). — 정소희(.51 환류) 2026-11-20
- **[src-query §2] query id 는 트랜잭션마다 세는 작은 수라 다른 세션이나 같은 세션의 나중 실행이 같은 값을 가질 수 있다 — query id 로 '이번 실행' 을 가리는 상태는 실행 끝에 지운다** (.51, develop `e17ceed8b`, 2026-11-20, 정적 + 단위): `qmgr_allocate_query_entry ()` 가 `++tran_entry_p->query_id_generator`(query_manager.c:337)로 정하고 `SHRT_MAX - 2` 에서 0 으로 돌린다(:333). 캐시된 XASL clone 은 실행이 끝나면 풀로 돌아가 다른 세션이 쓰므로, clone 에 남긴 query id 표지(예: PR#8661 의 고정 호스트 변수 `pin_stamp`)는 실행 끝 정리 `qexec_clear_xasl ()` → `qexec_clear_pred ()` → `expr_scan_pred_reset ()` 에서 지운다. 단위 suite dev4 `unit/query/expr_compile.pin_hostvar` P6. — 정소희(.51 환류) 2026-11-20
- **[src-query §2] 페이지 배치가 잎의 상수(`k_value`)를 읽는 곳은 청크마다 `expr_scan_pred_prepare ()` 를 부른 뒤의 `eb_load_leaf_constants ()` 뿐이다 — 플랜을 짓는 `eb_add_raw_leaf ()` 는 NUMERIC 잎의 상수만 미리 본다** (.51, develop `e17ceed8b`, 2026-11-20, 정적): expr_batch.c:5495(prepare) → :5505(load), `eb_add_raw_leaf ()` 의 `etype == EB_NUM && info->k_value …`(:1222-1223). 실행마다 바뀌는 상수(바인드 값, 실행마다 바꿔 넣는 고정 값)는 prepare 가 채운 뒤에만 읽힌다 — ✅ 플랜 시점 검사를 다른 타입으로 넓히는 변경은 지난 실행의 값으로 플랜을 정하지 않는지 본다. — 정소희(.51 환류) 2026-11-20
- **[src-query §2] 스캔 필터 잎의 `EXPR_PRED.compare` 는 서버에서 `expr_pred_bind ()` 가 비교 잎마다 넣는다 — 고정된 리터럴 잎도 비교를 갖는다** (.51, develop `e17ceed8b`, 2026-11-20, 정적): expr_compile.c:6204, 고정 리터럴의 비교 `expr_pred_compare ()` 가 `pred->compare->target[1]` 을 쓴다(:995). develop 의 구조체 주석(:135-137, '…and for a pinned literal')은 반대다 — **미수정**(주석만, PR#8661 `6c6521e74` 가 고침). — 정소희(.51 환류) 2026-11-20
- **[src-query §2] `db_get_like_optimization_bounds ()`(string_opfunc.c) 의 빈 하한을 `db_make_varchar ("", 0)` 으로 만들면 `oracle_style_empty_string=yes` 에서 NULL 이 된다** (.50, develop `25b933925` / PR#8609 `8729be550`, 2026-11-18): `db_make_db_char ()`(dbtype_function.i)가 빈 문자열을 NULL 로 만들어 키 범위가 NA_NA(scan_manager.c)로 0행. 그 모드에서는 domain min 이 맞다 [PR#8609 `45835124d`]. — 정소희(.51 환류) 2026-11-20

### eb_filter / expr_pred_term_string_info — 페이지 배치가 필터 항을 받는 조건과 순서 (expr_batch.c:4971, expr_compile.c:4218·3938)
- 배치는 AND 사슬의 항을 **순서대로** 돈다: leaf 는 벡터로, leaf 가 아닌 항(row kid)이 이어진 구간은 살아남은 행마다 컴파일된 필터로(expr_batch.c:4971~). 그래서 row kid 가 선택적인 leaf **앞에** 있으면 모든 행에서 돈다 — `col LIKE ?` 는 재작성이 붙인 범위 두 항이 앞에 와서 kid 순서가 [범위, 범위, LIKE] 다(gdb n_raw_kids 1 / n_row_kids 2). (.50, develop de4bb116e, 2026-11-20)
- 문자열 leaf 는 `=`·`<>`·LIKE 만 받는다(expr_compile.c:4218 `R_EQ`/`R_NE` 만) — `col >= 'x'` 는 상수가 리터럴이어도 행 경로다. 컴파일된 cell 상수는 prologue·exec-prologue 가 행 전에 계산하는 것만 받는다(expr_compile.c:3938) — 행 루프 안의 once-per-execution generic step(LIKE 경계, PR#8623)은 못 받는다. 미수정(PR#8660 CBRD-28249 가 두 갈래를 연다). (.50, develop de4bb116e, 2026-11-20)
- 배치 상수는 행이 있는 첫 묶음에서 `expr_scan_pred_prepare ()` 다음에 싣고(`eb_load_leaf_constants ()`), 실을 수 없으면 `eb_fallback` 으로 그 스캔을 행 경로에 넘긴다 — 빈 표에서는 싣지 않는다. 그래서 '배치가 미리 계산하고 실패하면 행 경로' 는 인터프리터의 오류 시점을 지킨다. (.50, develop de4bb116e, 2026-11-20)
- ✅ 리뷰: 배치 leaf 를 넓히는 PR 은 row kid 순서(선택적 leaf 뒤에 오는가)와 첫 묶음 적재의 오류 처리(er_stack 으로 버리고 fallback)를 본다.

### eb_filter 잔여 항의 실패 — 행 경로 재평가 (expr_batch.c:4997)
- **페이지 배치 필터의 잔여 항이 실패하면 그 페이지를 행 경로가 처음부터 다시 돈다** (.51, b02c917b5, 2026-11-20): `eb_filter` 의 잔여 항 루프가 `V_ERROR` 에 `eb_fallback ()` 으로 청크를 돌려주고(expr_batch.c:4997~5000), `expr_batch_run ()` 이 그 청크가 세운 오류를 지운 뒤(expr_batch.c:5553~5565, 인터럽트는 제외) 행 경로가 같은 페이지를 다시 평가해 오류가 나면 그 행에서 낸다. 그래서 일시적 실패(예: 할당 한 번)는 결과가 맞고, 행 경로에서도 실패해야 질의 오류가 된다(PR#8623 리뷰 gdb 주입: 한 번 실패 → 20 행, 두 번 → `ER_OUT_OF_VIRTUAL_MEMORY`).

### fetch (환류 2026-11-26)
- **[query/fetch §2] 인자 없는 `UNIX_TIMESTAMP ()` 는 평가하는 순간의 벽시계를, `SYS_TIMESTAMP` 는 실행 시작 때 정한 `vd->sys_datetime` 을 쓴다 — 한 질의 안에서도 둘의 초가 다를 수 있다** (.51, develop 051a19c35, 2026-11-24): src/query/fetch_arith_ops.c `fetch_op_unix_timestamp ()`(rightptr 가 없으면 `util_get_second_and_ms_since_epoch ()`), fetch.c 의 `T_SYS_TIMESTAMP`(값을 따로 읽지 않음), SERVER·SA. 클라이언트 상수 접기는 `parser->sys_datetime` 을 쓴다(parse_evaluate.c `PT_UNIX_TIMESTAMP` 인자 없음). 결함은 아니고, 둘을 등호로 비교하는 TC(`bug_bts_16493`)가 드물게 nok 를 낸다(CI 577런 중 1). — 정소희(.52 환류) 2026-11-26

### 환류 2026-12-02 — 대기소(staging)에서 옮긴 사실
- **[src-query §2] 힙 스캔이 data filter 평가 중 힙 페이지를 쥐는 것은 fixed 스캔일 때만이다** (.50, 3f4816831, 2026-11-27): `heap_scancache_start (..., cache_last_fix_page = scan_id->fixed)` scan_manager.c:4313, heap_next 의 unfix 조건 heap_file.c:8306. 평가 앞뒤 LSA 재확인(:6116·:6131)은 data filter 둘레에만 있다. (heap_scancache_start 의 cache_last_fix_page 는 src-storage §2 「heap_scancache_start_internal」 참조.) — 정소희(.50) 2026-11-27, 환류 2026-12-02
- **[src-query §2] batch 스캔 consumer 는 fixed 스캔에서만 붙는다** (.50, 3f4816831, 2026-11-27): scan_manager.c:8122 assert — 행 경로로 넘긴 페이지를 쥐는 것도 fixed 조건을 따른다. — 정소희(.50) 2026-11-27, 환류 2026-12-02
- **[src-query §2] 병렬 부질의 실행기(`query_executor`)의 병렬도는 페이지 임계값 없이 1(메인 + 워커 1)로 고정된다** (.51, 6dc6a97eb, 2026-12-01): `px_parallel.cpp` `compute_parallel_degree ()` 의 `parallel_type::SUBQUERY` 갈래는 `num_pages` 를 보지 않고 `MIN (1, parallelism)` 을 돌려준다. 시스템 코어가 2개 이하이거나 시스템 연산 중이면 0. 그래서 작은 표의 파생 테이블·비상관 부질의도 `parallelism`(기본 4)이 0 이 아니면 병렬 작업으로 돈다 — `SHOW TRACE` 의 `SUBQUERY (uncorrelated) (parallel workers: 2, …)`. — 정소희(.51) 2026-12-01, 환류 2026-12-02
- **[src-query §2] 해시 조인의 두 입력은 맨 위 블록의 비상관 부질의(aptr)로 만들어져 병렬 부질의 작업으로 돈다** (.51, 6dc6a97eb, 2026-12-01): `select /*+ USE_HASH */ … from pt a, pu b where a.g = b.g` 의 trace 에서 `HASHJOIN` 아래 `SUBQUERY (uncorrelated) (parallel workers: 2)` 가 두 입력 스캔을 돌리고, BUILD·PROBE 는 그 뒤 메인 블록에서 돈다. 작업 단계(280ms)가 끝난 뒤 PROBE(541ms)에서 질의 제한 시간이 지나면 `run_jobs ()` 를 지나지 않는다. — 정소희(.51) 2026-12-01, 환류 2026-12-02

### 환류 2026-12-04 — 대기소(staging)에서 옮긴 사실
- **[src-query §2] page batch 필터의 "다른 질의를 실행하는 항" 질문(`EXPR_RUNS_QUERY`)은 저장소를 읽는 연산자도 포함한다** (.51, develop·PR#8868, 2026-12-02): `expr_regu_runs ()`(expr_compile.c)는 regu 의 linked XASL·TYPE_LIST_ID·TYPE_SP 와 함께 `expr_arith_reads_storage ()` 의 T_INDEX_CARDINALITY·T_ESTIMATED_*(develop 이 XASL_NO_FIXED_SCAN 을 거는 연산자)도 참으로 본다 — 페이지를 쥔 스캔에선 둘 다 페이지를 놓게 할 수 있어서다. 복사본 스캔에서 구분이 필요하면 PR#8868 c18bdd3fd 의 `EXPR_RUNS_LINKED_QUERY`. — 정소희(.51 작성, .52 환류) 2026-12-02
- **[src-query §2] vacuum(query/vacuum.c) 은 NULL 고리에서 멈춘다 — 잃은 block 을 다시 만들 때도, 실행 중 block 을 걸을 때도** (.51, develop, 2026-12-02): `vacuum_process_log_block ()` 의 for 루프(vacuum.c:3648 부근)는 `!LSA_ISNULL (&log_lsa) && log_lsa.pageid >= first_block_pageid` 동안 `prev_mvcc_op_log_lsa` 를 따라간다. 그래서 한 block 안에서 고리가 NULL 인 레코드가 있으면 그 앞의 같은 block 레코드는 vacuum 되지 않는다(복원 걷기만 이어도 소용없다). 헤더 캐시를 비운 뒤 복구가 MVCC 레코드를 붙이면 그 고리가 NULL 이 된다 — 재현 claude-workspace `projects/CBRD-28504/repro/repro_oos.sh`(debug checkdb 가 `vacuum_check_not_vacuumed_rec_header ()` assert). **머지됨**(develop 5163ec444 — develop 에는 이 상태가 없다. PR#8871 이 만든 것을 2e7f0191c 가 헤더 복원으로 고쳐 함께 머지). — 정소희(.51 작성, .52 환류) 2026-12-02

## 3. 예비 이슈 사항

> 미수정 버그·의심·문서 정정 후보·구조적 한계. 해소되면 삭제가 아니라 "해소됨(커밋/PR)"로 갱신.

- **[해소됨 — 662729b67, .50]** `expr_scan_pred_build()`(expr_compile.c)가 트리 깊이를 세지 않고
  컴파일해, 인터프리트 `eval_pred()`/`fetch_peek_arith()`가 하는 `max_recursion_sql_depth` 카운팅을
  우회했다 — 400 중첩 제한을 거부해야 할 질의가 컴파일 경로에서 그냥 실행됨(shell TC bug_bts_14100
  회귀). 수정: 빌드 중 depth가 한도를 넘으면 컴파일 전체를 거절(NULL) → 인터프리트 폴백으로
  기존 -1137(`ER_MAX_RECURSION_SQL_DEPTH`) 유지. feature/expression-compile 브랜치 한정 결함이었다.
- **[해소됨 — 75ea97b7f, .50]** 컴파일된 정수 나눗셈 커널 `expr_k_div_int`/`expr_k_div_bigint`
  (expr_compile.c)가 0-divide만 검사하고 `INT_MIN / -1`의 오버플로 가드가 없어 기계 나눗셈이
  SIGFPE로 서버를 죽였다(shell TC cbrd_27229 — CBRD-27229가 develop 인터프리트 경로
  `qdata_divide_int/bigint`에 넣은 `OR_CHECK_INT/BIGINT_DIV_OVERFLOW` 가드가 컴파일 커널 신설 시
  누락). 수정: 두 커널에 동일 가드 추가(→ `ER_QPROC_OVERFLOW_DIVISION`). NUMERIC 나눗셈은 develop
  함수 호출이라 원래 안전, DOUBLE 나눗셈은 컴파일 대상이 아님.

- **[해소됨 — 4aeeae07b, .50]** 표현식 컬럼 64개 이상(스텝/셀 128 상한) SELECT·집계에서 반초기화 스텝 잔존으로 cub_server SIGSEGV
  (PR#7658 리뷰). 루트 거절 시 스냅샷 되감기 + 스텝·셀 동시 확보. TC `_13_issues/_26_2h/cbrd_27215_step_limit`.
- **[해소됨 — 4aeeae07b, .50]** `SUM(numeric_col * ?)` 정수 바인드가 "Overflow occurred in multiplication context" — T_MUL만 coerce 생략 +
  float 커널에 raw INTEGER 투입. 혼합은 coerce + plain 커널. TC `cbrd_27215_mul_hostvar`.
- **[해소됨 — 4c71a5c8a, .50]** 컴파일 경로가 인터프리트 단락(산술 lhs NULL·NVL·NULLIF·AND/OR)을 무시해 `a + b/c`가 NULL 대신
  divide-by-zero — rhs 지연 영역 + AND/OR 거절(§2 항목). TC `cbrd_27215_short_circuit`. 남은 갭: AND/OR rhs 피연산자는 지연이 아니라
  거절이라 `CASE WHEN a>0 AND b/c>1 …` 류 술어는 컴파일되지 않는다(성능만 영향).
- **[해소됨 — 4aeeae07b, .50]** 비교 리프·TORDER·EXTRACT 커널의 타입 드리프트 가드 부재(BIGINT를 `db_get_int`로 읽으면 하위 32비트 비교) —
  가드 추가. 실제 드리프트 재현 형상은 재귀 CTE `count()` 케이스만 확인됨.
- **[해소됨 — 4aeeae07b, .50]** `REGU_VARIABLE_APPLY_COLLATION` 미확인 — 거절로 폴백. TC `cbrd_27215_collate`.
- **[수정됨 — `6663cd894` CBRD-27604, 2026-10-15]** `px_scan_slot_iterator.cpp` — `qualified_rows++`가 필터 판정 앞이던
  결함(병렬 heap 스캔의 SET TRACE ON 선택도 무의미). develop `2d925cb86` 에서 `continue` 뒤로 옮겨진 것을 확인했다(§2 같은 항목).
  — 정소희(.50) 2026-10-28
- **[의심 — 작성자 확인 필요]** `px_scan_result_handler.hpp:97`(원 메모 :96)
  `is_list_id_domain_resolved`: 워커 공유 플래그가 워커 전용 도메인 보정을 가드(cpp:885-888).
  develop 95b79e7ed 잔존 확인.
- eval_pred 특수화 커널(eval_fnc)이 query_executor.c의 after_join_pred(:8589)/if_pred(:8604)에
  미적용 — 행마다 제네릭 경로(실측 2.84%). develop 95b79e7ed 잔존 확인.
- 튜플 크기 2회 계산(~2.75%) — `qdata_generate_tuple_desc_for_valptr_list` 계산 후 버림,
  `qdata_copy_db_value_to_tuple_value`+`pr_data_writeval_disk_size` 재계산.
  `QFILE_TUPLE_DESCRIPTOR`에 f_size 배열이면 해소.
- memoize가 직렬 기준 캘리브레이션(1000프로브 후 히트율<0.5 영구 자기비활성)이라 병렬에서 조용히
  자기비활성 가능. develop 95b79e7ed 잔존 확인(memoize.cpp:900대).
- **[미수정 — 결함 후보, 발번 미결]** XASL 캐시 키에 시스템 파라미터 차이를 싣는 것은 `do_prepare_select` 하나다 — `do_prepare_update`/
  `_delete`/`_insert_internal`/`_merge` 의 SHA1 은 `PT_PRINT_DIFFERENT_SYSTEM_PARAMETERS` 없이 계산되므로, `PRM_FOR_QRY_STRING` 파라미터
  (`cost_*`·`max_hash_list_scan_size`·`memoize_memory_limit` 등)를 바꾼 세션도 DML 서버측 플랜은 같은 캐시 엔트리(바인드 변형이면 같은 변형 엔트리 — develop `620ceaf6a`)를 쓴다(근거 §2 「xcache 계열」).
  (.50, `87b25579e`, 2026-09-22; develop `2d925cb86` 재확인 2026-10-28) — 정소희(.50) 2026-10-28
- **[해소됨 — CBRD-27836, PR#8413 develop `262a23219` 2026-11-09]** `update_or_drop_histogram_helper ()`(execute_schema.c:4399)의 에러 경로가 `error = dump_histogram (…, error, stdout)` 로
  **에러를 덮어써** 세이브포인트 롤백 뒤에도 문장이 `Statistics updated successfully` 로 끝난다 — `dump_histogram ()`
  (optimizer/histogram/histogram_cl.cpp:3905)은 `error != NO_ERROR` 면 메시지만 찍고 `NO_ERROR` 를 돌려준다(:3922-3933). (.50, static + 동적,
  2026-09-18: 동시 첫 수집의 패자 79/1600 이 아무것도 저장하지 않고 성공 보고 — 요청한 `7 BUCKETS` 대신 상대의 283버킷이 남음.)
  [CBRD-27369] `0d0809963`(PR#7900)은 그 트리거만 없앴다 — `sm_add_histogram ()` 이 동시 첫 수집의 `ER_BTREE_UNIQUE_FAILED` 를
  `ER_LC_CLASSNAME_EXIST` 로 번역한다(schema_manager.c:15618-15634). 덮어쓰기 자체는 develop `2d925cb86` 에 그대로다(재확인 2026-10-28):
  `UPDATE STATISTICS` 가 타는 전 컬럼 경로(`target_columns == NULL`, `quiet=true`)는 :4549-4555 에서 `quiet` 와 무관하게 덮어쓰고, 컬럼 지정
  경로는 `!quiet` 일 때만 덮어쓴다(:4718-4729). 그 밖의 `sm_add_histogram ()` 실패(락 타임아웃 등)는 지금도 성공으로 보고된다(정적 판독).
  — 정소희(.50) 2026-10-28
  - 보강 — 실측 (.51, develop release 2362424f2, 2026-11-05 동적): 다른 트랜잭션이 t3 의 첫 `UPDATE STATISTICS ON t3` 를 커밋하지 않고 잡고 있을 때, lock timeout 3초로 `UPDATE STATISTICS ON t3` 와 `ON ALL CLASSES` 를 돌리면 둘 다 `| ERROR: Failed to dump histogram column: a |` 를 찍고 `Statistics updated successfully` 로 끝난다(히스토그램 없음). 이때 develop ALL CLASSES 의 통계 전용 1단계는 t3 에서 막히지 않았다 — 다른 트랜잭션의 미커밋 통계 갱신이 같은 클래스의 통계 갱신을 lock timeout 시키지 않는다(관찰 — 카탈로그 접근 락의 보유 기간은 코드로 확인하지 않음).
  - 수정(PR#8413 머지 `262a23219`): helper 가 원래 오류를 돌려준다(quiet 면 안내 줄 생략, 호출자는 모두 quiet). 테이블 단위·optimizedb·ALL CLASSES 가 그 오류로 실패한다. — 정소희(.52) 2026-11-09

- **[미수정 — CBRD-27796, 2026-11-03 Open]** list 가지치기의 `PO_NOT_IN` 은 값 목록과 교집합이 빈 파티션만 남기고, `<> SOME {집합}`(ALSM F_SOME + R_NE)이 `PO_NOT_IN` 으로 매핑되어 조건에 맞는 행이 든 파티션이 빠진다 (.52, develop d6ca98121, 2026-10-28): partition.c `partition_match_pred_expr` 2056-2064, `partition_prune_list` 1144-. `k <> some {1, 9}` 0행(비분할 4행). NOT IN 은 이 경로로 오지 않아 정답. — 정소희(.50) 2026-11-03
- **[미수정 — CBRD-27703(LIST), 2026-11-03 Analysis]** list 가지치기 `PO_EQ` 는 값이 든 첫 파티션에서 멈춘다("partition values are disjoint") — 비교가 손실 변환(BIGINT 키 대 DOUBLE 값, 2^53 근처)이면 여러 파티션의 값이 같다고 나와 행이 빠진다; range 의 "the only partition" 판정도 같다(RANGE 는 그 이슈에 없음) (.52, develop d6ca98121 partition.c 1185·1196·1459, 2026-10-28). — 정소희(.50) 2026-11-03
- **[미수정 — CBRD-27798, 2026-11-03 Open]** 해시 리스트 스캔은 키 쌍의 타입이 다를 때만(`need_coerce_type`) 빌드 값을 probe 키 도메인으로 바꿔 해시한다 — 둘 다 NUMERIC 이면 scale 이 달라도 그대로 해시해, 같은 값이 다른 해시가 되어 행이 빠진다 (.52, develop d6ca98121 query_hash_scan.c 505-520, 재현 `NUMERIC(18,2)` 열 대 `753980177740969.0 + b` 파생 키: 해시 0 / NO_HASH 1, 2026-10-28). — 정소희(.50) 2026-11-03
- **[①③ 해소됨 — CBRD-27870 / PR#8364 머지 `2dd94e32a`(2026-11-10); ② 는 develop 선재 그대로]** 집계 옆 숨은 컬럼(BUILDVALUE 출력이 스캔 뒤 읽는 val_list 슬롯 — §2 「qexec_execute_mainblock」; 숨은 컬럼을 만드는 재작성은 ODKU 와 SELECT 목록 상관 서브쿼리 둘 — src-parser §2)을 채우지 않는 경로 셋 (.51, develop `1684945ed`, 비교 `ad7a255c5`(#8196 직전), 2026-11-02): ① 페이지 배치(`qexec_batch_eligible ()` → `eb_build_aggs ()`): 집계 피연산자만 벡터로 디코드하고 val_list 를 안 채운다 → NULL(#8196 회귀). ② 병렬 `gather: buildvalue`(ACCESS_SPEC_FLAG_BUILDVALUE_OPT): 워커 클론이 집계만 누적하고 리더 val_list 는 비어 있다 → NULL(#8196 전부터, 소스 ≥ parallel_scan_page_threshold). ③ 병렬 `gather: row by row`(XASL_SNAPSHOT): 리더가 워커 리스트를 `qfile_scan_list_next (…, PEEK)` + `qfile_tuple_walk_read_value (…, copy=false)` 로 읽어 슬롯이 리스트 페이지·튜플 버퍼를 가리킨다 → 스캔이 닫히면 해제된 메모리(실측: STDDEV 마무리 할당이 덮어 VARCHAR 'g2' 가 길이만 남은 `'  '`). 재현 `INSERT INTO t (id) SELECT MAX(s.g) + 1 FROM s s WHERE s.g = 2 ON DUPLICATE KEY UPDATE c = s.c` — 중복 키 행의 c 가 `ad7a255c5` 'g2', develop NULL. 제보 개발 3팀(CBRD-27336 shell TC `cbrd_27336_forms` 칸 13). 수정 PR 은 배치 제외·병렬 끔·스캔 닫기 전 값 복제(`qexec_own_scan_values ()`)이고, `pt_to_buildvalue_proc ()` 이 세우는 `XASL_OUTPUT_READS_SCAN`(비트 29)을 배치 자격과 검사기의 CANNOT_PARALLEL_SCAN 이 읽는다(TC cubrid-testcases#3985). **머지본(`2dd94e32a`)**: 스캔 닫기 전 복제 대신 행을 집계할 때 `qexec_keep_last_row ()` 로 복제하고(§2 「qexec_execute_mainblock」), `XASL_OUTPUT_READS_SCAN` 은 비트 30 이며 배치 자격만 읽는다 — 병렬 검사기는 읽지 않아 ②는 #8196 이전처럼 NULL 이다. ①·③ 해소. — 정소희(.50) 2026-11-03, 머지 반영 정소희(.52) 2026-11-10
- **[계약 — develop 선재; 이 계약에 걸리던 BUILDVALUE 숨은 컬럼은 CBRD-27870 / PR#8364 머지 `2dd94e32a`(2026-11-10)의 `qexec_keep_last_row ()` 로 해소] 힙 스캔의 val_list 슬롯 값은 그 행이 스캔의 현재 행일 때만 유효하다** (.51, develop `1684945ed`, 2026-11-03): 슬롯은 속성 캐시의 값을 공유한다(need_clear=0). 압축 없는 문자열은 페이지 안을 가리키고(`is_peeking = scan_id->fixed`, 스캔이 다음 페이지로 가며 unfix), 압축 문자열은 속성 캐시가 풀어 둔 버퍼와 압축본(SA·SERVER 의 string readval 이 둘 다 할당, compressed_need_clear=1)을 가리키는데, 필터가 다음 행을 읽을 때 `eval_data_filter () → heap_attrinfo_read_dbvalues_lazy () → heap_attrinfo_read_dbvalues () → heap_attrvalue_read () → heap_attrvalue_transform_to_dbvalue () → pr_clear_value ()` 가 그 둘을 해제한다. 그래서 BUILDVALUE 출력이 스캔 뒤 읽는 숨은 컬럼은 해제된 버퍼를 읽는다(develop 도 같음 — 덮이기 전이면 맞게 나온다). 실측(debug SA, gdb `break db_private_free_debug if ptr == …` + `break qexec_own_scan_values`): CHAR(1200) 숨은 컬럼(압축 26바이트)의 두 버퍼가 다음 행(전부 NULL)의 필터 읽기에서 해제된 뒤 PR 첫 헤드의 스캔 뒤 복제가 읽어 -897 "Decompression failed"(CI run 41425787959 debug, `function_based_index_select_basic_subquery_001`). CTP(CS) 단건으로는 재현 못 했고 독립 실행(SA)에서 바로 재현. `756c19e28`(행을 집계할 때 `qexec_keep_last_row ()`)은 `1, 10, 1`. (이전 항목 「[잠재 — 재현 안 됨] fixed 힙 스캔의 val_list 값은 페이지 프레임을 가리킨다」를 대체) — 정소희(.51) 2026-11-03, 환류 정소희(.52) 2026-11-03
- **[구조적 한계]** release 빌드(RelWithDebInfo)는 `-O2` 라 GCC 8.5 가 자동 벡터화·루프 unswitch 를 하지 않는다 — 배치 커널의 행 루프 안 루프 불변 분기·switch(`eb_raw_kid`·`eb_extract`·`eb_run_steps` 의 mask)는 매 행 그대로 실행된다. 손으로 특수화하지 않으면 "배열 위 연산" 이 스칼라 루프로 남는다 (.51, PR#8196 헤드 `46fd2be49` 프로파일, 2026-10-31 — §2 「페이지 배치 실행(expr_batch) 프로파일」). — 정소희(.50) 2026-11-03
- **[해소됨 — CBRD-25984 / PR#6466 머지 `21b58704d`(2026-11-10)] 압축 리프의 키 필터가 함수 열 뒤 열을 공통 접두(펜스) 키에서 읽었다** (.51, 4e389935d, 2026-11-04 — 실측 debug SA):
  - `eval_key_filter ()` 는 읽을 키를 속성 순번 j 로 고르고(`(j < prefix_size) ? prefix_midxkey : midxkey`), 원소 위치는 함수 열을 건너뛴 `j + 1` 로 고른다(query_evaluator.c:3550-3551). 함수 열 뒤 열에서 `j + 1 == prefix_size` 면 공통 접두 밖 원소를 prefix 키에서 읽는다.
  - 실측: `(a, sqrt(d), c)` 인덱스를 먼저 만들고 3000행을 넣은 표(리프 압축)에서 `a = 1 and mod(c, 300) = 0` 의 커버드 키 필터가 3행이다(정답 10). `c <> 1500` 은 3000(정답 2999), `between`·`in` 은 0행이다.
  - 접두가 짧거나, 접두 안쪽 열이거나, 함수 열 앞 열이거나, 일반 인덱스거나, 벌크 로드(펜스 키 0)면 맞다.
  - release/11.4 에도 같은 식이 있다(query_evaluator.c:2905-2906, 정적).
  - **해소됨** — 머지본은 원소 위치 `midx_pos`(함수 결과면 `func_idx_col_id`, 아니면 j 또는 j + 1)로 prefix·midxkey 를 고른다(query_evaluator.c:3559, `21b58704d` 정적). 재현 claude-workspace `projects/CBRD-25984/repro/G3-01`. — 정소희(.52) 2026-11-09, 머지 반영 2026-11-10
- **[해소됨 — CBRD-25984 / PR#6466 머지 `21b58704d`(2026-11-10)] MRO 커버드 출력이 함수 열 위치를 -1 로 넘겼다** (.51, 4e389935d, 2026-11-04 — 실측 debug SA):
  - `scan_next_index_scan ()` 의 MRO 분기(scan_manager.c:6282, `multi_range_opt.use` 일 때만)가 부르는 `scan_dump_key_into_tuple ()` 는 `btree_attrinfo_read_dbvalues ()` 에 `func_index_col_id = -1` 을 넘긴다(scan_manager.c:8864-8865). 함수 열이 다른 키 열 앞에 있으면 그 뒤 열을 함수 결과 칸에서 읽는다.
  - 실측: `(i, j, sqrt(d), k)` 에 `where i in (1, 2) … order by j limit 5` 가 `(covers) (multi_range_opt)` 로 가면, k 가 DOUBLE 일 때 k 자리에 sqrt(d) 값이 나온다(조용한 오답). k 가 INT 면 debug abort 다(`qdata_check_output_column`, query_opfunc.c:529).
  - 비 MRO 커버드 경로(`btree_read_curr_key_values`)는 `filter->func_idx_col_id` 를 넘겨 맞다. 함수 열이 맨 뒤면 -1 이어도 맞다.
  - release/11.4 도 같은 `-1` 이다(scan_manager.c:7788-7789, 정적).
  - **해소됨** — 머지본 `scan_dump_key_into_tuple ()` 이 `iscan_id->indx_cov.func_index_col_id` 를 넘긴다(scan_manager.c:8897, `21b58704d` 정적; `d7ce3af72` 11-05 재실행 정답). 재현 claude-workspace `projects/CBRD-25984/repro/MRO-c`. — 정소희(.52) 2026-11-09, 머지 반영 2026-11-10
- **[미수정 — #8196 회귀(CBRD-27361), 동료 수정 중] SET 열로 GROUP BY 하면 해시 병합이 모든 행을 첫 그룹으로 접는다** (.51, ef2c78cda, 2026-11-03): SET 출력은 행별 해시 집계를 건너뛰어(`QPROC_TPLDESCR_RETRY_SET_TYPE`, query_executor.c:1448) 모든 행이 unsorted list 에 남고, #8196 뒤 `qexec_groupby` 가 그것을 `qexec_gby_hash_merge`(query_executor.c:8626) → `qexec_gby_merge_rows` 로 끝낸다. 새 키는 `qexec_gby_mtable_add`(query_executor.c:6229)가 `DB_NEED_CLEAR` 아니면 얕게 복사해(query_executor.c:6317) SET 키가 읽은 쪽 SETREF 를 같이 가리키고, 그 SETREF 가 다음 행 읽기에서 놓이고 다시 만들어져 모든 키가 같은 SET 이 된다(SETREF 계약은 src-object §2 「mr_data_readval_set」). `select s, count (*) from t group by s` 5행 → `{1,2}` 5(정답 3그룹), `group by i, s` 는 i 가 겹치면 행이 빠진다. ad7a255c5(#8196 직전) 맞음 — 그때 해시 경로는 `qdata_copy_agg_hkey` 가 키를 늘 `pr_copy_value` 로 깊게 복사했다(ad7a255c5 query_aggregate.cpp:3266). 병합 테이블 rewind 는 키 값을 조건 없이 `pr_clear_value` 한다(query_executor.c:6147). 우회 `/*+ NO_HASH_AGGREGATE */`. **미수정** — 동료가 수정 중(권한 방향: SET 계열도 `pr_clone_value`). — 정소희(.52) 2026-11-09
- **[계약 — develop 선재 위험, 미확인] `eval_pred ()` 는 오른쪽 선형 PRED_EXPR 트리를 전제한다** (.52, develop `99fa309ca` 정적 + PR#8375 head `8831911fb` 동적, 2026-11-06):
  - rhs 를 따라 반복하고 lhs 로는 재귀한다(query_evaluator.c:2050 부근). 왼쪽으로 깊은 OR 가 중첩 한도 400 을 넘으면 "maximum allowed nesting level(400)" 로 질의가 거절된다.
  - 판정 단계의 정적 분석: develop 의 100절 초과(COMPACT) 경로도 AND 묶음 분기가 400 을 넘으면 같은 모양이 된다 — 실행으로 확인하지 않았다. OR-of-AND 를 CNF 에서 통째로 두는 변경(CBRD-27855 PR#8375 리뷰)이 이 전제에 걸린다. — 정소희(.52) 2026-11-09
- **[계약 — CNF·재작성을 바꾸는 변경의 함정] UPDATE·DELETE·MERGE 안의 부질의는 재작성이 두 번 돈다** (.52, develop `99fa309ca` 정적 + PR#8375 head `8831911fb` 동적, 2026-11-06):
  - 1차 mq_translate, 2차 XASL 생성용 사본(xasl_generation.c:25273·24667). 원본 인자에서 파생 절을 뽑는 재작성은 두 벌을 만든다.
  - 2차 재작성의 `qo_apply_range_intersection ()`(query_rewrite_term.c:4424·4482·4485)에서 파생 노드가 같은 열의 사용자 범위를 흡수하면, 인덱스가 그 항을 안 쓸 때 `make_pred_from_plan ()`(plan_generation.c:1990)이 파생 절과 함께 사용자 조건을 버린다 — 자동 파라미터화 끔 문맥(src-optimizer §2 「자동 파라미터화가 꺼지는 조건」)에서 CBRD-27855 PR#8375 리뷰로 드러났다. — 정소희(.52) 2026-11-09
- **[미수정 — develop 선재(#8196 이전부터); CBRD-27870 / PR#8364 머지 `2dd94e32a`(2026-11-10) 뒤에도 그대로 — 리뷰로 빠른 길을 develop 대로 둠] 집계 빠른 길 둘에서 숨은 소스 컬럼이 NULL** (.52, PR#8364 헤드 `756c19e28` · develop `ef2c78cda` · #8196 직전 `ad7a255c5`, 2026-11-03): 재작성이 출력에 붙인 숨은 소스 컬럼(ODKU 대입 `pt_append_assignment_references ()`, 상관 select-list `mq_rewrite_aggregate_as_derived ()`)이 WHERE 없는 MAX ODKU·키 범위만 있는 COUNT(*) 에서 소스 행이 있어도 NULL(세 리비전 모두) — 빠른 길이 행 루프를 건너뛰기 때문(§2 「qexec_execute_mainblock」). 위 「경로 셋」 항목과 같은 결함 계열. — 정소희(.52) 2026-11-09
- **[미수정 — CBRD-27926 PR#8398 리뷰에서 발견] VARBIT GROUP_CONCAT 이 group_concat_max_len 에서 N 바이트가 아니라 N 비트를 남긴다** (.52, 0661d2c12, 단위 동적, 2026-11-06): 100 바이트 VARBIT 11 개를 `group_concat_max_len=1024` 로 모으면 결과가 1003 바이트다(단위 D1 — dev4-review-workspace `unit/query/f_string_opfunc.string_append`). 잘림 함수 `db_string_limit_size_string ()` 이 비트열 길이를 바이트 한도와 같은 단위로 본다. **미수정** — PR#8398 머지(`2ce17bfe8`)는 이 함수를 바꾸지 않았다(정적, 2026-11-10). — 정소희(.52) 2026-11-09
- **[해소됨(정적) — CBRD-27926 / PR#8398 머지 `2ce17bfe8`(2026-11-09)] 병렬 GROUP_CONCAT 의 두 번째 병합에서 value2 의 힙이 어긋날 수 있었다** (.52, develop `0661d2c12` 정적만, 2026-11-06): `oracle_style_empty_string=yes` 와 `SEPARATOR ''`, 또는 BIT 인자라 value2 가 NULL 일 때 `qdata_group_concat_value ()`(query_aggregate.cpp:4224-4233)가 `orig.value2` 를 heap 0 에 만들고, 실행 끝 `qexec_clear_agg_list ()`(query_executor.c:2482)가 코디네이터의 lea 힙으로 푼다. 재현은 돌리지 않았다. 머지본 `qdata_group_concat_value ()` 는 value2 를 채우지 않는다 — 비트열은 기본 구분자가 없고, `SEPARATOR ''`(oracle_style_empty_string 이면 NULL)는 빈 구분자처럼 아무것도 붙이지 않는다(query_aggregate.cpp:4239-4241 주석, `5d9afc902`). — 정소희(.52) 2026-11-09, 머지 반영 2026-11-10
- **[해소됨(정적) — CBRD-27926 / PR#8398 머지 `2ce17bfe8`(2026-11-09)] develop 의 GROUP_CONCAT 잠재 메모리 오류 두 가지** (.52, develop `0661d2c12` 정적만 — PR#8398 이 없앤다, 2026-11-06):
  - spare_bytes 경로가 결과를 정확한 크기 블록 위에 size+spare 로 다시 만들어 뒤이은 clone 이 블록 밖을 읽는다(base query_opfunc.c:2781, query_aggregate.cpp:4241).
  - 덜 채운 CHAR 값이 오면 `qstr_concatenate ()` 가 패딩 문자를 결과 블록 밖에 쓴다. 둘 다 재현하지 않았다. 머지본은 누산기를 자기 버퍼에 이어 붙여(`qdata_append_chars_to_dbval ()`·`db_string_append ()` — §2 「db_string_concatenate / GROUP_CONCAT」) 두 경로가 없다. — 정소희(.52) 2026-11-09, 머지 반영 2026-11-10
- **[해소됨 — CBRD-27959, PR#8436 머지 `bb3ccce3f`(2026-11-12)] 행마다 리스트 정리가 다음 집합 연산 갈래까지 지워 병렬 실행에서 이중 해제가 난다** (.51, develop `953e83256`, 2026-11-06 — 동적 확인 `MALLOC_CHECK_=3 MALLOC_PERTURB_=165`):
  - **`qexec_clear_all_lists ()`(query_executor.c:3755)는 넘겨받은 블록부터 `xasl->next` 를 따라 형제까지 정리했다**: 부르는 곳은 `qexec_intprt_fnc ()` 의 행마다 정리(:15051) 하나. 집합 연산 갈래는 부모 aptr 목록에서 형제라, 첫 갈래의 행마다 다음 갈래의 dptr(상관 부질의) 리스트를 지웠다. 직렬에서는 다음 갈래가 시작 전이라 무해.
  - **병렬 부질의 실행은 UNION 의 aptr 갈래를 작업으로 동시에 돌린다**(px_query_executor.cpp executor_iter, 루트 스레드도 작업을 실행). 갈래별 XASL·list_id 는 따로지만 질의 항목의 임시 파일 목록(tran_entry mutex)과 전역 반납 목록을 함께 쓴다 → 다른 스레드가 쓰는 리스트의 임시 파일이 반납되어 다른 리스트가 같은 구조체를 받는다(계측: 같은 tf 두 번 해제, found=0).
  - 증상 자리들: `qmgr_free_list_temp_file ()` 의 잠금 없는 `if (query_p->temp_vfid)` 뒤 NULL->next(:3479), `qmgr_get_page_type ()` assert, `qfile_initialize_sort_key_info ()`·`qdata_generate_tuple_desc_for_valptr_list ()` assert. 잠금 없는 확인은 질의 목록에 없는 임시 파일을 해제할 때만 NULL 을 읽으므로 증상이다.
  - 조건: 두 갈래 모두에 상관 IN 부질의(한 갈래만이면 안 죽음, 부질의가 달라도 죽음), NO_PARALLEL_SUBQUERY 면 안 죽음.
  - `qexec_clear_xasl_for_parallel_aptr ()` 는 next 를 훑지 않는다("aptr next node will be cleared by other threads").
  - 수정 PR#8436 `482608da0`(머지 `bb3ccce3f`, 2026-11-12): 넘겨받은 블록만 정리(bptr·fptr 원소마다, dptr·scan 은 같음). 계측 기록 `claude-workspace/projects/CBRD-27959/repro/`. — 정소희(.52) 2026-11-09
- **[해소됨 — CBRD-27994, PR#8469 머지 `52adc0eca`(2026-11-12)] 식 컴파일의 되감기가 공유 짝을 남겨 투영·집계 이미지의 `n_shared` 가 칸 수를 넘는다** (.51, develop `37182deba` 정적·`36c7433d8` debug 동적, 2026-11-10 — §2 「스캔 필터 확장」 공유 절):
  - 재현(빈 표에서도, debug SA·CS): `CREATE TABLE t (c0 DOUBLE, c1 INT, c2 BIGINT); SELECT c1, COUNT(LEAST(CAST(c1 AS DOUBLE), CASE c1 WHEN c2 THEN c0 ELSE c0 END)), MIN(CAST(c1 AS DOUBLE)) FROM t WHERE CAST(c1 AS DOUBLE) > 0 GROUP BY c1;` — LEAST 루트가 열끼리 단순 CASE 로 거절되며 공유 칸을 되감고, MIN 의 CAST 가 같은 번호로 다시 공유해 `n_shared` 2·칸 1 → debug assert.
  - 반대 꼴: 거절된 루트 바로 뒤에 열만 오는 목록(`SELECT LEAST(…), c1 … WHERE CAST(c1 AS DOUBLE) > 0`)은 낡은 표시로 열 하나만 읽는 프로그램이 켜진다 — `;plan detail` 트레이스 `output list: active, columns covered 1/2 … steps: 0 … cells: 1 … shared from data filter: 1`(공유 칸 0), 이미지는 받아들여진다(1 ≤ 1).
  - 수정(PR#8469): `expr_build_rewind ()` 가 되감는 칸의 공유 표시를 지우고 `n_shared` 에서 빼며, `expr_prog_finish ()` 가 debug 에서 `n_shared == EXPR_CSRC_SHARE 칸 수` 를 assert 한다. (머지 반영: §2 공유 절, 2026-11-13.) 단위 suite dev4-review-workspace `unit/query/expr_compile.share_rewind`, 재현 claude-workspace `projects/CBRD-27994/repro/`.
  - 스캔 필터 쪽 짝 assert(`expr_scan_pred_settle ()`, SQLancer 캠페인 3건)는 원인이 다르다 — 필터 공유 목록의 줄 수가 칸 수를 넘는 것으로 확인됐다(아래 CBRD-28049 항목, 2026-11-12). — 정소희(.52) 2026-11-10 · 갱신 정소희(.51) 2026-11-13
- **[미수정 — CBRD-28049, 수정 PR#8515 `9e6256e00` 미머지] page batch 가 청크를 행 경로로 넘길 때(`EXPR_BATCH_FALLBACK`) 청크가 세운 오류를 지우지 않는다** (.51, develop `a7f220d5d` debug·release, 2026-11-12 — gdb·SA·CS 실측):
  - 넘기기 전에 오류를 세우는 자리는 셋 — `eb_filter ()` 의 행 오류(행마다 평가하는 항의 `V_ERROR`, expr_batch.c:4963), IN 리프·문자열 리프의 압축 해제 실패(:1878·:1988, `lz4_decompress ()` 가 ER_GENERIC_ERROR). 나머지 fallback 자리(약 45곳)는 오류를 세우지 않는다.
  - FALLBACK 을 받는 곳은 `scan_batch_iter_next ()`(scan_manager.c)와 qexec 의 `expr_chunk_push ()` 루프 둘이고, 둘 다 청크의 첫 슬롯부터 행 경로로 다시 걷는다. 행 경로가 LIMIT·EXISTS 로 그 행 전에 멈추면 질의는 성공하고 오류가 남는다 → debug 는 병렬 정렬 병합의 `qfile_connect_list ()` assert, release 는 뒤따르는 힙 삽입이 그 오류로 실패(src-storage §2 「bestspace::find」).
  - 같은 계열의 거절 자리 `scan_batch_open_internal ()`·`expr_batch_plan_learn_repr ()` 도 앞 상태를 `er_errid ()` 로 재서 앞서 남은 경고 뒤의 오류를 지우지 못한다.
  - 수정 PR#8515: `expr_batch_run ()` 한 곳에서 청크 전에 오류 등급 오류가 없었으면 지우고 ER_INTERRUPTED 는 올린다. 앞뒤는 `er_errid_if_has_error ()` 로 잰다(NUMERIC 산술이 -427 을 경고로 세운다). 재현·TC 는 claude-workspace `projects/CBRD-28049/`, cubrid-testcases#4175. — 정소희(.51) 2026-11-12
- **[미수정 — CBRD-28049, 수정 PR#8515 미머지] 필터 이미지 리더가 공유 목록 줄 수를 프로그램 칸 수로 막아, CSE 중복 줄이 있는 이미지를 거절한다** (.51, develop `a7f220d5d` debug SA gdb, 2026-11-12):
  - `expr_scan_pred_image_unpack ()` 가 줄 수를 `[0, n_cells]` 로 읽는다 — 줄 수는 칸 수를 넘을 수 있다(§2 「스캔 필터 확장」 공유 목록). debug 는 `expr_scan_pred_settle ()` assert(expr_compile.c:9125), release 는 필터를 해석 실행으로 둔다.
  - 재현 꼴: 바깥 VARCHAR 열의 `CASE x WHEN x …` 를 LEFT OUTER JOIN 의 ON 절에 둔 것(안쪽 스캔의 필터, 바깥 열은 값). WHERE 에 두면 필터가 컴파일되지 않고, INT 열이면 CASE 노드가 슬롯이 없어 줄 4 ≤ 칸 4 로 통과, 상관 부질의 꼴도 통과. 최소 재현 claude-workspace `projects/CBRD-28049/repro/filter-image-share-count-min.sql`.
  - 수정 PR#8515: 리더 상한을 `EXPR_MAX_STEPS`(쓰는 쪽 `node_cells[]` 크기)로, 줄마다 칸 범위 검사는 그대로. 위 CBRD-27994 항목의 "스캔 필터 쪽 짝 assert" 원인이 이것이다. — 정소희(.51) 2026-11-12
- **[미수정 — CBRD-27798, 수정 PR#8414 미머지] 부동 NUMERIC 의 해시 정규화는 음수 scale 에서 값의 precision 을 자릿수로 믿는다** (.51, `38c931e7d`·`569f3cad6`, 2026-11-12, SA 실측):
  - `mht_get_hash_number ()`(memory_hash.c)는 부동 NUMERIC 을 `float_numeric_normalize_for_hash ()`(numeric_opfunc.c, §2 「float_numeric_db_value_sub / float_numeric_normalize_for_hash」)로 정규화하는데, scale < 0 이면 `10^min(-scale, 40 - precision)` 을 곱하고 precision 40·scale < 0 이면 정규화를 건너뛴다.
  - 고정 NUMERIC(예: `NUMERIC(38,-5)`)의 precision 은 열의 것(38)이고, 고정→부동 변환(numeric_opfunc.c 의 NUMERIC 변환기)은 `DB_HJOIN_NUMERIC_PRECISION_DEFERRED` 표시가 없으면 그 precision 을 그대로 header 에 옮긴다. 그래서 `NUMERIC(38,-5)` 의 1500000(계수 15, scale −5)이 1500 으로 정규화돼 같은 값의 NUMERIC(20,0) 1500000 과 해시가 갈린다.
  - develop 해시 조인: `CAST (n38m5 AS NUMERIC)` 부동 키 대 NUMERIC(20,0) 5행 중 1행(USE_NL 5행). 해시 조인이 변환하는 키는 DEFERRED 로 `numeric_get_precision_digits ()` 를 세서 맞다.
  - 수정 PR#8414: 해시 리스트 스캔 부동 키·해시 조인의 변환 없는 부동 키가 해시 전에 자릿수를 센다 — 공용 정규화는 그대로(파티션 해시, §2 「mht_get_hash_number」). — 정소희(.51) 2026-11-12
- **[해소됨 — CBRD-28024 / PR#8478 develop `8b9e7fd01` 2026-11-17] WIDTH_BUCKET 의 NUMERIC 범위가 아주 작으면 서버 SIGFPE** (.51, `e30370dc0`, 2026-11-10):
  - `db_width_bucket_calculate_numeric ()`(arithmetic.c:4533)의 가운데 몫 `(v3 - v2) / v4` 가 scale 252 아래면 `float_numeric_db_value_div ()` 가 오류 없이 0 으로 반올림하고, 두 번째 나눗셈(오름차순 :4600, 내림차순 :4666)이 `float_numeric_div_fast ()`(numeric_opfunc.c:2037)의 128비트 나눗셈에서 트랩한다(§2 「float_numeric_db_value_div」).
  - 재현 `SELECT WIDTH_BUCKET (CAST (0 AS BIGINT), CAST (-1e-252 AS NUMERIC), CAST (1e-252 AS NUMERIC), 5);` — CS 서버 core, SA 멈춤(release·debug). CBRD-26006(de7bc5ec2)부터.
  - 수정 PR#8478(2026-11-11): 범위 안 비율을 먼저 `floor ((v1-v2)/(v3-v2)*v4) + 1` — 나눌 수가 범위 폭(갈래 조건상 0 아님). — 정소희(.51) 2026-11-10
- **[해소됨 — CBRD-28024 / PR#8478 develop `8b9e7fd01` 2026-11-17] WIDTH_BUCKET 내림차순의 범위 끝 판정이 두 경계끼리 비교한다** (.51, `e30370dc0`, 2026-11-11, SA·단위): 내림차순 갈래가 v1 <= v3 를 볼 자리에서 `numeric_db_value_compare (value2, value3)`(arithmetic.c:4634, 이 갈래에선 늘 1)라, BIGINT·NUMERIC 피연산자가 범위 아래면 공식으로 간다 — `WIDTH_BUCKET (CAST (-3 AS BIGINT), 6, 0, 9)` = 14(정답·DOUBLE 10), 아주 먼 `(CAST (-1e20 AS NUMERIC), 5, 0, 10)` 은 `ER_QPROC_OVERFLOW_ADDITION`. 2014(6522201da)부터, release/11.4 도 같다(:4555). — 정소희(.51) 2026-11-11
- **[미수정·미발번] MD5·SHA2 가 문자 수만큼의 바이트만 해시한다** (.51, `e30370dc0`, en_US.utf8 SA, 2026-11-10): `db_string_md5 ()`(string_opfunc.c:3130)·`db_string_sha_two ()`(:2912)가 길이로 `db_get_string_length ()`(문자 수)를 넘긴다. `MD5 ('한글abc')` = 앞 5바이트의 MD5. SHA1(`db_string_sha_one ()`)은 바이트 수라 맞다. release/11.4 도 같다. 경미해 발번하지 않음(2026-11-10) — 재현 SQL claude-workspace `projects/CBRD-28024/스윕/미발번/md5_sha2_multibyte.sql`. — 정소희(.51) 2026-11-10
- **[미수정·미발번] MONETARY 를 음수로 나누면 "Attempt to divide by zero"** (.51, `e30370dc0`, SA, 2026-11-10): `qdata_is_divided_zero ()`(query_opfunc.c:4313)의 MONETARY 갈래가 `amount <= DBL_EPSILON` 이라 `fabs` 가 없다(FLOAT·DOUBLE 갈래와 파서 상수 접기는 `fabs`). `x / -2`·`10 / CAST (-2 AS MONETARY)` 도 오류. 2018(192e75397)부터, 11.4 도 같다. 경미해 발번하지 않음 — 재현 SQL claude-workspace `projects/CBRD-28024/스윕/미발번/monetary_negative_divisor.sql`. — 정소희(.51) 2026-11-10
- **[미수정·미발번] `numeric_coerce_num_to_double ()` 는 높은 scale 의 정수를 1 ulp 어긋나게 낸다** (.51, `b01cc2876`·`fc05df9ff`, 2026-11-11, SA): 계수를 double 로 바꾼 뒤 `numeric_Pow_of_10_dbl[scale]` 로 나눠 두 번 반올림한다(numeric_opfunc.c:5612). `CAST (CAST (5012 AS NUMERIC (38, 34)) AS DOUBLE)` = 5.012000000000001e+03(`= 5012` 거짓). WIDTH_BUCKET 은 그 값에 floor 를 걸어 정확한 경계 값이 개수가 크면 한 칸 낮다 — `(CAST (0.50 AS NUMERIC (5, 2)), 0, 1, 2000)` = 1000(정답·DOUBLE 1001). CBRD-27178(7749f4ff8) 전의 `atof (계수) / pow (10, scale)` 도 같은 두 번 반올림. 사용자 결정(2026-11-11 "PR 밖, 기록만") — 재현 SQL claude-workspace `projects/CBRD-28024/스윕/미발번/width_bucket_boundary_floor.sql`. — 정소희(.51) 2026-11-11

- **[src-query §3] DOUBLE 열에 INTEGER·NUMERIC 상수로 거르면 페이지 배치도 컴파일된 DOUBLE 잎도 타지 않는다 — 같은 꼴의 DOUBLE 상수보다 약 5.5배 느리다** (.52, develop `6a54287e7` release·SA 직렬, 2026-11-17): 2천만 행 DOUBLE 열 표에서 `q < 24.0e0` 1.0초, `q < 24` 5.6초, `disc between 0.03 and 0.07` 6.5초(`3.0e-2`·`7.0e-2` 면 1.1초). debug gdb 로 `q < 24` 는 `eb_raw_kid ()`·`expr_pred_double_*` 를 한 번도 지나지 않았다(인터프리터 경로). 원인(debug gdb 확인): 식 컴파일의 비교 잎 `expr_scan_pred_build ()`(expr_compile.c:3029)은 타입이 다른 오른쪽을 `TYPE_DBVAL` 리터럴일 때만 비교의 변환기로 미리 바꿔(CBRD-27583) 같은 타입 잎으로 만드는데, 리터럴은 자동 파라미터화로 `TYPE_POS_VALUE`(INTEGER·NUMERIC 그대로)라 해석 잎이 되고, 배치 잎은 컴파일된 잎의 `fast_type` 으로만 생기므로(`eb_add_raw_leaf ()`) 배치도 받지 않는다. **미수정** — CBRD-28165(CBRD-27361 의 Sub-task, 다음 버전). **갱신(.51, 2026-11-20)**: 수정 PR#8661(머지 전) — 자동 파라미터화된 리터럴(TYPE_POS_VALUE)도 실행 때 실패할 수 없는 변환(DOUBLE ← SMALLINT·INTEGER·BIGINT·FLOAT·NUMERIC·MONETARY, BIGINT ← SMALLINT·INTEGER, INTEGER ← SMALLINT)이면 고정하고 실행마다 한 번 바꾼다 — 400만 행 직렬 0.18~0.26배, 결과 같음. 측정 claude-workspace `projects/CBRD-27843/repro/review2/bench/intconst.A.out`. — 정소희(.52 환류) 2026-11-18
- **[src-query §3] `do_prepare_select ()` 가 XASL 생성 내부 오류를 보고한 뒤 `pt_reset_error ()` 는 `has_internal_error` 를 남긴다** (.50, develop `3421d763b`, gdb 주입): `db_compile_statement_local ()` 이 메시지 없는 오류를 다시 보고해 "Internal error- reporting semantic error." + 문장 alias_print(= XASL 키 문자열: 파라미터·사용자 OID)로 원래 오류(-494)를 가린다. 플래그를 읽는 곳은 `pt_has_error ()` 뿐. **미수정** — PR#8609(CBRD-28029) 미머지. (.50 2026-11-18 추가: 해시 조인 생성 error_exit(plan_generation.c)처럼 오류를 보고하고 메시지만 지운 하위 함수에서 돌아와도 같은 덮어쓰기 — `has_internal_error` 는 `pt_reset_error ()`(parser_support.c)가 지우지 않는다, PR#8609 `8729be550`.) — 정소희(.52 환류) 2026-11-18
- **[src-query §3] `qdata_benchmark ()` 는 반복마다 `fetch_peek_dbval ()` 로 빌린 값에 `pr_clear_value ()` 를 불렀다** (.50, develop `3421d763b` release 에서도): 열이면 행의 값을 지워 `WHERE BENCHMARK(2, id) IS NOT NULL` 이 id 를 NULL 로 내고, 문자열 상수는 계획의 메모리를 해제(debug `db_private_free_debug` assert). 산술(`arithptr->value`)·함수(`funcp->value`) 결과는 다음 평가가 스스로 지운다. `get_expr_fcode_rank ()` 에는 F_BENCHMARK 가 없어 WHERE 의 BENCHMARK 가 debug assert(release 는 RANK_EXPR_FUNCTION). **미수정** — PR#8609(CBRD-28029) 미머지. — 정소희(.52 환류) 2026-11-18
- **[src-query §3] `fetch_peek_arith ()`·식 컴파일러는 INDEX_PREFIX 의 첫 피연산자가 NULL 이면 나머지를 가져오지 않고 NULL 포인터로 넘기는데, `db_string_index_prefix ()` 가 그 포인터를 assert 했다** (.50, develop `3421d763b`): debug 서버 다운, release 는 `DB_IS_NULL (NULL)` 이 참이라 NULL. **미수정** — PR#8609(CBRD-28029) 미머지. — 정소희(.52 환류) 2026-11-18
- **[src-query §3] B-tree 리프 S 래치를 쥔 채 행을 처리하는 방문(GROUP BY skip)은 행마다 평가하는 것이 모두 지역적일 때만 붙는다 — 이 거름 없이 같은 래치 상황을 만들면 저장 함수가 스캔 중인 인덱스에 써서 멈춘다** (.52, 666bb10ae, 2026-11-16): `qexec_gby_skip_attach ()`(query_executor.c:28654)는 `qexec_gby_skip_can_visit ()`(:28680)를 통과한 BUILDLIST 에만 `qexec_gby_skip_visit ()`(:28822)를 붙이고, 그 판정이 집계 피연산자·`g_scan_regu_list`·`g_having_pred`·`g_outptr_list` 를 `qexec_gby_skip_regu_is_local ()`(:28728)로 거른다 — 부질의(`regu->xasl`)·`TYPE_SP`·`TYPE_REGUVAL_LIST`·`T_NEXT_VALUE`·`T_CURRENT_VALUE`·`T_SLEEP`·`T_INDEX_CARDINALITY`(클래스 잠금) 거절. PR#8490 `8d248a53c` 의 커버링 방문(`qexec_covered_visit ()`)은 이 거름 없이 리프 래치 아래서 `qexec_end_one_iteration ()` 을 불러, 같은 인덱스에 INSERT 하는 저장 함수 `f (k)` 로 방문 스레드(PL 응답 대기)와 INSERT 스레드(`pgbuf_fix (PGBUF_LATCH_WRITE)` 대기)가 서로 기다려 끝나지 않았다(120·300초 제한, develop 은 즉시 5행). 래치 대기는 교착 탐지에 걸리지 않는다. `SLEEP` 이면 같은 리프 단건 INSERT 가 2.61초 대기(커버링이 아닌 같은 문장 0.054초). develop 자체는 결함 아님 — 래치를 쥔 채 평가를 늘리는 변경의 점검 항목(자가진화 #126). 재현 `claude-workspace/projects/CBRD-28031/repro/G4-R2-01-covered-visit-latch/`. **갱신(.51, develop `ef12ae8ce`, 2026-11-17)**: PR#8490 머지(`6a1bb273f`) — 작성자가 이 멈춤을 후속으로 미뤘고(스레드를 deferred 로 resolve, PR 본문 Implementation 4 에 한계로 적음), develop 의 `qexec_covered_visit_scan ()`(query_executor.c:28821)은 구조 조건만 보고 이 거름(`qexec_gby_skip_regu_is_local ()`)을 부르지 않는다 — 이제 develop 결함이다. **미수정**, 발번 없음. — 정소희(.52 환류) 2026-11-18
- **[src-query §3] 실행 중 `index_scan_oid_buffer_size` 를 키우면 다시 쓰는 인덱스 스캔 OID 버퍼의 `max_oid_cnt` 가 `capacity` 를 넘는다** (.52, 98b892cf4, 2026-11-16): `scan_alloc_iscan_oid_buf_list ()` 는 끝난 스캔의 버퍼를 전역 목록 `scan_Iscan_oid_buf_list`(최대 `MAX_NTRANS` 개)에 두었다가 다음 스캔에 주는데, 버퍼의 `capacity` 는 만들 때의 파라미터로 정해지고 `scan_open_index_scan ()` 은 지금 파라미터의 `ISCAN_OID_BUFFER_COUNT` 를 `max_oid_cnt` 로 넣는다. 파라미터는 `PRM_USER_CHANGE`·`PRM_RELOADABLE` 이라 세션에서 키울 수 있다 — debug 는 scan_manager.c:3114 의 assert(`max_oid_cnt <= capacity`)로 죽고, release 는 soft 한도까지 담아 버퍼를 넘겨 쓸 수 있다(정적 추정). **머지됨(develop a5819390d, PR#8668, 2026-11-25)** — CBRD-28138: `scan_alloc_iscan_oid_buf_list ()` 가 용량이 모자란 버퍼를 놓고 새로 할당하고 `max_oid_cnt = MIN (OID 수, capacity)`. — 정소희(.52 환류) 2026-11-18
- **[query §3] PR#8517 의 DNF 형 한도(갈래 16·갈래당 잎 32, xasl_generation.c:2316-2317·2411)와 페이지 경로 한도(잎 합계 32 — expr_compile.c:4349 `n + nt > cap`, expr_batch.c:2106-2109 `sub[32]`/`len[16]`)가 다르다** (.52, c8e8d4f7f, 2026-11-17): 잎 합계 33 이상인 인수는 형으로 바뀌고도 페이지 경로를 못 타 행 단위로 평가되고, 공통 conjunct 를 갈래마다 다시 평가해 써 둔 꼴보다 잎 평가가 늘어난다(예: 행당 2 → 9). 페이지 배치는 힙 스캔에만 서므로 인덱스 스캔 데이터 필터·리스트 스캔 필터도 행 단위. **미측정.** — 정소희(.52 환류) 2026-11-18
- **[src-query §3] GROUP BY 없는 집계에 `ORDER BY … FOR orderby_num () = 0` 을 붙이면 거름이 무시되어 1행이 나온다** (.50, develop `25b933925` debug SA 실측, 2026-11-18): 상수가 아닌 START WITH 판도 같다. **미수정**, 원인 미확인 — 별도 후보. — 정소희(.51 환류) 2026-11-20
- **[해소됨 — CBRD-28015, PR#8656 develop `29729f450` 2026-11-20] SMALLINT·INTEGER·BIGINT 최솟값의 ABS 는 오류 없이 음수 최솟값을 돌려준다** (.51, develop `5f5a345cf`, 2026-11-19, SA + 단위): `db_abs_dbval ()`(arithmetic.c) — SMALLINT 는 `abs ()` 의 int 결과를 short 로 좁혀 -32768, INTEGER·BIGINT 는 `abs ()`·`llabs ()` 를 최솟값에 불러(정의되지 않은 동작, x86-64 에서 최솟값) NO_ERROR. 인터프리터(`fetch_op_abs ()`)·컴파일된 generic step·상수 접기(`pt_evaluate_db_value_expr ()`)가 모두 이 함수다. 수정 PR#8656(CBRD-28015) 머지 — develop `29729f450`: 최솟값이면 `ER_IT_DATA_OVERFLOW`, `return_null_on_function_errors=yes` 면 NULL. 단위 suite dev4 `unit/query/arithmetic.abs_minimum`. — 정소희(.51 환류) 2026-11-20

- **[미수정] `TO_NUMBER (s, fmt)` 의 fmt 가 NULL 인 열 값이면 `db_to_number ()` 가 NULL 문자열에 strlen — 서버(SA 는 csql) SIGSEGV** (.50, develop de4bb116e, 2026-11-20): string_opfunc.c:16600 의 `db_to_number`, 형식 포인터를 NULL 검사 없이 `strlen` (16712 부근). 리터럴 NULL 형식은 문법에서 걸러지고 열 값만 닿는다. 재현 `CREATE TABLE n (v VARCHAR(10)); INSERT INTO n VALUES (NULL); SELECT TO_NUMBER ('12', v) FROM n;`. CBRD-28298 (2026-11-20 발번).

- **[query/expr_compile §3] 스캔 필터 잎의 호스트 변수 고정은 판정과 쓰는 비교가 다른 곳에서 정해진다 — 고정 판정은 빌드(`expr_scan_pred_build ()`, 빌드 env 의 `expr_term_compare ()` 가 오른쪽 변환기 `conv[1]` 을 가질 때), 실행 때 변환에 쓰는 `compare` 는 `expr_pred_bind ()` 가 unpack 한 항의 `et_comp.compare`** (.51, PR#8661 fb3c5ba85, 2026-11-24): src/query/expr_compile.c `expr_scan_pred_build ()`·`expr_pred_bind ()`·`expr_pred_pin_hostvar ()`, SERVER·SA. 둘의 일치는 debug 의 `expr_image_same_pred ()` 만 대조한다. fb3c5ba85 가 불일치 때 `ER_GENERIC_ERROR` 로 실패(전에는 release 에서 NULL 역참조) — PR#8661 은 develop 에 머지됨(c59a6e30a, 2026-11-24). — 정소희(.52 환류) 2026-11-26
- **[query/expr_batch §3] 페이지 배치의 문자열 셀 읽기 `eb_cell_str ()` 는 길이 0 문자열을 그대로 돌려줘, `oracle_style_empty_string=yes` 에서 행 경로(`db_make_db_char ()` 가 크기 0 을 NULL 로 — dbtype_function.i:1111)와 갈린다** (.52, develop 3f4816831, 2026-11-26): src/query/expr_batch.c `eb_cell_str ()`, 호출자 `eb_raw_kid_str ()`·`eb_raw_kid_in ()`, SERVER·SA. develop 에서 `v <> 'a'`·`v not like 'a%'` 가 그 행을 셈(행 경로 1, 배치 2). 그런 값은 파라미터를 켜기 전에 저장한 데이터에만 있다. PR#8660 4f24be8a3 가 길이 0 + 파라미터면 NULL(0) — **develop 미수정**(PR 미머지). — 정소희(.52 환류) 2026-11-26

- **[src-query §3] 병렬 작업의 워커 오류는 맨 위 메인 스레드의 오류 문맥으로 옮겨져, 병렬 부질의 워커 안에서 돈 병렬 해시 조인은 자기 문맥에서 er_errid 0 을 보고 assert 에 걸린다** (.50, develop `3f4816831`, 2026-11-26, SQLancer 크래시 분류): `task_manager::handle_error ()` 가 `thread_get_main_thread ()` 로 옮기는데, UNION ALL 갈래의 병렬 부질의 워커에서 `probe_execute ()` 를 돈 스레드는 main_thread_p 가 아니라 px_hash_join.cpp:602 assert. 같은 꼴: 같은 파일 63·183줄, px_merge_join.cpp:220, px_scan*. SERVER. **미수정**(CBRD-28412). — 정소희(.50 작성, .51 환류) 2026-11-27
- **[src-query §3] regu 에 연결된 부질의(ALL/SOME 등)는 처음 평가될 때 실행되어, key filter 안이면 비상관 부질의도 바깥 인덱스 스캔의 리프 래치를 쥔 채 처음 돈다** (.50, develop `3f4816831`, 2026-11-26): `EXECUTE_REGU_VARIABLE_XASL`(query_evaluator.c:2816 `eval_pred_alsm5`), key filter 는 btree.c:21991 `eval_key_filter`. SERVER. **미수정**(CBRD-28421). — 정소희(.50 작성, .51 환류) 2026-11-27
- **[src-query §3] 병렬 UNION ALL 갈래 하나가 오류로 끝난 경로에서 질의 끝 `qexec_execute_query ()` 의 `m_qlist_count == qlist_enter_count` assert 가 1 남는 경우가 있다** (.50, develop `3f4816831`, 2026-11-26): query_executor.c:24342, 재현율 약 1/30. SERVER. **해소됨** — CBRD-28416 PR#8793 머지(develop `3267d1d43`, 2026-12-02): `merge_list_ids ()`·`BUILDVALUE_OPT::finalize_node ()` 가 잇지 못한 워커 결과 리스트를 지운다. 같은 수정으로 CBRD-28502(동시 취소·실패의 같은 assert)도 해소. — 정소희(.50 작성, .51 환류) 2026-11-27, .51 갱신 2026-12-02
- **[src-query §3] 병렬 스캔 워커의 `m_scan_func_ptr` 는 조인 단계가 둘 이상이면 결과 형식과 상관없이 할당되지만 MERGEABLE_LIST·BUILDVALUE_OPT 일 때만 풀린다 — row-by-row(XASL_SNAPSHOT) 병렬 스캔에 조인 안쪽 블록이 있으면 워커 private heap 에 패스마다 새고, 할당 실패도 검사하지 않는다** (.51, develop `714ae28b7` 정적, 2026-11-25, PR#8440 리뷰 C-02): px_scan_task.cpp `task::initialize` 의 할당 :462(바로 다음 줄부터 씀), `task::finalize` 의 해제 :588-598(줄은 `7ac243883`). SERVER. **미수정** — PR#8440 에 별도 이슈 후보로 게시, 11-27 작성자에게 이 PR 에서 고칠지, 아니면 발번을 부탁함(r4715739105). — 정소희(.51) 2026-11-27
- **[src-query §3] XASL 캐시 id 가 없는 실행(비클론 경로)에서 워커의 `task::clone_xasl` 이 실패하면 `task::finalize` 가 `m_xasl == nullptr` 인 채 `qexec_clear_xasl ()`·`XASL_SET_FLAG (m_xasl, XASL_DECACHE_CLONE)` 로 NULL 을 역참조한다** (.51, develop `714ae28b7` 정적, 2026-11-25, PR#8440 리뷰 C-03): px_scan_task.cpp :679-690(줄은 `7ac243883`) — 바로 앞의 `hjoin_rtf_unbind_clone ()` 만 `m_xasl != nullptr` 로 가드돼 있다. SERVER. **미수정** — 위 항목과 같은 스레드에서 물음(r4715739105). — 정소희(.51) 2026-11-27
- **[src-query §3] TIMESTAMP 키 HASH·RANGE 파티션에서 DATETIME 호스트 변수 `k IN (?, ?)` 는 DST 로 겹치는 현지 시각의 두 순간 중 한 순간의 파티션만 골라 행이 빠진다** (.51, develop `4ebd7020f` SA 동적, 2026-11-26, PR#8525 리뷰 R5-01): 세션 `SET TIMEZONE 'America/New_York'` 에서 05:30Z·06:30Z 두 행(둘 다 현지 01:30)을 HASH 7 파티션 표에 넣고 `select count (*) from p where k in (?, ?)` 를 `datetime'2024-11-03 01:30:00'` 두 개로 실행하면 1, 파티션 없는 같은 표는 2. 계획의 항은 `k range (?:0 = or ?:1 =)` 로, 바인드가 키 타입으로 맞춰지며 한 순간만 남는다. 리터럴·CAST 꼴은 키가 `cast(k as datetime)` 로 감싸여 prune 하지 않아 정답이고, 단일 비교 `k = ?` 는 파티션 없는 표도 1 이라 파티션 탓이 아니다. 재현 .51 harness-out/8525/24facb184/repro/R-set/result.md §2. **미수정** — PR#8525 는 850ebca59 에서 이 예외를 빼 범위 밖으로 둠(메시지: develop 도 같은 prune), 11-27 발번을 부탁함(r4715739299). — 정소희(.51) 2026-11-27
- **[src-query §3] 종류가 다른 컬렉션 키(`SET (NUMERIC (10, 2))` 대 `SEQUENCE (INT)`)의 해시 조인은 좁히는 변환으로 NL 과 다른 행을 내고(1행 / NL 0행), 넘치는 원소면 오류가 난다** (.51, develop `4ebd7020f` SA 동적, 2026-11-26, PR#8525 리뷰 R4-01): o.cb `{1.50}`, i.cb `{2}` 에서 `select /*+ ordered use_hash */ count (*) from o, i where o.cb = i.cb` 는 1, use_nl 은 0. `SET (INT) {123456789}` 대 `SEQUENCE (NUMERIC (10, 2))` 는 오류(NL 0). 변환이 일어나는 코드 자리는 확인하지 않았다(동적만). 재현 같은 result.md §1. **미수정** — 11-27 PR#8525 작성자에게 이 PR 에서 함께 막을지, 아니면 발번을 부탁함(r4715739498). — 정소희(.51) 2026-11-27
- **[src-query §3] fixed 스캔 금지가 저장 함수와 비인덱스 조인의 안쪽 상관 부질의에는 걸리지 않는다** (.50, 3f4816831, 2026-11-27): `XASL_NO_FIXED_SCAN` 은 serial(xasl_generation.c:12969)·index_cardinality/estimated_*(:13204~13240)에만, 안쪽 블록 dptr 검사는 인덱스 스캔 갈래에만(query_executor.c:23303). **미수정**(CBRD-28426 표 A·B). — 정소희(.50) 2026-11-27, 환류 2026-12-02
- **[src-query §3] covered visit 이 리프를 쥔 채 select 목록의 저장 함수를 부를 수 있다** (.50, 3f4816831, 2026-11-27): `qexec_covered_visit_scan ()`(query_executor.c:29441)은 dptr·LINK_TO_REGU aptr·serial 만 막고 TYPE_SP 는 보지 않음, `qexec_covered_visit ()`(:29482)는 btree.c:22323 에서 불림. **미수정**(CBRD-28426 표 D). — 정소희(.50) 2026-11-27, 환류 2026-12-02
- **[src-query §3] `run_jobs ()` 6단계의 인터럽트 지우기 루프는 질의 제한 시간이 지난 뒤 다른 트랜잭션의 인터럽트가 걸려 있으면 끝나지 않는다** (.51, 6dc6a97eb, 2026-12-01): `logtb_is_interrupted_tdes ()` 는 자기 플래그를 지울 때만 `*continue_checking = num_interrupts > 0` 을 정하고, 제한 시간 갈래는 true 를 돌려주면서 `continue_checking` 을 건드리지 않는다. 결정적 재현: 다른 연결이 트랜잭션을 연 채 `KILL QUERY` 로 그 인터럽트만 걸어 두고, 파생 테이블 두 개(각각 무거운 직렬 조인, `NO_PARALLEL_SCAN NO_PARALLEL_HASH_JOIN`)를 병렬 작업으로 돌리는 질의를 `setQueryTimeout(1)` 로 실행 → 메인 스레드가 `logtb_is_interrupted_tran ()` 을 끝없이 돈다. **미수정**(PR#8873 이 한 번 호출로 고침). — 정소희(.51) 2026-12-01, 환류 2026-12-02
- **[src-query §3] 무거운 병렬 해시 조인을 파생 테이블(병렬 부질의 작업) 안에 두고 그 probe 를 인터럽트하면 CBRD-28412 의 assert 를 먼저 밟는다** (.51, 6dc6a97eb, 2026-12-01): 워커에서 도는 병렬 probe 의 오류가 맨 위 메인 스레드 문맥으로 옮겨져 `px_hash_join.cpp:602 probe_execute ()` 의 `er_errid () != 0` assert 로 서버 abort. run_jobs 경로를 재현하려면 작업 안의 병렬 연산자를 힌트로 끈다. **미수정**. 같은 모듈 §3 「병렬 작업의 워커 오류는 맨 위 메인 스레드의 오류 문맥으로…」(CBRD-28412)와 같은 assert. — 정소희(.51) 2026-12-01, 환류 2026-12-02
- **[src-query §3] 병렬 aptr 작업 스레드가 index skip scan 키 범위 첫 피연산자에 복제한 값을 주 스레드가 해제한다** (.50, 86811ab6d, 2026-12-02, SERVER): `scan_get_next_iss_value ()` scan_manager.c:641·:657 이 `pr_clone_value (last_key, &regu->value.dbval)` 로 작업 스레드 private heap 에 할당, `qexec_clear_xasl_for_parallel_aptr ()`(query_executor.c:3376)는 except_trace 라 값을 남기고 주 스레드가 나중에 자기 heap 으로 free → lea mspace 교차 해제. **미수정**(PR#8874: scan_end_scan 의 S_INDX_SCAN 에서 iss 키 값을 그 스레드가 비움). — 정소희(.50) 2026-12-02, 환류 2026-12-02
- **[src-query §3] 행 단위 pruning 문맥은 pinfo->thread_p 의 heap 에 풀리고, 해제는 except_trace 가 아닐 때만이다** (.50, 86811ab6d, 2026-12-02, SERVER): partition.c:555 `db_change_private_heap (pinfo->thread_p, 0)` 언팩, `partition_clear_spec_row_pruning ()` 호출은 qexec_clear_access_spec_list 의 trace 정리 블록 안(query_executor.c:2356) — 병렬 aptr 작업 스레드는 except_trace 로 건너뛰고 주 스레드가 해제(부하 1/150 abort). **미수정**(PR#8882: 그 호출을 except_trace 밖으로). — 정소희(.50) 2026-12-02, 환류 2026-12-02
- **[src-query §3] UPDATE·DELETE 준비의 XASL 헤더는 캐시 조회 블록 안에 선언되어, 캐시 미스 뒤 블록 밖 두 번째 `prepare_query ()` 가 수명이 끝난 주소에 쓴다** (.51, develop 50c23980c, 2026-12-04, **미수정** — PR#8927 9495d45c0 이 고침): `do_prepare_update ()`(execute_statement.c:11148)·`do_prepare_delete ()`(12523)가 `XASL_NODE_HEADER xasl_header` 를 `if (statement->flag.recompile == 0)` 블록에 두고 `stream.xasl_header` 에 주소를 남긴다. 두 번째 호출(11240·12603)에서 `qmgr_prepare_query ()` 가 `INIT_XASL_NODE_HEADER` 로 쓴다. gdb: 두 호출의 포인터가 같은 주소이고 둘째 지점에서 변수는 범위 밖. `do_prepare_select ()` 는 CBRD-26768(a454b8eff)에서 함수 범위로 고쳐져 해당 없음. DROP TABLE 의 권한 정리 내부 DELETE 도 이 경로를 탄다. CLIENT(CS·SA). — 정소희(.51 작성, .52 환류) 2026-12-04
- **[src-query §3] page batch 가 행 경로의 조기 종료(LIMIT·ROWNUM·EXISTS) 뒤 행까지 필터 항을 평가하면, 거기서 실패한 비상관 부질의는 청크를 행 경로로 넘겨도(`eb_fallback ()`) 실패로 남는다** (.51, PR#8868 cd2ae51b1, 2026-12-02): 행 경로는 그 부질의를 다시 돌리지 않아 develop 에서 성공하던 SELECT 가 debug 에서 서버 비정상 종료, LIMIT 없는 질의는 원인 없는 "Query execution failure". 재현 claude-workspace `projects/CBRD-28429/repro/repro_8868.sh`. develop 은 cached scan 을 묶음에 넣지 않아 해당 없음 — PR#8868 c18bdd3fd 가 복사본에서도 연결 질의 항을 거절하게 고침. — 정소희(.51 작성, .52 환류) 2026-12-02
- **[해소됨 — PR#8957 `f3cf601d5`, develop 2026-12-09]** **[query §3] 파티션 가지치기가 ALSM 항의 `<> SOME {set}`(F_SOME + R_NE)을 PO_NOT_IN 으로 바꿔, LIST 분할에서 집합과 값이 겹치는 파티션을 통째로 버린다** (.51, develop 7b1239e7b debug SA 동적, 2026-12-04): partition.c `partition_match_pred_expr ()` T_ALSM_EVAL_TERM 갈래가 F_SOME 의 PO_NE 를 PO_NOT_IN 으로 바꾸고, `partition_prune_list ()` 의 PO_NOT_IN 은 집합과 교집합이 빈 파티션만 남긴다. `<> SOME` 은 모든 원소와 같은 값만 거짓이라 어떤 파티션도 뺄 수 없다 — p0 (1, 2)·p1 (3, 9) 에서 `k <> some {1, 9}` 0행(분할 없음 1, 2, 3, 9). 다른 정량 비교·NOT IN·RANGE·HASH 는 맞음. `R_NE_ALL`(→ PO_NOT_IN)을 만드는 코드는 없다. **미수정**(수정 PR#8957 `65b08fee9` 미머지 — F_SOME + PO_NE 는 MATCH_NOT_FOUND). — 정소희(.51) CBRD-27796, 환류 2026-12-16
- **[해소됨 — PR#8888 `306e9ea6f`, develop 2026-12-08]** **[query §3] 분할 가지치기는 변수 대입(`@a := @a + 1`, T_DEFINE_VARIABLE)과 시리얼의 다음 값(T_NEXT_VALUE)을 상수로 보고 한 번 계산해 분할 하나만 읽는다** (.51, develop 7b1239e7b debug SA·CS 동적, 2026-12-07): `partition_is_reguvar_const ()`(partition.c, SERVER)는 산술 노드의 피연산자만 재귀로 보고, 평가마다 새 값인 연산은 `partition_is_volatile_opcode ()` 목록으로만 거른다 — develop 에는 그 목록 자체가 없다. `c0 = (@a := @a + 1) + 100` 은 trace 에서 분할 1개, `@a` 1(분할 없는 표는 5). 변수 읽기 `c0 = @v`(T_EVALUATE_VARIABLE)·시리얼 현재 값은 스캔 동안 값이 같아 가지치기해도 맞다. **미수정**(PR#8888 `602d55467` 미머지 — 목록에 두 연산을 더함). — 정소희(.51) CBRD-28561, 환류 2026-12-16
- **[해소됨 — PR#8888 `306e9ea6f`, develop 2026-12-08]** **[query §3] 같은 판정으로 조건이 바깥 행의 열을 읽는 CASE 도 상수로 보여, NL 조인 안쪽·상관 부질의에서 오류 없이 행을 잃는다** (.51, develop 7b1239e7b debug SA 동적, 2026-12-07): `h.c0 = (CASE WHEN o.x > 2 THEN 3 ELSE 1 END)` — NL 조인 4행 중 2행, 상관 부질의 1, 1, 1, 1 대신 1, 1, 0, 0. 열을 읽는 CASE 조건을 보지 않는 `partition_is_reguvar_const ()` 의 같은 결함(조건이 안쪽 열이면 Internal system failure). **미수정**(PR#8888 미머지 — `partition_is_pred_const ()` 가 조건도 본다). — 정소희(.51) CBRD-28561, 환류 2026-12-16
- **[해소됨 — PR#8970 `8a3e608ff`, develop 2026-12-08]** **[execute_statement §3] 문장을 XASL 캐시할지는 캐시 키 인쇄에서 긴 문자열 값을 건너뛰었는지로 갈린다** (.50, 2d663da50, 12-04): `do_prepare_select ()` (src/query/execute_statement.c:16766)가 `sql_hash_text` 를 찍은 뒤 `parser->flag.long_string_skipped || print_type_ambiguity` 면 `cannot_prepare = 1`. 접힌 값은 접기 전 식의 인쇄 텍스트를 `info.value.text` 로 지니고(type_checking.c `pt_fold_const_expr ()` 끝) 그 텍스트가 길면 건너뛰어진다 → 같은 꼴 질의가 텍스트 길이에 따라 캐시·비캐시(실행 때 값으로 다시 형 결정 `db_execute_and_keep_statement_local ()`)로 갈려 결과가 달라질 수 있음(CBRD-28637). **머지됨(`8a3e608ff`, PR#8970, 12-08)**. — 정소희(.50) CBRD-28562, 환류 2026-12-16
- **[query_executor §3] 비상관 테이블 부질의를 스캔 전에 미리 실행해, 같은 WHERE 의 거짓 항보다 먼저 계산한다** (.50, 86811ab6d, 12-04): `qexec_execute_mainblock_internal ()` 의 사전 계산 루프(#8782 2c48c513d, 주석 "an uncorrelated table subquery (not single-tuple) runs here too"). 값에만 달린 항(`cast(?:0)<>cast(?:0)`, dummy sarg term)이 데이터 필터 첫 항이어도 SOME 부질의가 먼저 돌아 그 오류(-181)가 난다 — 08-21 빌드·#8782 되돌린 빌드는 0행. #8887 에 재현 코멘트. **미수정**. — 정소희(.50) CBRD-28562, 환류 2026-12-16
- **[해소됨 — PR#8968 `cd607ddf8`, develop 2026-12-09]** **[parallel §3] 캐시 안 한 한 번짜리 XASL 의 병렬 스캔 워커는 리더의 해제된 XASL 스트림을 다시 풀 수 있다** (.50, 4350cc718, 12-03): `parallel_scan::task::clone_xasl ()` (px_scan_task.cpp:843)가 `main_thread_p->xasl_unpack_info_ptr->packed_xasl` 을 푸는데, 리더는 `qmgr_process_query ()` 끝에서 `free_xasl_unpack_info ()` 하고 `thread_p->xasl_unpack_info_ptr` 는 비우지 않는다 → 질의가 오류·중단으로 일찍 끝나면 워커가 쓰레기를 읽어 `stx_build_regu_variable ()` assert(CBRD-28602). **머지됨(`cd607ddf8`, PR#8968, 12-09)**. 파일은 src/query/parallel/px_scan/px_scan_task.cpp. — 정소희(.50) CBRD-28562, 환류 2026-12-16
- [query/expr_compile §3] 투영 프로그램 이미지(XASL 에 실린 `eval_prog_image`)와 서버 재컴파일(`expr_valptr_prog_settle ()` debug 검사, expr_compile.c:10334 `assert (expr_image_same_prog (prog, here))`)이 **공유 칸(share) 판단이 다를 수 있다**: `select c from t where date_add(c, interval -1 day) in (select c from t where c < date_add(c, interval -2 day))`(c TIMESTAMP, 3000행, 통계 갱신) 에서 이미지 n_steps 1·n_shared 0, 재컴파일 n_steps 0·n_shared 1. SA·SERVER 모두. 회귀 구간 develop 86811ab6d(정상)..aeca2712b(재현). 기준 develop 5ec2446b1, **미수정**(CBRD-29073 사례 1, 수정 안 함 — 사례만 모은다). — 정소희(.5?) CBRD-29073, 환류 2026-12-16

## 4. 진행중인 작업

> 각 컨테이너가 자기 소절을 직접 관리한다. 완료되면 지우지 말고 "완료(PR/커밋)"로 갱신.

### .50
- PR#7658(CBRD-27215) 리뷰 5건 대응 커밋 3개(`4aeeae07b`·`4c71a5c8a`·`65c0ea90d`) — CTP 전체 sql·TPC-H SSOT A/B 후 push 예정 (2026-09-03).

### .51
- PR#7622 검증에서 query 실행 경로 회귀 분류 완료(재블레스 8/보류 19), 후속은 optimizer 쪽 수정 대기.
- **PR#8414(CBRD-27798, 미머지) 판 해시 리스트 스캔의 키 쌍 도메인** (xasl_generation.c `pt_hash_key_domain ()`): 공통 도메인은 해시 조인과 같은 `domain_resolve_hash_key ()` 결과, 공통이 부동인 NUMERIC×NUMERIC 쌍은 변환 없이 정규화 해시(`qdata_hash_scan_key_float_numeric ()` — 고정 값은 `FIXED_TO_FLOAT_NUMERIC` 사본, 음수 scale 은 자릿수를 셈). 부동 키가 있는지는 스캔 open 때 regu 도메인으로 한 번(`HASH_LIST_SCAN.float_numeric_key`). CONNECT BY PRIOR 키는 도메인이 부동이지만 값은 피연산자 표현(고정)을 가진다. 머지되면 §2 로 옮긴다. — 정소희(.51) 2026-11-12

### .52
- **CBRD-27215 / PR#7658** 식 컴파일 리뷰 대응(.50 → .52 인계): 1차 5건 `0acc72bfb`(09-04), 2차 12건 `be75c0b3a`(09-08) + TC 12건(tc/pr-7658 `a887e6c3e`). 미결: **T6 지연 캐리 NUMERIC SUM 유지 여부 리뷰어 결정** → 확정 후 T7 px BUILDVALUE_OPT sum_state 통일 후속, CI 재실행. 확정 코드 사실은 §2 "식 컴파일 리뷰 2차" 참조. 세션 01ACsuD7 종료.
### .52
- 병렬 스캔(px_*) 계열 분석·버그 제보(qualified_rows, is_list_id_domain_resolved) — 작성자 확인 대기.
