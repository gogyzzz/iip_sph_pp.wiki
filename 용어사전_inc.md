# Increment (parameter)
```C
UINT increment;
UINT x_inc;
UINT inc;
...
```

여러 함수에서 공통으로 받는 파라미터입니다. 이 인자가 1일 경우 index 0부터 순차적으로 모든 element에 대한 연산을 수행하며, 2일 경우 0부터 0, 2, 4, 6, ... 과 같이 1개씩 element를 뛰어넘어 연산을 수행하게 됩니다. 이를 이용하면 특정 column에 대해서만 연산을 진행하는 등의 활용이 가능합니다.  
  
[MAT](용어사전_mat) 또는 [CMAT](용어사전_cmat)을 인자로 받으나 increment를 인자로 넘겨줄 필요가 없는 함수의 경우, increment를 1로 가정하고 연산을 수행하게 됩니다. 대부분의 함수는 이 increment를 별도로 설정할 수 있으며 1이 아닌 다른 increment를 원하면 increment를 지정할 수 있는 해당 함수를 찾아 호출하면 됩니다.