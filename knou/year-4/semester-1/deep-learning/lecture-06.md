# 6강. 합성곱 신경망 1

- 과목: 딥러닝
- 원본: [강의 PDF](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf) · 40쪽
- 작성 방식: PDF 기반 핵심 정리 + 전체 페이지 변환

## 핵심 정리

필터는 국소 영역과 연산하여 위치별 반응을 만든다. 같은 필터를 여러 위치에 적용한 반응들이 특징 맵을 구성한다.

빨강·초록·파랑 채널을 사용한다. 공간 크기와 채널 수를 구분해야 한다.

## 복습 질문

1. 합성곱층에서 필터를 공간 위치를 따라 이동시키며 계산한 결과는?
2. 다음 설명은 옳은가? RGB 영상은 일반적으로 색상 채널이 3개다.

<details>
<summary>정답과 해설</summary>

1. **특징 맵** 필터는 국소 영역과 연산하여 위치별 반응을 만든다. 같은 필터를 여러 위치에 적용한 반응들이 특징 맵을 구성한다.
2. **O** 빨강·초록·파랑 채널을 사용한다. 공간 크기와 채널 수를 구분해야 한다.

</details>

## PDF 전체 강의 내용

아래는 원본의 모든 페이지를 순서대로 옮긴 자료입니다. 페이지별 이미지는 수식·도표·코드의 배치를 보존합니다. 변환 텍스트는 OCR 인식 결과로 오탈자, 수식·표의 순서 오류가 있을 수 있습니다. 정확한 표기와 시각 정보는 각 페이지 이미지 또는 PDF를 확인하세요.

원본 PDF와 페이지 이미지는 `materials/` 아래에 있어 Git 추적에서 제외됩니다.

### PDF 1쪽

[원본 PDF 1쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=1)

<details>
<summary>1쪽 원본 이미지</summary>

![딥러닝 6강 PDF 1쪽](materials/lecture-pages/lecture-06/page-001.jpg)

</details>

```text
06
강
딥러닝
합성곱 신경망(1)
한국방송통신대학교에듀테크학과 우호성 교수
난 한국방송통신대학교
geep
learning
```

### PDF 2쪽

[원본 PDF 2쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=2)

<details>
<summary>2쪽 원본 이미지</summary>

![딥러닝 6강 PDF 2쪽](materials/lecture-pages/lecture-06/page-002.jpg)

</details>

```text
2 학습목차
1합성곱의 이해
합성곱 신경망의 구조
산 한국방송통신대학교
deep
learning
```

### PDF 3쪽

[원본 PDF 3쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=3)

<details>
<summary>3쪽 원본 이미지</summary>

![딥러닝 6강 PDF 3쪽](materials/lecture-pages/lecture-06/page-003.jpg)

</details>

```text
01
합성곱의 이해
난 한국빙송통신대학교
geep
learning
```

### PDF 4쪽

[원본 PDF 4쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=4)

<details>
<summary>4쪽 원본 이미지</summary>

![딥러닝 6강 PDF 4쪽](materials/lecture-pages/lecture-06/page-004.jpg)

</details>

```text
딥러닝
06합성곱신경망(1)
1. 영상처리와 컴퓨터 비전
• 영상처리
• 이미지를좋게만들거나변형하는 기술
• 예:밝기 조절, 노이즈제거,블러처리,사픈처리,윤곽선검출,흑백변환등
0 컴퓨터 비전
• 컴퓨터가이미지를이해하고판단하는기술
• 예:이미지 분류, 객체 탐지,얼굴인식등
난 한국빙중동신대학교
```

### PDF 5쪽

[원본 PDF 5쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=5)

<details>
<summary>5쪽 원본 이미지</summary>

![딥러닝 6강 PDF 5쪽](materials/lecture-pages/lecture-06/page-005.jpg)

</details>

```text
딥러닝
861
합성곱신경망(1)
2. 이미지의 구조
0 컬러(RGB) 이미지
• 빨강(R),초록(G),파랑(B)세 채널의 밝기값을 조합하여 색을 표현함
• 각채널의값은보통0~255범위로 표현됨
0 그레이스케일 이미지
• 색상정보없이 밝기정보만으로 이미지를 표현함
X
(가) 컬러(RGB) 채널
한극방송통신대학교
0
255
(나) 그레이스케일 채널
```

### PDF 6쪽

[원본 PDF 6쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=6)

<details>
<summary>6쪽 원본 이미지</summary>

![딥러닝 6강 PDF 6쪽](materials/lecture-pages/lecture-06/page-006.jpg)

</details>

```text
딥러닝
06 합성곱신경망(1)
2. 이미지의 구조
0 컬러(RGB) 이미지 픽셀값
메모리 1
주소:
OXC00001F264C4C4B0
0X000001F264C4C4B0
eu
ee
f?
ff
dc
0X000001F264C4C4C0
CD
dD
f2
ff
c8
UX000001F264C4C400
C3
fC
ff
Cl
DX000001F264C4C4E0
Dd
d9
fe
ff
De
0X000001F264C4C4FO
CU
dC
ff
C8
0x000001F264C4C500
CC
de
f2
ff
d
0X000001F264C4C510
ed fc
ff
f f
eC
0X000001F264C40520
d3 ecl
ff
ff
d1
DX000001F264C4C530
od dc
fb
ff
Da
0X000001F264C40540
C3 e2
ff
ff
c5
그레이스케일 이미지 픽셀 값
메모리 1
주소
OX0000028125F6DC30
0x0000028125F60C30
eC
eC
eC
f f
e8
e8
0x0000028125F6DC40
dd dd
dd
ff
dc
dc
0x0000028125F60C50
dc
dc
dc
ff
dd
d
UXl
028125F60060
dc
dc
dd
ff
dc
dc
Ux00000281
25F6UC70
de
de
de
ff
df
af
0x0000028125F60C80
de
de
de
ff
el
el
UXUU
00028125F60C90
f8
f8
f8
ff f8
f8
Ux0000028125F6DCAU
ea
ea
ea
ff
e9
e9
0x0000028125F6DCBO
db
ff
d9
DX0000028125F6DCC0
e1
el
ff
e2
e2
ea
f5
ff
d5
e5
f2 ff
f0
d9
f3
ff
Cr
d?
f8
ff
C8
d?
fa
d9
ff
ff
C1
d8
ff
ff
bf
¢8
FF
da
ff
ff
bf
dC
fe
ff
CO
dd
dd
ff
ff
C6
fd
ff
Ca
e
e2
fO
ff
de
eC
f5
ff
ea
fd
ff
ff
e6
f8
ff
ff
da
ed
ff
ff
c?
=6
ff ff bb
d9
f8
는 오는 2인
ff
bb
d9
fb ff
bf
dd
ff
e4
ff
ff
ch
e6
ff ff
cf
e9
ff
e8
ff
84
84
dd
ff
dc
dc
dd
ff dd
dd
dd
ff
dd
dd
af
ff
el
el
el
ff
ea
ea
f8
fT f3
f3
e9
ff
84
84
ff
0a
da
e2 ff
e5
e5
84
ff
e0
e0
el
dc ff
dc dc
dc
dd ff
dc
dc
dC
dd ff
de de
e0
ff
el
ea
ff
f5
f5
f3
ff
e
ed
ed
84
ff
db
da
ff
de 0e
e5
ff
e?
e7
한국방송통신대학교
ff
fF
```

### PDF 7쪽

[원본 PDF 7쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=7)

<details>
<summary>7쪽 원본 이미지</summary>

![딥러닝 6강 PDF 7쪽](materials/lecture-pages/lecture-06/page-007.jpg)

</details>

```text
딥러닝
06합성곱신경망(1)
3. 합성곱 연산
• 합성곱(Convolutton)
• 합성곱은 이미지에서 특정 패턴이나 특징을 찾아내기 위한 기본연산
• 영상처리에서는필터링연산이라고도함
• 필터를이미지위로이동시키며 각위치의값을 계산해 새로운 특징맵을 만듦
¼ 30 ¼
0
0
¼1 20
1
0
¼
1
1
0
0
0
1
1
0
110
0
Image
4
Convolved
Feature
한국방송통신대학교
```

### PDF 8쪽

[원본 PDF 8쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=8)

<details>
<summary>8쪽 원본 이미지</summary>

![딥러닝 6강 PDF 8쪽](materials/lecture-pages/lecture-06/page-008.jpg)

</details>

```text
딥러닝
06합성곱신경망(1)
3. 합성곱 연산
0 적용 사례: 포토샵, 사진 어플리케이션의 필터
• 이미지에 서로 다른필터를 적용하면 다양한효과를 만들 수 있음
(가) 원본 이미지
-1
-1
0.0625
0.125
-1
8
0.125
0.25
0.125
-1
-1
0.0625
0.125
(나) 윤곽선 검출 및 필터
(다) 블러 및 필터
-1
-1
(라) 샤픈 및 필터
(마) 엠보스 및 필터
한국방송통신대학교
```

### PDF 9쪽

[원본 PDF 9쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=9)

<details>
<summary>9쪽 원본 이미지</summary>

![딥러닝 6강 PDF 9쪽](materials/lecture-pages/lecture-06/page-009.jpg)

</details>

```text
딥러닝
86
합성곱신경망()
3. 합성곱 연산
0 적용 사례:분류 및 탐지 등
• 분류:이미지속주요객체를하나의범주로구분
• 분류+지역화:객체의범주와위치를 함께 예측
• 객체탐지:여러객체의종류와위치를각각예측
• 인스턴스 분할: 같은 범주의 객체라도 개별 객체 단위로 픽셀 영역을 구분
Object detection
Instance Segmentation
Classification
+ Localization
Classification
CAT
CAT
DOG
CAT
DOG
CAT
Multiple Objects
Single Object
한국방송통신대학교
```

### PDF 10쪽

[원본 PDF 10쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=10)

<details>
<summary>10쪽 원본 이미지</summary>

![딥러닝 6강 PDF 10쪽](materials/lecture-pages/lecture-06/page-010.jpg)

</details>

```text
딥러닝
06 합성곱신경망(1)
3. 합성곱 연산
• 적용 사례: 이미지 복원
• 저해상도이미지를 입력받아원래 이미지와 유사한형태로 복원하는 기술
• 이미지의 부족한 정보를 예측하여 해상도를 높이는 데 활용됨
8X8 input
32 X 32 samples
ground truth
출처 : Cao,Y,Zhang,Y,wu,l.etal Multi-channel attribute preservation for face deidentification.
Multimed Tools Appl 84, 11653-11677 (2025).
한국방송통신대학교
```

### PDF 11쪽

[원본 PDF 11쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=11)

<details>
<summary>11쪽 원본 이미지</summary>

![딥러닝 6강 PDF 11쪽](materials/lecture-pages/lecture-06/page-011.jpg)

</details>

```text
딥러닝
06합성곱신경망(1)
3. 합성곱 연산
0 적용 사례:흑백이미지 컬러화
• 흑백 이미지의 밝기와형태 정보를 바탕으로색상정보를 예측하여
컬러이미지로변환
100 year old pictures.
출처 : https://www.youtube.com/watch?v=ys5nM04Q0iy
한국방송통신대학교
```

### PDF 12쪽

[원본 PDF 12쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=12)

<details>
<summary>12쪽 원본 이미지</summary>

![딥러닝 6강 PDF 12쪽](materials/lecture-pages/lecture-06/page-012.jpg)

</details>

```text
딥러닝.
06합성곱신경망(1)
4. 합성곱 신경망의 필터
• 합성곱 신경망에서 어떻게 필터가 적용될까?
+
?
?
?
?
?
?
?
?
?
=
?
• 기존 영상처리 필터는 사람이 미리 정한 고정된 값을 사용함
• 합성곱 신경망은 필터 값을 사람이 직접 정하지 않음
• 많은 입력 데이터를학습하면서 특징을잘찾는 필터 가중치를
자동으로 조정함
단 한국방송통신대학교
```

### PDF 13쪽

[원본 PDF 13쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=13)

<details>
<summary>13쪽 원본 이미지</summary>

![딥러닝 6강 PDF 13쪽](materials/lecture-pages/lecture-06/page-013.jpg)

</details>

```text
02
합성곱 신경망의 구조
난 한국방송통신대학교
seep
learning
```

### PDF 14쪽

[원본 PDF 14쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=14)

<details>
<summary>14쪽 원본 이미지</summary>

![딥러닝 6강 PDF 14쪽](materials/lecture-pages/lecture-06/page-014.jpg)

</details>

```text
딥러닝
06합성곱신경망(1)
1. 합성곱 신경망과 MLP
• 합성곱 신경망 VS MLP
합성
신경망
MIP
- 이미지의 공간적 특징을 유지한 상태에서
특징을 추출함
- 필터 가중치 공유와 풀링을 통해 연산량을
줄일 수 있음
- 이미지를 1차원 배열로 펼친 뒤 입력으로
사용함
- 공간 정보가 줄어들어 이미지의 위치•형태
정보를 충분히 활용하기 어려움
난 한국빙송통신대학교
```

### PDF 15쪽

[원본 PDF 15쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=15)

<details>
<summary>15쪽 원본 이미지</summary>

![딥러닝 6강 PDF 15쪽](materials/lecture-pages/lecture-06/page-015.jpg)

</details>

```text
딥러닝
06 합성곱신경망(1)
2. 합성급 신경망의 주요 개념
• 합성곱 신경망 개념도
• 입력 ->합성곱층-> 풀링층 -> 완전연결층 -> 출력
Image
풀링
합성곱
입력
특징 맵
풀링된
특징 맵
한국방송통신대학교
완전연결
출력
```

### PDF 16쪽

[원본 PDF 16쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=16)

<details>
<summary>16쪽 원본 이미지</summary>

![딥러닝 6강 PDF 16쪽](materials/lecture-pages/lecture-06/page-016.jpg)

</details>

```text
딥러닝
합성곱신경망(1)
2. 합성급 신경망의 주요 개념
• 합성곱 신경망 개념도:입력
• 입력 단계에서는 이미지 데이터를 신경망이 처리할 수 있는 형태로 준비함
• 이미지는 높이, 너비, 채널로 구성된 3차원 데이터
• 컬러이미지 : 채널 3개(RGB), 그레이스케일이미지: 채널 1개
• 표기: (높이, 너비,채널수)
완전연결
Image
불링
학성곱
입력
특징 맵
풀링된
특징 맵
출력
한국방송통신대학교
```

### PDF 17쪽

[원본 PDF 17쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=17)

<details>
<summary>17쪽 원본 이미지</summary>

![딥러닝 6강 PDF 17쪽](materials/lecture-pages/lecture-06/page-017.jpg)

</details>

```text
딥러닝
합성곱신경망(1)
2. 합성급 신경망의 주요 개념
• 합성곱 신경망 개념도: 합성곱층
• 합성곱층은 CNN에서 핵심 연산이 이루어지는 계층
• 입력 데이터와필터(커널)를 적용하여 특징을 추출함
• 필터 크기는 일반적으로 3x3, 5x5, 7x 7처럼홀수 크기를 사용함
• 합성곱층의 출력 결과를 특징맵(featuremap)이라고함
완전연결
Imagg
합성곱
입력
특징 맵
풀링된
특징 맵
출력
한국방송통신대학교
```

### PDF 18쪽

[원본 PDF 18쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=18)

<details>
<summary>18쪽 원본 이미지</summary>

![딥러닝 6강 PDF 18쪽](materials/lecture-pages/lecture-06/page-018.jpg)

</details>

```text
딥러닝
06 합성곱신경망(1)
2. 합성급 신경망의 주요 개념
• 합성곱 신경망 개념도:합성곱층
1개 채널을 가진 4x4입력 데이터에 3x3필터를 적용하는 예
• 필터와입력 데이터의 일부 영역과 곱해지며 하나의값을
계산함
1단계
1
2
2
3
1
1
1
4
1
1X2+2x0+3x1+2x0+1x1+0x2+3x1+0x0+1x2=11
한국방송통신대학교
```

### PDF 19쪽

[원본 PDF 19쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=19)

<details>
<summary>19쪽 원본 이미지</summary>

![딥러닝 6강 PDF 19쪽](materials/lecture-pages/lecture-06/page-019.jpg)

</details>

```text
딥러닝
06. 합성곱신경망()
2. 합성급 신경망의 주요 개념
• 합성곱 신경망 개념도: 합성곱층
1개 채널을 가진 4x4입력 데이터에 3x3필터를 적용하는 예
• 필터가오른쪽으로한칸이동하면서같은 방식으로 계산을
반복함
• 각위치에서계산된값이 특징맵의한칸이됨
2단계
1
2
3
2
1
0
1
12
12
×
3
1
1
0
1
4
1
2x2+3x0+4x1+1x0+0x1+1x2+0x1+1x0+1×2=12
한국방송통신대학교
```

### PDF 20쪽

[원본 PDF 20쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=20)

<details>
<summary>20쪽 원본 이미지</summary>

![딥러닝 6강 PDF 20쪽](materials/lecture-pages/lecture-06/page-020.jpg)

</details>

```text
딥러닝
06. 합성곱신경망(1)
2. 합성급 신경망의 주요 개념
• 합성곱 신경망 개념도: 합성곱층
1개 채널을 가진 4x4입력 데이터에 3x3필터를 적용하는 예
• 필터가입력 데이터전체를 훑으면서 특징을 추출함
• 필터가이동할 수 있는 위치마다새로운 출력값이생성됨
3단계
1
2
2
1
3
4
0
1
×
3
0
4
1
1
2
0
1
12
1
0
=
2
1
1
2x2+1x0+0x1+3x0+0x1+1x2+1x1+4x0+1x2=9
한국방송통신대학교
```

### PDF 21쪽

[원본 PDF 21쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=21)

<details>
<summary>21쪽 원본 이미지</summary>

![딥러닝 6강 PDF 21쪽](materials/lecture-pages/lecture-06/page-021.jpg)

</details>

```text
딥러닝
06. 합성곱신경망(1)
2. 합성급 신경망의 주요 개념
• 합성곱 신경망 개념도: 합성곱층
1개 채널을 가진 4x4입력 데이터에 3x3필터를 적용하는 예
• 입력데이터보다작은 크기의 특징맵이생성됨
• 패딩을 사용하지 않으면 합성곱 결과의 크기는 줄어듦
4단계
1
2
3
2
1
0
1
×
0
2
=
3
0
1
1
9
12
12
0
2
1
4
1
1x2+0x0+1x1+0x0+1x1+1x2+4x1+1x0+1x2=12
한국방송통신대학교
```

### PDF 22쪽

[원본 PDF 22쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=22)

<details>
<summary>22쪽 원본 이미지</summary>

![딥러닝 6강 PDF 22쪽](materials/lecture-pages/lecture-06/page-022.jpg)

</details>

```text
딥러닝
06. 합성곱신경망(1)
2. 합성급 신경망의 주요 개념
• 합성곱 신경망 개념도:합성곱층
3개 채널을 가진 4x4입력 데이터에 3x 3필터를 적용하는 예
• 3개 채널입력에 3× 3필터를 적용할때, 하나의필터는
각채널에 대응하는 가중치를 함께 가짐
• 각채널의 계산 결과를합쳐 하나의 특징맵을생성함
:;
::
다 한국방송통신대학교
```

### PDF 23쪽

[원본 PDF 23쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=23)

<details>
<summary>23쪽 원본 이미지</summary>

![딥러닝 6강 PDF 23쪽](materials/lecture-pages/lecture-06/page-023.jpg)

</details>

```text
딥러닝
06합성곱신경망(1)
2. 합성급 신경망의 주요 개념
• 합성곱 신경망 개념도:합성곱층
3개 채널을 가진 4x4입력 데이터에 3x 3필터를 적용하는 예
×
0
0
Green
0
×
=
0
Blue
+
x
°
한국방송통신대학교
```

### PDF 24쪽

[원본 PDF 24쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=24)

<details>
<summary>24쪽 원본 이미지</summary>

![딥러닝 6강 PDF 24쪽](materials/lecture-pages/lecture-06/page-024.jpg)

</details>

```text
딥러닝
06합성곱신경망(1)
2. 합성급 신경망의 주요 개념
• 합성곱 신경망 개념도:합성곱층
3개 채널을 가진 입력 데이터에 두 개의 필터를 적용하는 예
• 두 개의 필터 적용하면 특징맵도 두 개가만들어짐
필터
(2개)
입력
(채널)
특징 맵
(2개)
(Red)
(Greem)
Feature Map
(Blue)
난 한국빙송통신대학교
```

### PDF 25쪽

[원본 PDF 25쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=25)

<details>
<summary>25쪽 원본 이미지</summary>

![딥러닝 6강 PDF 25쪽](materials/lecture-pages/lecture-06/page-025.jpg)

</details>

```text
딥러닝
06합성곱신경망(1)
2. 합성곱 신경망의 주요 개념
• 합성곱 신경망 개념도: 합성곱층
스트라이드(Stride)
• 필터가한 번에 이동하는 간격
• 작으면 더 촘촘히 계산하고,크면 출력 특징맵의 크기가
작아짐
• 특징맵의 크기는 입력 크기,필터 크기,스트라이드에 따라
달라짐
0
1
0. 0. 1:
0
0
1
0
Image
Convolved
Feature
4 한국방송통신대학교
```

### PDF 26쪽

[원본 PDF 26쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=26)

<details>
<summary>26쪽 원본 이미지</summary>

![딥러닝 6강 PDF 26쪽](materials/lecture-pages/lecture-06/page-026.jpg)

</details>

```text
딥러닝
06합성곱신경망(1)
2. 합성급 신경망의 주요 개념
• 합성곱 신경망 개념도: 합성곱층
패딩(Padding)
• 입력 데이터의 가장자리에 0과같은
추가하는 방법
• 패딩을 사용하면합성곱후에도
절하거나입력 크기와
동일하게 유지할 수 있음
• 이미지의 모서리나경계에있는
특징을 더 잘 반영할 때 유용함
4 한국방송통신대학교
```

### PDF 27쪽

[원본 PDF 27쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=27)

<details>
<summary>27쪽 원본 이미지</summary>

![딥러닝 6강 PDF 27쪽](materials/lecture-pages/lecture-06/page-027.jpg)

</details>

```text
딥러닝
06. 합성곱신경망(1)
2. 합성급 신경망의 주요 개념
• 합성곱 신경망 개념도: 합성곱층
특징맵의크기
특징맵의 크기 = 입력된 데이터 크기필터 큰기 + 2x 패당값+1
스트라이드
• 예:5x5입력 데이터에 3x3필터 적용
• 조건 : 스트라이드 1,패딩 0
• 결과: 출력 특징맵의 크기는 3×3으로 축소됨
1
0
0
1
1
0
0
0
1
1
0
0
0
0
0
0
1
0
0
1
0
0
0
*
1
1
2
0
2
1
3
0
2
한국방송통신대학교
```

### PDF 28쪽

[원본 PDF 28쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=28)

<details>
<summary>28쪽 원본 이미지</summary>

![딥러닝 6강 PDF 28쪽](materials/lecture-pages/lecture-06/page-028.jpg)

</details>

```text
딥러닝
06합성곱신경망(1)
2. 합성곱 신경망의 주요 개념
• 합성곱 신경망 개념도:합성곱층
합성곱증코드의예
keras.layers.Conv2D(filters, kernel_size, strides=(1, 1), padding='valid, activation=None)
•Filters:사용할필터의수
• kemel size:필터(커널)의크기
• Strides:필터가이동하는간격, 기본값은 (1, 1)
• padding : valid는 패딩 없음, same은 stride= 1일 때 입력과같은
공간크기유지
• Activation : 사용할 활성함수
한국방송통신대학교
```

### PDF 29쪽

[원본 PDF 29쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=29)

<details>
<summary>29쪽 원본 이미지</summary>

![딥러닝 6강 PDF 29쪽](materials/lecture-pages/lecture-06/page-029.jpg)

</details>

```text
딥러닝
06합성곱신경망(1)
2. 합성급 신경망의 주요 개념
• 합성곱 신경망 개념도:합성곱증
합성곱증코드의예
Conv2D class
keras. layers.Conv2D(
filters,
kernel_size,
strides=(1, 1),
padding="valid",
data_format=None,
dilation_rate=(1, 1),
groups=1,
activation=None,
use_blas 1rue,
Kernel_initializer="glorot_uniform",
bias_initializer="zeros",
kernel_regularizer=None,
bias_regularizer=None,
activity_regularizer=None,
kernel_constraint=None,
bias_constraint-None,
**kwargs
한국방송통신대학교
```

### PDF 30쪽

[원본 PDF 30쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=30)

<details>
<summary>30쪽 원본 이미지</summary>

![딥러닝 6강 PDF 30쪽](materials/lecture-pages/lecture-06/page-030.jpg)

</details>

```text
딥러닝
06합성곱신경망(1)
2. 합성급 신경망의 주요 개념
• 합성곱 신경망 개념도:합성곱층
활성함수 종류
• 활성함수는 신경망이
비선형패턴을학습하도록
도와주는 함수
• CNN에서는 ReLU가
자주 사용되며,
출력층에서는 문제 유형에
따라softax또는
sigmoid를 사용함
deserlalize(…….) : Returs activation tunction given a string identiler.
elu(...) : Exponential Linear Unit.
exponential(...) : Exponential activation function.
gelu(...) : Applles the Gaussian error linear unit (GELU) activation function.
get(...) : Returns function.
hard.sigmoid(...) : Hard sigmoid activation function.
l1near(...) : Linear activation function (pass-through).
mish(...) : Mish activation function.
relu(...) : Applies the rectifed linear unit activation function.
s0lu(...) : Scaled Exponentlal Linear Unit (SELU).
serialize(...) : Returns the string identifier of an activation function.
sigmoid(...) : Sigmoid activation function, sigmoid(x) = 1/ (1* exp(-x))
softmax(...) : Softmax converts a vector of values to a probability distribution.
softplus(…….) : Softplus activation function, softplus(x)= 10g(exp(x) + 1) .
softsign(…..): Softsign activation function, softsign(x) ex/ (abs(x) + 1) .
swish(...) : Swish activation function, swish(x)= X* sigmoid(x).
tanh(…..) : Hyperbolic tangent activation function.
한국방송통신대학교
```

### PDF 31쪽

[원본 PDF 31쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=31)

<details>
<summary>31쪽 원본 이미지</summary>

![딥러닝 6강 PDF 31쪽](materials/lecture-pages/lecture-06/page-031.jpg)

</details>

```text
딥러닝
06. 합성곱신경망(1)
2. 합성급 신경망의 주요 개념
• 합성곱 신경망 개념도:풀링층
• 풀링층은 합성곱층에서 만들어진 특징맵의 크기를 줄이는 계층
• 크기를 줄이기 때문에 다운샘플링 또는 서브샘플링이라고도함
• 일반적으로합성곱층 뒤에 배치되어 연산량을 줄이고 중요한 특징을 강조함
완전연결
Image
풀링
합성곱
입력
특징 맵
풀링된
특징 맵~
출력
한국방송통신대학교
```

### PDF 32쪽

[원본 PDF 32쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=32)

<details>
<summary>32쪽 원본 이미지</summary>

![딥러닝 6강 PDF 32쪽](materials/lecture-pages/lecture-06/page-032.jpg)

</details>

```text
딥러닝
06합성곱신경망(1)
2. 합성곱 신경망의 주요 개념
• 합성곱 신경망 개념도:풀링층
최대 풀링과평균 풀링
• 최대 풀링 : 영역안에서 가장큰값을 선택
• 평균 풀링 :영역안의평균값을 계산
입력
결과
입력
2
3
2
0
3
2
0
3
0
0
3
2
1
1
0
2
3
2
2
3
3
2
0
3
2
3
2
0
3
0
(가) 최대 풀링
(나) 평균 풀링
한국방송통신대학교
1
2
결과
2
1
```

### PDF 33쪽

[원본 PDF 33쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=33)

<details>
<summary>33쪽 원본 이미지</summary>

![딥러닝 6강 PDF 33쪽](materials/lecture-pages/lecture-06/page-033.jpg)

</details>

```text
딥러닝
06합성곱신경망(1)
2. 합성곱 신경망의 주요 개념
• 합성곱 신경망 개념도:풀링층
풀링의 특징
•데이터크기가줄어연산량이감소함
• 학습되는 가중치가없음
-정해진 영역에서 최댓값또는 평균값을 선택하는 방식
• 채널 수는변하지않음
-입력채널수와출력채널 수가동일함
• 작은위치변화에대한민감도를낮추는 데 도움이됨
4 한국방송통신대학교
```

### PDF 34쪽

[원본 PDF 34쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=34)

<details>
<summary>34쪽 원본 이미지</summary>

![딥러닝 6강 PDF 34쪽](materials/lecture-pages/lecture-06/page-034.jpg)

</details>

```text
딥러닝
06합성곱신경망(1)
2. 합성곱 신경망의 주요 개념
• 합성곱 신경망 개념도:풀링층
풀링층 이후의 크기
특징맵의 크기 = 입력된 데이터크기-풀링 크기 + 1
스트라이트
• 4×4데이터에 2×2최대 풀링을 적용하는 예
• 조건:스트라이드2
• 결과:4x4데이터가2x2로 축소됨
1
0
3
2
2
1
0
4
1
2
1
0
0
3
2
1
2
4
3
2
4 한국방송통신대학교
```

### PDF 35쪽

[원본 PDF 35쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=35)

<details>
<summary>35쪽 원본 이미지</summary>

![딥러닝 6강 PDF 35쪽](materials/lecture-pages/lecture-06/page-035.jpg)

</details>

```text
딥러닝
06합성곱신경망(1)
2. 합성곱 신경망의 주요 개념
• 합성곱 신경망 개념도: 풀링층
풀링층 코드의예
keras.layers.MaxPooling2D(pool_size=(2, 2), strides=None)
keras.layers,AveragePooling2D(pool_size=(2, 2), strides=None)
• pool size: 풀링에 사용할 영역의 크기, 기본값은 2,2)
• Strides: 풀링 영역이 이동하는 간격, 기본값은 None(pool.size
와같은 간격을 사용)
• MaxPodling?D는 최댓값을 선택하고,AveragePodling?D는
평균값을 계산함
다 한국방송통신대학교
```

### PDF 36쪽

[원본 PDF 36쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=36)

<details>
<summary>36쪽 원본 이미지</summary>

![딥러닝 6강 PDF 36쪽](materials/lecture-pages/lecture-06/page-036.jpg)

</details>

```text
딥러닝
합성곱신경망(1)
2. 합성급 신경망의 주요 개념
• 합성곱 신경망 개념도:완전연결증
• 완전연결층은한 층의 모든 뉴런이 다음 층의 모든 뉴런과 연결된 구조
• 전통적인 CNN에서는 합성곱층과 풀링층에서 추출한 특징을 바탕으로 완전연결층에서
최종 분류를 수행함
• 다층퍼셉트론(MLP)구조와유사함
완전연결
Image
합성곱
입력
특징 맵
풀링된
특징 맵
난 한국빙송통신데학교
```

### PDF 37쪽

[원본 PDF 37쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=37)

<details>
<summary>37쪽 원본 이미지</summary>

![딥러닝 6강 PDF 37쪽](materials/lecture-pages/lecture-06/page-037.jpg)

</details>

```text
딥러닝
06. 합성곱신경망(1)
2. 합성급 신경망의 주요 개념
• 합성곱 신경망 개념도:완전연결증
클래스
고양이
강아지
호랑이
4 한국방송통신대학교
소프트맥스(Softmax)
• 다중 클래스 분류의 출력층에서 주로 사용되는 활성함수
• 각 클래스에 속할 확률을0~1 사이의값으로 변환함
• 모든 클래스의 확률값을 더하면 항상 1됨
2~
softmaz(3;) =-
Pitentaten
출력 점수
3
2
1
지수값
20.09
7.39
2.75
소프트맥스
0.665(66.5%)
0.245(24.5%)
0.090(9%)
```

### PDF 38쪽

[원본 PDF 38쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=38)

<details>
<summary>38쪽 원본 이미지</summary>

![딥러닝 6강 PDF 38쪽](materials/lecture-pages/lecture-06/page-038.jpg)

</details>

```text
딥러닝
06합성곱신경망(1)
2. 합성급 신경망의 주요 개념
0 합성곱 신경망 개념도 :완전연결증
완전연결증
keras.layers.Flatten()
keras.layers.Dense(units, activation=None)
keras.layers.Dense(units, activation=None)
• Flatten0: 배치 차원을 제외한 다차원 특징맵을 1차원 배열로
변환
• Dense(units): 완전연결증을 구성하며, units는 출력 뉴런 수를
의미함
• Activation : 사용할 활성함수를 지정함
난 한국방송통신대학교
```

### PDF 39쪽

[원본 PDF 39쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=39)

<details>
<summary>39쪽 원본 이미지</summary>

![딥러닝 6강 PDF 39쪽](materials/lecture-pages/lecture-06/page-039.jpg)

</details>

```text
국정리하기
• 합성곱신경망은 일반적으로입력,합성곱층,풀링층, 완전연결층으로
구성된다.
• 입력은 이미지데이터를 높이•너비•채널형태로 준비하는 단계이다.
• 합성곱층은 필터를 이용하여 이미지의 주요 특징을 추출한다.
• 풀링층은 특징맵의 크기를 줄여 연산량을 낮추고 중요한 특징을
강조한다.
• 스트라이드와패딩은 특징맵의 크기에 영향을 준다.
• 완전연결증은 추출된 특징을 바탕으로 최종 분류 결과를 출력한다.
난 한국방송통신대학교
```

### PDF 40쪽

[원본 PDF 40쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_06%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=40)

<details>
<summary>40쪽 원본 이미지</summary>

![딥러닝 6강 PDF 40쪽](materials/lecture-pages/lecture-06/page-040.jpg)

</details>

```text
07
강
다음시간안내
합성곱 신경망(2)
한국빙송통신대학교
geep
learning
```
