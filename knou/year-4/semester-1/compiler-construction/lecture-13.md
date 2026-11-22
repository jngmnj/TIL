# 13강. YACC와 Bison

- 과목: 컴파일러구성
- 원본: [강의 PDF](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf) · 56쪽
- 작성 방식: PDF 기반 핵심 정리 + 전체 페이지 변환

## 핵심 정리

LEX는 정규표현 기반 어휘분석기를, YACC는 문법규칙 기반 구문분석기를 만든다. 어휘분석기가 제공하는 토큰을 구문분석기가 사용한다.

yylex()를 통한 토큰 전달은 두 도구의 연동 구조를 설명하는 핵심이다.

## 복습 질문

1. LEX와 YACC의 역할 연결로 적절한 것은?
2. 다음 설명은 옳은가? 강의의 YACC는 내부에서 LEX가 생성한 yylex()를 호출해 토큰을 받을 수 있다.

<details>
<summary>정답과 해설</summary>

1. **LEX—어휘분석기, YACC—구문분석기** LEX는 정규표현 기반 어휘분석기를, YACC는 문법규칙 기반 구문분석기를 만든다. 어휘분석기가 제공하는 토큰을 구문분석기가 사용한다.
2. **O** yylex()를 통한 토큰 전달은 두 도구의 연동 구조를 설명하는 핵심이다.

</details>

## PDF 전체 강의 내용

아래는 원본의 모든 페이지를 순서대로 옮긴 자료입니다. 페이지별 이미지는 수식·도표·코드의 배치를 보존합니다. 변환 텍스트는 PDF 텍스트 추출 결과로 수식·표의 배치나 읽기 순서가 달라질 수 있습니다. 정확한 표기와 시각 정보는 각 페이지 이미지 또는 PDF를 확인하세요.

원본 PDF와 페이지 이미지는 `materials/` 아래에 있어 Git 추적에서 제외됩니다.

### PDF 1쪽

[원본 PDF 1쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=1)

<details>
<summary>1쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 1쪽](materials/lecture-pages/lecture-13/page-001.jpg)

</details>

```text
13강YACC와Bison
```

### PDF 2쪽

[원본 PDF 2쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=2)

<details>
<summary>2쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 2쪽](materials/lecture-pages/lecture-13/page-002.jpg)

</details>

```text
목차

 1   구문분석생성기YACC


 2    YACC 예제1


 3    YACC 예제2


 4    YACC 예제3


 5     Bison
```

### PDF 3쪽

[원본 PDF 3쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=3)

<details>
<summary>3쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 3쪽](materials/lecture-pages/lecture-13/page-003.jpg)

</details>

```text
구문분석생성기YACC
```

### PDF 4쪽

[원본 PDF 4쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=4)

<details>
<summary>4쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 4쪽](materials/lecture-pages/lecture-13/page-004.jpg)

</details>

```text
구문분석생성기


   구문분석기를자동으로
    생성하는도구

    YACC

    LALRGen
     Bison
```

### PDF 5쪽

[원본 PDF 5쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=5)

<details>
<summary>5쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 5쪽](materials/lecture-pages/lecture-13/page-005.jpg)

</details>

```text
YACC


      1975, 벨연구소의스티븐존슨(Stephen C.
     Johnson)이개발
      LALR(1) 파서생성기
     문법규칙에대한수행코드를C언어로
   기술할수있도록고안
     LEX 가생성한어휘분석기yylex()를
    내부적으로호출한다.
```

### PDF 6쪽

[원본 PDF 6쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=6)

<details>
<summary>6쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 6쪽](materials/lecture-pages/lecture-13/page-006.jpg)

</details>

```text
LEX와YACC

       정규표현     문법규칙
              +             +
       수행코드     수행코드


           LEX        YACC


              토큰
    S.P  어휘분석기   구문분석기   파스트리
                               yytab.c                    tt.c
```

### PDF 7쪽

[원본 PDF 7쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=7)

<details>
<summary>7쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 7쪽](materials/lecture-pages/lecture-13/page-007.jpg)

</details>

```text
실행방법

   LEX명세              LEX           tt.c
        (tt.l)



                      # include tt.c



           YACC명세
                         YACC       yytab.c                     (tt.y)
```

### PDF 8쪽

[원본 PDF 8쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=8)

<details>
<summary>8쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 8쪽](materials/lecture-pages/lecture-13/page-008.jpg)

</details>

```text
YACC 입력명세서

                  토큰이나구문분석기에 형식                  사용할타입을선언

           { 선언부분}
                 문법규칙을정의하고
    %%                 수행코드를기술한다
           { 규칙부분}
                     토큰을읽고문법규칙대로    %%                            파싱한다(C)
           { 사용자부프로그램}
```

### PDF 9쪽

[원본 PDF 9쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=9)

<details>
<summary>9쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 9쪽](materials/lecture-pages/lecture-13/page-009.jpg)

</details>

```text
PC에서실행방법

     C > pcl32 -i tt.l

                 (tt.c : 어휘분석기생성과정)

     C > pcynt -v -c tt.y

         -v (yy.lrt : 파싱테이블생성)

          -c (yytab.c : 구문분석기생성)

      yytab.c       yytab.exe
          (C 컴파일러)
```

### PDF 10쪽

[원본 PDF 10쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=10)

<details>
<summary>10쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 10쪽](materials/lecture-pages/lecture-13/page-010.jpg)

</details>

```text
PC에서실행방법

        C > PCL32 -i tt.l

                       (tt.c : 어휘분석기생성과정)                   pcl32 -i tt.l

        C > PCYNT -v -c tt.y
                   pcynt -v -c tt.y
              -v (yy.lrt : 파싱테이블생성)

              -c (yytab.c : 구문분석기생성)
           yytab.c => yytab.exe
        (C 컴파일러, 터보C, 비주얼C++)
```

### PDF 11쪽

[원본 PDF 11쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=11)

<details>
<summary>11쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 11쪽](materials/lecture-pages/lecture-13/page-011.jpg)

</details>

```text
YACC 예제1
```

### PDF 12쪽

[원본 PDF 12쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=12)

<details>
<summary>12쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 12쪽](materials/lecture-pages/lecture-13/page-012.jpg)

</details>

```text
YACC 예1                교재5.2.7 LALR 구문분석

           S L = R
           S R
            L ✽R
            L id
           R L
```

### PDF 13쪽

[원본 PDF 13쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=13)

<details>
<summary>13쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 13쪽](materials/lecture-pages/lecture-13/page-013.jpg)

</details>

```text
LEX 입력                   파일: tt.l


          % {
                      토큰정의규칙
                  #include “yytab.h”
             %}
1) S L=R          %%
2) S R                  [a-zA-Z][a-zA-Z0-9]*     return(id);
                    “=”                 return(yytext[0]);3) L ✽R
                      “*”                 return(yytext[0]);
4) L id                       “id”                 return(yytext[0]);
                      [ \n\t\b] ;5) R L
```

### PDF 14쪽

[원본 PDF 14쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=14)

<details>
<summary>14쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 14쪽](materials/lecture-pages/lecture-13/page-014.jpg)

</details>

```text
YACC 입력                  파일: tt.y

    형식

                { 선언부분}
       %%

                { 규칙부분}

       %%

                { 사용자부프로그램}
```

### PDF 15쪽

[원본 PDF 15쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=15)

<details>
<summary>15쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 15쪽](materials/lecture-pages/lecture-13/page-015.jpg)

</details>

```text
YACC 입력                  파일: tt.y

    형식

                { 선언부분}
         %%%{
                  #ifdef YYDEBUG
                 extern int yydebug;                { 규칙부분}    구문분석도중에
                      yydebug=1;                       어휘분석기호출
                 #endif       %%
                #include “tt.c”    // 어휘분석기
            %}  { 사용자부프로그램}
         %%
```

### PDF 16쪽

[원본 PDF 16쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=16)

<details>
<summary>16쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 16쪽](materials/lecture-pages/lecture-13/page-016.jpg)

</details>

```text
YACC 입력                  파일: tt.y

     형식
                              S   : L ‘=’ R
                 { 선언부분}
                     ┃ R;
1) S L=R  %%                                  L    : ‘✽’ R
2) S R                 ┃ ‘id’ ;                 { 규칙부분}
                             R   : L ;3) L ✽R       %%
4) L id
                    %%                 { 사용자부프로그램}
5) R L
```

### PDF 17쪽

[원본 PDF 17쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=17)

<details>
<summary>17쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 17쪽](materials/lecture-pages/lecture-13/page-017.jpg)

</details>

```text
YACC 입력                  파일: tt.y  파일: tt.y
                                main()
                                       {                              파싱수행함수호출
    형식                                      yyparse();
                                            printf(“ the parsing complete\n”);
                { 선언부분}}
                                     yyerror()
                                       {       %%
                                       printf(“syntax error \n”);
                                          exit(0);                { 규칙부분}
                                       }
       %%

                { 사용자부프로그램}
```

### PDF 18쪽

[원본 PDF 18쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=18)

<details>
<summary>18쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 18쪽](materials/lecture-pages/lecture-13/page-018.jpg)

</details>

```text
PC에서실행방법

     C > pcl32 -i tt.l

                  (tt.c : 어휘분석기생성과정)

     C > pcynt -v -c tt.y

          -v (yy.lrt : 파싱테이블생성)

           -c (yytab.c : 구문분석기생성)

      yytab.c       yytab.exe
          (C 컴파일러)
```

### PDF 19쪽

[원본 PDF 19쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=19)

<details>
<summary>19쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 19쪽](materials/lecture-pages/lecture-13/page-019.jpg)

</details>

```text
결과비교

           구문분석기의행동       GOTO 함수      상
      태          ＝   ✽     id    $    S    R     L
          0         S4   S5         1    3    2
          1                      acc
          2   S6              R5
          3                   R2
          4         S4   S5               7    8
          5   R4              R4
          6         S4   S5               9    8
          7   R3              R3
          8   R5              R5
          9                   R1
```

### PDF 20쪽

[원본 PDF 20쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=20)

<details>
<summary>20쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 20쪽](materials/lecture-pages/lecture-13/page-020.jpg)

</details>

```text
결과비교                         파일: yy.lrt

           구문분석기의행동       GOTO 함수      상              +-------------  STATE 0  ---------
      태             +＝CONFLICTS:✽     id    $    S    R     L
          0  + RULES:S4   S5         1    3    2
               $accept : ^S $end          1                      acc
          2   S6              R5             + ACTIONS AND GOTOS:
          3                   R2
               ✽: shift & new state 4          4         S4   S5               7    8
                         id : shift & new state 5
          5   R4              R4                                      : error
          6         S4   S5               9    8
                  S : goto state 1          7   R3              R3
                    L : goto state 2          8   R5              R5
                  R : goto state 3
          9                   R1
```

### PDF 21쪽

[원본 PDF 21쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=21)

<details>
<summary>21쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 21쪽](materials/lecture-pages/lecture-13/page-021.jpg)

</details>

```text
결과비교                         파일: yy.lrt

           구문분석기의행동       GOTO 함수      상
      태          ＝   ✽     id    $    S    R     L
          0         S4   S5         1    3    2
          1                      acc
          ✽: shift & new state 4          2   S6              R5
          3        id : shift &R2new state 5
          4         S4   S5               7    8
          5   R4              R4
                 S : goto state 1          6         S4   S5               9    8
          7   R3              R3                   L : goto state 2
          8   R5              R5
                 R : goto state 3
          9                   R1                                                                                                                                              .
```

### PDF 22쪽

[원본 PDF 22쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=22)

<details>
<summary>22쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 22쪽](materials/lecture-pages/lecture-13/page-022.jpg)

</details>

```text
Data3   Ab23 = ✽bB3ts                    PC 실습과정

                                   1) S L=R        S L = R
                                   2) S R       L = L
                                   3) L ✽R
       L = ✽R
                                   4) L id
       L = ✽L                                   5) R L
       L = ✽id
        id = ✽id
Complete        Ab23 = ✽bB3ts
```

### PDF 23쪽

[원본 PDF 23쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=23)

<details>
<summary>23쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 23쪽](materials/lecture-pages/lecture-13/page-023.jpg)

</details>

```text
Data4    ✽atA=✽Bcdf                     PC 실습과정
         S L = R                                   1) S L=R
        L = L                                   2) S R
        L = ✽R            3) L ✽R
        L = ✽L             4) L id
        L = ✽id            5) R L
       ✽R = ✽id
         ✽id = ✽id
Complete
          ✽atA=✽Bcdf
```

### PDF 24쪽

[원본 PDF 24쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=24)

<details>
<summary>24쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 24쪽](materials/lecture-pages/lecture-13/page-024.jpg)

</details>

```text
Data5   ✽✽A123 =✽✽✽✽Abc              PC 실습과정
         S L = R                                   1) S L=R
        L = L              2) S R
       ✽R = ✽R          3) L ✽R
       ✽L = ✽L           4) L id
        ✽✽R = ✽✽R        5) R L
        ✽✽R = ✽✽✽R
        ✽✽L = ✽✽✽✽R
         ✽✽id = ✽✽✽✽idComplete
          ✽✽A123 =✽✽✽✽Abc
```

### PDF 25쪽

[원본 PDF 25쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=25)

<details>
<summary>25쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 25쪽](materials/lecture-pages/lecture-13/page-025.jpg)

</details>

```text
Data6  A=ABC✽B                          PC 실습과정

                                   1) S L=R
         S L = R
                                   2) S R
       L = L
                                   3) L ✽R
       L = ✽R
                                   4) L id
       L = ✽L
                                   5) R L
       L = ✽L
       L = ✽id
 Syntax        A=ABC✽B
 error!                                                                                   .
```

### PDF 26쪽

[원본 PDF 26쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=26)

<details>
<summary>26쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 26쪽](materials/lecture-pages/lecture-13/page-026.jpg)

</details>

```text
실습과정동영상예제1
```

### PDF 27쪽

[원본 PDF 27쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=27)

<details>
<summary>27쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 27쪽](materials/lecture-pages/lecture-13/page-027.jpg)

</details>

```text
YACC 예제2
```

### PDF 28쪽

[원본 PDF 28쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=28)

<details>
<summary>28쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 28쪽](materials/lecture-pages/lecture-13/page-028.jpg)

</details>

```text
YACC 예2                교재5.2.5 SLR 구문분석

            E E + T
            E T
            T T ✽F
            T F
             F (E)
             F id
```

### PDF 29쪽

[원본 PDF 29쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=29)

<details>
<summary>29쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 29쪽](materials/lecture-pages/lecture-13/page-029.jpg)

</details>

```text
LEX 입력                   파일: tt2.l

       % {
             #include “yytab.h”
                   토큰정의규칙         %}

       %%
E E ＋T              [a-zA-Z][a-zA-Z0-9]*     return(id);
E T                 “(”                 return(yytext[0]);
T T ✽F                 “*”                 return(yytext[0]);
T F                 “)”                 return(yytext[0]);
F (E)        “+”                 return(yytext[0]);
                 “id”                 return(yytext[0]);F id
                 [ \n\t\b] ;
```

### PDF 30쪽

[원본 PDF 30쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=30)

<details>
<summary>30쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 30쪽](materials/lecture-pages/lecture-13/page-030.jpg)

</details>

```text
YACC 입력                  파일: tt2.y

    형식

                { 선언부분}

        % {       %%
                  #ifdef YYDEBUG         구문분석도중에
                          어휘분석기호출                extern int yydebug; yydebug=1;                { 규칙부분}
                 #endif
                #include%%  “tt2.c” /✽어휘분석기✽/
            %}
                { 사용자부프로그램}         %%
```

### PDF 31쪽

[원본 PDF 31쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=31)

<details>
<summary>31쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 31쪽](materials/lecture-pages/lecture-13/page-031.jpg)

</details>

```text
YACC 입력                  파일: tt2.y

    형식
                           E  : E ‘+’ T
                { 선언부분}                   ┃ T;
       %%E E ＋T                          T   : T ‘✽’ F
E T                { 규칙부분}       ┃ F;
T T ✽F
                             F   : ‘(’ E ‘)’       %%T F
F (E)                 ┃ ‘id’;                { 사용자부프로그램}
F id                  %%
```

### PDF 32쪽

[원본 PDF 32쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=32)

<details>
<summary>32쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 32쪽](materials/lecture-pages/lecture-13/page-032.jpg)

</details>

```text
YACC 입력                  파일: tt.y  파일: tt.y
                                main()
                                       {                              파싱수행함수호출
    형식                                      yyparse();
                                            printf(“ the parsing complete\n”);
                { 선언부분}}
                                     yyerror()
                                       {       %%
                                       printf(“syntax error \n”);
                                          exit(0);                { 규칙부분}
                                       }
       %%

                { 사용자부프로그램}
```

### PDF 33쪽

[원본 PDF 33쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=33)

<details>
<summary>33쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 33쪽](materials/lecture-pages/lecture-13/page-033.jpg)

</details>

```text
PC에서실행방법

     C > pcl32 -i tt2.l

               (tt2.c : 어휘분석기생성과정)

     C > pcynt -v -c tt2.y

         -v (yy2.lrt : 파싱테이블생성)

          -c (yytab2.c : 구문분석기생성)

      yytab2.c       yytab2.exe
          (C 컴파일러)
```

### PDF 34쪽

[원본 PDF 34쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=34)

<details>
<summary>34쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 34쪽](materials/lecture-pages/lecture-13/page-034.jpg)

</details>

```text
결과비교                         파일: yy2.lrt

      상      구문분석기의행동         GOTO 함수
      태    id   +  ✽     (     )    $   E   T    F
          0   S5            S4            1    2    3
          1        S6
          2          r2   S7         r2    r2
          3          r4    r4         r4    r4
          4   S5            S4            8    2    3
          5          r6    r6         r6    r6
          6   S5            S4                 9    3
          7   S5            S4                     10
          8        S6           S11
          9          r1   S7         r1    r1
         10         r3    r3         r3    r3
         11         r5    r5         r5    r5
```

### PDF 35쪽

[원본 PDF 35쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=35)

<details>
<summary>35쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 35쪽](materials/lecture-pages/lecture-13/page-035.jpg)

</details>

```text
결과비교                         파일: yy2.lrt

      상 -*-=-*-=-*-=-*-=-*-구문분석기의행동LALR PARSING TABLE -*-=-*-=-*-=-*-=-*-GOTO 함수
               +---------------------- STATE 0 ----------------------+      태    id   +  ✽     (     )    $   E   T    F
          0   S5            S4            1    2    3                              + CONFLICTS:
          1        S6                                + RULES:
          2          r2   S7  $acceptr2: ^E $endr2
          3          r4    r4         r4    r4
                          + ACTIONS AND GOTOS:          4   S5            S4            8    2    3
          5          r6    r6         r6    r6
                                       ( : shift & new state 4
          6   S5            S4                 9    3
                                         id : shift & new state 5
          7   S5            S4                     10
                                                                       : error
          8        S6           S11
          9          r1   S7    E : gotor1 stater11
         10         r3    r3    T : gotor3 stater32
         11         r5    r5     F : gotor5 stater53
```

### PDF 36쪽

[원본 PDF 36쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=36)

<details>
<summary>36쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 36쪽](materials/lecture-pages/lecture-13/page-036.jpg)

</details>

```text
결과비교                         파일: yy2.lrt

      상      구문분석기의행동         GOTO 함수
      태    id   +  ✽     (     )    $   E   T    F
          0   S5            S4            1    2    3
          1        S6
                          ( : shift & new state 4          2          r2   S7         r2    r2
          3          r4    r4  id : shiftr4 &r4new state 5
          4   S5            S4            8    2    3
          5          r6    r6         r6    r6
          6   S5            S4                 9    3                    E : goto state 1
          7   S5            S4                     10
          8        S6           S11                   T : goto state 2
          9          r1   S7         r1    r1
                     F : goto state 3         10         r3    r3         r3    r3
         11
```

### PDF 37쪽

[원본 PDF 37쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=37)

<details>
<summary>37쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 37쪽](materials/lecture-pages/lecture-13/page-037.jpg)

</details>

```text
결과비교                         파일: yy2.lrt

           구문분석기의행동       GOTO 함수      상
      태          ＝   ＊     id    $    S    R     L
          0   +-------------S4   S5 STATE 2  ---------1    3    2
             + CONFLICTS:          1                      acc
             + RULES:          2   S6              R5
                  E : T^ (rule 2)
          3                   R2
                  T : T^✽F
          4         S4   S5               7    8
          5  +R4ACTIONS AND GOTOS:R4
          6      ✽:S4 shiftS5& new state 7    9    8
                                       : reduce by rule 2          7   R3              R3
          8   R5              R5
          9                   R1
```

### PDF 38쪽

[원본 PDF 38쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=38)

<details>
<summary>38쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 38쪽](materials/lecture-pages/lecture-13/page-038.jpg)

</details>

```text
상     구문분석기의행동        GOTO 함수
태    id   +  ✽    (     )   $   E   T   F
 0   S5           S4           1   2   3
 1       S6
                                      E E ＋T 2         r2  S7        r2   r2
 3         r4   r4        r4   r4           E T
 4   S5           S4           8   2   3                                     T T ✽F
 5         r6   r6        r6   r6   E : T^ (rule 2)                                     T F 6   S5           S4                9   3
 7   S5           S4                   10                                         F (E)
   * : shift & new state 7 8       S6          S11
                                         F id
 9     : reducedr1  S7 by ruler12  r1
10        r3   r3        r3   r3
11        r5   r5        r5   r5
```

### PDF 39쪽

[원본 PDF 39쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=39)

<details>
<summary>39쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 39쪽](materials/lecture-pages/lecture-13/page-039.jpg)

</details>

```text
Data7  Ab7 + id ✽ ty                       PC 실습과정
                                E E ＋T
                                E T       E E + T
                              T T ✽F
      E + T ✽F                              T F
                                  F (E)      E + F ✽F
                                  F id
      F + F ✽F
       id + id ✽id
Complete Ab7 + id ✽ty
```

### PDF 40쪽

[원본 PDF 40쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=40)

<details>
<summary>40쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 40쪽](materials/lecture-pages/lecture-13/page-040.jpg)

</details>

```text
Data8  Ab7+(id✽ty)✽(ay+tt)                PC 실습과정
                                E E ＋T
       E E + T                                E T
                              T T ✽F                   :
                              T F
     F + F ✽F                                  F (E)
                                  F id     F + (E) ✽(E)
     F + (F✽F) ✽(F+F)
       id + (id✽id)✽(id+id)
Complete
        Ab7+(id✽ty)✽(ay+tt)
```

### PDF 41쪽

[원본 PDF 41쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=41)

<details>
<summary>41쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 41쪽](materials/lecture-pages/lecture-13/page-041.jpg)

</details>

```text
YACC 예제3
```

### PDF 42쪽

[원본 PDF 42쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=42)

<details>
<summary>42쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 42쪽](materials/lecture-pages/lecture-13/page-042.jpg)

</details>

```text
YACC 예3                교재5.2.6 CLR 구문분석

     S CC

    C cC

    C d
```

### PDF 43쪽

[원본 PDF 43쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=43)

<details>
<summary>43쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 43쪽](materials/lecture-pages/lecture-13/page-043.jpg)

</details>

```text
LEX 입력                   파일: tt3.l


        % {
               #include “yytab.h”
           %}
                     토큰정의규칙        %%
S CC
C cC       “c”            return(yytext[0]);
               “d”            return(yytext[0]);C d
                 [ \n\t\b]     ;
```

### PDF 44쪽

[원본 PDF 44쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=44)

<details>
<summary>44쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 44쪽](materials/lecture-pages/lecture-13/page-044.jpg)

</details>

```text
YACC 입력                  파일: tt3.y

    형식

                { 선언부분}

        % {       %%
                  #ifdef YYDEBUG         구문분석도중에
                          어휘분석기호출                extern int yydebug; yydebug=1;                { 규칙부분}
                 #endif
                #include%%  “tt3.c” /✽어휘분석기✽/
            %}
         %% { 사용자부프로그램}
```

### PDF 45쪽

[원본 PDF 45쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=45)

<details>
<summary>45쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 45쪽](materials/lecture-pages/lecture-13/page-045.jpg)

</details>

```text
YACC 입력                  파일: tt3.y

    형식

                { 선언부분}                          S   : CC;
       %%                        C   : ‘c’C
                { 규칙부분}S CC               ┃ ‘d’;
C cC   %%
                 %%C d                { 사용자부프로그램}
```

### PDF 46쪽

[원본 PDF 46쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=46)

<details>
<summary>46쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 46쪽](materials/lecture-pages/lecture-13/page-046.jpg)

</details>

```text
YACC 입력                  파일: tt.y  파일: tt.y
                                main()
                                       {                              파싱수행함수호출
    형식                                      yyparse();
                                            printf(“ the parsing complete\n”);
                { 선언부분}}
                                     yyerror()
                                       {       %%
                                       printf(“syntax error \n”);
                                          exit(0);                { 규칙부분}
                                       }
       %%

                { 사용자부프로그램}
```

### PDF 47쪽

[원본 PDF 47쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=47)

<details>
<summary>47쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 47쪽](materials/lecture-pages/lecture-13/page-047.jpg)

</details>

```text
결과비교

            구문분석기의행동      GOTO 함수       상
       태                     c      d      $      S     C
           0     S3     S4             1      2
           1                      acc
           2     S6     S7                    5
           3     S3     S4                    8
           4       r3       r3
           5                        r1
           6     S6     S7                    9
           7                        r3
           8       r2       r2
           9                        r2
```

### PDF 48쪽

[원본 PDF 48쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=48)

<details>
<summary>48쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 48쪽](materials/lecture-pages/lecture-13/page-048.jpg)

</details>

```text
결과비교                         파일: yy3.lrt

            구문분석기의행동      GOTO 함수       상                -*-=-*-=-*-=-*-=-*- LALR PARSING TABLE -*-=-*-=-*-=-*-
       태+---------------------- STATE 0 --------------------                     c      d      $      S     C
               + CONFLICTS:           0     S3     S4             1      2
           1+ RULES:                 acc
           2  $acceptS6: ^E $end S7                    5
           3     S3     S4                    8               + ACTIONS AND GOTOS:
           4       r3       r3
                        c : shift & new state 3
           5                        r1                    d : shift & new state 4
           6          : errorS6     S7                    9
           7                        r3                    S : goto state 1
           8    C : gotor2 state 2 r2
```

### PDF 49쪽

[원본 PDF 49쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=49)

<details>
<summary>49쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 49쪽](materials/lecture-pages/lecture-13/page-049.jpg)

</details>

```text
결과비교                         파일: yy3.lrt

            구문분석기의행동      GOTO 함수       상
       태                     c      d      $      S     C
           0     S3     S4             1      2
           1                      acc
                   c : shift & new state 3           2     S6     S7                    5
           3     S3 d : shiftS4 & new state 4    8
           4       r3       r3
           5                        r1
                S : goto state 1
           6     S6     S7                    9
           7      C : goto stater3 2
           8       r2       r2
           9                        r2
```

### PDF 50쪽

[원본 PDF 50쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=50)

<details>
<summary>50쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 50쪽](materials/lecture-pages/lecture-13/page-050.jpg)

</details>

```text
Data9  dcd                                PC 실습과정

       S CC
                                S CC
       CcC                              C cC
                              C d       Ccd
       dcd


Complete
```

### PDF 51쪽

[원본 PDF 51쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=51)

<details>
<summary>51쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 51쪽](materials/lecture-pages/lecture-13/page-051.jpg)

</details>

```text
Data10   ccdcccd                          PC 실습과정

       S CC
       CcC              S CC
       CccC            C cC
                              C d        CcccC
        Ccccd
        cCcccd
        ccCcccd
Complete        ccdcccd
```

### PDF 52쪽

[원본 PDF 52쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=52)

<details>
<summary>52쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 52쪽](materials/lecture-pages/lecture-13/page-052.jpg)

</details>

```text
3실습과정동영상예제2,
```

### PDF 53쪽

[원본 PDF 53쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=53)

<details>
<summary>53쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 53쪽](materials/lecture-pages/lecture-13/page-053.jpg)

</details>

```text
Bison
```

### PDF 54쪽

[원본 PDF 54쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=54)

<details>
<summary>54쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 54쪽](materials/lecture-pages/lecture-13/page-054.jpg)

</details>

```text
Bison


GNU Bison 무료소프트웨어LALR(1)구문분석기생성기
YACC에서사용한tt.l 파일과tt.y 파일을그대로사용할수
  있다.
사용법교재와워크북에설명
다운로드
   http://gnuwin32.sourceforge.net/packages/bison.htm
```

### PDF 55쪽

[원본 PDF 55쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=55)

<details>
<summary>55쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 55쪽](materials/lecture-pages/lecture-13/page-055.jpg)

</details>

```text
요약

 1   구문분석생성기YACC


 2    YACC 예제1


 3    YACC 예제2


 4    YACC 예제3


 5     Bison
```

### PDF 56쪽

[원본 PDF 56쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=56)

<details>
<summary>56쪽 원본 이미지</summary>

![컴파일러구성 13강 PDF 56쪽](materials/lecture-pages/lecture-13/page-056.jpg)

</details>

```text
다음시간안내

 14강학습내용


     1    의미분석

     2      기호표(Symbol Table)

     3    중간언어종류


     4    중간코드생성

     5     구문지시적변환
```
