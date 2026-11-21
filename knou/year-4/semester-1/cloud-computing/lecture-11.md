# 11강. 클라우드 아키텍처 2

- 과목: 클라우드컴퓨팅
- 원본: [강의 PDF](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf) · 19쪽
- 작성 방식: PDF 기반 핵심 정리 + 전체 페이지 변환

## 핵심 정리

클라우드 버스팅은 프라이빗 환경의 일부 워크로드를 퍼블릭으로 일시 확장하는 방식이다. 전송 시간과 보안·규정 조건도 고려한다.

자동화된 확장 리스너와 정책을 통해 확장·축소를 수행한다. 부하분산과 리소스 풀링이 이를 뒷받침한다.

## 복습 질문

1. 프라이빗 클라우드의 용량을 넘는 일시적 부하를 퍼블릭 클라우드로 넘기는 방식은?
2. 다음 설명은 옳은가? 오토 스케일링에서는 CPU 사용률 등의 조건에 따라 서버를 추가할 수도, 사용이 끝난 자원을 반환할 수도 있다.

<details>
<summary>정답과 해설</summary>

1. **클라우드 버스팅** 클라우드 버스팅은 프라이빗 환경의 일부 워크로드를 퍼블릭으로 일시 확장하는 방식이다. 전송 시간과 보안·규정 조건도 고려한다.
2. **O** 자동화된 확장 리스너와 정책을 통해 확장·축소를 수행한다. 부하분산과 리소스 풀링이 이를 뒷받침한다.

</details>

## PDF 전체 강의 내용

아래는 원본의 모든 페이지를 순서대로 옮긴 자료입니다. 페이지별 이미지는 수식·도표·코드의 배치를 보존합니다. 변환 텍스트는 PDF 텍스트 추출 결과로 수식·표의 배치나 읽기 순서가 달라질 수 있습니다. 정확한 표기와 시각 정보는 각 페이지 이미지 또는 PDF를 확인하세요.

원본 PDF와 페이지 이미지는 `materials/` 아래에 있어 Git 추적에서 제외됩니다.

### PDF 1쪽

[원본 PDF 1쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=1)

<details>
<summary>1쪽 원본 이미지</summary>

![클라우드컴퓨팅 11강 PDF 1쪽](materials/lecture-pages/lecture-11/page-001.jpg)

</details>

```text
클라우드컴퓨팅11
클라우드 아키텍처2
```

### PDF 2쪽

[원본 PDF 2쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=2)

<details>
<summary>2쪽 원본 이미지</summary>

![클라우드컴퓨팅 11강 PDF 2쪽](materials/lecture-pages/lecture-11/page-002.jpg)

</details>

```text
학습목차


  1 오토 스케일링

 2 클라우드 버스팅

 3  무중단 서비스 재배치

 4   [실습] 키 자격 모음만들기
```

### PDF 3쪽

[원본 PDF 3쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=3)

<details>
<summary>3쪽 원본 이미지</summary>

![클라우드컴퓨팅 11강 PDF 3쪽](materials/lecture-pages/lecture-11/page-003.jpg)

</details>

```text
01

오토 스케일링
```

### PDF 4쪽

[원본 PDF 4쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=4)

<details>
<summary>4쪽 원본 이미지</summary>

![클라우드컴퓨팅 11강 PDF 4쪽](materials/lecture-pages/lecture-11/page-004.jpg)

</details>

```text
클라우드 컴퓨팅 11 클라우드 아키텍처2
오토스케일링의이해

 오토 스케일링(auto scaling)
  이용자의 증가·감소에 따라 서버를 자동 추가 또는 제거하는 기술
  로드 밸런싱을 이용하여 수평 스케일링을 자동화한 형태
 오토 스케일링의 기반 기술
  리소스 풀에서 필요한 서버 리소스를 할당하고 사용 후 다시 반환
  로드 밸런서가 새로 추가된 서버를 포함한 여러 서버에 요청을
  분산
 로드 밸런싱의 효과를 얻기 위해 일반적으로 최소 2대 이상의
 서버를 구성
```

### PDF 5쪽

[원본 PDF 5쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=5)

<details>
<summary>5쪽 원본 이미지</summary>

![클라우드컴퓨팅 11강 PDF 5쪽](materials/lecture-pages/lecture-11/page-005.jpg)

</details>

```text
클라우드 컴퓨팅 11 클라우드 아키텍처2
오토스케일링의구성요소

 클라우드 사용량 모니터
  서버군과 관련 리소스의 사용량을 지속적으로 감시
  관리자가 임곗값과 임곗값 도달 시 수행할 작업을 설정
 자동화된 확장 리스너
  사전에 정의한 조건 충족 시 특정 대상에이벤트를
  전달하는 에이전트
  클라우드 사용량 모니터 또는 서비스 관리자에 의해 호출
  리소스 풀에서 리소스 할당, 사용이 끝난 리소스를 반환
 자동화 정책
  관리자의 직접 개입 없이 스크립트에 따라 확장과 축소
  작업을 수행
```

### PDF 6쪽

[원본 PDF 6쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=6)

<details>
<summary>6쪽 원본 이미지</summary>

![클라우드컴퓨팅 11강 PDF 6쪽](materials/lecture-pages/lecture-11/page-006.jpg)

</details>

```text
클라우드 컴퓨팅 11 클라우드 아키텍처2
자동확장리스너동작예시

 CPU 사용률에 따른 자동화된 동작 지정
  CPU 사용률 90% 초과 시
  ⚫설정된 상한 임곗값을 초과하면 확장 이벤트를 발생
  ⚫자동화된 확장 리스너가 신규 VM 생성 및 서비스 실행 준비
  ⚫생성된 VM을 로드 밸런서에 연결하여 처리 능력을 확장
  CPU 사용률 30% 미만 시
  ⚫CPU 사용률이 설정된 하한 임곗값 이하로 감소하면 축소
   이벤트를 발생
  ⚫종료 스크립트를 호출하여 일부 VM을 종료하고 클라우드에
   반환
```

### PDF 7쪽

[원본 PDF 7쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=7)

<details>
<summary>7쪽 원본 이미지</summary>

![클라우드컴퓨팅 11강 PDF 7쪽](materials/lecture-pages/lecture-11/page-007.jpg)

</details>

```text
02

클라우드 버스팅
```

### PDF 8쪽

[원본 PDF 8쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=8)

<details>
<summary>8쪽 원본 이미지</summary>

![클라우드컴퓨팅 11강 PDF 8쪽](materials/lecture-pages/lecture-11/page-008.jpg)

</details>

```text
클라우드 컴퓨팅 11 클라우드 아키텍처2
클라우드버스팅(cloud bursting)의개념

 프라이빗 클라우드가
 처리 요구량을 감당하기
 어려울 때 사용하는
 확장 기술
  프라이빗 클라우드의 일부
  워크로드를 퍼블릭
  클라우드로 일시적으로
  이관
  짧은 시간 안에 전체
  시스템의 처리 능력을
  향상
```

### PDF 9쪽

[원본 PDF 9쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=9)

<details>
<summary>9쪽 원본 이미지</summary>

![클라우드컴퓨팅 11강 PDF 9쪽](materials/lecture-pages/lecture-11/page-009.jpg)

</details>

```text
클라우드 컴퓨팅 11 클라우드 아키텍처2
클라우드버스팅의효과와고려사항

 클라우드 버스팅의 효과
  프라이빗 클라우드를 물리적으로 확장하지 않고 처리
  능력을 확보
  최대 사용량에 맞춘 과도한 용량 계획을 줄임
  유연성과 셀프서비스 기능을 유지하면서 비용 절감 가능
 클라우드 버스팅의 고려사항
  데이터 복제·전송 과정에서 보안 및 규정 요구사항 준수
  여부를 확인
  이관 데이터가 많을수록 전송 시간이 길어져 서비스
  대기 시간이 증가할 수 있음
```

### PDF 10쪽

[원본 PDF 10쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=10)

<details>
<summary>10쪽 원본 이미지</summary>

![클라우드컴퓨팅 11강 PDF 10쪽](materials/lecture-pages/lecture-11/page-010.jpg)

</details>

```text
클라우드 컴퓨팅 11 클라우드 아키텍처2
버스트아웃과버스트인

 버스트 아웃
  프라이빗 클라우드에서 퍼블릭 클라우드로 서비스 처리
  범위를 확장
  퍼블릭 클라우드 리소스를 이용하여 증가한 작업부하를
  처리
 버스트 인
  사용이 끝난 퍼블릭 클라우드 리소스를 반환
  다시 프라이빗 클라우드만으로 작업을 처리
 프라이빗 클라우드가 최대 처리량에 도달하기 전에
 복제와 전환 작업을 시작
```

### PDF 11쪽

[원본 PDF 11쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=11)

<details>
<summary>11쪽 원본 이미지</summary>

![클라우드컴퓨팅 11강 PDF 11쪽](materials/lecture-pages/lecture-11/page-011.jpg)

</details>

```text
03

무중단 서비스 재배치
```

### PDF 12쪽

[원본 PDF 12쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=12)

<details>
<summary>12쪽 원본 이미지</summary>

![클라우드컴퓨팅 11강 PDF 12쪽](materials/lecture-pages/lecture-11/page-012.jpg)

</details>

```text
클라우드 컴퓨팅 11 클라우드 아키텍처2
무중단서비스재배치의필요성

 포털 서비스, 금융 서비스 등과 같은 사용자가 상시 이용하는
  IT 서비스는 시스템 중단이 없는 환경을 요구
   24/365 정책 수립
  사용자 접속 불능 시 서비스 품질 및 신뢰도 저하
 불가피한 시스템의 중단
  사용자 요청이 클라우드 서버의 처리 가능 용량을 초과한 경우
  소프트웨어 유지보수나 업데이트를 위해 일시적인 다운
  타임이 필요한 경우
  신규 물리 서버나 다른 실행 환경으로 서비스를 영구 이관하는
  경우
 무중단 서비스 재배치를 통해 다운 타임 최소화
```

### PDF 13쪽

[원본 PDF 13쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=13)

<details>
<summary>13쪽 원본 이미지</summary>

![클라우드컴퓨팅 11강 PDF 13쪽](materials/lecture-pages/lecture-11/page-013.jpg)

</details>

```text
클라우드 컴퓨팅 11 클라우드 아키텍처2
무중단서비스를위한기술

 다중화
  장애 시에도 서비스가 중단되지 않도록 예비 리소스를 구성
  서버, 스토리지, 네트워크 장치를 다중화 대상으로 구성
 페일오버(failover)
  장애 시 운영 중인 리소스에서 예비 리소스로 서비스를 전환
  단일 장애점인 SPOF를 제거하여 서비스 연속성을 확보
 온프레미스와 클라우드에서의 무중단 서비스 기술
  온프레미스는 예비 장비의 구매·유지보수 비용 지속적 발생
  클라우드는 데이터 복제, 장애 감지 및 재해복구 기능을
  상대적으로 쉽게 구성
  ⚫관리자는 서비스 운영 정책과 복구 절차 설계에 집중 가능
```

### PDF 14쪽

[원본 PDF 14쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=14)

<details>
<summary>14쪽 원본 이미지</summary>

![클라우드컴퓨팅 11강 PDF 14쪽](materials/lecture-pages/lecture-11/page-014.jpg)

</details>

```text
클라우드 컴퓨팅 11 클라우드 아키텍처2
다중화구성방식

 액티브-액티브(active-active)
  다중화된 리소스를 모두 동시에 운영하는 방식
  가용성이 가장 높지만 구축과 유지보수 비용도 가장 큼
 액티브-스탠바이(active-standby)
  한 리소스가 서비스 제공, 나머지 리소스는 대기하는 방식
  대기 장비의 준비 상태에 따라 핫·웜·콜드 스탠바이로 구분
  ⚫핫 스탠바이: 액티브 장비와 동일한 수준으로 가동되어 즉시
         전환 가능
  ⚫웜 스탠바이: 가동 중이지만 서비스 전환까지 일부 준비
         과정이 필요
  ⚫콜드 스탠바이: 정지 상태로 유지하며 장애 발생 후 기동과
          동기화가 필요
```

### PDF 15쪽

[원본 PDF 15쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=15)

<details>
<summary>15쪽 원본 이미지</summary>

![클라우드컴퓨팅 11강 PDF 15쪽](materials/lecture-pages/lecture-11/page-015.jpg)

</details>

```text
클라우드 컴퓨팅 11 클라우드 아키텍처2
클라우드환경에서의무중단서비스재배치

 재배치 준비 → VM 이관 → 서비스 재개 순으로 진행
```

### PDF 16쪽

[원본 PDF 16쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=16)

<details>
<summary>16쪽 원본 이미지</summary>

![클라우드컴퓨팅 11강 PDF 16쪽](materials/lecture-pages/lecture-11/page-016.jpg)

</details>

```text
클라우드 컴퓨팅 11 클라우드 아키텍처2
가상디스크이관

 로컬 스토리지 또는 비공유 디스크
  VM과 함께 디스크의 저장 데이터를 신규 환경으로 이관
  저장된 데이터가 많을수록 이관 시간이 증대
 원격 공유 디스크
  신규 VM이 기존 공유 디스크에 연결되도록 설정을 전환
  디스크 데이터를 직접 이동하지 않는 경우가 많아 이관 시간이
  상대적으로 짧음
 스토리지 이관의 의미
  VM 재배치의 마지막 단계는 디스크 데이터의 이관이나
  연결 전환으로 완료
  디스크의 위치와 구성에 따라 전체 재배치 시간이 상이
```

### PDF 17쪽

[원본 PDF 17쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=17)

<details>
<summary>17쪽 원본 이미지</summary>

![클라우드컴퓨팅 11강 PDF 17쪽](materials/lecture-pages/lecture-11/page-017.jpg)

</details>

```text
04

  실습하기
키 자격 모음 만들기
```

### PDF 18쪽

[원본 PDF 18쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=18)

<details>
<summary>18쪽 원본 이미지</summary>

![클라우드컴퓨팅 11강 PDF 18쪽](materials/lecture-pages/lecture-11/page-018.jpg)

</details>

```text
정리하기

 오토 스케일링은 서버의 추가와 제거를 자동화하는 수평 스케일링 기술이다.
 클라우드 사용량 모니터는 리소스 사용량을 감시하고, 자동화된 확장 리스너는
 임곗값에 따라 VM을 추가하거나 반환한다.
 클라우드 버스팅은 프라이빗 클라우드가 처리하기 어려운 일부 워크로드를
 퍼블릭 클라우드로 일시적으로 이관하는 기술이다.
 버스트 아웃은 퍼블릭 클라우드로 처리 범위를 확장하는 과정이고, 버스트 인은
 퍼블릭 클라우드 리소스를 반환하는 과정이다.
 무중단 서비스 재배치는 다중화와 페일오버를 이용하여 유지보수나 시스템
 이관 중 발생하는 다운 타임을 최소화한다.
 다중화 방식은 액티브-액티브와 액티브-스탠바이로 구분되며,
 액티브-스탠바이는 핫·웜·콜드 방식으로 나뉜다.
 VM 이관 시 실행 상태와 OS·애플리케이션 환경을 이전하고, 디스크와 로드
 밸런서 등의 연결을 신규 VM으로 전환한다.
```

### PDF 19쪽

[원본 PDF 19쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_11%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=19)

<details>
<summary>19쪽 원본 이미지</summary>

![클라우드컴퓨팅 11강 PDF 19쪽](materials/lecture-pages/lecture-11/page-019.jpg)

</details>

```text
클라우드컴퓨팅
 12           다음시간 안내
클라우드 컴퓨팅의
미래
```
