<p align="center"><a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html"><img src="images/cover.png" width="100%" alt="LLM에 적용된 강화학습 기법 총정리 교과서"></a></p>

<p align="center">
<a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html"><img src="images/btn_book.png" height="44" alt="책 읽기"></a>
</p>

# LLM에 적용된 강화학습 기법 총정리 교과서

InstructGPT의 PPO부터 DeepSeek-R1의 GRPO, 그 뒤의 DAPO, GSPO, CISPO, on-policy distillation까지 LLM을 강화학습으로 가르치는 방법을 한 권에 모았습니다. 방법마다 이야기, 식의 유도, 수도코드, 장단점이 있고, 작은 LLM으로 직접 돌려 비교했습니다.

> 페이지 주소: **<https://scpark20.github.io/SteRL-LLM/llm_rl_book.html>**

## 차례

장이나 절을 누르면 책의 그 자리가 바로 열립니다.

<table>
<tr>
<td width="500" valign="top">
<h3><a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#c1">1. LLM을 강화학습으로 보기</a></h3>
<p><a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s1.1">1.1 LLM이 하는 일</a><br>
<a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s1.2">1.2 LLM의 일을 강화학습의 말로</a><br>
<a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s1.3">1.3 이 책의 작은 LLM</a><br>
<a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s1.4">1.4 점수는 어디서 오나</a><br>
<a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s1.5">1.5 LLM을 고치는 길 여섯 갈래</a></p>
</td>
<td width="500" valign="top">
<h3><a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#c2">2. 점수를 만든다</a></h3>
<p><a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s2.1">2.1 Reward model</a><br>
<a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s2.2">2.2 Reward hacking과 KL penalty</a><br>
<a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s2.3">2.3 RLAIF와 Constitutional AI</a><br>
<a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s2.4">2.4 Process reward model</a></p>
</td>
</tr>
<tr>
<td width="500" valign="top">
<h3><a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#c3">3. 잘한 답만 골라 따라 하기</a></h3>
<p><a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s3.1">3.1 Best-of-N과 RAFT</a><br>
<a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s3.2">3.2 STaR와 ReST-EM</a><br>
<a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s3.3">3.3 BOND</a></p>
</td>
<td width="500" valign="top">
<h3><a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#c4">4. 점수만큼 확률을 고친다</a></h3>
<p><a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s4.1">4.1 REINFORCE와 baseline</a><br>
<a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s4.2">4.2 PPO</a><br>
<a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s4.3">4.3 VAPO</a></p>
</td>
</tr>
<tr>
<td width="500" valign="top">
<h3><a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#c5">5. GRPO와 그 뒤</a></h3>
<p><a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s5.1">5.1 GRPO</a><br>
<a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s5.2">5.2 Dr. GRPO</a><br>
<a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s5.3">5.3 DAPO</a><br>
<a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s5.4">5.4 GSPO</a><br>
<a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s5.5">5.5 CISPO와 SAPO</a><br>
<a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s5.6">5.6 Kimi의 mirror descent</a><br>
<a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s5.7">5.7 한 식으로 모아 보기</a></p>
</td>
<td width="500" valign="top">
<h3><a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#c6">6. 미리 모은 짝으로 배우기</a></h3>
<p><a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s6.1">6.1 DPO</a><br>
<a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s6.2">6.2 IPO와 KTO</a><br>
<a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s6.3">6.3 ORPO와 SimPO</a><br>
<a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s6.4">6.4 새로 뽑아 짝을 만든다: online DPO</a><br>
<a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s6.5">6.5 SPPO와 Nash</a></p>
</td>
</tr>
<tr>
<td width="500" valign="top">
<h3><a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#c7">7. 선생, 걸음, 도구</a></h3>
<p><a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s7.1">7.1 On-policy distillation</a><br>
<a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s7.2">7.2 PRIME</a><br>
<a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s7.3">7.3 Agentic RL: 도구를 쓰는 LLM</a><br>
<a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s7.4">7.4 나무를 뒤진다: MCTS와 self-evolution</a></p>
</td>
<td width="500" valign="top">
<h3><a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#c8">8. 총정리</a></h3>
<p><a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s8.1">8.1 방법 한눈에 보기</a><br>
<a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s8.2">8.2 작은 LLM의 성적</a><br>
<a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s8.3">8.3 어떤 LLM이 무엇을 썼나</a><br>
<a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s8.4">8.4 무엇을 고를까</a><br>
<a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s8.5">8.5 공부하는 순서</a></p>
</td>
</tr>
</table>

## 작은 LLM으로 돌려 본 정답률

책에서 만든 작은 LLM으로 직접 돌려 잰 값입니다. 4번의 평균이고, learning rate는 해 본 것 가운데 가장 좋았던 것입니다. 큰 LLM에서의 순위가 아닙니다.

<a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s8.2"><picture><source media="(prefers-color-scheme: dark)" srcset="images/result_dark.png"><img src="images/result_light.png" width="100%" alt="방법마다 작은 LLM의 정답률"></picture></a>

## 다루는 방법

| 절 | 방법 | 한 줄로 | 논문 | 코드 |
|---|---|---|---|---|
| [2.1](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s2.1) | **Reward model** | 사람의 비교를 배워 답에 점수를 매긴다 | [InstructGPT](https://arxiv.org/abs/2203.02155) | [trl](https://github.com/huggingface/trl/blob/651791eb03249025d946a7a951d9fdc3ece28ec7/trl/trainer/reward_trainer.py#L847-L853) |
| [2.2](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s2.2) | **KL penalty** | 점수의 허점을 파고들지 못하게 처음 LLM에 묶어 둔다 | [Reward model overoptimization](https://arxiv.org/abs/2210.10760) | [verl](https://github.com/volcengine/verl/blob/8cbf2fe24c5eaf359170a88ca4c6ef715411b9d3/verl/trainer/ppo/core_algos.py#L1168-L1169) |
| [2.3](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s2.3) | **RLAIF, Constitutional AI** | 사람 대신 AI가 두 답을 비교한다 | [RLAIF](https://arxiv.org/abs/2309.00267)<br>[Constitutional AI](https://arxiv.org/abs/2212.08073) |  |
| [2.4](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s2.4) | **Process reward model** | 답이 아니라 풀이의 걸음마다 점수를 준다 | [Let's Verify Step by Step](https://arxiv.org/abs/2305.20050) |  |
| [3.1](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s3.1) | **Best-of-N, RAFT** | 여럿 뽑아 가장 좋은 것을 따라 배운다 | [RAFT](https://arxiv.org/abs/2304.06767) |  |
| [3.2](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s3.2) | **STaR, ReST-EM** | 스스로 쓴 맞은 풀이로 배운다 | [STaR](https://arxiv.org/abs/2203.14465)<br>[ReST-EM](https://arxiv.org/abs/2312.06585) |  |
| [3.3](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s3.3) | **BOND** | N번 뽑아 고른 답의 분포를 옮겨 담는다 | [BOND](https://arxiv.org/abs/2407.14622) |  |
| [4.1](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s4.1) | **REINFORCE, ReMax, RLOO, REINFORCE++** | 기준을 빼고 점수만큼 확률을 고친다 | [ReMax](https://arxiv.org/abs/2310.10505)<br>[RLOO](https://arxiv.org/abs/2402.14740)<br>[REINFORCE++](https://arxiv.org/abs/2501.03262) | [verl](https://github.com/volcengine/verl/blob/8cbf2fe24c5eaf359170a88ca4c6ef715411b9d3/verl/trainer/ppo/core_algos.py#L644-L666) |
| [4.2](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s4.2) | **PPO** | critic을 두고 한 번에 조금만 고친다 | [PPO](https://arxiv.org/abs/1707.06347)<br>[InstructGPT](https://arxiv.org/abs/2203.02155) | [slime](https://github.com/THUDM/slime/blob/7acc88139631af1678dddb2abf7430c29135d26e/slime/utils/ppo_utils.py#L769-L307) |
| [4.3](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s4.3) | **VAPO** | PPO의 critic을 긴 생각에 맞게 손본다 | [VAPO](https://arxiv.org/abs/2504.05118) |  |
| [5.1](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s5.1) | **GRPO** | 같은 질문의 답끼리 비교한다 | [DeepSeekMath](https://arxiv.org/abs/2402.03300) | [trl](https://github.com/huggingface/trl/blob/651791eb03249025d946a7a951d9fdc3ece28ec7/trl/trainer/grpo_trainer.py#L3135-L3538) |
| [5.2](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s5.2) | **Dr. GRPO** | GRPO를 치우치게 하는 두 나눗셈을 뺀다 | [Dr. GRPO](https://arxiv.org/abs/2503.20783) | [trl](https://github.com/huggingface/trl/blob/651791eb03249025d946a7a951d9fdc3ece28ec7/trl/trainer/grpo_trainer.py#L3135-L3548) |
| [5.3](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s5.3) | **DAPO** | 위아래를 따로 자르고 쓸모 있는 질문만 고른다 | [DAPO](https://arxiv.org/abs/2503.14476) | [trl](https://github.com/huggingface/trl/blob/651791eb03249025d946a7a951d9fdc3ece28ec7/trl/trainer/grpo_trainer.py#L3493-L3557) |
| [5.4](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s5.4) | **GSPO** | ratio를 답마다 하나만 둔다 | [GSPO](https://arxiv.org/abs/2507.18071) | [slime](https://github.com/THUDM/slime/blob/7acc88139631af1678dddb2abf7430c29135d26e/slime/utils/ppo_utils.py#L286-L307) |
| [5.5](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s5.5) | **CISPO, SAPO** | clip에 걸린 token의 기울기를 버리지 않는다 | [MiniMax-M1](https://arxiv.org/abs/2506.13585)<br>[SAPO](https://arxiv.org/abs/2511.20347) | [slime](https://github.com/THUDM/slime/blob/7acc88139631af1678dddb2abf7430c29135d26e/slime/utils/ppo_utils.py#L339-L341)<br>[trl](https://github.com/huggingface/trl/blob/651791eb03249025d946a7a951d9fdc3ece28ec7/trl/trainer/grpo_trainer.py#L3502-L3504) |
| [5.6](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s5.6) | **Kimi의 mirror descent** | 자르는 대신 멀어진 만큼 벌을 준다 | [Kimi k1.5](https://arxiv.org/abs/2501.12599) |  |
| [6.1](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s6.1) | **DPO** | reward model 없이 짝의 비교로 바로 배운다 | [DPO](https://arxiv.org/abs/2305.18290) | [trl](https://github.com/huggingface/trl/blob/651791eb03249025d946a7a951d9fdc3ece28ec7/trl/trainer/dpo_trainer.py#L1509-L1547) |
| [6.2](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s6.2) | **IPO, KTO** | 끝없이 벌리지 않게 하거나, 짝 없이 배운다 | [IPO](https://arxiv.org/abs/2310.12036)<br>[KTO](https://arxiv.org/abs/2402.01306) | [trl](https://github.com/huggingface/trl/blob/651791eb03249025d946a7a951d9fdc3ece28ec7/trl/trainer/dpo_trainer.py#L1558-L1563) |
| [6.3](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s6.3) | **ORPO, SimPO** | 얼려 둔 기준 LLM을 없앤다 | [ORPO](https://arxiv.org/abs/2403.07691)<br>[SimPO](https://arxiv.org/abs/2405.14734) | [trl](https://github.com/huggingface/trl/blob/651791eb03249025d946a7a951d9fdc3ece28ec7/trl/experimental/orpo/orpo_trainer.py#L693-L848)<br>[SimPO](https://github.com/princeton-nlp/SimPO/blob/1b3e8f3528a23bce3da514a2dce8ea7490d4bc75/scripts/simpo_trainer.py#L576-L584) |
| [6.4](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s6.4) | **online DPO** | 짝을 지금의 LLM이 쓴 답으로 매번 만든다 | [OAIF](https://arxiv.org/abs/2402.04792) |  |
| [6.5](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s6.5) | **SPPO, Nash** | 자기의 앞 판과 겨룬다 | [SPPO](https://arxiv.org/abs/2405.00675)<br>[Nash-MD](https://arxiv.org/abs/2312.00886) | [SPPO](https://github.com/uclaml/SPPO/blob/5e61c4e90822fe526d8bbe1a50a6e85a85c30911/sppo/trainer.py#L860-L879) |
| [7.1](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s7.1) | **On-policy distillation** | 학생이 쓴 글에 선생이 token마다 점수를 준다 | [GKD](https://arxiv.org/abs/2306.13649) | [trl](https://github.com/huggingface/trl/blob/651791eb03249025d946a7a951d9fdc3ece28ec7/trl/experimental/gkd/gkd_trainer.py#L284-L311) |
| [7.2](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s7.2) | **PRIME** | 맞았는지만으로 걸음마다의 점수를 만든다 | [PRIME](https://arxiv.org/abs/2502.01456) | [PRIME](https://github.com/PRIME-RL/PRIME/blob/18ad596f08d487bb546d80d738d99ec697bd2e75/training/verl/trainer/ppo/core_algos.py#L142-L267) |
| [7.3](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s7.3) | **Agentic RL, GiGPO** | 검색과 코드 같은 도구를 쓰는 LLM을 가르친다 | [Search-R1](https://arxiv.org/abs/2503.09516)<br>[GiGPO](https://arxiv.org/abs/2505.10978) | [Search-R1](https://github.com/PeterGriffinJin/Search-R1/blob/598e61bd1d36895726d28a8d06b3a15bed19f5d3/verl/trainer/ppo/ray_trainer.py#L856-L860)<br>[verl-agent](https://github.com/langfengQ/verl-agent/blob/20bd331bdbc9026a5668e11362178e10ab7400c8/gigpo/core_gigpo.py#L161-L170) |
| [7.4](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s7.4) | **MCTS** | 풀이를 나무로 뒤지고 그 풀이로 다시 배운다 | [rStar-Math](https://arxiv.org/abs/2501.04519) |  |

## 어떤 LLM이 무엇을 썼나

| 해 | LLM | 방법 | 무엇을 했나 |
|---|---|---|---|
| 2022 | [InstructGPT](https://arxiv.org/abs/2203.02155) | PPO | 사람의 비교로 reward model을 배우고 PPO로 고쳤다. KL penalty는 0.02 |
|  | [Constitutional AI](https://arxiv.org/abs/2212.08073) | RLAIF | 원칙을 글로 주고 AI가 비교하게 했다 |
| 2024 | [Llama 3](https://arxiv.org/abs/2407.21783) | DPO | 답을 새로 뽑아 가며 여섯 번. PPO보다 계산이 적었다 |
|  | [Qwen2.5](https://arxiv.org/abs/2412.15115) | DPO, GRPO | 미리 모은 짝으로 DPO, 그다음 GRPO |
| 2025 | [DeepSeek-R1](https://arxiv.org/abs/2501.12948) | GRPO | 맞았는지만 알려 주었더니 스스로 길게 생각했다 |
|  | [Kimi k1.5](https://arxiv.org/abs/2501.12599) | Mirror descent | 짧게 맞은 답에 점수를 더 주었다 |
|  | [Qwen3](https://arxiv.org/abs/2505.09388) | GRPO, on-policy distillation | 작은 model은 큰 model에게 배웠다. GPU 시간은 강화학습의 10분의 1 |
|  | [MiniMax-M1](https://arxiv.org/abs/2506.13585) | CISPO | H800 512장으로 3주 |
|  | [DeepSeek-V3.2](https://arxiv.org/abs/2512.02556) | GRPO | 정답이 없는 일에는 질문마다 rubric을 두었다 |
|  | [OLMo 3](https://arxiv.org/abs/2512.13961) | DPO, GRPO의 고친 판 | token마다 똑같이 치고, 위를 더 열고, 표준편차로 나누지 않았다 |
| 2026 | [MiMo-V2-Flash](https://arxiv.org/abs/2601.02780) | On-policy distillation | 강화학습으로 키운 선생 여럿이 학생 하나를 가르쳤다 |
|  | [Kimi K2.5](https://arxiv.org/abs/2602.02276) | Mirror descent와 token마다의 clip | 짧게 쓰기와 마음껏 쓰기를 번갈아 가르쳤다 |
|  | [GLM-5](https://arxiv.org/abs/2602.15763) | GRPO, on-policy distillation | 추론, 도구, 일반 순서로 배우고 앞 단계의 자기를 선생으로 삼았다 |

## 동영상

그림을 누르면 재생됩니다. 모두 한국어 음성이 들어 있습니다.

<table>
<tr>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-LLM/videos/1.3_small_llm.mp4"><img src="images/1.3_small_llm.webp" alt="이 책의 작은 LLM"></a><br><a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s1.3">1.3</a> 이 책의 작은 LLM</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-LLM/videos/2.4_reward_model.mp4"><img src="images/2.4_reward_model.webp" alt="Reward model과 PRM"></a><br><a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s2.4">2.4</a> Reward model과 PRM</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-LLM/videos/3.3_best_of_n.mp4"><img src="images/3.3_best_of_n.webp" alt="Best-of-N, RAFT, BOND"></a><br><a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s3.3">3.3</a> Best-of-N, RAFT, BOND</td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-LLM/videos/4.3_reinforce_ppo.mp4"><img src="images/4.3_reinforce_ppo.webp" alt="REINFORCE와 PPO"></a><br><a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s4.3">4.3</a> REINFORCE와 PPO</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-LLM/videos/5.7_grpo_family.mp4"><img src="images/5.7_grpo_family.webp" alt="GRPO와 그 뒤의 방법들"></a><br><a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s5.7">5.7</a> GRPO와 그 뒤의 방법들</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-LLM/videos/6.5_dpo.mp4"><img src="images/6.5_dpo.webp" alt="DPO와 그 뒤의 방법들"></a><br><a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s6.5">6.5</a> DPO와 그 뒤의 방법들</td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-LLM/videos/7.4_distill_tools_mcts.mp4"><img src="images/7.4_distill_tools_mcts.webp" alt="Distillation, 도구, MCTS"></a><br><a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s7.4">7.4</a> Distillation, 도구, MCTS</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-LLM/videos/8.5_which_method.mp4"><img src="images/8.5_which_method.webp" alt="무엇을 고를까"></a><br><a href="https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s8.5">8.5</a> 무엇을 고를까</td>
</tr>
</table>

## 내려받아 보기

```bash
git clone https://github.com/scpark20/SteRL-LLM.git
```

`llm_rl_book.html`을 브라우저로 엽니다. 글꼴과 수식은 파일 안에 있고 동영상은 `videos/`에서 읽으므로 인터넷 없이도 보입니다.

## 코드의 출처와 라이선스

책의 코드는 아래 저장소에서 가져왔습니다. 저작권 표시와 라이선스 전문은 책 맨 아래에 있습니다.

| 저장소 | 쓰인 절 |
|---|---|
| [huggingface/trl](https://github.com/huggingface/trl) | [2.1](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s2.1), [5.1](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s5.1), [5.2](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s5.2), [5.3](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s5.3), [5.5](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s5.5), [6.1](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s6.1), [6.2](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s6.2), [6.3](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s6.3), [7.1](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s7.1) |
| [volcengine/verl](https://github.com/volcengine/verl) | [2.2](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s2.2), [4.1](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s4.1) |
| [THUDM/slime](https://github.com/THUDM/slime) | [4.2](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s4.2), [5.4](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s5.4), [5.5](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s5.5) |
| [princeton-nlp/SimPO](https://github.com/princeton-nlp/SimPO) | [6.3](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s6.3) |
| [uclaml/SPPO](https://github.com/uclaml/SPPO) | [6.5](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s6.5) |
| [PRIME-RL/PRIME](https://github.com/PRIME-RL/PRIME) | [7.2](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s7.2) |
| [PeterGriffinJin/Search-R1](https://github.com/PeterGriffinJin/Search-R1) | [7.3](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s7.3) |
| [langfengQ/verl-agent](https://github.com/langfengQ/verl-agent) | [7.3](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html#s7.3) |


## SteRL 시리즈

| 책 | 내용 | 저장소 |
|---|---|---|
| [강화학습 총정리 교과서](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html) | 아래 네 권을 한 권으로 엮은 책 | [SteRL-AllinOne](https://github.com/scpark20/SteRL-AllinOne) |
| [밑바닥부터 시작하는 강화학습](https://scpark20.github.io/SteRL/rl_book.html) | 강화학습의 기초. Bandit부터 PPO, SAC, DreamerV3까지 | [SteRL](https://github.com/scpark20/SteRL) |
| [VLA에 적용된 강화학습 기법 총정리 교과서](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html) | 로봇을 움직이는 VLA에 쓰인 강화학습 | [SteRL-VLA](https://github.com/scpark20/SteRL-VLA) |
| [LLM에 적용된 강화학습 기법 총정리 교과서](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html) | LLM에 쓰인 강화학습 | 이 저장소 |
| [Media Generation에 적용된 강화학습 기법 총정리 교과서](https://scpark20.github.io/SteRL-Media/media_rl_book.html) | 그림, 소리, 영상을 만드는 model에 쓰인 강화학습 | [SteRL-Media](https://github.com/scpark20/SteRL-Media) |
