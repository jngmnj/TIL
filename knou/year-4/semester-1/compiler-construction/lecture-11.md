# 11강. LALR 구문분석

- 과목: 컴파일러구성
- 원본: [강의 PDF](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf) · 67쪽
- 작성 방식: PDF 기반 핵심 정리 + 전체 페이지 변환

## 핵심 정리

LALR은 같은 핵심의 상태를 합쳐 표 크기를 줄인다. 예시에서 c,d와 $ lookahead가 합쳐진다. 모든 상태를 임의로 합치는 것은 아니다.

강의는 CLR의 lookahead 계산 부담과 파싱표 크기를 문제로 제시하고 LALR을 도입한다.

## 복습 질문

1. 같은 LR(0) 핵심을 가진 CLR 상태들을 합치면서 lookahead를 합집합으로 모으는 기법은?
2. 다음 설명은 옳은가? LALR은 CLR의 큰 파싱표를 효율화하려는 목적과 연결된다.

<details>
<summary>정답과 해설</summary>

1. **LALR 구문분석** LALR은 같은 핵심의 상태를 합쳐 표 크기를 줄인다. 예시에서 c,d와 $ lookahead가 합쳐진다. 모든 상태를 임의로 합치는 것은 아니다.
2. **O** 강의는 CLR의 lookahead 계산 부담과 파싱표 크기를 문제로 제시하고 LALR을 도입한다.

</details>

## PDF 전체 강의 내용

아래는 원본의 모든 페이지를 순서대로 옮긴 자료입니다. 페이지별 이미지는 수식·도표·코드의 배치를 보존합니다. 변환 텍스트는 PDF 텍스트 추출 결과로 수식·표의 배치나 읽기 순서가 달라질 수 있습니다. 정확한 표기와 시각 정보는 각 페이지 이미지 또는 PDF를 확인하세요.

원본 PDF와 페이지 이미지는 `materials/` 아래에 있어 Git 추적에서 제외됩니다.

### PDF 1쪽

[원본 PDF 1쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=1)

<details>
<summary>1쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 1쪽](materials/lecture-pages/lecture-11/page-001.jpg)

</details>

```text
11강LALR구문분석
```

### PDF 2쪽

[원본 PDF 2쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=2)

<details>
<summary>2쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 2쪽](materials/lecture-pages/lecture-11/page-002.jpg)

</details>

```text
목차

 1    CLR 파싱표의효율화


 2     Canonical Collection


 3    LALR 파싱표


 4    LR(0)항목의Lookahead


 5    LALR 구문분석
```

### PDF 3쪽

[원본 PDF 3쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=3)

<details>
<summary>3쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 3쪽](materials/lecture-pages/lecture-11/page-003.jpg)

</details>

```text
CLR 파싱표의효율화
```

### PDF 4쪽

[원본 PDF 4쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=4)

<details>
<summary>4쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 4쪽](materials/lecture-pages/lecture-11/page-004.jpg)

</details>

```text
Bottom-Up 구문분석


   Shift-reduce 구문분석

  단순순위구문분석            Shift, Reduce 해결, 핸들?

   SLR 구문분석        핸들결정, 충돌문제

  CLR구문분석         충돌문제해결, 파싱표크기

  LALR구문분석       파싱표효율화
```

### PDF 5쪽

[원본 PDF 5쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=5)

<details>
<summary>5쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 5쪽](materials/lecture-pages/lecture-11/page-005.jpg)

</details>

```text
I0                              I1
                                           구문분석기의행동 GOTO 함수              S                          상  [S′ㆍS, $]      [S′Sㆍ, $]                                          태
                                                                                    c    d   $   S   C  [S ㆍCC, $]d                                                                 0   S3   S4       1   2
  [C ㆍcC, c/d]         I2                           I5           1              acc                           C             C                                        2   S6   S7            5  [C ㆍd, c/d]      [S CㆍC, $]      [S CCㆍ, $]
                                                                 3   S3   S4            8
                  [C ㆍcC, $]                    4    r3   r3       c   I3           c                                        I6                                   c                                                                 5               r1                  [C ㆍd, $]
                                                                 6   S6   S7            9                                   [C cㆍC, $]   [C cㆍC, c/d]                                       c
                                                                 7               r3
   [C ㆍcC, c/d]                       [C ㆍcC, $]              d
                             d              8    r2   r2   [C ㆍd, c/d]                                                                 9                                                                                              r2                                  I7                [C ㆍd,                                             $]
                  [C dㆍ, $]            I9    C    I4     d              C                                       [C cCㆍ, $]  [C dㆍ, c/d]          I8
                       [C cCㆍ, c/d]

               CLR-GOTO 그래프
```

### PDF 6쪽

[원본 PDF 6쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=6)

<details>
<summary>6쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 6쪽](materials/lecture-pages/lecture-11/page-006.jpg)

</details>

```text
CLR 파싱표의단점

 Lookahead 계산시간이오래걸린다.
 SLR 보다파싱표의크기가커진다.
       • 모든항목마다lookahead 계산시간소요
       • 파싱표크기가커져서구문분석성능저하

            LALR 구문분석도입
```

### PDF 7쪽

[원본 PDF 7쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=7)

<details>
<summary>7쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 7쪽](materials/lecture-pages/lecture-11/page-007.jpg)

</details>

```text
CLR → LALR
              I0                               I1
                    S        [S′ㆍS, $]                        [S′Sㆍ, $]
         [S ㆍCC, $]     d
         [C ㆍcC, c/d]           I2                               I5                                 C                  C                             [S CㆍC, $]         [C ㆍd, c/d]                            [S CCㆍ, $]
                            [C ㆍcC, $]              c              I3            c                                          I6                                           c                            [C ㆍd, $]         [C cㆍC, c/d]                       [C cㆍC, $]                                                              c
         [C ㆍcC, c/d]                    d                    [C ㆍcC, $]                                    d
         [C ㆍd, c/d]                                               I7                 [C ㆍd, $]
                         [C dㆍ, $]            I9     C              I4      d                   C                                               [C cCㆍ, $]         [C dㆍ, c/d]            I8
                               [C cCㆍ, c/d]
```

### PDF 8쪽

[원본 PDF 8쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=8)

<details>
<summary>8쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 8쪽](materials/lecture-pages/lecture-11/page-008.jpg)

</details>

```text
CLR → LALR
              I0                               I1
                    S        [S′ㆍS, $]                        [S′Sㆍ, $]
         [S ㆍCC, $]     d
         [C ㆍcC, c/d]           I2                               I5                                 C                  C                             [S CㆍC, $]         [C ㆍd, c/d]                            [S CCㆍ, $]
                            [C ㆍcC, $]              c              I3            c                                          I6                                           c                            [C ㆍd, $]         [C cㆍC, c/d]                       [C cㆍC, $]                                                              c
         [C ㆍcC, c/d]                    d                    [C ㆍcC, $]                                    d
         [C ㆍd, c/d]                                               I7                 [C ㆍd, $]
                         [C dㆍ, $]            C              I4      d                   C
         [C dㆍ, c/d]           I89
                           [CcCㆍ, c/d/$]
          ∪      = {[C cCㆍ, c/d/$]}                         I8    I9 I89
```

### PDF 9쪽

[원본 PDF 9쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=9)

<details>
<summary>9쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 9쪽](materials/lecture-pages/lecture-11/page-009.jpg)

</details>

```text
CLR → LALR
              I0                               I1
                    S        [S′ㆍS, $]                        [S′Sㆍ, $]
         [S ㆍCC, $]     d
         [C ㆍcC, c/d]           I2                               I5                                 C                  C                             [S CㆍC, $]         [C ㆍd, c/d]                            [S CCㆍ, $]
                            [C ㆍcC, $]              c              I3            c                                          I6                                           c                            [C ㆍd, $]         [C cㆍC, c/d]                       [C cㆍC, $]                                                              c
         [C ㆍcC, c/d]                    d                    [C ㆍcC, $]                                    d
         [C ㆍd, c/d]                                          [C ㆍd, $]
                                          C            I47     d                   C
          [C dㆍ, c/d/$]          I89
                           [CcCㆍ, c/d/$]
          ∪      = {[C dㆍ, c/d/$]}                          I4    I7 I47
```

### PDF 10쪽

[원본 PDF 10쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=10)

<details>
<summary>10쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 10쪽](materials/lecture-pages/lecture-11/page-010.jpg)

</details>

```text
CLR → LALR                                             LR(1) 항목집합
              I0                               I1                          계산시간소요                    S        [S′ㆍS, $]                        [S′Sㆍ, $]
         [S ㆍCC, $]     d
         [C ㆍcC, c/d]           I2                               I5                                 C                  C                             [S CㆍC, $]         [C ㆍd, c/d]                            [S CCㆍ, $]
                            [C ㆍcC, $]              c            I36            c                        c                            [C ㆍd, $]
       [C cㆍC, c/d/$]
       [C ㆍcC, c/d/$]  d
       [C ㆍd, c/d/$]
                                         I3∪I6 I36            I47     d                   C            = {[C cㆍC, c/d/$],          [C dㆍ, c/d/$]          I89
                                   [C ㆍcC, c/d/$],                           [CcCㆍ, c/d/$]
                                   [C ㆍd, c/d/$]}
```

### PDF 11쪽

[원본 PDF 11쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=11)

<details>
<summary>11쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 11쪽](materials/lecture-pages/lecture-11/page-011.jpg)

</details>

```text
구문분석기의행동 GOTO 함수                             상  구문분석기의행동 GOTO 함수상                           태
태                                                       c    d   $   S   C
      c   d   $   S   C       0   S3  S4       1   2
0   S36 S47       1   2       1              acc
                                            2   S6  S7            5
1             acc                                            3   S3  S4            8
2   S36 S47           5       4    r3   r3
                                            5               r136  S36 S47          89
                                            6   S6  S7            947    r3   r3   r3
                                            7               r3
5               r1                                            8    r2   r2
89    r2   r2   r2                    9               r2

         LALR 파싱표                  CLR 파싱표
```

### PDF 12쪽

[원본 PDF 12쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=12)

<details>
<summary>12쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 12쪽](materials/lecture-pages/lecture-11/page-012.jpg)

</details>

```text
Canonical Collection
             (LALR)
```

### PDF 13쪽

[원본 PDF 13쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=13)

<details>
<summary>13쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 13쪽](materials/lecture-pages/lecture-11/page-013.jpg)

</details>

```text
LALR 파싱표작성방법

   1. CLR LALR : 시간이많이걸림 (LR(1) 항목집합)
   2.  LR(0) 항목집합에서

        •  Canonical collection구성 (SLR 과동일)
        •  Shift, GOTO 결정
        •  LR(0) Reduce 항목에서
       Lookahead 를구한다.
```

### PDF 14쪽

[원본 PDF 14쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=14)

<details>
<summary>14쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 14쪽](materials/lecture-pages/lecture-11/page-014.jpg)

</details>

```text
(예) LR(0) 항목으로LALR 파싱표작성

    증가문법
               0) S′ S
               1) S L=R
               2) S R
               3) L ✽R
               4) L id
               5) R L
```

### PDF 15쪽

[원본 PDF 15쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=15)

<details>
<summary>15쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 15쪽](materials/lecture-pages/lecture-11/page-015.jpg)

</details>

```text
I0 : closure ([S′→ㆍS])                                        LALR


                               S′ S           I0 ＝{ [S′→ㆍS],
                           S L = R             [S →ㆍL=R],
                           S R             [S →ㆍR],
                              L ✽R             [L →ㆍ✽R],
                              L id             [L →ㆍid],
                          R L            [R →ㆍL] }
```

### PDF 16쪽

[원본 PDF 16쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=16)

<details>
<summary>16쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 16쪽](materials/lecture-pages/lecture-11/page-016.jpg)

</details>

```text
Canonical collection(LR(0) 항목집합)                           LALR


           I0 : ＝{ [S′→ㆍS], [S →ㆍL=R], [S →ㆍR],
              [L →ㆍ✽R], [L →ㆍid], [R →ㆍL] }


      GOTO(I0, S) ＝I1 ＝{ [S′→ Sㆍ] }
      GOTO(I0, L) ＝I2 ＝{ [S → Lㆍ=R], [R → Lㆍ] }
      GOTO(I0, R) ＝I3 ＝{ [S → Rㆍ] }
      GOTO(I0,✽) ＝I4 ＝{ [L →✽ㆍR], [R →ㆍL],
                          [L →ㆍ✽R], [L →ㆍid] }
      GOTO(I0, id) ＝I5＝{ [L → idㆍ] }
```

### PDF 17쪽

[원본 PDF 17쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=17)

<details>
<summary>17쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 17쪽](materials/lecture-pages/lecture-11/page-017.jpg)

</details>

```text
Canonical collection(LR(0) 항목집합)                           LALR

      GOTO(I2, = ) ＝I6＝{ [S → L=ㆍR], [R →ㆍL],
                         [L →ㆍ✽R], [L → ㆍid] }



                                       1) S L=R
        I2 ＝{ [S →L·=R], [R →L·] }
                                       2) S R
                                       3) L ✽R
                                       4) L id
                                       5) R L
```

### PDF 18쪽

[원본 PDF 18쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=18)

<details>
<summary>18쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 18쪽](materials/lecture-pages/lecture-11/page-018.jpg)

</details>

```text
Canonical collection(LR(0) 항목집합)                           LALR

      GOTO(I2, = ) ＝I6＝{ [S → L=ㆍR], [R →ㆍL],
                         [L →ㆍ✽R], [L → ㆍid] }

      GOTO(I4, R) ＝I7 ＝{ [L → ✽Rㆍ] }

      GOTO(I4, L) ＝I8 ＝{ [R → Lㆍ] }

     GOTO(I4,✽) ＝I4
                                        I4 ＝{ [L →✽·R], [R →·L],
      GOTO(I4,id) ＝I5          [L →·✽R], [L →·id] ] }
```

### PDF 19쪽

[원본 PDF 19쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=19)

<details>
<summary>19쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 19쪽](materials/lecture-pages/lecture-11/page-019.jpg)

</details>

```text
Canonical collection(LR(0) 항목집합)                           LALR

      GOTO(I6, R) ＝I9 ＝{ [S → L=Rㆍ] }

      GOTO(I6, L) ＝I8

     GOTO(I6,✽) ＝I4

      GOTO(I6, id) ＝I5

     I6＝{ [S →L=·R], [R →·L],
          [L →·✽R], [L →·id] }
                                                                                   .
```

### PDF 20쪽

[원본 PDF 20쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=20)

<details>
<summary>20쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 20쪽](materials/lecture-pages/lecture-11/page-020.jpg)

</details>

```text
LALR 파싱표
```

### PDF 21쪽

[원본 PDF 21쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=21)

<details>
<summary>21쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 21쪽](materials/lecture-pages/lecture-11/page-021.jpg)

</details>

```text
S                                                           LALR 파싱표
                                                   I1
                   L
                      ＝                                                R                                                   I2                   I0
                                                                                      I6
                R
                                                    I3                      ✽
                                                      L                                       I4
                                R파
                 구문분석기의행동    I7   GOTO 함수          ✽   상싱
              태표                ＝  ✽  L id    $    S    R    L         id                                                                                      I8           ✽작                     0        S4   S5        1    3    2
성
                                                         id
                                                    I5
                                                                                        I9
```

### PDF 22쪽

[원본 PDF 22쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=22)

<details>
<summary>22쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 22쪽](materials/lecture-pages/lecture-11/page-022.jpg)

</details>

```text
S                                                   LALR 파싱표
                                      I1
           L
                 ＝                                         R                                      I2     I0                                                                        I6

          R        구문분석기의행동       GOTO 함수    상                                      I3                  ✽    태       ＝  ✽     id    $    S    R    L
                                               L
      0        S4   S5         1    3    2                          R
                                                                        I7      1     ✽
                                      I4      2   S6                              Lid                                                                        I8       ✽
                            id
                                                id
                                      I5
                                                                           I9
```

### PDF 23쪽

[원본 PDF 23쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=23)

<details>
<summary>23쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 23쪽](materials/lecture-pages/lecture-11/page-023.jpg)

</details>

```text
S         구문분석기의행동      GOTO 함수     상                                      I1
     태        ＝  ✽     id    $    S    R    L           L
                 ＝        0        S4   S5         1    3    2                                         R                                      I2     I0        1
                                                                        I6        2   S6
          R
        3                                      I3                  ✽
        4        S4   S5              7    8                                               L
                          R
                                                                        I7     ✽
                                      I4
                              Lid                                                                        I8       ✽
                            id
                                                id
                                      I5
                                                                           I9
```

### PDF 24쪽

[원본 PDF 24쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=24)

<details>
<summary>24쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 24쪽](materials/lecture-pages/lecture-11/page-024.jpg)

</details>

```text
S상   구문분석기의행동      GOTO 함수                 LALR 파싱표
                                                 I1태  ＝  ✽     id    $    S    R    L
                 L
0        S4   S5        1    3 ＝ 2                                               R                                                  I21              I0
6        S4   S5             9    8            I6
               R
                                                  I3                     ✽
                                                     L
                               R
                                                                                    I7         ✽
                                                  I4
                                    L        id                                                                                    I8          ✽
                                    id
                                                        id
                                                  I5
                                                                                      I9
```

### PDF 25쪽

[원본 PDF 25쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=25)

<details>
<summary>25쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 25쪽](materials/lecture-pages/lecture-11/page-025.jpg)

</details>

```text
I0           S     I1
    구문분석기의행동      GOTO 함수             LALR 파싱표상[S′ㆍS]               [S′Sㆍ]
태                                                                  I6 [S ㆍL=R]＝  ✽     id I2  $    S    R    L               L
                    ＝0 [S ㆍR] S4   S5 [S                Lㆍ=R]1    3   [S2L =ㆍR]  R
1                  [R Lㆍ]           [R ㆍL] [R ㆍL]
2   S6                      I3                    [L ㆍ✽R]  [L ㆍ✽R]             R
3                  [S Rㆍ]                                         [L ㆍid]  [L ㆍid]              ✽
4        S4   S5 I4             7    8                                                   L                                                                     I75                   [L ✽ㆍR]    R
                                         [L ✽Rㆍ]6        S4               S5 [R ㆍL]      9    8        ✽
                                                                     I87                     [L ㆍ✽R]     L     id                                      [R Lㆍ]8         ✽                     [L ㆍid]
9                                   I5              id                                    id
                     [L idㆍ]                  I9
                                       [S L=Rㆍ]
```

### PDF 26쪽

[원본 PDF 26쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=26)

<details>
<summary>26쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 26쪽](materials/lecture-pages/lecture-11/page-026.jpg)

</details>

```text
I0           S     I1
[S′ㆍS]                                              Reduce 항목               [S′Sㆍ]
                                                                   I6 [S ㆍL=R]             I2              L
                   ＝               Lㆍ=R]        [S L =ㆍR] [S ㆍR]          [S                                            R
                  [R Lㆍ]           [R ㆍL] [R ㆍL]
                                 I3                    [L ㆍ✽R] [L ㆍ✽R]            R
                   [S Rㆍ]                                        [L ㆍid] [L ㆍid]              ✽
                                 I4                                                  L                                                                   I7                    [L ✽ㆍR]    R
                                        [L ✽Rㆍ]       ✽     [R ㆍL]
                                                                   I8                    [L ㆍ✽R]     L   id                                     [R Lㆍ]
        ✽                    [L ㆍid]
                                 I5       id                                                   id
                    [L idㆍ]                  I9
                                      [S L=Rㆍ]                                                                     .
```

### PDF 27쪽

[원본 PDF 27쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=27)

<details>
<summary>27쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 27쪽](materials/lecture-pages/lecture-11/page-027.jpg)

</details>

```text
LR(0)항목의Lookahead
```

### PDF 28쪽

[원본 PDF 28쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=28)

<details>
<summary>28쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 28쪽](materials/lecture-pages/lecture-11/page-028.jpg)

</details>

```text
LR(0)항목의Lookahead 계산


   LA(P, [A →αㆍβ])
      ＝{a│a ∈FIRST(δ), S′⇒γAδ ⇒γαβδ }

       단, γα accesses P

      S′⇒ •γAδ ⇒ γ•Aδ ⇒ γα•βδ

   시작상태에서γα 만큼보고상태P로이동하였다.

   P에서α 만큼되돌아간상태에서A 의follow 기호
```

### PDF 29쪽

[원본 PDF 29쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=29)

<details>
<summary>29쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 29쪽](materials/lecture-pages/lecture-11/page-029.jpg)

</details>

```text
상태P에서LR(0)항목의Lookahead

   LA(P, [A →αㆍβ]) =
                             [B                           α1•Aα2])} ∪ ∪ ＝{FIRST(α2) LA(Q,
    Q  [B α1•Aα2]

    P 상태에서α 만큼되돌아간Q 상태에서
   •A 의follow 기호

    B           αㆍβ     α1•Aα2 α1     α2
           Q 상태           P 상태
```

### PDF 30쪽

[원본 PDF 30쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=30)

<details>
<summary>30쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 30쪽](materials/lecture-pages/lecture-11/page-030.jpg)

</details>

```text
I0                              I1                                    Lookahead            S
 [S′ㆍS]        [S′Sㆍ]
 [S ㆍL=R]               I2                                 I6              L
                   ＝                  [S Lㆍ=R]        [S L =ㆍR] [S ㆍR]                                            R
                  [R Lㆍ]          [R ㆍL] [R ㆍL]
 [L ㆍ✽R]                I3                    [L ㆍ✽R]            R
 [L ㆍid]          [S Rㆍ]                                        [L ㆍid]                   ✽
                                 I4                                                 L                                                                   I7                    [L ✽ㆍR]                            R
                                        [L ✽Rㆍ]                  [R ㆍL]       ✽
                                                                   I8                    [L ㆍ✽R]     L                                     [R Lㆍ]
        ✽   [L ㆍid]
                                 I5
             id                                    id
                    [L idㆍ]                 I9
                                      [S L=Rㆍ]
```

### PDF 31쪽

[원본 PDF 31쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=31)

<details>
<summary>31쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 31쪽](materials/lecture-pages/lecture-11/page-031.jpg)

</details>

```text
I0                        I1                           Lookahead
           S
              [S′Sㆍ][S′ㆍS]
                          I2 [S ㆍL=R]             L
               LA[S Lㆍ=R][S′ㆍS])={$} [S ㆍR]                  (I0,    ＝
               LA[R Lㆍ][S′Sㆍ])={$}                              (I1, [R ㆍL]
 [L ㆍ✽R]                          I3
           R [L ㆍid]                  [S Rㆍ]
```

### PDF 32쪽

[원본 PDF 32쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=32)

<details>
<summary>32쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 32쪽](materials/lecture-pages/lecture-11/page-032.jpg)

</details>

```text
I0                        I1                           Lookahead
           S
              [S′Sㆍ][S′ㆍS]
                          I2 [S ㆍL=R]             L
                  [S Lㆍ=R] [S ㆍR]             ＝
                  [R Lㆍ] [R ㆍL]
 [L ㆍ✽R]   LA   [R Lㆍ])         (I2,                          I3
   = FIRST(ε) LAR      [S ㆍR]) [L ㆍid]              (I0,                  [S Rㆍ]
   = LA    [S ㆍR])           (I0,
   = FIRST($) LA   [S′ㆍS])                          (I0,
   = {$}
```

### PDF 33쪽

[원본 PDF 33쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=33)

<details>
<summary>33쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 33쪽](materials/lecture-pages/lecture-11/page-033.jpg)

</details>

```text
I0                        I1                           Lookahead
           S
              [S′Sㆍ][S′ㆍS]
                          I2 [S ㆍL=R]             L
                  [S Lㆍ=R] [S ㆍR]             ＝
                  [R Lㆍ] [R ㆍL]
 [L ㆍ✽R]                          I3
           R [L ㆍid]                  [S Rㆍ]

    LA    [S Rㆍ])           (I3,
     = FIRST($)                LA(I0, [S′ㆍS])={$}
```

### PDF 34쪽

[원본 PDF 34쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=34)

<details>
<summary>34쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 34쪽](materials/lecture-pages/lecture-11/page-034.jpg)

</details>

```text
[S′ㆍS]                                             Lookahead
                        I2                       I6 [S ㆍL=R]            L
                ＝                 [S Lㆍ=R]      [S L =ㆍR] [S ㆍR]
                 [R Lㆍ]                                 [R ㆍL] [R ㆍL]
 [L ㆍ✽R]                         [L ㆍ✽R]
 [L ㆍid]                          [L ㆍid]                        I4       ✽
I0        LA    [L idㆍ])                   (I5,                  [L ✽ㆍR]
                 [R ㆍL]      ✽
                  [L ㆍ✽R]
       ✽                  [L ㆍid]
                                    id
                        I5     id           id                  [L idㆍ]
```

### PDF 35쪽

[원본 PDF 35쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=35)

<details>
<summary>35쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 35쪽](materials/lecture-pages/lecture-11/page-035.jpg)

</details>

```text
[S′ㆍS]                                             Lookahead
                        I2                       I6 [S ㆍL=R]            L
                ＝                 [S Lㆍ=R]      [S L =ㆍR] [S ㆍR]
                 [R Lㆍ]                                 [R ㆍL] [R ㆍL]
 [L ㆍ✽R]                         [L ㆍ✽R]
 [L ㆍid]                          [L ㆍid]                ✽
                        I4                  I0상태인경우I0LA    [L idㆍ])    (I5,
                  [L ✽ㆍR]  =FIRST(ε)LA(I0,[RㆍL])}∪(FIRST(=R)LA(I0,[SㆍL=R])
  = LA   [S ㆍR]) [R∪ {=}ㆍL]         (I0,  ✽
  = FIRST($) ∪ {=}  [L ㆍ✽R]
  = {$,=}   ✽                  [L ㆍid]
                                    id
                        I5     id           id                  [L idㆍ]
```

### PDF 36쪽

[원본 PDF 36쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=36)

<details>
<summary>36쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 36쪽](materials/lecture-pages/lecture-11/page-036.jpg)

</details>

```text
[S′ㆍS]                                             Lookahead
                                 I2                       I6       [S ㆍL=R]                 L
                   ＝                       [S Lㆍ=R]      [S L =ㆍR]       [S ㆍR]
                       [R Lㆍ]                                       [R ㆍL]       [R ㆍL]
       [L ㆍ✽R]                         [L ㆍ✽R]
       [L ㆍid]                          [L ㆍid]                    ✽
LA    [L idㆍ])        I4    (I5,                  I6상태인경우         I0
 = FIRST(ε)                  [R ㆍL])[L ✽ㆍR]           LA(I6,I0상태
 =   FIRST(ε)                   [S L=ㆍR])[R ㆍL]=  {$,=}           LA(I6,✽
                        [L ㆍ✽R] = FIRST($)           LA(I0, [S′ㆍS])
          ✽ = {$}                  [L ㆍid]
                                            id
                                 I5     id                  id                        [L idㆍ]
```

### PDF 37쪽

[원본 PDF 37쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=37)

<details>
<summary>37쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 37쪽](materials/lecture-pages/lecture-11/page-037.jpg)

</details>

```text
[S′ㆍS]                                             Lookahead
                                 I2                       I6       [S ㆍL=R]                 L
                   ＝                       [S Lㆍ=R]      [S L =ㆍR]       [S ㆍR]
                       [R Lㆍ]                                       [R ㆍL]       [R ㆍL]                 LA    [L idㆍ])                                 (I5,          I4상태인경우       [L ㆍ✽R]                         [L ㆍ✽R]
                   = {$, =}
       [L ㆍid]                          [L ㆍid]                    ✽
                                 I4         I0                                    I6상태                        [L ✽ㆍR]I0상태                                     = {$}
                       [R ㆍL]= {$,=}      ✽
                        [L ㆍ✽R]
          ✽                        [L ㆍid]
                                            id
                                 I5     id                id                        [L idㆍ]
```

### PDF 38쪽

[원본 PDF 38쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=38)

<details>
<summary>38쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 38쪽](materials/lecture-pages/lecture-11/page-038.jpg)

</details>

```text
[S′ㆍS]                                             Lookahead
                                 I2                       I6       [S ㆍL=R]                 L
                   ＝                       [S Lㆍ=R]      [S L =ㆍR]       [S ㆍR]
                       [R Lㆍ]                                       [R ㆍL]       [R ㆍL]
       [L ㆍ✽R]                         [L ㆍ✽R]
                    I4상태       [L ㆍid]                          [L ㆍid]                    ✽                     = {$,=}                                 I4         I0                                    I6상태                        [L ✽ㆍR]I0상태                                     = {$}
                       [R ㆍL]= {$,=}      ✽
                        [L ㆍ✽R]
                                               [L idㆍ])          ✽                  ∴LA(I5,                        [L ㆍid]
                                            id                                    = {$, =}                                 I5     id                id                        [L idㆍ]
```

### PDF 39쪽

[원본 PDF 39쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=39)

<details>
<summary>39쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 39쪽](materials/lecture-pages/lecture-11/page-039.jpg)

</details>

```text
[S′ㆍS]                                             Lookahead
                                 I2                       I6       [S ㆍL=R]                 L
                   ＝                       [S Lㆍ=R]      [S L =ㆍR]       [S ㆍR]                                   R
                       [R Lㆍ]                                       [R ㆍL]       [R ㆍL]
       [L ㆍ✽R]                         [L ㆍ✽R]                         I6상태
       [L ㆍid]              = {$}    [L ㆍid]                    ✽
                                 I4                                                      L         I0                                                                I7                        [L ✽ㆍR]I0상태                            R                                          [L ✽Rㆍ]                       [R ㆍL]= {$,=}      ✽                                                                I8                        [L ㆍ✽R]    L                                       [R Lㆍ]          ✽                        [L ㆍid]
                                                                 I9         LA(I7, [L           ✽Rㆍ]) =I5{$,=} id                id                       [S L=Rㆍ]                        [L idㆍ]
```

### PDF 40쪽

[원본 PDF 40쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=40)

<details>
<summary>40쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 40쪽](materials/lecture-pages/lecture-11/page-040.jpg)

</details>

```text
[S′ㆍS]                                             Lookahead
                                 I2                       I6       [S ㆍL=R]                 L
                   ＝                       [S Lㆍ=R]      [S L =ㆍR]       [S ㆍR]                                   R
                       [R Lㆍ]                                       [R ㆍL]       [R ㆍL]
       [L ㆍ✽R]                         [L ㆍ✽R]                         I6상태
       [L ㆍid]              = {$}    [L ㆍid]                    ✽
                                 I4                                                      L         I0                                                                I7                        [L ✽ㆍR]I0상태                            R                                          [L ✽Rㆍ]                       [R ㆍL]= {$,=}      ✽                                                                I8                        [L ㆍ✽R]    L                                       [R Lㆍ]          ✽                        [L ㆍid]            [R Lㆍ])        LA(I8,                                                                 I9                                 I5     id        = {$, =}∪{$}                id                       [S L=Rㆍ]                        [L idㆍ]        = {$, =}
```

### PDF 41쪽

[원본 PDF 41쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=41)

<details>
<summary>41쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 41쪽](materials/lecture-pages/lecture-11/page-041.jpg)

</details>

```text
[S′ㆍS]                                             Lookahead
                        I2                       I6 [S ㆍL=R]            L
                ＝                 [S Lㆍ=R]      [S L =ㆍR] [S ㆍR]                                   R
                 [R Lㆍ]                                 [R ㆍL] [R ㆍL]
 [L ㆍ✽R]                         [L ㆍ✽R]                    I6상태
 [L ㆍid]              = {$}    [L ㆍid]                ✽
                        I4                                                LI0                                                      I7                  [L ✽ㆍR]                           R
                                    [L ✽Rㆍ]                 [R ㆍL]      ✽                                                      I8                  [L ㆍ✽R]    L                                 [R Lㆍ]       ✽                  [L ㆍid]
       L=Rㆍ]) = {$}                    I9 LA (I9, [S                        I5     id          id                       [S L=Rㆍ]                  [L idㆍ]
```

### PDF 42쪽

[원본 PDF 42쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=42)

<details>
<summary>42쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 42쪽](materials/lecture-pages/lecture-11/page-042.jpg)

</details>

```text
Lookahead 계산결과

       1. LA   [S′ㆍS]) = {$}                (I0,
       2. LA   [S′Sㆍ]) = {$}                (I1,
       3. LA   [R Lㆍ]) = {$}                (I2,
       4. LA    [S Rㆍ]) = {$}                (I3,
       5. LA    [L idㆍ]) = {$,=}                (I5,
       6. LA    [L ✽Rㆍ]) = {$,=}                (I7,
       7. LA   [R Lㆍ]) = {$,=}                (I8,
       8. LA    [S L=Rㆍ]) = {$}                (I9,
```

### PDF 43쪽

[원본 PDF 43쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=43)

<details>
<summary>43쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 43쪽](materials/lecture-pages/lecture-11/page-043.jpg)

</details>

```text
구문분석기의행동   GOTO 함수           LALR 파싱표상
태  ＝  ✽    id   $   S   R   L
0      S4  S5       1   3   2
1                acc
2  LAS6   [S′Sㆍ])={$}         (I1,
3
4      S4  S5           7   8
5
6      S4  S5           9   8
7
8
9
```

### PDF 44쪽

[원본 PDF 44쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=44)

<details>
<summary>44쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 44쪽](materials/lecture-pages/lecture-11/page-044.jpg)

</details>

```text
구문분석기의행동   GOTO 함수           LALR 파싱표상                        1) S L=R
태  ＝  ✽    id   $   S   R   L                          2) S R
0      S4  S5       1   3   2                          3) L ✽R
1                acc                          4) L id
2  S6          R5                          5) R L
3  LA   [R Lㆍ])={$}         (I2,
4      S4  S5           7   8
5
6      S4  S5           9   8
7
8
9
```

### PDF 45쪽

[원본 PDF 45쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=45)

<details>
<summary>45쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 45쪽](materials/lecture-pages/lecture-11/page-045.jpg)

</details>

```text
구문분석기의행동   GOTO 함수           LALR 파싱표상                        1) S L=R
태  ＝  ✽    id   $   S   R   L
                        2) S R
0      S4  S5       1   3   2
                        3) L ✽R1                acc
                        4) L id2  S6          R5
                        5) R L3              R2
4  LA   S4[S Rㆍ])={$}S5           7   8         (I3,
5
6      S4  S5           9   8
7
8
9
```

### PDF 46쪽

[원본 PDF 46쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=46)

<details>
<summary>46쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 46쪽](materials/lecture-pages/lecture-11/page-046.jpg)

</details>

```text
구문분석기의행동   GOTO 함수           LALR 파싱표상
태  ＝  ✽    id   $   S   R   L                      1) S L=R
0      S4  S5       1   3   2                      2) S R
1                acc                      3) L ✽R
2  S6          R5                      4) L id
3              R2
                      5) R L
4      S4  S5           7   8
5  R4          R4
6  LA    [L idㆍ]) = {$, =} 9   8         (I5,
7
8
9
```

### PDF 47쪽

[원본 PDF 47쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=47)

<details>
<summary>47쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 47쪽](materials/lecture-pages/lecture-11/page-047.jpg)

</details>

```text
구문분석기의행동   GOTO 함수           LALR 파싱표상
태  ＝  ✽    id   $   S   R   L
0      S4  S5       1)1 S L=R3   2
1                acc                      2) S R
2  S6          R5                      3) L ✽R
3              R2                      4) L id
4      S4  S5           7   8                      5) R L
5  R4          R4
6  LA   S4[L ✽Rㆍ])S5    = {$, =} 9   8         (I7,
7  R3          R3
8
9
```

### PDF 48쪽

[원본 PDF 48쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=48)

<details>
<summary>48쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 48쪽](materials/lecture-pages/lecture-11/page-048.jpg)

</details>

```text
구문분석기의행동   GOTO 함수           LALR 파싱표상
태  ＝  ✽    id   $   S   R   L
0      S4  S5       1   3   2                         1) S L=R
1                acc
                         2) S R
2  S6          R5
                         3) L ✽R3              R2
                         4) L id4      S4  S5           7   8
                         5) R L5  R4          R4
6      S4  S5           9   8
7  LAR3   [R Lㆍ])R3= {$, =}         (I8,
8  R5          R5
9
```

### PDF 49쪽

[원본 PDF 49쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=49)

<details>
<summary>49쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 49쪽](materials/lecture-pages/lecture-11/page-049.jpg)

</details>

```text
구문분석기의행동   GOTO 함수           LALR 파싱표상
태  ＝  ✽    id   $   S   R   L
0      S4  S5       1   3   2                         1) S L=R
1                acc
                         2) S R
2  S6          R5
                         3) L ✽R3              R2
                         4) L id4      S4  S5           7   8
                         5) R L5  R4          R4
6      S4  S5           9   8
7  R3          R3
8  LAR5   [S L=Rㆍ])R5 = {$}         (I9,
9              R1
```

### PDF 50쪽

[원본 PDF 50쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=50)

<details>
<summary>50쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 50쪽](materials/lecture-pages/lecture-11/page-050.jpg)

</details>

```text
구문분석기의행동   GOTO 함수           LALR 파싱표상
태  ＝  ✽    id   $   S   R   L
0      S4  S5       1   3   2
1                acc
2  S6          R5
3              R2
4      S4  S5           7   8
5  R4          R4
6      S4  S5           9   8
7  R3          R3
8  R5          R5
9              R1
```

### PDF 51쪽

[원본 PDF 51쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=51)

<details>
<summary>51쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 51쪽](materials/lecture-pages/lecture-11/page-051.jpg)

</details>

```text
SI0 [S′→ㆍS,$]                                         I1                     [S′→ Sㆍ,$]                                     CLR GOTO 그래프와비교
   [S→ㆍL=R,$]                                      I2                L    [S→Lㆍ=R,$]
   [S→ㆍR,$]                        =                     [R→ Lㆍ,$]
   [L→ㆍ✽R,=/$]   R                           I3
                   [S→ Rㆍ,$]   [L→ㆍid,=/$]            ✽         ✽                         [L→✽ㆍR,=/$]   [R→ㆍL,$]                                                                        I7                                 I4              R                          [R→ㆍL,=/$]           [L→ ✽Rㆍ,=/$]
                         [L→ㆍ✽R,=/$]     L                                                                                           I8
      id                   [L→ㆍid,=/$]         [R→ Lㆍ,=/$]                        id
                       I5                [L→ idㆍ,=/$]

                  [S→L=ㆍR,$]                                                                            I9                       R                              [S→L=Rㆍ,$]                  [R→ㆍL,$]                       I6
                 [L→ㆍ✽R,$]    L                              [R→Lㆍ,$]
                   [L→ㆍid,$]
                                                                    I10              ✽         I11                    ✽                     id                         [L→✽ㆍR,$]                            I13          I12
          [L→idㆍ,$]     [R→ㆍL,$]    R  [L→✽Rㆍ,$]
                         [L→ㆍ✽R,$]
                                  L                            [L→ㆍid,$]                      id
```

### PDF 52쪽

[원본 PDF 52쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=52)

<details>
<summary>52쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 52쪽](materials/lecture-pages/lecture-11/page-052.jpg)

</details>

```text
SI0 [S′→ㆍS,$]                                         I1                     [S′→ Sㆍ,$]                                     CLR GOTO 파싱표와비교
   [S→ㆍL=R,$]                                      I2                L    [S→Lㆍ=R,$]
     상     구문분석기의행동         GOTO 함수   [S→ㆍR,$]                        =                     [R→ Lㆍ,$]
     태   ＝   ✽R      id     $     S I3   R     L   [L→ㆍ✽R,=/$]
        0          S4    S5[S→ Rㆍ,$]  1     3     2   [L→ㆍid,=/$]            ✽         ✽        1                         acc                         [L→✽ㆍR,=/$]   [R→ㆍL,$]                                                                        I7                                 I4              R        2     S6          [R→ㆍL,=/$]R5             [L→ ✽Rㆍ,=/$]
        3                [L→ㆍ✽R,=/$]R2        L                                                                                           I8
                                           7 [R→8Lㆍ,=/$]      id4          S4    S5[L→ㆍid,=/$]                        id
        5    R4               R4                       I5                [L→ idㆍ,=/$]        6          S11   S12                9    10
        7    R3   [S→L=ㆍR,$]   R3   [S→L=Rㆍ,$    I9                       R
        8    R5I6                  [R→ㆍL,$]     R5    ]
                 [L→ㆍ✽R,$]        9                      R1L                              [R→Lㆍ,$]
                   [L→ㆍid,$]       10                     R5                                                                    I10              ✽         I11                    ✽       11         S11id  S12               13    10                         [L→✽ㆍR,$]                            I13          I12
       12  [L→idㆍ,$]     [R→ㆍL,$]R4     R  [L→✽Rㆍ,$]
       13                [L→ㆍ✽R,$]R3
                                  L                            [L→ㆍid,$]                      id                                            .
```

### PDF 53쪽

[원본 PDF 53쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=53)

<details>
<summary>53쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 53쪽](materials/lecture-pages/lecture-11/page-053.jpg)

</details>

```text
LALR 구문분석
```

### PDF 54쪽

[원본 PDF 54쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=54)

<details>
<summary>54쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 54쪽](materials/lecture-pages/lecture-11/page-054.jpg)

</details>

```text
LALR 구문분석과정단계  스택  입력기호  구문분석
 0  0            id=id＄     shift 5
 1   0id           =id＄   reduce 4
    구문분석기의행동    GOTO 함수 상 2  0L           =id＄    goto 2
 태    ＝  ✽    id   $   S   R    L 3  0L2          =id＄     shift 6
  0       S4  S5       1   3   2 4  0L2=6         id＄     shift 5
  1                  acc 5  0L2=6id5     ＄   reduce 4
  2   S6           R5 6  0L2=6L      ＄    goto 8
  3                R2 7  0L2=6L8      ＄   reduce 5
  4       S4  S5            7   8 8  0L2=6R      ＄    goto 9
  5  R4           R4 9  0L2=6R9      ＄   reduce 1
  6       S4  S5            9   8 10  0S         ＄    goto 1
  7  R3           R3 11  0S1        ＄    accept
```

### PDF 55쪽

[원본 PDF 55쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=55)

<details>
<summary>55쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 55쪽](materials/lecture-pages/lecture-11/page-055.jpg)

</details>

```text
LALR 구문분석과정단계  스택  입력기호  구문분석
 0  0            id=id＄     shift 5
 1  0id5          =id＄   reduce 4
 2  0L           =id＄    goto 2
    구문분석기의행동    GOTO 함수 상 3  0L2          =id＄     shift 6
 태    ＝  ✽    id   $   S   R    L
 4  0L2=6         id＄     shift 5
  0       S4  S5       1   3   2 5  0L2=6id5     ＄   reduce 4
  1                  acc 6  0L2=6L      ＄    goto 8
  2   S6           R5       1) S L=R
 7  0L2=6L8      ＄   reduce 5
  3                R2       2) S R 8  0L2=6R      ＄    goto 9
  4       S4  S5            7   8                         3) L ✽R 9  0L2=6R9      ＄   reduce 1
  5  R4           R4 10  0S         ＄    goto4) L1 id
  6       S4  S5            9   8
 11  0S1        ＄    accept                         5) R L
```

### PDF 56쪽

[원본 PDF 56쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=56)

<details>
<summary>56쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 56쪽](materials/lecture-pages/lecture-11/page-056.jpg)

</details>

```text
LALR 구문분석과정단계  스택  입력기호  구문분석
 0  0            id=id＄     shift 5
 1  0id=          =id＄   reduce 4
 2  0L           =id＄    goto 2
 3  0L2          =id＄     shift 6
    구문분석기의행동    GOTO 함수 상 4  0L2=6         id＄     shift 5
 태    ＝  ✽    id   $   S   R    L
 5  0L2=6id5     ＄   reduce 4
  0       S4  S5       1   3   2 6  0L2=6L      ＄    goto 8
  1                  acc 7  0L2=6L8      ＄   reduce 5
  2   S6           R5
 8  0L2=6R      ＄    goto 9
  3                R2
 9  0L2=6R9      ＄   reduce 1
  4       S4  S5            7   8
 10  0S         ＄    goto 1
  5  R4           R4
 11  0S1        ＄    accept
```

### PDF 57쪽

[원본 PDF 57쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=57)

<details>
<summary>57쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 57쪽](materials/lecture-pages/lecture-11/page-057.jpg)

</details>

```text
LALR 구문분석과정단계  스택  입력기호  구문분석
 0  0            id=id＄     shift 5
 1  0id=          =id＄   reduce 4
 2  0L           =id＄    goto 2
 3  0L2          =id＄     shift 6
 4  0L2=6         id＄     shift 5
    구문분석기의행동    GOTO 함수 상 5  0L2=6id5     ＄   reduce 4
 태    ＝  ✽    id   $   S   R    L
 6  0L2=6L      ＄    goto 8
  0       S4  S5       1   3   2
 7  0L2=6L8      ＄   reduce 5
  1                  acc
 8  0L2=6R      ＄    goto 9
  2   S6           R5
 9  0L2=6R9      ＄   reduce 1
  3                R2
 10  0S         ＄    goto 1
  4       S4  S5            7   8
 11  0S1        ＄    accept
```

### PDF 58쪽

[원본 PDF 58쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=58)

<details>
<summary>58쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 58쪽](materials/lecture-pages/lecture-11/page-058.jpg)

</details>

```text
LALR 구문분석과정단계  스택  입력기호  구문분석
 0  0            id=id＄     shift 5
 1  0id=          =id＄   reduce 4
 2  0L           =id＄    goto 2
 3  0L2          =id＄     shift 6
 4  0L2=6         id＄     shift 5
 5  0L2=6id5     ＄   reduce 4
    구문분석기의행동    GOTO 함수 상
 6  0L2=6L      ＄    goto 8 태    ＝  ✽    id   $   S   R    L
 7  0L2=6L8      ＄   reduce 5
  6       S4  S5            9   8
 8  0L2=6R      ＄    goto 9
  7  R3           R3
 9  0L2=6R9      ＄   reduce 1
  8  R5           R5
 10  0S         ＄    goto 1
  9                R1
 11  0S1        ＄    accept
```

### PDF 59쪽

[원본 PDF 59쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=59)

<details>
<summary>59쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 59쪽](materials/lecture-pages/lecture-11/page-059.jpg)

</details>

```text
LALR 구문분석과정단계  스택  입력기호  구문분석
 0  0            id=id＄     shift 5
 1  0id=          =id＄   reduce 4
 2  0L           =id＄    goto 2
 3  0L2          =id＄     shift 6
 4  0L2=6         id＄     shift 5
 5  0L2=6id5     ＄   reduce 4
 6  0L2=6L      ＄    goto 8
    구문분석기의행동    GOTO1)함수S L=R 상
 7  0L2=6L8      ＄   reduce 5 태    ＝  ✽    id   $   S   R2) SL R 8  0L2=6R      ＄    goto 9
  5  R4           R4 9  0L2=6R9      ＄   reduce3) L1 ✽R
  6       S4  S5            9   8
 10  0S         ＄    goto4) L1 id
  7  R3           R3
 11  0S1        ＄    accept                          5) R L
```

### PDF 60쪽

[원본 PDF 60쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=60)

<details>
<summary>60쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 60쪽](materials/lecture-pages/lecture-11/page-060.jpg)

</details>

```text
LALR 구문분석과정단계  스택  입력기호  구문분석
 0  0            id=id＄     shift 5
 1  0id=          =id＄   reduce 4
 2  0L           =id＄    goto 2
 3  0L2          =id＄     shift 6
 4  0L2=6         id＄     shift 5
 5  0L2=6id5     ＄   reduce 4
 6  0L2=6L      ＄    goto 8
 7  0L2=6L8      ＄   reduce 5    구문분석기의행동    GOTO 함수 상
 8  0L2=6R      ＄    goto 9 태    ＝  ✽    id   $   S   R    L
 9  0L2=6R9      ＄   reduce 1  6       S4  S5            9   8
 10  0S         ＄    goto 1  7  R3           R3
 11  0S1        ＄    accept  8  R5           R5
```

### PDF 61쪽

[원본 PDF 61쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=61)

<details>
<summary>61쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 61쪽](materials/lecture-pages/lecture-11/page-061.jpg)

</details>

```text
1) S L=R단계  스택  입력기호  구문분석
    구문분석기의행동    GOTO 함수 0상 0            id=id＄     shift2) 5S R
 태 1   0id＝  ✽    id   =id＄$   S  reduceR    L4                          3) L ✽R
 26  0L   S4  S5   =id＄    goto9  28                          4) L id
 37  0L2R3           R3=id＄     shift 6                          5) R L
 48  0L2=6R5           R5id＄     shift 5
 59  0L2=6id5      R1 ＄   reduce 4
 6  0L2=6L      ＄    goto 8
 7  0L2=6L8      ＄   reduce 5
 8  0L2=6R      ＄    goto 9
 9  0L2=6R9      ＄   reduce 1
 10  0S         ＄    goto 1
 11  0S1        ＄    accept
```

### PDF 62쪽

[원본 PDF 62쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=62)

<details>
<summary>62쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 62쪽](materials/lecture-pages/lecture-11/page-062.jpg)

</details>

```text
LALR 구문분석과정단계  스택  입력기호  구문분석
 0  0            id=id＄     shift 5
 1   0id           =id＄   reduce 4    구문분석기의행동    GOTO 함수 상
 2  0L           =id＄    goto 2 태    ＝  ✽    id   $   S   R    L
 3  0L2          =id＄     shift 6
  6       S4  S5            9   8
 4  0L2=6         id＄     shift 5
  7  R3           R3
 5  0L2=6id5     ＄   reduce 4
  8  R5           R5
 6  0L2=6L      ＄    goto 8
  9                R1
 7  0L2=6L8      ＄   reduce 5
 8  0L2=6R      ＄    goto 9
 9  0L2=6R9      ＄   reduce 1
 10  0S         ＄    goto 1
 11  0S1        ＄    accept
```

### PDF 63쪽

[원본 PDF 63쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=63)

<details>
<summary>63쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 63쪽](materials/lecture-pages/lecture-11/page-063.jpg)

</details>

```text
LALR 구문분석과정단계  스택  입력기호  구문분석
 0  0            id=id＄     shift 5
 1   0id           =id＄   reduce 4    구문분석기의행동    GOTO 함수 상
 2  0L           =id＄    goto 2 태    ＝  ✽    id   $   S   R    L                          1) S L=R 3  0L2          =id＄     shift 6
  5  R4           R4
 4  0L2=6         id＄     shift2) S5 R
  6       S4  S5            9   8
 5  0L2=6id5     ＄   reduce 4                          3) L ✽R  7  R3           R3
 6  0L2=6L      ＄    goto 8  8  R5           R5       4) L id
 7  0L2=6L8      ＄   reduce 5
  9                R1       5) R L 8  0L2=6R      ＄    goto 9
 9  0L2=6R9      ＄   reduce 1
 10  0S         ＄    goto 1
 11  0S1        ＄    accept
```

### PDF 64쪽

[원본 PDF 64쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=64)

<details>
<summary>64쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 64쪽](materials/lecture-pages/lecture-11/page-064.jpg)

</details>

```text
LALR 구문분석과정단계  스택  입력기호  구문분석
 0  0            id=id＄     shift 5
    구문분석기의행동    GOTO 함수 상
 1   0id           =id＄   reduce 4 태    ＝  ✽    id   $   S   R    L
 2  0L           =id＄    goto 2
  0       S4  S5       1   3   2
 3  0L2          =id＄     shift 6
  1                  acc
 4  0L2=6         id＄     shift 5
  2   S6           R5
 5  0L2=6id5     ＄   reduce 4
  3                R2
 6  0L2=6L      ＄    goto 8
  4       S4  S5            7   8
 7  0L2=6L8      ＄   reduce 5
  5  R4           R4
 8  0L2=6R      ＄    goto 9
  6       S4  S5            9   8
 9  0L2=6R9      ＄   reduce 1
 10  0S         ＄    goto 1
 11  0S1        ＄    accept
```

### PDF 65쪽

[원본 PDF 65쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=65)

<details>
<summary>65쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 65쪽](materials/lecture-pages/lecture-11/page-065.jpg)

</details>

```text
LALR 구문분석과정단계  스택  입력기호  구문분석
 0  0            id=id＄     shift 5
 1   0id           =id＄   reduce 4
    구문분석기의행동    GOTO 함수 상 2  0L           =id＄    goto 2
 태    ＝  ✽    id   $   S   R    L
 3  0L2          =id＄     shift 6
  0       S4  S5       1   3   2
 4  0L2=6         id＄     shift 5
  1                  acc
 5  0L2=6id5     ＄   reduce 4
  2   S6           R5
 6  0L2=6L      ＄    goto 8
  3                R2
 7  0L2=6L8      ＄   reduce 5
  4       S4  S5            7   8
 8  0L2=6R      ＄    goto 9
  5  R4           R4
 9  0L2=6R9      ＄   reduce 1
  6       S4  S5            9   8
 10  0S         ＄    goto 1
 11  0S1        ＄    accept                           .
```

### PDF 66쪽

[원본 PDF 66쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=66)

<details>
<summary>66쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 66쪽](materials/lecture-pages/lecture-11/page-066.jpg)

</details>

```text
요약

 1    CLR 파싱표의효율화


 2     Canonical Collection


 3    LALR 파싱표


 4    LR(0)항목의Lookahead


 5    LALR 구문분석
```

### PDF 67쪽

[원본 PDF 67쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=67)

<details>
<summary>67쪽 원본 이미지</summary>

![컴파일러구성 11강 PDF 67쪽](materials/lecture-pages/lecture-11/page-067.jpg)

</details>

```text
다음시간안내

 12강학습내용



     1       Top-Down 구문분석


     2        Recursive-descent 구문분석


     3         Predictive 구문분석


     4         Predictive 파싱표
```
