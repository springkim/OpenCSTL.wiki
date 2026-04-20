<a href="https://github.com/your/opencstl"><img src="https://img.shields.io/badge/OpenCSTL-17181e?style=for-the-badge&logo=c&logoColor=white"></a><a href="../home"><img src="https://img.shields.io/badge/Containers_library-1c2537?style=for-the-badge"></a><a href="./vector"><img src="https://img.shields.io/badge/VECTOR-709df7?style=for-the-badge"></a>
# VECTOR

###### #define cstl_vector(T) new_vectot(T)


VECTOR는 크기가 동적으로 변하는 시퀀스 컨테이너로, C++ STL의 std::vector에 대응됩니다. 요소는 메모리에 연속적으로(contiguously) 저장되며, 일반 포인터로 접근할 수 있습니다. 즉 반복자(iterator)뿐 아니라 포인터 산술로 요소에 접근할 수 있으며, 배열 첨자 연산자 []도 그대로 동작합니다.

저장 공간은 자동으로 관리되며, 필요에 따라 확장·축소됩니다. 벡터는 일반적으로 할당된 저장 공간이 실제 크기보다 더 크며, 이는 요소가 추가될 때마다 재할당이 일어나지 않도록 하기 위함입니다. 용량은 CAPACITY()로 조회할 수 있습니다.

복잡도: 끝(back)에서의 삽입/제거는 분할 상환 상수 시간 O(1), 중간에서의 삽입/제거는 선형 시간 O(n), 요소 접근은 상수 시간 O(1)입니다.

## Functions

생성/소멸/대입

|Function|설명|
|-|-|
|new_vector(T)|T타입의 새로운 벡터 생성
|destroy|컨테이너 소멸자
|assign|벡터에 새 값을 대입

### Element access
|Function|설명|
|-|-|
|v[i]|첨자 연산자 - n번째 요소에 접근(경계검사 없음|

### Iterator
|Function|설명|
|-|-|
|begin|시작 반복자를 반환
|end| 마지막 반복자를 반환
|rbrgin|역방향 시작 반복자를 반환
|rend|영방향 끝 반복자를 반환.

### Capacity

|Function|설명|
|-|-|
|size|요소 개수를 반환|
|capacity| 요소 개수를 반환|
|reserve|저장 용량을 최소 n개 이상으로 확보|
|[shrink_to_fit]|용량을 크기(size)에 맞게 축소|

### Modifiers

|Function|설명|
|-|-|
|clear|모든 요소를 제거|
|insert|지정 위치에 요소를 삽입|
|erase|지정 범위의 요소를 제거|
|push_back|끝에 요소를 추가|
|pop_back|마지막 요소를 제거|
|redize|요소 개수를 n으로 변경|

### 탐색
|Function|설명|
|-|-|
|find|지정한 요소를 검색|

## Member function details


<div align="center">
<table>
<tbody>
<td align="center">
<img width="2000" height="0"><br>
<sub>VECTOR, new_vector</sub><br>
<img width="2000" height="0">
</td>
</tbody>
</table>
</div>

```c
VECTOR(int) = new_vector(int);
```
요소 타입이 TYPE인 빈 벡터를 생성합니다. 반환값은 TYPE*로, 컨테이너 변수에 직접 대입해서 사용합니다

#### Parameters

|Type|요소 타입이 TYPE인 빈 벡터를 생성합니다. 반환값은 TYPE*로, 컨테이너 변수에 직접 대입해서 사용합니다|
|-|-|

#### Complexity

`O(1)`

#### Example

```
VECTOR(int) v = new_vector(int);
VECTOR(double) v2 = new_vector(double);
```
* * *
`destroy`

```c
void destroy(v)
```

벡터가 소유한 모든 메모리를 해제하고 포인터를 NULL로 설정합니다. 더 이상 사용하지 않는 벡터는 반드시 이 함수로 해제해야 메모리 누수를 방지할 수 있습니다.

<div align="center">
<table>
<tbody>
<td align="center">
<img width="2000" height="0"><br>
<sub>destroy</sub><br>
<img width="2000" height="0">
</td>
</tbody>
</table>
</div>

#### Complexity

`O(1)`
##### Example

```c
VECTOR(iny) v = new_vector(int)
// v 사룔
destroy(v)  // free가 아닌 destroy를 사용해야 함니다.

```
* * *
<div align="center">
<table>
<tbody>
<td align="center">
<img width="2000" height="0"><br>
<sub>assign</sub><br>
<img width="2000" height="0">
</td>
</tbody>
</table>
</div>

#### Complexity

`O3'

#### Example


```c
void assign(void* container,...)
```
```
void assign(CTL,size_t m);                  // 모든 값을 0으로 채움
void assign(CTL,size_t, <TYPE> value);     // 모든 값을 지장한 값으러 채움
```

벡터의 기존 내용을 대체하여, 값 value로 채워진 n개의 요소를 가지도록 합니다. 필요하면 용량이 재할당됩니다.