# 실패 요인
## zaeval
if 문안에 비교연산자와 증감연산자의 우선순위 
```c++
if (map[rowBlock][columnBlock] += weight > 1)
	status = false;
```

이 부분이 weight > 1 비교연산이 먼저되어서 항상 0이었음.
따라서 변화가 없었음.

```c++
if ((map[rowBlock][columnBlock] += weight) > 1)
	status = false;
```
이부분을 이렇게 바꿈.

