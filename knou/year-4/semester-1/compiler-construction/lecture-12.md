# 12강. 하향식 구문분석

- 과목: 컴파일러구성
- 원본: [강의 PDF](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf) · 61쪽
- 작성 방식: PDF 기반 핵심 정리 + 전체 페이지 변환

## 핵심 정리

LL 조건은 대안들의 FIRST 집합이 겹치지 않는 것을 요구한다. 공통 접두부를 분리하는 변환 등을 검토할 수 있다.

ε 대안을 선택할 입력을 FOLLOW로 판단하므로 다른 대안의 FIRST와 충돌하는지 확인해야 한다.

## 복습 질문

1. A → aB 또는 aC를 입력 한 기호 a만 보고 즉시 고르기 어려운 이유는?
2. 다음 설명은 옳은가? 공문자열을 유도하는 대안이 있을 때는 FIRST 집합뿐 아니라 왼쪽 비종단기호의 FOLLOW 집합도 살펴야 한다.

<details>
<summary>정답과 해설</summary>

1. **두 대안의 FIRST 집합에 a가 공통으로 포함되기 때문이다.** LL 조건은 대안들의 FIRST 집합이 겹치지 않는 것을 요구한다. 공통 접두부를 분리하는 변환 등을 검토할 수 있다.
2. **O** ε 대안을 선택할 입력을 FOLLOW로 판단하므로 다른 대안의 FIRST와 충돌하는지 확인해야 한다.

</details>

## PDF 전체 강의 내용

아래는 원본의 모든 페이지를 순서대로 옮긴 자료입니다. 페이지별 이미지는 수식·도표·코드의 배치를 보존합니다. 변환 텍스트는 PDF 텍스트 추출 결과로 수식·표의 배치나 읽기 순서가 달라질 수 있습니다. 정확한 표기와 시각 정보는 각 페이지 이미지 또는 PDF를 확인하세요.

원본 PDF와 페이지 이미지는 `materials/` 아래에 있어 Git 추적에서 제외됩니다.

### PDF 1쪽

[원본 PDF 1쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=1)

<details>
<summary>1쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 1쪽](materials/lecture-pages/lecture-12/page-001.jpg)

</details>

```text
12강Top-Down 구문분석
```

### PDF 2쪽

[원본 PDF 2쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=2)

<details>
<summary>2쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 2쪽](materials/lecture-pages/lecture-12/page-002.jpg)

</details>

```text
목차

 1    Top-Down 구문분석


 2     Recursive-descent 구문분석


 3      Predictive 파싱표


 4      Predictive 구문분석
```

### PDF 3쪽

[원본 PDF 3쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=3)

<details>
<summary>3쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 3쪽](materials/lecture-pages/lecture-12/page-003.jpg)

</details>

```text
구문분석의종류


     Top-Down 방법

                                            Left-recursion    시작기호   문장
                                          Backtracking


     Bottom-Up 방법

     문장    시작기호
```

### PDF 4쪽

[원본 PDF 4쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=4)

<details>
<summary>4쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 4쪽](materials/lecture-pages/lecture-12/page-004.jpg)

</details>

```text
Top-Down 구문분석
```

### PDF 5쪽

[원본 PDF 5쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=5)

<details>
<summary>5쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 5쪽](materials/lecture-pages/lecture-12/page-005.jpg)

</details>

```text
Top-Down 구문분석

                             E E ＋E     좌단유도과정
                             E E ✽E
        E                             E id
      E + E                 E

                                E   +   E
```

### PDF 6쪽

[원본 PDF 6쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=6)

<details>
<summary>6쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 6쪽](materials/lecture-pages/lecture-12/page-006.jpg)

</details>

```text
Top-Down 구문분석

                             E E ＋E     좌단유도과정
                             E E ✽E
        E                             E id
      E + E                 E
        id + E
                                E   +   E




                                              id
```

### PDF 7쪽

[원본 PDF 7쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=7)

<details>
<summary>7쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 7쪽](materials/lecture-pages/lecture-12/page-007.jpg)

</details>

```text
Top-Down 구문분석

                             E E ＋E     좌단유도과정
                             E E ✽E
        E                             E id
      E + E                 E
        id + E
                                E   +   E
        id + E ✽E
                                      E  *  E

                                              id
```

### PDF 8쪽

[원본 PDF 8쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=8)

<details>
<summary>8쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 8쪽](materials/lecture-pages/lecture-12/page-008.jpg)

</details>

```text
Top-Down 구문분석

                             E E ＋E     좌단유도과정
                             E E ✽E
        E                             E id
      E + E                 E
        id + E
                                E   +   E
        id + E ✽E
                                      E  *  E        id + id ✽E

                                              id      id
```

### PDF 9쪽

[원본 PDF 9쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=9)

<details>
<summary>9쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 9쪽](materials/lecture-pages/lecture-12/page-009.jpg)

</details>

```text
Top-Down 구문분석

                             E E ＋E     좌단유도과정
                             E E ✽E
        E                             E id
      E + E                 E
        id + E
                                E   +   E
        id + E ✽E
                                      E  *  E        id + id ✽E
        id + id ✽id                                              id      id     id
```

### PDF 10쪽

[원본 PDF 10쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=10)

<details>
<summary>10쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 10쪽](materials/lecture-pages/lecture-12/page-010.jpg)

</details>

```text
Left-recursionTop-Down 구문분석의문제점1

           +       A     Aα





       생성규칙이반복적으로적용

       무한루프에빠지게된다.
```

### PDF 11쪽

[원본 PDF 11쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=11)

<details>
<summary>11쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 11쪽](materials/lecture-pages/lecture-12/page-011.jpg)

</details>

```text
Left-recursion 제거                   Top-down 구문분석

           +       A     Aα
           +       A     αA


   Right－recursion 으로변환
```

### PDF 12쪽

[원본 PDF 12쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=12)

<details>
<summary>12쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 12쪽](materials/lecture-pages/lecture-12/page-012.jpg)

</details>

```text
Left-recursion 제거                   Top-down 구문분석

     P : E → E + T┃T                      E → TE′
       T → T ✽F┃F                          E′ → +TE′┃ε
        F → ( E )┃id                      T → FT′
                         T′ → ✽FT′┃ε
                        F → ( E )┃id Right－recursion 으로변환
       E → E+T
      → E+T+T
      →         T+T+T+T    ....
```

### PDF 13쪽

[원본 PDF 13쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=13)

<details>
<summary>13쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 13쪽](materials/lecture-pages/lecture-12/page-013.jpg)

</details>

```text
BacktrackingTop-Down 구문분석의문제점2


        S → cAd                           +                       S     cabd
       A → a┃ab

                       cabd
        S     cAd      cad
                               backtracking
              cAd     cabd
```

### PDF 14쪽

[원본 PDF 14쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=14)

<details>
<summary>14쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 14쪽](materials/lecture-pages/lecture-12/page-014.jpg)

</details>

```text
Left-Factoring                       Top-down 구문분석


        S → cAd         S → cAd
                     A → aA′       A → a┃ab
                         A′ → ε┃b


       같은prefix를갖는생성규칙들이존재
          Backtracking 발생

        공통된prefix를인수분해한다.
```

### PDF 15쪽

[원본 PDF 15쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=15)

<details>
<summary>15쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 15쪽](materials/lecture-pages/lecture-12/page-015.jpg)

</details>

```text
Left-Factoring                       Top-down 구문분석


        S → cAd         S → cAd
                     A → aA′       A → a┃ab
                         A′ → ε┃b


      S     cAd      caA′d       cabd

        A → aA′                   A′→ ε┃b
```

### PDF 16쪽

[원본 PDF 16쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=16)

<details>
<summary>16쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 16쪽](materials/lecture-pages/lecture-12/page-016.jpg)

</details>

```text
Backtracking 방지[ 정의] LL조건

 A → α┃β ∈ P                               S → cAd
  1. FIRST(α) ∩ FIRST(β) ＝φ     A → a┃ab

  2. if ε ∈ FIRST(α) then
                               S → cAa
   FOLLOW(A) ∩ FIRST(β) ＝φ                            A → ε┃ab

      같은prefix를갖는생성규칙들이없다.
```

### PDF 17쪽

[원본 PDF 17쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=17)

<details>
<summary>17쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 17쪽](materials/lecture-pages/lecture-12/page-017.jpg)

</details>

```text
Backtracking 방지(예) LL조건

                     FIRST(A) = { i }     A iB e
                     FIRST(B) = { [,ㆍ, ε }     B SB┃ε
                      FIRST(S) = { [,ㆍ}     S [eC]┃ㆍi
                     FIRST(C) = { e, ε }     C eC┃ε
                  FOLLOW(A) = {$}
                  FOLLOW(B) = { }
                  FOLLOW(S) = { [,ㆍ, }
                  FOLLOW(C) = { ] }
```

### PDF 18쪽

[원본 PDF 18쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=18)

<details>
<summary>18쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 18쪽](materials/lecture-pages/lecture-12/page-018.jpg)

</details>

```text
Backtracking 방지(예) LL조건

                            1) B SB┃ε 에서     A iB e
                        FIRST(SB)∩FOLLOW(B)=φ
     B SB┃ε                            2) S [eC]┃ㆍi 에서
     S [eC]┃ㆍi                            FIRST([eC]) ∩FIRST(ㆍi)=φ
     C eC┃ε                            3) C eC┃ε 에서
                        FIRST(eC)∩FOLLOW(C)=φ
                    LL 조건을만족

     A → α┃β ∈ P
       1. FIRST(α) ∩ FIRST(β) ＝φ
       2. if ε ∈ FIRST(α) then FOLLOW(A) ∩ FIRST(β) ＝φ
```

### PDF 19쪽

[원본 PDF 19쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=19)

<details>
<summary>19쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 19쪽](materials/lecture-pages/lecture-12/page-019.jpg)

</details>

```text
Backtracking 방지LL조건과strong LL조건

 같은prefix를갖는생성규칙들이없다.

 LL조건
 결정적으로구문분석할수있는조건.
 현재입력기호를보고적용될생성규칙을결정적으로선택하여유도할수있다.
 만일현재입력기호와생성된터미널기호가같지않으면주어진문장을틀린
 문장으로간주한다


  Strong LL조건

  A → α┃β ∈ P
  LOOKAHEAD(A → α) ∩ LOOKAHEAD(A → β) ＝φ

                                                                                                                              .
```

### PDF 20쪽

[원본 PDF 20쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=20)

<details>
<summary>20쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 20쪽](materials/lecture-pages/lecture-12/page-020.jpg)

</details>

```text
Recursive-Descent 구문분석
         LL조건문법
```

### PDF 21쪽

[원본 PDF 21쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=21)

<details>
<summary>21쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 21쪽](materials/lecture-pages/lecture-12/page-021.jpg)

</details>

```text
Recursive-Descent 구문분석

   S → aAb             1. 터미널기호에대한프로시저
   A → aS┃b

procedure pa;              procedure pb;
 begin                      begin
    If nextsymbol=qa                    If nextsymbol=qb
   then get nextsymbol        then get nextsymbol
    else error                    else error
 end;                       end;
```

### PDF 22쪽

[원본 PDF 22쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=22)

<details>
<summary>22쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 22쪽](materials/lecture-pages/lecture-12/page-022.jpg)

</details>

```text
Recursive-Descent 구문분석

   S → aAb              2. 논터미널기호에대한프로시저
   A → aS┃b

                             procedure PA; procedure PS;
                              begin  begin
                               case nextsymbol of    If nextsymbol=qa then
                                  qa: begin pa; PS end;    begin pa; PA; pb end;
                                 qb: pb ;   else error
                                 otherwise: error  end;
                               end; end;
```

### PDF 23쪽

[원본 PDF 23쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=23)

<details>
<summary>23쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 23쪽](materials/lecture-pages/lecture-12/page-023.jpg)

</details>

```text
Recursive-Descent 구문분석

    장점

           1. 재귀적프로시저를이용한다.
           2. 문법으로부터구문분석기를빠르게구성.
           3. 오류발생가능성이적다.

                                 Predictive 파싱표구성
    단점
                                 Predictive 구문분석           1. 속도가느리다.
           2. 구문분석기의크기가크다.
           3. 생성규칙이바뀌면구문분석기를바꿔야한다.

                                                                                                                              .
```

### PDF 24쪽

[원본 PDF 24쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=24)

<details>
<summary>24쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 24쪽](materials/lecture-pages/lecture-12/page-024.jpg)

</details>

```text
Predictive 구문분석을위한

      Predictive 파싱표



Recursive-Descent 구문분석의단점을해결
```

### PDF 25쪽

[원본 PDF 25쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=25)

<details>
<summary>25쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 25쪽](materials/lecture-pages/lecture-12/page-025.jpg)

</details>

```text
Predictive 파싱표구성

                          1. FIRST 의계산      1) E TE′
                      FIRST(E)= FIRST(T)      2) E′ +TE′
                           = FIRST(F)= {(, id}      3) E′ ε
                       FIRST(E′)= {+, ε}      4) T FT′
                       FIRST(T′)= {✽,ε}      5) T′ ✽FT′
      6) T′ ε
      7) F (E)
      8) F id
```

### PDF 26쪽

[원본 PDF 26쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=26)

<details>
<summary>26쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 26쪽](materials/lecture-pages/lecture-12/page-026.jpg)

</details>

```text
Predictive 파싱표구성

     2. FOLLOW 계산
                       (1) FOLLOW(E)
     E → TE′              출발기호: ‘$’
     E′ → ＋TE′        F →(E)
     E′ → ε                  ∴FOLLOW(E)= { $, ) }
     T →FT′
                       (2) FOLLOW(E′)
     T′ → ✽FT′
                    E →TE′
     T′ → ε                   FOLLOW(E′)⊃FOLLOW(E)
     F → (E)
                  ∴FOLLOW(E′)=FOLLOW(E)= { $, ) }
     F → id
```

### PDF 27쪽

[원본 PDF 27쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=27)

<details>
<summary>27쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 27쪽](materials/lecture-pages/lecture-12/page-027.jpg)

</details>

```text
Predictive 파싱표구성

     2. FOLLOW 계산
                       (3) FOLLOW(T)
     E → TE′                    E →TE′
     E′ → ＋TE′                   FOLLOW(T)⊃FIRST(E′) = {+}
     E′ → ε                                  ε 제외
     T →FT′                FIRST(E′)={+,ε}
     T′ → ✽FT′
     T′ → ε
     F → (E)
     F → id
```

### PDF 28쪽

[원본 PDF 28쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=28)

<details>
<summary>28쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 28쪽](materials/lecture-pages/lecture-12/page-028.jpg)

</details>

```text
Predictive 파싱표구성

     2. FOLLOW 계산
                       (3) FOLLOW(T)
                                            FOLLOW(E)={ $, ) }     E → TE′                    E →TE′
     E′ → ＋TE′                   FOLLOW(T)⊃FIRST(E′) = {+}
     E′ → ε
                    E → TE′, E′→ ε     T →FT′
                  FOLLOW(T)⊃FOLLOW(E)     T′ → ✽FT′
                                 = { $, ) }     T′ → ε
     F → (E)      ∴FOLLOW(T)=FOLLOW(E)
     F → id                   = { $, ), + }
```

### PDF 29쪽

[원본 PDF 29쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=29)

<details>
<summary>29쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 29쪽](materials/lecture-pages/lecture-12/page-029.jpg)

</details>

```text
Predictive 파싱표구성
                                    FOLLOW(T)={ $, ), + }
     2. FOLLOW 계산
                       (4) FOLLOW(T′)
     E → TE′                   T →FT′
     E′ → ＋TE′                  FOLLOW(T′)⊃FOLLOW(T)
     E′ → ε                               = { $, ), + }
     T →FT′
     T′ → ✽FT′
     T′ → ε
     F → (E)
     F → id
```

### PDF 30쪽

[원본 PDF 30쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=30)

<details>
<summary>30쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 30쪽](materials/lecture-pages/lecture-12/page-030.jpg)

</details>

```text
Predictive 파싱표구성

     2. FOLLOW 계산
                       (5) FOLLOW(F)
     E → TE′                   T →FT′      FIRST(T′)={✽,ε}
     E′ → ＋TE′                   FOLLOW(F)⊃FIRST(T′)
     E′ → ε                               = {✽} ε 제외
     T → FT′
     T′ → ✽FT′
     T′ → ε
     F → (E)
     F → id
```

### PDF 31쪽

[원본 PDF 31쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=31)

<details>
<summary>31쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 31쪽](materials/lecture-pages/lecture-12/page-031.jpg)

</details>

```text
Predictive 파싱표구성

     2. FOLLOW 계산
                       (5) FOLLOW(F)
     E → TE′                   T →FT′    FOLLOW(T)={$,),+}
     E′ → ＋TE′                   FOLLOW(F)⊃FIRST(T′)
     E′ → ε                               = {✽}
     T → FT′                   T →FT′  T′→ ε,
     T′ → ✽FT′                  FOLLOW(F)⊃FOLLOW(T)
     T′ → ε                               = { $, ), + }
     F → (E)                 ∴FOLLOW(F) = { $, ), +,✽}
     F → id
```

### PDF 32쪽

[원본 PDF 32쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=32)

<details>
<summary>32쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 32쪽](materials/lecture-pages/lecture-12/page-032.jpg)

</details>

```text
Predictive 파싱표

     for A →α ∈P do
         for a ∈FIRST(α) do
         M[A, a] :＝A →α;
                 if A ⇒ε then

                for b ∈FOLLOW(A) do
               M[A, b] :＝A →ε
```

### PDF 33쪽

[원본 PDF 33쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=33)

<details>
<summary>33쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 33쪽](materials/lecture-pages/lecture-12/page-033.jpg)

</details>

```text
id+id✽id          1) E → TE′E →TE′                     좌단유도과정
                             2) E′ → ＋TE′ →FT′E′ (T→FT′)
                             3) E′ → ε
  →idT′E′ (F→id)                             4) T →FT′
  →idE′  (T′→ε)           5) T′ → ✽FT′
                             6) T′ → ε
  →id+TE′ (E′→+TE′)                             7) F → (E)
  →id+FT′E′ (T→FT′)      8) F → id
                                    for A →α ∈P do  →id+idT′E′ (F→id)
                                    for a ∈FIRST(α) do
  →id+id✽FT′E′ (T′→✽FT′)                              M[A, a] :＝A →α;
  →id+id✽idT′E′ (F→id)                                                   if A → ε then
  →id+id✽idE′ (T′→ε)                                   for b ∈ FOLLOW(A) do
                            M[A, b] :＝A → ε  →id+id✽id  (E′→ε)
```

### PDF 34쪽

[원본 PDF 34쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=34)

<details>
<summary>34쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 34쪽](materials/lecture-pages/lecture-12/page-034.jpg)

</details>

```text
E → TE′   Predictiveid 파싱표 +     ✽        (       )     $
E′ → ＋TE′
E′ → ε      E  ETE′                ETE′
T →FT′
            E′T′ → ✽FT′
T′ → ε          T
F → (E)
F → id      T′
           F


        FIRST(E)= FIRST(T) = FIRST(F)= { (, id }
                               for A →α ∈P do
                               for a ∈FIRST(α) do
                          M[A, a] :＝A →α;
```

### PDF 35쪽

[원본 PDF 35쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=35)

<details>
<summary>35쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 35쪽](materials/lecture-pages/lecture-12/page-035.jpg)

</details>

```text
E → TE′   Predictiveid 파싱표 +     ✽        (       )     $
E′ → ＋TE′
E′ → ε      E  ETE′                ETE′
T →FT′
            E′T′ → ✽FT′
T′ → ε          T  TFT′                TFT′
F → (E)
F → id      T′
           F


        FIRST(E)= FIRST(T) = FIRST(F)= { (, id }
                               for A →α ∈P do
                               for a ∈FIRST(α) do
                          M[A, a] :＝A →α;
```

### PDF 36쪽

[원본 PDF 36쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=36)

<details>
<summary>36쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 36쪽](materials/lecture-pages/lecture-12/page-036.jpg)

</details>

```text
E → TE′   Predictiveid 파싱표 +     ✽        (       )     $
E′ → ＋TE′
E′ → ε      E  ETE′                ETE′
T →FT′
            E′T′ → ✽FT′
T′ → ε          T  TFT′                TFT′
F → (E)
F → id      T′
           F   Fid                  F(E)


        FIRST(E)= FIRST(T) = FIRST(F)= { (, id }
                               for A →α ∈P do
                               for a ∈FIRST(α) do
                          M[A, a] :＝A →α;
```

### PDF 37쪽

[원본 PDF 37쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=37)

<details>
<summary>37쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 37쪽](materials/lecture-pages/lecture-12/page-037.jpg)

</details>

```text
E → TE′                      id      +     ✽        (       )     $
E′ → ＋TE′
E′ → ε      E  ETE′                ETE′
T →FT′
            E′       E′+TE′T′ → ✽FT′
T′ → ε          T  TFT′                TFT′
F → (E)
F → id      T′
           F  Fid                  F(E)

        FIRST(E)= FIRST(T) = FIRST(F)= { (, id }
        FIRST(E′)= { +,ε}
```

### PDF 38쪽

[원본 PDF 38쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=38)

<details>
<summary>38쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 38쪽](materials/lecture-pages/lecture-12/page-038.jpg)

</details>

```text
E → TE′                      id      +     ✽        (       )     $
E′ → ＋TE′
E′ → ε      E  ETE′                ETE′
T →FT′
            E′       E′+TE′T′ → ✽FT′
T′ → ε          T  TFT′                TFT′
F → (E)
F → id      T′              T′✽FT′
           F   Fid                  F(E)

        FIRST(E)= FIRST(T) = FIRST(F)= { (, id }
        FIRST(E′)= { +,ε}
        FIRST(T′)= { ✽,ε}
```

### PDF 39쪽

[원본 PDF 39쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=39)

<details>
<summary>39쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 39쪽](materials/lecture-pages/lecture-12/page-039.jpg)

</details>

```text
Predictiveid      +파싱표  ✽        (       )     $
E  ETE′                ETE′
E′       E′+TE′
T TFT′                TFT′
T′              T′✽FT′
F  Fid                  F(E)

                                     E → TE′
   FOLLOW(E′)= { ), $ }                                  E′→ ε
                                    T →FT′     if A → ε then
   for b ∈ FOLLOW(A) do             T′→ ✽FT′
     M[A, b] :＝A → ε                T′→ε
```

### PDF 40쪽

[원본 PDF 40쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=40)

<details>
<summary>40쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 40쪽](materials/lecture-pages/lecture-12/page-040.jpg)

</details>

```text
Predictiveid      +파싱표  ✽        (       )     $
E  ETE′                ETE′
E′       E′+TE′              E′ε E′ε
T TFT′                TFT′                    if A → ε then
T′           for b ∈ FOLLOW(A)T′*FT′  do
            M[A, b] :＝A → εF  Fid                  F(E)

                                     E → TE′
   FOLLOW(E′)= { ), $ }                                  E′→ ε
                                    T →FT′
                                  T′→ ✽FT′
                                  T′→ ε
```

### PDF 41쪽

[원본 PDF 41쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=41)

<details>
<summary>41쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 41쪽](materials/lecture-pages/lecture-12/page-041.jpg)

</details>

```text
idPredictive+ 파싱표 ✽        (       )     $
E  ETE′                 ETE′                       if A → ε then
E′        E′+TE′for b ∈ FOLLOW(A) do   E′ε E′ε
             M[A, b] :＝A → εT  TFT′                 TFT′
T′        T′ε  T′✽FT′       T′ε T′ε
F   Fid                   F(E)

                                       E → TE′
    FOLLOW(E′)= { ), $ }                                    E′→ ε
    FOLLOW(T′)= { +, ), $ }            T →FT′
                                   T′→ ✽FT′
                                   T′→ ε
```

### PDF 42쪽

[원본 PDF 42쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=42)

<details>
<summary>42쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 42쪽](materials/lecture-pages/lecture-12/page-042.jpg)

</details>

```text
Predictive 파싱표


      VT             id      +     ✽        (      )     $
    VN
    E  ETE′               ETE′

     E′       E′+TE′             E′ε E′ε

    T  TFT′               TFT′

     T′       T′ε  T′✽FT′      T′ε T′ε

    F   Fid                  F(E)

                                                                                                                              .
```

### PDF 43쪽

[원본 PDF 43쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=43)

<details>
<summary>43쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 43쪽](materials/lecture-pages/lecture-12/page-043.jpg)

</details>

```text
Predictive 구문분석
```

### PDF 44쪽

[원본 PDF 44쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=44)

<details>
<summary>44쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 44쪽](materials/lecture-pages/lecture-12/page-044.jpg)

</details>

```text
Predictive스택  파싱표문자열   생성규칙             1) E → TE′
                                                  2) E′ → ＋TE′
$E          id+id✽id$     1                                                  3) E′ → ε
                                                  4) T →FT′$E′T          Id+id*id$     4       id      +     ✽        (       )     $                                                  5) T′ → ✽FT′
$E′T′FE ETE′     Id+id*id$     8ETE′           6) T′ → ε
                                                  7) F → (E)$E′T′idE′       E′+TE′Id+id*id$           E′ε E′ε                                                  8) F → id
T TFT′                TFT′$E′T′          +id*id$     6
T′       T′ε  T′✽FT′      T′ε T′ε$E′             +id*id$     2
F  Fid                  F(E)
```

### PDF 45쪽

[원본 PDF 45쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=45)

<details>
<summary>45쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 45쪽](materials/lecture-pages/lecture-12/page-045.jpg)

</details>

```text
Predictive스택  파싱표문자열   생성규칙             1) E → TE′
                                                  2) E′ → ＋TE′
$E          id+id✽id$     1                                                  3) E′ → ε
                                                  4) T →FT′$E′T        id+id✽id$     4
                                                  5) T′ → ✽FT′
$E′T′F       Id+id*id$     8                 6) T′ → ε       id      +     ✽        (       )     $
                                                  7) F → (E)
$E′T′idE ETE′     Id+id*id$     ETE′                                                  8) F → id
$E′T′E′       E′+TE′+id*id$     6     E′ε E′ε
T TFT′                TFT′$E′             +id*id$     2
T′       T′ε  T′✽FT′      T′ε T′ε$E′T+          +id*id$
F  Fid                  F(E)$E′T             Id*id$     4
```

### PDF 46쪽

[원본 PDF 46쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=46)

<details>
<summary>46쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 46쪽](materials/lecture-pages/lecture-12/page-046.jpg)

</details>

```text
Predictive스택  파싱표문자열   생성규칙             1) E → TE′
                                                  2) E′ → ＋TE′
$E          id+id✽id$     1                                                  3) E′ → ε
                                                  4) T →FT′$E′T        id+id✽id$     4
                                                  5) T′ → ✽FT′
$E′T′F      id+id✽id$     8                 6) T′ → ε
                                                  7) F → (E)
$E′T′id       id+id*id$       id      +     ✽        (       )     $                                                  8) F → id
$E′T′E′       E′+TE′+id*id$     6     E′ε E′ε
$E′T TFT′       +id*id$     2TFT′
T′       T′ε  T′✽FT′      T′ε T′ε$E′T+          +id*id$
F  Fid                  F(E)$E′T             Id*id$     4
```

### PDF 47쪽

[원본 PDF 47쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=47)

<details>
<summary>47쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 47쪽](materials/lecture-pages/lecture-12/page-047.jpg)

</details>

```text
Predictive스택  파싱표문자열   생성규칙             1) E → TE′
                                                  2) E′ → ＋TE′
$E          id+id✽id$     1                 3) E′ → ε
                                                  4) T →FT′$E′T        id+id✽id$     4
                                                  5) T′ → ✽FT′
$E′T′F      id+id✽id$     8                 6) T′ → ε
                                                  7) F → (E)
$E′T′id     id+id✽id$                                                  8) F → id
$     id      +     $ ✽        (       )     $
$E′       E′+TE′  $           E′ε E′ε
T TFT′                TFT′$                $
T′       T′ε  T′✽FT′      T′ε T′ε$                $
F  Fid                  F(E)
```

### PDF 48쪽

[원본 PDF 48쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=48)

<details>
<summary>48쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 48쪽](materials/lecture-pages/lecture-12/page-048.jpg)

</details>

```text
Predictive스택  파싱표문자열   생성규칙             1) E → TE′
                                                  2) E′ → ＋TE′
$E          id+id✽id$     1                 3) E′ → ε
                                                  4) T →FT′$E′T        id+id✽id$     4
                                                  5) T′ → ✽FT′
$E′T′F      id+id✽id$     8                 6) T′ → ε
                                                  7) F → (E)
$E′T′id     id+id✽id$                                                  8) F → id
$E′T′        +id✽id$     6
$E′   id      + +id*id$ ✽   2   (       )     $
E′       E′+TE′              E′ε E′ε$E′T+          +id*id$
T  TFT′                TFT′
$E′T             Id*id$     4T′        T′ε  T′✽FT′      T′ε T′ε
F   Fid                  F(E)
```

### PDF 49쪽

[원본 PDF 49쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=49)

<details>
<summary>49쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 49쪽](materials/lecture-pages/lecture-12/page-049.jpg)

</details>

```text
Predictive스택  파싱표문자열   생성규칙             1) E → TE′
                                                  2) E′ → ＋TE′
$E          id+id✽id$     1                 3) E′ → ε
                                                  4) T →FT′$E′T        id+id✽id$     4
                                                  5) T′ → ✽FT′
$E′T′F      id+id✽id$     8                 6) T′ → ε
                                                  7) F → (E)
$E′T′id     id+id✽id$                                                  8) F → id
$E′T′        +id✽id$     6
$E′          +id✽id$     2
$E′T+id      + +id*id$ ✽        (       )     $
E′       E′+TE′              E′ε E′ε$E′T             Id*id$     4
T TFT′                TFT′
T′       T′ε  T′✽FT′      T′ε T′ε
```

### PDF 50쪽

[원본 PDF 50쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=50)

<details>
<summary>50쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 50쪽](materials/lecture-pages/lecture-12/page-050.jpg)

</details>

```text
Predictive스택  파싱표문자열   생성규칙             1) E → TE′
                                                  2) E′ → ＋TE′
$E          id+id✽id$     1                 3) E′ → ε
                                                  4) T →FT′$E′T        id+id✽id$     4
                                                  5) T′ → ✽FT′
$E′T′F      id+id✽id$     8                 6) T′ → ε
                                                  7) F → (E)
$E′T′id     id+id✽id$                                                  8) F → id
$E′T′        +id✽id$     6
$E′          +id✽id$     2
$E′T+id      + +id*id$ ✽        (      )     $
E′       E′+TE′              E′ε E′ε$E′T             Id*id$     4
T TFT′                TFT′
T′       T′ε  T′✽FT′      T′ε T′ε
```

### PDF 51쪽

[원본 PDF 51쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=51)

<details>
<summary>51쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 51쪽](materials/lecture-pages/lecture-12/page-051.jpg)

</details>

```text
Predictive스택  파싱표문자열   생성규칙             1) E → TE′
                                                  2) E′ → ＋TE′
$E          id+id✽id$     1                 3) E′ → ε
                                                  4) T →FT′$E′T        id+id✽id$     4
                                                  5) T′ → ✽FT′
$E′T′F      id+id✽id$     8                 6) T′ → ε
                                                  7) F → (E)
$E′T′id     id+id✽id$                                                  8) F → id
$E′T′        +id✽id$     6
$E′          +id✽id$     2
$E′T+        +id✽id$
$E′T          id✽id$     4
```

### PDF 52쪽

[원본 PDF 52쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=52)

<details>
<summary>52쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 52쪽](materials/lecture-pages/lecture-12/page-052.jpg)

</details>

```text
Predictive스택  파싱표문자열   생성규칙             1) E → TE′
                                                  2) E′ → ＋TE′
$E          id+id✽id$     1                 3) E′ → ε
                                                  4) T →FT′$E′T        id+id✽id$     4
                                                  5) T′ → ✽FT′
$E′T′F      id+id✽id$     8                 6) T′ → ε
                                                  7) F → (E)
$E′T′id     id+id✽id$                                                  8) F → id
$E′T′        +id✽id$     6
$E′          +id✽id$     2
$E′T+        +id✽id$             id       +
                           E′        E′+TE′$E′T          id✽id$     4
                       T  TFT′
$E′T′F        id✽id$     8
                          T′        T′ε
```

### PDF 53쪽

[원본 PDF 53쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=53)

<details>
<summary>53쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 53쪽](materials/lecture-pages/lecture-12/page-053.jpg)

</details>

```text
Predictive스택  파싱표문자열   생성규칙              1) E → TE′
                                                  2) E′ → ＋TE′
$E′T′F        id✽id$     8                 3) E′ → ε
                                                  4) T →FT′$E′T′id       id✽id$
                                                  5) T′ → ✽FT′
                                                  6) T′ → ε$E′T′id      +  ✽id$ ✽   5  (       )     $
                                                  7) F → (E)E′       E′+TE′              E′ε E′ε$E′T′F*                  *id$                                                  8) F → idT TFT′                TFT′
$E′T′F            id$     8T′       T′ε  T′✽FT′      T′ε T′ε
$E′T′id            id$F  Fid                  F(E)
$E′T′             id$     6
$                $
$                $
```

### PDF 54쪽

[원본 PDF 54쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=54)

<details>
<summary>54쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 54쪽](materials/lecture-pages/lecture-12/page-054.jpg)

</details>

```text
Predictive스택  파싱표문자열   생성규칙              1) E → TE′
                                                  2) E′ → ＋TE′
$E′T′F        id✽id$     8                 3) E′ → ε
                                                  4) T →FT′$E′T′id       id✽id$
                                                  5) T′ → ✽FT′
$E′T′         ✽id$     5                 6) T′ → ε
                                                  7) F → (E)
$E′T′F✽       ✽id$                                                  8) F → id
$E′T′Fid      +    id$ ✽   8  (       )     $
E′       E′+TE′              E′ε E′ε$E′T′id            id$
T TFT′                TFT′
$E′T′             id$     6
T′       T′ε  T′✽FT′      T′ε T′ε
$E′              $     3F  Fid                  F(E)
$                $
```

### PDF 55쪽

[원본 PDF 55쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=55)

<details>
<summary>55쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 55쪽](materials/lecture-pages/lecture-12/page-055.jpg)

</details>

```text
Predictive스택  파싱표문자열   생성규칙              1) E → TE′
                                                  2) E′ → ＋TE′
$E′T′F        id✽id$     8                 3) E′ → ε
                                                  4) T →FT′$E′T′id       id✽id$
                                                  5) T′ → ✽FT′
$E′T′         ✽id$     5                 6) T′ → ε
                                                  7) F → (E)
$E′T′F✽       ✽id$                                                  8) F → id
$E′T′F            id$     8
$E′T′id            id$
$E′T′id      +    id$ ✽   6  (       )     $
T TFT′               TFT′$E′              $     3
T′       T′ε  T′✽FT′      T′ε T′ε
$                $
F  Fid                 F(E)
```

### PDF 56쪽

[원본 PDF 56쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=56)

<details>
<summary>56쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 56쪽](materials/lecture-pages/lecture-12/page-056.jpg)

</details>

```text
Predictive스택  파싱표문자열   생성규칙              1) E → TE′
                                                  2) E′ → ＋TE′
$E′T′F        id✽id$     8                 3) E′ → ε
                                                  4) T →FT′$E′T′id       id✽id$
                                                  5) T′ → ✽FT′
$E′T′         ✽id$     5                 6) T′ → ε
                                                  7) F → (E)
$E′T′F✽       ✽id$                                                  8) F → id
$E′T′F            id$     8
$E′T′id            id$
$E′T′            $     6
       id      +     ✽        (       )     $$E′              $     3
T′       T′ε  T′✽FT′      T′ε T′ε$                $
F  Fid                 F(E)
```

### PDF 57쪽

[원본 PDF 57쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=57)

<details>
<summary>57쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 57쪽](materials/lecture-pages/lecture-12/page-057.jpg)

</details>

```text
Predictive스택  파싱표문자열   생성규칙              1) E → TE′
                                                  2) E′ → ＋TE′
$E′T′F        id✽id$     8                 3) E′ → ε
                                                  4) T →FT′$E′T′id       id✽id$
                                                  5) T′ → ✽FT′
$E′T′         ✽id$     5                 6) T′ → ε
                                                  7) F → (E)
$E′T′F✽       ✽id$                                                  8) F → id
$E′T′F            id$     8
$E′T′id            id$
$E′T′            $     6
                                             )     $$E′              $     3
                                 E′ E′ε E′ε
$                $                            T
```

### PDF 58쪽

[원본 PDF 58쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=58)

<details>
<summary>58쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 58쪽](materials/lecture-pages/lecture-12/page-058.jpg)

</details>

```text
스택        문자열        생성규칙
  Predictive 파싱표                               1) E → TE′$E                        id+id✽id$         1                                                  2) E′ → ＋TE′
$E′T                      id+id✽id$         4
                                                  3) E′ → ε
$E′T′F                    id+id✽id$         8
                                                  4) T →FT′$E′T′id                    id+id✽id$
                                                  5) T′ → ✽FT′$E′T′                      +id✽id$         6
                                                  6) T′ → ε$E′                        +id✽id$         2
                                                  7) F → (E)$E′T+                      +id✽id$
$E′T                        id✽id$         4                  8) F → id
$E′T′F                      id✽id$         8
$E′T′id                      id✽id$
$E′T′                       ✽id$         5
$E′T′F✽                    ✽id$
$E′T′F                            id$         8
$E′T′id                            id$
$E′T′                         $         6
$E′                           $         3
$                             $
```

### PDF 59쪽

[원본 PDF 59쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=59)

<details>
<summary>59쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 59쪽](materials/lecture-pages/lecture-12/page-059.jpg)

</details>

```text
스택    문자열         생성규칙
  Predictive 파싱표                               1) E → TE′$E           id+id*id$ E            1                                                  2) E′ → ＋TE′
$E′T         Id+id*id$ →TE′        4
                                                  3) E′ → ε
$E′T′F       Id+id*id$ →FT′E′ (T→FT′)8
                                                  4) T →FT′
$E′T′id      Id+id*id$ →idT′E′ (F→id)
                                                  5) T′ → ✽FT′$E′T′          +id*id$              6
                                                  6) T′ → ε$E′            +id*id$ →idE′  (T′→ε) 2
                                                  7) F → (E)$E′T+         +id*id$ →id+TE′ (E′→+TE′)
$E′T            Id*id$              4                      8) F → id
$E′T′F          id*id$ →id+FT′E′ (T→FT′)8
$E′T′id         id*id$ →id+idT′E′ (F→id)
$E′T′             *id$              5
$E′T′F✽          *id$ →id+id✽FT′E′ (T′→✽FT′)
$E′T′F            id$              8
$E′T′id            id$ →id+id✽idT′E′ (F→id)
$E′T′            $              6
$E′              $ →id+id✽idE′ (T′→ε)3
$                $ →id+id✽id  (E′→ε)
```

### PDF 60쪽

[원본 PDF 60쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=60)

<details>
<summary>60쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 60쪽](materials/lecture-pages/lecture-12/page-060.jpg)

</details>

```text
요약

 1    Top-Down 구문분석


 2     Recursive-descent 구문분석


 3      Predictive 파싱표


 4      Predictive 구문분석
```

### PDF 61쪽

[원본 PDF 61쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=61)

<details>
<summary>61쪽 원본 이미지</summary>

![컴파일러구성 12강 PDF 61쪽](materials/lecture-pages/lecture-12/page-061.jpg)

</details>

```text
다음시간안내

 13강학습내용



     1    구문분석기생성기


     2     YACC의기능


     3       YACC 입력명세서


     4     YACC의활용사례
```
