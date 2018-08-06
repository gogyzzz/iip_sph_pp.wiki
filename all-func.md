```
mp_axpy
axpy_inc
axpy

mp_caxpy
caxpy
caxpy_inc

mp_copy
copy

mp_ccopy
ccopy

mp_asum
asum

mp_casum
casum

mp_dot
dot

mp_cdot
cdot

mp_udot
udot

swap
swap_inc
mp_swap

cswap
cswap_inc
mp_cswap

amax
amax_inc
mp_amax

camax
camax_inc
mp_camax

amin
amin_inc
mp_amin

camin
camin_inc
mp_camin

cabs1

rotg
mp_rotg
crotg
mp_crotg

nrm2
nrm2_inc
mp_nrm2

cnrm2
cnrm2_inc
mp_cnrm2

rot
rot_inc
mp_rot

crot
crot_inc
mp_crot

scal
scal_inc
mp_scal

cscal
cscal_inc
mp_cscal

uscal
uscal_inc
mp_uscal

col_scal
col_cscal
col_uscal

row_scal
row_cscal
row_uscal

add
add_inc

cadd
cadd_inc

uadd
uadd_inc

col_add
col_cadd
col_uadd
row_add
row_cadd
row_uadd

gemv
mp_gemv

cgemv
mp_cgemv

gemv
cgemv

aABpbC
aABtpbC

aAtBpbC
aAtBtpbC

matmul

caABpbC
caABtpbC
caABhpbC

caAtBpbC
caAtBtpbC
caAtBhpbC

caAhBpbC
caAhBtpbC
caAhBhpbC

cmatmul

cgemm
mp_cgemm

gemm
cgemm

fill
cfill

alloc_MAT     -> alloc_mat
alloc_MAT_1d
alloc_MAT_2d
alloc_MAT_3d

alloc_CMAT
alloc_CMAT_1d
alloc_CMAT_2d
alloc_CMAT_3d

mem_MAT     -> mpalloc_mat (memory pool : mp, openmp : mp ??)
mem_MAT_1d
mem_MAT_2d
mem_MAT_3d

mem_CMAT
mem_CMAT_1d
mem_CMAT_2d
mem_CMAT_3d

zeros
zeros
zeros_1d
zeros_2d
zeros_3d

czeros
czeros_1d
czeros_2d
czeros_3d

set

cset
cset_1d
cset_2d
cset_3d

get
get_1d
get_2d
get_3d

cget
cget_1d
cget_2d
cget_3d

submat
submat_1d
submat_2d
submat_3d

csubmat
csubmat_1d
csubmat_2d
csubmat_3d

mem_submat -> mpsubmat?
mem_submat
mem_submat_1d
mem_submat_2d
mem_submat_3d
mem_csubmat
mem_csubmat_1d
mem_csubmat_2d
mem_csubmat_3d

new_dim : DIM 을 쓰는가? 쓸건가? 
 
getbydim -> get_by_dim
cgetbydim -> cget_by_dim

setbydim
csetbydim

add_elements
cadd_elements

mul_elements
cmul_elements

div_elements
cdiv_elements

inv_elements
inv_elements_inc

cinv_elements
cinv_elements_inc

repeat
repmat
crepmat

reshape
reshape
creshape

shift
shiftdim
cshiftdim

permute
permute
cpermute

transpose
create_trans
create_ctrans

trans
ctrans

diagonal
cdiagonal

trace
ctrace

create_hermit
hermit

id_MAT       -> ident_mat

invers      -> 삭제

free
free_MAT
free_CMAT

print
print_MAT
print_CMAT

free_MAT
free_mem_MAT
free_mem_CMAT

invert
cinvert

invert_2by2
cinvert_2by2

invert_3by3
cinvert_3by3

invert_4by4
cinvert_4by4

invert_5by5
cinvert_5by5

invert_6by6
cinvert_6by6

det
cdet

det_2by2
cdet_2by2

det_3by3
cdet_3by3

det_4by4
cdet_4by4

det_5by5
cdet_5by5

det_6by6
cdet_6by6

invert_nbyn
cinvert_nbyn

det_nbyn
cdet_nbyn

sqrt_mat
sqrt_mat_inc

sqrt_cmat
sqrt_cmat_inc

pow_mat
pow_mat_inc

pow_cmat
pow_cmat_inc

cpow_cmat
cpow_cmat_inc

randu
randu_inc

crandu
crandu_inc
incx);

randn
randn_inc

crandn
crandn_inc

round_mat
round_mat_inc

round_cmat
round_cmat_inc

floor_mat
floor_mat_inc

floor_cmat
floor_cmat_inc

ceil_mat
ceil_mat_inc

ceil_cmat
ceil_cmat_inc

log_mat
log_mat_inc

log_cmat
log_cmat_inc

log10_mat
log10_mat_inc

log10_cmat
log10_cmat_inc

log2_mat
log2_mat_inc

log2_cmat
log2_cmat_inc

exp_mat
exp_mat_inc

exp_cmat
exp_cmat_inc

abs_mat
abs_mat_inc

abs_cmat
abs_cmat_inc

max_mat
max_cmat

amax_mat
amax_cmat

min_mat
min_cmat

amin_mat
amin_cmat

stopwatch

getFILETIMEoffset -> get_filetime_offset
clock_gettime     : linux의 경우 time.h에 있는함수
stopwatch



compare_mat
compare_cmat

perform_test
do_test
post_append   -> append_post


iip_malloc     -> mpalloc
iip_free       -> mpfree
init
finit

read_WAV      ->read_wav

write_WAV     ->write_wav

WAV2MAT       ->wav2mat

WAV_BUF2MAT   ->wav_buf2mat
MAT2WAV

free_WAV

print_WAV
```