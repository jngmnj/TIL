# 10강. 클라우드 아키텍처 1

- 과목: 클라우드컴퓨팅
- 원본: [강의 PDF](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf) · 19쪽
- 작성 방식: PDF 기반 핵심 정리 + 전체 페이지 변환

## 핵심 정리

리소스 풀링은 추상화된 자원을 모아 두고 필요에 따라 할당·회수하는 방식이다. 유휴 자원을 다른 작업에 재사용할 수 있다.

강의는 자원의 할당·런타임·반환을 추적하여 과금 정보와 가용 자원 정보를 얻는다고 설명한다.

## 복습 질문

1. 작업이 끝난 자원을 공용 집합으로 반환해 다른 서비스에 재할당하는 방식은?
2. 다음 설명은 옳은가? 리소스 사용 시간과 양을 모니터링한 기록은 사용량 기반 과금의 근거로 활용할 수 있다.

<details>
<summary>정답과 해설</summary>

1. **리소스 풀링** 리소스 풀링은 추상화된 자원을 모아 두고 필요에 따라 할당·회수하는 방식이다. 유휴 자원을 다른 작업에 재사용할 수 있다.
2. **O** 강의는 자원의 할당·런타임·반환을 추적하여 과금 정보와 가용 자원 정보를 얻는다고 설명한다.

</details>

## PDF 전체 강의 내용

아래는 원본의 모든 페이지를 순서대로 옮긴 자료입니다. 페이지별 이미지는 수식·도표·코드의 배치를 보존합니다. 변환 텍스트는 PDF 텍스트 추출 결과로 수식·표의 배치나 읽기 순서가 달라질 수 있습니다. 정확한 표기와 시각 정보는 각 페이지 이미지 또는 PDF를 확인하세요.

원본 PDF와 페이지 이미지는 `materials/` 아래에 있어 Git 추적에서 제외됩니다.

### PDF 1쪽

[원본 PDF 1쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=1)

<details>
<summary>1쪽 원본 이미지</summary>

![클라우드컴퓨팅 10강 PDF 1쪽](materials/lecture-pages/lecture-10/page-001.jpg)

</details>

```text
10   클라우드컴퓨팅
클라우드 아키텍처 1
```

### PDF 2쪽

[원본 PDF 2쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=2)

<details>
<summary>2쪽 원본 이미지</summary>

![클라우드컴퓨팅 10강 PDF 2쪽](materials/lecture-pages/lecture-10/page-002.jpg)

</details>

```text
학습목차


  1 클라우드 아키텍처의 이해

 2 리소스 풀링과 로드 밸런싱

 3   [실습] 부하 분산 장치 만들기
```

### PDF 3쪽

[원본 PDF 3쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=3)

<details>
<summary>3쪽 원본 이미지</summary>

![클라우드컴퓨팅 10강 PDF 3쪽](materials/lecture-pages/lecture-10/page-003.jpg)

</details>

```text
01

클라우드 아키텍처의 이해
```

### PDF 4쪽

[원본 PDF 4쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=4)

<details>
<summary>4쪽 원본 이미지</summary>

![클라우드컴퓨팅 10강 PDF 4쪽](materials/lecture-pages/lecture-10/page-004.jpg)

</details>

```text
클라우드 컴퓨팅 10 클라우드 아키텍처1
클라우드아키텍처의이해

 클라우드 아키텍처(cloud architecture)
  클라우드 기반 서비스가 달성하려는 목적을 만족시키기
  위한 시스템 설계 방식
  사용자 증가나 리소스 장애가 발생해도 적절히 대응하여
  서비스 가용성을 유지·향상
  표준화와 기술 최적화를 통해 서비스의 안정성을 향상
 클라우드 아키텍팅(cloud architecting)
  서비스 대상과 요구사항, 리스크를 분석하여 리소스의
  배치와구성 방안을 설계하는 과정
  비즈니스 전략에 맞춘 초기 설계와 리스크 관리에 기반한
  지속적 개선
```

### PDF 5쪽

[원본 PDF 5쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=5)

<details>
<summary>5쪽 원본 이미지</summary>

![클라우드컴퓨팅 10강 PDF 5쪽](materials/lecture-pages/lecture-10/page-005.jpg)

</details>

```text
클라우드 컴퓨팅 10 클라우드 아키텍처1
클라우드아키텍처선행개념

 서비스 오케스트레이션
  복잡한 리소스와 워크플로를자동 배치·관리·조정 기술
  사람의 작업마다 직접 개입 없이 리소스와 작업 절차가
  일관되게 수행되도록 지원
 클라우드 서비스 관리
  경영 지원 : 리소스 과금, 감사 정책
  프로비저닝/구성
  ⚫리소스 생성·배치, 변경, 모니터링, SLA 관리
  이식성/상호 운영성
  ⚫타시스템으로의 데이터, 소프트웨어 이전
  ⚫2개 이상의 시스템 간의 원활한 정보교환
```

### PDF 6쪽

[원본 PDF 6쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=6)

<details>
<summary>6쪽 원본 이미지</summary>

![클라우드컴퓨팅 10강 PDF 6쪽](materials/lecture-pages/lecture-10/page-006.jpg)

</details>

```text
클라우드 컴퓨팅 10 클라우드 아키텍처1
클라우드아키텍처의목적

 클라우드 기반 서비스를 안정적으로 운영하기 위한 설계
  고가용성(HA: High Availability)을 달성
  ⚫서버와 네트워크, 프로그램 등의 시스템이 오랜 기간 동안
   지속적으로 정상 운영이 가능한 특성
  변화하는 요청 처리량에 맞추어 리소스 사용량을 조정할 수
  있도록 설계
 HA 확보 방안
  여러 지리적 위치에 따른 서비스 배치
  다중 애플리케이션 서버와 부하 분산
  데이터베이스 혹은 스토리지의 이중화
 리소스 풀링, 로드 밸런싱, 클라우드 버스팅 등의 기법 사용
```

### PDF 7쪽

[원본 PDF 7쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=7)

<details>
<summary>7쪽 원본 이미지</summary>

![클라우드컴퓨팅 10강 PDF 7쪽](materials/lecture-pages/lecture-10/page-007.jpg)

</details>

```text
02

리소스 풀링과 로드 밸런싱
```

### PDF 8쪽

[원본 PDF 8쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=8)

<details>
<summary>8쪽 원본 이미지</summary>

![클라우드컴퓨팅 10강 PDF 8쪽](materials/lecture-pages/lecture-10/page-008.jpg)

</details>

```text
클라우드 컴퓨팅 10 클라우드 아키텍처1
리소스풀과리소스풀링

 멀티테넌시 환경
  클라우드 환경에서 리소스는 특정 서비스에 영구적으로
  고정되지 않음
  수요 변화에 따라 여러 사용자와 서비스 사이에서 동적으로
  할당
 리소스 풀(resource pool)
  서버, 스토리지, 등의 리소스를 미리 추상화하여 모은 집합
  사용자 요청 시 즉시 사용할 수 있도록 준비된 리소스 그룹
 리소스 풀링(resource pooling)
  리소스 풀에서 필요 리소스를 할당·사용하고, 사용 후 반환
  요구량에 따라 동적 배치하여 신속한 확장과 탄력성을 지원
```

### PDF 9쪽

[원본 PDF 9쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=9)

<details>
<summary>9쪽 원본 이미지</summary>

![클라우드컴퓨팅 10강 PDF 9쪽](materials/lecture-pages/lecture-10/page-009.jpg)

</details>

```text
클라우드 컴퓨팅 10 클라우드 아키텍처1
리소스풀링의특징

 서비스가 운영되는 환경과 네트워크상으로 가까운 IDC
 계층에 배치
  리소스 할당 준비 시간과 확장 과정의 지연을 최소화
 리소스 풀의 특징
  구체적인 물리적 위치는 사용자에게 직접 드러나지 않음
  서비스와 애플리케이션이 즉시 사용할 수 있도록 추상화
  필요할 때 할당되고 사용 후 해제되어 다시 풀로 반환
 계층적 구성
  가까운 위치의 리소스를 먼저 활용하여 응답 지연을 줄임
  작업 종료 후 추가 리소스를 자동으로 회수하여 유휴 자원의
  낭비 최소화
```

### PDF 10쪽

[원본 PDF 10쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=10)

<details>
<summary>10쪽 원본 이미지</summary>

![클라우드컴퓨팅 10강 PDF 10쪽](materials/lecture-pages/lecture-10/page-010.jpg)

</details>

```text
클라우드 컴퓨팅 10 클라우드 아키텍처1
리소스풀의구조화의예
```

### PDF 11쪽

[원본 PDF 11쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=11)

<details>
<summary>11쪽 원본 이미지</summary>

![클라우드컴퓨팅 10강 PDF 11쪽](materials/lecture-pages/lecture-10/page-011.jpg)

</details>

```text
클라우드 컴퓨팅 10 클라우드 아키텍처1
그룹풀(group pool)

 리소스 유형별로 구성된 여러 개의 리소스 풀을 상위에서
 하나의 큰 풀로 묶은 구조
  여러 리소스 풀을 계층적으로 통제하여 대규모
  클라우드 환경을 효과적으로 관리
 그룹 풀의 이점
  유연한 계층적 구성
  리소스 풀 간 분리와 리소스 풀
  내부의 공유
  액세스 제어와 관리 권한 위임
  리소스를 개별 하드웨어에서
  분리하여 관리
```

### PDF 12쪽

[원본 PDF 12쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=12)

<details>
<summary>12쪽 원본 이미지</summary>

![클라우드컴퓨팅 10강 PDF 12쪽](materials/lecture-pages/lecture-10/page-012.jpg)

</details>

```text
클라우드 컴퓨팅 10 클라우드 아키텍처1
리소스풀모니터링

 사용량 모니터링
  어떤 리소스가 언제, 어느 사용자에게 할당되었는지를 기록
  리소스의 사용 준비부터 종료까지의 런타임을 추적
 과금 정보 생성
  사용한 리소스의 시간과 양을 기준으로 비용 산출
  Pay as you go 형태로 지불하는 클라우드 서비스의
  과금 근거 제공
 가용성 확인
  리소스 풀에 사용 가능한 잔여 리소스 확인
  필요한 시점에 리소스를 신속하게 공급할 수 있도록 지원
```

### PDF 13쪽

[원본 PDF 13쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=13)

<details>
<summary>13쪽 원본 이미지</summary>

![클라우드컴퓨팅 10강 PDF 13쪽](materials/lecture-pages/lecture-10/page-013.jpg)

</details>

```text
클라우드 컴퓨팅 10 클라우드 아키텍처1
로드밸런싱(load balancing)의이해

 사용 가능한 서버가 여러 대일 때 사용자의 요청을 여러
 서버로분산하는 기술
 갑작스러운 이용자의 증가 등으로 운용중인 서버나
 시스템의 용량과 성능을 확장/축소
 스케일링(scaling)
```

### PDF 14쪽

[원본 PDF 14쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=14)

<details>
<summary>14쪽 원본 이미지</summary>

![클라우드컴퓨팅 10강 PDF 14쪽](materials/lecture-pages/lecture-10/page-014.jpg)

</details>

```text
클라우드 컴퓨팅 10 클라우드 아키텍처1
스케일링의이해

 사용량 요구에 따라 시스템의 처리 능력을 탄력적으로
 늘리거나 줄이는 것(리소스 풀: 할당 또는 반환)

    수직 스케일링     구분     수평 스케일링
 ▪CPU, RAM 추가 등으로      ▪하나의 장비에서 처리하던 일
 하드웨어 사양을 교체        을 여러 장비에 나누어 처리
 ✓스케일 업/스케일 다운  확장성 ✓스케일 아웃/스케일 인
 ▪수직확장이며, 성능 확장에     ▪수평확장이며, 지속적 확장
 한계가 있음            가능
 ▪성능증가에 따른 비용증가폭    ▪비교적 저렴한 서버 사용으로
               비용
 이 큼               비용 부담이 적음
                     ▪읽기·쓰기가 여러 대의
 ▪한 대의 서버에 부하가 집중     서버에 분산되어 처리
               장애
 되어 장애 영향도가 큼        ▪장애 시 전면 장애의 가능성
                   이 적음
```

### PDF 15쪽

[원본 PDF 15쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=15)

<details>
<summary>15쪽 원본 이미지</summary>

![클라우드컴퓨팅 10강 PDF 15쪽](materials/lecture-pages/lecture-10/page-015.jpg)

</details>

```text
클라우드 컴퓨팅 10 클라우드 아키텍처1
로드밸런싱의역할

 클라이언트와 백엔드 서버 사이에 위치하고 서버의 부하
 상태를 고려하여 요청을 처리할 적절한 서버를 선택
 로드 밸런싱의 효과
  단일 서버보다 높은 전체 처리량 확보
  특정 서버의 과부하를 방지하고 서비스 가용성을 향상
```

### PDF 16쪽

[원본 PDF 16쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=16)

<details>
<summary>16쪽 원본 이미지</summary>

![클라우드컴퓨팅 10강 PDF 16쪽](materials/lecture-pages/lecture-10/page-016.jpg)

</details>

```text
클라우드 컴퓨팅 10 클라우드 아키텍처1
소프트웨어로드밸런싱방식

 별도의 전용 네트워크 장비 없이 서버에 소프트웨어
 방식의 로드 밸런싱 기능을 구성
```

### PDF 17쪽

[원본 PDF 17쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=17)

<details>
<summary>17쪽 원본 이미지</summary>

![클라우드컴퓨팅 10강 PDF 17쪽](materials/lecture-pages/lecture-10/page-017.jpg)

</details>

```text
03

  실습하기
부하 분산 장치 만들기
```

### PDF 18쪽

[원본 PDF 18쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=18)

<details>
<summary>18쪽 원본 이미지</summary>

![클라우드컴퓨팅 10강 PDF 18쪽](materials/lecture-pages/lecture-10/page-018.jpg)

</details>

```text
정리하기

 클라우드 아키텍처는 서비스 목적을 만족시키면서 사용자 증가나 리소스
 장애에도 서비스 가용성을 유지하기 위한 설계 방식이다.
 클라우드 아키텍팅은 서비스 요구사항과 리스크를 분석하여 리소스의
 배치와 구성 방안을 설계하고 지속적으로 개선하는 과정이다.
 서비스 오케스트레이션은 클라우드 리소스와 워크플로의 배치·관리·
 조정을 자동화하는 기술이다.
 리소스 풀링은 추상화된 리소스를 필요할 때 할당하여 사용하고, 사용이
 끝나면 다시 반환하는 과정이다.
 그룹 풀은 여러 리소스 풀을 계층적으로 묶어 액세스 제어, 권한 위임 및
 통합 관리를 지원한다.
 수직 스케일링은 장비의 사양을 변경하고, 수평 스케일링은 서버를
 추가하거나 반환하여 처리 능력을 조정한다.
 로드 밸런싱은 사용자의 요청을 여러 서버에 분산하여 처리량과 서비스
 가용성을 향상한다.
```

### PDF 19쪽

[원본 PDF 19쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_10%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=19)

<details>
<summary>19쪽 원본 이미지</summary>

![클라우드컴퓨팅 10강 PDF 19쪽](materials/lecture-pages/lecture-10/page-019.jpg)

</details>

```text
클라우드컴퓨팅
  11           다음시간 안내
클라우드 아키텍처2
```
