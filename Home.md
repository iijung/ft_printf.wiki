Welcome to the ft_printf wiki!


# 구현 

## READ
1. 플래그 설정
   - `#`, ` `, `0`, `+`, `-`인 경우 반복을 돌면서 플래그 설정
2. width 설정
   - `ft_atoi` 함수를 사용하여 width 값 읽기
   - `ft_isdigit` 함수를 사용하여 width 만큼 주소 이동
   - 한 바이트 만큼 읽어서 type 저장 
3. type이 `.`인 경우 precision 설정
   - `ft_atoi` 함수를 사용하여 precision 값 읽기
   - `ft_isdigit` 함수를 사용하여 precision 만큼 주소 이동
   - 한 바이트 만큼 읽어서 type 저장

## WRITE
### 사이즈 계산
```c
int slen = ft_strlen(s);

if (type == 's')                     slen = precision;
if (type != 's' && precision < slen) precision = slen;

if (OPT_FOUND)            precision += 2; // "0x"
if (OPT_BLANK | OPT_FLUS) precision += 1; // ' ' '+'   (생략했지만, 음수 값인 경우도 포함)

if (width < precision) width = precision;
```

### 버퍼 생성 및 초기화
- `[             ]` : width 만큼의 버퍼를 생성한 뒤 공백(` `)으로 초기화한다.
- `[000000       ]` : 정렬 옵션에 따라 precision 만큼 `0`으로 초기화한다.
- `[000123       ]` : 정렬 옵션에 따라 결과 값을 precision 위치에서 부터 채운다.
```c
rtn = ft_calloc(width + 1, sizeof(char);
ft_memset(rtn, ' ', width);

if (OPT_ZERO && !OPT_PREC) precision = width;
if (OPT_MINUS) ft_memset(rtn, '0', precision);
else ft_memset(rtn + width - precision, '0', precision);

if (OPT_MINUS) ft_memcpy(rtn, s, slen);
else ft_mempcy(rtn + end - slen, s, slen);
```

### 타입 별 주의사항
- `%udx`
  - 인자가 `NULL`이고 정밀도가 0으로 설정된 경우 아무것도 복사하지 않는다.
- `%s`
  - 인자가 `NULL`이고 정밀도가 없으면 `(null)`을 복사한다.
  - 인자가 있는 경우 width 만큼의 버퍼를 할당하고 정밀도 만큼만 복사한다.
  ```c
  char *s = va_arg(ap, char *);
  if (s == 0) s = "(null)";
  ```