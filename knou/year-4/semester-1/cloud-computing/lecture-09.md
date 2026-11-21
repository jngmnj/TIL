# 9강. 스토리지 가상화

- 과목: 클라우드컴퓨팅
- 원본: [강의 PDF](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf) · 20쪽
- 작성 방식: PDF 기반 핵심 정리 + 전체 페이지 변환

## 핵심 정리

NAS는 네트워크를 통한 파일 단위 공유에 적합하다. SAN은 전용 스토리지 네트워크를 통한 고속 블록 접근과 연결된다.

강의에서 RAID 0은 스트라이핑, RAID 1은 미러링이다. RAID 0 자체는 중복 사본을 제공하지 않는다.

## 복습 질문

1. 여러 서버가 일반 네트워크를 통해 파일 단위로 저장공간을 공유하려 한다. 가장 가까운 것은?
2. 다음 설명은 옳은가? RAID 0은 미러링을 통해 디스크 장애 복구용 사본을 저장한다.

<details>
<summary>정답과 해설</summary>

1. **NAS** NAS는 네트워크를 통한 파일 단위 공유에 적합하다. SAN은 전용 스토리지 네트워크를 통한 고속 블록 접근과 연결된다.
2. **X** 강의에서 RAID 0은 스트라이핑, RAID 1은 미러링이다. RAID 0 자체는 중복 사본을 제공하지 않는다.

</details>

## PDF 전체 강의 내용

아래는 원본의 모든 페이지를 순서대로 옮긴 자료입니다. 페이지별 이미지는 수식·도표·코드의 배치를 보존합니다. 변환 텍스트는 PDF 텍스트 추출 결과로 수식·표의 배치나 읽기 순서가 달라질 수 있습니다. 정확한 표기와 시각 정보는 각 페이지 이미지 또는 PDF를 확인하세요.

원본 PDF와 페이지 이미지는 `materials/` 아래에 있어 Git 추적에서 제외됩니다.

### PDF 1쪽

[원본 PDF 1쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=1)

<details>
<summary>1쪽 원본 이미지</summary>

![클라우드컴퓨팅 9강 PDF 1쪽](materials/lecture-pages/lecture-09/page-001.jpg)

</details>

```text
09  클라우드컴퓨팅
스토리지 가상화
```

### PDF 2쪽

[원본 PDF 2쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=2)

<details>
<summary>2쪽 원본 이미지</summary>

![클라우드컴퓨팅 9강 PDF 2쪽](materials/lecture-pages/lecture-09/page-002.jpg)

</details>

```text
학습목차


  1 스토리지 기술과 가상화

 2 클라우드 서비스 무정지 기술

 3   [실습] BlobStorage파일 관리
```

### PDF 3쪽

[원본 PDF 3쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=3)

<details>
<summary>3쪽 원본 이미지</summary>

![클라우드컴퓨팅 9강 PDF 3쪽](materials/lecture-pages/lecture-09/page-003.jpg)

</details>

```text
01

스토리지 기술 및 다중화
```

### PDF 4쪽

[원본 PDF 4쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=4)

<details>
<summary>4쪽 원본 이미지</summary>

![클라우드컴퓨팅 9강 PDF 4쪽](materials/lecture-pages/lecture-09/page-004.jpg)

</details>

```text
클라우드 컴퓨팅 09 스토리지 가상화
스토리지시스템의요구사항

 단순한 데이터 저장장치에서 대용량 처리, 고속 입출력,
 공유 및 장애 대응 기능을 제공하는 시스템으로 진화
  대용량 및 고속 데이터 처리
  효율적 데이터 관리
  ⚫공유
  ⚫분배(할당)
  ⚫보안 강화
  확장성, 사용성및유연성
  데이터 특성에 따른 다양한 접근 형식
```

### PDF 5쪽

[원본 PDF 5쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=5)

<details>
<summary>5쪽 원본 이미지</summary>

![클라우드컴퓨팅 9강 PDF 5쪽](materials/lecture-pages/lecture-09/page-005.jpg)

</details>

```text
클라우드 컴퓨팅 09 스토리지 가상화
스토리지논리적접근단위

 전통적 텍스트 및 바이너리 데이터 외 비/반정형 데이터
 증가에 따라 형태별 데이터를 효과적으로 관리할 수 있는
 장치 메커니즘 마련
  파일: 데이터가 파일과 폴더 구조로 저장되며 SMB와
  NFS 등을 이용한 공유에 적합
  블록: 고정된 크기의 블록 단위로 접근하며 데이터베이스와
  가상 서버의 디스크에 적합
  데이터 세트: 테이블과 레코드 등의 구조로 저장하며
  DBMS의 질의·검색·갱신 기능을 지원
  오브젝트: 데이터와 메타데이터를 고유 ID와 함께
  저장하며 대용량 콘텐츠, 백업 및 장기 보관에 적합
```

### PDF 6쪽

[원본 PDF 6쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=6)

<details>
<summary>6쪽 원본 이미지</summary>

![클라우드컴퓨팅 9강 PDF 6쪽](materials/lecture-pages/lecture-09/page-006.jpg)

</details>

```text
클라우드 컴퓨팅 09 스토리지 가상화
스토리지다중화및확장기술

 여러 디스크와 저장장치를 논리적으로 결합하여
 저장용량, 성능 및 신뢰성을 향상시키는 방식
   RAID (Redundant Arrays of Independent
   Disks)
  ⚫여러 디스크의 병렬 처리와 중복 저장
  NAS (Network Attached Storage)
  ⚫네트워크를 통한 파일 단위 공유
  SAN (Storage Area Network)
  ⚫전용 스토리지 네트워크를 통한 고속 블록 단위 접근
```

### PDF 7쪽

[원본 PDF 7쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=7)

<details>
<summary>7쪽 원본 이미지</summary>

![클라우드컴퓨팅 9강 PDF 7쪽](materials/lecture-pages/lecture-09/page-007.jpg)

</details>

```text
클라우드 컴퓨팅 09 스토리지 가상화
RAID(RedundantArrays of Independent Disks)

 다수의 디스크를 병렬적으로 구동하는 동시에 시스템의
 신뢰성과 성능을 향상시키는 기법
 RAID의 주요 기능
  스트라이핑을 통한 데이터 입출력 성능 향상
  미러링, 패리티, 해밍코드를 통한 데이터 신뢰성 향상
  ⚫미러링: 쓰기 연산 시 분산되어 있는 모든 물리 디스크에 기록
  ⚫패리티: 손실된 데이터를 복구하기 위해 데이터로부터 계산
   하여 저장하는 추가 정보
  ⚫해밍코드: 데이터 비트에 여러 개의 패리티 비트를 추가하여
   오류가 발생한 위치를 찾아내고 수정하는 오류 정정 방식
   RAID 수준에 따라 성능, 신뢰성 및 저장공간 효율 상이
   ⚫RAID 0 / 1 / 0+1 / 2 / 3 / 4 / 5
```

### PDF 8쪽

[원본 PDF 8쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=8)

<details>
<summary>8쪽 원본 이미지</summary>

![클라우드컴퓨팅 9강 PDF 8쪽](materials/lecture-pages/lecture-09/page-008.jpg)

</details>

```text
클라우드 컴퓨팅 09 스토리지 가상화
RAID 0와1

  RAID 0: 스트라이핑      RAID 1: 미러링





  RAID 0 + 1
```

### PDF 9쪽

[원본 PDF 9쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=9)

<details>
<summary>9쪽 원본 이미지</summary>

![클라우드컴퓨팅 9강 PDF 9쪽](materials/lecture-pages/lecture-09/page-009.jpg)

</details>

```text
클라우드 컴퓨팅 09 스토리지 가상화
NAS(Network Attached Storage)

 저장장치를 네트워크에 연결하여
 여러 서버가 파일 단위로 접근
 NAS의 구조와 특징
  여러 서버가 공유하는 파일의
  일관성과 무결성 유지에 유리
  일반적인 이더넷을 이용하므로
  설치와 유지보수가 비교적 용이
 NAS의 한계
  네트워크와 파일 서버를 거치므로
  매우 낮은 지연 시간과 높은
  트랜잭션 성능이 필요한 업무에는
  한계
```

### PDF 10쪽

[원본 PDF 10쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=10)

<details>
<summary>10쪽 원본 이미지</summary>

![클라우드컴퓨팅 9강 PDF 10쪽](materials/lecture-pages/lecture-09/page-010.jpg)

</details>

```text
클라우드 컴퓨팅 09 스토리지 가상화
SAN(Storage Area Network)

 서버와 저장장치를파이버채널 등
 고속 연결 방식으로 구성한 전용
 스토리지 네트워크
 SAN의 특징
  고성능 I/O와 우수한 확장성·
  유연성·가용성을 제공
  대규모 데이터베이스, 트랜잭션 처리
  및 가상 서버 환경에 적합
 SAN 사용 시 고려사항
  파일 단위 공유 직접 제공 구조 아님
  여러 서버가 저장공간 공유시 볼륨
  관리나 클러스터 파일 시스템이 필요
```

### PDF 11쪽

[원본 PDF 11쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=11)

<details>
<summary>11쪽 원본 이미지</summary>

![클라우드컴퓨팅 9강 PDF 11쪽](materials/lecture-pages/lecture-09/page-011.jpg)

</details>

```text
클라우드 컴퓨팅 09 스토리지 가상화
스토리지가상화기술의이해

 수백 또는 수천 개의 디스크와
 다양한 컨트롤러를 관리하는 데
 많은 인력과 비용이 요구
 스토리지 가상화 기술
  물리 스토리지와 서버 사이에
  소프트웨어 또는 하드웨어
  기반의 가상화 계층을 구성
  실제 저장장치의 위치, 파티션
  및 구성 방식을 감추고
  논리적 볼륨을 제공
  스토리지 용량의 확장·
  축소와 장치 교체를
  유연하게 수행
```

### PDF 12쪽

[원본 PDF 12쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=12)

<details>
<summary>12쪽 원본 이미지</summary>

![클라우드컴퓨팅 9강 PDF 12쪽](materials/lecture-pages/lecture-09/page-012.jpg)

</details>

```text
클라우드 컴퓨팅 09 스토리지 가상화
스토리지가상화기술

 디스크 컨트롤러 가상화
  스토리지 서브 시스템 또는 컨트롤러를 파티션으로 나누어
  여러 개의 컨트롤러가 있는 것처럼 가상화
 네트워크 기반 스토리지 블록 가상화
  서로 다른 스토리지 컨트롤러부터 유휴 디스크 공간을 모아
  하나의 큰 디스크 풀을 만들어 제공하는 방식
 소프트웨어 정의 스토리지
  하드웨어와 스토리지 소프트웨어를 분리하는 스토리지
  아키텍처
  하드웨어에 대한 소프트웨어의 종속성을 제거하여,
  사용자가 필요에 따라 스토리지를 가변적으로 확장
```

### PDF 13쪽

[원본 PDF 13쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=13)

<details>
<summary>13쪽 원본 이미지</summary>

![클라우드컴퓨팅 9강 PDF 13쪽](materials/lecture-pages/lecture-09/page-013.jpg)

</details>

```text
02

클라우드 서비스 무정지 기술
```

### PDF 14쪽

[원본 PDF 14쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=14)

<details>
<summary>14쪽 원본 이미지</summary>

![클라우드컴퓨팅 9강 PDF 14쪽](materials/lecture-pages/lecture-09/page-014.jpg)

</details>

```text
클라우드 컴퓨팅 09 스토리지 가상화
무정지기술의이해

 클라우드 서비스의 장애 위험
  클라우드 서비스는 물리 서버, 스토리지, 네트워크 및
  전원 장치에 의존
  하나의 물리 서버 장애가 해당 서버에서 동작하는
  여러 VM에 동시에 영향을 줄 수 있음
 대량의 물리 장치 운용이 필요한 클라우드 서비스가
 중단 없이 장애를 대응할 수 있도록 사용되는 기술 필요
  하나의 구성 요소에 발생한 장애가 전체 시스템 중단으로
  이어지는 SPOF(단일 장애점)을 줄이거나 제거
  장애 감지와 복구가 자동으로 연결
```

### PDF 15쪽

[원본 PDF 15쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=15)

<details>
<summary>15쪽 원본 이미지</summary>

![클라우드컴퓨팅 9강 PDF 15쪽](materials/lecture-pages/lecture-09/page-015.jpg)

</details>

```text
클라우드 컴퓨팅 09 스토리지 가상화
무정지관련기술

 장애 방지 시스템(Fault Tolerance System)
  일부 부품이나 경로에 장애가 발생해도 정상 또는
  부분적으로 기능을지속 수행
  전원, 네트워크 인터페이스, 저장장치 경로 등을중복
  구성하여 장애 영향을 제한
 장애 조치 시스템(Failover System)
  현재 자원으로 서비스를 유지할 수 없을 때 예비 자원이나
  다른 노드로 서비스를전환
  장애 감지, 대체 자원 선택 및 서비스 재개를 자동으로 수행
 공유 스토리지, 리소스 복제, 서버 가상화, 마이그레이션,
 리소스 클러스터 기술이 활용
```

### PDF 16쪽

[원본 PDF 16쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=16)

<details>
<summary>16쪽 원본 이미지</summary>

![클라우드컴퓨팅 9강 PDF 16쪽](materials/lecture-pages/lecture-09/page-016.jpg)

</details>

```text
클라우드 컴퓨팅 09 스토리지 가상화
장애감지기법

 헬스 체크(health check)
  서버에 요청을 보내 응답 여부를 확인하거나 포트와 주요
  프로세스의 상태를 검사
  감시 대상이 정상적으로 서비스를 제공할 수 있는지를 판단
 대표 기법: 하트비트 모니터링
```

### PDF 17쪽

[원본 PDF 17쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=17)

<details>
<summary>17쪽 원본 이미지</summary>

![클라우드컴퓨팅 9강 PDF 17쪽](materials/lecture-pages/lecture-09/page-017.jpg)

</details>

```text
클라우드 컴퓨팅 09 스토리지 가상화
클라우드서비스에서의장애조치시스템

 클라우드 모니터
  VM, NW 장비, 저장장치, 프로세스 및 로그의 상태를 감시
  사전 정의된 장애 이벤트가 발생하면 자동 복구 절차를
  시작 또는 관리자에게 통지
 자동 장애 조치 흐름
  클라우드 모니터가 장애를 감지하고 복구 여부를 판단
  리소스 클러스터에서 서비스를 실행할 대체 물리 서버 선택
  공유 스토리지 또는 복제 데이터를 이용하여 대체 서버에서
  VM과 서비스를 재시작
  네트워크 연결과 트래픽 경로를 갱신하고 처리 결과를 기록
  ·보고
```

### PDF 18쪽

[원본 PDF 18쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=18)

<details>
<summary>18쪽 원본 이미지</summary>

![클라우드컴퓨팅 9강 PDF 18쪽](materials/lecture-pages/lecture-09/page-018.jpg)

</details>

```text
03

   실습하기
Blob Storage 파일관리
```

### PDF 19쪽

[원본 PDF 19쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=19)

<details>
<summary>19쪽 원본 이미지</summary>

![클라우드컴퓨팅 9강 PDF 19쪽](materials/lecture-pages/lecture-09/page-019.jpg)

</details>

```text
정리하기

 스토리지 시스템은 대용량·고속 처리와 공유, 확장성·유연성 및 장애 대응
 기능을 갖추도록 발전하고 있다.
 스토리지는 데이터 특성과 접근 방식에 따라 파일, 블록, 데이터 세트,
 오브젝트 단위로 구분된다.
 RAID는 디스크의 병렬 사용으로 I/O 성능 및 패리티로 신뢰성을 확보한다.
 NAS는 파일 공유, SAN은 전용 NW를 통한 고속 블록 접근에 적합하다.
 스토리지 가상화는 물리 스토리지를 논리적 리소스로 통합해 활용률, I/O
 성능, 가용성과 관리 편의성을 높인다.
 무정지 기술은 SPOF 최소, 장애 방지·조치 시스템으로 HA를 확보한다.
 공유 스토리지, 리소스 복제, 하이퍼바이저 및 리소스 클러스터는 장애 시
 다른 서버에서 서비스를 신속히 재개하게 한다.
 클라우드 모니터는 헬스 체크로 장애를 감지하고 자동 복구·보고·
 에스컬레이션을 수행한다.
```

### PDF 20쪽

[원본 PDF 20쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_09%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=20)

<details>
<summary>20쪽 원본 이미지</summary>

![클라우드컴퓨팅 9강 PDF 20쪽](materials/lecture-pages/lecture-09/page-020.jpg)

</details>

```text
클라우드컴퓨팅
 10           다음시간 안내
클라우드 아키텍처1
```
