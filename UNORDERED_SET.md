<a href="https://github.com/springkim/OpenCSTL/wiki"><img src="https://img.shields.io/badge/OpenCSTL-17181e?style=for-the-badge&logo=c&logoColor=white"></a><a href="../home"><a href="https://github.com/springkim/OpenCSTL/wiki/OpenCSTL-reference"><img src="https://img.shields.io/badge/Containers_library-1c2537?style=for-the-badge"></a><a href="./unordered_set"><img src="https://img.shields.io/badge/UNORDERED_SET-709df7?style=for-the-badge"></a>

# UNORDERED_SET

###### #define cstl_unordered_set(T) new_unordered_set(T)


UNORDERED_SET은 고유한(unique) 키를 **해시 기반**으로 저장하는 연관 컨테이너로, C++ STL의 `std::unordered_set`에 대응됩니다. SET과 달리 요소가 정렬되지 않으며, 대신 **평균 상수 시간 `O(1)`**에 `insert`, `find`, `erase`를 수행합니다.

OpenCSTL의 해시테이블은 다음과 같은 고성능 설계를 사용합니다:

- **Open addressing + quadratic probing** — 충돌 시 삼각수 간격(`d(d+1)/2`)으로 다음 슬롯 탐색
- **16-bit 슬롯 메타데이터** — `[FRAG:4][IN_HOME:1][DISP:11]` 구조
  - `FRAG` (4비트): 해시의 상위 4비트. 실제 키 비교 전에 빠른 필터 역할
  - `IN_HOME` (1비트): 해당 슬롯의 "home 소유자"가 이 위치에 실제로 살고 있는지
  - `DISP` (11비트): 체인에서 다음 엔트리까지의 displacement
- **XXHash + wyhash-style mixer** — 키 크기별로 최적화된 해시 함수 (`hash_mixer`)
- **Load factor 0.875** — `size / capacity > 7/8` 시 rehash
- **2의 거듭제곱 용량** — 최소 8, 확장 시 2배. modulo 대신 `& cap_mask`로 인덱싱

특성 요약:
- 모든 요소는 **유일**하며, 중복 삽입은 무시됩니다.
- **순서가 없습니다.** 순회 순서는 내부 버킷 배치에 의존하며 삽입 순서와 무관합니다.
- 평균 `O(1)`이지만 **rehash 시 분할 상환 비용** 발생.
- `max_capacity`와 `h[i]`로 버킷 단위의 저수준 접근이 가능합니다.

## Functions

### 생성/소멸

|Function|설명|
|-|-|
|new_unordered_set(T)|T 타입의 새로운 해시셋 생성 (기본 해시: `hash_mixer`)|
|destroy|컨테이너 소멸자|

### Element access
|Function|설명|
|-|-|
|h[i]|i번째 **버킷**에 직접 접근 (빈 버킷이면 0)|

### Iterator
|Function|설명|
|-|-|
|begin|가장 앞 버킷의 요소를 가리키는 반복자 반환|
|end|끝(past-the-end) 반복자 반환 (`NULL`)|
|rbegin|가장 뒤 버킷의 요소를 가리키는 반복자 반환|
|rend|역방향 끝 반복자 반환|
|next|다음 비어있지 않은 버킷으로 이동|
|prev|이전 비어있지 않은 버킷으로 이동|

### Capacity

|Function|설명|
|-|-|
|size|저장된 요소 개수를 반환|
|empty|비었는지 확인|
|capacity|현재 버킷 배열의 크기|
|max_capacity|`capacity`와 동일 — 현재 bucket 수|

### Modifiers

|Function|설명|
|-|-|
|clear|모든 요소를 제거 (버킷 배열은 유지)|
|insert|요소를 삽입 (중복 시 무시)|
|erase|지정한 값을 제거|

### 탐색
|Function|설명|
|-|-|
|find|지정한 값의 버킷 주소를 반환 (없으면 `NULL`)|

## Member function details

> [!NOTE]  
> UNORDERED_SET, new_unordered_set


```c
UNORDERED_SET(int) h = new_unordered_set(int);
```

요소 타입이 TYPE인 빈 해시셋을 생성합니다. 초기 용량은 8개 버킷이며, load factor가 0.875를 초과하면 자동으로 두 배로 rehash됩니다.

#### Parameters

|Parameter|설명|
|-|-|
|T|저장할 요소의 타입|

#### Complexity

`O(1)` — 초기 버킷 배열(8개)과 메타데이터 배열 할당

#### Example

```c
UNORDERED_SET(int) h = new_unordered_set(int);
UNORDERED_SET(float) hf = new_unordered_set(float);
```
* * *


> [!NOTE]  
> destroy

```c
void destroy(h);
```

해시셋의 버킷 배열과 메타데이터 배열을 모두 해제하고 포인터를 `NULL`로 설정합니다.

#### Complexity

`O(1)`

#### Example

```c
UNORDERED_SET(int) h = new_unordered_set(int);
for (int i = 0; i < 1000; i++) insert(h, i);
destroy(h);
```
* * *

> [!NOTE]  
> h[i]

```c
<TYPE> h[size_t i];
```

UNORDERED_SET의 내부 **버킷 배열에 직접 접근**합니다. `i`번째 버킷에 저장된 값을 반환하며, 빈 버킷이면 `0`으로 초기화된 값이 반환됩니다.

> [!WARNING]  
> 이것은 VECTOR의 `[]`와 다릅니다. `h[3]`이 "네 번째로 삽입된 요소"가 아니라 "3번 버킷에 현재 살고 있는 요소"를 의미합니다. 반환된 값이 0이라면 실제 0이 들어있는 것인지, 빈 버킷인지 구분할 수 없으므로, 해시셋의 실제 내용을 확인할 때는 대신 `begin`~`end` 순회를 사용하세요.

#### Complexity

`O(1)`

#### Example

```c
UNORDERED_SET(int) h = new_unordered_set(int);
for (int i = 1; i < 100; i++) insert(h, i);

// 디버그 용도: 버킷 상태 시각화
size_t cap = max_capacity(h);
for (size_t i = 0; i < cap; i++) {
    int k = h[i];
    if (k == 0) printf("[---]");
    else        printf("[%3d]", k);
}
```
* * *

> [!NOTE]  
> begin, end

```c
iterator begin(h);
iterator end(h);
```

`begin`은 버킷 배열을 앞에서부터 순회하며 **처음으로 비어있지 않은 버킷**의 주소를 반환합니다. `end`는 past-the-end(`NULL`)를 반환합니다. 해시셋이 비어 있으면 `begin == end == NULL`입니다.

> [!NOTE]  
> SET/MAP의 `begin`은 "가장 작은 키"를 반환하지만, UNORDERED_SET의 `begin`은 "첫 번째 비어있지 않은 버킷"을 반환합니다. **순서에는 의미가 없습니다.**

#### Complexity

최악 `O(capacity)` — 앞쪽 버킷이 모두 비어있으면 끝까지 스캔

#### Example

```c
UNORDERED_SET(int) h = new_unordered_set(int);
for (int i = 0; i < 10; i++) insert(h, i);

for (int* it = begin(h); it != end(h); it = next(it)) {
    printf("[%d]", *it);
}
// 출력 예: [0][4][7][2][5]...  (순서 보장 없음!)
```
* * *

> [!NOTE]  
> rbegin, rend

```c
reverse_iterator rbegin(h);
reverse_iterator rend(h);
```

`rbegin`은 버킷 배열을 뒤에서부터 순회하며 **처음으로 비어있지 않은 버킷**의 주소를 반환합니다.

#### Complexity

최악 `O(capacity)`

#### Example

```c
UNORDERED_SET(int) h = new_unordered_set(int);
for (int i = 1; i < 100; i++) insert(h, i);

for (int* it = rbegin(h); it != rend(h); it = prev(it)) {
    printf("[%3d]", *it);
}
```
* * *

> [!NOTE]  
> next, prev

```c
iterator next(it);
iterator prev(it);
```

현재 위치에서 **다음(이전) 비어있지 않은 버킷**으로 이동합니다. 내부적으로는 슬롯 인덱스를 증가/감소시키면서 `meta[i] != HT_EMPTY`인 버킷을 찾을 때까지 선형 스캔합니다.

> [!WARNING]  
> 반환 값이 `NULL`이면 더 이상 요소가 없다는 의미입니다. 일반적으로는 `end`/`rend`와 비교하여 종료를 판정합니다.

#### Complexity

분할 상환 `O(1)` — 전체 순회 시 `O(capacity)` (비어있는 버킷 포함)

* * *

> [!NOTE]  
> size

```c
size_type size(h);
```

저장된 요소 개수를 반환합니다. 버킷 개수(capacity)가 아닙니다.

#### Complexity

`O(1)`

#### Example

```c
UNORDERED_SET(int) h = new_unordered_set(int);
insert(h, 1);
insert(h, 2);
insert(h, 1); // 중복 → 무시
printf("%zu\n", size(h)); // 2
```
* * *

> [!NOTE]  
> empty

```c
bool empty(h);
```

해시셋이 비어 있는지 확인합니다.

#### Complexity

`O(1)`

* * *

> [!NOTE]  
> capacity, max_capacity

```c
size_type capacity(h);
size_type max_capacity(h);
```

현재 할당된 **버킷 배열의 크기**를 반환합니다. 항상 2의 거듭제곱이며, 최솟값은 8입니다. `size(h) / capacity(h) > 0.875`가 되면 다음 `insert`에서 자동으로 두 배로 rehash됩니다.

> [!NOTE]  
> OpenCSTL에서는 두 함수가 같은 값을 반환합니다. `max_capacity`라는 이름은 "이 해시셋이 rehash 없이 수용할 수 있는 최대 용량" 관점에서 쓰입니다. 다만 실제로는 load factor 제한 때문에 `capacity * 0.875`개만 담을 수 있습니다.

#### Complexity

`O(1)`

#### Example

```c
UNORDERED_SET(int) h = new_unordered_set(int);
printf("%zu\n", capacity(h)); // 8 (초기 용량)

for (int i = 0; i < 100; i++) insert(h, i);
printf("%zu\n", capacity(h)); // 128 또는 256 (2의 거듭제곱)
```
* * *

> [!NOTE]  
> clear

```c
void clear(h);
```

모든 요소를 제거합니다. 메타데이터 배열을 `memset`으로 0 초기화하므로 매우 빠르며, **버킷 배열 자체는 유지**되어 이후에 재사용됩니다.

#### Complexity

`O(capacity)` — 메타데이터 배열 초기화

#### Example

```c
UNORDERED_SET(int) h = new_unordered_set(int);
for (int i = 0; i < 1000; i++) insert(h, i);
clear(h);
printf("%zu\n", size(h));     // 0
printf("%zu\n", capacity(h)); // 그대로 유지됨
```
* * *

> [!NOTE]  
> insert

```c
void insert(h, <TYPE> value);
```

요소를 해시셋에 삽입합니다. 처리 과정은 대략 다음과 같습니다:

1. `hash_mixer`로 키 해시 계산 → home 슬롯 인덱스 = `hash & cap_mask`
2. home 슬롯의 `IN_HOME` 비트 확인. 이미 home 주인이 있으면 체인을 따라가며 중복 검사
3. 중복 없으면 비어있는 슬롯을 quadratic probing으로 탐색하고 체인 연결
4. 삽입 후 `size > capacity * 7/8`이면 rehash

> [!NOTE]  
> **중복 값은 무시됩니다.** 이미 같은 값이 존재하면 아무 변경 없이 반환됩니다.

#### Complexity

평균 `O(1)`, rehash 시 분할 상환 `O(n)`. 최악 `O(n)` (해시 공격).

#### Example

```c
UNORDERED_SET(int) h = new_unordered_set(int);
insert(h, 42);
insert(h, 17);
insert(h, 42); // 중복 → 무시됨
printf("%zu\n", size(h)); // 2
```
* * *

> [!NOTE]  
> erase

```c
void erase(h, <TYPE> value);
```

지정한 값을 해시셋에서 제거합니다. 내부적으로 체인을 따라가며 일치하는 슬롯을 찾고, 제거 후에는 다음 체인 요소를 현재 슬롯으로 **앞당겨** 체인 무결성을 유지합니다.

> [!WARNING]  
> SET/MAP의 `erase`는 반복자를 받지만, UNORDERED_SET의 `erase`는 **값을 직접** 받습니다. 존재하지 않는 값을 전달해도 에러는 발생하지 않고 조용히 무시됩니다.

#### Complexity

평균 `O(1)`, 최악 `O(n)`

#### Example

```c
UNORDERED_SET(int) h = new_unordered_set(int);
for (int i = 0; i < 10; i++) insert(h, i);

erase(h, 5);
erase(h, 99); // 존재하지 않음 - 무시됨
printf("%zu\n", size(h)); // 9
```
* * *

> [!NOTE]  
> find

```c
iterator find(h, <TYPE> value);
```

지정한 값을 가진 버킷의 주소를 반환합니다. 값이 없으면 `NULL`을 반환합니다.

내부 탐색은 다음과 같이 진행됩니다:

1. `hash_mixer(value)` → home 슬롯 계산
2. home 슬롯의 `IN_HOME` 비트가 0이면 즉시 `NULL` 반환 (빠른 실패)
3. 아니라면 체인을 따라가며 각 슬롯의 **FRAG(4비트)** 를 먼저 비교
4. FRAG가 일치할 때만 실제 키 비교 (`__ht_key_eq`)

이 2단계 필터링 덕분에 해시 충돌이 있어도 실제 메모리 비교는 거의 발생하지 않습니다.

#### Complexity

평균 `O(1)`, 최악 `O(n)`

#### Example

```c
UNORDERED_SET(int) h = new_unordered_set(int);
for (int i = 0; i < 100; i++) insert(h, i * i);

int target = 25;
int* pos = find(h, target);
if (pos != NULL) {
    printf("found: %d\n", *pos);
}
```
* * *

## Full Example

`main.c`의 `cstl_hash_test`를 그대로 발췌한 예시입니다. 99개 정수를 삽입한 뒤 버킷 배열을 시각화하고, 역방향 순회로 요소를 나열합니다.

```c
UNORDERED_SET(int) h = new_unordered_set(int);

// 1 ~ 99 삽입
for (int i = 1; i < 100; i++) {
    insert(h, i);
}

// 버킷 배열을 직접 시각화
size_t capacity_max = max_capacity(h);
for (int i = 0; i < (int)capacity_max; i++) {
    int k = h[i];
    if (k == 0) {
        printf("[---]");  // 빈 버킷
    } else {
        printf("[%3d]", k);
    }
}
puts("");

// 역방향 순회 (버킷 인덱스 역순 - 정렬된 순서 아님)
for (int* it = rbegin(h); it != rend(h); it = (int*)prev(it)) {
    printf("[%3d]", *it);
}
puts("");

destroy(h);
```

## 자료구조 요약

OpenCSTL UNORDERED_SET의 구현 특성을 요약하면:

|특성|내용|
|-|-|
|기반 자료구조|Open addressing hash table|
|충돌 해결|Quadratic probing (삼각수 스텝)|
|해시 함수|`hash_mixer` (XXHash + wyhash-style)|
|Load factor|0.875 (7/8)|
|초기 용량|8 buckets|
|확장 정책|2배 rehash (`capacity * 2`)|
|메타데이터|슬롯당 16비트 `[FRAG:4][IN_HOME:1][DISP:11]`|
|빠른 필터|FRAG 4비트 비교로 실제 키 비교 스킵|
|중복 허용|불허 (C++ `std::unordered_set`과 동일)|
|`insert`/`erase`/`find`|평균 `O(1)`, 최악 `O(n)`|
|순회 순서|정의되지 않음 (버킷 배치에 의존)|
|`h[i]` 첨자|버킷 단위 직접 접근|

## SET vs UNORDERED_SET

어느 것을 선택할지 헷갈리실 때 참고하세요.

|특성|SET|UNORDERED_SET|
|-|-|-|
|기반|Red-Black Tree|Hash Table|
|`insert`/`find`/`erase`|`O(log n)` 최악 보장|평균 `O(1)`, 최악 `O(n)`|
|순회 순서|키 오름차순|정의되지 않음|
|범위 쿼리|가능 (`lower_bound` 등)|불가능|
|메모리 오버헤드|노드당 포인터 4개 + 색|슬롯당 16비트 메타 + 빈 버킷|
|캐시 지역성|중간 (arena allocator로 개선)|우수 (연속 배열)|
|해시 함수 품질 의존|없음|결정적|
|적합한 상황|순서가 필요하거나 범위 쿼리|단순 멤버십 체크, 중복 제거|

> [!NOTE]  
> **일반 원칙**: 순서가 필요 없다면 UNORDERED_SET이 거의 항상 빠릅니다. 특히 100만 개 이상의 데이터를 다룰 때 차이가 극명해집니다. 반대로 "정렬된 순서로 순회", "10 이상 20 미만의 키만 처리" 같은 요구사항이 있다면 SET을 선택하세요.

## 관련 컨테이너

|Container|설명|
|-|-|
|[SET](./set)|정렬된 트리 기반 집합 (`O(log n)`)|
|[MAP](./map)|정렬된 트리 기반 키-값 맵|
