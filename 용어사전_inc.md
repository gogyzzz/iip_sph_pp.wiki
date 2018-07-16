# Increment (parameter)
```C
UINT increment;
UINT x_inc;
UINT inc;
...
```

여러 함수에서 공통으로 받는 파라미터입니다. 이 인자가 1일 경우 index 0부터 순차적으로 모든 element에 대한 연산을 수행하며, 2일 경우 0부터 0, 2, 4, 6, ... 과 같이 1개씩 element를 뛰어넘어 연산을 수행하게 됩니다. 이를 이용하면 특정 column에 대해서만 연산을 진행하는 등의 활용이 가능합니다.