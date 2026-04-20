<a href="https://github.com/springkim/OpenCSTL/wiki"><img src="https://img.shields.io/badge/OpenCSTL-17181e?style=for-the-badge&logo=c&logoColor=white"></a><a href="../home"><img src="https://img.shields.io/badge/Containers_library-1c2537?style=for-the-badge"></a><a href="./deque"><img src="https://img.shields.io/badge/DEQUE-709df7?style=for-the-badge"></a>

# DEQUE

###### #define cstl_deque(T) new_deque(T)


DEQUE(Double-Ended QUEue)는 양쪽 끝에서 삽입·삭제가 가능한 시퀀스 컨테이너로, C++ STL의 `std::deque`에 대응됩니다. VECTOR처럼 임의 접근 연산자 `[]`를 지원하면서, 동시에 LIST처럼 앞쪽(front)에도 분할 상환 상수 시간에 삽입할 수 있다는 장점을 가집니다.

OpenCSTL의 DEQUE는 내부적으로 **중앙 배치(centered layout) 전략**을 사용합니다. 즉, 표준 C++ `std::deque`의 블록 맵(block map) 방식과 달리 단일 연속 버퍼를 할당하되 요소를 버퍼 한가운데에 배치하고, 앞뒤로 여유 공간(`distance`)을 둡니다. 이 덕분에 요소들이 메모리에 **연속적으로 저장되어 캐시 친화적**이며, `deque[i]` 같은 첨자 접근도 VECTOR와 동일한 `O(1)`에 수행됩니다.

복잡도: 양 끝에서의 삽입·제거는 분할 상환 상수 시간 `O(1)`, 중간 삽입·제거는 선형 시간 `O(n)`, 임의 접근은 상수 시간 `O(1)`입니다.

## Functions

### 생성/소멸/대입

|Function|설명|
|-|-|
|new_deque(T)|T 타입의 새로운 덱 생성|
|destroy|컨테이너 소멸자|
|assign|덱에 새 값을 대입|

### Element access
|Function|설명|
|-|-|
|v[i]|첨자 연산자 — i번째 요소에 접근 (경계 검사 없음)|
|front|첫 번째 요소에 접근|
|back|마지막 요소에 접근|

### Iterator
|Function|설명|
|-|-|
|begin|시작 반복자를 반환|
|end|끝(past-the-end) 반복자를 반환|
|rbegin|역방향 시작 반복자를 반환|
|rend|역방향 끝 반복자를 반환|
|next|반복자를 한 칸 전진|
|prev|반복자를 한 칸 후퇴|

### Capacity

|Function|설명|
|-|-|
|size|요소 개수를 반환|
|max_size|담을 수 있는 최대 요소 수를 반환|
|capacity|현재 할당된 저장 용량을 반환|
|shrink_to_fit|용량을 크기(size)에 맞게 축소|

### Modifiers

|Function|설명|
|-|-|
|clear|모든 요소를 제거|
|insert|지정 위치에 요소를 삽입|
|erase|지정 범위의 요소를 제거|
|push_back|끝에 요소를 추가|
|pop_back|마지막 요소를 제거|
|push_front|앞에 요소를 추가|
|pop_front|첫 번째 요소를 제거|
|resize|요소 개수를 n으로 변경|

### 탐색
|Function|설명|
|-|-|
|find|지정한 요소를 검색|

## Member function details

> [!NOTE]  
> DEQUE, new_deque


```c
DEQUE(int) deque = new_deque(int);
```

요소 타입이 TYPE인 빈 덱을 생성합니다. 초기에는 용량이 2로 설정되며, 한 요소 뒤(distance = `-type_size - 1`)에 컨테이너 포인터가 배치되어 양방향 확장에 대비합니다.

#### Parameters

|Parameter|설명|
|-|-|
|T|저장할 요소의 타입 (예: int, double, 구조체 등)|

#### Complexity

`O(1)`

#### Example

```c
DEQUE(int) deque = new_deque(int);
DEQUE(double) ddeque = new_deque(double);
```
* * *

> [!NOTE]  
> destroy

```c
void destroy(deque);
```

덱이 소유한 모든 메모리를 해제합니다. VECTOR와 달리 DEQUE는 내부적으로 `distance` 오프셋을 추적하므로, 실제 할당된 블록의 시작 위치를 계산해서 해제합니다.

#### Complexity

`O(1)`

#### Example

```c
DEQUE(int) deque = new_deque(int);
// deque 사용
destroy(deque);
```
* * *

> [!NOTE]  
> assign

```c
void assign(deque, size_t n);                // 모든 값을 0으로 채움
void assign(deque, size_t n, <TYPE> value);  // 모든 값을 지정한 값으로 채움
```

덱의 기존 내용을 대체하여, 값 `value`로 채워진 `n`개의 요소를 가지도록 합니다. 내부 버퍼가 새로 할당되고 `distance`는 0으로 리셋됩니다.

#### Parameters

|Parameter|설명|
|-|-|
|n|할당할 요소의 개수|
|value|각 요소에 채울 값. 생략 시 0으로 초기화|

#### Complexity

`O(n)`

#### Example

```c
DEQUE(int) deque = new_deque(int);
assign(deque, 5);
// deque = {0, 0, 0, 0, 0}

assign(deque, 5, 7);
// deque = {7, 7, 7, 7, 7}
```
* * *

> [!NOTE]  
> v[i], front, back

```c
<TYPE> deque[i];
<TYPE> front(deque);
<TYPE> back(deque);
```

DEQUE는 연속 메모리에 요소를 저장하므로 VECTOR와 동일하게 첨자 연산자 `[]`로 직접 접근할 수 있습니다. `front`는 첫 번째 요소, `back`은 마지막 요소의 값을 반환합니다.

> [!WARNING]  
> 빈 덱에서 `front`, `back`, `deque[0]`을 호출하면 정의되지 않은 동작이 발생합니다. 또한 `[]`는 경계 검사를 하지 않습니다.

#### Complexity

`O(1)`

#### Example

```c
DEQUE(int) deque = new_deque(int);
for (int i = 0; i < 5; i++) push_back(deque, i);

printf("%d\n", deque[0]);     // 0
printf("%d\n", front(deque)); // 0
printf("%d\n", back(deque));  // 4
```
* * *

> [!NOTE]  
> begin, end

```c
iterator begin(deque);
iterator end(deque);
```

`begin`은 첫 번째 요소를 가리키는 반복자를, `end`는 past-the-end 반복자를 반환합니다. 덱이 비어 있으면 `begin == end`입니다.

#### Complexity

`O(1)`

#### Example

```c
DEQUE(int) deque = new_deque(int);
for (int i = 0; i < 5; i++) push_back(deque, i);

for (int* it = begin(deque); it != end(deque); it = next(it)) {
    printf("[%d]", *it);
}
// 출력: [0][1][2][3][4]
```
* * *

> [!NOTE]  
> rbegin, rend

```c
reverse_iterator rbegin(deque);
reverse_iterator rend(deque);
```

역방향 순회용 반복자를 반환합니다. `rbegin`은 마지막 요소를, `rend`는 첫 번째 요소의 한 칸 앞을 가리킵니다.

> [!WARNING]  
> `rend`는 유효한 메모리 영역을 벗어난 위치를 가리키므로 역참조하면 안 됩니다. 루프 종료 조건으로만 사용하세요.

#### Complexity

`O(1)`

#### Example

```c
DEQUE(int) deque = new_deque(int);
for (int i = 0; i < 5; i++) push_back(deque, i);

for (int* it = rbegin(deque); it != rend(deque); it = prev(it)) {
    printf("[%d]", *it);
}
// 출력: [4][3][2][1][0]
```
* * *

> [!NOTE]  
> next, prev

```c
iterator next(it);
iterator prev(it);
```

반복자를 한 칸 전진시키거나 후퇴시킵니다. DEQUE의 요소는 연속 메모리에 저장되므로 VECTOR와 동일하게 포인터 산술(`it + 1`, `it - 1`)도 사용할 수 있지만, 컨테이너에 무관하게 일관된 코드를 쓰려면 `next`/`prev`를 사용하는 것을 권장합니다.

#### Complexity

`O(1)`

#### Example

```c
DEQUE(int) deque = new_deque(int);
push_back(deque, 10);
push_back(deque, 20);

int* it = begin(deque);
it = next(it);
printf("%d\n", *it); // 20
```
* * *

> [!NOTE]  
> size

```c
size_type size(deque);
```

덱이 현재 저장하고 있는 요소의 개수를 반환합니다.

#### Complexity

`O(1)`

#### Example

```c
DEQUE(int) deque = new_deque(int);
push_back(deque, 1);
push_front(deque, 0);
printf("%zu\n", size(deque)); // 2
```
* * *

> [!NOTE]  
> max_size

```c
size_type max_size(deque);
```

덱이 시스템·라이브러리 제약 하에서 담을 수 있는 요소의 이론적 최댓값(`INT_MAX`)을 반환합니다.

#### Complexity

`O(1)`

* * *

> [!NOTE]  
> capacity

```c
size_type capacity(deque);
```

재할당 없이 저장할 수 있는 요소의 최대 개수를 반환합니다. 단, DEQUE의 용량은 앞쪽 여유 공간(`distance`)을 포함한 **전체 버퍼 크기**이므로, 실제로 재할당 없이 삽입할 수 있는 개수는 용량에서 현재 크기를 뺀 값과 다를 수 있습니다.

#### Complexity

`O(1)`

#### Example

```c
DEQUE(int) deque = new_deque(int);
// 초기 capacity == 2
push_back(deque, 1);
push_back(deque, 2);
push_back(deque, 3);
printf("%zu\n", capacity(deque)); // 4 (두 배로 확장됨)
```
* * *

> [!NOTE]  
> shrink_to_fit

```c
void shrink_to_fit(deque);
```

용량을 현재 크기(size)에 맞게 줄이고, 앞쪽 여유 공간(`distance`)도 0으로 초기화합니다. 이후 `capacity() == size()`, `distance == 0`이 됩니다. 덱이 비어 있을 경우 용량은 1로 설정됩니다.

> [!NOTE]  
> DEQUE는 `push_front` 시에도 재할당이 발생할 수 있으므로, 앞쪽 여유 공간을 0으로 만드는 것은 향후 `push_front` 성능을 희생하는 대신 메모리를 줄이는 tradeoff입니다.

#### Complexity

`O(size)`

* * *

> [!NOTE]  
> clear

```c
void clear(deque);
```

덱에서 모든 요소를 제거합니다. 크기는 0이 되지만 **용량은 변경되지 않습니다**. 용량까지 해제하려면 `shrink_to_fit`을 호출하거나 `destroy` 후 재생성하세요.

#### Complexity

`O(1)`

#### Example

```c
DEQUE(int) deque = new_deque(int);
for (int i = 0; i < 100; i++) push_back(deque, i);
clear(deque);
printf("%zu\n", size(deque)); // 0
```
* * *

> [!NOTE]  
> insert

```c
void insert(deque, iterator pos, size_t n, <TYPE> value);
```

`pos` 위치에 값 `value`를 `n`번 복사하여 삽입합니다. 기존 요소들은 뒤로 밀립니다.

#### Parameters

|Parameter|설명|
|-|-|
|pos|삽입 위치를 가리키는 반복자|
|n|삽입할 요소의 개수|
|value|삽입할 값|

> [!WARNING]  
> 재할당이 발생하거나 `pos` 이후 요소가 이동하므로, 호출 이후 기존 반복자는 무효화됩니다.

#### Complexity

`O(n + size - pos)`

#### Example

```c
DEQUE(int) deque = new_deque(int);
for (int i = 0; i < 5; i++) push_back(deque, i); // 0 1 2 3 4
insert(deque, begin(deque) + 2, 3, 99);
// deque = {0, 1, 99, 99, 99, 2, 3, 4}
```
* * *

> [!NOTE]  
> erase

```c
void erase(deque, iterator first, iterator last);
```

구간 `[first, last)`에 해당하는 요소들을 제거합니다. 이후 요소들은 앞으로 당겨집니다.

#### Complexity

`O(size - first)`

#### Example

```c
DEQUE(int) deque = new_deque(int);
for (int i = 0; i < 5; i++) push_back(deque, i); // 0 1 2 3 4
erase(deque, begin(deque) + 1, begin(deque) + 3);
// deque = {0, 3, 4}
```
* * *

> [!NOTE]  
> push_back

```c
void push_back(deque, <TYPE> value);
```

덱의 끝에 값을 추가합니다. 뒤쪽 여유 공간이 부족하면 전체 버퍼가 두 배로 확장되고, 요소들은 새 버퍼의 1/4 지점으로 재배치되어 앞뒤 양쪽에 여유 공간이 확보됩니다.

#### Complexity

분할 상환 상수 — `amortized O(1)`

#### Example

```c
DEQUE(int) deque = new_deque(int);
for (int i = 0; i < 10; i++) {
    push_back(deque, i);
}
```
* * *

> [!NOTE]  
> pop_back

```c
void pop_back(deque);
```

덱의 마지막 요소를 제거합니다. 내부적으로 길이만 감소시키므로 매우 빠릅니다.

> [!WARNING]  
> 빈 덱에서 호출할 경우 에러가 발생합니다 (`"No elements in cstl_deque"`).

#### Complexity

`O(1)`

#### Example

```c
DEQUE(int) deque = new_deque(int);
push_back(deque, 1);
push_back(deque, 2);
pop_back(deque);
printf("%zu\n", size(deque)); // 1
```
* * *

> [!NOTE]  
> push_front

```c
void push_front(deque, <TYPE> value);
```

덱의 앞쪽에 값을 추가합니다. VECTOR와 달리 **앞쪽 여유 공간(`distance`)을 활용**해 요소 이동 없이 삽입할 수 있으므로 분할 상환 상수 시간에 수행됩니다. 앞쪽 여유 공간이 0이 되면 버퍼를 두 배로 확장합니다.

> [!NOTE]  
> DEQUE의 핵심 장점이 바로 이 함수입니다. VECTOR에서 동일한 연산은 항상 모든 기존 요소를 한 칸씩 뒤로 이동시키는 `O(n)` 비용을 치릅니다.

#### Complexity

분할 상환 상수 — `amortized O(1)`

#### Example

```c
DEQUE(int) deque = new_deque(int);
push_back(deque, 2);
push_back(deque, 3);
push_front(deque, 1);
push_front(deque, 0);
// deque = {0, 1, 2, 3}
```
* * *

> [!NOTE]  
> pop_front

```c
void pop_front(deque);
```

덱의 첫 번째 요소를 제거합니다. 요소를 이동시키지 않고 컨테이너 포인터만 한 칸 뒤로 옮기므로 `O(1)`입니다.

> [!WARNING]  
> 빈 덱에서 호출할 경우 에러가 발생합니다.

#### Complexity

`O(1)`

#### Example

```c
DEQUE(int) deque = new_deque(int);
for (int i = 0; i < 5; i++) push_back(deque, i);
pop_front(deque);
// deque = {1, 2, 3, 4}
```
* * *

> [!NOTE]  
> resize

```c
void resize(deque, size_t n);
void resize(deque, size_t n, <TYPE> value);
```

덱의 크기를 정확히 `n`개로 변경합니다.

- 현재 크기보다 작으면 뒤에서부터 요소가 제거됩니다.
- 현재 크기보다 크면 `value`로 채워진 요소가 뒤에 추가됩니다. `value`가 생략되면 0으로 채워집니다.

용량이 부족하면 버퍼가 재할당되며, 이때 `distance`는 0으로 리셋됩니다.

#### Parameters

|Parameter|설명|
|-|-|
|n|변경할 크기|
|value|증가분을 채울 값 (선택)|

#### Complexity

`O(|n - size|)`

#### Example

```c
DEQUE(int) deque = new_deque(int);
for (int i = 0; i < 3; i++) push_back(deque, i); // 0 1 2
resize(deque, 5, 99);
// deque = {0, 1, 2, 99, 99}
```
* * *

> [!NOTE]  
> find

```c
iterator find(deque, iterator first, <TYPE> value);
```

`first`부터 시작해 `value`와 `memcmp` 기준으로 일치하는 첫 번째 요소의 반복자를 반환합니다. 찾지 못하면 `NULL`을 반환합니다.

> [!WARNING]  
> 비교는 바이트 단위(`memcmp`)로 수행됩니다. 구조체에 패딩이 있을 경우 예기치 않은 결과가 나올 수 있으니, `memset`으로 초기화하여 사용하세요.

#### Complexity

`O(size - first)`

#### Example

```c
DEQUE(int) deque = new_deque(int);
for (int i = 0; i < 10; i++) push_back(deque, i * i);

int target = 25;
int* pos = find(deque, begin(deque), target);
if (pos != NULL) {
    printf("found %d at index %td\n", *pos, pos - deque);
}
```
* * *

## Full Example

`main.c`의 `cstl_deque_test`에서 발췌한 종합 예시입니다.

```c
DEQUE(int) deque = new_deque(int);

// 뒤로 10개 삽입
for (int i = 0; i < 10; i++) {
    push_back(deque, i);
}
// deque = {0, 1, 2, 3, 4, 5, 6, 7, 8, 9}

// 앞으로 10개 삽입 (뒤집어져서 삽입됨)
for (int i = 0; i < 10; i++) {
    push_front(deque, i);
}
// deque = {9, 8, 7, 6, 5, 4, 3, 2, 1, 0, 0, 1, 2, 3, 4, 5, 6, 7, 8, 9}

for (int* it = begin(deque); it != end(deque); it = next(it)) {
    printf("[%d]", *it);
}
puts("");

// 세 가지 접근 방식 모두 동일
printf("front: %d\n", deque[0]);
printf("front: %d\n", front(deque));
printf("back : %d\n", back(deque));

assign(deque, 5);
// deque = {0, 0, 0, 0, 0}

assign(deque, 5, 7);
// deque = {7, 7, 7, 7, 7}

resize(deque, 10);
// deque = {7, 7, 7, 7, 7, 0, 0, 0, 0, 0}

destroy(deque);
```

## VECTOR vs DEQUE vs LIST

|특성|VECTOR|DEQUE|LIST|
|-|-|-|-|
|메모리 배치|연속 (단일 버퍼)|연속 (중앙 배치 단일 버퍼)|비연속 (노드 단위)|
|첨자 접근 `v[i]`|`O(1)`|`O(1)`|미지원|
|`front`/`back`|값 접근 가능|`O(1)`|`O(1)`|
|`push_back`|amortized `O(1)`|amortized `O(1)`|`O(1)`|
|`push_front`|`O(n)` (미지원 또는 매우 느림)|amortized `O(1)`|`O(1)`|
|`pop_back`|`O(1)`|`O(1)`|`O(1)`|
|`pop_front`|`O(n)`|`O(1)`|`O(1)`|
|중간 삽입/삭제|`O(n)`|`O(n)`|`O(1)` (반복자 보유 시)|
|캐시 지역성|우수|우수|불리|
|메모리 오버헤드|낮음 (용량만큼 여유)|중간 (앞뒤 양쪽 여유)|높음 (노드마다 포인터 2개)|

> [!NOTE]  
> **선택 기준**  
> • 양쪽 끝 삽입이 모두 필요하고 임의 접근도 쓴다면 **DEQUE**가 최선의 선택입니다. 실시간 슬라이딩 윈도우, BFS 큐, undo/redo 버퍼 등에 적합합니다.  
> • 앞쪽 삽입이 없다면 **VECTOR**가 더 단순하고 오버헤드가 낮습니다.  
> • 중간 위치 삽입/삭제가 매우 빈번하거나 반복자를 장기 보관해야 한다면 **LIST**를 선택하세요.
