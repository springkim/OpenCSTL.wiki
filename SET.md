<a href="https://github.com/your/opencstl"><img src="https://img.shields.io/badge/OpenCSTL-17181e?style=for-the-badge&logo=c&logoColor=white"></a><a href="../home"><img src="https://img.shields.io/badge/Containers_library-1c2537?style=for-the-badge"></a><a href="./set"><img src="https://img.shields.io/badge/SET-709df7?style=for-the-badge"></a>

# SET

###### #define cstl_set(T) new_set(T)


SET은 고유한(unique) 키를 **자동으로 정렬된 순서**로 저장하는 연관(associative) 컨테이너로, C++ STL의 `std::set`에 대응됩니다. OpenCSTL의 SET은 **Red-Black Tree(적흑 트리)**로 구현되어 있어, 삽입·삭제·탐색이 모두 로그 시간 `O(log n)`에 수행되며 최악의 경우에도 성능이 유지됩니다.

내부적으로는 **arena allocator**를 사용해 노드를 청크 단위로 풀링하므로, 개별 `malloc` 호출 오버헤드가 없고 메모리 지역성도 일반적인 트리 구현보다 우수합니다. 또한 사용자 정의 비교 함수(comparator)를 전달해 정렬 기준을 자유롭게 바꿀 수 있습니다.

SET의 특징을 정리하면:
- 모든 요소는 **유일**하며, 중복 삽입은 무시됩니다.
- 순회(iteration) 시 **오름차순**으로 정렬된 순서로 방문합니다 (기본 comparator 기준).
- 임의 접근 `v[i]`는 지원하지 않습니다.
- 반복자는 `insert`/`erase`에도 대부분 무효화되지 않습니다(삭제 대상 제외).

복잡도: `insert`, `erase`, `find`는 모두 `O(log n)`, 순회는 `O(n)`, `size`는 `O(1)`입니다.

## Functions

### 생성/소멸

|Function|설명|
|-|-|
|new_set(T)|T 타입의 새로운 집합 생성 (기본 비교: `memcmp`)|
|new_set(T, cmp)|사용자 정의 비교 함수로 집합 생성|
|destroy|컨테이너 소멸자|

### Iterator
|Function|설명|
|-|-|
|begin|가장 작은 요소를 가리키는 반복자를 반환|
|end|끝(past-the-end) 반복자를 반환|
|rbegin|가장 큰 요소를 가리키는 역방향 반복자를 반환|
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
|insert|요소를 삽입 (중복 시 무시)|
|erase|반복자가 가리키는 요소를 제거|

### 탐색
|Function|설명|
|-|-|
|find|지정한 값을 가진 요소의 반복자를 반환|

## Member function details

> [!NOTE]  
> SET, new_set


```c
SET(int) tree = new_set(int);
SET(int) tree2 = new_set(int, my_compare);
```

요소 타입이 TYPE인 빈 집합을 생성합니다. 두 번째 인자로 비교 함수를 전달하면 정렬 기준을 커스터마이징할 수 있으며, 생략 시 `memcmp` 기반 바이트 단위 비교가 사용됩니다.

#### Parameters

|Parameter|설명|
|-|-|
|T|저장할 요소의 타입|
|cmp|(선택) 비교 함수 `int (*)(const void *a, const void *b)` — `a < b`면 음수, `a == b`면 0, `a > b`면 양수 반환|

#### Complexity

`O(1)`

#### Example

```c
// 기본 (memcmp) 비교
SET(int) tree = new_set(int);

// float을 저장하는 집합
SET(float) ftree = new_set(float);

// 사용자 정의 비교 함수
int cmp_desc(const void* a, const void* b) {
    int x = *(int*)a, y = *(int*)b;
    return (x < y) - (x > y); // 내림차순
}
SET(int) dtree = new_set(int, cmp_desc);
```
* * *


> [!NOTE]  
> destroy

```c
void destroy(tree);
```

집합의 모든 노드를 arena 단위로 한 번에 해제한 뒤, 컨테이너 본체까지 해제하고 포인터를 `NULL`로 설정합니다.

> [!NOTE]  
> arena allocator를 사용하기 때문에 개별 노드를 순회하며 `free`하지 않습니다. 청크 단위로 통째로 해제되므로 대규모 SET의 소멸이 매우 빠릅니다.

#### Complexity

청크 개수에 비례 — 대략 `O(n / 256)`

#### Example

```c
SET(int) tree = new_set(int);
for (int i = 0; i < 1000; i++) insert(tree, i);
destroy(tree);
```
* * *

> [!NOTE]  
> begin, end

```c
iterator begin(tree);
iterator end(tree);
```

`begin`은 정렬 기준으로 **가장 작은 요소**를 가리키는 반복자를 반환합니다. 내부적으로 루트에서 시작해 가장 왼쪽 노드까지 내려갑니다. `end`는 past-the-end 센티널(nil 노드)을 반환합니다.

#### Complexity

`begin`: `O(log n)` — 가장 왼쪽 노드까지 내려가야 함  
`end`: `O(1)`

#### Example

```c
SET(int) tree = new_set(int);
insert(tree, 30);
insert(tree, 10);
insert(tree, 20);

for (int* it = begin(tree); it != end(tree); it = next(it)) {
    printf("[%d]", *it);
}
// 출력: [10][20][30]  (자동 정렬!)
```
* * *

> [!NOTE]  
> rbegin, rend

```c
reverse_iterator rbegin(tree);
reverse_iterator rend(tree);
```

`rbegin`은 정렬 기준으로 **가장 큰 요소**를 가리키는 반복자를, `rend`는 역방향 past-the-end를 반환합니다.

#### Complexity

`rbegin`: `O(log n)`  
`rend`: `O(1)`

#### Example

```c
SET(int) tree = new_set(int);
for (int i = 1; i <= 5; i++) insert(tree, i);

for (int* it = rbegin(tree); it != rend(tree); it = prev(it)) {
    printf("[%d]", *it);
}
// 출력: [5][4][3][2][1]
```
* * *

> [!NOTE]  
> next, prev

```c
iterator next(it);
iterator prev(it);
```

**in-order 순회**를 기준으로 다음(또는 이전) 노드로 이동합니다. 내부 알고리즘은 다음과 같습니다:

- 오른쪽 서브트리가 있으면 → 오른쪽 서브트리의 최좌측 노드
- 없으면 → 현재 노드가 부모의 왼쪽 자식이 될 때까지 부모를 따라 올라감

> [!WARNING]  
> 트리 노드의 포인터는 연속되지 않으므로 `it + 1` 같은 포인터 산술은 **절대** 사용하면 안 됩니다. 반드시 `next`/`prev`를 사용하세요.

#### Complexity

분할 상환 `O(1)` — 전체 순회 시 총 비용 `O(n)`, 개별 호출은 최악 `O(log n)`

#### Example

```c
SET(int) tree = new_set(int);
insert(tree, 10);
insert(tree, 20);
insert(tree, 30);

int* it = begin(tree);
it = next(it); // 두 번째로 작은 원소
printf("%d\n", *it); // 20
it = prev(it);
printf("%d\n", *it); // 10
```
* * *

> [!NOTE]  
> size

```c
size_type size(tree);
```

집합이 보유한 요소 개수를 반환합니다. 내부 카운터를 유지하므로 트리 순회 없이 즉시 반환됩니다.

#### Complexity

`O(1)`

#### Example

```c
SET(int) tree = new_set(int);
insert(tree, 1);
insert(tree, 2);
insert(tree, 1); // 중복이므로 무시됨
printf("%zu\n", size(tree)); // 2
```
* * *

> [!NOTE]  
> empty

```c
bool empty(tree);
```

집합이 비어 있는지 확인합니다.

#### Complexity

`O(1)`

* * *

> [!NOTE]  
> clear

```c
void clear(tree);
```

모든 요소를 제거합니다. arena를 통째로 해제하므로 개별 노드를 순회하지 않아 매우 빠릅니다. 컨테이너 본체는 유지되므로 이후에도 재사용 가능합니다.

#### Complexity

청크 개수에 비례 — 대략 `O(n / 256)`

#### Example

```c
SET(int) tree = new_set(int);
for (int i = 0; i < 1000; i++) insert(tree, i);
clear(tree);
printf("%zu\n", size(tree)); // 0
```
* * *

> [!NOTE]  
> insert

```c
void insert(tree, <TYPE> value);
```

요소를 집합에 삽입합니다. BST 탐색으로 올바른 위치를 찾은 뒤 노드를 삽입하고, Red-Black Tree 속성을 유지하기 위해 회전(rotation)과 색 변경(recoloring)을 수행합니다.

> [!NOTE]  
> **중복된 값은 무시됩니다.** 이미 같은 값이 존재하면 아무런 변경 없이 반환되며, 에러도 발생하지 않습니다. 이 동작은 C++ `std::set::insert`와 동일합니다.

#### Complexity

`O(log n)`

#### Example

```c
SET(int) tree = new_set(int);
insert(tree, 42);
insert(tree, 17);
insert(tree, 99);
insert(tree, 42); // 중복 → 무시됨

printf("%zu\n", size(tree)); // 3
```
* * *

> [!NOTE]  
> erase

```c
void erase(tree, iterator it);
```

`it`가 가리키는 노드를 트리에서 제거하고 RB-Tree 속성을 복구합니다. 삭제할 노드의 자식 수에 따라 3가지 케이스를 처리하며, 검은 노드 삭제 시 `delete_fixup`으로 흑색 높이를 조정합니다.

> [!WARNING]  
> `erase`는 **위치를 가리키는 반복자**를 받습니다. 값으로 지우고 싶다면 `find`로 반복자를 먼저 얻어야 합니다:
> ```c
> int target = 42;
> int* it = find(tree, target);
> if (it != NULL) erase(tree, it);
> ```

#### Complexity

`O(log n)`

#### Example

```c
SET(float) tree = new_set(float);
for (float i = 0; i < 100; i++) insert(tree, i);

// 50 이상 70 미만을 삭제
for (float i = 50; i < 70; i++) {
    float* it = find(tree, i);
    erase(tree, it);
}
printf("size: %zu\n", size(tree)); // 80
```
* * *

> [!NOTE]  
> find

```c
iterator find(tree, <TYPE> value);
```

지정한 값을 가진 노드의 반복자를 반환합니다. BST 탐색을 수행하므로 로그 시간에 완료됩니다. 값이 없으면 `NULL`을 반환합니다.

#### Complexity

`O(log n)`

#### Example

```c
SET(int) tree = new_set(int);
for (int i = 0; i < 100; i++) insert(tree, i * i);

int target = 25;
int* pos = find(tree, target);
if (pos != NULL) {
    printf("found: %d\n", *pos); // 25
} else {
    printf("not found\n");
}
```
* * *

## Full Example

`main.c`의 `cstl_set_test`를 그대로 발췌한 예시입니다. 100개의 `float` 값을 삽입한 뒤 `[50, 70)` 구간만 제거하는 시나리오입니다.

```c
SET(float) tree = new_set(float);

// [0.0, 1.0, 2.0, ..., 98.0, 99.0]
for (float i = 0; i < 100; i++) {
    insert(tree, i);
}

// [50, 70) 구간 삭제
for (float i = 50; i < 70; i++) {
    float* it = find(tree, i);
    erase(tree, it);
}

// 자동 정렬된 순서로 순회 → [0,1,...,49,70,71,...,99]
for (float* it = begin(tree); it != end(tree); it = next(it)) {
    printf("[%.0f]", *it);
}
puts("");

printf("size: %zu\n", size(tree)); // 80
destroy(tree);
```

## 자료구조 요약

OpenCSTL SET의 구현 특성을 요약하면 다음과 같습니다.

|특성|내용|
|-|-|
|기반 자료구조|Red-Black Tree (적흑 트리)|
|노드 할당|Arena allocator (256 노드/청크)|
|정렬 순서|기본은 `memcmp`, custom comparator 전달 가능|
|중복 허용|불허 (C++ `std::set`과 동일)|
|`insert`/`erase`/`find`|`O(log n)` (최악 보장)|
|순회 순서|in-order (오름차순)|
|임의 접근 `[]`|미지원|
|반복자 무효화|삭제된 요소 외에는 유지됨|

> [!NOTE]  
> **언제 SET을 선택할까?**
> - 요소가 자동으로 정렬되길 원할 때
> - 중복을 자동으로 제거하고 싶을 때
> - 이분 탐색(존재 여부 확인)이 빈번할 때
> - `lower_bound`, `upper_bound` 류의 범위 쿼리 (해시 기반으로는 불가)
>
> 반대로 **순서가 필요 없고 단순 멤버십 체크만** 한다면, 평균 `O(1)`인 `UNORDERED_SET`(해시 기반)이 더 빠릅니다.

## 관련 컨테이너

|Container|설명|
|-|-|
|[MAP](./map)|키-값 쌍을 정렬된 순서로 저장하는 트리 기반 연관 컨테이너|
|[UNORDERED_SET](./unordered_set)|해시 기반 집합 (평균 `O(1)`, 순서 없음)|
|[LIST](./list)|이중 연결 리스트 (중간 삽입/삭제 빈번 시)|
