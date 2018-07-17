# struct WAV_BUF

```C
typedef struct WAV_BUF
{
 UINT buf_size; 
 short channels;
 //buf[buf_size * channels]
 short * buf;

}WAV_BUF;
```

wav 의 데이터를 담는 구조체입니다. 