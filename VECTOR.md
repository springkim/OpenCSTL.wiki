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

## Element access
|Function|설명|
|-|-|
|v[i]|첨자 연산자 - n번째 요소에 접근/(경계검사 없음|

## Iterator
|Function|설명|
|-|-|
|begin|시작 반복자를 반환
|end| 마지막 반복자를 반환
|rbrgin|역방향 시작 반복자를 반환
|rend|영방향 끝 반복자를 반환.




