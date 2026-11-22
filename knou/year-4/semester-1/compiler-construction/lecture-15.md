# 15강. 최적화와 목적코드 생성

- 과목: 컴파일러구성
- 원본: [강의 PDF](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf) · 99쪽
- 작성 방식: PDF 기반 핵심 정리 + 전체 페이지 변환

## 핵심 정리

동일한 피연산자 값으로 반복되는 공통 식의 계산 결과를 재사용한다. 중간에 B 또는 C가 바뀌면 재사용 가능성을 다시 판단해야 한다.

코드 이동은 루프 불변 계산을 밖으로 옮기는 기법이다. 값이 변하는 식을 무조건 이동하면 프로그램 의미가 달라진다.

## 복습 질문

1. B와 C가 바뀌지 않는 구간에서 여러 번 등장하는 B+C를 T에 한 번 계산해 재사용하는 최적화는?
2. 다음 설명은 옳은가? 루프 밖으로 B+C 계산을 옮기려면 루프 실행 동안 관련 값이 불변인지 확인해야 한다.

<details>
<summary>정답과 해설</summary>

1. **공통부분식 제거** 동일한 피연산자 값으로 반복되는 공통 식의 계산 결과를 재사용한다. 중간에 B 또는 C가 바뀌면 재사용 가능성을 다시 판단해야 한다.
2. **O** 코드 이동은 루프 불변 계산을 밖으로 옮기는 기법이다. 값이 변하는 식을 무조건 이동하면 프로그램 의미가 달라진다.

</details>

## PDF 전체 강의 내용

아래는 원본의 모든 페이지를 순서대로 옮긴 자료입니다. 페이지별 이미지는 수식·도표·코드의 배치를 보존합니다. 변환 텍스트는 PDF 텍스트 추출 결과로 수식·표의 배치나 읽기 순서가 달라질 수 있습니다. 정확한 표기와 시각 정보는 각 페이지 이미지 또는 PDF를 확인하세요.

원본 PDF와 페이지 이미지는 `materials/` 아래에 있어 Git 추적에서 제외됩니다.

### PDF 1쪽

[원본 PDF 1쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=1)

<details>
<summary>1쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 1쪽](materials/lecture-pages/lecture-15/page-001.jpg)

</details>

```text
15강최적화와목적코드생성
```

### PDF 2쪽

[원본 PDF 2쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=2)

<details>
<summary>2쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 2쪽](materials/lecture-pages/lecture-15/page-002.jpg)

</details>

```text
목차

 1   실행시간의최적화


 2   기억용량의최적화


 3   목적코드생성


 3.13.1   산술식의목적코드생성- 알고리즘1, 2, 3


 3.23.2   논리식의목적코드생성
```

### PDF 3쪽

[원본 PDF 3쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=3)

<details>
<summary>3쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 3쪽](materials/lecture-pages/lecture-15/page-003.jpg)

</details>

```text
목적코드생성


           컴파일러  고급언어           저급언어



        어  구  의  중     코
                    최
        휘  문  미  간     드
                    적
        분  분  분  코     생
                    화
        석  석  석  드     성
```

### PDF 4쪽

[원본 PDF 4쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=4)

<details>
<summary>4쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 4쪽](materials/lecture-pages/lecture-15/page-004.jpg)

</details>

```text
실행시간의최적화
```

### PDF 5쪽

[원본 PDF 5쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=5)

<details>
<summary>5쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 5쪽](materials/lecture-pages/lecture-15/page-005.jpg)

</details>

```text
실행시간최적화

    (1) 공통부분식(common subexpression) 제거

     A : = B + C + D;         T1 : = B + C;
                       A : = T1 + D;
     E : = B + C + F;
                         E : = T1 + F;
     K : = (B + C) ✽G;     K : =  ✽G;                                  T1

            B + C 는모두공통
```

### PDF 6쪽

[원본 PDF 6쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=6)

<details>
<summary>6쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 6쪽](materials/lecture-pages/lecture-15/page-006.jpg)

</details>

```text
실행시간최적화

    (2) 상수전파(constant propagation)

   컴파일시에상수를포함하는연산을계산

      X := 3.14;
      Y := 2 ✽X;



      Y := 6.28; 로변환
                                                                                                 .
```

### PDF 7쪽

[원본 PDF 7쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=7)

<details>
<summary>7쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 7쪽](materials/lecture-pages/lecture-15/page-007.jpg)

</details>

```text
실행시간최적화

    (3) 코드이동(code motion)

    루프불변코드를루프바로전위치로이동

                               T : = B + C
          For i : = 1 to 1000 do                                     For i : = 1 to 1000 do
            begin                                     begin
       …
                   …
          A : = B + C;                              A : = T;
       …                   …

           end                    end
```

### PDF 8쪽

[원본 PDF 8쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=8)

<details>
<summary>8쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 8쪽](materials/lecture-pages/lecture-15/page-008.jpg)

</details>

```text
실행시간최적화- 내적계산

    (3) 코드이동(code motion)

         begin
          PROD :＝0;
                          i :＝1;
             repeat
             begin
           PROD :＝PROD + A[i] ✽B[i];
                               i :＝i + 1;
            end
                until  i ≤ 200
        end
```

### PDF 9쪽

[원본 PDF 9쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=9)

<details>
<summary>9쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 9쪽](materials/lecture-pages/lecture-15/page-009.jpg)

</details>

```text
실행시간최적화- 내적계산         PROD :＝PROD + A[i] ✽B[i];

    (1) PROD :＝0                    PROD := 0                3주소코드                                                                                                       i := 1  B1    (2) i :＝1
    (3) T1 :＝4 ✽i
                                        T1 := 4 ✽i    (4) T2 :＝addr(A) - 4
                                        T2 := addr(A) - 4 루프불변
    (5) T3 :＝T2[T1] // A[i] 계산                                        T3 := T2[T1]
                                                := addr(B) - 4 루프불변    (6) T4 :＝addr(B) - 4              T4
    (7) T5 :＝T4[T1] // B[i] 계산          T5 := T4[T1]
                                        T6 := T3 ✽T5    (8) T6 :＝T3 ✽T5                              PROD := PROD + T6
    (9) PROD :＝PROD + T6                                                                                  i := i + 1
   (10) i :＝i + 1                                      if i ≤ 200 then goto                                                          B2
   (11) if i ≤ 200 then goto (3)                   B2
```

### PDF 10쪽

[원본 PDF 10쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=10)

<details>
<summary>10쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 10쪽](materials/lecture-pages/lecture-15/page-010.jpg)

</details>

```text
실행시간최적화- 내적계산  코드이동  PROD :＝PROD + A[i] ✽B[i];

           PROD := 0              B1                                   PROD := 0
                                        i := 1  B1                                                                                                         i := 1
                 := 4 ✽i                 B3            T1                                         := addr[A] - 4                                               T2                                     루프불변            T2 := addr(A) - 4                          := addr[B] - 4                                               T4
            T3 := T2[T1]
            T4 := addr(B) - 4                                          T1 := 4 ✽i                :=  +4                                                               T1   T1            T5 := T4[T1]                                          T3 := T2[T1]
            T6 := T3 ✽T5                                          T5 := T4[T1]
         PROD := PROD + T6                                          T6 := T3 ✽T5                            B2                         i := i + 1
                                PROD := PROD + T6
                     if i ≤ 200 then goto B2                                                                                       i := i + 1
                     B2                                                                        if i ≤ 200 then goto B2
```

### PDF 11쪽

[원본 PDF 11쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=11)

<details>
<summary>11쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 11쪽](materials/lecture-pages/lecture-15/page-011.jpg)

</details>

```text
실행시간최적화- 내적계산  코드이동  PROD :＝PROD + A[i] ✽B[i];

  루프에서값이일률적으로변하는귀납변수최적화: 연산의세기경감

                         PROD := 0
                                                                              i := 1                                           B1
                      T1 := 0
                               T2 := addr[A] - 4
                               T4 := addr[B] - 4                                            B3        복사전파
                                                                      l-value                         T1 := T1 +4                   T1 := 4 ✽i
                               → r-value                         T3 := T2[T1]
                                            T1 := T1 +4                         T5 := T4[T1]
                  B2  T6 := T3 ✽T5        T6 := T2[T1] + T4[T1]
                                  PROD := PROD + T6                   PROD := PROD + T6
                                                                                             i := i + 1                                                    i := i + 1
                                                                              if i ≤ 200B2then goto B2                                            if i ≤ 200 then goto B2
```

### PDF 12쪽

[원본 PDF 12쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=12)

<details>
<summary>12쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 12쪽](materials/lecture-pages/lecture-15/page-012.jpg)

</details>

```text
실행시간최적화

    (4) 루프의융합(loop fusion)

   여러개의루프를하나의루프로만드는것


         for i : = 1 to 100
         A[i] : = 10;

         for j : = 1 to 100

         B[j] : = 5 + C[j];
```

### PDF 13쪽

[원본 PDF 13쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=13)

<details>
<summary>13쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 13쪽](materials/lecture-pages/lecture-15/page-013.jpg)

</details>

```text
실행시간최적화

    (4) 루프의융합(loop fusion)

   여러개의루프를하나의루프로만드는것


         for i : = 1 to 100
                                 for i : = 1 to 100
         A[i] : = 10;
                                A[i] : = 10;
         for j : = 1 to 100
                                B[i] : = 5 + C[i];
         B[j] : = 5 + C[j];
```

### PDF 14쪽

[원본 PDF 14쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=14)

<details>
<summary>14쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 14쪽](materials/lecture-pages/lecture-15/page-014.jpg)

</details>

```text
실행시간최적화

    (5) 루프전개(loop unrolling) 빠른계산을위해서루프를펼친다.

      begin                 begin
                                                                     i :＝1                 i :＝1
                                   while i ≤ 100 do
         while i ≤ 100 do                                  begin
         begin                    A(i) :＝0;
           A(i) :＝0;                            i :＝i + 1;
                                       A(i) :＝0;
                      i :＝i + 1;
                                                                          i :＝i + 1;
        end                              end
       end.                   end.
```

### PDF 15쪽

[원본 PDF 15쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=15)

<details>
<summary>15쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 15쪽](materials/lecture-pages/lecture-15/page-015.jpg)

</details>

```text
실행시간최적화

    (5) 루프전개(loop unrolling)
                                          Store, 조건부분기명령의경우
                        효과가반감될수있다.        DO 10  i :＝1, 100
      10   A(i) :＝B(i) + C(i)



            DO 10  i :＝1, 100, 2
                      A(i) :＝B(i) + C(i)

             10  A(i+1) :＝B(i+1) + C(i+1)
```

### PDF 16쪽

[원본 PDF 16쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=16)

<details>
<summary>16쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 16쪽](materials/lecture-pages/lecture-15/page-016.jpg)

</details>

```text
실행시간최적화

    (6) 프로시저호출의전개

    프로시저를호출하는곳에서호출되는
     프로시저의본체를전개

          procedure P(X : integer);    P(5)
              begin
         X=5     if X < 10 then A :＝X + 2       A : = 7
                        else A :＝X ✽2
            end
```

### PDF 17쪽

[원본 PDF 17쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=17)

<details>
<summary>17쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 17쪽](materials/lecture-pages/lecture-15/page-017.jpg)

</details>

```text
실행시간최적화

    (6) 프로시저호출의전개

    프로시저를호출하는곳에서호출되는
     프로시저의본체를전개

          procedure P(X : integer);    P(5)
              begin
         X=5     if X < 10 then A :＝X + 2       A : = 7               A : = 7
                      else A :＝X ✽2
                     상수전파
            end
```

### PDF 18쪽

[원본 PDF 18쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=18)

<details>
<summary>18쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 18쪽](materials/lecture-pages/lecture-15/page-018.jpg)

</details>

```text
실행시간최적화

    (7) 불필요한코드의제거
                  if A ＝B then goto L3
          A :＝2

          goto L5
        L3 : if A ＝B then goto L5
        A :＝3  도달불가능한코드

        L5 :
```

### PDF 19쪽

[원본 PDF 19쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=19)

<details>
<summary>19쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 19쪽](materials/lecture-pages/lecture-15/page-019.jpg)

</details>

```text
실행시간최적화

    (7) 불필요한코드의제거
                  if A ＝B then goto L3
          A :＝2

          goto L5
        L3 : if A ＝B then goto L5


        L5 :
```

### PDF 20쪽

[원본 PDF 20쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=20)

<details>
<summary>20쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 20쪽](materials/lecture-pages/lecture-15/page-020.jpg)

</details>

```text
실행시간최적화

    (8) 복사전파(copy propagation)

    치환문을삭제하고삭제된치환문의
          l-value 대신에r-value를사용하는방법

        A : = B
       …

        C : = A + D

       A에대한값의변동이전혀없다면
        C : = B + D
```

### PDF 21쪽

[원본 PDF 21쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=21)

<details>
<summary>21쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 21쪽](materials/lecture-pages/lecture-15/page-021.jpg)

</details>

```text
실행시간최적화

    (9) 식의연산순서변경(rearranging expression)

    연산식A ✽B – C ✽D

       LOAD  R0,  A
       MULT  R0,  B           LOAD  R0, C
       STORE  R0, TEMP1       MULT  R0, D
       LOAD  R0,  C           STORE  R0, TEMP1
       MULT  R0, D           LOAD  R0, A
       STORE  R0, TEMP2       MULT  R0, B
       LOAD  R0, TEMP1        SUBT  R0, TEMP1
       SUBT  R0, TEMP2
                                                               .
```

### PDF 22쪽

[원본 PDF 22쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=22)

<details>
<summary>22쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 22쪽](materials/lecture-pages/lecture-15/page-022.jpg)

</details>

```text
실행시간최적화

    (10) 중복된로드, 저장명령문제거

           X :＝Y;
            Z :＝X + 1;

           LOAD   R1,  Y
           STORE  R1,  X
           LOAD   R1,  X      불필요
          ADD    R1,  1
           STORE R1,  Z
```

### PDF 23쪽

[원본 PDF 23쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=23)

<details>
<summary>23쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 23쪽](materials/lecture-pages/lecture-15/page-023.jpg)

</details>

```text
실행시간최적화

    (11) 제어흐름의최적화

    3-주소코드

          goto L1         goto L2
     …       …
        L1 : goto L2       L1 : goto L2
```

### PDF 24쪽

[원본 PDF 24쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=24)

<details>
<summary>24쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 24쪽](materials/lecture-pages/lecture-15/page-024.jpg)

</details>

```text
실행시간최적화

    (12) 식의대수학적간소화

   식을간소화
           Y :＝X + 0
     또는Y :＝X ✽1

    Y :＝X
```

### PDF 25쪽

[원본 PDF 25쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=25)

<details>
<summary>25쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 25쪽](materials/lecture-pages/lecture-15/page-025.jpg)

</details>

```text
실행시간최적화

    (13) 연산의세기경감

   보다빠른계산을하기위해서연산자를변경한다.

     X ✽✽2 X ✽X

     X ✽2 X + X
```

### PDF 26쪽

[원본 PDF 26쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=26)

<details>
<summary>26쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 26쪽](materials/lecture-pages/lecture-15/page-026.jpg)

</details>

```text
실행시간최적화

    (14) 결합변경

     여러개의문장들을보다효율적인문장으로변경
                         if A > B then goto L2
              goto L3
            L2 :


                          if A ≤ B then goto L3
            L2 :
```

### PDF 27쪽

[원본 PDF 27쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=27)

<details>
<summary>27쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 27쪽](materials/lecture-pages/lecture-15/page-027.jpg)

</details>

```text
실행시간최적화

                     루프에서값이일률적으로변하는변수   (15) 귀납변수최적화

                         PROD := 0
                                                                     i := 1                                           B1

                               T2 := addr[A] - 4
                               T4 := addr[B] - 4                                            B3

                         T1 := 4 ✽i
                         T3 := T2[T1]
                         T5 := T4[T1]
                         T6 := T3 ✽T5
                   PROD := PROD + T6
                                                    i := i + 1
                                              B2                                            if i ≤ 200 then goto B2
```

### PDF 28쪽

[원본 PDF 28쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=28)

<details>
<summary>28쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 28쪽](materials/lecture-pages/lecture-15/page-028.jpg)

</details>

```text
실행시간최적화

                     루프에서값이일률적으로변하는변수   (15) 귀납변수최적화

                         PROD := 0
                                                                    i := 1                                           B1
                     T1 := 0
                               T2 := addr[A] - 4
                               T4 := addr[B] - 4                                            B3

                         T1 := T1 +4          연산세기경감
                         T3 := T2[T1]                                                   T1 := 4 ✽i
                         T5 := T4[T1]
                         T6 := T3 ✽T5
                   PROD := PROD + T6
                                                    i := i + 1
                                              B2                                            if i ≤ 200 then goto B2
                                                                             .
```

### PDF 29쪽

[원본 PDF 29쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=29)

<details>
<summary>29쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 29쪽](materials/lecture-pages/lecture-15/page-029.jpg)

</details>

```text
기억용량의최적화
```

### PDF 30쪽

[원본 PDF 30쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=30)

<details>
<summary>30쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 30쪽](materials/lecture-pages/lecture-15/page-030.jpg)

</details>

```text
기억용량최적화

   상수전파         앞에서소개한대부분의                       방법들이실행시간을
                           줄여주지만,
                         기억공간도줄여준다.   루프의융합

   복사전파

   연산순서변경

   중복된로드, 저장명령문제거

   레지스터할당등
```

### PDF 31쪽

[원본 PDF 31쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=31)

<details>
<summary>31쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 31쪽](materials/lecture-pages/lecture-15/page-031.jpg)

</details>

```text
기억용량최적화

   (1) 부프로그램화

     같은패턴이여러번나타나면

     부프로그램으로구성


   (2) 부분식끌어올리기

     같은식의연산이여러군데있으면

     하나의연산식을블록앞으로가져옴
```

### PDF 32쪽

[원본 PDF 32쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=32)

<details>
<summary>32쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 32쪽](materials/lecture-pages/lecture-15/page-032.jpg)

</details>

```text
최적화의구현

  여러방법들중에우선순위적용

    우선순위가항상최적화를보장하지는못함


  각각의방법들의적용방법

    최적화를요구하는사람들의취향에맞게
     자신의방법으로구현
```

### PDF 33쪽

[원본 PDF 33쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=33)

<details>
<summary>33쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 33쪽](materials/lecture-pages/lecture-15/page-033.jpg)

</details>

```text
목적코드생성




3.13.1  산술식의목적코드생성- 알고리즘1, 2, 3


3.23.2  논리식의목적코드생성
```

### PDF 34쪽

[원본 PDF 34쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=34)

<details>
<summary>34쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 34쪽](materials/lecture-pages/lecture-15/page-034.jpg)

</details>

```text
목적코드생성


           컴파일러  고급언어           저급언어



        어  구  의  중     코
                    최
        휘  문  미  간     드
                    적
        분  분  분  코     생
                    화
        석  석  석  드     성
```

### PDF 35쪽

[원본 PDF 35쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=35)

<details>
<summary>35쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 35쪽](materials/lecture-pages/lecture-15/page-035.jpg)

</details>

```text
코드의생성(Code Generation)

 세가지고려사항

   (1) 어떤명령어를선택할것인가?

               - 같은연산자에다양한명령어존재
   (2) 계산과정을어떤순서로할것인가?

              - 순서가연산레지스터(누산기) 개수와기억장소크기에영향

   (3) 피연산자를연산레지스터에어떻게배정할것인가?

               - 가능하면연산레지스터를많이사용하도록
```

### PDF 36쪽

[원본 PDF 36쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=36)

<details>
<summary>36쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 36쪽](materials/lecture-pages/lecture-15/page-036.jpg)

</details>

```text
산술식의목적코드생성
           - 알고리즘1, 2, 3

(A+B) / (C+D) – E ✽F
```

### PDF 37쪽

[원본 PDF 37쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=37)

<details>
<summary>37쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 37쪽](materials/lecture-pages/lecture-15/page-037.jpg)

</details>

```text
산술식의목적코드생성

  《알고리즘1》레지스터가한개인경우
      (1) 목적코드생성알고리즘
      (2) STORE Wi 명령, 임시기억장소사용
  《알고리즘2》레지스터가복수개인경우
    필요한레지스터개수인LABEL 수를구한후
   목적코드생성알고리즘
  《알고리즘3》레지스터개수가제한적인경우
     STORE Wi 명령, 임시기억장소사용한알고리즘


      산술식(A+B) / (C+D) – E ✽F
```

### PDF 38쪽

[원본 PDF 38쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=38)

<details>
<summary>38쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 38쪽](materials/lecture-pages/lecture-15/page-038.jpg)

</details>

```text
《알고리즘1》레지스터가한개인경우

    산술식의목적코드생성

산술식(A+B) / (C+D) – E ✽F
```

### PDF 39쪽

[원본 PDF 39쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=39)

<details>
<summary>39쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 39쪽](materials/lecture-pages/lecture-15/page-039.jpg)

</details>

```text
《알고리즘1》레지스터가한개인경우


1) 트리의근으로부터Traversal, 양쪽이모두잎이아니면
  오른쪽부분트리를먼저Traversal
2) 표1에따라목적코드생성루틴을호출
3) 두개의부분트리중한쪽이변수, Acc, W 이면
  부분트리를Traversal
4) 목적코드생성루틴호출후에는T 는Acc 가되므로부모
  노드로복귀하여알고리즘을반복한다.
5) 트리의근에대한목적코드생성루틴을호출하면끝난다.
```

### PDF 40쪽

[원본 PDF 40쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=40)

<details>
<summary>40쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 40쪽](materials/lecture-pages/lecture-15/page-040.jpg)

</details>

```text
《알고리즘1》레지스터가한개인경우

  표1. 목적코드생성루틴
             R
              변수V2         Acc          Wi     L
               LOAD V1       +,+, ✽일때✽일때    LOAD V1
                  op′ V2         op′ V1        op′ Wi
               T ← Acc       T ← Acc     T ← Acc
     변수V1                    -,-, // 일때일때              i ← i – 1
                                                                       i ← i + 1
                            STORE Wi
                            R ← Wi
                                             op′ Wi                  op′ V2         Acc                            T ← Acc               T ← Acc
                                                                                                    i ← i – 1
                                                                     i ← i + 1
    부분트리               STORE Wi
                            R ← Wi
```

### PDF 41쪽

[원본 PDF 41쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=41)

<details>
<summary>41쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 41쪽](materials/lecture-pages/lecture-15/page-041.jpg)

</details>

```text
《알고리즘1》레지스터가한개인경우

  표2. 목적코드생성루틴과알고리즘1
             R
            변수V2        Acc         Wi   부분트리     L
               LOAD V1      +,+, ✽일때✽일때   LOAD V1
                  op′ V2         op′ V1        op′ Wi
               T ← Acc       T ← Acc     T ← Acc
                                                -,-, // 일때일때             i ← i – 1     변수V1
                                                                       i ← i + 1
                            STORE Wi
                            R ← Wi                                       오른쪽
                                             op′ Wi      부분트리                  op′ V2         Acc                            T ← Acc        (우선)               T ← Acc                                                                                     traversal                                                                                                    i ← i – 1
                                                              i ← i + 1
              부분트리              부분트리    부분트리               STORE Wi                              traversal                             traversal
                          R ← Wi
```

### PDF 42쪽

[원본 PDF 42쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=42)

<details>
<summary>42쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 42쪽](materials/lecture-pages/lecture-15/page-042.jpg)

</details>

```text
《알고리즘1》레지스터가한개인경우

                  산술식의목적코드생성
              -

             /    ✽

       +     + E    F

   A     B C   D

      산술식(A+B) / (C+D) – E ✽F
```

### PDF 43쪽

[원본 PDF 43쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=43)

<details>
<summary>43쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 43쪽](materials/lecture-pages/lecture-15/page-043.jpg)

</details>

```text
《알고리즘1》레지스터가한개인경우


     T            L        R
                   ✽           -             /

           /  ✽                    +  +                            E  F

       +  + E F   A B C D

                      《알고리즘》양쪽이부분트리이면오른쪽
     A B C D            부분트리를먼저traversal

      산술식(A+B) / (C+D) – E ✽F
```

### PDF 44쪽

[원본 PDF 44쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=44)

<details>
<summary>44쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 44쪽](materials/lecture-pages/lecture-15/page-044.jpg)

</details>

```text
《알고리즘1》레지스터가한개인경우


     T            L        R
           -                   E     F
           /  ✽

                               •LOAD E
       +  + E F                              •MULT F

                                R
                             변수V2     A B C D                               L
                                LOAD V1
                      변수V1  op′ V2
                                 T ← Acc
```

### PDF 45쪽

[원본 PDF 45쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=45)

<details>
<summary>45쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 45쪽](materials/lecture-pages/lecture-15/page-045.jpg)

</details>

```text
《알고리즘1》레지스터가한개인경우


     T            L        R
           -                        Acc
           /   Acc

                               •LOAD E
       +  +                              •MULT F

     A B C D                     T ← Acc
```

### PDF 46쪽

[원본 PDF 46쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=46)

<details>
<summary>46쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 46쪽](materials/lecture-pages/lecture-15/page-046.jpg)

</details>

```text
《알고리즘1》레지스터가한개인경우


     T            L        R
           -             /                              Acc
           /   Acc                    +  +
                               •LOAD E
       +  +       A B C D                              •MULT F
                               R
                                       Acc                             L     A B C D                       • STORE W1                                                                                i ← i + 1
                 부분트리  STORE Wi
                                R ← Wi
```

### PDF 47쪽

[원본 PDF 47쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=47)

<details>
<summary>47쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 47쪽](materials/lecture-pages/lecture-15/page-047.jpg)

</details>

```text
《알고리즘1》레지스터가한개인경우


     T            L        R
           -             /                       W1
           /   W1     +  +
                               •LOAD E
       +  +       A B C D                              •MULT F

     A B C D                       • STORE W1
                       • R ←W1
```

### PDF 48쪽

[원본 PDF 48쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=48)

<details>
<summary>48쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 48쪽](materials/lecture-pages/lecture-15/page-048.jpg)

</details>

```text
《알고리즘1》레지스터가한개인경우


     T            L        R
           -             /                       W1
           /   W1     +  +
                               •LOAD E
       +  +       A B C D                              •MULT F
                               R
                              W1                             L     A B C D                       • STORE W1                        왼쪽
                 부분트리  부분트리
                       • R ←W1                                            traversal
```

### PDF 49쪽

[원본 PDF 49쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=49)

<details>
<summary>49쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 49쪽](materials/lecture-pages/lecture-15/page-049.jpg)

</details>

```text
《알고리즘1》레지스터가한개인경우


     T            L        R
                     +  +           -
                  A B C D           /   W1

                               •LOAD E
       +  +                              •MULT F
                               R
                     부분트리                             L     A B C D                       • STORE W1                       오른쪽
                 부분트리  부분트리
                       • R ←W1                                            traversal
```

### PDF 50쪽

[원본 PDF 50쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=50)

<details>
<summary>50쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 50쪽](materials/lecture-pages/lecture-15/page-050.jpg)

</details>

```text
《알고리즘1》레지스터가한개인경우

                               •LOAD E
     T            L      R R은•MULT F
           -                  C  D
                       • STORE W1
           /   W1                       • R ←W1

                                    LOAD C       +  +             •
                       • ADD D
                               R
                             변수V2                               L     A B C D
                               LOAD V1
                      변수V1  op′ V2
                                 T ← Acc
```

### PDF 51쪽

[원본 PDF 51쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=51)

<details>
<summary>51쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 51쪽](materials/lecture-pages/lecture-15/page-051.jpg)

</details>

```text
《알고리즘1》레지스터가한개인경우

                               •LOAD E
     T            L      R  •MULT F
           -                      Acc
                       • STORE W1
           /   W1                       • R ←W1

                                    LOAD C       +  Acc             •
                       • ADD D

                                      T ← Acc     A B
```

### PDF 52쪽

[원본 PDF 52쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=52)

<details>
<summary>52쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 52쪽](materials/lecture-pages/lecture-15/page-052.jpg)

</details>

```text
《알고리즘1》레지스터가한개인경우

                               •LOAD E
     T            L      R  •MULT F
                   +           -                       • STORE W1                         Acc
                       • LOAD C
           /   W1   A B                       • ADD D

       +  Acc
                       • STORE W2      L           R                               R
                                       Acc                             L     A B
                                                                                i ← i + 1
                 부분트리  STORE Wi
                                R ← Wi
```

### PDF 53쪽

[원본 PDF 53쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=53)

<details>
<summary>53쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 53쪽](materials/lecture-pages/lecture-15/page-053.jpg)

</details>

```text
《알고리즘1》레지스터가한개인경우

                               •LOAD E
     T            L      R  •MULT F
                   +           -             • STORE W1                    W2
                       • LOAD C
           /   W1   A B                       • ADD D

       +  W2
                       • STORE W2      L           R
                                                           •  R ←     A B                            W2
```

### PDF 54쪽

[원본 PDF 54쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=54)

<details>
<summary>54쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 54쪽](materials/lecture-pages/lecture-15/page-054.jpg)

</details>

```text
《알고리즘1》레지스터가한개인경우

                               •LOAD E
     T            L      R  •MULT F
                   +           -             • STORE W1                    W2
                       • LOAD C
           /   W1   A B                       • ADD D
                       • STORE W2
       +  W2
      L           R                               R
                              W2
                             L                          •  R ←     A B                            W2
                        왼쪽
                 부분트리  부분트리
                                            traversal
```

### PDF 55쪽

[원본 PDF 55쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=55)

<details>
<summary>55쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 55쪽](materials/lecture-pages/lecture-15/page-055.jpg)

</details>

```text
《알고리즘1》레지스터가한개인경우

                               •LOAD E
     T            L      R  •MULT F
           -                       • STORE W1                  A B
                       • LOAD C
           /   W1                       • ADD D
                       • STORE W2
       +  W2
      L           R
                                R                             변수V2       •  R ←     A B                            W2                               L
                                LOAD V1   • LOAD A
                      변수V1  op′ V2                       • ADD B                                 T ← Acc
```

### PDF 56쪽

[원본 PDF 56쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=56)

<details>
<summary>56쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 56쪽](materials/lecture-pages/lecture-15/page-056.jpg)

</details>

```text
《알고리즘1》레지스터가한개인경우

                               •LOAD E
     T            L      R  •MULT F
           -                       • STORE W1                      Acc
                       • LOAD C
           /   W1                       • ADD D
                       • STORE W2
      Acc W2             • LOAD A
      L           R            • ADD B

                                      T ← Acc
```

### PDF 57쪽

[원본 PDF 57쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=57)

<details>
<summary>57쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 57쪽](materials/lecture-pages/lecture-15/page-057.jpg)

</details>

```text
《알고리즘1》레지스터가한개인경우

                               •LOAD E
     T            L      R  •MULT F
                       • STORE W1           -        Acc W2
                       • LOAD C
           /   W1                       • ADD D
                       • STORE W2
      Acc W2             • LOAD A
      L           R       R       • ADD B                             L      W2
                                 op′ Wi                                      T ← Acc
                            Acc  T ← Acc
                                                                        i ← i – 1   • DIV W2
```

### PDF 58쪽

[원본 PDF 58쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=58)

<details>
<summary>58쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 58쪽](materials/lecture-pages/lecture-15/page-058.jpg)

</details>

```text
《알고리즘1》레지스터가한개인경우

                               •LOAD E
     T            L      R  •MULT F
           -                       • STORE W1                      Acc
                       • LOAD C
        Acc  W1                       • ADD D
                       • STORE W2
           L           R
                       • LOAD A
                       • ADD B
            T ← Acc
                       • DIV W2
```

### PDF 59쪽

[원본 PDF 59쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=59)

<details>
<summary>59쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 59쪽](materials/lecture-pages/lecture-15/page-059.jpg)

</details>

```text
《알고리즘1》레지스터가한개인경우

                               •LOAD E
     T            L      R  •MULT F
           -        Acc  W1 • STORE W1
                       • LOAD C
        Acc  W1                       • ADD D
                       • STORE W2
           L           R
                       • LOAD A
                            R       • ADD B                             L      W1
                                 op′     • DIV W2                                   Wi
                            Acc  T ← Acc
                       • SUB W1                                                                         i ← i – 1
```

### PDF 60쪽

[원본 PDF 60쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=60)

<details>
<summary>60쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 60쪽](materials/lecture-pages/lecture-15/page-060.jpg)

</details>

```text
《알고리즘1》레지스터가한개인경우

                               •LOAD E
     T                       •MULT F
           Acc            • STORE W1
                       • LOAD C
                       • ADD D            T ← Acc
                       • STORE W2
                       • LOAD A
                       • ADD B
 산술식의목적코드생성                       • DIV W2

                       • SUB W1
```

### PDF 61쪽

[원본 PDF 61쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=61)

<details>
<summary>61쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 61쪽](materials/lecture-pages/lecture-15/page-061.jpg)

</details>

```text
《알고리즘2》레지스터가복수개인경우
     -레이블계산
     -산술식의목적코드생성

A / (B+C) - (D ✽E) ✽(F + G)
   (A+B) / (C+D) – E ✽F
```

### PDF 62쪽

[원본 PDF 62쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=62)

<details>
<summary>62쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 62쪽](materials/lecture-pages/lecture-15/page-062.jpg)

</details>

```text
《알고리즘2》레지스터가복수개인경우- 레이블계산


   (1)  if 노드n = 잎인경우
      가장왼쪽끝자식노드LABEL(n) := 1
        else LABEL(n) := 0

   (2) 레이블l1, l2 자식노드에대하여
          if l1≠ l2 then LABEL(n) := max(l1, l2)
              else LABEL(n) := l1 + 1
```

### PDF 63쪽

[원본 PDF 63쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=63)

<details>
<summary>63쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 63쪽](materials/lecture-pages/lecture-15/page-063.jpg)

</details>

```text
《알고리즘2》레지스터가복수개인경우- 레이블계산

 (1)  if 노드n = 잎인경우가장왼쪽끝자식노드LABEL(n) := 1
       else LABEL(n) := 0
             -

            ✽           /


      A   +   ✽   +
    ①

                                A / (B+C) - (D ✽E) ✽(F + G)
        B C  D E F G
      Ⓞ ⓄⓄ ⓄⓄ Ⓞ
```

### PDF 64쪽

[원본 PDF 64쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=64)

<details>
<summary>64쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 64쪽](materials/lecture-pages/lecture-15/page-064.jpg)

</details>

```text
《알고리즘2》레지스터가복수개인경우- 레이블계산

 (2) 레이블l1, l2 자식노드에대하여
    if l1≠ l2 then LABEL(n) := max(l1, l2) else LABEL(n) := l1 + 1
                                    -             -                         ③

            ✽              ✽           /                                         /
                      ②      ②

      A   +   ✽   +                          A   +   ✽   +
    ①                    ①  ①   ①  ①

        B C  D E F G                              B C  D E F G
      Ⓞ Ⓞ ⓄⓄⓄⓄ     ⓄⓄ ⓄⓄⓄⓄ
```

### PDF 65쪽

[원본 PDF 65쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=65)

<details>
<summary>65쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 65쪽](materials/lecture-pages/lecture-15/page-065.jpg)

</details>

```text
《알고리즘2》레지스터가복수개인경우- 목적코드생성

   1) 파스트리의근노드를traversal 함

   2) 왼쪽과오른쪽중레이블이큰쪽의부분트리를먼저
     traversal 한다.
  만약레이블이같으면오른쪽먼저.

   3) 양쪽자식의레이블이0 이거나잎이면목적코드생성
  연산한레지스터번호로그노드를치환하고
   (레이블은0으로) 부모노드로되돌아감
```

### PDF 66쪽

[원본 PDF 66쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=66)

<details>
<summary>66쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 66쪽](materials/lecture-pages/lecture-15/page-066.jpg)

</details>

```text
《알고리즘2》레지스터가복수개인경우- 목적코드생성

                    산술식(A+B) / (C+D) – E ✽F           ②
                -
레이블이큰쪽의부분트리
             /       ✽
                                   1) 근노드를traversal 함      ②        ①
                                   2) 부분트리: 왼쪽과오른쪽중
                             레이블이큰쪽을traversal,
                     레이블이같으면오른쪽먼저       +    +       E    F
                                   3) 양쪽레이블이0 이면,     ①  ①  R1  Ⓞ  Ⓞ   R2                       목적코드생성.

     A  B C D
               같으면오른쪽먼저
    Ⓞ ⓄⓄ Ⓞ
```

### PDF 67쪽

[원본 PDF 67쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=67)

<details>
<summary>67쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 67쪽](materials/lecture-pages/lecture-15/page-067.jpg)

</details>

```text
《알고리즘2》레지스터가복수개인경우- 목적코드생성

                   산술식(A+B) / (C+D) – E ✽F          ②
               -
                            R1 ←C + D           /       ✽
     ②        ①
                                  3) 양쪽레이블이0 이거나잎이면,
                      목적코드생성.
      +    +       E    F
                  연산한레지스터번호로그노드를
    ①  ①  R1  Ⓞ  Ⓞ
                     치환하고(레이블은0으로) 부모
                  노드로되돌아감
    A  B C D
             같으면오른쪽먼저
   Ⓞ ⓄⓄ Ⓞ
```

### PDF 68쪽

[원본 PDF 68쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=68)

<details>
<summary>68쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 68쪽](materials/lecture-pages/lecture-15/page-068.jpg)

</details>

```text
《알고리즘2》레지스터가복수개인경우- 목적코드생성

                   산술식(A+B) / (C+D) – E ✽F          ②
               -
                            R1 ←C + D           /       ✽
     ②        ①                            R2 ←A + B
                                  3) 양쪽레이블이0 이면,
      +   R1       E    F    목적코드생성.
    ①  Ⓞ    Ⓞ  Ⓞ R2                연산한레지스터번호로그노드를
                     치환하고(레이블은0으로) 부모
    A  B             노드로되돌아감
   Ⓞ Ⓞ
```

### PDF 69쪽

[원본 PDF 69쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=69)

<details>
<summary>69쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 69쪽](materials/lecture-pages/lecture-15/page-069.jpg)

</details>

```text
《알고리즘2》레지스터가복수개인경우- 목적코드생성

                   산술식(A+B) / (C+D) – E ✽F          ②
               -
                            R1 ←C + D           /       ✽           R2
     ②        ①                            R2 ←A + B
                            R2 ←R2 / R1                        F     R2     R1      E
    Ⓞ  Ⓞ    Ⓞ  Ⓞ
                                           3) 양쪽레이블이0 이면,
                            목적코드생성.
                       연산한레지스터번호로그노드를치환하고
                            (레이블은0으로) 부모노드로되돌아감
```

### PDF 70쪽

[원본 PDF 70쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=70)

<details>
<summary>70쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 70쪽](materials/lecture-pages/lecture-15/page-070.jpg)

</details>

```text
《알고리즘2》레지스터가복수개인경우- 목적코드생성

                    산술식(A+B) / (C+D) – E ✽F          ②
               -
                            R1 ←C + D              ✽  R1          R2
               ①       Ⓞ                            R2 ←A + B
                            R2 ←R2 / R1                  E    F
3) 양쪽레이블이0 이면,    Ⓞ  Ⓞ                            R1 ←E ✽F  목적코드생성.
연산한레지스터번호로그
노드를치환(레이블은0)
부모노드로되돌아감
```

### PDF 71쪽

[원본 PDF 71쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=71)

<details>
<summary>71쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 71쪽](materials/lecture-pages/lecture-15/page-071.jpg)

</details>

```text
《알고리즘2》레지스터가복수개인경우- 목적코드생성

                   산술식(A+B) / (C+D) – E ✽F          ②  R2
               -
                            R1 ←C + D          R2         R1
      Ⓞ      Ⓞ                            R2 ←A + B
                            R2 ←R2 / R1
                            R1 ←E ✽F
                            R2 ←R2 - R1
```

### PDF 72쪽

[원본 PDF 72쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=72)

<details>
<summary>72쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 72쪽](materials/lecture-pages/lecture-15/page-072.jpg)

</details>

```text
《알고리즘2》레지스터가복수개인경우- 목적코드생성

                    산술식(A+B) / (C+D) – E ✽F           ②  R2
                -
레이블이큰쪽의부분트리
                             R1 ←C + D             /       ✽             R2                           R1      ②        ①                             R2 ←A + B
                             R2 ←R2 / R1       +    +       E    F
     ①  ①  R1  Ⓞ  Ⓞ    ←E ✽F   R2                             R1
                             R2 ←R2 - R1
     A  B C D
               같으면오른쪽먼저    Ⓞ ⓄⓄ Ⓞ
```

### PDF 73쪽

[원본 PDF 73쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=73)

<details>
<summary>73쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 73쪽](materials/lecture-pages/lecture-15/page-073.jpg)

</details>

```text
3주소중간코드               레지스터가복수개인경우

  산술식(A+B) / (C+D) – E ✽F
                          LOAD  R1, C
      R1 ←C + D                         ADD   R1, D
      R2 ←A + B            LOAD  R2, A
                         ADD   R2, B      R2 ←R2 / R1   목적코드
                                DIV    R2,  R1
      R1 ←E ✽F                          LOAD  R1,  E
      R2 ←R2 - R1           MULT     F                                               R1,
                           SUB   R2,  R1
                                                                                   .
```

### PDF 74쪽

[원본 PDF 74쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=74)

<details>
<summary>74쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 74쪽](materials/lecture-pages/lecture-15/page-074.jpg)

</details>

```text
《알고리즘3》레지스터가제한적인경우

    산술식의목적코드생성

(A+B) / (C+D) – E ✽F
```

### PDF 75쪽

[원본 PDF 75쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=75)

<details>
<summary>75쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 75쪽](materials/lecture-pages/lecture-15/page-075.jpg)

</details>

```text
《알고리즘3》레지스터개수가제한적인경우

레이블최대값이레지스터의최대개수(N)를넘었을때
 1) 레지스터R1, …, RN 에대해근노드부터2)를적용
 2) 노드m에대해(Ri, …, RN 사용가능)
    a) if(노드m = 잎) 목적프로그램LOAD Ri, m 생산

    b) if(노드m ≠잎), m의child 가m1, m2 라고하자,
          ㉮LABEL(m1) ≥ N, LABEL(m2) ≥ N 인경우
          ㉯LABEL(m1) ≠ LABEL(m2), 적어도한쪽이≤N
          ㉰LABEL(m1) ＝LABEL(m2) < N 일때
```

### PDF 76쪽

[원본 PDF 76쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=76)

<details>
<summary>76쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 76쪽](materials/lecture-pages/lecture-15/page-076.jpg)

</details>

```text
《알고리즘3》레지스터개수가제한적인경우

  ㉮LABEL(m1) ≥≥N,N,LABEL(m2) ≥≥NN인경우인경우   ㉮LABEL(m1)     LABEL(m2)
     right child에2)를적용후결과값을Wj 에저장      단,  임시기억장소                                                  Wj
    left child에2)를적용한결과값을Ri에저장
   Ri 와Wj 을연산하여Ri 에저장
  ㉯LABEL(m1) ≠≠LABEL(m2), 적어도한쪽이≤N적어도한쪽이≤N,   ㉯LABEL(m1)  LABEL(m2),
   큰LABEL child노드에2)를적용한결과값을Ri 에저장
   작은LABEL child노드에(Ri+1, …, RN 사용가능) 2)를적용
   결과가있는Ri+1 와Ri를연산하여Ri 에저장
        if 작은LABEL = 0 Ri 와직접연산(결과는Ri )
  ㉰LABEL(m1) ＝LABEL(m2) <<NN일때일때,   ㉰LABEL(m1) ＝LABEL(m2)
       left child LABEL이크다고가정하고㉯를적용
```

### PDF 77쪽

[원본 PDF 77쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=77)

<details>
<summary>77쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 77쪽](materials/lecture-pages/lecture-15/page-077.jpg)

</details>

```text
알고리즘3 적용N=2     2) a) if(노드m =레지스터의개수가제한적인경우잎) LOAD  m 생산                                                                         Ri,

                           b) if( 노드m ≠잎)㉮, ㉯, ㉰         -
     ③
left child               right child ㉮LABEL(m1) ≥ N, LABEL(m2) ≥ N
                                      right child에2)를적용후결과값을Wj 에저장
     /      ✽                             left child에2)를적용한결과값을Ri 에저장
                           에저장  ②      ②      Ri 와Wj 을연산하여Ri

  A   +   ✽   +
 ①  ①   ①  ①


    B C  D E F G
  ⓄⓄ ⓄⓄⓄⓄ
```

### PDF 78쪽

[원본 PDF 78쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=78)

<details>
<summary>78쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 78쪽](materials/lecture-pages/lecture-15/page-078.jpg)

</details>

```text
알고리즘3 적용N=2     2) a) if(노드m =레지스터의개수가제한적인경우잎) LOAD  m 생산                                                                         Ri,

                           b) if( 노드m ≠잎)㉮, ㉯, ㉰         -
     ③
left child               right child ㉮LABEL(m1) ≥ N, LABEL(m2) ≥ N
                                      right child에2)를적용후결과값을Wj 에저장
     /      ✽                             left child에2)를적용한결과값을Ri 에저장
                           에저장  ②      ②      Ri 와Wj 을연산하여Ri                              ㉰LABEL(m1)＝LABEL(m2)=1 < N
                                                    left child(크다고가정), ㉯적용
                    → 2)를적용한결과값을Ri 에저장
  A   +   ✽   +
 ①  ①   ①  ①
                  ㉯큰LABEL child에2)를적용, 결과값을Ri 에저장
                  작은LABEL child에(Ri+1, …, RN ) 2)를적용
                               에저장    B C  D E F G 결과가있는Ri+1 와Ri 를연산하여Ri
  ⓄⓄ ⓄⓄⓄⓄ if 작은LABEL = 0                           )                             Ri 와직접연산(결과는Ri
```

### PDF 79쪽

[원본 PDF 79쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=79)

<details>
<summary>79쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 79쪽](materials/lecture-pages/lecture-15/page-079.jpg)

</details>

```text
알고리즘3 적용N=2     2) a) if(노드m =레지스터의개수가제한적인경우잎) LOAD  m 생산                                                                         Ri,

                           b) if( 노드m ≠잎)㉮, ㉯, ㉰         -
     ③
left child               right child ㉮LABEL(m1) ≥ N, LABEL(m2) ≥ N
                                      right child에2)를적용후결과값을Wj 에저장
     /      ✽                             left child에2)를적용한결과값을Ri 에저장
                           에저장  ②      ②      Ri 와Wj 을연산하여Ri                              ㉰LABEL(m1)＝LABEL(m2)=1 < N
                                                    left child(크다고가정), ㉯적용
                    → 2)를적용한결과값을Ri 에저장
  A   +   ✽   +                              ㉰LABEL(m1)＝LABEL(m2)=0 < N
 ①  ①   ①  ①                                                    left child 먼저, ㉯적용
                    → 2)를적용한결과값을Ri 에저장

    B C  D E F G
  ⓄⓄ ⓄⓄⓄⓄ
```

### PDF 80쪽

[원본 PDF 80쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=80)

<details>
<summary>80쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 80쪽](materials/lecture-pages/lecture-15/page-080.jpg)

</details>

```text
알고리즘3 적용N=2     2) a) if(노드m =레지스터의개수가제한적인경우잎) LOAD  m 생산                                                                         Ri,

                           b) if( 노드m ≠잎)㉮, ㉯, ㉰         -
     ③
left child               right child ㉮LABEL(m1) ≥ N, LABEL(m2) ≥ N
                                      right child에2)를적용후결과값을Wj 에저장
     /      ✽                             left child에2)를적용한결과값을Ri 에저장
                           에저장  ②      ②      Ri 와Wj 을연산하여Ri                              ㉰LABEL(m1)＝LABEL(m2)=1 < N
                                                    left child(크다고가정), ㉯적용
                    → 2)를적용한결과값을Ri 에저장
  A   +   ✽   +                              ㉰LABEL(m1)＝LABEL(m2)=0 < N
 ①  ①   ①  ①                                                    left child 먼저, ㉯적용
                    → 2)를적용한결과값을Ri 에저장
                             2) if(노드m = 잎) LOAD R1, D    B C  D E F G
  ⓄⓄ ⓄⓄⓄⓄ
```

### PDF 81쪽

[원본 PDF 81쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=81)

<details>
<summary>81쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 81쪽](materials/lecture-pages/lecture-15/page-081.jpg)

</details>

```text
알고리즘3 적용N=2     2) a) if(노드m =레지스터의개수가제한적인경우잎) LOAD  m 생산                                                                         Ri,

                           b) if( 노드m ≠잎)㉮, ㉯, ㉰         -
     ③
left child               right child ㉮LABEL(m1) ≥ N, LABEL(m2) ≥ N
                                      right child에2)를적용후결과값을Wj 에저장
     /      ✽  ㉯큰LABEL child에2)를적용,     에저장                             left          결과값을Ri 에저장                           child에2)를적용한결과값을Ri
                                             child에(Ri+1, …,에저장RN ) 2)를적용  ②      ②   작은LABELRi 와Wj 을연산하여Ri                             ㉰LABEL(m1) ＝LABEL(m2) < N
                  결과가있는Ri+1 와Ri 를연산하여Ri 에저장                                                 left child 먼저, ㉯적용
                                                if 작은LABEL                    →                                  = 0 Ri 와직접연산(결과는Ri에저장   )                        2)를적용한결과값을Ri
  A   +   ✽   +
 ①  ①   ①  ①

                R1
                             2) if(노드m = 잎) LOAD R1, D    B C  D E F G
  ⓄⓄ ⓄⓄⓄⓄ    ㉯작은LABEL = 0 MULT   E                                                              R1,
```

### PDF 82쪽

[원본 PDF 82쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=82)

<details>
<summary>82쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 82쪽](materials/lecture-pages/lecture-15/page-082.jpg)

</details>

```text
알고리즘3 적용N=2     2) a) if(노드m =레지스터의개수가제한적인경우잎) LOAD  m 생산                                                                         Ri,

                           b) if( 노드m ≠잎)㉮, ㉯, ㉰         -
     ③
left child               right child ㉮LABEL(m1) ≥ N, LABEL(m2) ≥ N
                                      right child에2)를적용후결과값을Wj 에저장
     /      ✽                             left child에2)를적용한결과값을Ri 에저장
                           에저장  ②      ②      Ri 와Wj 을연산하여Ri                              ㉰LABEL(m1)＝LABEL(m2)=1 < N
                                                    left child(크다고가정), ㉯적용
                    → 2)를적용한결과값을Ri 에저장
  A   +   ✽   +                  R1
 ①  ①   ①  ①

                R1
                             2) if(노드m = 잎) LOAD R1, D    B C  D E F G
  ⓄⓄ ⓄⓄⓄⓄ    ㉯작은LABEL = 0 MULT   E                                                              R1,
```

### PDF 83쪽

[원본 PDF 83쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=83)

<details>
<summary>83쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 83쪽](materials/lecture-pages/lecture-15/page-083.jpg)

</details>

```text
알고리즘3 적용N=2     2) a) if(노드m =레지스터의개수가제한적인경우잎) LOAD  m 생산                                                                         Ri,

                           b) if( 노드m ≠잎)㉮, ㉯, ㉰         -
     ③
left child               right child ㉮LABEL(m1) ≥ N, LABEL(m2) ≥ N
                                      right child에2)를적용후결과값을Wj 에저장
     /      ✽                             left child에2)를적용한결과값을Ri 에저장
                           에저장  ②      ②      Ri 와Wj 을연산하여Ri                              ㉰LABEL(m1)＝LABEL(m2)=1 < N
                                                    left child(크다고가정), ㉯적용
                    → 2)를적용한결과값을Ri 에저장
  A   +   ✽   +                           LOAD      R1,   D                  R1
 ①  ①   ①  ①                           MULT      R1,     E
                           LOAD      R2,     F                R1     R2         a) if(노드m = 잎) LOAD   F                                                                R2,
                         ADD       R2,   G    B C  D E F G
                      ㉯작은LABEL = 0 ADD R2, G  ⓄⓄ ⓄⓄⓄⓄ        MULT      R1,     R2
```

### PDF 84쪽

[원본 PDF 84쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=84)

<details>
<summary>84쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 84쪽](materials/lecture-pages/lecture-15/page-084.jpg)

</details>

```text
알고리즘3 적용N=2     2) a) if(노드m =레지스터의개수가제한적인경우잎) LOAD  m 생산                                                                         Ri,

                           b) if( 노드m ≠잎)㉮, ㉯, ㉰         -
     ③
left child               right child ㉮LABEL(m1) ≥ N, LABEL(m2) ≥ N
                                      right child에2)를적용후결과값을Wj 에저장
     /      ✽                             left child에2)를적용한결과값을Ri 에저장
                   ㉯큰LABEL                                child에2)를적용,                                    결과값을Ri 에저장  ②          R1 ②                       Ri 와Wj                          을연산하여Ri 에저장                             ㉰LABEL(m1) ＝LABEL(m2) < N                   작은LABEL child에(Ri+1, …, RN ) 2)를적용                                                 left child 먼저, ㉯적용
                   결과가있는Ri+1 와Ri 를연산하여Ri 에저장                    → 2)를적용한결과값을Ri 에저장
  A   +   ✽   +                           LOAD      R1,   D                  R1    R2
 ①  ①   ①  ①                           MULT      R1,     E
                           LOAD      R2,     F                R1     R2
                         ADD       R2,   G    B C  D E F G
  ⓄⓄ ⓄⓄⓄⓄ        MULT      R1,     R2                               ㉯Ri+1 와Ri 를연산MULT R1, R2
```

### PDF 85쪽

[원본 PDF 85쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=85)

<details>
<summary>85쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 85쪽](materials/lecture-pages/lecture-15/page-085.jpg)

</details>

```text
알고리즘3 적용N=2     2) a) if(노드m레지스터의숫자가제한적인경우= 잎) LOAD  m 생산                                                                         Ri,

                           b) if( 노드m ≠잎)㉮, ㉯, ㉰
           ③-
left child               right child ㉮LABEL(m1) ≥ N, LABEL(m2) ≥ N
                                      right child에2)를적용후결과값을Wj 에저장
     /       W1       left              에저장                           child에2)를적용한결과값을Ri
  ②          R1                 에저장                       Ri 와Wj 을연산하여Ri
                            LOAD       R1,    D
                            MULT       R1,     E
  A   +                     LOAD             F                                                           R2,
 ①  ①                          ADD        R2,    G
                            MULT       R1,     R2
                               STORE      R1,    W1    B C            ㉮결과값Wj 에저장STORE R1                                                                                               , W1
  ⓄⓄ
```

### PDF 86쪽

[원본 PDF 86쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=86)

<details>
<summary>86쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 86쪽](materials/lecture-pages/lecture-15/page-086.jpg)

</details>

```text
알고리즘3 적용N=2     2) a) if(노드m레지스터의숫자가제한적인경우= 잎) LOAD  m 생산                                                                             Ri,

                             b) if( 노드m ≠잎)㉮, ㉯, ㉰
             ③-                             LOAD                                                         R1,  ≥DN    left child               right child ㉮LABEL(m1)                          ≥ N, LABEL(m2)
                                   에저장                                         right child에2)를적용후결과값을WjMULT      R1,     E        /      R1        W1       left              에저장                             child에2)를적용한결과값을Ri                             LOAD      R2,     F    ②                       에저장                         Ri 와Wj 을연산하여Ri
                           ADD       R2,   G                               ㉰LABEL(m1)＝LABEL(m2)=1 < N
                                                      leftMULTchild(크다고가정),R1, ㉯적용R2
   R1 A   +  R2                     → 2)를적용한결과값을RiSTORE     R1, 에저장W1
  ①  ①                             LOAD      R1,    A
left child                        LOAD      R2,    B
                           ADD       R2,    C      B C       R2
                                  DIV        R1,     R2   ⓄⓄ
```

### PDF 87쪽

[원본 PDF 87쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=87)

<details>
<summary>87쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 87쪽](materials/lecture-pages/lecture-15/page-087.jpg)

</details>

```text
알고리즘3 적용N=2     2) a) if(노드m레지스터의숫자가제한적인경우= 잎) LOAD  m 생산                                                                         Ri,

                           b) if( 노드m ≠잎)㉮, ㉯, ㉰
                           LOAD      R1,   D           ③-
                        ≥ N, ≥                                 ≥EN ≥ Nleft child               right child ㉮LABEL(m1)㉮LABEL(m1)MULT                                          LABEL(m2)                                              N,R1,LABEL(m2)
                                      right child에2)를적용후결과값을Wj 에저장                           LOAD      R2,     F    R1       W1       left              에저장                           child에2)를적용한결과값을Ri
                         ADD       R2,   G                       Ri 와Wj 을연산하여Ri 에저장
                           MULT      R1,     R2
                             STORE     R1,    W1
                           LOAD      R1,    A
                           LOAD      R2,    B
                         ADD       R2,    C
                                DIV        R1,     R2
                            SUB        R1,    W1
```

### PDF 88쪽

[원본 PDF 88쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=88)

<details>
<summary>88쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 88쪽](materials/lecture-pages/lecture-15/page-088.jpg)

</details>

```text
알고리즘3 적용N=2           레지스터의개수가제한적인경우

         -                 LOAD      R1,   D     ③
left child               right child       MULT      R1,     E
                           LOAD      R2,     F     /      ✽
                         ADD       R2,   G  ②      ②
                           MULT      R1,     R2
                             STORE     R1,    W1
  A   +   ✽   +                           LOAD      R1,    A
 ①  ①   ①  ①                           LOAD      R2,    B
                         ADD       R2,    C
                                DIV        R1,     R2    B C  D E F G
  ⓄⓄ ⓄⓄⓄⓄ        SUB        R1,    W1
```

### PDF 89쪽

[원본 PDF 89쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=89)

<details>
<summary>89쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 89쪽](materials/lecture-pages/lecture-15/page-089.jpg)

</details>

```text
논리식의목적코드생성
```

### PDF 90쪽

[원본 PDF 90쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=90)

<details>
<summary>90쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 90쪽](materials/lecture-pages/lecture-15/page-090.jpg)

</details>

```text
논리식

     if e then S1 else S2

     if ¬ e then goto L1;
       S1;
                if e then goto L 형태와동일     goto L2;
L1:   S2;
L2:  …
```

### PDF 91쪽

[원본 PDF 91쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=91)

<details>
<summary>91쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 91쪽](materials/lecture-pages/lecture-15/page-091.jpg)

</details>

```text
논리식의3주소코드생성     if e then goto L 형태

                              3주소코드   1. e = e1 ∨ e2
         if e1 ∨ e2 then goto L;
            if e1 then goto L;
            if e2 then goto L;                                             t: true
                                               f: false
       T(e, t, L) = T(e1, t, L)

       3 주소코드표시                    T(e2, t, L)
```

### PDF 92쪽

[원본 PDF 92쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=92)

<details>
<summary>92쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 92쪽](materials/lecture-pages/lecture-15/page-092.jpg)

</details>

```text
논리식의3주소코드생성     if e then goto L 형태

                              3주소코드
  2. if ¬e1 then goto L;
       if (e1 = false) then goto L;

        if ¬e1 then goto L;
    T(¬e1, t, L) = T(e1, f, L)
```

### PDF 93쪽

[원본 PDF 93쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=93)

<details>
<summary>93쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 93쪽](materials/lecture-pages/lecture-15/page-093.jpg)

</details>

```text
논리식의3주소코드생성     if e then goto L 형태

                              3주소코드 3. e = e1 ∧ e2

  if e1 ∧ e2 then goto L;        T(e1∧e2, t, L)
       if ¬e1 then goto L1;     =          f, newlabel)                                 T(e1,
       if e2 then goto  L;                      t, L)                                 T(e2,
  L1:                          newlabel :
```

### PDF 94쪽

[원본 PDF 94쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=94)

<details>
<summary>94쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 94쪽](materials/lecture-pages/lecture-15/page-094.jpg)

</details>

```text
논리식의3주소코드생성     if e then goto L 형태

 4. ¬(e1 ∨ e2) = ¬e1 ∧ ¬e2         3주소코드
    T( e1 ∨ e2 , f, L)
  = T( ¬(e1 ∨ e2), t, L)
  = T((¬e1 ∧ ¬e2), t, L)
   = T(¬e1, f, newlabel) = T(e1, t, newlabel)
     T(¬e2, t, L)            T(e2, f, L)
      newlabel :            newlabel :
```

### PDF 95쪽

[원본 PDF 95쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=95)

<details>
<summary>95쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 95쪽](materials/lecture-pages/lecture-15/page-095.jpg)

</details>

```text
논리식의3주소코드생성     if e then goto L 형태

 5. ¬(e1 ∧ e2) = ¬e1 ∨ ¬e2          3주소코드
   T( e1 ∧ e2, f, L)
  = T(¬(e1 ∧ e2), t, L)
  = T(¬e1 ∨ ¬e2, t, L)
  = T(¬e1, t, L) = T(e1, f, L)
    T(¬e2, t, L)   T(e2, f, L)
```

### PDF 96쪽

[원본 PDF 96쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=96)

<details>
<summary>96쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 96쪽](materials/lecture-pages/lecture-15/page-096.jpg)

</details>

```text
T(e, t, L) 의목적코드생성           if e then goto L 형태

 (1) e 가논리식의경우
     T(e, t, L) = LOAD e
                                           if e then goto L
               JT L
```

### PDF 97쪽

[원본 PDF 97쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=97)

<details>
<summary>97쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 97쪽](materials/lecture-pages/lecture-15/page-097.jpg)

</details>

```text
T(e, t, L) 의목적코드생성           if e then goto L 형태

 (2) e = P < Q 관계식인경우

    T(P < Q, t, L) = LOAD P
             COMP Q      if (P<Q) then goto L
                    JLT L
    T(P < Q, f, L) = LOAD P
                                                         if ¬(P<Q) then goto L
             COMP Q
                 JGE L        if (P≥Q) then goto L

                                                                                   .
```

### PDF 98쪽

[원본 PDF 98쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=98)

<details>
<summary>98쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 98쪽](materials/lecture-pages/lecture-15/page-098.jpg)

</details>

```text
요약

 1   실행시간의최적화


 2   기억용량의최적화


 3   목적코드생성


 3.13.1   산술식의목적코드생성- 알고리즘1, 2, 3


 3.23.2   논리식의목적코드생성
```

### PDF 99쪽

[원본 PDF 99쪽 열기](materials/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC%EA%B5%AC%EC%84%B1_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=99)

<details>
<summary>99쪽 원본 이미지</summary>

![컴파일러구성 15강 PDF 99쪽](materials/lecture-pages/lecture-15/page-099.jpg)

</details>

```text
한학기동안수고하셨습니다~
```
