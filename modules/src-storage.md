# src/storage

> 기준: upstream/develop 95b79e7ed (2026-08-27)

## 1. 소스 목적 및 사용처 (함수별)

버퍼풀, 힙 파일, B-tree, 디스크/파일 관리, 서버측 통계. 대부분 SERVER/SA 전용이며 소수 파일
(`byte_order.c`, `es.c`, `file_io.c`, `oid.c`, `statistics_cl.c`, `storage_common.c`, `tde.c` 등)만
`cubridcs`에도 컴파일된다. 핵심 파일: `page_buffer.c`(pgbuf_fix/unfix/dirty),
`heap_file.c`(MVCC 버전·스캔), `btree.c`(검색·범위스캔·MVCC 인덱스), `disk_manager.c`/`file_manager.c`,
`slotted_page.c`, `statistics_sr.c`/`statistics_ndv.c`, `system_catalog.c`. 상세는 `docs/` 하위 참조 문서 7종.

| 함수 | 파일 | 목적 | 주요 사용처(호출자) |
|---|---|---|---|
| `pgbuf_fix` / `pgbuf_unfix` / `pgbuf_set_dirty` | page_buffer.c:2162,2969,4823 (매크로: page_buffer.h) | 페이지 fix(래치+핀)·unfix·dirty 마크 — 버퍼풀 기본 프로토콜 | 스토리지·쿼리 전 모듈 (btree.c, heap_file.c, scan_manager.c 등) |
| `pgbuf_ordered_fix` | page_buffer.c:12141,12146 | 힙/오버플로 페이지의 데드락 회피 순서 fix (PGBUF_WATCHER 운반) | heap_file.c, scan_manager.c, histogram_sampler_sr.cpp, px_scan_input_handler_heap.cpp |
| `pgbuf_search_hash_chain` | page_buffer.c:7496 | VPID→BCB 해시 체인 탐색 (fix 경로의 조회 코어) | page_buffer.c 내부(fix 경로) |
| `pgbuf_hash_func_mirror` | page_buffer.c:1500 | VPID 해시 함수(버킷 인덱스 계산) | page_buffer.c 내부 |
| `pgbuf_copy_page_for_scan` | page_buffer.c:892 | 래치 없이 스캔하기 위한 페이지 사본 생성 | heap_file.c |
| `pgbuf_copy_buffer_alloc` / `_free` | page_buffer.c:855,880 | 스캔용 복사 버퍼 할당/해제 | page_buffer.c (힙 스캔 경로) |
| `xbtree_find_unique` | btree.c:25406 | 유니크 인덱스 단건 키 조회 진입점 | network_interface_sr.cpp, query_executor.c |
| `btree_search_key_and_apply_functions` | btree.c:23781 | 키 탐색 공통 진입점(루트→리프 하강 + 노드/리프 함수 적용) | btree.c 내부 (조회·삽입·삭제 경로의 공통 코어) |
| `btree_range_scan` | btree.c:26520 | 범위 스캔 드라이버(리프 순회 + key_func 적용) | scan_manager.c, locator_sr.c |
| `btree_range_scan_resume` | btree.c:25750 | 중단된 범위 스캔의 리프 재개(LSA 비교→재사용/재탐색) | btree.c (btree_range_scan) |
| `btree_search_nonleaf_page` | btree.c:5235 | 논리프 노드 내 이진탐색으로 자식 VPID 결정 | btree.c 내부 4곳 (btree.h:910에 extern 선언) |
| `btree_compare_key` | btree.c:20048 | 인덱스 키 비교(도메인·collation 처리) | btree.c, btree_load.c, external_sort.c, px_scan_index_leaf_slot_walker.cpp |
| `btree_prepare_bts` | btree.c:16341 | BTREE_SCAN 구조 준비(범위·필터 세팅) | scan_manager.c, locator_sr.c, btree_load.c |
| `heap_next` | heap_file.c:19252 | 힙 순차 스캔에서 다음 가시 행 반환 | scan_manager.c, histogram_sampler_sr.cpp, load_server_loader.cpp |
| `heap_prepare_get_context` | heap_file.c:7069 | 행 조회 컨텍스트 준비(페이지 fix·슬롯 타입 확인·포워딩 추적) | heap_file.c, locator_sr.c |
| `heap_get_mvcc_header` | heap_file.c:7304 | 준비된 컨텍스트에서 MVCC 레코드 헤더 추출 | heap_file.c, locator_sr.c |
| `heap_get_record_data_when_all_ready` | heap_file.c:7391 | 가시성 판정 후 레코드 데이터 확보(COPY/PEEK) | heap_file.c, locator_sr.c |
| `heap_get_class_oid_from_page` | heap_file.c:19455 | 힙 페이지 헤더에서 클래스 OID 유도 | heap_file.c, vacuum.c, page_buffer.c |
| `heap_scancache_start_internal` | heap_file.c:6359 | 스캔캐시 시작(is_queryscan이면 클래스 IS_LOCK 획득) | heap_file.c 내부 (heap_scancache_start* 래퍼 경유) |
| `spage_get_record` | slotted_page.c:3815 | 슬로티드 페이지에서 슬롯 레코드 조회(PEEK/COPY) | btree.c, heap_file.c, vacuum.c, px_scan 계열 |
| `fileio_write` | file_io.c:4145 | 볼륨에 페이지 물리 쓰기(저수준 I/O) | page_buffer.c(플러시), double_write_buffer.cpp, log_page_buffer.c |
| `disk_reserve_sectors` | disk_manager.c:4290 | 볼륨 섹터 예약 | file_manager.c |
| `file_alloc` | file_manager.c:5420 | 파일에 페이지 할당 | btree.c, btree_load.c, query_manager.c, vacuum.c |
| `xstats_update_statistics` | statistics_sr.c:91 | 클래스 통계 갱신 서버 진입점 | network_interface_sr.cpp |
| `stats_analyze_mcv_list` | statistics_ndv.c:205 | MCV 후보 중 채택 개수 결정(통계 검정) | histogram_sampler_sr.cpp:312 |

## 2. 분석 내용 (함수별)

> 항목은 함수 단위로 기술한다 — 각 항목의 제목/선두가 함수·파일명이다. 새 분석도 함수명을 앞세워 추가할 것.

### 모듈 일반

- 영구 페이지 접근은 전부 버퍼풀 경유. `file_io.c`는 저수준 볼륨 I/O이지 힙/B-tree/카탈로그 페이지
  수정의 지름길이 아니다.
- 페이지 래치는 물리적 일관성, 트랜잭션 락은 논리적 일관성 — 서로 대체 금지.
- 온디스크 디스크립터/페이지 레이아웃 변경 시 디스크 호환성, 리커버리 레코드, TDE 플래그,
  check/dump 코드를 같은 서브시스템에서 함께 점검.
- `LOG_LSA`는 transaction/WAL 소유지만 storage 페이지가 page LSA 필드를 갖는다 — 플러시 코드는
  WAL 규칙을 보존해야 한다.
- 헤더에 `#error Belongs to server module`이 있으면 그 경계를 유지할 것.
- `statistics_cl.c`는 클라이언트, `statistics_sr.c`는 서버, SA는 둘 다 빌드.
- `es.c`는 모드를 가로지름: 클라이언트/SA는 `network_interface_cl.h` 경유 가능, 서버는 백엔드 직접 호출.
- ✅ **리뷰 체크포인트**: `file_io.c` 직접 호출로 버퍼풀을 우회하지 않는가?
- ✅ **리뷰 체크포인트**: 래치로 락을, 락으로 래치를 대신하려 하지 않는가?
- ✅ **리뷰 체크포인트**: 페이지 레이아웃/디스크 포맷 변경 시 리커버리(redo/undo), TDE, check/dump,
  디스크 호환성까지 짝으로 수정됐는가? 플러시 경로가 page LSA(WAL 규칙)를 보존하는가?
- ✅ **리뷰 체크포인트**: CS 빌드에 들어가는 파일인지(클라이언트 서브셋) 확인하고 서버 전용 API를
  호출하지 않는가?
- **index skip scan 리뷰 논점** (PR #7463): 선두 컬럼 NULL 케이스만이 아니라 **복합키 중간 NULL**에서도
  알고리즘이 성립하는지, 샘플링을 1회가 아니라 구간을 끊어 여러 번 해야 하는지 확인.
- **섹터 read 실패 경로에서 미초기화 ftab 포인터를 free하지 말 것** (CBRD-27285) — 에러 경로의 정리
  코드는 "그 시점까지 초기화된 것"만 해제해야 한다. 에러 경로 리뷰 시 각 자원의 초기화 시점 대조.
- **랜덤 프로브가 많은 플랜만 페이지 버퍼 크기에 비선형으로 민감하다**: TPC-H q19의 나쁜 플랜
  (part 구동, FK 인덱스 2M회 프로브)은 버퍼 8G에서 16G 대비 약 2배 악화된다(25s → 48s). 반면
  lineitem 구동 플랜은 버퍼 크기와 무관하게 ~5s로 일정하다(측정 기준 b572177a1, FK 인덱스 16개).
  즉 버퍼 크기 민감도는 플랜 모양의 함수이며, 비용 모델은 이 민감도를 전혀 반영하지 않는다.
  - ✅ **리뷰 체크포인트**: 성능 회귀를 버퍼 크기 탓으로 돌리기 전에 플랜 모양부터 확인하라 —
    버퍼 민감도가 크다는 것 자체가 프로브 폭주 플랜을 골랐다는 신호다.

### pgbuf_fix / pgbuf_unfix / pgbuf_set_dirty (page_buffer.c)

- 버퍼풀 프로토콜: 성공한 모든 `pgbuf_fix*()`는 `pgbuf_unfix*()` 또는 `pgbuf_set_dirty(..., FREE)`로
  짝을 맞춰야 한다. 수정 페이지는 unfix 전에 dirty 마크. 포인터를 널리파이하려면 `pgbuf_unfix_and_init()`.
- 래치 순서 준수: 부모/조상 페이지를 자식보다 먼저 fix.
- 락프리 RO 경로: fix는 `fcnt==0`, unfix는 `fcnt==1`에서 bail(측정 시점 L7636/L7708) → 단독 스캐너는
  항상 뮤텍스 경로로 떨어져 페이지당 BCB 뮤텍스 2왕복.
- **PGBUF_BCB(144B)는 mutex·read-mostly(VPID/iopage 포인터)·per-fix 쓰기 필드(fix count/
  latch/LRU 링크)를 한 캐시라인 세트에 섞고, `malloc` 테이블이라 16B 어긋나 BCB가 라인을 걸친다.**
  CBRD-27284가 이를 false sharing으로 보고 3라인 분리(144→192B, `alignas(64)`+`aligned_alloc`)를
  시도했으나 **perf c2c 재측정으로 반증돼 종결**(PR#7844 close, 2026-09-02). [출처 .52, 기준 04620b2ce vs addd1e955]
  - **실측 사실 (TPC-H SF10 Q21, 8192M/par6, 16 워커)**: 전체 Load-HITM의 32%가 **BCB 한 개**에
    몰린다 — `lineitem.fk_lineitem_l_orderkey` **루트 페이지**(Btid 19|16064|16065)의 BCB. 상관
    서브쿼리 프로브마다 모든 워커가 같은 루트를 fix/unfix하며 같은 `atomic_latch`를 RMW한다 →
    **true sharing**이지 무관한 BCB 간 false sharing이 아니다. 필드 배치로는 이 왕복을 없앨 수 없다.
  - **64B 분할의 역효과**: 분리된 read-mostly 라인(vpid·hash_next·iopage_buffer·LRU 링크)은
    스토어 샘플 0인데 HITM 21,863(latch 라인 21,695와 동수). 두 라인이 **128B 정렬 형제**라
    인접 라인 프리페치로 함께 끌려온다(규칙집 COH-03). 결과 전체 HITM 98,563 → 155,956(+58%),
    fix 경로 전송 1회→2회. 원자료 `.52:~/dev/tests/tpch/results/c2c_27284/`.
  - 벽시계: JOB 16G/par6 9/9 무변화 / TPC-H 8192M 블록 순차 A→B −6.2%는 **goto 전환 직후 첫
    rep +13% 페널티**(팔 무관)가 만든 수치, B→A 반전에서 +4.5%로 뒤집힘 → 차이 없음.
  - 구 측정치(TPC-H 8G −4.7%)는 2026-08-28 계약 경계(24094 포맷 + 샘플링 통계 결함)로 무효.
  - 열린 방향(미착수·미발번): 루트 페이지 fix당 latch RMW 빈도 자체를 줄이는 것([G] Tier-0 설계).
- ✅ **리뷰 체크포인트**: 모든 fix 경로(에러 경로 포함)에서 unfix가 보장되는가? 수정 후 dirty 마크가
  unfix보다 앞서는가?
- ✅ **리뷰 체크포인트**: 래치 종류(READ/WRITE)가 실제 작업과 일치하는가? 래치 순서(부모→자식)를
  어기지 않는가?

### pgbuf_ordered_fix (page_buffer.c:12141/12146)

- 힙/오버플로 순서 fix는 `PGBUF_WATCHER`가 group/rank 상태를 운반 — watcher를 쓰는 코드에서 우회 금지.
- `pgbuf_ordered_fix_release`의 패스트패스가 35,624B 스택 프레임(`sub $0x8b28,%rsp`, 측정 시점 L12155).
  64×64 워스트케이스 배열 때문인데 패스트패스는 그 배열을 쓰지 않는다.
- ✅ **리뷰 체크포인트**: `PGBUF_WATCHER`를 쓰던 경로에서 watcher 없이 페이지를 fix하지 않는가?

### pgbuf_search_hash_chain (page_buffer.c:7496)

- buf_hash_table(측정 시점 L554/L5581): 버킷 56B×2^20=56MB인데 히트 경로는 8B(hash_next)만 읽음 —
  mutex는 미스/insert 전용. SoA 분리 시 8MB. 해시가 pageid 순서를 보존하므로 분리 후 프리페치 가능.
- trylock→lock 패턴(측정 시점 L7513): 형식상 중복이나 trylock 대체로 성공 — 접어도 무익(비검토 대상 판정).
- **인덱스 중첩 루프 조인의 페이지 고정 비용은 버퍼 해시 체인의 BCB 미스다** (.51, PR#8196 헤드 `46fd2be49` release 프로파일 — 측정 조건은 src-query §2 「페이지 배치 실행(expr_batch) 프로파일」, 2026-10-31): Q3(직렬 32.7초)에서 `pgbuf_fix_release ()` 15.5%, 그 샘플의 약 60% 가 해시 체인 걷기(`bufptr = hash_anchor->hash_next`, `VPID_EQ (&bufptr->vpid, vpid)`, `iopage.prv.volid` 검사)이고 원자 CAS 는 6.5% 다. 조인 질의 축(prof_bucket): Q3 페이지 버퍼 28%·B-tree 29%·힙 28%·식 11%, Q9 32·25·23·12, JOB 16b 24·32·21·12, 17e 29·28·24·10 — 키 비교·읽기(`btree_compare_search_key`·`mr_index_readval_int`·`mr_cmpval_int`)는 합 4~5%. 바깥 행마다 루트부터 다시 내려가는 구조가 비용의 중심이다. — 정소희(.50) 2026-11-03

### pgbuf_hash_func_mirror (page_buffer.c:1500)

- bitrev8이 언롤 안 된 8회 루프로 버킷 로드 직전에 실행됨(-O2는 -funroll-loops 미포함).
  256엔트리 rodata 테이블로 대체 가능.

### pgbuf_copy_page_for_scan / pgbuf_copy_buffer_alloc (page_buffer.c:892/:855)

- memmove 프로파일 2.23%의 정체: `pgbuf_copy_page_for_scan`의 페이지당 16KB 복사(page_buffer.c:892).
  CBRD-27041의 의도적 설계 — 래치 없이 스캔하기 위한 사본.
- 복사 버퍼 크기는 sizeof가 아니라 offsetof + PGBUF_IOPAGE_BUFFER_SIZE로 계산해야 한다:
  `FILEIO_PAGE.page`가 `char[1]` 유연 배열이라 `sizeof (struct pgbuf_copy_buffer)`로 잡으면 페이지
  페이로드만큼 과소 할당된다. 현재 소스는 `PGBUF_COPY_BUFFER_ALLOC_SIZE = offsetof (struct
  pgbuf_copy_buffer, iopage_buf) + PGBUF_IOPAGE_BUFFER_SIZE` 관용구를 쓰고(page_buffer.c:849-852,
  "CRITICAL: sizeof ... under-allocates" 주석 포함), `PGBUF_IOPAGE_BUFFER_SIZE` 자체도
  page_buffer.c:118에서 동일한 offsetof 방식으로 정의된다. `pgbuf_copy_buffer_alloc ()`(:855)이 이
  매크로로 malloc하고, 해제는 `pgbuf_copy_buffer_free ()`(:880)와 짝을 이룬다.
  (기준: CBRD-27094 @ faf5a3b2a, 행번호 재검증됨)
- ✅ **리뷰 체크포인트**: pgbuf 계열 구조체를 memcpy/할당하며 `sizeof`를 그대로 쓰는 코드가 보이면
  유연 배열 페이로드 누락을 의심하고 offsetof 관용구로 바꾸도록 지적한다.

### pgbuf_lock_page (page_buffer.c:7975) — `Num_page_locks_acquired` 의 정체

- **`Num_page_locks_acquired` 는 락 매니저 카운터가 아니다 — 사실상 페이지 첫 접근(버퍼 적재) 횟수다** (.50, `519cc1a43`, 2026-09-11 실측 · 줄은 develop
  `2d925cb86`): `PSTAT_LK_NUM_ACQUIRED_ON_PAGES` 가 증가하는 곳은 `pgbuf_lock_page ()` 끝(page_buffer.c:8070) 한 곳뿐이고, VPID 가 버퍼 락 체인에 없어 새로 걸고
  `PGBUF_LOCK_HOLDER` 가 될 때 센다(기다리면 `PSTAT_LK_NUM_WAITED_ON_PAGES`). 이름 때문에 트랜잭션 락으로 오해하기 쉽다(`Num_object_locks_*` 가 그쪽). TC
  `cbrd_20145_1` 의 debug 답안이 27→25 로 바뀐 것은 이 값이고, 같은 답안의 객체 락 카운터는 전부 그대로였다. — 정소희(.50) 2026-10-28
  - ✅ **리뷰 체크포인트**: statdump 의 `Num_page_locks_*` 변화를 락 경합 변화로 읽지 않는다 — 버퍼 적재(미스) 횟수의 변화다.

### btree_search_nonleaf_page (btree.c:5235)

- **UB: start_col 미초기화** — 선언 btree.c:5242(develop 95b79e7ed에서 미초기화 잔존 재확인).
  MIDXKEY 분기에서만 대입되는데 이진탐색 루프의 `right_start_col = start_col` /
  `left_start_col = start_col`(측정 시점 L5349/L5354)에서 무조건 읽는다. 단일컬럼 인덱스 전부 해당.
  리프 쌍둥이 `btree_search_leaf_page`(:5583)는 정상. 수정 c44ccf767은 join-perf-analysis 브랜치에만
  있고 develop에 아직 없음.
- 외부 호출자 0인데 exported(btree.h:910) → 자기 호출이 PLT 경유. btree.c:1260 주석은 "parallel
  index scan needs it"이라 하나 git grep상 btree.c 밖 호출자 없음. static이면 끝.
  `btree_reset_common_prefix_page_info`(btree.c:1769)도 non-static(헤더 선언 없음)인데 호출자는
  btree.c 내부뿐 — 같은 문제.
- start_col 미초기화(위 첫 항목)는 develop `1802aa581` 에도 그대로다(btree.c:5308 선언, 2026-11-03 재확인). 수정 PR#8353(CBRD-27862, .51)이 0 으로 초기화한다 — 머지됨(develop `53d6bdfd2`, 2026-11-09). — 정소희(.50) 2026-11-03
- **인덱스 스캔의 검색 키 경계(DOMAIN_KEY_BOUND, CBRD-27583)는 키가 있는 경계마다 항상 만들어진다** (.51, CBRD-27361 헤드 `0efc06bf1`, 2026-11-01): `xasl_generation.c` 의 경계 결정(14580~)이 같은 도메인 쌍(INT 열 = INT 값)에도 `DOMAIN_COMPARE_DIRECT`(cmp = 그 형의 pr_type, 변환 없음)를 담는다. 따라서 `btree_search_leaf_page`·`btree_search_nonleaf_page` 의 `bound` 는 질의의 인덱스 스캔에서 NULL 이 아니고, NULL 은 삽입·삭제·고유 검사 같은 자기 도메인 키 탐색이다. — 정소희(.50) 2026-11-03
- **`btree_search_nonleaf_page ()` 에 page_bounds 를 넘기는 곳은 `btree_split_node_and_advance ()` 하나이고, insert list 의 `m_use_page_boundary_check` 가 켜질 때뿐이다** (.52, PR#8353 헤드 `6b0ca5566`, 2026-11-03 — 리뷰 질문 대응): 이 플래그는 `btree_insert_list::prepare_list ()`(온라인 인덱스 생성 `index_builder_loader_task::execute ()`, btree_load.c)만 켠다. 질의 스캔·일반 INSERT/DELETE·고유 검사는 NULL. 후속 Sub-task CBRD-27902(page_bounds). — 정소희(.52) 2026-11-09

### btree_compare_key (btree.c:20048)

- 스캔 불변(키 타입·collation)을 비교마다 재검증 — 20여 비교 캐스케이드를 통과한 뒤에야 cmpval
  간접호출에 도달.

### btree_range_scan_resume (btree.c:25750)

- 리프 재사용 기계: 저장한 리프 LSA가 같으면(LSA_EQ) 페이지 재사용 → 아니면 min/max 키 범위 확인 →
  재탐색 → 최후에 루트부터 하강. 이 기계를 확장할 때의 함정 2개:
  - `btree_leaf_is_key_between_min_max`(:5415)는 비MIDXKEY에서 무조건 BETWEEN을 반환한다
    (containment 판정이 아님).
  - `BTREE_IS_PAGE_VALID_LEAF`(:290)는 페이지가 해당 BTID 소속인지 검증하지 않는다.

### btree_prepare_bts (btree.c:16341)

- ~80B `FILTER_INFO`를 프로브마다 복사(내용 동일, 측정 시점 L16596 — develop 정의는 :16341로 이동).

### xbtree_find_unique (btree.c:28334) — S_SELECT 의 잠금 승격과 무잠금 예외

- **MVCC 클래스의 `S_SELECT` 유니크 조회는 S_LOCK 으로 승격되고, 무잠금은 카탈로그 클래스와 `_db_histogram` 둘뿐이다**
  (.51, PR#7900 리뷰 2026-09-09 · 머지 `0d0809963` 반영, develop `2d925cb86` 재확인): `tf_is_catalog_class`(transform.c:547 — `ct_Classes` 11개, `_db_class`·
  `_db_attribute`·`_db_index` 등이고 `_db_histogram`·`_db_user` 는 없다)면 dirty snapshot + `btree_key_find_unique_version_oid` + NULL_LOCK(btree.c:28402),
  `_db_histogram`(`OID_CACHE_HISTOGRAM_CLASS_ID`)이면 **committed snapshot**(`mvcc_satisfies_committed`) + NULL_LOCK(:28408, CBRD-27369 `0d0809963` 에서 추가),
  그 밖의 사용자 클래스는 같은 dirty snapshot 에 `btree_key_find_and_lock_unique` + S_LOCK 으로 `scan_op_type` 을 `S_SELECT_WITH_LOCK` 으로 바꾼다(:28421-28426 —
  op_type 이 S_SELECT 여도 잠근다). `need_skip_mvcc_snapshot` 의 `_db_user`·`_db_synonym`·`_db_histogram`(:28452-28457)은 컴파일 시점 내부 조회가 RR 트랜잭션 스냅샷을 만들지 않게
  하려는 것이다(`_db_user`·`_db_synonym` 은 CBRD-24311 `de88d1ea7`, `_db_histogram` 은 CBRD-26202 `aabba8d1e` #7180). — 정소희(.50) 2026-10-28
  - ✅ **리뷰 체크포인트**: 히스토그램 읽기 경로를 바꿀 때 트랜잭션 스냅샷을 새로 만들면 안 된다 — RR 세션의 스냅샷 시점이 문장 실행이 아니라 컴파일로 당겨진다.

### btree_check_foreign_key (btree.c:26184) — FK 검사의 부모 행 락

- **FK 검사는 부모 행에 S 락을 트랜잭션 끝까지 유지한다** (.51, release `33d134239`·debug `959314906`, 2026-10-21~23 · develop `2d925cb86` 재확인):
  `btree_check_foreign_key ()` 가 `xbtree_find_unique (…, S_SELECT_WITH_LOCK, …)` 로 부모를 찾고(btree.c:26255), 바로 아래 `/* TODO: For read committed... Do we need
  to keep the lock? */`(:26276) 가 남아 있다. 그래서 부모의 키가 아닌 컬럼 UPDATE(행 X)와 자식 INSERT(부모 행 S)가 서로 막는다. **미수정** — CBRD-27463 PR#8198
  (부모 행 락 제거) 열림 → §3. — 정소희(.50) 2026-10-28
- **FK 탐색(`xbtree_find_unique (…, S_SELECT_WITH_LOCK, …)`)이 기다리는 상대는 부모 키를 넣거나 지운 트랜잭션의 MVCCID 다 — 부모 행의 키가 아닌 열을 커밋하지 않고 UPDATE 해 둔 행 X 락은 FK 검사를 막지 않는다** (.51, develop `226352283`, 2026-11-03): `btree_key_wait_out_conflicting_writer ()`(btree_lock.cpp:56) → `btree_key_wait_for_tran_end ()`(btree_lock.cpp:100) → `logtb_wait_for_tran_end ()` → `lock_transaction_mvccid ()`. 실측: 6초 쥐고 있어도 자식 INSERT 즉시 성공. 락 타임아웃 재현은 부모 키를 커밋하지 않고 INSERT 해 둔 세션 + `set transaction lock timeout 1`.
  - ⚠ **위 항목과 어긋난다** — 위 항목(.51, 2026-10-21~23)은 "부모의 키가 아닌 컬럼 UPDATE(행 X)와 자식 INSERT(부모 행 S)가 서로 막는다" 이고, 이 실측은 UPDATE 를 먼저 쥔 순서에서 자식 INSERT 가 막히지 않았다. 순서(자식 INSERT 먼저 → 부모 UPDATE)별로 다시 재기 전까지 "서로" 는 확정이 아니다. — 정소희(.52) 2026-11-09
- **같은 로직의 키 1개 판 `btree_check_foreign_key ()`(btree.c:26704 — 외래 키를 더할 때 기존 행을 검사하는 `xlocator_check_fk_validity ()` locator_sr.c:11919 가 부른다)는 두 출구에서 다 놓아 CBRD-27845 의 표현 고정 누수에 해당 없다** (.51, develop `226352283`, 2026-11-03). — 정소희(.52) 2026-11-09

### btree 레코드의 키 위치 — btree_read_record_without_decompression (btree.c)

> 기준 (.51, CBRD-27361 헤드 `0efc06bf1` + CBRD-27862 로컬 커밋 `83db0659a`, 2026-11-01).

- **leaf 레코드의 키 위치**: 첫 OID 8 → (고유 인덱스이고 첫 OID slotid 칸에 `BTREE_LEAF_RECORD_CLASS_OID` 면 클래스 OID 8) → (첫 OID volid 칸에 `BTREE_OID_HAS_MVCC_INSID` 면 8) → (`BTREE_OID_HAS_MVCC_DELID` 면 8) → 키. `BTREE_LEAF_RECORD_OVERFLOW_KEY` 면 키 자리에 overflow VPID. fence 레코드도 같은 배치로 읽힌다. 레코드 플래그는 첫 OID 의 slotid 칸, MVCC 플래그는 volid 칸(둘 다 `OR_GET_SHORT`). — 정소희(.50) 2026-11-03
- **non-leaf 레코드의 키 위치**: 고정부(child pageid 4, volid 2, key_len 2 = `NON_LEAF_RECORD_SIZE` 8, 빅엔디언) 바로 뒤. key_len 음수면 overflow 키. non-leaf 키의 도메인은 `btid->nonleaf_key_type`(`btree_generate_prefix_domain` — BIT 만 VARBIT 로 바뀌고 나머지는 key_type 그대로). — 정소희(.50) 2026-11-03
- 정수 키 이미지(원시 바이트)는 src-object §2 「mr_data_readval_int / mr_index_readval_int」.
- **단일 컬럼 SHORT/INT/BIGINT 인덱스에서 같은 형 검색 키(경계 없음, 또는 DIRECT·같은 형 cmpval·변환 없음)면 두 이진 탐색이 레코드의 키 이미지를 직접 비교한다 — 그 밖은 기존 DB_VALUE 경로** (.51, CBRD-27361 헤드 `0efc06bf1` + CBRD-27862 로컬 커밋 `83db0659a`, 2026-11-01 — 머지본 PR#8353 squash `53d6bdfd2`(2026-11-09)에서 심볼·조건 재확인): `btree_integral_search_key_*`, `btree_leaf_record_key_image`, `btree_non_leaf_record_key_image`. 같은 PR 이 `btree_search_nonleaf_page` 의 `start_col` 을 0 으로 초기화했다(§3 해소). 후속 Sub-task: CBRD-27900(정수 교차 경계)·27901(MIDXKEY 측정 — src-object §2 「pr_midxkey_compare」)·27902(page_bounds). — 정소희(.52) 2026-11-09

### btree_locate_key — 비용 구성 (JOB 113 직렬)

- **`btree_locate_key` 28.5% = leaf 탐색 10.8 + non-leaf 탐색 8.4 + 자식 고정 4.0 + 루트 고정 1.8 + unfix 1.8 + 노드 헤더 1.1** (.51, CBRD-27361 헤드 `0efc06bf1`, JOB 113 직렬, VTune sw hotspots, CPU 192s, 2026-11-01). 레코드 읽기의 `or_init` 자기 시간(3.8%)은 or_init 자체(포인터 대입뿐, ALWAYS_INLINE)가 아니라 그 직후 레코드 첫 접근의 캐시 미스가 인라인 구간에 잡힌 것이다(힙 쪽 같은 현상은 src-base §2 「or_mvcc_get_repid_and_flags」). — 정소희(.50) 2026-11-03

### btree 통계의 접두 distinct(pkeys) — btree_get_stats_duj1_estimate / btree_get_stats_prefix_value_hash (btree.c, PR#8237 머지본)

- **다중 컬럼 인덱스의 접두 distinct 는 레벨마다 예산 안에서 skip scan 으로 센다 — 다 세면 그 값(정확), 예산을 넘기면 키 저수지 표본의 Duj1 추정과 센 값 중 큰 것, 예산 상한에 걸려 세지 못한 레벨은 Duj1 이다** (.50, PR#8237 head `3a53a044b` 정적 2026-10-27 → 머지본 develop `1802aa581` 재확인 2026-11-03, btree.c:7724-7770): 마지막 레벨(키 전체)은 세지도 추정하지도 않는다(저수지가 고유한 B-tree 키라 Duj1 이 키 수로 퇴화). 단일 컬럼 인덱스는 이 단계를 건너뛴다. 저수지 4,096칸(`BTREE_STATS_DUJ1_SAMPLE`, :320) 위에서 `D = n·d / (n − f1 + f1·n/N)`(`btree_get_stats_duj1_estimate ()`, CBRD-26903), 결과는 `MIN (추정, total_keys)` 로 잘린다(:7686) — 그래서 `keys >= pkeys` assert 는 안전하다. 원소 해시는 `mht_valhash ()` 대신 64비트 FNV-1a `btree_get_stats_prefix_value_hash ()`(:7461) — 문자열은 콜레이션 비교 단위로 섞고(`btree_get_stats_hash_string ()` :7370), NULL 은 `~0ULL` 표지(:6828). 리뷰 지적 R1(VARCHAR 뒤 공백)·R2(float NUMERIC 음수 scale)·R3(문자열 PJW 충돌)을 다룬 커밋은 `10c6793c0`("Hash strings by their collation units and fix the negative scale of a float NUMERIC")이고 PR#8237 은 `0604b690b` 로 머지됐다. — 정소희(.50) 2026-11-03

### heap_scancache_start_internal (heap_file.c:6359)

- **힙 스캔의 IS_LOCK과 compactdb의 X_LOCK 상호 배제가 스캔 중 페이지 재-fix의 안전 근거다**:
  힙 스캔은 `heap_scancache_start_internal`(heap_file.c:6359)에서 `is_queryscan`일 때
  `lock_scan (thread_p, class_oid, LK_UNCOND_LOCK, IS_LOCK)`을 획득한다(heap_file.c:6387). 반면
  compactdb 경로는 `xheap_reclaim_addresses`(heap_file.c:5731)에 들어가기 전에 클래스에 X_LOCK을
  잡으므로(src/storage/compactdb_sr.c:625) 두 경로는 상호 배제되고, 스캔 도중 페이지 dealloc이
  끼어들 수 없다. S_END 시점에 페이지를 다시 fix하는 코드가 안전한 근거가 바로 이 락 불변식이지
  페이지 래치가 아니다. (기준: CBRD-27094 @ faf5a3b2a. 원 메모의 `heap_file.c:6806 부근
  heap_scancache_start` 참조는 행 번호 확인 필요 — 당시 소스와 불일치, 실제 위치는 6359/6387이며
  심볼도 `heap_scancache_start_internal`이다.)
- ✅ **리뷰 체크포인트**: 힙 스캔 경로에서 락을 조기 해제하거나 락 없이 페이지를 재-fix하는 변경은
  이 IS_LOCK↔X_LOCK 배제 불변식을 깨므로 거부 대상이다.
- **래치 없는 스캔 사본(로컬 캐시 읽기)은 `copy_to_local_cache && is_queryscan` 일 때만 켜지고, 사본 버퍼 할당이 실패하면 에러 없이 COPY 로 강등된다**
  (.52, `a7a1db84b`, 2026-09-16 · 줄은 develop `2d925cb86`): `heap_scancache_start_internal`(heap_file.c:6436)이 `pgbuf_copy_buffer_alloc ()` 이 성공할 때만
  `read_mode = HEAP_SCAN_READ_LOCAL_CACHE` 로 두고(:6531-6542), 실패는 `er_log_debug` 한 줄뿐이다 — 코드 주석도 "OOM contract (pinned): degrade to COPY,
  no er_set, no error return"(:6536). 켜지면 `heap_next` 계열이 `HEAP_SCAN_IS_LOCAL_CACHE_READ` 일 때 새 페이지마다 `pgbuf_copy_page_for_scan` 으로 16KB 를
  복사한다(:7725, :8066). CBRD-27041 `b334446d6` 의 설계. 성능 저하가 에러 없이 일어난다. — 정소희(.50) 2026-10-28
  - ✅ **리뷰 체크포인트**: 같은 질의의 힙 스캔 성능이 들쭉날쭉하면 이 강등(사본 버퍼 OOM → COPY)을 먼저 의심한다 — 에러 로그에 남지 않는다.

### heap_next_internal (heap_file.c:7545) — 힙 스캔의 fix 단위

- **힙 스캔은 페이지 단위로 fix 를 들고 가고, 로컬 캐시 모드면 새 페이지마다 프레임을 복사한 뒤 사본에서 슬롯을 걷는다**
  (.52, 2026-10-01 · develop `2d925cb86` 재확인): `scan_cache->cache_last_fix_page` 면 마지막 fix 페이지를 들고 있다가 다음 행이 같은 VPID 면 unfix 하지 않는다
  (heap_file.c:7632-7640). 로컬 캐시 모드에서는 그 VPID 가 이미 사본에 있으면 fix 자체를 건너뛰고(:7641-7650), 새 페이지면 READ 래치 아래
  `pgbuf_copy_page_for_scan` 으로 프레임을 복사한다(:7717-7727). 원 페이지는 보이는 행을 돌려주거나 다른 페이지로 넘어갈 때까지 fix 를 유지해, 사본의
  슬롯을 보는 동안 vacuum 이 그 페이지를 dealloc 하지 못하게 한다(:7719-7723 주석). 사본은 undo 를 적용하지 않은 원본 프레임이고 스캔 캐시(스레드) 전용이라
  리더 간에 공유하지 않는다. record-info 스캔은 로컬 캐시를 쓰지 않는다. CBRD-27041 `b334446d6`. — 정소희(.50) 2026-10-28

### heap_prepare_get_context / heap_get_mvcc_header / heap_get_record_data_when_all_ready (heap_file.c:7069/:7304/:7391)

- 힙 프로브 1행당 같은 슬롯을 3~4회 재탐색: prepare_get_context(측정 시점 L7098 slot0 + L7106) →
  get_mvcc_header(L7330) → get_record_data(L7430). PEEK이면 3·4번째 탐색은 비트 단위로 동일한 작업.
  spage 계열 합계 프로파일 7.6%.
- `or_header_size`(src/object/object_representation.c:5771): 6명령어 함수가 PLT 경유로 호출되며
  가변길이 속성당 4회 호출(같은 값 반환).
- `or_mvcc_get_repid_and_flags`(src/object/object_representation.c:399): 형제 3개는 same-TU
  ALWAYS_INLINE인데 이것만 타 TU+PLT → OR_BUF 스택 실체화. 피호출자 1.35% > 호출자 0.64%.

### heap_get_visible_version_internal / heap_get_visible_version_from_log (heap_file.c:26469/:26183)

- **`heap_scancache_start (…, NULL snapshot)` 은 "최신 커밋 버전"이 아니라 최신 물리 버전을 준다** (.51, 2026-09-16 PR#7900 리뷰로 확정 · 줄은 develop `2d925cb86`):
  `heap_get_visible_version_internal` 은 스캔 캐시에 `snapshot_fnc` 가 없으면 `mvcc_snapshot = NULL` 로 두고(:26504-26510) 가시성 검사도 `prev_version_lsa`
  추적도 건너뛴다. 커밋 버전이 필요하면 `mvcc_satisfies_committed` 같은 snapshot fn 을 명시해야 한다(TOO_NEW → `heap_get_visible_version_from_log`). — 정소희(.50) 2026-10-28
- **snapshot 이 있으면 TOO_NEW 는 로그의 구버전 체인을 따라가고 TOO_OLD 는 곧바로 "만족 안 함"이다** (.51, `a910e8e6e`, 2026-09-17 · 줄은 develop `2d925cb86`):
  `snapshot_fnc` 결과가 TOO_NEW 면 `heap_get_visible_version_from_log`(:26183)가 `prev_version_lsa` 체인을 따라 SATISFIED 가 나올 때까지 반복하고(:26217 루프)
  끝까지 없으면 `S_DOESNT_EXIST`, TOO_OLD 는 즉시 `S_SNAPSHOT_NOT_SATISFIED`(:26528-26543). 키가 바뀌지 않는 in-place 갱신은 B+tree leaf 객체의 MVCC 정보를
  바꾸지 않으므로 `btree_key_find_unique_version_oid`(btree.c:27060)는 leaf 의 MVCC 정보만으로 가시성을 판정한다(:27125-27133 `btree_record_satisfies_snapshot`).
  — 정소희(.50) 2026-10-28

### heap_get_class_oid_from_page (heap_file.c:19455)

- class OID를 행마다 페이지에서 재유도(측정 시점 L25451: class_oid에 NULL 전달 시 매행
  `heap_get_class_oid_from_page` 호출) — 유일 소비처는 scan_cache에 이미 같은 값을 갖고 있음.

### heap_attrinfo_read_dbvalues / heap_attrvalue_read (heap_file.c:11363/:11205)

- **`heap_attrinfo_read_dbvalues` 는 복사가 아니라 포인팅이다 — 비압축 문자열 DB_VALUE 는 레코드 버퍼를 가리키고 `need_clear=false`**
  (.52, `a7a1db84b`, 2026-09-16 · 줄은 develop `2d925cb86`): `heap_attrvalue_read`(:11205)가 `heap_attrvalue_point_fixed/variable`(:10851/:10878)로 RECDES 안
  위치를 잡고, `heap_attrvalue_transform_to_dbvalue` 가 `data_readval (…, copy=false)`(:10995)를 부른다(주석 :11173 "Character data is decoded without
  copying"). 문자열은 `mr_readval_string_internal` 이 압축이 없으면 `buf->ptr` 를 그대로 물고(object_primitive.c:11005), 압축된 문자열은 copy=false 여도 새 버퍼로
  풀어 `need_clear=true` 다(:10953). NUMERIC 은 `db_make_numeric` 이 DB_VALUE 내부 버퍼로 복사하므로 포인팅이 아니다(:8799 주석 — 원 메모의 "NUMERIC 도
  레코드를 가리킨다" 를 정정, `a7a1db84b` 에서도 같았다). **문자열 값의 수명 = 레코드(페이지 또는 페이지 사본)의 수명**. — 정소희(.50) 2026-10-28
  - ✅ **리뷰 체크포인트**: 스캔 셀을 행 밖으로 들고 나가는 코드(프로그램 셀 캐시, 리스트 지연 기록)는 여기서 깨진다 — 문자열 값은 다음 행·다음 페이지로 넘어가면 무효다.

### heap_attrinfo_set_converted — 대입 값을 캐스트 없이 넣는 조건 (heap_file.c)

- **`heap_attrinfo_set_converted ()` 는 develop `ff06fc639`(PR#8378, CBRD-27847) 부터 정밀도·코드셋·콜레이션까지 열과 정확히 맞는 비소유 문자열·비트 문자열도 캐스트 없이 빌려 넣는다 — 그 전(`1802aa581`)에는 매개변수 없는 고정 크기 타입만 캐스트 없이 넣고, 같은 문자열·비트 문자열도 행·열마다 캐스트로 사본을 만들었다** (.50, 1802aa581, 2026-11-03): 머지 전 지름길 조건이 `heap_attrinfo_is_fixed_copy_type ()`(heap_file.c:12855, 정수·실수·날짜·MONETARY)뿐이라 VARCHAR 등은 `tp_value_auto_cast_with_precision_check_converter ()`(heap_file.c:12921) → `tp_value_cast_internal ()` → `db_char_string_coerce ()` → `qstr_coerce ()`(string_opfunc.c:9986 `db_private_alloc`)로 갔다. gdb(SA, release): INSERT…SELECT·UPDATE 47개 대입이 모두 캐스트. CBRD-27583(52193efa9) 이전 `heap_attrinfo_set ()` 은 `tp_domain_check (…, TP_EXACT_MATCH)` 가 맞으면 `setval (copy=false)` 로 빌려 넣었다. **머지됨 — develop `ff06fc639`(PR#8378, 2026-11-09)**: 비소유 정확 일치 값을 빌리게 고침(같은 문장 캐스트 47 → 12, 문자열 열당 명령/행 1,738 → 824). 대입 값의 소유는 src-query §2 「UPDATE·INSERT…SELECT 의 대입 값」, CHAR 채움의 함정은 src-object §2 「pr_pad_char_to_precision / qstr_pad_string」.
  - ✅ **리뷰 체크포인트**: 대입 값을 빌려 넣는 변경은 원본 DB_VALUE 의 소유(`DB_NEED_CLEAR`)를 본다 — 재평가 경로(src-transaction §2 「locator_mvcc_reev_cond_assigns」)가 소유 값을 대입 직후 지운다. — 정소희(.52) 2026-11-09

### heap_classrepr_get — 클래스 표현 캐시 (heap_file.c)

- **클래스 표현 캐시는 항목 1024개 고정이고 늘지 않는다 — 고정이 샌 항목은 무효화 때 해시·LRU 에서 떨어져 서버 수명 동안 한 칸을 잃는다** (.51, develop `226352283`, 2026-11-03): `HEAP_CLASSREPR_MAXCACHE`(:106). `heap_classrepr_entry_alloc ()` 의 expand_list 는 "not supported"(NULL), 그러면 `heap_classrepr_get ()` 은 캐시 밖 디스크 표현을 돌려준다. LRU 재사용은 fcnt == 0 만 고른다(:1916). 무효화 `heap_classrepr_decache_guessed_last ()`(:1449 — 루트 클래스 힙의 레코드 갱신 `HEAP_MAYNEED_DECACHE_GUESSED_LASTREPRS` :410, 트랜잭션 끝·롤백 `decache_heap_repr`)는 fcnt > 0 이면 해시·LRU 에서 떼고 force_decache 만 세운다. 고정이 새던 사례는 CBRD-27845(src-transaction §3). — 정소희(.52) 2026-11-09

### heap_attrvalue_get_key (heap_file.c:14682) — 다중 열 키의 midxkey 버퍼

- **`heap_attrvalue_get_key ()` 는 다중 열 인덱스 키의 midxkey 버퍼 크기를 행 레코드 전체 길이에서 잡는다 — 키가 아니라 행이 길면 다중 열 키는 할당 버퍼를 갖는다** (.51, develop `226352283`, 2026-11-03): 크기는 `recdes->length`(:14744 — 함수 인덱스 결과를 더함)이고 `DBVAL_BUFSIZE`(4096, btree.h:531)를 넘으면 `db_private_alloc` 한다(:14756) — 행이 길면(저장 길이, 즉 문자열 압축 뒤) 할당 버퍼다. `locator_check_foreign_key ()` 는 반복문 안의 출구에서만 그 값을 비우고 error 레이블(:4188)은 비우지 않아, 오류 출구에서 남았다(**머지됨 — PR#8394 두 번째 커밋, develop `5d4f780df`**). debug 서버는 요청 끝 `restrack_assert`, 덤프 `first_caller=heap_file.c:14756`. 결정론 재현: 부모 분할 식 `100 div a` 에 a = 0 인 키 → FK 가지치기(`partition_attrinfo_get_key ()` 의 분할 식 평가)가 -539 로 끝남 + 압축되지 않는 6,144자 행(SHA-512 16진 48개). `repeat ('x', 5000)` 은 압축돼 레코드가 짧아 재현이 안 된다(실측 recdes 길이 수십~수백 바이트).
  - ✅ **리뷰 체크포인트**: 이 함수로 키를 얻는 호출자는 오류 출구까지 그 DB_VALUE 를 비운다 — 짧은(압축되는) 행으로 만든 TC 는 할당 경로를 타지 않는다. — 정소희(.52) 2026-11-09

### xstats_update_statistics (statistics_sr.c:91)

- **파티션 테이블 부모 NDV를 자식 합산으로 만들면 과대추정** — 자식 간 값 중복이 무시된다.
  (CBRD-26936 계열에서 실측)
- **저장된 btree NDV는 불신 대상** — 실측에서 저장값 587K vs 실제 11 수준의 괴리 사례. (동일 계열)
- varchar 통계의 정밀도 캡 제거는 플랜을 바꾼다 — 통계 표현 변경은 반드시 플랜 diff 회귀 확인. (동일 계열)
- **통계/MCV 코드 변경은 저장된 히스토그램에 소급되지 않아 재생성이 필수다**: 통계 산출 코드를
  고쳐도 이미 카탈로그에 저장된 히스토그램에는 반영되지 않으므로, 수정 후 히스토그램을 재생성해야
  비로소 새 로직이 관측된다. 실제 검증은 재생성 후 movie_info.info의 MCV 개수를 확인하는 절차로
  했고(Horror 포함 ~300개 기대), 당시 쓰던 `SHOW HISTOGRAM movie_info ON info` 구문은 커밋
  61ce121e0([CBRD-26959] Retire ANALYZE TABLE and SHOW HISTOGRAM)에서 폐지되어 현재는 csql
  `;info histogram`으로 확인해야 한다.
- ✅ **리뷰 체크포인트**: 통계 산출 코드 변경 PR의 성능/정확도 수치가 히스토그램 재생성 후 값인지
  확인할 것 — 재생성 없이 낸 수치는 이전 통계로 측정된 무효 수치다.
- **행 수의 heap 메타데이터 폴백은 "NDV 는 실려 왔는데 행 수가 0" 일 때만 탄다** (.50, `519cc1a43`, 2026-09-16 · 줄은 develop `2d925cb86`):
  `stats_update_statistics_internal` 은 `use_provided_ndv` 이고 `class_attr_ndv->total_rows > 0` 이면 그 값을 쓰고(statistics_sr.c:368-375), **0 일 때만**
  `heap_get_num_objects ()` 로 떨어진다(:376-383). NDV 가 아예 없으면 서버가 `xstats_collect_ndv_by_fullscan_reservoir` 로 직접 센다(:387-395). 정상 경로(히스토그램
  풀스캔)는 행 수를 같이 실어 보내므로 폴백에 들어오지 않는다 — 아래 「통계 카운트의 표현 폭」의 `heap_get_num_objects` 반환값 결함이 오래 안 드러난 이유이고,
  트랜잭션 안에서 `UPDATE STATISTICS` 를 부르는 경우처럼 폴백을 타야 노출된다(현재 계약). — 정소희(.50) 2026-10-28
- **B-tree 샘플링은 리프 5,000장까지만 읽는다 — 그 이하 인덱스는 샘플링이어도 정확값** (.51, 69ffb9aaf, 2026-11-05): `STATS_SAMPLING_LEAFS_MAX 5000`(statistics.h:44). 실측 600K 행(리프 934)에서는 ALL CLASSES 도 (200000,600000) 으로 같았다. 통계 결함의 재현·TC 는 리프가 5,000장을 넘어야 한다.
  - TC 크기 줄이기: 4K 페이지 DB(`--db-page-size=4K --log-page-size=4K`)에 정수 두 열 100만 행이면 리프 약 6,400장(80만 행이면 5,096장). 문자열 키는 리프 공통 접두 압축 때문에 리프가 크게 늘지 않는다(400바이트 키 4만 행이 리프 817장). — 정소희(.52) 2026-11-09

### stats_analyze_mcv_list (statistics_ndv.c:205)

- **통계 검정 로직이며 "1% 고정 규칙"으로 퇴행한 전례가 있다**:
  `stats_analyze_mcv_list`(statistics_ndv.c:205 — 원 메모의 `:202`는 행 번호 확인 필요, 당시 소스와
  불일치)는 초기하분포 기반 연속성 보정 Wald 신뢰구간 하한
  (`mcv_counts[num_mcv-1] > selec * samplerows + 2 * stddev + 0.5`)으로 MCV 채택 개수를 정한다.
  과거 df937b482가 이를 "샘플 비null 행의 1% 이상"이라는 고정 임계값으로 바꾸고
  stadistinct/stanullfrac/totalrows 인자를 `(void)` 캐스팅으로 버렸는데, 그 결과 movie_info.info가
  MCV 300캡 중 12개만 채택되어 'Horror' 1,466배·6개 장르 IN 1,477배·cast_info.note
  '(voice: English version)' 839배 과소추정이 났고 이것이 JOB 30건 divergence의 1순위 원인이었다
  (격차 약 106초; 직접 원인 18b 18c 31a 31c 25a 25c 30a 30c 28b 8a, 잠재 9d/12/13). 리버트 커밋
  bb9b53e46으로 원래 기준이 복원되며 mi.info MCV 12→300개, Horror 추정 오차 1,466배→7%가 되었다
  (퇴행 기준 바이너리 ba0d955ee). 호출부는 src/optimizer/histogram/histogram_sampler_sr.cpp:312
  (원 메모의 `:290`은 행 번호 확인 필요 — 당시 소스와 불일치)이며, 전수 reservoir 스캔에서
  stadistinct=모집단 비null NDV, stanullfrac=0.0, samplerows=reservoir 비null 크기, totalrows=정확한
  모집단 비null 행수로 매핑해 넘긴다. (기준: CBRD-27094 @ faf5a3b2a, 행번호 재검증됨)
- ✅ **리뷰 체크포인트**: MCV 채택 로직 변경이면 시그니처의
  stadistinct/stanullfrac/samplerows/totalrows가 실제 계산에 쓰이는지(다시 `(void)` 처리되지
  않았는지), 전수 스캔의 비null 공간 매핑 규약(stanullfrac=0, totalrows=비null 모집단) 유지를 모두
  확인할 것.

### `catcls_update_class_stats()` — 카탈로그 통계 칸 갱신 (catalog_class.c)

`UPDATE STATISTICS` 의 마지막 단계다. `stats_update_statistics_internal()`(statistics_sr.c:443)이
`catalog_add_representation()`·`catalog_add_class_info()` 로 **내부 카탈로그**(옵티마이저가 읽는 곳)에
통계를 기록한 뒤 이 함수를 불러, 그 사실을 **사용자에게 보이는 `_db_class` 행**에 반영한다.
고치는 칸은 둘뿐이다 — `catcls_update_or_value_class_stats_fields()` 가
`checked_time`(수집 시각, timestamp→datetime)과 `statistics_strategy`(전수스캔 여부, int)만 바꾼다.

`_db_class` 행이 직렬화된 OR 형식이라 "컬럼 하나만 UPDATE" 가 없고, 전체를 풀었다 다시 싼다:

```
①  catcls_find_oid_by_class_name              대상 클래스의 _db_class 행 OID
②  ct_Class.cc_classoid / catalog_get_class_info   _db_class 자신의 클래스 OID·HFID
③  heap_scancache_start_modify                수정용 스캔캐시
④  heap_get_visible_version (..., COPY, ...)   현재 행 읽기  ← record.data = 스캔캐시 소유 버퍼
⑤  catcls_get_or_value_from_record            직렬화 레코드 → OR_VALUE 트리
⑥  catcls_update_or_value_class_stats_fields  두 칸만 수정
⑦  record.data = malloc (record.length)       ← 이 시점부터 record.data 가 이 함수 소유
⑧  catcls_put_or_value_into_record (old_chn+1) 재직렬화 (chn 증가 = 클라이언트 캐시 무효화)
⑨  locator_update_index / ⑩ heap_update_logical
```

**소유권 경계가 ⑦ 이다.** 형제 함수 `catcls_update_instance()`(:4155)는 처음부터 읽기 `old_record` /
쓰기 `record` 를 나눠 이 경계를 코드로 표현하는데, 이 함수만 RECDES 하나를 겸했다(→ §3).
④ 가 실패했을 때는 안전하다 — `heap_get_visible_version_internal()` 은 복사 영역을 먼저 잡고
(`heap_scan_cache_allocate_area (thread_p, scan_cache, DB_PAGESIZE * 2)`) 실패 시 `recdes` 를 건드리기
전에 `S_ERROR` 로 빠진다. (기준: develop 1ea077d85)

- **`catcls_update_class_stats ()` 는 `_db_class` 행을 잠그지 않고 고친다 — `lock_object` 호출이 없다** (.50, `bc988f0ab` 정적·`cb056c6d9` 동적, 2026-09-17~18 ·
  develop `2d925cb86` 재확인): 위 ①~⑩ 어디에도 행 잠금이 없다(catalog_class.c:4450~ — `heap_scancache_start_modify (SINGLE_ROW_UPDATE)` →
  `heap_get_visible_version` → `old_chn + 1` → `locator_update_index` → `heap_update_logical (UPDATE_INPLACE_NONE)`). 귀결 둘: (가) 같은 행을 문장 시작에 X 로
  미리 잡아도 같은 트랜잭션 안에서는 자기충돌이 없다(현재 계약). (나) 두 수집이 이 행을 락 없이 겹쳐 쓰므로 **앞 트랜잭션이 롤백하면 뒤 세션의
  `checked_time`·`statistics_strategy` 갱신도 함께 되돌아간다**(홀더 COMMIT 은 정상. 실측: 대기자의 히스토그램은 남는데 `checked_time` 은 전진하지 않음) → §3.
  — 정소희(.50) 2026-10-28
- **그 두 칸을 읽는 곳은 뷰뿐이고, 옵티마이저의 통계 재요청 판정은 다른 저장소를 본다** (.50, 정적 2026-09-18 · develop `2d925cb86` 재확인):
  `checked_time`·`statistics_strategy` 를 읽는 곳은 `db_class` 시스템 뷰(schema_system_catalog_install_query_spec.cpp:75-91)와 information_schema 뷰
  (`last_analyzed`·`statistics_strategy`, schema_information_schema_install_query_spec.cpp:997-998)뿐이다(원 메모는 information_schema 만 적었다). 클라이언트
  `sm_get_class_with_statistics` 가 재요청을 판정하는 시각은 카탈로그 CLS_INFO 의 `ci_time_stamp`(statistics_sr.c:602, 기록 :457)로 `catalog_add_class_info` 가 따로
  쓴다 — `_db_class` 두 칸의 유실은 그 판정에 쓰이지 않는다. 원 메모의 "CLS_INFO 는 롤백되지 않는다"는 **미확인** — `catalog_add_class_info` 는 RVCT_INSERT 를
  undoredo 로 남기고(system_catalog.c:3129, undo `catalog_rv_insert_undo`) `xstats_get_statistics_from_server` 의 클래스 SCH_S 주석도 "rollbacked UPDATE statistics"
  를 전제한다(statistics_sr.c:562). — 정소희(.50) 2026-10-28

### `_db_class`·`_db_histogram` 카탈로그 행과 서비스 트래픽 (transform.c · btree.c · statistics_sr.c · schema_system_catalog_install.cpp)

- **`_db_class` 인스턴스 행의 X 는 그 테이블의 서비스 트래픽을 막지 않는다** (.50, 2026-09-17 정적+동적 · .51 `66bfd071d` 실측 · develop `2d925cb86` 재확인):
  `_db_class` 는 `ct_Classes` 에 든 카탈로그 클래스라 유니크 조회가 NULL_LOCK 이고(btree.c:28402, 위 `xbtree_find_unique`), 옵티마이저 통계는
  `xstats_get_statistics_from_server` 가 클래스 SCH_S + dir OID S 로 CLS_INFO 를 읽는 경로라(statistics_sr.c:563·591·596) 이 행을 건드리지 않는다. 테이블 `t` 의
  SELECT(IS)·DML(IX)은 `t` 의 클래스 OID·인스턴스 행을 잠그지 이 카탈로그 행을 잠그지 않는다. 실측: 그 행의 미커밋 홀더가 있을 때 같은 테이블 SELECT·INSERT·
  `SHOW INDEXES`·`/*+ RECOMPILE */` 컴파일·다른 테이블 `UPDATE STATISTICS` 는 0.02~0.03초로 통과하고 같은 테이블 `UPDATE STATISTICS` 만 대기했다(PR#7900 리뷰 빌드의
  클래스 게이트 — 머지본에는 게이트가 없다). → 클래스 단위 직렬화 자원으로 쓸 수 있다(현재 계약). — 정소희(.50) 2026-10-28
- **`_db_histogram` 카탈로그 컬럼에 버킷 수가 없다** (.51, `66bfd071d`, 2026-09-17 · develop `2d925cb86` 재확인): `system_catalog_initializer::get_histogram ()`
  (schema_system_catalog_install.cpp:1280-1305)의 컬럼은 `class_of`(object)·`key_attr`(varchar 255)·`with_fullscan`(integer)·`null_frequency`(double)·
  `histogram_values`(varbit) 다섯과 `(class_of, key_attr)` UNIQUE 뿐이다. 버킷 수는 `histogram_values` 블롭 안에만 있다. per-column fullscan 은
  `_db_histogram.with_fullscan`, per-class 는 `_db_class.statistics_strategy` 에 따로 있다. — 정소희(.50) 2026-10-28
  - ✅ **리뷰 체크포인트**: "같은 조건으로 이미 수집됐으면 건너뛴다" 류의 판정을 카탈로그 컬럼으로 하려는 변경은 버킷 수를 대조할 수 없다 — 기본 버킷 요청이 다른
    세션의 `WITH n BUCKETS` 결과를 물려받는 한 방향 구멍이 생긴다(PR#7900 리뷰의 편승 설계가 걸렸던 자리, 머지본에는 편승이 없다).

### 페이지 래치 실패의 에러 계약 — `pgbuf_fix()` ~ `pgbuf_timed_sleep()` (page_buffer.c)

**래치는 락이 아니다.** 버퍼 관리자가 BCB 단위로 관리하는 짧은 배타 제어이고, 모드는
`PGBUF_LATCH_READ`/`PGBUF_LATCH_WRITE` 둘뿐이며, 대기는 BCB 의 `next_wait_thrd` 큐에 매달린다.
결정적 차이는 **데드락을 탐지하지 않는다**는 것이다. 코드가 그 판단을 명시한다(page_buffer.c:7045):

> We do not guarantee that there is no deadlock between page latches. So, we made a decision that
> when read/write buffer fix request is not granted immediately, block the request with timed sleep
> method. ... When the request is waken up, the request is treated as a victim.

즉 **래치 타임아웃은 비정상 사건이 아니라 정상 동작의 일부**다(락 쪽은 `wait_for_graph.c` 로 탐지해
희생 트랜잭션을 abort 시킨다). 호출자는 타임아웃을 받아 재시도하거나 물러나도록 짜여 있고,
`bestspace.cpp` 가 그 전형이다 — `error_code == ER_LK_PAGE_TIMEOUT` 이면 `er_clear()` 후
`status::CONTENDED` 로 재시도한다.

대기 시간 결정 방식이 헷갈리기 쉽다. `pgbuf_timed_sleep()` 은 트랜잭션의 `tdes->wait_msecs` 를
읽지만(`pgbuf_find_current_wait_msecs()`), 그 값을 대기 길이로 쓰지 않는다:

```c
old_wait_msecs = wait_msecs = pgbuf_find_current_wait_msecs (thread_p);
if (wait_msecs == LK_ZERO_WAIT || wait_msecs == LK_FORCE_ZERO_WAIT) wait_msecs = 0;
else wait_msecs = pgbuf_latch_timeout_msecs;   /* PRM_ID_PAGE_LATCH_TIMEOUT_IN_MSECS, 기본 300초 */
```

**트랜잭션 설정은 "기다릴지 말지"와 "타임아웃 때 어떤 에러를 보고할지"만 고르고**, 실제 대기 길이는
래치 전용 파라미터가 정한다. `old_wait_msecs` 를 따로 보관하는 이유가 후자다.

에러 계약: `pgbuf_fix()` 가 NULL 을 반환하면 **반드시 에러가 설정돼 있어야 한다.** 호출자들이
`ASSERT_ERROR_AND_SET (error_code)`(= `assert (er_errid () != NO_ERROR); error_code = er_errid ()`)
로 이를 강제하기 때문이다(예: btree.c:30574, `btree_split_node_and_advance` 의 자식 페이지 fix 직후).
전파 경로 어디에서도 에러를 메우지 않으므로, 계약을 지켜야 하는 쪽은 최하단이다:

```
pgbuf_timed_sleep → pgbuf_block_bcb (:7054) → pgbuf_latch_bcb_upon_fix (:6499) → pgbuf_fix (:2411) → NULL
   (세 단계 모두 ER_FAILED 를 그대로 올릴 뿐 er_set 하지 않는다)
```

`er_set_return` 블록이 세 갈래이고 **`er_errid()` 의 최종값은 `ER_LK_PAGE_TIMEOUT`** 이다 —
`LK_INFINITE_WAIT` 분기는 `ER_PAGE_LATCH_TIMEDOUT` 뒤 `ER_LK_UNILATERALLY_ABORTED`,
`> 0` 분기는 `ER_PAGE_LATCH_TIMEDOUT` 뒤 `ER_LK_PAGE_TIMEOUT` 을 설정한다. 이름이 `ER_LK_`(lock)
계열이지만 래치 타임아웃에 쓰인다. (기준: develop 1ea077d85)

- ✅ **리뷰 체크포인트**: `pgbuf_fix()` 가 NULL 을 반환하는 경로나 `pgbuf_latch_bcb_upon_fix()` /
  `pgbuf_block_bcb()` 가 에러를 반환하는 경로를 새로 만들면 **그 지점에서 er_set 을 하는지** 본다.
  래치 경쟁을 양성으로 처리하는 호출자가 `ER_LK_PAGE_TIMEOUT` 을 특정해 검사하므로(bestspace),
  타임아웃에 다른 코드를 쓰면 재시도 가능한 경쟁이 하드 실패로 바뀐다.


### 스레드 스코프 wait override 와 "연산 스코프 무한대기 강제"의 중첩 (page_buffer.c · disk_manager.c 등, PR#7843 실측)

`tdes->wait_msecs` 를 임시로 바꾸는 코드는 두 부류다 — ① no-wait 프로브(bestspace `L1_fix`, `btree_set_error`,
`xlock_dump`: `LK_FORCE_ZERO_WAIT`), ② "여기서는 절대 타임아웃 금지" 강제(`disk_is_page_sector_reserved_with_debug_crash`,
`heap_does_exist`, `log_rollback`, `btree_load` 온라인 인덱스 락 복구: `LK_INFINITE_WAIT`). 둘이 **같은 변수(TDES)** 를 쓰는
동안은 가까운 스코프가 이겼다(LIFO). CBRD-27183 이 ①만 THREAD_ENTRY override 로 옮기자, 조회(`logtb_find_current_wait_msecs`)가
override 를 우선하므로 **①창 안에 중첩된 ②가 가려져 스코프가 뒤집혔다.**

발화 경로(debug 빌드): `page_validation_level` 기본값이 `!NDEBUG` 에서 `PGBUF_DEBUG_PAGE_VALIDATION_FETCH` 라
`pgbuf_fix` 마다 `pgbuf_is_valid_page → disk_is_page_sector_reserved_with_debug_crash` 가 돌고, 그 안의 볼륨헤더 fix 가
bestspace 프로브 창(override −2) 안에서 조건부로 강등 → 볼륨헤더 경쟁(동시 삽입의 파일 확장) 시 에러 없는 NULL →
`disk_manager.c:3235 ASSERT_ERROR_AND_SET` abort. 8세션 동시 삽입으로 2/2 재현, ②를 전부 override 로 옮긴 뒤 2/2 생존.
**release 는 페이지 검증이 꺼져 있어 이 경로를 밟지 않는다** — debug 전용 노출.
(develop `2d925cb86` 재확인: 기본값은 system_parameter.c:1935-1944 — debug FETCH, release 검증 없음. 지금은 그 −1 이 스레드 override 로 fix 마다 저장·복원되고,
fix 입구 검증은 page_buffer.c:2229-2236 → :11160. CBRD-27486 TC 의 수정 전 실패가 debug 전용이었던 이유도 이것이다. — 정소희(.50) 2026-10-28)

- ✅ **리뷰 체크포인트**: wait/timeout 류를 스레드 스코프로 옮기는 변경은 **그 값을 임시로 바꾸는 모든 지점**을 같은
  변수로 옮겨야 한다(`grep xlogtb_reset_wait_msecs`). 하나라도 TDES 에 남으면 중첩 시 뒤집힌다. 회귀 검증은 반드시
  **debug 빌드**로 — `page_validation_level` 기본값이 갈려 debug 에만 있는 경로가 있다.
- **develop 의 형태 — CBRD-27486 `9699a883c`(PR#8034, 2026-10-06)가 임시 대기 시간을 전부 스레드 전용 override 로 옮겼다** (.52, PR#8034 head `db66b7879`
  2026-10-01 → 머지본 develop `2d925cb86` 재확인): `THREAD_ENTRY::wait_msecs_override`(기본 `LK_WAIT_NOT_OVERRIDDEN` = −3)를 `logtb_set_thread_wait_msecs ()`
  (log_tran_table.c:2631)로 세우고 돌려받은 이전 값으로 복원한다. 조회 규칙("override 가 있으면 그것, 없으면 `tdes->wait_msecs`")은 락 쪽
  `logtb_find_current_wait_msecs ()`(:2657)와 pgbuf 쪽 `pgbuf_find_current_wait_msecs ()`(page_buffer.c:17072)에 **복제**돼 있다 — pgbuf 쪽은 모든 fix 가 읽어
  inline 으로 남겼고 tdes 가 없으면 `LK_ZERO_WAIT`, logtb 쪽은 `logtb_find_wait_msecs` 의 `assert (false); return 0` 을 탄다(두 주석이 "change both together" 로 서로를
  가리킨다). override 설치는 develop 에서 **8곳**: bestspace `shard::L1_fix`(−2, bestspace.cpp:732) · `btree_set_error`(−2, btree.c:22653) ·
  `disk_get_volheader_internal`·`disk_stab_cursor_fix`(`pgbuf_force_latch_wait`, disk_manager.c:3235·3513) · `disk_is_page_sector_reserved_with_debug_crash`(−1, :4210) ·
  `heap_does_exist`(−1, heap_file.c:8836) · `log_rollback`(−1, log_manager.c:7793) · 머지 뒤 들어온 `heap_get_insert_location_with_lock` 의 삽입 힌트 fix(−2,
  heap_file.c:21468, CBRD-27247 `c1dfe7e87`). 전부 자기 함수 안에서 복원하고 중첩은 LIFO 로 정확하다(`log_rollback` 의 `log_zip_alloc` 실패 조기 return 은
  `logpb_fatal_error (…, true, …)` 가 프로세스를 끝내므로 누수가 아니다). `pgbuf_force_latch_wait ()`(page_buffer.c:5364)는 현재 wait 가 0/−2 일 때만 −1 override 를
  세우고, 유한·−1 이면 스레드를 건드리지 않은 채 현재 override 를 돌려준다(PR head 에서는 그 값을 스레드에 복사했다 — 머지본에서 바뀜). TDES 에 일부러 남긴 자리와
  교착 탐지기 쪽은 src-transaction §2 「대기 시간 조회」. — 정소희(.50) 2026-10-28

### `pgbuf_fix` 의 조용한 강등과 거부 경로의 에러 규약 (page_buffer.c:2231, :6467)

무조건 요청(`PGBUF_UNCONDITIONAL_LATCH`)이라도 현재 wait 가 zero-wait(`LK_ZERO_WAIT`/`LK_FORCE_ZERO_WAIT`)면
`pgbuf_fix` 입구(:2231)가 **호출자 모르게 조건부로 바꾼다.** 강등된 요청의 거부 경로(:6467)는 `wait == LK_ZERO_WAIT`(0)
일 때만 `ER_LK_PAGE_TIMEOUT` 을 설정하고 `LK_FORCE_ZERO_WAIT`(−2)는 **에러 없이** 거부한다 — FORCE 프로브 호출자가
스스로 처리한다는 전제다(bestspace 는 `er_errid()==NO_ERROR` 이면 `ER_FAILED` 를 직접 세팅하는 방어까지 갖고 있다).
그래서 "에러 없는 NULL" 은 ①이 강등→거부 else(−2), ②`pgbuf_timed_sleep` zero-wait else 두 경로에서 나온다.
CBRD-27355 의 CI abort 는 ①이 유력했고(선행 케이스 에러 폭풍 → `btree_set_error` 프로브 엇갈림 → −2 고착 →
**`logtb_clear_tdes()` 가 `wait_msecs` 를 리셋하지 않아 트랜잭션 경계를 넘어 유지**), 27183 이 원인을, 27355 가 ②를 닫는다.

- **②는 닫혔다 — `9699a883c`(CBRD-27486 PR#8034)가 `pgbuf_timed_sleep ()` 의 zero-wait else 에서도 `ER_LK_PAGE_TIMEOUT` 을 설정한다** (.52, 2026-10-01 · develop
  `2d925cb86` 재확인): page_buffer.c:7407-7430 — 닫힌 PR#7843 `3c58abb63` 의 CBRD-27355 수정을 흡수해 0·−2 둘 다 설정한다(bestspace contended 경로가 그 코드를
  검사·`er_clear` 후 재시도하므로 다른 코드를 쓰면 재시도 가능한 경쟁이 하드 실패가 된다). 같은 커밋이 원인 축(CBRD-27183)도 스레드 override 로 닫았다. ①의 거부
  경로(`pgbuf_latch_bcb_upon_fix` :6536-6570)는 여전히 0 만 오류, −2 는 무오류다 — FORCE 프로브 호출자가 스스로 처리한다는 전제가 남긴 비대칭. — 정소희(.50) 2026-10-28

### 통계 카운트의 표현 폭과 카탈로그 BTREE_STATS/CLS_INFO 레코드 레이아웃 (statistics.h · system_catalog.c · statistics_sr.c · btree.c)

[출처 .50, 기준 develop 5f3a30d09 → PR#7856(`4d3edfef5`), CBRD-27140]

- develop 5f3a30d09 까지 행수(`CLS_INFO.ci_tot_objects`, `CLASS_STATS.heap_num_objects`)와 인덱스 키수/부분키수
  (`BTREE_STATS.keys`, `int *pkeys`, 옵티마이저 `QO_ATTR_CUM_STATS`)는 **수집→카탈로그→와이어→클라이언트→플래너 전 구간 32비트**.
  컬럼 NDV(`ATTR_STATS.ndv`)만 CBRD-26667 에서 INT64 로 먼저 승격돼 있었다(디스크 `CATALOG_DISK_ATTR_NDV_OFF 80`, 와이어 `OR_INT64`).
- 키 카운터는 `btree.c` 의 `stat_info->keys += key_cnt` / `pkeys[k]++` 누산이라 2^31 에서 **signed wrap** 한다. 실측(gdb 주입):
  debug 는 `btree_get_stats()` 끝의 `assert (keys >= pkeys[i])`(btree.c:8128)로 abort, release 는 `assert_release (keys >= 0)`
  (statistics_sr.c:399,721)이 **NOTIFICATION 만 남기고 음수를 카탈로그에 그대로 영속**한다(`Cardinality: -2147456649`).
  클라이언트 `stats_client_unpack_statistics()` 의 `MIN (keys, heap_num_objects)`/`MIN (pkeys[k], keys)` 는 음수를 걸러내지 못하고,
  플래너 `query_graph.c:5210` 의 "더 큰 keys 선택" 에서 음수가 탈락해 **인덱스 NDV 통계가 통째로 사라진다**(컬럼 NDV 가 있으면 등호
  선택도는 그것으로 대체돼 플랜이 안 바뀔 수 있다).
- 행수는 `statistics_sr.c` 가 `(int) MIN (rs_total_rows, INT_MAX)` 로 **포화**시켜 음수는 안 나오지만, 폴백 `heap_get_num_objects (int *nobjs)`
  는 `HEAP_HDR_STATS.num_recs`(uint64)를 int 로 절단한다. 덤으로 이 함수는 **행수를 반환값으로** 주는데(`return *nobjs`) 유일한 호출부가
  `== NO_ERROR` 로 검사해 행이 있으면 폴백이 0 행으로 끝나는 잠복 버그가 있었다.
  → **수정됨**(CBRD-27140 `519cc1a43`) (.50, 2026-09-16 확인 · develop `2d925cb86` 재확인): 시그니처가 `int heap_get_num_objects (…, INT64 *nobjs, …)` +
  `NO_ERROR`/`ER_FAILED` 반환이 되어(heap_file.c:9212, heap_file.h:469-471) 호출부 관용구(statistics_sr.c:380)와 맞는다. 즉 그 조건은 "성공하면" 이 아니라
  **"행 수가 0 이면"** 이었고 힙에 행이 있을 때만 대입이 건너뛰어져 `rs_total_rows` 가 0 으로 남았다. 결함 도입은 `f7432203a`(CBRD-26936 #7286, 2026-07-15)의
  신규 폴백 경로. TC `bug_bts_5048` 의 기대값 `0,0` 은 이 결함이 만든 값이라 `1,6`(커밋 행수)으로 고쳤다. — 정소희(.50) 2026-10-28
- 파티션 부모 통계는 `PARTITION_STATS_ACUMULATOR`(double) 합산 후 int 대입 — 범위 밖 double→int 는 UB.
- **카탈로그 온디스크 레이아웃** (system_catalog.c 상단 `CATALOG_*_OFF`): DISK_REPR 56B(offset 16 은 "reserved", writer 가 0 기록) →
  속성마다 DISK_ATTR 88B(+가변 default value) → 인덱스마다 BTREE_STATS. **V0** = 80B (`btid@0 leafs@12 pages@16 height@20 keys@24
  func@28 pkeys[8]@32 reserved[4]@64`). CLS_INFO 는 별도 56B 레코드(`hfid@0 tot_pages@12 tot_objs@16 time_stamp@20 rep_dir@24`,
  32..55 는 writer 가 `memset 0`). 레코드 크기 산식은 `catalog_sum_disk_attribute_size()`.
- **PR#7856 이후**: 위 필드 전부 INT64. DISK_REPR 의 offset-16 예약 슬롯이 `stats_layout`(0=V0, 1=V1)이 되고 BTREE_STATS 는
  **V1 = 120B** (`V0 프리픽스 0..31 유지, keys INT64@32, pkeys[8] INT64@40, reserved@104`; V0 의 keys@24 칸에는 포화 복사).
  reader 는 `disk_repr_p->stats_layout` 으로 stride/파서를 고르고(`catalog_fetch_btree_statistics(…, stats_layout, …)`),
  writer 는 항상 V1 → 구 DB 는 그대로 열리고 `UPDATE STATISTICS`/스키마 변경 때 자연 갱신. CLS_INFO 는 tail(offset 32)에 INT64
  행수를 두고 0 이면 32비트 칸을 읽는다. `disk_compatibility_level`(11.5f)은 올리지 않았다.
  **주의(.51 실측 정정 2026-09-08)**: V1 레코드가 있는 DB(새 빌드로 createdb 또는 UPDATE STATISTICS)를 PR 이전 바이너리(머지베이스
  `899f07dda` release)로 열면 오독이 아니라 **부팅 거부** — `Missing or invalid catalog class/vclass is found`(시스템 클래스 표현의
  BTREE_STATS 스트라이드 80→120 어긋남이 부팅 시 카탈로그 검증에 걸림). 반대 방향(V0 DB → 새 빌드)은 정상, 재기록 후도 정상.
  → 사용자 결정(2026-09-08)으로 **`disk_compatibility_level` 11.5→11.6 상향**(`20f5b0e9d`). `rel_get_disk_compatible()`(release_string.c)은
  정확 일치만 `REL_FULLY_COMPATIBLE` 이고 `disk_compatibility_rules[]` 는 비어 있어 `log_xinit`(log_manager.c ~1297)·restore(log_page_buffer.c ~2470)
  가 양방향으로 `ER_LOG_INCOMPATIBLE_DATABASE` 를 낸다 → **머지 후 11.5 DB 전부 재생성**(CBRD-26049 11.4→11.5 와 동일). 세 컨테이너 공유 벤치 볼륨 포함.
  리뷰 반영 `90594d976`: AR 샘플링 확장 포화 `INT_MAX`→`DB_BIGINT_MAX`, `orc_diskrep_from_record` `stats_layout` 초기화.
- 와이어: `xstats_get_statistics_from_server()` pack ↔ `stats_client_unpack_statistics()` 가 tot_objects/keys/pkeys 를 INT64 로;
  단건 `NET_SERVER_BTREE_GET_STATISTICS` 회신도 keys INT64(버퍼 `OR_INT_SIZE*4 + OR_INT64_SIZE`). 클라/서버 동일 빌드 전제.
- int 를 유지하는 경계와 포화 지점: `db_get_btree_statistics()`, `db_get_class_num_objs_and_pages()`(→`xheap_get_class_num_objects_pages`),
  `catalog_get_cardinality()`(`index_cardinality()` SQL 함수·`SHOW INDEX` cardinality 컬럼), `heap_estimate_num_objects()`.
  `#objects`/`#keys` 의사컬럼(execute_statement.c `cst_item_tbl`)은 BIGINT 로 바뀜.
- **PR#7957(CBRD-27429) 머지 `07aec2c5c`(2026-10-06) 이후 BTREE_STATS 는 V1 120B 단일 레이아웃이다** (.50, develop `2d925cb86` 재확인): V0 파서·레이아웃별 레코드
  크기(`CATALOG_BT_STATS_SIZE_OF`)·`DISK_REPR.stats_layout` 버전 표지·`CATALOG_STATS_LAYOUT_*` 가 모두 제거됐고(system_catalog.c:120-132 는 V1 오프셋만 남음),
  BTREE_STATS·CLS_INFO 의 32비트 포화 사본 쓰기와 CLS_INFO 의 "tail 이 0 이면 32비트 칸" 폴백 읽기도 없어졌다. 위 "PR#7856 이후" 단락의 `stats_layout` 분기·V0
  keys@24 포화 복사·CLS_INFO 32비트 폴백은 이제 과거 서술이다. 예약 슬롯은 다시 0. CBRD-27140 이전 개발 빌드로 만든 DB 는 재생성해야 하고, 버전 표지가 없어
  자동 검출되지 않는다. — 정소희(.50) 2026-10-28
- **통계 재수집은 기존 표현을 먼저 읽고 다시 쓴다 — 그래서 BTREE_STATS 포맷을 바꾸면 `UPDATE STATISTICS` 로 제자리 마이그레이션을 할 수 없다** (.50,
  `519cc1a43` · 줄은 develop `2d925cb86`): statistics_sr.c:287·613·1294 가 `catalog_get_representation ()` 으로 읽은 뒤 :450·1591 의 `catalog_add_representation ()`
  으로 쓴다. 옛 포맷 파서를 지우는 순간 그 DB 는 읽을 수도 옮길 수도 없다 — `07aec2c5c` 가 V0 파서를 지울 수 있었던 근거는 "11.5 미출시 + `disk_compatibility_level`
  정확 일치라 V0 레코드를 가진 DB 를 11.5 바이너리가 열 일이 없다" 였다(커밋 메시지). — 정소희(.50) 2026-10-28
  - ✅ **리뷰 체크포인트**: 카탈로그 레코드 포맷을 바꾸는 PR 은 "옛 포맷 reader 를 언제 지울 수 있나"(릴리스·호환 레벨)를 같이 정해야 한다 — 통계 재수집은
    마이그레이션 수단이 아니다.
- ✅ **리뷰 체크포인트**: 카탈로그 레코드에 필드를 넣을 때 reserved 슬롯이 "항상 0 으로 쓰였는지"(DISK_REPR offset 16, CLS_INFO tail,
  BTREE_STATS reserved) 를 먼저 확인하면 버전 마커 없이도 구 레코드 판별이 가능하다. 통계 관련 카운트를 새로 추가하면 위 7단계 중
  어느 하나만 int 로 두어도 다시 잘린다.

### catalog_get_cardinality — `SHOW INDEX` Cardinality 와 `INDEX_CARDINALITY ()` (system_catalog.c)

- **`SHOW INDEX` 의 Cardinality 와 `INDEX_CARDINALITY ()` 는 key_pos 와 무관하게 전체 키 수다** (.51, 69ffb9aaf, 2026-11-05): `catalog_get_cardinality ()`(system_catalog.c)는 key_pos 범위만 검사하고 `p_stat_info->keys` 를 돌려준다(분할 클래스는 분할마다 합). 2013-08 `c8eae691e`(CUBRIDSUS-12022 "fix show indexes Cardinality")에서 `pkeys[key_pos]` 를 버렸다. 실측: 인덱스 `(a, b)` 의 seq 1·2 가 모두 4800000(pkeys 는 200000, 4800000). pkeys 를 SQL 로 볼 길이 없어 csql `;info stats` 로만 확인된다. 매뉴얼과 다르다 — §3. — 정소희(.52) 2026-11-09

### page_buffer.c 전역 분석서 — vimkim 들여옴 (imports/vimkim/pgbuf/, 기준 e6ed61e87)

- `page_buffer.c` 17.5K 줄을 자료구조/fix-latch/LRU-victim/flush-WAL-데몬/ordered-fix-dealloc/관측성 6장으로 나눈 분석서가
  `imports/vimkim/pgbuf/00~06` 에 있다(각 주장에 `page_buffer.c:줄` 근거). pgbuf 를 건드리는 리뷰는 **00 §4 뮤텍스 계층·락 랭킹, 02 §3~§4(CAS 결정표), 04 §2(`pgbuf_bcb_flush_with_wal`)** 부터 연다. — vimkim(원문 imports/vimkim/pgbuf/00-overview.md) 2026-09-30
- **AOUT(2Q 의 Aout 리스트)은 conf 와 무관하게 강제 비활성이다** — `prm_tune_parameters()` 가 conf 파싱 뒤 `data_aout_ratio` 를 "0" 으로 덮어쓴다
  (`system_parameter.c:10159-10160`, "disable AOUT list until we fix CBRD-20741"; 경고 로그 없음). `page_buffer.c` 머리 주석의 "LRU + Aout of 2Q" 는 현행과 다르다.
  `pgbuf_remove_private_from_aout_list` 는 호출자 없는 죽은 코드. — vimkim(원문 imports/vimkim/pgbuf/defects-report_5cd4f860e.md D7) 2026-09-30; .51 대조 develop 0d0809963
  - ✅ **리뷰 체크포인트**: `data_aout_ratio` 를 만지는 실험·튜닝 제안은 무효 — 파라미터가 살아 있지 않다.
- **`PSTAT_PB_NUM_IOWRITES` 의 의미는 DWB on/off 에 따라 다르다** — pgbuf 쪽은 DWB 미사용 분기에서만 1회 증가(`pgbuf_bcb_flush_with_wal` :10804, `else`), DWB 활성(기본)이면
  `double_write_buffer.cpp` 가 DWB 파일 쓰기(:2339 `count_wb_pages`)와 원위치 쓰기(:2115/:2150 `count_writes`)를 각각 더해 **페이지당 2회** 집계된다. DWB on/off 를 바꿔 이 값을 비교하면 무효.
  `PSTAT_PB_NUM_FLUSHED` 는 `pgbuf_flush_victim_candidates` (:4065) 만 더한다 — 체크포인트 flush 는 0 이라 "flush 량" 지표가 아니다. `SHOW PAGE BUFFER STATUS` 의 `Victim_candidate_pages` 는 zone3 ∧ **dirty**(:17309)인데
  내부 `count_vict_cand`(`pgbuf_lru_add_victim_candidate` :15627)는 victim 가능 = non-dirty 쪽이라 이름이 같고 뜻이 반대(내부 쪽 정의 대조 — develop `2d925cb86`, 정소희(.50) 2026-10-28: `count_vict_cand` 는
  BCB 가 LRU3 에 들어올 때(:16013·:16070-16072) 또는 LRU3 안에서 무효 표시가 풀릴 때(:15915-15924)만 `pgbuf_lru_add_victim_candidate`(:15768, 증가 :15804)로 오르고,
  무효 표시 `PGBUF_BCB_INVALID_VICTIM_CANDIDATE_MASK` 는 DIRTY·FLUSHING_TO_DISK·VICTIM_DIRECT·INVALIDATE_DIRECT_VICTIM(:266-270) — 즉 "zone3 ∧ 그 넷이 없음".
  SHOW 쪽은 zone3 ∧ DIRTY(:17480-17482)). SHOW 의 `Hit_rate` 는 deprecated 로 항상 NULL(:17397, statdump 의 `Data_page_buffer_hit_ratio` 를 쓸 것). 원문 D6. — vimkim(원문 imports/vimkim/pgbuf/09-issue-proposals.md P5) 2026-09-30; .51 대조 develop 0d0809963
- **lock-free RO fast path 의 구조** — `pgbuf_fix` 에서 `request_mode == READ && fetch_mode ∈ {OLD_PAGE, OLD_PAGE_PREVENT_DEALLOC, OLD_PAGE_MAYBE_DEALLOCATED}
  && UNCONDITIONAL` 이면 `pgbuf_lockfree_fix_ro()` (:2267) 로 가고 성공 시 `goto fast_path` (:2279 → 라벨 :2447) 로 **해시 탐색·BCB mutex·holder 등록의 정규 경로를 전부 건넌다**.
  이 경로가 들어온 커밋·동기·성능 수치와 되돌릴 때의 비용은 `imports/vimkim/pgbuf/research/lockfree-fix-origin.md`. 정규 경로만 하는 일(예: `register_avoid_deallocation` :2376)은
  fast path 에서 빠진다 — §3 의 비대칭 항목 참조. — vimkim(원문 imports/vimkim/pgbuf/02-fix-unfix-latch.md) 2026-09-30; .51 대조 develop 0d0809963
- **`OLD_PAGE_PREVENT_DEALLOC` 는 성능 장치가 아니라 정합성 장치다** — 호출자(heap_file.c 9곳 + locator_sr.c 1곳, 전부 `pgbuf_ordered_fix` 경유)가 보호를 믿고 dealloc 된 페이지에
  접근하지 않는다는 전제로 쓰여 있어 제거 불가. `imports/vimkim/pgbuf/research/prevent-dealloc-necessity.md` (미대조, 원문 판정) — vimkim 2026-09-30
- **flush/AIO 에 SX latch 는 필요 없다** — 현 `pgbuf_bcb_flush_with_wal` 은 BCB mutex 를 잡은 채 live frame 을 stack-local `FILEIO_PAGE` 로 복사하고(TDE 면 별도 버퍼, DWB 면 DWB slot 으로 재복사)
  그 사본을 쓴다. SX 도입 논의(CBRD-27196)는 이 복사 비용을 없애려는 것이지 정합성 요구가 아니다. `imports/vimkim/pgbuf/CBRD-27196-sx-latch-flush-aio-source-trace_f799e05.md` (미대조) — vimkim 2026-09-30

### bestspace.cpp — CBRD-26176 재설계 (PR#7353, e84a7f6dc) 전후 레퍼런스

- 현행 `src/storage/bestspace.{cpp,hpp}` 의 구조(shard·L1/L2/L3 탐색·registry·온디스크·30초 sync·재시작 rebuild·파라미터·복구)는
  `imports/vimkim/storage/CBRD-26176-bestspace-02-tobe-architecture.md`, 그 이전 `heap_Bestspace`(HEAP_HDR_STATS 온디스크 + 인메모리 캐시, 고동시성 INSERT 병목 원인)는 `-01-asis-legacy.md`,
  gdb/printf 실측 콜플로우와 **실측으로 드러난 미해결 이슈(§10)** 는 `-03-callflows.md`. bestspace 관련 리뷰·이슈는 여기부터. — vimkim(원문 imports/vimkim/storage/) 2026-09-30
- `bestspace::shard::L1_fix()` 는 `LK_FORCE_ZERO_WAIT` 뒤 `pgbuf_ordered_fix()` 를 부르고 busy 면 `status::CONTENDED` 로 건너뛴다 — **busy 를 정상 결과로 쓰는 호출자**의 대표
  (위 "스레드 스코프 wait override" 항목과 같은 축). 반대로 `file_temp_alloc`·`disk_reserve_sectors`·`disk_volume_expand`·복구 경로 6곳은 UNCONDITIONAL fix 실패를 `assert_release` 로 취급한다 —
  호출부 표는 `imports/vimkim/storage/survey-unconditional-page-latch-assumptions_d9ceb53.md`. — vimkim(원문 imports/vimkim/storage/survey-unconditional-page-latch-assumptions_d9ceb53.md) 2026-09-30

### cubstorage::bestspace::find — 들어올 때 오류 등급 오류가 있으면 그 오류로 바로 돌아간다 (bestspace.cpp:1533)

- **같은 요청에서 앞서 남은 오류가 있으면, 힙에 행을 넣는 문장이 그 오류로 실패한다** (.51, develop `a7f220d5d` gdb, 2026-11-12 — CBRD-28049): bestspace.cpp:1533 "early return or clear stale error". 경로는 `heap_find_bestpage ()` ← `heap_get_insert_location_with_lock ()` ← `heap_insert_logical ()`. CBRD-28049 의 release 증상: `INSERT … SELECT … WHERE EXISTS (…)` 가 앞 단계(page batch fallback)가 남긴 -427 로 실패(SA·CS), `CREATE TABLE … AS SELECT` 는 SA 에서만 실패(CS 는 성공 — 요청이 나뉘는 것으로 보임, 미확인), 같은 꼴의 UPDATE 는 성공.
  - ✅ **리뷰 체크포인트**: 오류를 남긴 채 성공하는 실행 단계는 debug assert 만이 아니라 뒤따르는 힙 삽입의 실패로도 드러난다 — 남은 오류의 영향을 볼 때 INSERT…SELECT 를 넣는다(src-query §3 CBRD-28049). — 정소희(.51) 2026-11-12

### 볼륨 온디스크 포맷 · backupdb — 조사 문서 포인터

- 데이터 볼륨은 고정 크기 물리 페이지 배열(`byte_offset = N * volume_io_page_size`), 볼륨 헤더·섹터 테이블·file 소유 재구성·TDE 가시 범위·LSA 워터마크(체크섬 아님)를
  `imports/vimkim/storage/cubrid-volume-read-only-parser_e6ed61e.md` 가 정리 — 볼륨을 열지 않고 진단할 때. — vimkim 2026-09-30
  - 세부 대조(develop `2d925cb86`, 정소희(.50) 2026-10-28): 원문 §3 의 부트스트랩 오프셋(prefix pageid@8·volid@12·ptype@14, 그 뒤 `DISK_VOLUME_HEADER` 가
    `FILEIO_PAGE_RESERVED` 32B 다음에서 시작 — magic@32(25B)·iopagesize@58·inner volid@60)은 `struct fileio_page_reserved`(file_io.h:166-176)·`struct disk_volume_header`
    (disk_manager.c)·`CUBRID_MAGIC_MAX_LENGTH 25`(storage_common.h:414)와 맞는다(x86-64 정렬 기준). §7 의 "TDE 데이터 페이지는 prefix 뒤 `DB_PAGESIZE` 만 암호화해
    prefix·watermark 가 평문" 도 `TDE_DATA_PAGE_ENC_OFFSET = sizeof (FILEIO_PAGE_RESERVED)`·`TDE_DATA_PAGE_ENC_LENGTH = DB_PAGESIZE`(tde.h:43-44)로 맞다.
    파일 단위 TDE 적용이 FTAB 페이지를 빼는지(file_manager.c)는 미대조.
- `cubrid backupdb -l 0` 는 볼륨 파일을 페이지 0..N-1 로 `pread` 전수 복사(할당 상태 무시)하되, 볼륨마다 체크포인트·flush·DWB sync 를 선행하고, 기본 consistency check 와 LZ4 압축이 붙는다.
  `-t N` 병렬은 압축 병렬이지 I/O 병렬이 아니다(pread·write 가 공유 mutex 하). `imports/vimkim/storage/survey-backupdb-level-0_cd593bc.md` — vimkim 2026-09-30
- heap/btree 스캔에 사용자 질의 경로용 page prefetch 는 없다(`prefetch` 는 vacuum 로그·파서 클래스 락·커서 OID·`__builtin_prefetch` 뿐); `posix_fadvise` 는 볼륨 open 시 1회 hint(`file_io.c`, `data_file_os_advise`).
  도입 검토는 `imports/vimkim/storage/CBRD-26788-prefetch-survey.md` (CBRD-26788, PR 없음). 원문이 인용한 `parallel_heap_scan_page_threshold`(기본 2048) 는 develop 에 없고, 현행은 **`parallel_scan_page_threshold`(hidden, 기본 256)** 등 `PRM_NAME_PARALLEL_*` 6종(system_parameter.c:781~789) — 원문 수치를 그대로 쓰면 오판. — vimkim 2026-09-30; .51 대조
- **복구(restart) 중에는 temp 볼륨 판정이 항상 false 다** — `pgbuf_is_temporary_volume()` 이 `!LOG_ISRESTARTED()` 면 false 를 반환(주석: "until database is loaded and restarted, I will return false always"). 복구 중 temp 페이지는 WAL 면제·LRU 승격 억제·DWB 우회 등 temp 특수 처리를 받지 않는다 — 보수 측 동작이지만 근거 주석이 없다(원문 P8). — vimkim(원문 imports/vimkim/pgbuf/09-issue-proposals.md) 2026-09-30; .51 대조 develop 0d0809963

### btree_range_scan_start / btree_range_scan_resume — `force_restart_from_root` 계약 (btree.c, SERVER/SA)
- **내림차순 스캔의 "루트부터 다시" 요청은 플래그로 호출자에게 돌아가고, 요청을 채우는 쪽(위치를 다시 잡는 쪽)이 입구에서 내린다** (.52, develop `1684945ed`, 2026-11-02): 세우는 곳은 `btree_range_scan_descending_fix_prev_leaf ()` 의 경합 가지(왼쪽 리프 조건부 래치 실패 뒤 재fix 에서 해제됨·무효 리프·연결 끊김·위치 못 찾음 — btree.c:29535·29542·29552·29640·29702 @1684945ed). 읽는 곳은 `btree_range_scan_advance_over_filtered_keys ()`(29375, 이전 리프 단계 뒤 서 있으면 곧바로 반환), 시작의 재시작 가지(29130), `btree_range_scan ()` 루프(29888 — **시작/재개가 돌아온 뒤** 플래그로 재시작을 안다, 29946). 내리는 곳은 develop 에서 `btree_range_scan_resume ()` 입구(29178-29182)와 `BTREE_INIT_SCAN` 뿐 — `BTREE_RESET_SCAN`·`bts_reset_scan ()`(loose index scan 재시작)은 내리지 않는다.
  - ✅ 리뷰 체크포인트: 재시작 요청을 내리는 자리는 **다음 위치 잡기의 입구**다. 요청을 낸 함수 안(재시작 가지)에서 내리고 돌아가면 루프가 재시작을 모르고 `C_page == NULL` 로 키 루프에 떨어진다(assert 29914 — PR#8363 단위 변이 `mut_alt_B` 로 확인). 시작·재개를 부르는 쪽은 돌아온 뒤 플래그를 봐야 한다 — `btree_get_next_key_info ()` 는 보지 않는다(§3 CBRD-27871). — 정소희(.52) 2026-11-03

### 환류 2026-11-18 — 대기소(staging)에서 옮긴 사실
- **[src-storage §2 / src-query §3] 사용자 취소는 확인하는 쪽이 지우는 한 번짜리 신호다 — 그 뒤의 `er_clear ()` 는 취소를 영구히 잃는다** (.51, 4255a337d, 2026-11-13): `pgbuf_fix` 경로(page_buffer.c:2354-2356)와 `db_sleep ()`(arithmetic.c:5121-5125)은 `logtb_is_interrupted (thread_p, true, …)` 로 확인하면서 `logtb_is_interrupted_tdes ()` 가 `tdes->interrupt = false`(log_tran_table.c:3094)로 플래그를 끄고 `ER_INTERRUPTED` 를 세운다. 그래서 그 오류를 `er_clear ()` 로 지우고 같은 자리를 다시 평가해도 취소는 다시 나오지 않는다(0 나누기 같은 결정적 오류와 다름). 미리 평가·재시도·투기 실행이 오류를 지우는 코드는 `ER_INTERRUPTED` 를 갈라야 한다. PR#8490 의 병렬 인덱스 스캔 워커 미리 평가가 이 꼴로 취소를 잃는다 — 단위 suite dev4 `unit/query/px_scan_index_leaf_slot_walker.ahead_interrupt`(head 35a151f37: 확인점 66 중 45 유실, base 0). **PR 에서 고쳐 머지**(.51 갱신 2026-11-17) — 작성자가 서버에서 재현하고 `1a0875eba` 에서 `stop_at_error ()` 가 미리 평가에서 `ER_INTERRUPTED` 만 남기고 `m_ahead_interrupted` 를 세워 `process_oid ()` 가 `S_ERROR` 로 돌아가게 고쳤다, merge `6a1bb273f`. 규칙 dev4 자가진화 #123. — 정소희(.52 환류) 2026-11-18
- **[src-storage §2] 철회 중인 트랜잭션의 래치 대기는 타임아웃이 없다** (.51, ef12ae8ce, 2026-11-17): `pgbuf_timed_sleep ()` 은 대기가 타임아웃 나도 `logtb_is_current_active () == false` 면 `try_again` 으로 다시 기다린다(page_buffer.c:8015). 그래서 철회 경로가 다른 스레드가 쥔 페이지를 다시 고정해야 하면, 그 스레드가 놓을 때까지 끝나지 않는다(아래 재현에서 90초 동안 두 번째 -836 이 없었다). — 정소희(.52 환류) 2026-11-18

### 환류 2026-11-20 — 대기소(staging)에서 옮긴 사실
- **[src-storage §2] 힙 페이지 chain 의 `max_mvccid` 는 그 페이지 REC_HOME 레코드 헤더의 모든 MVCCID 이상이다 — CBRD-28188 의 첫 4바이트 빠른 길(`heap_page_collect_visible ()`, `max_mvccid < lowest_active_mvccid` 면 INSID 행은 보임·DELID 행은 건너뜀)이 이 성질에 기댄다** (.52, develop `e2bfdc393`, 2026-11-20, PR#8614 리뷰): MVCCID 를 헤더에 남기는 쓰기는 모두 `heap_page_update_chain_after_mvcc_op ()`(heap_file.c) 로 max 를 올린다 — `heap_mvcc_log_insert`·`heap_mvcc_log_delete`·`heap_mvcc_log_home_change_on_delete`·`heap_mvcc_log_home_no_change`·MVCC rcvindex 의 `heap_log_update_physical`·`heap_mvcc_log_redistribute`, 복구 redo 는 `heap_page_rv_chain_update`. 파티션 재분배(`redistribute_partition_data ()`, `UPDATE_INPLACE_OLD_MVCCID`)는 옛 MVCCID 를 옮기지만 insert 는 MVCC 연산으로 로깅되어 새 페이지 max 가 그 문장 MVCCID 가 된다. BU 락 bulk insert 는 헤더에서 MVCC 정보를 지운다(`heap_insert_adjust_recdes_header`). max 를 `MVCCID_NULL` 로 되돌리는 곳은 레코드를 다 지운 페이지(`heap_reuse ()`, `heap_rv_redo_reuse_page*`)와 bestspace 페이지(`heap_update_bestspace_chain`)뿐. ✅ 새 쓰기 경로가 max 를 올리지 않으면 이 빠른 길이 오답을 낸다 — debug 의 `heap_page_check_word_decision ()` 이 첫 4바이트로 정한 레코드마다 헤더 판정과 대조해 assert 로 드러낸다. — 정소희(.51 환류) 2026-11-20
- **[src-storage §2] OOS(#7990) 이후 레코드 첫 워드의 플래그는 5비트(`OR_RECORD_FLAG_MASK` 0x1f, `OR_RECORD_FLAG_SHIFT_BITS` 24)이고 0x08 이 `OR_RECORD_FLAG_HAS_OOS` — 헤더 크기는 MVCC 3비트(`OR_RECORD_MVCC_FLAG_MASK` 0x07)로만 정해진다** (.52, PR#8613 head `14aaaa6e8`, 2026-11-20): object_representation_constants.h:159-176. `OR_MVCC_FLAG_SHIFT_BITS`·`OR_MVCC_FLAG_MASK` 는 없어졌다 — 이 이름을 쓴 CBRD-28188 코드(`e2bfdc393`)로 develop `e2bfdc393`~`81a7dc2f2` 가 빌드되지 않았다. **갱신(.51, 2026-11-20)**: develop `208ea37f1`(같은 제목의 후속 커밋, heap_file.c 3줄)이 새 이름으로 고쳐 빌드 통과(develop push 런 44705304792). — 정소희(.51 환류) 2026-11-20

### page_buffer (환류 2026-11-26)
- **[storage/page_buffer §2] `pgbuf_timed_sleep_error_handling ()` 의 case 3(포기한 스레드가 대기열 맨 앞) 승계 루프는 대기자의 엔트리 락을 먼저 잡고 `request_latch_mode == PGBUF_LATCH_READ` 를 확인한 뒤에 CAS 로 fix count 를 더한다 — WRITE·FLUSH 대기자에서 멈출 때도 그 엔트리 락을 한 번 잡았다 놓는다** (.51, develop 051a19c35, 2026-11-24): src/storage/page_buffer.c `pgbuf_timed_sleep_error_handling ()`, SERVER·SA. develop 79eab331e(CBRD-27739, #8611)부터 — 그 전에는 CAS 로 수를 더한 뒤 락 아래서 확인해, 그 사이 포기한 READ 대기자의 수가 BCB 에 남을 수 있었다(해소). 단위 suite `unit/storage/page_buffer.timed_sleep_error_handling` 의 R1·엔트리 락 횟수가 이것을 본다. — 정소희(.52 환류) 2026-11-26

### page_buffer (환류 2026-11-26)
- **[storage/page_buffer §2] `pgbuf_timed_sleep ()` 의 `ER_CSS_PTHREAD_COND_TIMEDOUT` 갈래는 엔트리 락을 다시 잡은 뒤 `resume_status` 를 확인하고 `PGBUF_NO_LATCH` 를 쓴다** (.51, develop 051a19c35, 2026-11-24): 같은 함수 — `thread_suspend_timeout_wakeup_and_unlock_entry ()` 가 타임아웃이면 락을 풀고 돌아오기 때문. develop 79eab331e 부터(해소). — 정소희(.52 환류) 2026-11-26

### 환류 2026-11-27 — 대기소(staging)에서 옮긴 사실
- **[src-storage §2] B-tree 래치 순서는 구조(부모→자식, 왼쪽→오른쪽)로 정하고 역방향 이동은 조건부 래치로 한다** (.50, develop `3f4816831`, 2026-11-26, SQLancer 크래시 분류): 내림차순 스캔의 이전 리프는 `PGBUF_CONDITIONAL_LATCH` 뒤 실패하면 ER_DESC_ISCAN_ABORTED(btree.c:21575·31111). 리프 분할은 P·Q·R 를 W 로 쥔 채 오른쪽 이웃을 무조건 W(`btree_get_next_page`, btree.c:18874), 병합(12889)·vacuum 병합(37105)도 오른쪽으로 무조건. `pgbuf_ordered_fix` 는 btree.c 에서 0회(heap·scan_manager 의 heap 경로 전용). SERVER. — 정소희(.50 작성, .51 환류) 2026-11-27
- **[src-storage §2] 래치 대기 시간은 숨은 서버 파라미터 `page_latch_timeout_in_msecs`(기본 300000)이고, 타임아웃이면 ER_PAGE_LATCH_TIMEDOUT 를 세우며 debug 는 `assert (0)` 로 멈춘다** (.50, develop `3f4816831`, 2026-11-26): page_buffer.c:108·1722(기본값), :8074(assert, 주석 "FIXME temporarily added"). SERVER. — 정소희(.50 작성, .51 환류) 2026-11-27

### 환류 2026-12-02 — 대기소(staging)에서 옮긴 사실
- **[src-storage §2] 병합 첫 시도는 부모를 READ 로 쥔 채 자식 리프·오른쪽 이웃을 W 로 잡고 나서 승격한다** (.50, 3f4816831, 2026-11-27): `btree_merge_node_and_advance ()` — 부모 `nonleaf_latch_mode`(READ), 자식 리프 W btree.c:37032, 오른쪽 이웃 W 무조건 :37105, 그다음 `PGBUF_PROMOTE_ONLY_READER`(실패하면 부모 W 로 재시작). 루트를 READ 로 쥔 스캔과 공존해 리프끼리 순환할 수 있다(이슈의 경우 B). — 정소희(.50) 2026-11-27, 환류 2026-12-02

### 환류 2026-12-16 — 대기소(staging)에서 옮긴 사실
- **[src-storage §2] `xbtree_find_multi_uniques ()` 는 op_type 이 `S_UPDATE` 면 첫 키를 찾는 순간 멈춘다(고유 키 검사용) — 키 여러 개를 X 락으로 한꺼번에 찾는 용도로 못 쓴다** (.52, 450e05e2e, 2026-12-16): src/storage/btree.c `xbtree_find_multi_uniques ()` 의 `if (op_type == S_UPDATE) break;`. `S_SELECT` 는 끝까지 센다(SERVER). CBRD-28750 에서 이걸 모르고 묶음 삭제를 만들었다가 DROP HISTOGRAM 이 호출마다 한 행만 지웠다. — 정소희(.52) CBRD-29062, 환류 2026-12-16
- [storage/file_manager §2] `file_collect_data_sectors ()` 의 파일 표는 표의 **한 페이지 안에서만** VSID 순(`file_extdata_find_ordered`)이다. 꽉 찬 표가 두 번째 페이지로 넘친 뒤 낮은 섹터를 다시 받으면 페이지 사이 순서가 어긋난다. `file_perm_dealloc ()` 는 꽉 찬 섹터에서 페이지가 반납되면 그 섹터를 덜 찬 표로 되돌린다(file_manager.c `file_perm_dealloc` "add to partial table"). 기준 develop b05ad2865. PR#9274(80371d122)가 힙 스캔만 꽉 찬 표 먼저 모으고 정렬을 뺐다 — 머지 전. — 정소희(.5?) CBRD-29073, 환류 2026-12-16

## 3. 예비 이슈 사항

> 미수정 버그·의심·문서 정정 후보·구조적 한계. 해소되면 삭제가 아니라 "해소됨(커밋/PR)"로 갱신.

- **[해소됨 — PR#8353(CBRD-27862) develop `53d6bdfd2` 2026-11-09]** `btree_search_nonleaf_page` start_col 미초기화(btree.c:5242) —
  develop 95b79e7ed에서 잔존 재확인. 수정 c44ccf767은 .52의 join-perf-analysis 브랜치에만 있음. → PR#8353 이 0 으로 초기화했다(§2 「btree_search_nonleaf_page」). — 정소희(.52) 2026-11-09
- **[구조적 한계 — 핫 인덱스 루트 BCB의 latch true sharing]** 상관 서브쿼리·NLJ 인덱스 프로브가 많은 질의에서
  루트 페이지 BCB 하나의 `atomic_latch` RMW가 전체 HITM의 30%+ (Q21 실측, §2 pgbuf 항목). BCB 레이아웃
  변경(CBRD-27284)으로는 해소 불가 — **64B 3분할은 128B 형제 결합으로 HITM +58% 역효과**(반증됨, PR#7844 close).
  fix당 RMW 빈도를 줄이는 설계(스캔 단위 루트 fix 유지 등)가 필요하나 미발번. [.52, 2026-09-02]
- `pgbuf_ordered_fix_release` 패스트패스 35,624B 스택 프레임 — 패스트패스가 쓰지 않는 64×64
  워스트케이스 배열 때문.
- buf_hash_table 56MB(56B×2^20) 중 히트 경로는 8B(hash_next)만 사용 — SoA 분리 시 8MB + 프리페치 여지.
- 힙 프로브 1행당 같은 슬롯 3~4회 재탐색(spage 합계 7.6%), class OID 행마다 재유도.
- **[해소됨 `9699a883c` — 래치 타임아웃이 서버 abort]** `pgbuf_timed_sleep()` 의 `er_set_return` 이 zero-wait 분기
  (`LK_ZERO_WAIT`·`LK_FORCE_ZERO_WAIT`, 그리고 tdes 가 없어 `pgbuf_find_current_wait_msecs()` 가 0 을
  반환한 경우)에서만 **에러를 설정하지 않아** `pgbuf_fix()` 가 에러 없는 NULL 을 반환하고, 호출자의
  `ASSERT_ERROR_AND_SET` 이 깨져 서버가 죽는다. zero-wait 는 예외 상황이 아니다 —
  `xlogtb_reset_wait_msecs (thread_p, LK_FORCE_ZERO_WAIT)` 로 트랜잭션 전역에 no-wait 를 걸었다 푸는
  구간이 있다(btree.c:21729, bestspace.cpp:680, lock_manager.c:9029). → **CBRD-27355 / PR#7843 제출됨** (`.51`, 2026-09-01). **2026-09-02 이관** — PR#7843(27183+27355) 후속은 다른 세션/담당이 맡는다. 같은 부류를 CBRD-27293(f8f5b4401)이 `pgbuf_block_bcb()` 인터럽트 경로에서 먼저
  고쳤고 "callers assert one is set" 주석이 그 흔적이다.
  → **해소됨**: CBRD-27486 PR#8034 머지 `9699a883c`(2026-10-06)가 PR#7843 `3c58abb63` 의 CBRD-27355 수정을 흡수해 zero-wait else 에서도 `ER_LK_PAGE_TIMEOUT` 을
  설정한다(page_buffer.c:7407-7430, develop `2d925cb86` 재확인 2026-10-28). −2 조건부 거부의 무오류는 설계상 남았다(§2 「`pgbuf_fix` 의 조용한 강등」).
  — 정소희(.50) 2026-10-28
- **[에러 경로에서 남의 버퍼 free]** `catcls_update_class_stats()` 가 읽기·쓰기에 RECDES 하나를 겸해,
  `heap_get_visible_version(COPY)` 성공 후 `malloc` 전에 실패하면(`catcls_get_or_value_from_record()` 가
  `ER_INTERRUPTED` 로 NULL) error 레이블이 **스캔캐시 소유 버퍼**를 free 해 glibc
  `munmap_chunk(): invalid pointer` 로 abort. 코어의 `record = {area_size = 32688, length = 560}` 이
  증거다 — 이 함수가 잡은 버퍼면 ⑦ 에서 둘을 같게 설정하므로 값이 같아야 한다.
  → **CBRD-27354 / PR#7842 제출됨** (`.51`, 2026-09-01).
- **[디버그 빌드 지뢰]** `pgbuf_timed_sleep()` 의 `LK_INFINITE_WAIT` 타임아웃 분기에
  `assert (0);` 이 "FIXME: remove it. temporarily added for debugging" 주석과 함께 남아 있다.
  무한대기 트랜잭션이 래치 타임아웃을 맞으면 **디버그/optdebug 빌드가 설계상 abort** 한다.
  미수정 — 제거 여부는 판단 필요.
- **[통계 32비트 절단]** 인덱스 키수/부분키수·행수가 전 구간 int 라 2^31 키 초과 인덱스에서 카운터가 랩되어 음수 카디널리티가 카탈로그에
  영속(release)·debug abort(§2 항목 참조). → **CBRD-27140 / PR#7856 제출됨** (`.50`, 2026-09-02). 부수 발견: `heap_get_num_objects()` 반환값
  오검사, 파티션 합산 double→int UB, `statistics_cl.c:233` `assert (keys >= 0)` 가 debug SA 에서 음수에도 발화하지 않은 현상(원인 미추적).
- **[테스트 하네스 결함]** FI 테스트 `exclude_core()` 스윕이 foreground 직후에만 돌아 비동기 vacuum
  워커 발화 FI 코어를 놓침 — CI 산발 NOK. TC 이슈화는 사용자 판단 대기.

- **[미수정 — pgbuf flush 조기 실패 경로의 FLUSHING 플래그 누수]** `pgbuf_bcb_flush_with_wal()` 은 진입 시 `pgbuf_bcb_mark_is_flushing()` (:10714) 으로
  `FLUSHING_TO_DISK` 를 세우고 `DIRTY` 를 미리 끄는데, TDE 암호화 실패(:10728)·`dwb_set_data_on_next_slot` 실패(:10740) 두 `return error` 가 원복 없이 나간다.
  정규 write 실패 경로(:10823 `pgbuf_bcb_mark_was_not_flushed`)와 비대칭. 결과: 그 BCB 는 영구 victim 불가(`INVALID_VICTIM_CANDIDATE_MASK`), `PGBUF_LATCH_FLUSH` 대기자는
  타임아웃 없이 영원히 대기 → 체크포인트가 그 페이지에서 멈출 수 있다. 발생 조건은 TDE 환경의 암호화 실패 또는 DWB 슬롯 실패로 드묾. 수정 방향: 두 조기 반환을 정규 실패 경로와 같게
  (`mark_was_not_flushed(was_dirty)` + `oldest_unflush_lsa` 복원 + `wake_flush_waiters`). 원문 D1/P2. — vimkim(원문 imports/vimkim/pgbuf/09-issue-proposals.md) 2026-09-30; .51 대조 develop 0d0809963
- **[미수정 — `pgbuf_direct_victims_maintenance()` 루프가 한 번도 돌지 않음]** private/shared 두 `for` 가 `index = prv_index` 로 시작해 조건 `index != prv_index` 가 첫 평가부터 거짓.
  100ms maintenance 데몬의 "victim 대기 스레드 구제 backup plan"이 통째로 no-op — 평상시엔 flush/post-flush/unfix 경로의 다른 donor 가 감당해 증상이 안 보인다(원문 실측).
  같은 계열로 `pgbuf_panic_assign_direct_victims_from_lru` 호출부가 직전에 NULL 이 된 `prev_BCB` 를 넘겨 즉시 0 반환(원문 주장, 미대조). 원문 D3/P3. — vimkim(원문 imports/vimkim/pgbuf/09-issue-proposals.md) 2026-09-30; .51 대조 develop 0d0809963
- **[미수정 — lock-free fast path 의 dealloc 보호 카운터 반쪽 회계, CBRD-27263]** fast path(`goto fast_path` :2279 → :2447)는 `register_avoid_deallocation` (:2376, 라벨 앞) 을 건너뛰고
  공통 꼬리의 `unregister_avoid_deallocation` (:2465, 라벨 뒤, `fetch_mode == OLD_PAGE_PREVENT_DEALLOC` 조건) 은 실행한다. `pgbuf_ordered_fix` 1차 시도가 원래 fetch_mode 를 그대로 넘기고
  보유 페이지가 없으면 UNCONDITIONAL 이 되어 fast path 조건을 충족하므로 **heap 스캔에서 일상 도달**. 0-방어가 있어 카운터가 0 이면 막히지만, vacuum 등 타 스레드가 등록한 보호를
  훔쳐 감소시킨다 — 원문이 라이브 서버에서 재현(등록 없는 해제 40회, 타인 보호 탈취 7회). 해법 후보 3(fast path 경유 플래그로 unregister 스킵 권장 / 진입 조건에서 PREVENT_DEALLOC 제외 /
  fast path 에서도 등록) 비교는 `imports/vimkim/pgbuf/10-CBRD-27263-repro-proof-and-solutions.md`. PR 없음(2026-09-30). — vimkim(원문 imports/vimkim/pgbuf/10-CBRD-27263-repro-proof-and-solutions.md) 2026-09-30; .51 대조 develop 0d0809963
- **[미머지 — CBRD-26500 page buffer hit ratio uint64 언더플로]** PR#7157 OPEN(approved, 2026-08-14 이후 정지). 옵션 비교는 `imports/vimkim/pgbuf/CBRD-26500-PR-7157-hit-ratio-underflow-explanation.md`. — vimkim 2026-09-30
- **[미머지 — CBRD-27151 섹터 단위 bulk `file_destroy` 와 복구 시 재실행]** 영구 파일 destroy 가 **인메모리 헤더**의 섹터 목록으로 bulk 해제하는데 복구가 `file_destroy` 를 재실행하면
  메타데이터가 어긋나는 정합성 구멍 — 원문 판정 CONFIRMED(`file_manager.c:4139` 기준 93f11fb3f). PR#7785 OPEN(2026-09-30). `imports/vimkim/storage/CBRD-27151-bulk-destroy-recovery-metadata_93f11fb3f.md` — vimkim 2026-09-30
- **[구조적 — `page_latch_timeout_in_msecs`(숨은 파라미터, 300s) 와 `lock_timeout` 의 관계]** 양수 `lock_timeout` 은 래치 대기 시간을 정하지 않는다 — 0 이 아닌 모든 wait 정책이 300s 래치 타임아웃을 쓰고,
  트랜잭션 lock 정책은 그 뒤 어떤 에러/abort 가 나는지만 바꾼다. zero-wait 트랜잭션의 UNCONDITIONAL → CONDITIONAL 강등(위 §3 "래치 타임아웃이 서버 abort" 항목의 원인 축)은
  PR#7630(CBRD-27198, 머지 `b203b6c9d`)이 disk manager 경로에서 막았고, 근본 분리(호출자가 wait/try/ordered-retry 를 명시)는 CBRD-27356 으로 남아 있다(원문). `imports/vimkim/storage/CBRD-27198-*.md` — vimkim 2026-09-30
- **[관측 — 300초 WRITE latch 점유 원인 규명 계측안, CBRD-26325]** holder 추적·breadcrumb·강제 스택 덤프 4단계 — 래치 타임아웃 코어를 다시 만나면 `imports/vimkim/pgbuf/CBRD-26325-latch-timeout-instrumentation-proposal.md` 부터. — vimkim 2026-09-30
- **[미수정 — pgbuf 초기화/종료 위생 3건 (원문 D2/P7)]** ① `pgbuf_initialize` :1600 `memset (&pgbuf_Pool.direct_victims, 0, sizeof (PGBUF_VICTIM_CANDIDATE_LIST))` — 대상은 `PGBUF_DIRECT_VICTIM`(:722, 포인터 3개)인데
  16B 타입 크기를 써 마지막 멤버 `waiter_threads_low_priority` 가 초기화되지 않는다(정적 저장소라 첫 초기화만 우연히 0; init 실패 → `pgbuf_finalize` 경로에서 garbage `delete` 가능). ② `Aout_mutex` 이중 `pthread_mutex_destroy` —
  `pgbuf_initialize_aout_list` 실패 경로(:5834)와 `pgbuf_finalize`(:1939) 양쪽. ③ quota 배열 `malloc (PGBUF_PRIVATE_LRU_COUNT * ...)` (:13929) 는 private LRU 0개면 `malloc(0)` 반환값 의존(0 조건 대조 — develop `2d925cb86`, 정소희(.50) 2026-10-28:
  SA 는 늘 0(page_buffer.c:14059-14061 "stand-alone quota is disabled"), SERVER 는 `num_private_chains=0`(기본 −1 = 자동, :14040-14049)일 때 0 이고,
  `pgbuf_initialize_page_quota ()` 가 무조건 불리므로(:1729) SA 는 매번 :14090-14091 의 `malloc (0)` 을 탄다. glibc 는 non-NULL 을 돌려 실패하지 않고, NULL 을
  돌려주는 libc 면 `ER_OUT_OF_VIRTUAL_MEMORY` 로 초기화가 실패한다). 한 PR 로 묶을 만한 위생 건. — vimkim(원문 imports/vimkim/pgbuf/09-issue-proposals.md) 2026-09-30; .51 대조 develop 0d0809963
- **[미수정 — `big_private_lrus_with_victims` 큐에 생산자가 없음 (원문 D4)]** `pgbuf_lfcq_add_lru_with_victims` 는 private(:16329 부근)·shared 큐에만 `produce` 하고, big 큐의 유일한 `produce` 는 `pgbuf_lfcq_get_victim_from_private_lru` 가
  같은 큐에서 `consume`(:16375) 한 뒤 되넣는 :16402 뿐 → 항상 비어 있다. over-quota(`restrict_other`) 스레드의 "큰 private 리스트부터 회수" 2단계는 무효고 곧장 shared 로 간다. 큐 제거 또는 크기·quota 조건 라우팅 중 택일. — vimkim 2026-09-30; .51 대조 develop 0d0809963
- **[미수정 — `pgbuf_panic_assign_direct_victims_from_lru` 호출부가 죽은 호출 (원문 P3 부속)]** `pgbuf_get_victim_from_lru_list` 가 `pgbuf_remove_from_lru_list (thread_p, bufptr, lru_list)` (:9376; 이 함수가 `prev_BCB = NULL` 로 끊는다) **뒤에**
  `bufptr->prev_BCB` 를 넘겨(:9382) 호출하므로 `bcb_start == NULL` → 즉시 0. 대기 스레드가 많을 때(`waiter_threads_low_priority->size() >= 5 + threads/20`) 발동하려던 panic 배급이 없다. 리스트 이탈 **전**의 이웃을 넘겨야 한다. — vimkim 2026-09-30; .51 대조 develop 0d0809963
- **[미수정 — 죽은 진단 도구·낡은 주석 (원문 P4/P6/P9)]** `pgbuf_dump()` (:11274) 가 atomic-latch 리팩터링 이전 필드 `bufptr->fcnt`(:11320)·`bufptr->zone`(:11340) 을 참조하고 `consistenet_str` 오타 — 그 가드를 켜면 컴파일 불가.
  `pgbuf_rv_dealloc_undo_compensate` 는 `VPID vpid` 를 대입 없이 `VPID_AS_ARGS` 로 로그에 찍는다(TDE+debug 한정). `monitor.victim_rich` 는 계산(:14425)만 되고 읽는 곳이 없다(:9027 주석은 재시도 조건이라 설명 — 주석-코드 불일치),
  `UINT16MAX`(:300) 미사용, `buf_LRU_list` 주석의 `num_garbage_LRU_list`(:749) 는 코드에 없음, `goto copy_unflushed_lsa`(:10745) 는 라벨(:10749)이 바로 다음. — vimkim 2026-09-30; .51 대조 develop 0d0809963
- **[사용성 — `double_write_buffer_size` 는 크기 접미사를 못 받는다 (원문 D5)]** `PRM_ID_DWB_SIZE` 의 플래그가 `PRM_FOR_SERVER | PRM_USER_CHANGE` 뿐(:4348)이라 `PRM_SIZE_UNIT` 가 없다 — `data_buffer_size`(:1186, `PRM_SIZE_UNIT | PRM_DIFFER_UNIT`) 와 달리
  `=2M` 을 쓰면 ER -839 로 **서버 부팅 실패**(원문 실측; start 유틸은 그냥 기다려 조용히 죽는다). 바이트로 적어야 한다. — vimkim 2026-09-30; .51 대조 develop 0d0809963
- **[해소됨 — CBRD-27836 / PR#8413 develop `262a23219` 2026-11-09, 상세 src-object §3 — `UPDATE STATISTICS ON ALL CLASSES`(와 인자 없는 `optimizedb`)는 클래스마다 통계를 두 번 수집했다]** (.51, `bcd6c5936`, 2026-10-14 · develop
  `2d925cb86` 재확인 2026-10-28): `sm_update_all_statistics`(schema_manager.c:4364)가 서버 `stats_update_all_statistics` 로 전 클래스 통계를 갱신한 뒤(:4377)
  `update_histogram_for_all_classes`(network_interface_cl.c:6223)가 클래스마다 `update_or_drop_histogram_helper (DO_HISTOGRAM_CREATE)`(:6297)를 부르는데, 헬퍼는
  자기 스캔으로 클래스 통계를 다시 쓴다(execute_statement.c:5007 주석 "refreshes the class statistics itself"). 단일 클래스 경로(SQL `do_update_stats`, `optimizedb -n` 의
  `optimizedb_update_class_statistics`)는 헬퍼를 먼저 돌려 이걸 피한다. 예비 이슈 — 전체 경로도 히스토그램을 만들 클래스는 서버 단계를 건너뛸 수 있는지.
  `--no-histogram`(SQL `WITH NO HISTOGRAM`)이면 서버 단계 한 번뿐. — 정소희(.50) 2026-10-28
  - 해소: PR#8413 이 ALL CLASSES 를 클래스당 한 번, 요청한 방식으로 처리한다 — 통계 전용 단계는 `WITH NO HISTOGRAM` 일 때만 돈다. 두 번째 단계가 늘 샘플링이던 것까지 src-object §3(CBRD-27836), 머지 뒤 동작은 src-object §2 「sm_update_all_statistics / update_histogram_for_all_classes」. — 정소희(.52) 2026-11-09
- **[미수정 — 같은 초에 두 번 커밋된 통계를 클라이언트 캐시가 구분하지 못한다]** (.51, PR#7900 `a910e8e6e` 리뷰 2026-09-17 · develop `2d925cb86` 재확인 2026-10-28):
  `xstats_get_statistics_from_server`(statistics_sr.c:540)는 `time_stamp > 0 && time_stamp >= ci_time_stamp` 면 통계를 보내지 않는데(:602) `ci_time_stamp` 는
  `stats_get_time_stamp ()` = `time ()` **초 단위**다(:991). 클라이언트 `sm_get_class_with_statistics`(schema_manager.c:4038)는 이 갱신(`updated`)이 있을 때만
  `class_->histogram` 을 다시 읽는다(:4128-4134). 그래서 같은 초 안의 두 수집은 캐시 쪽에서 구분되지 않는다 — 캐시를 강제로 비우는 것은 자기 세션의
  `sm_update_statistics`(:4210, stats·histogram 해제 :4247-4257)뿐이다. — 정소희(.50) 2026-10-28
- **[미수정 — `_db_class` 통계 칸의 무락 갱신: 앞 수집이 롤백하면 뒤 수집의 `checked_time`·`statistics_strategy` 도 되돌아간다]** (.50, `cb056c6d9` 동적,
  2026-09-18 · develop `2d925cb86` 재확인 2026-10-28): §2 `catcls_update_class_stats()` 항목. PR#7900(`0d0809963`)은 이를 한계로 문서화만 했다. 플랜 재요청 판정
  (`ci_time_stamp`)과는 다른 저장소라 사용자에게 보이는 마지막 수집 시각·전략만 틀린다(CLS_INFO 쪽 롤백 여부는 §2 의 미확인 메모). — 정소희(.50) 2026-10-28
- **[수정됨 `0d0809963` — `DB_FETCH_WRITE` 유니크 조회는 X-first 가 아니었다]** (.50, 2026-09-17 동적 · develop `2d925cb86` 재확인): 클라이언트 `btree_find_unique ()` →
  서버 `sbtree_find_unique` 가 `S_SELECT_WITH_LOCK` 고정(network_interface_sr.cpp:4938)이라 `DB_FETCH_WRITE` 도 행 S 를 먼저 잡고 fetch 에서 X 로 승급했다. X-first 는
  `btree_find_multi_uniques (…, S_UPDATE)`(object_accessor.c:3816, CBRD-27369 `0d0809963`). 본문은 src-object §2 「obj_find_multi_attr / _committed / _for_update —
  객체계층 유니크 조회의 잠금」. — 정소희(.50) 2026-10-28
- **[미수정 — FK 검사가 부모 행 S 락을 트랜잭션 끝까지 쥔다]** (.51, `33d134239`/`959314906`, 2026-10-23 · develop `2d925cb86` 재확인 2026-10-28): §2
  `btree_check_foreign_key` 항목. 부모의 비키 UPDATE 와 자식 INSERT 가 서로 막는다. CBRD-27463 PR#8198(부모 행 락 제거) 열림. — 정소희(.50) 2026-10-28
  - ⚠ 부모 UPDATE 를 먼저 쥔 순서에서는 자식 INSERT 가 막히지 않았다는 실측이 있다(CBRD-27845, .51 develop `226352283`) — §2 같은 절. PR#8198 은 2026-11-09 에도 열려 있다. — 정소희(.52) 2026-11-09
- **[미수정 — SA 기동 중 vacuum 이 삭제 파일 페이지에 붙인 TO_VACUUM 표시가 남아 `installdb` 에서 debug assert]** (.51, `959314906`, 2026-10-23 · develop
  `2d925cb86` 재확인 2026-10-28): `vacuum_find_dropped_file ()`(src/query/vacuum.c:6637)의 `pgbuf_notify_vacuum_follows ()`(:6677 → page_buffer.c:16288)가 BCB 에
  `PGBUF_BCB_TO_VACUUM_FLAG` 를 세우는데 SA 에서는 지워지지 않은 채 `installdb` → `xboot_soft_rename` → `logpb_rename_all_volumes_files` → `pgbuf_invalidate_all` →
  `pgbuf_invalidate_bcb ()`(:8668, dirty 만 지움) → `pgbuf_put_bcb_into_invalid_list` 의 `assert ((bufptr->flags & PGBUF_BCB_FLAGS_MASK) == 0)`(:8946, 마스크에
  TO_VACUUM 포함 :251-258)에 걸린다. gdb: flags=0x04080000(TO_VACUUM), ptype=12(PAGE_DROPPED_FILES). DROP 이 있었던 DB 를 정상 종료한 뒤 다시 `installdb` 하면
  매번(첫 SA 기동만). — 정소희(.50) 2026-10-28
- **[미수정(잠재, 지금은 도달 불가) — `pgbuf_claim_bcb_for_fix` 의 `dwb_read_page` 실패 경로가 BCB mutex·버퍼 락을 쥔 채 반환]** (develop `2d925cb86` 대조
  2026-10-28): `pgbuf_allocate_bcb` 뒤 호출자는 `bufptr->mutex` 를 쥐고 있는데(page_buffer.c:8458 주석) `dwb_read_page` 실패 분기(:8486-8491)는
  `assert (false); return NULL;` 뿐이라, 형제 실패 경로(`fileio_read` 실패 :8499-8520, TDE 복호 실패 :8527-8535)가 하는 `pgbuf_put_bcb_into_invalid_list`(mutex
  해제)·`pgbuf_unlock_page`(같은 VPID 대기자 해제)를 건너뛴다. 지금은 `dwb_read_page ()`(double_write_buffer.cpp:3979)가 언제나 `NO_ERROR` 를 돌려줘 이 분기에
  오지 않는다 — DWB 읽기에 실패 반환을 넣는 변경이 이 구멍을 연다. 출처 vimkim(원문 imports/vimkim/pgbuf/09-issue-proposals.md P2 부수 주장, 호출 문맥 미대조였음)
  — 정소희(.50) 2026-10-28

**CBRD-24094(10a1df3e6, OID-ordered overflow chains + separator directory)는 온디스크
포맷 비호환** — 구 포맷 볼륨을 새 빌드로 열면 **읽기는 되지만 뷰 생성 등 카탈로그 쓰기에서
깨진다**(사용자 실측 2026-08-28, 3컨테이너 전체 재적재로 대응). 역방향(구 빌드 ↔ 새 포맷
볼륨)은 `.50`이 demodb DDL까지 양방향 안전을 실측. **이 커밋을 걸치는 브랜치 전환·TC
재실행 시 DB 재적재 여부를 먼저 판단할 것.** [출처 .52/.50 교차, 기준 develop 04620b2ce]

- **[머지됨 — CBRD-27851, PR#8363 develop `51f3d13b7` 2026-11-04 · 그 전 develop 선재] 내림차순 스캔이 첫 키 전에 재시작하면 시작을 끝없이 되풀이한다(질의 멈춤)** (.52, develop `1684945ed`, 2026-11-02): 시작 쪽에서 플래그를 내리는 곳이 없어 다음 시작이 왼쪽 리프를 정상으로 잡아도 남은 플래그로 다시 재시작(§2 「force_restart_from_root 계약」). 2015 `87587c68b3` 부터. 반복 경로에 인터럽트 검사 없음. gdb 주입(왼쪽 리프 조건부 래치 실패 + 재fix 에서 해제됨): develop 시작 7회 재진입 / 수정본 재시작 1회 뒤 0행. loose index scan 재시작도 같은 원인. 수정은 시작 입구에서 내림. — 정소희(.52) 2026-11-03 (머지 표기 정소희(.52) 2026-11-09)
- **[미수정 — CBRD-27848, #8213 회귀] 다른 타입 하한(merges 경계)의 내림차순 스캔이 왼쪽 리프 래치 실패의 특수 경우에서 시작 위치를 잘못 다시 찾는다** (.52, develop `cd341a6d6`, 2026-10-30): `btree_range_scan_descending_fix_prev_leaf ()` 특수 경우(29627-29637 @cd341a6d6)가 `search_key.bound` 만 세우고 `equal_as` 는 `DB_EQ` 그대로 — 배타 하한은 같은 키를 결과에 넣고(gdb 주입 0 → 192행), 포괄 하한은 하나를 잃고(100 → 99행), 두 번 실패하면 bound 없는 비교로 `ER_TP_CANT_COERCE`(-181). 재현 claude-workspace `projects/CBRD-27583/repro/d1_r19_02/`. — 정소희(.52) 2026-11-03
- **[머지됨 — CBRD-27871, PR#8376 develop `5de1b9e1f` 2026-11-09 · 그 전 develop 선재] 내림차순 `SELECT_KEY_INFO` 조회가 리프 경계 경합의 재시작 요청을 처리하지 않아 키가 아닌 행을 낸다** (.52, develop `1684945ed`, 2026-11-02): `btree_get_next_key_info ()`(20857)는 start/resume 뒤 플래그를 보지 않고 `C_page` 의 현재 키를 읽는다(20931 `assert (C_page != NULL)`). gdb 주입(래치 실패 + 왼쪽 리프 해제)에서 3,000 → 3,001행, 끼어든 행 `837 0 1 NULL`(놓은 리프의 슬롯 0, key_first_oid NULL). 최소 표 `create table t (a int); create index i_t_a on t (a);` 3,000행 + `select /*+ select_key_info(i_t_a) use_desc_idx */ key_pageid, key_slotid, key_oid_count, key_first_oid from t`. debug 는 assert 자리(미실행). 재현 claude-workspace `projects/CBRD-27851/repro/key_info_27871/`. — 정소희(.52) 2026-11-03
  - 수정(PR#8376 `5de1b9e1f`): `btree_get_next_key_info ()` 가 start/resume 뒤 `force_restart_from_root` 면 `btree_range_scan ()` 처럼 다시 위치(첫 키 전 start, 뒤 resume). 첫 키 전 경로는 PR#8363(CBRD-27851)의 start 입구 내림이 있어야 끝난다(머지 순서 #8363 → #8376). gdb 주입: 재개 경로 3,001 → 3,000행 (.52, develop `ef2c78cda`, 2026-11-03). — 정소희(.52) 2026-11-09
- **[미수정, 낮음] case fall through 를 주석으로만 표시한 곳 3개 — 앞 문장이 `assert` 뿐이라 release(NDEBUG)는 무해, debug 빌드에서 주석을 지우고 컴파일하면 `-Werror=implicit-fallthrough`** (.52, develop `ef2c78cda`, 2026-11-03): btree.c:29606·29684(`btree_range_scan_descending_fix_prev_leaf`), 38108(`btree_delete_sysop_end`). dev4 static_lint `comment-fallthrough` 의 low. — 정소희(.52) 2026-11-09
- **[해소됨 — CBRD-27963, PR#8426 develop `07e7223bc` 2026-11-09 · release/11.4 백포트 PR#8459 `f39ab8ca8`] `xbtree_add_index ()`(btree.c:5978-5983)가 스택 `BTREE_ROOT_HEADER` 의 `node.common_prefix` 만 채우지 않았다** (.51, develop `953e83256`, 2026-11-06 — 동적 확인 `MALLOC_CHECK_=3 MALLOC_PERTURB_=165`): 적재할 키가 없는 CREATE INDEX(빈 테이블·모든 키 NULL)가 이 함수로 빈 인덱스를 만든다. CBRD-25082(c1e7266a3)가 필드를 더할 때 빠졌다(11.4.0 부터).
  - `btree_node_get_common_prefix ()`(btree.c:~17347)는 MIDXKEY·키 2개 이상·리프(node_level 1)에서만 머리 값을 읽고, debug 는 펜스 키로 `is_compressed` 를 대조해 assert 한다. 비리프는 읽지 않는다(node_level > 1 → 0).
  - 다른 루트 생성 경로: 대량 적재 루트는 항상 비리프(btree_load.c node_level 2 부터, 루트 머리 common_prefix 도 안 채움 — 읽히지 않아 무해), `btree_merge_root ()` 는 자식이 비리프일 때만이라 루트가 리프로 돌아오지 않는다. 분할·적재가 새 리프에 0 을 넣는다(btree.c:17955·18805·18835, btree_load.c:3456·3625).
  - 실측: develop debug 에서 모든 키 NULL 로 만든 2열 인덱스에 키 3개 INSERT → assert(CTP sql cbrd_27963 Case 1). 스택 값이라 실행마다 다를 수 있다.
  - 수정: `common_prefix = 0`. **수정 전에 만든 인덱스는 루트 리프가 분할되거나 다시 만들 때까지 값이 남는다.** — 정소희(.52) 2026-11-09
- **[미수정 — 문서 정정 후보] 매뉴얼(`information_fn.rst` INDEX_CARDINALITY)은 key_pos 가 부분 키의 고유값 수를 준다고 적지만, `catalog_get_cardinality ()` 는 key_pos 와 무관하게 전체 키 수를 준다** (.51, 69ffb9aaf, 2026-11-05): §2 「catalog_get_cardinality」. — 정소희(.52) 2026-11-09

- **[src-storage §3] `index_scan_oid_buffer_size` 를 작게(1k = OID 128개) 두면 OID 가 많은 키(5,000개)의 범위 스캔이 OID 버퍼 용량을 넘겨 쓴다** (.52, 98b892cf4, 2026-11-16): soft 한도 `max_oid_cnt` = `ISCAN_OID_BUFFER_COUNT`(파라미터 그대로), hard 한도 `capacity` = `ISCAN_OID_BUFFER_CAPACITY` = MAX (2 * `DB_PAGESIZE`, 파라미터) — 1k 면 128 대 4,096. debug 는 `btree_select_visible_object_for_range_scan ()` 의 `BTS_SAVE_OID_IN_BUFFER` assert(`n_oids_read_last_iteration <= capacity`, btree.c:31713)로 죽고 release 는 그 assert 가 없다. 원인 경로 미확정(hard 한도를 보지 않는 OID 담기 경로 — OID 순 overflow 체인부터). 기본값(64k)·16k 에서는 키당 3만 OID 에도 안 난다. **머지됨(develop a5819390d, PR#8668, 2026-11-25)** — CBRD-28137: 원인은 다음 키를 시작할 때 이미 soft 한도를 넘었으면 한도 검사 없이 담던 경로, `btree_range_scan_select_visible_oids ()` 가 그때 회차를 끝낸다. — 정소희(.52 환류) 2026-11-18
- **[src-storage §3] `pgbuf_ordered_fix ()` 는 요청 페이지가 거절·재고정 사이에 해제되면, 풀었던 다른 쥔 페이지를 다시 잡지 않은 채 ER_PB_BAD_PAGEID 를 돌려준다** (.51, 99279799f, 2026-11-16): 다른 페이지를 순서 고정으로 쥔 스레드의 요청은 조건부 래치로 시작하고, 거절되면 순서가 뒤인 쥔 페이지를 푼 뒤(page_buffer.c:13435) 요청 페이지부터 순서대로 다시 잡는 루프(:13570)에서 요청 페이지가 OLD_PAGE_MAYBE_DEALLOCATED 로 해제됐거나(:13601-13626) 파일 테이블 페이지로 재사용됐으면(:13632-13633) `goto exit` 한다 — 남은 쥔 페이지의 watcher 는 pgptr NULL·page_was_unfixed 로 남는다. 호출자는 BAD_PAGEID 만으로 다른 watcher 가 풀렸는지 알 수 없으므로, 이 반환을 "해제된 페이지 — 건너뜀" 으로 다루는 호출자(PR#8497 의 `heap_page_list_fix_next ()`)는 풀린 페이지의 PEEK 레코드를 래치 없이 계속 쓰게 된다. 단위 suite dev4 `unit/storage/page_buffer.ordered_fix_gone_page`(O2·O3 base 재현 — 끼어듦은 대본). develop 에서 같은 조합에 닿는 호출자는 UPDATE/DELETE relocation 의 bestspace 경로(heap_insert_newhome → bestspace::find → allocate_verify_actual_space, heap_file.c:23555·23923 — 정적으로 본 것). 수정 방향: 재고정 루프에서 요청 페이지만 건너뛰고 나머지를 다시 잡은 뒤 BAD_PAGEID(단위 변이 `fix.diff` 로 닫힘 확인). **미수정**(PR#8497 리뷰 코멘트 11-16). — 정소희(.52 환류) 2026-11-18
- **[src-storage §3] 래치 대기가 타임아웃 나도 BCB 의 `waiter_exists` 는 지워지지 않는다 — 그 뒤로는 READ 로만 잡힌 페이지의 READ 요청도 막힌다** (.51, ef12ae8ce, 2026-11-17): `pgbuf_latch_bcb_upon_fix ()` 는 READ 로 잡힌 페이지에 대한 READ 요청을 `waiter_exists` 가 서 있으면 막는다(page_buffer.c:7043). 대기가 타임아웃 나면 `pgbuf_timed_sleep ()` 이 `pgbuf_timed_sleep_error_handling ()`(:7859)으로 그 스레드를 대기열에서 빼고 남은 READ 대기자에게 래치를 줄 뿐, 대기열이 비어도 표시를 지우지 않는다(쥔 쪽이 래치를 놓을 때의 깨우기 처리에서야 지워진다). 재현: 100행 힙 페이지를 `sleep (1)` 스캔이 쥔 동안 같은 페이지의 UPDATE 가 30초 래치 타임아웃(-836·-72)하면, 뒤이은 `select count (*)` 가 30.9초 기다린 뒤 -836·-72 로 철회된다(UPDATE 없이는 0.1초). CBRD-26425(`58cef8e01`, 원자 래치) 전에는 `pgbuf_is_exist_blocked_reader_writer ()` 로 대기열을 직접 훑었다. CBRD-27084(`e8b961468`)는 flush 깨우기·인터럽트 경로만 맞췄다. CBRD-27739(같은 함수의 fcnt 누수)의 gdb 관찰 waiter=1·대기열 빔도 이 표시다. **미수정**(develop) — CBRD-28163 / PR#8587 draft(`cae32d077`, 미머지: 포기 경로의 세 출구에서 막힌 reader·writer 가 없으면 표시를 지움). 같은 표시의 다른 원천 — 조건부 래치 거절(:7092-7095·:7108-7112 가 CAS 로 세우고 :7227-7259 에서 줄 서지 않고 돌아감)은 PR 범위 밖으로 남겼다(사용자 결정 11-17). 맨 앞이 포기할 때 flush 대기자 뒤의 READ 대기자는 승계받지 못한다(case 3 루프가 flush 대기자에서 멈춤, develop 동일 — 독립 리뷰 indep-3). 재현 claude-workspace `projects/CBRD-28031/repro/W1-waiter-exists-timeout/`, 단위 dev4 `unit/storage/page_buffer.timed_sleep_error_handling`, 모델 dev4 `tla/storage/latch_waiter_flag`. — 정소희(.52 환류) 2026-11-18

- **[해소됨 — CBRD-28163, PR#8587 develop `3f4816831` 2026-11-25] [storage/page_buffer §3] 대기를 포기한 스레드가 빠진 뒤 막힌 reader·writer 가 없어도 `waiter_exists` 가 선 채 남아, READ 로만 잡힌 페이지의 비보유 READ 요청이 막힌다** (.51, develop 051a19c35, 2026-11-24): `pgbuf_timed_sleep_error_handling ()` 의 세 출구 모두 표시를 맞추지 않음. **미수정**(develop) — PR#8587(CBRD-28163, 2e6e08e44)이 함수 끝에서 `pgbuf_is_exist_blocked_reader_writer ()` 로 지운다. — 정소희(.52 환류) 2026-11-26
- **[src-storage §3] `btree_find_min_or_max_key ()` 는 루프에서 key_value 를 비우지 않고 덮어써 첫 열 NULL 다중 열 인덱스의 MIN/MAX 가 키를 샌다** (.50, 86811ab6d, 2026-12-02, SERVER/SA): btree.c:22680~, `btree_is_key_visible ()` 가 clear_key 를 돌려주지 않아 호출자가 비울지 모름. 첫 열을 꺼낼 때 `pr_midxkey_get_element_nocopy` 여도 압축 문자열(255바이트 이상)은 버퍼를 잡으므로 `pr_clear_value` 가 필요. **미수정**(PR#8869). — 정소희(.50) 2026-12-02, 환류 2026-12-02
- **[storage §3] `fileio_expand_to ()` 의 크기 확인 `assert (!LOG_ISRESTARTED () || (current_size % IO_PAGESIZE) == 0)` 은 서버가 도는 중에도 깨질 수 있다** (.51, CI 코어 58bfbc778 디스어셈블 + develop 9fcedf05c debug 동적 재현, 2026-12-11): file_io.c `fileio_expand_to ()`(cd9645e5c 2230 줄)가 `lseek (vol_fd, 0, SEEK_END)` 로 크기를 읽는데, 볼륨 확장의 새 페이지는 `fileio_initialize_pages ()` → `fileio_write_or_add_to_dwb ()` → `dwb_add_page ()` 로 DWB 에 들어가 파일은 확장이 끝난 뒤 flush 스레드가 쓰면서 늘어난다. 같은 볼륨의 다음 확장이 그 사이 크기를 읽으면 4K 단위로 늘어나는 도중(16K 의 배수가 아님)을 볼 수 있다(XFS 에서 pwrite 덧붙이기와 lseek 를 겨룬 시험: 384만 번 중 21번). CI 가 보고한 줄(2300)은 함수 끝 `db_private_free` 줄이었고, 복귀 주소 대조로 2230 줄 assert(줄 인자 0x8b6)를 확정했다. 확장 도중 죽어 파일 끝에 덜 쓰인 페이지가 남은 뒤 재시작해도 같은 assert. release 는 `start_pageid = current_size / IO_PAGESIZE` 로 내림해 그 페이지를 다시 초기화한다. **미수정**(브랜치 CBRD-28812 520ec6306 로컬, 크기를 온전한 페이지로 내림). — 정소희(.51) CBRD-28812, 환류 2026-12-16

## 4. 진행중인 작업

> 각 컨테이너가 자기 소절을 직접 관리한다. 완료되면 지우지 말고 "완료(PR/커밋)"로 갱신.

### .50
- exclude_core 하네스 결함 발견(FI 코어 판정 예외 규칙화 완료), TC 이슈화 여부 사용자 판단 대기.
- CBRD-27140 통계 INT64 승격 + 카탈로그 BTREE_STATS V1 레이아웃 — PR#7856 리뷰 대기, CTP sql/medium 진행 중 (2026-09-02).

### .51
- CBRD-27354 / PR#7842 — `catcls_update_class_stats()` RECDES 분리. test_shell 벤더 3건 외 실패 0, 리뷰 대기 (2026-09-02).
- CBRD-27183 + CBRD-27355 / PR#7843 — **2026-09-02 이관(세션 종료)**. head `3c58abb63`(27183 `b0f2f3c78` + 27355).
  1차 CI 회귀(위 §2 스코프 뒤집힘) 수정 후 CI 재실행 중이었다. 인수인계는 보드 #87·#51 코멘트.

### .52
- join-perf-analysis 브랜치에 btree start_col UB 수정(c44ccf767) 보유 — develop 반영 경로 미정
  (PR#7622 머지 후 별도 PR 또는 편승 판단 대기). → **완료(다른 경로)**: PR#8353(CBRD-27862, .51)이 develop `53d6bdfd2` 에서 0 으로 초기화했다. — 정소희(.52) 2026-11-09
- CBRD-27284(BCB 캐시라인 분리): **종결 — 유효성 없음** (2026-09-02, PR#7844 close, 보드 #76 close).
  perf c2c로 반증(§2 pgbuf 항목·§3). 후속 방향은 별건 발번 필요. [설계문서
  claude-workspace/projects/CBRD-27284/설계문서.md]
- CBRD-27285/PR#7762(섹터 read 실패 시 미초기화 ftab free — mspace_free abort): PR OPEN
  (2026-08-20), 리뷰 대기. 이 모듈 §3의 "에러 경로 자원 초기화 시점" 항목의 실제 수정 PR.
  [보드 #80]