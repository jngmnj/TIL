# 14강. 트랜스포머 2

- 과목: 딥러닝
- 원본: [강의 PDF](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf) · 38쪽
- 작성 방식: PDF 기반 핵심 정리 + 전체 페이지 변환

## 핵심 정리

d_model은 토큰 표현의 벡터 차원을 나타낸다. nhead, 인코더·디코더 층 수 등의 설정과 구분해야 한다.

모델 표현의 차원과 층을 반복하는 깊이는 별개의 설정이다.

## 복습 질문

1. 강의의 Transformer 생성자에서 d_model이 뜻하는 것은?
2. 다음 설명은 옳은가? num_encoder_layers는 인코더 층의 개수를 설정하는 값이다.

<details>
<summary>정답과 해설</summary>

1. **입력 임베딩의 차원** d_model은 토큰 표현의 벡터 차원을 나타낸다. nhead, 인코더·디코더 층 수 등의 설정과 구분해야 한다.
2. **O** 모델 표현의 차원과 층을 반복하는 깊이는 별개의 설정이다.

</details>

## PDF 전체 강의 내용

아래는 원본의 모든 페이지를 순서대로 옮긴 자료입니다. 페이지별 이미지는 수식·도표·코드의 배치를 보존합니다. 변환 텍스트는 OCR 인식 결과로 오탈자, 수식·표의 순서 오류가 있을 수 있습니다. 정확한 표기와 시각 정보는 각 페이지 이미지 또는 PDF를 확인하세요.

원본 PDF와 페이지 이미지는 `materials/` 아래에 있어 Git 추적에서 제외됩니다.

### PDF 1쪽

[원본 PDF 1쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=1)

<details>
<summary>1쪽 원본 이미지</summary>

![딥러닝 14강 PDF 1쪽](materials/lecture-pages/lecture-14/page-001.jpg)

</details>

```text
14
강
딥러닝
트랜스포머(2)
프라임칼리지 유찬우교수
산 한국방송동신대학교
learning
dee p
```

### PDF 2쪽

[원본 PDF 2쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=2)

<details>
<summary>2쪽 원본 이미지</summary>

![딥러닝 14강 PDF 2쪽](materials/lecture-pages/lecture-14/page-002.jpg)

</details>

```text
2학습목차
Transfomer
Encoder
Decoder
Encoder Layer
Decoder Layer
한국방송통신대학교
deeP
learning
```

### PDF 3쪽

[원본 PDF 3쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=3)

<details>
<summary>3쪽 원본 이미지</summary>

![딥러닝 14강 PDF 3쪽](materials/lecture-pages/lecture-14/page-003.jpg)

</details>

```text
01
Transformer
산 한국빙송동신대학교
seep
learning
```

### PDF 4쪽

[원본 PDF 4쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=4)

<details>
<summary>4쪽 원본 이미지</summary>

![딥러닝 14강 PDF 4쪽](materials/lecture-pages/lecture-14/page-004.jpg)

</details>

```text
딥러닝
트랜스포머2
1. Transformer
7
class Transformer(Module):
2
def __init__(
3
Selt,
d_model : 입력 임베딩의 차원
4
d_model: int = 512,
5
nhead: int = 8,
6
num_encoder_layers: int = 6,
7
num_decoder_layers: int = 6,
[0.81
e.g. "good": xi=
0.8
0.3 • d model : 4
10.7
8
dim_feedforward: int = 2048,
9
dropout: float = 0.1,
10
activation: Union[str, Callable[[Tensor], Tensor]] = F.relu,
17
custom_encoder : Optional[Any] = None,
12
custom_decoder: Optional[Any] = None,
13
layer_norm_eps: float = 1e-5,
14
batch_first: bool = False,
15
norm_first: bool = False,
16
bias: bool = True,
17
••.
다 출처기대해(Htopytorch/pytorch/blob/v2.9.0/torch/nn/modules/transtormer. py
```

### PDF 5쪽

[원본 PDF 5쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=5)

<details>
<summary>5쪽 원본 이미지</summary>

![딥러닝 14강 PDF 5쪽](materials/lecture-pages/lecture-14/page-005.jpg)

</details>

```text
딥러닝
14 트랜스포머(2)
1. Transformer
7
2
3
4
5
6
7
8
9
10
17
12
13
14
15
16
17
class Transformer(Module):
def init-() -> None:
•••
if custom_encoder is not None:
selt.encoder = Custom_encoder
else:
encoder_layer = TransformerEncoderLayer(
d_model,
nhead,
dim_feedforward,
dropout,
activation,
layer_norm_eps,
batch_first,
norm_first,
bias,
**factory_kwargs, )
다 출처2해(EPonpytorch/pytorch/blob/v2.9.0/torch/nn/modules/trans former.py
출처: Vaswani, Ashish,
et al. "attention is
all you need." Advances
in neural information
processing systems 30
(2017).
NX
Add & Norm
Feed
Forward
Add & Norm
Multi-Head
Attention
Positional
Encoding
Input
Embedding
inputs
Output
Probabilities
Softmax
Linear
Add & Norm
Feed
Forward
Add & Norm
Multi-Head
Attention
Add & Norm
Masked
Multi-Head
Attention
Output
Embedding
Outputs
(shitted right)
Nx
Positional
Encoding
```

### PDF 6쪽

[원본 PDF 6쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=6)

<details>
<summary>6쪽 원본 이미지</summary>

![딥러닝 14강 PDF 6쪽](materials/lecture-pages/lecture-14/page-006.jpg)

</details>

```text
딥러닝
4 트랜스포머(2)
1. Transformer
7
2
3
4
5
6
7
8
9
10
17
12
13
14
15
16
17
class Transformer(Module):
def init-() -> None:
•••
if custom_encoder is not None:
selt . encoder = Custom_encoder
else:
•••
encoder_norm = LayerNorm(
d_model, eps=layer_norm_eps, bias=bias, v
)
self.encoder = TransformerEncoder(
encoder_layer,
num_encoder_layers,
encoder_norm
)
다 출처2해(EPonpytorch/pytorch/blob/v2.9.0/torch/nn/modules/trans former.py
출처: Vaswani, Ashish,
et al. "attention is
all you need." Advances
in neural information
processing systems 30
(2017).
NX
Add & Norm
Feed
Forward
Add & Norm
Multi-Head
Attention
Positional
Encoding
Input
Embedding
inputs
Output
Probabilities
Softmax
Linear
Add & Norm
Feed
Forward
Add & Norm
Multi-Head
Attention
Add & Norm
Masked
Multi-Head
Attention
Output
Embedding
Outputs
(shited right)
Nx
Positional
Encoding
```

### PDF 7쪽

[원본 PDF 7쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=7)

<details>
<summary>7쪽 원본 이미지</summary>

![딥러닝 14강 PDF 7쪽](materials/lecture-pages/lecture-14/page-007.jpg)

</details>

```text
딥러닝
14 트랜스포머(2)
1. Transformer
7
2
3
4
5
6
7
8
9
10
17
12
13
14
15
16
17
class Transformer(Module):
def init__() -> None:
•••
if custom_decoder is not None:
selt.decoder = Custom_decoder
else:
decoder_layer = TransformerDecoderLayer(
d_model,
nhead,
dim_feedforward,
dropout,
activation,
layer_norm_eps,
batch_first,
norm_first,
bias,
**factory_kwargs, )
다 출처2해(EPonpytorch/pytorch/blob/v2.9.0/torch/nn/modules/trans former.py
출처: Vaswani, Ashish,
et al. "attention is
all you need." Advances
in neural information
processing systems 30
(2017).
NX
Add & Norm
Feed
Forward
Add & Norm
Multi-Head
Attention
Positional
Encoding
Input
Embedding
inputs
Output
Probabilities
Softmax
Linear
Add & Norm
Feed
Forward
Add & Norm
Multi-Head
Attention
Add & Norm
Masked
Multi-Head
Attention
Output
Embedding
Outputs
(shitted right)
Nx
Positional
Encoding
```

### PDF 8쪽

[원본 PDF 8쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=8)

<details>
<summary>8쪽 원본 이미지</summary>

![딥러닝 14강 PDF 8쪽](materials/lecture-pages/lecture-14/page-008.jpg)

</details>

```text
딥러닝
4 . 트랜스포머(2
1. Transformer
7
2
3
4
5
6
7
8
9
10
17
12
13
14
15
16
17
class Transformer(Module):
def __init__() -> None:
if custom_decoder is not None:
selt. decoder = Custom_decoder
else:
••.
decoder_norm = LayerNorm(
d_model, eps=layer_norm_eps, bias=bias, **factory_kwargs)
self.decoder = TransformerDecoder(
decoder_layer, num_decoder_layers, decoder_norm)
self._reset_parameters()
self.d_model = d_model
self.nhead = nhead
self.batch_first = batch_first
나 출처기대가 해산Honpytorch/pytorch/blob/v2.9.0/torch/nn/modules/transtormer.py
```

### PDF 9쪽

[원본 PDF 9쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=9)

<details>
<summary>9쪽 원본 이미지</summary>

![딥러닝 14강 PDF 9쪽](materials/lecture-pages/lecture-14/page-009.jpg)

</details>

```text
딥러닝
14 트랜스포머(2)
1. Transformer
7
2
3
4
5
6
7
8
9
10
17
12
13
14
15
16
17
class Transformer(Module):
def forward(
self,
src: Tensor,
tgt: Tensor,
src_mask: Optional[Tensor ] = None,
tgt_mask: Optional[Tensor] = None,
memory_mask: Optional[Tensor] = None,
src_key_padding_mask: Optional[Tensor] = None,
tgt_key_padding_mask: Optional[Tensor] = None,
memory_key_padding_mask: Optional[Tensor] = None,
src_is_causal: Optional[boo1] = None,
tgt_is_causal : Optional[boo1] = None,
memory_is_causal: bool = False,
) -> Tensor:
다 출처기대하해산Honpytorch/pytorch/blob/v2.9.0/torch/nn/modules/transtormer.py
출처:
https://www.tensorf low.
org/text/tutorials/tran
stormer
am
student
[START]
je
suis
etudiant
[END]
[START
am
[END]
student
```

### PDF 10쪽

[원본 PDF 10쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=10)

<details>
<summary>10쪽 원본 이미지</summary>

![딥러닝 14강 PDF 10쪽](materials/lecture-pages/lecture-14/page-010.jpg)

</details>

```text
딥러닝
14 트랜스포머(2)
1. Transformer
7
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
class Transformer(Module):
def forward(...
memory= self.encoder(
STC,
mask=src_mask,
src_key_padding_mask=src_key_padding_mask,
is_causal=src_is_causal, )
output = self.decoder(
tgt,
memory,
tgt_mask=tgt_mask,
memory_mask=memory_mask,
tgt_key_padding_mask=tgt_key_padding_mask,
memory_key-padding_mask=memory_key_padding_mask
tgt_is_causal=tgt_ls_Causal,
memory_is_causal=memory_is_causal,)
return output
[START]
산 출처기아해산Hnpytorch/pytorch/blob/v2.9.0/torch/nn/modules/transformer.py
출처:
https://www.tensorf low.
org/text/tutorials/tran
stormer
am
student
je
suis
etudiant
[END]
[START
am
[END]
student
```

### PDF 11쪽

[원본 PDF 11쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=11)

<details>
<summary>11쪽 원본 이미지</summary>

![딥러닝 14강 PDF 11쪽](materials/lecture-pages/lecture-14/page-011.jpg)

</details>

```text
02
Encoder
난 한국빙송통신대학교
deep
learning
```

### PDF 12쪽

[원본 PDF 12쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=12)

<details>
<summary>12쪽 원본 이미지</summary>

![딥러닝 14강 PDF 12쪽](materials/lecture-pages/lecture-14/page-012.jpg)

</details>

```text
딥러닝
14 트랜스포머(2)
1. TransformerEncoder
2
3
4
5
6
7
8
9
10
17
12
13
14
15
16
17
1 class TransformerEncoder(Module):
def __init__(
Selt,
encoder_layer: "TransformerEncoderLayer"
num_layers: int,
norm: Optional[Module] = None,
enable_nested_tensor: b001 = True,
mask_Check: b001 = True,
) -> None:
super().__init__()
torch._C._log_api_usage_once(f"torch.nn.modules.{self._
_Class__.
-_name__}")
self.layers = get_clones(encoder_layer, num_layers)
self.num_layers = num_layers
self.norm = norm
••.
다 출처 기대가 해산[onpytorch/pytorch/blob/v2.9.0/torch/nn/modules/transformer. py
```

### PDF 13쪽

[원본 PDF 13쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=13)

<details>
<summary>13쪽 원본 이미지</summary>

![딥러닝 14강 PDF 13쪽](materials/lecture-pages/lecture-14/page-013.jpg)

</details>

```text
딥러닝
4 트랜스포머(2)
1. TransformerEncoder
2
3
4
5
6
7
8
9
10
17
12
13
14
15
16
17
1 class TransformerEncoder(Module):
def forward(
self,
src: Tensor,
mask: Optional[Tensor] = None,
src_key_padding_mask: Optional[Tensor] = None,
is_causal: Optional[boo1] = None,
) -> Tensor :
...
+ 출시육아 해산(opytorch/pytorch/olob/v2.9.0/torch/m/modules/transformer.py
```

### PDF 14쪽

[원본 PDF 14쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=14)

<details>
<summary>14쪽 원본 이미지</summary>

![딥러닝 14강 PDF 14쪽](materials/lecture-pages/lecture-14/page-014.jpg)

</details>

```text
딥러닝
14 트랜스포머2
1. TransformerEncoder
class TransformerEncoder(Module):
def forward(
3
4
5
6
7
8
9
10
17
12
13
14
15
16
17
) -> Tensor:
output = Src
for mod in self.layers:
output = mod(
output,
src_mask=mask,
is_causal=is_causal,
src_key_padding_mask=src_key_padding_mask_for_layers,
)
...
If self.norm Is not None:
output = self.norm(output)
return output
나 출처기대가 해산Honpytorch/pytorch/blob/v2.9.0/torch/nn/modules/transtormer.py
```

### PDF 15쪽

[원본 PDF 15쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=15)

<details>
<summary>15쪽 원본 이미지</summary>

![딥러닝 14강 PDF 15쪽](materials/lecture-pages/lecture-14/page-015.jpg)

</details>

```text
03
Decoder
난 한국빙송통신대학교
deep
learning
```

### PDF 16쪽

[원본 PDF 16쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=16)

<details>
<summary>16쪽 원본 이미지</summary>

![딥러닝 14강 PDF 16쪽](materials/lecture-pages/lecture-14/page-016.jpg)

</details>

```text
딥러닝
트랜스포머2
1. TransformerDecoder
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
1 class TransformerDecoder(Module):
def __init__(
selt,
decoder_layer: "TransformerDecoderLayer",
num_layers: int,
norm: Optional[Module] = None,
) -> None:
super().__init__()
torch._C._log_api_usage_once(f"torch.nn.modules.{self.__class__.__name__}")
self.layers =_get_clones(decoder_layer, num_layers)
self.num_layers = num_layers
self.norm = norm
...
4치 porchotorch/010b/2.9.0/torch/m/modules/trans former.oy
```

### PDF 17쪽

[원본 PDF 17쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=17)

<details>
<summary>17쪽 원본 이미지</summary>

![딥러닝 14강 PDF 17쪽](materials/lecture-pages/lecture-14/page-017.jpg)

</details>

```text
딥러닝
14 0 트랜스포머2
1. TransformerDecoder
7
class TransformerDecoder(Module):
2
def forward(
3
self,
4
tgt: Tensor,
5
memory: Tensor,
6
tgt_mask: OptionallTensor] = None,
7
memory-mask: Optional[Tensor] = None,
8
tgt_key_padding_mask: Optional[Tensor] = None,
9
memory_key_padding_mask: Optional[Tensor] = None,
10
tgt_is_causal : Optional[b001] = None,
11
memory_is_causal: b001 = False,
12
) -> Tensor:
13
...
14
15
16
17
~ 출처기아해산Hnpytorch/pytorch/blob/v2.9.0/torch/nn/modules/transformer.py
```

### PDF 18쪽

[원본 PDF 18쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=18)

<details>
<summary>18쪽 원본 이미지</summary>

![딥러닝 14강 PDF 18쪽](materials/lecture-pages/lecture-14/page-018.jpg)

</details>

```text
딥러닝
트랜스포머2
1. Transformer Decoder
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
class TransformerDecoder(Module):
def forward( ...
) -> Tensor:
output = tgt
seq_len=_get_seq_len(tgt, self.layers[0].self_attn.batch_first)
tgt_is_causal=_detect_is_causal_mask(tgt_mask, tgt.
-is_causal, seq_len)
for mod in self.layers:
output = mod(output, memory, tgt_mask=tgt_mask, memory_mask=memory_mask,
tgt_key_padding_mask=tgt_key-padding_mask,
memory_key-padding_mask=memory_key_padding_mask,
tgt_is_causal=tgt_is_causal,
memory_is_causal=memory_is_causal, )
if self.norm is not None:
output = self.norm(output)
return output
+출치기금화 (Popytorch/pytorch/blob/v2.9.0/torch/nn/modu les/transformer.py
```

### PDF 19쪽

[원본 PDF 19쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=19)

<details>
<summary>19쪽 원본 이미지</summary>

![딥러닝 14강 PDF 19쪽](materials/lecture-pages/lecture-14/page-019.jpg)

</details>

```text
04
Encoder Layer
난 한국방송통신대학교
seep
learning
```

### PDF 20쪽

[원본 PDF 20쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=20)

<details>
<summary>20쪽 원본 이미지</summary>

![딥러닝 14강 PDF 20쪽](materials/lecture-pages/lecture-14/page-020.jpg)

</details>

```text
딥러닝
트랜스포머2
1. TransformerEncoderLayer
1 class TransformerEncoderLayer(Module):
2
3
4
5
6
7
8
9
10
17
12
13
14
15
16
17
def __init__(
selt,
d_model: int,
nhead: int,
dim_feedforward: int = 2048,
dropout : float = 0.1,
activation: Union[str, Callable[[Tensor], Tensor]] = F.relu,
layer_norm_eps: float = 1e-5,
batch_first: b001 = False,
norm_first: 0001 = False,
bias: bool = True,
device=None,
dtype=None,
) -> None:
factory_kwargs = {"device": device, "dtype": dtype}
super().init__() ...
다 출처기대해(Htopytorch/pytorch/blob/v2.9.0/torch/nn/modules/transtormer. py
```

### PDF 21쪽

[원본 PDF 21쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=21)

<details>
<summary>21쪽 원본 이미지</summary>

![딥러닝 14강 PDF 21쪽](materials/lecture-pages/lecture-14/page-021.jpg)

</details>

```text
딥러닝
4
트랜스포머2
1. TransformerEncoderLayer
7
class TransformerEncoderLayer(Module):
2
def
__init__(
3
4
•••
) -> None:
5
6
7
8
9
10
11
12
•••
self.self_attn = MultiheadAttention(
d_model,
nhead,
dropout=dropout,
blas=blas,
batch_first=batch_first,
**factory_kwargs,
13
)
14
•••
15
16
17
다 출처기대가 해산npytorch/pytorch/blob/v2.9.0/torch/nn/modules/trans former.py
출처: Vaswani, Ashish,
et al. "attention is
all you need." Advances
in neural information
processing systems 30
(2017).
NX
Add & Norm
Feed
Forward
Add & Norm
Multi-Head
Attention
Positional
Encoding
Input
Embedding
inputs
Output
Probabilities
Softmax
Linear
Add & Norm
Feed
Forward
Add & Norm
Multi-Head
Attention
Add & Norm
Masked
Multi-Head
Attention
Output
Embedding
Outputs
(shitted right)
Nx
Positional
Encoding
```

### PDF 22쪽

[원본 PDF 22쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=22)

<details>
<summary>22쪽 원본 이미지</summary>

![딥러닝 14강 PDF 22쪽](materials/lecture-pages/lecture-14/page-022.jpg)

</details>

```text
딥러닝
14
트랜스포머2
1. TransformerEncoderLayer
2
3
4
5
6
7
8
9
10
17
12
13
14
15
16
17
1 class TransformerEncoderLayer(Module):
def
__init__(
••.
) -> None :
A=V(max(0,Un+6)) +C
•..
# Implementation of Feedforward model
self.linear1 = Linear(d_model, dim_feedforward, bias=bias, **factory_kwargs)
self.dropout = Dropout(dropout)
self.1inear2 = Linear(dim_feedforward, d_model, bias=bias, **factory_kwargs)
self.norm_first= norm_first
self.norm = LayerNorm(d_model, eps=layer_norm_eps, bias=bias, **factory_kwargs
self.norm2 = LayerNorm(d_model, eps=layer_norm_eps, bias=bias, **factory_kwargs
self.dropout1 = Dropout(dropout )
self .dropout2 = Dropout (dropout )
11-M
ML=yO
=+8
v 03 +E
나 출처기대가 해산Honpytorch/pytorch/blob/v2.9.0/torch/nn/modules/transtormer.py
```

### PDF 23쪽

[원본 PDF 23쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=23)

<details>
<summary>23쪽 원본 이미지</summary>

![딥러닝 14강 PDF 23쪽](materials/lecture-pages/lecture-14/page-023.jpg)

</details>

```text
딥러닝
14 트랜스포머(2)
1. TransformerEncoderLayer
2
3
4
5
6
7
8
9
10
17
12
13
14
15
16
17
1 class TransformerEncoderLayer(Module):
def forward(
self,
src: Tensor,
src_mask: Optional[Tensor] = None,
src_key_padding_mask: Optional[Tensor] = None,
Is_causal: 0001= False,
) -> Tensor :
...
4출 크 스터(opytorch/Dytorch/o1o/V2.9.0/torch/m/modules/transfomer-oy
```

### PDF 24쪽

[원본 PDF 24쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=24)

<details>
<summary>24쪽 원본 이미지</summary>

![딥러닝 14강 PDF 24쪽](materials/lecture-pages/lecture-14/page-024.jpg)

</details>

```text
딥러닝
14
트랜스포머2
1. TransformerEncoderLayer
출처: Vaswani, Ashish,
et al. "attention is
all you need." Advances
in neural information
processing systems 30
(2017).
Add & Norm
Feed
Forward
2
3
4
5
6
7
8
9
10
17
12
13
14
15
16
17
1 class TransformerEncoderLayer(Module):
def forward( ... ) -> Tensor:
•..
# see Fig. 1 of https://arxiv.org/pdf/2002.04745v1.pdf
X = Src
Add & Norm
Multi-Head
Attention
If self.norm_first:
* = x + self._sa_block(
self.norm1(x), src_mask, src_key-padding_mask, is_causal=is_causal
)
else:
×= x + self._ff_block(self.norm2(x))
x = self.norm(
X
+ self._sa_block(x, src_mask, src_key_padding_mask, is_causal=is_causal
)
return X
x= self.norm2(x + self._ff_block(x))
나 출처기대해(Htopytorch/pytorch/blob/v2.9.0/torch/nn/modules/transtormer. py
```

### PDF 25쪽

[원본 PDF 25쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=25)

<details>
<summary>25쪽 원본 이미지</summary>

![딥러닝 14강 PDF 25쪽](materials/lecture-pages/lecture-14/page-025.jpg)

</details>

```text
딥러닝
14 트랜스포머2
2. Pre-LN 구조
a Layer Nonmalkation 부분을 어텐션 및
FFN레이어 이전에 배치
a Post-LN 구조에 비해 PreLN 구조에서
gracient의 기대값 크기가 안정적으로
제어된다는 것을 보임
그 학습의안정성을 위해leaming rote을
점진적으로 증가시키는 warup 단계를
필요로 했던 Post-LN 구조와 달리
해당 단계를 생략함으로써 훈련 효율성이
높아지게 됨
한국방송통신대학교
21+1
1
Layer Norm
1
addition
2l+1
addition
FFN
FFN
Layer Norm
주
Layer Norm
1
addition
addition
Multi-Head
Attention
Multi-Head
Attention
Layer Norm
(a)
(b)
출처: Xiong, Ruibin, et al. "on Layer normalization in the transformer
architecture." International conference on machine Learning. PMLR, 2020.
```

### PDF 26쪽

[원본 PDF 26쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=26)

<details>
<summary>26쪽 원본 이미지</summary>

![딥러닝 14강 PDF 26쪽](materials/lecture-pages/lecture-14/page-026.jpg)

</details>

```text
딥러닝
( 14 . 트랜스포머?
3. 셀프 어텐션
3
4
5
6
7
8
9
10
17
12
13
14
15
16
17
1 class TransformerEncoderLayer(Module):
# self-attention block
def _sa_block(self, x: Tensor,
attn_mask: Optional[Tensor],
key_padding_mask: Optional[Tensor],
IS_causal: 0001= False,
) -> Tensor:
× = self.self_attn(
x, # query
X, # Key
X, # value
attn_mask=attn_mask,
key_padding_mask=key_padding_mask,
need_weights=False,
is_causal=is_causal,
)[0]
return self.dropout1(X)
나 출처기대해(Htopytorch/pytorch/blob/v2.9.0/torch/nn/modules/transtormer. py
```

### PDF 27쪽

[원본 PDF 27쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=27)

<details>
<summary>27쪽 원본 이미지</summary>

![딥러닝 14강 PDF 27쪽](materials/lecture-pages/lecture-14/page-027.jpg)

</details>

```text
딥러닝
( 14 . 트랜스포머?
4. 피드포워드
1 class TransformerEncoderLayer(Module):
A=V(max(O,Un+ 6)) +c
# feed forward block
def_ff_block(self, x: Tensor)-> Tensor:
×= self.linear2(self.dropout(self.activation(self.linear1(x))))
return self.dropout2(x)
3
4
5
6
7
8
9
10
17
12
13
14
15
16
17
4치 otorch/oytorch/010b/2.9.0/torch/m/modules/trans former.oy
```

### PDF 28쪽

[원본 PDF 28쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=28)

<details>
<summary>28쪽 원본 이미지</summary>

![딥러닝 14강 PDF 28쪽](materials/lecture-pages/lecture-14/page-028.jpg)

</details>

```text
05
Decoder Layer
난 한국빙송통신대학교
geep
learning
```

### PDF 29쪽

[원본 PDF 29쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=29)

<details>
<summary>29쪽 원본 이미지</summary>

![딥러닝 14강 PDF 29쪽](materials/lecture-pages/lecture-14/page-029.jpg)

</details>

```text
딥러닝
트랜스포머2
1. TransformerDecoderLayer
1 class TransformerDecoderLayer(Module):
2
3
4
5
6
7
8
9
10
17
12
13
14
15
16
17
def __init__(
selt,
d_model: int,
nhead: int,
dim_feedforward: int = 2048,
dropout: float = 0.1,
activation: Union[str, Callable[[Tensor], Tensor]] = F.relu,
layer_norm_eps: float = 1e-5,
batch_first: b001 = False,
norm_first: 0001 = False,
bias: bool = True,
device=None,
dtype=None,
) -> None:
factory_kwargs = {"device": device, "dtype": dtype}
super().init__() ...
다 출처기대해(Htopytorch/pytorch/blob/v2.9.0/torch/nn/modules/transtormer. py
```

### PDF 30쪽

[원본 PDF 30쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=30)

<details>
<summary>30쪽 원본 이미지</summary>

![딥러닝 14강 PDF 30쪽](materials/lecture-pages/lecture-14/page-030.jpg)

</details>

```text
딥러닝
트랜스포머2
1. TransformerDecoderLayer
7
class TransformerDecoderLayer(Module) :
2
def init_(...) -> None:
3
...
4
self.self_attn = MultiheadAttention(
5
d_mode1,
6
nhead,
7
dropout=dropout,
8
batch_first=batch_first,
9
blas=bias,
10
**factory_kwargs, )
17
self.multihead_attn = MultiheadAttention(
12
d_model,
13
nhead,
14
dropout=dropout,
15
batch_first=batch_first,
16
blas=blas,
17
**tactory_kwargs,)
다 출처2해(EPonpytorch/pytorch/blob/v2.9.0/torch/nn/modules/trans former.py
출처: Vaswani, Ashish,
et al. "attention is
all you need." Advances
in neural information
processing systems 30
(2017).
NX
Add & Norm
Feed
Forward
Add & Norm
Multi-Head
Attention
Positional
Encoding
Input
Embedding
inputs
Output
Probabilities
Softmax
Linear
Add & Norm
Feed
Forward
Add & Norm
Multi-Head
Attention
Add & Norm
Masked
Multi-Head
Attention
Output
Embedding
Outputs
(shitted right)
Nx
Positional
Encoding
```

### PDF 31쪽

[원본 PDF 31쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=31)

<details>
<summary>31쪽 원본 이미지</summary>

![딥러닝 14강 PDF 31쪽](materials/lecture-pages/lecture-14/page-031.jpg)

</details>

```text
딥러닝
이 트랜스포머?
1. TransformerDecoderLayer
1 class TransformerDecoderLayer(Module):
2
def __init__(...) -> None:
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
# Implementation of Feedforward model
self.linear1 = Linear(d_model, dim_feedforward, bias=bias, **factory_kwargs)
self.dropout = Dropout(dropout)
self.linear2 = Linear(dim_feedforward, d_model, bias=bias, **factory_kwargs)
self.norm_first = norm_first
self.norm = LayerNorm(d_model, eps=layer_norm_eps, bias=bias, **factory_kwargs
self.norm2 = LayerNorm(d_model, eps=layer_norm_eps, bias=bias, **factory_kwargs
self.norm3 = LayerNorm(d_model, eps=layer_norm_eps, bias=bias, **factory_kwargs
self.dropout1 = Dropout(dropout)
self.dropout2 = Dropout(dropout)
self .dropout3 = Dropout (dropout )
•• •
다 출처 2대가 해산터ompytorch/pytorch/blob/v2.9.0/torch/nn/modules/transformer.py
```

### PDF 32쪽

[원본 PDF 32쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=32)

<details>
<summary>32쪽 원본 이미지</summary>

![딥러닝 14강 PDF 32쪽](materials/lecture-pages/lecture-14/page-032.jpg)

</details>

```text
딥러닝
14 . 트랜스포머(2)
1. TransformerDecoderLayer
7
class TransformerDecoderLayer(Module) :
2
def forward(
3
self,
4
tgt: Tensor,
5
memory: Tensor,
6
tgt_mask: OptionallTensor] = None,
7
memory-mask: Optional[Tensor] = None,
8
tgt_key_padding_mask: Optional[Tensor] = None,
9
memory_key_padding_mask: Optional[Tensor] = None,
10
tgt_is_Causal: b00l = False,
11
memory_is_causal: b001 = False,
12
) -> Tensor:
13
...
14
15
16
17
~ 출처기아해산Hnpytorch/pytorch/blob/v2.9.0/torch/nn/modules/transformer.py
```

### PDF 33쪽

[원본 PDF 33쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=33)

<details>
<summary>33쪽 원본 이미지</summary>

![딥러닝 14강 PDF 33쪽](materials/lecture-pages/lecture-14/page-033.jpg)

</details>

```text
딥러닝
트랜스포머2
1. TransformerDecoderLayer
출처: Vaswani, Ashish,
et al. "attention is
all you need." Advances
in neural information
processing systems 30
(2017)•
1 class TransformerDecoderLayer(Module):
def forward(... ) -> Tensor:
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
•••
# see Fig. 1 of https://arxiv.org/pdf/2002.04745v1.pdf
X = tgt
If self.norm_first:
* = x + self._sa_block(
self.norm1(x), tgt_mask, tgt_key-padding_mask, tgt_is_causal
)
× = x + self._mha_block(
self.norm2(x),
memory,
memory_mask,
memory_key-padding_mask,
memory_Is_Causal,
)
x= x+ self._ff_block(self.norm3(x))
다 출처 2대가 해산터ompytorch/pytorch/blob/v2.9.0/torch/nn/modules/transformer.py
```

### PDF 34쪽

[원본 PDF 34쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=34)

<details>
<summary>34쪽 원본 이미지</summary>

![딥러닝 14강 PDF 34쪽](materials/lecture-pages/lecture-14/page-034.jpg)

</details>

```text
딥러닝
트랜스포머2
1. TransformerDecoderLayer
class TransformerDecoderLayer(Module) :
def forward(... ) -> Tensor:
4
5
6
7
8
9
10
17
12
13
14
15
16
17
else :
× = self.norm1(
×+ self._sa_block(x, tgt_mask, tgt_key_padding_mask, tgt_is_causal)
)
× = self.norm2(
×
+ self._mha_block(
x, memory, memory_mask, memory_key-padding_mask, memory_is_causal
)
×= self.norm3(× + self._ff_block(X))
return
×
~ 출처기아해산Hnpytorch/pytorch/blob/v2.9.0/torch/nn/modules/transformer.py
```

### PDF 35쪽

[원본 PDF 35쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=35)

<details>
<summary>35쪽 원본 이미지</summary>

![딥러닝 14강 PDF 35쪽](materials/lecture-pages/lecture-14/page-035.jpg)

</details>

```text
딥러닝
14
트랜스포머2
1. TransformerDecoderLayer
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
1 class TransformerDecoderLayer(Module):
# self-attention block
def _sa_block(
Self,
x: Tensor,
attn_mask: Optional[Tensor],
key_padding_mask: Optional[Tensor],
is_causal: b001 = False,
) -> Tensor:
×= self.self_attn(x, x, x,
attn_mask=attn_mask,
key_padding_mask=key_padding_mask,
is_causal=is_causal,
need_weights=False,
)[0]
return self.dropout1(x)
다 출처기대하해산Honpytorch/pytorch/blob/v2.9.0/torch/nn/modules/transtormer.py
출처: Vaswani, Ashish,
et al. "attention is
all you need." Advances
in neural information
processing systems 30
(2017)•
```

### PDF 36쪽

[원본 PDF 36쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=36)

<details>
<summary>36쪽 원본 이미지</summary>

![딥러닝 14강 PDF 36쪽](materials/lecture-pages/lecture-14/page-036.jpg)

</details>

```text
딥러닝
트랜스포머2
1. TransformerDecoderLayer
출처: Vaswani, Ashish,
et al. "attention is
all you need." Advances
in neural information
processing systems 30
(2017)•
Add & Norm
Feed
Forward
Add
Multi-Head
Attention
2
3
4
5
6
7
8
9
10
17
12
13
14
15
16
17
1 class TransformerDecoderLayer(Module):
# multihead attention block
def_mha_block(self, x: Tensor, mem: Tensor,
attn_mask: Optional[Tensor],
key_padding_mask: Optional[Tensor],
is_causal: bo01 = False,
) -> Tensor:
×= self.multihead_attn(
X,
# query
mem, # Key
mem, # value
attn_mask=attn_mask,
key_padding_mask=key_padding_mask,
is_causal=is_causal,
need_weights=False,
Add & Norm
Masked
Multi-Head
Attention
어텐션을 계산하는 식은 셀프 어텐션의 경우와 동일하지만
키 k와 값 v는 인코더로부터 넘어온 값으로 만들고, 쿼리 9는
디코더의 Add & Norm 층에서 나온 출력으로부터 생성
)[0]
return self.dropout2(x)
나 출처기대해(Htopytorch/pytorch/blob/v2.9.0/torch/nn/modules/transtormer. py
```

### PDF 37쪽

[원본 PDF 37쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=37)

<details>
<summary>37쪽 원본 이미지</summary>

![딥러닝 14강 PDF 37쪽](materials/lecture-pages/lecture-14/page-037.jpg)

</details>

```text
유 정리하기
• PyTorch의 트랜스포머 구현은 전반적으로 초기 트랜스포머 구조를
그대로따르고 있다.
• 계층정규화방법은 Post-LN구조와 Pre-LN구조사이에서
선택할수 있게 되어 있다.
난 한국방송통신대학교
```

### PDF 38쪽

[원본 PDF 38쪽 열기](materials/%EB%94%A5%EB%9F%AC%EB%8B%9D_14%EA%B0%95_%EA%B0%95%EC%9D%98%EB%A1%9D%28%EC%BB%AC%EB%9F%AC%29.pdf#page=38)

<details>
<summary>38쪽 원본 이미지</summary>

![딥러닝 14강 PDF 38쪽](materials/lecture-pages/lecture-14/page-038.jpg)

</details>

```text
15
강
다음시간안내
초거대 언어 모델
한국빙송통신대학교
geep
learning
```
