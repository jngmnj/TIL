# 14강. 의미분석과 중간언어

- 과목: 컴파일러구성
- 원본: [강의 PDF](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf) · 65쪽
- 작성 방식: PDF 기반 핵심 정리 + 전체 페이지 변환

## 핵심 정리

의미분석은 이름에 유형 등 의미 정보를 연결한다. 유형의 크기·성격은 기억장소 배정에도 활용된다.

구문 구조와 의미 정보는 역할이 다르다. 선언의 유형 정보를 등록하고 사용 시 활용해야 한다.

## 복습 질문

1. 변수 선언 처리에서 변수 이름과 함께 기호표에 등록할 정보로 적절한 것은?
2. 다음 설명은 옳은가? 구문적으로 올바른 변수 선언이라면 이후 의미분석에서 유형 정보는 필요하지 않다.

<details>
<summary>정답과 해설</summary>

1. **유형 설명자와 관련 정보** 의미분석은 이름에 유형 등 의미 정보를 연결한다. 유형의 크기·성격은 기억장소 배정에도 활용된다.
2. **X** 구문 구조와 의미 정보는 역할이 다르다. 선언의 유형 정보를 등록하고 사용 시 활용해야 한다.

</details>

## PDF 전체 강의 내용

아래는 원본의 모든 페이지를 순서대로 옮긴 자료입니다. 페이지별 이미지는 수식·도표·코드의 배치를 보존합니다. 변환 텍스트는 PDF 텍스트 추출 결과로 수식·표의 배치나 읽기 순서가 달라질 수 있습니다. 정확한 표기와 시각 정보는 각 페이지 이미지 또는 PDF를 확인하세요.

원본 PDF와 페이지 이미지는 `materials/` 아래에 있어 Git 추적에서 제외됩니다.

### PDF 1쪽

[원본 PDF 1쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=1)

<details>
<summary>1쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 1쪽](materials/lecture-pages/lecture-14/page-001.jpg)

</details>

```text
14강의미분석과중간언어
```

### PDF 2쪽

[원본 PDF 2쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=2)

<details>
<summary>2쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 2쪽](materials/lecture-pages/lecture-14/page-002.jpg)

</details>

```text
목차

 1    기호표(Symbol Table)


 2   상수정의와의미분석의예


 3   중간언어종류


 4   계산기프로그램


 5   부울식


 6   치환문
```

### PDF 3쪽

[원본 PDF 3쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=3)

<details>
<summary>3쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 3쪽](materials/lecture-pages/lecture-14/page-003.jpg)

</details>

```text
컴파일러일반구조

                중     목
                   코
       어  구  의  간     적
                   드
   원시  휘  문  미  코     코  목적                   최
    P/G  분  분  분  드     드  코드                   적
       석  석  석  생     생
                   화
                성     성

             토   파    파    중     중
             큰   스    스    간     간
             표   트    트    표     표
             현   리    리    현     현

             기호표
```

### PDF 4쪽

[원본 PDF 4쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=4)

<details>
<summary>4쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 4쪽](materials/lecture-pages/lecture-14/page-004.jpg)

</details>

```text
의미분석

   (1) 상수정의

   상수이름기호표에등록,
   이후기억장소배정및초기값설정





                  X=2, Z=-X 의표현
```

### PDF 5쪽

[원본 PDF 5쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=5)

<details>
<summary>5쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 5쪽](materials/lecture-pages/lecture-14/page-005.jpg)

</details>

```text
의미분석

   (2) 변수의유형선언

   변수의유형에따른유형설명자와변수명칭이
   기호표에함께등록, 각변수는기억장소배정





          식별자와관련된정보의예
```

### PDF 6쪽

[원본 PDF 6쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=6)

<details>
<summary>6쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 6쪽](materials/lecture-pages/lecture-14/page-006.jpg)

</details>

```text
의미분석

   (3) 유형(Type)정의과정

   유형설명자(유형의자료구조크기, 성격등)작성후보관, 이후
  해당유형을갖는식별자가기억장소배정때정보제공





          식별자와관련된정보의예
```

### PDF 7쪽

[원본 PDF 7쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=7)

<details>
<summary>7쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 7쪽](materials/lecture-pages/lecture-14/page-007.jpg)

</details>

```text
의미분석

   (4) 프로시저선언

   프로시저시작의의미, 블록구조프로그램허용,
    레이블(label) 선언


                          선언문이외의실행문에서는      #include <windows.h>
                           기호표를이용하여      #define ID_OK_BTN 2000
                             중간코드를생성한다.     HINSTANCE  g_hInst;
     LPCTSTR  lpszClass = L"HelloAPI";

     LRESULT CALLBACK WndProc(HWND, UINT, WPARAM, LPARAM);
```

### PDF 8쪽

[원본 PDF 8쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=8)

<details>
<summary>8쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 8쪽](materials/lecture-pages/lecture-14/page-008.jpg)

</details>

```text
기호표(Symbol Table)
```

### PDF 9쪽

[원본 PDF 9쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=9)

<details>
<summary>9쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 9쪽](materials/lecture-pages/lecture-14/page-009.jpg)

</details>

```text
기호표구성

   (1) 선형리스트

  가장간단하고쉽게구현할수있는방법


          NAME 1     INFO 1

          NAME 2     INFO 2

                             :                   :

          NAME n     INFO n
```

### PDF 10쪽

[원본 PDF 10쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=10)

<details>
<summary>10쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 10쪽](materials/lecture-pages/lecture-14/page-010.jpg)

</details>

```text
기호표구성

  선형리스트조회시간, 기호표: n개의식별자로구성
  하나의이름을삽입(비교) = ½ * n= c
   ⇒ t개의이름삽입= (½ * n) * t = c * t

  하나의이름을조회= ½ * n= c
   ⇒ m개의이름조회= (½ * n) * m = c * m

  t개의이름삽입과m개의이름조회에필요한시간

       ∴ c * t + c * m = c (t+m)
```

### PDF 11쪽

[원본 PDF 11쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=11)

<details>
<summary>11쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 11쪽](materials/lecture-pages/lecture-14/page-011.jpg)

</details>

```text
기호표구성

   (2) 이진트리                                                      n: 기호표의식별자개수

                          left  NAME  정보i    right   조회시간: Log2 n




           NAME  정보i        NAME  정보i





        NAME 정보i    NAME 정보i    NAME 정보i    NAME 정보i
```

### PDF 12쪽

[원본 PDF 12쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=12)

<details>
<summary>12쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 12쪽](materials/lecture-pages/lecture-14/page-012.jpg)

</details>

```text
기호표구성


                                                      n: 기호표의식별자개수  이진트리조회시간:   Log2 n 에비례

  트리평균높이(조회에필요한평균시간):
                     n = 식별자이름의개수)   Log2 n 에비례(단,
   t 개의이름삽입= t log2 n

  m 개의이름조회= m log2 n

                     n 에비례  전체시간(t+m)log2

  n > 50 이면선형리스트보다효율적
```

### PDF 13쪽

[원본 PDF 13쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=13)

<details>
<summary>13쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 13쪽](materials/lecture-pages/lecture-14/page-013.jpg)

</details>

```text
기호표구성    이진트리조회시간계산

  이진트리조회시간s:      n 에비례   n: 기호표의식별자개수                        Log2

                            n
                  n/2
            n/22
          :
        n/2s = 1  ∴n = 2s
               Log2 n = Log2 2s = s
```

### PDF 14쪽

[원본 PDF 14쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=14)

<details>
<summary>14쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 14쪽](materials/lecture-pages/lecture-14/page-014.jpg)

</details>

```text
기호표구성

   (3) 해쉬(hash table)                                                      n: 기호표의식별자개수

   가장효율이좋은검색법: n/k (m＋t)에비례

                       t 개의식별자이름추가  m 개의조회

                  식별자이름 정보 링크
     name
      (이름)
                     F(x)
                               X             k [버킷]
        해쉬표크기
```

### PDF 15쪽

[원본 PDF 15쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=15)

<details>
<summary>15쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 15쪽](materials/lecture-pages/lecture-14/page-015.jpg)

</details>

```text
기호표구성


                                                      n: 기호표의식별자개수  추가식별자수= t, 조회= m 인경우
   추가및조회시간= n/k (t+m)에비례

               (단, k= 0, 1, …, k-1 는해쉬표index)

  문제점
         : 해쉬함수를어떻게정할것인가?,
    충돌발생시처리방법?
```

### PDF 16쪽

[원본 PDF 16쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=16)

<details>
<summary>16쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 16쪽](materials/lecture-pages/lecture-14/page-016.jpg)

</details>

```text
상수정의와의미분석의예
```

### PDF 17쪽

[원본 PDF 17쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=17)

<details>
<summary>17쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 17쪽](materials/lecture-pages/lecture-14/page-017.jpg)

</details>

```text
기호표의구조

   식별자
       유형  레벨 오프셋 차원수 기타
   이름

             :                                                INTEGER, REAL,
                                          BOOLEAN,
                                           CHARACTER,          초기에모든식별자  유형
                                                        array,pointer,set,…
    OTHERID  SIMPLEVARID TYPEID
     FIELDID   PROCID  CONSTID                                                 UNsigned_INTEGER,
                                                 UNsigned_REAL,             Record type,                              procedure                                              STRING                 field-id-list
```

### PDF 18쪽

[원본 PDF 18쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=18)

<details>
<summary>18쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 18쪽](materials/lecture-pages/lecture-14/page-018.jpg)

</details>

```text
상수정의와의미분석의예

  (상수정의원시프로그램)

                         기호표    CONST
                   이름   유형  레벨 오프셋 차원수 기타
      X ＝2;                            X   OTHERID
                             2    Unsigned
      Z ＝-X;                                   _INTEGER


 토큰  CONST, OTHERID, ＝, UNsigned_INTEGER
```

### PDF 19쪽

[원본 PDF 19쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=19)

<details>
<summary>19쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 19쪽](materials/lecture-pages/lecture-14/page-019.jpg)

</details>

```text
상수정의와의미분석의예


                                                       K2   이름   유형  레벨 오프셋 차원수 포인터
        (예)                             new
K1   X   CONSTID   0                          +
K2   2   CONSTID   0    a
K3     Z   CONSTID   0                           ↑INTEGER
                                              new
                                              K2          +
                                                 old
   X ＝2;                              -

   Z ＝-X;
```

### PDF 20쪽

[원본 PDF 20쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=20)

<details>
<summary>20쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 20쪽](materials/lecture-pages/lecture-14/page-020.jpg)

</details>

```text
생성규칙과의미Zi


S1 : CONSTANT_DEFINITION ∷＝constant_definition; NEWCONSTID ＝CONSTANT; Z1

S2 : constant_definition ∷＝CONST NEWCONSTID ＝CONSTANT;                   Z2

S3 : NEWCONSTID ∷＝arbid                                                    Z3                             CONST X ＝  2

S4 : arbid ∷＝OTHERID                                                        Z4

S5 : CONSTANT ∷＝UNSIGNED_CONSTANT                                     Z5

S6 : CONSTANT ∷＝-UNSIGNED_CONSTANT                                    Z6

S7 : UNSIGNED_CONSTANT ∷＝UNSIGNED_INTEGER                             Z7

S8 : UNSIGNED_CONSTANT ∷＝CONSTID                                       Z8

S9 : arbid ∷＝CONSTID                                                        Z9
```

### PDF 21쪽

[원본 PDF 21쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=21)

<details>
<summary>21쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 21쪽](materials/lecture-pages/lecture-14/page-021.jpg)

</details>

```text
상수정의와의미분석의예   X ＝2;

  CONST     X      =            2                                   파스트리를
                                    이용한
                                   의미분석
           OTHERID         UNsigned_INTEGER
                  Z4                      Z7

               arbid         UNsigned_CONSTANT
                  Z3                      Z5

       NEW CONSTID         CONSTANT

                                                  CONST                          Z2                                                     X ＝2;
                                                       Z ＝-X;             constant_definition
```

### PDF 22쪽

[원본 PDF 22쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=22)

<details>
<summary>22쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 22쪽](materials/lecture-pages/lecture-14/page-022.jpg)

</details>

```text
상수정의와의미분석의예   X ＝2;

  CONST     X      =            2                                   파스트리를
                                    이용한
                                   의미분석
           OTHERID         UNsigned_INTEGER
                  Z4                      Z7

               arbid         UNsigned_CONSTANT
      이름   유형Z3   레벨 오프셋 차원수 Z5기타
         X    OTHERID     K1
       NEW CONSTID         CONSTANT          2    Unsigned     K2                                                              K1 : X의인덱스               _INTEGER
                             의미스택                          Z2

             constant_definition
```

### PDF 23쪽

[원본 PDF 23쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=23)

<details>
<summary>23쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 23쪽](materials/lecture-pages/lecture-14/page-023.jpg)

</details>

```text
상수정의와의미분석의예   X ＝2;


                                                          K2   이름  유형  레벨 오프셋 차원수 포인터
                                             new
                                                   +  K1   X  CONSTID             0
  K2   2  CONSTID             0
                                                   ↑INTEGER
                                             new
               + / -              +
                                                   +
            new / old          new
         Z7                                 Z5
             K2 : 2의인덱스       K2 : 2의인덱스
          유형            ↑INTEGER
 의미스택    K1 : X의인덱스       K1 : X의인덱스
```

### PDF 24쪽

[원본 PDF 24쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=24)

<details>
<summary>24쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 24쪽](materials/lecture-pages/lecture-14/page-024.jpg)

</details>

```text
상수정의와의미분석의예   Z＝-X;

                                                                       ;    Z    = -   X   ;   CONST  X    =         2


                   UNsigned_INTEGER   OTHERID    CONSTID        OTHERID
              Z4                Z7               Z4            Z8
                                                   UNsigned                                               arbid           arbid     UNsigned_CONSTANT                                             _CONSTANT
                                                 Z3              Z3                Z5
                              NEW            Z6      NEW CONSTID    CONSTANT
                                    CONSTID   CONSTANT

                    Z2
                                                  CONST
          constant_definition                                                     X ＝2;                                         Z1
                                                       Z ＝-X;                                     constant_definition
```

### PDF 25쪽

[원본 PDF 25쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=25)

<details>
<summary>25쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 25쪽](materials/lecture-pages/lecture-14/page-025.jpg)

</details>

```text
상수정의와의미분석의예   Z＝-X;

               ;       Z       =   -       X       ;


          OTHERID           CONSTID
                    Z1                      Z2
                 arbid               UNsigned
    이름   유형   레벨 오프셋_CONSTANT차원수 포인터                    Z3
                                            Z4           NEW   K1   X   CONSTID   0            CONSTID                             CONSTANT   K2   2   CONSTID   0    a
                                                               K3 : Z의인덱스   K3       Z   CONSTID   0
                             의미스택

        constant_definition
```

### PDF 26쪽

[원본 PDF 26쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=26)

<details>
<summary>26쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 26쪽](materials/lecture-pages/lecture-14/page-026.jpg)

</details>

```text
상수정의와의미분석의예   Z＝-X;


    이름  유형  레벨 오프셋 차원수 포인터          k2
                                           new
   K1   X  CONSTID  0                           +
   K2   2  CONSTID  0    a
                                                              k2   K3   Z  CONSTID  0                                                            old
                                                 -               + / -              -

            new / old               old
         Z8                                 Z6
         X의인덱스      X의인덱스
                           중간코드생산
          유형          ↑INTEGER
                              가능
 의미스택         : Z의인덱스                : Z의인덱스              K3                 K3
                                                                                  .
```

### PDF 27쪽

[원본 PDF 27쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=27)

<details>
<summary>27쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 27쪽](materials/lecture-pages/lecture-14/page-027.jpg)

</details>

```text
중간언어종류
```

### PDF 28쪽

[원본 PDF 28쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=28)

<details>
<summary>28쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 28쪽](materials/lecture-pages/lecture-14/page-028.jpg)

</details>

```text
컴파일러일반구조

                중     목
                   코
       어  구  의  간     적
                   드
   원시  휘  문  미  코     코  목적                   최
    P/G  분  분  분  드     드  코드                   적
       석  석  석  생     생
                   화
                성     성

            토   파   파    중     중
            큰   스   스    간     간
            표   트   트    표     표
            현   리   리    현     현

             기호표
```

### PDF 29쪽

[원본 PDF 29쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=29)

<details>
<summary>29쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 29쪽](materials/lecture-pages/lecture-14/page-029.jpg)

</details>

```text
중간언어의장점

  (1)컴파일러를기능적으로독립적인여러모듈들로
    구성할수있다.

   (2) 원시프로그램의이식성을증가시킬수있다.
                           ex)자바, 바이트코드, 자바가상기계(JVM)
   (3) 고급원시언어와저급목적코드간의의미적차이를
   이어주는교량역할.

   (4) 번역과정이좀더쉽게표현되고효율적으로
    처리될수있다.
```

### PDF 30쪽

[원본 PDF 30쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=30)

<details>
<summary>30쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 30쪽](materials/lecture-pages/lecture-14/page-030.jpg)

</details>

```text
중간언어의장점

   (5) 기계와독립적인최적화가가능하다.

   (6) 인터프리티브컴파일링시스템에서인터프리터를
    이용하여실행할수있다.


   ※ 단점
    목적코드로직접번역한것보다
    컴파일시간이더소요되고비효율적인코드를생산한다.
```

### PDF 31쪽

[원본 PDF 31쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=31)

<details>
<summary>31쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 31쪽](materials/lecture-pages/lecture-14/page-031.jpg)

</details>

```text
중간언어의종류

  형태에따른4분류
      Polish 표기법
         - Postfix 표현, IR(Prefix 표현)

    3-주소코드
         - Triple, Quadruple, 간접Triple

   트리구조코드
         - AST, TCOL, Diana

   가상기계코드
         - P-코드, EM-코드, U-코드, 바이트코드
```

### PDF 32쪽

[원본 PDF 32쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=32)

<details>
<summary>32쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 32쪽](materials/lecture-pages/lecture-14/page-032.jpg)

</details>

```text
후위(Postfix) 표현


   산술식b ✽c – d 에대한후위표현?

       b✽c - d
       b ✽c d -
       b c ✽d -

   변환이쉽고빠르며중간언어로적합
   코드이동이불가능최적화에부적합
```

### PDF 33쪽

[원본 PDF 33쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=33)

<details>
<summary>33쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 33쪽](materials/lecture-pages/lecture-14/page-033.jpg)

</details>

```text
3주소코드

       치환문A:= -B ✽(C + D)
      T1:= -B
      T2:= C + D
      T3:= T1 ✽T2
    A := T3                     코드이동이불편!
                       < TRIPLE 표현>
      번호      OP   피연산자1 피연산자2
           (0)     Uminus     B
           (1)       +       C      D
           (2)     ✽         (0)        (1)
           (3)         :=       A         (2)
```

### PDF 34쪽

[원본 PDF 34쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=34)

<details>
<summary>34쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 34쪽](materials/lecture-pages/lecture-14/page-034.jpg)

</details>

```text
3주소코드             최적화에적합

                     < 간접TRIPLE 표현>
   수행순서  번호     OP   피연산자1 피연산자2
      1(0)     (0)    Uminus     B
      2(1)     (1)      +       C      D
      3(2)     (2)    ✽        (0)        (1)
      4(3)     (3)        :=       A         (2)
                     < Quadruple 표현>
    번호     OP   피연산자1 피연산자2  결과
       (0)    Uminus     B               T1
       (1)      +       C      D      T2
       (2)    ✽       T1       T2      T3
       (3)        :=       T3              A
```

### PDF 35쪽

[원본 PDF 35쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=35)

<details>
<summary>35쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 35쪽](materials/lecture-pages/lecture-14/page-035.jpg)

</details>

```text
치환문
      assignment statement              파스트리

 식별자      :=    식 identifier               expression


      식            식
         expression                   expression               +

  식       식     식     /   식    ＊expression       expression   expression      expression


 식별자     숫자    식별자    식별자
 identifier        number       identifier         identifier

   E         3.14    ABC        E
```

### PDF 36쪽

[원본 PDF 36쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=36)

<details>
<summary>36쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 36쪽](materials/lecture-pages/lecture-14/page-036.jpg)

</details>

```text
Abstract Syntax Tree (구문트리)

            :=

              +   ABC

    ✽            /


    E      3.14 ABC     E
```

### PDF 37쪽

[원본 PDF 37쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=37)

<details>
<summary>37쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 37쪽](materials/lecture-pages/lecture-14/page-037.jpg)

</details>

```text
구문지시적변환

  Syntax-directed translation

         1. 구문분석을하면서구문구조에서직접
     중간코드를생산하는방법


         2. 생성규칙+ 의미수행코드로구성


         3. 생성규칙이사용될때마다의미수행규칙을
      수행하게된다.
```

### PDF 38쪽

[원본 PDF 38쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=38)

<details>
<summary>38쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 38쪽](materials/lecture-pages/lecture-14/page-038.jpg)

</details>

```text
구문지시적변환

  Syntax-directed translation

         1. 구문분석을하면서구문구조에서직접
     중간코드를생산하는방법


         2. 생성규칙+ 의미수행코드로구성


     E 3.→E(1)생성규칙이사용될때마다의미수행규칙을＋E(2)
      수행하게된다.          {E.VAL :＝E(1).VAL ＋E(2).VAL}
```

### PDF 39쪽

[원본 PDF 39쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=39)

<details>
<summary>39쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 39쪽](materials/lecture-pages/lecture-14/page-039.jpg)

</details>

```text
계산기프로그램
           구문지시적변환
```

### PDF 40쪽

[원본 PDF 40쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=40)

<details>
<summary>40쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 40쪽](materials/lecture-pages/lecture-14/page-040.jpg)

</details>

```text
구문지시적변환_계산기프로그램

  입력문자열: 23✽5+4$        S → E$
생성규칙                         E → E ＋E
                     → E ＋I    S → E$
                     → E ＋digit    E → E ＋E
                     → E ＋4    E → E ✽E
                     → E ✽E＋4    E → (E)
                     → E ✽5＋4    E → I
                     → I digit ✽5＋4    E → I digit
                     → I3 ✽5＋4          I → digit
                     → 23 ✽5＋4      digit 는0, 1, 2, ‥‥, 9
```

### PDF 41쪽

[원본 PDF 41쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=41)

<details>
<summary>41쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 41쪽](materials/lecture-pages/lecture-14/page-041.jpg)

</details>

```text
구문지시적변환_계산기프로그램            의미수행규칙

   생성규칙         의미수행규칙

S →E$             {print E.VAL}
E →E(1)+ E(2)     {E.VAL := E(1).VAL ＋E(2).VAL}
E →E(1)✽E(2)     {E.VAL := E(1).VAL ✽E(2).VAL}
E →(E(1))        {E.VAL := E(1).VAL}
E →I            {E.VAL := I.VAL}
 I →I(1)digit        {I.VAL := 10 ✽I(1).VAL ＋LEXVAL}
 I →digit          {I.VAL := LEXVAL}
```

### PDF 42쪽

[원본 PDF 42쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=42)

<details>
<summary>42쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 42쪽](materials/lecture-pages/lecture-14/page-042.jpg)

</details>

```text
구문지시적변환_계산기프로그램            단위프로그램

                                                   E    TOP
                                                    +    TOP-1  생성규칙   의미수행규칙프로그램
                                                   E    TOP-2
                 print VAL[TOP]S →E$
             VAL[TOP-2] := VAL[TOP-2] ＋VAL[TOP]E →E + E
             VAL[TOP-2] := VAL[TOP-2] ✽VAL[TOP]E →E ✽E
E →(E)       VAL[TOP-2] := VAL[TOP-1]
E →I         none
 I →I digit     VAL[TOP-1] := 10✽VAL[TOP-1]＋LEXVAL
 I →digit      VAL[TOP] := LEXVAL
```

### PDF 43쪽

[원본 PDF 43쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=43)

<details>
<summary>43쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 43쪽](materials/lecture-pages/lecture-14/page-043.jpg)

</details>

```text
입력    스택   적용된생성규칙Val
                     구문분석기수행과정
               -23✽5+4$ -
               - 3✽5+4$ 2
               2           생성규칙 3✽5+4$  I                I → digit
               2-
  ✽5+4$ I3               S →E$                 (23)  ✽5+4$  I                                     I → I digit
                 (23)                     E →E + E  ✽5+4$ E      E → I
                (23)--
    5+4$ E✽              E →E ✽E                 (23)-     +4$ E✽5
     +4$ E✽I    (23)-5I → digit       E →(E)     +4$ E✽E                (23)-5
     +4$ E      E → E✽E                 (115)         E →I      4$ E+                (115)-
       $ E+4                (115)--                  I →I digit       $ E+I                (115)-4I → digit
       $ E+E    E → I                (115)-4               E → E+E                 I →digit       $ E                 (119)
       - E$                (119)-
       - S      S → E$               -
```

### PDF 44쪽

[원본 PDF 44쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=44)

<details>
<summary>44쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 44쪽](materials/lecture-pages/lecture-14/page-044.jpg)

</details>

```text
입력    스택      Val
                            구문지시적변환
          23✽5+4$ -      -
           3✽5+4$ 2      -
                                                                                                               I → I digit           3✽5+4$  I       2
            ✽5+4$ I3      23     VAL[TOP-1] :=10✽VAL[TOP-1]＋LEXVAL3    TOP
            ✽5+4$  I       (23)2    TOP-1
            ✽5+4$ E      (23)
               5+4$ E✽    (23)-
               +4$ E✽5   (23)-5
                                              E → E✽E               +4$ E✽I    (23)-5E    TOP
               +4$ E✽E   (23)-5  VAL[TOP-2] := VAL[TOP-2]✽VAL[TOP]✽    TOP-1
               +4$ E      (115)E    TOP-2
                 4$ E+     (115)-
                  $ E+4    (115)--
                                              E → E+EE    TOP         $ E+I    (115)-4
+    TOP-1       $ E+E    (115)-4 VAL[TOP-2] := VAL[TOP-2] ＋VAL[TOP]
                  $ E      (119)E    TOP-2
                  - E$     (119)-
                  - S      -
```

### PDF 45쪽

[원본 PDF 45쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=45)

<details>
<summary>45쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 45쪽](materials/lecture-pages/lecture-14/page-045.jpg)

</details>

```text
중간코드생성

 프로그램언어구조: 선언부분과문장부분

   수식: 산술식, 부울식(boolean expression)
   치환문 문
 장  입출력문 부
 분  제어문: 조건문(if, case), 분기문(goto)
    반복문(for, while, repeat)
   서브프로그램: 정의와호출문
```

### PDF 46쪽

[원본 PDF 46쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=46)

<details>
<summary>46쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 46쪽](materials/lecture-pages/lecture-14/page-046.jpg)

</details>

```text
부울식
            구문지시적변환

관계연산자: <, ≤, =, ≠, ≥, >

부울연산자: or, and, not
```

### PDF 47쪽

[원본 PDF 47쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=47)

<details>
<summary>47쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 47쪽](materials/lecture-pages/lecture-14/page-047.jpg)

</details>

```text
부울식의3 주소코드생성

                                            BackpatchingA < B or C < D and F < G
                       초기에는분기위치를알수
    100  if A < B goto-            가없다.
    101 goto 102                              E.t={100,104}

    102  if C < D goto 104                        Truelist

    103 goto-

    104  if F < G goto-                              Falselist
                                                   E.f={103,105}    105 goto-
```

### PDF 48쪽

[원본 PDF 48쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=48)

<details>
<summary>48쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 48쪽](materials/lecture-pages/lecture-14/page-048.jpg)

</details>

```text
부울식의3 주소코드생성         Backpatching을위한구문조정

  E → E or E┃E and E┃not E┃(E)┃id┃id relop id

 M → ε 도입{M.quad = nextquad }
   (1) E →E1 or ME2
   (2) E →E1 and ME2
   (3) E →not E1                           E2 코드의
              처음문장번호   (4) E →(E1)
   (5) E →id
   (6) E →id1 relop id2
   (7) E →ε
```

### PDF 49쪽

[원본 PDF 49쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=49)

<details>
<summary>49쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 49쪽](materials/lecture-pages/lecture-14/page-049.jpg)

</details>

```text
부울식의3 주소코드생성             구문지시적변환

   (1) E → E1 or ME2 { backpatch(E1.falselist, M.quad);
                 E.truelist :＝merge(E1.truelist, E2.truelist);
                  E.falselist :＝E2.falselist }                    E1.falselist 의
                                       목표가M.quad
   E1 or E2  (2                                                              E1.truelist 와
                                  결합  10  if E1 goto - E1.truelist                    E2.truelist
  11 goto 12

  12  if E2 goto - E2.truelist
  13 goto- E2.falselist
```

### PDF 50쪽

[원본 PDF 50쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=50)

<details>
<summary>50쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 50쪽](materials/lecture-pages/lecture-14/page-050.jpg)

</details>

```text
부울식의3 주소코드생성             구문지시적변환

   (2) E → E1 and ME2 {backpatch(E1.truelist, M.quad);
                  E.truelist :＝E2.truelist;
                  E.falselist :＝merge(E1.falselist, E2.falselist) }

                                    와   E1 and E2                                                 E1.falselist
                                                                     E2.falselist 결합
  10  if E1 goto 12
  11 goto -E1.falselist
  12  if E2 goto - E2.truelist
  13 goto- E2.falselist
```

### PDF 51쪽

[원본 PDF 51쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=51)

<details>
<summary>51쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 51쪽](materials/lecture-pages/lecture-14/page-051.jpg)

</details>

```text
부울식의3 주소코드생성             구문지시적변환

                                       의   (1) E → E1 or ME2 { backpatch(E1.falselist, M.quad);       E1.falselist
                 E.truelist :＝merge(E1.truelist, E2.truelist); 목표가M.quad
                  E.falselist :＝E2.falselist }                                                               E1.truelist 와
                                                               E2.truelist 결합
   (2) E → E1 and ME2 {backpatch(E1.truelist, M.quad);
                  E.truelist :＝E2.truelist;
                  E.falselist :＝merge(E1.falselist, E2.falselist) }
                                                               E1.falselist 와
   (3) E →not E1 {E.truelist :＝E1.falselist;           결합                                                               E2.falselist
                     E.falselist :＝E1.truelist }

   (4) E →(E1) {E.truelist :＝E1.truelist;
                    E.falselist :＝E1.falselist }
```

### PDF 52쪽

[원본 PDF 52쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=52)

<details>
<summary>52쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 52쪽](materials/lecture-pages/lecture-14/page-052.jpg)

</details>

```text
부울식의3 주소코드생성             구문지시적변환

   (5) E →id1 relop id2
        { E.truelist :＝makelist(nextquad);         nextquad 레이블에
                               문장을만든다.           E.falselist :＝makelist(nextquad ＋1);
          emit(`if' id1.palce relop id2.place `goto-')
         emit(`goto-')}
   (6) E →id
        {E.truelist :＝Makelist(nextquad);
         E.falselist :＝Makelist(nextquad ＋1);
         emit(`if' id.place `goto-')
        emit(`goto-')

   (7) M →ε{M.quad :＝nextquad}
```

### PDF 53쪽

[원본 PDF 53쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=53)

<details>
<summary>53쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 53쪽](materials/lecture-pages/lecture-14/page-053.jpg)

</details>

```text
A < B or C < D and F < G           부울식의3 주소코드생성

                                                 Nextquad={100}

  100  if A < B goto-
  101 goto-
(5)    relop  102id1 if C < Did2goto-
     { E.truelist :＝makelist(nextquad);  100
  103 goto-
        E.falselist :＝makelist(nextquad ＋1);  101
  104  if F < G goto-
       emit(`if' id1.palce relop id2.place `goto-')
  105 goto-      emit(`goto-')}
                                                       E1.t={100}
                                                       E1.f={101}
```

### PDF 54쪽

[원본 PDF 54쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=54)

<details>
<summary>54쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 54쪽](materials/lecture-pages/lecture-14/page-054.jpg)

</details>

```text
A < B or C < D and F < G           부울식의3 주소코드생성

  E1   or    E2                                                 Nextquad={102}

                                            M.quad = nextquad   100  if A < B goto- merge(100, E2.truelist)
                                                ={102}
   101 goto 102
(1)   or     {                    M.quad);  E1.falselist 의   102E1   if ME2C < D backpatch(E1.falselist,goto 104                                          목표가M.quad
    E.truelist :＝merge(E1.truelist, E2.truelist);   103 goto-
     E.falselist :＝E2.falselist}                                100


                                                       E1.t={100}
                                                       E1.f={101}
```

### PDF 55쪽

[원본 PDF 55쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=55)

<details>
<summary>55쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 55쪽](materials/lecture-pages/lecture-14/page-055.jpg)

</details>

```text
A < B or C < D and F < G           부울식의3 주소코드생성
           E1   and    E2                                                 Nextquad={102}

  100  if A < B goto-
  101 goto 102

  102  if C < D goto-

  103 goto-
   (5) id1 relop id2  104  if F < G goto-
        { E.truelist :＝makelist(nextquad); 102
  105 goto-           E.falselist :＝makelist(nextquad ＋1); 103
                                                       E1.t={102}
          emit(`if' id1.palce relop id2.place `goto-')                                                       E1.f={103}
         emit(`goto-')}
```

### PDF 56쪽

[원본 PDF 56쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=56)

<details>
<summary>56쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 56쪽](materials/lecture-pages/lecture-14/page-056.jpg)

</details>

```text
A < B or C < D and F < G             E1.truelist 의
                          목표가M.quad
           E1   and    E2                                                 Nextquad={104}
 (2) E1 and ME2 {backpatch(E1.truelist, M.quad);
  100  if A < B goto-
                             103     E.truelist :＝E2.truelist;
  101E.falselistgoto 102:＝merge(E1.falselist, E2.falselist)}
                                           M.quad = nextquad  102  if C < D goto 104                                               ={104}
  103 goto-
   (5) id1 relop id2  104  if F < G goto-
         {E.truelist :＝makelist(nextquad);
  105 E.falselistgoto-  :＝makelist(nextquad ＋1);
                                                       E1.t={102}
           emit(`if' id1.palce relop id2.place `goto-')
                                                       E1.f={103}         emit(`goto-')}
```

### PDF 57쪽

[원본 PDF 57쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=57)

<details>
<summary>57쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 57쪽](materials/lecture-pages/lecture-14/page-057.jpg)

</details>

```text
A < B or C < D and F < G           부울식의3 주소코드생성
             E1   and    E2                                                   Nextquad={104}
  (2) E1 and ME2 {backpatch(E1.truelist, M.quad);
    100  if A < B goto-
                               103        105104   E.truelist :＝E2.truelist;
    101E.falselistgoto 102:＝merge(E1.falselist, E2.falselist)}
    102  if C < D goto 104

    103 goto-
                                                         E2.t={104}    104  if F < G goto-
                                                         E2.f={105}
    105 goto-
                                                         E1.t={102}
                                                         E1.f={103}
```

### PDF 58쪽

[원본 PDF 58쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=58)

<details>
<summary>58쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 58쪽](materials/lecture-pages/lecture-14/page-058.jpg)

</details>

```text
A < B or C < D and F < G           부울식의3 주소코드생성

  E1   or    E2
                                   merge(100, E2.truelist)
  100  if A < B goto-
  101 goto 102                                                E.t={100,104}
  102  if C < D goto 104                    True

  103 goto-

  104  if F < G goto-                          False
                                                 E.f={103,105}  105 goto-
```

### PDF 59쪽

[원본 PDF 59쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=59)

<details>
<summary>59쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 59쪽](materials/lecture-pages/lecture-14/page-059.jpg)

</details>

```text
A < B or C < D and F < G    파스트리                                      100  if A < B goto-
                                      101 goto 102
          E.t={100,104}
                                      102  if C< D goto 104          E.f={103,105}
                                      103 goto-
 E.t={100} or  M.quad={102}    E.t={104}                                      104  if F < G goto-
E.f={101}                     E.f={103,105}
                                      105 goto-
                  ℇ

   A < B    E.t={102} and M.quad={104}  E.t={104}
            E.f={103}                     E.f={105}


           C < D                  ℇ       F < G
```

### PDF 60쪽

[원본 PDF 60쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=60)

<details>
<summary>60쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 60쪽](materials/lecture-pages/lecture-14/page-060.jpg)

</details>

```text
치환문
```

### PDF 61쪽

[원본 PDF 61쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=61)

<details>
<summary>61쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 61쪽](materials/lecture-pages/lecture-14/page-061.jpg)

</details>

```text
치환문

   assignment statement
     A →id :＝E
     E → E ＋E┃E * E┃- E┃(E)┃id

   E의변환

    E.PLACE : 식의값을저장하는이름
    E.CODE : 식을계산하는일련의3-주소코드

   NEWTEMP( )는임시변수생성함수이다
```

### PDF 62쪽

[원본 PDF 62쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=62)

<details>
<summary>62쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 62쪽](materials/lecture-pages/lecture-14/page-062.jpg)

</details>

```text
치환문                           프로시저방법


   A →id :＝E
   E →E ＋E┃E ✽E┃- E┃(E)┃id

   (1) GEN(id.PLACE := E.PLACE)
   (2) GEN(E.PLACE := E(1).PLACE+E(2).PLACE)
   (3) GEN(E.PLACE := E(1).PLACE✽E(2).PLACE)
   (4) GEN(E.PLACE := -E(1).PLACE
   (5) None
   (6) None
```

### PDF 63쪽

[원본 PDF 63쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=63)

<details>
<summary>63쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 63쪽](materials/lecture-pages/lecture-14/page-063.jpg)

</details>

```text
A : = -B ✽( C + D )                     치환문

    입력      구문분석     의미분석     생성코드
    A := -B✽(C+D)
                               A
        := -B✽(C+D) id
                                 A-
        -B✽(C+D) id :=
                                  A--
         B✽(C+D) id := -
                                 A--B
          ✽(C+D) id := -id                                T1 := -B                                 A--B
          ✽(C+D) id := -E
                                    A-T1          ✽(C+D) id := E
                                    A-T1-            (C+D) id := E✽
                                    A-T1--            C+D) id := E✽(
                                   A-T1--C              +D) id := E✽(id
                                   A-T1--C              +D) id := E✽(E
                                   A-T1--C-               D) id := E✽(E+
                                  A-T1--C-D                     ) id := E✽(E+id
                                  A-T1--C-D                     ) id := E✽(E+E                            T2 := C + D                                     A-T1--T2                     ) id := E✽(E
                                     A-T1--T2                         id := E✽(E)
                                     A-T1-T2                         id := E✽E                               T3 := T1✽T2                                    A-T3                         id := E                           A := T3                               A
                A
```

### PDF 64쪽

[원본 PDF 64쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=64)

<details>
<summary>64쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 64쪽](materials/lecture-pages/lecture-14/page-064.jpg)

</details>

```text
요약

 1    기호표(Symbol Table)


 2   상수정의와의미분석의예


 3   중간언어종류


 4   계산기프로그램


 5   부울식


 6   치환문
```

### PDF 65쪽

[원본 PDF 65쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=65)

<details>
<summary>65쪽 원본 이미지</summary>

![컴파일러구성 14강 PDF 65쪽](materials/lecture-pages/lecture-14/page-065.jpg)

</details>

```text
다음시간안내

 15강학습내용


     1    코드최적화

     2    실행시간최적화

     3    기억장소최적화


     4    목적코드생성
```
