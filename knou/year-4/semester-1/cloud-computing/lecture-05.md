# 5강. 클라우드 컴퓨팅의 특징

- 과목: 클라우드컴퓨팅
- 원본: [강의 PDF](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf) · 14쪽
- 작성 방식: PDF 기반 핵심 정리 + 전체 페이지 변환

## 핵심 정리

사용자가 필요한 시점에 자원을 직접 요청·구성하는 것이 온디맨드 셀프서비스다.

공유한다는 것과 데이터·접근권한까지 모두 같다는 것은 다르다. 리소스 풀링과 논리적 격리를 함께 이해해야 한다.

## 복습 질문

1. CSP 담당자와 일일이 협의하지 않고 관리 포털에서 필요한 자원을 요청하는 특성은?
2. 다음 설명은 옳은가? 멀티테넌시에서는 여러 테넌트가 물리 인프라를 공유하더라도 각 사용 영역을 논리적으로 분리할 수 있다.

<details>
<summary>정답과 해설</summary>

1. **온디맨드 셀프서비스** 사용자가 필요한 시점에 자원을 직접 요청·구성하는 것이 온디맨드 셀프서비스다.
2. **O** 공유한다는 것과 데이터·접근권한까지 모두 같다는 것은 다르다. 리소스 풀링과 논리적 격리를 함께 이해해야 한다.

</details>

## PDF 전체 강의 내용

아래는 원본의 모든 페이지를 순서대로 옮긴 자료입니다. 페이지별 이미지는 수식·도표·코드의 배치를 보존합니다. 변환 텍스트는 PDF 텍스트 추출 결과로 수식·표의 배치나 읽기 순서가 달라질 수 있습니다. 정확한 표기와 시각 정보는 각 페이지 이미지 또는 PDF를 확인하세요.

원본 PDF와 페이지 이미지는 `materials/` 아래에 있어 Git 추적에서 제외됩니다.

### PDF 1쪽

[원본 PDF 1쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=1)

<details>
<summary>1쪽 원본 이미지</summary>

![클라우드컴퓨팅 5강 PDF 1쪽](materials/lecture-pages/lecture-05/page-001.jpg)

</details>

```text
05  클라우드컴퓨팅
클라우드 컴퓨팅의
특징
```

### PDF 2쪽

[원본 PDF 2쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=2)

<details>
<summary>2쪽 원본 이미지</summary>

![클라우드컴퓨팅 5강 PDF 2쪽](materials/lecture-pages/lecture-05/page-002.jpg)

</details>

```text
학습목차


  1 클라우드 컴퓨팅의 본질적 특성

 2   [실습] 데이터베이스 서버 생성
```

### PDF 3쪽

[원본 PDF 3쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=3)

<details>
<summary>3쪽 원본 이미지</summary>

![클라우드컴퓨팅 5강 PDF 3쪽](materials/lecture-pages/lecture-05/page-003.jpg)

</details>

```text
01

클라우드 컴퓨팅의 본질적 특성
```

### PDF 4쪽

[원본 PDF 4쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=4)

<details>
<summary>4쪽 원본 이미지</summary>

![클라우드컴퓨팅 5강 PDF 4쪽](materials/lecture-pages/lecture-05/page-004.jpg)

</details>

```text
클라우드 컴퓨팅 05 클라우드 컴퓨팅의 특징
NIST(미국국립표준기술연구소)의클라우드컴퓨팅정의

 2011년 「The NIST Definition of Cloud
 Computing」을 통해 대표적인 정의를 제시
  5가지 본질적 특성, 3가지 서비스 모델, 4가지 배포 모델을 제시
```

### PDF 5쪽

[원본 PDF 5쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=5)

<details>
<summary>5쪽 원본 이미지</summary>

![클라우드컴퓨팅 5강 PDF 5쪽](materials/lecture-pages/lecture-05/page-005.jpg)

</details>

```text
클라우드 컴퓨팅 05 클라우드 컴퓨팅의 특징
온디맨드셀프서비스(On-Demand Self-Service)

 사용자가 필요한리소스를 필요한 시점에 직접 요청
 CSP 담당자와 복잡한 협의나 의사소통 없이 이용 가능
 클라우드 관리 포털을 통해 리소스를 신속하게 생성·구성
  요청한 리소스를 즉시 할당 받아 시스템 구축에 활용





온프레미스 시스템의 리소스 조달  클라우드 관리 포탈을 통한 리소스 조달
```

### PDF 6쪽

[원본 PDF 6쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=6)

<details>
<summary>6쪽 원본 이미지</summary>

![클라우드컴퓨팅 5강 PDF 6쪽](materials/lecture-pages/lecture-05/page-006.jpg)

</details>

```text
클라우드 컴퓨팅 05 클라우드 컴퓨팅의 특징
광범위네트워크액세스

 클라우드 리소스는 네트워크를 통해 원격으로 이용
  표준화된 네트워크 접근 방식을 통해 서비스를 제공
  클라이언트-서버 구조를 기반으로 동작





               서비스 요청

               서비스 응답




      클라이언트            서버
```

### PDF 7쪽

[원본 PDF 7쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=7)

<details>
<summary>7쪽 원본 이미지</summary>

![클라우드컴퓨팅 5강 PDF 7쪽](materials/lecture-pages/lecture-05/page-007.jpg)

</details>

```text
클라우드 컴퓨팅 05 클라우드 컴퓨팅의 특징
광범위네트워크액세스

 기종이나 운영체제와 관계없이 웹 인터페이스 등을 통해
 모바일·태블릿·노트북·PC 등 다양한 기기로 서비스에
 접근
  팻 클라이언트: 자체 정보처리 기능이 풍부한 단말
  씬 클라이언트: 서버의 처리 기능에 크게 의존하는 단말
 클라이언트의구분없이다양한 유형의 컴퓨팅 리소스를
 모두 광범위 네트워크에 접속하여 서비스를 이용
```

### PDF 8쪽

[원본 PDF 8쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=8)

<details>
<summary>8쪽 원본 이미지</summary>

![클라우드컴퓨팅 5강 PDF 8쪽](materials/lecture-pages/lecture-05/page-008.jpg)

</details>

```text
클라우드 컴퓨팅 05 클라우드 컴퓨팅의 특징
리소스풀링

 멀티테넌트(Multi-Tenant) 모델을 기반으로 구성
  하나의 서비스와 물리 인프라를 여러 테넌트가 공동 이용
  ⚫테넌트: 공통된 접근 권한을 공유하는 사용자 그룹
  여러 테넌트가 리소스를 공유, 각 사용 영역은 논리적 분리
```

### PDF 9쪽

[원본 PDF 9쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=9)

<details>
<summary>9쪽 원본 이미지</summary>

![클라우드컴퓨팅 5강 PDF 9쪽](materials/lecture-pages/lecture-05/page-009.jpg)

</details>

```text
클라우드 컴퓨팅 05 클라우드 컴퓨팅의 특징
리소스풀링

 CPU·메모리·스토 리지·네트워크 대역폭 등의 추상화된
 리소스를 공유 리소스 풀에서 통합 관리
 리소스는 특정 사용자의 지속적 소유 또는 점유가 불가
  사용자의 요청에 따라 필요한 리소스를 동적으로 할당
  사용이 끝난 리소스는 다시 풀로 반환
 사용자는 리소스의 물리적 위치와 규모를 알 필요가 없음
  추상화된 리소스를 서비스 형태로 이용하는 위치 독립성을
  제공
 통합된 리소스를 활용, 적은 인프라로 더 많은 작업 처리
  유휴 리소스를 다른 사용자와 서비스에 재할당하여
  활용률을 향상
```

### PDF 10쪽

[원본 PDF 10쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=10)

<details>
<summary>10쪽 원본 이미지</summary>

![클라우드컴퓨팅 5강 PDF 10쪽](materials/lecture-pages/lecture-05/page-010.jpg)

</details>

```text
클라우드 컴퓨팅 05 클라우드 컴퓨팅의 특징
신속한탄력성

 요구량에 따라 리소스를 자동으로 확장하거나 축소
  온프레미스는 증설에 장비 조달과 설치 과정이 필요하고
  증설 리소스는 수요 감소 후 잉여 리소스가 될 수 있음
  클라우드는 몇 분 이내의 작업으로 필요한 규모를 조정
 추가로 사용한 리소스에 대한 비용만 부담
  가용 리소스와 요금 측면에서 모두 탄력성을 확보

   요구량
```

### PDF 11쪽

[원본 PDF 11쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=11)

<details>
<summary>11쪽 원본 이미지</summary>

![클라우드컴퓨팅 5강 PDF 11쪽](materials/lecture-pages/lecture-05/page-011.jpg)

</details>

```text
클라우드 컴퓨팅 05 클라우드 컴퓨팅의 특징
서비스사용량측정
 스토리지·CPU·네트워크 대역폭 등의 사용량을 미터링
  사용량을 기반으로 서비스 비용을 산정
 측정 결과를 모니터링·제어하고 사용자에게 보고
  CSP와 사용자에게 리소스 사용 현황의 투명성을 제공
  정확한 측정으로 사용자에게 신뢰 형성
```

### PDF 12쪽

[원본 PDF 12쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=12)

<details>
<summary>12쪽 원본 이미지</summary>

![클라우드컴퓨팅 5강 PDF 12쪽](materials/lecture-pages/lecture-05/page-012.jpg)

</details>

```text
02

   실습하기
데이터베이스 서버 생성
```

### PDF 13쪽

[원본 PDF 13쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=13)

<details>
<summary>13쪽 원본 이미지</summary>

![클라우드컴퓨팅 5강 PDF 13쪽](materials/lecture-pages/lecture-05/page-013.jpg)

</details>

```text
정리하기

 클라우드 컴퓨팅은 네트워크·서버·저장장치·애플리케이션 등 공유된
 리소스 풀에 필요할 때 접근하는 모델로 다섯 가지의 주요 특성을 갖는다.
 온디맨드 셀프서비스는 사용자가 서비스 제공자의 직접적인 개입 없이
 필요한 리소스를 자동으로 확보하는 특성이다.
 광범위 네트워크 액세스는 다양한 단말이 표준화된 네트워크 방식을 통해
 클라우드 서비스에 접근하는 특성이다.
 리소스 풀링은 공유 풀의 물리·가상 리소스를 여러 사용자에게 동적으로
 할당하고 사용 후 다시 회수하는 특성이다.
 신속한 탄력성은 서비스 요구량의 변화에 따라 리소스를 신속하게
 확장하거나 축소하는 특성이다.
 서비스 사용량 측정은 리소스 이용량을 측정·제어·보고하여 투명한
 관리와 사용량 기반 과금을 지원하는 특성이다.
```

### PDF 14쪽

[원본 PDF 14쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_05%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=14)

<details>
<summary>14쪽 원본 이미지</summary>

![클라우드컴퓨팅 5강 PDF 14쪽](materials/lecture-pages/lecture-05/page-014.jpg)

</details>

```text
클라우드컴퓨팅
 06           다음시간 안내
클라우드 이용 모델
```
