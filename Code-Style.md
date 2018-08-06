### 함수 형태
- 함수(입력인자, 출력인자, 기타 파라미터) // 출력에 쓰는 함수
- 함수(입력, 기타) // 입력자체를 바꾸는 함수
- 리턴(스칼라값) = 함수(입력인자, 기타 파라미터) 
- 리턴(새로할당된포인터) = 함수(입력인자, 기타 파라미터) 

### 매크로
대문자로 정의합니다.

### 함수 이름 
- snake_case를 사용 (비용측면에서 이게 나은듯. CamelCase는 모든 함수 초반에 shift를 써야 함)  
(접두어)동사_  
((접두어)동사_)  
(접두어)명사_   
((접두어)명사)  

(_는 각 품사 내에서 쓰는 것으로)  

#### 접두어 (관습 따르자)
- iip_ (x)
- iip_malloc -> mpalloc : mp + alloc

- 복소수스칼라(매크로): CX대문자
- 복소수행렬: c
- 실수행렬->실수행렬
- 실수행렬->복소수행렬: c 
- 복소수행렬->복소수행렬: u

### 메모리풀의 사용
> 부득이하게 for문 내에서 메모리 할당/해제를 반복할 경우
```C
void func2(){
    for(int i=0; i<N; i++){
        double* troll1 = iip_malloc(SIZEOF_TROLL1);  //for문 내에서 할당을 했다면
        double* troll2 = iip_malloc(SIZEOF_TROLL2);
        //SOMETHING_YOU_WANT
        iip_free(troll2);  //반드시 for문이 끝나기 전에 할당 해제
        iip_free(troll1);  //또한 Stack과 같은 형태로, 나중에 할당받은것부터 차례로 할당 해제.
    }
}
```






<!--
### 함수, 변수 이름

- 축약 없음. 일단 그냥 길게 (예시: alloc_mat, alloc_matrix 어느쪽이든 OK. 헷갈리면 걍 alloc_matrix )
- 매크로를 사용한 것은 대문자만 사용 ( ALLOC_MAT )
- 매크로를 사용하지 않은 것은 소문자만 사용 ( alloc_mat )


### 함수 작성 시

1. 함수 호출시 리턴이전에 모든 메모리 해제
```C
void func(){
    double *big_big_val = iip_malloc(BIG_SIZE);  //할당을 했다면

    //SOMETHING_YOU_WANT

    iip_free(big_big_val);  //반드시 할당 해제.
}
```

2. 부득이하게 for문 내에서 메모리 할당/해제를 반복할 경우
```C
void func2(){
    for(int i=0; i<N; i++){
        double* troll1 = iip_malloc(SIZEOF_TROLL1);  //for문 내에서 할당을 했다면
        double* troll2 = iip_malloc(SIZEOF_TROLL2);
        //SOMETHING_YOU_WANT
        iip_free(troll2);  //반드시 for문이 끝나기 전에 할당 해제
        iip_free(troll1);  //또한 Stack과 같은 형태로, 나중에 할당받은것부터 차례로 할당 해제.
    }
}
```

-->