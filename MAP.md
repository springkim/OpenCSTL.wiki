<a href="https://github.com/your/opencstl"><img src="https://img.shields.io/badge/OpenCSTL-17181e?style=for-the-badge&logo=c&logoColor=white"></a><a href="../home"><a href="https://github.com/springkim/OpenCSTL/wiki/OpenCSTL-reference"><img src="https://img.shields.io/badge/Containers_library-1c2537?style=for-the-badge"></a><a href="./map"><img src="https://img.shields.io/badge/MAP-709df7?style=for-the-badge"></a>

# MAP

###### #define cstl_map(K) new_map(K, V)


MAP은 고유한 키(key)를 값(value)과 쌍으로 묶어 **키 기준으로 자동 정렬된 순서**로 저장하는 연관 컨테이너로, C++ STL의 `std::map`에 대응됩니다. SET과 동일한 **Red-Black Tree(적흑 트리)** 기반이며, 같은 arena allocator를 공유합니다.

MAP의 노드는 SET과 거의 동일한 구조이지만, 각 노드의 데이터 영역에 **키와 값이 연속적으로 배치**되어 있습니다. 즉 메모리 레이아웃은 `[color][parent][node_type][left][right] → [key][value]` 형태이며, 이 덕분에 `find`로 받은 키 포인터에서 바로 오프셋을 더해 값에 접근할 수 있습니다. 바로 이 구조가 `first(it)`, `second(it, TYPE)` 매크로의 동작 원리입니다.

MAP의 주요 특징:
- 모든 키는 **유일**하며, 동일 키로 두 번째 삽입하면 무시됩니다 (값이 덮어써지지 않음).
- 순회 시 **키 오름차순**으로 방문합니다.
- 키-값 쌍이지만 임의 접근 `m[key]`는 지원하지 않고, `find(tree, key)`로 반복자를 얻어야 합니다.
- 값 접근 시에는 타입을 명시하는 `second(it, TYPE)`을 사용합니다.

복잡도: `insert`, `erase`, `find` 모두 `O(log n)`, 순회는 `O(n)`, `size`는 `O(1)`.

## Functions

### 생성/소멸

|Function|설명|
|-|-|
|new_map(K, V)|키 타입 K, 값 타입 V인 새로운 맵 생성 (기본 비교: `memcmp`)|
|new_map(K, V, cmp)|사용자 정의 비교 함수로 맵 생성|
|destroy|컨테이너 소멸자|

### Element access
|Function|설명|
|-|-|
|first(it)|반복자가 가리키는 노드의 **키** 반환|
|second(it, TYPE)|반복자가 가리키는 노드의 **값**을 TYPE으로 반환|

### Iterator
|Function|설명|
|-|-|
|begin|가장 작은 키를 가리키는 반복자를 반환|
|end|끝(past-the-end) 반복자를 반환|
|rbegin|가장 큰 키를 가리키는 역방향 반복자를 반환|
|rend|역방향 끝 반복자를 반환|
|next|in-order 순회로 다음 반복자 반환|
|prev|in-order 순회로 이전 반복자 반환|

### Capacity

|Function|설명|
|-|-|
|size|요소 개수를 반환|
|empty|비었는지 확인|

### Modifiers

|Function|설명|
|-|-|
|clear|모든 요소를 제거|
|insert|키-값 쌍을 삽입 (중복 키는 무시)|
|erase|반복자가 가리키는 요소를 제거|

### 탐색
|Function|설명|
|-|-|
|find|지정한 키를 가진 요소의 반복자를 반환|

## Member function details

> [!NOTE]  
> MAP, new_map


```c
MAP(int) tree = new_map(int, double);
MAP(int) tree2 = new_map(int, double, my_compare);
```

키 타입과 값 타입을 명시하여 빈 맵을 생성합니다. `MAP(K)` 매크로는 컨테이너 변수의 선언 타입을 지정하는 용도이며, 실제 키-값 크기는 `new_map(K, V)`에서 결정됩니다.

#### Parameters

|Parameter|설명|
|-|-|
|K|키(key) 타입|
|V|값(value) 타입|
|cmp|(선택) 비교 함수 `int (*)(const void *a, const void *b)` — 키끼리 비교|

#### Complexity

`O(1)`

#### Example

```c
// int 키 → double 값
MAP(int) tree = new_map(int, double);

// 문자열 포인터 키 → int 값 (커스텀 비교 필요)
int cmp_str(const void* a, const void* b) {
    return strcmp(*(const char**)a, *(const char**)b);
}
MAP(char*) dict = new_map(char*, int, cmp_str);
```
* * *


> [!NOTE]  
> destroy

```c
void destroy(tree);
```

맵이 소유한 모든 노드를 arena 단위로 한 번에 해제한 뒤, 컨테이너 본체까지 해제하고 포인터를 `NULL`로 설정합니다.

> [!WARNING]  
> 값이 포인터(동적 할당된 메모리)인 경우, `destroy`는 각 값이 가리키는 메모리를 해제하지 **않습니다**. 이런 경우 순회하면서 수동으로 `free`한 뒤 `destroy`를 호출해야 합니다.

#### Complexity

청크 개수에 비례 — 대략 `O(n / 256)`

#### Example

```c
MAP(int) tree = new_map(int, double);
for (int i = 0; i < 1000; i++) {
    insert(tree, i, (double)i * i);
}
destroy(tree);
```
* * *

> [!NOTE]  
> first, second

```c
<KEY_TYPE>   first(it);
<VALUE_TYPE> second(it, VALUE_TYPE);
```

반복자가 가리키는 노드에서 각각 키와 값을 가져옵니다.

- `first(it)` — 내부적으로 `*it`. 반복자가 곧 키 포인터이므로 직접 역참조됩니다.
- `second(it, TYPE)` — 키 바로 뒤에 배치된 값을 `TYPE`으로 읽습니다. 매크로 특성상 **타입을 반드시 명시**해야 합니다.

> [!WARNING]  
> `second`의 타입 인자는 `new_map`에 전달한 값 타입과 정확히 일치해야 합니다. 일치하지 않으면 정의되지 않은 동작이 발생합니다.

#### Complexity

`O(1)`

#### Example

```c
MAP(int) tree = new_map(int, double);
insert(tree, 1, 3.14);
insert(tree, 2, 2.71);

int* it = find(tree, 1);
printf("key=%d, value=%f\n", first(it), second(it, double));
// 출력: key=1, value=3.140000
```
* * *

> [!NOTE]  
> begin, end

```c
iterator begin(tree);
iterator end(tree);
```

`begin`은 키 기준으로 **가장 작은 원소**를 가리키는 반복자를 반환합니다. 루트에서 가장 왼쪽 노드까지 내려가서 얻습니다. `end`는 past-the-end 센티널(nil)을 반환합니다.

#### Complexity

`begin`: `O(log n)`  
`end`: `O(1)`

#### Example

```c
MAP(int) tree = new_map(int, double);
insert(tree, 3, 9.0);
insert(tree, 1, 1.0);
insert(tree, 2, 4.0);

// 키 오름차순으로 자동 정렬되어 순회
for (int* it = begin(tree); it != end(tree); it = next(it)) {
    printf("[%d]{%.1f} ", first(it), second(it, double));
}
// 출력: [1]{1.0} [2]{4.0} [3]{9.0}
```
* * *

> [!NOTE]  
> rbegin, rend

```c
reverse_iterator rbegin(tree);
reverse_iterator rend(tree);
```

`rbegin`은 키 기준으로 **가장 큰 원소**를 가리키는 반복자를 반환합니다.

#### Complexity

`rbegin`: `O(log n)`  
`rend`: `O(1)`

#### Example

```c
MAP(int) tree = new_map(int, double);
for (int i = 1; i <= 5; i++) insert(tree, i, i * 0.5);

for (int* it = rbegin(tree); it != rend(tree); it = prev(it)) {
    printf("[%d]{%.1f} ", first(it), second(it, double));
}
// 출력: [5]{2.5} [4]{2.0} [3]{1.5} [2]{1.0} [1]{0.5}
```
* * *

> [!NOTE]  
> next, prev

```c
iterator next(it);
iterator prev(it);
```

**in-order 순회**를 기준으로 다음(또는 이전) 노드로 이동합니다. SET과 동일한 알고리즘입니다.

> [!WARNING]  
> 트리 노드는 메모리 상에 불연속적으로 배치되어 있으므로 `it + 1` 같은 포인터 산술은 동작하지 않습니다. 반드시 `next`/`prev`를 사용하세요.

#### Complexity

분할 상환 `O(1)` — 전체 순회 시 `O(n)`, 최악 개별 호출 `O(log n)`

* * *

> [!NOTE]  
> size

```c
size_type size(tree);
```

맵이 보유한 키-값 쌍의 개수를 반환합니다.

#### Complexity

`O(1)`

#### Example

```c
MAP(int) tree = new_map(int, double);
insert(tree, 1, 1.0);
insert(tree, 2, 4.0);
insert(tree, 1, 99.0); // 중복 키 → 무시됨 (값도 덮어써지지 않음)
printf("%zu\n", size(tree)); // 2
```
* * *

> [!NOTE]  
> empty

```c
bool empty(tree);
```

맵이 비어 있는지 확인합니다.

#### Complexity

`O(1)`

* * *

> [!NOTE]  
> clear

```c
void clear(tree);
```

모든 키-값 쌍을 제거합니다. arena를 통째로 해제하므로 매우 빠릅니다.

#### Complexity

`O(n / 256)` (청크 개수에 비례)

* * *

> [!NOTE]  
> insert

```c
void insert(tree, <KEY> key, <VALUE> value);
```

키-값 쌍을 삽입합니다. BST 탐색으로 위치를 찾은 뒤 노드를 생성하고, RB-Tree 속성을 유지하기 위한 회전·색 변경을 수행합니다.

> [!NOTE]  
> **중복된 키는 무시됩니다.** 이미 같은 키가 존재하면 **값은 덮어써지지 않고** 그대로 반환됩니다. 이는 C++ `std::map::insert`와 동일한 동작이며, 값을 갱신하려면 `find`로 반복자를 얻은 뒤 직접 수정해야 합니다.

#### Complexity

`O(log n)`

#### Example

```c
MAP(int) tree = new_map(int, double);
insert(tree, 1, 3.14);
insert(tree, 2, 2.71);
insert(tree, 1, 99.9); // 무시됨 → 기존 값 3.14 유지

int* it = find(tree, 1);
printf("%f\n", second(it, double)); // 3.140000
```
* * *

> [!NOTE]  
> erase

```c
void erase(tree, iterator it);
```

`it`가 가리키는 노드를 제거하고 RB-Tree 속성을 복구합니다.

> [!WARNING]  
> `erase`는 **반복자**를 받습니다. 키로 지우고 싶다면 `find`로 반복자를 먼저 얻어야 합니다:
> ```c
> int key = 42;
> int* it = find(tree, key);
> if (it != NULL) erase(tree, it);
> ```

#### Complexity

`O(log n)`

#### Example

```c
MAP(int) tree = new_map(int, double);
for (int i = 0; i < 10; i++) {
    insert(tree, i, (double)i * i);
}

// 짝수 키만 삭제
for (int i = 0; i < 10; i += 2) {
    int* it = find(tree, i);
    if (it != NULL) erase(tree, it);
}
// 남은 것: [1]{1} [3]{9} [5]{25} [7]{49} [9]{81}
```
* * *

> [!NOTE]  
> find

```c
iterator find(tree, <KEY> key);
```

지정한 키를 가진 노드의 반복자를 반환합니다. 반환 타입은 키 포인터(`KEY_TYPE*`)입니다. 키가 없으면 `NULL`을 반환합니다.

#### Complexity

`O(log n)`

#### Example

```c
MAP(int) tree = new_map(int, double);
insert(tree, 42, 3.14);

int* it = find(tree, 42);
if (it != NULL) {
    printf("found: key=%d, value=%f\n",
           first(it), second(it, double));
}

// 값을 갱신하려면 반복자에서 직접 수정
if (it != NULL) {
    double* vp = (double*)(it + 1); // 키 다음이 값
    *vp = 99.9;
}
```
* * *

## Full Example

`main.c`의 `cstl_map_test`를 그대로 발췌한 예시입니다. 10개의 키-값 쌍을 삽입한 뒤 짝수 키만 제거하는 시나리오입니다.

```c
MAP(int) tree = new_map(int, double);

// [0]{0} [1]{1} [2]{4} [3]{9} ... [9]{81}
for (int i = 0; i < 10; i++) {
    double d = (double)i * i;
    insert(tree, i, d);
}

// 짝수 키 삭제
for (int i = 0; i < 10; i += 2) {
    int* it = find(tree, i);
    erase(tree, it);
}

// 키 오름차순 순회 → [1]{1.0} [3]{9.0} [5]{25.0} [7]{49.0} [9]{81.0}
for (int* it = begin(tree); it != end(tree); it = next(it)) {
    printf("[%1d]{%.1f} ", first(it), second(it, double));
}
puts("");

printf("size: %zu\n", size(tree)); // 5
destroy(tree);
```

## 자료구조 요약

OpenCSTL MAP의 구현 특성을 요약하면 다음과 같습니다.

|특성|내용|
|-|-|
|기반 자료구조|Red-Black Tree (적흑 트리)|
|노드 할당|Arena allocator (256 노드/청크)|
|노드 메모리 레이아웃|`[color][parent][type][L][R] → [key][value]`|
|정렬 순서|키 기준, 기본 `memcmp`, custom comparator 가능|
|중복 키 허용|불허 (C++ `std::map`과 동일, 값도 덮어쓰지 않음)|
|`insert`/`erase`/`find`|`O(log n)` (최악 보장)|
|순회 순서|키 오름차순 (in-order)|
|임의 접근 `m[key]`|미지원 (`find` + 반복자 사용)|
|값 접근|`second(it, TYPE)` 매크로 (타입 명시)|

## SET vs MAP

|특성|SET|MAP|
|-|-|-|
|저장 데이터|값 1개|키-값 쌍|
|생성|`new_set(T)`|`new_map(K, V)`|
|삽입|`insert(tree, value)`|`insert(tree, key, value)`|
|접근|`*it`|`first(it)`, `second(it, V)`|
|`find` 기준|값|키|
|기반 자료구조|동일 (RB-Tree + arena)|동일 (RB-Tree + arena)|

> [!NOTE]  
> **언제 MAP을 선택할까?**
> - 키로 값을 조회하는 사전(dictionary) 용도
> - 키가 자동으로 정렬되길 원할 때
> - 키 순서대로 순회하면서 값을 함께 처리할 때
> - 범위 쿼리(예: "10 이상 20 미만 키의 합")가 필요할 때
>
> 반대로 **정렬된 순서가 필요 없고 단순 조회만** 한다면, 평균 `O(1)`인 해시 기반 컨테이너가 더 빠릅니다. (OpenCSTL의 `UNORDERED_SET`은 해시셋이며, 해시맵은 값 슬롯만 추가된 확장 형태입니다.)

## 관련 컨테이너

|Container|설명|
|-|-|
|[SET](./set)|값만 저장하는 트리 기반 연관 컨테이너|
|[UNORDERED_SET](./unordered_set)|해시 기반 집합 (평균 `O(1)`, 순서 없음)|
