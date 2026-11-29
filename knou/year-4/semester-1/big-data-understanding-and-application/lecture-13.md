# 13강. 빅데이터 기술 1

- 과목: 빅데이터의이해와활용
- 원본: [강의 PDF](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf) · 38쪽
- 작성 방식: PDF 기반 핵심 정리 + 전체 페이지 변환

## 핵심 정리

강의는 하둡을 HDFS와 맵리듀스의 결합으로 설명한다. 여러 서버에 자료를 저장하고 처리하는 역할을 구분한다.

강의의 파이프라인은 수집·저장·컴퓨팅·분석·시각화와 보안·물리 인프라를 연결한다.

## 복습 질문

1. HDFS와 맵리듀스의 역할을 구분한 설명으로 적절한 것은?
2. 다음 설명은 옳은가? 분산 처리 프레임워크를 사용하면 데이터 수집과 보안 인프라의 필요가 없어지는 것은 아니다.

<details>
<summary>정답과 해설</summary>

1. **HDFS는 분산 저장, 맵리듀스는 분산 처리 프로그래밍과 연결된다.** 강의는 하둡을 HDFS와 맵리듀스의 결합으로 설명한다. 여러 서버에 자료를 저장하고 처리하는 역할을 구분한다.
2. **O** 강의의 파이프라인은 수집·저장·컴퓨팅·분석·시각화와 보안·물리 인프라를 연결한다.

</details>

## PDF 전체 강의 내용

아래는 원본의 모든 페이지를 순서대로 옮긴 자료입니다. 페이지별 이미지는 수식·도표·코드의 배치를 보존합니다. 변환 텍스트는 OCR 인식 결과로 오탈자, 수식·표의 순서 오류가 있을 수 있습니다. 정확한 표기와 시각 정보는 각 페이지 이미지 또는 PDF를 확인하세요.

원본 PDF와 페이지 이미지는 `materials/` 아래에 있어 Git 추적에서 제외됩니다.

### PDF 1쪽

[원본 PDF 1쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=1)

<details>
<summary>1쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 1쪽](materials/lecture-pages/lecture-13/page-001.jpg)

</details>

```text
서울대학교 통계학과
원중호 교수
```

### PDF 2쪽

[원본 PDF 2쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=2)

<details>
<summary>2쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 2쪽](materials/lecture-pages/lecture-13/page-002.jpg)

</details>

```text
• 원중호 교수(서울대학교 통계학과)
• 관심분야 : 고성능통계계산, 최적화기법, 기계학습
• 고성능컴퓨터를 이용한 통계계산에 관심
• 빅데이터 분석을 위한 대용량 구조화 희소회귀분석 모형의
GPU 기반 고속 계산 방법론 2014, 한국연구재단)
• 심층신경망 모형을 통한 표현학습 방법론 연구
(2017, 삼성전자)
• 통계적 기계학습을 위한 최적화이론 연구(2019,한국연구재단)
```

### PDF 3쪽

[원본 PDF 3쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=3)

<details>
<summary>3쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 3쪽](materials/lecture-pages/lecture-13/page-003.jpg)

</details>

```text
빅데이터 분석 전문가…
• 빅데이터 (Big Data) 전문가는
• 통계학의 기본 개념에 대한 이해
• 분석 기술 동향에 대한 관심
```

### PDF 4쪽

[원본 PDF 4쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=4)

<details>
<summary>4쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 4쪽](materials/lecture-pages/lecture-13/page-004.jpg)

</details>

```text
강
13
빅데이터의 이해와 활용
빅데이터 기술 1
서울대학교 통계학과
원중호 교수
```

### PDF 5쪽

[원본 PDF 5쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=5)

<details>
<summary>5쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 5쪽](materials/lecture-pages/lecture-13/page-005.jpg)

</details>

```text
빅데이터의 이해와 활용13
빅데이터의 개요1
학습목차
1
빅데이터 처리 인프라와 프레임워크
2
) 하둡
3
스파크
```

### PDF 6쪽

[원본 PDF 6쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=6)

<details>
<summary>6쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 6쪽](materials/lecture-pages/lecture-13/page-006.jpg)

</details>

```text
빅데이터의
이해와 활용
1
빅데이터 처리
인프라와 프레임워크
```

### PDF 7쪽

[원본 PDF 7쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=7)

<details>
<summary>7쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 7쪽](materials/lecture-pages/lecture-13/page-007.jpg)

</details>

```text
빅데이터의 이해와 활용 13빅데이터 기술
1빅데이터 처리 인프라와 프레임워크
• 빅데이터 프레임워크
• 빅데이터를 효율적으로 저장 • 처리 • 분석하는 틀
• 빅데이터로부터 통찰
• 빅데이터의 특징: 규모, 다양성, 속도
• 한 대의 컴퓨터, 하나의 데이터베이스로는 저장 • 처리 • 분석이 불가능
나 할금방송동심대희교
```

### PDF 8쪽

[원본 PDF 8쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=8)

<details>
<summary>8쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 8쪽](materials/lecture-pages/lecture-13/page-008.jpg)

</details>

```text
빅데이터의 이해와 활용
13
빅데이터 기술 1
1. 빅데이터 처리 인프라와 프레임워크
• 분산 컴퓨팅의 필요성
[표 9-1] 데이터 크기의 구분
구분
소용량 데이터
중용량 데이터
대용량 데이터
(빅데이터)
주메모리 처리
ㅇ
X
X
하드디스크 저장
×
나 한큐방송동스테피교
```

### PDF 9쪽

[원본 PDF 9쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=9)

<details>
<summary>9쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 9쪽](materials/lecture-pages/lecture-13/page-009.jpg)

</details>

```text
빅데이터의 이해와 활용 13 빅데이터 기술 1
1. 빅데이터 처리 인프라와 프레임워크
• 분산컴퓨팅의 필요성
• 분산처리: 대용량 데이터를 여러 서버에 분산시켜 나누어 처리함
• 분산 시스템 : 여러 대의 서버가 네트워크를 통해 통신하여 문제를
푸는 시스템
• 문제를 여러 개의 작업으로 나누어 하나의 작업을 한 대 이상의
서버에 할당, 각 서버가 병렬로 문제 해결: 병렬 처리
나 힘큼방송통신대
학교
```

### PDF 10쪽

[원본 PDF 10쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=10)

<details>
<summary>10쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 10쪽](materials/lecture-pages/lecture-13/page-010.jpg)

</details>

```text
빅데이터의 이해와활용 13빅데이터 기술 그
1빅데이터 처리 인프라와 프레임워크
• 분산 시스템의 장점
• 저비용 • 고성능 : 저가 서버를 여러 대 연결한 클러스터로 고성능 구현
• 신뢰성 : 한두 대의 서버가 고장나도 전체 시스템의 성능 유지
• 확장성 : 추가 서버의 연결이 쉬움
```

### PDF 11쪽

[원본 PDF 11쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=11)

<details>
<summary>11쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 11쪽](materials/lecture-pages/lecture-13/page-011.jpg)

</details>

```text
빅데이터의 이해와 활용 13빅데이터 기술1
1. 빅데이터 처리 인프라와 프레임워크
• 빅데이터의 저장 및 처리 프레임워크
속성
규모, 다양성, 속도 (3V)
어려움 기존 관계형 데이터베이스
해결책
분산파일시스템, NoSQL
```

### PDF 12쪽

[원본 PDF 12쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=12)

<details>
<summary>12쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 12쪽](materials/lecture-pages/lecture-13/page-012.jpg)

</details>

```text
빅데이터의 이해와 활용13
빅데이터 기술 1
1. 빅데이터 처리 인프라와 프레임워크
• 분산파일시스템
• 빅데이터를 여러 대의 서버에 연결된 저장소에 분산 저장
• 분산시스템의 신뢰성과 확장성 추구
• 구글 파일 시스템 (GFS)
• 하둡 분산 파일 시스템 (HDFS)
• 아마존 웹서비스의 심플 스토리지 서비스 (S3)
```

### PDF 13쪽

[원본 PDF 13쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=13)

<details>
<summary>13쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 13쪽](materials/lecture-pages/lecture-13/page-013.jpg)

</details>

```text
빅데이터의 이해와활용 13빅데이터 기술 그
1. 빅데이터 처리 인프라와 프레임워크
• 비관계형(NoSQL) 데이터베이스
- Not Only Structured Query Language의 약자
• 표 형식이 아닌 비정형 • 반정형 데이터를 저장 • 관리하는 데 적합
- 아파치 카산드라, HBase
- MongoDB
- 아마존 웹서비스의 DynamoDB
• 구글의 BigTable
• 일관성과 정확성을 희생하여 지속성과 확장성 보장
```

### PDF 14쪽

[원본 PDF 14쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=14)

<details>
<summary>14쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 14쪽](materials/lecture-pages/lecture-13/page-014.jpg)

</details>

```text
빅데이터의 이해와 활용 13빅데이터 기술 1
1. 빅데이터 처리 인프라와 프레임워크
• 빅데이터 저장소의 변화
• 개별 데이터베이스: 인사관리DB, 재무관리DB, 고객관리DB
- 데이터웨어하우스: 개별 데이터베이스의 데이터 형식 통일 관리
• 데이터마트: 데이터웨어하우스에서 필요한 데이터를 추출해 구축
- 데이터레이크: 반정형, 비정형 데이터를 있는 그대로 분산 저장
• 데이터 늪: 데이터레이크에서 필요한 데이터를 찾기 어려워짐
• 데이터카탈로그: 데이터의 메타정보 관리
+ 힘큼방송통신
1학교
```

### PDF 15쪽

[원본 PDF 15쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=15)

<details>
<summary>15쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 15쪽](materials/lecture-pages/lecture-13/page-015.jpg)

</details>

```text
빅데이터의 이해와 활용 13빅데이터 기술 1
1. 빅데이터 처리 인프라와 프레임워크
• 빅데이터 분산 처리 기술
- 아파치 하둡: HDFS + 맵리듀스 (프로그래밍 프레임워크)
• 아파치 스파크: 반복 계산에서 하둡 맵리듀스의 단점 개선
- 대스크(Dask): 파이선 언어로 HDFS에 기반한 분산 데이터 처리
• 특징 : 분산 시스템의 환경이 데이터 처리 위주로 구성
• 데이터의 위치를 추적하는 방식으로 분산파일 시스템 구현
• 확장성: 사용자가 원하는 만큼 저장 공간 및 계산 자원 확장
• 분산 시스템의 신뢰성 계승
학교
```

### PDF 16쪽

[원본 PDF 16쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=16)

<details>
<summary>16쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 16쪽](materials/lecture-pages/lecture-13/page-016.jpg)

</details>

```text
빅데이터의 이해와활용 13빅데이터 기술 그
1. 빅데이터 처리 인프라와 프레임워크
• 정보기술 인프라의 사용 방식
• 정보기술(ITY) 인프라: 서버, 스토리지, 데이터베이스 등 빅데이터
수집 • 처리 • 분석을 위한 인프라
• 온프레미스 방식: IT 인프라를 기업 자체적으로 구입 • 대여하여
운영 - 비용과 인력 소요
• 온디맨드 방식: 필요할 때 필요한 만큼만 이용 - 클라우드컴퓨팅
```

### PDF 17쪽

[원본 PDF 17쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=17)

<details>
<summary>17쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 17쪽](materials/lecture-pages/lecture-13/page-017.jpg)

</details>

```text
빅데이터의 이해와 활용
13
빅데이터 기술 1
1빅데이터 처리 인프라와 프레임워크
• 클라우드 컴퓨팅
• 클라우드 컴퓨팅: 원격지에 존재하는 거대한 분산 시스템의 일부
자원을 임대, 자신만의 가상 서버 네트워크를 구성 • 사용
• 2006년 아마촌 웹서비스의 심플 스토리지 서비스(S3) 및
일래스틱 컴퓨팅 클라우드(EC2)
• 마이크로소프트 • 구글 등 글로벌 기업, 네이버 • NHN • KT 등 국내 기업
- 서비스 유형: laas, Paas, Saas
• 장점 : 초기 투자 비용 감소, 서비스 수용 증가에 기민한 대응
• 단점 : 보안 문제, 클라우드 서비스 업체의 장애시 대응 불가
```

### PDF 18쪽

[원본 PDF 18쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=18)

<details>
<summary>18쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 18쪽](materials/lecture-pages/lecture-13/page-018.jpg)

</details>

```text
빅데이터의 이해와 활용 13
) 빅데이터 기술 1
1. 빅데이터 처리 인프라와 프레임워크
• 분산 빅데이터 분석
• 빅데이터 애널리틱스: 빅데이터를 분석 • 표현하는 기술
• 분석 기술: 데이터마이닝, 기계학습, 소셜네트워크 분석
• 표현 기술: 동적 데이터 시각화
• 구현: 분산 처리 데이터 분석 소프트웨어-SAS 등
• 파이선 기반 오픈소스 데이터과학 스택: NumPy, SciPy, Pandas,
Matplotib, Scikit-leam, Ipython Notebook
• 장점 : 배우기 쉽고 저변이 넓다.
• 단점 : 소용량 중용량 데이터 분석에 적합
• 대스크(Dask) : 파이선 데이터과학 스택을 분산처리로 구현
4치금방해에스대학교
```

### PDF 19쪽

[원본 PDF 19쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=19)

<details>
<summary>19쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 19쪽](materials/lecture-pages/lecture-13/page-019.jpg)

</details>

```text
빅데이터의 이해와 활용 13
빅데이터 기술 1
1. 빅데이터 처리 인프라와 프레임워크
• 빅데이터 파이프라인
데이터 수집
시각화 및 리포트 생성
빅데이터 애널리틱스
빅데이터 컴퓨팅
하둡, 스파크, 대스크
데이터 저장
HDFS 등
보안 인프라 침입방지, 개인정보 보호
물리적 인프라 분산시스템(클라우드 등)
[그림9-1] 빅데이터 파이프라인
빅데이터 응용
```

### PDF 20쪽

[원본 PDF 20쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=20)

<details>
<summary>20쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 20쪽](materials/lecture-pages/lecture-13/page-020.jpg)

</details>

```text
빅데이터의 이해와 활용 13
빅데이터 기술 1
1. 빅데이터 처리 인프라와 프레임워크
•
빅데이터 기술 분류
[표 9-2] 빅데이터 요소 기술 구성 및 분류
빅데이터 기술
수집
공유
저장
처리
해당 기술
ETL,크롤링 엔진,로그수집기, 센싱, RSS, 공개 API 등
멀티 테넌트 공유, 협업 필터링 등
병렬 DBMS, 하둡(Hadoop), NoSQL 등
실시간 처리, 분산 병렬 처리, 인-메모리 처리, 인-데이터베이스 처리
통계분석, 데이터마이닝, 텍스트마이닝, 딥러닝, 예측분석,
분석
최적화, 평판분석, SNS 분석
시각화
시간 시각화, 분포 시각화, 관계 시각화, 비교 시각화, 공간 시각화
출처: 한국전파방송진흥원(2013)의 〈표 2> 기반으로 수정
```

### PDF 21쪽

[원본 PDF 21쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=21)

<details>
<summary>21쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 21쪽](materials/lecture-pages/lecture-13/page-021.jpg)

</details>

```text
빅데이터의 이해와 활용
13
1. 빅데이터 시대
데이터의 변화
2000년대
• PC 기반 데이터
• 검색 데이터
• 블로그, 뉴스 등
텍스트 데이터
빅데이터의 개요1
2010년대
• 2000년대 데이터
• 모바일 데이터
• 사진, 동영상
• 센서 데이터
2020년대
•2010년대까지 데이터
• 모빌리티 데이터
• 메타버스 데이터
```

### PDF 22쪽

[원본 PDF 22쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=22)

<details>
<summary>22쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 22쪽](materials/lecture-pages/lecture-13/page-022.jpg)

</details>

```text
업무에 종사하기 위해 필요한 능력은?
데이터를 수집가공하는 능력
• 실무에서 많은 자료가 커다란 데이터베이스에 잘 정리되지
않은 채로 묻혀 있음
• 데이터로부터 통찰을 얻기 위해 원하는 형태로 데이터를
추출하는 능력 필요 (SQL 등)
```

### PDF 23쪽

[원본 PDF 23쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=23)

<details>
<summary>23쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 23쪽](materials/lecture-pages/lecture-13/page-023.jpg)

</details>

```text
빅데이터의
이해와 활용
2
) 하둡
1111--------------
```

### PDF 24쪽

[원본 PDF 24쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=24)

<details>
<summary>24쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 24쪽](materials/lecture-pages/lecture-13/page-024.jpg)

</details>

```text
빅데이터의 이해와 활용 13 빅데이터 기술 1
2. 하둡
하둡의 역사
• 더그 커팅과 마이크 카파렐라가 2006년 발표
• 오픈소스 검색 엔진인 너치(Nutch)의 개발 주도
: 실용성 있는 검색엔진 구현에 어려움
• 구글의 분산파일시스템에 영감을 받아
너치 분산 파일 시스템 제작 (훗날의 HDFS)
• 구글이 발표한 대용량 데이터 처리 프레임워크
• 데이터 중심의 분산 계산 환경
: 너치 프로젝트에 도입
• 기존 너치의 한계의 10배 이상 데이터 처리
: 수십억 페이지 상당의 데이터 처리 가능
더그 커팅
출처:twitter.com/cutting
4치금방해에스대학교
```

### PDF 25쪽

[원본 PDF 25쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=25)

<details>
<summary>25쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 25쪽](materials/lecture-pages/lecture-13/page-025.jpg)

</details>

```text
빅데이터의 이해와 활용 13빅데이터 기술 1
2. 하둡
하둡의 역사
- NDFS+맵리듀스 너치 프로젝트에서 독립
• 검색엔진을 뛰어넘어 많은 분야에서 다양하게
사용될 수 있음 발견
: 독립 후 아들의 장난감 이름을 따 "하둡"으로 명명
• 당시 구글의 경쟁사 야후의 지원을 받아 급성장
: 62초만에 1TB 데이터 정렬 성공 (2009)
2013/6 기준 4만여대의 컴퓨터에서 사용
• 페이스북: 2012년 말경 100PB 클러스터
hadogp
+ 힘큐방송)
©2014 Apache Software Foundation
```

### PDF 26쪽

[원본 PDF 26쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=26)

<details>
<summary>26쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 26쪽](materials/lecture-pages/lecture-13/page-026.jpg)

</details>

```text
빅데이터의 이해와 활용 13
) 빅데이터 기술 1
2. 하둡
하둡의 3대 구성 요소
얀
(ARN)
클러스터 매니저
HDFS 접근 등
하둡분산파일시스템
(HDFS)
하둡 맵리듀스
(MapReduce)
빅데이터를 다수의
컴퓨터에 분산 저장
HDFS에 저장된
빅데이터를 병렬 처리
확장성, 신뢰성, 단순성 빅데이터 분석의 핵심
프로그래밍 모델
4함큼방송동산대
학교
```

### PDF 27쪽

[원본 PDF 27쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=27)

<details>
<summary>27쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 27쪽](materials/lecture-pages/lecture-13/page-027.jpg)

</details>

```text
빅데이터의 이해와 활용 13빅데이터 기술 1
2. 하둡
• 하둡 분산 파일 시스템 (HDFS)
• 큰 데이터를 한번에 빠르게 가져올 수 있도록 설계
: 한 블록의 크기가 크게 설정됨
•데이터의 일괄 처리에 최적화
: 수집된 데이터를 수정할 필요가 없음
```

### PDF 28쪽

[원본 PDF 28쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=28)

<details>
<summary>28쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 28쪽](materials/lecture-pages/lecture-13/page-028.jpg)

</details>

```text
빅데이터의 이해와 활용 13빅데이터 기술 1
2. 하둡
하둡 맵리듀스
- HDFS 상에서 동작하는 데이터 분석 프레임워크
• 데이터 중심 프로그래밍 모형
: 작업 분할, 스케줄링, 네트워크 구성 등의 플랫폼 차원 단순화
• 프로그래머는 맵과 리듀스 함수만을 작성
: 데이터노드에서 실행
(데이터 전송 최소화 - 일괄처리)
나 하금방해해상대학교
```

### PDF 29쪽

[원본 PDF 29쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=29)

<details>
<summary>29쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 29쪽](materials/lecture-pages/lecture-13/page-029.jpg)

</details>

```text
빅데이터의 이해와 활용 13빅데이터 기술 1
2. 하둡
맵리듀스 프로그래밍 모형
• 맵 함수
: 입력의 <키, 값~을 새로운 <키, 값으로 변환
• 리듀스 함수
: 시스템이 수집한 <키, (값1,값2, )>을
다시 <키,값~으로 변환하여 HDFS에 저장
• 중간 과정은 하둡 시스템이 해결
```

### PDF 30쪽

[원본 PDF 30쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=30)

<details>
<summary>30쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 30쪽](materials/lecture-pages/lecture-13/page-030.jpg)

</details>

```text
빅데이터의 이해와 활용 13빅데이터 기술 1
2. 하둡
맵리듀스 예제
- 여러 개의 문서에 등장하는 단어의 개수 세기
• 맵: <단어1, 12, 단어2, 13,•
• (중간과정: <단어1, (1,1,1,90)),
리듀스: <단어1, 1+1+1+…·>,
4 힘큐방송동심!
```

### PDF 31쪽

[원본 PDF 31쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=31)

<details>
<summary>31쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 31쪽](materials/lecture-pages/lecture-13/page-031.jpg)

</details>

```text
빅데이터의 이해와 활용
13
빅데이터 기술 1
2. 하둡
입력(input)
(HDFS)
맵리듀스 예제
"Hello World
Bye World”
맵(map)
섞기와 정렬
(shufle
and sort)
"Hello
Hadoop Bye
Hadoop"
"Hello
R Hello
MapReduce"
Map
〈hello. 1》, (world. 1>.
〈bye, 1>. (world, 1>
Map
〈nell0, 17, 《hadoop, 17,
〈bye, 1>, 〈hadoop, 1>
Map
〈hello, 1>, (T, 1>,
〈hello, 1>,
〈mapreduce, 1>
Combine
〈key,
list(values)〉
〈hello, 2),
. (T, 1>,
〈mapreduce, 1>
[그림9-3] 맵리듀스를 이용한 단어 개수 세기
출처: 박정혁• 강다현 •원중호(2013)
리듀스
(reduce)
〈world, (1, 1)》.
〈bye. (1, 1》.
〈hadoop, (1, 1)〉
Reduce
〈hello. (1, 1, 2》.
(f, 1>,
〈mapreudce, 1>
Reduce
위학교
출력(output)
(HDFS)
world 2
bye 2
hadoop 2
hello 4
1
mapreduce 2
```

### PDF 32쪽

[원본 PDF 32쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=32)

<details>
<summary>32쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 32쪽](materials/lecture-pages/lecture-13/page-032.jpg)

</details>

```text
빅데이터의 이해와 활용01빅데이터의 개요
교과서 같이 읽기
교재 254p.P
위의 예에서 문서의 수가 10억 개이고 문서 하나의 평균 크기가 1MB라고 하
자. 이때 전체 용량은 약 1PB가 된다. 이 정도 크기의 데이터를 하나의 하드디스
크에 저장하기 어렵다. 만약 이 데이터를 컴퓨터의 하나의 하드디스크에 저장한
다고 하자. 이때 한 대의 컴퓨터에서 이 데이터를 순차 처리한다면 컴퓨터의 성능
이 아무리 좋다고 하더라도 그 수행 시간이 상상을 초월할 것이다. 같은 처리량을
가진 컴퓨터 1,000대로 분산 처리한다면 그 시간은 1/1,000로 줄 것이다. 물론 이
수치는 컴퓨터 사이에서 분산된 자료에 대한 정보 교환 등에 걸리는 시간(오버헤
드)을 무시한 수치이다. 분산 처리에서 오버헤드를 줄이는 것도 중요한데 맵리듀
스는 노드 간 데이터를 보내는 대신 계산 코드를 데이터 있는 곳으로 보내서 처리
학교
```

### PDF 33쪽

[원본 PDF 33쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=33)

<details>
<summary>33쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 33쪽](materials/lecture-pages/lecture-13/page-033.jpg)

</details>

```text
빅데이터의
이해와 활용
3) 스파크
1111--------------
```

### PDF 34쪽

[원본 PDF 34쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=34)

<details>
<summary>34쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 34쪽](materials/lecture-pages/lecture-13/page-034.jpg)

</details>

```text
빅데이터의 이해와 활용 13 빅데이터 기술 1
3. 스파크
하둡의 한계
• 맵리듀스의 반복 적용:
분산된 디스크에 반복해서 입출력 - 많은 시간 소요
- 예) 로지스틱 회귀모형 적합: IRLS (iterative re-weighted least squares)
- 반복적으로 선형회귀모형 추정
• 각각의 반복은 맵리듀스로 수행할 수 있지만 디스크 입출력 증가로 인해
시간이 많이 소요
• 장점 : 대용량 데이터의 배치(batch) 처리
• 단점 : 실시간 생성되는 데이터 처리시 비효율적
4치금방해에스대학교
```

### PDF 35쪽

[원본 PDF 35쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=35)

<details>
<summary>35쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 35쪽](materials/lecture-pages/lecture-13/page-035.jpg)

</details>

```text
빅데이터의 이해와 활용 13빅데이터 기술 1
3. 스파크
아파치 스파크
• 디스크 대신 메모리를 이용하여 하둡의 한계를 극복-
복구가능한 분산 데이터셋(RDD)
• 메모리 기반으로 맵리듀스를 일반화
• 하둡 맵리듀스에서 효율적이지 못했던 실시간 질의와
기계학습의 적용 등에서 10~100배 성능 향상
• 확장성 : 노드 추가, HDFS, 카산드라, HBase, S3 등의
데이터 활용 가능
배치 작업, 스트리밍, 사용자 상호작용 등의 작업들을
하나의 엔진에서 수행
• 다양한 분산 작업들을 손쉽게 조합할 수 있다.
```

### PDF 36쪽

[원본 PDF 36쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=36)

<details>
<summary>36쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 36쪽](materials/lecture-pages/lecture-13/page-036.jpg)

</details>

```text
빅데이터의 이해와 활용 13빅데이터 기술 1
3. 스파크
스파크의 구성
• 스칼라(Scala) 언어로 작성: 자바 가상 머신에서 사용할 수
있는 함수형 프로그래밍 언어
• 코어: RDD, 분산작업처리, 메모리 관리, 결함 복구,
저장시스템과의 상호작용
• 스칼라, 파이선, 자바, SQL, R 등에 접근 가능
• 라이브러리: 스파크 SQL, 스파크 스트리밍, Mib, GraphX
클러스터 매니저: 얀 등에서 작동 가능
```

### PDF 37쪽

[원본 PDF 37쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=37)

<details>
<summary>37쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 37쪽](materials/lecture-pages/lecture-13/page-037.jpg)

</details>

```text
빅데이터의 이해와 활용
13
빅데이터 기술 1
• 정리하기
• 빅데이터로부터 통찰을 얻으려면 하나의 컴퓨터와 정형데이터
기반 데이터베이스로는 저장•처리•분석하기 어려움
• 빅데이터를 저장•처리•분석하기 위해서는 분산 데이터 처리
인프라와 관련된 플랫폼을 구축해야 함
• 분산컴퓨팅: 클라우드 컴퓨팅과 분산 빅데이터 분석
• 하둡: HDFS와 맵리듀스
• 스파크: RDD로 하둡의 한계를 극복
```

### PDF 38쪽

[원본 PDF 38쪽 열기](materials/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98%EC%9D%B4%ED%95%B4%EC%99%80%ED%99%9C%EC%9A%A9_13%EA%B0%95_%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B8%B0%EC%88%A01.pdf#page=38)

<details>
<summary>38쪽 원본 이미지</summary>

![빅데이터의이해와활용 13강 PDF 38쪽](materials/lecture-pages/lecture-13/page-038.jpg)

</details>

```text
강
14
다음시간 안내
빅데이터 기술 Z
수고하셨습니다!
한국방송동신대학
versity)
```
