# 따라 치며 검증하기

직접 치면서 **결과가 맞는지 체크하고, 안쪽 자료구조가 정말 그렇게 바뀌는지 들여다보는** 문서입니다. 평가 시연도 이 순서 그대로 하면 됩니다.

[← README](../README.md) · [개념 정리](concepts.md) · [평가 항목 정리](evaluation.md)

![따라 치기 순서](images/run_flow.svg)

## 이 문서를 쓰는 법

단계마다 같은 네 가지를 합니다.

| 순서 | 하는 일 | 무엇을 확인하나 |
|---|---|---|
| **a. 치기** | 명령을 한 줄씩 치거나, `practice/` 파일로 한 번에 넣기 | 프로그램이 동작한다 |
| **b. 체크** | 나와야 하는 결과에 체크, 또는 `diff`로 기대 결과와 비교 | 결과가 규칙대로다 (평가 항목 1) |
| **c. 안에서 보기** | 파이썬에서 실제 자료구조를 출력 | 안쪽이 개념대로 바뀐다 (평가 항목 2, 3) |
| **d. 증명하는 것** | 연결된 개념과 평가 항목 | 무엇을 설명할 수 있게 됐나 |

**화면이 세 종류입니다.**

| 표시 | 어디 | 여는 법 | 닫는 법 |
|---|---|---|---|
| `$` | 터미널 | 처음부터 열려 있음 | - |
| `mini-redis>` | Mini Redis | `$ python3 main.py` | `exit`, `quit`, `Ctrl+D` |
| `>>>` | 파이썬 (안에서 보기용) | `$ python3` (레포 폴더에서) | `exit()`, `Ctrl+D` |

**practice 파일로 한 번에 넣고 비교하기**

```bash
python3 main.py < practice/02_lru.txt                                  # 결과 보기
diff <(python3 main.py < practice/02_lru.txt) practice/02_lru.expected # 비교 (bash, zsh)
```

`diff`가 **아무것도 출력하지 않으면 통과**입니다. 다르면 어느 줄이 다른지 보여 줍니다. 파일로 넣으면 입력한 명령은 화면에 안 보이고 `mini-redis> 결과` 모양으로만 나옵니다. 명령과 결과를 같이 보려면 직접 치면 됩니다.

| 단계 | 내용 | practice 파일 | 평가 항목 |
|---|---|---|---|
| [0](#0단계-준비) | 레포 받기, 테스트 27개 | - | 1 |
| [1](#1단계-실행과-종료) | 실행과 종료 | - | 1 |
| [2](#2단계-string-명령어--해시맵-안에서-보기) | String 명령어 + 해시맵 안에서 보기 | `01_string` | 1, 2 |
| [3](#3단계-lru-자동-제거--리스트-안에서-보기) | LRU 자동 제거 + 리스트 안에서 보기 | `02_lru` | 1, 3 |
| [4](#4단계-ttl--힙-안에서-보기) | TTL + 힙 안에서 보기 | `03_ttl` + 3초 직접 | 1, 3 |
| [5](#5단계-에러-처리) | 에러 처리 | `04_errors` | 1 |
| [6](#6단계-한-번에-전부-확인) | 한 번에 전부 확인 | 4개 모두 | 1 |

---

## 0단계. 준비

**a. 치기**

```bash
git clone https://github.com/codewhite7777/codyssey_b5-1.git
cd codyssey_b5-1
python3 --version
python3 -m unittest -v
```

**b. 체크**

- [ ] `Python 3.8` 이상 (설치할 라이브러리 없음)
- [ ] 마지막에 `Ran 27 tests` 와 `OK`

| 테스트 묶음 | 확인하는 것 |
|---|---|
| `TestDoublyLinkedList` | 앞뒤 넣기/빼기, 가운데 노드 빼기, `move_to_front`, 빈 리스트 |
| `TestHashMap` | 넣기/덮어쓰기/지우기, **충돌한 두 키가 같은 칸에서 따로 찾아지는지**, **7번째 키에서 8칸 → 16칸** |
| `TestMinHeap` | 아무 순서로 넣어도 작은 것부터 나오는지 |
| `TestStringCommands` | 6개 명령어 출력 형식, 공백 있는 따옴표 값 |
| `TestMemoryAndLRU` | 과제 예시(22/30/1), GET이 LRU 순서를 바꾸는지, 여러 개 제거, OOM, UTF-8 바이트 계산 |
| `TestTTL` | 과제 예시, -1/-2, 0 이하 즉시 삭제, **SET 덮어쓰기 후 낡은 TTL이 키를 지우지 않는지**, DEL 후 재생성 |
| `TestErrors` | 에러 4종 + 따옴표 안 닫힘, 소문자 명령, 빈 줄 |
| `TestConstraints` | `mini_redis/` 코드에 `dict`, `set`, `collections`가 없는지 코드 구조(AST)로 검사 |

TTL 테스트는 **가짜 시계**(`FakeClock`)로 시간을 앞으로 보내서, 실제로 기다리지 않습니다.

---

## 1단계. 실행과 종료

**a. 치기**

```text
$ python3 main.py
mini-redis> set a 1
OK
mini-redis>
mini-redis> exit
```

**b. 체크**

- [ ] `mini-redis>` 프롬프트가 나옴
- [ ] 소문자 `set`도 동작 (명령 이름은 대소문자 구분 안 함)
- [ ] 빈 줄은 아무것도 출력하지 않음
- [ ] `exit`, `quit`, `Ctrl+D` 모두 종료. 닫으면 데이터는 사라짐 (파일 저장은 과제 범위 밖)

**d. 증명하는 것**: REPL(입력 → 실행 → 출력 반복) 요구사항 · 평가 항목 1

---

## 2단계. String 명령어 + 해시맵 안에서 보기

**a. 치기** (`practice/01_string.txt`)

```text
mini-redis> SET user:1 "Alice"
OK
mini-redis> SET msg "hello world"
OK
mini-redis> GET user:1
"Alice"
mini-redis> GET msg
"hello world"
mini-redis> GET nope
(nil)
mini-redis> EXISTS user:1
(integer) 1
mini-redis> EXISTS nope
(integer) 0
mini-redis> DBSIZE
(integer) 2
mini-redis> KEYS
1. "msg"
2. "user:1"
mini-redis> DEL user:1
(integer) 1
mini-redis> DEL user:1
(integer) 0
mini-redis> DBSIZE
(integer) 1
mini-redis> DEL msg
(integer) 1
mini-redis> KEYS
(empty array)
```

**b. 체크** (`diff <(python3 main.py < practice/01_string.txt) practice/01_string.expected`)

- [ ] 있는 키는 `"값"`, 없는 키는 `(nil)`
- [ ] 공백이 있는 값은 큰따옴표로 한 덩어리 (`"hello world"`)
- [ ] 두 번째 `DEL user:1`은 이미 없어서 `(integer) 0`
- [ ] 키가 없으면 `KEYS` → `(empty array)`. 순서는 해시맵 칸 순서 (과제: 순서 상관없음)

**c. 안에서 보기** (`$ python3`)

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

- [ ] `user:1`의 해시값을 칸 개수 8로 나눈 나머지 = **2번 칸**
- [ ] 해시맵의 배열 칸(원소)에는 **안 쓴 칸은 `None`, 쓴 칸은 이중 연결 리스트(`DoublyLinkedList`)**가 들어 있음
- [ ] `user:9`도 2번 칸 (충돌) → 2번 칸의 리스트에 둘 다 있고, 키를 비교해서 `'Ivy'`를 정확히 찾음

```text
>>> m2 = HashMap()
>>> for i in range(1, 7): m2.put('user:%d' % i, 'v')
...
>>> m2.size(), m2.capacity()
(6, 8)
>>> m2.put('user:7', 'v')
>>> m2.size(), m2.capacity()
(7, 16)
>>> m2._index('user:7')
8
```

`for` 줄 다음에는 `...`가 나오면 Enter를 한 번 더 칩니다.

- [ ] 키 6개 / 칸 8개 = 0.75 → 아직 그대로
- [ ] 7번째 키에서 0.875 > 0.75 → **칸 16개로 2배**, `user:7`은 0번에서 8번 칸으로 이사

![해시 테이블 조립도](images/hashtable_anatomy.svg)

**d. 증명하는 것**: 해시 함수 → 칸 번호, 체이닝, 0.75 넘으면 2배 확장 → [개념 1 (해시맵)](concepts.md#1-해시맵) · 평가 항목 1, 2

> 그림으로 보기: [작동 원리 애니메이션](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html)의 "1. 저장", "4. 충돌", "5. 칸 확장" 장

---

## 3단계. LRU 자동 제거 + 리스트 안에서 보기

**a. 치기** (`practice/02_lru.txt`)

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
mini-redis> KEYS
1. "user:2"
2. "user:3"
mini-redis> GET user:2
"Bob"
mini-redis> SET user:4 "Dan"
OK
mini-redis> KEYS
1. "user:2"
2. "user:4"
mini-redis> INFO memory
used_memory:18
maxmemory:30
evicted_keys:2
mini-redis> SET big 12345678901234567890123456789
(error) OOM command not allowed when used_memory > 'maxmemory'
mini-redis> CONFIG SET maxmemory 0
OK
mini-redis> INFO memory
used_memory:18
maxmemory:0
evicted_keys:2
```

**b. 체크** (`diff <(python3 main.py < practice/02_lru.txt) practice/02_lru.expected`)

- [ ] **과제 예시**: 11 + 9 + 13 = 33 > 30 → 가장 오래 안 쓴 `user:1` 제거 → `GET user:1` = `(nil)`, `22 / 30 / 1`
- [ ] **GET이 순서를 바꾸는지**: `GET user:2`로 user:2가 "최근"이 됨 → `SET user:4`(9바이트) 때 31 > 30 → user:2가 아니라 **user:3**이 지워짐 → `18 / 30 / 2`
- [ ] **OOM**: 키 3 + 값 29 = 32 > 30 → 다른 키를 지우지 않고 저장 자체를 거부
- [ ] `maxmemory 0` = 무제한

**c. 안에서 보기** (`$ python3`)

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

- [ ] 리스트는 **왼쪽 = 최근, 오른쪽(맨 뒤) = 가장 오래 안 씀**. 넘치면 맨 뒤부터 빠짐
- [ ] `get`이 성공하면 그 키가 맨 앞으로 옴 (`['user:2', 'user:3']`)
- [ ] 해시맵의 Record가 리스트 속 자기 노드(`lru_node`)를 들고 있음 → 찾지 않고 바로 옮김 = O(1)

![메모리가 차면 무슨 일이?](images/lru_eviction.svg)

**d. 증명하는 것**: 해시맵(찾기) + 이중 연결 리스트(순서) = O(1) LRU, 메모리 초과 시 제거 흐름 → [개념 4 (LRU)](concepts.md#4-lru--해시맵--이중-연결-리스트) · 평가 항목 1, 3

> 그림으로 보기: [작동 원리 애니메이션](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html)의 "2. LRU 제거" 장 (노드를 옮길 때 연결 6개가 바뀌는 확대 그림 포함)

---

## 4단계. TTL + 힙 안에서 보기

**a-1. 치기** (`practice/03_ttl.txt`: 기다릴 필요 없는 규칙들)

```text
mini-redis> SET a 1
OK
mini-redis> TTL a
(integer) -1
mini-redis> TTL nope
(integer) -2
mini-redis> EXPIRE nope 10
(integer) 0
mini-redis> EXPIRE a 100
(integer) 1
mini-redis> TTL a
(integer) 99
mini-redis> SET a 2
OK
mini-redis> TTL a
(integer) -1
mini-redis> EXPIRE a 0
(integer) 1
mini-redis> EXISTS a
(integer) 0
```

**a-2. 직접 치기** (3초를 실제로 기다려야 해서 파일로는 못 넣음, 새로 실행해서)

```text
mini-redis> SET user:2 "Bob"
OK
mini-redis> EXPIRE user:2 3
(integer) 1
mini-redis> TTL user:2
(integer) 2
```

**3초 기다린 뒤**

```text
mini-redis> GET user:2
(nil)
mini-redis> TTL user:2
(integer) -2
```

**b. 체크**

- [ ] 만료 없음 `-1`, 없는 키 `-2`, 없는 키에 `EXPIRE` → `0`
- [ ] `EXPIRE a 100` 직후 `TTL` = `99` (남은 초의 소수점을 버림. 과제 예시의 `EXPIRE 3` → `TTL 2`와 같은 이유)
- [ ] SET으로 덮어쓰면 TTL 초기화 → `-1`
- [ ] `EXPIRE 0` 이하 → 즉시 삭제 후 `1`
- [ ] 3초 뒤 `GET` → `(nil)`, `TTL` → `-2` (없는 키처럼 처리)
- [ ] (참고) `EXPIRE` 직후 `TTL`은 치는 속도에 따라 `2` 또는 `1`

**c. 안에서 보기** (`$ python3`)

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
```

- [ ] 30초, 10초, 20초 순서로 걸어도 **힙 맨 위(0번)는 가장 빨리 만료되는 `b`**
- [ ] 배열 전체는 정렬돼 있지 않음 (`b, a, c`). 맨 위만 가장 작으면 됨

```text
>>> db.set('b', 'new')
>>> db._data.get('b').expire_at is None
True
>>> db._ttl_heap.size()
3
```

- [ ] 덮어쓰면 Record의 만료 시각은 지워졌지만, 힙에는 예전 알림이 **그대로 3개** 남아 있음
- [ ] 이 낡은 알림은 나중에 꺼낼 때 Record와 비교해서 버림 (lazy deletion). 힙 가운데를 찾아 지우는 건 O(n)이라서

![언제 지워지나](images/expire_timeline.svg)

**d. 증명하는 것**: 힙 맨 위 = 가장 빠른 만료 (O(1)로 확인), 명령이 올 때 정리 → [개념 5 (힙)](concepts.md#5-최소-힙), [개념 6 (TTL)](concepts.md#6-ttl-만료-관리) · 평가 항목 1, 3

> 그림으로 보기: [작동 원리 애니메이션](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html)의 "3. TTL 만료" 장

---

## 5단계. 에러 처리

**a. 치기** (`practice/04_errors.txt`)

```text
mini-redis> HELLO
(error) ERR unknown command 'HELLO'
mini-redis> GET
(error) ERR wrong number of arguments for 'GET' command
mini-redis> SET onlykey
(error) ERR wrong number of arguments for 'SET' command
mini-redis> CONFIG SET maxmemory abc
(error) ERR value is not an integer or out of range
mini-redis> CONFIG SET maxmemory -5
(error) ERR value is not an integer or out of range
mini-redis> EXPIRE a soon
(error) ERR value is not an integer or out of range
mini-redis> CONFIG SET maxmemory 5
OK
mini-redis> SET key toolong
(error) OOM command not allowed when used_memory > 'maxmemory'
mini-redis> SET a "no end
(error) ERR unbalanced quotes in request
```

**b. 체크** (`diff <(python3 main.py < practice/04_errors.txt) practice/04_errors.expected`)

| 에러 | 언제 | 체크 |
|---|---|---|
| `ERR unknown command '<cmd>'` | 없는 명령 | [ ] |
| `ERR wrong number of arguments for '<cmd>' command` | 인자 개수가 다름 | [ ] |
| `ERR value is not an integer or out of range` | maxmemory, EXPIRE 초가 정수가 아님 (maxmemory는 음수도) | [ ] |
| `OOM command not allowed when used_memory > 'maxmemory'` | 키+값 하나가 maxmemory보다 큼 | [ ] |
| `ERR unbalanced quotes in request` (추가) | 큰따옴표가 안 닫힘 | [ ] |

그 밖에 `CONFIG SET timeout 5`처럼 maxmemory가 아닌 설정은 `ERR unsupported CONFIG parameter: ...`, `CONFIG GET maxmemory`와 `INFO stats`는 인자 개수 에러로 처리됩니다 (CONFIG는 SET maxmemory, INFO는 memory만 구현).

**d. 증명하는 것**: 에러 출력 표준 형식 · 평가 항목 1

---

## 6단계. 한 번에 전부 확인

```bash
for f in practice/*.txt; do
  diff <(python3 main.py < "$f") "${f%.txt}.expected" > /dev/null && echo "통과: $f" || echo "다름: $f"
done
```

**체크**

- [ ] `통과:` 4줄 (01_string, 02_lru, 03_ttl, 04_errors)
- [ ] `python3 -m unittest` → `OK`

`03_ttl`의 `TTL a` → `99`는 `EXPIRE a 100` 직후 1초 안에 실행된다는 가정입니다. 파일로 넣으면 바로 실행되므로 항상 `99`가 나옵니다.

`diff <(...)`는 bash, zsh(맥 기본) 문법입니다. 다른 셸에서는 `python3 main.py < practice/02_lru.txt > out.txt` 후 `diff out.txt practice/02_lru.expected`로 같은 비교를 할 수 있습니다.
