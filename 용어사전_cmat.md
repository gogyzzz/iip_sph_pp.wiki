# struct CMAT
```C
typedef struct CMAT
{
	CTYPE* data;
	UINT ndim;
	UINT d0;
	UINT d1;
	UINT d2;
}CMAT;
```

본 프로젝트에서 **복소수** 행렬을 저장하는 구조체입니다. 3차원까지 데이터를 나타낼 수 있습니다. data는 행렬의 실제 값을 저장하는 배열의 포인터이며, ndim은 이 행렬이 몇차원인지 나타내는 변수입니다. d0, d1, d2는 1차원의 길이, 2차원의 길이, 3차원의 길이를 각각 의미합니다. (x, y, z)로 나타내면 x축의 길이, y축의 길이, z축의 길이입니다.

## 함께보기
* [MAT](용어사전_mat)
* [CTYPE](용어사전_ctype)