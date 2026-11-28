# 5강. 학습 기술 2

- 과목: 딥러닝
- 원본: [강의 PDF](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf) · 52쪽
- 작성 방식: PDF 기반 핵심 정리 + 전체 페이지 변환

## 핵심 정리

모멘텀은 이전 이동의 누적 효과를 반영한다. 일관된 방향으로는 이동을 이어가고 방향이 교대로 바뀌는 진동을 완화할 수 있다.

현재 기울기만 사용하는 기본 경사하강법과 달리 과거 이동 정보를 활용한다.

## 복습 질문

1. 모멘텀 방식의 핵심은?
2. 다음 설명은 옳은가? 모멘텀은 이전 갱신과 현재 기울기를 함께 고려한다.

<details>
<summary>정답과 해설</summary>

1. **이전 갱신의 방향을 현재 갱신에 반영한다.** 모멘텀은 이전 이동의 누적 효과를 반영한다. 일관된 방향으로는 이동을 이어가고 방향이 교대로 바뀌는 진동을 완화할 수 있다.
2. **O** 현재 기울기만 사용하는 기본 경사하강법과 달리 과거 이동 정보를 활용한다.

</details>

## PDF 전체 강의 내용

아래는 원본의 모든 페이지를 순서대로 옮긴 자료입니다. 페이지별 이미지는 수식·도표·코드의 배치를 보존합니다. 변환 텍스트는 OCR 인식 결과로 오탈자, 수식·표의 순서 오류가 있을 수 있습니다. 정확한 표기와 시각 정보는 각 페이지 이미지 또는 PDF를 확인하세요.

원본 PDF와 페이지 이미지는 `materials/` 아래에 있어 Git 추적에서 제외됩니다.

### PDF 1쪽

[원본 PDF 1쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=1)

<details>
<summary>1쪽 원본 이미지</summary>

![딥러닝 5강 PDF 1쪽](materials/lecture-pages/lecture-05/page-001.jpg)

</details>

```text
05
강
딥러닝
딥러닝의 학습 기술(2)
컴퓨터과학과 이병래 교수
난 한국방송통신대학교
geep
learning
```

### PDF 2쪽

[원본 PDF 2쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=2)

<details>
<summary>2쪽 원본 이미지</summary>

![딥러닝 5강 PDF 2쪽](materials/lecture-pages/lecture-05/page-002.jpg)

</details>

```text
학습목차
최적화기의개선
과적합과 규제
배치정규화
[실습]MNIST 필기 숫자인식-조기종료
난 한국방송통신대학교
deep
learning
```

### PDF 3쪽

[원본 PDF 3쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=3)

<details>
<summary>3쪽 원본 이미지</summary>

![딥러닝 5강 PDF 3쪽](materials/lecture-pages/lecture-05/page-003.jpg)

</details>

```text
01
최적화기의 개선
산 한국빙송동신대학교
geep
learning
```

### PDF 4쪽

[원본 PDF 4쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=4)

<details>
<summary>4쪽 원본 이미지</summary>

![딥러닝 5강 PDF 4쪽](materials/lecture-pages/lecture-05/page-004.jpg)

</details>

```text
딥러닝
05
딥러닝의학습 기술(2)
1. 모멘텀 및 네스테로프 가족 경사(NAG)
0 모멘텀(momentum)
• 이전 단계에서의 파라미터 변화량('속도)을 일정 비율만큼
현재 단계의 업데이트에 반영함
7> 학습 과정에서 '관성' 처럼 작용함
W(t+1) =W(t) +v(t)
v(t) = mv(t-1)-Aw(t), Aw(t) =nDJ(w(t))
예
from tensorflow.keras import optimizers
optimizer = optimizers.SGD(0.1, momentum=0.9)
산 한국방송통신대학교
```

### PDF 5쪽

[원본 PDF 5쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=5)

<details>
<summary>5쪽 원본 이미지</summary>

![딥러닝 5강 PDF 5쪽](materials/lecture-pages/lecture-05/page-005.jpg)

</details>

```text
딥러닝
05
딥러닝의학습 기술(2)
1. 모멘텀 및 네스테로프 가족 경사(NAG)
0 모멘텀(momentum)
예
목적함수: J(x)= 23+2x3 -21225
x의 초깃값: X(0)=[-5 4]”
150
225
, 100
, 75
50
학습률: 77= 0.01
반복 횟수: 100회
150125
• 100
, 75
0
, 50
15
100
125
50
100
123
-2
0
x1
momentum = 0
X= [-0.663 - 0.107]
-2
Bo.
momentum = 0.9
※= [-0.020 - 0.0230]
한국방송통신대학교
```

### PDF 6쪽

[원본 PDF 6쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=6)

<details>
<summary>6쪽 원본 이미지</summary>

![딥러닝 5강 PDF 6쪽](materials/lecture-pages/lecture-05/page-006.jpg)

</details>

```text
딥러닝
05 딥러닝의학습 기술(2)
1. 모멘텀 및 네스테로프 가족 경사(NAG)
0 네스테로프 가족 경사(Nesterov Accelerated Gradient, NAG)
V(t) = mv(t- 1) -mDJ(w(t) +mv(t- 1))
W(t+1)= W(t)+V(t)
p W(t+ 1)
1-nDJ(w(t))
-nDJ(w(t) +mv(t- 1))
mv(t- 1)
w(t)
W(t+ 1)
예 fron tensorflow.keras import optimizers
optimizer = optimizers.SGD(9.1, momentum=0.9, nesterov=True)
한국방송통신대학교
```

### PDF 7쪽

[원본 PDF 7쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=7)

<details>
<summary>7쪽 원본 이미지</summary>

![딥러닝 5강 PDF 7쪽](materials/lecture-pages/lecture-05/page-007.jpg)

</details>

```text
딥러닝
05
딥러닝의학습 기술(2)
1. 모멘텀 및 네스테로프 가족 경사(NAG)
• 네스테로프 가족 경사(Nesterov Accelerated Gradient, NAG)
예
목적함수: J(x) =x로 + 2x} -x32
x의 초깃값: x(0) = [-5 4]
150125
. 100
15
. 50
학습률: 7= 0.01
반복 횟수: 100회
150125
. 100
. 15
. 50
)
-2
50
100
15
125
0
-2
-4
50
-4
-2
•~
X1
momentum = 0.9
nesterov = False
X= [-0.020 - 0.0230]
127
-2
21
momentum = 0.9
nesterov = True
X= [-0.00850 - 0.00174]
한국방송통신대학교
```

### PDF 8쪽

[원본 PDF 8쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=8)

<details>
<summary>8쪽 원본 이미지</summary>

![딥러닝 5강 PDF 8쪽](materials/lecture-pages/lecture-05/page-008.jpg)

</details>

```text
딥러닝
05
딥러닝의학습 기술(2)
2. Adagrad와 RMSProp
a AdaGrad(Adaptive Gradient)
• 학습률을 적응적으로 적용하기 위한 최적화 방법
• 변화가 큰 파라미터의 학습률은 작게, 변화가 작은 파라미터의 학습률은
크게 함으로써 파라미터가 보다 균형 있게 최적화될 수 있게 함
s(t) =s:(t-1)+{DJ(W(0)}?
W(t+1)=W(6)-si(6) te"
『J(w(t))
@ P(W(): 이() 를 나타냄
awi
si(t): PJ(w(t)의 제곱을 누적한 값
S:(t)가 점점 커져 학습률이 매우 작아지는 문제가 있음
한국방송통신대학교
```

### PDF 9쪽

[원본 PDF 9쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=9)

<details>
<summary>9쪽 원본 이미지</summary>

![딥러닝 5강 PDF 9쪽](materials/lecture-pages/lecture-05/page-009.jpg)

</details>

```text
딥러닝
05
딥러닝의학습 기술(2)
2. Adagrad와 RMSProp
AdaGrad(Adaptive Gradient)
예 목적함수: 1(x)=x로 +2x3-X32
x의 초깃값: x(0) = [-5 4]
150- 1257
1 100
. 15
x2
90
• 100
15
12:
기본적인 경사 하강법
한국방송통신대학교
학습률: 7= 0.1
반복 횟수: 100회
75
50
75
100
, 125
AdaGrad
```

### PDF 10쪽

[원본 PDF 10쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=10)

<details>
<summary>10쪽 원본 이미지</summary>

![딥러닝 5강 PDF 10쪽](materials/lecture-pages/lecture-05/page-010.jpg)

</details>

```text
딥러닝
05
딥러닝의학습 기술(2)
2. Adagrad와 RMSProp
a RMSProp(Root Mean Square Propagation)
- AdaGrad에서 학습률이 지나치게 작아지는 문제를 방지함
• PJ(W(t))의 제곱을 지수적으로 감쇠시켜 누적함
지수 가중 이동평균
s;(t) = ps:(t- 1)+ (1-p)(rJ(W(0)}?
77
W:(t+ 1) = W;(t) -
『J(w(t))
Vsi(t) + e
K p: 감쇠율
예 from tensorflow.keras import optimizers
optimizer = optimizers.RMSprop(0.01, rho=0.9)
산 한국방송통신대학교
```

### PDF 11쪽

[원본 PDF 11쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=11)

<details>
<summary>11쪽 원본 이미지</summary>

![딥러닝 5강 PDF 11쪽](materials/lecture-pages/lecture-05/page-011.jpg)

</details>

```text
딥러닝
05
딥러닝의학습 기술(2)
2. Adagrad와 RMSProp
a RMSProp(Root Mean Square Propagation)
예
목적함수: J(x) = x} + 2x} - 3정
x의 초깃값: x(0)=[-5 4]
학습률: 77= 0.1
반복 횟수: 100회
150125000
. 75
150 23.000
4ㅓ
21
- 251
-2 1
15
. 100
• 125
100
125
100
225
기본적인 경사 하강법
AdaGrad
RMSProp
한국방송통신대학교
```

### PDF 12쪽

[원본 PDF 12쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=12)

<details>
<summary>12쪽 원본 이미지</summary>

![딥러닝 5강 PDF 12쪽](materials/lecture-pages/lecture-05/page-012.jpg)

</details>

```text
딥러닝
05
딥러닝의학습 기술(2)
3. Adam
0 Adam(Adaptive Moment Estimation) 최적화
• 모멘텀과 RMSProp을 결합한 최적화 알고리즘
• 1차 모멘트의 추정치 m(t): 경사 VJ(w(t))의 이동평균
• 2차 모멘트의 추정치 v(t): 경사 제곱의 이동평균
m(t)= Bim(t-1)+(1-8.)PJw(t))
D,(t) = BzD,(t-1)+ (1-B2){rJ(w(t)2
7
Wi(t+ 1) = Wi(t) - -
me(t)
V5(t) +e
Tie(t) = m(t)/(1 - Bt)
Bi(t) = Di(t)/ (1 - 65)
산 한국방송통신대학교
```

### PDF 13쪽

[원본 PDF 13쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=13)

<details>
<summary>13쪽 원본 이미지</summary>

![딥러닝 5강 PDF 13쪽](materials/lecture-pages/lecture-05/page-013.jpg)

</details>

```text
딥러닝
05
딥러닝의학습 기술(2)
3. Adam
0 텐서플로(Keras)의 Adam 최적화기 사용 예문
• 학습률 = 0.01
- 81= 0.9
- 82 = 0.99
1 from tensorflow.keras import optimizers
optimizer = optimizers.Adam(0.01, beta_1=0.9, beta_2=0.99)
+ 한국빙송통신대학교
```

### PDF 14쪽

[원본 PDF 14쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=14)

<details>
<summary>14쪽 원본 이미지</summary>

![딥러닝 5강 PDF 14쪽](materials/lecture-pages/lecture-05/page-014.jpg)

</details>

```text
02
과적합과 규제
산 한국빙송동신대학교
geep
learning
```

### PDF 15쪽

[원본 PDF 15쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=15)

<details>
<summary>15쪽 원본 이미지</summary>

![딥러닝 5강 PDF 15쪽](materials/lecture-pages/lecture-05/page-015.jpg)

</details>

```text
딥러닝
05 딥러닝의학습기술(2)
1. 과적합과 일반화 오류
0 과적합(overfitting)
• 훈련에 사용한 데이터 집합에 지나치게 맞추어져 새로운
데이터에 대한 성능이 낮아지는 현상
---
적정 경계
과적합
과소적합
산 한국방송통신대학교
```

### PDF 16쪽

[원본 PDF 16쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=16)

<details>
<summary>16쪽 원본 이미지</summary>

![딥러닝 5강 PDF 16쪽](materials/lecture-pages/lecture-05/page-016.jpg)

</details>

```text
딥러닝
05 딥러닝의학습기술(2
1. 과적합과 일반화 오류
0 과적합(overfitting)
• 훈련에 사용한 데이터 집합에 지나치게 맞추어져 학습되는 현상
손실
과소적합 최적
:
과적합
일반화 손실
훈련 손실
모델 복잡도
~> 규제(regularization): 모델 복잡도를 낮추어 더 '단순'한 모델로
만들기 위한 처리 절차
산 한국방송통신대학교
```

### PDF 17쪽

[원본 PDF 17쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=17)

<details>
<summary>17쪽 원본 이미지</summary>

![딥러닝 5강 PDF 17쪽](materials/lecture-pages/lecture-05/page-017.jpg)

</details>

```text
딥러닝
C5 딥러닝의학습기술(?)
2. 훈련의 조기 종료(eary stopping)
• 모델의 학습 검증을 위한 학습 데이터 집합의 활용
전체 학습 데이터 집합
훈련용 집합
검증용
집합
난 한국방송통신대학교
```

### PDF 18쪽

[원본 PDF 18쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=18)

<details>
<summary>18쪽 원본 이미지</summary>

![딥러닝 5강 PDF 18쪽](materials/lecture-pages/lecture-05/page-018.jpg)

</details>

```text
딥러닝
딥러닝의학습 기술(2)
2. 훈련의 조기 종료(eary stopping)
• 모델 학습의 검증을 위한 학습 데이터 집합의 활용
손실
검증용 집합
훈련용 집합
에폭
조기 종료
난 한국방송통신대학교
```

### PDF 19쪽

[원본 PDF 19쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=19)

<details>
<summary>19쪽 원본 이미지</summary>

![딥러닝 5강 PDF 19쪽](materials/lecture-pages/lecture-05/page-019.jpg)

</details>

```text
딥러닝
C5딥러닝의학습 기술(2)
2. 훈련의 조기 종료(early stopping)
0 텐서플로(Keras)에서 조기 종료 활용하기
• 조기 종료를 위한 콜백 인스턴스 생성
from tensorflow.keras import Callbacks
early_stop = callbacks.EarlyStopping(monitor='val_loss',
min_delta=0.001,
patience=10,
mode=' auto'
restore_best_weights=True)
• fit 메소드에 조기 종료 콜백 지정
model.fit(tr_data, tr_labels, epochs=1090,
callbacks=[early_stop])
산 한국방송통신대학교
```

### PDF 20쪽

[원본 PDF 20쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=20)

<details>
<summary>20쪽 원본 이미지</summary>

![딥러닝 5강 PDF 20쪽](materials/lecture-pages/lecture-05/page-020.jpg)

</details>

```text
딥러닝
05
딥러닝의학습 기술(2)
3. 가중치의 규제
0 가중치 감소(weight decay)
• 신경망의 가중치가 작은 값을 갖도록 억제함으로써 네트워크의
복잡도에 제한을 가하는 것
w(t+1)=(1-1)w(t)-nTI(w(t))
® AdamW: 가중치 감쇠를 포함하는 Adam 최적화의 변형
산 한국방송통신대학교
```

### PDF 21쪽

[원본 PDF 21쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=21)

<details>
<summary>21쪽 원본 이미지</summary>

![딥러닝 5강 PDF 21쪽](materials/lecture-pages/lecture-05/page-021.jpg)

</details>

```text
딥러닝
딥러닝의학습 기술(2)
3. 가중치의 규제
0& 규제 및 & 규제
• 최적화를 위한 목적함수에 손실함수와 더불어 가중치 w의
크기에 따른 불이익(penalty) 항을 추가하는 규제 방법
7 w의 크기가 크면 불이익 항의 값이 커짐
•> 목적함수의 값이 커지므로 w의 크기가 작아지도록
최적화가 진행됨
난 한국빙송동신대학교
```

### PDF 22쪽

[원본 PDF 22쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=22)

<details>
<summary>22쪽 원본 이미지</summary>

![딥러닝 5강 PDF 22쪽](materials/lecture-pages/lecture-05/page-022.jpg)

</details>

```text
딥러닝
05 딥러닝의학습기술(?)
3. 가중치의 규제
& 규제 및 82 규제
82 규제
NB
1
J(w)=
NB
25(w) +2m1를
i=1
여기에서 E(w): 손실함수
11lla=w를 +W를 +·+w2
기본적인 SGD를 사용하는 경우 82 규제는 가중치 감쇠와 동등하나,
RMSProp, Adam 등에서는 82 규제와 가중치 감쇠는 다름
한국방송통신대학교
```

### PDF 23쪽

[원본 PDF 23쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=23)

<details>
<summary>23쪽 원본 이미지</summary>

![딥러닝 5강 PDF 23쪽](materials/lecture-pages/lecture-05/page-023.jpg)

</details>

```text
딥러닝
05 딥러닝의학습기술(2)
3. 가중치의 규제
& 규제 및 82 규제
{1 규제
NB
1
J(W)=
NB 습
2E(w) +지wli1
여기에서 E(w): 손실함수
IWl1= Wil+ Wal +…+|Wal
나는 한국빙중동신대학교
```

### PDF 24쪽

[원본 PDF 24쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=24)

<details>
<summary>24쪽 원본 이미지</summary>

![딥러닝 5강 PDF 24쪽](materials/lecture-pages/lecture-05/page-024.jpg)

</details>

```text
딥러닝
05 딥러닝의학습 기술(2)
3. 가중치의 규제
0 & 규제 및 &2 규제
- 텐서플로(Keras)에서 8z 규제의 적용
from tensorflow.keras import layers, regularizers
d_layer = layers.Dense(3, activation='relu',
kernel_regularizer=regularizers.L2(0.01))
산 한국방송통신대학교
```

### PDF 25쪽

[원본 PDF 25쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=25)

<details>
<summary>25쪽 원본 이미지</summary>

![딥러닝 5강 PDF 25쪽](materials/lecture-pages/lecture-05/page-025.jpg)

</details>

```text
딥러닝
C5딥러닝의학습 기술(2)
4. 드롭아웃
0드롭아웃(dropout)의 개념
• 모델을 학습하는 동안 적절한 확률에 따라 뉴런을 무작위로
선택하여 일시적으로 제거하는 것
dropout
한국방송통신대학교
```

### PDF 26쪽

[원본 PDF 26쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=26)

<details>
<summary>26쪽 원본 이미지</summary>

![딥러닝 5강 PDF 26쪽](materials/lecture-pages/lecture-05/page-026.jpg)

</details>

```text
딥러닝
05
딥러닝의학습 기술(2)
4. 드롭아웃
• 드롭아웃의 적용
• 적용 대상 층: 은닉층(필요에 따라 입력층도 적용 가능함)
• 드롭아웃 비율(dropout rate): 뉴런을 드롭아웃할 확률을 나타내는 값 p
• 10~50% 범위에서 지정하는 것이 일반적임
• 드롭아웃 대상 뉴런의 선정: 매 훈련 단계마다 무작위로 선정
• 훈련 단계: 드롭아웃이 적용된 층으로부터 입력을 받을 때 1/(1 -p)를
곱하여 전체적인 신호 크기 유지
• 추론 단계: 드롭아웃 없이 모든 뉴런이 동작함
난 한국방송통신대학교
```

### PDF 27쪽

[원본 PDF 27쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=27)

<details>
<summary>27쪽 원본 이미지</summary>

![딥러닝 5강 PDF 27쪽](materials/lecture-pages/lecture-05/page-027.jpg)

</details>

```text
딥러닝
05 딥러닝의학습 기술(2)
4. 드롭아웃
0 텐서플로(Keras)에서 드롭아웃의 적용
• tf.keras.layers 모듈의 Dropout 층을 배치함
from tensorflow import keras
from tensorflow.keras import Sequential, layers
model = Sequential([keras. Input (shape=(10, )),
layers. Dropout (rate=0.2),
layers. Dense(32, activation='relu'),
layers.Dropout (rate=0.2),
layers. Dense(4, activation='sof tmax')])
한국방송통신대학교
```

### PDF 28쪽

[원본 PDF 28쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=28)

<details>
<summary>28쪽 원본 이미지</summary>

![딥러닝 5강 PDF 28쪽](materials/lecture-pages/lecture-05/page-028.jpg)

</details>

```text
03
배치 정규화
산 한국빙송동신대학교
geep
learning
```

### PDF 29쪽

[원본 PDF 29쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=29)

<details>
<summary>29쪽 원본 이미지</summary>

![딥러닝 5강 PDF 29쪽](materials/lecture-pages/lecture-05/page-029.jpg)

</details>

```text
딥러닝
05
딥러닝의학습 기술(2)
1. 배치 정규화의 개념
• 내부 공변량 변화(internal covariate shift)
• 학습 중 각 층의 활성함수 입력 분포가 이전 층의 파라미터 변경에 의해
변화하는 현상
• 심층망의 학습 효율이 낮아지는 문제의 원인이 됨
• 작은 학습률을 사용해야 해서 학습이 느리게 진행됨
• 파라미터 초기화를 주의 깊게 할 필요가 있음
• 포화 비선형 활성함수를 사용하는 모델의 학습이 어려움
7 Sergey loffe 등(2015): 배치 정규화(batch normalization)를 통해
학습 성능을 개선할 수 있음
4 한국방송통신대학교
```

### PDF 30쪽

[원본 PDF 30쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=30)

<details>
<summary>30쪽 원본 이미지</summary>

![딥러닝 5강 PDF 30쪽](materials/lecture-pages/lecture-05/page-030.jpg)

</details>

```text
딥러닝
05딥러닝의학습기술(2)
1. 배치 정규화의 개념
0 정규화(normalization)
• 입력의 분포의 평균이 0, 분산이 1이 되도록 만드는 것
2(2)^
4 (2) ^
2(k) =
VVar[x(k)]
x(1)
한국방송통신대학교
3(1)
```

### PDF 31쪽

[원본 PDF 31쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=31)

<details>
<summary>31쪽 원본 이미지</summary>

![딥러닝 5강 PDF 31쪽](materials/lecture-pages/lecture-05/page-031.jpg)

</details>

```text
딥러닝
05 딥러닝의학습기술(2
1. 배치 정규화의 개념
0 스케일 및 이동 변환
• 정규화만 할 경우 그 층에서 표현하려는 정보에 변화가 발생함
Sigmoid
1.0
0.8
0.6
스케일 및 이동 변환된
0.4
/
200의 분포 다 Sigmoid 활성함수의 경우
0.0
-6
-4 -2
0
2 ,선형 영역에만 국한됨
z(k) = Y(t):(k) + B(k)
산 한국방송통신대학교
```

### PDF 32쪽

[원본 PDF 32쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=32)

<details>
<summary>32쪽 원본 이미지</summary>

![딥러닝 5강 PDF 32쪽](materials/lecture-pages/lecture-05/page-032.jpg)

</details>

```text
딥러닝
05
딥러닝의학습 기술(2)
1. 배치 정규화의 개념
0 스케일 및 이동 변환
학습 표본 집합
미니배치
B3:
써, 01
^
12,027
B2
K3,037
B3
&
if
Xi - HB
vo te r
A= 0, 0= 11
zikrai+B
->
B1
산 한국방송동신대학교
```

### PDF 33쪽

[원본 PDF 33쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=33)

<details>
<summary>33쪽 원본 이미지</summary>

![딥러닝 5강 PDF 33쪽](materials/lecture-pages/lecture-05/page-033.jpg)

</details>

```text
딥러닝
05
딥러닝의학습 기술(2)
2. 배치 정규화 변환- 학습 단계
입력
미니배치 B= {xi,i= 1,2,…,Ng}
출력
변환된 미니배치 BgN = {Zi= BNrg (8), i= 1,2,, NB}
NB
NB
1
NB
2(*-AB)?
[=1
1
Ng
[=1
Xi- AB
V06+E
zikyiitB
역전파가 진행되는 동안 y와 B 에 대한 손실함수의 경사를
구하여 업데이트
4 한국방송통신대학교
```

### PDF 34쪽

[원본 PDF 34쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=34)

<details>
<summary>34쪽 원본 이미지</summary>

![딥러닝 5강 PDF 34쪽](materials/lecture-pages/lecture-05/page-034.jpg)

</details>

```text
딥러닝
05
딥러닝의학습 기술(2)
3. 배치 정규화 변환- 주론 단계
• 학습을 마친 모델을 이용한 추론
• 추론 시에는 미니배치가 아닌 개별 입력에 대한 출력을 구해야 함
~> 전체 학습 표본 집합에 대해 추정한 평균 및 분산을 이용하여
입력을 정규화한 후 출력을 구함
2,= 2-E(3)
VVar(x) +E
-)
Ng
Var(x)= Ng-TEe(금)
4 한국방송통신대학교
```

### PDF 35쪽

[원본 PDF 35쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=35)

<details>
<summary>35쪽 원본 이미지</summary>

![딥러닝 5강 PDF 35쪽](materials/lecture-pages/lecture-05/page-035.jpg)

</details>

```text
딥러닝
05딥러닝의학습 기술(2)
4. 텐서플로에서 배치 정규화의 적용
a tf.keras.layers에 제공되는 BatchNormalization 클래스
from tensorflow import Keras
from tensortlow.keras import Sequential, layers
model = Sequential([keras.Input (shape=(19,)),
layers.Dense(32, activation='relu'),
layers.Dense(4, activation='softmax')])
from tensorflow import keras
from tensorflow.keras import Sequential, layers
model = Sequential([keras.Input(shape=(10,)),
layers.Dense(32),
layers.BatchNormalization(),
layers. ReLU(),
layers.Dense(4, activation='softmax')])
한국방송통신대학교
```

### PDF 36쪽

[원본 PDF 36쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=36)

<details>
<summary>36쪽 원본 이미지</summary>

![딥러닝 5강 PDF 36쪽](materials/lecture-pages/lecture-05/page-036.jpg)

</details>

```text
04
[실습] MNIST 필기 숫자 인식
- 조기 종료
learning
legeep
난 한국방송통신대학교
```

### PDF 37쪽

[원본 PDF 37쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=37)

<details>
<summary>37쪽 원본 이미지</summary>

![딥러닝 5강 PDF 37쪽](materials/lecture-pages/lecture-05/page-037.jpg)

</details>

```text
딥러닝
05
딥러닝의학습 기술(2)
1. MNIST 데이터베이스
• 필기 숫자 이미지를 모아 놓은 데이터베이스
• 60,000개의 훈련용 이미지와 레이블, 10,000개의
테스트용 이미지와 레이블로 구성됨
• tf.keras.datasets.mist 모듈의 1oad_data() 함수로
로드할 수 있음
7
1
2
4
0
4
.
9
9
9
10
5
9
9
6
6
5
4
4
4 한국방송통신대학교
```

### PDF 38쪽

[원본 PDF 38쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=38)

<details>
<summary>38쪽 원본 이미지</summary>

![딥러닝 5강 PDF 38쪽](materials/lecture-pages/lecture-05/page-038.jpg)

</details>

```text
딥러닝
05
딥러닝의학습 기술(2)
2. MNIST 인식을 위한 MLP 모델 구성 및 학습
4-1[] 필요한 패키지 불러오기
1 import matplotlib.pyplot as plt
2 from tensorflow.keras import datasets
3 from tensorflow.keras import Sequential, Input, optimizers, callbacks
4 from tensorflow.keras.layers import Flatten, Dense
• datasets: MNIST 데이터 집합을 포함한 몇 가지 데이터 집합 모듈 포함
• callbacks: 다양한 콜백 클래스 제공
• Flatten: 고차원 배열 형태의 입력을 1차원으로 벡터로 변환하는 층
단 한국방송통신대학교
```

### PDF 39쪽

[원본 PDF 39쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=39)

<details>
<summary>39쪽 원본 이미지</summary>

![딥러닝 5강 PDF 39쪽](materials/lecture-pages/lecture-05/page-039.jpg)

</details>

```text
딥러닝
딥러닝의학습 기술(2)
2. MNIST 인식을 위한 MLP 모델 구성 및 학습
4-1[3]MNIST 데이터 로드 및 정규화
1# MNIST 데이터베이스에서 훈련용 및 평가용 이미지와 레이블 로드
2 (train_imgs, train_labels), (test_imgs, test_labels) = 1
3
datasets.mnist.load_data()
4# 픽셀 값을 0~1 사이로 정규화
train_imgs, test_imgs = train_imgs / 255.0, test_imgs / 255.0
• 2,3행 : tf.keras.datasets.mist 모듈의 1oad_data() 함수로 MNIIST
데이터 집합을 로드함
• 5행 : 0~255의 값으로 표현된 픽셀 값을 10, 1] 범위의 실수로 정규화함
난 한국방송통신대학교
```

### PDF 40쪽

[원본 PDF 40쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=40)

<details>
<summary>40쪽 원본 이미지</summary>

![딥러닝 5강 PDF 40쪽](materials/lecture-pages/lecture-05/page-040.jpg)

</details>

```text
딥러닝
5
딥러닝의학습 기술(2)
2. MNIST 인식을 위한 MLP 모델 구성 및 학습
4-1 [4] 2층 피드포워드 네트워크 구성
1 # 모델 구성 후 요약 정보 출력
2 model = Sequential([
3
Input (shape=(28, 28)),
4
Flatten(),
5
Dense(128, activation='sigmoid'),
Dense(10, activation='softmax')
71)
8 mode1. summary()
• 4행: 28× 28크기의 이미지를 1차원으로 펼침(크기가 784인 1차원 벡터)
• 5행: 128개의 뉴런으로 구성된 완전연결층 구성(은닉층)
- 활성함수: 시그모이드
• 6행: 10개의 뉴런으로 구성된 완전연결층 구성(출력층)
- 활성함수: 소프트맥스
한국방송통신대학교
```

### PDF 41쪽

[원본 PDF 41쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=41)

<details>
<summary>41쪽 원본 이미지</summary>

![딥러닝 5강 PDF 41쪽](materials/lecture-pages/lecture-05/page-041.jpg)

</details>

```text
딥러닝
05
딥러닝의학습 기술(2)
2. MNIST 인식을 위한 MLP 모델 구성 및 학습
4-1 [5] 모델 컴파일
1 # 모델 컴파일
2 model.compile(optimizer=optimizers.SGD(0.1, momentum=0.9),
3
loss='sparse_categorical_crossentropy',
4
metrics=['accuracy'])
4-1 [6] 모델 학습
1 hist = model.fit(train_imgs, train_labels, epochs=50,
2
validation_split=0.2)
• 학습용 이미지 데이터와 레이블을 이용하여 모델을 훈련함
- 전체 데이터 중 20%는 검증용으로 사용하고 나머지 80%만 훈련에 사용함
• 학습 과정의 History 객체를 hist에 저장함
한국방송통신대학교
```

### PDF 42쪽

[원본 PDF 42쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=42)

<details>
<summary>42쪽 원본 이미지</summary>

![딥러닝 5강 PDF 42쪽](materials/lecture-pages/lecture-05/page-042.jpg)

</details>

```text
딥러닝
05
딥러닝의학습 기술(2)
3. 학습 이력의 시각화
a History 객체
- fit 메소드가 반환하는 객체
- history라는 딕셔너리(dictionary)형 속성이 있음
• history의 키: 훈련 데이터에 대한 '1oss'와 compile 메소드의
매개변수 metrics에 지정된 항목
• 각 키에 대한 값의 변화 이력을 매 에폭마다 구하여 리스트
형태로 저장함
• 훈련 단계에서 검증 과정을 수행하였다면 검증 집합에 대한
키와값 리스트도 포함됨
4 한국방송통신대학교
```

### PDF 43쪽

[원본 PDF 43쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=43)

<details>
<summary>43쪽 원본 이미지</summary>

![딥러닝 5강 PDF 43쪽](materials/lecture-pages/lecture-05/page-043.jpg)

</details>

```text
딥러닝
05 딥러닝의학습 기술(2)
3. 학습 이력의 시각화
0 History 객체
예 model.compile(optimizer=optimizers.SGDCo. 1, momentum=0.9),
loss='sparse_categorical_crossentropy'
metrics=['accuracy'])
hist = model.fit(train_ings, train_labels, epochs=5,
validation_split=0.2)
>>> hist.history.keys()
dict_keys(['loss', 'accuracy', 'val_loss', 'val_accuracy'])
>>> hist.history['loss']
[0. 31359416246414185, 0.14779123663902283, 010216694325208664,
0.07658225297927856, 0.05885574221611023]
>>> hist.history['val_loss']
[0. 1986924409866333, 014397640526294708, 011934574693441391,
0. 1061328873038292, 0.10009947419166565]
한국방송통신대학교
```

### PDF 44쪽

[원본 PDF 44쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=44)

<details>
<summary>44쪽 원본 이미지</summary>

![딥러닝 5강 PDF 44쪽](materials/lecture-pages/lecture-05/page-044.jpg)

</details>

```text
딥러닝
05
딥러닝의학습 기술(2)
3. 학습 이력의 시각화
4-1 [2] 정확도 및 손실함수 시각화 함수 정의
1 def plot_metric(h, metric):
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
train_history = h.history[metric]
val_history = h.history['val_'+metric]
epochs = range(1, len(train_history) + 1)
plt.plot(epochs, train_history)
plt.plot(epochs, val_history)
plt.legend(['training '+metric, 'validation 'tmetric])
plt.title('Training and validation '+ metric)
plt.xlabel ("Epochs")
plt.ylabel(metric)
plt.show()
한국방송통신대학교
```

### PDF 45쪽

[원본 PDF 45쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=45)

<details>
<summary>45쪽 원본 이미지</summary>

![딥러닝 5강 PDF 45쪽](materials/lecture-pages/lecture-05/page-045.jpg)

</details>

```text
딥러닝
05
딥러닝의학습 기술(2)
3. 학습 이력의 시각화
4-1 [7] 모델의 손실함수 및 정확도 시각화
1 plot_metric(hist, 'accuracy')
2 plot_metric(hist, 'loss')
Training and validation loss
0.30
0.25
0.20
8 0.151
0.101
0.05
000L
이
- training loss
• validation loss
100
0.98-
6 096-
nx
0.94 1
0.92
10
20
ㅭ
Epochs
40
50
0
산 한국방송통신대학교
Training and validation accuracy
10
20
30
Epochs
raining accura
lidation accural
40
50
```

### PDF 46쪽

[원본 PDF 46쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=46)

<details>
<summary>46쪽 원본 이미지</summary>

![딥러닝 5강 PDF 46쪽](materials/lecture-pages/lecture-05/page-046.jpg)

</details>

```text
딥러닝
05 딥러닝의학습기술(2
3. 학습 이력의 시각화
4-1 [8] 훈련용 집합 및 테스트용 집합에 대한 인식률 출력
7# 훈련 집합을 대상으로 평가
2_, train_acc= model.evaluate(train_imgs, train_labels)
3
print('훈련 데이터 인식률 ='
, train_acc)
4
5 # 테스트 집합을 대상으로 평가
6
_, test_acc= model.evaluate(test_ings, test_labels)
7 print('테스트 데이터 인식률 =', test_acc)
1875/1875 [=
=] - 3S ms/step - 1oss: 0.0197 - accuracy: 0.9957
훈련 데이터 인식률 = 0.9957166910171509
313/313 [
=] - 15 2ms/step - loss: 0.0845 - accuracy: 0.9801
테스트 데이터 인식률 = 0.9800999760627747
한국방송통신대학교
```

### PDF 47쪽

[원본 PDF 47쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=47)

<details>
<summary>47쪽 원본 이미지</summary>

![딥러닝 5강 PDF 47쪽](materials/lecture-pages/lecture-05/page-047.jpg)

</details>

```text
딥러닝
05
딥러닝의학습 기술(2)
4. 조기 종료
0 조기 종료(earlystopping)란?
• 훈련용 데이터에 대해서는 10ss','accuracy' 등의 평가 척도가
개선되고 있으나, 검증용 데이터에 대해서는 오히려 손실이나
정확도가 악화되거나 변화가 정체되는 경우 과적합 방지를 위해
지정된 에폭을 모두 실행하지 않고 조기에 학습을 종료함
• Ear 1yStopping 콜백 인스턴스를 생성하여 모델의 fit 메소드에
콜백으로 등록함
산 한국방송통신대학교
```

### PDF 48쪽

[원본 PDF 48쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=48)

<details>
<summary>48쪽 원본 이미지</summary>

![딥러닝 5강 PDF 48쪽](materials/lecture-pages/lecture-05/page-048.jpg)

</details>

```text
그러닝 (
b 딥러닝의학습 기술(2)
4. 조기 종료
4-1g[6] 조기 종료를 적용한 모델 학습
7 early_stop = callbacks.EarlyStopping(monitor='val_loss'
min_delta=0,
3
patlence=10,
4
verbose=1,
5
restore_best_weights=True)
6
8
7 hist = model.fit(train_imgs, train_labels, epochs=50,
callbacks=Learly_stop], validation_sp1it=0.2)
단 한국방송동신대학교
```

### PDF 49쪽

[원본 PDF 49쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=49)

<details>
<summary>49쪽 원본 이미지</summary>

![딥러닝 5강 PDF 49쪽](materials/lecture-pages/lecture-05/page-049.jpg)

</details>

```text
{정리하기
• SGD에 모멘텀을 적용하면 이전 업데이트 양을 일정 비율
반영하여 파라미터를 업데이트한다. 이때 경사의 계산 지점을
모멘텀만큼 이동한 위치에서 함으로써 파라미터 변화의 방향을
개선한 것을 네스테로프 가속 경사(NAG)라고 한다.
• AdaGrad와 RMSProp은 파라미터의 변화 방향을 개선하기
위해 학습률을 적응적으로 적용하는 방식이다.
• Adam은 모멘텀과 RMSProp을 결합한 최적화 알고리즘이다.
• 과적합은 훈련 데이터에 지나치게 맞춰져 일반화 오류가
커지는 현상이며, 규제(regularization)를 통해 이를 완화할 수
있다.
4> 한국방송통신대학교
```

### PDF 50쪽

[원본 PDF 50쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=50)

<details>
<summary>50쪽 원본 이미지</summary>

![딥러닝 5강 PDF 50쪽](materials/lecture-pages/lecture-05/page-050.jpg)

</details>

```text
표정리하기
• 조기 종료는 검증 데이터의 손실이 증가할 때 훈련을 조기에
중단해 과적합을 방지하는 기법이다.
• 가중치 감쇠, &, 정규화, 2 정규화는 신경망 가중치의 크기를
억제하는 규제 기술이다.
• 드롭아웃은 학습 중 뉴런을 일정 확률로 무작위 제거해
과적합을 완화하는 기법이다.
산 한국방송통신대학교
```

### PDF 51쪽

[원본 PDF 51쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=51)

<details>
<summary>51쪽 원본 이미지</summary>

![딥러닝 5강 PDF 51쪽](materials/lecture-pages/lecture-05/page-051.jpg)

</details>

```text
국정리하기
• 배치 정규화는 내부 공변량 변화로 인한 학습 효율 저하를
완화하는 기법으로, 학습 속도를 높이고 모델 성능을
향상시키며 가중치 초기화에 대한 민감도를 줄이는 장점이
있다.
• 배치 정규화는 학습 시에는 미니배치 단위로 평균과 분산을
계산해 정규화하고, 추론 시에는 전체 학습 데이터에서 추정한
평균과 분산을 사용한다. 이후 학습된 파라미터로 스케일과
이동 변환을 적용한 뒤 활성함수를 거치는 방식으로 동작한다.
4> 한국방송통신대학교
```

### PDF 52쪽

[원본 PDF 52쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=52)

<details>
<summary>52쪽 원본 이미지</summary>

![딥러닝 5강 PDF 52쪽](materials/lecture-pages/lecture-05/page-052.jpg)

</details>

```text
06
강
다음시간안내
합성곱 신경망(1)
한국빙송통신대학교
geep
learning
```
