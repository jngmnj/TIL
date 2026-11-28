# 11강. 순환 신경망 1

- 과목: 딥러닝
- 원본: [강의 PDF](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf) · 33쪽
- 작성 방식: PDF 기반 핵심 정리 + 전체 페이지 변환

## 핵심 정리

은닉 상태가 이전 단계의 정보를 전달한다. 같은 순환 구조를 시간에 따라 펼쳐 시퀀스를 처리한다.

시간에 따라 펼친 계산 노드가 여러 개여도 같은 가중치를 반복 사용한다.

## 복습 질문

1. RNN이 순서 정보를 처리하는 기본 방식은?
2. 다음 설명은 옳은가? 기본 RNN은 시간 단계마다 순환 파라미터를 공유한다.

<details>
<summary>정답과 해설</summary>

1. **현재 입력과 이전 은닉 상태를 이용해 현재 은닉 상태를 계산한다.** 은닉 상태가 이전 단계의 정보를 전달한다. 같은 순환 구조를 시간에 따라 펼쳐 시퀀스를 처리한다.
2. **O** 시간에 따라 펼친 계산 노드가 여러 개여도 같은 가중치를 반복 사용한다.

</details>

## PDF 전체 강의 내용

아래는 원본의 모든 페이지를 순서대로 옮긴 자료입니다. 페이지별 이미지는 수식·도표·코드의 배치를 보존합니다. 변환 텍스트는 OCR 인식 결과로 오탈자, 수식·표의 순서 오류가 있을 수 있습니다. 정확한 표기와 시각 정보는 각 페이지 이미지 또는 PDF를 확인하세요.

원본 PDF와 페이지 이미지는 `materials/` 아래에 있어 Git 추적에서 제외됩니다.

### PDF 1쪽

[원본 PDF 1쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=1)

<details>
<summary>1쪽 원본 이미지</summary>

![딥러닝 11강 PDF 1쪽](materials/lecture-pages/lecture-11/page-001.jpg)

</details>

```text
11
강
RNN (1)
난 한국방송통신대학교
딥러닝
프라임칼리지 유찬우 교수
deep
learning
```

### PDF 2쪽

[원본 PDF 2쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=2)

<details>
<summary>2쪽 원본 이미지</summary>

![딥러닝 11강 PDF 2쪽](materials/lecture-pages/lecture-11/page-002.jpg)

</details>

```text
)학습목차
RNN
RNN의학습
LSIM과GRU
4 한국방송통신대학교
deep
learning
```

### PDF 3쪽

[원본 PDF 3쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=3)

<details>
<summary>3쪽 원본 이미지</summary>

![딥러닝 11강 PDF 3쪽](materials/lecture-pages/lecture-11/page-003.jpg)

</details>

```text
01
RNN
산 한국빙송동신대학교
deep
learning
```

### PDF 4쪽

[원본 PDF 4쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=4)

<details>
<summary>4쪽 원본 이미지</summary>

![딥러닝 11강 PDF 4쪽](materials/lecture-pages/lecture-11/page-004.jpg)

</details>

```text
딥러닝
11 RANO)
1. RNN(Recurrent Neural Network)의 개념
] 시퀀스(sequence)를 다루기 위한 신경망(neural network) 모델
• 시퀀스: 항목(item)들이 순서대로 나열된 데이터
• 시퀀스의예:문장(단어들의 나열), 구매 기록(구매한상품의나열),
음악(음표들의나열),경제지표의 나열, 각종시계열 데이터
• 모델의 추론을 위해 현재 시점의 입력과 이전 시점까지의 정보를
함께 사용
• t-1시점의 은닉상태(hiddenstate)를 t 시점으로 전달함으로써
시퀀스의앞쪽에서 들어온 정보를 뒤쪽으로전달
난 한국방송통신대학교
```

### PDF 5쪽

[원본 PDF 5쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=5)

<details>
<summary>5쪽 원본 이미지</summary>

![딥러닝 11강 PDF 5쪽](materials/lecture-pages/lecture-11/page-005.jpg)

</details>

```text
딥러닝
1. RNN의 개념
• 피드포워드 네트워크와 RNN의 차이
나는
y
h
X
X
+ 한국빙송통신대학교
너를
Y
h
X
1ove
사랑해
h
X
yOu
```

### PDF 6쪽

[원본 PDF 6쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=6)

<details>
<summary>6쪽 원본 이미지</summary>

![딥러닝 11강 PDF 6쪽](materials/lecture-pages/lecture-11/page-006.jpg)

</details>

```text
딥러닝
RN()
1. RNN의 개념
Recument(반복) Neural Network
at= Wihtt+ Whnht-1 + bn
-ht= f(Qt)
ye = g(Whyht + b,)
• Wzh Whr. Why, bn, b, 등의파라미터가시점+와무관하기
때문에 모든 시점에서 같은 파라미터가반복해서 사용됨
- 따라서한번학습되면 임의 길이의시퀀스에대해
예측 수행 가능
• 은닉층(hiddenlayer)은 여러 개 쌓을 수도 있음
4 한국방송통신대학교
...
2t-1
xt
Ytt1
ht+1
Xt+1
```

### PDF 7쪽

[원본 PDF 7쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=7)

<details>
<summary>7쪽 원본 이미지</summary>

![딥러닝 11강 PDF 7쪽](materials/lecture-pages/lecture-11/page-007.jpg)

</details>

```text
딥러닝.
I1 RA)
2. RNN의 유형
- 입력: 시퀀스/ 출력: 시퀀스
- 예:번역
Nt-1
...
x-1
단 한국방송동신대학교
Yt
Yt+1
Xt+1
...
```

### PDF 8쪽

[원본 PDF 8쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=8)

<details>
<summary>8쪽 원본 이미지</summary>

![딥러닝 11강 PDF 8쪽](materials/lecture-pages/lecture-11/page-008.jpg)

</details>

```text
딜러닝 이
11 RNN)
2. RNN의 유형
그 입력:시퀀스/ 출력:벡터
• 예: 영화리뷰의 감정을 분류(감정분석,sentiment analysis)
Yt
...
사-1
Xt-2
2t-1
난 한국빙송통신대학교
```

### PDF 9쪽

[원본 PDF 9쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=9)

<details>
<summary>9쪽 원본 이미지</summary>

![딥러닝 11강 PDF 9쪽](materials/lecture-pages/lecture-11/page-009.jpg)

</details>

```text
딥러닝
11 RA)
2. RNN의 유형
그 입력:벡터 / 출력:시퀀스
• 예:이미지를 입력으로 받아해당 이미지를 설명하는 문장을생성
Vt-
yt
Yt+1
...
h-1
h,
ht+1
...
X
X
X
난 한국방송통신대학교
```

### PDF 10쪽

[원본 PDF 10쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=10)

<details>
<summary>10쪽 원본 이미지</summary>

![딥러닝 11강 PDF 10쪽](materials/lecture-pages/lecture-11/page-010.jpg)

</details>

```text
딥러닝
11 RNO)
2. RNN의 유형
- 양방향 RNN《bidirectional RNN)
• 특정 시점의 추론을 위해 해당 시점 앞뒤의 정보가 모두필요한 경우
나는
Yt-1
너를 사랑해
Yt
yt+1
Yt-15
yt
Vt+1
St-1
St+1
...
ht-
44
ht+i
...
...
...
ht_1
2
rt+1
Xt-1
love
Xt+1
yOu
2t-15
Xt
Xt+1
한국방송통신대학교
```

### PDF 11쪽

[원본 PDF 11쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=11)

<details>
<summary>11쪽 원본 이미지</summary>

![딥러닝 11강 PDF 11쪽](materials/lecture-pages/lecture-11/page-011.jpg)

</details>

```text
딥러닝
2. RNN의 유형
- 양방향 RNN
"ve= g(merge(he se)Why + by)
• merge 방식:두 벡터를 이어붙이기(concatenate) 또는 더하기(sum)를
사용할 수 있음
Y
Vt+1
St-1
St
St+1
...
r-i
ht+1
2t-15
Xt+1
난 한국방송통신대학교
```

### PDF 12쪽

[원본 PDF 12쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=12)

<details>
<summary>12쪽 원본 이미지</summary>

![딥러닝 11강 PDF 12쪽](materials/lecture-pages/lecture-11/page-012.jpg)

</details>

```text
02
RNN의 학습
산 한국방송통신대학교
geep
learning
```

### PDF 13쪽

[원본 PDF 13쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=13)

<details>
<summary>13쪽 원본 이미지</summary>

![딥러닝 11강 PDF 13쪽](materials/lecture-pages/lecture-11/page-013.jpg)

</details>

```text
딥러닝
1. RNN의 학습
RNN의 순방향 계산 과정을 시간 역순으로 펼쳐놓고, 각 시점의 오치를
과거로 거슬러 올라가며 모든 시점에 공유되는 동일한 가중치를
업데이트
• BPT T(BackPropagation Through Time)
U
U
...
1t-2
W.
2t-2
VT
ht
WI
W.
Xt-1
+ 한국빙송통신대학교
```

### PDF 14쪽

[원본 PDF 14쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=14)

<details>
<summary>14쪽 원본 이미지</summary>

![딥러닝 11강 PDF 14쪽](materials/lecture-pages/lecture-11/page-014.jpg)

</details>

```text
딥러닝
RAN()
1. RNN의 학습
(O)&ER™,&LER",htER"YER
2(1) Why E RIXm,b, ER, Weh E RmXm, Wan ERnxt, brE R"
그 (2) at= Wenxt + Warht-l + bn
그 (3) ht = tanh(at)
d (4) It = Whyhe + b,
L (5) L=글(86-2)2
산 한국빙송통신대학교
```

### PDF 15쪽

[원본 PDF 15쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=15)

<details>
<summary>15쪽 원본 이미지</summary>

![딥러닝 11강 PDF 15쪽](materials/lecture-pages/lecture-11/page-015.jpg)

</details>

```text
딥러닝
11 RANO)
1. RNN의 학습
L (5) L=를 (86-2)2
(6)
SL= IC-YER
aTt
산 한국방송통신대학교
```

### PDF 16쪽

[원본 PDF 16쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=16)

<details>
<summary>16쪽 원본 이미지</summary>

![딥러닝 11강 PDF 16쪽](materials/lecture-pages/lecture-11/page-016.jpg)

</details>

```text
딥러닝
11 RANO)
1. RNN의 학습
(3) ht = tanh(at)
1(7) 0
on = diag(1-hti) E pnxn
• 0.4 = 1-(tanh(e)?
[oM1
021
...
8y11
8x1
ax2
asm
•••
&x
8x1
:
aun
Lax1
822
:
aam
:
•••
8x2
산 한국방송통신대학교
```

### PDF 17쪽

[원본 PDF 17쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=17)

<details>
<summary>17쪽 원본 이미지</summary>

![딥러닝 11강 PDF 17쪽](materials/lecture-pages/lecture-11/page-017.jpg)

</details>

```text
딥러닝
RAN()
1. RNN의 학습
aL
8) 0=
TE RnX1
aat
(2) at= Wente + Whnhe-l + bn
(9) 0t+1= Wantt+1+ Wanhtt bn
1 (10) OL=(oattl)_or
0a¢+1
...= Whnot+1
4 한국방송통신대학교
```

### PDF 18쪽

[원본 PDF 18쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=18)

<details>
<summary>18쪽 원본 이미지</summary>

![딥러닝 11강 PDF 18쪽](materials/lecture-pages/lecture-11/page-018.jpg)

</details>

```text
딥러닝
11 RANO)
1. RNN의 학습
L (7)
Oht = diag(1-hi) E prx"
aL
_ (10)
oft
-= WhnoerlE Rnx1
』 (11) o=
aat
8L - (3) .
= diag(1-ht:)Whhoe+1
난 한국방송통신대학교
```

### PDF 19쪽

[원본 PDF 19쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=19)

<details>
<summary>19쪽 원본 이미지</summary>

![딥러닝 11강 PDF 19쪽](materials/lecture-pages/lecture-11/page-019.jpg)

</details>

```text
딥러닝
11 RANO)
1. RNN의 학습
(4) Ic = Whyhe + by
L (6)
U (12)
aL
OWny
aL ait
= (pr-y)ht
OIt OWny
산 한국방송통신대학교
```

### PDF 20쪽

[원본 PDF 20쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=20)

<details>
<summary>20쪽 원본 이미지</summary>

![딥러닝 11강 PDF 20쪽](materials/lecture-pages/lecture-11/page-020.jpg)

</details>

```text
딥러닝
RAN()
1. RNN의 학습
(4) It = Whyhe + b,
_ (6)
니 (13)
aby
alt aby
산 한국방송통신대학교
```

### PDF 21쪽

[원본 PDF 21쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=21)

<details>
<summary>21쪽 원본 이미지</summary>

![딥러닝 11강 PDF 21쪽](materials/lecture-pages/lecture-11/page-021.jpg)

</details>

```text
딥러닝
11 RANO)
1. RNN의 학습
1(2) a= Wxnte+ Whnht-l + bn
aL
』 (11) o =
Oat
_ (14)
OWsh
u (15)
OWkh
=Z=1 8aawmh
3 00 = 2718602-1
L (16)
OL=Z= 0000n
3L Oa = ET=186
난 한국방송통신대학교
```

### PDF 22쪽

[원본 PDF 22쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=22)

<details>
<summary>22쪽 원본 이미지</summary>

![딥러닝 11강 PDF 22쪽](materials/lecture-pages/lecture-11/page-022.jpg)

</details>

```text
딥러닝
RANT)
1. RNN의 학습
(12)
OL agt
=(jr-y)hY E RIXm
OWny
alt OWny
(13)
OL
=
0by
OLOlE=(Jt-y)ER
ale aby
aL
_ (14) 해자
aL aat
-=Et=1 8xT E R"xm
aL
니 (15)
oL out
OWnh
-=Et=1 0acowm
L=Mi=1 OhE-IE RPXn
니 (16)
Oh Oar= 2E=1 6, E RPX1
4 한국방송통신대학교
```

### PDF 23쪽

[원본 PDF 23쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=23)

<details>
<summary>23쪽 원본 이미지</summary>

![딥러닝 11강 PDF 23쪽](materials/lecture-pages/lecture-11/page-023.jpg)

</details>

```text
딥러닝
RINNI)
2. Vanishing/Exploding Gradient (경사 소멸/폭발) 문제
0 8는 많은 행렬을 곱한 결과로 만들어짐
•/의스펙트럴놈IUllz <1이라면 -> 0 (vanishing)
- 1l2 > 1이라면 지수적으로 발산 (exploding). dlipping을 통해 완화 가능.
• 장기 의존성(ong-rangedependency) 문제:
멀리 떨어진 단어들사이의의존관계학습이 어려움
• 순전파관점에서 보면 k 가 전달될 때 tanh 라는 비선형 변환을 매번 거치게
되어있어정보 소실이일어남
(11) & =
-(17) Jc= diag(1-h.)Whr
(18) or=Jdt+1 .Jror
산 한국방송통신대학교
```

### PDF 24쪽

[원본 PDF 24쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=24)

<details>
<summary>24쪽 원본 이미지</summary>

![딥러닝 11강 PDF 24쪽](materials/lecture-pages/lecture-11/page-024.jpg)

</details>

```text
03
LSTM과 GRU
난 한국빙송통신대학교
geep
learning
```

### PDF 25쪽

[원본 PDF 25쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=25)

<details>
<summary>25쪽 원본 이미지</summary>

![딥러닝 11강 PDF 25쪽](materials/lecture-pages/lecture-11/page-025.jpg)

</details>

```text
딥러닝
1. RNN의 문제
• h가 전달될 때 tanh 라는 비선형 변환을 매번 거치게 되어있어
정보 소실이 일어남
-(2) ar= Wante + Whnht-1 + bn
-(3) ht = tanh(at)
• 중요한 내용은 잊어버리지 않도록 보존해 줄 필요가 있음
•장기기억&=fOcal +iOt
• RNN은 tanh 라는 브레이크가 매번 걸린다면, LSIM은 필요에 따라
f. 라는 게이트를 열어줘서 브레이크 없이 통과할 수 있도록함
산 한국방송통신대학교
```

### PDF 26쪽

[원본 PDF 26쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=26)

<details>
<summary>26쪽 원본 이미지</summary>

![딥러닝 11강 PDF 26쪽](materials/lecture-pages/lecture-11/page-026.jpg)

</details>

```text
딥러닝
11 RA)
2. LSTM(Long Short-Term Memory)
• 중요한 정보와 잊어버려도 좋은 정보를 모델이 학습하도록 함
• 기존 은닉 상태 벡터를 셀 상태(장기기억) c와 은닉 상태(단기기억)
h로 분리
• 목적을 달성하기 위해 일종의 필터인 게이트들을 도입
• 망각게이트(forget gate): 장기기억 벡터에서 어떤정보를 잊어야할지
결정하는 게이트
• 입력 게이트(input gate): 입력 중 어떤정보가중요하고 기억해야하는지
결정하는 게이트
• 출력게이트(output gate): 출력을 만들 때 어떤정보만 남겨야할지
결정하는 게이트
한국방송통신대학교
```

### PDF 27쪽

[원본 PDF 27쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=27)

<details>
<summary>27쪽 원본 이미지</summary>

![딥러닝 11강 PDF 27쪽](materials/lecture-pages/lecture-11/page-027.jpg)

</details>

```text
딥러닝
1 RNN)
2. LSTM
• RNN의 은닉 상태 부분이 LSTM 셀로 교체됨
Ct-l
+
yt
Ct-2
Cell
~...
7t-2
Cell
Ct-1
ht-1
Cell
fr
tanh
2t-2
Xt-1
rt
Xt
한국방송통신대학교
안
tanh
f4
```

### PDF 28쪽

[원본 PDF 28쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=28)

<details>
<summary>28쪽 원본 이미지</summary>

![딥러닝 11강 PDF 28쪽](materials/lecture-pages/lecture-11/page-028.jpg)

</details>

```text
딥러닝
RINNI)
2.LSTM
- LSTM 셀에서 수행되는 연산
• 망각게이트:f= 0(Wp[ht-1,xt)+ br)
• 입력게이트:t= 0(Wlrt-1,4] + b,)
• 출력게이트:or = 0(Wolh-1,x) + 6o)
• 0:시그모이드(sigmoic)함수
• [h-1,5] : h-1,* 두벡터를이어붙인것(concatenation)
4 한국방송통신대학교
```

### PDF 29쪽

[원본 PDF 29쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=29)

<details>
<summary>29쪽 원본 이미지</summary>

![딥러닝 11강 PDF 29쪽](materials/lecture-pages/lecture-11/page-029.jpg)

</details>

```text
딥러닝
11/ RAN()
2.LSTM
• LSTM 셀에서 수행되는 연산
•it= tanh(Whelht-1,3t) + be)
• 이번시점의 입력* 와지난 시점에서 넘어온 단기기억ht-1을종합해서
장기기억c 로넘겨줄정보를만들어내는 부분
•장기기억c= fOce-itiOtr
•• : 아다마르 곱(Hadamard product),e.g. [1,2] O [0,3] = [0,61
• 단기기억ht= or O tanh(cr)
• 최종출력ye= 9(Whyhe + bg)
•p : 활성함수(activation function)
산 한국방송통신대학교
```

### PDF 30쪽

[원본 PDF 30쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=30)

<details>
<summary>30쪽 원본 이미지</summary>

![딥러닝 11강 PDF 30쪽](materials/lecture-pages/lecture-11/page-030.jpg)

</details>

```text
딥러닝
11 RT)
3. GRU(Gated Recurrent Unit)
- LSTM의 단순화 버전
• 장기기억벡터와단기기억벡터를 별도로 유지하지 않고, RNN처럼
하나의 상태벡터만유지하도록변경하였음
• 기존 게이트들이하던 역할을 업데이트(update) 게이트와
라셋(reset) 게이트가수행하도록변경
난 한국빙송통신대학교
```

### PDF 31쪽

[원본 PDF 31쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=31)

<details>
<summary>31쪽 원본 이미지</summary>

![딥러닝 11강 PDF 31쪽](materials/lecture-pages/lecture-11/page-031.jpg)

</details>

```text
딥러닝
RNN()
4. LSTM과 GRU의 의의
• 장기 의존성 문제의 완화
• 어느 정도 완화됐지만 완전히 해결된 것은 아님
• 게이트라는 장치로 인해 정보 소실을 막아줄 수 있는 가능성이생긴 것이지
소실 방지를 보장하는 것은 아님
• 트랜스포머에서는 먼 시점사이의정보전달경로를 짧게만듦
- 더긴 시퀀스를 다루기 위한 연구 방향
- LSIM과 GRU이후에도 어텐션(attention) 등과같이 모델이 더 긴 시퀀스를
다룰수있게하려는노력이 계속됨
• 긴시퀀스를 다룰 수 있을 때 생기는 장점
• 모델이 예측에 더 많은 정보를 활용할 수있음
• eg 글에대한질문에답하는자연언어처리태스크의경우,
더이전까지의 문맥을 참조할 수 있음
4 한국방송통신대학교
```

### PDF 32쪽

[원본 PDF 32쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=32)

<details>
<summary>32쪽 원본 이미지</summary>

![딥러닝 11강 PDF 32쪽](materials/lecture-pages/lecture-11/page-032.jpg)

</details>

```text
국정리하기
• RAN은 시퀀스를다루기위한신경망모델로,시퀀스를 이루는 항목들이
순차적으로 모델에 입력으로 들어가며, 이전 시점의 입력으로부터
얻어낸 정보를 다음 시점으로 전달해서 추론에 사용한다.
• LSIM은 상대적으로 중요한 정보를 선택적으로 기억함으로써 시퀀스가
길어질 때 RNN에서생기는 장기의존성 문제를 완화할 수 있다.
• GRU는LSTM의단순화버전으로 하나의상태 벡터만을 유지하며,
업데이트 게이트와리셋 게이트를 사용한다.
4} 한국방송통신대학교
```

### PDF 33쪽

[원본 PDF 33쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=33)

<details>
<summary>33쪽 원본 이미지</summary>

![딥러닝 11강 PDF 33쪽](materials/lecture-pages/lecture-11/page-033.jpg)

</details>

```text
12
강
RNN(2)
다음시간안내
한국빙송통신대학교
deeP
learning
```
