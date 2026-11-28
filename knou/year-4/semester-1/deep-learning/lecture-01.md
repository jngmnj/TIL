# 1강. 신경망 개요

- 과목: 딥러닝
- 원본: [강의 PDF](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf) · 44쪽
- 작성 방식: PDF 기반 핵심 정리 + 전체 페이지 변환

## 핵심 정리

단층 퍼셉트론의 결정경계는 선형이다. XOR처럼 하나의 직선으로 분리할 수 없는 문제에는 은닉층과 비선형 변환이 필요하다.

은닉층의 비선형 변환을 조합하면 더 복잡한 결정경계를 표현할 수 있다.

## 복습 질문

1. 단층 퍼셉트론의 표현 능력에 대한 설명으로 옳은 것은?
2. 다음 설명은 옳은가? 다층 신경망은 단층 퍼셉트론의 표현상 한계를 확장한다.

<details>
<summary>정답과 해설</summary>

1. **선형 분리 가능한 문제를 표현하지만 XOR은 해결하지 못한다.** 단층 퍼셉트론의 결정경계는 선형이다. XOR처럼 하나의 직선으로 분리할 수 없는 문제에는 은닉층과 비선형 변환이 필요하다.
2. **O** 은닉층의 비선형 변환을 조합하면 더 복잡한 결정경계를 표현할 수 있다.

</details>

## PDF 전체 강의 내용

아래는 원본의 모든 페이지를 순서대로 옮긴 자료입니다. 페이지별 이미지는 수식·도표·코드의 배치를 보존합니다. 변환 텍스트는 OCR 인식 결과로 오탈자, 수식·표의 순서 오류가 있을 수 있습니다. 정확한 표기와 시각 정보는 각 페이지 이미지 또는 PDF를 확인하세요.

원본 PDF와 페이지 이미지는 `materials/` 아래에 있어 Git 추적에서 제외됩니다.

### PDF 1쪽

[원본 PDF 1쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=1)

<details>
<summary>1쪽 원본 이미지</summary>

![딥러닝 1강 PDF 1쪽](materials/lecture-pages/lecture-01/page-001.jpg)

</details>

```text
01
강
딥러닝
신경망의 개요
컴퓨터과학과 이병래 교수
4 한국방송통신대학교
geep
learning
```

### PDF 2쪽

[원본 PDF 2쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=2)

<details>
<summary>2쪽 원본 이미지</summary>

![딥러닝 1강 PDF 2쪽](materials/lecture-pages/lecture-01/page-002.jpg)

</details>

```text
학습목차
1 인공신경망의 개념
신경망의 기본구조
단층피드포워드 신경망
산 한국방송통신대학교
deep
learning
```

### PDF 3쪽

[원본 PDF 3쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=3)

<details>
<summary>3쪽 원본 이미지</summary>

![딥러닝 1강 PDF 3쪽](materials/lecture-pages/lecture-01/page-003.jpg)

</details>

```text
01
인공 신경망의 개념
산 한국방송통신대학교
seep
learning
```

### PDF 4쪽

[원본 PDF 4쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=4)

<details>
<summary>4쪽 원본 이미지</summary>

![딥러닝 1강 PDF 4쪽](materials/lecture-pages/lecture-01/page-004.jpg)

</details>

```text
딥러닝
이 신경망의 개요
1. 인공 신경망
0 인공 신경망(artificial neural networks)이란?
• 인간과 동물의 두뇌를 구성하는 생물학적 신경 시스템의 원리를
바탕으로 설계된 계산 시스템
시냅스
(synapse) SY
수상돌기
(dendrite)
신경세포젯
(soma)
축삭돌기
(axon)
난 한국방송통신대학교
```

### PDF 5쪽

[원본 PDF 5쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=5)

<details>
<summary>5쪽 원본 이미지</summary>

![딥러닝 1강 PDF 5쪽](materials/lecture-pages/lecture-01/page-005.jpg)

</details>

```text
딥러닝
이 신경망의개요
1. 인공 신경망
0 초기의 신경망 연구
- Warren McCulloch과 Walter Pitts: '임계치 논리(threshold logic)'라는
알고리즘을 바탕으로 한 신경망 계산 모델 제안(1943년)
- Donald Hebb: 의 학습(Hebbian learning) 이론 제시(1949년)
• "Neurons that fire together, wire together."
• Frank Rosenblatt: 퍼센트론(Perceptron) 학습 모델 발표(1957년)
• 이진 분류기를 학습할 수 있는 학습 모델
• Mark I Perceptron(1958년): 퍼셉트론을 하드웨어로 구현
"걷고, 말하고, 보고, 쓰고, 스스로를 복제하고, 자신의 존재를
의식할 수 있을 것으로 기대되는 전자 컴퓨터의 배아(embryo)"
- The New York Times (1958)
난 한국방송통신대학교
```

### PDF 6쪽

[원본 PDF 6쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=6)

<details>
<summary>6쪽 원본 이미지</summary>

![딥러닝 1강 PDF 6쪽](materials/lecture-pages/lecture-01/page-006.jpg)

</details>

```text
딥러닝
이 신경망의 개요
1. 인공 신경망
0 퍼센트론의 한계
- Marvin Minsky 등은 단층 퍼센트론의 한계를 지적(1969년)
단층 퍼셉트론은 배타적 논리합(XOR)과 같은 간단한 문제도
해결하지 못함
「 Perceptrons: An Introduction to Computational Geomety』
•> 신경망의 연구가 침체기에 들어서게 됨
0 역전파(backpropagation) 알고리즘
• 1974년 Paul Werbos, 1986년 David Rumelhart 등에 의해
다층 퍼셉트론 구조의 학습 방법이 발표됨
신경망의 가능성에 대한 기대가 높아지며, 신경망 분야의
연구가 활발하게 이루어짐
한국방송통신대학교
```

### PDF 7쪽

[원본 PDF 7쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=7)

<details>
<summary>7쪽 원본 이미지</summary>

![딥러닝 1강 PDF 7쪽](materials/lecture-pages/lecture-01/page-007.jpg)

</details>

```text
딥러닝
신경망의개요
2. 딥러닝
0 신경망의 증과 표현력
0-~m45
...
782
783
한국방송통신대학교
```

### PDF 8쪽

[원본 PDF 8쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=8)

<details>
<summary>8쪽 원본 이미지</summary>

![딥러닝 1강 PDF 8쪽](materials/lecture-pages/lecture-01/page-008.jpg)

</details>

```text
딥러닝
신경망의 개요
2. 딥러닝
0 신경망의 층과 표현력
0-~m~ 5;
0•••
782
783
한국방송통신대학교
3) •••
:
94
:
® Q
```

### PDF 9쪽

[원본 PDF 9쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=9)

<details>
<summary>9쪽 원본 이미지</summary>

![딥러닝 1강 PDF 9쪽](materials/lecture-pages/lecture-01/page-009.jpg)

</details>

```text
딥러닝
신경망의개요
2. 딥러닝
0 신경망의 층과 표현력
PW~
782
783
한국방송통신대학교
53
:
94
+
63
```

### PDF 10쪽

[원본 PDF 10쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=10)

<details>
<summary>10쪽 원본 이미지</summary>

![딥러닝 1강 PDF 10쪽](materials/lecture-pages/lecture-01/page-010.jpg)

</details>

```text
딥러닝
신경망의 개요
2. 딥러닝
0 신경망의 증과 표현력
• 많은 수의 층으로 구성하면 더욱 높은 차원의 표현이 가능함
~> 심층 신경망(deep neural network)
0 딥러닝(deep learning)
• 심층 신경망을 기반으로 데이터를 학습하여 다양한 문제를
해결하기위한 이론과 기술을 연구하는 기계학습의 한 분야임
• 학습 성능을 제한하는 제반 문제의 개선이 필요함
• 부족한 학습 데이터, 불안정한 경사, 과적합, 방대한 계산량
난 한국빙송통신대학교
```

### PDF 11쪽

[원본 PDF 11쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=11)

<details>
<summary>11쪽 원본 이미지</summary>

![딥러닝 1강 PDF 11쪽](materials/lecture-pages/lecture-01/page-011.jpg)

</details>

```text
02
신경망의 기본 구조
산 한국방송통신대학교
seep
learning
```

### PDF 12쪽

[원본 PDF 12쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=12)

<details>
<summary>12쪽 원본 이미지</summary>

![딥러닝 1강 PDF 12쪽](materials/lecture-pages/lecture-01/page-012.jpg)

</details>

```text
딥러닝
이
신경망의 개요
1. 뉴런의 기본 구조
인공 뉴런
22:
W1
W2
Wa!
입력 x 가중치 w
1
출력
ㅬ=
wi xitb1
[=1
뉴런의 출력 -
바이어스
활성함수
J= 4(2)
산 한국방송통신대학교
```

### PDF 13쪽

[원본 PDF 13쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=13)

<details>
<summary>13쪽 원본 이미지</summary>

![딥러닝 1강 PDF 13쪽](materials/lecture-pages/lecture-01/page-013.jpg)

</details>

```text
딥러닝
신경망의 개요
1. 뉴런의 기본 구조
• 활성함수(activation function) p(u)
• 뉴런의 입력 가중합을 출력으로 변환하는 함수
• 일반적으로 비선형 특성을 갖는 함수를 사용함
• 2의 값이 0보다 작으면 출력을 억제하고 0보다 크면
출력을 내도록 설계함
0 바이어스(bias)
• 뉴런이 활성화되는 w x의 레벨을 조정함
난 한국방송통신대학교
```

### PDF 14쪽

[원본 PDF 14쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=14)

<details>
<summary>14쪽 원본 이미지</summary>

![딥러닝 1강 PDF 14쪽](materials/lecture-pages/lecture-01/page-014.jpg)

</details>

```text
딥러닝
이 . 신경망의개요
2. 활성함수의 종류
- 계단 함수
• 정의역을 유한한 개수의 구간으로 나누어서 각 구간에서 상수인 함수
• 단위 계단 함수(unit step function, Heaviside step function)
Unit step function
9se (4)= 0: 428
1.09
0.8-
0.6-
0.4-
0.2-
0.01
-6
-4
-2
0
U
2
4
6
산 한국방송통신대학교
```

### PDF 15쪽

[원본 PDF 15쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=15)

<details>
<summary>15쪽 원본 이미지</summary>

![딥러닝 1강 PDF 15쪽](materials/lecture-pages/lecture-01/page-015.jpg)

</details>

```text
딥러닝
이
신경망의 개요
2. 활성함수의 종류
0 시그모이드 함수
• 'S'자 형태의 곡선 함수
• 로지스틱(ogistic) 함수, 쌍곡탄젠트(tanh), 오차 함수(erf) 등
1
Progistie(u)= 1+ei
Logistic, tanh & erf
1.0
eu -e-u
Pranh (2) =
eu te-u
2
ㅥ
Perf(2) =
'e-rdt
0
0.5-
0.0-
-0.51
- Logistic
1- tanh
•••• erf
@ 모든리에 대해 미분 가능
A '경사 소멸' 문제의 원인이 됨
-1.0 1
-6
-4
.:
-2
0
U
2
4
6
4 한국방송통신대학교
```

### PDF 16쪽

[원본 PDF 16쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=16)

<details>
<summary>16쪽 원본 이미지</summary>

![딥러닝 1강 PDF 16쪽](materials/lecture-pages/lecture-01/page-016.jpg)

</details>

```text
딥러닝
신경망의 개요
2. 활성함수의 종류
a ReLU
• 심층망에서 경사 소멸 문제를 개선하기 위해 시그모이드의 대안으로
활용되는 활성함수
ReLU
10, 2<0
8RelLu(1)= 2, 220
또는 PReLu(2) = max(0,2)
1 문제점
•리=0에서 미분 불가
• 'Dying ReLU' 문제
6
5
4
3
2
1
0
-6
-4
-2
0
2
4
한국방송통신대학교
```

### PDF 17쪽

[원본 PDF 17쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=17)

<details>
<summary>17쪽 원본 이미지</summary>

![딥러닝 1강 PDF 17쪽](materials/lecture-pages/lecture-01/page-017.jpg)

</details>

```text
딥러닝
이
신경망의 개요
2. 활성함수의 종류
ReLU의 변형
- Leaky ReLU
PleakyReLu(u) = max(au,u)
® c: 1보다작은 양수(예: 0.1)
• PReLU(parametric ReLU)
PpReLu(2) = max(au, 2)
B c: 학습에 의해 결정됨
난 한국방송통신대학교
6
4
2
0
ReLU & Leaky ReLu
- Leaky ReLU
•••• ReLU
/
...............
-6 -4 -2
0
2
4
6
```

### PDF 18쪽

[원본 PDF 18쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=18)

<details>
<summary>18쪽 원본 이미지</summary>

![딥러닝 1강 PDF 18쪽](materials/lecture-pages/lecture-01/page-018.jpg)

</details>

```text
딥러닝
이
신경망의 개요
2. 활성함수의 종류
• ReLU의 변형
• GELU(Gaussian Error Linear Unit)
pcELu(2)= 2·@(2).
• O(u): 표준 정규분포의
누적분포함수
- Swish
Pswish(u) = u. Plogistic(Bu)
• B = 1인 경우 SiLU(Sigmoid Lu)
산 한국방송통신대학교
ReLU, GELU & Swish
6
- GELU
5
-- Swish
4-
_•••• ReLU
3
2
1
0
/
-6
-4
-2
0
2
4
6
```

### PDF 19쪽

[원본 PDF 19쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=19)

<details>
<summary>19쪽 원본 이미지</summary>

![딥러닝 1강 PDF 19쪽](materials/lecture-pages/lecture-01/page-019.jpg)

</details>

```text
03
단층 피드포워드 신경망
난 한국방송통신대학교
geep
learning
```

### PDF 20쪽

[원본 PDF 20쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=20)

<details>
<summary>20쪽 원본 이미지</summary>

![딥러닝 1강 PDF 20쪽](materials/lecture-pages/lecture-01/page-020.jpg)

</details>

```text
딥러닝이 신경망의개요
1. 피드포워드 신경망
입력증에서 출력증 방향으로 뉴런 층의 연결이 이루어지는 구조
000.
입력층 1층
2층
3층
4층 5층(출력층)
한극방송통신대학교
```

### PDF 21쪽

[원본 PDF 21쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=21)

<details>
<summary>21쪽 원본 이미지</summary>

![딥러닝 1강 PDF 21쪽](materials/lecture-pages/lecture-01/page-021.jpg)

</details>

```text
딥러닝
이 . 신경망의개요
2. 단층 퍼셉트론(Single-layer perceptron)
• 한 개의 층으로 구성된 가장 기본적인 피드포워드 신경망 구조
X1
22
W1
W2
u= wx+6
>y
Wa
4step(2)
b(바이어스)
Xd
입력
1
가중치
J = 8step(2),
출력
ㅥ=
Wi xi+ b
[=1
다 한국방송통신대학교
```

### PDF 22쪽

[원본 PDF 22쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=22)

<details>
<summary>22쪽 원본 이미지</summary>

![딥러닝 1강 PDF 22쪽](materials/lecture-pages/lecture-01/page-022.jpg)

</details>

```text
딥러닝
이 신경망의개요
2. 단층 퍼셉트론(Single-layer perceptron)
0 퍼셉트론의 학습
• 지도학습 방식으로 학습: 학습표본 (x,y)의 집합
•x=[& 전 … xd":입력
• y: 레이블
• 학습 대상 파라미터
•W=[u W wa]": 입력이 뉴런에 전달되는 연결의 가중치
• b: 바이어스
4 한국방송동신대학교
```

### PDF 23쪽

[원본 PDF 23쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=23)

<details>
<summary>23쪽 원본 이미지</summary>

![딥러닝 1강 PDF 23쪽](materials/lecture-pages/lecture-01/page-023.jpg)

</details>

```text
딥러닝
신경망의 개요
2. 단층 퍼셉트론(Single-layer perceptron)
0 퍼셉트론의 학습
- Step 1, 파라미터(w와 6) 초기화 - 작은 크기의 랜덤 값으로 초기화함
• Step 2. 모든 학습 표본을 대상으로 파라미터 업데이트를 반복
1 t번 반복 업데이트된 w(t)와 b(t)를 이용하여 K번째 학습표본
X(W)에 대한 출력p(K를 예측함
pc) = qstep
(2:0049+00)
2 오차&=g(k) - 2(W)와 입력의 곱에 비례하여 w와 b를 업데이트함
w(t+ 1) =w(t) - 70x0)
i= 1,2, , d
b(t+ 1) = b(t) - 70
7: 학습률
한국방송통신대학교
```

### PDF 24쪽

[원본 PDF 24쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=24)

<details>
<summary>24쪽 원본 이미지</summary>

![딥러닝 1강 PDF 24쪽](materials/lecture-pages/lecture-01/page-024.jpg)

</details>

```text
딥러닝
이
신경망의 개요
2. 단층 퍼셉트론(Single-layer perceptron)
• 학습 결과 선형 결정경계를 형성함
2> 예: 2차원 입력에 대한 결정경계
211W1
221
2
22.
W2
W121+W222+6=0
2≥ 0
+ 7= 1
2<0
17= 0
.;(W,W2)
X1
1
J = 8step (2),
2= W221+ W222+6
D= 1인 영역과 J= 0인 영역 사이의 경계: 2= 0
산 한국방송동신대학교
```

### PDF 25쪽

[원본 PDF 25쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=25)

<details>
<summary>25쪽 원본 이미지</summary>

![딥러닝 1강 PDF 25쪽](materials/lecture-pages/lecture-01/page-025.jpg)

</details>

```text
딥러닝
신경망의 개요
3. 실습 - 퍼셉트론을 이용한 붓꽃 식별
0 피셔의 붓꽃 데이터 집합(Fisher's Iris flower data set)
• Edgar Anderson이 수집한 붓꽃 데이터 집합
• 'setosa', 'virginica', 'versicolor'라는 세 종류 붓꽃의 특징 데이터
• 특징: 꽃받침(sepal)과 꽃잎(petal)의 길이와 폭
• 종류별로 50개의 데이터로 구성됨
setosa
virginica
versicolor
(사진 출처: 위키백과)
한국방송통신대학교
```

### PDF 26쪽

[원본 PDF 26쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=26)

<details>
<summary>26쪽 원본 이미지</summary>

![딥러닝 1강 PDF 26쪽](materials/lecture-pages/lecture-01/page-026.jpg)

</details>

```text
딥러닝
이
신경망의개요
3. 실습 - 퍼셉트론을 이용한 붓꽃 식별
• 실습 프로그램의 구성 - 함수 목록
• prepare_data(target)
• 붓꽃 데이터 집합을 읽어 학습에 사용할 데이터 반환
• 매개변수 - target: 식별할 붓꽃의 유형 지정
• 반환 - 특징 데이터 집합(꽃잎의 길이와 폭, numpy 배열)
- 레이블 집합 (target에 지정된 종류의 붓꽃이면 1,
그외의 종류이면0,numpy 배열
-레이블을 설명하는 문자열
예 Xtr, y_tr, labels = prepare_data('setosa')
Xtr = [[1.4, 0.2], [1.4, 0.2], [1.3, 0.2], ••]
y_tr = [1, 1, 1, ••]
labels = ['(1) setosa', '(0) the others']
산 한국방송통신대학교
```

### PDF 27쪽

[원본 PDF 27쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=27)

<details>
<summary>27쪽 원본 이미지</summary>

![딥러닝 1강 PDF 27쪽](materials/lecture-pages/lecture-01/page-027.jpg)

</details>

```text
딥러닝
이
신경망의개요
3. 실습 - 퍼셉트론을 이용한 붓꽃 식별
• 실습 프로그램의 구성 - 함수 목록
• prepare_data(target)
• 붓꽃 데이터 집합을 읽어 학습에 사용할 데이터 반환
• 매개변수 - target: 식별할 붓꽃의 유형 지정
• 반환 - 특징 데이터 집합(꽃잎의 길이와 폭, numpy 배열)
- 레이블 집합 (target에 지정된 종류의 붓꽃이면 1,
그 외의 종류이면 0, numpy 배열)
- 레이블을 설명하는 문자열
• step(x)
• 단위 계단함수 : x 2 00면 1,x< 00면 9을 반환
산 한국방송통신대학교
```

### PDF 28쪽

[원본 PDF 28쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=28)

<details>
<summary>28쪽 원본 이미지</summary>

![딥러닝 1강 PDF 28쪽](materials/lecture-pages/lecture-01/page-028.jpg)

</details>

```text
딥러닝
이 신경망의개요
3. 실습 - 퍼셉트론을 이용한 붓꽃 식별
• 실습 프로그램의 구성 - 함수 목록
• visualize(net, X, y, multi_class, labels, class_id, colors,
xlabel, ylabel, legend_loc='lower right')
• 결과의 그래프를 출력하는 시각화 함수
3.0
•net:학습된 퍼셉트론
(1) setosa
.
(O) the others
• X,y: 특징 및 레이블의 배열
25
• multi_class: 2진 분류 -* False
2.0
3개 이상의 클래스 - True
width
• 1abels: 클래스 레이블 리스트
• class_id: 범례에 출력할 레이블별 문자열
0.5
•colors: 클래스를 구분할 색상 리스트
0.0
1
• xlabel, ylabel: x,y죽에 표시할 레이블
2
3
• legend_loc: 범례를 표시할 위치
한국방송통신대학교
4
petal length
5
```

### PDF 29쪽

[원본 PDF 29쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=29)

<details>
<summary>29쪽 원본 이미지</summary>

![딥러닝 1강 PDF 29쪽](materials/lecture-pages/lecture-01/page-029.jpg)

</details>

```text
딥러닝
이 신경망의개요
3. 실습 - 퍼셉트론을 이용한 붓꽃 식별
• 실습 프로그램의 구성 - 클래스 선언
• class Perceptron
• 퍼셉트론 객체를 만들기 위한 클래스
인스턴스 변수 목록
• self.dim : 입력층 입력의 개수
• self .activation : 활성함수
• self.w : 가중치
• self.b : 바이어스
산 한국방송통신대학교
```

### PDF 30쪽

[원본 PDF 30쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=30)

<details>
<summary>30쪽 원본 이미지</summary>

![딥러닝 1강 PDF 30쪽](materials/lecture-pages/lecture-01/page-030.jpg)

</details>

```text
딥러닝
이 신경망의개요
3. 실습 - 퍼셉트론을 이용한 붓꽃 식별
• 실습 프로그램의 구성 - 클래스 선언
• class Perceptron
• 퍼셉트론 객체를 만들기 위한 클래스
메소드 목록
Iinit_
L(Self, dim, activation): 퍼셉트론 객체 초기화
• printW(self) : 가중치 및 바이어스 값 출력
- predict(self, X) : 입력 표본 배열 x에 대한 퍼센트론의 출력
fit(Self, X, y, N, epochs, eta=0.01) : 주어진 학습표본
집합을 이용하여 퍼셉트론 객체를 훈련함
단 한국방송동신대학교
```

### PDF 31쪽

[원본 PDF 31쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=31)

<details>
<summary>31쪽 원본 이미지</summary>

![딥러닝 1강 PDF 31쪽](materials/lecture-pages/lecture-01/page-031.jpg)

</details>

```text
딥러닝
신경망의개요
3. 실습 - 퍼셉트론을 이용한 붓꽃 식별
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
코드 1-1[4] 퍼셉트론 클래스 선언
class Perceptron():
def init-(self, aim, activation):
mnd= np. random. default_rng()
self.dim = dim
self.activation = activation
# 가중치(w)와 바이어스(b)를 He normal 방식으로 초기화
self.w =rnd.normal(scale = np.sqrt(2.0 / dim), size=dim)
self.b = rnd.normal (scale = np.sqrt(2.0 / dim))
def printW(self):
for i in range(self.dim):
•••••.
한국방송통신대학교
```

### PDF 32쪽

[원본 PDF 32쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=32)

<details>
<summary>32쪽 원본 이미지</summary>

![딥러닝 1강 PDF 32쪽](materials/lecture-pages/lecture-01/page-032.jpg)

</details>

```text
딥러닝
이
신경망의 개요
3. 실습 - 퍼셉트론을 이용한 붓꽃 식별
10
17
12
13
14
15
16
17
18
19
20
21
코드 1-1[4] 퍼셉트론 클래스 선언
def printW(self):
for i in range(self.dim):
print(' W{} ={:6.3f]. format(i+1, self.w[1]), end='')
print(’ b={:6.3f}'.format(self.b))
def predict(self, X):
# numpy 배열 x에 저장된 표본의 출력 계산
return np.array([self.activation(np.dot(self.w, x[1]) + self.b)
for i in range(1en(x))])
def fit(self, X, Y, N, epochs, eta=0.01):
# 학습표본의 인덱스를 무작위 순서로 섞음
••••••
한국방송통신대학교
```

### PDF 33쪽

[원본 PDF 33쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=33)

<details>
<summary>33쪽 원본 이미지</summary>

![딥러닝 1강 PDF 33쪽](materials/lecture-pages/lecture-01/page-033.jpg)

</details>

```text
딥러닝
이 신경망의개요
3. 실습 - 퍼셉트론을 이용한 붓꽃 식별
코드 1-1[4] 퍼셉트론 클래스 선언
19
20
27
22
23
24
25
26
27
28
29
30
def fit(self, X, y, N, epochs, eta=0.01):
# 학습표본의 인덱스를 무작위 순서로 섞음
idx = list(range(N))
np. random. shuffle(idx)
*= np.array([X[idx[i]] for i in range(N)])
y = np.array([y[idx[i]] for i in range(N)])
f = 'Epochs = {:4d}
Loss = {:8.5f}'
print('w의 초깃값•
, end='')
self.printW()
for j in range(epochs):
••••••
한국방송통신대학교
```

### PDF 34쪽

[원본 PDF 34쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=34)

<details>
<summary>34쪽 원본 이미지</summary>

![딥러닝 1강 PDF 34쪽](materials/lecture-pages/lecture-01/page-034.jpg)

</details>

```text
딥러닝
이 신경망의개요
3. 실습 - 퍼셉트론을 이용한 붓꽃 식별
10
•••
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
코드 1-1[4] 퍼셉트론 클래스 선언
def fit(self, X, y, N, epochs, eta=0.01):
••••••
for j in range(epochs):
for i in range(N):
# X[i]에 대한 출력 오차 계산
delta = self.predict([X[1]])[0] - y[1]
Self.w -= eta * delta * X[i]
self.b -= eta * delta
# 학습 과정 출력
if j < 10 or (j+1) % 100 == 0:
loss = self.predict(X) - y
••••••
난 한국방송통신대학교
```

### PDF 35쪽

[원본 PDF 35쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=35)

<details>
<summary>35쪽 원본 이미지</summary>

![딥러닝 1강 PDF 35쪽](materials/lecture-pages/lecture-01/page-035.jpg)

</details>

```text
딥러닝
이 신경망의개요
3. 실습 - 퍼셉트론을 이용한 붓꽃 식별
10
•••
29
30
31
•••
35
36
37
38
39
40
코드 1-1[4] 퍼셉트론 클래스 선언
def fit(self, X, y, N, epochs, eta=0.01):
......
for j in range(epochs):
for i in range(N):
# X[i]에 대한 출력 오차 계산
•••...
# 학습 과정 출력
if j < 10 or (j+1) % 100 == 0:
loss = self.predict(X) - y
loss = (loss * loss).sum() / N
print(f.format(j+1, 1oss), end='')
self.printW()
4> 한국방송통신대학교
```

### PDF 36쪽

[원본 PDF 36쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=36)

<details>
<summary>36쪽 원본 이미지</summary>

![딥러닝 1강 PDF 36쪽](materials/lecture-pages/lecture-01/page-036.jpg)

</details>

```text
딥러닝
이
신경망의 개요
3. 실습 - 퍼셉트론을 이용한 붓꽃 식별
코드 1-1[6] 훈련 데이터 준비하기
7
nSamples = 150
2 nDim = 2
3 target = 'setosa'
# 식별하고자 하는 붓꽃 종류 지정
4 X_tr, y_tr, labels = prepare_data(target)
코드 1-1[7] 퍼셉트론 객체 생성 및 학습
7 p = Perceptron(nDim, activation=step)
2 p.fit(X_tr, y_tr, nsamples, epochs=1000, eta=0.01)
4 한국방송통신대학교
```

### PDF 37쪽

[원본 PDF 37쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=37)

<details>
<summary>37쪽 원본 이미지</summary>

![딥러닝 1강 PDF 37쪽](materials/lecture-pages/lecture-01/page-037.jpg)

</details>

```text
딥러닝
이 신경망의개요
3. 실습 - 퍼셉트론을 이용한 붓꽃 식별
코드 1-1 [8] 특징 공간 결정 영역 시각화
1 visualize(p, X_tr, y_tr,
2
3
4
5
6
7
8
multi_class=False,
class_id=labels,
labels=[1, 0],
colors=['magenta', 'blue'],
xlabel='petal length'
,
ylabel='petal width'
legend_loc='upper left')
한국방송통신대학교
```

### PDF 38쪽

[원본 PDF 38쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=38)

<details>
<summary>38쪽 원본 이미지</summary>

![딥러닝 1강 PDF 38쪽](materials/lecture-pages/lecture-01/page-038.jpg)

</details>

```text
딥러닝
이 신경망의개요
3. 실습 - 퍼셉트론을 이용한 붓꽃 식별
'setosa'를 식별하도록 학습된 퍼셉트론의 결정경계
3.0
(1) setosa
• (0) the others
2.5
.
2.0
petal
....
.....
1.01
0.5
0.1
2
petal 1ength
6
-0.320x1 - 0.963x2 + 1.125 = 0
다 한국방송통신대학교
```

### PDF 39쪽

[원본 PDF 39쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=39)

<details>
<summary>39쪽 원본 이미지</summary>

![딥러닝 1강 PDF 39쪽](materials/lecture-pages/lecture-01/page-039.jpg)

</details>

```text
딥러닝
이 신경망의개요
3. 실습 - 퍼셉트론을 이용한 붓꽃 식별
a virginica'를 식별하도록 학습된 퍼셉트론의 결정경계
3.0
(1) virginica
• (0) the others
2.5
2.0
th
1물 15
petal
...
•..
1.0-
0.5
...
0.0 4
2
petal 1ength
5
6
0.183x1 + 0.92622- 2.323= 0
난 한국빙송통신대학교
```

### PDF 40쪽

[원본 PDF 40쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=40)

<details>
<summary>40쪽 원본 이미지</summary>

![딥러닝 1강 PDF 40쪽](materials/lecture-pages/lecture-01/page-040.jpg)

</details>

```text
딥러닝
이 신경망의개요
3. 실습 - 퍼셉트론을 이용한 붓꽃 식별
'versicolor'를 식별하도록 학습된 퍼셉트론의 결정경계
3.0
(l) versicolor
• (0) the others
2.5
2.0
115.
petal
1.0
0.5
0.0
~
3
Detal iength
6
0.190x1 - 0.399x2 - 0.183 = 0
산 한국방송통신대학교
```

### PDF 41쪽

[원본 PDF 41쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=41)

<details>
<summary>41쪽 원본 이미지</summary>

![딥러닝 1강 PDF 41쪽](materials/lecture-pages/lecture-01/page-041.jpg)

</details>

```text
딥러닝
이
신경망의 개요
4. 퍼셉트론의 일반화 오류 문제
0 단위 계단 함수는 0 또는 1의 출력만 냄
• 학습 표본에 대한 분류가 맞다면 (퍼셉트론의 출력 J가 레이블 y와
같다면) 오차 6= 9- y가 0이므로 파라미터가 변하지 않음
30
(1) setosa
Unme Ouets
(a) setosa
(O) the others
20
petal width
15
10
0.5
20
petal width
15
10
05
petal length
•-
petal length
5
(1) setosa
(O) the others
2.5
20
betal wi
15
10
25
(O) the others
petal width
15
10
0.5
00
petal length
petal length
한국방송통신대학교
```

### PDF 42쪽

[원본 PDF 42쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=42)

<details>
<summary>42쪽 원본 이미지</summary>

![딥러닝 1강 PDF 42쪽](materials/lecture-pages/lecture-01/page-042.jpg)

</details>

```text
휴정리하기
• 인공 신경망은 인간과 동물의 두뇌를 구성하는 생물학적
신경 시스템의 원리를 바탕으로 설계된 계산 시스템이다.
• 신경망을 많은 수의 층으로 구성하면 더욱 높은 차원의
표현을 할 수 있다.
• 딥러닝은 심층 신경망을 기반으로 데이터를 학습하여
다양한 문제를 해결하기위한 이론과 기술을 연구하는
기계학습의 한 분야이다.
• 기본적인 뉴런의 구조는 다수의 입력이 각각 가중치를
적용하여 전달되면 이를 합산한 후 활성함수를 거쳐
출력을 만들어 내는 형태이다.
산 한국방송통신대학교
```

### PDF 43쪽

[원본 PDF 43쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=43)

<details>
<summary>43쪽 원본 이미지</summary>

![딥러닝 1강 PDF 43쪽](materials/lecture-pages/lecture-01/page-043.jpg)

</details>

```text
휴정리하기
• 일반적인 활성함수는 비선형 특성을 갖는 함수이며, 입력이
0보다 작으면 출력을 억제하고, 입력이 0보다 크면 활성화되어
출력을 내는 역할을 한다
• 피드포워드 신경망은 입력층에서 출력층 방향으로 뉴런 층의
연결이 이루어지는 구조이다.
• 단층 퍼셉트론은 특징 공간을 선형 결정경계로 분할할 수 있다.
• 단층 퍼센트론은 선형 분리가 불가능한 문제를 학습할 수 없다.
난 한국빙송통신데학교
```

### PDF 44쪽

[원본 PDF 44쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_01%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=44)

<details>
<summary>44쪽 원본 이미지</summary>

![딥러닝 1강 PDF 44쪽](materials/lecture-pages/lecture-01/page-044.jpg)

</details>

```text
02
강
다음시간안내
다층 퍼셉트론과
역전파
한국방송통신대학교
deeP
learning
```
