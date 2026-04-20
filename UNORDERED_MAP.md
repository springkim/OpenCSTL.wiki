<a href="https://github.com/springkim/OpenCSTL/wiki"><img src="https://img.shields.io/badge/OpenCSTL-17181e?style=for-the-badge&logo=c&logoColor=white"></a><a href="../home"><a href="https://github.com/springkim/OpenCSTL/wiki/OpenCSTL-reference"><img src="https://img.shields.io/badge/Containers_library-1c2537?style=for-the-badge"></a><a href="./unordered_map"><img src="https://img.shields.io/badge/UNORDERED_MAP-709df7?style=for-the-badge"></a>

# UNORDERED_MAP

###### #define cstl_unordered_map(K, V) new_unordered_map(K, V)


UNORDERED_MAP은 고유한 키(key)를 값(value)과 쌍으로 묶어 **해시 기반**으로 저장하는 연관 컨테이너로, C++ STL의 `std::unordered_map`에 대응됩니다. MAP(Red-Black Tree 기반)과 달리 **정렬 순서를 유지하지 않는 대신 평균 `O(1)`** 에 모든 연산을 수행합니다.

내부적으로 UNORDERED_SET과 **동일한 해시테이블 엔진**(open addressing + quadratic probing)을 공유하며, 각 버킷이 `key` 하나만 담는 대신 **`[key][value]`가 연속 배치된 블록**을 담는다는 점만 다릅니다. 따라서 MAP에서 사용하는 `first(it)`, `second(it, TYPE)` 접근자를 그대로 사용할 수 있습니다.

메모리 레이아웃:
```
bucket i: [ KEY (key_size bytes) ][ VALUE (value_size bytes) ]
```
반복자는 키 포인터를 가리키며, `second(it, V)`는 바로 뒤의 값에 접근합니다.

UNORDERED_MAP의 특성:
- 모든 키는 **유일**하며, 동일 키로 두 번째 삽입하면 무시됩니다 (값도 덮어쓰지 않음).
- **순서가 없습니다** — 순회 순서는 버킷 배치에 의존하며 삽입 순서와 무관합니다.
- 평균 `O(1)` 연산, rehash 시 분할 상환 비용 발생.

복잡도: `insert`, `find`, `erase` 평균 `O(1)`, 최악 `O(n)`.

## Functions

### 생성/소멸

|Function|설명|
|-|-|
|new_unordered_map(K, V)|키 타입 K, 값 타입 V인 해시맵 생성|
|new_unordered_map(K, V, hash_fn)|사용자 정의 해시 함수로 생성|
|destroy|컨테이너 소멸자|

### Element access
|Function|설명|
|-|-|
|first(it)|반복자가 가리키는 엔트리의 **키** 반환|
|second(it, TYPE)|반복자가 가리키는 엔트리의 **값**을 TYPE으로 반환|
|h[i]|i번째 **버킷**에 직접 접근 (저수준 디버그용)|

### Iterator
|Function|설명|
|-|-|
|begin|첫 번째 비어있지 않은 버킷을 가리키는 반복자 반환|
|end|끝(past-the-end) 반복자 반환 (`NULL`)|
|rbegin|마지막 비어있지 않은 버킷을 가리키는 반복자 반환|
|rend|역방향 끝 반복자 반환|
|next|다음 비어있지 않은 버킷으로 이동|
|prev|이전 비어있지 않은 버킷으로 이동|

### Capacity

|Function|설명|
|-|-|
|size|저장된 키-값 쌍의 개수를 반환|
|empty|비었는지 확인|
|capacity|현재 버킷 배열의 크기|
|max_capacity|`capacity`와 동일 — 현재 bucket 수|

### Modifiers

|Function|설명|
|-|-|
|clear|모든 엔트리를 제거 (버킷 배열은 유지)|
|insert|키-값 쌍을 삽입 (중복 키는 무시)|
|erase|지정한 키의 엔트리를 제거|

### 탐색
|Function|설명|
|-|-|
|find|지정한 키의 버킷 주소를 반환 (없으면 `NULL`)|

## Member function details

> [!NOTE]  
> UNORDERED_MAP, new_unordered_map


```c
UNORDERED_MAP(int) h = new_unordered_map(int, double);
```

키 타입과 값 타입을 명시하여 빈 해시맵을 생성합니다. `UNORDERED_MAP(K)`는 컨테이너 변수의 선언 타입을 지정하는 용도이며, 실제 크기는 `new_unordered_map(K, V)`에서 결정됩니다.

초기 버킷 수는 8이며, load factor가 0.875를 초과하면 자동으로 두 배로 rehash됩니다.

#### Parameters

|Parameter|설명|
|-|-|
|K|키(key) 타입|
|V|값(value) 타입|
|hash_fn|(선택) 사용자 정의 해시 함수 `size_t (*)(void *key)`|

#### Complexity

`O(1)` — 초기 버킷 배열과 메타데이터 배열 할당

#### Example

```c
// int → double 해시맵
UNORDERED_MAP(int) h = new_unordered_map(int, double);

// 문자열 키 → int 값 (커스텀 해시 필요)
size_t hash_str(void* key) {
    const char* s = *(const char**)key;
    return hash(s, strlen(s)); // opencstl의 XXH64 래퍼
}
UNORDERED_MAP(char*) dict = new_unordered_map(char*, int, hash_str);
```
* * *


> [!NOTE]  
> destroy

```c
void destroy(h);
```

해시맵의 버킷 배열과 메타데이터 배열을 모두 해제하고 포인터를 `NULL`로 설정합니다.

> [!WARNING]  
> 값이 포인터(동적 할당된 메모리)인 경우, `destroy`는 각 값이 가리키는 메모리를 해제하지 **않습니다**. 이런 경우 `begin`~`end` 순회로 각 값을 수동으로 `free`한 뒤 `destroy`를 호출해야 합니다.

#### Complexity

`O(1)`

* * *

> [!NOTE]  
> first, second

```c
<KEY_TYPE>   first(it);
<VALUE_TYPE> second(it, VALUE_TYPE);
```

반복자가 가리키는 엔트리에서 키와 값을 각각 가져옵니다. MAP과 동일한 매크로이며, 버킷의 메모리 레이아웃(`[key][value]`)을 활용합니다.

- `first(it)` — `*it`. 반복자는 키 포인터이므로 직접 역참조
- `second(it, TYPE)` — 키 바로 뒤에 배치된 값을 `TYPE`으로 읽음

> [!WARNING]  
> `second`의 타입 인자는 `new_unordered_map`에 전달한 값 타입과 정확히 일치해야 합니다. 불일치 시 정의되지 않은 동작이 발생합니다.

#### Complexity

`O(1)`

#### Example

```c
UNORDERED_MAP(int) h = new_unordered_map(int, double);
insert(h, 1, 3.14);
insert(h, 2, 2.71);

int* it = find(h, 1);
printf("key=%d, value=%f\n", first(it), second(it, double));
// 출력: key=1, value=3.140000
```
* * *

> [!NOTE]  
> h[i]

```c
<KEY_TYPE> h[size_t i];
```

**버킷 배열에 직접 접근**합니다. `i`번째 버킷의 **키 위치**를 반환하며, UNORDERED_SET과 마찬가지로 저수준 디버그 용도입니다.

> [!WARNING]  
> `h[i]`는 "i번째 삽입된 요소"가 아니라 "i번 버킷에 현재 살고 있는 키"입니다. 실제 저장된 엔트리를 순회할 때는 `begin`~`end`를 사용하세요.

#### Complexity

`O(1)`

* * *

> [!NOTE]  
> begin, end

```c
iterator begin(h);
iterator end(h);
```

`begin`은 버킷 배열을 앞에서부터 스캔해 **처음으로 비어있지 않은 엔트리**의 주소를 반환합니다. `end`는 past-the-end(`NULL`)를 반환합니다.

> [!NOTE]  
> MAP의 `begin`은 "가장 작은 키"를 반환하지만, UNORDERED_MAP의 `begin`은 "첫 번째 비어있지 않은 버킷"을 반환합니다. **순서에 의미를 부여하지 마세요.**

#### Complexity

최악 `O(capacity)` — 앞쪽 버킷이 모두 비어있는 경우

#### Example

```c
UNORDERED_MAP(int) h = new_unordered_map(int, double);
for (int i = 0; i < 5; i++) insert(h, i, (double)i * i);

for (int* it = begin(h); it != end(h); it = next(it)) {
    printf("[%d]{%.1f} ", first(it), second(it, double));
}
// 출력 예: [3]{9.0} [0]{0.0} [4]{16.0} ...  (순서 보장 없음!)
```
* * *

> [!NOTE]  
> rbegin, rend

```c
reverse_iterator rbegin(h);
reverse_iterator rend(h);
```

버킷 배열을 뒤에서부터 스캔해 **처음으로 비어있지 않은 엔트리**의 주소를 반환합니다.

#### Complexity

최악 `O(capacity)`

* * *

> [!NOTE]  
> next, prev

```c
iterator next(it);
iterator prev(it);
```

현재 버킷에서 다음(이전) **비어있지 않은 버킷**으로 이동합니다. 내부적으로 메타데이터 배열을 선형 스캔해 `meta[i] != HT_EMPTY`인 슬롯을 찾습니다.

#### Complexity

분할 상환 `O(1)` — 전체 순회 시 `O(capacity)`

* * *

> [!NOTE]  
> size

```c
size_type size(h);
```

저장된 키-값 쌍의 개수를 반환합니다. 버킷 수(`capacity`)가 아닙니다.

#### Complexity

`O(1)`

#### Example

```c
UNORDERED_MAP(int) h = new_unordered_map(int, double);
insert(h, 1, 1.0);
insert(h, 2, 4.0);
insert(h, 1, 99.0); // 중복 키 → 무시됨
printf("%zu\n", size(h)); // 2
```
* * *

> [!NOTE]  
> empty

```c
bool empty(h);
```

해시맵이 비어 있는지 확인합니다.

#### Complexity

`O(1)`

* * *

> [!NOTE]  
> capacity, max_capacity

```c
size_type capacity(h);
size_type max_capacity(h);
```

현재 할당된 버킷 배열의 크기를 반환합니다. 항상 2의 거듭제곱이며 최솟값은 8입니다. `size / capacity > 0.875`가 되면 다음 `insert`에서 자동으로 두 배로 rehash됩니다.

실제 rehash 없이 수용 가능한 최대 엔트리 수는 `capacity * 7/8`입니다.

#### Complexity

`O(1)`

#### Example

```c
UNORDERED_MAP(int) h = new_unordered_map(int, double);
printf("%zu\n", capacity(h)); // 8

for (int i = 0; i < 100; i++) insert(h, i, (double)i);
printf("%zu\n", capacity(h)); // 128 또는 256 (2의 거듭제곱)
```
* * *

> [!NOTE]  
> clear

```c
void clear(h);
```

모든 엔트리를 제거합니다. 메타데이터 배열을 `memset`으로 0 초기화하므로 매우 빠르며, **버킷 배열 자체는 유지**되어 이후에 재사용됩니다.

#### Complexity

`O(capacity)`

* * *

> [!NOTE]  
> insert

```c
void insert(h, <KEY> key, <VALUE> value);
```

키-값 쌍을 해시맵에 삽입합니다. 처리 단계:

1. `hash_mixer(key)` → `home = hash & cap_mask`
2. home 슬롯에 체인이 있으면 체인을 따라가며 중복 키 검사 (FRAG 4비트 필터 → `memcmp`)
3. 중복이 없으면 quadratic probing으로 빈 슬롯 찾고 체인 연결
4. 삽입 후 `size > capacity * 7/8`이면 자동 rehash

> [!NOTE]  
> **중복 키는 무시되며 값도 덮어쓰지 않습니다.** 값을 갱신하려면 `find`로 반복자를 얻어 직접 수정해야 합니다. 이는 MAP과 동일한 동작입니다.

#### Complexity

평균 `O(1)`, rehash 시 분할 상환 `O(n)`.

#### Example

```c
UNORDERED_MAP(int) h = new_unordered_map(int, double);
insert(h, 1, 3.14);
insert(h, 2, 2.71);
insert(h, 1, 99.9); // 무시됨 → 기존 값 3.14 유지

int* it = find(h, 1);
printf("%f\n", second(it, double)); // 3.140000
```
* * *

> [!NOTE]  
> erase

```c
void erase(h, <KEY> key);
```

지정한 키의 엔트리를 제거합니다. 체인을 따라가며 일치하는 슬롯을 찾고, 제거 후 체인 무결성을 유지하기 위해 다음 체인 요소를 현재 슬롯으로 **앞당깁니다**.

> [!WARNING]  
> MAP의 `erase`는 반복자를 받지만, UNORDERED_MAP의 `erase`는 **키를 직접** 받습니다. 존재하지 않는 키를 전달해도 에러는 발생하지 않고 조용히 무시됩니다.

#### Complexity

평균 `O(1)`, 최악 `O(n)`

#### Example

```c
UNORDERED_MAP(int) h = new_unordered_map(int, double);
for (int i = 0; i < 10; i++) insert(h, i, (double)i);

erase(h, 5);
erase(h, 99); // 존재하지 않는 키 - 무시됨
printf("%zu\n", size(h)); // 9
```
* * *

> [!NOTE]  
> find

```c
iterator find(h, <KEY> key);
```

지정한 키의 버킷 주소를 반환합니다. 키가 없으면 `NULL`을 반환합니다.

내부 탐색 절차 (UNORDERED_SET과 동일):

1. `hash_mixer(key)` → home 슬롯 계산
2. home 슬롯의 `IN_HOME` 비트가 0이면 즉시 `NULL` 반환 (빠른 실패)
3. 체인을 따라가며 각 슬롯의 **FRAG(4비트)** 비교 (빠른 필터)
4. FRAG 일치 시에만 실제 키 비교 수행

#### Complexity

평균 `O(1)`, 최악 `O(n)`

#### Example

```c
UNORDERED_MAP(int) h = new_unordered_map(int, double);
for (int i = 0; i < 100; i++) insert(h, i, (double)i * i);

int* it = find(h, 42);
if (it != NULL) {
    printf("h[%d] = %f\n", first(it), second(it, double));
    // 출력: h[42] = 1764.000000
}

// 값을 갱신하려면 반복자에서 직접 수정
if (it != NULL) {
    double* vp = (double*)((char*)it + sizeof(int));
    *vp = 99.9;
}
```
* * *

## Full Example

```c
UNORDERED_MAP(int) h = new_unordered_map(int, double);

// 10개의 키-값 쌍 삽입
for (int i = 0; i < 10; i++) {
    insert(h, i, (double)i * i);
}

// 짝수 키 제거
for (int i = 0; i < 10; i += 2) {
    erase(h, i);
}

// 순회 (순서는 보장되지 않음)
for (int* it = begin(h); it != end(h); it = next(it)) {
    printf("[%d]{%.1f} ", first(it), second(it, double));
}
puts("");

printf("size: %zu, capacity: %zu\n", size(h), capacity(h));

destroy(h);
```

## 자료구조 요약

|특성|내용|
|-|-|
|기반 자료구조|Open addressing hash table (UNORDERED_SET과 공유)|
|충돌 해결|Quadratic probing (삼각수 스텝)|
|해시 함수|`hash_mixer` (XXHash + wyhash-style)|
|Load factor|0.875 (7/8)|
|초기 용량|8 buckets|
|확장 정책|2배 rehash|
|메타데이터|슬롯당 16비트 `[FRAG:4][IN_HOME:1][DISP:11]`|
|노드 레이아웃|`[key][value]` 연속 배치|
|빠른 필터|FRAG 4비트 비교로 실제 키 비교 스킵|
|중복 키 허용|불허 (값 덮어쓰기 없음)|
|`insert`/`erase`/`find`|평균 `O(1)`, 최악 `O(n)`|
|순회 순서|정의되지 않음|

## MAP vs UNORDERED_MAP

|특성|MAP|UNORDERED_MAP|
|-|-|-|
|기반|Red-Black Tree|Hash Table|
|`insert`/`find`/`erase`|`O(log n)` 최악 보장|평균 `O(1)`, 최악 `O(n)`|
|순회 순서|키 오름차순|정의되지 않음|
|범위 쿼리|가능 (`lower_bound`, `upper_bound`)|불가능|
|메모리 오버헤드|노드당 포인터 4개 + 색|슬롯당 16비트 메타 + 빈 버킷|
|캐시 지역성|중간 (arena allocator)|우수 (연속 배열)|
|해시 함수 품질 의존|없음|결정적|
|생성|`new_map(K, V)`|`new_unordered_map(K, V)`|
|삽입|`insert(tree, key, value)`|`insert(h, key, value)`|
|접근|`first(it)`, `second(it, V)`|동일 (MAP과 같은 매크로)|
|`erase`|반복자|**키**|

> [!NOTE]  
> **일반 원칙**: 대부분의 경우 UNORDERED_MAP이 더 빠릅니다. MAP은 다음과 같은 경우에 선택하세요.
> - 키 순서대로 순회해야 할 때
> - 범위 쿼리 (예: "10 이상 20 미만의 키만 처리")
> - 최악 시간 복잡도를 보장해야 하는 실시간 시스템
> - 키 해시 품질에 의존하고 싶지 않을 때

## 관련 컨테이너

|Container|설명|
|-|-|
|[UNORDERED_SET](./unordered_set)|값만 저장하는 해시 기반 집합|
|[MAP](./map)|정렬된 트리 기반 키-값 맵|
|[SET](./set)|정렬된 트리 기반 집합|
