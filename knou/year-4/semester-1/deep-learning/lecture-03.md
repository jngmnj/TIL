# 3강. 딥러닝 프레임워크

- 과목: 딥러닝
- 원본: [강의 PDF](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf) · 51쪽
- 작성 방식: PDF 기반 핵심 정리 + 전체 페이지 변환

## 핵심 정리

프레임워크는 층, 손실함수, 최적화와 자동 미분을 제공한다. 자동 미분은 계산 그래프의 연산에 따른 기울기 계산을 지원한다.

프레임워크는 구현을 지원하지만 데이터 품질, 모델 선택, 평가 설계는 여전히 필요하다.

## 복습 질문

1. 딥러닝 프레임워크의 자동 미분 기능을 사용하는 직접적인 목적은?
2. 다음 설명은 옳은가? 프레임워크를 사용하면 데이터나 모델의 적합성을 검토할 필요가 없다.

<details>
<summary>정답과 해설</summary>

1. **손실에 대한 파라미터의 미분을 계산하여 학습에 활용하기 위해** 프레임워크는 층, 손실함수, 최적화와 자동 미분을 제공한다. 자동 미분은 계산 그래프의 연산에 따른 기울기 계산을 지원한다.
2. **X** 프레임워크는 구현을 지원하지만 데이터 품질, 모델 선택, 평가 설계는 여전히 필요하다.

</details>

## PDF 전체 강의 내용

아래는 원본의 모든 페이지를 순서대로 옮긴 자료입니다. 페이지별 이미지는 수식·도표·코드의 배치를 보존합니다. 변환 텍스트는 OCR 인식 결과로 오탈자, 수식·표의 순서 오류가 있을 수 있습니다. 정확한 표기와 시각 정보는 각 페이지 이미지 또는 PDF를 확인하세요.

원본 PDF와 페이지 이미지는 `materials/` 아래에 있어 Git 추적에서 제외됩니다.

### PDF 1쪽

[원본 PDF 1쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=1)

<details>
<summary>1쪽 원본 이미지</summary>

![딥러닝 3강 PDF 1쪽](materials/lecture-pages/lecture-03/page-001.jpg)

</details>

```text
03
강
딥러닝
딥러닝 프레임워크
컴퓨터과학과 이병래 교수
4 한국방송통신대학교
geep
learning
```

### PDF 2쪽

[원본 PDF 2쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=2)

<details>
<summary>2쪽 원본 이미지</summary>

![딥러닝 3강 PDF 2쪽](materials/lecture-pages/lecture-03/page-002.jpg)

</details>

```text
학습목차
1 딥러닝 프레임워크와텐서플로
2
텐서
자동미분
Keras를 이용한 모델의 구현
산 한국방송통신대학교
deep
learning
```

### PDF 3쪽

[원본 PDF 3쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=3)

<details>
<summary>3쪽 원본 이미지</summary>

![딥러닝 3강 PDF 3쪽](materials/lecture-pages/lecture-03/page-003.jpg)

</details>

```text
01
딥러닝 프레임워크와
텐서플로
한국방송통신대학교
geep
learning
```

### PDF 4쪽

[원본 PDF 4쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=4)

<details>
<summary>4쪽 원본 이미지</summary>

![딥러닝 3강 PDF 4쪽](materials/lecture-pages/lecture-03/page-004.jpg)

</details>

```text
딥러닝
03
딥러닝 프레임워크
1. 딥러닝 프레임워크
0딥러닝 프레임워크란?
• 딥러닝을 위해 설계된 라이브러리, 미리 구성된 네트워크 및 기타
유용한 도구를 제공하는 소프트웨어
• 텐서플로(TensorFlow), 파이토치(PyTorch), MXNet, JAX,
카페(Caffe) 등
• 딥러닝 프레임워크가 제공하는 주요 기능
• 자동 미분
• 기본적인 신경망 구성 요소
• 손실함수 및 최적화 도구
• 계산 자원 활용
• 모델의 저장 및 로드
4 한국방송통신대학교
```

### PDF 5쪽

[원본 PDF 5쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=5)

<details>
<summary>5쪽 원본 이미지</summary>

![딥러닝 3강 PDF 5쪽](materials/lecture-pages/lecture-03/page-005.jpg)

</details>

```text
딥러닝
03
딥러닝 프레임워크
2. 텐서플로
0 텐서플로(TensorFlow)란?
• 2015년에 구글 브레인 팀(Google Brain Team)이 구글 내부의
연구 및 제품 개발을 위해 만든 딥러닝 프레임워크를 오픈소스로
공개한 것
• 라이선스: 아파치 라이선스 2.0
• 2019년 9월에 텐서플로 2.0을 발표함
• 파이썬 언어를 위한 API 제공
•C++,Java 등의 언어를 위한 API도 제공함
• 텐서플로 2.0부터 Keras 기반의 고수준 API인 tf.keras를
기본적으로 제공함
i https://www. tensorflow.org
산 한국방송통신대학교
```

### PDF 6쪽

[원본 PDF 6쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=6)

<details>
<summary>6쪽 원본 이미지</summary>

![딥러닝 3강 PDF 6쪽](materials/lecture-pages/lecture-03/page-006.jpg)

</details>

```text
딥러닝
03딥러닝 프레임워크
3. 텐서플로의 실행 모드
0 지연 실행(lazy execution) 모드
정적 계산 그래프 형태로
모델을 구성
® 텐서플로 1.x 버전의 실행 모드
세션 생성 후 데이터를
전달하여 계산을 실행
산 한국빙송통신대학교
```

### PDF 7쪽

[원본 PDF 7쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=7)

<details>
<summary>7쪽 원본 이미지</summary>

![딥러닝 3강 PDF 7쪽](materials/lecture-pages/lecture-03/page-007.jpg)

</details>

```text
딥러닝
03딥러닝 프레임워크
3. 텐서플로의 실행 모드
0 지연 실행(lazy execution) 모드
3-1[7] 지연 실행 모드의 계산 그래프 구성
1 import tensorflow.compat.vl as tf
2 tf.disable_v2_behavior()
3
4# 계산 그래프 정의
5 a = tf.placeholder(tf.float32)
6 b = tf.placeholder(tf.float32)
7c=atb
8 print('C=', C)
1> 출력 : c = Tensor ("add: 0"
, atype=float32)
한국방송통신대학교
placeholder
a
placeholder
b
add
C
->
```

### PDF 8쪽

[원본 PDF 8쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=8)

<details>
<summary>8쪽 원본 이미지</summary>

![딥러닝 3강 PDF 8쪽](materials/lecture-pages/lecture-03/page-008.jpg)

</details>

```text
딥러닝
03딥러닝 프레임워크
3. 텐서플로의 실행 모드
0 지연 실행(lazy execution) 모드
3-1 [2] 계산 그래프의 실행
1# 세션을 생성하여 그래프를 실행함
2 with tf.Session() as sess:
3
# 'C'의 연산을 하는 그래프를 실행함
4
result = sess.run(C, {a:2., b:3.3)
5 print('result =', result)
출력 : result = 5.0
한국방송통신대학교
2.0
a
3.0
b
add
C
~>
~.
```

### PDF 9쪽

[원본 PDF 9쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=9)

<details>
<summary>9쪽 원본 이미지</summary>

![딥러닝 3강 PDF 9쪽](materials/lecture-pages/lecture-03/page-009.jpg)

</details>

```text
딥러닝
03
딥러닝 프레임워크
3. 텐서플로의 실행 모드
0 즉시 실행(eager execution) 모드
• 일반 파이썬 코드처럼 계산 작업이 호출 즉시 실행됨
• 텐서플로 2.0 버전부터 기본 실행 방식으로 사용됨
장점
• 지연 실행 모드에 비해 직관적인 코드를 작성할 수 있음
• 모델의 테스트가 용이함
VSo
단점
• 명령 단위로 텐서플로 연산을 실행하여 결과를 파이썬으로
가져오는 과정을 반복하므로 프로그램 실행이 느림
다 성능 향상을 위해 그래프 실행(graph execurtion) 모드도 제공함
난 한국방송통신대학교
```

### PDF 10쪽

[원본 PDF 10쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=10)

<details>
<summary>10쪽 원본 이미지</summary>

![딥러닝 3강 PDF 10쪽](materials/lecture-pages/lecture-03/page-010.jpg)

</details>

```text
딥러닝
03딥러닝 프레임워크
3. 텐서플로의 실행 모드
0 즉시 실행(eager execution) 모드
3-2 [7] 즉시 실행 모드의 프로그램
1 import tensorflow as tf
2
3 a= tf.constant (2.)
4 b = tf.constant (3.)
5 c=atb
6 print('C=', C)
> 출력: c = tf.Tensor(5.0, shape=(), dtype=float 32)
산 한국방송통신대학교
```

### PDF 11쪽

[원본 PDF 11쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=11)

<details>
<summary>11쪽 원본 이미지</summary>

![딥러닝 3강 PDF 11쪽](materials/lecture-pages/lecture-03/page-011.jpg)

</details>

```text
02
텐서
산 한국빙송동신대학교
deep
learning
```

### PDF 12쪽

[원본 PDF 12쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=12)

<details>
<summary>12쪽 원본 이미지</summary>

![딥러닝 3강 PDF 12쪽](materials/lecture-pages/lecture-03/page-012.jpg)

</details>

```text
딥러닝 03딥러닝프레임워크
1. 텐서의 개념
0 텐서(tensor)
• 동일 자료형의 데이터를 저장하는 다차원 배열
- Numpy의 배열과 유사한 형태로 데이터를 저장하는 객체
rank-0 텐서 rank-1 텐서
(스칼라)
(벡터)
rank-2 텐서
행렬)
5
5
-2
3
1
2
3
shape: [
shape: [3]
4
5
6
shape: [2, 3]
rank-3 텐서
(다차원 배열)
21
15
24
8
1
4
2
5
3
6
9
2
shape: [4, 2, 3]
한국방송통신대학교
```

### PDF 13쪽

[원본 PDF 13쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=13)

<details>
<summary>13쪽 원본 이미지</summary>

![딥러닝 3강 PDF 13쪽](materials/lecture-pages/lecture-03/page-013.jpg)

</details>

```text
딥러닝
03
딥러닝 프레임워크
2. 텐서플로와 텐서
0 텐서플로에서 텐서의 활용
• 입력 데이터 정의
• 모델 파라미터 정의: 가중치, 바이어스 등
• 계산 수행
• 행렬 곱셈, 합성곱 및 활성함수와 같은 수학적 연산에 활용
• 텐서에 대한 다양한 연산 제공
• 중간 결과 저장
• 모델 계산 중에 중간 결과를 저장하는 데 사용
• 손실함수 정의
산 한국방송통신대학교
```

### PDF 14쪽

[원본 PDF 14쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=14)

<details>
<summary>14쪽 원본 이미지</summary>

![딥러닝 3강 PDF 14쪽](materials/lecture-pages/lecture-03/page-014.jpg)

</details>

```text
딥러닝
03 딥러닝프레임워크
2. 텐서플로와 텐서
0 상수 텐서
• 값을 수정할 수 없는 텐서
tf.constant 함수를 사용하여 만듦
a 변수 텐서
• 프로그램 실행 중 값이 변경될 수 있는 상태를 표현하는 텐서
• tf. Variable 클래스의 인스턴스를 생성
• 변수 텐서에 다른 값을 저장할 때는 assign 메소드를 사용
• assign, assign_add, assign_sub
다 한국방송통신대학교
```

### PDF 15쪽

[원본 PDF 15쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=15)

<details>
<summary>15쪽 원본 이미지</summary>

![딥러닝 3강 PDF 15쪽](materials/lecture-pages/lecture-03/page-015.jpg)

</details>

```text
딥러닝
03
딥러닝 프레임워크
3. 텐서의 사용 예
3-3대 필요한 패키지 불러오기
1 1mport tensortlow as tt
2 import numpy as np
3-3 [2] 상수 텐서
7
a = tf.constant(19.)
2 b = tf.constant([1, 2, 3, 4])
3
C = tf.constant([[[1, 2], [3, 4], [5, 6]],
4
[[7, 8], [9, 10], [11, 12]],
5
[[13, 14], [15, 16], [17, 18]],
6
[[19, 20], [21, 22], [23, 24]]], dtype=tf.float32)
7
print('a: dtype=', a. dtype, "In', a)
8 print('b: shape ='
, b.shape, 'In'
', b)
print('c: device =', c.device)
한국방송통신대학교
```

### PDF 16쪽

[원본 PDF 16쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=16)

<details>
<summary>16쪽 원본 이미지</summary>

![딥러닝 3강 PDF 16쪽](materials/lecture-pages/lecture-03/page-016.jpg)

</details>

```text
딥러닝
03딥러닝 프레임워크
3. 텐서의 사용 예
3-3 [2] 상수 텐서
7
a = tf.constant(10.)
2 b = tf.constant([1, 2, 3, 4])
3
C = tf.constant([[[1, 2], [3, 4], [5, 6]],
4
5
[[7, 8], [9, 10], [11, 12]],
[[13, 14], [15, 16], [17, 18]],
6
[[19, 20], [21, 22], [23, 24]]], dtype=tf.float32)
7 print('a: dtype =', a.dtype, 'In', a)
8 print('b: shape =', b.shape, 'in'
, b)
9
print('c: device=', C.device)
a: dtype = <dtype: 'float32'>
tf.Tensor(10.0, Shape=(), dtype=float32)
b: shape = (4,)
tf.Tensor([1 2 3 4], shape=(4,), dtype=int32)
C: device =/job: 1ocalhost/replica: 0/task: 0/device:GPU: 0
한국방송통신대학교
```

### PDF 17쪽

[원본 PDF 17쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=17)

<details>
<summary>17쪽 원본 이미지</summary>

![딥러닝 3강 PDF 17쪽](materials/lecture-pages/lecture-03/page-017.jpg)

</details>

```text
딥러닝
03
딥러닝 프레임워크
3. 텐서의 사용 예
3-3 [3] 변수 텐서
1 x = tf.Variable(10.)
y= tf.variable([[1., 2., 3.], [4., 5., 6.17)
z= np.array([[1 ., 3.], [2., 4.], [3., 5.1], dtype=np.float 32)
4 print('x: dtype ='
, X.dtype, 'in'
, X)
5 print('y: shape =', y.shape, 'In', y)
6 print('y: device ='
', y.device)
X: dtype = <atype: 'float32'>
<tf.Variable 'Variable:0' shape=() dtype=float32, numpy=10.02
y: shape = (2, 3)
<tf.Variable 'Variable:0' shape=(2, 3) dtype=float32, numpy=
array([[1., 2., 3.],
[4., 5., 6.J], atype=float32)>
y: device =/job:localhost/replica: 0/task: 0/device:GPU: 0
한국방송통신대학교
```

### PDF 18쪽

[원본 PDF 18쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=18)

<details>
<summary>18쪽 원본 이미지</summary>

![딥러닝 3강 PDF 18쪽](materials/lecture-pages/lecture-03/page-018.jpg)

</details>

```text
딥러닝
B
딥러닝 프레임워크
3. 텐서의 사용 예
3-3 [4] 변수 텐서의 값을 갱신하기
1 x.assign_add(20.)
2 print('× ='
, X.numpy())
×= 30.0
3-3[5] 텐서에 대한 산술 연산 및 수학 함수
print('a* b=', (a* tf.cast(b, tf.float32)).numpy())
print('tf.math.exp(y) =', tf.exp(y))
print('tf.math.reduce_sum(C, axis=2) =', tf.reduce_sum(C, axis=2))
한국방송통신대학교
```

### PDF 19쪽

[원본 PDF 19쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=19)

<details>
<summary>19쪽 원본 이미지</summary>

![딥러닝 3강 PDF 19쪽](materials/lecture-pages/lecture-03/page-019.jpg)

</details>

```text
딥러닝
03
딥러닝 프레임워크
3. 텐서의 사용 예
3-3 [5] 텐서에 대한 산술 연산 및 수학 함수
1 print('a * b ='
, (a x tf.cast(b, tf.float32)).numpy())
2 print('tf.math.exp(y) ='
', tf.exp(y))
print('tf.math. reduce_sum(C, axis=2) =', tf.reduce_sum(C, axis=2))
a* b = [10. 20. 30. 40.]
tf.math.exp(y) = tf.Tensor(
[[ 2.7182817 7.389056
20.085537 ]
[ 54.59815 148.41316 403.4288 ]], Shape=(2, 3), dtype=float32)
tf.math. reduce_sum(C, axis=2) = tf.Tensor(
[[ 3. 7. 11.]
[15. 19. 23.]
[27. 31. 35.]
[39. 43. 47.1], Shape=(4, 3), dtype=f10at32)
한국방송통신대학교
```

### PDF 20쪽

[원본 PDF 20쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=20)

<details>
<summary>20쪽 원본 이미지</summary>

![딥러닝 3강 PDF 20쪽](materials/lecture-pages/lecture-03/page-020.jpg)

</details>

```text
딥러닝
딥러닝 프레임워크
3. 텐서의 사용 예
3-3 [6] 선형대수 연산 및 묵시적 형 변환
3
4
print('tf.linalg.matmul (y, z) =')
print(tf.matmul(y, z))
print('np.natmul(y, z) =')
print(np.matmul(y, 2))
tf.linalg.matmul(y, z) =
tf . Tensor(
[[14. 26.]
[32. 62.]], Shape=(2, 2), dtype=float32)
np.matmul (y, 2)=
[[14. 26.]
[32. 62.]]
한국방송통신대학교
```

### PDF 21쪽

[원본 PDF 21쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=21)

<details>
<summary>21쪽 원본 이미지</summary>

![딥러닝 3강 PDF 21쪽](materials/lecture-pages/lecture-03/page-021.jpg)

</details>

```text
03
자동 미분
산 한국방송통신대학교
geep
learning
```

### PDF 22쪽

[원본 PDF 22쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=22)

<details>
<summary>22쪽 원본 이미지</summary>

![딥러닝 3강 PDF 22쪽](materials/lecture-pages/lecture-03/page-022.jpg)

</details>

```text
딥러닝
03딥러닝 프레임워크
1. 텐서플로의 자동 미분
a tf.GradientTape API를 이용한 자동 미분
• tf. GradientTape 문맥 생성
• 정방향 진행(forward pass)의 연산을 '테이프'에 기록
• 테이프의 watch 메소드로 추적할 텐서를 지정
3 변수 텐서(trainable 속성의 기본값이 True임)는 기본적으로
추적 대상이므로 별도로 추적 대상으로 지정할 필요 없음
• '테이프'를 되감기'하며 미분 계산
• tf.GradientTape의 gradient 메소드 사용
4 한국빙송통신대학교
```

### PDF 23쪽

[원본 PDF 23쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=23)

<details>
<summary>23쪽 원본 이미지</summary>

![딥러닝 3강 PDF 23쪽](materials/lecture-pages/lecture-03/page-023.jpg)

</details>

```text
딥러닝
03딥러닝 프레임워크
2. 자동 미분 계산 예
2y=(31+232)의 편미분 ay/ax1, oy/ax2 계산(x= 3,32= 1)
3-4 [1] 자동 미분
1 import tensorflow as tf
2
3 x1 = tf.Variable(3.)
4 x2 = tf.Variable(1., trainable=False)
5
with tf.GradientTape() as t:
6
t.watch(×2)
7
y = (x1 + 2 * x2) ** 2
8 dy_dx = t.gradient(y, [x1, x2])
9
print(f'dy/dx1 = {dy_dx[0]}')
10
print(f'dy/dx2 = {dy_dx[1]}')
dy/dx1 = 10.0
dy/dx2 = 20.0
한국방송통신대학교
```

### PDF 24쪽

[원본 PDF 24쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=24)

<details>
<summary>24쪽 원본 이미지</summary>

![딥러닝 3강 PDF 24쪽](materials/lecture-pages/lecture-03/page-024.jpg)

</details>

```text
딥러닝
03
딥러닝 프레임워크
3. 자동 미분을 이용한 선형 회귀의 학습
• 선형 회귀 문제
J = wx+ b
•x는 독립변수,y는 종속변수
• 학습 표본 집합을 바탕으로 w와 b를 학습하여 y를 예측한 y를 구함
® 손실함수: 오차 제곱
E(p,y)=(wx+b-y)2
@ 경사하강법을 이용한w와b의 학습
OE(),y)
V(t+1) =W(t) - 7- aw
OE(D,y)
b(t+1) = b(t) - 7-
난 한국빙송동신대학교
```

### PDF 25쪽

[원본 PDF 25쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=25)

<details>
<summary>25쪽 원본 이미지</summary>

![딥러닝 3강 PDF 25쪽](materials/lecture-pages/lecture-03/page-025.jpg)

</details>

```text
딥러닝
03딥러닝 프레임워크
3. 자동 미분을 이용한 선형 회귀의 학습
3-5대] 필요한 패키지 불러오기
1 import tensorflow as tf
2 1mport numpy as hp
3-5 [2] 학습 표본 집합 및 가중치와 바이어스 등 정의
1 x = tf.constant([1., 3., 5., 7.1)
2 y = tf.constant([2., 3., 4., 5.])
3 w = tf.Variable(1.)
4 b = tf.Variable(0.5)
5 learning_rate = 0.01
6 epochs = 1000
한국방송통신대학교
```

### PDF 26쪽

[원본 PDF 26쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=26)

<details>
<summary>26쪽 원본 이미지</summary>

![딥러닝 3강 PDF 26쪽](materials/lecture-pages/lecture-03/page-026.jpg)

</details>

```text
딥러닝
03딥러닝 프레임워크
3. 자동 미분을 이용한 선형 회귀의 학습
3-5 [2] 학습 표본 집합 및 가중치와 바이어스 등 정의
7 x= tt.constant([1., 3., 5., 7.1)
2 y = tf.constant([2., 3., 4., 5.1)
3 W = tf.Variable(1.)
4 b = tf.Variable(0.5)
5 learning_rate = 0.01
6 epochs = 1000
3-5 [3] 학습 단계의 처리 함수 정의
2
3
4
5
6
7
def train_step(x, y):
with tf.GradientTape() as t:
y_hat = W * × + b
1osS = (y_hat -y) ** 2
grads = t.gradient(loss, [w, b])
w.assign_sub(learning_rate * grads[0])
b.assign_sub(1earning_rate * grads[1])
한국방송통신대학교
OE(J,y)
w(t+1)=w(t) - 7-
aw
b(C+ 1)=b(6)-", 033)
```

### PDF 27쪽

[원본 PDF 27쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=27)

<details>
<summary>27쪽 원본 이미지</summary>

![딥러닝 3강 PDF 27쪽](materials/lecture-pages/lecture-03/page-027.jpg)

</details>

```text
딥러닝
03딥러닝 프레임워크
3. 자동 미분을 이용한 선형 회귀의 학습
3-5[4] 학습 표본 집합에 대한 반복 학습
1 for i in range(epochs):
2
for k in range(len(y)):
3
train_step(x[k], y[k])
3-5 [5] 학습된 파라미터 출력
1 print('w: {:8.5f3 b: f:8.5f].format(W.numpy(), b.numpy()))
_ w: 0.50000
b: 1.50000
한국방송통신대학교
```

### PDF 28쪽

[원본 PDF 28쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=28)

<details>
<summary>28쪽 원본 이미지</summary>

![딥러닝 3강 PDF 28쪽](materials/lecture-pages/lecture-03/page-028.jpg)

</details>

```text
딥러닝
03
딥러닝 프레임워크
3. 자동 미분을 이용한 선형 회귀의 학습
3-5 [6] 학습된 파라미터를 이용한 모델 실행
1 f = 'x:{:8.5f] --> y:{:8.5f}'
2 for k in range(len(y)):
3
4
y_hat = w * x[k] + b
print (f.format(×[k]. numpy(), y_hat. numpy()))
X: 1.00000 ->y: 2,00000
X: 3.00000 -> y: 3.00000
X: 5.00000 --> y: 4.00000
X: 7.00000-> y: 5.00000
한국방송통신대학교
```

### PDF 29쪽

[원본 PDF 29쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=29)

<details>
<summary>29쪽 원본 이미지</summary>

![딥러닝 3강 PDF 29쪽](materials/lecture-pages/lecture-03/page-029.jpg)

</details>

```text
딥러닝
03
딥러닝 프레임워크
4. 그래프 실행 모드의 활용
• 그래프 실행(graph execution) 모드
• 텐서플로 그래프(tf.Graph)를 실행하는 방식
W tf . Graph: 데이터 흐름 형태로 표현되는 계산 구조
• 텐서플로 그래프 실행의 장점
• 사용 가능한 하드웨어에서 효율적으로 실행되도록 최적화하여
컴파일되므로 빠른 계산을 할 수 있음
• 병렬처리 활용
• 파이썬 인터프리터가 없는 장치에서도 사용할 수 있음
4 한국방송통신대학교
```

### PDF 30쪽

[원본 PDF 30쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=30)

<details>
<summary>30쪽 원본 이미지</summary>

![딥러닝 3강 PDF 30쪽](materials/lecture-pages/lecture-03/page-030.jpg)

</details>

```text
딥러닝
03딥러닝 프레임워크
4. 그래프 실행 모드의 활용
0 그래프 실행 모드의 프로그램 작성
• tf.function: 즉시 실행 모드의 프로그램을 작성하듯 텐서플로
기반의 코드를 작성하면 이를 자동으로 그래프로 변환
tf.function을 직접 호출
• 일반적인 파이썬 함수를 인수로
전달하여 tf.function을 호출
• 파이썬이 호출할 수 있는 함수로
변환하여 돌려주면 이 함수를
원래 함수를 사용하듯 사용
tf. function을 수식어로 사용
•그래프 실행 모드로 변환하려는
함수를 'etf. function'으로
수식함
• 변환된 함수는 동일한 형태의 입력에 대해서는 첫 호출 시 그래프로
변환 후 실행되고, 그 이후에는 이미 변환된 그래프를 실행함
한국방송통신대학교
```

### PDF 31쪽

[원본 PDF 31쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=31)

<details>
<summary>31쪽 원본 이미지</summary>

![딥러닝 3강 PDF 31쪽](materials/lecture-pages/lecture-03/page-031.jpg)

</details>

```text
딥러닝
03
딥러닝 프레임워크
4. 그래프 실행 모드의 활용
tf.function을 직접 호출하는 방법
3-5g [3] 학습 단계의 처리 함수 정의
7 def train_step(X, y):
2
3
4
5
6
7
with tf.GradientTape() as t:
y_hat = W * X + b
loss = (y_hat - y) ** 2
grads =t.gradient(loss, [w, b])
w.assign_sub(learning_rate * grads[0])
b.assign_sub(learning_rate * grads[1])
3-5g [4] 학습 표본 집합에 대한 반복 학습
7
2
3
4
train_step_graph = tf.function(train_step)
for i in range(epochs):
for k in range(len(y)):
train_step_graph(x[k], y[k])
한국방송통신대학교
```

### PDF 32쪽

[원본 PDF 32쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=32)

<details>
<summary>32쪽 원본 이미지</summary>

![딥러닝 3강 PDF 32쪽](materials/lecture-pages/lecture-03/page-032.jpg)

</details>

```text
딥러닝
03딥러닝 프레임워크
4. 그래프 실행 모드의 활용
a tf.function을 수식어로 사용하는 방법
3-5b [3] 학습 단계의 처리 함수 정의
1 etf.function
2 def train_step(X, y):
3
with tf.GradientTape() as t:
4
y_hat = w * x + b
5
loss = (y_hat - y) ** 2
6
grads = t.gradient(loss, [W, b])
7
w.assign_sub(1earning_rate * grads[0])
8
b.assign_sub(learning_rate * grads[1])
한국방송통신대학교
```

### PDF 33쪽

[원본 PDF 33쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=33)

<details>
<summary>33쪽 원본 이미지</summary>

![딥러닝 3강 PDF 33쪽](materials/lecture-pages/lecture-03/page-033.jpg)

</details>

```text
04
Keras를 이용한
모델의 구현
한국방송통신대학교
geep
learning
```

### PDF 34쪽

[원본 PDF 34쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=34)

<details>
<summary>34쪽 원본 이미지</summary>

![딥러닝 3강 PDF 34쪽](materials/lecture-pages/lecture-03/page-034.jpg)

</details>

```text
딥러닝
03
딥러닝 프레임워크
1. Keras의 개요
0 Keras란?
• 신경망 구현을 위한 고수준 오픈소스 라이브러리
• 2.4 버전부터는 텐서플로만 지원
• 3.0 버전부터는 텐서플로, 파이토치 등 다수의 프레임워크 지원
• 텐서플로의 tf.keras 모듈에서 제공됨
• 여러 가지 신경망 증, 활성함수, 손실함수, 최적화기 등을 제공
a Keras를 이용하여 신경망 모델을 구성하는 방법
• tf.keras. Sequential 클래스를 이용하여 순차적으로 연결된
모델을 구성하는 방법
• 함수형(functional) API를 이용하여 모델을 구성하는 방법
• 서브클래싱(subclassing) API를 이용하여 모델을 구성하는 방법
{노 한국방송통신대학교
```

### PDF 35쪽

[원본 PDF 35쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=35)

<details>
<summary>35쪽 원본 이미지</summary>

![딥러닝 3강 PDF 35쪽](materials/lecture-pages/lecture-03/page-035.jpg)

</details>

```text
딥러닝
03
딥러닝 프레임워크
2. 예: 텐서플로를 이용한 다층 퍼셉트론 구현
구현할 다중 퍼셉트론
X1
(L
Softmax
X2
Input
Dense
Dense
난 한국방송통신대학교
- J2
- 83
```

### PDF 36쪽

[원본 PDF 36쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=36)

<details>
<summary>36쪽 원본 이미지</summary>

![딥러닝 3강 PDF 36쪽](materials/lecture-pages/lecture-03/page-036.jpg)

</details>

```text
딥러닝
03딥러닝 프레임워크
2. 예: 텐서플로를 이용한 다층 퍼셉트론 구현
0 사용할 Keras 모듈
from tensorflow import keras
from tensortlow.keras import layers, optimizers, 1osses
• keras: 텐서플로에서 제공되는 Keras 모듈
• layer s: 모델 구성에 필요한 다양한 층 클래스를 제공하는 모듈
• optimizers: 다양한 최적화기 클래스를 제공하는 모듈
• losses: 다양한 손실함수 클래스를 제공하는 모듈
4 한국방송통신대학교
```

### PDF 37쪽

[원본 PDF 37쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=37)

<details>
<summary>37쪽 원본 이미지</summary>

![딥러닝 3강 PDF 37쪽](materials/lecture-pages/lecture-03/page-037.jpg)

</details>

```text
딥러닝
03딥러닝 프레임워크
2. 예: 텐서플로를 이용한 다층 퍼셉트론 구현
tf.keras. Sequential 클래스를 이용한 모델 구성
•tf.keras.Sequential 클래스
tf.keras. Sequential(layers=None, name=None)
• 순차적으로 층이 연결된 모델을 구성하는 클래스
• layers: 모델에 연결할 층의 리스트
- name: 생성된 모델의 이름
예 bp-model_tf = tf.keras. Sequential()
4 한국방송통신대학교
```

### PDF 38쪽

[원본 PDF 38쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=38)

<details>
<summary>38쪽 원본 이미지</summary>

![딥러닝 3강 PDF 38쪽](materials/lecture-pages/lecture-03/page-038.jpg)

</details>

```text
딥러닝
03딥러닝 프레임워크
2. 예: 텐서플로를 이용한 다층 퍼셉트론 구현
tf.keras. Sequential 클래스를 이용한 모델 구성
- tf .keras.layers.InputLayer 클래스
tf.keras. layers.InputLayer(input_shape=None, name=None)
• 네트워크의 진입점으로 사용할 층을 구성하기 위한 클래스
• input_shape: 입력의 형태 지정
• 텐서플로 2.16버전 이후: shape으로 변경
• name: 생성된 입력층의 이름
• tf.keras.Input (Shape=None, name=None) 사용 권장
예 in_layer = tf.keras. layers.InputLayer(input_shape=(2,))
예
in_layer = tf.keras. Input(shape=(2, ))
다 한국방송통신대학교
```

### PDF 39쪽

[원본 PDF 39쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=39)

<details>
<summary>39쪽 원본 이미지</summary>

![딥러닝 3강 PDF 39쪽](materials/lecture-pages/lecture-03/page-039.jpg)

</details>

```text
딥러닝
03딥러닝 프레임워크
2. 예: 텐서플로를 이용한 다층 퍼셉트론 구현
a tf.keras. Sequential 클래스를 이용한 모델 구성
- tf.keras. layers.Dense 클래스
tf.keras.layers.Dense(units, activation=None, use_bias=True,
kernel.
_initializer='glorot_uniform',
bias_initializer='zeros')
• 은닉층 및 출력층을 위한 완전연결층을 구성하기 위한 클래스
• units: 출력의 수(뉴런의 수)
• activation: 사용할 활성함수
• use_bias: 바이어스 사용 여부
- kernel_initializer, bias_initializer: 가중치 및 바이어스의
초기화 방법 설정
예
h_layer = tf.keras.layers.Dense(4, activation='sigmoid')
한국방송통신대학교
```

### PDF 40쪽

[원본 PDF 40쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=40)

<details>
<summary>40쪽 원본 이미지</summary>

![딥러닝 3강 PDF 40쪽](materials/lecture-pages/lecture-03/page-040.jpg)

</details>

```text
딥러닝
03
딥러닝 프레임워크
2. 예: 텐서플로를 이용한 다층 퍼셉트론 구현
a tf.keras. Sequential 클래스를 이용한 모델 구성
X
②
221
Input
00%
Dense
83
Dense
bp_model_tf = keras. Sequential()
bp_modeL_tf.add(keras.Input (shape=(2,)))
bp_model_tf.add(layers.Dense(4, activation='sigmoid'))
bp_model_tf.add(layers.Dense(nclasses, activation='sof tmax'))
한국방송통신대학교
```

### PDF 41쪽

[원본 PDF 41쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=41)

<details>
<summary>41쪽 원본 이미지</summary>

![딥러닝 3강 PDF 41쪽](materials/lecture-pages/lecture-03/page-041.jpg)

</details>

```text
딥러닝
03
딥러닝 프레임워크
2. 예: 텐서플로를 이용한 다층 퍼셉트론 구현
a tf.keras. Sequential 클래스를 이용한 모델 구성
X
②
221
83
Input
Dense
Dense
bp_model_tf = keras.Sequential([
layers. Input (shape=(2,)),
layers.Dense(4, activation='sigmoid'),
layers.Dense(nclasses, activation='Softmax')
])
한국방송통신대학교
```

### PDF 42쪽

[원본 PDF 42쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=42)

<details>
<summary>42쪽 원본 이미지</summary>

![딥러닝 3강 PDF 42쪽](materials/lecture-pages/lecture-03/page-042.jpg)

</details>

```text
딥러닝
03
딥러닝 프레임워크
2. 예: 텐서플로를 이용한 다층 퍼셉트론 구현
0 함수형 API를 이용한 모델 구성
• 다양한 형태의 층과 비순차적 연결이 존재하는 모델의 구성에 활용
예. 잔차 학습 블록
X
5
Layer-1
ReLU
identity
Layer-2
ReLU
~
• 각 층의 출력에 해당하는 텐서를 이어지는 층의 인스턴스에
전달하는 형식으로 그래프를 구성
4 한국방송통신대학교
```

### PDF 43쪽

[원본 PDF 43쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=43)

<details>
<summary>43쪽 원본 이미지</summary>

![딥러닝 3강 PDF 43쪽](materials/lecture-pages/lecture-03/page-043.jpg)

</details>

```text
딥러닝
03딥러닝 프레임워크
2. 예: 텐서플로를 이용한 다층 퍼셉트론 구현
• 함수형 API를 이용한 모델 구성
②
X2
Input
Dense
Dense
inputs = keras. Input (shape=(2, ))
h = layers.Dense(4, activation='sigmoid')(inputs)
y = layers.Dense(nclasses, activation='softmax')(h)
bp_model_tf = keras.Model(inputs, y)
한국방송통신대학교
```

### PDF 44쪽

[원본 PDF 44쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=44)

<details>
<summary>44쪽 원본 이미지</summary>

![딥러닝 3강 PDF 44쪽](materials/lecture-pages/lecture-03/page-044.jpg)

</details>

```text
딥러닝
03딥러닝 프레임워크
2. 예: 텐서플로를 이용한 다층 퍼셉트론 구현
0 서브클래싱 API를 이용한 모델 구성
• tf.keras.Model 클래스의 서브클래스로 목적에 맞게 설계된 모델
클래스를 선언하는 것
class BP_iris(keras.Model) :
def_
Iinit.
I(self):
super(BP_iris, self).__init__()
selt.n_layer = layers.Dense(4, activation='sigmoid')
selt.o_layer = layers.Dense(nclasses, activation='Softmax')
def call(self, X):
x = self.h_layer(x)
return self.o_layer(x)
bp_model_tf = BP_iris()
4 한국방송통신대학교
```

### PDF 45쪽

[원본 PDF 45쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=45)

<details>
<summary>45쪽 원본 이미지</summary>

![딥러닝 3강 PDF 45쪽](materials/lecture-pages/lecture-03/page-045.jpg)

</details>

```text
딥러닝
03딥러닝 프레임워크
2. 예: 텐서플로를 이용한 다층 퍼셉트론 구현
• 모델의 컴파일
• 모델의 훈련을 위한 설정
tf.keras.Model.compile(optimizer='rmsprop',
loss=None, metrics=None)
• 주요 파라미터
- optimizer: 최적화기를 지정하는 문자열 또는 최적화기
인스턴스
• loss: 손실함수를 지정하는 스트링 또는 손실함수 인스턴스
• metrics: 훈련 및 테스트 과정에서 사용할 평가 척도의 리스트
예
bp_model_tf.compile(optimizer=optimizers.SGD(9.1, momentum=0.9),
1oss=losses.Spar seCategoricalCrossentropy(),
metrics=['accuracy'])
산 한국방송통신대학교
```

### PDF 46쪽

[원본 PDF 46쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=46)

<details>
<summary>46쪽 원본 이미지</summary>

![딥러닝 3강 PDF 46쪽](materials/lecture-pages/lecture-03/page-046.jpg)

</details>

```text
딥러닝
03딥러닝 프레임워크
2. 예: 텐서플로를 이용한 다층 퍼셉트론 구현
0 모델의 훈련
• 지정된 에폭(epoch)만큼 모델의 훈련을 반복함
tf.keras.Model.fit(x, y, batch_size, epochs, verbose,
validation_split, validation_data, shuffle)
• 주요 파라미터
• x,y: 학습 데이터(입력 데이터와 레이블)
• batch_size: 미니배치 크기(기본값은 32)
• epochs: 전체 학습 데이터를 몇 번 반복하여 훈련할지 지정함
• verbose: 훈련 진행 정보 출력 방식 설정
• validation_split: X,y에 제공된 데이터 중 검증용 데이터의 비율
• validat ion_data: 검증용 데이터 및 레이블의 튜플
• shuffle: 데이터 순서를 섞은 후 훈련할 것인지 지정(기본값은 True)
한국방송통신대학교
```

### PDF 47쪽

[원본 PDF 47쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=47)

<details>
<summary>47쪽 원본 이미지</summary>

![딥러닝 3강 PDF 47쪽](materials/lecture-pages/lecture-03/page-047.jpg)

</details>

```text
딥러닝
03 딥러닝프레임워크
2. 예: 텐서플로를 이용한 다층 퍼셉트론 구현
0 모델의 훈련
• 지정된 에폭(epoch)만큼 모델의 훈련을 반복함
tf.keras.Model.fit(x, y, batch_size, epochs, verbose,
validation_split, validation_data, shuffle)
• 반환되는 결과
• History 객체: 매 에폭에서의 손실 및 평가척도 값(훈련 및 검증)을
담고 있는 객체
예 bp_model_tf.fit(x_tr, y_tr, batch_size=15, epochs=1000,
verbose=2, Validation_data=(X_val, y_val))
난 한국빙송통신대학교
```

### PDF 48쪽

[원본 PDF 48쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=48)

<details>
<summary>48쪽 원본 이미지</summary>

![딥러닝 3강 PDF 48쪽](materials/lecture-pages/lecture-03/page-048.jpg)

</details>

```text
딥러닝
03딥러닝 프레임워크
2. 예: 텐서플로를 이용한 다층 퍼셉트론 구현
• 훈련된 모델을 이용한 분류
• 입력 데이터에 대한 출력을 추론(예측)함
tf.keras.Model.predict(x, batch_size, verbose)
• 주요 파라미터
• x: 입력 데이터 집합이 저장된 Numpy 배열
•batchsize: 미니배치 크기(기본값은 32)
• verbose: 추론 진행 정보 출력 방식 설정
• 반환되는 결과
• 예측한 출력이 저장된 Numpy 배열
예
y_hat = bp_modeL_tf.predict(X_val, verbose=0)
y_hat_lbls = np.array([np.argmax(y_hat[k])
for k in range(len(X_val))])
다 한국방송통신대학교
```

### PDF 49쪽

[원본 PDF 49쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=49)

<details>
<summary>49쪽 원본 이미지</summary>

![딥러닝 3강 PDF 49쪽](materials/lecture-pages/lecture-03/page-049.jpg)

</details>

```text
휴정리하기
• 텐서플로와 같은 딥러닝 프레임워크를 사용하면 딥러닝 모델의
구성과 학습 등에 필요한 여러 가지 유용한 기능을 활용할 수
있다.
• 텐서는 동일 자료형의 데이터를 저장하는 다차원 배열이며,
모델의 파라미터, 입력, 중간 계산 결과 등을 저장하는 용도로
활용된다.
• tf.GradientTape API를 이용하여 자동 미분을 할 수 있다.
• 그래프 실행 모드를 이용하면 계산 성능을 높일 수 있다.
• tf.function을 이용하여 즉시 실행 모드의 프로그램을
그래프로 변환할 수 있다.
4 한국방송통신대학교
```

### PDF 50쪽

[원본 PDF 50쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=50)

<details>
<summary>50쪽 원본 이미지</summary>

![딥러닝 3강 PDF 50쪽](materials/lecture-pages/lecture-03/page-050.jpg)

</details>

```text
정리하기
• Keras는 딥러닝 모델을 편리하게 구성하고 훈련하는 데 유용한
고수준 오픈소스 라이브러리로서, 여러 가지 신경망 층,
활성함수, 손실함수, 최적화기 등을 제공한다.
• 순차적으로 구성되는 단순한 모델은 tf.keras. Sequential
클래스를 이용하여 구성할 수 있다.
• 복잡한 구조의 모델을 구성하려면 Keras의 함수형 API 또는
서브클래싱 API를 이용할 수 있다.
난 한국빙송통신대학교
```

### PDF 51쪽

[원본 PDF 51쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_03%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=51)

<details>
<summary>51쪽 원본 이미지</summary>

![딥러닝 3강 PDF 51쪽](materials/lecture-pages/lecture-03/page-051.jpg)

</details>

```text
04)
강
다음시간안내
딥러닝의 학습 기술(1)
한국빙송통신대학교
geep
learning
```
