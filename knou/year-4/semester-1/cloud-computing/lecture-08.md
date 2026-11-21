# 8강. 네트워크 가상화

- 과목: 클라우드컴퓨팅
- 원본: [강의 PDF](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf) · 17쪽
- 작성 방식: PDF 기반 핵심 정리 + 전체 페이지 변환

## 핵심 정리

SDN은 데이터 플레인과 컨트롤 플레인을 분리하고 제어를 논리적으로 집중한다. NFV는 장비의 기능을 소프트웨어로 구현하는 데 초점이 있다.

NFV의 핵심은 전용 장비 기능의 소프트웨어화이며, SDN의 핵심인 제어·전달 분리와 구별한다.

## 복습 질문

1. 패킷을 전달하는 기능과 경로·정책을 결정하는 기능을 분리해 네트워크를 소프트웨어로 제어하는 기술은?
2. 다음 설명은 옳은가? NFV는 방화벽이나 로드 밸런서 같은 네트워크 기능을 서버에서 실행하는 소프트웨어로 구현할 수 있다.

<details>
<summary>정답과 해설</summary>

1. **SDN** SDN은 데이터 플레인과 컨트롤 플레인을 분리하고 제어를 논리적으로 집중한다. NFV는 장비의 기능을 소프트웨어로 구현하는 데 초점이 있다.
2. **O** NFV의 핵심은 전용 장비 기능의 소프트웨어화이며, SDN의 핵심인 제어·전달 분리와 구별한다.

</details>

## PDF 전체 강의 내용

아래는 원본의 모든 페이지를 순서대로 옮긴 자료입니다. 페이지별 이미지는 수식·도표·코드의 배치를 보존합니다. 변환 텍스트는 PDF 텍스트 추출 결과로 수식·표의 배치나 읽기 순서가 달라질 수 있습니다. 정확한 표기와 시각 정보는 각 페이지 이미지 또는 PDF를 확인하세요.

원본 PDF와 페이지 이미지는 `materials/` 아래에 있어 Git 추적에서 제외됩니다.

### PDF 1쪽

[원본 PDF 1쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=1)

<details>
<summary>1쪽 원본 이미지</summary>

![클라우드컴퓨팅 8강 PDF 1쪽](materials/lecture-pages/lecture-08/page-001.jpg)

</details>

```text
08  클라우드컴퓨팅
네트워크 가상화
```

### PDF 2쪽

[원본 PDF 2쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=2)

<details>
<summary>2쪽 원본 이미지</summary>

![클라우드컴퓨팅 8강 PDF 2쪽](materials/lecture-pages/lecture-08/page-002.jpg)

</details>

```text
학습목차


  1 네트워크 가상화의 이해

 2 네트워크 가상화 기술

 3   [실습]BlobStorage생성
```

### PDF 3쪽

[원본 PDF 3쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=3)

<details>
<summary>3쪽 원본 이미지</summary>

![클라우드컴퓨팅 8강 PDF 3쪽](materials/lecture-pages/lecture-08/page-003.jpg)

</details>

```text
01

네트워크 가상화의 이해
```

### PDF 4쪽

[원본 PDF 4쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=4)

<details>
<summary>4쪽 원본 이미지</summary>

![클라우드컴퓨팅 8강 PDF 4쪽](materials/lecture-pages/lecture-08/page-004.jpg)

</details>

```text
클라우드 컴퓨팅 08 네트워크 가상화
네트워크엔지니어가받는요구





  물리적 배치       업무적 연관성
```

### PDF 5쪽

[원본 PDF 5쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=5)

<details>
<summary>5쪽 원본 이미지</summary>

![클라우드컴퓨팅 8강 PDF 5쪽](materials/lecture-pages/lecture-08/page-005.jpg)

</details>

```text
클라우드 컴퓨팅 08 네트워크 가상화
네트워크가상화의개념

 물리적 네트워크 구성의 한계
  네트워크의 분할은 케이블, NIC, 스위치 및 라우터 등의
  물리적 구성 변경을 동반
  네트워크 규모가 커질수록 설정과 관리 작업이 복잡
 네트워크 가상화의 정의
  하나의 물리적 네트워크를 목적과 보안 정책에 따라 여러
  논리적 네트워크로 분할하는 기술
  물리적 장비 구성에 고정되지 않는유연한네트워크환경을
  제공
```

### PDF 6쪽

[원본 PDF 6쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=6)

<details>
<summary>6쪽 원본 이미지</summary>

![클라우드컴퓨팅 8강 PDF 6쪽](materials/lecture-pages/lecture-08/page-006.jpg)

</details>

```text
클라우드 컴퓨팅 08 네트워크 가상화
네트워크가상화의장점

 네트워크 가상화의 장점
  네트워크 리소스 보안 향상: 물리적 위치를 변경하지 않고
  네트워크를 논리적으로 분리하여 다른 영역으로의 접근을
  제한
  비용절감: 네트워크 분할을 위해 스위치와 라우터 등의
  장비를 별도로 추가하는 비용을 절감
  네트워크 설정 작업의 편의성: 소프트웨어 설정만으로
  네트워크를 신속하게 구성하고 변경·관리 가능
 네트워크 가상화 기술의 종류
  VLAN, VPN, NFV, SDN
```

### PDF 7쪽

[원본 PDF 7쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=7)

<details>
<summary>7쪽 원본 이미지</summary>

![클라우드컴퓨팅 8강 PDF 7쪽](materials/lecture-pages/lecture-08/page-007.jpg)

</details>

```text
클라우드 컴퓨팅 08 네트워크 가상화
클라우드와네트워크가상화

 멀티테넌시 환경의 문제
  여러 조직의 VM이 하나의 물리적 네트워크를 공유하면
  패킷 노출이나 IP 주소 충돌 가능
  조직 별 네트워크 보안 정책 적용이 불가
 논리 네트워크 구성
  하나의 물리적 네트워크 위에 사용자 또는 조직 별 논리
  네트워크를 구성
  동일한 IDC를 공유하면서도 사용자 별 독립된 네트워크
  환경을 제공
```

### PDF 8쪽

[원본 PDF 8쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=8)

<details>
<summary>8쪽 원본 이미지</summary>

![클라우드컴퓨팅 8강 PDF 8쪽](materials/lecture-pages/lecture-08/page-008.jpg)

</details>

```text
02

네트워크 가상화 기술
```

### PDF 9쪽

[원본 PDF 9쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=9)

<details>
<summary>9쪽 원본 이미지</summary>

![클라우드컴퓨팅 8강 PDF 9쪽](materials/lecture-pages/lecture-08/page-009.jpg)

</details>

```text
클라우드 컴퓨팅 08 네트워크 가상화
VLAN(Virtual LAN)

 하나의 물리적 LAN을 여러 개의 논리적 LAN으로
 분할하는 기술
  패킷에 논리적 네트워크를 식별하는고유번호태그를 부여
  스위치는 태그 확인 후 해당 그룹에 속한 호스트로 패킷 전달
```

### PDF 10쪽

[원본 PDF 10쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=10)

<details>
<summary>10쪽 원본 이미지</summary>

![클라우드컴퓨팅 8강 PDF 10쪽](materials/lecture-pages/lecture-08/page-010.jpg)

</details>

```text
클라우드 컴퓨팅 08 네트워크 가상화
VLAN의포트구성과한계

 VLAN 포트 동작
  스위치 또는 라우터의 포트에 VLAN 태그 정보를 설정
  호스트에서 포트로 나가는 패킷에태그를 부여
  스위치에서 호스트로 전달할 때는 태그 정보를 제거
 VLAN의 한계
  네트워크 분할 구조 변경 시 태그와 장비 설정을 전체
  재구성
  설정 변경 과정에서 데이터 전송이 일시적으로 중단될
  가능성이 있음
```

### PDF 11쪽

[원본 PDF 11쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=11)

<details>
<summary>11쪽 원본 이미지</summary>

![클라우드컴퓨팅 8강 PDF 11쪽](materials/lecture-pages/lecture-08/page-011.jpg)

</details>

```text
클라우드 컴퓨팅 08 네트워크 가상화
VPN(Virtual Private Network)

 사설 네트워크
  특정 조직이소유·독점 사용하는 사설 IP 기반 네트워크
  거점 간 전용회선과 전용 장비 구축에 많은 비용이 요구
 공용 네트워크
  공인 IP 기반 불특정 다수에게 서비스를 제공하는 네트워트
  인터넷이 대표적인 공용 네트워크
 VPN의 개념
  공용 네트워크에 가상의 전용선을 구성하여 사설
  네트워크와유사한 효과를 제공
  전용망 구축 비용을 절감하면서 데이터의 보안성을 확보
```

### PDF 12쪽

[원본 PDF 12쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=12)

<details>
<summary>12쪽 원본 이미지</summary>

![클라우드컴퓨팅 8강 PDF 12쪽](materials/lecture-pages/lecture-08/page-012.jpg)

</details>

```text
클라우드 컴퓨팅 08 네트워크 가상화
VPN(Virtual Private Network)





    새
```

### PDF 13쪽

[원본 PDF 13쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=13)

<details>
<summary>13쪽 원본 이미지</summary>

![클라우드컴퓨팅 8강 PDF 13쪽](materials/lecture-pages/lecture-08/page-013.jpg)

</details>

```text
클라우드 컴퓨팅 08 네트워크 가상화
NFV(Network Functions Virtualization)

 전용 네트워크 장비의 기능을소프트웨어로 구현하여
 물리 또는 가상 서버에서 실행하는 기술
 가상화되는 네트워크 기능
  라우터, 게이트웨이, 스위치 및 방화벽
  로드 밸런서, DPI, IDS 및 IPS 등의 네트워크·보안 기능
 NFV의 장점
  신규 기능 적용 시 전용 하드웨어 장비의 추가 구축 최소화
  트래픽 증가에 따라 네트워크 리소스를 탄력적으로 확장
  유지보수 비용을 절감, 네트워크 기능 신속 업그레이드
  네트워크 기능을 클라우드 서비스 형태로 제공 가능
```

### PDF 14쪽

[원본 PDF 14쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=14)

<details>
<summary>14쪽 원본 이미지</summary>

![클라우드컴퓨팅 8강 PDF 14쪽](materials/lecture-pages/lecture-08/page-014.jpg)

</details>

```text
클라우드 컴퓨팅 08 네트워크 가상화
SDN(Software-Defined Networking)

 SDN의 개념
  데이터 플레인과 컨트롤 플레인을분리
  ⚫데이터 플레인: 패킷을 목적지로 전송
  ⚫컨트롤 플레인: 패킷의 전송 경로와 네트워크 정책을 결정
  컨트롤 플레인을 논리적으로 집중, 소프트웨어로 정의·관리
  여러 네트워크 장비의 전송 경로와 정책을 중앙에서 일괄변경
 SDN의 특징
  서비스 요청과 트래픽 변화에 맞추어 네트워크의 데이터
  흐름을 신속하게 변경
  VLAN과 NFV가 기존 네트워크 위에 가상 영역과 기능을
  구성한다면, SDN은 데이터 흐름 자체를 소프트웨어로 제어
```

### PDF 15쪽

[원본 PDF 15쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=15)

<details>
<summary>15쪽 원본 이미지</summary>

![클라우드컴퓨팅 8강 PDF 15쪽](materials/lecture-pages/lecture-08/page-015.jpg)

</details>

```text
03

   실습하기
Blob Storage 생성
```

### PDF 16쪽

[원본 PDF 16쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=16)

<details>
<summary>16쪽 원본 이미지</summary>

![클라우드컴퓨팅 8강 PDF 16쪽](materials/lecture-pages/lecture-08/page-016.jpg)

</details>

```text
정리하기

 네트워크 가상화는 하나의 물리적 네트워크를 목적과 보안 정책에 따라
 여러 논리적 네트워크로 분할하는 기술이다.
 네트워크 가상화를 이용하면 동일한 물리적 네트워크를 공유하면서도
 사용자 또는 조직별로 독립된 네트워크 환경을 제공할 수 있다.
 네트워크 가상화는 네트워크 리소스의 보안을 향상하고, 장비 구축 비용을
 절감하며, 네트워크 설정과 관리 작업을 간소화한다.
 VLAN은 패킷에 태그를 부여하여 하나의 물리적 LAN을 여러 논리적
 LAN으로 분할하는 기술이다.
 VPN은 공용 네트워크에 암호화된 터널을 구성하여 가상의 사설 네트워크
 효과를 제공하는 기술이다.
 NFV는 전용 네트워크 장비의 기능을 소프트웨어로 구현하여 물리 또는
 가상 서버에서 실행하는 기술이다.
 SDN은 데이터 플레인과 컨트롤 플레인을 분리하고, 네트워크의 제어
 기능을 소프트웨어로 집중 관리하는 기술이다.
```

### PDF 17쪽

[원본 PDF 17쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_08%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=17)

<details>
<summary>17쪽 원본 이미지</summary>

![클라우드컴퓨팅 8강 PDF 17쪽](materials/lecture-pages/lecture-08/page-017.jpg)

</details>

```text
클라우드컴퓨팅
 09           다음시간 안내
스토리지 가상화
```
