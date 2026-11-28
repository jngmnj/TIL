# 9강. 심층 합성곱 신경망 2

- 과목: 딥러닝
- 원본: [강의 PDF](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf) · 41쪽
- 작성 방식: PDF 기반 핵심 정리 + 전체 페이지 변환

## 핵심 정리

Inception은 여러 연산 경로의 특징을 결합하여 서로 다른 공간 규모의 정보를 활용한다.

여러 크기의 합성곱과 풀링을 병렬로 활용하는 구조가 핵심이다.

## 복습 질문

1. Inception 모듈의 특징으로 적절한 것은?
2. 다음 설명은 옳은가? Inception의 병렬 분기들은 반드시 같은 필터 크기만 사용한다.

<details>
<summary>정답과 해설</summary>

1. **서로 다른 크기의 합성곱과 풀링 분기 결과를 결합한다.** Inception은 여러 연산 경로의 특징을 결합하여 서로 다른 공간 규모의 정보를 활용한다.
2. **X** 여러 크기의 합성곱과 풀링을 병렬로 활용하는 구조가 핵심이다.

</details>

## PDF 전체 강의 내용

아래는 원본의 모든 페이지를 순서대로 옮긴 자료입니다. 페이지별 이미지는 수식·도표·코드의 배치를 보존합니다. 변환 텍스트는 OCR 인식 결과로 오탈자, 수식·표의 순서 오류가 있을 수 있습니다. 정확한 표기와 시각 정보는 각 페이지 이미지 또는 PDF를 확인하세요.

원본 PDF와 페이지 이미지는 `materials/` 아래에 있어 Git 추적에서 제외됩니다.

### PDF 1쪽

[원본 PDF 1쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=1)

<details>
<summary>1쪽 원본 이미지</summary>

![딥러닝 9강 PDF 1쪽](materials/lecture-pages/lecture-09/page-001.jpg)

</details>

```text
09
강
딥러닝
심층 합성곱 신경망(2)
한국방송통신대학교에듀테크학과 우호성 교수
난 한국방송통신대학교
geep
learning
```

### PDF 2쪽

[원본 PDF 2쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=2)

<details>
<summary>2쪽 원본 이미지</summary>

![딥러닝 9강 PDF 2쪽](materials/lecture-pages/lecture-09/page-002.jpg)

</details>

```text
학습목차
GoogLeNet 모델의 구성 및 특징
GoogLeNet 모델의 구현
ResNet 모델의 구성 및 특징
ResNet 모델의 구현
난 한국방송통신대학교
deep
learning
```

### PDF 3쪽

[원본 PDF 3쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=3)

<details>
<summary>3쪽 원본 이미지</summary>

![딥러닝 9강 PDF 3쪽](materials/lecture-pages/lecture-09/page-003.jpg)

</details>

```text
01
GoogLeNet 모델
의 구성 및 특징
난 한국빙송통신대학교
geep
learning
```

### PDF 4쪽

[원본 PDF 4쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=4)

<details>
<summary>4쪽 원본 이미지</summary>

![딥러닝 9강 PDF 4쪽](materials/lecture-pages/lecture-09/page-004.jpg)

</details>

```text
딥러닝
심층합성곱신경망2)
1. GoogLeNet의 구조
ILSVRC(ImageNet Large Seale Visual Recognition Challenge)
MILSVRC 연도별 우승 알고리즘 분류 에러율 변화
30
28.0% (전통적 방식의 한계)
25
핵심 요약
• 2012 (AlexNet): 딥러닝 최초 도입, 에러율
폭발적 감소 (26%> 16%)
• 2015 (ResNe): 인간 인지능력 최초 추월 (3.6%)
20
28.0%
(전통적 방식의
한계)
26.0%
16.0%
15-
? 딥러닝(CNN)의
최초 등장, 혁명의 시작
12.0%
10
7.0%
3.6%
인간의 능력(5%)
최초 추월
사람의 인지 능력 (5.0%)
3.0%
2.3%
(분류
성능
5
0
연도
2010
NEC-UIUC
2011
XRCE
2012
AlexNet
2013
ZFNet
2014
1. GoogLeNet/
2. VGGNet
2015
ResNet
2016
GoogLeNet-v4
2017
SENet
한국방송통신대학교
```

### PDF 5쪽

[원본 PDF 5쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=5)

<details>
<summary>5쪽 원본 이미지</summary>

![딥러닝 9강 PDF 5쪽](materials/lecture-pages/lecture-09/page-005.jpg)

</details>

```text
딥러닝
09 심층합성곱신경망
1. GoogLeNet의 구조
- GoogLeNet이란?
• GoogleNet은 2014년에 구글 연구팀에서 개발된 모델로,
LSVRC-2014 대회에서 우승을 차지함(에러율 6.7%)
• 인셉션 모듈을 통해 층을 깊게 하여(22층), 성능을 향상시킴
patch size/
type
stride
depth
#1X1
#3X3
reduce
#3X3
#SX5
reduce
#5X5
PoOl
pr이
Params
7X7/2
2.7K
시작 부분
(STEM)
3X3/2
3X3/1
3X3/2
202
어
192
112K
중간 부분
끝 부분
convolution
max pool
convolution
max pool
inception (3a)
inception (3b)
max pool
inception (4a)
inception (4b)
inception (4c)
inception (4d)
inception (4e)
max pool
inception (5a)
inception (Sb)
avg Pool
dropout (40%)
linear
softmax
3×3/2
3X3/2
7X71
output
Size
112×112×64
56X56x64
56×56×192
28X28× 192
28× 28×256
28X28 X 480
14X 14X480
14X14X512
14×14×512
14x14x512
14X14X528
14x14X832
7X7X832
7X7X832
7x7X 1024
1X1X 1024
1x1X1024
1x1x 1000
1x1x 1000
64
128
96
128
128
192
16
32
32
96
159K
380K
2
0
2
2
2
64
2
192
160
128
112
256
96
12
128
144
160
208
224
256
288
320
16
32
32
48
64
64
64
128
64
64
64
128
364K
437K
463K
S8OK
840K
2
2
0
256
384
160
192
320
384
32
48
128
128
128
128
1072K
1388K
1000K
0
한국방송통신대학교
Ops
34M
360M
128M
304M
73M
88M
100M
119M
170M
S4M
기M
IM
```

### PDF 6쪽

[원본 PDF 6쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=6)

<details>
<summary>6쪽 원본 이미지</summary>

![딥러닝 9강 PDF 6쪽](materials/lecture-pages/lecture-09/page-006.jpg)

</details>

```text
딥러닝
09 심층합성곱신경망이
1. GoogLeNe의 구조
GoogLeNet의 개념도
시작 부분
(STEM)
한국방송통신대학교
간분
중부
끝 부분
보조
분류기
보조
분류기
```

### PDF 7쪽

[원본 PDF 7쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=7)

<details>
<summary>7쪽 원본 이미지</summary>

![딥러닝 9강 PDF 7쪽](materials/lecture-pages/lecture-09/page-007.jpg)

</details>

```text
딥러닝
09심층합성곱신경망0
2. GoogLeNet의 특징
• 일반인셉션 모듈
• 인셉션 모듈은 다음과같이세 개의합성곱증(1x1,3x3,5x5)과
33크기의최대 풀링층으로 구성
• 각합성곱 층의 결과와최대 풀링 층의 결과를 연속된
하나의값으로연결하여, 다음 단계의입력으로활용
Filter
concatenation
1x1 convolutions
3x3 convolutions
5x5 convolutions
3x3 max pooling
Previous layer
한국방송통신대학교
```

### PDF 8쪽

[원본 PDF 8쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=8)

<details>
<summary>8쪽 원본 이미지</summary>

![딥러닝 9강 PDF 8쪽](materials/lecture-pages/lecture-09/page-008.jpg)

</details>

```text
딥러닝
09심층합성곱신경망0
2. GoogLeNet의 특징
0 차원 축소가 적용된 인셉션 모듈
• 일반 안셉션 모듈에 1x 1 크기의합성곱 층을 추가로 배치한 구조
• 합성곱 층의 결과를 연속된 하나의값으로 연결
• 안셉션 모듈 적용을 통해 연산량을 줄여 계산 속도를 높임
Filter
concatenation
3x3 convolutions
5x5 convolutions
1x1 convolutions
1x1 convolutions
1x1 convolutions
1x1 convolutions
3X3 max pooling
Previous layer
한국방송통신대학교
```

### PDF 9쪽

[원본 PDF 9쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=9)

<details>
<summary>9쪽 원본 이미지</summary>

![딥러닝 9강 PDF 9쪽](materials/lecture-pages/lecture-09/page-009.jpg)

</details>

```text
딥러닝
09심층합성곱신경망0
2. GoogLeNet의 특징
0 1x] 합성곱 증의 효과
•차원축소는고치원의데이터로부터
저치원의데이터로변환하는방법
으로, 1x] 합성곱증은 특징맵의 수를
줄이는 목적으로 사용
• 특징맵의 수가 줄어들수록
연산량이작아짐
• 구글연구팀에 의하면,차원 축소를
통해 적당한 수의 특징 맵을
사용했을 경우 성능에 영향을
미치지 않았다고 언급함
4 한국방송통신대학교
14 x 14 x 480
48개 5x5x480
필터커널로
컨볼루션
112.9M
V
5.3M
14× 14× 48
16개 1x1x480
필터커널로
컨볼루션
48개 5x5x16
필터커널로
컨볼루션
14X 14 x 480
14× 14 x 16
14× 14x48
(14x14x16) x(1x1x480)= 15M (14x14x48)×(5x5x16) = 3.8M
1.5M + 38M = 53M
```

### PDF 10쪽

[원본 PDF 10쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=10)

<details>
<summary>10쪽 원본 이미지</summary>

![딥러닝 9강 PDF 10쪽](materials/lecture-pages/lecture-09/page-010.jpg)

</details>

```text
딥러닝
09 심층합성곱신경망0
3. GoogLeNet의 부분별 구조
• 시작 부분
• 메모리의 효율적인 사용을 위해 기본적인
합성곱 모델을 적용
• 시작 부분에 안셉션 모듈을 사용하지 않는
이유는 시작 부분에 인셉션 모듈을
배치했을 때성능개선 효과가없었기 때문임
난 한국빙송통신대학교
MaxPool
3x3+2(5)
LocalkespNomm
conv
3x3+1(S)
Conv
1x1+1(V)
LocalRespNorm
MaxPool
3x3+2(5)
Conv
7x7+2(5)
input
```

### PDF 11쪽

[원본 PDF 11쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=11)

<details>
<summary>11쪽 원본 이미지</summary>

![딥러닝 9강 PDF 11쪽](materials/lecture-pages/lecture-09/page-011.jpg)

</details>

```text
딥러닝
09 심층합성곱신경망
3. GoogLeNet의 부분별 구조
• 중간 부분
• 기존에합성 곱모델에서 사용하지
않았던 새로운 구조인 보조 분류기를
중간 부분의 두 곳에 배치
• 층이 깊어지면서 발생되는 경사
소멸 문제를 해결하기 위한 것임
• 해당 위치에서 보조 분류기의
역전파결과를확인함으로써,
기울기 조정 및 정규화 효과가
나타나도록함
DepthConcat
softmax0
Conv
1X1+1(5)
Conv
3x3+1(5)
Conv
5x5+1(5)
Conv
1x1+1(5)
Conv
1x1+1(5)
MaxPool
3x3+1(5)
SoftmaxActivation
Conv
1x1+1(5)
Conv
1X1+1(5)
DepthConcat
Conv
3x3+1(5)
•
Conv
1x1+1(S)
보조
분류기
Conv
5x5+1(5)
Conv
1x1+1(5)
FC
Conv
1x1+1(5)
ConV
1xl+1(S)
MaxPool
3x3+1(5)
AveragePool
5x5+3(V)
DepthConcat
한국방송통신대학교
```

### PDF 12쪽

[원본 PDF 12쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=12)

<details>
<summary>12쪽 원본 이미지</summary>

![딥러닝 9강 PDF 12쪽](materials/lecture-pages/lecture-09/page-012.jpg)

</details>

```text
딥러닝
09 심층합성곱신경망
3. GoogLeNet의 부분별 구조
0 끝부분
• 최대 풀링 대신에 전역평균 풀링(Global
Average Poding)을 사용
• 최종적으로 이미지 분류를 위해 소프트
맥스를 적용하여결과출력
산 한국방송통신대학교
softmax2
SoftmaxActivation
FC
AveragePool
7x7+1(V)
DepthConcat
```

### PDF 13쪽

[원본 PDF 13쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=13)

<details>
<summary>13쪽 원본 이미지</summary>

![딥러닝 9강 PDF 13쪽](materials/lecture-pages/lecture-09/page-013.jpg)

</details>

```text
딥러닝
09 심층합성곱신경망0
3.GoogLeNet의 부분별 구조
ㅁ 전역평균 풀링
• 이전 층에서 추출된 특징 맵의 각각에 평균을 연속적인 1차원 벡터로만듦
① ⑨
⑥
④
⑤ ④ ⑦ ⑧
8000~
⑤
Convolutional Layer
Global Average
Pooling Layer
한국방송통신대학교
```

### PDF 14쪽

[원본 PDF 14쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=14)

<details>
<summary>14쪽 원본 이미지</summary>

![딥러닝 9강 PDF 14쪽](materials/lecture-pages/lecture-09/page-014.jpg)

</details>

```text
02
GoogLeNet 모델의
구현
산 한국방송통신대학교
geep
learning
```

### PDF 15쪽

[원본 PDF 15쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=15)

<details>
<summary>15쪽 원본 이미지</summary>

![딥러닝 9강 PDF 15쪽](materials/lecture-pages/lecture-09/page-015.jpg)

</details>

```text
딥러닝
09 심층합성곱신경망2
1. GoogLeNet
끝 부분
보조
는 분류기
중간
부분
보조
분류기
시작 부분
(STEM)
시작 부분
(STEM)
중간 부분
끝 부분
convolution
max pool
convolution
max pool
inception (3a)
inception (3b)
max pool
inception (40)
incepion (4b)
inception (4C)
inception (4)
inception (ac)
mals prool
inception (5a)
inccption (Sb)
aVg pool
dropout (40%)
linear
sofimax
patcin size/
stride
1X7/2
3X3/2
3X3/1
3X3/2
3X3/2
3x3/2
7X7/1
oulput
size
112X112X64
56X56X64
56X56X 192
28X28X192
28X28X256
28X 28X480
14X14X480
14x14x512
14x14x512
14X14x512
14X14X528
14X14X832
7X7X832
7X7X832
7X7X1024
1X1X1024
1X1X1024
1x1x1000
1X1X1000
depth
0
2
0
2
2
2
2
2
0
2
2
0
0
|
0
#1X1
64
128
192
160
128
112
256
256
384
#3X3
reduce
64
96
128
96
112
128
144
160
160
192
#3X3
192
128
192
208
224
256
288
320
320
384
#5x5
reduce
16
24
24
32
32
32
48
#5X5
96
48
64
64
128
128
128
POOl
6
$
128
128
128
params
2.7K
II2K
1S9K
380K
364K
437K
463K
S8OK
840K
1072K
1388K
1000K
0ps
34M
360M
128M
304M
73M
88M
100M
119M
170M
S4M
7M
IM
```

### PDF 16쪽

[원본 PDF 16쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=16)

<details>
<summary>16쪽 원본 이미지</summary>

![딥러닝 9강 PDF 16쪽](materials/lecture-pages/lecture-09/page-016.jpg)

</details>

```text
딥러닝
09
심층합성곱신경망2
2. GoogLeNet의 구현
0 패키지 불러오기
1
2
3
from tensorflow import keras
from keras.models import Model
from keras.layers import Conv2D, Maxpool2D, Dense, concatenate, GlobalAveragePooling2D,
4
AveragePooling2D, Flatten, Input, Dropout
5
from keras.datasets import cifar10
6
from tensorflow.keras.utils import to_categorical
7
from keras.optimizers import SGD
8
from keras.callbacks import LearningRateScheduler
9
import cv2
10
import numpy as nP
11
import math
• 모델을 구성하기 위해 Conv2D,MaxPoo2D,Dense,concatenate
GlobalAveragePodling2D,AveragePooling?D, Flatten과같은 기능을
import
• 최적화알고리즘인SGD(Stochastic Gradient Descent)를 import
한국방송통신대학교
```

### PDF 17쪽

[원본 PDF 17쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=17)

<details>
<summary>17쪽 원본 이미지</summary>

![딥러닝 9강 PDF 17쪽](materials/lecture-pages/lecture-09/page-017.jpg)

</details>

```text
딥러닝
09 심층합성곱신경망2
2. GoogLeNet의 구현
• 데이터준비 및전처리하기
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
def load_cifar10_data(img_rows, img_cols):
(x_train, y_train), (x_test, y_test) = cifar10.load_datal)
x_train = X_train[0:2000, : : :]
y_train = y_train[0:2000]
x_test = x_test[0:500, :, : :]
y_test = y_test[0:5001
x_train = np.array([cv2.resize(img, (img_rows, img_cols)) for img in x_traint : :: :J)
x_test= np.array([cv2.resize(img, (img_rows, img_cols)) for img in x_testl; : : :)
y_train = to_categorical(y_train, 10)
y_test = to_categorical(y_test, 10)
×_train = xtrain.astype(float32)
X_test = x.test.astype(float32)
X_train = Xtrain / 255.0
x_test =x_test / 255.0
return x_train, y_train, x test, y_test
X_train, y_train, x_test, y_test = load_cifar10_data(224, 224)
img_input = Input(shape=(224, 224, 3))
한국방송통신대학교
```

### PDF 18쪽

[원본 PDF 18쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=18)

<details>
<summary>18쪽 원본 이미지</summary>

![딥러닝 9강 PDF 18쪽](materials/lecture-pages/lecture-09/page-018.jpg)

</details>

```text
딥러닝
09 심층합성곱신경망)
2. GoogLeNet의 구현
1 인셉션 모듈 정의하기
Filter
concatenation
3x3 convolutions
1x1 convolutions
1x1 convolutions
5X5 convolutions
소
1x1 convolutions
Previous layer
한국방송통신대학교
1X1 convolutions
3x3 max pooling
```

### PDF 19쪽

[원본 PDF 19쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=19)

<details>
<summary>19쪽 원본 이미지</summary>

![딥러닝 9강 PDF 19쪽](materials/lecture-pages/lecture-09/page-019.jpg)

</details>

```text
딥러닝
09 심층합성곱신경망2
2.GoogLeNet의 구현
0 인셉션 모듈 정의하기
1
2
3
4
5
6
def inception_module(x, filters_1x1, filters_3x3_reduce, filters_3x3, filters_5x5_reduce, filters_5x5, filters_pool_proj, name=None, kernel_init='glorot_uniform'
, bias_init='zeros'):
conv_1x1 = Conv2D(filters_1x1, (1, 1), padding='same', activation='relu', kernel_initializer=kernel_init, bias_initializer=bias_init)(x)
COnv_3x3_reduce = Conv2D(filters_3x3_reduce, (1, 1), padding='same', activation='relu, kernel.initializer=kernel_init, bias_initializer=bias_init(x)
COnv_3x3 = Conv2D(filters_3x3, (3, 3), padding='same', activation='relu, kernel initializer=kernel init, bias_initializer=bias_init)(conv_3x3_reduce)
COnv_SxS_reduce = Conv2D(filters_Sx5_reduce, (1, 1), padding='same, activation='relu, kernel_initializer=kernel_init, blas_initializer=bias_init)(x)
COnv_Sx5 = Conv2D(filters_5x5, (5, 5), padding='same, activation='relu, kernel.initializer=kernel_init, bias_initializer=bias_init(conv5x5._reduce)
max_pool = MaxPool2D((3, 3), strides=(1, 1), padding='same)(x)
pool_proj = Conv2D(filters_pool_proj, (1, 1), padding='same', activation='relu', kernel_initializer=kernel_init, bias_initializer=bias_init)(max_pool)
output = concatenate([conv_1x1, conv_3x3, conv_5x5, pool_projl, axis=3, name=name)
12
14
return output
단
한국방송통신대학교
```

### PDF 20쪽

[원본 PDF 20쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=20)

<details>
<summary>20쪽 원본 이미지</summary>

![딥러닝 9강 PDF 20쪽](materials/lecture-pages/lecture-09/page-020.jpg)

</details>

```text
딥러닝
09 심층합성곱신경망
2. GoogLeNet의 구현
decay 함수 구현 및 가중치 및 바이어스 초기화하기
1
def decay(epoch, steps=100):
initial_Irate = 0.01
drop = 0.96
epoch_drop = 8
Irate = initial_Irate * math.pow(drop, math.floor((1 + epoch) / epoch_drop))
3
4
5
6
7
return Irate
8
9
kernel_init = keras.initializers.glorot_uniform(
10
bias_init = keras.initializers.Constant(value=0.2)
11
input layer = Input(shape=(224, 224, 3))
• decay0는 학습률(eamingrate)를epoch마다감소시키는 기능
• 초기학습률에 drop을 거듭제곱해서현재epoch에서감소시킬
비율을 계신한 후 반환
• 가중치(weight) 및 바이어스를 초기화
한국방송통신대학교
```

### PDF 21쪽

[원본 PDF 21쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=21)

<details>
<summary>21쪽 원본 이미지</summary>

![딥러닝 9강 PDF 21쪽](materials/lecture-pages/lecture-09/page-021.jpg)

</details>

```text
딥러닝
09 심층합성곱신경망
2. GoogLeNet의 구현
0 모델 정의하기
1
3
# 시작 부분
× = Conv2D(64, (7, 7), padding='same', strides=(2, 2),
kernel_initializer=kernel_init, bias_initializer=bias_init)(input_layer)
× = Maxpool2D((3, 3), strides=(2, 2), name='max_pool_1_3x3_2', padding='same)(X)
activation='relu, name= conv_1_7X7_2,
5
6
7
× = Conv2D(192, (3, 3), Padding='same, strides=(1, 1), activation='relu, name='conv 2_3X3_1,
kernel_initializer=kernel_init, bias_initializer=bias_init)(X)
8×= MaxPool2D((3, 3), strides=(2, 2), name='max_pool_2 3x3_2', padding='same)(x)
• 시작 부분에서는 입력에 Conv2DO를 적용하고,MaxPool2D0를 통해
특징을 추출
산 한국방송통신대학교
```

### PDF 22쪽

[원본 PDF 22쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=22)

<details>
<summary>22쪽 원본 이미지</summary>

![딥러닝 9강 PDF 22쪽](materials/lecture-pages/lecture-09/page-022.jpg)

</details>

```text
딥러닝
09 심층합성곱신경망
2. GoogLeNet의 구현
0 모델 정의하기
1
2
#중간 부분
×= inception_module(x, 64, 96, 128, 16, 32, 32, name=inception_3a, kernel _init=kernel.init, bias_init=bias init)
3×= inception_module(X, 128, 128, 192, 32, 96, 64, name='inception_3b, kernel_init=kernel_init, bias_init=bias init)
×= MaxPool2D((3, 3), strides=(2, 2), name='max_pool_3_3X3_2')(X)
×= inception_module(x, 192, 96, 208, 16, 48, 64, name='inception_4a)
5
6
7
8
9
10
11
12
13
14
15
16
17
#중간 부분의 첫 번째 보조 분류기
X1 = AveragePooling2D(5, 5), strides=3, name='avg_pool_aux_1)(x)
X1 = Conv2D(128, (1, 1), padding='same', activation='relu, name='conv_aux_1)(x1)
X1 = Flatten()(x1)
X1 = Dense(1024, activation='relu, name='dense_aux_1)(x1)
X1 = Dense(10, activation='softmax, name=aux_output_1)(x1)
#중간 부분
×= inception_module(x, 160, 112, 224, 24, 64, 64, name='inception_4b, kernel_init=kernel_init, bias_init=bias_init)
×= inception_module(x, 128, 128, 256, 24, 64, 64, name='inception_4c, kernel_init=kernel_init, bias_init=bias_init)
×= inception module(x, 112, 144, 288, 32, 64, 64, name='inception 4d', kernel init=kernel_init, bias_init=bias init)
한국방송통신대학교
```

### PDF 23쪽

[원본 PDF 23쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=23)

<details>
<summary>23쪽 원본 이미지</summary>

![딥러닝 9강 PDF 23쪽](materials/lecture-pages/lecture-09/page-023.jpg)

</details>

```text
딥러닝
09 심층합성곱신경망?
2.GoogLeNet의 구현
• 모델 정의하기
1
2
3
4
5
6
7
8
9
10
11
12
#중간 부분의 두 번째 보조 분류기
X2 = AveragePooling2D((5, 5), strides=3, name='avg_pool_aux_2')(x)
X2 = Conv2D(128, (1, 1), padding='same, activation='relu', name='conv_aux_2')(X2)
X2 = Flatten()(X2)
x2 = Dense(1024, activation='relu', name='dense_aux_2)(x2)
x2 = Dense(10, activation='softmax, name='aux_output_2)(x2)
#중간 부분
×= inception_module(x, 256, 160, 320, 32, 128, 128, name='inception_4e, kernel_init=kernel_init, bias_init=bias_init)
× = MaxPool2D(3, 3), strides=(2, 2), name='max_pool_4_3X3_2)(x)
×= inception_module(x, 256, 160, 320, 32, 128, 128, name='inception_Sa, kernel init=kernel_init, bias_init=bias_init)
×= inception_module(x, 384, 192, 384, 48, 128, 128, name='inception 5b, kernel init=kernel init, blas.init=blas.int)
한국방송통신대학교
```

### PDF 24쪽

[원본 PDF 24쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=24)

<details>
<summary>24쪽 원본 이미지</summary>

![딥러닝 9강 PDF 24쪽](materials/lecture-pages/lecture-09/page-024.jpg)

</details>

```text
딥러닝
09 심층합성곱신경망
2.GoogLeNet의 구현
모델 정의하기
1
# 끝 부분
×= GlobalAveragePooling2D(name='global_avg_pool_5_3X3_1)(x)
×= Dropout(0.4)(x)
4
×= Dense(10, activation='softmax', name='output'")(x)
5
6
7
# 모델 저장
model = Model(input_layer, [X, x1, x2), name='GoogLeNet)
산 한국방송통신대학교
```

### PDF 25쪽

[원본 PDF 25쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=25)

<details>
<summary>25쪽 원본 이미지</summary>

![딥러닝 9강 PDF 25쪽](materials/lecture-pages/lecture-09/page-025.jpg)

</details>

```text
딥러닝
09 심층합성곱신경망(0
2.GoogLeNet의 구현
1 학습하기
1
2
3
4
5
6
sgd = SGD(learning_rate=0.01, momentum=0.9, nesterov=False)
Ir_SC = LearningRateScheduler(decay, verbose=1)
model.compile(loss=[categorical_crossentropy', 'categorical_crossentropy', categorical_crossentropy],
loss_weights=[1, 0.3, 0.3], optimizer=sgd, metrics=['accuracy', 'accuracy, 'accuracy'])
model.fit(x_train, ly_train, y_train, y_train), validation_data=(x test, [y_test, y_test, y_test), epochs=10, callbacks=ir.scl
• 모델은 Stochastic Gradient Descent(SGD) 옵티마이저와
3개의 categorical.crossentropy 손실함수를 사용
정확도 확인하기
score = model.evaluate(x_test, ly_test, y_test, y_test))
print('테스트 정확도 :, scorel1))
• xtest와y_test 데이터를 사용하여 모델을 평가하고,정확도 출력
한국방송통신대학교
```

### PDF 26쪽

[원본 PDF 26쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=26)

<details>
<summary>26쪽 원본 이미지</summary>

![딥러닝 9강 PDF 26쪽](materials/lecture-pages/lecture-09/page-026.jpg)

</details>

```text
03
ResNet 모델의
구성 및 특징
한국방송통신대학교
deeP
learning
```

### PDF 27쪽

[원본 PDF 27쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=27)

<details>
<summary>27쪽 원본 이미지</summary>

![딥러닝 9강 PDF 27쪽](materials/lecture-pages/lecture-09/page-027.jpg)

</details>

```text
딥러닝
심층합성곱신경망2
1. ResNet의 구조
0 ResNet이란?
• 2015년에 Microsoft Research Ase에서 개발된 모델로,
ILSVRC-2015대회에서 우승을 차지(에러율 3.57%)
• 2015년의 ResNet은 152개 층의 구조로, 잔치학습 방식 도입
layer name output size
coml
112×112
18-layer
34-layer
conv2_x
56X56
3×3.64
3×3, 64
×2
3×3, 64
3X3, 64
×3
conV3_x
28× 28
3X3, 128
3X3, 128
×2
3x3, 128
3×3, 128
×4
COnV4_X
14X14
3X3, 256
3x3, 256
X2
3X3,256
3x3,256
×6
conVS_×
7X7
3X3,512
3x3,512
X2
3X3,512
3x3,512
×3
1X1
1.8x109
36×109
So-layer
7X7, 64, stride 2
3x3 max pool, stride 2
1X1. 64
3x3, 64
×3
1x1, 256
1x1, 128
3x3, 128
×4
1x1,512
IX1,256
3x3, 256
×6
1X1, 1024
1x1,512
3X3,512
×3
lx1,2048
average pool, 1000-d fc, sofitmax
3.8x109
101-layer
1x1,64
3X3, 64
1x1,256
1x1. 128
3x3. 128
1x1,512
1x1, 256
3x3, 256
IX1. 1024
1x1,512
3X3, 512
1x1, 2048
×3
×4
×23
×3
FLOPS
한국방송통신대학교
7.6x109
152-layer
1X 1, 04
3x3, 64
1x1, 256
Ix1, 128
5X3. 128
XI SK
1X1, 256
3x3, 256
1X1, 1024
1x1,512
3x3.512
IX1, 2048
113×109
×3
X8
×36
```

### PDF 28쪽

[원본 PDF 28쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=28)

<details>
<summary>28쪽 원본 이미지</summary>

![딥러닝 9강 PDF 28쪽](materials/lecture-pages/lecture-09/page-028.jpg)

</details>

```text
딥러닝
09
심층합성곱신경망2
1. ResNet의 구조
output
size: 224
output
$12e: 112
output
0 VGC19, 촛컷연결 여부에 따른 ResNet34 개념도
VGG-19
34-layer plain
output
size: 14
3x3 conv, 256. 22
image
3x3 comv, 64
3x3 comv, 64
3x3 conv, 128
3x3 comv, 128
pool., /2
3x3 comv, 256
3xa conv, 256
3x3 comv, 256
3x3 com, 256
34-layer residual
112
pool. /21
3x3 conv, 512
3x9 conv, 512
output
size: 28
64
8,/2
128
3x3 conv, 512
3x3 comv. 512
3x3 conv. 512
3x3.comv. 512
128
128
128
7x7 conv, 64,/2
pool.12
3x3 conv, 64
3x3 conv, 64
3x3 conv. 64
3x3 conv, 64
3x3 conv. 64
3xa conv, 64
3x3.conv, 128,12
3x3 conv, 128
3x3 conv, 128
3x3 conv, 128
3x3.conV, 128
3x3 conv, 128
3x3 conv, 128
17
3x3 conv, 128
output
si20: 7
3x3 cor
3x3 conv, 256
3x3 conv S12.2
3x3 conv, S12
3x3 conv, 512
3x3 conv, 512
3x3 conv, 512
output
size: 1
fc 4096
fC 1000
한국방송통신대학교
3x
12
3x3 conv, 256
3x3 conv, 256
"
3x3 conv. 256
3x3 conv, 512,12
1
3x3.conv, 512
3x3 conv, 512
avg podl
fc 1000
```

### PDF 29쪽

[원본 PDF 29쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=29)

<details>
<summary>29쪽 원본 이미지</summary>

![딥러닝 9강 PDF 29쪽](materials/lecture-pages/lecture-09/page-029.jpg)

</details>

```text
딥러닝
09 심층합성곱신경망
2. ResNet의 특징
0 모델 증의깊이
• 연구진은 기존의 합성곱 층의 구조를 기반으로 20층과 56층의 모델을
각각만들어, 성능을 실험함
• 좌측의학습 에러와 우측의테스트 에러 모두 56층의 결과가 나쁘게
나오는것을확인할수있음
• 깊은 층을 갖는다고해서 모델의 성능이 우수하다는 것은 아님
W
tra ining cror (%)
Sb-layer
20-layer
test crror (%)
56-layer
20-layer
icr. (1ea)
icr (lea)
난 한국빙송통신대학교
```

### PDF 30쪽

[원본 PDF 30쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=30)

<details>
<summary>30쪽 원본 이미지</summary>

![딥러닝 9강 PDF 30쪽](materials/lecture-pages/lecture-09/page-030.jpg)

</details>

```text
딥러닝
09 심층합성곱신경망
2. ResNet의 특징
0 잔차학습(ResidualLeaming)
기존
X
weight layer
I relu
weight layer
I relu
F(x)
F(x) +×
잔차학습 블록
H(X)
weight layer
I relu
weight layer
Preu
H(x)
×
identity
한국방송통신대학교
```

### PDF 31쪽

[원본 PDF 31쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=31)

<details>
<summary>31쪽 원본 이미지</summary>

![딥러닝 9강 PDF 31쪽](materials/lecture-pages/lecture-09/page-031.jpg)

</details>

```text
딥러닝
09 심층합성곱신경망2
2. ResNet의 특징
0 잔차학습(Residual Leaming)
기존 신경망을 학습하기 위한 목적은 목표 함수
H(x)를 직접 학습하는 것
기존
기존 학습 층은 하나의 입력이 두 개의 층을
거치게 됨.
학습한 정보를 보존하지 않고 변형시키게 되며,
출력 y=H(x)를 산출
기존의 학습 층에서 출력과 입력의 차(H(x)-x)를
얻을 수 있도록 목표를 수정
잔차 학습
블록
입력에서 바로 출력으로 연결되는 숏컷 연결
(스킵 연결) 추가
숏컷 연결을 통해 각각의 블록들이 작은 정보만을
추가적으로 학습하도록 구성
한국방송통신대학교
```

### PDF 32쪽

[원본 PDF 32쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=32)

<details>
<summary>32쪽 원본 이미지</summary>

![딥러닝 9강 PDF 32쪽](materials/lecture-pages/lecture-09/page-032.jpg)

</details>

```text
04
ResNet 모델의 구현
난 한국방송통신대학교
seep
learning
```

### PDF 33쪽

[원본 PDF 33쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=33)

<details>
<summary>33쪽 원본 이미지</summary>

![딥러닝 9강 PDF 33쪽](materials/lecture-pages/lecture-09/page-033.jpg)

</details>

```text
딥러닝
심층합성곱신경망2
1. ResNet
layer name output size
convI
112×112
conv2_x
conv3_x
conv4_x
convS_x
56×56
28×28
14×14
7×7
1X1
FLOPS
18-layer
34-layer
3X3, 04
3x3.64 X
3X3, 64
3x3,64 X3
3X3, 128 x2 3X3. 128 x4
3x3, 128
3X3, 128
[ 3x3.256
3x3,256
×2
3x3, 256 1
×6
3x3,256
3X3,512
3x3,512
X2
[ 3x3,5121
×3
3x3,512
1.8x 109
3.6×109
S0-layer
7x7. 64, stride 2
3X3 max pool, stride 2
1×1.64
3×3. 64
×3
[x1,256
1X1, 128
3x3, 128
×4
1x1,512
IX1,256
3x3,256
×6
1X1, 1024
1x1,512
3x3,512
×3
IX1, 2048
average pool, 1000-d fc, softmax
3.8x109
101-layer
1x1, 64
3×3, 64
lx1,256
1X1, 128
3x3, 128
1x1,512
1X1,256
3×3,256
IX1, 1024
lx1,512
3x3,512
1x1, 2048
7.6x10”
×3
×4
×23
×3
한국방송통신대학교
152-layer
1X1,64
3x3, 64
lx1,256
Ix1, 128
3X3, 128
lx1,512
IX1, 256
3x3, 256
Ix1, 1024
1x1,512
3x3.512
IX1, 2048
11.3x10°
×3
×8
×36
×3
34-layer residual
Image
7x7 conv, 64./2
pool, /2
3x3.conv, 54
3x3 conv, 64
3x3 conv, 64
3x3 conV, 64
3x3 conv, 64
3x3 conv, 64
3x3 conv, 128./2
"
3x3 conv, 128
3x3 conv, 128
[7
3x3 conv, 128
3x3 conv, 128
"
3x3 conv, 128
3x3 conv. 128
3x3 conv, 128
3x3 conv 256./2
3x3 conv, 256
3x3 conv, 256
3x3 conv, 256
3x3 conv, 256
3x3 conv, 256
3x3 conv, 256
"7
3x3 conv. 256
3x3 conv, 256
3x3 conv, 256
3x3 conv, 256
"
3x3 conv, 256
3x3 conv. 512,/2
3x3 conv, 512
3x3 conv. 512
3xa conv. 512
3x3 conv, 512
3x3 conv, 512
ava podl
"
fc 1000
```

### PDF 34쪽

[원본 PDF 34쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=34)

<details>
<summary>34쪽 원본 이미지</summary>

![딥러닝 9강 PDF 34쪽](materials/lecture-pages/lecture-09/page-034.jpg)

</details>

```text
딥러닝
9
심층합성곱신경망2
2. ResNet의 구현
그 패키지 불러오기
1
3
4
5
from tensorflow import keras
from keras import layers, activations, Input
from keras.datasets import cifar10
import cv2
import numpy as ne
• keras의 models, layers에서는 딥러닝 모델을 만들기 위한 클래스들을
import
• keras의 Input은 모델의 입력을 정의하기 위한 기능을 제공
• difar10에서데이터셋을 로드
• 2는 OpenCV 라이브러리를 사용하여 이미지데이터처리
• numpy는 수치 계산을 위해 사용
산 한국방송통신대학교
```

### PDF 35쪽

[원본 PDF 35쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=35)

<details>
<summary>35쪽 원본 이미지</summary>

![딥러닝 9강 PDF 35쪽](materials/lecture-pages/lecture-09/page-035.jpg)

</details>

```text
딥러닝 09 심층합성곱신경망2
2. ResNet의 구현
• 데이터준비 및 전처리하기
1
2
3
4
5
6
8
9
10
11
12
13
14
15
16
def load_cifar10_data(img_rows, img_cols):
(X_train, y_train), (x_test, y_test) = Citar10.load_datal)
X_train = x_train[0:2000, : : :]
y_train = y_traini0:2000]
X_test = X_testl0:500, : : :]
y_test = y_test[0:500]
x_train = np.array([cv2.resize(img. (img_rows, img_cols)) for img in x_traint; : : :J)
x_test = np.array([cv2.resize(img, (img_rows, img_cols)) for img in x_test:; : : :J)
x_train = x_train.astype(float32)
x_test = x_test.astype(float32')
x_train = X_train / 255.0
X_test= X test / 255.0
return x_train, y_train, x_test, y_test
x_train, y_train, x_test, y_test = load_cifar10_data(224, 224)
img_input = Input(shape=(224, 224, 3))
한국방송통신대학교
```

### PDF 36쪽

[원본 PDF 36쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=36)

<details>
<summary>36쪽 원본 이미지</summary>

![딥러닝 9강 PDF 36쪽](materials/lecture-pages/lecture-09/page-036.jpg)

</details>

```text
딥러닝 09 심층합성곱신경망?
2. ResNet의 구현
0 잔차 클래스 정의하기
1
class ResidualUnit(layers.Layer):
2
def init_(self, filters, strides=1, activation='relu', **kwargs):
3
super0._init_(**kwargs)
4
self.activation = activations.get(activation)
5
self.main_layers = [layers.Conv2D(filters, (3, 3), strides=strides, padding='same', use_bias=False), layers.BatchNormalization(), self.activation,
6
layers.Conv2D(filters, (3, 3), strides=1, padding='same', use_bias=False), layers.BatchNormalization0]
self.skip_layers = [|
8
if strides > 1:
9
self.skip_layers = [ layers.Conv2D(filters, (1, 1), strides=strides, padding ='same', use_bias=False), layers.BatchNormalization0]
거
def call(self, inputs):
12
Z= inputs
13
for layer in self.main_layers:
14
Z = layer(Z)
15
skip_Z = inputs
16
for layer in self.skip_layers:
17
skip_Z = layer(skip_z)
18
return self.activation(Z + skip_Z)
한국방송통신대학교
```

### PDF 37쪽

[원본 PDF 37쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=37)

<details>
<summary>37쪽 원본 이미지</summary>

![딥러닝 9강 PDF 37쪽](materials/lecture-pages/lecture-09/page-037.jpg)

</details>

```text
딥러닝
09 심층합성곱신경망
2. ResNet의 구현
• 모델 정의하기
1
model= keras.models.Sequential()
2
3
4
5
6
model.add(layers.Conv2D(64, (7, 7), strides=(2, 2), input_shape=[224, 224, 31, padding='same',use_bias=False))
model.add(layers.BatchNormalization()
model.add(layers.Activation('relu'))
model.add(layers.MaxPool2D(pool_size=(3,3), strides=(2, 2), padding='same))
prev_filters = 64
for filters in [64] * 3+ [128] * 4+ [256] * 6 + [512] * 3:
8
9
10
11
12
13
strides = 1 if filters == prev_filters else 2
model.add(ResidualUnit(filters,strides=strides))
prev_filters = filters
model.add(layers.GlobalAvgPool2D0)
model.add(layers.Flatten()
model.add(layers.Dense(10, activation='softmax'))
• ResidualUnit0은 ResNet34에서 중요한 구성요소 중 하나로, ResidualUnit0
을 반복적으로 수행하여 다양한 크기의 필터를 갖는 계층을 구성
한국방송통신대학교
```

### PDF 38쪽

[원본 PDF 38쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=38)

<details>
<summary>38쪽 원본 이미지</summary>

![딥러닝 9강 PDF 38쪽](materials/lecture-pages/lecture-09/page-038.jpg)

</details>

```text
딥러닝
09
심층합성곱신경망2)
2. ResNet의 구현
0 학습하기
1
2
model.compile(optimizer='adam', loss ='sparse_categorical_crossentropy', metrics = ['accuracy'])
model.fit(x_train,y_train,epochs=10,validation_data=(x_test,y_test)
• 생성된 모델에 sparse categoricalarossentropy 손실함수,
Adam 옵티마이저, 정확도 지표를 설정
• 학습은 10번 에포크 동안진행
정확도 확인하기
1
2
score = model.evaluate(x_test, y_test)
print('테스트 정확도 :, score[1])
• xtest와y_test 데이터를 사용하여 모델을 평가하고,정확도 출력
한국방송통신대학교
```

### PDF 39쪽

[원본 PDF 39쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=39)

<details>
<summary>39쪽 원본 이미지</summary>

![딥러닝 9강 PDF 39쪽](materials/lecture-pages/lecture-09/page-039.jpg)

</details>

```text
국정리하기
• GoogLeNet은 구글연구팀에서 개발된 모델로, LSVRC-2014대회에서
우승을 차지하였다.
• 인셉션 모듈이라는 새로운 구조를 설계하여 성능을 향상시켰다는
특징을 갖는다.
• 인셉션 모듈은합성곱층을 여러 개의 크기로 분리하여병렬적으로
연결하고, 이를 통해 이미지의 다양한 특성을 추출하고,연산을
효과적으로할 수 있다.
난 한국빙송통신대학교
```

### PDF 40쪽

[원본 PDF 40쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=40)

<details>
<summary>40쪽 원본 이미지</summary>

![딥러닝 9강 PDF 40쪽](materials/lecture-pages/lecture-09/page-040.jpg)

</details>

```text
국정리하기
• ResNet은 2015년에 마이크로소프트 북경연구소에서 개발된 모델로,
ILSVRC-2015대회에서 우승을 차지하였다.
• 모델이깊어짐에 따라 발생하는 경사 소멸문제를 해결하기위해
잔차학습을 도입하였다.
• 잔차학습은 출력값과입력값의차이, 즉 잔차를학습하는 방법이다.
숏컷 연결을 통해 각각의 블록들이작은 정보만을 추가적으로
학습할 수 있는 구조이다.
한국방송통신대학교
```

### PDF 41쪽

[원본 PDF 41쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=41)

<details>
<summary>41쪽 원본 이미지</summary>

![딥러닝 9강 PDF 41쪽](materials/lecture-pages/lecture-09/page-041.jpg)

</details>

```text
10
강
다음시간안내
오토인코더와
적대적 생성 신경망
난 한국방송통신대학교
geep
learning
```
