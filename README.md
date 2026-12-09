# B5-1 · Mini Redis

정보를 엄청 빠르게 찾아주는 작은 저장소. `dict`, `set`, `collections` 없이 **해시맵 · 이중 연결 리스트 · 최소 힙을 직접 만들어** Redis의 String 명령어, LRU 자동 제거, TTL 만료를 구현했습니다.

> ✅ 필수 요구사항 전부 구현 · ✅ 테스트 27개 통과 · Python 3.8 이상, 외부 라이브러리 없음 · 보너스 제외

**바로 가기**: [3분 확인](#3분-확인) · [구조](#구조) · [요구사항 대응](#과제-요구사항-대응) · [따라 치며 검증하기](#따라-치며-검증하기) · ▶ [작동 원리 애니메이션](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html) · [평가 문서](docs/evaluation.md) · [개념 정리](docs/concepts.md)

## 3분 확인

```bash
git clone https://github.com/codewhite7777/codyssey_B5-1.git
cd codyssey_B5-1
python3 main.py
```

`mini-redis>`가 나오면 과제 문서의 결과 예시를 그대로 칩니다.

```text
mini-redis> CONFIG SET maxmemory 30
OK
mini-redis> SET user:1 "Alice"
OK
mini-redis> SET user:2 "Bob"
OK
mini-redis> SET user:3 "Charlie"
OK
mini-redis> GET user:1
(nil)
mini-redis> INFO memory
used_memory:22
maxmemory:30
evicted_keys:1
```

키 + 값 바이트로 11 + 9 + 13 = 33이 되어 한도 30을 넘자, **가장 오래 안 쓴 user:1**이 자동으로 지워졌습니다. 한 줄씩 무슨 일이 일어나는지는 [3단계](#3단계-lru-자동-제거--메모리-정보), 그림으로는 ▶ [애니메이션](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html#step-2)에서 봅니다.

테스트 27개는 `python3 -m unittest`로 한 번에 돌립니다 (마지막 줄 `OK`).

---

## 구조

### Redis는 무엇이고, 이 과제는 어디를 만드나

![Redis 큰 그림](docs/images/redis_big_picture.svg)

- **Redis** = 메모리에 키-값을 두고, **여러 서버가 같이 쓰는** 저장소입니다. 원본은 보통 DB에 두고, 자주 쓰는 값을 복사해 둡니다.
- 서버는 Redis 메모리를 직접 보지 않고, `GET user:1` 같은 **명령을 보내 값의 복사본을 받습니다.** 내 프로그램 메모리보다는 느리지만(네트워크 왕복), DB보다는 훨씬 빠릅니다.
- **이 과제(Mini Redis)는 Redis의 안쪽**, 즉 명령을 받아 메모리 속 자료구조로 처리하는 부분을 만듭니다. 네트워크 대신 키보드 입력(CLI)을 씁니다.

### 컨셉: Redis가 빠른 이유 = 메모리 + 알맞은 자료구조

Redis는 데이터를 디스크가 아니라 **메모리**에 둡니다. 그런데 메모리에 있어도, 100만 개 중 하나를 찾으려고 처음부터 하나씩 비교하면 느립니다.
그래서 Redis는 할 일마다 **"한 번에 찾을 수 있는" 자료구조**를 골라 씁니다. 이 미션은 그중 세 가지를 직접 만듭니다.

| 질문 | 맡은 자료구조 | 비유 | 걸리는 시간 |
|---|---|---|---|
| "user:1 어디 있지?" | **해시맵** | 이름으로 사물함 번호를 바로 계산 | 평균 O(1) |
| "누가 제일 오래 안 쓰였지?" | **이중 연결 리스트** | 줄 서기. 쓰면 맨 앞으로, 맨 뒤가 가장 오래된 사람 | O(1) |
| "누가 제일 먼저 만료되지?" | **최소 힙** | 마감이 가장 빠른 숙제가 항상 맨 위에 오는 더미 | O(1)로 보기 |

> **O(1)** = 데이터가 10개든 100만 개든 걸리는 시간이 거의 같다. **O(n)** = 데이터가 많을수록 그만큼 오래 걸린다.

메모리는 작아서 언젠가 꽉 차고(→ **LRU**: 가장 오래 안 쓴 것부터 지우기), 어떤 값은 수명이 있습니다(→ **TTL**: 정한 시간이 지나면 지우기). 그래서 리스트와 힙이 필요합니다.

![LRU와 TTL은 왜 필요한가](docs/images/why_lru_ttl.svg)

### 파일 구성

입력 한 줄은 **cli.py가 나누고 → store.py가 규칙대로 처리하고 → 자료구조 3개에 저장**됩니다.

| 파일 | 하는 일 | 핵심 |
|---|---|---|
| [`main.py`](main.py) | 실행 진입점 (`python3 main.py`) | `run()` 호출 한 줄 |
| [`mini_redis/cli.py`](mini_redis/cli.py) | 입력 나누기, 명령 고르기, Redis 스타일 출력, 에러 메시지 | `parse_line`, `execute`, `run` |
| [`mini_redis/store.py`](mini_redis/store.py) | 명령어 규칙: LRU 제거, TTL 만료, used_memory 계산 | `MiniRedis` |
| [`mini_redis/hash_map.py`](mini_redis/hash_map.py) | 키 → Record 저장. 직접 만든 해시 함수 + 체이닝 + 2배 확장 | `HashMap`, `hash_string` |
| [`mini_redis/doubly_linked_list.py`](mini_redis/doubly_linked_list.py) | LRU 순서 기록 + 해시맵 버킷의 체인으로 **재사용** | `DoublyLinkedList` |
| [`mini_redis/min_heap.py`](mini_redis/min_heap.py) | (만료 시각, 키)를 만료가 빠른 순서로 | `MinHeap` |
| [`tests/test_mini_redis.py`](tests/test_mini_redis.py) | 요구사항 확인 테스트 27개 | 가짜 시계로 TTL을 기다리지 않고 확인 |
| [`practice/`](practice/) | 단계별 시나리오: 칠 명령 `NN_이름.txt` + 기대 결과 `NN_이름.expected` | 01 String, 02 LRU, 03 TTL, 04 에러 |

### 키 하나가 저장되는 모습 (Record)

해시맵에는 키마다 **Record** 하나가 들어갑니다. Record가 LRU 리스트 속 자기 노드(`lru_node`)를 기억하기 때문에, 리스트를 뒤지지 않고 바로 옮기거나 뺄 수 있습니다.

| Record 칸 | 뜻 | 예 (`SET user:1 "Alice"` 직후) |
|---|---|---|
| `value` | 저장한 값 | `"Alice"` |
| `lru_node` | LRU 리스트 안의 내 노드 | 리스트 맨 앞 노드 |
| `size` | `len(utf8(key)) + len(utf8(value))` | 6 + 5 = **11** |
| `expire_at` | 만료 시각(초). 없으면 `None` | `None` |

### 자료구조 3개 요약

자세한 설명과 그림은 [docs/concepts.md](docs/concepts.md)에 있습니다.

| 자료구조 | 요구 메서드 (모두 구현) | 이 프로젝트에서의 역할 | 개념 |
|---|---|---|---|
| 이중 연결 리스트 | `insert_front`, `insert_back`, `remove_front`, `remove_back`, `remove_node`, `move_to_front` | ① LRU 순서 (앞 = 최근) ② 해시맵 버킷 체인 | [보기](docs/concepts.md#2-이중-연결-리스트) |
| 해시맵 | `put`, `get`, `remove`, `contains`, `keys`, `size` | 키 → Record | [보기](docs/concepts.md#1-해시맵) |
| 최소 힙 | `push`, `pop`, `peek`, `size`, `_heapify_up`, `_heapify_down` | (만료 시각, 키) 중 가장 빠른 것 찾기 | [보기](docs/concepts.md#5-최소-힙) |

---

## 과제 요구사항 대응

| 과제 요구 | 구현 위치 | 확인 |
|---|---|---|
| 이중 연결 리스트: `prev`, `next`, `data` 노드 + 메서드 6개, 모두 O(1) | [`doubly_linked_list.py`](mini_redis/doubly_linked_list.py) `Node`, `DoublyLinkedList` | `TestDoublyLinkedList`, [애니메이션 노드 옮기기 확대 그림](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html#step-17) |
| 해시맵: 메서드 6개, 해시 함수 직접 설계 | [`hash_map.py`](mini_redis/hash_map.py) `hash_string`, `HashMap` | `TestHashMap`, [애니메이션 1. 저장](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html#step-3) |
| 체이닝 (권장: 이중 연결 리스트 재사용) | 각 버킷 칸 = `DoublyLinkedList` | `test_collision_chaining`, [애니메이션 4. 충돌](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html#step-41) (한 칸에 노드 3개) |
| 로드 팩터 0.75 초과 시 2배 | `HashMap.put` → `_resize` | `test_resize_when_load_factor_over_075`, [애니메이션 5. 칸 확장](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html#step-48) (8칸 → 16칸) |
| 최소 힙: 메서드 4개 + `_heapify_up/down`, `(expire_at, key)` | [`min_heap.py`](mini_redis/min_heap.py) `MinHeap` | `test_pop_in_order`, [애니메이션 힙의 원리](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html#step-26) (배열을 트리로 읽기) · [넣기](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html#step-30) · [꺼내기](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html#step-34) |
| String 명령어 6개, Redis 스타일 출력 | [`store.py`](mini_redis/store.py) + [`cli.py`](mini_redis/cli.py) `execute` | [2단계](#2단계-string-명령어--해시맵) `01_string` |
| 키 기반 명령 전에 만료 확인 | `MiniRedis._get_alive_record` | [4단계](#4단계-ttl-만료) |
| SET 덮어쓰기 → TTL 초기화 | `MiniRedis.set` (`expire_at = None`) | [4단계](#4단계-ttl-만료), `test_set_overwrite_clears_ttl` |
| GET 성공 시에만 LRU 갱신 | `MiniRedis.get` | [3단계](#3단계-lru-자동-제거--메모리-정보), `test_expired_get_does_not_touch_lru` |
| DEL은 데이터/TTL/LRU 모두에서 제거 | `MiniRedis._delete` (힙은 lazy deletion) | `test_del_then_reset_key_not_affected_by_old_ttl` |
| CONFIG SET maxmemory (0 = 무제한), INFO memory 3항목 | `set_maxmemory`, `info_memory` | [3단계](#3단계-lru-자동-제거--메모리-정보) `02_lru` |
| used_memory = Σ(utf8 키 + utf8 값), 오버헤드 제외 | `entry_size` | `test_used_memory_utf8_and_overwrite` |
| 초과 시 LRU부터 제거, evicted_keys 누적 | `MiniRedis._evict_until_fit` | [3단계](#3단계-lru-자동-제거--메모리-정보) |
| 엔트리 하나가 maxmemory 초과 → 저장 안 하고 OOM | `MiniRedis.set` 첫 줄 | [3단계](#3단계-lru-자동-제거--메모리-정보), [5단계](#5단계-에러-처리) |
| EXPIRE / TTL 규칙 (0, 1, -1, -2, 0 이하 즉시 삭제) | `expire`, `ttl` | [4단계](#4단계-ttl-만료) `03_ttl` |
| 힙으로 가장 빠른 만료를 빠르게 찾기 | `MiniRedis._remove_expired_keys` | `test_expired_keys_removed_everywhere`, [4단계](#4단계-ttl-만료) |
| `mini-redis>` REPL, exit/quit, 에러 표준 | [`cli.py`](mini_redis/cli.py) `run`, `ERR_*` | [1단계](#1단계-실행과-종료), [5단계](#5단계-에러-처리) `04_errors` |
| 따옴표 값 허용 | `parse_line` | [2단계](#2단계-string-명령어--해시맵) |
| `dict`, `set`, `collections` 사용 금지 | 코드 전체에서 사용 안 함. 파이썬 `list`는 버킷 고정 길이 배열(`[None] * capacity`)과 힙 배열의 **인덱스 접근**에만 사용 | `test_no_dict_set_collections` (AST 검사) |
| 자료구조마다 독립 파일, docstring | `mini_redis/` 파일 3개 | 각 파일 맨 위 설명 |
| 네트워크, 파일 저장, 복잡 자료형, 동시성 없음 | 구현하지 않음 | - |
| 보너스 과제 | **하지 않음** (필수 범위만) | - |

---

## 따라 치며 검증하기

단계마다 제목 아래 **무엇을 확인하는지**와 **평가 질문**이 한 줄씩 있습니다. 회색 화면 블록이 쳤을 때 나와야 하는 화면 그대로이고, `mini-redis>` 뒤의 명령을 한 줄씩 친 다음 아래 목록에서 그 줄의 뜻을 확인합니다. 번호 `3-5`는 3단계의 5번째 묶음입니다.

| 단계 | 확인하는 것 | 평가 |
|---|---|---|
| [0](#0단계-준비) | 레포 받기 | - |
| [1](#1단계-실행과-종료) | 실행과 종료 | 1 |
| [2](#2단계-string-명령어--해시맵) | String 명령어 6개 | 1, 2 |
| [3](#3단계-lru-자동-제거--메모리-정보) | 과제 결과 예시, LRU 자동 제거, INFO memory, OOM | 1, 2, 3 |
| [4](#4단계-ttl-만료) | EXPIRE / TTL, 3초 만료 | 1, 3 |
| [5](#5단계-에러-처리) | 에러 4종 | 1 |

### 0단계. 준비

```bash
git clone https://github.com/codewhite7777/codyssey_B5-1.git
cd codyssey_B5-1
python3 --version
```

Python 3.8 이상이면 됩니다. 이후 모든 명령은 이 폴더 안에서 칩니다.

### 1단계. 실행과 종료

`mini-redis>`에서 입력 → 실행 → 출력이 반복되는지, 종료되는지 봅니다. · 평가: [항목 1](docs/evaluation.md#항목-1-결과물이-요구사항대로-동작하는가)

```text
$ python3 main.py
mini-redis> set a 1
OK
mini-redis>
mini-redis> exit
```

- `python3 main.py`: `mini-redis>`가 나오면 입력을 기다리는 상태. 한 줄 읽기 → 실행 → 출력을 반복합니다 (REPL)
- `set a 1`: 명령 이름은 대소문자를 가리지 않습니다 (`SET`과 같음)
- 빈 줄(아무것도 안 치고 Enter): 아무것도 출력하지 않고 다시 `mini-redis>`
- `exit`: 종료. `quit`, `Ctrl+D`도 됩니다. 데이터는 메모리에만 있어서 끄면 사라집니다 (파일 저장은 과제 범위 밖)

### 2단계. String 명령어 + 해시맵

SET, GET, DEL, EXISTS, DBSIZE, KEYS가 규칙대로 출력되는지 봅니다. · 평가: [항목 1 String](docs/evaluation.md#항목-1-결과물이-요구사항대로-동작하는가) · [항목 2 해시 함수](docs/evaluation.md#q-직접-설계한-해시-함수는-어떤-입력을-받아-어떤-과정으로-인덱스를-만드나) · ▶ [충돌](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html#step-41) · [칸 확장](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html#step-48)

![해시 테이블 조립도](docs/images/hashtable_anatomy.svg)

`python3 main.py`를 띄워서 칩니다.

**2-1. 저장 (SET)**

```text
mini-redis> SET user:1 "Alice"
OK
mini-redis> SET msg "hello world"
OK
```

- `SET user:1 "Alice"`: 해시 함수로 칸 번호(2번)를 구해 저장. 큰따옴표는 값의 경계 표시라 저장되지 않음 (값 = `Alice`)
- `SET msg "hello world"`: 공백이 있는 값은 큰따옴표로 묶어서 한 덩어리로

<details>
<summary>안에서는: SET 의사코드</summary>

```text
SET(key, value):  # 키에 값을 저장하는 명령
    size = 키 바이트 + 값 바이트  # 이 키가 쓸 메모리를 UTF-8 바이트로 계산 (entry_size)
    if 한도가 있고 size > 한도:  # 키 하나만으로 한도를 넘는지 가장 먼저 확인
        OOM 에러, 저장 안 함  # 다 비워도 안 들어가니 아무것도 바꾸지 않고 끝냄
    만료된 키 정리  # 시간이 지난 키를 먼저 치움 (_remove_expired_keys, 4-6)
    record = 해시맵에서 key 찾기  # 칸 = hash_string(key) % 칸 수, 그 칸 리스트에서 키 글자 비교
    if record가 있으면:  # 이미 있는 키 → 덮어쓰기
        used_memory -= 예전 size  # 예전 값의 크기를 먼저 뺌
        값, size를 바꿈  # Record 안의 값과 크기를 새것으로
        만료를 지움  # 덮어쓰면 TTL 초기화 (expire_at = None)
        LRU에서 그 노드를 맨 앞으로  # 방금 썼으니 '최근'으로 (move_to_front)
    else:  # 없는 키 → 새로 만들기
        node = LRU 맨 앞에 새 노드  # head 바로 뒤에 붙이고 노드 주소를 돌려받음 (insert_front)
        해시맵에 key → Record(값, node, size)  # 노드 주소까지 Record에 담아 저장 (put)
        # put 안에서: 칸이 비었으면 리스트를 만들고, 키 수 / 칸 수 > 0.75면 칸 2배
    used_memory += size  # 새 크기를 더함
    한도를 넘는 동안: LRU 맨 뒤 키 삭제  # 넘쳤으면 가장 오래 안 쓴 키부터 지움 (_evict_until_fit, 3-5)
```

코드: [`mini_redis/store.py`](mini_redis/store.py) `set` · [`mini_redis/hash_map.py`](mini_redis/hash_map.py) `hash_string`, `put`

</details>

**2-2. 읽기 (GET)**

```text
mini-redis> GET user:1
"Alice"
mini-redis> GET msg
"hello world"
mini-redis> GET nope
(nil)
```

- `GET user:1`: 있는 키 → 값을 큰따옴표로 감싸서 출력
- `GET msg`: 공백까지 그대로
- `GET nope`: 없는 키 → `(nil)`

<details>
<summary>안에서는: GET 의사코드</summary>

```text
GET(key):  # 키의 값을 돌려주는 명령
    만료된 키 정리  # 힙 맨 위부터 시간이 지난 키를 지움 (_remove_expired_keys, 4-6)
    record = 해시맵에서 key 찾기  # 칸 = hash_string(key) % 칸 수, 그 칸 리스트를 따라가며 키 글자 비교
    if record가 없으면:  # 저장된 적 없거나 이미 지워진 키
        return (nil)  # 값이 없으니 LRU는 건드리지 않음
    if record의 만료 시각 ≤ 지금:  # 정리 직후 막 만료된 경우를 한 번 더 확인 (_is_expired)
        삭제  # 해시맵, LRU, used_memory에서 지움 (_delete)
        return (nil)  # 만료된 키는 없는 키처럼
    LRU에서 그 노드를 맨 앞으로  # 값을 돌려줄 때만 '최근 사용'으로 (move_to_front)
    return 값  # 화면에 "값"으로 출력
```

코드: [`mini_redis/store.py`](mini_redis/store.py) `get`, `_get_alive_record`

</details>

**2-3. 있는지 확인 (EXISTS)**

```text
mini-redis> EXISTS user:1
(integer) 1
mini-redis> EXISTS nope
(integer) 0
```

- `EXISTS user:1`: 있으면 `1` (확인만 하고 LRU 순서는 바꾸지 않음)
- `EXISTS nope`: 없으면 `0`

**2-4. 개수와 목록 (DBSIZE, KEYS)**

```text
mini-redis> DBSIZE
(integer) 2
mini-redis> KEYS
1. "msg"
2. "user:1"
```

- `DBSIZE`: 지금 키 개수 2 (user:1, msg)
- `KEYS`: 모든 키. 순서는 해시맵 칸 번호 순서 (과제: 순서 상관없음)

**2-5. 지우기 (DEL)**

```text
mini-redis> DEL user:1
(integer) 1
mini-redis> DEL user:1
(integer) 0
mini-redis> DBSIZE
(integer) 1
```

- `DEL user:1`: 지웠으면 `1`
- `DEL user:1`: 이미 없으면 `0`
- `DBSIZE`: msg 하나 남음

<details>
<summary>안에서는: DEL 의사코드</summary>

```text
DEL(key):  # 키를 지우는 명령
    record = 살아 있는 key 찾기  # 만료 정리 + 찾기 + 만료 확인 (GET 앞부분과 같음, _get_alive_record)
    if record가 없으면:  # 없거나 만료된 키
        return 0  # 지운 게 없으니 0
    _delete(key):  # 실제 삭제는 이 함수 하나로 모음
        해시맵에서 key 제거  # 그 칸 리스트에서 키의 노드를 뗌 (HashMap.remove)
        LRU에서 record의 노드 제거  # Record가 들고 있던 주소로 바로 뗌 (remove_node)
        used_memory -= record.size  # 그 키의 크기만큼 메모리를 줄임
        힙의 (만료 시각, 키) 항목은 그대로 둠  # 힙 가운데를 찾는 건 O(n)이라, 나중에 꺼낼 때 버림 (4-6)
    return 1  # 지웠으니 1

※ 만료로 지울 때와 LRU로 지울 때도 같은 _delete를 거칩니다
```

코드: [`mini_redis/store.py`](mini_redis/store.py) `delete`, `_delete`

</details>

**2-6. 다 지운 뒤**

```text
mini-redis> DEL msg
(integer) 1
mini-redis> KEYS
(empty array)
```

- `DEL msg`: 마지막 키 삭제
- `KEYS`: 키가 하나도 없으면 `(empty array)`

### 3단계. LRU 자동 제거 + 메모리 정보

**과제 결과 예시**를 그대로 치고, 이어서 GET이 제거 순서를 바꾸는지, 너무 큰 값은 거부하는지 봅니다. · 평가: [항목 1 LRU, INFO](docs/evaluation.md#항목-1-결과물이-요구사항대로-동작하는가) · [항목 3 eviction 흐름](docs/evaluation.md#q-메모리-초과-시-eviction-흐름을-단계별로-used_memory-산정갱신-lru-제거-evicted_keys-증가) · [항목 3 GET 흐름](docs/evaluation.md#q-get-명령어-전체-흐름을-순서대로-ttl-확인--삭제-여부--값-반환--lru-갱신-조건) · ▶ [LRU 제거](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html#step-7)

| 3-2 | 3-7 | 3-9 | 3-11 |
|---|---|---|---|
| `0 / 30 / 0` 출발점 | `22 / 30 / 1` user:1 제거 | `18 / 30 / 2` user:3 제거 (GET한 user:2는 남음) | `18 / 0 / 2` 무제한 |

![메모리가 차면 무슨 일이?](docs/images/lru_eviction.svg)

`python3 main.py`를 새로 띄워서 3-1부터 칩니다. 3-1 ~ 3-7이 과제 문서의 결과 예시(+ 출발점 확인 3-2)입니다.

**3-1. 메모리 한도 정하기**

```text
mini-redis> CONFIG SET maxmemory 30
OK
```

- 안에서: 한도 = 30바이트. 해시맵 칸 수(8칸)와는 상관없는 숫자입니다. 아직 키가 없어서 used_memory = 0

**3-2. 저장 전에 메모리 상태 보기**

```text
mini-redis> INFO memory
used_memory:0
maxmemory:30
evicted_keys:0
```

출력 3줄의 뜻:

| 출력 줄 | 뜻 | 지금 값이 이런 이유 |
|---|---|---|
| `used_memory:0` | 지금 저장된 **키 바이트 + 값 바이트의 합**. 노드, 배열 같은 자료구조 크기는 세지 않음 | 아직 저장한 키가 **없어서 0** |
| `maxmemory:30` | 쓸 수 있는 **최대 바이트**. used_memory가 이 값을 넘으면 LRU로 지움. 0이면 무제한 | 3-1에서 **30으로 정해서** |
| `evicted_keys:0` | 한도를 넘어서 **LRU가 자동으로 지운 키의 개수** (계속 누적). DEL이나 TTL 만료로 지운 키는 세지 않음 | 아직 **지운 적이 없어서 0** |

→ 3-1의 설정이 실제로 들어갔고, **출발점은 0 / 30 / 0**입니다. 마지막 3-7에서 이 숫자가 어떻게 바뀌었는지 비교합니다. INFO는 보기만 하는 명령이라 뒤의 결과에 영향을 주지 않습니다.


**3-3. 첫 키 저장**

```text
mini-redis> SET user:1 "Alice"
OK
```

- 안에서: `hash("user:1")` = 3,458,935,874 → `% 8` = 2번 칸. 2번 칸은 비어 있었으니(None) 리스트를 새로 만들어 넣습니다. LRU 리스트 맨 앞에 user:1
- 크기: 키 `user:1` 6바이트 + 값 `Alice` 5바이트 = 11 (따옴표는 세지 않음) → used_memory 0 → 11

**3-4. 두 번째 키 저장**

```text
mini-redis> SET user:2 "Bob"
OK
```

- 안에서: 3번 칸에 저장. 새 키는 언제나 LRU 맨 앞이라 순서는 `user:2 → user:1` (왼쪽 = 최근)
- 크기: 6 + 3 = 9 → used_memory 11 → 20

**3-5. 한도를 넘는 세 번째 키**

```text
mini-redis> SET user:3 "Charlie"
OK
```

`OK` 한 줄 안에서 세 가지 일이 차례로 일어납니다.

| 순서 | 안에서 일어난 일 | used_memory | evicted_keys | LRU 순서 (왼쪽 = 최근) |
|---|---|---|---|---|
| 가 | 4번 칸에 저장하고 LRU 맨 앞에 붙임 (6 + 7 = 13) | 20 → **33** (30 초과) | 0 | user:3 → user:2 → user:1 |
| 나 | LRU **맨 뒤** = 가장 오래 안 쓴 user:1을 해시맵과 리스트에서 함께 삭제 | 33 − 11 = **22** | 0 → **1** | user:3 → user:2 |
| 다 | 22 ≤ 30이라 멈추고 `OK` | 22 | 1 | user:3 → user:2 |

2번 칸의 리스트는 user:1이 빠져도 **빈 채로 남습니다**. 제거는 주기적으로 도는 것이 아니라 SET 안에서 바로 일어납니다.


<details>
<summary>안에서는: 한도를 넘었을 때 지우는 의사코드</summary>

```text
SET의 마지막 단계 (_evict_until_fit):  # 저장한 뒤 한도를 넘었으면 맞출 때까지 지움
    while 한도가 있고 used_memory > 한도:  # 한도 0(무제한)이면 바로 끝, 넘친 동안 반복
        oldest = LRU 맨 뒤 키  # tail 바로 앞 = 가장 오래 안 쓴 키 (peek_back, 찾을 필요 없음)
        _delete(oldest)  # 해시맵, LRU, used_memory에서 함께 지움
        evicted_keys += 1  # LRU로 지운 수를 하나 늘림

예 (이 줄):  저장 후 33 > 30 → oldest = user:1 → 33 - 11 = 22, evicted 1
             22 ≤ 30 → 멈춤

※ 방금 넣은 키는 맨 앞에 있고 크기가 한도 이하라서 지워지지 않습니다
※ 제거는 SET 안에서만 일어납니다. CONFIG SET으로 한도를 낮춰도 그 자리에서는 지우지 않고 다음 SET 때 맞춥니다
```

코드: [`mini_redis/store.py`](mini_redis/store.py) `_evict_until_fit`, `_delete`

</details>

**3-6. 지워진 키 읽기**

```text
mini-redis> GET user:1
(nil)
```

- 안에서: 해시 함수로 2번 칸에 바로 갑니다 → 리스트가 비어 있음 → `(nil)`. 값을 돌려주지 않았으니 LRU 순서는 그대로입니다 (값을 돌려줄 때만 맨 앞으로 옮김)

<details>
<summary>안에서는: 값이 없을 때 GET 의사코드</summary>

```text
GET user:1:  # 3-5에서 지워진 키를 읽음
    만료된 키 정리  # 지울 만료 키 없음
    record = 해시맵에서 user:1 찾기  # 2번 칸으로 바로 갔지만 리스트가 비어 있음
    record가 없음 → return (nil)  # 없는 키
    move_to_front를 부르지 않음  # 값을 돌려주지 않았으니 LRU 순서 그대로 (user:3 → user:2)
```

코드: [`mini_redis/store.py`](mini_redis/store.py) `get`

</details>

**3-7. 메모리 정보 다시 보기**

```text
mini-redis> INFO memory
used_memory:22
maxmemory:30
evicted_keys:1
```

3-2의 출발점과 비교:

| 출력 줄 | 3-2 → 3-7 | 이렇게 된 이유 |
|---|---|---|
| `used_memory:22` | 0 → **22** | 지금 남은 키는 user:2, user:3 두 개. user:2 = 6 + 3 = **9**, user:3 = 6 + 7 = **13** → 9 + 13 = **22**. user:1(11)은 3-5에서 지워져서 빠짐 |
| `maxmemory:30` | 30 → **30** (그대로) | 한도를 다시 정하지 않음 |
| `evicted_keys:1` | 0 → **1** | 3-5에서 한도를 넘어 LRU가 **user:1 한 개**를 지움 |

- 3-2를 뺀 6줄이 과제 문서의 결과 예시 그대로이고, 테스트 `TestMemoryAndLRU.test_assignment_example`이 다시 확인합니다

같은 화면에서 이어서 칩니다. 3-8의 GET은 노드를 맨 앞으로 옮기는데, SET과 GET이 각각 어떤 함수로 노드를 움직이는지는 아래 그림과 같습니다.

![노드를 움직이는 함수](docs/images/lru_moves.svg)

| 언제 | 부르는 함수 | 코드 위치 |
|---|---|---|
| SET 새 키 | `insert_front(key)` | [`store.py`](mini_redis/store.py) `set` |
| SET 덮어쓰기, GET 성공 | `move_to_front(record.lru_node)` | `set`, `get` |
| 지우기 (DEL, 만료, LRU 제거) | `peek_back()`으로 맨 뒤 키를 보고 `remove_node(record.lru_node)` | `_evict_until_fit`, `_delete` |

**3-8. GET으로 순서 바꾸기**

```text
mini-redis> KEYS
1. "user:2"
2. "user:3"
mini-redis> GET user:2
"Bob"
```

- `KEYS`: 남은 키는 user:2, user:3
- `GET user:2`: 값을 돌려주면서 user:2를 LRU 맨 앞으로 → `user:2, user:3`. 이제 맨 뒤는 user:3

<details>
<summary>안에서는: 노드를 맨 앞으로 옮기는 의사코드 (GET user:2)</summary>

```text
지금 LRU:  head ⇄ user:3 ⇄ user:2 ⇄ tail  # user:2가 맨 뒤 (다음 삭제 대상)

move_to_front(node):  # node = user:2의 노드 (Record.lru_node로 바로 받음, 리스트를 훑지 않음)
    if head.next is node: return  # 이미 맨 앞이면 바꿀 게 없어서 끝

    # 1) 떼기 (_unlink): 4줄
    node.prev.next = node.next  # user:3.next = tail   → 앞으로 읽을 때 user:2를 건너뜀
    node.next.prev = node.prev  # tail.prev   = user:3 → 뒤로 읽을 때도 user:2를 건너뜀
    node.prev = None  # user:2.prev = None → 떼어 낸 노드의 옛 연결을 비움
    node.next = None  # user:2.next = None

    # 2) head 바로 뒤에 붙이기 (_link_after): 4줄
    next_node = head.next  # 지금 맨 앞(user:3)을 기억해 둠
    node.prev = head  # user:2.prev = head   → user:2의 앞은 head
    node.next = next_node  # user:2.next = user:3 → user:2의 뒤는 user:3
    head.next = node  # head.next   = user:2 → 앞으로 읽으면 user:2가 맨 앞
    next_node.prev = node  # user:3.prev = user:2 → 뒤로 읽어도 user:2가 맨 앞

결과 LRU:  head ⇄ user:2 ⇄ user:3 ⇄ tail  # 이제 맨 뒤(다음 삭제 대상) = user:3
```

코드: [`mini_redis/doubly_linked_list.py`](mini_redis/doubly_linked_list.py) `move_to_front`, `_unlink`, `_link_after`

</details>

**3-9. 한도를 다시 넘기**

```text
mini-redis> SET user:4 "Dan"
OK
mini-redis> KEYS
1. "user:2"
2. "user:4"
mini-redis> INFO memory
used_memory:18
maxmemory:30
evicted_keys:2
```

- `SET user:4 "Dan"`: 6 + 3 = 9 → 22 + 9 = 31 > 30 → 맨 뒤 user:3(13) 삭제 → 18, evicted 2. 먼저 넣은 user:2가 아니라 가장 오래 안 쓴 user:3이 지워짐
- `KEYS`: user:2가 살아남음
- `INFO memory`: user:2(9) + user:4(9) = 18, 지운 수 2

**3-10. 하나만으로 한도를 넘는 값**

```text
mini-redis> SET big 12345678901234567890123456789
(error) OOM command not allowed when used_memory > 'maxmemory'
```

- `SET big 12345678901234567890123456789`: 키 3 + 값 29 = 32 > 30. 다른 키를 지우지 않고 저장 자체를 거부 (OOM)

<details>
<summary>안에서는: 너무 큰 값을 거부하는 의사코드</summary>

```text
SET big 12345678901234567890123456789:  # 값이 29자리 숫자
    size = 3 + 29 = 32  # 키 "big" 3바이트 + 값 29바이트
    if 한도(30)가 있고 32 > 30:  # 키 하나만으로 한도 초과
        OOM 에러 → 끝  # SET의 맨 첫 단계에서 바로 거부
    해시맵, LRU, used_memory 모두 그대로  # 저장도 안 하고 다른 키도 안 지움 (다 비워도 안 들어가므로)
```

코드: [`mini_redis/store.py`](mini_redis/store.py) `set` 첫 줄

</details>

**3-11. 한도 없애기**

```text
mini-redis> CONFIG SET maxmemory 0
OK
mini-redis> INFO memory
used_memory:18
maxmemory:0
evicted_keys:2
```

- `CONFIG SET maxmemory 0`: 0 = 무제한
- `INFO memory`: 한도만 0으로 바뀜. used와 지운 수는 그대로 (지운 수는 계속 누적)

여기서 "가장 오래된 키"는 **가장 먼저 넣은 키가 아니라 가장 오래 안 쓴 키**입니다. 3-8의 `GET user:2` 때문에 3-9에서 user:2 대신 user:3이 지워진 것이 그 증거입니다.

### 4단계. TTL 만료

-1 / -2 / 덮어쓰기 / 즉시 삭제 규칙과, 실제 3초 뒤 만료를 봅니다. · 평가: [항목 1 TTL](docs/evaluation.md#항목-1-결과물이-요구사항대로-동작하는가) · [항목 3 힙](docs/evaluation.md#q-ttl-관리에-힙을-사용한-이유는) · ▶ [TTL 만료](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html#step-22)

![언제 지워지나](docs/images/expire_timeline.svg)

`python3 main.py`를 새로 띄워서 칩니다.

**4-1. 만료가 없을 때, 키가 없을 때**

```text
mini-redis> SET a 1
OK
mini-redis> TTL a
(integer) -1
mini-redis> TTL nope
(integer) -2
mini-redis> EXPIRE nope 10
(integer) 0
```

- `SET a 1`: 키 a 저장
- `TTL a`: `-1` = 키는 있는데 만료 시간이 없음
- `TTL nope`: `-2` = 키가 없음
- `EXPIRE nope 10`: 없는 키에는 걸 수 없어서 `0`

**4-2. 만료 걸기**

```text
mini-redis> EXPIRE a 100
(integer) 1
mini-redis> TTL a
(integer) 99
```

- `EXPIRE a 100`: 만료 시각 = 지금 + 100초를 Record에 적고, 힙에 (만료 시각, a) 튜플을 넣음 → `1`
- `TTL a`: 남은 99.99…초에서 소수점을 버림 → `99`

<details>
<summary>안에서는: EXPIRE, TTL 의사코드</summary>

```text
EXPIRE(key, seconds):  # 키에 만료 시간을 거는 명령
    record = 살아 있는 key 찾기  # 만료 정리 + 찾기 + 만료 확인
    if record가 없으면: return 0  # 없는 키에는 걸 수 없음
    if seconds ≤ 0:  # 0 이하는 '지금 바로 만료'
        삭제  # 해시맵, LRU, used_memory에서 지움 (_delete)
        return 1  # 지웠으니 1
    record.expire_at = 지금 + seconds  # 남은 초가 아니라 '만료될 시각'을 적어 둠
    힙.push((expire_at, key))  # 배열 맨 끝에 넣고, 부모보다 작으면 위로 올림 (_heapify_up)
    return 1  # 걸었으니 1

TTL(key):  # 남은 시간을 보는 명령
    record = 살아 있는 key 찾기  # 만료 정리 + 찾기 + 만료 확인
    if record가 없으면: return -2  # 키가 없음 (만료로 지워진 키 포함)
    if 만료가 없으면: return -1  # 키는 있는데 만료가 안 걸림
    return int(expire_at - 지금)  # 남은 초에서 소수점 버림 (99.99… → 99)

※ EXISTS, TTL, EXPIRE는 LRU 순서를 바꾸지 않습니다 (과제: SET, GET 성공 때만 갱신)
```

코드: [`mini_redis/store.py`](mini_redis/store.py) `expire`, `ttl` · [`mini_redis/min_heap.py`](mini_redis/min_heap.py) `push`, `_heapify_up`

</details>

**4-3. 덮어쓰면 TTL 초기화**

```text
mini-redis> SET a 2
OK
mini-redis> TTL a
(integer) -1
```

- `SET a 2`: 덮어쓰면 만료가 지워짐 (힙에 있던 (시각, a) 항목은 낡은 항목으로 남음)
- `TTL a`: 다시 `-1`

**4-4. 0 이하면 즉시 삭제**

```text
mini-redis> EXPIRE a 0
(integer) 1
mini-redis> EXISTS a
(integer) 0
```

- `EXPIRE a 0`: 바로 지우고 `1`
- `EXISTS a`: 지워져서 `0`

여기부터는 `python3 main.py`를 새로 띄워서, 실제로 3초를 기다립니다.

**4-5. 3초 만료 걸기**

```text
mini-redis> SET user:2 "Bob"
OK
mini-redis> EXPIRE user:2 3
(integer) 1
mini-redis> TTL user:2
(integer) 2
```

- `SET user:2 "Bob"`: 저장
- `EXPIRE user:2 3`: 3초 뒤 만료
- `TTL user:2`: 2.9…초 → 소수점 버림 → `2` (치는 속도에 따라 `1`). 과제 예시와 같은 이유

**4-6. 3초 기다린 뒤**

```text
mini-redis> GET user:2
(nil)
mini-redis> TTL user:2
(integer) -2
```

- `GET user:2`: 명령이 오면 먼저 힙 맨 위부터 만료된 키를 지움 → user:2 삭제 → `(nil)`
- `TTL user:2`: 처음부터 없던 키처럼 `-2`

<details>
<summary>안에서는: 만료된 키를 꺼내 지우는 의사코드</summary>

```text
_remove_expired_keys():  # GET, SET, DEL, EXISTS, EXPIRE, TTL, DBSIZE, KEYS, INFO가 처리 전에 먼저 부름
    now = 지금 시각  # 비교 기준이 되는 시각을 한 번 읽음
    while 힙이 비어 있지 않고 힙 맨 위 시각 ≤ now:  # 가장 빠른 만료가 지났으면 계속
        (시각, 키) = 힙.pop()  # 맨 위를 꺼내고, 맨 끝 값을 맨 위로 올려 아래로 내림 (_heapify_down)
        record = 해시맵에서 키 찾기  # 힙은 키 이름만 알아서, 해시맵으로 Record를 찾음
        if record가 있고 record.expire_at == 시각:  # Record의 만료 시각과 같으면 진짜 만료
            _delete(키)  # 해시맵, LRU, used_memory에서 지움
        else: 버림  # 낡은 항목 (덮어쓰기, EXPIRE 재설정, DEL 이후)
    # 맨 위가 아직 안 지났으면 나머지도 전부 안 지난 것 → 멈춤

이 줄:  힙 맨 위 (3.1초, user:2) ≤ 지금 → 꺼냄 → Record 시각도 3.1 → user:2 삭제
        그다음 GET 처리 → user:2 없음 → (nil)
```

코드: [`mini_redis/store.py`](mini_redis/store.py) `_remove_expired_keys` · [`mini_redis/min_heap.py`](mini_redis/min_heap.py) `pop`, `_heapify_down`

</details>

만료 시각이 지나도 **명령이 오기 전까지는 아무 일도 일어나지 않습니다**. 크론처럼 주기적으로 지우는 것이 아니라, 다음 명령이 올 때 먼저 정리합니다.

### 5단계. 에러 처리

없는 명령 / 인자 개수 / 정수 아님 / OOM이 표준 형식으로 나오는지 봅니다. · 평가: [항목 1 에러](docs/evaluation.md#항목-1-결과물이-요구사항대로-동작하는가)

`python3 main.py`를 새로 띄워서 칩니다.

**5-1. 없는 명령**

```text
mini-redis> HELLO
(error) ERR unknown command 'HELLO'
```

- `HELLO`: `ERR unknown command`

**5-2. 인자 개수가 틀림**

```text
mini-redis> GET
(error) ERR wrong number of arguments for 'GET' command
mini-redis> SET onlykey
(error) ERR wrong number of arguments for 'SET' command
```

- `GET`: GET은 키 1개가 필요한데 0개
- `SET onlykey`: SET은 키와 값 2개가 필요

**5-3. 정수가 아님**

```text
mini-redis> CONFIG SET maxmemory abc
(error) ERR value is not an integer or out of range
mini-redis> CONFIG SET maxmemory -5
(error) ERR value is not an integer or out of range
mini-redis> EXPIRE a soon
(error) ERR value is not an integer or out of range
```

- `CONFIG SET maxmemory abc`: 한도는 정수여야 함
- `CONFIG SET maxmemory -5`: 음수는 범위 밖 → 같은 에러
- `EXPIRE a soon`: 초는 정수여야 함

**5-4. 메모리 초과 (OOM)**

```text
mini-redis> CONFIG SET maxmemory 5
OK
mini-redis> SET key toolong
(error) OOM command not allowed when used_memory > 'maxmemory'
```

- `CONFIG SET maxmemory 5`: OOM을 보려고 한도를 5로
- `SET key toolong`: 키 3 + 값 7 = 10 > 5 → 하나만으로 한도 초과 → 저장 안 함

**5-5. (추가) 큰따옴표가 안 닫힘**

```text
mini-redis> SET a "no end
(error) ERR unbalanced quotes in request
```

- `SET a "no end`: 과제 외 추가 에러

그 밖에 `CONFIG SET timeout 5`처럼 maxmemory가 아닌 설정은 `ERR unsupported CONFIG parameter: ...`, `CONFIG GET maxmemory`와 `INFO stats`는 인자 개수 에러로 처리됩니다 (CONFIG는 SET maxmemory, INFO는 memory만 구현).

---

## 함께 보는 문서

| 함께 보는 문서 | 내용 |
|---|---|
| [작동 원리 애니메이션](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html) (`docs/animation.html`) | **[다음] 버튼으로 보는 작동 원리.** 저장 → LRU 제거 → TTL 만료 → 충돌 → 칸 확장을 한 단계씩 |
| [practice/](practice/) | 따라 치기 2~5단계의 명령(`.txt`)과 나와야 할 결과(`.expected`). `python3 main.py < practice/02_lru.txt`처럼 한 번에 넣어 볼 수 있음 |
| [docs/evaluation.md](docs/evaluation.md) | **평가표 항목 1~4 정리.** 질문마다 보여줄 곳(그림, 코드 위치)과 말하기 예시 |
| [docs/concepts.md](docs/concepts.md) | 해시맵, 이중 연결 리스트, 힙, LRU, TTL 개념을 그림으로 쉽게 설명 |
