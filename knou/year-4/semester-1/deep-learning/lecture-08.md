# 8강. 심층 합성곱 신경망 1

- 과목: 딥러닝
- 원본: [강의 PDF](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf) · 38쪽
- 작성 방식: PDF 기반 핵심 정리 + 전체 페이지 변환

## 핵심 정리

AlexNet은 5개 합성곱층과 3개 완전연결층을 사용한 심층 CNN이다. ReLU, 데이터 증강, 드롭아웃 등의 학습 기법도 활용했다.

드롭아웃은 학습 중 일부 활성값을 제외하여 과적합을 줄이는 데 활용하는 기법이다.

## 복습 질문

1. 강의에서 소개한 AlexNet의 구성으로 적절한 것은?
2. 다음 설명은 옳은가? AlexNet에서 사용한 드롭아웃은 모델 학습과 관련된 기법이다.

<details>
<summary>정답과 해설</summary>

1. **합성곱층 5개와 완전연결층 3개** AlexNet은 5개 합성곱층과 3개 완전연결층을 사용한 심층 CNN이다. ReLU, 데이터 증강, 드롭아웃 등의 학습 기법도 활용했다.
2. **O** 드롭아웃은 학습 중 일부 활성값을 제외하여 과적합을 줄이는 데 활용하는 기법이다.

</details>

## PDF 전체 강의 내용

아래는 원본의 모든 페이지를 순서대로 옮긴 자료입니다. 페이지별 이미지는 수식·도표·코드의 배치를 보존합니다. 변환 텍스트는 OCR 인식 결과로 오탈자, 수식·표의 순서 오류가 있을 수 있습니다. 정확한 표기와 시각 정보는 각 페이지 이미지 또는 PDF를 확인하세요.

원본 PDF와 페이지 이미지는 `materials/` 아래에 있어 Git 추적에서 제외됩니다.

### PDF 1쪽

[원본 PDF 1쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=1)

<details>
<summary>1쪽 원본 이미지</summary>

![딥러닝 8강 PDF 1쪽](materials/lecture-pages/lecture-08/page-001.jpg)

</details>

```text
08
강
딥러닝
심층 합성급 신경망(1)
한국방송통신대학교에듀테크학과 우호성 교수
난 한국방송통신대학교
geep
learning
```

### PDF 2쪽

[원본 PDF 2쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=2)

<details>
<summary>2쪽 원본 이미지</summary>

![딥러닝 8강 PDF 2쪽](materials/lecture-pages/lecture-08/page-002.jpg)

</details>

```text
학습목차
AlexNlet 모델의 구성 및 특징
AlexNet 모델의 구현
VGGNet 모델의 구성 및 특징
VGGNet 모델의 구현
난 한국방송통신대학교
deep
learning
```

### PDF 3쪽

[원본 PDF 3쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=3)

<details>
<summary>3쪽 원본 이미지</summary>

![딥러닝 8강 PDF 3쪽](materials/lecture-pages/lecture-08/page-003.jpg)

</details>

```text
01
AlexNet 모델의
구성 및 특징
산 한국방송통신대학교
geep
learning
```

### PDF 4쪽

[원본 PDF 4쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=4)

<details>
<summary>4쪽 원본 이미지</summary>

![딥러닝 8강 PDF 4쪽](materials/lecture-pages/lecture-08/page-004.jpg)

</details>

```text
딥러닝
C8 심층합성곱신경망(1)
1.ILSVRG
D ILSVRC(mageNet Large Soale Visual Recognition Challenge)
- ILSVRC는 이미지인식(분류) 경진대회로,
2010년부터 2017년까지 개최
100%
- 2010년과 2011년도 우승 모델은 전통적인
90%
컴퓨터비전 기법사용
80%
IMAGENET
Accuracy Rate
•Traditional CVe Doop Loarning
[1!
70%
✓ 정확도약 70~75%
60%
!
•
• 2012년에서 2015년의 우승 모델은 딥러닝
50%
사용
40%
8
i
30%
✓ 정확도약85~95%
20%
10%
0%
2010 2011 2012 2013 2014 2015
산 한국방송통신대학교
```

### PDF 5쪽

[원본 PDF 5쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=5)

<details>
<summary>5쪽 원본 이미지</summary>

![딥러닝 8강 PDF 5쪽](materials/lecture-pages/lecture-08/page-005.jpg)

</details>

```text
딥러닝
C8 심층합성곱신경망(1)
1.ILSVRC
D ILSVRC(ImageNet Large Scale Visual Recognition Challenge)
• 2012년에 우승을 차지한 Alexnet은 에러율 16.4% 달성
• 2위 모델과는 10% 이상의압도적인성능으로 1위 달성
ILSVRC 연도별 우승 알고리즘 분류 에러율 변화
28.0% (전통적 방식의 한계)
핵심 요약
• 2012 (AlexNet): 딥러닝 최초 도입, 에러울
폭발적 감소 (26%-> 16%)
304
25
28.0%
(전통적 방식의
20-
한계)
15
10
5
26.0%
16.0%
> 딥러닝(CNN)의
최초 등장, 혁명의 시작
12.0%
7.0%
3.6%
인간의 능력(5%)
최초 추월
연도
• 사람의 인지 능력 (5.0%)
2010
NEC-UIUC
2011
XRCE
3.0%
2.3%
(분류
성능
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

### PDF 6쪽

[원본 PDF 6쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=6)

<details>
<summary>6쪽 원본 이미지</summary>

![딥러닝 8강 PDF 6쪽](materials/lecture-pages/lecture-08/page-006.jpg)

</details>

```text
딥러닝
C8 심층합성곱신경망(1)
2. AlexNet의 구조
0 AlexNet이란?
• 논문에서는 224x224로 표기, 실제로는 227x227 사용
• 5개의 합성곱 층과 3개의 완전연결층으로 구성
• 2개의 GPU로연산을 처리할 수 있는 병렬적인 구조로 설계
• ReLU,LRN,Overlapping Pooling, Data Augmentation, Dropout 적용
• 마지막 층에서는 1,000개의 클래스를 분류하기 위해 소프트맥스 사용
192
192
128
128
V!
denser
55
192
192
224
tride
Max
pooling
128
128 Max
pooling
2048
2048
Max
pooling
한국방송통신대학교
```

### PDF 7쪽

[원본 PDF 7쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=7)

<details>
<summary>7쪽 원본 이미지</summary>

![딥러닝 8강 PDF 7쪽](materials/lecture-pages/lecture-08/page-007.jpg)

</details>

```text
딥러닝
C8 심층합성곱신경망(1)
2. AlexNet의 구조
• AlexNet 모델의 세부 내용
층
INPUT
c1
C2
C3
¢4
C5
F6
F7
F8
(OUTPUT)
종류
입력
합성곱
최대풀링
합성곱
최대풀링
합성곱
합성곱
합성곱
최대풀링
완전연결
완전연결
완전연결
특징 맵
3(RGB)
96
96
256
256
384
384
256
256
..
-
크기
혹은 개수
227x227
55x55
27×27
27x27
13X13
13x13
13X13
13×13
6X6
4096개
4096개
1000개
한국방송통신대학교
필터
크기
-
11×11
3×3
5x5
3×3
3×3
3X3
3×3
3X3
-
-
-
스트라이드
-
4
2
1
2
1
1
1
2
-
-
-
제로패딩
-
-
-
2
1
1
1
-
-
-
활성 함수
-
ReLU
-
ReLU
ReLU
ReLU
ReLU
-
ReLU
ReLU
Softmax
```

### PDF 8쪽

[원본 PDF 8쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=8)

<details>
<summary>8쪽 원본 이미지</summary>

![딥러닝 8강 PDF 8쪽](materials/lecture-pages/lecture-08/page-008.jpg)

</details>

```text
딥러닝
08 심층합성곱신경망(1)
3. AlexNet의 특징
0 ReLU Nonlinearity
• ReLV가나오기전에 Tanh 또는 Sigmoid 사용
• 연구진은 Tanh보다 ReLU를 사용하는 것이학습속도 측면에서 훨씬 빠를 뿐더러,
Relu를 사용하지 않았다면 AlexNet을 학습하지 못했을 것이라고 발표함
=>에러율 25% 이하, 학습시간 6배 단축
ReLU
0.75
Training error rate
0.5
0.25-
서
아이
5
10
15
2
20
Epochs
25
30
35
40
한국방송통신대학교
```

### PDF 9쪽

[원본 PDF 9쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=9)

<details>
<summary>9쪽 원본 이미지</summary>

![딥러닝 8강 PDF 9쪽](materials/lecture-pages/lecture-08/page-009.jpg)

</details>

```text
딥러닝
08 심층합성곱신경망(1)
3. AlexNet의 특징
a Troining on Multiple GPUs
• 기존에 CPU로학습하였다면 50-60일이 걸리는 작업을
• 2개의 GPU를 이용한 병렬처리 기법으로학습시간을 획기적단축
- GTX580 3GBGPU를 사용하여 5-6일이소요
192
2048
Idense
13
dense
Idense
-
000
192
192
224
Stridel
0f 4
Max
pooling
128
128 Max
pooling
2048
2048
Max
pooling
한국방송통신대학교
```

### PDF 10쪽

[원본 PDF 10쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=10)

<details>
<summary>10쪽 원본 이미지</summary>

![딥러닝 8강 PDF 10쪽](materials/lecture-pages/lecture-08/page-010.jpg)

</details>

```text
딥러닝
C8 심층합성곱신경망(1)
3. AlexNet의 특징
• LRNLocal Response Normalzottion)
• LRN은 AlexNet에서 처음 도입, 현재는 배치 정규화로 대체되어
잘 사용하지 않는 정규화기법
• LRN은 특정 위치의 픽셀값이 높을 때, 인접한 픽셀에 영향을 주는 것을
방지하고자 다른 특징 맵의 동일 위치에 있는 값을 통해 정규화하는 방법
Tth kertel
06.3;3)
tr the position: 0p)
Ipme Froture Mar
At the position: (8.3)
b(6,X3)
At the position: (8.39
kta
j=max(0,i-m/2)
ReLt: max(0.x)
Spatial Comelution
Local Receptive Fiett
Sammation of the
Squares of
Output of ReL.U
Ougut of Local Reyonse Normalication
Quipat of Sputial Com
Fire Adince Com Kermels
한국방송통신대학교
Outpur of ReL.U
```

### PDF 11쪽

[원본 PDF 11쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=11)

<details>
<summary>11쪽 원본 이미지</summary>

![딥러닝 8강 PDF 11쪽](materials/lecture-pages/lecture-08/page-011.jpg)

</details>

```text
딥러닝
08 심층합성곱신경망(1)
3. AlexNet의 특징
a LRN과 Botch Nonmalizotion
비교 항복
LRN
정규화 대상 단일 데이터(이미지 1장) 내의 인접
범위
채널들
핵심 아이디어 강한 자극이 주변을 억제)
학습 파라미터
없음
배치 크기
배치 크기가 바뀌어도 연산 결과가
영향
같음
현재 활용도
거의 사용되지 않음
(AlexNet 등 과거 모델)
한국방송통신대학교
Batch Normalization
미니배치 전체(데이터 여러 장)의
동일 채널
내부 공변량 변화 방지
(입력 데이터 분포 안정화)
있음
배치 크기에 따라 평균 분산이
달라지므로 영향이 큼
대부분의 최신 CNN/DNN 모델에서
필수적으로 사용
```

### PDF 12쪽

[원본 PDF 12쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=12)

<details>
<summary>12쪽 원본 이미지</summary>

![딥러닝 8강 PDF 12쪽](materials/lecture-pages/lecture-08/page-012.jpg)

</details>

```text
딥러닝
08 심층합성곱신경망(1)
3. AlexNet의 특징
a Overlapping MaxPooling
• 오버래핑 최대풀링은 이전 풀링 영역과 겹치는 부분을 포함하여 풀링을
수행하는 방법
33오버래핑최대풀링을스트라이드2로수행
1
3
5
4
5
9
4
1
4
9
4
4
9
3
2
0
1
5
4
6
5
2
4
6
Stride 1
2 X 2 max pooling
한국방송통신대학교
```

### PDF 13쪽

[원본 PDF 13쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=13)

<details>
<summary>13쪽 원본 이미지</summary>

![딥러닝 8강 PDF 13쪽](materials/lecture-pages/lecture-08/page-013.jpg)

</details>

```text
딥러닝
C8 심층합성곱신경망(1)
4. Reducing Overfitting
0 Dota Augmentorion-Mirroring
• ILSVRC-2010에서 활용된 이미지는 256x256 컬러이미지로 1,000개의
다양한카테고리로 구성
• 좌우반전을적용하여이미지양을2배로증가
Mirror Image
한국방송통신대학교
```

### PDF 14쪽

[원본 PDF 14쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=14)

<details>
<summary>14쪽 원본 이미지</summary>

![딥러닝 8강 PDF 14쪽](materials/lecture-pages/lecture-08/page-014.jpg)

</details>

```text
딥러닝
08 심층합성곱신경망(1)
4. Reducing Overfitting
• Dota Augmentotion-Random Crops
• 이미지를 임의로 자르면 이미지들을 추가로생성할 수 있음
• 256x256 이미지의 일부를 227227로잘라내는 '크롬(crop)' 적용
• 크롭을 통해 데이터 크기를 2,048배증가
• 논문에서는 224224로 표기, 실제로는 227x227 사용
Random Crops
256
227
227
한국방송통신대학교
```

### PDF 15쪽

[원본 PDF 15쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=15)

<details>
<summary>15쪽 원본 이미지</summary>

![딥러닝 8강 PDF 15쪽](materials/lecture-pages/lecture-08/page-015.jpg)

</details>

```text
딥러닝
08 심층합성곱신경망(1)
4. Reducing Overfitting
0 Dota Augmentorion-PCA Color Augmentotion
• PCA Color Augmentation는 PCA(주성분분석)을 통해 이미지의 특성은
유지하고 RGB컬러값을 이동 및 변경하는 것
• 이미지의채널별분산 활용
Red
Original Image
Fancy PCA
250-
500
750
1000
1250
1500
1750-
500
1000
250-
500
750
1000
1250
1500-
1750-
0
Random Augmentation
0
250
500
750
1000
1250
1500
1750
500
1000
500
1000
한국방송통신대학교
```

### PDF 16쪽

[원본 PDF 16쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=16)

<details>
<summary>16쪽 원본 이미지</summary>

![딥러닝 8강 PDF 16쪽](materials/lecture-pages/lecture-08/page-016.jpg)

</details>

```text
딥러닝
C8 심층합성곱신경망(1)
4. Reducing Overfitting
1 Dropout
• 2012년 튼에 의해 소개된 Dropout 기술 적용
- Dropout은은닉층 노드의 일부 연결을생략하는 기술
O
한국방송통신대학교
```

### PDF 17쪽

[원본 PDF 17쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=17)

<details>
<summary>17쪽 원본 이미지</summary>

![딥러닝 8강 PDF 17쪽](materials/lecture-pages/lecture-08/page-017.jpg)

</details>

```text
02
AlexNet 모델의 구현
난 한국방송통신대학교
geep
learning
```

### PDF 18쪽

[원본 PDF 18쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=18)

<details>
<summary>18쪽 원본 이미지</summary>

![딥러닝 8강 PDF 18쪽](materials/lecture-pages/lecture-08/page-018.jpg)

</details>

```text
딥러닝
08
심층합성곱신경망(1)
1. AlexNet
AlexNet 개념도
pooling
0f 4
3
48
한국방송통신대학교
```

### PDF 19쪽

[원본 PDF 19쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=19)

<details>
<summary>19쪽 원본 이미지</summary>

![딥러닝 8강 PDF 19쪽](materials/lecture-pages/lecture-08/page-019.jpg)

</details>

```text
딥러닝
C8 심층합성곱신경망(1)
2. AlexNet의 구현
0 패키지 불러오기
1
2
5
from tensorflow import keras
from keras.models import Sequential, Model
from keras.layers import Dense, Flatten, Conv2D, BatchNormalization
from keras.datasets import Cifar 10
from keras.utils import to_categorical
• keras의 models, layers에서는 딥러닝 모델을 만들기 위한 클래스들을
import
difar10에서데이터셋을로드
• 데이터를 처리하기 위한함수인np_utils를 import
한국방송통신대학교
```

### PDF 20쪽

[원본 PDF 20쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=20)

<details>
<summary>20쪽 원본 이미지</summary>

![딥러닝 8강 PDF 20쪽](materials/lecture-pages/lecture-08/page-020.jpg)

</details>

```text
딥러닝
C8 심층합성곱신경망(1)
2. AlexNet의 구현
• 데이터준비 및 전처리하기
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
(X_train, y_train), (x_test, y_test) = keras.datasets.cifar10. oad_datal
airplane
×_train = x_train.astype(filoat32)
×_test =×_test.astype('float32')
×_train = x_train / 255.0
×_test=x_test / 255.0
y_train = to_categorically_train, 10)
y_test = to_categorically_test, 10)
automobile
bird
cat
deer
dog
trog
horse
ship
trUCK
-CIFAR-10데이터다운로드 및데이터셋구분
• 데이터타입을 float32로 변환후 255로정규화
• np_utis,to categorical()은 주어진 데이터를 One-hot Encoding
방식으로변환
한국방송통신대학교
```

### PDF 21쪽

[원본 PDF 21쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=21)

<details>
<summary>21쪽 원본 이미지</summary>

![딥러닝 8강 PDF 21쪽](materials/lecture-pages/lecture-08/page-021.jpg)

</details>

```text
딥러닝
C8 심층합성곱신경망(1)
2. AlexNet의 구현
모델 정의하기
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
model = keras.models.Sequential([
# Resizing pre-processing is done here
keras.layers.Resizing(227, 227, interpolation="bilinear", input
_Shape=x_train.shape[1:]),
# 1st-Layer
keras.layers.Conv2D(filters=96, kernel_size=(11,11), strides=(4,4), activation='relu, input_shape=(227,227)),
keras.layers.BatchNormalization0,
keras.layers.MaxPool2D (pool_size=(3,3), strides=(2,2)),
# 2nd-Layer
keras.layers.Conv2D(fiters=256, kernel_size=(5,5), strides=(2,2), activation='relu', padding="same"),
keras.layers.BatchNormalization0,
keras.layers.MaxPool2D (pool_Size=(3,3), strides=(2,2)),
한국방송통신대학교
```

### PDF 22쪽

[원본 PDF 22쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=22)

<details>
<summary>22쪽 원본 이미지</summary>

![딥러닝 8강 PDF 22쪽](materials/lecture-pages/lecture-08/page-022.jpg)

</details>

```text
딥러닝
C8 심층합성곱신경망(1)
2. AlexNet의 구현
0 모델 정의하기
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
18
한국방송통신대학교
# 3rd-Layer
keras.layers.Conv2D(filters=384, kernel_size=(3,3), strides=(1, 1), activation=relu', padding="same"),
keras.layers.BatchNormalization0,
# 4rd-Layer
keras.layers.Conv2D(filters=384, kernel_size=(3,3), strides=(1, 1), activation='relu', padding="same"),
keras.layers.BatchNormalization0.
# 5rd-Layer
keras.layers.Conv2D(filters=256, kernel_size=(3,3), strides=(1, 1), activation=relu', padding="same"),
keras.layers.BatchNormalization0,
keras.layers.MaxPool2D(pool_Size=(3,3), strides=(2,2)),
#F6, F7, F8
keras.layers.Flatten(),
keras.layers.Dense(4096, activation='relu'),
keras.layers.Dropout(0.5),
keras.layers.Dense(4096, activation=relu).
keras.layers.Dropout(0.5),
keras.layers.Dense(10, activation='softmax')
```

### PDF 23쪽

[원본 PDF 23쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=23)

<details>
<summary>23쪽 원본 이미지</summary>

![딥러닝 8강 PDF 23쪽](materials/lecture-pages/lecture-08/page-023.jpg)

</details>

```text
딥러닝
C8 심층합성곱신경망(1)
2. AlexNet의 구현
0 학습하기
1
model.compile(optimizer='adam', loss='categorical」
_crossentropy', metrics=['accuracy'])
2 model.fit(x_train, y_train, epochs=10, verbose=1)
• 생성된 모델에 categoricalcrossentropy 손실 함수, adam 옵티마이저,
정확도지표를 설정
• 학습은 10번 에포크 동안진행, verbose= 1은학습 과정의 로그를 출력
정확도 확인하기
score = model.evaluate(x_test, y_test)
2
print('테스트 정확도 :, score[1])
• xtest와y_test 데이터를 사용하여 모델을 평가하고,정확도 출력
한국방송통신대학교
```

### PDF 24쪽

[원본 PDF 24쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=24)

<details>
<summary>24쪽 원본 이미지</summary>

![딥러닝 8강 PDF 24쪽](materials/lecture-pages/lecture-08/page-024.jpg)

</details>

```text
03
VGGNet 모델의
구성 및 특징
한국방송통신대학교
geep
learning
```

### PDF 25쪽

[원본 PDF 25쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=25)

<details>
<summary>25쪽 원본 이미지</summary>

![딥러닝 8강 PDF 25쪽](materials/lecture-pages/lecture-08/page-025.jpg)

</details>

```text
딥러닝
C8 심층합성곱신경망(1)
1. VGGNet의 구조
• VGGNet이란?
• VGGNet은 2014년에 옥스퍼드 대학의 Visual
Geometry Group(VGG) 연구소에서 개발된 모델로,
ILSVRC-2014대회에서 준우승차지
• VGGNet은 다양한층으로 구성된 모델이 있으며,
가중치를 포함하는 층수를 모델명에 붙여 불리움
예) VGGNet 16D), VGGNet 19E
• 합성곱층인 coNV00-는 필터의 크기00)와필터의
수(Y)를의미
한국방송통신대학교
A
TI weight
layers
conv3-64
conV3-128
cOnV3-256
conv3-256
conv3-512
conv3-512
conV3-512
conv3-512
A-LRN
1l weight
layers
conv3-64
LRN
conV3-128
conv3-256
conv3-256
cOnV3-512
conv3-512
cOnV3-312
conv3-512
ConvNet Configuration
B
13 weight
16 weight
layers
layers
input (224 x 224 RGB image)
conv3-64
conv3-64
conV3-64
conv3-64
maxpool
conv3-128
conv3-128
conv3-128
conv3-128
maxpool
ConV3-256
COnV3-256
COnV3-256
conv3-256
conv1-256
D
16 wcight
layers
maxpool
cOnv3-512
COnV3-512
conv3-512
conv3-512
conv1-512
maxpool
conV3-512
conV3-512
conv3-512
conv3-512
conv1-512
maxpool
FC-4096
FC-4096
FC-1000
soft-max
conv3-64
conV3-64
ConV3-128
conv3-128
ConV3-256
conv3-256
conV3-256
conv3-512
conv3-512
conv3-512
conv3-512
conv3-512
conv3-512
19 weigh
layers
ConV3-64
conv3-64
conv3-128
COnV3-128
COnV3-256
conv3-256
conv3-256
conv3-256
conv3-512
cOnv3-512
conv3-512
conv3-512
conv3-512
conv3-512
Conv3-512
conv3_512
```

### PDF 26쪽

[원본 PDF 26쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=26)

<details>
<summary>26쪽 원본 이미지</summary>

![딥러닝 8강 PDF 26쪽](materials/lecture-pages/lecture-08/page-026.jpg)

</details>

```text
딥러닝
C8 심층합성곱신경망(1)
1. VGGNet의 구조
0 VGGNet이란?
• VGG연구팀은 AlexNet에서 사용하였던, LRN에
대해 A 구조와 A-LRN 모델의성능을 비교함으로,
정확도 향상에 큰 효과가없다고 밝힘
• 더 깊은 층을 활용하는 B,C,D,E 구조에는 LRN을
적용하지 않음
• 11층, 13층, 16층, 19층으로 깊어지면서에러율이
감소하는 것을 확인함
산 한국방송통신대학교
A
TI weight
layers
conv3-64
conV3-128
COnV3-256
conv3-256
conv3-512
conv3-512
conv3-512
conv3-512
A-LRN
11 weight
layers
conv3-64
LRN
conV3-128
conv3-256
conV3-256
cOnV3-512
conv3-512
cOnV3-312
conv3-512
ConvNet Configuration
B
13 weight
16 weight
layers
layers
input (224 x 224 RGB image)
conv3-64
conv3-64
conV3-64
conv3-64
maxpool
conv3-128
conv3-128
conv3-128
conv3-128
maxpool
ConV3-256
COnV3-256
COnV3-256
conv3-256
conv1-256
D
16 wcight
layers
maxpool
cOnv3-512
COnV3-512
conv3-512
conv3-512
conv1-512
maxpool
conV3-512
conV3-512
conv3-512
conv3-512
conv1-512
maxpool
FC-4096
FC-4096
FC-1000
soft-max
conv3-64
conV3-64
ConV3-128
conv3-128
ConV3-256
conv3-256
conV3-256
conv3-512
conv3-512
conv3-512
conv3-512
conv3-512
conv3-512
19 weigh
layers
ConV3-64
conv3-64
conv3-128
COnV3-128
COnV3-256
conv3-256
conv3-256
conv3-256
conv3-512
cOnv3-512
conv3-512
conv3-512
conv3-512
conv3-512
Conv3-512
conv3_512
```

### PDF 27쪽

[원본 PDF 27쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=27)

<details>
<summary>27쪽 원본 이미지</summary>

![딥러닝 8강 PDF 27쪽](materials/lecture-pages/lecture-08/page-027.jpg)

</details>

```text
딥러닝
C8 심층합성곱신경망(1)
1. VGGNet의 구조
• VGGNet16(D) 개념도
• VGGNet에 적용된 입력 데이터의 크기는 224x224x3
• 합성곱 층에서 패딩은 same(1), 스트라이드는 1로 설정
• 모든 최대 풀링의 크기는 2x2, 스트라이드는 2로, 이미지의 크기가
1/4로 줄어들게 됨
224x224×3
224×224×64
112×112x128
56×56×256
7 28×28×512
14x14×512
7×7×512
T convolution + ReLU
71 max pooling
니 fully connected+ReLU
미 softmax
한국방송통신대학교
```

### PDF 28쪽

[원본 PDF 28쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=28)

<details>
<summary>28쪽 원본 이미지</summary>

![딥러닝 8강 PDF 28쪽](materials/lecture-pages/lecture-08/page-028.jpg)

</details>

```text
딥러닝
C8 심층합성곱신경망(1)
2. VGGNet의 특징
• VGGNet16 모델은 3X3 크기의 필터(Conv3)만 사용
• 10x10데이터에 7x7 필터를 적용할 경우한번의합성곱연산으로
4x4의 특징맵을만들게 됨.즉, 49개(7x7)의 가중치를갖음
• 가중치가 적다는 것은 연산량감소로 인해 학습의 속도 향상 및
메모리 사용량이 줄어들게 됨
산 한국방송통신대학교
7x7 Fiter
```

### PDF 29쪽

[원본 PDF 29쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=29)

<details>
<summary>29쪽 원본 이미지</summary>

![딥러닝 8강 PDF 29쪽](materials/lecture-pages/lecture-08/page-029.jpg)

</details>

```text
딥러닝
C8 심층합성곱신경망(1)
2. VGGNet의 특징
• VGGNet16 모델은 3X3 크기의 필터(Conv3)만 사용
• 10x10데이터에 3x3필터를 적용할 경우 세 번의합성곱 연산을 통해
4x4 특징맵을 만들게 됨. 즉, 27개(3x33)의 가중치를 갖음
3x3 Filter
한국방송통신대학교
```

### PDF 30쪽

[원본 PDF 30쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=30)

<details>
<summary>30쪽 원본 이미지</summary>

![딥러닝 8강 PDF 30쪽](materials/lecture-pages/lecture-08/page-030.jpg)

</details>

```text
04
VGGNet 모델의 구현
난 한국방송통신대학교
geep
learning
```

### PDF 31쪽

[원본 PDF 31쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=31)

<details>
<summary>31쪽 원본 이미지</summary>

![딥러닝 8강 PDF 31쪽](materials/lecture-pages/lecture-08/page-031.jpg)

</details>

```text
딥러닝
08
심층합성곱신경망(1)
1. VGGNet16
VGGNet16 개념도
224×224×3
224×224×64
112×112×128
56x56x256
28×28×512
114×14×512
7×7×512
1×1×4096
1x1x1000
convolution + ReLU
max pooling
fully connected + ReLU
softmax
한국방송통신대학교
```

### PDF 32쪽

[원본 PDF 32쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=32)

<details>
<summary>32쪽 원본 이미지</summary>

![딥러닝 8강 PDF 32쪽](materials/lecture-pages/lecture-08/page-032.jpg)

</details>

```text
딥러닝
C8 심층합성곱신경망(1)
2. VGGNet16의 구현
0 패키지 불러오기
1
2
3
4
5
from tensorflow import keras
from keras import layers, Input
from keras.datasets import cifar 10
import cv2
import numpy as np
• keras의 models, layers에서는 딥러닝 모델을 만들기 위한 클래스들을
import
• aifar 10에서 데이터셋을 로드
• keras의 Input은 모델의 입력을 정의하기 위한 기능을 제공
• 2는 OpenCV 라이브러리를 사용하여 이미지데이터처리
• numpy는 수치 계산을 위해 사용
한국방송통신대학교
```

### PDF 33쪽

[원본 PDF 33쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=33)

<details>
<summary>33쪽 원본 이미지</summary>

![딥러닝 8강 PDF 33쪽](materials/lecture-pages/lecture-08/page-033.jpg)

</details>

```text
딥러닝
C8 심층합성곱신경망(1)
2. VGGNet16의 구현
• 데이터준비 및 전처리하기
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
def load_cifar 10_data(img_rows, img_cols):
(×_train, y_train), (x_test, y_test) = cifar 10.load_datal)
x_train = X_trainL0:2000, :, :, :]
y_train = y_trainL0:2000]
×_test= x_test[0:500, :, :, :]
y_test = y_testl0:500]
x_train = np.array([cv2.resize(img, img_rows, img_cols)) for img in X_trainl:, :, :, :]])
x_test= np.array[[cv2.resizelimg, (img_rows, img_cols)] for img in x_test[:, : :,:]])
x_train = x_train.astype(float32)
×_test = x_test.astype(float32)
×_train = x_train / 255.0
X_test = x_test / 255.0
return x_train, y_train, x_test, y_test
x_train, y_train, x_test, y_test = load_cifar10_data(224, 224)
img_input = Input(shape=(224, 224, 3))
한국방송통신대학교
```

### PDF 34쪽

[원본 PDF 34쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=34)

<details>
<summary>34쪽 원본 이미지</summary>

![딥러닝 8강 PDF 34쪽](materials/lecture-pages/lecture-08/page-034.jpg)

</details>

```text
딥러닝
C8 심층합성곱신경망(1)
2. VGGNet16의 구현
0 모델 정의하기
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
18
VGG16 = layers.Conv2D(64, (3, 3), activation='relu', padding='same)(img_input)
VGG16 = layers.Conv2D(64, (3, 3),activation='relu', padding='same)(VGG16)
VGG 16 = layers.MaxPooling2D((2, 2), strides=(2, 2)](VGG16)
VGG 16= layers.Conv2D(128, (3, 3),activation='relu', padding='same)(VGG 16)
VGG16 = layers.Conv2D(128, (3, 3), activation='relu', padding='same')(VGG16)
VGG16 = layers.MaxPooling2D((2, 2), strides=(2, 2))(VGG16)
VGG16 = layers.Conv2D(256, (3, 3), activation=relu', padding='same)(VGG 16)
VGG16 =layers.Conv2D(256, (3, 3), activation=relu', padding='same)(VGG 16)
VGG 16= layers.Conv2D(256, (3, 3), activation=relu', padding='same')(VGG16)
VGG16 = layers.MaxPooling2D((2, 2), strides=(2, 2))(VGG 16)
VGG 16= layers.Conv2D(512, (3, 3), activation='relu', padding='same)(VGG 16)
VGG 16= layers.Conv2D(512, (3, 3), activation='relu', padding='same')(VGG16)
VGG16 = layers.Conv2D(512, (3, 3), activation='relu', padding='same)(VGG16)
VGG16 = layers.MaxPooling2D((2, 2), strides=(2, 2))(VGG16)
VGG16 = layers.Conv2D(512, (3, 3), activation='relu , padding='same)(VGG16)
VGG16 =layers.Conv2D(512, (3, 3), activation= relu', padding='same)[VGG16)
VGG16 = layers.Conv2D(512, (3, 3), activation='relu', padding='same)(VGG16)
VGG16 = layers.MaxPooling2D((2, 2), strides=(2, 2))(VGG16)
한국방송통신대학교
D
16 weight layer
input(224x224 RGB Image)
conv3-64
conv3-64
maxpool
conv3-128
conv3-128
maxpoo
conv3-256
conv3-256
conv3-256
maxpoo
conv3-512
conv3-512
conv3-512
maxpool
conv3-512
conv3-512
conv3-512
maxpool
FC-4096
FC-4096
FC-10(org = 1000)
softmax
```

### PDF 35쪽

[원본 PDF 35쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=35)

<details>
<summary>35쪽 원본 이미지</summary>

![딥러닝 8강 PDF 35쪽](materials/lecture-pages/lecture-08/page-035.jpg)

</details>

```text
딥러닝
C8 심층합성곱신경망(1)
2. VGGNet16의 구현
• 모델 정의하기
1
2
3
4
5
VGG16 = layers.FlattenO(VGG16)
VGG16 = layers.Dense(4096, activation='relu)(VGG16)
VGG16 = layers.Dense(4096, activation='relu)(VGG16)
VGG16 = layers.Dense(10, activation='softmax)(VGG16)
model = keras.Model(inputs=img_input, outputs=VGG16)
• 64, 128,256, 512필터를 갖는 Conv2D()와
MaxPodling2D0), Flatten(), Dense)로 구성
- layers.Conv2DX, (3,3), activation=irelui,
paddling-'same)
• MaxPodling2D(2,2), strides-(2,2)
한국방송통신대학교
D
16 weight layer
input(224x224 RGB Image)
conv3-64
conv3-64
maxpool
conv3-128
conv3-128
maxpool
conv3-256
conv3-256
conv3-256
maxpool
conv3-512
conv3-512
conv3-512
maxpool
conv3-512
conv3-512
conv3-512
maxpool
FC-4096
FC-4096
FC-10(Org= 1000)
softmax
```

### PDF 36쪽

[원본 PDF 36쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=36)

<details>
<summary>36쪽 원본 이미지</summary>

![딥러닝 8강 PDF 36쪽](materials/lecture-pages/lecture-08/page-036.jpg)

</details>

```text
딥러닝
08
심층합성곱신경망(1)
2. VGGNet16의 구현
0 학습하기
1
2
model.compile(optimizer='adam', loss='sparse_categorical_crossentropy, metrics='accuracy])
model.fit(x_train, y_train, epochs=10, verbose=1)
• 생성된 모델에 sparse categoricalarossentropy 손실함수,
Adam 옵티마이저, 정확도지표를 설정
• 학습은 10번 에포크 동안진행, verbose= 1은학습 과정의 로그를 출력
정확도 확인하기
1
2
score = model.evaluate(x_test, y_test)
print('테스트 정확도 :, score[1])
• x test와y_test 데이터를 사용하여 모델을 평가하고,정확도 출력
한국방송통신대학교
```

### PDF 37쪽

[원본 PDF 37쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=37)

<details>
<summary>37쪽 원본 이미지</summary>

![딥러닝 8강 PDF 37쪽](materials/lecture-pages/lecture-08/page-037.jpg)

</details>

```text
국정리하기
• AlexNet은 알렉스 크리체프스키,일리아서스케버,제프리턴이
개발하였으며, 2012년에 개최된 ILSVRC대회의 우승을 차지한 모델이다.
• 5개의합성곱 층과 3개의 완전연결증으로 구성된다.
• 마지막 층에서는 1,000개의레이블을 분류하기 위한활성함수로
소프트맥스를 사용하고 있다.
• 주요 특징은 2개의GPU로 연산을 처리할 수 있는 병렬적인 구조로
설계되었다는 점이다.
• VGGNet은 2014년에 옥스퍼드 대학의 Visual Geometry GrouptVGG)
연구소에서 개발된 모델로, ILSVRC-2014대회에서 준우승을 차지하였다.
• VGGNet은 높은 성능을 위해 작은 크기의 3x3필터와 최대 풀링을
사용하여, 모델의 층을 깊게 구성하였다.
한극방송통신대학교
```

### PDF 38쪽

[원본 PDF 38쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=38)

<details>
<summary>38쪽 원본 이미지</summary>

![딥러닝 8강 PDF 38쪽](materials/lecture-pages/lecture-08/page-038.jpg)

</details>

```text
09
강
다음시간안내
심층 합성곱 신경망 (2)
한국빙송통신대학교
geep
learning
```
