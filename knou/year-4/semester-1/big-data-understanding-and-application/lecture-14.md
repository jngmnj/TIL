# 14강. 빅데이터 기술 2

- 과목: 빅데이터의이해와활용
- 원본: [강의 PDF](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf) · 38쪽
- 작성 방식: PDF 기반 핵심 정리 + 전체 페이지 변환

## 핵심 정리

Dask는 스케줄러, 저수준 API, 고수준 API로 설명된다. 스케줄러는 작업 실행의 조정·모니터링을 담당한다.

강의는 익숙한 파이선 자료구조·분석 도구와 대응되는 계층으로 대용량 처리를 지원하는 점을 설명한다.

## 복습 질문

1. Dask에서 CPU 코어와 시스템 전반의 계산 실행을 조정하는 계층은?
2. 다음 설명은 옳은가? Dask의 고수준 API는 NumPy 배열이나 Pandas 데이터프레임과 유사한 추상화를 제공할 수 있다.

<details>
<summary>정답과 해설</summary>

1. **스케줄러** Dask는 스케줄러, 저수준 API, 고수준 API로 설명된다. 스케줄러는 작업 실행의 조정·모니터링을 담당한다.
2. **O** 강의는 익숙한 파이선 자료구조·분석 도구와 대응되는 계층으로 대용량 처리를 지원하는 점을 설명한다.

</details>

## PDF 전체 강의 내용

아래는 원본의 모든 페이지를 순서대로 옮긴 자료입니다. 페이지별 이미지는 수식·도표·코드의 배치를 보존합니다. 변환 텍스트는 OCR 인식 결과로 오탈자, 수식·표의 순서 오류가 있을 수 있습니다. 정확한 표기와 시각 정보는 각 페이지 이미지 또는 PDF를 확인하세요.

원본 PDF와 페이지 이미지는 `materials/` 아래에 있어 Git 추적에서 제외됩니다.

### PDF 1쪽

[원본 PDF 1쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=1)

<details>
<summary>1쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 1쪽](materials/lecture-pages/lecture-14/page-001.jpg)

</details>

```text
강
14
빅데이터의 이해와 활용
빅데이터 기술 2
서울대학교 통계학과
원중호 교수
```

### PDF 2쪽

[원본 PDF 2쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=2)

<details>
<summary>2쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 2쪽](materials/lecture-pages/lecture-14/page-002.jpg)

</details>

```text
빅데이터의 이해와 활용
14
빅데이터 기술 2
EDUGATION
학습목차
(| 대스크(Dask)
2
계산 그래프
3
Dask를 사용한 기계학습
```

### PDF 3쪽

[원본 PDF 3쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=3)

<details>
<summary>3쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 3쪽](materials/lecture-pages/lecture-14/page-003.jpg)

</details>

```text
빅데이터의
이해와 활용
1
대스크(Dask)
----
```

### PDF 4쪽

[원본 PDF 4쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=4)

<details>
<summary>4쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 4쪽](materials/lecture-pages/lecture-14/page-004.jpg)

</details>

```text
빅데이터의 이해와 활용
14
빅데이터 기술 2
1. 대스크(Dask)
• 파이선(Python)
데이터과학의 핵심 언어
- 다양한 라이브러리를 활용하여 원하는 작업이 가능
- 파이선 기반 오픈소스 데이터과학 스택: NumPy, SciPy, Pandas,
Matplotib, Scikit-leam, Ipython Notebook
• 넘파이(NumPy): 파이선용 수치계산 라이브러리
• 팬더스(Pandas): 데이터프레임 등을 제공하여
파이선으로 데이터를 분석
• 사이킷런(Scikit-learn): 파이선용 기계학습 라이브러리
```

### PDF 5쪽

[원본 PDF 5쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=5)

<details>
<summary>5쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 5쪽](materials/lecture-pages/lecture-14/page-005.jpg)

</details>

```text
빅데이터의 이해와 활용
14
빅데이터 기술 2
1. 대스크(Dask)
• 대스크
• 팬더스의 한계: 모든 데이터가 메모리에 들어있어야 함.
대용량 데이터 분석에 한계
- 대스크: 팬더스의 한계를 분산환경으로 극복
• 매튜 로클린이 2015년 발표
• 가상 데이터프레임과 병렬처리용 작업 스케줄러를 통해
스파크와 비슷한 기능을 가지도록 설계
넘파이, 팬더스와 비슷하여 이용자가 쉽게 관련 코드를
배울 수 있음
매튜 로클린
출처:github.com/mockin
나 하금방해해상대학교
```

### PDF 6쪽

[원본 PDF 6쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=6)

<details>
<summary>6쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 6쪽](materials/lecture-pages/lecture-14/page-006.jpg)

</details>

```text
빅데이터의 이해와 활용
14
1. 대스크(Dask)
대스크의 구성
빅데이터 기술 2
Dask Array
- 병렬 Numpy
[그림9-4 Dask의 계층구조]
고수준 API
Dask Bag
-병렬 list
Dask Dataframe
-병렬 Pandas
Dask ML
-병렬 scikit-learn
저수준 API
Dask Delayed 객체
- 게으른 평가
Dask Futures 객체
-즉시 평가
Dask 서브시스템
스케줄러
- 계산 그래프 생성
- 업무 분산
```

### PDF 7쪽

[원본 PDF 7쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=7)

<details>
<summary>7쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 7쪽](materials/lecture-pages/lecture-14/page-007.jpg)

</details>

```text
빅데이터의 이해와 활용 14
빅데이터 기술 2
1. 대스크(Dask)
• 대스크의 구성
• 3개 계층: 스케줄러, 저수준 AP, 고수준 API
• 스케줄러: CPU 코어와 시스템 전반의 계산 실행을 조정하고 모니터
• 저수준 API: Dask Delayed 객체 또는 Dask Futures 객체로
계산 작업을 표현
• 고수준 API: Delayed 및 Futures 객체를 이용하여 파이선 리스트,
넘파이 배열, 팬더스 데이터프레임, 사이킷런 모형에 대응되는
추상화 계층을 제공
나 하금방해해상대학교
```

### PDF 8쪽

[원본 PDF 8쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=8)

<details>
<summary>8쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 8쪽](materials/lecture-pages/lecture-14/page-008.jpg)

</details>

```text
빅데이터의 이해와 활용
14
빅데이터 기술 2
1. 대스크(Dask)
• 대스크의 이점
• 완전히 파이선으로 구현되어 넘파이, 팬더스 및 사이킷런을 언어
수준에서 분산 환경으로 확장
• 단일 (비분산) 환경의 중용량 데이터와 분산 클러스터의 빅데이터
모두를 효과적으로 다룰 수 있음
즉, 대스크에서 사용하는 기본 개체는 파이선 데이터 과학 스택의
각 라이브러리의 해당 개체가 됨
나 하금방해해상대학교
```

### PDF 9쪽

[원본 PDF 9쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=9)

<details>
<summary>9쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 9쪽](materials/lecture-pages/lecture-14/page-009.jpg)

</details>

```text
빅데이터의 이해와 활용
14
빅데이터 기술 2
1. 대스크(Dask)
•대스크 데이터프레임과 배열
• 대스크 데이터프레임: 작은 크기의 팬더스 데이터 프레임 다수로 구성
• 대스크 배열: 작은 넘파이 배열들로 구성
청크(파티션)“작은 크기”의 단위.
클러스터 내에서 시스템 간에 전송되거나 로컬에서 한 번에 한 조각씩
처리할 수 있음
• 빅데이터를 수많은 작은 조각으로 나누고 각 조각에 대해 계산 함수의
병렬 실행을 관리
• 한 대의 컴퓨터로 처리하기에는 너무 큰 데이터 세트를 마치 소용량
데이터를 다루는 것처럼 처리
```

### PDF 10쪽

[원본 PDF 10쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=10)

<details>
<summary>10쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 10쪽](materials/lecture-pages/lecture-14/page-010.jpg)

</details>

```text
빅데이터의 이해와 활용
14
빅데이터 기술 2
1. 대스크(Desk)
• 대스크의 사용자 경험
• 팬더스 및 넘파이 사용자에게 이미 친숙한 많은 기능을 구문적으로
동일하게 사용
• 파이선 오픈소스 데이터 과학 스택인 팬더스, 넘파이 및 사이킷런은
널리 사용되고 사용자가 매우 많음
• 기존의 소용량 데이터 처리 경험을 중대형 데이터 처리로 쉽게 전환
• 분산 환경에서 빅데이터를 처리하는 것과 비분산 환경(단일 컴퓨터)
에서 중소용량 데이터를 처리하는 방식이 다르지 않음
4함금방송동시대
```

### PDF 11쪽

[원본 PDF 11쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=11)

<details>
<summary>11쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 11쪽](materials/lecture-pages/lecture-14/page-011.jpg)

</details>

```text
빅데이터의 이해와 활용
14
빅데이터 기술 2
1. 대스크(Dask)
• 대스크와 분산환경
• 단일 컴퓨터에서 중소용량 데이터를 이용하여 데이터 분석 코드의
프로토타입을 만들고, 필요할 때 해당 작업을 분산 환경으로 쉽게 확장
• 분산 환경 특유의 문제: 리소스 관리, 복구 및 데이터 이동
• 대스크에서는 이를 처리하기 위해 기존 코드를 크게 수정하거나
추가 코드를 작성하지 않고도 작업을 수행 가능
• 단일 컴퓨터에서 실행 중일 때는 로컬 작업 스케줄러를 사용
• 분산 환경에서 실행 중일 때는 분산 작업 스케줄러를 사용
• 사용자는 스케줄러를 상위 계층의 파이선 함수만을 이용해
일관적인 방식으로 접근하도록 설계됨
1학교
```

### PDF 12쪽

[원본 PDF 12쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=12)

<details>
<summary>12쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 12쪽](materials/lecture-pages/lecture-14/page-012.jpg)

</details>

```text
빅데이터의 이해와 활용
14
빅데이터 기술 2
1. 대스크(Dask)
• 대스크와 분산환경
• 얀 등 클러스터매니저를 이용, 기존 클러스터를 분산 작업 스케줄러와
함께 사용 가능
• 일반적인 분산 환경에서는 프로그래머가 데이터를 분할하거나
어느 서버에서 어떤 작업을 실행해야 할지에 대해서 생각하고
일일이 프로그램으로 지정해야 함
• 대스크에서는 빅데이터의 분산 처리를 위한 작업 분할에 대하여
고민할 필요 없이 데이터 자체와 그 데이터를 가지고
무엇을 할 것인가에 대해서만 집중
```

### PDF 13쪽

[원본 PDF 13쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=13)

<details>
<summary>13쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 13쪽](materials/lecture-pages/lecture-14/page-013.jpg)

</details>

```text
업무에 종사하기 위해 필요한 능력은?
```

### PDF 14쪽

[원본 PDF 14쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=14)

<details>
<summary>14쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 14쪽](materials/lecture-pages/lecture-14/page-014.jpg)

</details>

```text
업무에 종사하기 위해 필요한 능력은?
• 탐색적 자료분석
• 간단한 기술통계량(평균 등), 시각화기법
(히스토그램 등)을 통해 데이터가 이야기하고 있는
사실에 대한 가설을 세우는 능력
• 빅데이터에서는 기술통계량을 계산해 내는 일 또한 어려움
```

### PDF 15쪽

[원본 PDF 15쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=15)

<details>
<summary>15쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 15쪽](materials/lecture-pages/lecture-14/page-015.jpg)

</details>

```text
빅데이터의
이해와 활용
11111111111-----------
2
계산 그래프
```

### PDF 16쪽

[원본 PDF 16쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=16)

<details>
<summary>16쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 16쪽](materials/lecture-pages/lecture-14/page-016.jpg)

</details>

```text
빅데이터의 이해와 활용
14
빅데이터 기술 2
2. 계산 그래프
분산 계산의 원리
함수 1
double(X) = 2x
함수 2
add(a, b)= a+b
×= double(1)
계산
y = double(2)
Z= add(x,y)
• 변수 z의 값을 구하기 위해서는 X, y의 값을 알아야 함
• X, y의 값이 정해지기 위해서는 double0 함수를 수행해야 함
4함금방송동시대
```

### PDF 17쪽

[원본 PDF 17쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=17)

<details>
<summary>17쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 17쪽](materials/lecture-pages/lecture-14/page-017.jpg)

</details>

```text
빅데이터의 이해와 활용 14
빅데이터 기술 2
2. 계산 그래프
• 계산 그래프
add#2
add
double#0
double#1
double
double
[그림9-5] 계산 그래프의 예1
```

### PDF 18쪽

[원본 PDF 18쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=18)

<details>
<summary>18쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 18쪽](materials/lecture-pages/lecture-14/page-018.jpg)

</details>

```text
빅데이터의 이해와활용 14빅데이터 기술2
2. 계산 그래프
계산 순서 결정
• 변수 x와 y의 계산 순서는 중요하지 않음
• 동시에 평가되어도 무방
• 계산 그래프는 최종 계산 결과를 얻기 위한 계산의 순서를 나타냄
• 계산 그래프를 보면 최종 결괏값을 어떤 순서로 계산해야 하는지,
그 중 동시에 계산해도 문제가 없는 부분이 있는지를 분석할 수 있음
신리
```

### PDF 19쪽

[원본 PDF 19쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=19)

<details>
<summary>19쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 19쪽](materials/lecture-pages/lecture-14/page-019.jpg)

</details>

```text
빅데이터의 이해와 활용 14 빅데이터 기술 2
2. 계산 그래프
대스크 스케줄러
• 계산 그래프를 만들어 계산의 수행 순서를 결정
• 게으른 평가 (azy evaluation): 대스크 객체의 평가는
일반적인 파이선 개체와는 달리 즉시 이루어지지 않음
• 계산 중단 단계의 평가를 지연시키면 최종 계산에 대한
계산 그래프를 계산 수행 전에 알 수 있음
중간 단계는 평가가 되지 않았기 때문에 생성된 delayed
개체의 아이디만 표시됨
(앞 예의 double#0, double# 1, add#2)
add#2
add
double#0
double#1
double
double
1학교
```

### PDF 20쪽

[원본 PDF 20쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=20)

<details>
<summary>20쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 20쪽](materials/lecture-pages/lecture-14/page-020.jpg)

</details>

```text
빅데이터의 이해와 활용 14 빅데이터 기술 2
2. 계산 그래프
대스크 스케줄러
• 대스크 스케줄러가 계산 그래프에 따른 분산 계산 스케줄을 결정
• 분산 시스템: 동시에 평가될 수 있는 중간 계산들을 분산시켜 동
시에 계산
• 단일 시스템: 순차적으로 평가
doubleto
• 최종 계산: 대스크 객체의 .compute0 함수를 사용
주어진 계산 환경에 따라 결정된 계산 스케줄대로 계산
double
앞 예의 경우:
(분산 환경) x의 값 2와 y의 값 4가 동시에 평가.
이후 add0가 수행되어 z의 값 601 최종적으로 평가
add#2
add
double#1
double
```

### PDF 21쪽

[원본 PDF 21쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=21)

<details>
<summary>21쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 21쪽](materials/lecture-pages/lecture-14/page-021.jpg)

</details>

```text
빅데이터의 이해와 활용
14
2. 계산 그래프
추가 예제
함수 1
함수 2
빅데이터 기술 2
inc(x)= x+1
계산
sum(a,b,c,d)=a+b+c+d
×= inc(1)
y= inc(3)
Z= inc(5)
w = inc(7)
S= sum(x,y, z, w)
```

### PDF 22쪽

[원본 PDF 22쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=22)

<details>
<summary>22쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 22쪽](materials/lecture-pages/lecture-14/page-022.jpg)

</details>

```text
빅데이터의 이해와 활용
14
빅데이터 기술 2
2. 계산 그래프
• 추가 예제 계산 그래프
Sum#4
Sum
inc#O
inc#1
inc#2
inc#3
inc
INC
inc
inc
[그림9-6] 계산 그래프의 예2
```

### PDF 23쪽

[원본 PDF 23쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=23)

<details>
<summary>23쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 23쪽](materials/lecture-pages/lecture-14/page-023.jpg)

</details>

```text
빅데이터의 이해와 활용 14 빅데이터 기술 2
2. 계산 그래프
Sum#4
추가 예제 계산 순서 결정
• 4개의 inc0 연산은 어느 순서로 평가되어도 무방
sum
sum0 연산은 inc0 평가가 모두 마감될 때까지
기다렸다 수행되어야 함
inc#O
inc#1
inc#2
- 데이터 1, 3, 5, 7의 각 원소에 대해 inc0 연산을
inc
inc
inc
동시에 수행가능
• 이들 원소가 4개의 컴퓨터에 분산되어 저장되었다면 대스크 스케줄러는
각 컴퓨터에서 동시에 inc0 연산을 수행해 결과 2, 4, 6, 8을 얻음
- 4개의 결과값을 계산 그래프의 화살표에 따라 sum0 연산을 할 수 있는
컴퓨터로 전송하여 최종 결과값 20을 도출
학교
inc#3
INC
```

### PDF 24쪽

[원본 PDF 24쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=24)

<details>
<summary>24쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 24쪽](materials/lecture-pages/lecture-14/page-024.jpg)

</details>

```text
빅데이터의 이해와 활용 14 빅데이터 기술 2
2. 계산 그래프
분산 계산의 핵심 원리
• 데이터: 4개 -> 40억 개
• 분산 계산 클러스터: 4대 -> 40대 컴퓨터
inc#O
• 분산 파일 시스템(HDFS 등)을 이용해 해당 자료를
40대 컴퓨터의 하드디스크에 1억 개씩 분산 저장
inc
• 각 컴퓨터에서 자신이 갖고 있는 1억 개의 자료에
대해 inc0 연산을 수행
결과를 중앙으로 보내 sum0 연산을 수행
즉 inc0 연산이 40배 빨라지는 효과
• 분산 환경이 대용량 데이터를 처리할 수 있는 핵심 원리
inc#1
inc
Sum#4
sum
inc#2
inc
inc#3
INC
```

### PDF 25쪽

[원본 PDF 25쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=25)

<details>
<summary>25쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 25쪽](materials/lecture-pages/lecture-14/page-025.jpg)

</details>

```text
빅데이터의 이해와 활용01빅데이터의 개요
교과서 같이 읽기
교재 261p.77
위 예에서 데이터 D의 원소가 4개가 아닌 40억 개이고, 40대의 컴퓨터로 이루
어진 분산 계산 클러스터가 있다면, HDFS 등의 분산 파일 시스템을 이용해 해당
자료를 40대 컴퓨터의 하드디스크에 1억 개씩 분산 저장하고, 각 컴퓨터에서 자
신이 가진 1억 개의 자료에 대해 inc0 연산을 수행하고 그 결과를 중앙으로 보내
sum0 연산을 수행하도록 할 수 있다. 즉 inc0 연산이 40배 빨라지는 효과를 누릴
수 있으며, 이것이 분산 환경이 대용량 데이터를 처리할 수 있는 핵심 원리이다.
```

### PDF 26쪽

[원본 PDF 26쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=26)

<details>
<summary>26쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 26쪽](materials/lecture-pages/lecture-14/page-026.jpg)

</details>

```text
빅데이터의
이해와 활용
3짜
Desk를 사용한 기계학습
```

### PDF 27쪽

[원본 PDF 27쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=27)

<details>
<summary>27쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 27쪽](materials/lecture-pages/lecture-14/page-027.jpg)

</details>

```text
빅데이터의 이해와 활용
14
빅데이터 기술 2
3.Dask를 사용한 기계학습
• MNIST 데이터
- 0부터 9까지의 숫자를 많은 사람들이 손으로 쓴 것을 스캔하여
19x19 해상도의 흑백 디지털 영상으로 만든 자료
• 많은 기계학습 알고리즘의 성능 평가에 사용
• HDF5 형식으로 파이선이 실행되고 있는 디렉토리에 저장되어
있다고 가정
• MNIST 데이터를 파이선 메모리에 불러온 후 훈련용과 시험용
데이터로 나누기
• 이 교과목은 실습을 목적으로 하지 않으며, 실습코드는 라이브러리 버전 변경 등으로 바뀔 수 있는 점을
감안해서 학습할 필요가 있다. 기계학습을 수행하려면 Dask용 기계학습 패키지인 Dask ML을 별도로
설치해야한다.
```

### PDF 28쪽

[원본 PDF 28쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=28)

<details>
<summary>28쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 28쪽](materials/lecture-pages/lecture-14/page-028.jpg)

</details>

```text
빅데이터의 이해와 활용 14
빅데이터 기술 2
3. Dask를 사용한 기계학습
코드 예시
〈프로그램 9-1〉 MNIST 데이터의 분할
# MNIST 데이터 읽기
1mport h5py
fname = 'mnist.hdf5'
f= hspy.File(fname)
# MNIST 데이터의 분할
import numpy as np
import pandas as pd
import dask.array as da
from dask_ml.model_selection import train_test_split
X= da.from_array(fI'training-images'][0:100001, chunks=1000)
y= da.from_array(f['training-labels'][0:10000], chunks=1000)
X_train, X_test, y_train, y_test = 1
train_test_split(X, y, test_size=0.5, random_state=0)
```

### PDF 29쪽

[원본 PDF 29쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=29)

<details>
<summary>29쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 29쪽](materials/lecture-pages/lecture-14/page-029.jpg)

</details>

```text
빅데이터의 이해와 활용
14
빅데이터 기술 2
3.Dask를 사용한 기계학습
실행 결과
〈결과 9-1〉 MNIST 데이터의 특성
Array
Bytes
Shape
Count
Type
Chunk
3.74 M1B
382.81 kiB
(5000, 784)
(500, 784)
70 Tasks
10 Chunks
uint8
numpy .ndarra
• 대스크 배열
• 3.74MB의 자료가 10개의 청크로 분산됨
• 70개의 노드를 가진 계산 그래프가 이용됨
나 함큐빙송동소비
```

### PDF 30쪽

[원본 PDF 30쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=30)

<details>
<summary>30쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 30쪽](materials/lecture-pages/lecture-14/page-030.jpg)

</details>

```text
빅데이터의 이해와 활용 14 빅데이터 기술 2
3. Dask를 사용한 기계학습
〈프로그램 9-2〉 MNIST 데이터의 이미지 출력
코드 예시
def plot_digits(X_, y_, num_figs, y_caption='True label'):
from matplotlib.pyplot import figure
from numpy import ceil
num_rows = ce1l(num_figs/5).astype(int)
fig = figure(figsize=(20, 4.8tum_rows))
# for j, ((1, 1mg), (i, lab) in enumerate(zip(X, y_)):
for j, (ing, lab) in enumerate(zip(X_, y_)):
tf= fig.add_subplot(num_rows, 5, j+1)
tf.matshow(img.reshape((28, -1)), Cmap='gray')
tf.set_title('8s:osIn'응(y_caption, lab.compute()), fontsize = 20)
if j+1 = num_figs: break
plot_digits(X_train, y_train, 10)
```

### PDF 31쪽

[원본 PDF 31쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=31)

<details>
<summary>31쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 31쪽](materials/lecture-pages/lecture-14/page-031.jpg)

</details>

```text
빅데이터의 이해와 활용
14
빅데이터 기술 2
3. Dask를 사용한 기계학습
• 실행 결과
True label: 3
True label: 4
True label: 9
9
True label: 1
10 15 20 3
True label: 8
5 858 3
True label: 5
10 15 2025
5
True label: 6
s 10
15
True label: 2
5 105 20
25
True label: 0
15
20
True label: 5
S 10 15 20 35
5
한국방송통신대
```

### PDF 32쪽

[원본 PDF 32쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=32)

<details>
<summary>32쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 32쪽](materials/lecture-pages/lecture-14/page-032.jpg)

</details>

```text
빅데이터의 이해와 활용
14
빅데이터 기술 2
3.Dask를 사용한 기계학습
• MNIST 데이터 분류
- 파이선 오픈소스 데이터분석 스택의 하나인 사이킷런 패키지와
대스크를 결합, 원 사이킷런 코드를 크게 변경하지 않고도
클러스터의 모든 코어를 사용하여 모형을 훈련
• 하이퍼파라미터가 많은 모형을 중용량 데이터를 사용해
훈련시키는데 유용
• 다수의 의사결정나무의 예측을 조합하는 랜덤포레스트 방법으로
MNIST 데이터를 분류하고 비교
학교
```

### PDF 33쪽

[원본 PDF 33쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=33)

<details>
<summary>33쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 33쪽](materials/lecture-pages/lecture-14/page-033.jpg)

</details>

```text
빅데이터의 이해와 활용 14 빅데이터 기술 2
3. Dask를 사용한 기계학습
〈프로그램 9-3〉 랜덤포레스트를 이용한 분류
• 코드 예시
from sklearn.ensemble import RandomForestClassifier
from sklearn.netrics import Confusionatrix0isplay
est = dict() # estimators
pred = dict() # predictions
estl'rf-sk1'」 = RandomForestClassifier()
8time est['rf-skI].fit(X_train, y_train) # Jupyter Lab 환경이 아니면 삭제
oredl'rf-skl'|= est|'rf-skl"| oredict(X test)
print(
'Out of sample prediction accuracy:',
(pred['rf-skl']= y_test).mean().compute(),
'%'
with parallel backend( dask ):
estl'rf-dask'|= RandomForestClassifier()
8time estl'rf-dask'].fit(X_train, y_train) # Jupyter Lab 환경이 아니면 삭제
predl'rf-dask']= estl'rf-dask'j.predict(X_test)
print(
'out of sample prediction accuracy:',
(pred['rf-dask']= y_test).mean().compute(),
'용'
사이킷런 사용
사이킷런 + 대스크
학교
```

### PDF 34쪽

[원본 PDF 34쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=34)

<details>
<summary>34쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 34쪽](materials/lecture-pages/lecture-14/page-034.jpg)

</details>

```text
빅데이터의 이해와 활용 14 빅데이터 기술 2
3. Dask를 사용한 기계학습
• 실행 결과
〈결과 9-3〉 랜덤포레스트를 이용한 분류의 정확도
CPU times: user 5.24 S, sys: 100 ms, total: 5.34 s
Wall time: 5.03 s
Out of sample prediction accuracy: 0.9366 %
CPU times: user 5.91 S, sys: 148 ms, total : 6.06 s
Wall time: 2.34 s
Out of sample prediction accuracy: 0.9366 %
• 데이터가 대용량이 아니고 분산되어 있지 않아
수행 시간의 차이가 크지 않음
• 최적의 하이퍼파라미터(의사결정나무의 수)를 교차검증을 통해
결정하기 위해 대스크를 사용
4함크방송동산대
```

### PDF 35쪽

[원본 PDF 35쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=35)

<details>
<summary>35쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 35쪽](materials/lecture-pages/lecture-14/page-035.jpg)

</details>

```text
빅데이터의 이해와 활용 14
) 빅데이터 기술 2
3. Dask를 사용한 기계학습
〈프로그램 9-3〉 랜덤포레스트의 하이퍼파라미터 결정
교차검증 코드 예시
from dask_ml.model_selection 1mport GridsearchcV as ask_gscv
estimator = RandomForestClassifier()
param_grid = {
'n_estimators': [100, 200, 300, 4001,
}
grid_search= dsk gscv(estimator,
param_grid=param_grid,
return_train_score=false,
Cv=3)
time grid_search.fit(x_train, y_train)
est['rf-dask-opt']= grid_search.best_estimator_
pred['rf-dask-opt']= est['rf-dask-opt'].predict(x_test)
print(
'Out of sample prediction accuracy:',
(pred['rf-dask-opt'] = y_test).mean().compute(),
'응'
```

### PDF 36쪽

[원본 PDF 36쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=36)

<details>
<summary>36쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 36쪽](materials/lecture-pages/lecture-14/page-036.jpg)

</details>

```text
빅데이터의 이해와 활용14
) 빅데이터 기술 2
3.Dask를 사용한 기계학습
• 실행 결과
〈결과 9-3〉 랜덤포레스트를 이용한 분류의 정확도
CPU times: user 1min 30s, sys: 2.74 S, total: 1min 32s
Wall time: 1min 33s
Out of sample prediction accuracy: 0.9402 %
{'n_estimators': 300}
• 의사결정나무 각 100, 200, 300, 400개로 이루어진
랜덤포레스트 중 300개의 나무를 이용한 모형이 최적
• 수행시간: 약 1분 30초
+ 힘큐방송동산에
```

### PDF 37쪽

[원본 PDF 37쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=37)

<details>
<summary>37쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 37쪽](materials/lecture-pages/lecture-14/page-037.jpg)

</details>

```text
빅데이터의 이해와 활용14
) 빅데이터 기술 2
• 정리하기
• 대스크(Dask)는 대용량 데이터를 처리, 분석할 수 있는 파이선
라이브러리로 스케줄러, 저수준 API, 고수준 API의 3개 계층으로
구성되어 있다.
• 대스크에서는 분산 환경에서 빅데이터를 처리하는 방식과 비분산
환경(단일 컴퓨터)에서 중소용량 데이터를 처리하는 방식이 다르지
않다.
• 대스크의 분산 계산은 연산의 의존관계를 나타내는 계산 그래프를
통해 이루어진다. 의존관계 분석이 분산 컴퓨팅의 핵심이다.
```

### PDF 38쪽

[원본 PDF 38쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_14%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A02.pdf#page=38)

<details>
<summary>38쪽 원본 이미지</summary>

![빅데이터의이해와활용 14강 PDF 38쪽](materials/lecture-pages/lecture-14/page-038.jpg)

</details>

```text
강
15
다음시간 안내
개인정보와
프라이버시 보호
수고하셨습니다!
한국방송동신대학
versicy
```
