# 10강. 오토인코더와 GAN

- 과목: 딥러닝
- 원본: [강의 PDF](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf) · 39쪽
- 작성 방식: PDF 기반 핵심 정리 + 전체 페이지 변환

## 핵심 정리

인코더는 입력을 잠재 표현으로 바꾸고 디코더는 이를 복원한다. 재구성 오차를 줄이는 과정에서 데이터의 표현을 학습한다.

강의는 손실 압축의 성격을 설명한다. 재구성 목표가 있다고 해서 모든 정보가 완벽히 보존되는 것은 아니다.

## 복습 질문

1. 오토인코더의 기본 학습 목표는?
2. 다음 설명은 옳은가? 오토인코더의 압축 표현은 항상 입력 정보를 손실 없이 보존한다.

<details>
<summary>정답과 해설</summary>

1. **인코딩한 표현에서 입력을 복원하도록 재구성 오차를 줄인다.** 인코더는 입력을 잠재 표현으로 바꾸고 디코더는 이를 복원한다. 재구성 오차를 줄이는 과정에서 데이터의 표현을 학습한다.
2. **X** 강의는 손실 압축의 성격을 설명한다. 재구성 목표가 있다고 해서 모든 정보가 완벽히 보존되는 것은 아니다.

</details>

## PDF 전체 강의 내용

아래는 원본의 모든 페이지를 순서대로 옮긴 자료입니다. 페이지별 이미지는 수식·도표·코드의 배치를 보존합니다. 변환 텍스트는 OCR 인식 결과로 오탈자, 수식·표의 순서 오류가 있을 수 있습니다. 정확한 표기와 시각 정보는 각 페이지 이미지 또는 PDF를 확인하세요.

원본 PDF와 페이지 이미지는 `materials/` 아래에 있어 Git 추적에서 제외됩니다.

### PDF 1쪽

[원본 PDF 1쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=1)

<details>
<summary>1쪽 원본 이미지</summary>

![딥러닝 10강 PDF 1쪽](materials/lecture-pages/lecture-10/page-001.jpg)

</details>

```text
10
강
딥러닝
오토인코더와
적대적 생성 신경망
한국방송통신대학교에듀테크학과 우호성 교수
난 한국방송통신대학교
geep
learning
```

### PDF 2쪽

[원본 PDF 2쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=2)

<details>
<summary>2쪽 원본 이미지</summary>

![딥러닝 10강 PDF 2쪽](materials/lecture-pages/lecture-10/page-002.jpg)

</details>

```text
1
학습목차
오토인코더의이해
오토인코더의 구현
적대적생성신경망의이해
적대적생성 신경망의 구현
난 한국방송통신대학교
deep
learning
```

### PDF 3쪽

[원본 PDF 3쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=3)

<details>
<summary>3쪽 원본 이미지</summary>

![딥러닝 10강 PDF 3쪽](materials/lecture-pages/lecture-10/page-003.jpg)

</details>

```text
01
오토인코더의 이해
난 한국방송통신대학교
seep
learning
```

### PDF 4쪽

[원본 PDF 4쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=4)

<details>
<summary>4쪽 원본 이미지</summary>

![딥러닝 10강 PDF 4쪽](materials/lecture-pages/lecture-10/page-004.jpg)

</details>

```text
딥러닝
10 오토인코더와적대적생성신경망
1. 오토인코더의 구조
0 오토인코더란?
• 오토인코더는 입력 데이터를 인코딩시킨 후, 인코딩된 데이터를 다시 본래의
입력 데이터 형태로 디코딩시키는 비지도학습 형태의 신경망
• 입력과 출력증의 수가 동일하다는 것만 제외하면, 다층 퍼셉트론과
유사한 구조
입력
(원본 이미지)
잠재 벡터
출력
(재구성된 이미지)
인코더
디코더
-
✓ 인코더 : 입력 데이터를 저차원의 잠재 벡터로 압축
✓ 잠재 벡터 : 차원 압축의 결과물
✓ 디코더 : 저차원의 잠재 벡터를 입력 데이터와 유사하게 복원
한국방송통신대학교
```

### PDF 5쪽

[원본 PDF 5쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=5)

<details>
<summary>5쪽 원본 이미지</summary>

![딥러닝 10강 PDF 5쪽](materials/lecture-pages/lecture-10/page-005.jpg)

</details>

```text
딥러닝
10 오토인코더와적대적생성신경망
1. 오토인코더의 구조
• 오토인코더란?
• 입력데이터 x는 인코더 h()를 통과하면 압축된 잠재 벡터인 Z를 출력
2= h(x)
• 압축된 잠재벡터 2는 디코더 g()를 통해 값을 재구성
Y=g(2)= 9(h(X))
• 실제 값(X)과 재구성된 데이터인 예측값(y)의 제곱 오차의 평균을
손실함수로 사용하며, 손실 값을 최소화하는 방향으로 학습
MSELoSS =
산 한국방송통신대학교
```

### PDF 6쪽

[원본 PDF 6쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=6)

<details>
<summary>6쪽 원본 이미지</summary>

![딥러닝 10강 PDF 6쪽](materials/lecture-pages/lecture-10/page-006.jpg)

</details>

```text
딥러닝
10 오토인코더와적대적생성신경망
2. 오토인코더의 특징
• 데이터 압죽
• 데이터 압축은 원본 데이터를 더 작은 크기로 줄이고, 다시 복원할 수 있음을
의미
• 오토인코더는 손실(Lossy) 압축에 적용가능
• 오토인코더와 손실(Lossy) 압축을 사용하는 JPEG을 비교했을 때,
오토인코더를 사용한 성능이 우수하다는 연구 사례도 있음
Original
Data
Compressor
(encoder)
Compressed
(encoded)
data
Decompressor
(decoder)
한국방송통신대학교
```

### PDF 7쪽

[원본 PDF 7쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=7)

<details>
<summary>7쪽 원본 이미지</summary>

![딥러닝 10강 PDF 7쪽](materials/lecture-pages/lecture-10/page-007.jpg)

</details>

```text
딥러닝
10 오토인코더와적대적생성신경망
2. 오토인코더의 특징
0 데이터 시각화
• 고차원의 데이터를 저차원으로 변환함으로써 시각화가 가능
0.7
0.6
04-
0.3
0.2
0.1
(가) 2차원
(나) 3차원
난 한국방송통신대학교
```

### PDF 8쪽

[원본 PDF 8쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=8)

<details>
<summary>8쪽 원본 이미지</summary>

![딥러닝 10강 PDF 8쪽](materials/lecture-pages/lecture-10/page-008.jpg)

</details>

```text
딥러닝
10 오토인코더와적대적생성신경망
2. 오토인코더의 특징
• 고차원 데이터 문제인 차원의 저주를 방지
• 데이터의 차원이 높아질수록 데이터가 존재할 공간이 커지게 됨
• 차원의 저주는 고치원일수록 성능이 저하되는 현상으로, 데이터가
존재할 공간에 비해 데이터의 밀도가 낮아지는 문제를 의미
• 오토인코더는 특징의 개수를 줄임으로써 데이터의 차원을 축소할 수 있음
•
--•-•
다
1차원, 2차원, 3차원의 데이터 밀도
산 한국방송통신대학교
```

### PDF 9쪽

[원본 PDF 9쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=9)

<details>
<summary>9쪽 원본 이미지</summary>

![딥러닝 10강 PDF 9쪽](materials/lecture-pages/lecture-10/page-009.jpg)

</details>

```text
딥러닝
10 오토인코더와적대적생성신경망
2. 오토인코더의 특징
• 중요한 특징 추출
• 비지도 학습을 통해 중요한 특징이나 의미적으로 가까운 데이터를
찾을 수 있음
• 예를 들어, 숫자 이미지에 대해 매니폴드를 잘 찾았다고 가정하면,
숫자별(0-9) 회전, 두께, 크기 등의 특징들을 추출할 수 있음
rotation transformation of a bitmap image
4
4
4
manyold
local linear patches
tangent to the manifold
shrinking
transformation
4
raw input vector space
한국방송통신대학교
```

### PDF 10쪽

[원본 PDF 10쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=10)

<details>
<summary>10쪽 원본 이미지</summary>

![딥러닝 10강 PDF 10쪽](materials/lecture-pages/lecture-10/page-010.jpg)

</details>

```text
딥러닝
10 오토인코더와적대적생성신경망
2. 오토인코더의 특징
• 매니폴드
• 매니폴드는 고치원 공간에 내재한 저차원 공간
• 매니폴드 학습은 고차원 공간의 데이터를 잘 표현할 수 있는 저차원 공간으로
맵핑시키는 함수를 찾는 과정
2.5
2.0
1.5
1.0
0.5
0.0
-0.5
-1.0
0.5
1.0
1.5
2.0
2.5
3.0
3.5
4.0
한국방송통신대학교
```

### PDF 11쪽

[원본 PDF 11쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=11)

<details>
<summary>11쪽 원본 이미지</summary>

![딥러닝 10강 PDF 11쪽](materials/lecture-pages/lecture-10/page-011.jpg)

</details>

```text
딥러닝
10 오토인코더와적대적생성신경망
3. 오토인코더의 유형
0 기본 오토인코더
• 입력 데이터를 압축하고 재구성하는
가장 기본적인 오토인코더
- Stacked 오토인코더
• 특징 추출을 더욱 정교하게 수행하기
위해 여러 개의 층으로 구성된
오토인코더
난 한국방송통신대학교
인코더
인코더
잠재 백터
잠재 백터
디코더
•••••
```

### PDF 12쪽

[원본 PDF 12쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=12)

<details>
<summary>12쪽 원본 이미지</summary>

![딥러닝 10강 PDF 12쪽](materials/lecture-pages/lecture-10/page-012.jpg)

</details>

```text
딥러닝
10 오토인코더와적대적생성신경망
3. 오토인코더의 유형
• 노이즈 제거(Denoising) 오토인코더
• 입력 데이터에 노이즈를 추가한 후,
이를 제거하여 더 정확한 재구성을
만드는 오토인코더
0 변이형(Variotional) 오토인코더
• 입력 데이터의 잠재변수의 평균과
분산을 학습하고, 샘플링을 통해
데이터를 생성 및 복원
산 한국방송통신대학교
+노이즈
인코더
인코더
잠재 백터
Z
디코더
잠재 백터
디코더
```

### PDF 13쪽

[원본 PDF 13쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=13)

<details>
<summary>13쪽 원본 이미지</summary>

![딥러닝 10강 PDF 13쪽](materials/lecture-pages/lecture-10/page-013.jpg)

</details>

```text
딥러닝 10) 오토인코더와적대적생성신경망
3. 오토인코더의 유형
• 노이즈 제거 오토인코더(노이즈 삽입 부분의 예)
# generate corrupted MNIST images by adding noise with normal dist
# centered at 0.5 and std=0.5
noise = np.random.normal(10c=0.5, scale=0.5, size=x_train.shape)
x_train_noisy = x_train + noise
noise = np.random.normal(10c=0.5, Scale=0.5, size=x_test.shape)
x_test_noisy = x_test + noise
72104
14959
06901
59784
96654
실제 데이터
• 변이형 오토인코더(인코더 부분의 예)
Layer (type)
input_I (InputLayer)
conv2d (Conv2D)
conv2d_l (Conv20)
flatten (Flatten)
dense (Dense)
z_nean (Dense)
z_log_var (Dense)
Out put Shape
Param #
[(None, 28,
28, 1)1
(None, 14, 14, 32)
320
(None, 7, 7, 64)
18496
(None, 3136)
0
(None, 16)
50192
(None, 2)
34
(None, 2)
34
Connected to
[' input_1[0][01)
['conv2d[01 [01)
I'conv2d_1[01 101'1
['flatten[0][0)
['dense[0] (0)
['dense [0] [0')
인코딩
×2
x1
AE
한국방송통신대학교
72104
1y
959
0690
59734
26654
출력 데이터
노이즈 처리
데이터
인코딩
VAE
```

### PDF 14쪽

[원본 PDF 14쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=14)

<details>
<summary>14쪽 원본 이미지</summary>

![딥러닝 10강 PDF 14쪽](materials/lecture-pages/lecture-10/page-014.jpg)

</details>

```text
02
오토인코더의 구현
난 한국빙송통신대학교
geep
learning
```

### PDF 15쪽

[원본 PDF 15쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=15)

<details>
<summary>15쪽 원본 이미지</summary>

![딥러닝 10강 PDF 15쪽](materials/lecture-pages/lecture-10/page-015.jpg)

</details>

```text
딥러닝
10 오토인코더와적대적생성신경망
1. 오토인코더
• 오토인코더 개념도
• 인코더: 입력 데이터를 저차원의 잠재 벡터로 압축
•잠재 벡터:치원압축의 결과물
- 디코더 : 저치원의 잠재 벡터를 입력 데이터와 유사하게 복원
입력
(1차원)
출력
(1차원)
잠재 벡터
입력
(28×28)
출력
(28x28)
플래튼
형태변환
784
784
인코더
디코더
한국방송통신대학교
```

### PDF 16쪽

[원본 PDF 16쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=16)

<details>
<summary>16쪽 원본 이미지</summary>

![딥러닝 10강 PDF 16쪽](materials/lecture-pages/lecture-10/page-016.jpg)

</details>

```text
딥러닝 10 오토인코더와적대적생성신경망
2. 오토인코더의 구현
0 패키지 불러오기
1
2
3
4
5
import matplotlib.pyplot as plit
import tensorflow as tf
from keras.layers import Dense, Flatten, Reshape
from keras.datasets import mnist
from keras.models import Model
• 딥러닝 모델을 구성하기위해 사용되는 Dense,Flatten, Reshape를
Keraslayers에서 import
• Keras.datasets에서서는 손글씨 숫자이미지 데이터셋인 mnist를 제공
• Keras.models에는 다양한 Model 클래스가구현
- Matplotlb은 데이터 시각화를 위한 것이다.
한국방송통신대학교
```

### PDF 17쪽

[원본 PDF 17쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=17)

<details>
<summary>17쪽 원본 이미지</summary>

![딥러닝 10강 PDF 17쪽](materials/lecture-pages/lecture-10/page-017.jpg)

</details>

```text
딥러닝 10 오토인코더와적대적생성신경망
2. 오토인코더의 구현
• 데이터 준비 및 전처리하기
(x_train, _), (x_test, _ = mnist.load_datal)
2
3
4
X_train = X_train.astype('float32) / 255.
Xtest = X_test.astype('float32') / 255.
• 실습에서 사용할 MINIST 데이터셋을 다운로드하고,학습데이터셋과
테스트데이터셋으로구분
• 데이터의값을0~1의실수값이되도록 255로정규화
• 오토인코더는 비지도학습으로데이터셋의 레이블(범주)은
사용되지 않음
산 한국방송통신대학교
```

### PDF 18쪽

[원본 PDF 18쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=18)

<details>
<summary>18쪽 원본 이미지</summary>

![딥러닝 10강 PDF 18쪽](materials/lecture-pages/lecture-10/page-018.jpg)

</details>

```text
딥러닝
10 오토인코더와적대적생성신경망
2. 오토인코더의 구현
0 모델 클래스 정의하기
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
input_dim = 784 #28x28x1
latent_dim = 64
class Autoencoder(Model):
def _init_(self, latent_dim):
super(Autoencoder, self)._init_0
self. latent_dim = latent_dim
self.encoder = tf.keras.Sequential([Flatten(), Dense(latent_dim, activation='relu)])
selt.decoder = tt.keras.Sequential([Dense(input_dim, activation='sigmoid"), Reshape((28, 28)1)
def call(self, input_data):
encoded_data = self.encoder(input_data)
decoded_data = self.decoder(encoded_data)
return decoded data
• 입력된 데이터를 64차원의잠재 벡터로 압축하는 인코더와
잠재 공간에서 원본 이미지를 재구성하는 디코더로정의
한국방송통신대학교
```

### PDF 19쪽

[원본 PDF 19쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=19)

<details>
<summary>19쪽 원본 이미지</summary>

![딥러닝 10강 PDF 19쪽](materials/lecture-pages/lecture-10/page-019.jpg)

</details>

```text
딥러닝 10 오토인코더와적대적생성신경망
2. 오토인코더의 구현
0 학습하기
1
autoencoder = Autoencoder(latent_dim)
2
autoencoder.compile(optimizer='adam', loss='mean_squared_error)
3
autoencoder.fit(x_train, x_train, epochs=50,batch_size=256, shuffle=True,validation_data=(x_test, x_test))
• Autoencoder 클래스를 이용하여 모델을 생성
• latent_dim 변수를 이용하여 모델의차원을 설정,compile0의 aptimizer는
adlami, 손실 함수는 mean squared entor'를 사용
• shuffle=True를 통해 데이터를 무작위로 선별
0 적용하기
1
encoded_imgs= autoencoder.encoder(x_test)
decoded_imgs = autoencoder.decoder(encoded_imgs)
• xtest를 잠재 벡터로압죽하고,원래 차원으로 복원
한국방송통신대학교
```

### PDF 20쪽

[원본 PDF 20쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=20)

<details>
<summary>20쪽 원본 이미지</summary>

![딥러닝 10강 PDF 20쪽](materials/lecture-pages/lecture-10/page-020.jpg)

</details>

```text
딥러닝
10) 오토인코더와적대적생성신경망
2. 오토인코더의 구현
0 확인하기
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
거
7= 10
plt.figure(figsize=(10, 2))
72/04/9a59
72
1 0
a59
for i in range(n):
ax = plt.subplot(2, n, i + 1)
plt.imshow(x_testil)
pit.gray0)
ax.get_xaxisO.set_visible(False)
ax.get_yaxisO.set_visible(False)
14
15
16
17
ax = plt.subplot(2, n, i + 1+ n)
plt.imshow(decoded_imgstil)
plit.gray)
ax.get_xaxisO.set_visible(False)
ax.get_yaxisO.set_visible(False)
pIt.showl)
한국방송통신대학교
```

### PDF 21쪽

[원본 PDF 21쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=21)

<details>
<summary>21쪽 원본 이미지</summary>

![딥러닝 10강 PDF 21쪽](materials/lecture-pages/lecture-10/page-021.jpg)

</details>

```text
03
적대적 생성
신경망의 이해
난 한국빙송통신대학교
geep
learning
```

### PDF 22쪽

[원본 PDF 22쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=22)

<details>
<summary>22쪽 원본 이미지</summary>

![딥러닝 10강 PDF 22쪽](materials/lecture-pages/lecture-10/page-022.jpg)

</details>

```text
딥러닝
10. 오토인코더와적대적생성신경망
1. 적대적 생성 신경망의 구조
0 적대적 생성 신경망(Generotive Adversarial Networks)이란?
• 실제 이미지와 비슷해 보이는 이미지를 생성하는 모델
• 적대적이라는 단어에서 유추할 수 있듯이, 데이터를 생성하는 네트워크와
데이터를판별하는 상반된 두 개의네트워크로 구성
• 생성된 데이터는 정답이 없기 때문에 비지도학습 기반생성모델로분류
노이즈 벡터
원본 이미지
판별 네트워크(D)
예측 결과
생성 네트워크(G)
생성된
이미지
한국방송통신대학교
```

### PDF 23쪽

[원본 PDF 23쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=23)

<details>
<summary>23쪽 원본 이미지</summary>

![딥러닝 10강 PDF 23쪽](materials/lecture-pages/lecture-10/page-023.jpg)

</details>

```text
딥러닝
10 오토인코더와적대적생성신경망
1. 적대적 생성 신경망의 구조
0 적대적 생성 신경망(Generotive Adversarial Networks)이란?
• 생성 네트워크(Generator): 노이즈벡터를 입력받아이미지를 생성
• 판별 네트워크(Discriminator): 실제 데이터와생성 네트워크가만들어낸
데이터를 구별
노이즈 벡터
원본 이미지
판별 네트워크(D)
예측 결과
생성 네트워크(G)
생성된
이미지
한국방송통신대학교
```

### PDF 24쪽

[원본 PDF 24쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=24)

<details>
<summary>24쪽 원본 이미지</summary>

![딥러닝 10강 PDF 24쪽](materials/lecture-pages/lecture-10/page-024.jpg)

</details>

```text
딥러닝
10 오토인코더와적대적생성신경망
1. 적대적 생성 신경망의 구조
• 생성 모델의 목표
• 모델은 실제 데이터의 분포를 근사할 수 있도록학습
• GAN은생성 네트워크가실제 데이터의 분포를 근사할 수 있도록학습
=>균형점에서 판별기는 진짜/가짜를 0.5 확률로판단
(a)
(b)
(C)
• 원본 데이터 분포
• 생성 네트워크 모델의 분포
- 판별 네트워크 모델의 분포
(d)
단 한국방송통신대학교
```

### PDF 25쪽

[원본 PDF 25쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=25)

<details>
<summary>25쪽 원본 이미지</summary>

![딥러닝 10강 PDF 25쪽](materials/lecture-pages/lecture-10/page-025.jpg)

</details>

```text
딥러닝
10 오토인코더와적대적생성신경망
2.적대적 생성 신경망의 학습
• 학습과정
• 생성 네트워크는 입력받은 노이즈 벡터를 통해 생성 네트워크가실제 데이터의
분포에 가까운 데이터를생성함으로써판별 네트워크를 속이려고함
• 반대로판별 네트워크는 실제 데이터와생성 네트워크로부터 만들어진 데이터가
진짜인지 가짜인지를 판별하려고함
min mgx F(D, G)=Bx~ Pas() 0g D(a) +프P(e)08(1-D(G(a))]
✓ x : 실제 데이터, z : 노이즈 벡터, G(z) : 노이즈 벡터로 생성된 가짜 데이터
✓ D(x) : 실제 데이터 x가 실제로 분류될 확률
✓ D(G(z) : 생성된 가짜 데이터(G(z))가 실제라고 분류될 확률
난 한국방송통신대학교
```

### PDF 26쪽

[원본 PDF 26쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=26)

<details>
<summary>26쪽 원본 이미지</summary>

![딥러닝 10강 PDF 26쪽](materials/lecture-pages/lecture-10/page-026.jpg)

</details>

```text
딥러닝
10 오토인코더와적대적생성신경망
2. 적대적 생성 신경망의 학습
0 판별네트워크(D)의학습
max VG, D)=Ex Paa(z) log D(a)]+Ey~ Pola) llog(1-D(a)]
• 실제 데이터를 진짜로 인식하고생성된 데이터를 가짜로 분류할 수 있도록학습
• 판별네트워크(D)가 VO.G)를 최대화한다고 가정하면, 수식을 최대화하기위해서는
우변의 첫 번째항과 두번째항 모두 최대가 되어야함. 실제 데이터라고
분류할 확률 logDw)는 1에 가까워야하며, 이는 실제 데이터를 진짜라고
분류할 수 있도록학습하는 것을 의미
• 0g(1-D(Gz)가최대가되기 위해서는 생성된 가짜데이터(G(2)가실제라고
분류될 확률 0에 가까워야함. 이를 통해 1-D(Gz)는 1에 가까워지며,
노이즈 벡터로 생성된 데이터가 가짜라고 분류되도록학습하는 것임
한국방송통신대학교
```

### PDF 27쪽

[원본 PDF 27쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=27)

<details>
<summary>27쪽 원본 이미지</summary>

![딥러닝 10강 PDF 27쪽](materials/lecture-pages/lecture-10/page-027.jpg)

</details>

```text
딥러닝
10 오토인코더와적대적생성신경망
2. 적대적 생성 신경망의 학습
0 생성네트워크(G)의 학습
min VG, D)=E~p(e)llog(1-D(a))]
• 실제 데이터로분류할만큼 유사한 데이터를 생성할 수 있도록생성 네트워크(G)를
학습
• 생성 네트워크(G)가 VD,G를최소화한다고 가정하면, 우변 첫 번째항은
생성 네트워크 (G)에 영향을 주지 않기 때문에 생략할 수 있음
• 최소화하기 위해서는 생성된 데이터가실제라고분류될 확률인 D(G(z)가
1에 가까워야함,즉, 0g(1-D(Gz))가0에 가까워지는 것을 의미
한국방송통신대학교
```

### PDF 28쪽

[원본 PDF 28쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=28)

<details>
<summary>28쪽 원본 이미지</summary>

![딥러닝 10강 PDF 28쪽](materials/lecture-pages/lecture-10/page-028.jpg)

</details>

```text
04
적대적 생성
신경망의 구현
난 한국빙송통신대학교
geep
learning
```

### PDF 29쪽

[원본 PDF 29쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=29)

<details>
<summary>29쪽 원본 이미지</summary>

![딥러닝 10강 PDF 29쪽](materials/lecture-pages/lecture-10/page-029.jpg)

</details>

```text
딥러닝
10 오토인코더와적대적생성신경망
1. 적대적 생성 신경망
• 적대적 생성 신경망(Generattive Adversarial Networks) 개념도
• 생성네트워크: 노이즈 벡터를 입력받아이미지를생성
• 판별네트워크: 실제 데이터와생성 네트워크가만들어낸 데이터를 구별
학습
데이터 셋
(28×28)
노이즈 벡터
(100)
생성된
이미지
(28X28)
진짜
가짜
생성 네트워크
판별 네트워크
한국방송통신대학교
```

### PDF 30쪽

[원본 PDF 30쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=30)

<details>
<summary>30쪽 원본 이미지</summary>

![딥러닝 10강 PDF 30쪽](materials/lecture-pages/lecture-10/page-030.jpg)

</details>

```text
딥러닝
10 오토인코더와적대적생성신경망
2. 적대적 생성 신경망의 구현
• 패키지 불러오기
1
2
import numpy as np
import matplotlib.pyplot as plt
from keras.models import Sequential
4
5
from keras.layers import Dense, Flatten, LeakyReLU, Reshape
from keras.datasets import fashion_mnist
• Numpy 라이브러리를 np로, Matplotilb 라이브러리의 pyplot 모듈을
pt로호출
• Keras의 modes의 Sequential 모델을 이용하여 딥러닝 모델을 만들기 위해
Dense, Flatten,LeakyRel U, Reshape 등을 keraslayers에 import
• 마지막으로 Fashion MNIST 데이터셋을 불러오기위해 keras.datasets
모듈에서 fashion mnist를 import
한국방송통신대학교
```

### PDF 31쪽

[원본 PDF 31쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=31)

<details>
<summary>31쪽 원본 이미지</summary>

![딥러닝 10강 PDF 31쪽](materials/lecture-pages/lecture-10/page-031.jpg)

</details>

```text
딥러닝
10 오토인코더와적대적생성신경망
2. 적대적 생성 신경망의 구현
• 데이터준비 및정규화하기
1 (X_train, J, (_ = fashion_mnistload_data
2
X_train = X_train / 255.0
• 데이터셋을다운로드하고, 학습데이터셋을 불러올 수 있다.
데이터의값을 0~1의실수값이되도록 255로 정규화
산 한국방송통신대학교
```

### PDF 32쪽

[원본 PDF 32쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=32)

<details>
<summary>32쪽 원본 이미지</summary>

![딥러닝 10강 PDF 32쪽](materials/lecture-pages/lecture-10/page-032.jpg)

</details>

```text
딥러닝 10 오토인코더와적대적생성신경망
2. 적대적 생성 신경망의 구현
• 생성네트워크 정의하기
1
2
3
4
5
6
7
8
9
generator = Sequential(
generator.add(Dense(512, input_shape=[1001))
generator.add(LeakyReLU(alpha=0.2))
generator.add(Dense(256))
generator.add(LeakyReLU(alpha=0.2))
generator.add(Dense(128))
generator.add(LeakyReLU(alpha=0.2))
generator.add(Dense(784, activation='sigmoid))
generator.add(Reshape([28,28,1]))
• Sequentia0를 생성하고, 네 개의 Dense0과세 개의리키렐루(LeckyReLU)
활성함수를 사용
• 첫번째 Dense0의 출력 크기는 512이고, 100차원의 노이즈 벡터를
입력받는 input shape인자로 구성
• 리키렐루는 각뉴런의출력값이 0보다 높으면 그대로 놔두고,
0보다 낮으면 정해진 작은 숫자를 곱하는 간단한 함수
한국방송통신대학교
```

### PDF 33쪽

[원본 PDF 33쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=33)

<details>
<summary>33쪽 원본 이미지</summary>

![딥러닝 10강 PDF 33쪽](materials/lecture-pages/lecture-10/page-033.jpg)

</details>

```text
딥러닝 10 오토인코더와적대적생성신경망
2. 적대적 생성 신경망의 구현
• 판별네트워크 정의하기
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
discriminator = Sequential()
Flatten(input_shape=[28,28,11)
discriminator.add(Dense(256))
discriminator.add(LeakyReLU(alpha=0.2))
discriminator.add(Dense(128))
discriminator.add(LeakyReLU(alpha=0.2))
discriminator.add(Dense(64))
discriminator.add(LeakyReLU(alpha=0.2))
discriminator.add(Dense(1, activation='sigmoid))
• Flatten0, 다섯 개의 Dense0,세 개의리키렐루(LeakyReLL) 활성함수 사용
• 첫 번째 Dense0의입력이미지의형태를 (28,28 1)로받아서 하나로 출력
한국방송통신대학교
```

### PDF 34쪽

[원본 PDF 34쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=34)

<details>
<summary>34쪽 원본 이미지</summary>

![딥러닝 10강 PDF 34쪽](materials/lecture-pages/lecture-10/page-034.jpg)

</details>

```text
딥러닝
10 오토인코더와적대적생성신경망
2. 적대적 생성 신경망의 구현
• 적대적 생성 신경망 및 판별 네트워크 설정하기
1
2
3
4
GAN = Sequential([generator,discriminator])
discriminator.compile(optimizer='adam,loss='binary_crossentropy)
discriminator.trainable = False
GAN.compile(optimizer='adam,loss='binary_crossentropy')
• 생성 네트워크와판별 네트워크를합친 모델 생성
• 판별 네트워크를 컴파일하기 위해 binary_crossentropy와adam을 사용
• 적대적생성신경망 모델을학습할때,판별자 네트워크의 가중치는
업데이트되지 않도록 discriminatortrainable을 Fase로 설정
• 적대적생성 신경망의컴파일은 판별 네트워크와 동일하게 설정
난 한국방송통신대학교
```

### PDF 35쪽

[원본 PDF 35쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=35)

<details>
<summary>35쪽 원본 이미지</summary>

![딥러닝 10강 PDF 35쪽](materials/lecture-pages/lecture-10/page-035.jpg)

</details>

```text
딥러닝
10 오토인코더와적대적생성신경망
2. 적대적 생성 신경망의 구현
0 학습하기
epochs = 10, batch_size = 64, noise_shape = 100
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
for epoch in range(epochs):
for i in range(X_train.shape[01//batch_size):
noise=np.random.normal(size=[batch_size, noise_shape])
gen image = generator.predict_on_batch(noise) # 생성 네트워크를 사용하여 가짜 이미지 생성
train_dataset = X_traini*batch_size:(i+1)*batch_sizel.reshape(batch_size, 28, 28, 1)
train_abel=np.ones(shape=(batch_size, 1)
discriminator.trainable = True # 판별 네트워크를 학습하기 위해 학습 가능하도록 설정
d_loss_real=discriminator.train_on_batch(train_dataset,train label) # 실제 데이터로 판별네트워크 학습
train_label=np.zeros(shape=(batch_size, 1))
d_loss_fake=discriminator.train_on_batch(gen_image,train_label) # 가짜 데이터로 판별네트워크 학습
noise=np.random.normal(size=[batch_size,noise_shapel) # 다시 랜덤 노이즈 생성
train_label=np.ones(Shape=(batch_size, 1))
discriminator.trainable = False # 생성자를 훈련하기 위해 판별자를 학습 불가능하도록 설정
dg loss_batch =GAN.train_on_batch(noise, train label) # 생성자와 판별자를 함께 훈련하여 GAN 손실 계산
한국방송통신대학교
```

### PDF 36쪽

[원본 PDF 36쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=36)

<details>
<summary>36쪽 원본 이미지</summary>

![딥러닝 10강 PDF 36쪽](materials/lecture-pages/lecture-10/page-036.jpg)

</details>

```text
딥러닝
10 오토인코더와적대적생성신경망
2. 적대적 생성 신경망의 구현
• 확인하기
1
2
3
4
5
6
7
8
9
noise=np.random.normal(size=[10, noise_shape])
gen_image = generator predict(noise)
fig,axe=plt.subplots(2,5)
idx=0
for i in range(2):
for j in range(5):
axelijl.imshow(gen_imagelidxl.reshape(28,28),cmap='gray')
idx+=1
0
20
25
0
25
0
250
25
25
0
20
25
25
0
25
25
25
단
한국방송통신대학교
```

### PDF 37쪽

[원본 PDF 37쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=37)

<details>
<summary>37쪽 원본 이미지</summary>

![딥러닝 10강 PDF 37쪽](materials/lecture-pages/lecture-10/page-037.jpg)

</details>

```text
국정리하기
• 오토인코더는 입력 데이터를인코딩한후,인코딩된 데이터를 디코딩하여
다시 본래의입력 데이터와 유사하게 복원시키는 신경망이다.
• 입력과 출력층의 수가동일하다는 것만 제외하면, 다층퍼센트론과
유사한구조이다.
• 인코더를통해 주어진입력데이터를저차원의잠재 벡터로압축한 후,
디코더로 입력된 데이터와 유사하게 복원하기 때문에
재구성이라고도 말한다.
• 데이터압축, 데이터시각화,치원의저주방지,특징 추출등에
활용된다.
난 한국방송통신대학교
```

### PDF 38쪽

[원본 PDF 38쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=38)

<details>
<summary>38쪽 원본 이미지</summary>

![딥러닝 10강 PDF 38쪽](materials/lecture-pages/lecture-10/page-038.jpg)

</details>

```text
국정리하기
• 적대적생성신경망은 실제 이미지와비슷해 보이는 이미지를 생성하는
생성모델로,데이터생성과데이터를판별하는 상반된 두 개의 네트워크로
구성된다.
• 생성 네트워크는 무작위로생성된 노이즈 벡터를 입력으로 받아
가짜데이터를 만들고,판별 네트워크는 실제 데이터와생성 네트워크가
만든 가짜데이터를 구분하여진짜와가짜를판별한다.
• 두개의네트워크가서로 경쟁을 통해 학습한다.이를 통해 생성 네트워크는
실제와 유사한데이터를만들게 되고,판별 네트워크는 실제 데이터와
가짜데이터를더욱잘구분할 수 있게된다.
+
한국방송통신대학교
```

### PDF 39쪽

[원본 PDF 39쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=39)

<details>
<summary>39쪽 원본 이미지</summary>

![딥러닝 10강 PDF 39쪽](materials/lecture-pages/lecture-10/page-039.jpg)

</details>

```text
11
강
RNN(1)
다음시간안내
한국빙송통신대학교
deeP
learning
```
