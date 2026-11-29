# 5강. 텍스트 빅데이터

- 과목: 빅데이터의이해와활용
- 원본: [강의 PDF](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf) · 40쪽
- 작성 방식: PDF 기반 핵심 정리 + 전체 페이지 변환

## 핵심 정리

TF는 문서 안 빈도, IDF는 전체 자료에서 단어가 얼마나 흔한지와 관련된다. 여러 문서에 흔하면 구분 능력이 낮아질 수 있다.

df=N이면 log(1)=0이다. 문항의 정의 아래에서 계산한 결과이며 TF와 별개의 요소다.

## 복습 질문

1. 특정 단어가 한 문서에 자주 나오지만 모든 문서에도 흔하게 등장한다. TF-IDF의 관점에서 적절한 것은?
2. 다음 설명은 옳은가? IDF를 log(N/df)로 정의할 때 전체 N개 문서 모두에 등장하는 단어의 IDF는 0이다.

<details>
<summary>정답과 해설</summary>

1. **높은 TF만으로 대표성을 확정하지 않고 IDF도 고려한다.** TF는 문서 안 빈도, IDF는 전체 자료에서 단어가 얼마나 흔한지와 관련된다. 여러 문서에 흔하면 구분 능력이 낮아질 수 있다.
2. **O** df=N이면 log(1)=0이다. 문항의 정의 아래에서 계산한 결과이며 TF와 별개의 요소다.

</details>

## PDF 전체 강의 내용

아래는 원본의 모든 페이지를 순서대로 옮긴 자료입니다. 페이지별 이미지는 수식·도표·코드의 배치를 보존합니다. 변환 텍스트는 OCR 인식 결과로 오탈자, 수식·표의 순서 오류가 있을 수 있습니다. 정확한 표기와 시각 정보는 각 페이지 이미지 또는 PDF를 확인하세요.

원본 PDF와 페이지 이미지는 `materials/` 아래에 있어 Git 추적에서 제외됩니다.

### PDF 1쪽

[원본 PDF 1쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=1)

<details>
<summary>1쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 1쪽](materials/lecture-pages/lecture-05/page-001.jpg)

</details>

```text
이준환 교수(서울대학교 언론정보학과)
• 관심분야 : Human-Computer Interaction,
데이터 시각화, 소셜컴퓨팅, 로봇저널리즘
• 사람과 대화하는 AI의 개발과 AI를 활용한 다양한
저널리즘 서비스 구축에 관심
- 로봇저널리즘 개발 (2015~)
- AI를 활용한 팩트체킹 시스템 개발 (2021~)
- 대화형 에이전트 연구 (2018~)
```

### PDF 2쪽

[원본 PDF 2쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=2)

<details>
<summary>2쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 2쪽](materials/lecture-pages/lecture-05/page-002.jpg)

</details>

```text
어떤 일을 해왔는가..
• 소셜 컴퓨팅 (Social Computing)
• 데이터를 통해 사용자를 관찰하는 방법
• 데이터를 기반해 사용자의 행동을 예측하는 방법
```

### PDF 3쪽

[원본 PDF 3쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=3)

<details>
<summary>3쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 3쪽](materials/lecture-pages/lecture-05/page-003.jpg)

</details>

```text
강
05빅데이터의 이해와 활용
텍스트 빅데이터
4 힐크방형동심대회교
```

### PDF 4쪽

[원본 PDF 4쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=4)

<details>
<summary>4쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 4쪽](materials/lecture-pages/lecture-05/page-004.jpg)

</details>

```text
빅데이터의 이해와 활용 05
텍스트 빅데이터
학습목차
1
텍스트 처리와 자연어 처리
2) 자연어처리 기술의 활용
3 텍스트 전처리
4) 단어의 표현 방법
5
언어모형
```

### PDF 5쪽

[원본 PDF 5쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=5)

<details>
<summary>5쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 5쪽](materials/lecture-pages/lecture-05/page-005.jpg)

</details>

```text
빅데이터의
이해와 활용
1
텍스트 처리와 자연어 처리
```

### PDF 6쪽

[원본 PDF 6쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=6)

<details>
<summary>6쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 6쪽](materials/lecture-pages/lecture-05/page-006.jpg)

</details>

```text
빅데이터의 이해와 활용05
텍스트 빅데이터
1텍스트 처리와 자연어 처리
• 텍스트(Text)
• 숫자와 더불어 가장 대표적인 정보의 저장 단위
• 소셜네트워크 서비스의 성장 -> 중요성이 점차 커짐
• 기본적으로는 명목 데이터(nominal data)
• 비명목 데이터로 활용하기 위해서는 텍스트 프로세싱
(text processing)과 같은 작업이 선행되어야 함
4 함크방송동산에
```

### PDF 7쪽

[원본 PDF 7쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=7)

<details>
<summary>7쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 7쪽](materials/lecture-pages/lecture-05/page-007.jpg)

</details>

```text
빅데이터의 이해와 활용 05
텍스트 빅데이터
1텍스트 처리와 자연어 처리
• 텍스트 프로세싱(Text Processing)
• 텍스트에서 의미 있는 정보를 찾아내는 과정
- 자연어처리(Natural Language Processing)와는 차이가 있음
• 자연어처리는 텍스트는 물론, 음성기반의 대화(speech),
이미지(image), 사인(sign) 등 많은 것들을 대상으로 함
• 빅데이터 분석에서 텍스트 처리는 대부분 자연어처리에
초점을 맞추고 진행 -> 자연어처리와 텍스트 분석을 나누는 것이
의미가 없어짐
[학교
```

### PDF 8쪽

[원본 PDF 8쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=8)

<details>
<summary>8쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 8쪽](materials/lecture-pages/lecture-05/page-008.jpg)

</details>

```text
빅데이터의
이해와 활용
2
자연어처리 기술의 활용
```

### PDF 9쪽

[원본 PDF 9쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=9)

<details>
<summary>9쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 9쪽](materials/lecture-pages/lecture-05/page-009.jpg)

</details>

```text
빅데이터의 이해와 활용 05
텍스트 빅데이터
2.자연어처리 기술의 활용
자연어(Natural Language)
우리가 일상적으로 쓰는 언어
• 소셜데이터를 활용한 빅데이터 분석의 대상은
자연어인 경우가 대부분
- 텍스트 요약과 분류
- 감성 분석
- 의미연결망 분석
- 기계번역
- 질의응답과 챗봇
- 음성 인식
```

### PDF 10쪽

[원본 PDF 10쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=10)

<details>
<summary>10쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 10쪽](materials/lecture-pages/lecture-05/page-010.jpg)

</details>

```text
빅데이터의 이해와 활용 05
텍스트 빅데이터
2. 자연어처리 기술의 활용
• 텍스트 분류(Text Classification)
• 텍스트가 어떤 범주에 속하는지 판단하는 작업
• 일반적으로 텍스트로부터 특징(feature)을 추출하고
이를 바탕으로 학습된 모형을 구축
- 이메일의 스팸 분류
- 텍스트의 감정 분석
```

### PDF 11쪽

[원본 PDF 11쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=11)

<details>
<summary>11쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 11쪽](materials/lecture-pages/lecture-05/page-011.jpg)

</details>

```text
빅데이터의 이해와 활용 05
텍스트 빅데이터
2. 자연어처리 기술의 활용
• 감성 분석(Sentiment Analysis)
• 텍스트에 포함된 의견이나 감정 등을 분석
• 영화평 분석, 고객의 의견 분석, 유권자 메시지 분석 등
영화 평
올해 영화관에서 본 영화중 최고였다매혹적이고 아름답고 슬프기도하다
진지하고 여운이 남는 영화에요 추천합니다
재미 드럽게 없음..포와로역 외모도 안어울리고, 지루하고, 긴장감도 없고...
실망입니다. 졸려요..
평소에 잠을 푹 못잤는데 심야로 보다가 아주 잘 자고갑니다 너무너무고마
운영화 불면증치료에 좋은 힐링
네이버 영화평의 감성 분석 사례
분류결과
Positive
Positive
Negative
Negative
하금방해해상대학교
```

### PDF 12쪽

[원본 PDF 12쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=12)

<details>
<summary>12쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 12쪽](materials/lecture-pages/lecture-05/page-012.jpg)

</details>

```text
빅데이터의 이해와 활용 05
텍스트 빅데이터
2. 자연어처리 기술의 활용
• 의미연결망 분석(Sentiment Network Analysis)
• 단어의 네트워크를 구성하여 단어 간의 관계성을 파악
• 특정 키워드가 내포하는 의미를 확장하여 살펴보는데 유용
독재
후십실 한국
^ 지혜() 지적) 정당
일자리
) 문제
해결
D 생활시면, 수용
) 현실입장
• 생각
대한민국
제안
정책
공간
단어의 의미연결망 분석 사례
문화
모델
지구
극복
저출산
필요
이상
어르신
여성
청년
출산
• 성공
안정
• 세종
```

### PDF 13쪽

[원본 PDF 13쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=13)

<details>
<summary>13쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 13쪽](materials/lecture-pages/lecture-05/page-013.jpg)

</details>

```text
빅데이터의 이해와 활용
05
텍스트 빅데이터
2.자연어처리 기술의 활용
• 질의응답(Question Answering)
• 주어진 질의에 대한 답을 찾아 제시하는 연구
• 기계독해 이해력 테스트를 위한 데이터셋 SQuAD(Stanford Questi
on Answering Dataset)가 공개되며 관련 연구 활발히 진행
The first recorded travels by Europeans to China and back date from this time.
The most famous traveler of the period was the Venetian Marco Polo, whose
account of his trip to "Cambaluc" the capital of the Great Khan, and of life there
astounded the people of Europe. The account of his travels, II milione (or, The
Million, known in English as the Travels of Marco Polo), appeared about the year
1299. Some argue over the accuracy of Marco Polo's accounts due to the lack of
mentioning the Great Wall of China, tea houses, which would have been a
prominent sight since Europeans had yet to adopt a tea culture, as well the
practice of foot binding by the women in capital of the Great Khan. Some
suggest that Marco Polo acquired much of his knowledge through contact with
Persian traders since many of the places he named were in Persian.
SQuAD 사례
How did some suspect that Polo learned about
China instead of by actually visiting it?
Answer: through contact with Persian traders
{학교
```

### PDF 14쪽

[원본 PDF 14쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=14)

<details>
<summary>14쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 14쪽](materials/lecture-pages/lecture-05/page-014.jpg)

</details>

```text
빅데이터의 이해와 활용
05
텍스트 빅데이터
2. 자연어처리 기술의 활용
챗봇(Chatbot)
• 사용자의 발화에서 숨은
의도(intent)를 찾아내고
자연스러운 인간의 언어로
답변을 해주는 서비스 ->
대화형 에이전트
(Conversational Agent)
• 챗봇의 주요 기술은 텍스트
분류, 질의응답 등 앞서
소개한 기술들이 활용 됨
21대 국회의원 선거에 사용된 나리봇
9:14 7
〈 301
나리봇
미래통합당 나경원 후보 상황을 알려드릴게요.
서울 동작 을에서 40.8% 득표율로 현재 2위를 달
리고 있네요.
20시 55분 현재 제가 예측한 나경원 후보의 최종
당선 확률은 37.4%입니다.
나리봇
좋아요. 서울 서초 을의 상황을 요약해 말씀드릴게
21시 11분 현재 서울 서초 을의 개표가 26.4% 진
행됐어요.
미래통합당 박성중 후보가 득표율 55.3%로 1위를
지키고 있고, 이어서 더불어민주당 박경미 후보가
43.1%로 2위, 그리고 민생당 이정호 후보가 0.9
%를 득표하며 3위로 따라가고 있어요.
나리붓|
더불어민주당 이낙연 후보 상황을 알려드릴게요.
서울 종로에서 68.1% 득표율로 현재 1위를 달리
21시 10분 현재 제가 예측한 이낙연 후보의 최종
당선 확률은 81.4%입니다.
1. 처음으로
? 주욱말
Send a Message to Chatbot
Q
나경원 당선의
서초을 현황
이낙연 당선화률
9:14 pM
7:481
〈292
나리봇
4월 10일과 11일동안 진행된 사전 투표는
26.69%로 역대 최고 사전투표율을 기록했어
요. 2017년 대선 때의 26.06%의 사전 투표율
이후로 가장 높은 사전투표율을 보였다고 하네
요. 이틀간 총 1,174만 2,677분의 유권자들이
투표권을 행사했네요!
궁금하실까봐 지역별 사전 투표율도 알려드릴
게요.
사전 투표율이 가장 높은 지역은 전남
(35.77%), 전북(34.75%), 세종(32.37%)입
니다. 그리고 나머지 지역의 사전 투표율은 광
주(32.18%), 강원(28.75%), 경북(28.70%),
경남(27.59%), 서울(27.29%), 대전
(26.93%), 충북(26.71%), 울산(25.97%),
부산(25.52%), 충남(25.31%), 인천
(24.73%), 제주(24.65%), 경기(23.88%),
대구(23.56%) 순으로 집계됐어요!
전국 투표율 알려줘
나리봇
7시 47분 현재 전국의 투표율은 3.2%를 기록하
고 있어요.
서초을 투표율은?
나디꽃
7시 47분시 현재 서초 을의 투표율은 2.1%에요.
7:47 AM
. 처음으로
? 주욱말
Send a Message to Chatbot
〈orea
```

### PDF 15쪽

[원본 PDF 15쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=15)

<details>
<summary>15쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 15쪽](materials/lecture-pages/lecture-05/page-015.jpg)

</details>

```text
빅데이터의
이해와 활용
1111------------------
3
) 텍스트 전처리
```

### PDF 16쪽

[원본 PDF 16쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=16)

<details>
<summary>16쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 16쪽](materials/lecture-pages/lecture-05/page-016.jpg)

</details>

```text
빅데이터의 이해와 활용 05
텍스트 빅데이터
3. 텍스트 전처리
• 텍스트 전처리(Text Preprocessing)
• 텍스트 분석의 궁극적 목표는 텍스트가 가진 함의의 이해
• 그러나 컴퓨터는 텍스트를 바로 연산하여 분석할 수 없음
- 따라서 분석 전에 토큰화 혹은 정규화 등의 텍스트 전처리
작업이 필요
- 예) helped, helps -> help
4함크방송동산대
```

### PDF 17쪽

[원본 PDF 17쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=17)

<details>
<summary>17쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 17쪽](materials/lecture-pages/lecture-05/page-017.jpg)

</details>

```text
빅데이터의 이해와 활용
05
텍스트 빅데이터
3. 텍스트 전처리
• 토큰화(Tokenization)
• 문장을 가장 작은 단위로 나누는 작업
• 전통적으로는 토큰으로 단어를 사용
• 단어 토큰화를 하는 가장 쉬운 방법은 띄어쓰기(Whitespace)를
중심으로 토큰을 만드는 것
예 띄어쓰기 기준으로 한 단어 토큰화
문장: 꿈을 이루고자 하는 용기만 있다면 모든 꿈을 이룰 수 있다
토큰화: 꿈을 , 이루고자', '하는', '용기만', '있다면', 모든', '꿈을', '이룰',
'수, '있다]
4치금방해에스대학교
```

### PDF 18쪽

[원본 PDF 18쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=18)

<details>
<summary>18쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 18쪽](materials/lecture-pages/lecture-05/page-018.jpg)

</details>

```text
빅데이터의 이해와 활용 05
) 텍스트 빅데이터
3. 텍스트 전처리
• 정규화(Normalization)
• 같은 의미지만 표기가 다른 단어들을 통합하는 방법
- United States, US, USA. -> 같은 단어이지만 자연어처리
과정에서는 서로 다른 단어로 인식
- text, Text, TEXT 는 서로 다른 단어로 인식
• 그러나 '우리'를 뜻하는 'us'와 미국을 뜻하는 'US'는 구분해야
하기 때문에 정규화 과정에서 주의를 기울여야 함
- 영어의 관사, 전치사, 우리말의 조사 등은 분석에 필요하지
않은 단어 (stopwords)라 삭제하여야 함
```

### PDF 19쪽

[원본 PDF 19쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=19)

<details>
<summary>19쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 19쪽](materials/lecture-pages/lecture-05/page-019.jpg)

</details>

```text
빅데이터의 이해와 활용
05
텍스트 빅데이터
3. 텍스트 전처리
• 어간 추출과 형태소 분석
• 같은 의미의 단어를 통합하는 과정에서 주로 많이 사용하는 방법은
단어의 원형을 추출하는 것
- 영어의 경우 어간 추출(stemming) 혹은 표제어 추출 (emmatization)을
통해 원형 추출
- helps, helped, helping -> help
산후금방송동수대학교
```

### PDF 20쪽

[원본 PDF 20쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=20)

<details>
<summary>20쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 20쪽](materials/lecture-pages/lecture-05/page-020.jpg)

</details>

```text
빅데이터의 이해와 활용 05
텍스트 빅데이터
3. 텍스트 전처리
•어간 추출과 형태소 분석
• 한글의 경우 형태소 분석기를 이용하여 단어의 기본형 추출
예 형태소 분석기를 이용한 품사태깅
문장: 꿈을 이루고자 하는 용기만 있다면 모든 꿈을 이룰 수 있다
형태소 분석 결과: (꿈', 'NNG), ('을), JKO), ('이루', VV), (고자', 'EC), (하',
'V), ('는, 'ETM), (용기', 'NNG), ('만, IX), ('있, VV), (다
면', BC), ('모든', 'MM), (꿈', 'NNG), (을), JKO), (이루',
W), (2, ETM), (수, NNB), (있, VV), (다', 'EC)]
형태소 분석기는 단어의 기본형을 추출하고 품사를 태깅
+ 한큐방송동심
대학교
```

### PDF 21쪽

[원본 PDF 21쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=21)

<details>
<summary>21쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 21쪽](materials/lecture-pages/lecture-05/page-021.jpg)

</details>

```text
빅데이터의 이해와활용 05
텍스트 빅데이터
3. 텍스트 전처리
• 원-핫 인코딩(One-Hot Encoding)
• 컴퓨터는 연산과정에서 숫자를 사용하기 때문에 자연어 처리
과정에서 문자를 숫자로 변환하여 연산을 함
• 원-핫 인코딩은 출현한 모든 단어 사전 크기의 벡터를 만들고
특정 단어의 위치를 숫자로 표시한 것
1학교
```

### PDF 22쪽

[원본 PDF 22쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=22)

<details>
<summary>22쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 22쪽](materials/lecture-pages/lecture-05/page-022.jpg)

</details>

```text
빅데이터의 이해와 활용05텍스트 빅데이터
3. 텍스트 전처리
원-핫 인코딩(One-Hot Encoding)
예 단어 사전 만들기 예시
문장 1: 원 핫 인코딩으로 단어에 인덱스 부여하기
단어사전: [원: 0, 핫: 1, 인코딩: 2, 으로: 3, '단어: 4, 에: 5, 인덱스: 6,
'부여': 7, 하 : 8, 기 : 91
예 단어사전의 활용한 원-핫 인코딩
문장 2: 단어 인코딩
원-핫 인코딩 행렬: { 0, 0, 0, 0, 1, 0, 0, 0, 0, 0,
10, 0, 1, 0, 0, 0, 0, 0, 0, 0l
예 단어사전의 활용한 정수인코딩
문장 2: 단어 인코딩
정수인코딩 행렬: [4, 2]
+ 한국방송동산대
학교
```

### PDF 23쪽

[원본 PDF 23쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=23)

<details>
<summary>23쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 23쪽](materials/lecture-pages/lecture-05/page-023.jpg)

</details>

```text
빅데이터의
이해와 활용
4
11111111111-----------
단어의 표현방법
```

### PDF 24쪽

[원본 PDF 24쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=24)

<details>
<summary>24쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 24쪽](materials/lecture-pages/lecture-05/page-024.jpg)

</details>

```text
빅데이터의 이해와 활용
05
텍스트 빅데이터
4. 단어의 표현방법
• 단어의 표현방법
• 컴퓨터는 사람과 같이 문장과 단어를 이해할 수 없기 때문에
앞서 살펴본 원-핫 인코딩 방법처럼 단어를 숫자로 치환해서
표현하는 방법이 사용됨
• 단어를 숫자로 바꾸어 주면 텍스트를 통계적으로 처리할 수
있어 단어의 빈도수 등을 계산하거나 특정 단어의 중요도를
파악할 수 있음
약교
```

### PDF 25쪽

[원본 PDF 25쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=25)

<details>
<summary>25쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 25쪽](materials/lecture-pages/lecture-05/page-025.jpg)

</details>

```text
빅데이터의 이해와 활용
05
텍스트 빅데이터
4. 단어의 표현방법
• 단어가방모형(Bag of Words, BOW)
• 단어가방모형은 매우 오래된 텍스트 모형으로 단순한
통계적 언어모형(Statistical Language Model)의 하나임
- 이 모형은 단어의 순서는 고려하지 않고,
각 단어의 출현 빈도만을 계산함
• 단어가방모형을 만드는 방법은 문서 전체에 출현한 단어의
리스트를 만들고 개별단어가 문서에 몇 번 등장하는지를 세는 것
4함금방송동시대
1학교
```

### PDF 26쪽

[원본 PDF 26쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=26)

<details>
<summary>26쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 26쪽](materials/lecture-pages/lecture-05/page-026.jpg)

</details>

```text
빅데이터의 이해와 활용 05
텍스트 빅데이터
4. 단어의 표현방법
단어가방모형(Bag of Words, BoW)
스티브 잡스의 스탠포드 대학교 졸업 축사의 일부 문장에
단어가방모형을 적용한 사례
Stay Hungry. Stay
Foolish. And I have
always wished that
for myselt, And now.
as you graduate to
begin anew, I wish
that for you.
always and
anew as
begin foolish
for graduate
have hungry
myself now
Stay that
to WISh
wished you
always
and
anew
as
begin
toolIsn
for
graduate
have
hungry
myself
nOw
Stay
that
wish
wished
yOu
1
1
1
1
2
1
1
1
```

### PDF 27쪽

[원본 PDF 27쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=27)

<details>
<summary>27쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 27쪽](materials/lecture-pages/lecture-05/page-027.jpg)

</details>

```text
빅데이터의 이해와 활용 05
텍스트 빅데이터
4. 단어의 표현방법
문서-단어 행렬(Document-Term Matrix)
• 문서-단어 행렬(Document-Term Matrix)은 단어가방모형을
이용하여 문서에 출현하는 단어들의 빈도를 행렬로 표현한 것
문서 1: tom plays soccer
문서 2: tom loves soccer and baseball
문서 3: baseball is his hobby and his job
• 위의 세 문서로부터 추출할 수 있는 단어의 목록(BoW)은
다음과 같다
Bow: Itom, 'plays', 'soccer, 'loves', and, 'baseball, 'is, 'his, hobby',
job]
```

### PDF 28쪽

[원본 PDF 28쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=28)

<details>
<summary>28쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 28쪽](materials/lecture-pages/lecture-05/page-028.jpg)

</details>

```text
빅데이터의 이해와 활용
05
텍스트 빅데이터
4. 단어의 표현방법
문서-단어 행렬(Document-Term Matrik)
이를 바탕으로 각 문서에 출현한 각 단어의 빈도수를 계산한 표
문서 1: tom plays soccer
문서 2: tom loves soccer and baseball
문서 3: baseball is his hobby and his job
문서 1
문서 2
문서 3
tom
1
1
0
plays
1
0
0
soccer
1
1
0
loves
0
1
0
and
0
1
1
baseball
0
1
1
is
0
0
1
his
0
0
2
hobby
0
0
1
job
0
0
1
```

### PDF 29쪽

[원본 PDF 29쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=29)

<details>
<summary>29쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 29쪽](materials/lecture-pages/lecture-05/page-029.jpg)

</details>

```text
빅데이터의 이해와 활용
05
텍스트 빅데이터
4. 단어의 표현방법
• 문서-단어 행렬(Document-Term Matrix)
• 각 문서의 행렬은 다음과 같이 표현할 수 있음
문서 1: tom plays soccer
문서 2: tom loves soccer and baseball
문서 1
문서 2
문서 3
tom
1
1
0
문서 3: baseball is his hobby and his job
plays
1
0
0
문서1= [1, 1, 1, 0, 0, 0, 0, 0, 0, 이
문서2= [1, 0, 1, 1, 1, 1, 0, 0, 0, 이
문서3= 10, 0, 0, 0, 1, 1, 1, 2, 1, 1]
soccer
1
1
0
loves
0
1
0
and
0
1
baseball
0
1
1
is
1
his
hobby
0
0
job
0
1
```

### PDF 30쪽

[원본 PDF 30쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=30)

<details>
<summary>30쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 30쪽](materials/lecture-pages/lecture-05/page-030.jpg)

</details>

```text
빅데이터의 이해와 활용05
텍스트 빅데이터
4. 단어의 표현방법
• 문서-단어 행렬(Document-Term Matrix)
• 문서-단어 행렬의 장점은 특정 단어가 포함된 문서를 찾거나
특정 단어가 어떤 문서에서 얼마나 중요도를 가지는지 파악하는데
도움이 됨
• 모든 단어가 숫자로 표현되기 때문에 행렬을 이용한 다양한
연산이 가능
그러나 실제로는 위의 예와는 달리 문서에 출현한 단어가 방대하여
행렬의 차원이 수천에서 수만 이상이 될 가능성이 있어 방대한
메모리 공간과 컴퓨팅 자원을 요구하게 됨
```

### PDF 31쪽

[원본 PDF 31쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=31)

<details>
<summary>31쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 31쪽](materials/lecture-pages/lecture-05/page-031.jpg)

</details>

```text
빅데이터의 이해와 활용
05
텍스트 빅데이터
4. 단어의 표현방법
• TF-IDF(Term Frequency Inverse Document Frequency)
• 단어 빈도를 뜻하는 TF(Term Frequency)는 특정한 단어가
문서 (혹은 문장) 내에서 얼마나 자주 등장하는지를 나타냄
• 일반적으로 특정 단어의 TF값이 높으면 문서에서
중요한 단어라고 판단
그러나 어떤 단어가 하나의 문서에서만 자주 등장하는 것이
아니라 여러 문서에서 공통적으로 자주 등장한다면 그 단어는
문서를 대표하는 단어로서의 중요도는 상대적으로 낮아짐
-> 예) a, the, of, is 등
```

### PDF 32쪽

[원본 PDF 32쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=32)

<details>
<summary>32쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 32쪽](materials/lecture-pages/lecture-05/page-032.jpg)

</details>

```text
빅데이터의 이해와 활용
05
텍스트 빅데이터
4. 단어의 표현방법
• TF-IDF(Term Frequency Inverse Document Frequency)
• 따라서 각 문서를 대표하는 중요한 단어를 찾아야 하는데, 이때
TF-IDF(Term Frequency Inverse Document Frequency)를 사용
• DF(Document Frequency)는 전체 문서들 중 몇 개의 문서에
해당 단어가 출현했는지를 표현한 값
DF = 해당 단어가 나타난 문서 수 / 전체 문서 수
- IDF(Inverse Document Frequency)는 DF의 역수로
가장 DF가 큰 값을 1로 만들기 위해 사용
IDF = log(전체 문서 수 / 해당 단어가 나타난 문서 수)
1학교
```

### PDF 33쪽

[원본 PDF 33쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=33)

<details>
<summary>33쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 33쪽](materials/lecture-pages/lecture-05/page-033.jpg)

</details>

```text
빅데이터의 이해와 활용05
텍스트 빅데이터
4. 단어의 표현방법
• TF-IDF(Term Frequency Inverse Document Frequency)
• 표를 살펴보면 문서 1에서는 'plays', 문서 2에서는 'loves',
문서 3에서는 'his'가 가장 중요한 단어로 계산됨
- TF-IDF는 문서의 검색 등에 주로 활용됨
. 예를 들어 'loves'가 포함된 문서를 검색하면 문서 2가 검색됨
- TF-IDF는 오래된 문서의 단어 표현 모형이지만 현재도 종종 사용하는 기법
문서 1
문서 2
문서 3
tom
0.18
0.18
0
plays
0.48
0
0
soccer
0.18
0.18
0
loves
0
0.48
0
and baseball
0
0.18
0.18
0
0.18
0.18
is
his
0
0
hobby
0
job
0
0
0.48
0
0.96
0.48
0
0.48
하금방해해상대학교
```

### PDF 34쪽

[원본 PDF 34쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=34)

<details>
<summary>34쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 34쪽](materials/lecture-pages/lecture-05/page-034.jpg)

</details>

```text
빅데이터의
이해와 활용
5) 언어모형
-----
```

### PDF 35쪽

[원본 PDF 35쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=35)

<details>
<summary>35쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 35쪽](materials/lecture-pages/lecture-05/page-035.jpg)

</details>

```text
빅데이터의 이해와 활용
05
텍스트 빅데이터
5. 언어모형
• 언어모형(Language Model)
• 단어 시퀀스에 대한 확률 분포(probability distribution)를
구해 언어를 처리하는 모형
• 특정 단어나 문장이 있을 때 다음에 나타날 단어나 문장에 대한
확률적 분포를 구함
• 과거에는 통계적 모형이 주로 이용되었지만 최근에는
인공신경망을 이용한 모형이 주로 사용됨
오타의 수정, 다음 단어 예측을 통한 문장 생성 등 여러 분야에
언어모델이 활용됨
4함크방송동산대
```

### PDF 36쪽

[원본 PDF 36쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=36)

<details>
<summary>36쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 36쪽](materials/lecture-pages/lecture-05/page-036.jpg)

</details>

```text
빅데이터의 이해와 활용05
텍스트 빅데이터
5. 언어모형
• 언어모형을 이용한 오타의 수정
P(내일 아점에 연락 줘'< P(내일 아침에 연락 줘)
• 언어모형을 이용하여 위의 두 문장의 확률을 구해보면
'내일 아침에 연락 줘'라는 문장이 '내일 아점에 연락 줘'라는
문장보다 높게 나타남
일반적으로 '아점에 연락'이라는 단어의 시퀀스보다는
'아침에 연락'이라는 단어의 시퀀스의 확률이 더 높기 때문
```

### PDF 37쪽

[원본 PDF 37쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=37)

<details>
<summary>37쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 37쪽](materials/lecture-pages/lecture-05/page-037.jpg)

</details>

```text
빅데이터의 이해와 활용 05
텍스트 빅데이터
5. 언어모형
• 언어모형을 이용한 다음 단어 예측
'어제 밤에 라면을 먹고 잤더니 얼굴이
,
• 언어모형에서 얼굴이 다음에 올 확률이 가장 높은 단어는
'부었다' 일 것. 우리의 언어습관에서 '얼굴이'에 이어서
가장 많이 사용하는 단어이기 때문
. 따라서 일상 언어를 바탕으로 학습된 언어모형에서도 '부었다',
'붓는다' 등의 표현이 등장할 확률이 가장 높을 것
• 언어모형을 구축하기 위해서는 텍스트 빅데이터의 학습이
필요한데 전통적으로는 N-gram 언어모형이 많이 사용됨
+ 힘큐방송동;
1학교
```

### PDF 38쪽

[원본 PDF 38쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=38)

<details>
<summary>38쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 38쪽](materials/lecture-pages/lecture-05/page-038.jpg)

</details>

```text
빅데이터의 이해와 활용05
텍스트 빅데이터
5. 언어모형
• N-gram 언어모형
- N-gram 언어모형은 단어의 출현횟수에 기반하여 통계적 모델을 구축함
• 그러나 시퀀스 예측을 위해 이전에 등장한 단어를 모두 예측하지 않고
일부 단어만을 사용
예)
trigrams의 예
"어제 자기 전에 라면을 먹었더니 얼굴이 부었다"의 trigrams은 아래와 같다.
tigrams: ['어제', '자기', '전에), ('자기', '전에', '라면을), ('전에, '라면을', '먹었더
니), (라면을', 먹었더니', '얼굴이), (먹었더니, '얼굴이, 부었다), (얼굴
이', 부었다', '기]
나 하트방해에스테트교
```

### PDF 39쪽

[원본 PDF 39쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=39)

<details>
<summary>39쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 39쪽](materials/lecture-pages/lecture-05/page-039.jpg)

</details>

```text
빅데이터의 이해와 활용 05빅데이터의 개요1
• 정리하기
• 텍스트를 적절하게 전처리를 해주지 않으면 분석과정에서
잘못된 결과를 만들어낼 수 있다. 텍스트 전처리로는 토큰화,
정규화, 형태소분석 등이 있다.
• 단어의 표현방법으로는 단어의 출현 빈도를 계산하는
단어가방모형(Bag of Words)과 각 문서를 대표하는
중요한 단어를 찾는 TF-IDF(Term Frequency Inverse
Document Frequency) 등이 있다.
```

### PDF 40쪽

[원본 PDF 40쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_05%EA%B0%95_%ED%85%8D%EC%8A%A4%ED%8A%B8%20%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0.pdf#page=40)

<details>
<summary>40쪽 원본 이미지</summary>

![빅데이터의이해와활용 5강 PDF 40쪽](materials/lecture-pages/lecture-05/page-040.jpg)

</details>

```text
강
06
다음시간 안내
빅데이터 시각화
수고하셨습니다!
한국방송통신대학교
versity)
```
