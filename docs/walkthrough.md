# 따라 치며 검증하기

명령을 **한 줄씩 직접 쳐 보면서**, 줄마다 나와야 할 출력과 그 출력의 뜻(안에서 일어난 일)을 확인하는 문서입니다. 0단계부터 끝까지 순서대로 치면 평가표 항목 1~3을 모두 확인할 수 있고, 평가 시연도 이 순서 그대로 하면 됩니다.

[← README](../README.md) · [개념 정리](concepts.md) · [평가 항목 정리](evaluation.md) · [작동 원리 애니메이션](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html)

![따라 치기 순서](images/run_flow.svg)

## 이 문서를 쓰는 법

단계마다 같은 순서입니다.

| 순서 | 하는 일 |
|---|---|
| **이 단계에서 확인하는 평가 질문** | 평가표의 어느 질문에 답하는 단계인지 |
| **한 줄씩 치기** | 표의 `칠 명령`을 위에서부터 한 줄씩 치고, `나와야 할 출력`과 같은지 봅니다. `뜻`은 그 줄에서 안에서 일어난 일입니다 |
| **안에서 보기** | 파이썬에서 실제 자료구조를 출력해서, `뜻`에 적은 일이 정말 일어났는지 확인합니다 |
| **그림으로 보기** | 같은 장면의 애니메이션 |

**화면이 세 종류입니다.**

| 표시 | 어디 | 여는 법 | 닫는 법 |
|---|---|---|---|
| `$` | 터미널 | 처음부터 열려 있음 | - |
| `mini-redis>` | Mini Redis | `$ python3 main.py` | `exit`, `quit`, `Ctrl+D` |
| `>>>` | 파이썬 (안에서 보기용) | `$ python3` (레포 폴더에서) | `exit()`, `Ctrl+D` |

표의 출력은 모두 실제로 실행한 결과입니다. 단계마다 **새로 실행한 상태**(`python3 main.py`를 새로 띄운 상태)에서 시작합니다.

| 단계 | 내용 | 확인하는 평가 항목 |
|---|---|---|
| [0](#0단계-준비) | 레포 받기 | - |
| [1](#1단계-실행과-종료) | 실행과 종료 | 1 |
| [2](#2단계-string-명령어--해시맵) | String 명령어 6개 + 해시맵 안에서 보기 | 1, 2 |
| [3](#3단계-lru-자동-제거--메모리-정보) | LRU 자동 제거, INFO memory, OOM + 리스트 안에서 보기 | 1, 2, 3 |
| [4](#4단계-ttl-만료) | EXPIRE / TTL + 힙 안에서 보기 | 1, 3 |
| [5](#5단계-에러-처리) | 에러 처리 | 1 |
| [6](#6단계-자동으로-다시-확인) | 지금까지 친 것을 파일과 테스트로 한 번에 다시 확인 | 1 |

---

## 0단계. 준비

```bash
git clone https://github.com/codewhite7777/codyssey_B5-1.git
cd codyssey_B5-1
python3 --version
```

- `Python 3.8` 이상이면 됩니다. 설치할 라이브러리는 없습니다
- 이후 모든 명령은 이 폴더(`codyssey_B5-1`) 안에서 칩니다

---

## 1단계. 실행과 종료

**이 단계에서 확인하는 평가 질문**: 평가표 항목 1 전체의 바탕 (`mini-redis>`에서 입력 → 실행 → 출력)

**한 줄씩 치기**

| # | 칠 명령 | 나와야 할 출력 | 뜻 |
|---|---|---|---|
| 1 | `python3 main.py` (터미널 `$`에서) | `mini-redis>` | 입력을 기다리는 상태. 한 줄 읽기 → 실행 → 출력을 반복합니다 (REPL) |
| 2 | `set a 1` | `OK` | 명령 이름은 대소문자를 가리지 않습니다 (`SET`과 같음) |
| 3 | (아무것도 안 치고 Enter) | (출력 없음) | 빈 줄은 무시하고 다시 `mini-redis>` |
| 4 | `exit` | (프로그램 종료) | `quit`, `Ctrl+D`도 종료. 데이터는 메모리에만 있어서 끄면 사라집니다 (파일 저장은 과제 범위 밖) |

---

## 2단계. String 명령어 + 해시맵

**이 단계에서 확인하는 평가 질문**

- [항목 1 · String 타입 기본 동작: SET, GET, DEL, EXISTS, DBSIZE, KEYS가 모두 정상 동작하는가?](evaluation.md#항목-1-결과물이-요구사항대로-동작하는가)
- [항목 2 · 해시 함수가 어떤 입력을 받아 어떤 과정으로 인덱스를 만드는가?](evaluation.md#q-직접-설계한-해시-함수는-어떤-입력을-받아-어떤-과정으로-인덱스를-만드나)
- [항목 2 · 충돌 해결을 체이닝으로 어떻게 구현했는가? (버킷 내부 구조)](evaluation.md#q-충돌-해결을-체이닝으로-어떻게-구현했나-버킷-내부-구조-선택-포함)
- [항목 2 · 로드 팩터 0.75 초과 시 버킷 2배 확장 절차는?](evaluation.md#q-로드-팩터-075-초과-시-버킷-2배-확장-절차는)

**한 줄씩 치기** (`python3 main.py`)

| # | 칠 명령 | 나와야 할 출력 | 뜻 (안에서 일어난 일) |
|---|---|---|---|
| 1 | `SET user:1 "Alice"` | `OK` | 해시 함수로 칸 번호(2번)를 구해 저장. 큰따옴표는 값의 경계 표시라 저장되지 않음 (값 = `Alice`) |
| 2 | `SET msg "hello world"` | `OK` | 공백이 있는 값은 큰따옴표로 묶어서 한 덩어리로 |
| 3 | `GET user:1` | `"Alice"` | 있는 키 → 값을 큰따옴표로 감싸서 출력 |
| 4 | `GET msg` | `"hello world"` | 공백까지 그대로 돌려줌 |
| 5 | `GET nope` | `(nil)` | 없는 키 → `(nil)` |
| 6 | `EXISTS user:1` | `(integer) 1` | 있으면 `1` |
| 7 | `EXISTS nope` | `(integer) 0` | 없으면 `0` |
| 8 | `DBSIZE` | `(integer) 2` | 지금 키 개수 (user:1, msg) |
| 9 | `KEYS` | `1. "msg"`<br>`2. "user:1"` | 모든 키. 순서는 해시맵 칸 번호 순서 (과제: 순서 상관없음) |
| 10 | `DEL user:1` | `(integer) 1` | 지웠으면 `1` |
| 11 | `DEL user:1` | `(integer) 0` | 이미 없으면 `0` |
| 12 | `DBSIZE` | `(integer) 1` | msg 하나 남음 |
| 13 | `DEL msg` | `(integer) 1` | 마지막 키 삭제 |
| 14 | `KEYS` | `(empty array)` | 키가 하나도 없으면 `(empty array)` |

**안에서 보기 ① 해시 함수와 충돌** (`$ python3`)

| # | 칠 코드 (`>>>` 뒤) | 나오는 값 | 뜻 |
|---|---|---|---|
| 1 | `from mini_redis.hash_map import HashMap, hash_string` | (출력 없음) | 직접 만든 해시맵과 해시 함수 불러오기 |
| 2 | `hash_string('user:1')` | `3458935874` | 키 글자(UTF-8 바이트)를 섞어 만든 **해시값** |
| 3 | `hash_string('user:1') % 8` | `2` | 해시값을 칸 개수 8로 나눈 나머지 = **칸 번호 2** |
| 4 | `m = HashMap()` | (출력 없음) | 빈 해시맵 (칸 8개) |
| 5 | `m.put('user:1', 'Alice'); m.put('user:9', 'Ivy')` | (출력 없음) | 두 키 넣기 |
| 6 | `m._index('user:1'), m._index('user:9')` | `(2, 2)` | 둘 다 2번 칸 = **충돌** |
| 7 | `m._buckets[0] is None` | `True` | 안 쓴 칸에는 아무것도 없음 (`None`) |
| 8 | `type(m._buckets[2]).__name__` | `'DoublyLinkedList'` | 쓴 칸에는 **이중 연결 리스트**가 들어 있음 |
| 9 | `[e.key for e in m._buckets[2]]` | `['user:1', 'user:9']` | 2번 칸 리스트에 두 키가 이어져 있음 (**체이닝**) |
| 10 | `m.get('user:9')` | `'Ivy'` | 2번 칸으로 바로 가서 키 글자를 비교해 정확히 찾음 |

**안에서 보기 ② 0.75를 넘으면 칸 2배** (같은 파이썬에서 이어서)

| # | 칠 코드 (`>>>` 뒤) | 나오는 값 | 뜻 |
|---|---|---|---|
| 1 | `m2 = HashMap()` | (출력 없음) | 새 해시맵 (칸 8개) |
| 2 | `for i in range(1, 7): m2.put('user:%d' % i, 'v')` | (출력 없음) | 키 6개 넣기. `...`가 나오면 Enter를 한 번 더 |
| 3 | `m2.size(), m2.capacity()` | `(6, 8)` | 6 ÷ 8 = 0.75 → 0.75를 **넘지 않아서** 그대로 8칸 |
| 4 | `m2._index('user:7')` | `0` | user:7을 넣기 전, 8칸 기준으로는 0번 칸 |
| 5 | `m2.put('user:7', 'v')` | (출력 없음) | 7번째 키 |
| 6 | `m2.size(), m2.capacity()` | `(7, 16)` | 7 ÷ 8 = 0.875 > 0.75 → **16칸으로 2배** |
| 7 | `m2._index('user:7')` | `8` | 칸 수가 바뀌어서 다시 계산 → 8번 칸으로 이사 |

![해시 테이블 조립도](images/hashtable_anatomy.svg)

**그림으로 보기**: 애니메이션 [1. 저장](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html#step-3) · [4. 충돌](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html#step-29) · [5. 칸 확장](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html#step-36) · 개념: [해시맵](concepts.md#1-해시맵)

---

## 3단계. LRU 자동 제거 + 메모리 정보

**이 단계에서 확인하는 평가 질문**

- [항목 1 · LRU 자동 제거: maxmemory 설정 후 제한 초과 시 가장 오래된 키가 자동 제거되는가?](evaluation.md#항목-1-결과물이-요구사항대로-동작하는가)
- [항목 1 · 메모리 정보: INFO memory의 used_memory / maxmemory / evicted_keys가 규칙에 맞게 출력되는가?](evaluation.md#항목-1-결과물이-요구사항대로-동작하는가)
- [항목 2 · 이중 연결 리스트의 노드 구조와 핵심 메서드가 O(1)인 이유](evaluation.md#q-이중-연결-리스트의-노드-구조와-핵심-메서드가-o1인-이유는)
- [항목 3 · LRU에서 해시맵과 이중 연결 리스트의 역할, 왜 둘 다 필요한가?](evaluation.md#q-lru에서-해시맵과-이중-연결-리스트의-역할-왜-둘-다-필요한가)
- [항목 3 · O(1) LRU 달성 원리 (조회 + 갱신)](evaluation.md#q-o1-lru-달성-원리를-조회해시--갱신리스트-이동-관점에서)
- [항목 3 · 메모리 초과 시 eviction 흐름 (used_memory 산정/갱신, LRU 제거, evicted_keys 증가)](evaluation.md#q-메모리-초과-시-eviction-흐름을-단계별로-used_memory-산정갱신-lru-제거-evicted_keys-증가)
- [항목 3 · GET 전체 흐름 중 LRU 갱신 조건](evaluation.md#q-get-명령어-전체-흐름을-순서대로-ttl-확인--삭제-여부--값-반환--lru-갱신-조건)

**한 줄씩 치기** (`python3 main.py`를 새로 띄워서)

| # | 칠 명령 | 나와야 할 출력 | 뜻 (안에서 일어난 일) |
|---|---|---|---|
| 1 | `CONFIG SET maxmemory 30` | `OK` | 한도 = **30바이트**. 해시맵 칸 수(8칸)와는 상관없는 숫자 |
| 2 | `INFO memory` | `used_memory:0`<br>`maxmemory:30`<br>`evicted_keys:0` | 출발점 **0 / 30 / 0**. `used_memory` = 저장된 키 바이트 + 값 바이트의 합, `maxmemory` = 한도, `evicted_keys` = LRU가 자동으로 지운 키 수 (DEL, 만료는 안 셈) |
| 3 | `SET user:1 "Alice"` | `OK` | 키 6 + 값 5 = **11** → used 11. LRU: `user:1` |
| 4 | `SET user:2 "Bob"` | `OK` | 6 + 3 = 9 → used **20**. 새 키는 맨 앞 → LRU: `user:2, user:1` (왼쪽 = 최근) |
| 5 | `SET user:3 "Charlie"` | `OK` | 6 + 7 = 13 → used **33 > 30** → LRU 맨 뒤 `user:1`(11) 삭제 → **22**, evicted **1**. LRU: `user:3, user:2` |
| 6 | `GET user:1` | `(nil)` | 이미 지워져서 `(nil)`. 값을 돌려주지 않았으니 LRU 순서는 그대로 |
| 7 | `INFO memory` | `used_memory:22`<br>`maxmemory:30`<br>`evicted_keys:1` | 남은 user:2(9) + user:3(13) = **22**, 한도 30, 지운 수 1 |
| 8 | `KEYS` | `1. "user:2"`<br>`2. "user:3"` | 남은 키 두 개 |
| 9 | `GET user:2` | `"Bob"` | 값을 돌려주면서 user:2를 LRU **맨 앞**으로 → `user:2, user:3`. 이제 맨 뒤는 **user:3** |
| 10 | `SET user:4 "Dan"` | `OK` | 6 + 3 = 9 → 22 + 9 = **31 > 30** → 맨 뒤 **user:3**(13) 삭제 → **18**, evicted **2**. 먼저 넣은 user:2가 아니라 **가장 오래 안 쓴** user:3이 지워짐 |
| 11 | `KEYS` | `1. "user:2"`<br>`2. "user:4"` | user:2가 살아남음 |
| 12 | `INFO memory` | `used_memory:18`<br>`maxmemory:30`<br>`evicted_keys:2` | user:2(9) + user:4(9) = **18**, 지운 수 2 |
| 13 | `SET big 12345678901234567890123456789` | `(error) OOM command not allowed when used_memory > 'maxmemory'` | 키 3 + 값 29 = **32 > 30**. 하나만으로 한도를 넘으면 다른 키를 지우지 않고 **저장 자체를 거부** |
| 14 | `CONFIG SET maxmemory 0` | `OK` | 0 = 무제한 |
| 15 | `INFO memory` | `used_memory:18`<br>`maxmemory:0`<br>`evicted_keys:2` | 한도만 0으로 바뀜. used와 지운 수는 그대로 (지운 수는 계속 누적) |

여기서 "가장 오래된 키"는 **가장 먼저 넣은 키가 아니라 가장 오래 안 쓴 키**입니다. 9번(`GET user:2`) 때문에 10번에서 user:2 대신 user:3이 지워진 것이 그 증거입니다.

**안에서 보기** (`$ python3`)

| # | 칠 코드 (`>>>` 뒤) | 나오는 값 | 뜻 |
|---|---|---|---|
| 1 | `from mini_redis.store import MiniRedis` | (출력 없음) | 저장소 불러오기 |
| 2 | `db = MiniRedis(); db.set_maxmemory(30)` | (출력 없음) | 새 저장소, 한도 30 |
| 3 | `db.set('user:1', 'Alice'); db.set('user:2', 'Bob')` | (출력 없음) | 두 키 저장 |
| 4 | `list(db._lru), db.used_memory` | `(['user:2', 'user:1'], 20)` | LRU 리스트(왼쪽 = 최근)와 used_memory |
| 5 | `db.set('user:3', 'Charlie')` | (출력 없음) | 33 > 30 → 안에서 user:1 제거 |
| 6 | `list(db._lru), db.used_memory, db.evicted_keys` | `(['user:3', 'user:2'], 22, 1)` | 맨 뒤였던 user:1이 빠짐, 22, 1 |
| 7 | `db.get('user:2')` | `'Bob'` | GET 성공 |
| 8 | `list(db._lru)` | `['user:2', 'user:3']` | user:2가 **맨 앞**으로 옮겨짐 |
| 9 | `db.set('user:4', 'Dan')` | (출력 없음) | 31 > 30 → 이번 맨 뒤는 user:3 |
| 10 | `list(db._lru), db.used_memory, db.evicted_keys` | `(['user:4', 'user:2'], 18, 2)` | user:3이 빠지고 18, 2 |
| 11 | `db._data.get('user:2').lru_node.data` | `'user:2'` | 해시맵의 Record가 **LRU 리스트 속 자기 노드**를 들고 있음 → 리스트를 훑지 않고 바로 옮김 (O(1)) |

![메모리가 차면 무슨 일이?](images/lru_eviction.svg)

**그림으로 보기**: 애니메이션 [2. LRU 제거](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html#step-6) (노드를 옮길 때 연결 6개가 바뀌는 [확대 그림](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html#step-15) 포함) · 개념: [LRU](concepts.md#4-lru--해시맵--이중-연결-리스트)

---

## 4단계. TTL 만료

**이 단계에서 확인하는 평가 질문**

- [항목 1 · TTL 관리: EXPIRE/TTL 규칙이 동작하며 만료된 키가 적절히 제거되는가?](evaluation.md#항목-1-결과물이-요구사항대로-동작하는가)
- [항목 3 · TTL 관리에 힙을 사용한 이유](evaluation.md#q-ttl-관리에-힙을-사용한-이유는)
- [항목 3 · GET 전체 흐름 (TTL 확인 → 삭제 여부 → 값 반환)](evaluation.md#q-get-명령어-전체-흐름을-순서대로-ttl-확인--삭제-여부--값-반환--lru-갱신-조건)

**한 줄씩 치기 ① 기다릴 필요 없는 규칙** (`python3 main.py`를 새로 띄워서)

| # | 칠 명령 | 나와야 할 출력 | 뜻 (안에서 일어난 일) |
|---|---|---|---|
| 1 | `SET a 1` | `OK` | 키 a 저장 |
| 2 | `TTL a` | `(integer) -1` | `-1` = 키는 있는데 만료 시간이 없음 |
| 3 | `TTL nope` | `(integer) -2` | `-2` = 키가 없음 |
| 4 | `EXPIRE nope 10` | `(integer) 0` | 없는 키에는 걸 수 없어서 `0` |
| 5 | `EXPIRE a 100` | `(integer) 1` | 만료 시각 = 지금 + 100초를 Record에 적고, 힙에 (만료 시각, a) 알림을 넣음 → `1` |
| 6 | `TTL a` | `(integer) 99` | 남은 99.99…초에서 소수점을 버림 → `99` |
| 7 | `SET a 2` | `OK` | 덮어쓰면 TTL 초기화 (힙에 있던 알림은 낡은 것으로 남음) |
| 8 | `TTL a` | `(integer) -1` | 다시 `-1` |
| 9 | `EXPIRE a 0` | `(integer) 1` | 0 이하면 **즉시 삭제** 후 `1` |
| 10 | `EXISTS a` | `(integer) 0` | 지워져서 `0` |

**한 줄씩 치기 ② 실제로 3초 기다리기** (`python3 main.py`를 새로 띄워서)

| # | 칠 명령 | 나와야 할 출력 | 뜻 (안에서 일어난 일) |
|---|---|---|---|
| 1 | `SET user:2 "Bob"` | `OK` | 저장 |
| 2 | `EXPIRE user:2 3` | `(integer) 1` | 3초 뒤 만료 |
| 3 | `TTL user:2` | `(integer) 2` | 2.9…초 → 소수점 버림 → `2` (치는 속도에 따라 `1`). 과제 예시와 같은 이유 |
| | **3초 기다리기** | | |
| 4 | `GET user:2` | `(nil)` | 명령이 오면 **먼저 힙 맨 위부터 만료된 키를 지움** → user:2 삭제 → `(nil)` |
| 5 | `TTL user:2` | `(integer) -2` | 처음부터 없던 키처럼 `-2` |

만료 시각이 지나도 **명령이 오기 전까지는 아무 일도 일어나지 않습니다**. 크론처럼 주기적으로 지우는 것이 아니라, 다음 명령이 올 때 먼저 정리합니다.

**안에서 보기** (`$ python3`)

| # | 칠 코드 (`>>>` 뒤) | 나오는 값 | 뜻 |
|---|---|---|---|
| 1 | `from mini_redis.store import MiniRedis` | (출력 없음) | 저장소 불러오기 |
| 2 | `db = MiniRedis()` | (출력 없음) | 새 저장소 |
| 3 | `db.set('a', '1'); db.set('b', '2'); db.set('c', '3')` | (출력 없음) | 키 3개 |
| 4 | `db.expire('a', 30); db.expire('b', 10); db.expire('c', 20)` | `1`<br>`1`<br>`1` | 30초, 10초, 20초 순서로 만료 걸기 |
| 5 | `db._ttl_heap.peek()[1]` | `'b'` | 힙 맨 위(0번) = **가장 빨리 만료되는 b**. 넣은 순서와 상관없음 |
| 6 | `[k for t, k in db._ttl_heap._items]` | `['b', 'a', 'c']` | 배열 전체는 정렬돼 있지 않음. 맨 위만 가장 작으면 됨 |
| 7 | `db.set('b', 'new')` | (출력 없음) | b를 덮어쓰기 |
| 8 | `db._data.get('b').expire_at is None` | `True` | Record의 만료 시각은 지워짐 (TTL 초기화) |
| 9 | `db._ttl_heap.size()` | `3` | 힙에는 예전 알림이 **그대로 3개**. 나중에 꺼낼 때 Record와 비교해서 버림 (lazy deletion) |

![언제 지워지나](images/expire_timeline.svg)

**그림으로 보기**: 애니메이션 [3. TTL 만료](https://codewhite7777.github.io/codyssey_B5-1/docs/animation.html#step-21) · 개념: [힙](concepts.md#5-최소-힙), [TTL](concepts.md#6-ttl-만료-관리)

---

## 5단계. 에러 처리

**이 단계에서 확인하는 평가 질문**

- [항목 1 · 에러 처리: 잘못된 명령/인자/정수 오류/OOM이 표준 형식으로 출력되는가?](evaluation.md#항목-1-결과물이-요구사항대로-동작하는가)

**한 줄씩 치기** (`python3 main.py`를 새로 띄워서)

| # | 칠 명령 | 나와야 할 출력 | 뜻 (안에서 일어난 일) |
|---|---|---|---|
| 1 | `HELLO` | `(error) ERR unknown command 'HELLO'` | 없는 명령 |
| 2 | `GET` | `(error) ERR wrong number of arguments for 'GET' command` | GET은 키 1개가 필요한데 0개 → 인자 개수 에러 |
| 3 | `SET onlykey` | `(error) ERR wrong number of arguments for 'SET' command` | SET은 키와 값 2개가 필요 |
| 4 | `CONFIG SET maxmemory abc` | `(error) ERR value is not an integer or out of range` | 한도는 정수여야 함 |
| 5 | `CONFIG SET maxmemory -5` | `(error) ERR value is not an integer or out of range` | 음수는 범위 밖 → 같은 에러 |
| 6 | `EXPIRE a soon` | `(error) ERR value is not an integer or out of range` | 초는 정수여야 함 |
| 7 | `CONFIG SET maxmemory 5` | `OK` | 다음 줄의 OOM을 보려고 한도를 5로 |
| 8 | `SET key toolong` | `(error) OOM command not allowed when used_memory > 'maxmemory'` | 키 3 + 값 7 = 10 > 5 → 하나만으로 한도 초과 → OOM, 저장 안 함 |
| 9 | `SET a "no end` | `(error) ERR unbalanced quotes in request` | 큰따옴표가 안 닫힘 (과제 외 추가 에러) |

| 에러 종류 | 위 표의 번호 |
|---|---|
| 없는 명령 `ERR unknown command` | 1 |
| 인자 개수 `ERR wrong number of arguments` | 2, 3 |
| 정수 오류 `ERR value is not an integer or out of range` | 4, 5, 6 |
| 메모리 `OOM command not allowed` | 8 |
| (추가) 따옴표 `ERR unbalanced quotes` | 9 |

그 밖에 `CONFIG SET timeout 5`처럼 maxmemory가 아닌 설정은 `ERR unsupported CONFIG parameter: ...`, `CONFIG GET maxmemory`와 `INFO stats`는 인자 개수 에러로 처리됩니다 (CONFIG는 SET maxmemory, INFO는 memory만 구현).

---

## 6단계. 자동으로 다시 확인

1~5단계에서 한 줄씩 친 것을 파일과 테스트로 한 번에 다시 확인합니다.

**① 친 명령을 파일로 한 번에 넣고 비교**

`practice/`에 2~5단계의 명령(`.txt`)과 나와야 할 출력(`.expected`)이 들어 있습니다.

```bash
for f in practice/*.txt; do
  diff <(python3 main.py < "$f") "${f%.txt}.expected" > /dev/null && echo "통과: $f" || echo "다름: $f"
done
```

| 파일 | 단계 | 나와야 할 결과 |
|---|---|---|
| `01_string` | 2단계 표 | `통과` |
| `02_lru` | 3단계 표 | `통과` |
| `03_ttl` | 4단계 표 ① (3초 기다리는 ②는 파일로 못 넣음) | `통과` |
| `04_errors` | 5단계 표 | `통과` |

`diff <(...)`는 bash, zsh(맥 기본) 문법입니다. 다른 셸에서는 `python3 main.py < practice/02_lru.txt > out.txt` 후 `diff out.txt practice/02_lru.expected`로 같은 비교를 할 수 있습니다. 파일로 넣으면 바로 실행되므로 `03_ttl`의 `TTL a`는 항상 `99`입니다.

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
