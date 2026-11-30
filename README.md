# B5-1 · 정보를 엄청 빠르게 찾아주는 작은 저장소 만들기

| 분야 | 구분 | 학습시간 | 필수/선택 |
|---|---|---|---|
| AI/SW 기초 | 자료구조와 알고리즘 | 80시간 | 필수 |

**결과물: CLI로 동작하는 Mini Redis / 언어: Python 3.8 이상 (외부 라이브러리 없음) / 범위: 필수 요구사항만 (보너스 제외)**

`dict`, `set`, `collections`를 쓰지 않고 **해시맵, 이중 연결 리스트, 최소 힙을 직접 만들어서** Redis의 핵심 기능(String 명령어, LRU 자동 제거, TTL 만료)을 구현했습니다.

이 README는 세 부분으로 되어 있습니다.

| 순서 | 섹션 | 내용 |
|---|---|---|
| 1 | [구조 설계](#구조-설계) | Redis가 무엇이고 이 과제가 어디를 만드는지, 자료구조 3개가 맡은 일, 파일 구성 |
| 2 | [따라 치며 검증하기](#따라-치며-검증하기) | 과제 예시를 한 줄씩 쳐서 확인 + 자동 확인 + 단계별 따라 치기 안내 |
| 3 | [과제 요구사항 대응](#과제-요구사항-대응) | 과제 문서의 요구마다 어디에 구현했고 어디서 확인하는지 |

> **평가하시는 분은 [구조 설계](#구조-설계)로 그림을 먼저 보고, [docs/walkthrough.md](docs/walkthrough.md)를 0단계부터 따라 치면 됩니다.**

> ▶ **[작동 원리 애니메이션 열기](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html)**: [다음] 버튼을 누를 때마다 명령 하나가 실행되고, 해시맵·LRU 리스트·힙·메모리가 어떻게 바뀌는지 보입니다. (클론했다면 `docs/animation.html`을 더블클릭해도 됩니다)

| 함께 보는 문서 | 내용 |
|---|---|
| [작동 원리 애니메이션](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html) (`docs/animation.html`) | **[다음] 버튼으로 보는 작동 원리.** 저장 → LRU 제거 → TTL 만료 → 충돌 → 칸 확장을 한 단계씩 |
| [docs/walkthrough.md](docs/walkthrough.md) | **따라 치며 검증하기.** 단계마다 치기 → 결과 체크 → 파이썬으로 안에서 보기 → 개념·평가 항목 연결 |
| [practice/](practice/) | 단계별로 칠 명령(`.txt`)과 나와야 할 결과(`.expected`). `diff`로 한 번에 비교 |
| [docs/evaluation.md](docs/evaluation.md) | **평가표 항목 1~4 정리.** 질문마다 보여줄 곳(그림, 코드 위치)과 말하기 예시 |
| [docs/concepts.md](docs/concepts.md) | 해시맵, 이중 연결 리스트, 힙, LRU, TTL 개념을 그림으로 쉽게 설명 |

## 진행 상황

| 단계 | 할 일 | 파일 | 상태 |
|---|---|---|---|
| A. 자료구조 | 이중 연결 리스트, 해시맵(체이닝, 0.75 확장), 최소 힙을 각각 다른 파일로 | `mini_redis/doubly_linked_list.py`, `hash_map.py`, `min_heap.py` | ✅ |
| B. 저장소 | String 명령어 6개, maxmemory + LRU 제거, EXPIRE/TTL | `mini_redis/store.py` | ✅ |
| C. CLI | `mini-redis>` 프롬프트, 따옴표 파싱, Redis 스타일 출력, 에러 4종 | `mini_redis/cli.py`, `main.py` | ✅ |
| D. 테스트 | 요구사항과 엣지 케이스 27개 | `tests/test_mini_redis.py` | ✅ 27개 통과 |
| E. 문서 | 개념 정리, 평가 항목 정리, 그림 18장, 작동 원리 애니메이션 | `docs/` | ✅ |
| F. 따라 치기 | 단계별 검증 문서 + 시나리오 4쌍 (칠 명령, 기대 결과) | `docs/walkthrough.md`, `practice/` | ✅ 4개 모두 diff 통과 |

---

## 구조 설계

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

### 직접 정한 것 (과제가 열어 둔 부분)

| 정한 것 | 이유 |
|---|---|
| 명령 이름은 대소문자 구분 안 함 (`set` = `SET`) | 실제 Redis와 같게 |
| EXISTS, TTL, EXPIRE는 LRU 순서를 바꾸지 않음 | 과제가 "SET, GET 성공 시"에만 갱신하라고 함 |
| TTL은 남은 초의 **소수점을 버림** | 과제 예시처럼 `EXPIRE 3` 직후 `TTL`이 `2` |
| 만료 키는 **키를 다루는 명령어와 DBSIZE, KEYS, INFO 앞에서** 힙 맨 위부터 정리 (SET은 OOM 검사 다음, CONFIG SET은 정리 안 함) | DBSIZE, KEYS, INFO도 만료된 키를 세지 않도록 |
| 힙에서는 바로 지우지 않고 꺼낼 때 버림 (lazy deletion) | 힙 가운데 항목 찾기는 O(n). 과제에서 허용한 방식 ([설명](docs/concepts.md#6-ttl-만료-관리)) |
| maxmemory를 줄여도 그 자리에서 지우지 않음 | 과제 규칙이 "SET 이후" 초과 시 제거. 다음 SET 때 맞춰짐 |
| 값에 공백이 있으면 큰따옴표: `SET msg "hello world"` | 과제 최소 요구(공백 없는 값 / 따옴표 값) 둘 다 지원. 따옴표가 안 닫히면 에러 |
| `INFO`와 `INFO memory` 모두 메모리 정보 출력 | 메모리 항목만 구현했기 때문 |
| 파일 구성에 `practice/` 추가 | 평가자가 명령을 옮겨 치지 않고 `diff` 한 줄로 결과를 확인하도록 |

---

## 따라 치며 검증하기

먼저 과제 결과 예시를 **한 줄씩 직접 쳐서** 안에서 무슨 일이 일어나는지 확인하고, 그다음 테스트로 한 번에 다시 확인합니다. TTL과 에러까지 단계별 상세는 **[docs/walkthrough.md](docs/walkthrough.md)**에 있습니다.

![따라 치기 순서](docs/images/run_flow.svg)

### 한 줄씩 쳐서 확인하기 (과제 결과 예시)

`python3 main.py`를 실행하고 아래 명령을 **한 줄씩** 칩니다. 줄마다 **나와야 할 출력 → 안에서 일어난 일 → 이 줄로 확인하는 평가 질문**이 있고, ▶는 같은 장면의 [작동 원리 애니메이션](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html)입니다.

```bash
git clone https://github.com/codewhite7777/codyssey_B5-1.git
cd codyssey_B5-1
python3 main.py          # → mini-redis> 가 나오면 아래를 한 줄씩
```

**① 메모리 한도 정하기**

```text
mini-redis> CONFIG SET maxmemory 30
OK
```

- **안에서**: 한도 = **30바이트**. 해시맵 칸 수(8칸)와는 상관없는 숫자입니다. 아직 키가 없어서 used_memory = 0
- **평가**: [항목 1 · 메모리 정보 확인](docs/evaluation.md#항목-1-결과물이-요구사항대로-동작하는가) · ▶ [애니메이션 2단계](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html#step-2)

**② 저장 전에 메모리 상태 보기**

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
| `maxmemory:30` | 쓸 수 있는 **최대 바이트**. used_memory가 이 값을 넘으면 LRU로 지움. 0이면 무제한 | ①에서 **30으로 정해서** |
| `evicted_keys:0` | 한도를 넘어서 **LRU가 자동으로 지운 키의 개수** (계속 누적). DEL이나 TTL 만료로 지운 키는 세지 않음 | 아직 **지운 적이 없어서 0** |

→ ①의 설정이 실제로 들어갔고, **출발점은 0 / 30 / 0**입니다. 마지막 ⑦에서 이 숫자가 어떻게 바뀌었는지 비교합니다. INFO는 보기만 하는 명령이라 뒤의 결과에 영향을 주지 않습니다.

- **평가**: [항목 1 · 메모리 정보 확인](docs/evaluation.md#항목-1-결과물이-요구사항대로-동작하는가) · ▶ [애니메이션 2단계](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html#step-2) (터미널 아래 메모리 칸)

**③ 첫 키 저장**

```text
mini-redis> SET user:1 "Alice"
OK
```

- **안에서**: `hash("user:1")` = 3,458,935,874 → `% 8` = **2번 칸**. 2번 칸은 비어 있었으니(None) 리스트를 새로 만들어 넣습니다. LRU 리스트 맨 앞에 user:1
- **크기**: 키 `user:1` **6바이트** + 값 `Alice` **5바이트** = **11** (따옴표는 세지 않음) → used_memory 0 → **11**
- **평가**: [항목 1 · String 기본 동작](docs/evaluation.md#항목-1-결과물이-요구사항대로-동작하는가), [항목 2 · 해시 함수가 인덱스를 만드는 과정](docs/evaluation.md#q-직접-설계한-해시-함수는-어떤-입력을-받아-어떤-과정으로-인덱스를-만드나) · ▶ [애니메이션 3~4단계](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html#step-3)

**④ 두 번째 키 저장**

```text
mini-redis> SET user:2 "Bob"
OK
```

- **안에서**: 3번 칸에 저장. 새 키는 언제나 LRU **맨 앞**이라 순서는 `user:2 → user:1` (왼쪽 = 최근)
- **크기**: 6 + 3 = 9 → used_memory 11 → **20**
- **평가**: [항목 3 · LRU에서 해시맵과 리스트가 맡은 일](docs/evaluation.md#q-lru에서-해시맵과-이중-연결-리스트의-역할-왜-둘-다-필요한가) · ▶ [애니메이션 5단계](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html#step-5)

**⑤ 한도를 넘는 세 번째 키**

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

- **평가**: [항목 1 · LRU 자동 제거](docs/evaluation.md#항목-1-결과물이-요구사항대로-동작하는가), [항목 3 · 메모리 초과 시 eviction 흐름](docs/evaluation.md#q-메모리-초과-시-eviction-흐름을-단계별로-used_memory-산정갱신-lru-제거-evicted_keys-증가) · ▶ [애니메이션 6~7단계](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html#step-6)

**⑥ 지워진 키 읽기**

```text
mini-redis> GET user:1
(nil)
```

- **안에서**: 해시 함수로 2번 칸에 바로 갑니다 → 리스트가 비어 있음 → `(nil)`. 값을 돌려주지 않았으니 LRU 순서는 **그대로**입니다 (값을 돌려줄 때만 맨 앞으로 옮김)
- **평가**: [항목 1 · String 기본 동작](docs/evaluation.md#항목-1-결과물이-요구사항대로-동작하는가), [항목 3 · GET 전체 흐름 (LRU 갱신 조건)](docs/evaluation.md#q-get-명령어-전체-흐름을-순서대로-ttl-확인--삭제-여부--값-반환--lru-갱신-조건) · ▶ [애니메이션 8단계](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html#step-8)

**⑦ 메모리 정보 다시 보기**

```text
mini-redis> INFO memory
used_memory:22
maxmemory:30
evicted_keys:1
```

②의 출발점과 비교:

| 출력 줄 | ② → ⑦ | 이렇게 된 이유 |
|---|---|---|
| `used_memory:22` | 0 → **22** | 지금 남은 키는 user:2, user:3 두 개. user:2 = 6 + 3 = **9**, user:3 = 6 + 7 = **13** → 9 + 13 = **22**. user:1(11)은 ⑤에서 지워져서 빠짐 |
| `maxmemory:30` | 30 → **30** (그대로) | 한도를 다시 정하지 않음 |
| `evicted_keys:1` | 0 → **1** | ⑤에서 한도를 넘어 LRU가 **user:1 한 개**를 지움 |

- **평가**: [항목 1 · 메모리 정보 확인](docs/evaluation.md#항목-1-결과물이-요구사항대로-동작하는가)
- ②를 뺀 6줄이 과제 문서의 결과 예시 그대로이고, 테스트 `TestMemoryAndLRU.test_assignment_example`이 다시 확인합니다

#### 안쪽까지 직접 보기

위 설명의 칸 번호, LRU 순서, 숫자가 실제 자료구조와 같은지 확인합니다. 레포 폴더에서 아래를 통째로 붙여 넣으면, 명령마다 결과와 안쪽 상태를 출력합니다.

```bash
python3 - <<'EOF'
from mini_redis.store import MiniRedis
from mini_redis.cli import handle_line
db = MiniRedis()
for line in ['CONFIG SET maxmemory 30', 'INFO memory', 'SET user:1 "Alice"', 'SET user:2 "Bob"',
             'SET user:3 "Charlie"', 'GET user:1', 'INFO memory']:
    print('mini-redis>', line)
    print(handle_line(db, line))
    print('   해시맵 칸:', [(i, [e.key for e in b]) for i, b in enumerate(db._data._buckets) if b is not None])
    print('   LRU 순서 :', list(db._lru), '(왼쪽 = 최근)')
    print('   used_memory =', db.used_memory, '| evicted_keys =', db.evicted_keys)
EOF
```

```text
mini-redis> CONFIG SET maxmemory 30
OK
   해시맵 칸: []
   LRU 순서 : [] (왼쪽 = 최근)
   used_memory = 0 | evicted_keys = 0
mini-redis> INFO memory
used_memory:0
maxmemory:30
evicted_keys:0
   해시맵 칸: []
   LRU 순서 : [] (왼쪽 = 최근)
   used_memory = 0 | evicted_keys = 0
mini-redis> SET user:1 "Alice"
OK
   해시맵 칸: [(2, ['user:1'])]
   LRU 순서 : ['user:1'] (왼쪽 = 최근)
   used_memory = 11 | evicted_keys = 0
mini-redis> SET user:2 "Bob"
OK
   해시맵 칸: [(2, ['user:1']), (3, ['user:2'])]
   LRU 순서 : ['user:2', 'user:1'] (왼쪽 = 최근)
   used_memory = 20 | evicted_keys = 0
mini-redis> SET user:3 "Charlie"
OK
   해시맵 칸: [(2, []), (3, ['user:2']), (4, ['user:3'])]
   LRU 순서 : ['user:3', 'user:2'] (왼쪽 = 최근)
   used_memory = 22 | evicted_keys = 1
mini-redis> GET user:1
(nil)
   해시맵 칸: [(2, []), (3, ['user:2']), (4, ['user:3'])]
   LRU 순서 : ['user:3', 'user:2'] (왼쪽 = 최근)
   used_memory = 22 | evicted_keys = 1
mini-redis> INFO memory
used_memory:22
maxmemory:30
evicted_keys:1
   해시맵 칸: [(2, []), (3, ['user:2']), (4, ['user:3'])]
   LRU 순서 : ['user:3', 'user:2'] (왼쪽 = 최근)
   used_memory = 22 | evicted_keys = 1
```

`(2, [])`가 ⑤에서 말한 **빈 채로 남은 2번 칸 리스트**입니다. 이어서 `GET user:2`를 한 뒤 `SET user:4 "Dan"`을 하면, 먼저 넣은 user:2가 아니라 **user:3이 지워지는 것**을 [따라 치기 3단계](docs/walkthrough.md#3단계-lru-자동-제거--리스트-안에서-보기)에서 확인합니다.

### 자동 확인 (테스트와 diff)

위에서 직접 본 결과를 테스트와 시나리오 파일이 한 번에 다시 확인합니다.

```bash
python3 -m unittest -v                    # → Ran 27 tests ... OK
for f in practice/*.txt; do
  diff <(python3 main.py < "$f") "${f%.txt}.expected" > /dev/null && echo "통과: $f" || echo "다름: $f"
done                                      # → 통과: 4줄
```

설치할 라이브러리는 없습니다 (Python 3.8 이상). `diff <(...)`는 bash, zsh 문법입니다. 테스트 명령은 레포 폴더 안에서 **그대로** 칩니다 (`python3 -m unittest -v .`처럼 점을 붙이면 `Empty module name` 에러가 납니다).

### 단계별 따라 치기 (TTL, 에러까지 전부)

| 따라 치기 단계 | 내용 | practice 파일 |
|---|---|---|
| [0단계](docs/walkthrough.md#0단계-준비) | 레포 받기, 테스트 27개 | - |
| [1단계](docs/walkthrough.md#1단계-실행과-종료) | 실행과 종료 | - |
| [2단계](docs/walkthrough.md#2단계-string-명령어--해시맵-안에서-보기) | String 명령어 + 해시맵 안에서 보기 | `01_string` |
| [3단계](docs/walkthrough.md#3단계-lru-자동-제거--리스트-안에서-보기) | LRU 자동 제거 + 리스트 안에서 보기 | `02_lru` |
| [4단계](docs/walkthrough.md#4단계-ttl--힙-안에서-보기) | TTL + 힙 안에서 보기 | `03_ttl` + 3초 직접 |
| [5단계](docs/walkthrough.md#5단계-에러-처리) | 에러 처리 | `04_errors` |

---

## 과제 요구사항 대응

| 과제 요구 | 구현 위치 | 확인 |
|---|---|---|
| 이중 연결 리스트: `prev`, `next`, `data` 노드 + 메서드 6개, 모두 O(1) | [`doubly_linked_list.py`](mini_redis/doubly_linked_list.py) `Node`, `DoublyLinkedList` | `TestDoublyLinkedList`, 따라 치기 [3단계](docs/walkthrough.md#3단계-lru-자동-제거--리스트-안에서-보기) 안에서 보기 |
| 해시맵: 메서드 6개, 해시 함수 직접 설계 | [`hash_map.py`](mini_redis/hash_map.py) `hash_string`, `HashMap` | `TestHashMap`, 따라 치기 [2단계](docs/walkthrough.md#2단계-string-명령어--해시맵-안에서-보기) 안에서 보기 |
| 체이닝 (권장: 이중 연결 리스트 재사용) | 각 버킷 칸 = `DoublyLinkedList` | `test_collision_chaining`, [2단계](docs/walkthrough.md#2단계-string-명령어--해시맵-안에서-보기) (`user:1`, `user:9` → 2번 칸) |
| 로드 팩터 0.75 초과 시 2배 | `HashMap.put` → `_resize` | `test_resize_when_load_factor_over_075`, [2단계](docs/walkthrough.md#2단계-string-명령어--해시맵-안에서-보기) (8칸 → 16칸) |
| 최소 힙: 메서드 4개 + `_heapify_up/down`, `(expire_at, key)` | [`min_heap.py`](mini_redis/min_heap.py) `MinHeap` | `test_pop_in_order`, [4단계](docs/walkthrough.md#4단계-ttl--힙-안에서-보기) 안에서 보기 |
| String 명령어 6개, Redis 스타일 출력 | [`store.py`](mini_redis/store.py) + [`cli.py`](mini_redis/cli.py) `execute` | [2단계](docs/walkthrough.md#2단계-string-명령어--해시맵-안에서-보기) `01_string` |
| 키 기반 명령 전에 만료 확인 | `MiniRedis._get_alive_record` | [4단계](docs/walkthrough.md#4단계-ttl--힙-안에서-보기) |
| SET 덮어쓰기 → TTL 초기화 | `MiniRedis.set` (`expire_at = None`) | [4단계](docs/walkthrough.md#4단계-ttl--힙-안에서-보기), `test_set_overwrite_clears_ttl` |
| GET 성공 시에만 LRU 갱신 | `MiniRedis.get` | [3단계](docs/walkthrough.md#3단계-lru-자동-제거--리스트-안에서-보기), `test_expired_get_does_not_touch_lru` |
| DEL은 데이터/TTL/LRU 모두에서 제거 | `MiniRedis._delete` (힙은 lazy deletion) | `test_del_then_reset_key_not_affected_by_old_ttl` |
| CONFIG SET maxmemory (0 = 무제한), INFO memory 3항목 | `set_maxmemory`, `info_memory` | [3단계](docs/walkthrough.md#3단계-lru-자동-제거--리스트-안에서-보기) `02_lru` |
| used_memory = Σ(utf8 키 + utf8 값), 오버헤드 제외 | `entry_size` | `test_used_memory_utf8_and_overwrite` |
| 초과 시 LRU부터 제거, evicted_keys 누적 | `MiniRedis._evict_until_fit` | [3단계](docs/walkthrough.md#3단계-lru-자동-제거--리스트-안에서-보기) |
| 엔트리 하나가 maxmemory 초과 → 저장 안 하고 OOM | `MiniRedis.set` 첫 줄 | [3단계](docs/walkthrough.md#3단계-lru-자동-제거--리스트-안에서-보기), [5단계](docs/walkthrough.md#5단계-에러-처리) |
| EXPIRE / TTL 규칙 (0, 1, -1, -2, 0 이하 즉시 삭제) | `expire`, `ttl` | [4단계](docs/walkthrough.md#4단계-ttl--힙-안에서-보기) `03_ttl` |
| 힙으로 가장 빠른 만료를 빠르게 찾기 | `MiniRedis._remove_expired_keys` | `test_expired_keys_removed_everywhere`, [4단계](docs/walkthrough.md#4단계-ttl--힙-안에서-보기) |
| `mini-redis>` REPL, exit/quit, 에러 표준 | [`cli.py`](mini_redis/cli.py) `run`, `ERR_*` | [1단계](docs/walkthrough.md#1단계-실행과-종료), [5단계](docs/walkthrough.md#5단계-에러-처리) `04_errors` |
| 따옴표 값 허용 | `parse_line` | [2단계](docs/walkthrough.md#2단계-string-명령어--해시맵-안에서-보기) |
| `dict`, `set`, `collections` 사용 금지 | 코드 전체에서 사용 안 함. 파이썬 `list`는 버킷 고정 길이 배열(`[None] * capacity`)과 힙 배열의 **인덱스 접근**에만 사용 | `test_no_dict_set_collections` (AST 검사) |
| 자료구조마다 독립 파일, docstring | `mini_redis/` 파일 3개 | 각 파일 맨 위 설명 |
| 네트워크, 파일 저장, 복잡 자료형, 동시성 없음 | 구현하지 않음 | - |
| 보너스 과제 | **하지 않음** (필수 범위만) | - |
