# 7강. 서버 가상화

- 과목: 클라우드컴퓨팅
- 원본: [강의 PDF](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf) · 22쪽
- 작성 방식: PDF 기반 핵심 정리 + 전체 페이지 변환

## 핵심 정리

하이퍼바이저는 물리 리소스를 추상화하고 여러 VM의 접근을 중재한다. VM은 독립된 컴퓨터처럼 보이는 논리적 실행 환경이다.

파티셔닝·캡슐화·격리·하드웨어 독립화의 역할을 구분한다. 격리를 모든 종류의 공격을 절대 막는다는 의미로 확대하지 않는다.

## 복습 질문

1. 하나의 물리 서버에서 서로 다른 OS를 가진 VM들이 동작할 때 하드웨어 접근을 중재하는 것은?
2. 다음 설명은 옳은가? 가상화의 격리는 한 실행 환경의 장애나 보안 문제가 다른 환경으로 퍼지는 것을 제한하는 역할이다.

<details>
<summary>정답과 해설</summary>

1. **하이퍼바이저** 하이퍼바이저는 물리 리소스를 추상화하고 여러 VM의 접근을 중재한다. VM은 독립된 컴퓨터처럼 보이는 논리적 실행 환경이다.
2. **O** 파티셔닝·캡슐화·격리·하드웨어 독립화의 역할을 구분한다. 격리를 모든 종류의 공격을 절대 막는다는 의미로 확대하지 않는다.

</details>

## PDF 전체 강의 내용

아래는 원본의 모든 페이지를 순서대로 옮긴 자료입니다. 페이지별 이미지는 수식·도표·코드의 배치를 보존합니다. 변환 텍스트는 PDF 텍스트 추출 결과로 수식·표의 배치나 읽기 순서가 달라질 수 있습니다. 정확한 표기와 시각 정보는 각 페이지 이미지 또는 PDF를 확인하세요.

원본 PDF와 페이지 이미지는 `materials/` 아래에 있어 Git 추적에서 제외됩니다.

### PDF 1쪽

[원본 PDF 1쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=1)

<details>
<summary>1쪽 원본 이미지</summary>

![클라우드컴퓨팅 7강 PDF 1쪽](materials/lecture-pages/lecture-07/page-001.jpg)

</details>

```text
07  클라우드컴퓨팅
서버 가상화
```

### PDF 2쪽

[원본 PDF 2쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=2)

<details>
<summary>2쪽 원본 이미지</summary>

![클라우드컴퓨팅 7강 PDF 2쪽](materials/lecture-pages/lecture-07/page-002.jpg)

</details>

```text
학습목차


  1 가상화 기술의 이해

 2 서버 가상화 기술

 3   [실습] 쇼핑몰 사이트생성
```

### PDF 3쪽

[원본 PDF 3쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=3)

<details>
<summary>3쪽 원본 이미지</summary>

![클라우드컴퓨팅 7강 PDF 3쪽](materials/lecture-pages/lecture-07/page-003.jpg)

</details>

```text
01

가상화 기술의 이해
```

### PDF 4쪽

[원본 PDF 4쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=4)

<details>
<summary>4쪽 원본 이미지</summary>

![클라우드컴퓨팅 7강 PDF 4쪽](materials/lecture-pages/lecture-07/page-004.jpg)

</details>

```text
클라우드 컴퓨팅 07 서버 가상화
클라우드기술의계층구조
```

### PDF 5쪽

[원본 PDF 5쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=5)

<details>
<summary>5쪽 원본 이미지</summary>

![클라우드컴퓨팅 7강 PDF 5쪽](materials/lecture-pages/lecture-07/page-005.jpg)

</details>

```text
클라우드 컴퓨팅 07 서버 가상화
가상화기술개요

 물리적 리소스를 논리적 리소스로 변환하는 기술
  하나의 물리 리소스를 여러 논리 리소스로 분할하고 독립된
  실행 환경을 구성
  여러 물리 리소스를 하나의 논리적 풀로 통합하고 하나의
  서비스 기반처럼 활용
 클라우드 인프라의 핵심 기반
  클라우드의 탄력성과 멀티테넌시를 가능하게 함
  리소스 이용률과 운영 유연성을 향상
 다른 하드웨어 구조를 소프트웨어로 모방하는
 에뮬레이션과는 구분
```

### PDF 6쪽

[원본 PDF 6쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=6)

<details>
<summary>6쪽 원본 이미지</summary>

![클라우드컴퓨팅 7강 PDF 6쪽](materials/lecture-pages/lecture-07/page-006.jpg)

</details>

```text
클라우드 컴퓨팅 07 서버 가상화
가상화계층과가상머신

 가상화 계층의 가상화 소프트웨어는 물리 리소스를
 추상화하고 배분하는 플랫폼 역할
  CPU·메모리·스토리지·네트워크를 정책에 따라 각 실행
  환경에 할당
  각 가상 머신의 하드웨어 접근을 중재하고 필요한 리소스를
  분배
 가상 머신(VM, Virtual Machine)
  VM은 독립된 컴퓨터처럼 동작하는 논리적 실행 환경
  하나의 물리 서버에서 서로 다른 OS 실행 가능
  가상화 소프트웨어가 제공하는 논리적 리소스를 전용
  리소스처럼 사용
```

### PDF 7쪽

[원본 PDF 7쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=7)

<details>
<summary>7쪽 원본 이미지</summary>

![클라우드컴퓨팅 7강 PDF 7쪽](materials/lecture-pages/lecture-07/page-007.jpg)

</details>

```text
클라우드 컴퓨팅 07 서버 가상화
가상머신의구조

 각 VM은 독립된 소프트웨어 실행 스택을 보유
  하이퍼바이저가 여러 VM의 하드웨어 접근을 중재
  VM은 실제 하드웨어를 직접 소유하지 않음
```

### PDF 8쪽

[원본 PDF 8쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=8)

<details>
<summary>8쪽 원본 이미지</summary>

![클라우드컴퓨팅 7강 PDF 8쪽](materials/lecture-pages/lecture-07/page-008.jpg)

</details>

```text
클라우드 컴퓨팅 07 서버 가상화
가상화기술의역할

 가상화 기술은 네 가지 특성을 제공
  파티셔닝: 하나의 물리 장비를 여러 실행 환경으로 나누고
  리소스를 분배
  캡슐화: H/W 제어에 요구되는 복잡한 기능을 감추고
  VM과 컨테이너를 이미지·설정 정보로 관리하여 복제·
  배포·백업·복구를 지원
  격리: 한 실행 환경의 장애·보안 문제가 다른 환경으로
  확산되지 않도록 분리
  H/W 독립화: 특정 물리 서버에 고정되지 않고 다른 서버로
  이전하거나 리소스 배치를 조정
```

### PDF 9쪽

[원본 PDF 9쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=9)

<details>
<summary>9쪽 원본 이미지</summary>

![클라우드컴퓨팅 7강 PDF 9쪽](materials/lecture-pages/lecture-07/page-009.jpg)

</details>

```text
02

서버 가상화 기술
```

### PDF 10쪽

[원본 PDF 10쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=10)

<details>
<summary>10쪽 원본 이미지</summary>

![클라우드컴퓨팅 7강 PDF 10쪽](materials/lecture-pages/lecture-07/page-010.jpg)

</details>

```text
클라우드 컴퓨팅 07 서버 가상화
서버가상화의이해

 1960년대부터 다수의 리소스 관리와 운영의 어려움을
 보완하기 위한 목적으로 연구 및 개발
  물리 서버의 리소스를 여러 독립된 실행 환경으로 구성
  여러 물리 서버를 하나의 논리적 서비스 기반으로 통합 가능
 클라우드 서비스의 신속한 프로비저닝과 탄력적 확장의
 기반 기술
 서버 가상화의 분류
  호스트 가상화 방식
  하이퍼바이저 가상화 방식
  컨테이너 방식
```

### PDF 11쪽

[원본 PDF 11쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=11)

<details>
<summary>11쪽 원본 이미지</summary>

![클라우드컴퓨팅 7강 PDF 11쪽](materials/lecture-pages/lecture-07/page-011.jpg)

</details>

```text
클라우드 컴퓨팅 07 서버 가상화
호스트가상화방식

 H/W에 설치된 호스트 OS 상에 가상화 S/W가 설치되고
 그 위에 S/W 실행을 위한 게스트 OS가 구동되는 방식
  호스트 OS: 실제 하드웨어를 직접 관리
  게스트 OS: VM에게
  소프트웨어 실행환경 제공
 호스트 OS와 게스트 OS의
 중복 오버헤드가 발생
 대표 호스트 가상화 S/W
  VMWare Workstation
   Parallels Desktop
   Oracle Virtual Box
```

### PDF 12쪽

[원본 PDF 12쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=12)

<details>
<summary>12쪽 원본 이미지</summary>

![클라우드컴퓨팅 7강 PDF 12쪽](materials/lecture-pages/lecture-07/page-012.jpg)

</details>

```text
클라우드 컴퓨팅 07 서버 가상화
호스트가상화의장단점

 호스트 가상화의 장점
  설치와 사용이 비교적 간편
  VM별 격리를 통해 여러 실습 환경을 동시에 운용
 호스트 가상화의 단점
  호스트 OS 장애나 성능의 영향 존재
  중복 운영체제와 긴 하드웨어 접근 경로로 오버헤드 발생
```

### PDF 13쪽

[원본 PDF 13쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=13)

<details>
<summary>13쪽 원본 이미지</summary>

![클라우드컴퓨팅 7강 PDF 13쪽](materials/lecture-pages/lecture-07/page-013.jpg)

</details>

```text
클라우드 컴퓨팅 07 서버 가상화
하이퍼바이저가상화방식

 호스트 OS 없이 H/W 위에 물리 리소스를 직접
 관리하는 하이퍼바이저를 설치
 호스트 가상화보다
 불필요한 오버헤드를 감소
  IDC와 클라우드 인프라에
  적합
 대표 하이퍼바이저
  VMware ESXi
   Microsoft Hyper-V
   Citrix XenServer
```

### PDF 14쪽

[원본 PDF 14쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=14)

<details>
<summary>14쪽 원본 이미지</summary>

![클라우드컴퓨팅 7강 PDF 14쪽](materials/lecture-pages/lecture-07/page-014.jpg)

</details>

```text
클라우드 컴퓨팅 07 서버 가상화
하이퍼바이저가상화방식분류

 전가상화(full-virtualization)
  H/W 전체를 가상화하여 게스트 OS를 수정하지 않고 실행
  하이퍼바이저가 게스트 OS의 하드웨어 접근을 중재
   ⚫Intel VT-x·AMD-V등 하드웨어 가상화 지원 기능을 활용
  병목현상으로 인한 성능 저하 발생
```

### PDF 15쪽

[원본 PDF 15쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=15)

<details>
<summary>15쪽 원본 이미지</summary>

![클라우드컴퓨팅 7강 PDF 15쪽](materials/lecture-pages/lecture-07/page-015.jpg)

</details>

```text
클라우드 컴퓨팅 07 서버 가상화
하이퍼바이저가상화방식분류

 반가상화(para-virtualization)
  게스트 OS 또는 장치 드라이버가 하이퍼바이저와 협력
  ⚫하이퍼콜을 통해 하드웨어 제어 요청을 직접 전달
  명령 번역을 줄여 네트워크와 스토리지 I/O 처리에 유리
  게스트 OS 커널 수정이 필요하여폐쇄형 OS에 적용 제한
```

### PDF 16쪽

[원본 PDF 16쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=16)

<details>
<summary>16쪽 원본 이미지</summary>

![클라우드컴퓨팅 7강 PDF 16쪽](materials/lecture-pages/lecture-07/page-016.jpg)

</details>

```text
클라우드 컴퓨팅 07 서버 가상화
컨테이너가상화방식

 컨테이너
  애플리케이션 동작에 필요한 라이브러리 및 종속 리소스를
  함께 패키지로 묶어 생성한 호스트 OS상의 논리적인 구역
 하드웨어 전체가 아니라 OS 수준에서 가상화
 컨테이너의 장점
  게스트 OS 별도 실행이없어
  VM보다 가볍고 시작 속도 빠름
  동일한 물리 리소스에서 더 많은
  실행 단위를 운용
 호스트 OS 커널을 공유하는
 제약이 존재
```

### PDF 17쪽

[원본 PDF 17쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=17)

<details>
<summary>17쪽 원본 이미지</summary>

![클라우드컴퓨팅 7강 PDF 17쪽](materials/lecture-pages/lecture-07/page-017.jpg)

</details>

```text
클라우드 컴퓨팅 07 서버 가상화
도커(Docker)

 이미지 빌드·배포·실행·네트워크·스토리지와 관리
 도구를 포함하는대표적 오픈소스 컨테이너 엔진
 반가상화보다 더 경량화된 방식을 사용하는 리눅스
 컨테이너를 기반으로 이미지 생성과 배포에 특화
```

### PDF 18쪽

[원본 PDF 18쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=18)

<details>
<summary>18쪽 원본 이미지</summary>

![클라우드컴퓨팅 7강 PDF 18쪽](materials/lecture-pages/lecture-07/page-018.jpg)

</details>

```text
클라우드 컴퓨팅 07 서버 가상화
Kubernetes와도커중심구조의한계

 컨테이너화된 애플리케이션의 배포, 확장, 관리를
 자동화하는 오픈소스 컨테이너 오케스트레이션 플랫폼
  여러 대의 물리적/가상 서버를 하나로 묶어 거대한 컴퓨팅
  리소스로 관리
  자동 스케줄링, 자가 치유, 오토스케일링, 로드 밸런싱 기능
 초기 도커는 다양한 기능을 하나의 플랫폼에 통합하여
 소규모 환경에서는 편리하나 대규모 오케스트레이션에
 불필요한 계층이 존재
   kubelet과 도커사이에 전용 연결 계층 dockershim 추가
```

### PDF 19쪽

[원본 PDF 19쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=19)

<details>
<summary>19쪽 원본 이미지</summary>

![클라우드컴퓨팅 7강 PDF 19쪽](materials/lecture-pages/lecture-07/page-019.jpg)

</details>

```text
클라우드 컴퓨팅 07 서버 가상화
OCI·CRI생태계

 CRI는 Kubernetes와 컨테이너 런타임 사이의 표준 인터페이스
 OCI는 이미지 형식과 컨테이너 실행 방식을 표준화
```

### PDF 20쪽

[원본 PDF 20쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=20)

<details>
<summary>20쪽 원본 이미지</summary>

![클라우드컴퓨팅 7강 PDF 20쪽](materials/lecture-pages/lecture-07/page-020.jpg)

</details>

```text
03

  실습하기
쇼핑몰 사이트 생성
```

### PDF 21쪽

[원본 PDF 21쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=21)

<details>
<summary>21쪽 원본 이미지</summary>

![클라우드컴퓨팅 7강 PDF 21쪽](materials/lecture-pages/lecture-07/page-021.jpg)

</details>

```text
정리하기

 클라우드 기술은 가상화·네트워크·스토리지·컨테이너와 보안 기술이
 결합된 구조이다.
 가상화는 물리적 리소스를 논리적으로 분할·통합하여 파티셔닝·캡슐화·
 격리와 하드웨어 독립성을 제공하고이용률과 운영 유연성을 높인다.
 서버 가상화는 호스트 가상화·하이퍼바이저 가상화·컨테이너 가상화로
 구분된다.
 호스트 가상화는 기존 OS 위에서, 하이퍼바이저 가상화는 하드웨어
 위에서 가상 머신을 실행한다.
 컨테이너는 호스트 OS 커널을 공유하여 애플리케이션과 실행 환경을
 가볍게 패키지한다.
 Docker는 컨테이너 이미지의 생성·배포를 지원하고, Kubernetes는
 컨테이너의 배치·확장·상태 관리를 자동화한다.
 OCI와 CRI는 컨테이너 실행 규격과 Kubernetes-런타임 연결 방식을
 표준화한다.
```

### PDF 22쪽

[원본 PDF 22쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_07%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=22)

<details>
<summary>22쪽 원본 이미지</summary>

![클라우드컴퓨팅 7강 PDF 22쪽](materials/lecture-pages/lecture-07/page-022.jpg)

</details>

```text
클라우드컴퓨팅
 08           다음시간 안내
네트워크 가상화
```
