# 2강. 다층 퍼셉트론과 역전파

- 과목: 딥러닝
- 원본: [강의 PDF](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf) · 61쪽
- 작성 방식: PDF 기반 핵심 정리 + 전체 페이지 변환

## 핵심 정리

은닉층은 입력 공간을 변환한다. 서로 다른 경계를 조합하여 단일 선형 경계로는 구분할 수 없는 패턴을 분리할 수 있다.

여러 선형 변환의 합성은 선형 변환이다. 비선형 활성화가 다층 구조의 표현 능력에 중요하다.

## 복습 질문

1. XOR 분류를 위해 다층 퍼셉트론의 은닉층이 하는 역할은?
2. 다음 설명은 옳은가? 은닉층이 있더라도 모든 층이 선형 변환만 수행하면 전체도 선형 변환으로 합칠 수 있다.

<details>
<summary>정답과 해설</summary>

1. **입력을 변환해 출력층에서 구분할 수 있는 표현을 만든다.** 은닉층은 입력 공간을 변환한다. 서로 다른 경계를 조합하여 단일 선형 경계로는 구분할 수 없는 패턴을 분리할 수 있다.
2. **O** 여러 선형 변환의 합성은 선형 변환이다. 비선형 활성화가 다층 구조의 표현 능력에 중요하다.

</details>

## PDF 전체 강의 내용

아래는 원본의 모든 페이지를 순서대로 옮긴 자료입니다. 페이지별 이미지는 수식·도표·코드의 배치를 보존합니다. 변환 텍스트는 OCR 인식 결과로 오탈자, 수식·표의 순서 오류가 있을 수 있습니다. 정확한 표기와 시각 정보는 각 페이지 이미지 또는 PDF를 확인하세요.

원본 PDF와 페이지 이미지는 `materials/` 아래에 있어 Git 추적에서 제외됩니다.

### PDF 1쪽

[원본 PDF 1쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=1)

<details>
<summary>1쪽 원본 이미지</summary>

![딥러닝 2강 PDF 1쪽](materials/lecture-pages/lecture-02/page-001.jpg)

</details>

```text
02
강
딥러닝
다층 퍼셉트론과
역전파
컴퓨터과학과 이병래 교수
한국방송통신대학교
geep
learning
```

### PDF 2쪽

[원본 PDF 2쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=2)

<details>
<summary>2쪽 원본 이미지</summary>

![딥러닝 2강 PDF 2쪽](materials/lecture-pages/lecture-02/page-002.jpg)

</details>

```text
3
학습목차
5
다층퍼셉트론의 개념
역전파학습
실습: 역전파를 이용한 다층퍼셉트론학습
다중 클래스 분류를 위한 다층퍼셉트론학습
실습:다중 클래스 분류
한국방송통신대학교
deeP
learning
```

### PDF 3쪽

[원본 PDF 3쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=3)

<details>
<summary>3쪽 원본 이미지</summary>

![딥러닝 2강 PDF 3쪽](materials/lecture-pages/lecture-02/page-003.jpg)

</details>

```text
01
다층 퍼셉트론의 개념
난 한국방송통신대학교
geep
learning
```

### PDF 4쪽

[원본 PDF 4쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=4)

<details>
<summary>4쪽 원본 이미지</summary>

![딥러닝 2강 PDF 4쪽](materials/lecture-pages/lecture-02/page-004.jpg)

</details>

```text
딥러닝
02 다층퍼셉트론과역전파
1. 단층 퍼셉트론의 한계
• 선형 함수로 표현되는 결정경계로 국한되는 학습 능력
X1
22^
133
21+ 22- 0.5= 0
O 출력=0
& 출력=1
22
(-0.5
어
1
1
X1
OR
난 한국방송통신대학교
```

### PDF 5쪽

[원본 PDF 5쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=5)

<details>
<summary>5쪽 원본 이미지</summary>

![딥러닝 2강 PDF 5쪽](materials/lecture-pages/lecture-02/page-005.jpg)

</details>

```text
딥러닝
02 다층퍼셉트론과역전파
1. 단층 퍼셉트론의 한계
• 선형 함수로 표현되는 결정경계로 국한되는 학습 능력
X1
22^
133
W;
W2
0
O 출력=0
* 출력=1
22
1
1
XOR
X1
난 한국방송통신대학교
```

### PDF 6쪽

[원본 PDF 6쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=6)

<details>
<summary>6쪽 원본 이미지</summary>

![딥러닝 2강 PDF 6쪽](materials/lecture-pages/lecture-02/page-006.jpg)

</details>

```text
딥러닝
02
다층퍼셉트론과역전파
2. 다층 퍼셉트론을 이용한 문제 해결
0 증을 추가하면 다양한 경계의 표현이 가능함
224
01
21
21+ 22- 0.5= 0
01= 0
02
1*c
01
02
a
21+22-1.5=0
0b
01= 1
0
d
02
= 1
0.5
1
-1
22
-1.5
1
-0.5)
1
02.
1
a
01-02- 0.5 = 0
0b.
C,d
1
¾/ 레이블이 제공되지 않는 내부 층의 학습 알고리즘이 필요함
난 한국방송통신대학교
```

### PDF 7쪽

[원본 PDF 7쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=7)

<details>
<summary>7쪽 원본 이미지</summary>

![딥러닝 2강 PDF 7쪽](materials/lecture-pages/lecture-02/page-007.jpg)

</details>

```text
02
역전파 학습
산 한국방송통신대학교
geep
learning
```

### PDF 8쪽

[원본 PDF 8쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=8)

<details>
<summary>8쪽 원본 이미지</summary>

![딥러닝 2강 PDF 8쪽](materials/lecture-pages/lecture-02/page-008.jpg)

</details>

```text
딥러닝
02
다층퍼셉트론과역전파
1. 다층 퍼셉트론(Multi-Layer Perceptron, MLP)
1 입력증과 출력증 사이에 1개 이상의 층이 있는 피드포워드 신경망
w(1)
w(2)
X1
262
:
:
0(1)
(2)
- ½1
(2)
0k
(2)
N
YN
(1)
m
입력층 은닉층
출력층
® 은닉증(hidden layer): 직접적인 레이블이 제공되지 않음
산 한국방송통신대학교
```

### PDF 9쪽

[원본 PDF 9쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=9)

<details>
<summary>9쪽 원본 이미지</summary>

![딥러닝 2강 PDF 9쪽](materials/lecture-pages/lecture-02/page-009.jpg)

</details>

```text
딥러닝
02
다층퍼셉트론과역전파
2. 다층 퍼셉트론의 학습
- 역전파(backpropagation)
- 1974년 Paul Werbos, 1986년 David Rumelhart 등이 발표한
다층 피드포워드 신경망의 학습 알고리즘
• 경사 하강법을 이용하여 지도학습 방식으로 신경망을 훈련
• 활성함수가 미분 가능해야 함
• Rumelhart 등의 논문에서는 시그모이드 함수를 뉴런의
활성함수로 사용
1
p(2) =
1+e-u
® 시그모이드 함수는 v의 전 범위에서 미분 가능함
dep(U) 16(2)11-0(u)}
du
4 한국방송통신대학교
```

### PDF 10쪽

[원본 PDF 10쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=10)

<details>
<summary>10쪽 원본 이미지</summary>

![딥러닝 2강 PDF 10쪽](materials/lecture-pages/lecture-02/page-010.jpg)

</details>

```text
딥러닝
다층퍼셉트론과역전파
2. 다층 퍼셉트론의 학습
• 경사 하강법을 이용한 파라미터 최적화
• 손실함수(loss function) E(w)를 정의
® 손실함수: 모델이 얼마나 예측을 잘하고 있는지 평가하는 함수
7 E(w)를 최소화하는 파라미터를 결정하는 최적화를 수행
예 파라미터가 2개인 경우 (wr과 w)
OE
TE
PE의 음의 방향으로
파라미터를 업데이트함
W2
OE
wi
M-77E
0 목표
WiK W1-7
E(Wi,Wz)
OE
W2 5W2-77
OWz
W1
한국방송통신대학교
```

### PDF 11쪽

[원본 PDF 11쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=11)

<details>
<summary>11쪽 원본 이미지</summary>

![딥러닝 2강 PDF 11쪽](materials/lecture-pages/lecture-02/page-011.jpg)

</details>

```text
딥러닝
다층퍼셉트론과역전파
2. 다층 퍼셉트론의 학습
0 경사 하강법을 이용한 다중 퍼셉트론의 학습
학습표본 (x,y)의 집합
w(1)
w(2)
2)
V1!
(2)
X2
Vrl
Vk
(2)
X
a
VW!
1)
0
m
※ 손실함수: E(y,y) =
N
2
(jx- yx)2
한국방송통신대학교
```

### PDF 12쪽

[원본 PDF 12쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=12)

<details>
<summary>12쪽 원본 이미지</summary>

![딥러닝 2강 PDF 12쪽](materials/lecture-pages/lecture-02/page-012.jpg)

</details>

```text
딥러닝
02
다층퍼셉트론과역전파
3. 역전파 알고리즘
0 출력증 연결 가중치의 학습 - k번째 출력 뉴런
(L-1)
(L
O
02
~
,(L)
(L)
WIK
W2k
(L)
Wik
:
요
있 :
-* Ik
:
0%-)
은닉층(L- 1)
출력층(L)
2x=9(45).
V1
:
> yk (레이블)
:
YN
난 한국방송통신대학교
OE(y,y)
W(t+ 1)= w)(t)- Aw)(t)
```

### PDF 13쪽

[원본 PDF 13쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=13)

<details>
<summary>13쪽 원본 이미지</summary>

![딥러닝 2강 PDF 13쪽](materials/lecture-pages/lecture-02/page-013.jpg)

</details>

```text
딥러닝
02
다층퍼셉트론과역전파
3. 역전파 알고리즘
0 출력증 연결 가중치의 학습 - k번째 출력 뉴런
® 체인 룰(chain rule)을 이용한 편미분 계산
X-
hTz
f
Z= f(x)
ax
Y=g(3)
z= h(g(x))
Z= h(y)
az
az ay
-.
m=ay ax
⅜h(y)
0g(X)
=
•-
ay
ax
4 한국방송통신대학교
```

### PDF 14쪽

[원본 PDF 14쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=14)

<details>
<summary>14쪽 원본 이미지</summary>

![딥러닝 2강 PDF 14쪽](materials/lecture-pages/lecture-02/page-014.jpg)

</details>

```text
딥러닝
22
다층퍼셉트론과역전파
3. 역전파 알고리즘
0 출력층 연결 가중치의 학습 - k번째 출력 뉴런
(L-1)
1
E(y,y) :
½2(-3)3
(L)
Walk
0ft-2)
(L)
Wik/
(L-1)
0
m
, (L)
9k
OE(j,y)
(L)
owik
aut)
o4)- OE0.92. 0ik
=&(1-jx)(jx- ½x)
난 한국빙송동신대학교
```

### PDF 15쪽

[원본 PDF 15쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=15)

<details>
<summary>15쪽 원본 이미지</summary>

![딥러닝 2강 PDF 15쪽](materials/lecture-pages/lecture-02/page-015.jpg)

</details>

```text
딥러닝
22
다층퍼셉트론과역전파
3. 역전파 알고리즘
• 출력증 연결 가중치의 학습 - K번째 출력 뉴런
(L-1)
1
(L)
Walk
0(-1)
(L)
Wik
w,m!
(L-1)
0
M2
, (L)
SS
* Vk
E(j,y) =
220-8)?
p=1
OE(y,y)
, (L)
= 있
on;k
% =I(1-8k)(¾×- 2e)
연결 가중치 업데이트
AW
06%= 7%()
w (C+1)=w(t)-Aw/(t)
맛((+1)=(€)-A0(t)
한국방송통신대학교
```

### PDF 16쪽

[원본 PDF 16쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=16)

<details>
<summary>16쪽 원본 이미지</summary>

![딥러닝 2강 PDF 16쪽](materials/lecture-pages/lecture-02/page-016.jpg)

</details>

```text
딥러닝
다층퍼셉트론과역전파
3. 역전파 알고리즘
• 은닉증 연결 가중치의 학습 -j번째 은닉증 뉴런
o,-1)
(L+1)
일-1)
:
(L)
1j
(L)
W2;
i,t)-
w'+))
, (L+1)
Wik
(L+1)
(L+1)
0
•••
(L+1)
(L)
Wnj
(L- 1)번째 층
OE(y.y)
OwS)
:
(L+1
Wim
,(L+1)
Um
(L+1)
0m
OE(g,y)
aut)
은닉층(L)
(L)
ou;
awl)
(1-1)
Oi
(L + 1)번째 층
한국빙송통신대학교
```

### PDF 17쪽

[원본 PDF 17쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=17)

<details>
<summary>17쪽 원본 이미지</summary>

![딥러닝 2강 PDF 17쪽](materials/lecture-pages/lecture-02/page-017.jpg)

</details>

```text
딥러닝
02
다층퍼셉트론과역전파
3. 역전파 알고리즘
• 은닉층 연결 가중치의 학습 -j번째 은닉층 뉴런
OE(g,y)
(L)
dvi;
OE(y,y)
aust)
aut)
aw()
2,.!)
0,t)
(1-1)
(L+1)
Wi1
(L+1)
Wik
044) =
OE(y,y)
ao,4)
a0,4)
aut)
OE(y,y)
=
1OE(g,y)
Ou/+1)
k=1
auk+2)
004)
=
>
있+ WK+)
k=1
(L+1)
¼k
0o,t)
00= 9"(1-0%)
한국빙송통신대학교
0
, (L+1)
그 ...
(L+1)
ok. ...
(L+1)
```

### PDF 18쪽

[원본 PDF 18쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=18)

<details>
<summary>18쪽 원본 이미지</summary>

![딥러닝 2강 PDF 18쪽](materials/lecture-pages/lecture-02/page-018.jpg)

</details>

```text
딥러닝
다층퍼셉트론과역전파
3. 역전파 알고리즘
• 은닉증 연결 가중치의 학습 -j번째 은닉증 뉴런
o,-1)
(L+1)
일-1)
:
(L)
1j
(L)
W2;
(L+1)
0
•••
i,t)-
w'+))
, (L+1)
Wik
(L+1)
(L+1)
②“ %
••.
:
(L+1
Wim
,(L+1)
2m
(L+1)
:
()
Wnj
(L - 1)번째 층
은닉층(L)
(L+ 1)번째 증
OE(y,y)
aw;
난 한국방송통신대학교
```

### PDF 19쪽

[원본 PDF 19쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=19)

<details>
<summary>19쪽 원본 이미지</summary>

![딥러닝 2강 PDF 19쪽](materials/lecture-pages/lecture-02/page-019.jpg)

</details>

```text
딥러닝
다층퍼셉트론과역전파
3. 역전파 알고리즘
• 은닉증 연결 가중치의 학습 - j번째 은닉증 뉴런
AW) = 70(4) 04-1)
064= 70()
w〉(e+ 1)= wW)(t)- AwL)(t)
b!"(E+ 1)= 6(0)- 06") (C)
산 한국방송통신대학교
```

### PDF 20쪽

[원본 PDF 20쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=20)

<details>
<summary>20쪽 원본 이미지</summary>

![딥러닝 2강 PDF 20쪽](materials/lecture-pages/lecture-02/page-020.jpg)

</details>

```text
딥러닝
02 다층퍼셉트론과역전파
4. 모멘텀을 이용한 학습
0 가속 기법을 이용한 경사 하강법의 개선
• w의 변화량을 ' 속도(velocity)'라는 개념으로 봄
£=00
W(t+ 1) = W(t) + V(t)
£=00
W(t) 2(t)(¢+1)
• 이전 시점의 속도를 모멘텀 m의 비율로 반영함
V(t)= mV(t-1)-AW(t), AW(E)= 7aw
난 한국빙송동신대학교
```

### PDF 21쪽

[원본 PDF 21쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=21)

<details>
<summary>21쪽 원본 이미지</summary>

![딥러닝 2강 PDF 21쪽](materials/lecture-pages/lecture-02/page-021.jpg)

</details>

```text
03
실습: 역전파를 이용한
다층 퍼셉트론 학습
산 한국방송통신대학교
geep
learning
```

### PDF 22쪽

[원본 PDF 22쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=22)

<details>
<summary>22쪽 원본 이미지</summary>

![딥러닝 2강 PDF 22쪽](materials/lecture-pages/lecture-02/page-022.jpg)

</details>

```text
딥러닝
02/ 다층퍼셉트론과역전파
1. 붓꽃 식별을 위한 역전파 모델의 구현
0 시그모이드 활성함수
1
8(2) =
1+e-x
2-1[3] 활성함수- 시그모이드
7
def sigmoid(x):
2
× : numpy array
3
return 1/ (1 + np.exp(-x))
한국방송통신대학교
```

### PDF 23쪽

[원본 PDF 23쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=23)

<details>
<summary>23쪽 원본 이미지</summary>

![딥러닝 2강 PDF 23쪽](materials/lecture-pages/lecture-02/page-023.jpg)

</details>

```text
딥러닝
02
다층퍼셉트론과역전파
1. 붓꽃 식별을 위한 역전파 모델의 구현
• 손실함수- 평균제곱오차(MSE)
E(j,y)
2
2
(20-2)?
[=1 k=1
2-1[4] 손실함수- mse, cross entropy
def 1oss_mse(y, y_hat):
IOSS = 0.0
for i in range(len(y)):
err = y_hat[i] - y[i]
loss += np.dot(err, err)
return loss / len(y)
e(1) =g() - y(1)
loss = I:(e()·e(0)/ns
ms: 표본 개수
7
2
3
4
5
6
7
•.....
학습 중 모델 손실 변화의 확인을 위한 것으로, 본 실습 코드의 MLP 훈련을
위한 함수에서 이 함수를 직접 사용하지는 않음
한국방송통신대학교
```

### PDF 24쪽

[원본 PDF 24쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=24)

<details>
<summary>24쪽 원본 이미지</summary>

![딥러닝 2강 PDF 24쪽](materials/lecture-pages/lecture-02/page-024.jpg)

</details>

```text
딥러닝
02
다층퍼셉트론과역전파
1. 붓꽃 식별을 위한 역전파 모델의 구현
a Dense 클래스
완전연결층을 구성하기 위한 클래스
• 인스턴스 변수
• self.nin, self .nout : 완전연결층의 입력 및 출력의 수
• Self.w, self.b : 가중치와 바이어스
•
self.activation : 활성함수
• self.dE_du : OE/ou를 계산하는 함수
• self.do_du : Oo/ou를 계산하는 함수
• self.velocity-w, self. velocity_b : 모멘텀을 적용한 가중치
변화량
• self.in_vec, self . out_vec : 역전파를 위한 층의 입력과 출력
보관
단 한국방송통신대학교
```

### PDF 25쪽

[원본 PDF 25쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=25)

<details>
<summary>25쪽 원본 이미지</summary>

![딥러닝 2강 PDF 25쪽](materials/lecture-pages/lecture-02/page-025.jpg)

</details>

```text
딥러닝
02
다층퍼셉트론과역전파
1. 붓꽃 식별을 위한 역전파 모델의 구현
a Dense 클래스
• 메소드 목록
Iinit-(self,nIn, nout,activation='sigmoid', 1oss='mse'):
완전연결층의 초기화
• output (Self, X) : 입력 X에 대한 출력 계산
gd(self, aw, db, momentum=e) : 경사 하강법에 따라 w 및 b 갱신
•dE_du_sigmoid_mse(self, y) : 손실함수가 MSE일 때 OE/au
계산
dE_dusigmoid_ce(self, y) : 손실함수가 CE일 때 OE/ou 계산
• doldusigmoid(self) : 시그모이드 함수에 대한 0o/ou 계산
산 한국방송통신대학교
```

### PDF 26쪽

[원본 PDF 26쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=26)

<details>
<summary>26쪽 원본 이미지</summary>

![딥러닝 2강 PDF 26쪽](materials/lecture-pages/lecture-02/page-026.jpg)

</details>

```text
딥러닝
02
다층퍼셉트론과역전파
1. 붓꽃 식별을 위한 역전파 모델의 구현
2-1 [5] Dense 클래스 - 완전연결층
2
3
4
5
6
7
8
9
10
17
12
13
class Dense():
def init_(self, nIn, nout, activation='sigmoid', 1oss='mse'):
self.nIn = nin
# 입력의 수
self .nout = nOut
# 출력의 수
# 가중치(w)와 바이어스(b)를 He normal 방식으로 초기화
rnd = np. random. default_rng()
self.w = rnd.normal(scale = np.sqrt(2.0 / self.nin),
size = (self.nout, self.nin)). astype(np.float32)
self.b =rnd.nomal (scale = np.sqrt(2.0 / self.nin),
size = self.nout).astype(np.float32)
# 활성함수 설정
if activation == 'sigmoid':
••••••
한국방송통신대학교
```

### PDF 27쪽

[원본 PDF 27쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=27)

<details>
<summary>27쪽 원본 이미지</summary>

![딥러닝 2강 PDF 27쪽](materials/lecture-pages/lecture-02/page-027.jpg)

</details>

```text
딥러닝
02 다층퍼셉트론과역전파
1. 붓꽃 식별을 위한 역전파 모델의 구현
2-1[5] Dense 클래스 - 완전연결층
2
3
4
••.
17
12
13
14
15
16
17
18
1 class Dense():
def _init.
1(self, nin, nout, activation='sigmoid', loss='mse'):
self.nIn = nin
# 입력의 수
self.nout = nout
# 출력의 수
••••••
# 활성함수 설정
if activation == 'sigmoid' :
self.activation = Sigmoid
if loss = 'ce':
self.dE_du = self.dE_du_sigmoid_ce
else:
self.dE_du = self.dE_du_sigmoid_mse
self.do_du = self.do_du_sigmoid
# 모멘텀을 적용하기 위한 속도의 초깃값 설정
self.velocity w, self.velocity_b = 0.0, 0.0
한국방송통신대학교
```

### PDF 28쪽

[원본 PDF 28쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=28)

<details>
<summary>28쪽 원본 이미지</summary>

![딥러닝 2강 PDF 28쪽](materials/lecture-pages/lecture-02/page-028.jpg)

</details>

```text
딥러닝
다층퍼셉트론과역전파
1. 붓꽃 식별을 위한 역전파 모델의 구현
2-1 [5] Dense 클래스 - 완전연결층
•••
20
21
22
23
24
25
26
27
28
1 class Dense():
......
# 입력 X에 대한 출력 계산
def output (self, X):
self. in_vec = X
# BP 학습을 위해 입력 보관
# 입력의 가중 합 계산
u = np. array([np.dot(self.w[i], X) + self.b[i]
for i in range(self.nout)], dtype=np. float 32)
# 활성함수를 적용한 출력 계산
self.out_vec = self.activation(u) # BP 학습을 위해 출력 보관
return self.out_vec
한국방송통신대학교
```

### PDF 29쪽

[원본 PDF 29쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=29)

<details>
<summary>29쪽 원본 이미지</summary>

![딥러닝 2강 PDF 29쪽](materials/lecture-pages/lecture-02/page-029.jpg)

</details>

```text
딥러닝
02
다층퍼셉트론과역전파
1. 붓꽃 식별을 위한 역전파 모델의 구현
2-1[5] Dense 클래스 - 완전연결층
...
30
31
32
33
34
35
36
37
38
1 class Dense():
......
# 경사 하강법에 따라 w 및 b 갱신(dw와 db는 학습률이 반영된 변화량임)
def gd(self, aw, db, momentun=0):
self.velocity-w = self. velocity-w * momentum - aw
self.velocity_b = self. velocityb * momentum - db
self .w += self.velocity_w
self.b += self. velocity」b
def dE_du_sigmid_mse(self, y):
return (self.out_vec - y) * self.do_du_sigmoid()
4 한국방송통신대학교
```

### PDF 30쪽

[원본 PDF 30쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=30)

<details>
<summary>30쪽 원본 이미지</summary>

![딥러닝 2강 PDF 30쪽](materials/lecture-pages/lecture-02/page-030.jpg)

</details>

```text
딥러닝
02 다층퍼셉트론과역전파
1. 붓꽃 식별을 위한 역전파 모델의 구현
2-1 [5] Dense 클래스 - 완전연결층
•••
37
38
39
40
47
42
43
44
1 class Dense():
......
def dE_dusigmoid_mse(self, y):
return (self.out_vec - y) * self.do_du_sigmoid()
def dE_du_sigmoid_ce(self, y):
return self.out_vec - y
def do_du_sigmoid(self):
return self.out_vec * (1- self.out_vec)
산 한국방송통신대학교
```

### PDF 31쪽

[원본 PDF 31쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=31)

<details>
<summary>31쪽 원본 이미지</summary>

![딥러닝 2강 PDF 31쪽](materials/lecture-pages/lecture-02/page-031.jpg)

</details>

```text
딥러닝
02
다층퍼셉트론과역전파
1. 붓꽃 식별을 위한 역전파 모델의 구현
• BP_Model 클래스
• 역전파 학습을 하는 다층 피드포워드 모델 클래스
• 인스턴스 변수
• self.nLayers : 모델의 층수
self.layers : 모델을 구성하는 완전연결층의 배열
• Self.ohe : one-hot encoding된 레이블 벡터의 배열
• self.loss : 손실함수
산 한국방송통신대학교
```

### PDF 32쪽

[원본 PDF 32쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=32)

<details>
<summary>32쪽 원본 이미지</summary>

![딥러닝 2강 PDF 32쪽](materials/lecture-pages/lecture-02/page-032.jpg)

</details>

```text
딥러닝
02 다층퍼셉트론과역전파
1. 붓꽃 식별을 위한 역전파 모델의 구현
0 BP_Model 클래스
• 메소드 목록
•_init_(self, nunitLst, 1oss='mse',
activation_h='sigmoid'
', activation_o='sigmoid'):
역전파 모델의 초기화
nunitLst: 각 층의 유닛 수를 입력층-*출력층 순으로 나열한 리스트
• loss:사용할 손실함수
- activation_h,activation_o: 은닉층과 출력층의 활성함수
• predict(self, X): 입력 표본의 배열 X에 대한 출력을 추론함
• fit(self, X, y, N, epochs, eta-0.01, momentum=-0): N개의 입력
표본 배열 x와 레이블 배열 y를 이용하여 모델을 훈련함
한국방송통신대학교
```

### PDF 33쪽

[원본 PDF 33쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=33)

<details>
<summary>33쪽 원본 이미지</summary>

![딥러닝 2강 PDF 33쪽](materials/lecture-pages/lecture-02/page-033.jpg)

</details>

```text
딥러닝
02 다층퍼셉트론과역전파
1. 붓꽃 식별을 위한 역전파 모델의 구현
2-1[6] BP_Model : BP 학습을 하는 피드포워드 모델 클래스
1 class BP_Model ():
> 각층의 유닛 수를 입력층-•출력층 순으로 나열한 리스트
2
3
4
5
6
7
8
9
10
17
12
13
def init_(self, nunitLst, 1oss='mse',
activation_h='sigmoid', activation_o='sigmoid'):
layers = []
self.nLayers = len(nunitLst) - 1
# 은닉층 구성
for i in range(self.nLayers - 1):
layers. append(Dense(nUnitLst[1], nUnitLst[i+1],
activation=activation_h, 1oss=loss))
# 출력층 구성
layers.append(Dense(nunitlst[self.nLayers-1],
nunitLst[self.nLayers], activation=activation_o, loss=loss))
......
한국방송통신대학교
```

### PDF 34쪽

[원본 PDF 34쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=34)

<details>
<summary>34쪽 원본 이미지</summary>

![딥러닝 2강 PDF 34쪽](materials/lecture-pages/lecture-02/page-034.jpg)

</details>

```text
딥러닝
02 다층퍼셉트론과역전파
1. 붓꽃 식별을 위한 역전파 모델의 구현
2-1[6] BP_Model : BP 학습을 하는 피드포워드 모델 클래스
1 class BP_Model():
2
def init_(self, nunitLst, 1oss='mse',
3
activation_h='sigmoid', activation_='sigoid'):
...
10
11
12
13
14
15
16
17
•.....
# 출력층 구성
layers. append(Dense(nUnitLst[self.nLayers-1],
nUnitLst[self.nLayers], activation=activation_0, 1oss=loss))
self.layers = np.array(layers, dtype=object)
self.ohe = np. identity(nUnitLst[-1])
if loss = 'ce':
self.10ss = loss_ce
else:
18
self.l0ss = loss_mse
한국방송통신대학교
```

### PDF 35쪽

[원본 PDF 35쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=35)

<details>
<summary>35쪽 원본 이미지</summary>

![딥러닝 2강 PDF 35쪽](materials/lecture-pages/lecture-02/page-035.jpg)

</details>

```text
딥러닝
02 다층퍼센트론과역전파
1. 붓꽃 식별을 위한 역전파 모델의 구현
2-1[6] BP_Model : BP 학습을 하는 피드포워드 모델 클래스
...
20
21
22
23
24
25
26
27
1 class BP_Model():
•.....
def predict(self, x):
res = []
for j in range(len(x)):
XX = XL]]
for i in range(self.nLayers):
xx = self.layers[i].output(xx)
res. append(xx)
return np.array (res)
산 한국방송통신대학교
```

### PDF 36쪽

[원본 PDF 36쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=36)

<details>
<summary>36쪽 원본 이미지</summary>

![딥러닝 2강 PDF 36쪽](materials/lecture-pages/lecture-02/page-036.jpg)

</details>

```text
딥러닝
02 다층퍼셉트론과역전파
1. 붓꽃 식별을 위한 역전파 모델의 구현
2-1[6] BP_Model : BP 학습을 하는 피드포워드 모델 클래스
1 class BP_Model():
...
29
30
31
32
33
34
35
36
37
38
39
......
def fit(self, X, y, N, epochs, eta=0.01, momentum=0):
# 학습표본의 인덱스를 무작위 순서로 섞음
idx = 1ist(range(N))
np. random. shuff le(idx)
X = np.array([X[idx[i]] for i in range(N)])
if self.layers[self.nLayers-1].nout == 1:
y = np.array([[y[idx[i]]] for i in range(N)])
else:
y = np.array([self.oheLy[idx[i]]] for i in range(N)])
f= 'Epochs = {:4d} Loss = {:8.5f}'
산 한국방송통신대학교
```

### PDF 37쪽

[원본 PDF 37쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=37)

<details>
<summary>37쪽 원본 이미지</summary>

![딥러닝 2강 PDF 37쪽](materials/lecture-pages/lecture-02/page-037.jpg)

</details>

```text
딥러닝
02 다층퍼센트론과역전파
1. 붓꽃 식별을 위한 역전파 모델의 구현
2-1[6] BP_Model : BP 학습을 하는 피드포워드 모델 클래스
1 class BP_Mode1():
...
29
•..
39
40
41
42
43
44
45
46
47
......
def fit(self, X, y, N, epochs, eta=0.01, momentum=-0):
••••••
f='Epochs = {:4d} Loss = {:8.5f}'
# w와 b의 변화량을 저장할 수 있게 준비함
c, db = [], []
for i in range(self.nLayers):
dw . append(np.zeros((self.layers[1].nout,
self.layers[1].nIn), dtype=np. f1oat32))
db. append(np.zeros(self.layers[1].nout, dtype=np.float32))
for n in range(epochs):
••••••
산 한국방송통신대학교
```

### PDF 38쪽

[원본 PDF 38쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=38)

<details>
<summary>38쪽 원본 이미지</summary>

![딥러닝 2강 PDF 38쪽](materials/lecture-pages/lecture-02/page-038.jpg)

</details>

```text
그러닝 (
12. 다층퍼셉트론과역전파
1. 붓꽃 식별을 위한 역전파 모델의 구현
2-1[6] BP_Model : BP 학습을 하는 피드포워드 모델 클래스
1 class BP_Model():
•••
29
•••
46
47
48
49
50
51
52
53
54
......
def fit(self, X, y, N, epochs, eta=0.01, momentum=-0):
•••••.
for n in range(epochs):
for m in range(N):
OE(j,y)
=
aE(y) auL)
(L)
Ov,k
(L)
((L)
OuiR
#
output layer
iCurrLayer = self.nLayers - 1
currLayer = self.layers[iCurrLayer]
self .predict([X[m]])
delta = currLayer.dE_du(y[m])
du_dw = currLayer. in_vec
••••••
한국방송통신대학교
```

### PDF 39쪽

[원본 PDF 39쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=39)

<details>
<summary>39쪽 원본 이미지</summary>

![딥러닝 2강 PDF 39쪽](materials/lecture-pages/lecture-02/page-039.jpg)

</details>

```text
그러닝 (
02 다층퍼셉트론과역전파
1. 붓꽃 식별을 위한 역전파 모델의 구현
2-1[6] BP_Model : BP 학습을 하는 피드포워드 모델 클래스
1 class BP_Model():
...
......
29
def fit(self, X, y, N, epochs, eta=0.01, momentum=-0):
•••
•••••.
46
for n in range(epochs):
DE(9.82_8E(98).au)
=
47
for m in range(N):
, (L)
(L)
Ov,k
, (L)
au;k
48
#
output layer
•••
••••••
54
for j in range(currLayer.nout):
55
cwLicurrLayer][j] = eta * delta[j] * du_ow
56
db[icurrLayer][j] = eta * delta[j]
57
nextDelta = delta
58
nextLayer = currLayer
한국방송통신대학교
```

### PDF 40쪽

[원본 PDF 40쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=40)

<details>
<summary>40쪽 원본 이미지</summary>

![딥러닝 2강 PDF 40쪽](materials/lecture-pages/lecture-02/page-040.jpg)

</details>

```text
딥러닝
02 다층퍼센트론과역전파
1. 붓꽃 식별을 위한 역전파 모델의 구현
2-1[6] BP_Model : BP 학습을 하는 피드포워드 모델 클래스
29
...
46
47
•••
60
67
62
63
64
65
66
67
def fit(self, X, y, N, epochs, eta=0.01, momentur=0):
••••••
for n in range(epochs):
for m in range(N):
••••••
a0,4)
L
k=1
004)
# hidden layers
for icurrLayer in range(self.nLayers-2, -1, -1):
currLayer = self.layers[iCurrLayer]
dE_do = []
for no in range(currLayer.nout):
sDeltaN = nextDelta * nextLayer.w[:, n0]
dE_do. append(sDeltaN.sum())
••••••
산 한국방송통신대학교
```

### PDF 41쪽

[원본 PDF 41쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=41)

<details>
<summary>41쪽 원본 이미지</summary>

![딥러닝 2강 PDF 41쪽](materials/lecture-pages/lecture-02/page-041.jpg)

</details>

```text
딥러닝
02 다층퍼센트론과역전파
1. 붓꽃 식별을 위한 역전파 모델의 구현
2-1[6] BP_Model : BP 학습을 하는 피드포워드 모델 클래스
29
...
46
47
•••
60
61
•••
67
68
69
70
71
def fit(self, X, y, N, epochs, eta=0.01, momentur=0):
••••••
for n in range(epochs):
for m in range(N):
o,4)
=
••••••
aE(9.y) 8o,4)
aut)
# hidden layers
for iCurrLayer in range(Self.nLayers-2, -1, -1):
••••••
delta = dE_do * currLayer.do_du()
du_dw = currLayer. in_vec
for j in range(currLayer.nout):
dw[icurrLayer][j] = eta * delta[j] *du_dw
db[iCurrLayer][j] = eta * delta[j]
한국방송통신대학교
```

### PDF 42쪽

[원본 PDF 42쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=42)

<details>
<summary>42쪽 원본 이미지</summary>

![딥러닝 2강 PDF 42쪽](materials/lecture-pages/lecture-02/page-042.jpg)

</details>

```text
딥러닝
02 다층퍼센트론과역전파
1. 붓꽃 식별을 위한 역전파 모델의 구현
2-1[6] BP_Model : BP 학습을 하는 피드포워드 모델 클래스
29
...
46
47
•••
60
61
...
69
70
71
72
73
def fit(self, X, y, N, epochs, eta=0.01, momentur=0):
••••••
for n in range(epochs):
for m in range(N):
••••••
# hidden layers
for iCurrLayer in range(Self.nLayers-2, -1, -1):
••••••
for j in range(currLayer.nOut):
OW[icurrLayer ][j]= eta* delta[j] * du_ow
db[icurrLayer][j] = eta * deltalj]
nextDelta = delta
nextLayer = CurrLayer
한국방송통신대학교
```

### PDF 43쪽

[원본 PDF 43쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=43)

<details>
<summary>43쪽 원본 이미지</summary>

![딥러닝 2강 PDF 43쪽](materials/lecture-pages/lecture-02/page-043.jpg)

</details>

```text
딥러닝
02 다층퍼센트론과역전파
1. 붓꽃 식별을 위한 역전파 모델의 구현
2-1[6] BP_Model : BP 학습을 하는 피드포워드 모델 클래스
29
•••
46
47
•••
75
76
77
78
79
80
81
def fit(self, X, y, N, epochs, eta=0.01, momentur=0):
••••••
for n in range(epochs):
for m in range(N):
•.....
for i in range(self.nLayers):
self.layers[1].gd(an[1], db[1], momentum)
# 학습 과정 출력
if n< 10 or (n+1) % 100= 0:
y_hat = self.predict(X)
print(f.format(n+1, self.loss(y, y_hat)))
산 한국방송통신대학교
```

### PDF 44쪽

[원본 PDF 44쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=44)

<details>
<summary>44쪽 원본 이미지</summary>

![딥러닝 2강 PDF 44쪽](materials/lecture-pages/lecture-02/page-044.jpg)

</details>

```text
딥러닝
02. 다층퍼셉트론과역전파
1. 붓꽃 식별을 위한 역전파 모델의 구현
2-1[6] BP_Model : BP 학습을 하는 피드포워드 모델 클래스
7 nSamples = 150
2 nDim = 2
3 target = 'versicolor'
# 식별하고자 하는 붓꽃 종류 지정
4 Xtr, y_tr, labels = prepare_data(target)
2-1[9] BP_Model 객체 생성 및 학습
bp_iris = BP_Mode]([nDim, 4, 1], loss='mse'
2
activation_h='sigmoid', activation_O='sigoid')
bp_iris.fit(X_tr, y_tr, nsamples, epochs=1000, eta=0.1, momentum=0.9)
산 한국방송통신대학교
```

### PDF 45쪽

[원본 PDF 45쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=45)

<details>
<summary>45쪽 원본 이미지</summary>

![딥러닝 2강 PDF 45쪽](materials/lecture-pages/lecture-02/page-045.jpg)

</details>

```text
그러닝 (
12. 다층퍼셉트론과역전파
1. 붓꽃 식별을 위한 역전파 모델의 구현
2-1 [10] 특징 공간 결정 영역 시각화
1 visualize(bp_iris, X_tr, y_tr,
multi_class=False,
3
4
5
6
7
class_id=labels,
labels=[1, 0],
colors=['magenta', 'blue'],
xlabel='petal length'
,
ylabel='petal width')
단 한국방송통신대학교
```

### PDF 46쪽

[원본 PDF 46쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=46)

<details>
<summary>46쪽 원본 이미지</summary>

![딥러닝 2강 PDF 46쪽](materials/lecture-pages/lecture-02/page-046.jpg)

</details>

```text
딥러닝
02 다층퍼셉트론과역전파
2. 학습된 모델의 추론 결과
'versicolor'를 식별하도록 학습된 MLP의 결정경계
petal width
3.0
25-
20-
15
0
0.5
.
0.0
1
2
3
4
petal length
5
(1) versicolor
(0) the others
6
7
난 한국방송통신대학교
```

### PDF 47쪽

[원본 PDF 47쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=47)

<details>
<summary>47쪽 원본 이미지</summary>

![딥러닝 2강 PDF 47쪽](materials/lecture-pages/lecture-02/page-047.jpg)

</details>

```text
04
다중 클래스 분류를 위한
다층 퍼셉트론 학습
한국방송통신대학교
geep
learning
```

### PDF 48쪽

[원본 PDF 48쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=48)

<details>
<summary>48쪽 원본 이미지</summary>

![딥러닝 2강 PDF 48쪽](materials/lecture-pages/lecture-02/page-048.jpg)

</details>

```text
딥러닝
다층퍼셉트론과역전파
1. 다중 클래스 분류를 위한 활성함수 및 손실함
소프트맥스(softmax) 활성함수
• 다중 클래스 분류 문제에서 출력층의 활성함수로 적합한 함수
• 클래스 집합의 확률분포를 나타내는 값을 출력할 수 있게 함
아-2)
1 (1)
일-2)
04-1)
,(L)
②%
(L)
②
UN
Psoftmax (u)
(L)
•
Ok
-Ik
, (L)
:
ON
0,4t-1)
m
euk
k = 1,2,.,N
4 한국방송통신대학교
```

### PDF 49쪽

[원본 PDF 49쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=49)

<details>
<summary>49쪽 원본 이미지</summary>

![딥러닝 2강 PDF 49쪽](materials/lecture-pages/lecture-02/page-049.jpg)

</details>

```text
딥러닝
다층퍼셉트론과역전파
1. 다중 클래스 분류를 위한 활성함수 및 손실함
3교차 엔트로피(cross entropy) 손실함수
• 추정된 확률분포와 레이블의 확률분포 사이의 차이를 측정하는
데 적합한 손실함수
아-2)
일-2)
04-1)
24%
(L)
2)
WW)
②
Psoftmax(u)
(L); :
+ Vk
(L)!
ON
Vk
One-hot
encoded
label
YN
o,t-1)
m
E(89)=2-%ln). J= qsormar(0);
1=1
난 한국방송통신대학교
```

### PDF 50쪽

[원본 PDF 50쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=50)

<details>
<summary>50쪽 원본 이미지</summary>

![딥러닝 2강 PDF 50쪽](materials/lecture-pages/lecture-02/page-050.jpg)

</details>

```text
딥러닝
02
다층퍼셉트론과역전파
1. 다중 클래스 분류를 위한 활성함수 및 손실함
dBP 학습을 위한 출력층 노드의 6계산
• 소프트맥스 활성함수와 교차 엔트로피 손실함수를 사용하는 경우
o-1)
(L)
(L)
②"1
:
7, (~)
(L)
01
6
M1
:
Vk
04-1)
One-hot
encoded
label
wW)
JN
YN
OE(y,y)
OE(j,y)
aut)
(L
-* 04-1)
※=Ix-XX
단
한국방송통신대학교
```

### PDF 51쪽

[원본 PDF 51쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=51)

<details>
<summary>51쪽 원본 이미지</summary>

![딥러닝 2강 PDF 51쪽](materials/lecture-pages/lecture-02/page-051.jpg)

</details>

```text
딥러닝
02 다층퍼셉트론과역전파
2. 학습된 MLP를 이용한 추론
0 소프트맥스 출력 중 가장 큰 확률에 해당하는 클래스 선택
(L)
01
* 요
X1
22
②
(L)
UN
6
softmax(u)
class= argmaxgi
난 한국방송통신대학교
```

### PDF 52쪽

[원본 PDF 52쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=52)

<details>
<summary>52쪽 원본 이미지</summary>

![딥러닝 2강 PDF 52쪽](materials/lecture-pages/lecture-02/page-052.jpg)

</details>

```text
05
실습: 다중 클래스 분류
산 한국방송통신대학교
seep
learning
```

### PDF 53쪽

[원본 PDF 53쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=53)

<details>
<summary>53쪽 원본 이미지</summary>

![딥러닝 2강 PDF 53쪽](materials/lecture-pages/lecture-02/page-053.jpg)

</details>

```text
딥러닝
다층퍼셉트론과역전파
1. 붓꽃 식별을 위한 역전파 모델의 구현 - 3개의 클래스
2-2 [2] 데이터 준비 함수 정의하기
1 def prepare_data():
2
3
4
5
6
Iris = 1oad_iris()
# iris data set 읽기
X= iris.datal:, 2:]
# 4개의 특징 중 꽃잎의 길이와 폭 선택
y = Iris. target
# 각 표본의 레이블
1bl_str = iris.target_names
# 'setosa', 'versicolor', 'virginica'
return X, y, 1bl_str
산 한국방송통신대학교
```

### PDF 54쪽

[원본 PDF 54쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=54)

<details>
<summary>54쪽 원본 이미지</summary>

![딥러닝 2강 PDF 54쪽](materials/lecture-pages/lecture-02/page-054.jpg)

</details>

```text
딥러닝
02
다층퍼셉트론과역전파
1. 붓꽃 식별을 위한 역전파 모델의 구현 - 3개의 클래스
0 소프트맥스 활성함수 추가
euk
softmax()k=경실, ew
K= 1,2,••,N
2-2 [3] 활성함수 - 시그모이드와 소프트맥스
1 def sigmoid(x):
2
''' x : numpy array
...
3
return 1 / (1 + np.exp(-x))
4
5
6
7
8
def softmax(X) :
''' x : numpy array '''
0= np.exp(x)
return o / o.sum()
한국방송통신다
```

### PDF 55쪽

[원본 PDF 55쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=55)

<details>
<summary>55쪽 원본 이미지</summary>

![딥러닝 2강 PDF 55쪽](materials/lecture-pages/lecture-02/page-055.jpg)

</details>

```text
딥러닝
다층퍼셉트론과역전파
1. 붓꽃 식별을 위한 역전파 모델의 구현 - 3개의 클래스
2-2 [5] Dense 클래스 - 완전연결층
class Dense():
1
2
...
11
12
13
14
15
16
17
18
19
•••
49
50
def init_(self, nin, nout, activation='sigmoid', 1oss='mse'):
# 활성함수 설정
if activation = 'Softmax':
self.activation= Softmax
self.dE_du = self.dE_du_sof tmax
else:
# sigmoid
self.activation = sigmoid
if loss ='ce':
self.dE_du = self.dE_du_sigmoid_ce
else:
self.dE_du = self.dE_du_sigmoid_mse
self.do_du = self.do_du_sigmoid
••••••
def dE_duLsoftmax(self, y):
return self.out_vec - y
한국방송통신대학교
```

### PDF 56쪽

[원본 PDF 56쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=56)

<details>
<summary>56쪽 원본 이미지</summary>

![딥러닝 2강 PDF 56쪽](materials/lecture-pages/lecture-02/page-056.jpg)

</details>

```text
딥러닝
02
다층퍼셉트론과역전파
1. 붓꽃 식별을 위한 역전파 모델의 구현 - 3개의 클래스
2-2 [8] 훈련 데이터 준비하기
1 nsamples = 150
2 nDim = 2
3 nClasses = 3
4 X, y, labels = prepare_data()
2-2 [9] BP_Model 객체 생성 및 학습
1 bp_iris_multi = BP Model([nDim, 4, nclasses], loss='ce',
2
activation_h='sigmoid', activation_O='Softmax')
3 bp_iris_multi.fit(X, y, nSamples, epochs=1000,
4
eta=0.01, momentum=0.9)
산 한국방송통신대학교
```

### PDF 57쪽

[원본 PDF 57쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=57)

<details>
<summary>57쪽 원본 이미지</summary>

![딥러닝 2강 PDF 57쪽](materials/lecture-pages/lecture-02/page-057.jpg)

</details>

```text
딥러닝
02 다층퍼셉트론과역전파
1. 붓꽃 식별을 위한 역전파 모델의 구현 - 3개의 클래스
2-2[10] 특징 공간 결정 영역 시각화
1 visualize(bp_iris_multi, X, y,
2
multi_class=True,
3
class_id=labelS,
4
labels=[0, 1, 2],
5
colors=['magenta', 'blue', 'red'],
6
xlabel='petal length'
,
7
ylabel='petal width')
한 한국방송통신대학교
```

### PDF 58쪽

[원본 PDF 58쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=58)

<details>
<summary>58쪽 원본 이미지</summary>

![딥러닝 2강 PDF 58쪽](materials/lecture-pages/lecture-02/page-058.jpg)

</details>

```text
딥러닝
02
다층퍼셉트론과역전파
2. 학습 결과
0 역전파 알고리즘으로 학습된 세 붓꽃 클래스의 결정경계
3.0
25
2.01
ridi
3 15-
•.
0.5-
0.0
1
3
5
setosa
versicolor
virginica
6
7
petal length
난 한국방송통신대학교
```

### PDF 59쪽

[원본 PDF 59쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=59)

<details>
<summary>59쪽 원본 이미지</summary>

![딥러닝 2강 PDF 59쪽](materials/lecture-pages/lecture-02/page-059.jpg)

</details>

```text
휴정리하기
• 은닉층을 1개 이상 포함하는 다층 피드포워드 신경망은 다양한
형태의 결정경계를 표현할 수 있다.
• 역전파 알고리즘은 지도학습 방식으로 학습하며, 미분 가능한
활성함수를 사용한다.
• 경사 하강법을 위해 학습 대상 파라미터(가중치, 바이어스 등)에
대한 손실함수의 편미분을 구한다.
• 출력층에서 입력층 방향으로 역전파 알고리즘을 적용하면
은닉층 연결 가중치에 대한 손실함수 편미분을 체인 룰을
이용하여 구할 수 있다.
난 한국빙송통신대학교
```

### PDF 60쪽

[원본 PDF 60쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=60)

<details>
<summary>60쪽 원본 이미지</summary>

![딥러닝 2강 PDF 60쪽](materials/lecture-pages/lecture-02/page-060.jpg)

</details>

```text
휴정리하기
• 모멘텀의 비율로 이전 시점의 속도(w의 변화량)를 w의
업데이트에 반영하는 방식으로 경사 하강법을 개선할 수 있다.
• 다중 클래스 분류를 위한 신경망 모델에서 출력층에 적합한
활성함수는 소프트맥스이다.
• 소프트맥스는 입력 벡터를 클래스 별 확률 분포로 변환하여
출력한다.
• 추정된 확률분포와 레이블에 해당되는 확률분포의 차이를
측정하는 데는 교차 엔트로피가 적합하다.
난 한국방송통신대학교
```

### PDF 61쪽

[원본 PDF 61쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_02%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=61)

<details>
<summary>61쪽 원본 이미지</summary>

![딥러닝 2강 PDF 61쪽](materials/lecture-pages/lecture-02/page-061.jpg)

</details>

```text
03
강
다음시간안내
딥러닝 프레임워크
한국빙송통신대학교
geep
learning
```
