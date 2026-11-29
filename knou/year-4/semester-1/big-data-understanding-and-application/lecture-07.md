# 7강. 추천시스템

- 과목: 빅데이터의이해와활용
- 원본: [강의 PDF](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf) · 47쪽
- 작성 방식: PDF 기반 핵심 정리 + 전체 페이지 변환

## 핵심 정리

신뢰도는 P(Y|X)=동시 포함 거래 수/X 포함 거래 수=20/40=0.5이다. 지지도 20/100=0.2와 구분한다.

지지도는 전체 거래 가운데 X와 Y가 함께 포함된 비율이므로 20/100이다. 신뢰도와 분모가 다르다.

## 복습 질문

1. 100건의 거래 중 X 포함 거래는 40건, X와 Y 동시 포함 거래는 20건이다. 규칙 X⇒Y의 신뢰도는?
2. 다음 설명은 옳은가? 이 문항에서 X⇒Y의 지지도는 0.2이다.

<details>
<summary>정답과 해설</summary>

1. **0.5** 신뢰도는 P(Y|X)=동시 포함 거래 수/X 포함 거래 수=20/40=0.5이다. 지지도 20/100=0.2와 구분한다.
2. **O** 지지도는 전체 거래 가운데 X와 Y가 함께 포함된 비율이므로 20/100이다. 신뢰도와 분모가 다르다.

</details>

## PDF 전체 강의 내용

아래는 원본의 모든 페이지를 순서대로 옮긴 자료입니다. 페이지별 이미지는 수식·도표·코드의 배치를 보존합니다. 변환 텍스트는 OCR 인식 결과로 오탈자, 수식·표의 순서 오류가 있을 수 있습니다. 정확한 표기와 시각 정보는 각 페이지 이미지 또는 PDF를 확인하세요.

원본 PDF와 페이지 이미지는 `materials/` 아래에 있어 Git 추적에서 제외됩니다.

### PDF 1쪽

[원본 PDF 1쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=1)

<details>
<summary>1쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 1쪽](materials/lecture-pages/lecture-07/page-001.jpg)

</details>

```text
빅데이터의 이해와 활용
서울대학교 통계학과
김용대 교수
• 더 나은 선택을 위한 통계학적 통찰의 힘•
데이터
과 학 자 의
650g4
사고법
3
1259
Volr89
김용대
지음
통계로 거짓말하기는 쉬워도,
통계 없이 진실을 말하기는 어렵다!
혼돈의 세계에서 규칙을 발견하는 열쇠, 데이터과학의 모든 것
동들이 세계에서 남용 하회하는 여기 데이터 파하이 없는
```

### PDF 2쪽

[원본 PDF 2쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=2)

<details>
<summary>2쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 2쪽](materials/lecture-pages/lecture-07/page-002.jpg)

</details>

```text
빅데이터의 이해와 활용
관심분야 : 생존분석, 베이즈통계,
통계적 기계학습, 딥러닝, 공정한 인공지능
• 데이터과학 분야 논문 및 프로젝트
Fast convergence rates of deep neural networks for
classification (2021, Neural Networks)
Nonconvex sparse regularization for deep neural
networks and its optimality (2022, Neural
Computation)
2022 SBS 국민의선택 대통령선거 / 지방선거 개표방송
당선확률예측 (2022, SBS)
화장품 처방 및 공정 분석을 통한 화장품 품질 예측 및 최
적공정설계 알고리즘 개발 (2022, 아모레퍼시픽)
```

### PDF 3쪽

[원본 PDF 3쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=3)

<details>
<summary>3쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 3쪽](materials/lecture-pages/lecture-07/page-003.jpg)

</details>

```text
빅데이터의 이해와 활용
빅데이터(Big Data) vs 라지데이터(Large Data)•••
• 빅데이터 (Big Data) : 모이는 데이터
• 라지데이터 (Large Data) : 모으는 데이터
0
```

### PDF 4쪽

[원본 PDF 4쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=4)

<details>
<summary>4쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 4쪽](materials/lecture-pages/lecture-07/page-004.jpg)

</details>

```text
강
07 빅데이터의 이해와 활용
추천시스템
```

### PDF 5쪽

[원본 PDF 5쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=5)

<details>
<summary>5쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 5쪽](materials/lecture-pages/lecture-07/page-005.jpg)

</details>

```text
빅데이터의 이해와 활용 07
추천시스템
학습목차
1
추천시스템이란
2 연관성 분석
3
) 협력적 정화
4) 추천시스템의 평가
```

### PDF 6쪽

[원본 PDF 6쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=6)

<details>
<summary>6쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 6쪽](materials/lecture-pages/lecture-07/page-006.jpg)

</details>

```text
빅데이터의
이해와 활용
1
1111------------------
추천시스템이란
```

### PDF 7쪽

[원본 PDF 7쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=7)

<details>
<summary>7쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 7쪽](materials/lecture-pages/lecture-07/page-007.jpg)

</details>

```text
빅데이터의 이해와 활용 07
추천시스템
1. 추천시스템이란
• 추천 시스템 (Recommendation System)
• 고객이 원하는 최적의 상품을 추천해주는 소프트웨어 및 방법
• 시스템이 자동으로 고객이 흥미를 가질만한 상품에 대한
정보를 제공
인터넷 쇼핑회사에서 널리 사용됨.
```

### PDF 8쪽

[원본 PDF 8쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=8)

<details>
<summary>8쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 8쪽](materials/lecture-pages/lecture-07/page-008.jpg)

</details>

```text
빅데이터의 이해와 활용0
추천시스템
1. 추천시스템이란
• 추천 시스템에서의 통계적 방법론
연관적 분석 방법
모집단 전체를 대상으로 추천 상품을 탐색
협력적 정화 방법
개인화된 추천을 위해 개발
산 한큐방송동산대
```

### PDF 9쪽

[원본 PDF 9쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=9)

<details>
<summary>9쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 9쪽](materials/lecture-pages/lecture-07/page-009.jpg)

</details>

```text
빅데이터의
이해와 활용
---------------
2
) 연관성 분석
```

### PDF 10쪽

[원본 PDF 10쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=10)

<details>
<summary>10쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 10쪽](materials/lecture-pages/lecture-07/page-010.jpg)

</details>

```text
빅데이터의 이해와 활용
추천시스템
2. 연관성 분석
• 연관적 분석 방법이란?
• 연관적 분석 데이터에 존재하는 항목(item)간의 if-then 형식의
연관규칙을 찾는 방법
• 마케팅에서는 손님의 장바구니에 들어있는 품목 간의 관계를 알아본다는
의미에서 장바구니분석(market basket analysis)이라고도 부름.
수 함태방송동산대
```

### PDF 11쪽

[원본 PDF 11쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=11)

<details>
<summary>11쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 11쪽](materials/lecture-pages/lecture-07/page-011.jpg)

</details>

```text
빅데이터의 이해와 활용0
추천시스템
2. 연관성 분석
• 연관적 분석 방법의 적용
서비스업
• 신용카드사, 은행 그
연관규칙을 통해 고객들이 특정 서비스를 받은 다음
어떤 서비스를 원하는지 미리 알 수 있음
객들의 기존 금융서비스 내역으로부터 대출과 같은
특정 서비스를 받을 가능성이 높은 고객을 찾을 수 있음
• 그 외에도 인터넷 쇼핑몰, 웹페이지 간 링크에 대한 분석 등에 적용
```

### PDF 12쪽

[원본 PDF 12쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=12)

<details>
<summary>12쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 12쪽](materials/lecture-pages/lecture-07/page-012.jpg)

</details>

```text
빅데이터의 이해와 활용
07
추천시스템
2. 연관성 분석
• 연관규칙의 분류
유용한 규칙
연관규칙
목요일에 식료품가게를 찾는 고객은 아기 기저귀와
맥주를 함께 구입하려는 경향이 있다.
한 회사의 전자제품을 구매하던 고객은 전자제품을
살 때 같은 회사의 제품을 사려는 경향이 있다.
새로 연 건축 자재점에서는 변기 덮개가 많이 팔린다.
자명한 규칙
설명이
불가능한
규칙
실제로 수많은 규칙 중 유용한 규칙을 발견하는 것은
분석자의 몫!
함크방송동산
```

### PDF 13쪽

[원본 PDF 13쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=13)

<details>
<summary>13쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 13쪽](materials/lecture-pages/lecture-07/page-013.jpg)

</details>

```text
빅데이터의 이해와 활용
07
추천시스템
2. 연관성 분석
• 연관성 분석의 예시
고객번호
1
2
3
4
5
품목
오렌지주스, 사이다
우유, 오렌지주스, 사이다
오렌지주스, 세제
오렌지주스, 세제, 사이다
식기세척제, 사이다.
표 1 : 편의점 거래 내역
4 한국방송동산대
```

### PDF 14쪽

[원본 PDF 14쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=14)

<details>
<summary>14쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 14쪽](materials/lecture-pages/lecture-07/page-014.jpg)

</details>

```text
빅데이터의 이해와 활용
07
추천시스템
2. 연관성 분석
연관성 분석의 예시
오렌지주스
식기세척제
우유
사이다
세제
오렌지주스 식기세척제
4
1
1
2
1
2
2
우유
1
1
1
1
0
1
0
0
표 2 : 동시구매표
사이다
2
1
0
3
1
사이다를 구입하는 고객은 오렌지주스를 산다.
세제
```

### PDF 15쪽

[원본 PDF 15쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=15)

<details>
<summary>15쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 15쪽](materials/lecture-pages/lecture-07/page-015.jpg)

</details>

```text
빅데이터의 이해와 활용
07
추천시스템
2. 연관성 분석
• 연관 규칙이 유용할 필요조건에 대한 측도
품목 x와 품목 Y 사이의 연관규칙을 X=> Y라 하자.
지지도
PXAY= x와 Y가 동시에 포함된 거래수
전체 거래수
신뢰도
P(YIX)=:
PCX AD x와 Y가 동시에 포함된 거래수
품목 X를 포함하는 거래수
향상도
P(Xny)
X와 Y가 동시에 포함된 거래수
P(X)P(Y)
=
품목 X를 포함하는 거래수 x 품목 Y를 포함하는 거래수
+ 한큐방송동시대
1학교
```

### PDF 16쪽

[원본 PDF 16쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=16)

<details>
<summary>16쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 16쪽](materials/lecture-pages/lecture-07/page-016.jpg)

</details>

```text
빅데이터의 이해와 활용 07추천시스템
2. 연관성 분석
• 지지도와 신뢰도에 관한 예시
편의점 거래 내역 예제
오렌지주스 =사이다 : 지지도 0.4 / 신뢰도 0.5
우유와 오렌지주스 = 식기세척제 : 지지도 0.2 / 신뢰도 1
```

### PDF 17쪽

[원본 PDF 17쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=17)

<details>
<summary>17쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 17쪽](materials/lecture-pages/lecture-07/page-017.jpg)

</details>

```text
빅데이터의 이해와 활용
07
추천시스템
2. 연관성 분석
• 향상도에 관한 예시
항목
A
B
C
{A,B}
{A,C}
{B,C}
{A,B,C}
추가 안함
전체 거래수
거래수
100
150
200
400
300
200
100
550
2000
표 3 : 피자집에서 토핑
A,B,C의 추가 여부
항목
A
B
C
{A,B}
{A,C}
{B,C}
{A,B,C}
품목이 포함된
거래수
100
150
200
400
300
200
100
표 4 : 상대도수
확률
0.450
0.425
0.400
0.250
0.200
0.150
0.050
항큐방송동스메회교
```

### PDF 18쪽

[원본 PDF 18쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=18)

<details>
<summary>18쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 18쪽](materials/lecture-pages/lecture-07/page-018.jpg)

</details>

```text
빅데이터의 이해와 활용
07
추천시스템
2. 연관성 분석
•
예시
규칙
X=Y
A=B
B=A
C=B
B= C
A= C
C=A
{A,B}= C
{B,C}=A
{A,C}= B
지지도
Pxny)
0.25
0.25
0.15
0.15
0.20
0.20
0.05
0.05
0.05
P(X)
0.450
0.425
0.400
0.425
0.450
0.400
0.250
0.150
0.200
표 5 : 피자거래 관련 지지도와 신뢰도
신뢰도
P(YIX)
0.556
0.588
0.375
0.353
0.444
0.500
0.200
0.333
0.25
전체 거래에서 품목 {B,C} 거래가
일어날 가능성 : 0.15
• 세 가지 품목을 포함하는 연관규칙 중
신뢰도가 가장 높은 규칙 : {B,C}= A
{B,C} = A은 실제 의미를 부여하기
어려움
향상도 고려
함큼방송동산대
학교
```

### PDF 19쪽

[원본 PDF 19쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=19)

<details>
<summary>19쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 19쪽](materials/lecture-pages/lecture-07/page-019.jpg)

</details>

```text
빅데이터의 이해와 활용
07
추천시스템
2. 연관성 분석
• 향상도
향상도 = 1
P(YIX) = P(Y)
향상도 >
1
P(YIX)> P(Y)
향상도 <1
P(YIX) CP(Y)
독립적인 관계
양의 상관 관계
음의 상관 관계
하크방송동산대
```

### PDF 20쪽

[원본 PDF 20쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=20)

<details>
<summary>20쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 20쪽](materials/lecture-pages/lecture-07/page-020.jpg)

</details>

```text
빅데이터의 이해와 활용0
추천시스템
2. 연관성 분석
• 선험적 알고리즘
• 만약 k개의 품목이 있는 경우에 2k개의 가능한 품목 집합이 있음.
k가 아주 큰 경우엔 모든 집합 중 지지도가 높은 집합을 찾는 것은
불가능
선험적 알고리즘을 이용
```

### PDF 21쪽

[원본 PDF 21쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=21)

<details>
<summary>21쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 21쪽](materials/lecture-pages/lecture-07/page-021.jpg)

</details>

```text
빅데이터의 이해와 활용 07
추천시스템
2. 연관성 분석
• 선험적 알고리즘이란?
• 최소 지지도를 갖는 연관규칙을 찾는 대표적인 방법.
• 최소 지지도보다 큰 집합 (빈발품목집합, frequent item set) 만을
대상으로 높은 지지도를 갖는 품목 집합을 찾음.
선험적 알고리즘
STEP 1 : 최소 지지도를 넘는 모든 빈발품목집합을 생성한다.
STEP 2 : 빈발품목집합에서 최소 신뢰도를 넘는 모든 규칙을
생성한다.
4 함크방송동산대
```

### PDF 22쪽

[원본 PDF 22쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=22)

<details>
<summary>22쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 22쪽](materials/lecture-pages/lecture-07/page-022.jpg)

</details>

```text
빅데이터의 이해와 활용
추천시스템
2. 연관성 분석
• 최소 지지도를 넘는 모든 빈발품목집합 생성
1. 개별 품목 중 최소 지지도를 넘는 모든 품목을 찾음
2. 찾은 개별 품목만을 이용하여 최소 지지도를 넘는
2가지 품목 집합을 찾음
3. 위의 두 단계에서 찾은 품목 집합을 결합하여 최소 지지도를
넘는 3가지 품목 집합을 찾음
4. 반복적으로 사용하여 최소지지도가 넘는 빈발품목집합들을 찾음
+ 함큐방송동산에
```

### PDF 23쪽

[원본 PDF 23쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=23)

<details>
<summary>23쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 23쪽](materials/lecture-pages/lecture-07/page-023.jpg)

</details>

```text
빅데이터의
이해와 활용
111111----------------
협력적 정화방법
```

### PDF 24쪽

[원본 PDF 24쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=24)

<details>
<summary>24쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 24쪽](materials/lecture-pages/lecture-07/page-024.jpg)

</details>

```text
빅데이터의 이해와 활용0
추천시스템
3. 협력적 정화방법
• 협력적 정화방법(Collaborative filtering)이란?
• 개인화된 추천을 위한 통계적 방법
• 개인화된 추천 : 개인의 선호도와 과거 상품 구매 이력 등을 분석하여 개인에게
최적인 상품을 추천
```

### PDF 25쪽

[원본 PDF 25쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=25)

<details>
<summary>25쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 25쪽](materials/lecture-pages/lecture-07/page-025.jpg)

</details>

```text
빅데이터의 이해와 활용
07
추천시스템
3. 협력적 정화방법
• 협력적 정화방법(Collaborative filtering)이란?
•주어진 고객과 상품들에 대한 선호도가 비슷한 고객을 조사
• 선호도가 비슷한 고객들이 좋아하는 상품 중 주어진 고객이 모르고 있는 상품을 추천
약교
```

### PDF 26쪽

[원본 PDF 26쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=26)

<details>
<summary>26쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 26쪽](materials/lecture-pages/lecture-07/page-026.jpg)

</details>

```text
빅데이터의 이해와 활용0
추천시스템
3. 협력적 정화방법
• 협력적 정화방법(Collaborative filtering)이란?
• n명의 고객과 p개의 상품이 있을 때, ri를 4번째 고객의 번째 상품의 선호도라 하자.
- 집합 O= {(리, 1): rus 이 관측됨 } 으로 정의하자.
• 협력적 정화방법은 소수의 관측된 선호도를 이용하여 대부분의 관측되지 않은
선호도를 추정하는 것이 목적.
• 협력적 정화방법은 크게 고객 중심의 협력적 정화 방법과 상품 중심의 협력적 정화방법
그리고 행렬 분해를 이용한 방법이 있음.
4함금방송동시대
```

### PDF 27쪽

[원본 PDF 27쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=27)

<details>
<summary>27쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 27쪽](materials/lecture-pages/lecture-07/page-027.jpg)

</details>

```text
빅데이터의 이해와 활용
07
추천시스템
3. 협력적 정화방법
• 고객 중심의 협력적 정화 방법
• 고객들 사이의 선호도 패턴의 유사성 측정.
• 두명의 고객 2와 v의 선호도 유사성의 척도 s(4, 0)로는 cosine 유사도 또는
상관계수가 많이 쓰인다.
Cur : 고객 u와 v에서 동시에 선호도를 관측한 상품들의 집합
1, 5 : 고객리와 v에서 관측된 선호도들의 평균
• Cosine 유사도
Lieon Tui ti
cos(2,2) =-
Mieouti Dieouril
• 상관계수
comr(¼,2) =
Liew(-⅝(70-⅝
```

### PDF 28쪽

[원본 PDF 28쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=28)

<details>
<summary>28쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 28쪽](materials/lecture-pages/lecture-07/page-028.jpg)

</details>

```text
빅데이터의 이해와 활용
추천시스템
3. 협력적 정화방법
• 고객 중심의 협력적 정화 방법
N(u):고객 v와 유사성이 큰 고객들의 집합
M(u): N(2)에 속해있는 고객 중 상품 1에 대한 선호도 정보가 있는 고객들의 집합
• 고객v의 상품 의 선호도 fu는 다음과 같이 추정된다.
LvEN.(a) ls(4,0)l
+ 한국방송동산대
```

### PDF 29쪽

[원본 PDF 29쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=29)

<details>
<summary>29쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 29쪽](materials/lecture-pages/lecture-07/page-029.jpg)

</details>

```text
빅데이터의 이해와 활용
07
추천시스템
3. 협력적 정화방법
• 상품 중심의 협력적 정화 방법
상품들 사이의 유사성 척도를 구한 후, 관측되지 않은 1u를 1번째 품목과 유사한
상품들의 고객 v의 선호도를 이용하여 추정
NO: 상품 i 와 유사성이 큰 상품들의 집합
Nh(): NO)에 속해있는 상품 중 고객 2에 대한 선호도 정보가 있는 상품들의 집합
• 고객 v의 상품 i의 선호도 fu는 다음과 같이 추정된다.
2jEM(ols(5,j)l
나 할금방송동심대학교
```

### PDF 30쪽

[원본 PDF 30쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=30)

<details>
<summary>30쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 30쪽](materials/lecture-pages/lecture-07/page-030.jpg)

</details>

```text
빅데이터의 이해와 활용
07
추천시스템
3. 협력적 정화방법
• 협력적 정화방법의 예시
John
Lucy
Eric
Diane
The
matrix
5
1
2
4
Titanic
Die Hard
1
5
3
2
2
3
5
표 7 : 선호도 데이터 예
Forrest
Gump
2
5
5
3
Wall-E
5
+ 함큐방송통신비
```

### PDF 31쪽

[원본 PDF 31쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=31)

<details>
<summary>31쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 31쪽](materials/lecture-pages/lecture-07/page-031.jpg)

</details>

```text
빅데이터의 이해와 활용
07
추천시스템
3. 협력적 정화방법
• 협력적 정화방법의 예시
- Eric과 Lucy, Diane의 유사성 척도를 0.75, 0.15라 하자.
•Eric의 'Titanic'에 대한 선호도 추정치는
0.75× 5+ 015×3
☆=
-= 4.67
0.75 + 0.15
Titanic'과 가장 유사한 영화가 'Forest Gump'와 'WallE'이고
유사성 척도가 각각 0.85, 0.75라 하자.
'Titanic'에 대한 Eric의 선호도는
085×5+ 075×4
A=
= 4.53
0.85+ 0.75
4함금방송동시대
학교
```

### PDF 32쪽

[원본 PDF 32쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=32)

<details>
<summary>32쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 32쪽](materials/lecture-pages/lecture-07/page-032.jpg)

</details>

```text
빅데이터의 이해와 활용
07
추천시스템
3. 협력적 정화방법
• 고객 중심 방법 vs 상품 중심 방법
정확도
고객의 수가 상품의 수 보다 매우 큰 경우 : 상품 중심 방법의 예측력이 우수
상품의 수가 고객의 수 보다 매우 큰 경우 : 고객 중심 방법의 예측력이 우수
계산의 효율성
고객의 수가 상품의 수 보다 매우 큰 경우 : 상품 중심 방법이 더 효율적
상품의 수가 고객의 수 보다 매우 큰 경우 : 고객 중심 방법이 더 효율적
안정성
고객이 상품보다 빨리 변하는 경우 : 상품 중심 방법이 더 안정적 (온라인 쇼핑)
상품이 고객보다 빨리 변하는 경우 : 고객 중심 방법이 더 효율적 (논문 추천)
```

### PDF 33쪽

[원본 PDF 33쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=33)

<details>
<summary>33쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 33쪽](materials/lecture-pages/lecture-07/page-033.jpg)

</details>

```text
빅데이터의 이해와 활용
07
추천시스템
3. 협력적 정화방법
• 고객 중심 방법 vs 상품 중심 방법
해석력
상품 중심 방법은 고객에게 추천된 상품과 유사한 상품을 추천함으로써
추천결과에 대한 설명을 효율적으로 전달
놀라움
고객 중심 방법은 고객들 사이의 관계를 이용하기 때문에 상품의 유사성을
넘어선 추천이 가능 로맨스 영화 동호회 회원들에게 특정 자동차를 추천)
나 하금방송동심
```

### PDF 34쪽

[원본 PDF 34쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=34)

<details>
<summary>34쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 34쪽](materials/lecture-pages/lecture-07/page-034.jpg)

</details>

```text
빅데이터의 이해와 활용 07
추천시스템
3. 협력적 정화방법과 행렬분해
• 행렬분해를 이용한 협력적 정화방법
• 협력적 정화 방법은 이해하기 쉽다는 장점이 있으나, 고객과 상품의 수가 증가 할
때 계산량이 빠르게 증가.
• 많은 경우에 관측된 선호도의 수가 적어 최근 방법의 예측력이 떨어짐
행렬 분해를 이용한 협력적 정화 방법
학교
```

### PDF 35쪽

[원본 PDF 35쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=35)

<details>
<summary>35쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 35쪽](materials/lecture-pages/lecture-07/page-035.jpg)

</details>

```text
빅데이터의 이해와 활용
추천시스템
3. 협력적 정화방법과 행렬분해
• 행렬분해를 이용한 협력적 정화방법
• n X p 차원 선호도 행렬 R=(rui)을 n xr 차원 행렬 A=(aux)와 rXp
차원 행렬 B = (bki)로 분해
• r은 데이터의 잠재차원 - 관측된 선호도의 수에 비례해 결정
• 0는 관측된 선호도의 고객과 상품의 집합
AB=argmin Z (Has-
(라,i)EO
K=1
- R = AB로 추정
+ 힘큐방송동산대
```

### PDF 36쪽

[원본 PDF 36쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=36)

<details>
<summary>36쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 36쪽](materials/lecture-pages/lecture-07/page-036.jpg)

</details>

```text
빅데이터의
이해와 활용
4
추천 시스템의 평가
```

### PDF 37쪽

[원본 PDF 37쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=37)

<details>
<summary>37쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 37쪽](materials/lecture-pages/lecture-07/page-037.jpg)

</details>

```text
빅데이터의 이해와 활용
07
추천시스템
4. 추천 시스템의 평가
• 추천 시스템의 성능 평가
상대적 평가
평균절대오차, 평균제곱오차, 정확도, 재현율
절대적 평가
A/B 검증
학교
```

### PDF 38쪽

[원본 PDF 38쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=38)

<details>
<summary>38쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 38쪽](materials/lecture-pages/lecture-07/page-038.jpg)

</details>

```text
빅데이터의 이해와 활용
07
추천시스템
4. 추천 시스템의 평가
• 선호도 정확도 측정
선호도 ru의 추정량 M의 오차
• 추천 시스템으로 선호도를 예측한 (고객, 상품)쌍의 집합을 R이라 하자.
추천 시스템의 성능은 평균절대오차 또는 평균제곱오차를 이용하여 비교
평균절대오차
평균제곱오차
2
Iui -mil/|R
(라,i)ER
2
(rui-rui)?/RI
(라,i)ER
1R은 집합R의 원소 수
4 한국방송동심대학교
```

### PDF 39쪽

[원본 PDF 39쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=39)

<details>
<summary>39쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 39쪽](materials/lecture-pages/lecture-07/page-039.jpg)

</details>

```text
빅데이터의 이해와 활용
07
추천시스템
4. 추천 시스템의 평가
• 추천 상품의 정확도 측정
추천 시스템으로 고객과 그 고객에게 추천 된 상품 쌍들의 집합을 K라 하자.
• 은 고객과 그 고객이 실제로 구매한 상품 쌍들의 집합이라 하자.
• 추천결과에 대한 성능지표로는 정확도(precision)과 재현율(recall)이 있음.
정확도
IK n지/즈
1K은 집합K의 원소 수
재현율
IK nKI/지
난 힘큐방송동심!
학교
```

### PDF 40쪽

[원본 PDF 40쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=40)

<details>
<summary>40쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 40쪽](materials/lecture-pages/lecture-07/page-040.jpg)

</details>

```text
빅데이터의 이해와 활용 07
추천시스템
4. 추천 시스템의 평가
• 추천 상품의 정확도 측정
정확도와 재현율은 반비례
선호도 점수가 매우 높은 경우에만 상품을 추천하면 정확도는 올라가지만
재현율은 낮아짐.
추천 시스템의 평가를 위해선 정확도와 재현율을 적절히 고려해야 함.
0.8
0.6
ronei
0.4
정확도-재현율 곡선
0.2-
0.2
0.4
0.6
0.8
Rocall
그림 1: 정확도-재현율 곡선 예시
학교
```

### PDF 41쪽

[원본 PDF 41쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=41)

<details>
<summary>41쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 41쪽](materials/lecture-pages/lecture-07/page-041.jpg)

</details>

```text
빅데이터의 이해와 활용 07
추천시스템
4. 추천 시스템의 평가
• A/B 검증
추천 시스템이 사용되지 않은 경우에 비해 추천 시스템을 사용할 때 증가하는
매출을 살펴보기 위한 통계적 방법론
• 전체 고객을 추천시스템을 사용하여 상품을 추천한 그룹 A와 그렇지 않은
그룹 B로 랜덤하게 나눔.
일정 시간이 지난 후 매출액을 비교
장점
효율적이고 과학적인 평가 방법
단점
비용을 감수해야함
```

### PDF 42쪽

[원본 PDF 42쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=42)

<details>
<summary>42쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 42쪽](materials/lecture-pages/lecture-07/page-042.jpg)

</details>

```text
빅데이터의 이해와 활용
07
추천시스템
추천 시스템의 예시
• 아마존의 도서 추천 시스템
Your Recommendations
Software Requirements
LOOK INSIDE!
"Requrements" are essential for creating successful software because they let users
and developers agree on what features will be delvered in new systems. K.arl
Wiegers's Software Requirements shows... Read more
| (Why was I recommended this?)
30
More Recommendations
Star Wars- Episode L, The Phantom Manace DVI ~ Liam Neeson (Whyz)
The Sopranas- The Complete Second Season DVD ~ Sopranos (whyz)
Death March by Edward Yourdon (whez)
®
The Pragnatic Programmer by Andrew Hunt, et al (whyz)
<그림 2> 아마존 홈페이지(www.amazon.com)의
"Your recommendation"
학교
```

### PDF 43쪽

[원본 PDF 43쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=43)

<details>
<summary>43쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 43쪽](materials/lecture-pages/lecture-07/page-043.jpg)

</details>

```text
빅데이터의 이해와 활용
07
추천시스템
추천 시스템의 예시
• 넷플릭스의 영화 추천시스템
New Suggestions for Sungmoon
A Time to Kill
Because you enjoyed:
The Rock
Air Force One
Armageddon
GoodFellas: Speclal
Edition
Because you enjoyed:
The Usual Suspects
The Silence of the
Lambs
Goodlitlats
Add
☆•
☆
사마다
© Not Interested
Add
S Not Interested
<그림 3> Netflix의 영화추천 예
See all >
Glory
Because you enjoyed;
Philadelphia
Saving Private Ryan
Braveheart
GLORY
Add
☆☆다
@ Not Interested
지금방해해산대학교
```

### PDF 44쪽

[원본 PDF 44쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=44)

<details>
<summary>44쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 44쪽](materials/lecture-pages/lecture-07/page-044.jpg)

</details>

```text
빅데이터의 이해와 활용
07
추천시스템
추천 시스템의 예시
• 유튜브의 영상 컨텐츠 추천시스템
Youube
Nature
Hiking
Smartphone
Music
Dance
Performance
Stree
How ltake care of indoor plants
PlantFOR• 46K views •1 week ago
Wild warehouse dance routine 2021
Elice Deleon • 13K views • 4 days agol
8 miles hiking trip alone in the spring
Ajiwa Graves • 2K views • 2 weeks agol
<그림 4> YouTube 앱 내의 추천 영상
```

### PDF 45쪽

[원본 PDF 45쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=45)

<details>
<summary>45쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 45쪽](materials/lecture-pages/lecture-07/page-045.jpg)

</details>

```text
빅데이터의 이해와 활용 07 추천시스템
교과서 같이 읽기
교재 131p. 4.3 A/B 검증 #
• 추천시스템 개발을 위한 실무적 고려사항
하지만, A/B 검증을 하기 위해서는 기업은 비용을 감수해야 한다. 특히, 추천
시스템이 효과적인 경우 추천시스템이 적용되지 않은 B그룹의 매출 감소를 기업
은 감수해야 한다. 따라서, 일반적으로는 추천시스템의 개발단계에서는 4.1절이
나 4.2절에서 소개된 성능평가방법을 이용하고, 마지막으로 개발된 최종모형의
평가를 위해서 A/B 검증이 사용된다.
약교
```

### PDF 46쪽

[원본 PDF 46쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=46)

<details>
<summary>46쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 46쪽](materials/lecture-pages/lecture-07/page-046.jpg)

</details>

```text
빅데이터의 이해와 활용
07
추천시스템
요약
• 추천시스템은 쇼핑고객이 원하는 최적의 상품을 추천해주는
소프트웨어 및 방법론을 지칭
• 연관성 분석을 통한 추천시스템과 협력적 정화방법을 통한 추천시스템이 있음
연관성 분석은 데이터에 존재하는 항목간의 if-then 형식의
연관규칙을 찾는 방법
• 연관규칙을 찾기 위한 측도로 지지도, 신뢰도, 향상도를 사용
협력적 정화 방법은 개인화된 추천을 위한 통계적 방법이며
고객 중심, 품목 중심, 행렬분해를 이용한 방법이 있음
• 추천 시스템의 성능을 평가하는 방법으로는 평균절대오차, 평균제곱오차,
정확도, 재현율, A/B 검증이 있음
```

### PDF 47쪽

[원본 PDF 47쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_07%EA%B0%95_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf#page=47)

<details>
<summary>47쪽 원본 이미지</summary>

![빅데이터의이해와활용 7강 PDF 47쪽](materials/lecture-pages/lecture-07/page-047.jpg)

</details>

```text
강
08
기계학습
다음시간 안내
수고하셨습니다!
versity)
```
