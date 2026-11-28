# 13강. 트랜스포머 1

- 과목: 딥러닝
- 원본: [강의 PDF](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf) · 33쪽
- 작성 방식: PDF 기반 핵심 정리 + 전체 페이지 변환

## 핵심 정리

셀프 어텐션은 시퀀스 내 위치 간 관계를 직접 계산한다. RNN의 시간 단계별 의존 구조와 달라 학습 시 병렬 계산에 유리하다.

각 위치의 표현을 다른 위치의 정보와 가중 결합하여 문맥을 반영한다.

## 복습 질문

1. 트랜스포머가 RNN의 순차 계산 병목을 완화하는 핵심 방식은?
2. 다음 설명은 옳은가? 트랜스포머의 셀프 어텐션은 입력의 다른 위치와의 관계를 활용한다.

<details>
<summary>정답과 해설</summary>

1. **어텐션으로 위치 간 관계를 계산하여 층 내 병렬 처리를 활용한다.** 셀프 어텐션은 시퀀스 내 위치 간 관계를 직접 계산한다. RNN의 시간 단계별 의존 구조와 달라 학습 시 병렬 계산에 유리하다.
2. **O** 각 위치의 표현을 다른 위치의 정보와 가중 결합하여 문맥을 반영한다.

</details>

## PDF 전체 강의 내용

아래는 원본의 모든 페이지를 순서대로 옮긴 자료입니다. 페이지별 이미지는 수식·도표·코드의 배치를 보존합니다. 변환 텍스트는 OCR 인식 결과로 오탈자, 수식·표의 순서 오류가 있을 수 있습니다. 정확한 표기와 시각 정보는 각 페이지 이미지 또는 PDF를 확인하세요.

원본 PDF와 페이지 이미지는 `materials/` 아래에 있어 Git 추적에서 제외됩니다.

### PDF 1쪽

[원본 PDF 1쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=1)

<details>
<summary>1쪽 원본 이미지</summary>

![딥러닝 13강 PDF 1쪽](materials/lecture-pages/lecture-13/page-001.jpg)

</details>

```text
13
강
딥러닝
트랜스포머(1)
프라임칼리지 유찬우 교수
난 한국방송통신대학교
deep
learning
```

### PDF 2쪽

[원본 PDF 2쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=2)

<details>
<summary>2쪽 원본 이미지</summary>

![딥러닝 13강 PDF 2쪽](materials/lecture-pages/lecture-13/page-002.jpg)

</details>

```text
)학습목차
1 트랜스포머의개요
트랜스포머의세부 구조
산 한국방송통신대학교
deep
learning
```

### PDF 3쪽

[원본 PDF 3쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=3)

<details>
<summary>3쪽 원본 이미지</summary>

![딥러닝 13강 PDF 3쪽](materials/lecture-pages/lecture-13/page-003.jpg)

</details>

```text
01
트랜스포머의 개요
난 한국방송통신대학교
seep
learning
```

### PDF 4쪽

[원본 PDF 4쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=4)

<details>
<summary>4쪽 원본 이미지</summary>

![딥러닝 13강 PDF 4쪽](materials/lecture-pages/lecture-13/page-004.jpg)

</details>

```text
딥러닝
13
트랜스포머(1)
트랜스포머(Transformer)의 등장
1 2017년 구글 연구팀에 의해 제안된 모델
0 기계 번역 태스크에서 뛰어난 성능을 보이며 주목받음
• RNN의 한계를 완화하는 장점을 가지고 있음
1 CNN이 컴퓨터 비전 분야의 혁신을 가져왔다면 트랜스포머가
자연언어처리 분야의 혁신을 가져오게 됨
이후 통한 조거대 언어보리 Lorge Language Model,
LLM)들은 트랜스포머를 기반으로 구현됨
산 한국방송통신대학교
```

### PDF 5쪽

[원본 PDF 5쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=5)

<details>
<summary>5쪽 원본 이미지</summary>

![딥러닝 13강 PDF 5쪽](materials/lecture-pages/lecture-13/page-005.jpg)

</details>

```text
딥러닝
13 트랜스포머(1)
RNN의 문제
• 시간축 방향의 계산 병렬화(paralleizotion)가 불가능
• t시점의 출력은 t- 1시점의 값에 의존적이기 때문에 순차적으로 계
신해야함
• 학습 역시 BPI T(Backpropagation Through Time)방식으로 진
행할 때, 최종 출력으로부터 시점을 거슬러 올라오면서
순차적
으로경사(gradient)를계산해야함
1 시퀀스 길이 증가에 따른 성능 감소
• 장기의존성(ong-rangedependency) 문제:
멀리 떨어진 단어들사이의의존관계파악이 어려움
산 한국방송통신대학교
```

### PDF 6쪽

[원본 PDF 6쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=6)

<details>
<summary>6쪽 원본 이미지</summary>

![딥러닝 13강 PDF 6쪽](materials/lecture-pages/lecture-13/page-006.jpg)

</details>

```text
딥러닝
13. 트랜스포머(1)
RNN 대비 트랜스포머의 짱점
그 계산의 병렬화가 가능
• 한층안에서각위치의 출력 계산을 행렬 연산으로 동시에 수행할 수 있음
• 더긴 시퀀스를 다룰 수 있게 됨
- 셀프어텐션(self-attention)메커니즘의도입
산 한국방송통신대학교
```

### PDF 7쪽

[원본 PDF 7쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=7)

<details>
<summary>7쪽 원본 이미지</summary>

![딥러닝 13강 PDF 7쪽](materials/lecture-pages/lecture-13/page-007.jpg)

</details>

```text
딥러닝
13 트랜스포머(1)
트랜스포머의 구조
• 인코더-디코더 구조
• 인코더: 입력으로 들어온 토큰(token) 수만큼의 벡터를
출력해서디코더로 전달
• 디코더:인코더에서 넘어온 정보와입력을 종합해서
결과생성
• RNN대신 셀프 어텐션 구조가인코더 및 디코더에서사
용됨
난 한국방송통신대학교
출처:
https://ww.tensort low.
org/text/tutorials/tran
sformer
am
student
[START]
je
suis
etudiant
[END]
[START
am
[END]
student
```

### PDF 8쪽

[원본 PDF 8쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=8)

<details>
<summary>8쪽 원본 이미지</summary>

![딥러닝 13강 PDF 8쪽](materials/lecture-pages/lecture-13/page-008.jpg)

</details>

```text
02
트랜스포머의 세부 구조
난 한국방송통신대학교
geep
learning
```

### PDF 9쪽

[원본 PDF 9쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=9)

<details>
<summary>9쪽 원본 이미지</summary>

![딥러닝 13강 PDF 9쪽](materials/lecture-pages/lecture-13/page-009.jpg)

</details>

```text
딥러닝
13 트랜스포머(1)
1. 위치 인코딩(Positional Encoding)
1 토큰(token) 임베딩 + 위치 정보
• 같은 단어도 문장 내 위치에 따라 역할 및 의미가 달라질 수
있음 (eg. 주에동사)
• 토큰 임베딩(주어진 토큰 id에 대한 임베딩을 lookup 하기
위한행렬이 모델이학습하는 파라미터로 존재)에 위치를
나타내는 함수값을 더해줌으로써위치 정보를 추가
•PE(pos,21) = sin(pos/1000021amodel)
•PE(pos,2i+1)= cos(pos/1000021/dmodet)
산 한국방송통신대학교
출처: Vaswani, Ashish,
et al. "attention is
all you need." Advances
in neural information
processing Systems 30
(2017)•
NX
Add & Norm
reed
Forward
Add & Norm
Multi-Head
Attention
Positional
Encoding
Input
Embedding
inputs
Output
Probabilities
Softmax
Linear
Add & Norm
Feed
Forward
Add & Norm
Multi-Head
Attention
Add & Norm
Masked
Multi-Head
Attention
Output
Embedding
Outputs
(shifted right)
NX
Positiona
Encoding
```

### PDF 10쪽

[원본 PDF 10쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=10)

<details>
<summary>10쪽 원본 이미지</summary>

![딥러닝 13강 PDF 10쪽](materials/lecture-pages/lecture-13/page-010.jpg)

</details>

```text
딥러닝
13
트랜스포머(1)
1. 위치 인코딩
- 위치 인코딩 계신의 예
• 입력: "(
"good bye"
- "good"의 임베딩: [1, 0,2]
차원: 3(dmodel = 3)
• 문장 내에서 0번째 위치(pos = 0)
• 임베딩의 첫번째 성분에 더해줄 값의 경우:
0번째 값이므로 PE(pos,2t) 식을 계산하고
2i = 0에서 i = 0을 대입
• 임베딩의 두번째 성분에 더해줄 값의 경우:
1번째 값이므로 PE(pos,2t+)식을 계산하고
2i+ 1= 1에서 i = 0을 대입
단 한국방송통신대학교
PE(pos,2i) = sin(pos/1000021/dmodel)
PE(pos,21+1) = cos(pos/1000021dmodel)
```

### PDF 11쪽

[원본 PDF 11쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=11)

<details>
<summary>11쪽 원본 이미지</summary>

![딥러닝 13강 PDF 11쪽](materials/lecture-pages/lecture-13/page-011.jpg)

</details>

```text
딥러닝
13 트랜스포머(1)
2. 셀프 어텐션(Self-Attention)
• 기존 어텐션과의 차이
• 어텐션(attention): 어떤 부분이 중요한지를판단하는
일종의필터
• 크로스(pross) 어텐션:인코더와디코더사이에서
작
용
• 셀프(self)어텐션:같은 텍스트 안의 단어들사이에서
작용
산 한국방송통신대학교
출처: Vaswani, Ashish,
et al. "attention is
all you need." Advances
in neural information
processing systems 30
(2017).
Nx
Add & Norm
reed
Forward
Add & Norm
Multi-Head
Attention
Positional
Encoding
Input
Embedding
Inputs
Output
Probabilities
Softmax
Linear
Add & Norm
Feed
Forward
Add & Norm
Multi-Head
Attention
Add & Norm
Masked
Multi-Head
Attention
Output
Embedding
Outputs
(shifted right)
NX
Positional
Encoding
```

### PDF 12쪽

[원본 PDF 12쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=12)

<details>
<summary>12쪽 원본 이미지</summary>

![딥러닝 13강 PDF 12쪽](materials/lecture-pages/lecture-13/page-012.jpg)

</details>

```text
딥러닝
트랜스포머(1)
2. 셀프 어텐션
1 기존 어텐션
Cr=Esce(s)hs, score= hths
• 인코더의 은닉상태벡터(hrs)를 가중평균하여
문맥벡터(Cr)를 계산
• 가중치는 디코더의 은닉상태벡터(r)와
인코더의 은닉상태벡터 (hs)의 점곱(dot product)
- 셀프 어텐션
• VValue)의 가중평균으로 출력을생성
• 가중치는 O(Query)와KKey)의점곱
• V,Q.K는 입력에 행렬(=학습해야하는 파라미터)을
곱해서생성
한국방송통신대학교
Scaled Dot-Product Attention
MatMul
SoftMax
f
Mask (opt.)
1
Scale
MatMul
1
1
Q
V
출처: Vaswani, Ashish, et al. "attention is all
you need." Advances in neural information
processing systems 30 (2017).
```

### PDF 13쪽

[원본 PDF 13쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=13)

<details>
<summary>13쪽 원본 이미지</summary>

![딥러닝 13강 PDF 13쪽](materials/lecture-pages/lecture-13/page-013.jpg)

</details>

```text
딥러닝
13 트랜스포머(1)
2. 셀프 어텐션
_ 셀프 어텐션의 계산
[08
"good:조 =
08
03
[07
0.6
"% = 10.1
•Wk=
[0.4
[0.1
10.5
•W= 0.1
0.5
0.3
0.7
0.2
0
87
"bye": 32=
0.4
[02]
0.2
0.3
0.7
0.7
0.2
0.8
한국방송통신대학교
processing systems 30
Nx
Add & Norm
Feed
Forward
Add & Norm
Multi-Head
Attention
Positional
Encoding
Input
Embedding
goodibye
Inputs
Output
Probabilities
Softmax
Linear
Add & Norm
Feed
Forward
Add & Norm
Multi-Head
Attention
Output
Embedding
Outputs
(Shitted right)
NX
Positional
Encoding
```

### PDF 14쪽

[원본 PDF 14쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=14)

<details>
<summary>14쪽 원본 이미지</summary>

![딥러닝 13강 PDF 14쪽](materials/lecture-pages/lecture-13/page-014.jpg)

</details>

```text
딥러닝
13 트랜스포머(1)
2. 셀프 어텐션
• 셀프 어텐션의 계산
92= W,xs=[0.85• Ks= W2s= [085], 2x= W62= [0781
12=Wgxz = 10.27. kz= W6x2= 10.581
22= Wox2 =10.471
10.351
10.47.
good
bye
91
ki
V1
92
V2
한국방송통신대학교
```

### PDF 15쪽

[원본 PDF 15쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=15)

<details>
<summary>15쪽 원본 이미지</summary>

![딥러닝 13강 PDF 15쪽](materials/lecture-pages/lecture-13/page-015.jpg)

</details>

```text
딥러닝
13 트랜스포머(1)
2. 셀프 어텐션
• 셀프 어텐션의 계산
Atenton(Q, K. 1)= 50fmax (유),
score11 = qHki, score12 = q1k2
01= W1101+ W12025
91
ki
W11
92
kiz
W12
W11 X
+
W12 X
V1
01
V2
4 한국방송통신대학교
```

### PDF 16쪽

[원본 PDF 16쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=16)

<details>
<summary>16쪽 원본 이미지</summary>

![딥러닝 13강 PDF 16쪽](materials/lecture-pages/lecture-13/page-016.jpg)

</details>

```text
딥러닝
13 트랜스포머(1)
2. 셀프 어텐션
• 셀프 어텐션의 계산
Atenton(e,K.t)= sofimar (유)•
Score21 = qlki, scorez2 = 95k2
42= W2101 + W2202
91
92
a2
kz
W22
W21 X
+
W22 X
V1
72
W21
단 한국방송통신대학교
```

### PDF 17쪽

[원본 PDF 17쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=17)

<details>
<summary>17쪽 원본 이미지</summary>

![딥러닝 13강 PDF 17쪽](materials/lecture-pages/lecture-13/page-017.jpg)

</details>

```text
딥러닝
3
트랜스포머()
2. 셀프 어텐션
• 셀프 어텐션의 계산
• 트랜스포머의 각 층은 입력으로 들어온 벡터와
같은 수/같은 차원의 벡터를 출력으로 내보내기
때문에, 벡터의 차원을 맞춰줄 필요가 있음
• X1, 22: 4차원 벡터, a1, 02: 2차원 벡터
• W: 4X2 행렬
01= Woai
" 0z= Waz
다 한국빙송통신대학교
출처: Vaswani, Ashish,
et al. "attention is
all you need." Advances
in neural information
processing systems 30
(2017).
Add & Norm
Feed
Forward
NX
Add & Norm
Multi-Head
Attention
Positional
Encoding
Input
Embedding
Inputs
Output
Probabilities
Softmax
Linear
Add & Norm
Feed
Forward
Add & Norm
Multi-Head
Attention
Add & Norm
Masked
Multi-Head
Attention
Output
Embedding
Outputs
(shifted right)
NX
Positional
Encoding
```

### PDF 18쪽

[원본 PDF 18쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=18)

<details>
<summary>18쪽 원본 이미지</summary>

![딥러닝 13강 PDF 18쪽](materials/lecture-pages/lecture-13/page-018.jpg)

</details>

```text
딥러닝
3
트랜스포머(1)
2. 셀프 어텐션
• 멀티 헤드 어텐션(MultiHead Attention)
• 셀프 어텐션이 문장 내에서 중요한 특징을 뽑아내는
추출기라면, 이런 추출기를 여러 개 적용하면 서로 다른
다양한 특징들이 뽑혀 나올 수 있음
• Wa, Wx. W,를 하나씩만 두는 것이 아니라 헤드(head)의
수만큼 두어서 어텐션을 여러 개 계산
eg. 헤드 수: 8. Wq. Wk. W,가 각각 8개씩 존재, ar, 02도
각각 8개씩 생성. a들을 이어붙인 뒤(16차원 벡터)
W.(4 X 16행렬)를 곱해서 결국 동일한 차원의 01, 02가
만들어짐
단 한국방송통신대학교
Multi-Head Attention
Linear
Concat
Scaled Dot-Product
Attention
h
Linear
Linear
Linear
V
K
출처: Vaswani, Ashish, et al.
"attention is all
you need." Advances in neural information
processing systems 30 (2017).
```

### PDF 19쪽

[원본 PDF 19쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=19)

<details>
<summary>19쪽 원본 이미지</summary>

![딥러닝 13강 PDF 19쪽](materials/lecture-pages/lecture-13/page-019.jpg)

</details>

```text
딥러닝
13
트랜스포머(1)
3. Add & Normalization
1 Add
• 잔차 연결(residual connection)을 적용
71= 21+01,72= 22+02
• 상대적으로 짧은 경로를 추가해서 경사 소멸(vanishing
gradient) 문제를 경감
• X1, 22에 담겨 있던 정보들이 소실될 수 있기 때문에,
x1, x2를 다시 더해 주어서 정보를 보존
4 한국빙송통신대학교
NX
Add & Norm
Feed
Forward
Add & Norm
Multi-Head
Attention
Positional
Encoding
Input
Embedding
Inputs
Output
Probabilities
1
Softmax
Linear
Add & Norm
Feed
Forward
Add & Norm
Multi-Head
Attention
Add & Norm
Masked
Multi-Head
Attention
Output
Embedding
Outputs
(Shifted right)
NX
Positional
Encoding
```

### PDF 20쪽

[원본 PDF 20쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=20)

<details>
<summary>20쪽 원본 이미지</summary>

![딥러닝 13강 PDF 20쪽](materials/lecture-pages/lecture-13/page-020.jpg)

</details>

```text
딥러닝
3 트랜스포머(1)
3. Add & Normalization
] 계층 정규화(aryer nomalization)
97=금21(Tas-A)2
m=yOP쓰+B
"mz =YO
다 한국빙송통신대학교
출처: Vaswani, Ashish,
et al. "attention is
all you need." Advances
in neural information
processing systems 30
(2017).
Add & Norm
Feed
Forward
NX
Add & Norm)
Multi-Head
Attention
Positional
Encoding
nput
Embedding
Inputs
Output
Probabilities
Softmax
Linear
Add & Norm
Feed
Forward
LAdd & Norm
Multi-Head
Attention
Add & Norm
Masked
Multi-Head
Attention
Output
Embedding
Outputs
(Shifted right)
NX
Positional
Encoding
```

### PDF 21쪽

[원본 PDF 21쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=21)

<details>
<summary>21쪽 원본 이미지</summary>

![딥러닝 13강 PDF 21쪽](materials/lecture-pages/lecture-13/page-021.jpg)

</details>

```text
딥러닝
13 트랜스포머(1)
3.Add & Normalization
• 계층 정규화
• 표준화를 하는 이유
• 활성값 분포 안정화: 각 토큰 벡터의 평균을 0, 분산을 1로 맞춰서
값의 스케일과 위치가 층마다 크게 바뀌지 않게 함
• 입력 분포가 층마다 급격하게 달라지지 않으면 학습하는
가중치(weight)들이 이전과 비슷한 분포의 입력을 받으므로
안정적으로 학습할 수 있음
• Y, B를 사용하는 이유
• 표준화 시 분포의 평균과 스케일에 관한 정보를 잃는 것이
표현력의 상실로 이어질 수 있기 때문에 모델에 필요한
스케일 및 평균 정보를 파라미터 y, B로 학습
+
한극방송통신대학교
```

### PDF 22쪽

[원본 PDF 22쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=22)

<details>
<summary>22쪽 원본 이미지</summary>

![딥러닝 13강 PDF 22쪽](materials/lecture-pages/lecture-13/page-022.jpg)

</details>

```text
딥러닝
3 트랜스포머(1)
3. Add & Normalization
1 계층 정규화
• 배치 정규화(batch normalization)와 같이 딥러닝 학습을
안정적으로 만들기 위한 장치의 일종
• 배치 정규화는 RNN 계열에서는 적용이 까다롭거나
효과가 제한적인 경우가 많았음
• 배치 정규화 배치 차원에서 평균/분산을 계산하기 때문에
배치 크기에 민감하다는 단점이 있음
• 트랜스포머는 작은 배치, 가변 길이, 또는 온라인 추론(배치= 1)
상황이 많아서 배치 정규화가 적합하지 않을 수 있음
한국방송통신대학교
출처: Vaswani, Ashish,
et al. "attention is
all you need." Advances
in neural information
processing systems 30
(2017)•
Add & Norm
Feed
Forward
NX
Add & Norm
Multi-Head
Attention
Positional
Encoding
Input
Embedding
Inputs
Output
Probabilities
Softmax
Linear
Add & Norm
Feed
Forward
Add & Norm
Multi-Head
Attention
Add & Norm
Masked
Multi-Head
Attention
Output
Embedding
Outputs
(shifted right)
NX
Positional
Encoding
```

### PDF 23쪽

[원본 PDF 23쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=23)

<details>
<summary>23쪽 원본 이미지</summary>

![딥러닝 13강 PDF 23쪽](materials/lecture-pages/lecture-13/page-023.jpg)

</details>

```text
딥러닝
13
트랜스포머(1)
4. Feed Forward
• 완전연결층(Dense Layer)을 두 번 적용
f= V(max(0,Un1+b)) tc
fz = V(max(O,Un2 +b)) +C
산 한국방송통신대학교
출처: Vaswani, Ashish,
et al. "attention is
all you need." Advances
in neural information
processing systems 30
(2017).
Add & Norm
Feed
Forward
NX
Add & Norm
Multi-Head
Attention
Positional
Encoding
Input
Embedding
Inputs
Output
Probabilities
Softmax
Linear
Add & Norm
reed
Forward
Add & Norm
Multi-Head
Attention
NX
Add & Norm
Masked
Multi-Head
Attention
Positional
Encoding
Output
Embedding
Outputs
(shifted right)
```

### PDF 24쪽

[원본 PDF 24쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=24)

<details>
<summary>24쪽 원본 이미지</summary>

![딥러닝 13강 PDF 24쪽](materials/lecture-pages/lecture-13/page-024.jpg)

</details>

```text
딥러닝
13 트랜스포머(1)
5. 인코더
• 다음 단계들을 N번 반복
1. Multi-Head Attention
2. Add& Nomm
3. Feed Forward
4. Add& Norm
산 한국방송통신대학교
출처: Vaswani, Ashish,
et al. "attention is
all you need." Advances
in neural information
processing systems 30
(2017).
Add & Norm
Feed
Forward
NX
Add & Norm
Multi-Head
Attention
Positional
Encoding
Input
Embedding
Inputs
Output
Probabilities
Nx
Positional
Encoding
Output
Embedding
Outputs
(shifted right)
```

### PDF 25쪽

[원본 PDF 25쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=25)

<details>
<summary>25쪽 원본 이미지</summary>

![딥러닝 13강 PDF 25쪽](materials/lecture-pages/lecture-13/page-025.jpg)

</details>

```text
딥러닝
3!
트랜스포머()
6. 디코더
1 Masked Multi Head Attention
- Decoder 훈련시각단어위치(position)의 뒤쪽에 대해
셀프 어텐션을 계산하게 되면 정답을 엿보는 셈이므로
각단어자신 및 앞쪽에 대해서만셀프 어텐션을 수행하도록
이후 위치는 마스킹(masking)을 적용
• 뒤쪽을 보지 않고 앞쪽만 보고 그다음을 인과적으로
판단한다고생각해서, 인과셀프 어텐션(causal self attention)
이라고도함
한국방송통신대학교
출처 :
https://www.tensorflow.
org/text/tutorials/tran
stormer
[START]
je
suis
etudiant
[END]
[START]
am
student
[END]
student
```

### PDF 26쪽

[원본 PDF 26쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=26)

<details>
<summary>26쪽 원본 이미지</summary>

![딥러닝 13강 PDF 26쪽](materials/lecture-pages/lecture-13/page-026.jpg)

</details>

```text
딥러닝
트랜스포머(1)
6. 디코더
1 크로스 어텐션(Cross-Attention)
• 어텐션을 계산하는 식은 셀프 어텐션의 경우와
동일하지만 키 K와 값 v는 인코더로부터 넘어온 값으로
만들고, 쿼리 9는 디코더의 Add & Norm 층에서 나온
출력으로부터 생성
• e.g. 인코더의 출력: e1, ez / 디코더 내
Add & Norm 층에서 나온 출력: n,n2
ki= Wicrosse1, kz= Wkcrossez
V1 = Wocrosse1, Dz= Wocrossez
91= Wp1, 92= Warz
산 한국방송통신대학교
출처: Vaswani, Ashish,
et al. "attention is
all you need." Advances
in neural information
processing systems 30
(2017).
Nx
Add & Norm
Feed
Forward
Add & Norm
Multi-Head
Attention
Positional
Encoding
Input
Embedding
Inputs
Output
Probabilities
Softmax
Linear
Add & Norm
Feed
Forward
Add & Norm
Multi-Head
Attention
Add & Norm
Masked
Multi-Head
Attention
Output
Embedding
Outputs
(shifted right)
NX
Positional
Encoding
```

### PDF 27쪽

[원본 PDF 27쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=27)

<details>
<summary>27쪽 원본 이미지</summary>

![딥러닝 13강 PDF 27쪽](materials/lecture-pages/lecture-13/page-027.jpg)

</details>

```text
딥러닝
13 트랜스포머(1)
7. 학습 및 추론
1 모델의 학습
• 소스(source) 텍스트와타깃(target) 텍스트를 한번에 주고
병렬적으로학습(마스킹을 이용해서 정답을 엿보지 못하게함)
1 추론(=번역)
• 인코더에소스 텍스트, 디코더에 ISTART] 토큰 입력=> 예
즉 (실제로는 각 단어에 대한확률 분포를 계산 후샘플링)
• 디코더에 ISTARTI, 입력(인코더 출력은 재활용)=
'ami'
• 디코더에 STARTI. 1'am'입력=>:'예측
출처:
https://www.tensorflow.
org/text/tutorials/tran
sformer
am
student
[START]
je
suis
etudiant
[END]
[START]
am
4 한국방송통신대학교
[END]
student
```

### PDF 28쪽

[원본 PDF 28쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=28)

<details>
<summary>28쪽 원본 이미지</summary>

![딥러닝 13강 PDF 28쪽](materials/lecture-pages/lecture-13/page-028.jpg)

</details>

```text
딥러닝
3
트랜스포머()
8. 트랜스포머 구조가 만드는 특성
그 계산의 병렬화
• 예로 들었던 셀프 어텐션 계산 과정을 보면, 02계산 시 a1 이 필요하지
않고 그 역도 마찬가지라는 것을 알 수 있음
• 매 층마다 출력값들을 병렬적으로 계산 가능
• 토큰의 순서 정보를 위치 인코딩을 통해 데이터에 추가한 다음,
각 토큰에 대한 벡터들을 서로에 대한 의존 없이 별도로 계산해
나갈 수 있음
난 한국방송통신대학교
```

### PDF 29쪽

[원본 PDF 29쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=29)

<details>
<summary>29쪽 원본 이미지</summary>

![딥러닝 13강 PDF 29쪽](materials/lecture-pages/lecture-13/page-029.jpg)

</details>

```text
딥러닝
3
트랜스포머()
8. 트랜스포머 구조가 만드는 특성
1 트랜스포머와 RNN의 최대 경로 길이 비교
• RNN은 O(™)인데 비해, 트랜스포머의 경우에는 셀프 어텐션에 의해
모든 단어와 단어 사이의 연결이 존재하므로 시퀀스의 길이 과
상관 없이 모든 단어 사이가 직접 연결(따라서 O(1))된다고 볼 수 있음
• RNN의 경우 n이 커질수록 정보가 전달될 때 거쳐야 할 최대 경로의
길이가 선형적으로 늘어나기 때문에, 긴 시퀀스를 다루는데
한계가 있음
• 트랜스포머는 RNN에 비해 더 긴 시퀀스를 잘 다룰 수 있음
Layer Type
Complexity per Layer
Self-Attention
O(n2.d)
Recurrent
0(n. (2)
Convolutional
0(k.n.d)
Self-Attention (restricted)
07-n.a
Sequential
Operations
0(1)
0(7)
0(1)
O(1)
Maximum Path Length
0(1)
0(p)
O(logs(p)
0(n/r)
한국출처동Vaswanity Ashish, et al. "attention is all you need." Advances in neural information processing systems 30 (2017).
```

### PDF 30쪽

[원본 PDF 30쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=30)

<details>
<summary>30쪽 원본 이미지</summary>

![딥러닝 13강 PDF 30쪽](materials/lecture-pages/lecture-13/page-030.jpg)

</details>

```text
딥러닝
트랜스포머(1)
8. 트랜스포머 구조가 만드는 특성
• 셀프 어텐션의 직관적인 의미와 장점
• 시퀀스에서 모델의 목적에 필요한 부분에 더 집중할 수 있다
• 시퀀스 내의 모든 단어 사이에 연결이 존재하기 때문에, 멀리 떨어진
단어들 사이의 의존 관계도 파악할 수 있고 결과적으로 RNN에 비해
긴시퀀스를 다룰 수 있다
• 계산을 병렬적으로 할 수 있기 때문에 RNN에 비해 더 짧은 시간에
많은 데이터를 학습할 수 있고, 이는 모델 성능의 향상으로
이어질 수 있다
4 한국방송통신대학교
```

### PDF 31쪽

[원본 PDF 31쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=31)

<details>
<summary>31쪽 원본 이미지</summary>

![딥러닝 13강 PDF 31쪽](materials/lecture-pages/lecture-13/page-031.jpg)

</details>

```text
딥러닝
13 트랜스포머(1)
9. 트랜스포머 모델의 평가
- 기존 SOTA(stote of the art, 당시 최고 성능) 모델보다 적은 훈련
비용으로 좋은 성능을 보임
Model
BLEU
EN-DE EN-FR
23.75
Training Cost (FLOPs)
EN-DE
EN-FR
ByteNet [151
Deep-Att + PosUnk [32]
GNMT + RL [31]
ConvS2S 8]
MoE [26]
24.6
25.16
26.03
Deep-Att + PosUnk Ensemble [32]
GNMT + RL Ensemble [31]
26.30
ConvS2S Ensemble [8]
26.36
Transformer (base model)
27.3
Transformer (big)
28.4
39.2
39.92
40.46
40.56
40.4
41.16
41.29
38.1
41.0
2.3. 1019
9.6 • 1018
2.0 . 1019
1.0 . 1020
1.4 1020
1.5.1020
1.2 . 1020
8.0 . 1020
1.8 . 1020
1.1 . 1021
7.7. 1019
1.2.1021
3.3 . 1018
23· 1019
출처: Vaswani, Ashish, et al. "attention is all you need." Advances in neural information processing systems 30 (2017).
한국방송통신대학교
```

### PDF 32쪽

[원본 PDF 32쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=32)

<details>
<summary>32쪽 원본 이미지</summary>

![딥러닝 13강 PDF 32쪽](materials/lecture-pages/lecture-13/page-032.jpg)

</details>

```text
국정리하기
• 트랜스포머는 셀프 어텐션 메커니즘을 사용하는 인코더-디코더 구조를 가
지고있다.
• 트랜스포머에서는 계산의 병렬화가 가능해졌고 더긴 시퀀스를 RNN에 비
해잘다룰 수 있게 되었다.
• 동일시간내에 더 많은 데이터를 효율적으로학습할 수 있게 되었고 이
는 모델 성능의향상이라는 결과를 낳았다.
• 트랜스포머의 등장으로자연언어처리분야의혁신이일어났고, 강
력한 초거대 언어 모델(LLV)들이 등장하게되었다.
난 한국방송통신데학교
```

### PDF 33쪽

[원본 PDF 33쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_13%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=33)

<details>
<summary>33쪽 원본 이미지</summary>

![딥러닝 13강 PDF 33쪽](materials/lecture-pages/lecture-13/page-033.jpg)

</details>

```text
14
강
다음시간안내
트랜스포머(2)
한국빙송통신대학교
learning
seep
```
