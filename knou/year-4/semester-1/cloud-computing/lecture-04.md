# 4강. 클라우드 컴퓨팅의 단점과 적용 사례

- 과목: 클라우드컴퓨팅
- 원본: [강의 PDF](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf) · 17쪽
- 작성 방식: PDF 기반 핵심 정리 + 전체 페이지 변환

## 핵심 정리

특정 CSP에 최적화할수록 재설계와 이전 비용이 커질 수 있다. 도입 단계부터 이식성과 종료 전략을 검토해야 한다.

강의는 데이터 보안의 공유책임을 설명한다. 서비스 모델에 따라 분담은 달라지며 사용자의 설정과 데이터 관리 책임을 확인해야 한다.

## 복습 질문

1. 독자 API와 데이터 형식 때문에 다른 CSP로 이전하기 어려워진 상태는?
2. 다음 설명은 옳은가? 클라우드로 이전하면 사용자에게 남는 데이터 보안 책임은 전혀 없다.

<details>
<summary>정답과 해설</summary>

1. **벤더 락인** 특정 CSP에 최적화할수록 재설계와 이전 비용이 커질 수 있다. 도입 단계부터 이식성과 종료 전략을 검토해야 한다.
2. **X** 강의는 데이터 보안의 공유책임을 설명한다. 서비스 모델에 따라 분담은 달라지며 사용자의 설정과 데이터 관리 책임을 확인해야 한다.

</details>

## PDF 전체 강의 내용

아래는 원본의 모든 페이지를 순서대로 옮긴 자료입니다. 페이지별 이미지는 수식·도표·코드의 배치를 보존합니다. 변환 텍스트는 PDF 텍스트 추출 결과로 수식·표의 배치나 읽기 순서가 달라질 수 있습니다. 정확한 표기와 시각 정보는 각 페이지 이미지 또는 PDF를 확인하세요.

원본 PDF와 페이지 이미지는 `materials/` 아래에 있어 Git 추적에서 제외됩니다.

### PDF 1쪽

[원본 PDF 1쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=1)

<details>
<summary>1쪽 원본 이미지</summary>

![클라우드컴퓨팅 4강 PDF 1쪽](materials/lecture-pages/lecture-04/page-001.jpg)

</details>

```text
04  클라우드컴퓨팅
클라우드 컴퓨팅의
단점과 적용 사례
```

### PDF 2쪽

[원본 PDF 2쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=2)

<details>
<summary>2쪽 원본 이미지</summary>

![클라우드컴퓨팅 4강 PDF 2쪽](materials/lecture-pages/lecture-04/page-002.jpg)

</details>

```text
학습목차


  1 클라우드 컴퓨팅의 단점과도입 고려사항

 2 클라우드 컴퓨팅의 적용 사례

 3   [실습] 가상머신 생성및관리
```

### PDF 3쪽

[원본 PDF 3쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=3)

<details>
<summary>3쪽 원본 이미지</summary>

![클라우드컴퓨팅 4강 PDF 3쪽](materials/lecture-pages/lecture-04/page-003.jpg)

</details>

```text
01

클라우드 컴퓨팅의 단점과 도입 고려사항
```

### PDF 4쪽

[원본 PDF 4쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=4)

<details>
<summary>4쪽 원본 이미지</summary>

![클라우드컴퓨팅 4강 PDF 4쪽](materials/lecture-pages/lecture-04/page-004.jpg)

</details>

```text
클라우드 컴퓨팅 04 클라우드 컴퓨팅의 단점과 적용 사례
클라우드는모든상황에서최선인가?

 클라우드는 온프레미스보다 안전하고 경제적인 환경을
 제공할 수 있으나 모든 시스템에서 항상 우수하다고 단정
 불가
  데이터 특성, 업무 중요도, 운영 방식에 따라 적합성이 상이
  도입 전에 보안·책임·이식성·비용·규제를 종합적으로 검토
 단점은 도입을 포기할 이유가 아니라 사전에 관리해야 할
 제약과 위험
```

### PDF 5쪽

[원본 PDF 5쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=5)

<details>
<summary>5쪽 원본 이미지</summary>

![클라우드컴퓨팅 4강 PDF 5쪽](materials/lecture-pages/lecture-04/page-005.jpg)

</details>

```text
클라우드 컴퓨팅 04 클라우드 컴퓨팅의 단점과 적용 사례
확장된보안위협과공유책임

 CSP는 전문 보안 인력과 체계화된 운영 절차를 보유
  규제와 대규모 보안 투자를 통해 높은 보안 역량을 제공
 데이터 보안의 책임이 CSP와 공유
  기업의 데이터가 클라우드의 리소스에 저장·처리
 보안 취약점(vulnerability) 증가
  CSP와 사용자를 연결하는 네트워크의 단절, 통신 도청,
  중간자 공격, 스푸핑 등의 공격 위험이 증가
```

### PDF 6쪽

[원본 PDF 6쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=6)

<details>
<summary>6쪽 원본 이미지</summary>

![클라우드컴퓨팅 4강 PDF 6쪽](materials/lecture-pages/lecture-04/page-006.jpg)

</details>

```text
클라우드 컴퓨팅 04 클라우드 컴퓨팅의 단점과 적용 사례
책임소재의불분명

 데이터가 실제 처리·저장되는 위치의 파악이 어렵고
 지리적 거리와 전달 단계 증가로 지연시간과 대역폭 제약
 사용자는 물리 리소스에 대한 관리·제어 권한이 제한
  장애 발생 시 원인 규명과 직접 복구가 불가능
   SLA, 대응 절차와 책임 분장을 계약·운영체계에 반영 필요
```

### PDF 7쪽

[원본 PDF 7쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=7)

<details>
<summary>7쪽 원본 이미지</summary>

![클라우드컴퓨팅 4강 PDF 7쪽](materials/lecture-pages/lecture-04/page-007.jpg)

</details>

```text
클라우드 컴퓨팅 04 클라우드 컴퓨팅의 단점과 적용 사례
제한된이식성과벤더락인

 제한된 산업 표준 또는 국제 표준의 부재
  CSP 마다 서비스 구성, 관리 방식, API, 네트워크·보안
  모델과 데이터 형식도 상이
 특정 CSP의 독자 서비스에 최적화할수록 종속성이 증가
  타 CSP로 이전 시 데이터와 애플리케이션 재설계가요구
  구축된 CSP에 종속된 솔루션으로 lock-in 가능
 도입 단계부터 이식성·종료 전략과 대체 서비스 가능성
 검토 필요
```

### PDF 8쪽

[원본 PDF 8쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=8)

<details>
<summary>8쪽 원본 이미지</summary>

![클라우드컴퓨팅 4강 PDF 8쪽](materials/lecture-pages/lecture-04/page-008.jpg)

</details>

```text
클라우드 컴퓨팅 04 클라우드 컴퓨팅의 단점과 적용 사례
과도한비용지출

 사용량 기반 OpEx 구조를 활용하여 비용 절감 가능
 상황에 따라 온프레미스가 경제적
  장기간 일정한 고부하 운영 시
  데이터 마이그레이션과 기존 시스템 수정 비용
 월 이용요금이 아닌 총소유비용(TCO)을 기준으로 비교
```

### PDF 9쪽

[원본 PDF 9쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=9)

<details>
<summary>9쪽 원본 이미지</summary>

![클라우드컴퓨팅 4강 PDF 9쪽](materials/lecture-pages/lecture-04/page-009.jpg)

</details>

```text
클라우드 컴퓨팅 04 클라우드 컴퓨팅의 단점과 적용 사례
규제와법적이슈

 인프라 이전이 아니라 규제 준수 관점의 시스템 재설계
  업무 중요도와 데이터 민감도에 따라 적용 가능 범위 결정
  개인정보·신용정보·고유식별정보 처리 여부를 사전에 검토
  산업 규제와 조직의 보안정책을 충족하는 배포 모델 선택
 「클라우드컴퓨팅법」은 클라우드 활용 촉진과 이용자
 보호의 법적 기반
 금융권은 「전자금융감독규정」 을 개정, 업무 중요도에
 따라 클라우드 이용을 차등 적용
  연구·개발 분야를 중심으로 망분리 규제 단계적 완화
 국정원의 N2SF는 업무정보를 기밀·민감·공개로
 분류하고 보안통제를 차등 적용
```

### PDF 10쪽

[원본 PDF 10쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=10)

<details>
<summary>10쪽 원본 이미지</summary>

![클라우드컴퓨팅 4강 PDF 10쪽](materials/lecture-pages/lecture-04/page-010.jpg)

</details>

```text
02

클라우드 컴퓨팅의 적용 사례
```

### PDF 11쪽

[원본 PDF 11쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=11)

<details>
<summary>11쪽 원본 이미지</summary>

![클라우드컴퓨팅 4강 PDF 11쪽](materials/lecture-pages/lecture-04/page-011.jpg)

</details>

```text
클라우드 컴퓨팅 04 클라우드 컴퓨팅의 단점과 적용 사례
클라우드전환사례

 금융: Capital One(2020년)
  8개의 자체 운영 IDC를 폐쇄, AWS 클라우드로 전환
 소비재: Unilever(2023년)
   Azure 클라우드 플랫폼으로 18개월 간 대규모 이전,
  클라우드 전용 기업으로의 전환 발표
 제조: Siemens Digital Industries(미공개)
  노후화된 온프레미스 SAP 11개 시스템을 약 30개월에
  걸쳐 AWS로 단계적 이전
 항공 | Lufthansa Technik(2021년)
  프라이빗 클라우드 기반의 항공 정비 분석 플랫폼을 GCP
  로 무중단 전환 완료
```

### PDF 12쪽

[원본 PDF 12쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=12)

<details>
<summary>12쪽 원본 이미지</summary>

![클라우드컴퓨팅 4강 PDF 12쪽](materials/lecture-pages/lecture-04/page-012.jpg)

</details>

```text
클라우드 컴퓨팅 04 클라우드 컴퓨팅의 단점과 적용 사례
넷플릭스(Netflix)

 DB 오류로 서비스가 장시간 중단되는 문제를 겪은 후
 2008년에 클라우드 컴퓨팅으로 마이그레이션을 시작
  가용성, 신뢰성 문제 발생
 2015년 고객관련 서비스를 포함한 모든 서비스를 전면
 클라우드 시스템으로 전환
  이용 시간과 지역에 따라 컴퓨팅·저장 요구량이 크게 변화
  글로벌 서비스 제공에 필요한 가용성과 운영 유연성을 확보
 자체 스트리밍 기술을 보유하고 이를 클라우드 환경에
 구동하기 위해서 일정 수준의 제어 권한이 있는 IaaS
 선택
```

### PDF 13쪽

[원본 PDF 13쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=13)

<details>
<summary>13쪽 원본 이미지</summary>

![클라우드컴퓨팅 4강 PDF 13쪽](materials/lecture-pages/lecture-04/page-013.jpg)

</details>

```text
클라우드 컴퓨팅 04 클라우드 컴퓨팅의 단점과 적용 사례
넷플릭스시스템구조
```

### PDF 14쪽

[원본 PDF 14쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=14)

<details>
<summary>14쪽 원본 이미지</summary>

![클라우드컴퓨팅 4강 PDF 14쪽](materials/lecture-pages/lecture-04/page-014.jpg)

</details>

```text
클라우드 컴퓨팅 04 클라우드 컴퓨팅의 단점과 적용 사례

클라우드도입에따른변화

 2008년 대비 이용 회원 수 30배, 시청량은1,000배
 이상 증가
 수 만대의 가상 서버와 페타바이트급 저장 용량을 수
 분 내 처리
  자동화와 분산 구조를 활용한 운영 유연성
 넷플릭스 제공 영역
```

### PDF 15쪽

[원본 PDF 15쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=15)

<details>
<summary>15쪽 원본 이미지</summary>

![클라우드컴퓨팅 4강 PDF 15쪽](materials/lecture-pages/lecture-04/page-015.jpg)

</details>

```text
03

  실습하기
가상 머신 생성 및 관리
```

### PDF 16쪽

[원본 PDF 16쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=16)

<details>
<summary>16쪽 원본 이미지</summary>

![클라우드컴퓨팅 4강 PDF 16쪽](materials/lecture-pages/lecture-04/page-016.jpg)

</details>

```text
정리하기

 클라우드가 모든 환경에서 항상 최선은 아니며, 데이터 특성·업무 중요도·
 운영 방식에 따라 적합성이 달라진다.
 클라우드 보안은 CSP와 이용자가 역할과 책임을 나누는 공유 책임 구조이다.
 원격 이용과 멀티테넌시로 신뢰경계와 보안 고려 범위가 확대된다.
 낮은 직접 제어권한은 장애 원인 규명과 책임 소재를 복잡하게 할 수 있다.
 CSP별 서비스·API·데이터 형식의 차이는 이식성을 제한하고 벤더
 락인을 유발할 수 있다.
 클라우드 비용은 월 이용요금만이 아니라 이전·수정·운영 비용을 포함한
 총소유비용(TCO)으로 비교해야 한다.
 클라우드 전환은 금융·소비재·제조·항공 등 다양한 산업에서 전면 이전과
 단계적 이전의 형태로 진행되고 있다.
 넷플릭스 사례는 변동하는 글로벌 수요에 대응하려면 클라우드의
 확장성뿐 아니라 자동화·분산 구조와 운영역량이 함께 필요함을 보여 준다.
```

### PDF 17쪽

[원본 PDF 17쪽 열기](materials/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C%EC%BB%B4%ED%93%A8%ED%8C%85_04%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D.pdf#page=17)

<details>
<summary>17쪽 원본 이미지</summary>

![클라우드컴퓨팅 4강 PDF 17쪽](materials/lecture-pages/lecture-04/page-017.jpg)

</details>

```text
클라우드컴퓨팅
 05           다음시간 안내
클라우드 컴퓨팅의
특징
```
