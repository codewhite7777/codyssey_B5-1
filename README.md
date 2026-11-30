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
| 2 | [따라 치며 검증하기](#따라-치며-검증하기) | 0~6단계를 한 줄씩 치면서 출력과 뜻 확인 (과제 결과 예시는 3단계), 마지막에 테스트로 다시 확인 |
| 3 | [과제 요구사항 대응](#과제-요구사항-대응) | 과제 문서의 요구마다 어디에 구현했고 어디서 확인하는지 |

> **평가하시는 분은 [구조 설계](#구조-설계)로 그림을 먼저 보고, [따라 치며 검증하기](#따라-치며-검증하기)를 0단계부터 한 줄씩 치면 됩니다.**

> ▶ **[작동 원리 애니메이션 열기](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html)**: [다음] 버튼을 누를 때마다 명령 하나가 실행되고, 해시맵·LRU 리스트·힙·메모리가 어떻게 바뀌는지 보입니다. (클론했다면 `docs/animation.html`을 더블클릭해도 됩니다)

| 함께 보는 문서 | 내용 |
|---|---|
| [작동 원리 애니메이션](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html) (`docs/animation.html`) | **[다음] 버튼으로 보는 작동 원리.** 저장 → LRU 제거 → TTL 만료 → 충돌 → 칸 확장을 한 단계씩 |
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
| F. 따라 치기 | README에 0~6단계 한 줄씩 치기 + 시나리오 4쌍 (칠 명령, 기대 결과) | `README.md`, `practice/` | ✅ 4개 모두 diff 통과 |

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

0단계부터 6단계까지 **명령을 한 줄씩 치면서**, 나와야 할 화면과 그 뜻(안에서 일어난 일)을 확인합니다. 순서대로 치면 평가표 항목 1~3을 모두 확인할 수 있고, 평가 시연도 이 순서 그대로 하면 됩니다.

![따라 치기 순서](docs/images/run_flow.svg)

| 단계 | 내용 | 확인하는 평가 항목 |
|---|---|---|
| [0](#0단계-준비) | 레포 받기 | - |
| [1](#1단계-실행과-종료) | 실행과 종료 | 1 |
| [2](#2단계-string-명령어--해시맵) | String 명령어 6개 + 해시맵 안에서 보기 | 1, 2 |
| [3](#3단계-lru-자동-제거--메모리-정보) | **과제 결과 예시**, LRU 자동 제거, INFO memory, OOM + 리스트 안에서 보기 | 1, 2, 3 |
| [4](#4단계-ttl-만료) | EXPIRE / TTL, 3초 직접 기다리기 + 힙 안에서 보기 | 1, 3 |
| [5](#5단계-에러-처리) | 에러 처리 | 1 |
| [6](#6단계-자동으로-다시-확인) | 1~5단계에서 친 것을 파일 `diff`와 테스트 27개로 다시 확인 | 1 |

**읽는 법**: 회색 화면 블록이 **쳤을 때 나와야 하는 화면 그대로**입니다. `mini-redis>` 뒤의 명령을 한 줄씩 치고 화면이 같은지 본 다음, 아래 목록에서 그 줄의 뜻을 확인합니다. 단계마다 `python3 main.py`를 **새로 띄운 상태**에서 시작합니다.

| 화면 표시 | 어디 | 여는 법 | 닫는 법 |
|---|---|---|---|
| `$` | 터미널 | 처음부터 열려 있음 | - |
| `mini-redis>` | Mini Redis | `$ python3 main.py` | `exit`, `quit`, `Ctrl+D` |
| `>>>` | 파이썬 (안에서 보기용) | `$ python3` (레포 폴더에서) | `exit()`, `Ctrl+D` |

### 0단계. 준비

```bash
git clone https://github.com/codewhite7777/codyssey_B5-1.git
cd codyssey_B5-1
python3 --version
```

- `Python 3.8` 이상이면 됩니다. 설치할 라이브러리는 없습니다
- 이후 모든 명령은 이 폴더(`codyssey_B5-1`) 안에서 칩니다

### 1단계. 실행과 종료

**확인하는 평가 질문**: 평가표 항목 1 전체의 바탕 (`mini-redis>`에서 입력 → 실행 → 출력)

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

**확인하는 평가 질문**

- [항목 1 · String 타입 기본 동작: SET, GET, DEL, EXISTS, DBSIZE, KEYS가 모두 정상 동작하는가?](docs/evaluation.md#항목-1-결과물이-요구사항대로-동작하는가)
- [항목 2 · 해시 함수가 어떤 입력을 받아 어떤 과정으로 인덱스를 만드는가?](docs/evaluation.md#q-직접-설계한-해시-함수는-어떤-입력을-받아-어떤-과정으로-인덱스를-만드나)
- [항목 2 · 충돌 해결을 체이닝으로 어떻게 구현했는가? (버킷 내부 구조)](docs/evaluation.md#q-충돌-해결을-체이닝으로-어떻게-구현했나-버킷-내부-구조-선택-포함)
- [항목 2 · 로드 팩터 0.75 초과 시 버킷 2배 확장 절차는?](docs/evaluation.md#q-로드-팩터-075-초과-시-버킷-2배-확장-절차는)

**한 줄씩 치기** (`python3 main.py`)

**① 저장 (SET)**

```text
mini-redis> SET user:1 "Alice"
OK
mini-redis> SET msg "hello world"
OK
```

- `SET user:1 "Alice"`: 해시 함수로 칸 번호(2번)를 구해 저장. 큰따옴표는 값의 경계 표시라 저장되지 않음 (값 = `Alice`)
- `SET msg "hello world"`: 공백이 있는 값은 큰따옴표로 묶어서 한 덩어리로

**② 읽기 (GET)**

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

**③ 있는지 확인 (EXISTS)**

```text
mini-redis> EXISTS user:1
(integer) 1
mini-redis> EXISTS nope
(integer) 0
```

- `EXISTS user:1`: 있으면 `1`
- `EXISTS nope`: 없으면 `0`

**④ 개수와 목록 (DBSIZE, KEYS)**

```text
mini-redis> DBSIZE
(integer) 2
mini-redis> KEYS
1. "msg"
2. "user:1"
```

- `DBSIZE`: 지금 키 개수 2 (user:1, msg)
- `KEYS`: 모든 키. 순서는 해시맵 칸 번호 순서 (과제: 순서 상관없음)

**⑤ 지우기 (DEL)**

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

**⑥ 다 지운 뒤**

```text
mini-redis> DEL msg
(integer) 1
mini-redis> KEYS
(empty array)
```

- `DEL msg`: 마지막 키 삭제
- `KEYS`: 키가 하나도 없으면 `(empty array)`

**안에서 보기 ① 해시 함수와 충돌** (`$ python3`)

```text
>>> from mini_redis.hash_map import HashMap, hash_string
>>> hash_string('user:1')
3458935874
>>> hash_string('user:1') % 8
2
>>> m = HashMap()
>>> m.put('user:1', 'Alice'); m.put('user:9', 'Ivy')
>>> m._index('user:1'), m._index('user:9')
(2, 2)
>>> m._buckets[0] is None
True
>>> type(m._buckets[2]).__name__
'DoublyLinkedList'
>>> [e.key for e in m._buckets[2]]
['user:1', 'user:9']
>>> m.get('user:9')
'Ivy'
```

- `hash_string('user:1')` → `3458935874`: 키 글자(UTF-8 바이트)를 섞어 만든 **해시값**
- `hash_string('user:1') % 8` → `2`: 칸 개수 8로 나눈 나머지 = **칸 번호 2**
- `m._index('user:1'), m._index('user:9')` → `(2, 2)`: 둘 다 2번 칸 = **충돌**
- `m._buckets[0] is None` → `True`: 안 쓴 칸에는 아무것도 없음
- `type(m._buckets[2]).__name__` → `'DoublyLinkedList'`: 쓴 칸에는 **이중 연결 리스트**가 들어 있음
- `[e.key for e in m._buckets[2]]` → `['user:1', 'user:9']`: 2번 칸 리스트에 두 키가 이어져 있음 (**체이닝**)
- `m.get('user:9')` → `'Ivy'`: 2번 칸으로 바로 가서 키 글자를 비교해 정확히 찾음

**안에서 보기 ② 0.75를 넘으면 칸 2배 (같은 파이썬에서 이어서)** (`$ python3`)

```text
>>> m2 = HashMap()
>>> for i in range(1, 7): m2.put('user:%d' % i, 'v')
...
>>> m2.size(), m2.capacity()
(6, 8)
>>> m2._index('user:7')
0
>>> m2.put('user:7', 'v')
>>> m2.size(), m2.capacity()
(7, 16)
>>> m2._index('user:7')
8
```

- `for i in range(1, 7): m2.put('user:%d' % i, 'v')`: 키 6개 넣기. `...`가 나오면 Enter를 한 번 더
- `m2.size(), m2.capacity()` → `(6, 8)`: 6 ÷ 8 = 0.75 → 0.75를 **넘지 않아서** 그대로 8칸
- `m2._index('user:7')` → `0`: 넣기 전, 8칸 기준으로 user:7은 0번 칸
- `m2.size(), m2.capacity()` → `(7, 16)`: 7 ÷ 8 = 0.875 > 0.75 → **16칸으로 2배**
- `m2._index('user:7')` → `8`: 칸 수가 바뀌어서 다시 계산 → 8번 칸으로 이사

![해시 테이블 조립도](docs/images/hashtable_anatomy.svg)

**그림으로 보기**: 애니메이션 [1. 저장](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html#step-3) · [4. 충돌](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html#step-29) · [5. 칸 확장](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html#step-36) · 개념: [해시맵](docs/concepts.md#1-해시맵)

### 3단계. LRU 자동 제거 + 메모리 정보

**확인하는 평가 질문**

- [항목 1 · LRU 자동 제거: maxmemory 설정 후 제한 초과 시 가장 오래된 키가 자동 제거되는가?](docs/evaluation.md#항목-1-결과물이-요구사항대로-동작하는가)
- [항목 1 · 메모리 정보: INFO memory의 used_memory / maxmemory / evicted_keys가 규칙에 맞게 출력되는가?](docs/evaluation.md#항목-1-결과물이-요구사항대로-동작하는가)
- [항목 2 · 이중 연결 리스트의 노드 구조와 핵심 메서드가 O(1)인 이유](docs/evaluation.md#q-이중-연결-리스트의-노드-구조와-핵심-메서드가-o1인-이유는)
- [항목 3 · LRU에서 해시맵과 이중 연결 리스트의 역할, 왜 둘 다 필요한가?](docs/evaluation.md#q-lru에서-해시맵과-이중-연결-리스트의-역할-왜-둘-다-필요한가)
- [항목 3 · O(1) LRU 달성 원리 (조회 + 갱신)](docs/evaluation.md#q-o1-lru-달성-원리를-조회해시--갱신리스트-이동-관점에서)
- [항목 3 · 메모리 초과 시 eviction 흐름 (used_memory 산정/갱신, LRU 제거, evicted_keys 증가)](docs/evaluation.md#q-메모리-초과-시-eviction-흐름을-단계별로-used_memory-산정갱신-lru-제거-evicted_keys-증가)
- [항목 3 · GET 전체 흐름 중 LRU 갱신 조건](docs/evaluation.md#q-get-명령어-전체-흐름을-순서대로-ttl-확인--삭제-여부--값-반환--lru-갱신-조건)

**한 줄씩 치기 ① 과제 결과 예시** (`python3 main.py`를 새로 띄워서)

줄마다 **나와야 할 화면 → 안에서 일어난 일 → 이 줄로 확인하는 평가 질문**이 있고, ▶는 같은 장면의 애니메이션입니다.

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

**한 줄씩 치기 ② 이어서: GET이 순서를 바꾸는지, OOM, 무제한** (같은 화면에서 이어서)

**⑧ GET으로 순서 바꾸기**

```text
mini-redis> KEYS
1. "user:2"
2. "user:3"
mini-redis> GET user:2
"Bob"
```

- `KEYS`: 남은 키는 user:2, user:3
- `GET user:2`: 값을 돌려주면서 user:2를 LRU **맨 앞**으로 → `user:2, user:3`. 이제 맨 뒤는 **user:3**

**⑨ 한도를 다시 넘기**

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

- `SET user:4 "Dan"`: 6 + 3 = 9 → 22 + 9 = **31 > 30** → 맨 뒤 **user:3**(13) 삭제 → **18**, evicted **2**. 먼저 넣은 user:2가 아니라 **가장 오래 안 쓴** user:3이 지워짐
- `KEYS`: user:2가 살아남음
- `INFO memory`: user:2(9) + user:4(9) = **18**, 지운 수 2

**⑩ 하나만으로 한도를 넘는 값**

```text
mini-redis> SET big 12345678901234567890123456789
(error) OOM command not allowed when used_memory > 'maxmemory'
```

- `SET big 12345678901234567890123456789`: 키 3 + 값 29 = **32 > 30**. 다른 키를 지우지 않고 **저장 자체를 거부** (OOM)

**⑪ 한도 없애기**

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

여기서 "가장 오래된 키"는 **가장 먼저 넣은 키가 아니라 가장 오래 안 쓴 키**입니다. ⑧의 `GET user:2` 때문에 ⑨에서 user:2 대신 user:3이 지워진 것이 그 증거입니다.

**안에서 보기** (`$ python3`)

```text
>>> from mini_redis.store import MiniRedis
>>> db = MiniRedis(); db.set_maxmemory(30)
>>> db.set('user:1', 'Alice'); db.set('user:2', 'Bob')
>>> list(db._lru), db.used_memory
(['user:2', 'user:1'], 20)
>>> db.set('user:3', 'Charlie')
>>> list(db._lru), db.used_memory, db.evicted_keys
(['user:3', 'user:2'], 22, 1)
>>> db.get('user:2')
'Bob'
>>> list(db._lru)
['user:2', 'user:3']
>>> db.set('user:4', 'Dan')
>>> list(db._lru), db.used_memory, db.evicted_keys
(['user:4', 'user:2'], 18, 2)
>>> db._data.get('user:2').lru_node.data
'user:2'
```

- `list(db._lru), db.used_memory` → `(['user:2', 'user:1'], 20)`: LRU 리스트(왼쪽 = 최근)와 used_memory
- `list(db._lru), db.used_memory, db.evicted_keys` → `(['user:3', 'user:2'], 22, 1)`: 맨 뒤였던 user:1이 빠지고 22, 1
- `list(db._lru)` → `['user:2', 'user:3']`: GET 성공 → user:2가 **맨 앞**으로
- `list(db._lru), db.used_memory, db.evicted_keys` → `(['user:4', 'user:2'], 18, 2)`: 이번 맨 뒤 user:3이 빠지고 18, 2
- `db._data.get('user:2').lru_node.data` → `'user:2'`: 해시맵의 Record가 **LRU 리스트 속 자기 노드**를 들고 있음 → 리스트를 훑지 않고 바로 옮김 (O(1))

![메모리가 차면 무슨 일이?](docs/images/lru_eviction.svg)

**그림으로 보기**: 애니메이션 [2. LRU 제거](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html#step-6) (노드를 옮길 때 연결 6개가 바뀌는 [확대 그림](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html#step-15) 포함) · 개념: [LRU](docs/concepts.md#4-lru--해시맵--이중-연결-리스트)

### 4단계. TTL 만료

**확인하는 평가 질문**

- [항목 1 · TTL 관리: EXPIRE/TTL 규칙이 동작하며 만료된 키가 적절히 제거되는가?](docs/evaluation.md#항목-1-결과물이-요구사항대로-동작하는가)
- [항목 3 · TTL 관리에 힙을 사용한 이유](docs/evaluation.md#q-ttl-관리에-힙을-사용한-이유는)
- [항목 3 · GET 전체 흐름 (TTL 확인 → 삭제 여부 → 값 반환)](docs/evaluation.md#q-get-명령어-전체-흐름을-순서대로-ttl-확인--삭제-여부--값-반환--lru-갱신-조건)

**한 줄씩 치기 ① 기다릴 필요 없는 규칙** (`python3 main.py`를 새로 띄워서)

**① 만료가 없을 때, 키가 없을 때**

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

**② 만료 걸기**

```text
mini-redis> EXPIRE a 100
(integer) 1
mini-redis> TTL a
(integer) 99
```

- `EXPIRE a 100`: 만료 시각 = 지금 + 100초를 Record에 적고, 힙에 (만료 시각, a) 알림을 넣음 → `1`
- `TTL a`: 남은 99.99…초에서 소수점을 버림 → `99`

**③ 덮어쓰면 TTL 초기화**

```text
mini-redis> SET a 2
OK
mini-redis> TTL a
(integer) -1
```

- `SET a 2`: 덮어쓰면 만료가 지워짐 (힙에 있던 알림은 낡은 것으로 남음)
- `TTL a`: 다시 `-1`

**④ 0 이하면 즉시 삭제**

```text
mini-redis> EXPIRE a 0
(integer) 1
mini-redis> EXISTS a
(integer) 0
```

- `EXPIRE a 0`: 바로 지우고 `1`
- `EXISTS a`: 지워져서 `0`

**한 줄씩 치기 ② 실제로 3초 기다리기** (`python3 main.py`를 새로 띄워서)

**⑤ 3초 만료 걸기**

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

**⑥ 3초 기다린 뒤**

```text
mini-redis> GET user:2
(nil)
mini-redis> TTL user:2
(integer) -2
```

- `GET user:2`: 명령이 오면 **먼저 힙 맨 위부터 만료된 키를 지움** → user:2 삭제 → `(nil)`
- `TTL user:2`: 처음부터 없던 키처럼 `-2`

만료 시각이 지나도 **명령이 오기 전까지는 아무 일도 일어나지 않습니다**. 크론처럼 주기적으로 지우는 것이 아니라, 다음 명령이 올 때 먼저 정리합니다.

**안에서 보기** (`$ python3`)

```text
>>> from mini_redis.store import MiniRedis
>>> db = MiniRedis()
>>> db.set('a', '1'); db.set('b', '2'); db.set('c', '3')
>>> db.expire('a', 30); db.expire('b', 10); db.expire('c', 20)
1
1
1
>>> db._ttl_heap.peek()[1]
'b'
>>> [k for t, k in db._ttl_heap._items]
['b', 'a', 'c']
>>> db.set('b', 'new')
>>> db._data.get('b').expire_at is None
True
>>> db._ttl_heap.size()
3
```

- `db.expire('a', 30); db.expire('b', 10); db.expire('c', 20)` → `1 1 1`: 30초, 10초, 20초 순서로 만료 걸기
- `db._ttl_heap.peek()[1]` → `'b'`: 힙 맨 위(0번) = **가장 빨리 만료되는 b**. 넣은 순서와 상관없음
- `[k for t, k in db._ttl_heap._items]` → `['b', 'a', 'c']`: 배열 전체는 정렬돼 있지 않음. 맨 위만 가장 작으면 됨
- `db._data.get('b').expire_at is None` → `True`: 덮어써서 Record의 만료 시각은 지워짐
- `db._ttl_heap.size()` → `3`: 힙에는 예전 알림이 **그대로 3개**. 나중에 꺼낼 때 Record와 비교해서 버림 (lazy deletion)

![언제 지워지나](docs/images/expire_timeline.svg)

**그림으로 보기**: 애니메이션 [3. TTL 만료](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html#step-21) · 개념: [힙](docs/concepts.md#5-최소-힙), [TTL](docs/concepts.md#6-ttl-만료-관리)

### 5단계. 에러 처리

**확인하는 평가 질문**

- [항목 1 · 에러 처리: 잘못된 명령/인자/정수 오류/OOM이 표준 형식으로 출력되는가?](docs/evaluation.md#항목-1-결과물이-요구사항대로-동작하는가)

**한 줄씩 치기** (`python3 main.py`를 새로 띄워서)

**① 없는 명령**

```text
mini-redis> HELLO
(error) ERR unknown command 'HELLO'
```

- `HELLO`: `ERR unknown command`

**② 인자 개수가 틀림**

```text
mini-redis> GET
(error) ERR wrong number of arguments for 'GET' command
mini-redis> SET onlykey
(error) ERR wrong number of arguments for 'SET' command
```

- `GET`: GET은 키 1개가 필요한데 0개
- `SET onlykey`: SET은 키와 값 2개가 필요

**③ 정수가 아님**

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

**④ 메모리 초과 (OOM)**

```text
mini-redis> CONFIG SET maxmemory 5
OK
mini-redis> SET key toolong
(error) OOM command not allowed when used_memory > 'maxmemory'
```

- `CONFIG SET maxmemory 5`: OOM을 보려고 한도를 5로
- `SET key toolong`: 키 3 + 값 7 = 10 > 5 → 하나만으로 한도 초과 → 저장 안 함

**⑤ (추가) 큰따옴표가 안 닫힘**

```text
mini-redis> SET a "no end
(error) ERR unbalanced quotes in request
```

- `SET a "no end`: 과제 외 추가 에러

그 밖에 `CONFIG SET timeout 5`처럼 maxmemory가 아닌 설정은 `ERR unsupported CONFIG parameter: ...`, `CONFIG GET maxmemory`와 `INFO stats`는 인자 개수 에러로 처리됩니다 (CONFIG는 SET maxmemory, INFO는 memory만 구현).

### 6단계. 자동으로 다시 확인

1~5단계에서 한 줄씩 친 것을 파일과 테스트로 한 번에 다시 확인합니다.

**① 친 명령을 파일로 한 번에 넣고 비교**

`practice/`에 2~5단계의 명령(`.txt`)과 나와야 할 출력(`.expected`)이 들어 있습니다.

```bash
for f in practice/*.txt; do
  diff <(python3 main.py < "$f") "${f%.txt}.expected" > /dev/null && echo "통과: $f" || echo "다름: $f"
done
```

```text
통과: practice/01_string.txt
통과: practice/02_lru.txt
통과: practice/03_ttl.txt
통과: practice/04_errors.txt
```

- `01_string` = 2단계, `02_lru` = 3단계 ①~⑪, `03_ttl` = 4단계 ①~④ (3초 기다리는 ⑤⑥은 파일로 못 넣음), `04_errors` = 5단계
- `diff <(...)`는 bash, zsh(맥 기본) 문법입니다. 다른 셸에서는 `python3 main.py < practice/02_lru.txt > out.txt` 후 `diff out.txt practice/02_lru.expected`

**② 테스트 27개**

```bash
python3 -m unittest -v
```

마지막에 `Ran 27 tests`와 `OK`가 나오면 통과입니다. 레포 폴더 안에서 **그대로** 칩니다 (`python3 -m unittest -v .`처럼 점을 붙이면 `Empty module name` 에러가 납니다).

| 테스트 묶음 | 확인하는 것 | 직접 친 단계 |
|---|---|---|
| `TestStringCommands` | 6개 명령어 출력 형식, 공백 있는 따옴표 값 | 2단계 |
| `TestHashMap` | 넣기/덮어쓰기/지우기, 충돌한 두 키가 같은 칸에서 따로 찾아지는지, 7번째 키에서 8칸 → 16칸 | 2단계 안에서 보기 |
| `TestDoublyLinkedList` | 앞뒤 넣기/빼기, 가운데 노드 빼기, `move_to_front`, 빈 리스트 | 3단계 안에서 보기 |
| `TestMemoryAndLRU` | 과제 예시(22/30/1), GET이 LRU 순서를 바꾸는지, 여러 개 한꺼번에 제거, OOM, UTF-8 바이트 계산 | 3단계 |
| `TestMinHeap` | 아무 순서로 넣어도 작은 것부터 나오는지 | 4단계 안에서 보기 |
| `TestTTL` | 과제 예시, -1/-2, 0 이하 즉시 삭제, SET 덮어쓰기 후 낡은 TTL이 키를 지우지 않는지, DEL 후 재생성 | 4단계 |
| `TestErrors` | 에러 4종 + 따옴표 안 닫힘, 소문자 명령, 빈 줄 | 1, 5단계 |
| `TestConstraints` | `mini_redis/` 코드에 `dict`, `set`, `collections`가 없는지 코드 구조(AST)로 검사 | - |

TTL 테스트는 **가짜 시계**로 시간을 앞으로 보내서, 실제로 3초를 기다리지 않습니다.

---

## 과제 요구사항 대응

| 과제 요구 | 구현 위치 | 확인 |
|---|---|---|
| 이중 연결 리스트: `prev`, `next`, `data` 노드 + 메서드 6개, 모두 O(1) | [`doubly_linked_list.py`](mini_redis/doubly_linked_list.py) `Node`, `DoublyLinkedList` | `TestDoublyLinkedList`, 따라 치기 [3단계](#3단계-lru-자동-제거--메모리-정보) 안에서 보기 |
| 해시맵: 메서드 6개, 해시 함수 직접 설계 | [`hash_map.py`](mini_redis/hash_map.py) `hash_string`, `HashMap` | `TestHashMap`, 따라 치기 [2단계](#2단계-string-명령어--해시맵) 안에서 보기 |
| 체이닝 (권장: 이중 연결 리스트 재사용) | 각 버킷 칸 = `DoublyLinkedList` | `test_collision_chaining`, [2단계](#2단계-string-명령어--해시맵) (`user:1`, `user:9` → 2번 칸) |
| 로드 팩터 0.75 초과 시 2배 | `HashMap.put` → `_resize` | `test_resize_when_load_factor_over_075`, [2단계](#2단계-string-명령어--해시맵) (8칸 → 16칸) |
| 최소 힙: 메서드 4개 + `_heapify_up/down`, `(expire_at, key)` | [`min_heap.py`](mini_redis/min_heap.py) `MinHeap` | `test_pop_in_order`, [4단계](#4단계-ttl-만료) 안에서 보기 |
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
