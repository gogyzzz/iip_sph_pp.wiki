## Wav Example

[To Example List](Examples)

+ What This Code Does  
1. read filename from command line argument  
2. get WAV struct from .wav file  
3. write WAV struct into w2w.wav  
4. convert WAV struct's buffer into MAT struct  
5. write MAT struct into m2w.wav with samplerate 48000  

```C
#include "mother.h"

int main(int argc, char *argv[]) {
  WAV *wav, *m_wav;
  MAT *mat;
  if (argc == 1) {
    printf("ERROR : You need to give wav file as an argument\n");
    return -1;
  }
  wav = read_WAV(argv[1]);
  print_WAV(wav);
  write_WAV(wav, "w2w.wav");
  free_WAV(wav);
  wav = read_WAV("w2w.wav");
  print_WAV(wav);

  mat = WAV2MAT(wav);

  m_wav = MAT2WAV(mat, 48000);
  print_WAV(m_wav);
  write_WAV(m_wav, "m2w.wav");

  free_WAV(m_wav);
  free_MAT(mat);
  free_WAV(wav);
  return 0;
}
```
[예시 목록으로](Examples)