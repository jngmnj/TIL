# 7강. 합성곱 신경망 2: LeNet-5

- 과목: 딥러닝
- 원본: [강의 PDF](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf) · 32쪽
- 작성 방식: PDF 기반 핵심 정리 + 전체 페이지 변환

## 핵심 정리

각 축 출력 크기는 (32−5)/1+1=28이다. LeNet-5의 C1은 이러한 공간 크기를 갖는 특징 맵을 만든다.

필터 개수는 출력 채널 수에, 필터 크기·보폭·패딩은 공간 크기에 영향을 준다.

## 복습 질문

1. 32×32 입력에 5×5 필터, 보폭 1, 패딩 0을 적용하면 출력의 공간 크기는?
2. 다음 설명은 옳은가? 특징 맵의 개수와 각 특징 맵의 가로·세로 크기는 같은 개념이다.

<details>
<summary>정답과 해설</summary>

1. **28×28** 각 축 출력 크기는 (32−5)/1+1=28이다. LeNet-5의 C1은 이러한 공간 크기를 갖는 특징 맵을 만든다.
2. **X** 필터 개수는 출력 채널 수에, 필터 크기·보폭·패딩은 공간 크기에 영향을 준다.

</details>

## PDF 전체 강의 내용

아래는 원본의 모든 페이지를 순서대로 옮긴 자료입니다. 페이지별 이미지는 수식·도표·코드의 배치를 보존합니다. 변환 텍스트는 OCR 인식 결과로 오탈자, 수식·표의 순서 오류가 있을 수 있습니다. 정확한 표기와 시각 정보는 각 페이지 이미지 또는 PDF를 확인하세요.

원본 PDF와 페이지 이미지는 `materials/` 아래에 있어 Git 추적에서 제외됩니다.

### PDF 1쪽

[원본 PDF 1쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=1)

<details>
<summary>1쪽 원본 이미지</summary>

![딥러닝 7강 PDF 1쪽](materials/lecture-pages/lecture-07/page-001.jpg)

</details>

```text
07
강
딥러닝
합성곱 신경망(2)
한국방송통신대학교에듀테크학과 우호성 교수
난 한국방송통신대학교
geep
learning
```

### PDF 2쪽

[원본 PDF 2쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=2)

<details>
<summary>2쪽 원본 이미지</summary>

![딥러닝 7강 PDF 2쪽](materials/lecture-pages/lecture-07/page-002.jpg)

</details>

```text
1
0)학습목차
LeNet-5모델의 구성 및 특징
LeNet-5모델의 구현
산 한국방송통신대학교
deep
learning
```

### PDF 3쪽

[원본 PDF 3쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=3)

<details>
<summary>3쪽 원본 이미지</summary>

![딥러닝 7강 PDF 3쪽](materials/lecture-pages/lecture-07/page-003.jpg)

</details>

```text
01
LeNet-5 모델의
구성 및 특징
4 한국방송통신대학교
deeP
learning
```

### PDF 4쪽

[원본 PDF 4쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=4)

<details>
<summary>4쪽 원본 이미지</summary>

![딥러닝 7강 PDF 4쪽](materials/lecture-pages/lecture-07/page-004.jpg)

</details>

```text
딥러닝
07합성곱신경망2
1. LeNet-5의 구조
0 LeNet 5란?
• 얀르쿤(YannLeCun) 연구팀이 1998년에 개발한합성곱 신경망 모델로,
손글씨이미지를분류하기위해고안
• LeNet-1, LeNet-4,여러개의 분류기를 사용하는 Boosted LeNet-4등
다양한 버전이 존재함
INPUT
32X32
C1: feature maps
6@28x28
C3:1. maps 16@10x10
S4: 1. maps 16@5x5
2:1. map
@14x1
126laye Fe: layer SyTPUT
Convolutions
Subsampling
Convolutions
Full connection
| Gausian comecions
Subsampling
Full connection
한국방송통신대학교
```

### PDF 5쪽

[원본 PDF 5쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=5)

<details>
<summary>5쪽 원본 이미지</summary>

![딥러닝 7강 PDF 5쪽](materials/lecture-pages/lecture-07/page-005.jpg)

</details>

```text
딥러닝
07합성곱신경망2
1. LeNet-5의 구조
0 LeNet 5란?
• LeNet- 5는 손글씨 숫자이미지를입력받아, 먼저 선•곡선같은 작은 특징을 찾고,
점점 숫자의형태를 요약한 뒤, 마지막에 0부터 9중 하나로 분류하는 모델
단계
이미지 입력
특징 찾기
크기 줄이기
판단하기
설명
손글씨 숫자 그림을 넣음
Input
선, 곡선, 모서리 등을 탐색
C1, C3, C5
중요한 정보만 남기고 요약
S2,54
추출된 특징을 바탕으로 숫자 분류 F6, Output
실제 계층
4 한국방송통신대학교
```

### PDF 6쪽

[원본 PDF 6쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=6)

<details>
<summary>6쪽 원본 이미지</summary>

![딥러닝 7강 PDF 6쪽](materials/lecture-pages/lecture-07/page-006.jpg)

</details>

```text
딥러닝
07합성곱신경망2
1. LeNet-5의 구조
u LeNet 5모델의 세부내용
• 합성곱(Convolution)과샘플링(Sampling)을 반복적으로 거친 후 완전연결을
통해 분류를 수행하는 구조
층
종류
특징 맵
크기
혹은 개수
필터 크기
INPUT
C1
S2
C3
54
C5
F6
OUTPUT
입력
합성곱
평균풀링
합성곱
평균풀링
합성곱
완전연결
출력
1
6
6
16
16
120
-
-
32X32
28x28
14x14
10X10
5X5
1×1
84개
10개
-
5X5
2x2
5x5
2x2
5x5
스트
활성
라이드
함수
-
-
1
Tanh
2
-
1
Tanh
가우시안 연결 혹은
방사형 기저함수
-
RBF
다 한국방송통신대학교
```

### PDF 7쪽

[원본 PDF 7쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=7)

<details>
<summary>7쪽 원본 이미지</summary>

![딥러닝 7강 PDF 7쪽](materials/lecture-pages/lecture-07/page-007.jpg)

</details>

```text
딥러닝
07
합성곱신경망2
2. LeNet-5의 계증
0 입력(Input)
• MNIST는 60,000개의학습데이터셋과 10,000개의 테스트데이터셋으로 구성
0~9까지의값을갖는2828크기의데이터
• LeNet-5은 입력 크기는 32x32로 MNIST 데이터셋에 패딩을 넣어 32x32의
중앙에 위치시켜처리
INPUT
32×32
C1: feature maps
6@28x28
C3: f. maps 16@10x10
S2:1. maps
6@14x14
S4: 1. maps 16@5x5
CS: layer F6: layer OUTPUT
Convolutions
Subsampling
Convolutions
Full connection
Subsampling
Full connection
Gaussian connections
한국방송통신대학교
```

### PDF 8쪽

[원본 PDF 8쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=8)

<details>
<summary>8쪽 원본 이미지</summary>

![딥러닝 7강 PDF 8쪽](materials/lecture-pages/lecture-07/page-008.jpg)

</details>

```text
딥러닝
07
합성곱신경망2
2. LeNet-5의 계증
0 입력(Input)
• MNIST는 60,000개의학습데이터셋과 10,000개의 테스트데이터셋으로 구성
0~9까지의값을갖는2828크기의데이터
• LeNet-5은 입력 크기는 32x32로 MNIST 데이터셋에 패딩을 넣어 32x32의
중앙에 위치시켜처리
0
/
2
2
2 2
33 3 3 3
3
니
4ky
5
5
5
6
6
6
1777
8 888
8
7
8
99
9
9
222
333
*
시
4
7
?
7
8
9
8
9
9
0123950789
한국방송통신대학교
```

### PDF 9쪽

[원본 PDF 9쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=9)

<details>
<summary>9쪽 원본 이미지</summary>

![딥러닝 7강 PDF 9쪽](materials/lecture-pages/lecture-07/page-009.jpg)

</details>

```text
딥러닝
07합성곱신경망D
2. LeNet-5의 계층
0 Cl:Feature maps
• 5x5필터 6개, 스트라이드 1, 패딩 0,활성함수 tanh 적용
• 합성곱 연산 후의 특징 맵의 크기는 28x28x6
특징 맵의 크기 = 입력된 데이터 크기 필터크기 + 2x 패딩값+ 1
스트라이드
INPUT
32X32
Ci feature maps
6@28×28
C3: 1. maps 16@10x10
S4: 1. maps 16@5×5
S2:1. maps
10 1
011
0
2a be F& layer SUTPUT
00
0110C
Image
Convolved
Feature
Convolutions
Subsampling
Convolutions
Subsampling
Full conection
Full connection
Gaussian connections
한국방송통신대학교
```

### PDF 10쪽

[원본 PDF 10쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=10)

<details>
<summary>10쪽 원본 이미지</summary>

![딥러닝 7강 PDF 10쪽](materials/lecture-pages/lecture-07/page-010.jpg)

</details>

```text
딥러닝
07 합성곱신경망
2. LeNet-5의 계층
- S2: Feature maps
• 6개의 28x28 크기의 특징 맵에 대해 2x2 평균 풀링, 스트라이드 2로
설정하여 수행
• 특징맵 6개는 28x28 - 14x14로 축소
특징 맵의 크기 = 입력된 데이터 크기-풀링 크기 + 1
스트라이트
입력
INPUT
32x32
C1: feature maps
6@28×28
C3:¼ maps 16@10x10
S4: 1. maps 16@5x5
S2:f. maps
6@14x14
120 ayer F. layer OUTPUT
2
(나) 평균 풀링
Convolutions
uesamping
Convolutions
Subsampling
Full connection
Full connection
Gaussian connections
한국방송통신대학교
결과
```

### PDF 11쪽

[원본 PDF 11쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=11)

<details>
<summary>11쪽 원본 이미지</summary>

![딥러닝 7강 PDF 11쪽](materials/lecture-pages/lecture-07/page-011.jpg)

</details>

```text
딥러닝
07합성곱신경망2
2. LeNet-5의 계층
a C3:Feature maps
• 이계층에서 수행되는 연산은 LeNlet-5만의 독특한방식으로,합성곱연산은
선택적으로 적용
• 6개의 14x14특징맵에 5X5필터를 통해합성곱 연산 수행
• 활성함수 Tanh
• 16개의 10x10크기의 특징맵생성
INPUT
32X32
C1: teature maps
6@28x28
C3:1. maps 16@10x10
S4: 1. maps 16@5x5
S2:1. maps
6@14x14
120
126 ayer 6. layer eyTPUT
Convolutions
Subsampling
Convolutions/
Subsampling
Full connection
Full connection
Gaussian connections
한국방송통신대학교
```

### PDF 12쪽

[원본 PDF 12쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=12)

<details>
<summary>12쪽 원본 이미지</summary>

![딥러닝 7강 PDF 12쪽](materials/lecture-pages/lecture-07/page-012.jpg)

</details>

```text
딥러닝07 합성곱신경망0
2. LeNet-5의 계층
• C3: Feature maps
• 모든 특징 맵의 연결을 제한시킴으로써, 연산량을 줄임
• 서로 다른 입력값을 취하므로, 각 특징 맵의 결과는 서로 다른 특징을
상호보완적으로 추출함
2
5
0 1
2
3 456
7 8 9 10 11 12 13 14 15
X
X X X
XXXX XX
X X
X X X
XXXX Y
X X X
X X X
X
X X X
X X X
XX X X
XXX
X X X
XX X X
XX X
X X X
XX X X
XX X
(X축 : 합성곱을 통해 생성되는 특징맵 16개, Y축 : S2에서 축소된 특징맵 6개)
난 한국방송통신대학교
```

### PDF 13쪽

[원본 PDF 13쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=13)

<details>
<summary>13쪽 원본 이미지</summary>

![딥러닝 7강 PDF 13쪽](materials/lecture-pages/lecture-07/page-013.jpg)

</details>

```text
딥러닝
07합성곱신경망2
2. LeNet-5의 계증
0 C3:Feature maps
- 예를 들면, 160~15)개 중0번째 특징맵을 계산하기 위해 0번, 1번, 2번의
입력만 활용하여 계산
0
연 도
2
2
45
3
4
5
한국방송통신대학교
```

### PDF 14쪽

[원본 PDF 14쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=14)

<details>
<summary>14쪽 원본 이미지</summary>

![딥러닝 7강 PDF 14쪽](materials/lecture-pages/lecture-07/page-014.jpg)

</details>

```text
딥러닝
07합성곱신경망
2. LeNet-5의 계증
그 SA:Featture maps
• 16개의 10x 10특징맵에 스트라이드 2로 설정하여, 2x2 평균 풀링 적용
• 16개의5x5크기 특징맵으로 축소
INPUT
32X32
C1: feature maps
6@28×28
C3:1. maps 16@10x10.
S4:1.maps 16@5x5
S2:1. maps
6@14×14
C5: layer
120
Falayer STPUT
Convolutions
Subsampling
Convolutions
Full conection
Gausian comections
Subsampling
Full connection
한국방송통신대학교
```

### PDF 15쪽

[원본 PDF 15쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=15)

<details>
<summary>15쪽 원본 이미지</summary>

![딥러닝 7강 PDF 15쪽](materials/lecture-pages/lecture-07/page-015.jpg)

</details>

```text
딥러닝
07합성곱신경망2
2. LeNet-5의 계증
a C5 Layer(Convolution)
• 16개의 5x5 특징 맵에 5x5 필터를 통해합성곱 연산적용
• 활성함수 Tanh
• 120개의 1x] 특징맵생성
INPUT
32X32
C1: feature maps
6@28×28
C3:1. maps 16@10x10
S4:1. maps 16@5x5
2:1. map
@14×1
I CS: layer
170
Fly layer SUTPUT
8f
Convolutions
Subsampling
Ful connection
Gaussian connections
Convolutions
Subramping/
Full connection
한국방송통신대학교
```

### PDF 16쪽

[원본 PDF 16쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=16)

<details>
<summary>16쪽 원본 이미지</summary>

![딥러닝 7강 PDF 16쪽](materials/lecture-pages/lecture-07/page-016.jpg)

</details>

```text
딥러닝
07 합성곱신경망
2. LeNet-5의 계증
0 F6Layer(Fully-Connected)
• C5의 결과인 1x1 크기의 120개 특징 맵을 84개의 유닛에 연결
INPUT
32X32
C1: feature maps
6@28×28
C3:1. maps 16@10x10
S4: 1. maps 16@5x5
S2:1. maps
6@14×14
126aye Fa layer ayTrur
Convolutions
Subsampling
Convolutions
Full conneclon
Subsampling
Full connection
Gaussian connections
한국방송통신대학교
```

### PDF 17쪽

[원본 PDF 17쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=17)

<details>
<summary>17쪽 원본 이미지</summary>

![딥러닝 7강 PDF 17쪽](materials/lecture-pages/lecture-07/page-017.jpg)

</details>

```text
딥러닝
07합성곱신경망2
2. LeNet-5의 계층
0 출력(Output)
• 84개 유닛을 활성함수인 방사형 기저 함수를 통해 10개의 유닛
(MNIST 데이터셋의0~9)으로 출력
• Theoutput layerisasoafully connected layer,withatotal of 10nodes, which
respectivelyrepresent thenumbersOto 9,andlif the value of nodeiis 0, the
result of networkrecognitionisthenumberi.Aradialbasisfunction (RBF)
network connectionis used.
INPUT
32X32
1: teature maps
5@28x28
C3: 1. maps 16@10x10
S4: 1. maps 16@5x5
52:1. maps
6@14x14
CS: layer
120
F6: layer
6OUTPUT
84
10
Convolutions
Subsampling
Convolutions
Subsampling
/
Gaussian connections
Full connection,
Full connection
한국방송통신대학교
```

### PDF 18쪽

[원본 PDF 18쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=18)

<details>
<summary>18쪽 원본 이미지</summary>

![딥러닝 7강 PDF 18쪽](materials/lecture-pages/lecture-07/page-018.jpg)

</details>

```text
딥러닝
07
합성곱신경망(2
2. LeNet-5의 계증
• 방사형 기저 함수
• 입력값과 가중치 사이의 거리에 기반하여값을 계산하는 함수
• 비선형 방정식을 근사하기 위해 사용되며,높은 차원의입력 데이터를
저치원공간으로사상하는데사용
• 입력 층과 HiddenLayer
[ Input layer)
[ Hidden layer ]
[ Output layer ]
사이에는 가중치 없음
Win
• Hidden Layer 1개
저
- MLP보다학습이빠름
*,
• 선형 출력층
-* 가중치 계산용이
•
• 유클리드 거리
p..
4 한국방송통신대학교
```

### PDF 19쪽

[원본 PDF 19쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=19)

<details>
<summary>19쪽 원본 이미지</summary>

![딥러닝 7강 PDF 19쪽](materials/lecture-pages/lecture-07/page-019.jpg)

</details>

```text
딥러닝
합성곱신경망2
2. LeNet-5의 계층
현대CNN에서 자주 사용하는 방식
• RBF는 입력 특징이각숫자 클래스의 대표적인 모양과 얼마나가까운지를
거리로판단하는 방식
• 반면 Softax는 각숫자일 가능성을 확률처럼 표현함
• 요즘에는 분류 문제에서 Softmax와 Cross-entropy를 더 많이 사용
구분
출력 방식
손실함수
해석
LeNet-5 원형
RBF 기반 출력
MSE 계열
입력이 각 숫자 클래스와
얼마나 가까운지 판단
현대
Softmax 출력
Cross-entropy
각 클래스일 확률을 계산
난 한국방송통신대학교
```

### PDF 20쪽

[원본 PDF 20쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=20)

<details>
<summary>20쪽 원본 이미지</summary>

![딥러닝 7강 PDF 20쪽](materials/lecture-pages/lecture-07/page-020.jpg)

</details>

```text
02
LeNet-5 모델의 구현
산 한국빙송통신대학교
geep
learning
```

### PDF 21쪽

[원본 PDF 21쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=21)

<details>
<summary>21쪽 원본 이미지</summary>

![딥러닝 7강 PDF 21쪽](materials/lecture-pages/lecture-07/page-021.jpg)

</details>

```text
딥러닝
07
합성곱신경망2
1. LeNet-5
LeNet 5 개념도
INPUT
32×32
C1: feature maps
6@28×28
C3: 1. maps 16@10x10
S4: 1. maps 16@5x5
S2:1. mi
601480P5
126 ayer Fe ayar SyTPUT
Convolutions
Subsampling
Convolutions
Full connection
Gaussian connections
Subsampling
Full connection
"
3
3
3
3
3
10t
3
난 한국방송통신대학교
```

### PDF 22쪽

[원본 PDF 22쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=22)

<details>
<summary>22쪽 원본 이미지</summary>

![딥러닝 7강 PDF 22쪽](materials/lecture-pages/lecture-07/page-022.jpg)

</details>

```text
딥러닝
07
합성곱신경망?
2. LeNet-5의 구현
0 패키지 불러오기
1
import numpy as np
2
from tensorflow import keras
3
from keras.datasets import mnist
4
from keras.models import Sequential
5
from keras.layers import Conv2D, MaxPooling2D, Dense, Flatten, Layer
6
from keras import backend as K
7
import tensorflow as tf
• Keras는 딥러닝 모델을 쉽게 구축하고학습할 수 있도록 도와주는
라이브러리
• MNIST 데이터셋은 손글씨 숫자이미지데이터셋으로, 별도의
다운로드 없이 keras.datasets을 통해 사용할 수 있음
• LeNet-5는 Sequential, Conv2D,MaxPodling2D, Dense,Flatten
등으로 구성
• 모델의입력 데이터를 처리하기 위해numpy를 import
4 한국방송통신대학교
```

### PDF 23쪽

[원본 PDF 23쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=23)

<details>
<summary>23쪽 원본 이미지</summary>

![딥러닝 7강 PDF 23쪽](materials/lecture-pages/lecture-07/page-023.jpg)

</details>

```text
딥러닝
07합성곱신경망2
2. LeNet-5의 구현
그 데이터 준비하기
(x_train, y_train), (x_test, y_test)= mnist.load_data()
• mistload_datal)을 통해 MINIST 데이터셋 호출
• Xtrain과xtest는 이미지데이터
• y_train과y.test는 해당 이미지에 대한레이블(범주)데이터
000000000000000
11 11111
II1111
2222222222
222222
33333333338 3 3 3 3 3
448444444 4 4 4 9 4 4 4
ss5ssssbsyssrsss
66666666b6e6666k
888s8888sag gg 8
9 9 9 9 9 9 9 9 9 9
999 9 9 9
한국방송통신대학교
```

### PDF 24쪽

[원본 PDF 24쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=24)

<details>
<summary>24쪽 원본 이미지</summary>

![딥러닝 7강 PDF 24쪽](materials/lecture-pages/lecture-07/page-024.jpg)

</details>

```text
딥러닝07 합성곱신경망2
2. LeNet-5의 구현
• 데이터패딩 및정규화하기
1
2
3
4
5
6
x_train = x_train.reshape(x_train.shape[0], 28, 28, 1)
x_test = x_test.reshape(x_test.shape[0], 28, 28, 1)
x_train = np.pad(x_train, ((0,0),(2,2),(2,2),(0,0)), 'constant')
X_test = np.pad(x_test, ((0,0),(2,2),(2,2),(0,0)), 'constant')
x_train = x_train / 255
x_test = x_test / 255
- reshape() 함수를 사용하여 이미지 데이터의형태를 변경
• np,pad함수를 사용하여 이미지 데이터의상,하,좌,우각각에
2픽셀의 0값으로 이루어진 패딩 추가
• 데이터의값이01의실수값이되도록 255로 정규화
한국방송통신대학교
```

### PDF 25쪽

[원본 PDF 25쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=25)

<details>
<summary>25쪽 원본 이미지</summary>

![딥러닝 7강 PDF 25쪽](materials/lecture-pages/lecture-07/page-025.jpg)

</details>

```text
딥러닝
07합성곱신경망2
2. LeNet-5의 구현
0 레이블 데이터 백터화하기
1
2
y_train = keras.utils.to_categorical(y_train, 10)
y_test = keras.utils.to_categorical(y_test, 10)
• to categorical() 함수는 정수 형태의레이블 데이터를 one-hotencoding
형태로변환함
• 두 번째인자인 10은 MNIST 데이터셋의0부터 9까지의 10개의 레이블
(범주) 수를 의미함
• 예를 들어, 숫자 3에 해당하는 정답레이블(범주)데이터는
[0,0,0,1,0,0,0,0,0,이로변환됨
난 한국방송통신대학교
```

### PDF 26쪽

[원본 PDF 26쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=26)

<details>
<summary>26쪽 원본 이미지</summary>

![딥러닝 7강 PDF 26쪽](materials/lecture-pages/lecture-07/page-026.jpg)

</details>

```text
딥러닝
07합성곱신경망2
2. LeNet-5의 구현
• 클래스 인덱스 방식과 원 핫 인코딩 방식
• 만약특별한 고급학습 기법을 적용할 계획이 없다면, 클래스 인덱스 방식을 사용
구분
클래스 인덱스 방식(Sparse)
원.핫 인코딩 방식(Categorical)
메모리 압도적으로 우수
효율 (숫자 하나만 저장)
연산
매우 빠름
속도
(정답 위치만 쏙 골라 계산)
정답
무조건 하나의 정답만 존재 가능
형태
(100% 개, 100% 고양이)
주요
일반적인 다중 클래스 분류
용도
(대부분의 프로젝트)
낮음
(대부분이 0인 거대한 행렬 저장)
비교적 느림
(0인 부분도 모두 곱셈 연산)
확률적인 정답 표현 가능
(개 70%, 고양이 30%)
레이블 스무딩, 지식 증류(Distillation),
다중 레이블 분류
한국방송통신대학교
```

### PDF 27쪽

[원본 PDF 27쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=27)

<details>
<summary>27쪽 원본 이미지</summary>

![딥러닝 7강 PDF 27쪽](materials/lecture-pages/lecture-07/page-027.jpg)

</details>

```text
딥러닝 07합성곱신경망(2
2. LeNet-5의 구현
• 방사형 기저 함수 클래스 구현하기
1
class RBFLayer(Layer):
2
def init_(self, units, gamma,
**kwargs) :
3
super(RBFLayer, self)•_init_(**kwargs)
4
self.units = units
5
self.gamma = tf.cast(gamma, K.floatx( )) # Changed K.cast_to_floatx to tf.cast
6
def build(self, input_shape):
self.mu = self.add_weight(name='mu', Shape=(int(input_shape[1]), self.units),
8
9
아
거
12
13
14
15
16
17
initializen='uniform', trainable=True)
super(RBFLayer, self).build(input_shape)
def Call(self, inputs):
expanded_inputs = tf.expand_dims(inputs, axis=-1)
diff = expanded_inputs - self.mu
12= tf.reduce_sum(tf.square(diff), axis=1)
res = tf.exp(-1 * self.gamma * 12)
return res
def compute_output_shape(self, input_shape):
return (input_shape[0], self.units)
한국방송통신대학교
```

### PDF 28쪽

[원본 PDF 28쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=28)

<details>
<summary>28쪽 원본 이미지</summary>

![딥러닝 7강 PDF 28쪽](materials/lecture-pages/lecture-07/page-028.jpg)

</details>

```text
딥러닝이
07 합성곱신경망
2. LeNet-5의 구현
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
model = Sequential()
model.add(Conv2D(filters=6, kernel_size=(5, 5), activation='tanh'
, input_shape=(32, 32, 1)))
model.add(Maxpooling2D(pool_size=(2, 2)))
model.add(Conv2D(16, kernel_size=(5, 5), activation='tanh'))
model . add(Maxpooling2D(pool_size=(2, 2)))
model.add(Conv2D(120, kernel_size=(5, 5), activation='tanh'))
model.add(Flatten( ))
mode1. add(Dense(120, activation='tanh'))
model.add(Dense(84, activation='tanh'))
model.add(RBFLayer(10, 0.1)) #model.add(Dense(10, softmax)
- Sequentia()를 생성하고, 여러개의층(ayer)을 차례로 추가하여
모델을 구성
• 논문에서는 AveragePooling 2D( 사용
한국방송통신대학교
```

### PDF 29쪽

[원본 PDF 29쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=29)

<details>
<summary>29쪽 원본 이미지</summary>

![딥러닝 7강 PDF 29쪽](materials/lecture-pages/lecture-07/page-029.jpg)

</details>

```text
딥러닝
07합성곱신경망D
2. LeNet-5의 구현
0 모델 정의하기
model.compile(loss='mean_squared.
_error',optimizer=keras.optimizers.Adam(learning_rate=0.001),metrics=['accuracy'])
2
model.tit(x_train, y_train, epochs=10, batch_size=64, Verbose=1, Validation_data=(x_test, y_test))
• model.compile()을 사용하여 모델을 컴파일
- model.ft()은 모델을 학습하기 위한함수
> Epochs=1은전체 데이터셋을 1번학습하는 것을 의미
> Verbase=1은 학습 과정의 진행 상황을 화면에 출력하도록 설정
4 한국방송통신대학교
```

### PDF 30쪽

[원본 PDF 30쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=30)

<details>
<summary>30쪽 원본 이미지</summary>

![딥러닝 7강 PDF 30쪽](materials/lecture-pages/lecture-07/page-030.jpg)

</details>

```text
딥러닝
07합성곱신경망2
2.LeNet-5의 구현
• 모델 평가하기
1
2
score = model.evaluate(x_test, y_test)
print('테스트 정확도 :', score[1])
• xtest와y.test 데이터를 사용하여 모델을 평가하고,정확도 출력
[?)
✓ 4분
[0]
✓ 2초
nodel.compile(loss='mean_squared_error, opt imizerakeras.opt inizers.Adan(), netrics=['accuracy'])
nodel.fit(x_train, y_train, epochs=5, verbose=1,validat ion_data=(x_test, y_test ))
Epoch 1/5
1875/1875
Epoch 2/5
1875/1875
Epoch 3/5
1875/1875
Epoch 4/5
1875/1875
Epoch 5/5
1875/1875
- 50s 25ms/step - accuracy: 0.9329 - loss: 0.0201 - val_accuracy: 0.9742 - val_loss: 0.0105
- 83s 26ms/step - accuracy: D.9731 - loss: 0.0087 - val_accuracy: 0.9757 - val_loss: 0.0063
- 48s 26ms/step - accuracy: 0.9777 - loss: 0.0057 - val_accuracy: 0.9813 - val_loss: 0.0046
- 45s 24ms/step - accuracy: 0.9819 - loss: 0.0043 - val_accuracy: 0.9838 - val_loss: 0.0039
- 46s 25ms/step - accuracy: 0.9843 - loss: 0.0036 - val_accuracy: 0,9850 - val_loss: 0.0035
ckeras.src.callbacks.history.History at Dx7eal 59f49130>
score = model.evaluate(x_test, y_test)
print('테스트 정확도 :', score[l])
313/313
테스트 정확도 : 0.9850000143051147
2s 8ms/step - accuracy: 0.9850 - loss: 0.0035
한국방송통신대학교
```

### PDF 31쪽

[원본 PDF 31쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=31)

<details>
<summary>31쪽 원본 이미지</summary>

![딥러닝 7강 PDF 31쪽](materials/lecture-pages/lecture-07/page-031.jpg)

</details>

```text
국정리하기
• LeNet-5는 안르쿤 연구팀이 1998년에 개발한합성곱 신경망알고리즘이다.
• LeNet-5는입력,합성곱증 3개(C1,C3,C5),평균 풀링증 2개(S2,S4),
완전연결증(F6), 출력으로 구성된다.
• C는 LeNet-5만의 독특한 방식으로 합성곱 연산은 선택적으로 적용되며,
이를 통해 연산량감소 및 상호보완적인 특징을 추출한다.
• LeNet-5는합성곱층과 완전연결층의 활성함수로 Tanh와 RBF를
적용하였다.
난 한국빙송통신데학교
```

### PDF 32쪽

[원본 PDF 32쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=32)

<details>
<summary>32쪽 원본 이미지</summary>

![딥러닝 7강 PDF 32쪽](materials/lecture-pages/lecture-07/page-032.jpg)

</details>

```text
08
강
다음시간안내
심층 합성곱 신경망(1)
한국빙송통신대학교
geep
learning
```
