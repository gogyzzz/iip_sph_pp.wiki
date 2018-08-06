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