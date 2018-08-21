## Wav Example

[To Example List](Examples)

+ What This Code Does  
1. read filename from command line argument  
2. print header information
3. convert wav buffer to matrix
4. scale matrix by 10.
5. convert matrix to wav by given samplerate
6. print header infromation of newly created .wav file
7. write .wav file as "m2w.wav"

```C
#include "mother.h"

int main(int argc, char *argv[]) {
  WAV *wav, *m_wav;
  MAT *mat;
  if (argc == 1) {
    printf("ERROR : You need to give wav file as an argument\n");
    return -1;
  }
  wav = read_wav(argv[1]);
  print_wav(wav);
  mat = wav2mat(wav);
  
  scal(10.,mat);

  m_wav = mat2wav(mat, wav->sample_rate);
  print_wav(m_wav);
  write_wav(m_wav, "m2w.wav");

  free_wav(m_wav);
  free_mat(mat);
  free_wav(wav);
  return 0;
}

```
[예시 목록으로](Examples)