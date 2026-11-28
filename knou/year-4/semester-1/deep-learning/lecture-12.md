# 12강. 순환 신경망 2

- 과목: 딥러닝
- 원본: [강의 PDF](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf) · 36쪽
- 작성 방식: PDF 기반 핵심 정리 + 전체 페이지 변환

## 핵심 정리

__init__에서 사용할 층과 상태를 정의하고 forward에서 그것들을 연결하여 입력의 계산 흐름을 기술한다.

층의 구성과 입력을 처리하는 순전파 절차는 구분된다. 정의한 층을 어떤 순서로 적용할지 명시해야 한다.

## 복습 질문

1. 강의의 nn.Module 구현에서 forward가 담당하는 것은?
2. 다음 설명은 옳은가? __init__에서 층을 선언하면 forward의 계산 흐름은 작성할 필요가 없다.

<details>
<summary>정답과 해설</summary>

1. **입력으로부터 출력을 계산하는 순전파 절차** __init__에서 사용할 층과 상태를 정의하고 forward에서 그것들을 연결하여 입력의 계산 흐름을 기술한다.
2. **X** 층의 구성과 입력을 처리하는 순전파 절차는 구분된다. 정의한 층을 어떤 순서로 적용할지 명시해야 한다.

</details>

## PDF 전체 강의 내용

아래는 원본의 모든 페이지를 순서대로 옮긴 자료입니다. 페이지별 이미지는 수식·도표·코드의 배치를 보존합니다. 변환 텍스트는 OCR 인식 결과로 오탈자, 수식·표의 순서 오류가 있을 수 있습니다. 정확한 표기와 시각 정보는 각 페이지 이미지 또는 PDF를 확인하세요.

원본 PDF와 페이지 이미지는 `materials/` 아래에 있어 Git 추적에서 제외됩니다.

### PDF 1쪽

[원본 PDF 1쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=1)

<details>
<summary>1쪽 원본 이미지</summary>

![딥러닝 12강 PDF 1쪽](materials/lecture-pages/lecture-12/page-001.jpg)

</details>

```text
12
강
딥러닝
RNN (2)
프라임칼리지 유찬우 교수
난 한국방송통신대학교
deep
learning
```

### PDF 2쪽

[원본 PDF 2쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=2)

<details>
<summary>2쪽 원본 이미지</summary>

![딥러닝 12강 PDF 2쪽](materials/lecture-pages/lecture-12/page-002.jpg)

</details>

```text
학습목차
파이토치
RNN을 이용한텍스트 분류
인코더-디코더
산 한국방송통신대학교
deep
learning
```

### PDF 3쪽

[원본 PDF 3쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=3)

<details>
<summary>3쪽 원본 이미지</summary>

![딥러닝 12강 PDF 3쪽](materials/lecture-pages/lecture-12/page-003.jpg)

</details>

```text
01
파이토치
난 한국빙송통신대학교
deep
learning
```

### PDF 4쪽

[원본 PDF 4쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=4)

<details>
<summary>4쪽 원본 이미지</summary>

![딥러닝 12강 PDF 4쪽](materials/lecture-pages/lecture-12/page-004.jpg)

</details>

```text
딥러닝
12 RAND
1. PyTorch(파이토치)
a PyTorch는 Meta에서 개발한 딥러닝 프레임워크
" Python 기반으로 작성되어 사용이 쉽고 직관적
- NumPy와 유사한 문법으로 텐서 연산을 수행하지만, GPU를
활용할 수 있음
• 텐서(tensor): N차원 배열을 일반화한 자료 구조
1 연구용 교육용으로 널리 사용됨
난 한국방송통신대학교
```

### PDF 5쪽

[원본 PDF 5쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=5)

<details>
<summary>5쪽 원본 이미지</summary>

![딥러닝 12강 PDF 5쪽](materials/lecture-pages/lecture-12/page-005.jpg)

</details>

```text
딥러닝
기
RAN2
2. PyTorch 모델 정의의 기본 구조
I import torch
2 import torch.nn as nn
3
5
6
7
8
9
10
11
12
13
14
15
16
17
4 한국방송통신대학교
class MyModel(nn.Module): # 기본 모델 클래스인 nn.Module 을 상속
def __init_(self):
super(MyModel, self).__init__()
# 모델의 구조(층, 파라미터 등)를 정의하는 부분
self.linear = nn.Linear(10, 5)
self.relu = nn.ReLU()
def forward(self, X):
# 데이터를 실제로 흘려보내는 계산 과정을 정의하는 부분
out = self.linear(X)
out = self.relu(out)
return out
```

### PDF 6쪽

[원본 PDF 6쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=6)

<details>
<summary>6쪽 원본 이미지</summary>

![딥러닝 12강 PDF 6쪽](materials/lecture-pages/lecture-12/page-006.jpg)

</details>

```text
딥러닝
12 ANNO
2. PyTorch 모델 정의의 기본 구조
_init_0의 역할- 모델의 구성 정의 단계
• 모델이 처음생성될때한번만실행됨
• 신경망의구조(레이어,연산,하이퍼피라미터 등)를 정의
• 모델의 설계도(구조)를 만드는 부분
• 건축가가건물의 도면을 그리는 단계
• Keras의_init_0과같음
난 한국빙송통신대학교
```

### PDF 7쪽

[원본 PDF 7쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=7)

<details>
<summary>7쪽 원본 이미지</summary>

![딥러닝 12강 PDF 7쪽](materials/lecture-pages/lecture-12/page-007.jpg)

</details>

```text
딥러닝
12 RAN2
2. PyTorch 모델 정의의 기본 구조
a forward0의 역할 -데이터 흐름(순전파) 정의 단계
• 입력 데이터가 들어왔을 때 어떻게 계산되는지를정의
•입력이들어올때마다실행
•_initL_0에서 정의한층(ayer)을 사용해 입력을 변환
• 순전파(forwardpropagation)과정을 기술
• 모델 호출시(model()자동으로 forward0가실행됨
• 건물이 완성된 뒤, 사람이 실제로 그안을 지나가는 경로를
설정하는 단계
• Keras의 call0 에 대응
한국방송통신대학교
```

### PDF 8쪽

[원본 PDF 8쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=8)

<details>
<summary>8쪽 원본 이미지</summary>

![딥러닝 12강 PDF 8쪽](materials/lecture-pages/lecture-12/page-008.jpg)

</details>

```text
딥러닝
12 RAN2
3.PyTorch의 autograd(자동 편미분)
• 연산 과정을 추적하고, 그 결과로부터 그래디언트(gradient)
를 자동으로 계산해주는 기능
• 연산을 수행할 때내부적으로 연산 그래프(Computotional
Graph)를 만들게 됨
1 backward0를 호출하면 그래프를 거꾸로 따라 올라가면서
미분값을 계산
산 한국방송통신대학교
```

### PDF 9쪽

[원본 PDF 9쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=9)

<details>
<summary>9쪽 원본 이미지</summary>

![딥러닝 12강 PDF 9쪽](materials/lecture-pages/lecture-12/page-009.jpg)

</details>

```text
딥러닝
121
RAND
3. PyTorch의 autograd
I import torch
2 # requires_grad=True를 설정해야 autograd가 작동함
3 x = torch.tensor(2.0, requires_grad=True)
4 y = torch.tensor(3.0, requires_grad=True)
5
6# 연산을 수행 (PyTorch는 그래프를 자동으로 생성)
7 Z = x**2 + y**3
8 print("z=", z)
9
10# 역전파(Backpropagation)
Z.backward() #
0z
11
음. 계산
12
14# 각 변수의 gradient(기울기) 확인
15 print("dz/dx=", x.grad) # Oz = 22= 4
16
17
print(dz/dy=", y.grad) 4음 = 302= 27
4 한국방송통신대학교
z = tensor(31., grad_fn=cAddBackwardo>)
dz/dx = tensor(4.)
dz/dy = tensor(27.)
```

### PDF 10쪽

[원본 PDF 10쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=10)

<details>
<summary>10쪽 원본 이미지</summary>

![딥러닝 12강 PDF 10쪽](materials/lecture-pages/lecture-12/page-010.jpg)

</details>

```text
딥러닝
12 ANN2
3. PyTorch의 autograd
I optimizer.zero_grad() # 이전 step의 gradient 초기화
2 output = model(input) # 순전파(forward)
loss = criterion(output, target) # 손실함수가 리턴하는 tensor 객체
4 loss.backward()
# 역전파(backpropagation)
5 optimizer. step()
# 파라미터 갱신
6
8
9
7 # 추론 시
with torch.no_grad():
y = model(input )
10
11
12
13
14
15
16
17
한국방송통신대학교
```

### PDF 11쪽

[원본 PDF 11쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=11)

<details>
<summary>11쪽 원본 이미지</summary>

![딥러닝 12강 PDF 11쪽](materials/lecture-pages/lecture-12/page-011.jpg)

</details>

```text
02
RNN을 이용한
텍스트 분류
난 한국빙송통신대학교
geep
learning
```

### PDF 12쪽

[원본 PDF 12쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=12)

<details>
<summary>12쪽 원본 이미지</summary>

![딥러닝 12강 PDF 12쪽](materials/lecture-pages/lecture-12/page-012.jpg)

</details>

```text
딥러닝
12 ANNO
1. Character-Level RNN
• 단어를 문자 단위로 입력받아 어느 언어 범주에 속하는지 분류
• 매 시점마다 단어를 이루는 하나의 문자를 입력으로 받는 RNN
산 한국방송통신대학교
```

### PDF 13쪽

[원본 PDF 13쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=13)

<details>
<summary>13쪽 원본 이미지</summary>

![딥러닝 12강 PDF 13쪽](materials/lecture-pages/lecture-12/page-013.jpg)

</details>

```text
딥러닝
12
RAND
2. Creating the Network
1
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
import torch.nn as nn
2 import torch.nn.functional as F
class CharRNN(nn.Module):
def.
-_init (self, input_size, hidden_size,output_size):
# input_size: 문자 수, output_size: 출력 클래스의 개수
super(CharRNN, self).__init-_()
self.rnn= nn.RNN(input_size, hidden_size)
self.h20 = nn.Linear(hidden_size, output_size)
self.softmax = nn. LogSoftmax(dim=1) # 10g 확률 형태, 손실함수로 NLLLOSS
def forward(self, line_tensor):
#rnn_out: (seq_len, batch, size), hidden: (1, batch, size)
rnn_out, hidden = self.rnn(line_tensor )
output = self.h20(hidden[0])
output = self.softmax(output)
return output
다 출처기대화해phitonth.org/tutorials/intermediate/char_rnn_classification_tutorial.html
```

### PDF 14쪽

[원본 PDF 14쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=14)

<details>
<summary>14쪽 원본 이미지</summary>

![딥러닝 12강 PDF 14쪽](materials/lecture-pages/lecture-12/page-014.jpg)

</details>

```text
딥러닝
RAN2
2. Creating the Network
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
n_hidden = 128
rnn = CharRNN(n_letters, n_hidden, len(alldata.labels_uniq))
print(rnn)
CharRNNC
(rnn): RNN(58, 128)
(h20): Linear(in_features=128, Out_features=18, bias=True)
(softmax): LogSoftmax(dim=1)
)
4울치해n.org/tutorials/intermediate/ char rm cLassification tutorial.ntml
```

### PDF 15쪽

[원본 PDF 15쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=15)

<details>
<summary>15쪽 원본 이미지</summary>

![딥러닝 12강 PDF 15쪽](materials/lecture-pages/lecture-12/page-015.jpg)

</details>

```text
딥러닝
RAN2
3. Training
1mport random
2
import numpy as np
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
def train(rnn, training_data, n_epoch = 10, n_batch_size = 64, report_every = 50,
learning_rate = 0.2, criterion= nn.NLLLoSS()) :
Learn on a batch of training_data for a specified number of iterations and
1 ! !
# Keep track of losses for plotting
current_loss = 0
all_losses = []
rnn.train() # 학습 모드로 전환(dropout, batch normalization 등이 학습 시 동작)
optimizer= torch.optim. SGD(rnn.parameters(), Ir=learning_rate)
start = time. time()
print(f"training on data set with n = {len(training_data)}")
...
다 출처 기대가 해d56호onch.org/tutorials/intermediate/char_rmn_classification_tutorial.html
```

### PDF 16쪽

[원본 PDF 16쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=16)

<details>
<summary>16쪽 원본 이미지</summary>

![딥러닝 12강 PDF 16쪽](materials/lecture-pages/lecture-12/page-016.jpg)

</details>

```text
딥러닝
12
RAND
3. Training
def train(rnn, training_data, n_epoch= 10, n_batch_size = 64, report_every = 50,
2
learning_rate = 0.2, criterion = nn.NLLLoss()):
3
4
5
for iter in range(1, n_epoch + 1):
rnn.zero_grad() # clear the gradients
6
7
8
9
10
11
12
# Create some minibatches
# we cannot use dataloaders because each of our names is a different length
batches = list(range(len(training_data)))
random. shuffle(batches)
batches = np.array_split(batches, len(batches) //n_batch_size )
...
13
14
15
16
17
다 출처 해소56호onch.org/tutorials/intermediate/char_rnn_classification_tutorial.html
```

### PDF 17쪽

[원본 PDF 17쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=17)

<details>
<summary>17쪽 원본 이미지</summary>

![딥러닝 12강 PDF 17쪽](materials/lecture-pages/lecture-12/page-017.jpg)

</details>

```text
딥러닝
12
RAND
3. Training
def train(rnn, training_data, n_epoch= 10, n_batch_size = 64, report_every = 50,
2
learning_rate = 0.2, criterion = nn.NLLLoss()):
3
4
5
6
7
8
9
10
11
12
for iter in range(1, n_epoch + 1):
•••
for idx, batch in enumerate(batches):
batch_losS = 0
for i in batch: #for each example in this batch
(label_tensor, text_tensor, label, text) = training_data[i]
output = rnn. forward(text_tensor)
loss = criterion(output, label_tensor)
batch_loss += 1oss
13
•..
14
15
return all_losses
16
17
다 출처 해소56호onch.org/tutorials/intermediate/char_rnn_classification_tutorial.html
```

### PDF 18쪽

[원본 PDF 18쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=18)

<details>
<summary>18쪽 원본 이미지</summary>

![딥러닝 12강 PDF 18쪽](materials/lecture-pages/lecture-12/page-018.jpg)

</details>

```text
딥러닝
12
RAND
3. Training
def train(rnn, training_data, n_epoch= 10, n_batch_size = 64, report_every = 50,
2
learning_rate = 0.2, criterion = nn.NLLLoss()):
3
4
5
for iter in range(1, n_epoch + 1):
•••
6
for idx, batch in enumerate(batches):
7
8
9
10
11
12
•..
# optimize parameters
batch_loss.backward() # 파라미터별 gradient 계산
nn.utils.clip_grad_norm_(rnn.parameters(), 3) # gradient의 L2-norm 제한
optimizer.step() # 파라미터 갱신
optimizer. zero_grad()
13
14
current_loss += batch_loss.item() / len(batch) # 배치 평균 단위로 누적
15
16
17
•..
return all_losses
다 출처리가 해산5hponch.org/tutorials/intermediate/char_rmn_classification_tutorial.html
```

### PDF 19쪽

[원본 PDF 19쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=19)

<details>
<summary>19쪽 원본 이미지</summary>

![딥러닝 12강 PDF 19쪽](materials/lecture-pages/lecture-12/page-019.jpg)

</details>

```text
딥러닝
기
RAND
3. Training
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
def train(rnn, training_data, n_epoch= 10, n_batch_size = 64, report_every = 50,
learning_rate = 0.2, criterion = nn.NLLLoss()):
for iter in range(1, n_epoch + 1):
batches = list(range(len(training_data)))
random. shuffle (batches)
batches = np.array_split(batches, len(batches) //n_batch_size )
for idx, batch in enumerate(batches):
...
all_losses.append(current_loss / len(batches) )
if iter % report_every == 0:
print(f(iter} ({iter / n_epoch: 0%3): It average batch 10ss =
[all_losses[-1]}")
current_loss = 0
return all_losses
다 출처 해소56호onch.org/tutorials/intermediate/char_rnn_classification_tutorial.html
```

### PDF 20쪽

[원본 PDF 20쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=20)

<details>
<summary>20쪽 원본 이미지</summary>

![딥러닝 12강 PDF 20쪽](materials/lecture-pages/lecture-12/page-020.jpg)

</details>

```text
딥러닝
12
RAN2
3. Training
1
start = time.time( )
2 all 10sses = train(rnn, train_set, n_epoch=27, learning_rate=0.15, report_every=5)
3
end = time.time()
4 print(f"training took tend-start}s")
5
6
7
8
9
10
11
12
13
14
15
16
17
4울치해n.org/tutorials/intermediate/char rm classification tutorial.html
```

### PDF 21쪽

[원본 PDF 21쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=21)

<details>
<summary>21쪽 원본 이미지</summary>

![딥러닝 12강 PDF 21쪽](materials/lecture-pages/lecture-12/page-021.jpg)

</details>

```text
딥러닝
12
RAN2
4. Plotting the Results
import matplotlib.pyplot as plt
2 import matplotlib.ticker as ticker
3
5
6
7
8
9
10
11
12
13
14
15
16
17
4 plt.figure()
plt.plot(all_losses)
pIt.show()
1.4
1.2
10-
0.8-
0.6-
0.4
0
4울치해n.org/tutorials/intemediate/ char rm classification tutorial.ntml
5
-20
```

### PDF 22쪽

[원본 PDF 22쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=22)

<details>
<summary>22쪽 원본 이미지</summary>

![딥러닝 12강 PDF 22쪽](materials/lecture-pages/lecture-12/page-022.jpg)

</details>

```text
딥러닝
2
RAN2
5. Evaluating the Results
def evaluate(rnn, testing_data, classes):
2
confusion = torch.zeros(len(classes), 1en(classes))
3
4
5
6
7
8
9
10
11
rnn.eval() #set to eval mode
with torch.no_grad(): # do not record the gradients during eval phase
for i in range(len(testing_data)):
(label_tensor, text_tensor, label, text) = testing_data[i]
output = rnn(text_tensor)
guess, guess_i= label_from_output(output, classes)
label_i = classes. index(label)
confusion[label_i][guess_i] += 1#행: 실제 클래스, 열 : 예측 클래스
12
13
14
15
16
# Normalize by dividing every row by its sum
for i in range(len(classes)):
denom = confusion[i].sum() # 행의 합
if denom > 0:
17
confusion[i] = confusion[i] / denom # 행의 합이 1이 되도록 계산
~ 출처기대가 해ashionch.org/tutorials/intermediate/char_rnn_classification_tutorial.htmL
```

### PDF 23쪽

[원본 PDF 23쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=23)

<details>
<summary>23쪽 원본 이미지</summary>

![딥러닝 12강 PDF 23쪽](materials/lecture-pages/lecture-12/page-023.jpg)

</details>

```text
딥러닝
2
RAN2
5. Evaluating the Results
def evaluate(rnn, testing_data, classes):
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
• • •
# Set up plot
fig = plt.figure()
ax = fig.add_subplot(111)
cax = ax.matshow(confusion.cpu().numpy()) #numpy uses cpu here so we need to
fig.colorbar(cax)
# Set up axes
ax.set_xticks(np.arange(len(classes)), labels=classes, rotation=g0)
ax.set_yticks(np. arange(len(classes)), labels=classes)
# Force label at every tick
ax.xaxis.set_major_locator(ticker.MultipleLocator(1))
ax.yaxis.set_major_locator(ticker.MultipleLocator(1))
# sphinx_gallery_thumonail_number = 2
plt.show()
다 출처 기대가 해d56호onch.org/tutorials/intermediate/char_rmn_classification_tutorial.html
```

### PDF 24쪽

[원본 PDF 24쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=24)

<details>
<summary>24쪽 원본 이미지</summary>

![딥러닝 12강 PDF 24쪽](materials/lecture-pages/lecture-12/page-024.jpg)

</details>

```text
딥러닝
RAN2
5. Evaluating the Results
1
2
evaluate(rnn, test_set, classes=alldata.labels_uniq)
4
5
6
7
8
9
10
11
12
13
14
15
16
17
1.0
japanese
- 0.8
Italian
Polish
Scottish
Czech
German
Korean
Vietnamese
Arabic
Spanish
Portuguese
French
English
IrIsh
- 0.6
• 0.4
- 0.2
0.0
출처:tashilonch.org/tutorials/intermediate/char_rn_classification_tutorial.html
```

### PDF 25쪽

[원본 PDF 25쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=25)

<details>
<summary>25쪽 원본 이미지</summary>

![딥러닝 12강 PDF 25쪽](materials/lecture-pages/lecture-12/page-025.jpg)

</details>

```text
딥러닝
12
RAN2
6. RNN의 구현
1#Efficient implementation equivalent to the following with bidirectional=False
2 def forward(x, hx=None, batch_first=False):
3
# X: 입력, hx: 초기 hidden state
4
if batch_first: # (batch, seq_len, input_size)
5
×= X.transpose(0, 1) #(seq_len, batch, input_size)
6
seq_len, batch_size, _ = X.size()
7
if hx is None:
8
hx = torch.zeros(rnn.num_layers, batch_size, rnn.hidden_size)
9
h_t_minus_1 = hx.clone() # 원본 tensor를 덮어쓰지 않기 위해 clone을 사용
10
h_t = hx.clone()
11
output = []
12
...
13
14
15
16
17
다 출처2656호onch.org/docs/stable/generated/torch.nn.Rww.htm lftorch.nn.RNN
```

### PDF 26쪽

[원본 PDF 26쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=26)

<details>
<summary>26쪽 원본 이미지</summary>

![딥러닝 12강 PDF 26쪽](materials/lecture-pages/lecture-12/page-026.jpg)

</details>

```text
딥러닝
121
RAND
6. RNN의 구현
1 def forward(X, hx=None, batch_first=False):
2
...
3
for t in range(seq_len):
hou = tanb(2:Wih+ Bin hIWht +bar)
4
for layer in range(rnn.num_layers):
5
# 첫번째 층의 입력은 x[t], 이후 층의 입력은 아래 층의 hidden state
6
input_t = x[t] if layer == 0 else h_t[layer - 1]
7
h_t[layer] = torch.tanh(
8
input_t e params[f"weight_ih_l{layer}"].T
9
+h_t_minus_1[layer] e params[f"weight_hh_l{layer}"].T
10
+ params[f"bias_hh_l{layer}"]
11
+ params[f"bias_ih_l{layer}"])
12
output . append(h_t[-1].clone()) # 마지막 층 hidden state를 output에 추가
13
h_t_minus_1 = h_t.clone() # 현재의 hidden state들을 ht-1 으로 복사
14
output = torch.stack(output) # 리스트인 output을 tensor로 변환
15
If batch_first:
16
output = output. transpose(0, 1) # (batch, seq_len, hidden_size)
17
return output, h_t
다 출처2656호onch.org/docs/stable/generated/torch.nn.Rww.html#torch. nn.RNN
```

### PDF 27쪽

[원본 PDF 27쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=27)

<details>
<summary>27쪽 원본 이미지</summary>

![딥러닝 12강 PDF 27쪽](materials/lecture-pages/lecture-12/page-027.jpg)

</details>

```text
03
인코더-디코더
난 한국빙송통신대학교
geep
learning
```

### PDF 28쪽

[원본 PDF 28쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=28)

<details>
<summary>28쪽 원본 이미지</summary>

![딥러닝 12강 PDF 28쪽](materials/lecture-pages/lecture-12/page-028.jpg)

</details>

```text
딥러닝
12
RAN2
1. 인코더-디코더(encoder-decoder)의 개념
a seq2seo(sequence-to sequence)라고도 불림
• 인코더가 시퀀스를 입력으로 받아 하나의 문맥 벡터(context
vector)로 요약하면, 디코더가 문맥 벡터를 해석해서 출력 시퀀스를
만들어 내는 방식
• 인코더-디코더 구조가 적용되는 주요한 예:언어 번역
난 한국빙송통신대학교
```

### PDF 29쪽

[원본 PDF 29쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=29)

<details>
<summary>29쪽 원본 이미지</summary>

![딥러닝 12강 PDF 29쪽](materials/lecture-pages/lecture-12/page-029.jpg)

</details>

```text
딥러닝
12
RAND
2. 인코더-디코더의 구조
• 인코더와 디코더에 RNN 계열의 모델이 사용됨
• 기본 RNN대신 LSTM이나GRU를 사용가능
• 인코더에 번역할 문장의 단어들이 입력으로 들어감
• 인코더 RNN의 마지막 은닉 상태(hidden state)가
입력된 문장의 내용을 요약하는 문맥 벡터 C가됨
• 디코더는 문맥 벡터 C를 입력으로 받아 번역된 문장을
이루는 단어들을 생성
4 한국방송통신대학교
Decoder
X1
X2
XT
Encoder
출처: Cho, Kyunghyun, et al. "Learning phrase
representations using RN encoder-decoder for
statistical machine translation." arkiv
preprint arkiv: 1406.1078 (2014).
```

### PDF 30쪽

[원본 PDF 30쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=30)

<details>
<summary>30쪽 원본 이미지</summary>

![딥러닝 12강 PDF 30쪽](materials/lecture-pages/lecture-12/page-030.jpg)

</details>

```text
딥러닝
12
RAND
3. 어텐션(attention)
• 인코더 디코더 구조에서 시퀀스의 길이가 길어지면 시퀀스 앞쪽의
정보가 문맥 벡터(= RNN의 마지막 은닉 상태)에 거의 남아 있지
않게 되는 문제가 발생
• 어텐션의 아이디어는 일괄적으로 문맥 벡터를 인코더의 마지막
은닉 상태로 하는 것이 아니라, 디코더에서 출력을 만들어 내는
시점마다 상대적으로 더 중요한 부분에 관심을 가지도록 만드는 것
산 한국방송통신대학교
```

### PDF 31쪽

[원본 PDF 31쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=31)

<details>
<summary>31쪽 원본 이미지</summary>

![딥러닝 12강 PDF 31쪽](materials/lecture-pages/lecture-12/page-031.jpg)

</details>

```text
딥러닝
12 RAN2
4. (Luong) 어텐션
1 hs: 인코더 RNN의 은닉 상태 벡터
" kt:디코더 RNN의 은닉 상태 벡터
a Cr= Is a (s)hs, 디코더 시점 t 에서
만들어지는 문맥 벡터
exp(score(ht,hs))
ce (5) = Es: exp(score(hclst)
- score(ht, hs) = hths
1 ht= tanh(Welc.krl)
- Yt= Softmax(Wshr)
4 한국방송통신대학교
Yt
Thu
Attention Layer
ie Conlet vecdor
Global align weights
hot
1
출처: Luong, Minh-Thang, Hieu Pham, and Christopher D. Manning.
"Effective approaches to attention-based neural machine
translation." arxiv preprint arxiv:1508.04025 (2015).
```

### PDF 32쪽

[원본 PDF 32쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=32)

<details>
<summary>32쪽 원본 이미지</summary>

![딥러닝 12강 PDF 32쪽](materials/lecture-pages/lecture-12/page-032.jpg)

</details>

```text
딥러닝
RAN2
5. (Bahdanau) 어텐션
context vectorc = E 1 0ujhy
exp(eij)
a weighicy =, 85p(%)
a aignment modekey=a(311.h)
a(8:-1,h;) = va tanh (Wasi-l + Uahs)
a annotation:h, = Thy: hy]7
난 한국빙송통신대학교
Y=-1
...
Yt
St
*
...
at.1
마.2
atT
at3
h3
h1
h,
hr
X2
출처: Bahdanau, Dzmitry, Kyunghyun Cho, and Yoshua Bengio.
"Neural machine translation by jointly Learning to align
and translate." arKiv preprint arKiv:1409.0473 (2014).
```

### PDF 33쪽

[원본 PDF 33쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=33)

<details>
<summary>33쪽 원본 이미지</summary>

![딥러닝 12강 PDF 33쪽](materials/lecture-pages/lecture-12/page-033.jpg)

</details>

```text
딥러닝
12 RAND
6. 어텐션 맵
- 셀이 밝을수록 해당 부분에 주목하는 가중치인
&(S) 값이 큰 것을 나타냄
The
agreement
on
the
European
Economic
Area
was
signed
August
1992
Cend>
1 영어를 프랑스어로 번역하는 과정에서,
비슷한 의미를 가지는 단어에 대해서
at(S) 값이 큰 것을 볼 수 있음
economique
europeenne
a
ete
signe
en
aout
1992
Cend>
출처 : Bahdanau, Dzmitry, Kyunghyun Cho, and Yoshua Bengio.
"Neural machine translation by jointly learning to align
and translate." arxiv preprint arXiv:1409.0473 (2014).
산 한국방송통신대학교
```

### PDF 34쪽

[원본 PDF 34쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=34)

<details>
<summary>34쪽 원본 이미지</summary>

![딥러닝 12강 PDF 34쪽](materials/lecture-pages/lecture-12/page-034.jpg)

</details>

```text
딥러닝
12 1
RAND
7. 어텐션 적용 시의 성능 비교
• 어텐션을 적용한 경우
• RNNsearch-50
• RNNsearch-30
- 적용하지 않은 경우
- RNNenc-50
• RNINenc-30
그 어텐션이 적용된 모델이긴 시퀀스를
더 잘 다룬다는 것을 알 수 있음
산 한국방송통신대학교
30
25
BLEU score
20
15
10
5
0
RNNsearch-50
RNNsearch-30
-
RNNenc-50
••• RNNenc-30
10
20
30
40
50
Sentence length
출처: Bandanau, Dzmitry, Kyunghyun Cho, and Yoshua Bengio.
"Neural machine translation by jointly learning to align
and translate."
arXiv preprint arXiv:1409.0473 (2014).
60
```

### PDF 35쪽

[원본 PDF 35쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=35)

<details>
<summary>35쪽 원본 이미지</summary>

![딥러닝 12강 PDF 35쪽](materials/lecture-pages/lecture-12/page-035.jpg)

</details>

```text
국 정리하기
• PyTorch는 Python 기반의 딥러닝 프레임워크로,텐서연산과
자동편미분(autograd)을지원한다.
• init_0은 모델의 구조를 정의하고, forward0는 입력 데이터의
흐름을 정의한다.
• 학습시에는 순전파- 손실 계산-역전파-파라미터갱신의
과정을반복하게된다.
• 인코더-디코더 구조에서는 인코더가입력을 요약하여디코더로
전달한다.
• 어텐션은 상대적으로 더 중요한입력에 관심을 가지도록만드는
메커니즘이다.
• 어텐션을 사용하면 더 길이의시퀀스를 다룰 수 있다.
난 한국방송통신대학교
```

### PDF 36쪽

[원본 PDF 36쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_12%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=36)

<details>
<summary>36쪽 원본 이미지</summary>

![딥러닝 12강 PDF 36쪽](materials/lecture-pages/lecture-12/page-036.jpg)

</details>

```text
13
강
다음시간안내
트랜스포머(1)
한국빙송통신대학교
learning
dee p
```
