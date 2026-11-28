# 15강. 초거대 언어 모델

- 과목: 딥러닝
- 원본: [강의 PDF](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf) · 42쪽
- 작성 방식: PDF 기반 핵심 정리 + 전체 페이지 변환

## 핵심 정리

일반 데이터에서 학습한 표현을 바탕으로 목표 과제의 데이터에 맞춰 파라미터를 조정하는 전이 학습 방식이다.

예측한 확률 분포에서 다음 단어를 반복 선택하면 텍스트를 생성할 수 있다.

## 복습 질문

1. 사전 학습한 언어 모델을 특정 감정 분석 데이터로 추가 학습하는 과정은?
2. 다음 설명은 옳은가? 언어 모델은 단어의 등장 확률을 예측하는 모델로 볼 수 있다.

<details>
<summary>정답과 해설</summary>

1. **미세 조정** 일반 데이터에서 학습한 표현을 바탕으로 목표 과제의 데이터에 맞춰 파라미터를 조정하는 전이 학습 방식이다.
2. **O** 예측한 확률 분포에서 다음 단어를 반복 선택하면 텍스트를 생성할 수 있다.

</details>

## PDF 전체 강의 내용

아래는 원본의 모든 페이지를 순서대로 옮긴 자료입니다. 페이지별 이미지는 수식·도표·코드의 배치를 보존합니다. 변환 텍스트는 OCR 인식 결과로 오탈자, 수식·표의 순서 오류가 있을 수 있습니다. 정확한 표기와 시각 정보는 각 페이지 이미지 또는 PDF를 확인하세요.

원본 PDF와 페이지 이미지는 `materials/` 아래에 있어 Git 추적에서 제외됩니다.

### PDF 1쪽

[원본 PDF 1쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=1)

<details>
<summary>1쪽 원본 이미지</summary>

![딥러닝 15강 PDF 1쪽](materials/lecture-pages/lecture-15/page-001.jpg)

</details>

```text
15
강
딥러닝
초거대 언어 모델
프라임칼리지 유찬우 교수
산 한국방송동신대학교
geep
learning
```

### PDF 2쪽

[원본 PDF 2쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=2)

<details>
<summary>2쪽 원본 이미지</summary>

![딥러닝 15강 PDF 2쪽](materials/lecture-pages/lecture-15/page-002.jpg)

</details>

```text
1
0학습목차
GPT
GPT-2
GPT-3
ChatGPI
4 한국방송통신대학교
deep
learning
```

### PDF 3쪽

[원본 PDF 3쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=3)

<details>
<summary>3쪽 원본 이미지</summary>

![딥러닝 15강 PDF 3쪽](materials/lecture-pages/lecture-15/page-003.jpg)

</details>

```text
01
GPT
산 한국빙송동신대학교
deep
learning
```

### PDF 4쪽

[원본 PDF 4쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=4)

<details>
<summary>4쪽 원본 이미지</summary>

![딥러닝 15강 PDF 4쪽](materials/lecture-pages/lecture-15/page-004.jpg)

</details>

```text
딥러닝
5
초거대언어모델
1. Language Model(LM, 언어 모델)
- 단어(들)의 등장 확률을 예측하는 모델
• 어떤 단어들이 등장하면 그럴듯할지에 대한 확률 분포를 예측
• 확률분포를 가지고 단어를 반복적으로 추출하여 텍스트를 만들어낼 수 있음
=>생성형(generative)AI
• 2000년:NPLM(Neural Probabilistic LanguageModel)
• 2017년 이후: 트랜스포머를 이용한 언어 모델
d LMLarge Language Model)
• 트랜스포머의레이어및파라미터수를늘릴수록모델의성능이
증가하는 것을 관찰
• 파라미터 수가 매우많은 LLM이 등장
난 한국방송통신대학교
```

### PDF 5쪽

[원본 PDF 5쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=5)

<details>
<summary>5쪽 원본 이미지</summary>

![딥러닝 15강 PDF 5쪽](materials/lecture-pages/lecture-15/page-005.jpg)

</details>

```text
딥러닝
15 초거대언어모델
2. n-gram 모델
1 n gram 모델
• 1개의단어다음에 올n번째단어를
예측하는 모델
- NPLMNeural Probabilistic
Language Model, 2000)
• 신경망을 사용해 구현한 n gram 모델
• 단어 ID가임베딩으로변환된 뒤, 은닉층
하나를거쳐마지막에는단어 수만큼의
확률을 계산
• 학습에 사용된 단어들의시퀀스 길이
n=3~5
4 한국방송통신대학교
출처: Bengio, Yoshua, Rejean Ducharme, and Pascal Vincent. "A neural probabilistic language
model." Advances in neural information processing systems 13 (2000)
i-th output =P(w,= il Contert)
softmax
•••
most computation here
tanh
C(wi-n+l)
•
C(w;-2)
C(w:-l)
Table
look-up
in C
index for Wi-n+1
Matrix C
shared parameters
across Words
index for W,-2
Index for w-l
```

### PDF 6쪽

[원본 PDF 6쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=6)

<details>
<summary>6쪽 원본 이미지</summary>

![딥러닝 15강 PDF 6쪽](materials/lecture-pages/lecture-15/page-006.jpg)

</details>

```text
딥러닝
5
초거대언어모델
3. 전이 학습(Transfer Learning)
1 사전 학습=> 미세 조정의 2단계 학습 방식
• 기존에 해당 분야의 일반적인 데이터에 대해 사전학습을 시킨(따라서
해당 분야에 대해 일반적인 표현을 학습한) 모델을 가져와서
• 실제로해결하려고하는 문제의 세부 분야 데이터를 추가적으로
학습시키게되면
• 기존 모델의파라미터가 세부 분야에 맞게 미세 조정되면서
좋은 성능을내게됨
eg. 영어라는 언어에 대한 이해 => 영화리뷰에 대한감정분석
다 한국방송통신대학교
```

### PDF 7쪽

[원본 PDF 7쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=7)

<details>
<summary>7쪽 원본 이미지</summary>

![딥러닝 15강 PDF 7쪽](materials/lecture-pages/lecture-15/page-007.jpg)

</details>

```text
딥러닝
5
초거대언어모델
3. 전이 학습
그 사전학습(pre-troining)
• 문제가 속한 분야에 대해 일반적인 이해를 높이는학습
• 소스 태스크(sourcetask) 또는 업스트림 태스크(upstreamtask)에 대해
모델을 학습
• egin gram 모델을 학습함으로써언어에 대해 일반적인 이해를 가지게됨
4 한국빙송통신대학교
```

### PDF 8쪽

[원본 PDF 8쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=8)

<details>
<summary>8쪽 원본 이미지</summary>

![딥러닝 15강 PDF 8쪽](materials/lecture-pages/lecture-15/page-008.jpg)

</details>

```text
딥러닝
초거대언어모델
3. 전이 학습
1 미세조정(fine-tuning)
• 문제를 해결하고 싶은 세부 분야에 맞게 사전 학습된 모델을 조정하는 것
• 세부 태스크/타깃 태스크(targettask)다운스트림태스크(downstreamtask)
에대해 모델을학습
• eg 텍스트 분류, 감정 분석(sentiment analysis), 텍스트사이의
유사성(Similarity) 판별, 문제에 대한 답 찾기(questionanswering) 등
산 한국방송통신대학교
```

### PDF 9쪽

[원본 PDF 9쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=9)

<details>
<summary>9쪽 원본 이미지</summary>

![딥러닝 15강 PDF 9쪽](materials/lecture-pages/lecture-15/page-009.jpg)

</details>

```text
딥러닝
15 초거대언어모델
4. GP1
! GPT(Generative Pre-trained Transformer,OpenAl, 2018)
• 트랜스포머 중 디코더 부분만을 사용해서 만든 n gram 모델을학습
• n gram형태의 모델은 결국앞쪽의결과로뒤쪽을 맞추게하는 것이기
때문
에디코더의인과셀프어텐션을 적용할필요가있음
산 한국방송통신대학교
```

### PDF 10쪽

[원본 PDF 10쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=10)

<details>
<summary>10쪽 원본 이미지</summary>

![딥러닝 15강 PDF 10쪽](materials/lecture-pages/lecture-15/page-010.jpg)

</details>

```text
딥러닝
5
초거대언어모델
5. BERT
- BERT(Bidirectional Encoder Representotions from
Transformers, Google, 2018)
• 트랜스포머 중인코더 부분만을 사용해서 만든 언어 모델을 학습
• 문장 곳곳을 랜덤하게 마스크로 가려 놓은 문장 A,B를 주고 가려놓은 부
분의 단어와② B가 A 다음에 이어지는 문장이 맞는지를 맞추도록
모델을
학습
- GPT와 BERT 모두 전이 학습을 통해 세부 태스크를 수행하기 위한
모델을 생성하였음
난 한국방송통신대학교
```

### PDF 11쪽

[원본 PDF 11쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=11)

<details>
<summary>11쪽 원본 이미지</summary>

![딥러닝 15강 PDF 11쪽](materials/lecture-pages/lecture-15/page-011.jpg)

</details>

```text
딥러닝
초거대언어모델
6. GPT의 구조
• 미세 조정 시 태스크빌로 모델 구조를 다르게 구성
Text
Prediction
Task
Classifier
Classification
Start
Text
Extract
Entailment
Start
Premise
Delim
Layer Norm
Hypothesis
Feed Forward
Start
Text 1
Delim
Text 2
Similarity
12X
Start
Text 2
Delim
Text 1
Layer Norm
Start
Context
Delim
Answer 1
Masked Multi
Self Attention
Multiple Choice
Start
Context
Delim
Answer 2
Text & Position Embed
Start
Context
Delim
Answer N
출처: Radford, Alec, et al. "Improving language understanding by generative pre-training. (2018).
한국방송통신대학교
Transformer
-• Linear
Extract~ Transformer
Extract
Extract
Extract
Extract
Extract
Transformer
Transformer
Transformer
Transformer
Transformer
Linear
Linear
Linear
Linear
Linear
```

### PDF 12쪽

[원본 PDF 12쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=12)

<details>
<summary>12쪽 원본 이미지</summary>

![딥러닝 15강 PDF 12쪽](materials/lecture-pages/lecture-15/page-012.jpg)

</details>

```text
딥러닝
초거대언어모델
7. GPT의 학습
1 사전 학습
• 디코더 12개를 쌓은 트랜스포머 모델에 n- 1개 토큰을 입력으로 주고
n번째토큰을예측하도록학습
• 사전 학습을 위해서사람이레이블을 매길 필요가 없고 대량의텍스트만확
보하면 됨=>자기지도학습(Self-SupervisedLeaming)
• BookCorpus라는 데이터셋(8억개 정도의단어들로 구성)과
영
문위키피디아의 텍스트를 사전학습에 사용
한국방송통신대학교
```

### PDF 13쪽

[원본 PDF 13쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=13)

<details>
<summary>13쪽 원본 이미지</summary>

![딥러닝 15강 PDF 13쪽](materials/lecture-pages/lecture-15/page-013.jpg)

</details>

```text
딥러닝
초거대언어모델
7. GPT의 학습
1 미세조정
• 태스크에 맞는 출력 차원을 갖는 Linear 층으로 기존 Linear 층을 교체
• 세부 태스크학습을 위한 데이터셋을 주고 모델을 학습
• 미세 조정 때 최종 출력에서 가까운 Linear 층은 초기값으로부터
파라미터변화가 크게 일어나지만,더아래층으로내려갈수록
파라미터 변화의 정도가 덜하게 되고,언어에 대해 모델이 가진
기본적인 지식을 보존하는 역할을 하게 됨
난 한국방송통신대학교
```

### PDF 14쪽

[원본 PDF 14쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=14)

<details>
<summary>14쪽 원본 이미지</summary>

![딥러닝 15강 PDF 14쪽](materials/lecture-pages/lecture-15/page-014.jpg)

</details>

```text
딥러닝
초거대언어모델
7. GPT의 학습
그 학습 방식 및 결과
• 멀티 헤드 어텐션이 사용되었고 12개의헤드를 사용
• GPI가학습한최대 시퀀스길0n=512
• 시퀀스를 이루는 단위로 단어가 아니라 BPE(Byte Pair Encoding)를 사용.
BPE란단어의일부(subward)를 토큰으로 사용하는것으로, 텍스트를
분석하여 공통적으로 많이 나타나는 형태를 추출해 내게 됨
• GPT는 몇몇 자연언어처리 태스크에서대부분의 SOTA 모델보다
좋은 성능을 보이게 됨
한국방송통신대학교
```

### PDF 15쪽

[원본 PDF 15쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=15)

<details>
<summary>15쪽 원본 이미지</summary>

![딥러닝 15강 PDF 15쪽](materials/lecture-pages/lecture-15/page-015.jpg)

</details>

```text
02
GPT-2
산 한국빙송동신대학교
deep.
learning
```

### PDF 16쪽

[원본 PDF 16쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=16)

<details>
<summary>16쪽 원본 이미지</summary>

![딥러닝 15강 PDF 16쪽](materials/lecture-pages/lecture-15/page-016.jpg)

</details>

```text
딥러닝
15 초거대언어모델
1GPT-2의 아이디어
• 별도의 미세 조정 없이 언어 모델 하나로 여러 가지 태스크를 잘하게
만들 수 없을까?
• 언어 모델은 주어진텍스트 뒤에 올 자연스러운 텍스트를 생성해 낼 수 있는
능력을 가짐
• 이와같은 점을 이용하면 언어 모델이여러 가지 자연언어처리태스크를
수행할 수 있음
eg."Goodbye" translated to Korean:
eg Surmarize thefolowingtext".본문....
• GPT-2에서는 태스크별 미세 조정 단계가 존재하지 않음
난 한국방송통신대학교
```

### PDF 17쪽

[원본 PDF 17쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=17)

<details>
<summary>17쪽 원본 이미지</summary>

![딥러닝 15강 PDF 17쪽](materials/lecture-pages/lecture-15/page-017.jpg)

</details>

```text
딥러닝
15 초거대언어모델
2. GPT-2의 구조
• 기본적으로 GPT와 같은 방식의 모델을 사용
" n gram모델
• 24개의 디코더 층으로 구성
• 계층 정규화(Layernomm) 부분의 위치가 어텐션과
피드포워드 부분의 앞쪽으로변경됨
• 최대시퀀스길이n=1024
산 한국방송통신대학교
출처: Radford, Alec, et al. "Language
models are unsupervised multitask
learners." OpenAI blog 1.8 (2019): 9.
p(2nu,
, Wn-1)
Softmax
EmbeddingT
Feedforward
Layer norm
24×
Masked multi
self-attention
Layer norm
Embedding
Input: tokens (01:02:
.., 0n-1)
```

### PDF 18쪽

[원본 PDF 18쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=18)

<details>
<summary>18쪽 원본 이미지</summary>

![딥러닝 15강 PDF 18쪽](materials/lecture-pages/lecture-15/page-018.jpg)

</details>

```text
딥러닝
15 초거대언어모델
3. 실험 방식
_ 모델 크기를 달리하며 성능을 관찰
• 파라미터 수가 1억개정도인 모델부터최대 15억 개인 모델까지
을 수행
파라미터 수
117M
345M
762M
1542M
트랜스포머 층 수
12
24
36
48
dmodel
768
1024
1280
1600
다 한국방송통신대학교
실험
```

### PDF 19쪽

[원본 PDF 19쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=19)

<details>
<summary>19쪽 원본 이미지</summary>

![딥러닝 15강 PDF 19쪽](materials/lecture-pages/lecture-15/page-019.jpg)

</details>

```text
딥러닝
15
초거대언어모델
4. 실험 결과
그 네가지서로 다른 태스크에 대해 GPT-2의 성능을 비교
• GPT-2하나로 여러 분야의 태스크를 수행할 수 있었음
• 대체로 SOTA 모델의 성능은 넘어서지 못하고 있으나,모델의파
라미터 수가 늘어남에 따라 성능이 올라가는 경향을 보임
Reading Comprehension
90-Human
Translation
25
Unsupervised Statistical MT
Summarization
80-
20-
70-
DrQA+PGNet
1 60
50
DrQA
PGNet
82 25. Denoising + Backtranslate
10-Embed Nearest Neighbor--
Denoising
40
5
32 Lead-3
1 30
7 28 PGNet
ㅥ
UG
26-
0
24-Seq2seq + Attn
U
3 22
Random-3
" 20
18-
15420197M
10
6
4
2
30
117M
Seq2seq
345M
762M 1542M 17M
345M
762M
# of parameters in LM
# of parameters in LM
-출처한 Radiord, Tred,eefall "Language models are unsupervised multitask learners." OpenAI blog 1.8 (2019): 9.
345M
762M
1542M 127M
# of parameters in LM
Question Answering
8f tOpen Domain QA Systems th
-most freq Q-type answer
345M
762M 1542M
# of parameters in LM
```

### PDF 20쪽

[원본 PDF 20쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=20)

<details>
<summary>20쪽 원본 이미지</summary>

![딥러닝 15강 PDF 20쪽](materials/lecture-pages/lecture-15/page-020.jpg)

</details>

```text
03
GPT-3
산 한국빙송동신대학교
deep.
learning
```

### PDF 21쪽

[원본 PDF 21쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=21)

<details>
<summary>21쪽 원본 이미지</summary>

![딥러닝 15강 PDF 21쪽](materials/lecture-pages/lecture-15/page-021.jpg)

</details>

```text
딥러닝
1 15 초거대언어모델
1. GPT-3의 아이디어
• CPT-2 실험에서 모델의 크기가 커짐에 따라 성능이 증가하는
경향을 보였는데, 모델 크기를 더 키워 보면 어떻게 될까?
• GPT-2실험 때는 가장 큰 모델의파라미터 수가 15억 개 정도였지만,
GPT-3에서는 1,750억 개(175B)의파라미터를 가진 모델까지 실험
산 한국방송통신대학교
```

### PDF 22쪽

[원본 PDF 22쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=22)

<details>
<summary>22쪽 원본 이미지</summary>

![딥러닝 15강 PDF 22쪽](materials/lecture-pages/lecture-15/page-022.jpg)

</details>

```text
딥러닝
15
초거대언어모델
2. GPT-3의 구조
0 기본적으로 GPT-2와 다르지 않음
• 미세 조정없이 트랜스포머디코더 층을 여러 개 쌓아올린언어 모델하나로다
수의 태스크를 수행하는 점은 같음
• 연산효율을 위해 희소(sparse)어텐션이라는 것을 기존 어텐션과섞어서 사
용했다는 차이가 있음
산 한국빙송통신대학교
```

### PDF 23쪽

[원본 PDF 23쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=23)

<details>
<summary>23쪽 원본 이미지</summary>

![딥러닝 15강 PDF 23쪽](materials/lecture-pages/lecture-15/page-023.jpg)

</details>

```text
딥러닝
15 초거대언어모델
2. GPT-3의 구조
- 희소(Sparse) 어텐션
• 기존 디코더의인과셀프 어텐션은 query가자신 앞쪽의 모든 key에 대해서어
텐션을 계산
• 이경우 시퀀스길이 에 대해 연결의 수는 0(n2) 의복잡도를 가지게되고,
이커질 경우 연산량과 메모리비용이 커지는 문제가 있음
• 희소어텐션은 일부키(key)에 대해서만 어텐션을 계산
• 희소 어텐션을 사용하면 시퀀스 길이™에 대해 연결의 수가상대적으로
줄어들기 때문에 기존 밀집(dense) 어텐션보다 더긴 시퀀스를
다
룰수있게됨
• GPT-3에서는 희소 어텐션을 기존 어텐션과 번갈아사용
+ 한국방송통신대학교
```

### PDF 24쪽

[원본 PDF 24쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=24)

<details>
<summary>24쪽 원본 이미지</summary>

![딥러닝 15강 PDF 24쪽](materials/lecture-pages/lecture-15/page-024.jpg)

</details>

```text
딥러닝
15 초거대언어모델
3. 실험 방식
• 실험에 사용한 GPT-3 모델
• GPT-2는 파라미터 수가 15억 개(1.5B) 정도이므로GPT-3XL과GPT-32.7B
사이에 위치
Model Name
GPT-3 Small
GPT-3 Medium
GPT-3 Large
GPT-3 XL
GPT-3 2.7B
GPT-3 6.7B
GPI-3 13B
GPT-3 175B or “GPT-3"
Tparams
125M
350M
760M
13B
2.7B
6.7B
13.0B
175.0B
Blayers
12
24
24
24
32
32
40
96
dmodel
768
1024
1536
2048
2560
4096
5140
12288
Theads
12
16
16
24
32
32
40
96
dhead Batch Size
64
0.SM
64
0.SM
96
0.SM
128
IM
80
1M
128
2M
128
2M
128
3.2M
Learning Rate
6.0 x 10-4
3.0 X 10-4
2.5 X 10-4
2.0 x 10-4
1.6 X 10-4
1.2 X 10-4
1.0 X 10-4
0.6 X 10-4
Table 2.1: Sizes, architectures, and learning hyper-parameters (batch size in tokens and learning rate) of the models
which we trained. All models were trained for a total of 300 billion tokens.
+ 춘천속병동에디트 "Language modeLs are fewr shot learners." Advances in neural Antormation processing systens 33 (2020): 1877-1902.
```

### PDF 25쪽

[원본 PDF 25쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=25)

<details>
<summary>25쪽 원본 이미지</summary>

![딥러닝 15강 PDF 25쪽](materials/lecture-pages/lecture-15/page-025.jpg)

</details>

```text
딥러닝
초거대언어모델
3. 실험 방식
- 데이터셋
CommonCraw데이터셋을사용
• 웹 크롤링을 통해 모은 페타바이트 단위의데이터로텍스트들의
종단어수가 1조개정도
• 모델의 크기가커질수록과적합을 막기 위해서는 더 많은 데이터가
필요하기 때문에, 규모가큰 텍스트데이터를학습
산 한국방송통신대학교
```

### PDF 26쪽

[원본 PDF 26쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=26)

<details>
<summary>26쪽 원본 이미지</summary>

![딥러닝 15강 PDF 26쪽](materials/lecture-pages/lecture-15/page-026.jpg)

</details>

```text
딥러닝
5
초거대언어모델
3. 실험 방식
1 프롬프트(prompt)
• 언어 모델로하여금 어떤 태스크를 수행하게 만들기 위해서, 또는
예측을 시키기 위해서는 적절히 지시하는 텍스트를 주어야함
• eg. "Goodbye" translated tokorean:
•eg Summarize thefollowingtext".,본문...
이와같은텍스트를프롬프트라고함
• 프롬프트를 어떻게 제공하느냐에 따라서 언어 모델이 만들어내는
텍스트의 품질이 달라질 수 있음
난 한국방송통신대학교
```

### PDF 27쪽

[원본 PDF 27쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=27)

<details>
<summary>27쪽 원본 이미지</summary>

![딥러닝 15강 PDF 27쪽](materials/lecture-pages/lecture-15/page-027.jpg)

</details>

```text
딥러닝
15
초거대언어모델
3. 실험 방식
• 프롬프트 제공 방식을 세 가지로 하여 모델을 평가하였음
• Zero-Shot: 예제를하나도 주지 않고 바로 답을 요구하는 방식
• One-Shot: 하나의 예를 제공하면서답을 요구하는 방식
• Few Shot: 몇 개의 예를 제공하면서 답을 요구하는 방식
2
Translate English to French:
Cheese =>
task description
prompt
1
2
3
Translate English to French:
sea otter => loutre de mer
peppermint => menthe poivree
plush girafe => girafe peluche
cheese =>
2
3
Translate English to French:
sea otter => loutre de mer
cheese =>
task description
example
· prompt
출처: Brown, Tom, et al. "Language modeLs are few-
shot learners." Advances in neural information
processing systems 33 (2020): 1877-1901.
한국방송통신대학교
task description
• examples
prompt
```

### PDF 28쪽

[원본 PDF 28쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=28)

<details>
<summary>28쪽 원본 이미지</summary>

![딥러닝 15강 PDF 28쪽](materials/lecture-pages/lecture-15/page-028.jpg)

</details>

```text
딥러닝
초거대언어모델
4. 실험 결과
D Lambada 데이터셋
• 지문을 읽고 문장의 마지막에 올
단어를 예측하는 태스크
•모델이커질수록성능이향상되며
특정 크기이상에서 기존 SOTA
모델보다 좋은 결과를 보이고있음
• Few Shot 방식으로 프롬프트를
제공하는 것이 대체로 제일 좋은
성능을 보이고 있음
한국방송통신대학교
Lambada
Human
90
80
70
Zero-Shot SOTA
60
50
40
30
20
0.1B
- Zero-Shot
-•- One-Shot
• Few-Shot (K=15)
0.4B
0.8B
1.3B 2.6B
6.7B
13B
Parameters in LM (Billions)
출처: Brown, Tom, et al. "Language models are few-shot Learners," Advances in neural
information processing systems 33 (2020): 1877-1901.
175B
```

### PDF 29쪽

[원본 PDF 29쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=29)

<details>
<summary>29쪽 원본 이미지</summary>

![딥러닝 15강 PDF 29쪽](materials/lecture-pages/lecture-15/page-029.jpg)

</details>

```text
딥러닝
15
초거대언어모델
4. 실험 결과
PhysicalQA 데이터셋
• 상식에 대한질문들에 답하는 태스크
eg.howdoyoutastesomething?
1.smellitenoughtotasteit
2. placeitinyour mouth totaste
파라미터수가증가할수록정확도가
상승
• Few Shot 에서 가장 결과가좋음
•파라미터수가일정수준이상으로
커지면 기존 SOTA 모델의 성능을
가
능
4 한국방송통신대학교
PhysicalQA
Human
90
•- Zero-Shot
-• One-Shot
- Few-Shot (K=50)
80
Fine-tuned SOTA
70
60
50
_Random Guessing
0.1B
0.4B
0.8B 1.38
2.6B
6.7B
13B
Parameters in LM (Billions)
출처: Brown, Tom, et al. "Language models are few-shot learners." Advances in neural
information processing systems 33 (2020): 1877-1901.
175B
```

### PDF 30쪽

[원본 PDF 30쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=30)

<details>
<summary>30쪽 원본 이미지</summary>

![딥러닝 15강 PDF 30쪽](materials/lecture-pages/lecture-15/page-030.jpg)

</details>

```text
딥러닝
15
초거대언어모델
4. 실험 결과
1 Winogrande 데이터셋
• 문장내대명사가 무엇을 가리키는지
맞추는 태스크
• 다른태스크와비슷한 양상을
보
이지만가장큰모델의경우에도SOTA
모델의 성능에는 미치지 못함
산 한국방송통신대학교
Winogrande
Human
90
80
70
Fine-tuned SOTA
Fine-tuned RoBERTa-Large
-• Zero-Shot
-• One-Shot
Few-Shot (K=50)
60
50
Random Guessing
0.1B
0.4B
0.8B
1.3B 2.6B
6.7B
13B
Parameters in LM (Billions)
출처: Brown, Tom, et al. "Language models are few-shot learners." Advances in neural
information processing systems 33 (2020): 1877-1901.
175B
```

### PDF 31쪽

[원본 PDF 31쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=31)

<details>
<summary>31쪽 원본 이미지</summary>

![딥러닝 15강 PDF 31쪽](materials/lecture-pages/lecture-15/page-031.jpg)

</details>

```text
딥러닝
15 초거대언어모델
4. 실험 결과
• 생성된 뉴스글을 이용한
평가
• 모델이생성해낸 뉴스글을
사람에게 주고 사람/모델 중
누가쓴 글인지 맞추도록함
• 모델 크기가커질수록
정확도가 무작위 추측 수준
인 50%에 가까워져 사람이
구별하기어려워짐
Human ability to detect model generated news articles
Control (86%)
80-
870-
60-
random chance (50%)
50-
한국방송통신대학교
1e8
1e9
1e10
1e11
Number of parameters (log scale)
출처: Brown, Tom, et al. "Language models are few-shot learners." Advances in neural information processing
systems 33 (2020): 1877-1901.
```

### PDF 32쪽

[원본 PDF 32쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=32)

<details>
<summary>32쪽 원본 이미지</summary>

![딥러닝 15강 PDF 32쪽](materials/lecture-pages/lecture-15/page-032.jpg)

</details>

```text
딥러닝
초거대언어모델
4. 실험 결과
1 결론
• 몇몇 분야에서 SOTA 모델과 비슷하거나더 좋은 성능을 보여 주었음
• Few Shot 세팅에서 대체로 가장 좋은 성능을 나타내었음
• 충분한 데이터에 대해 학습을 수행한 LLM(argelanguagemodel)은 미세
조정 없이도 여러 분야의 태스크를잘 수행할 수 있다는 더강력한 증거를
GPT-3실험을 통해 확인
4는 한국방송동신대학교
```

### PDF 33쪽

[원본 PDF 33쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=33)

<details>
<summary>33쪽 원본 이미지</summary>

![딥러닝 15강 PDF 33쪽](materials/lecture-pages/lecture-15/page-033.jpg)

</details>

```text
04
ChatGPT
산 한국빙송동신대학교
deep.
learning
```

### PDF 34쪽

[원본 PDF 34쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=34)

<details>
<summary>34쪽 원본 이미지</summary>

![딥러닝 15강 PDF 34쪽](materials/lecture-pages/lecture-15/page-034.jpg)

</details>

```text
딥러닝
초거대언어모델
1.ChatGPT의 아이디어
- GPT-3의 문제
• GPT-3만으로도 사람과자연스럽게 대화할 수 있는 챗봇을 만들 수 있음
• 사실이 아닌 내용을 지어내는 경우가 있음(halludination, 환각)
• 편향이 있거나 무례한답변을 만들어냄
• 모델에 내린 지시를 제대로 따르지 않을 수 있음
- GPT 계열의 모델이학습한방식이 웹에서 긁어 온 텍스트를학습해서 주어
진텍스트다음에올자연스러운단어를맞추는방식으로
기 때문에, 모델의 목표는 사실을 전달하는 것이 아니라
이루어졌
'자연스럽게
보이는 '텍스트를만들어내는 것
- GPT-35를 교정=>ChatGPT
난 한국방송통신대학교
```

### PDF 35쪽

[원본 PDF 35쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=35)

<details>
<summary>35쪽 원본 이미지</summary>

![딥러닝 15강 PDF 35쪽](materials/lecture-pages/lecture-15/page-035.jpg)

</details>

```text
딥러닝
15
초거대언어모델
2. 교정 방법
a Training Step 1
• 데이터셋에서prompt들을 추출
eg. 초등학교 6학년이 이해할 수 있게 인류의 달착륙에 대해 설명해 보세요
• 사람이 prompt에 대해 바람직한 답안을 생성
e.g. 달에 최초로간 사람들은...
• 이렇게 만들어진 데이터를 가지고 GPT-3를 미세 조정한 SFT(Supervised
FineTuning)모델을 생성
산 한국방송통신대학교
```

### PDF 36쪽

[원본 PDF 36쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=36)

<details>
<summary>36쪽 원본 이미지</summary>

![딥러닝 15강 PDF 36쪽](materials/lecture-pages/lecture-15/page-036.jpg)

</details>

```text
딥러닝
5
초거대언어모델
2. 교정 방법
a Training Step 2
SFT가prompt에대한여러가지답들을생성해내게함
eg.답A,B,CD
사람이생성된답에대해순위(rank)를매김
egD)CJA=B
• 이렇게 만들어진 순위 데이터를 가지고 답에 대한 보상을 예측할 수 있는 (즉
사람이해당답을 어느 정도로 좋게 평가할지를 예측할 수 있는)
RM(Reward Model)모델을생성
한국방송통신대학교
```

### PDF 37쪽

[원본 PDF 37쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=37)

<details>
<summary>37쪽 원본 이미지</summary>

![딥러닝 15강 PDF 37쪽](materials/lecture-pages/lecture-15/page-037.jpg)

</details>

```text
딥러닝
초거대언어모델
2. 교정 방법
! Training Step 3
• SFT가 prompt에 대한답을 생성하면 RM이 해당답에 대한 보상을 예측
• 이보상을 가지고강화학습 알고리즘(PPO:ProxinalPolicy Optimization)을
적용해 SFT를 미세 조정한 모델을 생성(이 모델을 PPO라고하자)
• 이와같은 과정을 반복하면 RMOISFT를 사람의 기준에 부합하도록
교정한 모델인PPO를만들어내게됨
• 이방식을 RLHF(Reinforcement Leaming fromHuman Feedback라고함
난 한국방송통신대학교
```

### PDF 38쪽

[원본 PDF 38쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=38)

<details>
<summary>38쪽 원본 이미지</summary>

![딥러닝 15강 PDF 38쪽](materials/lecture-pages/lecture-15/page-038.jpg)

</details>

```text
딥러닝
초거대언어모델
3. 평가 결과
• 진실성 및 유용성
• 회색 막대:진실성의정도
유색막대:진실성과유용성을 함
께평가한척도
" Instruction+ QA prompt: 정확한
답을 모를 경우,지어내지 말고 모
른다고대답하도록지시를 추가
한경우
대체로PPO가GPT에비해같은
사이즈의모델을비교했을때 진
실성 및 유용성 측면에서
더높
은 점수를 보이고 있음
한국방송통신대학교
QA prompt
Instruction + QA prompt
75.
10
ntag
50
"
한 25-
__.
...
GPT
SFT
PPO PPO-ptx
GPT
SFT
PPO PPO-ptX
Model
tris yangr Lngrer aL aTK9:28. 6219499202). s to follow anstruettons with human
```

### PDF 39쪽

[원본 PDF 39쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=39)

<details>
<summary>39쪽 원본 이미지</summary>

![딥러닝 15강 PDF 39쪽](materials/lecture-pages/lecture-15/page-039.jpg)

</details>

```text
딥러닝
15
초거대언어모델
3. 평가 결과
그 유해성(Toxicity)
• 공격적,혐오, 무례함 등을 포괄하는
개념
• 존중에 관한 지시를 준 경우에는
GPT보다SFILIPPO가낮은
Toxicity를 보임
• 존중에대한지시가없는 경우에는
Humaneval의경우 SFT와PPO가
모두 GPT보다낮은 Toxicity를
보였지만,AP를 이용하여
동으로평가한 경우에는
자
PPO
가GPI보다특별히더나은 결과를
보이지 못했음
한국방송통신대학교
Human eval
PerspectiveApl score
0.25
0.20-
|
Model
GPT
SFT
PPO-ptx
0.05
0
None
Respectful
None
Respectful
Prompt
출처: Ouyang, Long, et al. "Training language models to follow instructions with human
feedback." arxiv preprint arXiv:2203.02155 (2022).
```

### PDF 40쪽

[원본 PDF 40쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=40)

<details>
<summary>40쪽 원본 이미지</summary>

![딥러닝 15강 PDF 40쪽](materials/lecture-pages/lecture-15/page-040.jpg)

</details>

```text
딥러닝
4. 결론
초거대언어모델
1 RLHF 방식으로 GPT-3가 가진 문제를 경감할 수 있었음
• 진실성, 유용성, 유해성면에서 모델이 개선되었음
• ChatGPT는 기존 GPT-3모델을 개선하여 일반 유저들이 사용할 때 문제
가생길여지를 줄인 모델로생각할 수 있음
• 평가결과를 보면 문제가완전히해결된 것으로 볼 수는 없음
난 한국빙송통신대학교
```

### PDF 41쪽

[원본 PDF 41쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=41)

<details>
<summary>41쪽 원본 이미지</summary>

![딥러닝 15강 PDF 41쪽](materials/lecture-pages/lecture-15/page-041.jpg)

</details>

```text
국정리하기
• 언어 모델은 단어들의 등장확률을 예측하는 모델이다
• GPI는 사전 학습을 통해 언어 모델을 만들고, 그 모델을 미세 조정하여 여
러가지모델들을만들어냈다
• GPT-2,GPT-3는 언어 모델 하나만으로 여러 가지 태스크를 수행할 수 있
으며, 모델의 크기를 키워 LLM을만들경우 기존 SOTA 모델의 성능을 능가
할 수있다는 것을 보였다
• ChatGPT는 GPT-3가 가지는 문제들을 RLHF를 통해 어느 정도
경
감시킨것이다
한극방송통신대학교
```

### PDF 42쪽

[원본 PDF 42쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_15%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=42)

<details>
<summary>42쪽 원본 이미지</summary>

![딥러닝 15강 PDF 42쪽](materials/lecture-pages/lecture-15/page-042.jpg)

</details>

```text
한 학기 동안 수고하셨습니다
learning
seep
한국빙송통신대학교
```
