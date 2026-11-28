# 4강. 학습 기술 1

- 과목: 딥러닝
- 원본: [강의 PDF](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf) · 40쪽
- 작성 방식: PDF 기반 핵심 정리 + 전체 페이지 변환

## 핵심 정리

기울기는 국소적으로 함수가 가장 빠르게 증가하는 방향이다. 경사하강법은 적절한 학습률로 그 반대 방향으로 이동한다.

비볼록 함수에는 여러 국소 구조가 있다. 경사하강법을 적용했다는 사실만으로 전역 최적해가 보장되지는 않는다.

## 복습 질문

1. 경사하강법으로 손실을 줄이려면 기본적으로 파라미터를 어느 방향으로 갱신하는가?
2. 다음 설명은 옳은가? 비볼록 손실에 경사하강법을 적용하면 항상 전역 최솟값에 도달한다.

<details>
<summary>정답과 해설</summary>

1. **현재 손실의 기울기 반대 방향** 기울기는 국소적으로 함수가 가장 빠르게 증가하는 방향이다. 경사하강법은 적절한 학습률로 그 반대 방향으로 이동한다.
2. **X** 비볼록 함수에는 여러 국소 구조가 있다. 경사하강법을 적용했다는 사실만으로 전역 최적해가 보장되지는 않는다.

</details>

## PDF 전체 강의 내용

아래는 원본의 모든 페이지를 순서대로 옮긴 자료입니다. 페이지별 이미지는 수식·도표·코드의 배치를 보존합니다. 변환 텍스트는 OCR 인식 결과로 오탈자, 수식·표의 순서 오류가 있을 수 있습니다. 정확한 표기와 시각 정보는 각 페이지 이미지 또는 PDF를 확인하세요.

원본 PDF와 페이지 이미지는 `materials/` 아래에 있어 Git 추적에서 제외됩니다.

### PDF 1쪽

[원본 PDF 1쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=1)

<details>
<summary>1쪽 원본 이미지</summary>

![딥러닝 4강 PDF 1쪽](materials/lecture-pages/lecture-04/page-001.jpg)

</details>

```text
04)
강
딥러닝
딥러닝의 학습 기술(1)
컴퓨터과학과 이병래 교수
난 한국방송통신대학교
geep
learning
```

### PDF 2쪽

[원본 PDF 2쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=2)

<details>
<summary>2쪽 원본 이미지</summary>

![딥러닝 4강 PDF 2쪽](materials/lecture-pages/lecture-04/page-002.jpg)

</details>

```text
1
학습목차
최적화와경사하강법
심층 신경망의학습 문제
가중치 초기화
산 한국방송통신대학교
deep
learning
```

### PDF 3쪽

[원본 PDF 3쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=3)

<details>
<summary>3쪽 원본 이미지</summary>

![딥러닝 4강 PDF 3쪽](materials/lecture-pages/lecture-04/page-003.jpg)

</details>

```text
01
최적화와 경사 하강법
4스 한국방송통신대학교
geep
learning
```

### PDF 4쪽

[원본 PDF 4쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=4)

<details>
<summary>4쪽 원본 이미지</summary>

![딥러닝 4강 PDF 4쪽](materials/lecture-pages/lecture-04/page-004.jpg)

</details>

```text
딥러닝
딥러닝의학습 기술(1)
1. 경사 하강법의 개념
• 딥러닝의 목적
• 설계한 모델이 주어진 문제에 대해 최대한 정확한 추론을 할 수
있도록 학습하는 것
• 학습 표본 집합을 이용하여 모델의 파라미터(연결 가중치,
바이어스 등)가 최적의 값이 되게 조정하는 훈련을 함
최적화 문제(optimization problem)
• 목적함수(objective function)를 최적화하는 파라미터를
결정하는 문제
® 딥러닝: 훈련 데이터 집합에 대한 손실함수(oss function)를
최소화하는 문제
한국방송통신대학교
```

### PDF 5쪽

[원본 PDF 5쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=5)

<details>
<summary>5쪽 원본 이미지</summary>

![딥러닝 4강 PDF 5쪽](materials/lecture-pages/lecture-04/page-005.jpg)

</details>

```text
딥러닝
딥러닝의학습 기술(1)
1. 경사 하강법의 개념
0 볼록 최적화(convex optimization)
• 목적함수가 볼록함수(convex function)이고 해를 찾기 위한
정의역이 볼록집합(convex set)인 최적화 문제
70
60-
50 1
2 40-
30
20-
10
-> 경사 하강법으로
해를 구할 수 있음
-4
0
X
9
X*
2
난 한국방송통신대학교
```

### PDF 6쪽

[원본 PDF 6쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=6)

<details>
<summary>6쪽 원본 이미지</summary>

![딥러닝 4강 PDF 6쪽](materials/lecture-pages/lecture-04/page-006.jpg)

</details>

```text
딥러닝
04 딥러닝의학습기술(1)
1. 경사 하강법의 개념
0 경사 하강법(gradient descent)
• 적절히 선택된 초깃값 20로부터 시작하여 경사를 따라 이동하여
목적함수의 최솟값에 해당되는 지점인 x*에 도달하는 방법
70
60-
50
2 40%
30
20-
10
X0
X2
6
44
23
0
X
4 한국방송통신대학교
```

### PDF 7쪽

[원본 PDF 7쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=7)

<details>
<summary>7쪽 원본 이미지</summary>

![딥러닝 4강 PDF 7쪽](materials/lecture-pages/lecture-04/page-007.jpg)

</details>

```text
딥러닝
04 딥러닝의학습기술(1)
1. 경사 하강법의 개념
0 경사 하강법(gradient descent)
• 목적함수가 볼록함수가 아니라면 경사 하강법이 최적화의 성공을
보장할 수 없음
파라미터의
J(x)^
0000000
지역 전역
최소치 최소치
고원
X
+ 한국방송통신대학교
```

### PDF 8쪽

[원본 PDF 8쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=8)

<details>
<summary>8쪽 원본 이미지</summary>

![딥러닝 4강 PDF 8쪽](materials/lecture-pages/lecture-04/page-008.jpg)

</details>

```text
딥러닝
04딥러닝의학습 기술(1)
1. 경사 하강법의 개념
• 경사 하강법을 이용한 볼록함수의 최적화
• 실함수인 목적함수 J가 최소가 되는 파라미터 x* 구하기
J:RI- R
• 초깃값 x(0) 에서 시작하여 J의 경사의 음의 방향으로
x= [x 22*a] 를 이동하는 것을 반복함
822-+×⑥)
0x*
22
axi
x(t+ 1)
/(X)
X(t+1) =x(t) - n7I(×(t))
7: 학습률, t: 업데이트 횟수
aJ(X)
0(X)
7J(X) =
8X1
8x2
X1
0(x)]"
axa 」
한국방송통신대학교
```

### PDF 9쪽

[원본 PDF 9쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=9)

<details>
<summary>9쪽 원본 이미지</summary>

![딥러닝 4강 PDF 9쪽](materials/lecture-pages/lecture-04/page-009.jpg)

</details>

```text
딥러닝
04 딥러닝의학습 기술(1)
1. 경사 하강법의 개념
• 경사 하강법을 이용한 볼록함수의 최적화
예
목적함수: J(x)= x+ 2x3 - x32)
x의 초깃값: x(0) = [-5 4]
학습률: 7= 0.1
x(t+ 1) =x(t) -m7J(×(t))
71(x)=[2x1-22 482-21]7
x(0) = [-5 4]"
- 7Ix(0)) = [-14 21]
x(1) = [-3.6 1.9]
17I(x(1))= [-9.1 11.2]
X(2) = [-2.69 0.78I7 -DI(X(2)) = [-6.16 5.81]
......
x(30)=[-0.0161-0.00665]
4 한국방송통신대학교
```

### PDF 10쪽

[원본 PDF 10쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=10)

<details>
<summary>10쪽 원본 이미지</summary>

![딥러닝 4강 PDF 10쪽](materials/lecture-pages/lecture-04/page-010.jpg)

</details>

```text
딥러닝
04 딥러닝의학습 기술(1)
1. 경사 하강법의 개념
• 경사 하강법을 이용한 볼록함수의 최적화
예
목적함수: J(x) = x} + 2x3 - x932
x의 초깃값: x(0) =[-5 4]
학습률: n = 0.1
x(t+1)=x(t)-m7J×(t))
1500
f(x1, x2)
15,00
한국방송통신대학교
```

### PDF 11쪽

[원본 PDF 11쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=11)

<details>
<summary>11쪽 원본 이미지</summary>

![딥러닝 4강 PDF 11쪽](materials/lecture-pages/lecture-04/page-011.jpg)

</details>

```text
딥러닝
04 딥러닝의학습 기술(1)
1. 경사 하강법의 개념
• 경사 하강법을 이용한 볼록함수의 최적화
예
목적함수: J(x) = x} + 2x3 - x932
x의 초깃값: x(0) =[-5 4]
학습률: n = 0.01
x(t+1)=x(t)-m7J×(t))
90.000
1500
30000
8£88
《(x1. x2)
30.000
-4
-2
이
지
2
15,00
```

### PDF 12쪽

[원본 PDF 12쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=12)

<details>
<summary>12쪽 원본 이미지</summary>

![딥러닝 4강 PDF 12쪽](materials/lecture-pages/lecture-04/page-012.jpg)

</details>

```text
딥러닝
04 딥러닝의학습 기술(1)
1. 경사 하강법의 개념
• 경사 하강법을 이용한 볼록함수의 최적화
예
목적함수: J(x) = x} + 2x3 - x932
x의 초깃값: x(0) =[-5 4]
학습률: 77= 0.5
x(t+1)=x(t)-m7J×(t))
1000
1(x1.x2)
870543220
1500
1000
500
22
-500
-1000원
-1500
15001000-500
500
-500
500 1000 1500
-0001
x1
-1500 」
1500
1000
-500
s00
1000
한국방송통신대학교
```

### PDF 13쪽

[원본 PDF 13쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=13)

<details>
<summary>13쪽 원본 이미지</summary>

![딥러닝 4강 PDF 13쪽](materials/lecture-pages/lecture-04/page-013.jpg)

</details>

```text
딥러닝
04 딥러닝의학습 기술(1)
1. 경사 하강법의 개념
0 경사 하강법의 문제점
• 목적함수가 볼록함수가 아니라면 해의 탐색에 실패할 수 있음
• 모든 파라미터에 대한 목적함수의 편미분이 0이지만 전역
최소치에 해당되지 않는 파라미터 값인 경우
지역 최소치(ocal minima)
안장점(saddle point)
30
0.995
0.990 R
0.985 m
0.980
0.975
f(x1. x2)
-10
-20
-30
-2
x1
-6
~~0
x2
x1
2
6~~0
x2
한국방송통신대학교
```

### PDF 14쪽

[원본 PDF 14쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=14)

<details>
<summary>14쪽 원본 이미지</summary>

![딥러닝 4강 PDF 14쪽](materials/lecture-pages/lecture-04/page-014.jpg)

</details>

```text
딥러닝
04 딥러닝의학습기술(])
2. 경사 하강법의 구현
0 배치 경사 하강법(Batch Gradient Descent, BGD)
• 모든 훈련용 표본으로 한 단계의 파라미터 업데이트를 위한
경사를 계산하는 방식
학습표본 집합
W
Wo(t)
wy(t)
:
Wa(t)
J(w)
AW= 77/(w)
한국방송통신대학교
```

### PDF 15쪽

[원본 PDF 15쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=15)

<details>
<summary>15쪽 원본 이미지</summary>

![딥러닝 4강 PDF 15쪽](materials/lecture-pages/lecture-04/page-015.jpg)

</details>

```text
딥러닝
04 딥러닝의학습 기술(1)
2. 경사 하강법의 구현
0 배치 경사 하강법(Batch Gradient Descent, BGD)
• 목적함수
1
N
J(w)
N
[=1
E:(w), N: 훈련에 사용되는 표본의 수
E: (w): i번째 표본에 대한 손실
w: 가중치, 바이어스 등의 학습 대상 파라미터
7J(W)=
1
N
VE:(W),
[=1
W(t+1) = w(t) -M7J(w)
한 에폭(epoch)마다 한 번씩 파라미터를 업데이트함
> 한 번의 업데이트에 긴 계산 시간을 소비함
4 한국방송통신대학교
```

### PDF 16쪽

[원본 PDF 16쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=16)

<details>
<summary>16쪽 원본 이미지</summary>

![딥러닝 4강 PDF 16쪽](materials/lecture-pages/lecture-04/page-016.jpg)

</details>

```text
딥러닝
04딥러닝의학습 기술(1)
2. 경사 하강법의 구현
• 확률적 경사 하강법(Stochastic Gradient Descent, SGD)
• 훈련 집합에서 무작위 순서로 하나씩 표본 iE {1,2,••,N}에 대한
경사 V:(w) = VE:(w)를 계산하여 파라미터를 업데이트함
학습표본 집합
무작위로
표본 선택
W
Wo(t)
Wi(t)
:
Wa(t)
J;(W)
2Ji-OKyi
1AW= 77ji(W)
w(t+1)= w(t) -n7li(w)
한국방송통신대학교
```

### PDF 17쪽

[원본 PDF 17쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=17)

<details>
<summary>17쪽 원본 이미지</summary>

![딥러닝 4강 PDF 17쪽](materials/lecture-pages/lecture-04/page-017.jpg)

</details>

```text
딥러닝
딥러닝의학습 기술(1)
2. 경사 하강법의 구현
- 확률적 경사 하강법(Stochastic Gradient Descent, SGD)
• 한 에폭 동안 파라미터가 번 업데이트됨
• 배치 방식에 비해 매우 빠르게 파라미터 업데이트가 진행됨
• 무작위로 표본을 선택하고, 표본 단위로 파라미터가 업데이트됨
배치 경사 하강법에 비해 파라미터의 변화가 불규칙하게 진행됨
0.8
0.6
0.4
0.2
0.0
-0.2 -
-0.4 -
-0.6H
-0.8 0.6 0.4 0.2 0.0
w1
SGD
-- Batch GD
0.2
0.4
•단층 피드포워드 신경망
• 붓꽃 데이터에 대한
150회 업데이트 과정
한국방송통신대학교
```

### PDF 18쪽

[원본 PDF 18쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=18)

<details>
<summary>18쪽 원본 이미지</summary>

![딥러닝 4강 PDF 18쪽](materials/lecture-pages/lecture-04/page-018.jpg)

</details>

```text
딥러닝
딥러닝의학습 기술(1)
2. 경사 하강법의 구현
- 확률적 경사 하강법(Stochastic Gradient Descent, SGD)
• 한 에폭 동안 파라미터가 N번 업데이트됨
• 배치 방식에 비해 매우 빠르게 파라미터 업데이트가 진행됨
• 무작위로 표본을 선택하고, 표본 단위로 파라미터가 업데이트됨
• 배치 경사 하강법에 비해 파라미터의 변화가 불규칙하게 진행됨
> 지역 최소치, 안장점 등에서 빠져나오는 데 도움이 될 수 있음
• 극소점 근처에 도달한 상태에서도 파라미터가 계속하여 변화
• 최적의 파라미터로 수렴하지 않을 수 있음
다 동적 학습률 적용: 에폭에 따라 학습률을 점차 작은 값으로 줄임
난 한국방송통신대학교
```

### PDF 19쪽

[원본 PDF 19쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=19)

<details>
<summary>19쪽 원본 이미지</summary>

![딥러닝 4강 PDF 19쪽](materials/lecture-pages/lecture-04/page-019.jpg)

</details>

```text
딥러닝
딥러닝의학습 기술(1)
2. 경사 하강법의 구현
• 미니배치 확률적 경사 하강법(mini-batch SGD)
• 전체 학습표본 집합을 '미니배치'라고하는 작은 크기의
부분집합으로 분할하여 모델을 훈련함
• 각각의 미니배치는 학습표본 집합에서 무작위로 선택함
• 파라미터의 업데이트는 미니배치 단위로 함
학습표본 집합
미니배치(B)
W
wo(t)
wi(t)
:
Wa(t)
AW = 7Vlg(W)
난 한국방송통신대학교
```

### PDF 20쪽

[원본 PDF 20쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=20)

<details>
<summary>20쪽 원본 이미지</summary>

![딥러닝 4강 PDF 20쪽](materials/lecture-pages/lecture-04/page-020.jpg)

</details>

```text
딥러닝
딥러닝의학습 기술(1)
2. 경사 하강법의 구현
• 미니배치 확률적 경사 하강법(mini-batch SGD)
• 배치 경사 하강법에 비해 빠르게 파라미터 업데이트를 진행할 수 있음
•한에폭에 파라미터를 [N/Ngl회 업데이트함
• SGD에 비해 파라미터 업데이트의 불규칙성이 완화되어 안정적인
학습에 도움이 될 수 있음
0.8
0.6
0.4
0.2
0.0
-0.2
-0.4 -
-0.01.0
0.8 -0.6 0.4 -6.2
w1
SGD
- Minibatch SGD
1 Batch GD
0.0
0.2 0.4
• 단층 피드포워드 신경망
• 붓꽃 데이터에 대한
150회 업데이트 과정
• 미니배치 크기=6
0.6
한국방송통신대학교
```

### PDF 21쪽

[원본 PDF 21쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=21)

<details>
<summary>21쪽 원본 이미지</summary>

![딥러닝 4강 PDF 21쪽](materials/lecture-pages/lecture-04/page-021.jpg)

</details>

```text
딥러닝
딥러닝의학습 기술(1)
2. 경사 하강법의 구현
• 미니배치 확률적 경사 하강법(mini-batch SGD)
• 배치 경사 하강법에 비해 빠르게 파라미터 업데이트를 진행할 수 있음
• 한 에폭에 파라미터를 IN/Ngl회 업데이트함
• SGD에 비해 파라미터 업데이트의 불규칙성이 완화되어 안정적인
학습에 도움이 될 수 있음
• 벡터화 및 병렬처리를 활용해 계산 성능을 높일 수 있음
• 특히 GPU를 사용하는 경우 미니배치 단위의 처리를 하면
행렬 연산의 최적화에 유리함
4 한국방송통신대학교
```

### PDF 22쪽

[원본 PDF 22쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=22)

<details>
<summary>22쪽 원본 이미지</summary>

![딥러닝 4강 PDF 22쪽](materials/lecture-pages/lecture-04/page-022.jpg)

</details>

```text
딥러닝
04 딥러닝의학습 기술(1)
2. 경사 하강법의 구현
Keras에서 경사 하강법의 구현
• 모델의 컴파일
예 bp_model_tf.compile(optimizer=optimizers.SGD(0.1, momentum=0.9),
loss=losses.SparseCategoricalCrossentropy(),
metrics=['accuracy' 1)
• 모델의 훈련
예 bp_model_tf.fit(X_tr, y_tr, batch_size=15, epochs=1000,
verbose=2, validation_data=(X_val, y_val))
산 한국방송통신대학교
```

### PDF 23쪽

[원본 PDF 23쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=23)

<details>
<summary>23쪽 원본 이미지</summary>

![딥러닝 4강 PDF 23쪽](materials/lecture-pages/lecture-04/page-023.jpg)

</details>

```text
딥러닝
딥러닝의학습 기술(1)
3. 동적 학습률
• 학습의 진행에 따라 점차 학습률을 줄이는 방식
1 계단형 감쇠 스케줄러
• 반복 횟수의 구간을 정하여 각 구간에 정해진 학습률을 적용함
•tf.keras.optimizers.schedules 모듈의 PiecewiseConstantDecay
클래스 인스턴스 활용
boundaries = [700, 900]
values = [0.1, 0.05, 0.01]
Ir_fn = optimizers.schedules.PiecewiseConstantDecay(
boundaries, values)
bp_model_tf.compile(
optimizer=optimizers.SGD(Ir_fn, momentum=0.9),
loss=losses.Spar seCategoricalCrossentropy(),
metrics=['accuracy'])
한국방송통신대학교
```

### PDF 24쪽

[원본 PDF 24쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=24)

<details>
<summary>24쪽 원본 이미지</summary>

![딥러닝 4강 PDF 24쪽](materials/lecture-pages/lecture-04/page-024.jpg)

</details>

```text
딥러닝
딥러닝의학습 기술(1)
3. 동적 학습률
• 학습의 진행에 따라 점차 학습률을 줄이는 방식
2 지수 함수 감쇠 스케줄러
• 반복 횟수에 따라 초깃값으로부터 지수 함수 형태로 감쇠함
•tf.keras.optimizers.schedules 모듈의 ExponentialDecay
클래스 인스턴스 활용
예
Ir_fn = optimizers. schedules.ExponentialDecay(
initial_learning_rate = 0.1,
decay_steps = 500,
decay_rate = 0.5,
staircase = False)
7= 0.1 . 0.5epoch/500
한국방송통신대학교
```

### PDF 25쪽

[원본 PDF 25쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=25)

<details>
<summary>25쪽 원본 이미지</summary>

![딥러닝 4강 PDF 25쪽](materials/lecture-pages/lecture-04/page-025.jpg)

</details>

```text
딥러닝
딥러닝의학습 기술(1)
3. 동적 학습률
• 학습의 진행에 따라 점차 학습률을 줄이는 방식
③ 다항식 감쇠 스케줄러
• 반복 횟수에 대한 다항식 형태로 학습률을 감쇠함
•tf.keras.optimizers.schedules 모듈의 PolynomialDecay
클래스 인스턴스 활용
예
Ir_fn = optimizers. schedules. PolynomialDecay(
initial_learning_rate = 0.1,
decay_steps = 900,
end_learning_rate = 0.01,
power = 0.5)
step = min(epoch, 900)
7= (0.1- 0.01)· (1-step/900)0.5 + 0.01
한국방송통신대학교
```

### PDF 26쪽

[원본 PDF 26쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=26)

<details>
<summary>26쪽 원본 이미지</summary>

![딥러닝 4강 PDF 26쪽](materials/lecture-pages/lecture-04/page-026.jpg)

</details>

```text
02
심층 신경망의
학습 문제
한국방송통신대학교
geep
learning
```

### PDF 27쪽

[원본 PDF 27쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=27)

<details>
<summary>27쪽 원본 이미지</summary>

![딥러닝 4강 PDF 27쪽](materials/lecture-pages/lecture-04/page-027.jpg)

</details>

```text
딥러닝
딥러닝의학습 기술(1)
1. 불안정한 경사(unstable gradient) 문제
0 경사 소멸(vanishing gradient) 문제
• 심층망을 학습하는 과정에서 입력층으로 갈수록 경사의 크기가
0에 근접하여 연결 가중치의 업데이트가 진행되지 않는 현상
Sigmoid and it's gradient
1.01
- Sigmoid
0.8
•••• Grad. of Sigmoid
0.6
선형
0.4
0.2-
포화
0.0
-6
-4
-2
0
2
4
"
포화
6
한국방송통신대학교
```

### PDF 28쪽

[원본 PDF 28쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=28)

<details>
<summary>28쪽 원본 이미지</summary>

![딥러닝 4강 PDF 28쪽](materials/lecture-pages/lecture-04/page-028.jpg)

</details>

```text
딥러닝
04
딥러닝의학습 기술(1)
1. 불안정한 경사(unstable gradient) 문제
0 경사 소멸(vanishing gradient) 문제
• 경사 소멸 문제의 개선 방법
• 활성함수 개선
Siqmoid tunction
ReLU
1.01
0.
06
ReLu & Leaky ReLu
Leaky ReL
5.....
••• Reu
ReLU, GELU & SwiSh
/
02
0.0
아...........
"
4~
...
• 스킵 연결
•가중치의 적절한 초기화
• 배치 정규화
X
ReLU
er-2
스킵 연결
한국방송통신대학교
```

### PDF 29쪽

[원본 PDF 29쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=29)

<details>
<summary>29쪽 원본 이미지</summary>

![딥러닝 4강 PDF 29쪽](materials/lecture-pages/lecture-04/page-029.jpg)

</details>

```text
딥러닝
딥러닝의학습 기술(1)
1. 불안정한 경사(unstable gradient) 문제
0 경사 폭발(exploding gradient) 문제
• 경사의 크기가 점점 더 커져 연결 가중치가 발산하는 상황
• 원인
• 부적절한 가중치 초깃값
• 지나치게 높은 학습률 등
• 개선 방법
• 배치 정규화
• 경사절단(gradient clipping)
• 규제(regularization)
• 최적화 알고리즘의 개선(Adam, RMSprop 등)
한국방송통신대학교
```

### PDF 30쪽

[원본 PDF 30쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=30)

<details>
<summary>30쪽 원본 이미지</summary>

![딥러닝 4강 PDF 30쪽](materials/lecture-pages/lecture-04/page-030.jpg)

</details>

```text
딥러닝
04
딥러닝의학습 기술(1)
2. 과적합(overfiting) 문제
0 과적함이란?
• 특정 학습 데이터 집합에 지나치게 맞추어져 학습되는 현상
일반화 오류 발생
2
-2
-3
-4
.... f(x)
predicted
25
3.0
0.0
⅛0
• 개선 방법: 드롭아웃, 규제, 데이터 증강 등
난 한국방송통신대학교
```

### PDF 31쪽

[원본 PDF 31쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=31)

<details>
<summary>31쪽 원본 이미지</summary>

![딥러닝 4강 PDF 31쪽](materials/lecture-pages/lecture-04/page-031.jpg)

</details>

```text
03
가중치의 초기화
산 한국방송통신대학교
geep
learning
```

### PDF 32쪽

[원본 PDF 32쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=32)

<details>
<summary>32쪽 원본 이미지</summary>

![딥러닝 4강 PDF 32쪽](materials/lecture-pages/lecture-04/page-032.jpg)

</details>

```text
딥러닝
딥러닝의학습 기술(1)
1. 사전 학습에 의한 가중치 초기화
• 심층 신뢰망(deep belief nets, DBN)을 이용한 가중치 초기화
- Geoffrey Hinton 등(2006): 연결가중치를 단순히 랜덤 값으로 초기화하는
것보다는 적절한 방식으로 초기화함으로써 성능을 개선할 수 있음
• 심층 신뢰망을 사전 학습 하여 연결 가중치를 초기화
RBM-1 RBM-2
Softmax
[Yo
:
DBN
판별기
한국빙송통신대학교
```

### PDF 33쪽

[원본 PDF 33쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=33)

<details>
<summary>33쪽 원본 이미지</summary>

![딥러닝 4강 PDF 33쪽](materials/lecture-pages/lecture-04/page-033.jpg)

</details>

```text
딥러닝
딥러닝의학습 기술(1)
2. Glorot 초기화 방법
0 Xavier Glorot, Yoshua Bengio(2010)
• 연결 가중치를 뉴런의 팬-인(fan-in)과 팬-아웃(fan-out)에 따라 결정되는
값의 범위에 속하는 랜덤 값으로 초기화(sigmoid 유형의 활성함수 사용 모델)
• Keras의 initializers에 2가지 유형의 초기화기 제공
①
tf.keras.initializers.GlorotUniform
• [-limit, 11mit] 범위의 균등분포로 초깃값을 선택
1imit =
6
fanin + fanout
예
from tensorflow.keras import layers
dense_layer = layers.Dense(10, activation='sigmoid',
kernel_initializer='glorot_uniform')
난 한국빙송통신대학교
```

### PDF 34쪽

[원본 PDF 34쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=34)

<details>
<summary>34쪽 원본 이미지</summary>

![딥러닝 4강 PDF 34쪽](materials/lecture-pages/lecture-04/page-034.jpg)

</details>

```text
딥러닝
04
딥러닝의학습 기술(1)
2. Glorot 초기화 방법
0 Xavier Glorot, Yoshua Bengio(2010)
• 연결 가중치를 뉴런의 팬-인(fan-in)과 팬-아웃(fan-out)에 따라 결정되는
값의 범위에 속하는 랜덤 값으로 초기화(sigmoid 유형의 활성함수 사용 모델)
• Keras의 initializers에 2가지 유형의 초기화기 제공
tf.keras.initializers.GlorotNormal
• 평균이 0, 표준편차가 o인 정규분포로 초깃값을 선택
0=
2
fanin + fanout
from tensorflow.keras import Layers
dense_layer = layers.Dense(10, activation='sigmoid',
kernel_initializer='glorot_normal')
다 한국방송통신대학교
```

### PDF 35쪽

[원본 PDF 35쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=35)

<details>
<summary>35쪽 원본 이미지</summary>

![딥러닝 4강 PDF 35쪽](materials/lecture-pages/lecture-04/page-035.jpg)

</details>

```text
딥러닝
04
딥러닝의학습 기술(1)
3. He 초기화 방법
0 Kaiming He, et al(2015)
• ReLU 유형의 활성함수를 사용하는 신경망에 적합한 초기화 방법을 제안
• 팬-인을 기준으로 정해지는 범위의 랜덤 값에 따라 가중치를 초기화함
• Keras의 initializers에 2가지 유형의 초기화기 제공
①
tf.keras.initializers.HeUniform
• [-limit, 11mit] 범위의 균등분포로 초깃값을 선택
limit =
6
fanin
예
from tensorflow.keras import Layers
dense_layer = layers.Dense(10, activation='relu',
kernel_initializer='he_uniform')
산 한국방송통신대학교
```

### PDF 36쪽

[원본 PDF 36쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=36)

<details>
<summary>36쪽 원본 이미지</summary>

![딥러닝 4강 PDF 36쪽](materials/lecture-pages/lecture-04/page-036.jpg)

</details>

```text
딥러닝
딥러닝의학습 기술(1)
3. He 초기화 방법
0 Kaiming He, et al(2015)
• ReLU 유형의 활성함수를 사용하는 신경망에 적합한 초기화 방법을 제안
• 팬-인을 기준으로 정해지는 범위의 랜덤 값에 따라 가중치를 초기화함
• Keras의 initializers에 2가지 유형의 초기화기 제공
②
tf.keras.initializers.HeNormal
• 평균이 0, 표준편차가 o인 정규분포로 초깃값을 선택
2
fanin
from tensorflow.keras import Layers
dense_layer = layers.Dense(10, activation='relu',
kernel_initializer='he_normal')
한국방송통신대학교
```

### PDF 37쪽

[원본 PDF 37쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=37)

<details>
<summary>37쪽 원본 이미지</summary>

![딥러닝 4강 PDF 37쪽](materials/lecture-pages/lecture-04/page-037.jpg)

</details>

```text
국정리하기
• 경사 하강법은 목적함수가 최솟값을 갖게 하는 파라미터 값을
찾는 기법 중 하나로, 적절히 선택된 파라미터 초깃값에서
시작하여 목적함수의 경사를 따라 이동하여 해에 도달하는
방법이다.
• 목적함수가 볼록함수가 아니라면 지역 최소치, 안장점 등의
문제로 인해 단순한 경사 하강법으로 해의 탐색에 실패할
가능성이 있다.
• 배치 경사 하강법은 모든 훈련용 표본에 대한 손실함수 경사의
평균을 이용하여 한 단계의 파라미터 업데이트를 하는 과정을
반복한다.
난 한국방송통신대학교
```

### PDF 38쪽

[원본 PDF 38쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=38)

<details>
<summary>38쪽 원본 이미지</summary>

![딥러닝 4강 PDF 38쪽](materials/lecture-pages/lecture-04/page-038.jpg)

</details>

```text
정리하기
• 확률적 경사 하강법은 훈련 집합에서 무작위로 표본을
선택하여 이에 대한 손실함수 경사를 이용하여 파라미터
업데이트를 하는 과정을 반복한다.
• 미니배치 SGD는 전체 학습표본 집합을 작은 크기의
부분집합으로 분할한 미니배치 단위로 SGD를 수행한다.
• 미니배치 SGD는 배치 경사 하강법에 비해 빠르게 파라미터
업데이트를 진행할 수 있으며, 단순한 SGD에 비해 파라미터
업데이트의 불규칙성이 완화되어 더 안정적인 학습에 도움이
될 수 있다.
산 한국방송통신대학교
```

### PDF 39쪽

[원본 PDF 39쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=39)

<details>
<summary>39쪽 원본 이미지</summary>

![딥러닝 4강 PDF 39쪽](materials/lecture-pages/lecture-04/page-039.jpg)

</details>

```text
국정리하기
• 에폭이 진행됨에 따라 점차 학습률을 줄이는 동적 학습률을
활용할 수 있다.
• 심층망을 학습하는 과정에서 불안정한 경사 문제, 과적합 문제
등은 올바른 학습의 진행을 가로막는 요인이다.
• 심증망의 학습을 개선하기 위해 ReLU 등의 활성함수, 가중치의
적절한 초기화, 배치 정규화, 규제, 드롭아웃 등 다양한 기술이
활용된다.
• GlorotL He 기법으로 파라미터를 초기화하면 층을 거치며
신호의 분산이 폭발하거나 소실되는 것을 억제하여, 훈련
초기의 학습이 안정적으로 진행되는 데 도움이 될 수 있다.
4 한국방송통신대학교
```

### PDF 40쪽

[원본 PDF 40쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=40)

<details>
<summary>40쪽 원본 이미지</summary>

![딥러닝 4강 PDF 40쪽](materials/lecture-pages/lecture-04/page-040.jpg)

</details>

```text
05
강
다음시간안내
딥러닝의 학습 기술(2)
한국빙송통신대학교
geep
learning
```
