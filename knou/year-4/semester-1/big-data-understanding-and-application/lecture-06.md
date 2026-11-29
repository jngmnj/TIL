# 6강. 데이터 시각화

- 과목: 빅데이터의이해와활용
- 원본: [강의 PDF](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf) · 39쪽
- 작성 방식: PDF 기반 핵심 정리 + 전체 페이지 변환

## 핵심 정리

시각화는 인지와 의사결정을 돕는 수단이다. 정직함·간결함·정확성과 비교 가능성이 중요하다.

강의는 숨은 의미를 발견·설명하고 의사결정에 필요한 통찰을 얻는 인지적 역할을 강조한다.

## 복습 질문

1. 두 집단을 비교하는 그래프의 디자인 원칙으로 적절한 것은?
2. 다음 설명은 옳은가? 데이터 시각화의 목적은 장식용 이미지를 만드는 것에만 한정된다.

<details>
<summary>정답과 해설</summary>

1. **동일한 기준으로 비교 가능하게 하고 자료를 왜곡하지 않는다.** 시각화는 인지와 의사결정을 돕는 수단이다. 정직함·간결함·정확성과 비교 가능성이 중요하다.
2. **X** 강의는 숨은 의미를 발견·설명하고 의사결정에 필요한 통찰을 얻는 인지적 역할을 강조한다.

</details>

## PDF 전체 강의 내용

아래는 원본의 모든 페이지를 순서대로 옮긴 자료입니다. 페이지별 이미지는 수식·도표·코드의 배치를 보존합니다. 변환 텍스트는 OCR 인식 결과로 오탈자, 수식·표의 순서 오류가 있을 수 있습니다. 정확한 표기와 시각 정보는 각 페이지 이미지 또는 PDF를 확인하세요.

원본 PDF와 페이지 이미지는 `materials/` 아래에 있어 Git 추적에서 제외됩니다.

### PDF 1쪽

[원본 PDF 1쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=1)

<details>
<summary>1쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 1쪽](materials/lecture-pages/lecture-06/page-001.jpg)

</details>

```text
강
06빅데이터의 이해와 활용
데이터 시각화
```

### PDF 2쪽

[원본 PDF 2쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=2)

<details>
<summary>2쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 2쪽](materials/lecture-pages/lecture-06/page-002.jpg)

</details>

```text
빅데이터의 이해와 활용 06
데이터 시각화
학습목차
1 데이터 시각화
2) 시간 시각화
3 텍스트 시각화
4) 소셜 네트워크 시각화
5
데이터 시각화의 도구
```

### PDF 3쪽

[원본 PDF 3쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=3)

<details>
<summary>3쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 3쪽](materials/lecture-pages/lecture-06/page-003.jpg)

</details>

```text
빅데이터의
이해와 활용
1
1111------------------
데이터 시각화
```

### PDF 4쪽

[원본 PDF 4쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=4)

<details>
<summary>4쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 4쪽](materials/lecture-pages/lecture-06/page-004.jpg)

</details>

```text
빅데이터의 이해와 활용
06
데이터 시각화
1. 데이터 시각화
• 데이터 시각화란?
• "컴퓨터를 사용하여 인지를 넓힐 수 있도록 데이터를 상호작용이
가능한 시각적 형태로 만드는 것" (Card 등, 1998)
• 단순히 이미지를 만드는 과정이 아니라,
이미지를 통해 인지 과정을 도움
• 데이터의 숨은 의미를 발견하고, 설명하고, 이를 통해 의사결정을
내리는데 도움을 주는 통찰력(insight)을 가지게 함
- 이런 이유로 시각화는 외부인지보조(extemal condition aid)라고
불리우기도 함
4함큐방송동산에
```

### PDF 5쪽

[원본 PDF 5쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=5)

<details>
<summary>5쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 5쪽](materials/lecture-pages/lecture-06/page-005.jpg)

</details>

```text
빅데이터의 이해와 활용
06
1. 데이터 시각화
• 데이터 시각화란?
데이터 시각화
존 스노우의
런던의 콜레라 지도
```

### PDF 6쪽

[원본 PDF 6쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=6)

<details>
<summary>6쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 6쪽](materials/lecture-pages/lecture-06/page-006.jpg)

</details>

```text
빅데이터의 이해와 활용 06
데이터 시각화
1. 데이터 시각화
• 데이터 시각화의 원칙
- 데이터 시각화는 잘못된 인지를 유도할 수 있기 때문에 정보를
올바르게 전달하기 다음의 두가지 원칙을 지켜야 함
- 첫째, 데이터 시각화는 정직해야 한다.
- 둘째, 정보의 시각화 과정에서 디자인은 항상 간결하고
정확해야 한다.
```

### PDF 7쪽

[원본 PDF 7쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=7)

<details>
<summary>7쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 7쪽](materials/lecture-pages/lecture-06/page-007.jpg)

</details>

```text
빅데이터의 이해와 활용06
데이터 시각화
1. 데이터 시각화
• 데이터 시각화의 원칙
• 터프트(Tufte, 2001)의 데이터 시각화의 8가지 원칙
- 첫째, 데이터 그 자체를 보여주는 것이 중요하다.
- 둘째, 화려한 그래픽에 너무 집중하지 않게 한다.
- 셋째, 데이터 자체가 말하고자 하는 바를 왜곡하지 말라.
- 넷째, 너무 많은 정보를 작은 화면에 보여주려고 하지 말라.
- 다섯째, 많은 양의 데이터가 일관성을 가져야 한다.
- 여섯째, 서로 다른 데이터를 손쉽게 비교할 수 있게 한다.
- 일곱째, 데이터는 깊이 들어가 자세히 살펴볼 수 있어야 한다.
- 여덟째, 통계 결과, 설명을 데이터와 함께 보여주어야 한다.
대학교
```

### PDF 8쪽

[원본 PDF 8쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=8)

<details>
<summary>8쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 8쪽](materials/lecture-pages/lecture-06/page-008.jpg)

</details>

```text
빅데이터의
이해와 활용
1111------------------
2
시간 시각화
```

### PDF 9쪽

[원본 PDF 9쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=9)

<details>
<summary>9쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 9쪽](materials/lecture-pages/lecture-06/page-009.jpg)

</details>

```text
빅데이터의 이해와 활용
00
데이터 시각화
2. 시간 시각화
• 시간 시각화
시계열 데이터는 데이터
시각화의 가장 기본적인 형태
- 이러한 데이터를 통해 우리가
파악할 수 있는 대표적인
것은 경향성(trend)
구글 독감 트렌드
Explore flu trends - United States
Weve found that certain search terms are good indicators of flu activity. Google Flu Trends uses
aggregated Google search data to estimate fiu activity. Leam more.2
National
• 2013-2014 • Past years r
High
Moderate
LOW
Aug
Sep
States | Cities (Experimental)
Odt
Nov
Apr
Estimates were made using a model that proved accurate when compared to historic official flu
activity data. Data current through February 6, 2014.
```

### PDF 10쪽

[원본 PDF 10쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=10)

<details>
<summary>10쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 10쪽](materials/lecture-pages/lecture-06/page-010.jpg)

</details>

```text
빅데이터의 이해와 활용 06
데이터 시각화
2. 시간 시각화
선 그래프
• 대부분의 시계열 데이터를 표현할 수 있는 그래프
• 하나의 그래프에 여러개의 데이터를 그려서 비교할 수 있다는 장점이 있음
96.3
P
'98.8 00.8 01.7 02.12
T
P
P
'05.4
T
08.1 09.2
PT
118 13.3
P
T
'17.9
P(잠정)
110
동행 종합지수 순환변동치
102.4
100
~~~~~~
'95 '96 96 98 99'00 '01 02 03 04 05 '06 07 08 09'10 11 12 13 14 15 16'17 18 19 20 21 22
우리나라 경기동행지수 순환변동치의 추이
```

### PDF 11쪽

[원본 PDF 11쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=11)

<details>
<summary>11쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 11쪽](materials/lecture-pages/lecture-06/page-011.jpg)

</details>

```text
빅데이터의 이해와 활용
06
데이터 시각화
2. 시간 시각화
점 그래프
점 그래프(산점도, Scatter Plot)는 시간에 따라
데이터 포인트로 표현하는 그래프
- 데이터 포인트 수가 많을 때 적합
wtod I Volme stmdeszaton o ana.C: 1 atmon
Sae Name Eather, ABart Lams 51.00067 0ng. Longece.1102 0ng. Sur Dame 1981.10.24
Sultur dloxlde (ualma
아황산 가스 추이 그래프
JAN| FEB MAR APR | MAY
NOV | DEC
1999• 2000
Time Zone MST
+ 힘크방송동심
```

### PDF 12쪽

[원본 PDF 12쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=12)

<details>
<summary>12쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 12쪽](materials/lecture-pages/lecture-06/page-012.jpg)

</details>

```text
빅데이터의 이해와 활용06
데이터 시각화
2. 시간 시각화
막대 그래프
• 연속형의 데이터가 아니라, 시간에 따라 명확하게 구분되는
데이터 포인트를 사용할 때 적합한 그래프
- 데이터 포인트가 일정하게 분포되어 있을 때 주로 사용
〈5대광역시>
〈8개 도>
(만호)
57
4-
3-
2-
1ㅢ
0
19.1 7 20.1 7 21.1
(만호)
57
4
3-
2
1
0
10
19.1
지역별 주택거래량
7 20.1
7 21.1
10
```

### PDF 13쪽

[원본 PDF 13쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=13)

<details>
<summary>13쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 13쪽](materials/lecture-pages/lecture-06/page-013.jpg)

</details>

```text
빅데이터의 이해와 활용
06
데이터 시각화
2. 시간 시각화
• 누적 그래프
막대 그래프와 동일한 경우에 사용 하나 범주가 여러 개일 경우,
그리고 단순히 범주를 서로 비교하는 것이 아니라 모두를 합친 것이
의미를 가질 때 사용
(%)
100
2.9
3.1
3.8
5.1
7.2
10.8
15.7
25.5
80
34.4
40.1
43.8
46.4
65세+
54.8
54.4
62.2
60-
69.3
71.7
73.1
54.8
40-
66.0
56.8
51.1
43.8
46.1
15-64세
20
42.3
42.5
34.0
25.6
0
21.1
2000
16.1
12.2
2020
8.5
8.8
2040
8.8
7.7
7.5
2070
0-64세
1960
1980
연령계층별 인구 구성비, 1960~2070년(중위)
```

### PDF 14쪽

[원본 PDF 14쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=14)

<details>
<summary>14쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 14쪽](materials/lecture-pages/lecture-06/page-014.jpg)

</details>

```text
빅데이터의 이해와 활용
06
데이터 시각화
2. 시간 시각화
• 버블 그래프
• 점 그래프가 단순히 데이터 포인트를 점으로 표현하는데 비해
버블(Bubble) 그래프는 원의 크기가 데이터의 어떠한 값을 표현
• 시간에 따라 변화하는 두개의 값, 즉 버블의 X, y 위치, 크기 등을
모두 한번에 보여줄 수 있음
2021
갭마인더 버블 그래프
Incomer (3
학교
```

### PDF 15쪽

[원본 PDF 15쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=15)

<details>
<summary>15쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 15쪽](materials/lecture-pages/lecture-06/page-015.jpg)

</details>

```text
빅데이터의 이해와 활용 06
데이터 시각화
2. 시간 시각화
• 칼라 스케일 그래프
• 막대 그래프의 높이 대신 시각적인 색으로 차이가 나게 보여주는
그래프
주로 X, y축을 활용한 패턴을 보여주어야 할 때 사용
FeD
Mar
Dec
Jan
③ Summary of Pull Requests, issues opened and commits. Lear more.
github 사용자의 활동 그래프
Less
More
```

### PDF 16쪽

[원본 PDF 16쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=16)

<details>
<summary>16쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 16쪽](materials/lecture-pages/lecture-06/page-016.jpg)

</details>

```text
빅데이터의
이해와 활용
3
1111------------------
) 텍스트 시각화
```

### PDF 17쪽

[원본 PDF 17쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=17)

<details>
<summary>17쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 17쪽](materials/lecture-pages/lecture-06/page-017.jpg)

</details>

```text
빅데이터의 이해와 활용
06
데이터 시각화
3. 텍스트 시각화
• 텍스트 시각화
문서의 핵심(gist)을 손쉽게 파악
많은 양의 문서를 분류해서 전체 문서를 조망
• 문서의 내용이나 문서의 집합이 어떻게 서로 다른지 비교
• 시간에 따라 텍스트가 어떻게 변해왔는지 분석
• 텍스트에 나타나는 패턴 파악
4 한국방송동시대
```

### PDF 18쪽

[원본 PDF 18쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=18)

<details>
<summary>18쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 18쪽](materials/lecture-pages/lecture-06/page-018.jpg)

</details>

```text
빅데이터의 이해와 활용 06
) 데이터 시각화
3. 텍스트 시각화
• 워드 클라우드(Word Cloud)
• 문서에 등장한 단어의 빈도수를 이용하여 어떠한 단어를 많이
사용했는지 시각화
• 무수히 많은 문서에서 중요한 단어를 추출하는데 유용
plor animation studio)
hare krishno temple
pancreatic concer
trop of thinking
month mention of we
amazing women
fear of embarrassment great Work entre odut lte
final issues
amount of spoce
COT
ww college life
bock cover
biological mother
morning country rood
successful animotion studio
animoted feotures film
apple
personal computer callgraphy class
final adoption paper
year
different letter combination
first computer bet cologrery ratruetons or csre
whole earth catalog
college groduote students
unexpected baby boy
single best invention
turn of events pancreas porets paroon
son serif typefoce
foce of death
wondertu tpogropty reed college
heort of apple
frst mocintosh computer
generation of entrepreneur Kds everything
ceo of apple
스티브 잡스의 스탠포드 대학교
졸업식 축사의 워드 클라우드
```

### PDF 19쪽

[원본 PDF 19쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=19)

<details>
<summary>19쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 19쪽](materials/lecture-pages/lecture-06/page-019.jpg)

</details>

```text
빅데이터의 이해와 활용
06
데이터 시각화
3. 텍스트 시각화
워드 트리(Word Tree)
• 특정한 단어가 다른 단어들과 어떠한 구조로 연결되어 있는지를 시각화
• 한글 구조에 적용이 쉽지 않음
Visualizations : Word Tree President Obama's Address to Congress on Health
Care
Uploadod by: C-SPAN
Croated at: Jan 27 2010
Description:•
Tags: Obama Speoch President Health Insurance Address Politics Care Congress CSPAN
Search
O End
Occurence Ordor
Clicks Wit 2com
hits
not
will
• want to
. have
오바마 대통령의 2009년 연설문을
워드트리로 분석한 예
still believe
we can
```

### PDF 20쪽

[원본 PDF 20쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=20)

<details>
<summary>20쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 20쪽](materials/lecture-pages/lecture-06/page-020.jpg)

</details>

```text
빅데이터의
이해와 활용
4
소셜 네트워크 시각화
```

### PDF 21쪽

[원본 PDF 21쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=21)

<details>
<summary>21쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 21쪽](materials/lecture-pages/lecture-06/page-021.jpg)

</details>

```text
빅데이터의 이해와 활용
06
데이터 시각화
4. 소셜 네트워크 시각화
• 소셜 네트워크 분석
• 소셜 네트워크를 통한 정보 공유 활동이 활발해지면서
이 안에서 이루어지는 여러 사회현상을 탐색적으로 분석하고자
하는 노력이 시도됨
- 타인과 어떤 관계를 맺는가
- 정보는 어떻게 확산되는가
- 누가 네트워크의 중심인가
```

### PDF 22쪽

[원본 PDF 22쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=22)

<details>
<summary>22쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 22쪽](materials/lecture-pages/lecture-06/page-022.jpg)

</details>

```text
빅데이터의 이해와 활용
06
데이터 시각화
4.소셜 네트워크 시각화
• 소셜 네트워크 시각화
미국 정치 블로거의 소셜 네트워크
연결망 구조 시각화
하금방해해서
대학교
```

### PDF 23쪽

[원본 PDF 23쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=23)

<details>
<summary>23쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 23쪽](materials/lecture-pages/lecture-06/page-023.jpg)

</details>

```text
빅데이터의 이해와 활용
06
데이터 시각화
4. 소셜 네트워크 시각화
소셜 네트워크 시각화
야코프 모레노(Jacob Moreno)가 원형을 제시
초등학교 4학년 학생들의 친구관계 시각화
```

### PDF 24쪽

[원본 PDF 24쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=24)

<details>
<summary>24쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 24쪽](materials/lecture-pages/lecture-06/page-024.jpg)

</details>

```text
빅데이터의 이해와 활용06
) 데이터 시각화
4. 소셜 네트워크 시각화
• 그래프(Graph)
• 소셜네트워크 시각화에서 행위자들은 버티스(vertice) 혹은
노드(node)로 표현됨
• 두 노드를 연결하는 선을 엣지(edge) 혹은 링크(link)라고 부름
• 노드와 엣지의 관계를 그림으로 표현한 것을 그래프(graph)라고 부름
```

### PDF 25쪽

[원본 PDF 25쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=25)

<details>
<summary>25쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 25쪽](materials/lecture-pages/lecture-06/page-025.jpg)

</details>

```text
빅데이터의 이해와 활용
06
데이터 시각화
4. 소셜 네트워크 시각화
• 인접테이블을 이용한 소셜네트워크 그래프
A
B
C
A
0
1
1
B
1
0
0
C
1
0
0
인접테이블
A: B, C
B:A
C:A
인접 리스트
A
그래프 네트워크
나 할금방송동심대학교
```

### PDF 26쪽

[원본 PDF 26쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=26)

<details>
<summary>26쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 26쪽](materials/lecture-pages/lecture-06/page-026.jpg)

</details>

```text
빅데이터의 이해와 활용 06
데이터 시각화
4. 소셜 네트워크 시각화
• 디렉티드와 언디렉티드 그래프
B
B
디렉티드(directed)
언디렉티드(undirected)
```

### PDF 27쪽

[원본 PDF 27쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=27)

<details>
<summary>27쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 27쪽](materials/lecture-pages/lecture-06/page-027.jpg)

</details>

```text
빅데이터의 이해와 활용 06
데이터 시각화
4. 소셜 네트워크 시각화
• 엣지의 디그리(Degree of Edge)
E
A
F
B
c
• 노드 D는 5개의 디그리를 가짐 (네트워크의 중심으로 해석)
• 디렉티드 그래프:
인디그리(in-degree)와 아웃디그리(out-degree)로 구분
```

### PDF 28쪽

[원본 PDF 28쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=28)

<details>
<summary>28쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 28쪽](materials/lecture-pages/lecture-06/page-028.jpg)

</details>

```text
빅데이터의 이해와 활용 06
데이터 시각화
4.소셜 네트워크 시각화
• 가중 그래프(Weighted Graph)
E
15
25
25
F
10
A
5
E
F
5
B
20
5
B
10
엣지에 값을 표현
엣지 굵기나 색으로 값을 표현
```

### PDF 29쪽

[원본 PDF 29쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=29)

<details>
<summary>29쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 29쪽](materials/lecture-pages/lecture-06/page-029.jpg)

</details>

```text
빅데이터의 이해와 활용 06데이터 시각화
4. 소셜 네트워크 시각화
• 소셜 네트워크 시각화의 활용: 정치인의 메시지
• 주요 메시지 파악
• 주요 메시지와 연결된 핵심 개념 파악
-> 단어의 공출현(co-occurrence) 네트워크 시각화
산 한국방송동산대
```

### PDF 30쪽

[원본 PDF 30쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=30)

<details>
<summary>30쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 30쪽](materials/lecture-pages/lecture-06/page-030.jpg)

</details>

```text
빅데이터의 이해와 활용 06
데이터 시각화
4. 소셜 네트워크 시각화
• 소셜 네트워크 시각화의 활용: 정치인의 메시지
1긴급
(a) 연설문의 네트워트 시각화
집회
.) 논의
광화문
.) 지적
5 지역 교통
사랑 0사와르신
• 광장
• 이상]
문제 해결
• 조성
포함
• 대처
지혜
2생화시일 사용
) 입장
생각) 대한민국
) 정부
문화✓ 공간
) 소속
에 필요
•코로나 경제
) 세계
§ 국민
여성
•지구
• 청년
1송현동
• 산업
) 기지
세계
1 국민
•C전동
(b) 특정 단어 중심 연결 단어 하이라이트
주빈) 집회
X) 광화문]
2 교통
지적 4 지역
! 지혜
1한국 정각 대한민국
• 후보
a) 승현동
5) 산업
4명 기지
• 성공 출산
《종 안정
저술균박
3 성공) 출산
3) 세명 안정
. 추경
지원
정치인의 발언을 중심으로 본 소셜 네트워크 시각화 예제
```

### PDF 31쪽

[원본 PDF 31쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=31)

<details>
<summary>31쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 31쪽](materials/lecture-pages/lecture-06/page-031.jpg)

</details>

```text
빅데이터의
이해와 활용
5
데이터 시각화의 도구
```

### PDF 32쪽

[원본 PDF 32쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=32)

<details>
<summary>32쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 32쪽](materials/lecture-pages/lecture-06/page-032.jpg)

</details>

```text
빅데이터의 이해와 활용
06
데이터 시각화
5. 데이터 시각화의 도구
R과 Python
• 통계처리와 빅데이터 분석에 주로 쓰이는 R과 Python은 강력한
시각화 도구를 제공
- R은 9gplot2라는 라이브러리를 통해 다양한 시각화 가능
- Python의 경우 Pandas, Matplotlib, Seaborn, Plotly 등의
시각화 라이브러리를 제공
- R과 Python이 제공하는 시각화도구로는 인터랙티브한
시각화 결과물을 만들 수 없다는 한계가 있음
• 인터랙티브 시각화를 위해서는 JavaScript기반의
시각화 도구를 주로 사용
학교
```

### PDF 33쪽

[원본 PDF 33쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=33)

<details>
<summary>33쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 33쪽](materials/lecture-pages/lecture-06/page-033.jpg)

</details>

```text
빅데이터의 이해와 활용
06
데이터 시각화
5. 데이터 시각화의 도구
R과 Python
(a) R ggplot2를 이용한 버블 차트
(b) matplotlib를 이용한 선그래프
efoluton Ofue value or Stult in no Coundries
Lite Expectancy
80
70
NIMM
60
10000
20000
30000
40000
50000
Gdp per Capital
2000 2002
006 2003
```

### PDF 34쪽

[원본 PDF 34쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=34)

<details>
<summary>34쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 34쪽](materials/lecture-pages/lecture-06/page-034.jpg)

</details>

```text
빅데이터의 이해와 활용
06
데이터 시각화
5. 데이터 시각화의 도구
•프로세싱과 자바스크립트
• 인터랙티브한 시각화 결과물을 만들기 위해 주로 사용
• 프로세싱은 자바 기반 언어로 미디어아트를 위한 언어로 개발
• 자바스크립트는 뛰어난 그래픽 기능과 웹페이지에 끼워 넣을
(embed) 수 있다는 장점 때문에 최근에 많이 사용
• 뉴욕타임즈에서는 자바스크립트를 사용한 대화형 인포그래픽을
뉴스와 함께 웹페이지에서 제공
```

### PDF 35쪽

[원본 PDF 35쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=35)

<details>
<summary>35쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 35쪽](materials/lecture-pages/lecture-06/page-035.jpg)

</details>

```text
빅데이터의 이해와 활용
06
데이터 시각화
5. 데이터 시각화의 도구
프로세싱과 자바스크립트
Temporal force-directed graph
Connected scatterplot
Stacked-to-grouped bars
Streamgraph transitions
Smooth zooming
Walmarts growth
Hierarchical bar chart
Zoomable treemap
Zoomable sunburst
Sortable bar chart
Icelandic population by age, ...
D3.js로 만든 다양한 시각화
The wealth & health of nations
Zoom to bounding box
Zoomable circle packing
2000
Scatterplot tour
Bar chart race
Orthographic to equirectangular
World tour
Collapsible tree
Zoomable icicle
한국방송통신대
corea'
```

### PDF 36쪽

[원본 PDF 36쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=36)

<details>
<summary>36쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 36쪽](materials/lecture-pages/lecture-06/page-036.jpg)

</details>

```text
빅데이터의 이해와 활용06
데이터 시각화
5. 데이터 시각화의 도구
• 태블로(Tableau)
• 스탠포드 대학의 정보시각화그룹(Information Visualization
Group)에서 개발
• 쿼리, 분석 툴을 가지고 있으며 손쉽게 다양한 시각화구현 가능
- 사용자가 프로그래밍 없이 데이터를 손쉽게 조작하여 분석할 수
있는 인터페이스를 가지고 있는 인터렉티브 시각화 도구
• 최근 빅데이터 분석 시각화 도구로 많이 사용되고 있음
```

### PDF 37쪽

[원본 PDF 37쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=37)

<details>
<summary>37쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 37쪽](materials/lecture-pages/lecture-06/page-037.jpg)

</details>

```text
빅데이터의 이해와 활용
06
데이터 시각화
5. 데이터 시각화의 도구
Power B
• 마이크로소프트(Microsoft)가 개발한 대화형 데이터 시각화 소프트웨어
• 마이크로소프트가 제공하는 빅데이터 솔류션인 Azure와 연결하여
빅데이터 시각화에 활용되고 있음
OVERVIEW
KEY FIGURES
MORTAUTY WS RECOVERY COUNTRY DELAY
DECOMPOSITION
LEGAL NOTICE PRIMACY POUCE ABOUTL SEE MOBILE VERSION]
FILTER SELECTION
GROWTH
CONFIRMED
128,285
+511
(+0.4%)
DEAD
1,879
44
(+0.2%)
MORTALITLY"
1.6%
RECOVERED
118,717
+873 (+0.7%)
RECOVERY
98.4%
*300
ACTE
7,689
(45%)
7
202001-22 2021-06-30 COUNTRY
South Korea
SToPCOUNTRIES
✓ CONFIRMED
South Korea
TRINOBTCATGORTTE
GROWTN MATRIX
OTO TREND BY RIGION
Recovered t Dead h Active e Total
•China ® Europe Other United States
+2천
+0천
-+2천
0백만
유럽
아프리카
50백만
50천
0천
0백만
2020년 7월
2020년 7월
2021년 1월
Power BI를 이용한
데이터 시각화
Korea
```

### PDF 38쪽

[원본 PDF 38쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=38)

<details>
<summary>38쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 38쪽](materials/lecture-pages/lecture-06/page-038.jpg)

</details>

```text
빅데이터의 이해와 활용 06데이터 시각화
• 정리하기
• 데이터 시각화는 컴퓨터를 사용하여 인지를 넓힐 수 있도록
데이터를 상호작용이 가능한 시각적 형태로 만드는 것을 의미한다.
• 시각화의 목적은 데이터의 숨은 의미를 발견하고, 설명하고
그걸 통해 의사결정을 내리는 통찰력을 보조하는데 있다.
• 시간 시각화는 시계열 데이터의 시각화를 의미하며 이를 통해 경향성을
파악할 수 있다.
• 소셜 네트워크 시각화는 네트워크 상에서 사람들의 연결관계,
정보의 흐름 등을 탐색적으로 파악하는데 유용하다.
```

### PDF 39쪽

[원본 PDF 39쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_06%EA%B0%95_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%8B%9C%EA%B0%81%ED%99%94.pdf#page=39)

<details>
<summary>39쪽 원본 이미지</summary>

![빅데이터의이해와활용 6강 PDF 39쪽](materials/lecture-pages/lecture-06/page-039.jpg)

</details>

```text
강
07
추천시스템
다음시간 안내
수고하셨습니다!
versity)
```
