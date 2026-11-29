**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 뉴럴링크는 왜 돼지와 원숭이 뇌에 칩을 심었나

![표지 — 블록 들판의 네 캐릭터와 초파리·까마귀·돼지·원숭이, 신호가 주판봇으로 모인다](assets/img/cover_4.webp)

**AI 연구실 해설 대시보드 · 초파리 특별편 4** — 글 · 안상선 ((주)M-Robo 대표)

일론 머스크가 세운 뉴럴링크가 돼지(2020)·원숭이(2021) 뇌에 칩을 심은 실험을, 초파리 배선도 시뮬레이션, 까마귀 뇌 연구, 테슬라 자율주행·YOLO, 자율비행 드론 설계까지 **한 줄의 파이프**(감각 → 인코더 → 뇌/모델 → 해독기 → 행동)로 나란히 놓고 직접 돌려 보는 인터랙티브 한국어 해설입니다. 박사 · 조수(하루) · 초파리 연구원 · 주판봇이 진행합니다.

| 파일 | 내용 |
|---|---|
| [index.html](index.html) | 목차 — 표지, 학습 목표, 섹션 바로가기 |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.html) | 본편 (단일 HTML, 설치 없이 열림, 약 30분) |
| [prompts/](prompts/) | 표지·장면 그림 생성 지시문 (Genspark 등에 그대로 붙여 넣기) |
| `assets/img/` | 받은 그림을 넣는 곳 (비어 있으면 페이지가 대체 표지로 그림) |

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## 본편 구성

| 섹션 | 내용 | 맡은 동물 / 사례 |
|---|---|---|
| 왜 동물의 뇌부터였나 | 안전·해독(사실) + 바로 반응하는 본보기(해석), 다섯 줄 파이프 비교표 | 전체 |
| 동물 뇌 대시보드 | 네 뇌를 회전·신호 흐름으로 보기, 센 범위를 밝힌 뉴런 수 막대(로그 눈금) | 초파리 · 까마귀 · 돼지 · 원숭이 |
| 모델 지도 | 퍼셉트론 · 다층 퍼셉트론 · CNN/YOLO · 해독기 · 강화학습 · end-to-end | — |
| ① 퍼셉트론 | 다가오면 뛰는 가장 작은 신경망 | 초파리 (돌리기) |
| ② CNN과 YOLO | 확신도 문턱, 정밀도·재현율 | 까마귀 (느끼기, 판정 보류) |
| ③ 해독기 | 아날로그 뇌 신호 → 디지털 데이터 → 다리 움직임 예측 | 돼지 거트루드 (읽기) |
| ④ 강화학습 | 보상(바나나 스무디)과 Q-러닝 퐁, RLHF 연결 | 원숭이 페이저 (배우기) |
| ⑤ end-to-end | 카메라에서 핸들까지 신경망 하나 | 테슬라 FSD v12 (비교) |
| 대결 | 채널을 다 쓸까, 잘 골라 쓸까 — 초파리 80.0% vs 주판봇 70.0% | 원숭이 퐁 해독기 |
| ⑥ 응용 | 학습한 인식 + 반사 + 비상 규칙으로 자율비행 드론, 뇌 신호 외골격 사례 | 드론 · 로봇 |
| 실험 결과 카드 | FlyWire, 까마귀 보고 뉴런, 거트루드, BrainEx, 페이저, FSD v12 (결과의 방향만 옮긴 도식) | — |
| 실습편 A~F | Colab 코드, AI 프롬프트, 용어, 비유 모음, 출처, 교육자 팁 | — |
| 지식 색인 · 꾸러미 | 검색·미니 그래프, 온톨로지·서지 ZIP(JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS) | — |

## 보는 법

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `(root)`. 그러면 `index.html`이 첫 화면이 됩니다.
- **내 컴퓨터:** 저장소를 내려받아 `index.html`을 브라우저로 엽니다. 파일은 같은 폴더에 두어야 링크가 동작합니다.

## 그림 넣기

| 키 | 파일 | 지시문 | 상태 |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | 완료 (1600·960 WebP) |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | 완료 (1600·960 WebP) |
| 장면·컷 5장 | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | 대기 (페이지에 자리만 있음) |

표지는 WebP 1600×900(220 KB 이하)으로 위 경로에 올리면 페이지가 자동으로 바꿔 씁니다. 그림이 없어도 페이지는 완성 상태입니다.

## 정확성 표시

- 노란 도장(**설명용 모형 · 도식 · 예시값 · 개략 모형**)이 붙은 그림은 실제 측정값이 아닙니다.
- 뉴럴링크·테슬라의 "생각 읽기", "의식 옮기기" 같은 말은 당시 회사가 밝힌 **목표**이며 시연된 결과가 아닙니다.
- 까마귀 의식 연구는 신경 표지를 보였고 해석은 논의 중이라 대결 판정을 하지 않았습니다.
- 확인이 필요한 항목(테슬라 공식 자료 대조, 원숭이 뉴런 수 원 논문 표, 칩 위치 원자료)은 본편 꾸러미 섹션의 "확인 필요 목록"에 있습니다.

## 시리즈

- 초파리 특별편 ①~③: [adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## 출처와 표기

주요 출처: Dorkenwald 외 (2024) *Nature* · Olkowicz 외 (2016) *PNAS* · Stacho 외 (2020), Nieder 외 (2020) *Science* · Jelsing 외 (2006) *J. Exp. Biol.* · Vrselja 외 (2019) *Nature* · Herculano-Houzel 외 (2007) *PNAS* · Redmon 외 (2016) CVPR · Benabid 외 (2019) *The Lancet Neurology* · 한겨레 · KT Enterprise · 동아사이언스 · CNN · Tom's Guide 보도 · Not a Tesla App 릴리스 노트. 전체 목록은 본편 바닥글과 꾸러미에 있습니다.

뉴럴링크·테슬라·마인크래프트는 각 회사의 상표이며, 이 저장소는 그 회사들과 관련이 없습니다. 기사 사진과 논문 그림은 쓰지 않고 새로 그렸습니다. 글꼴: IBM Plex Sans KR (Google Fonts, SIL Open Font License).

---

<a id="en"></a>

# Why did Neuralink implant chips in pig and monkey brains?

![Cover — four characters in a block field with fruit fly, crow, pig, and monkey, signals gathering into AbaBot](assets/img/cover_4.webp)

**AI Lab Explainer Dashboard · Fruit Fly Special 4** — by Ahn Sangsun (CEO, M-Robo Inc.)

An interactive English explainer that puts Neuralink's pig (2020) and monkey (2021) brain-chip experiments, the fruit fly wiring simulation, crow brain research, Tesla self-driving and YOLO, and autonomous drone design side by side as **one line of pipeline** (senses → encoder → brain/model → decoder → action), which you can run yourself. The Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot host.

| Files | Content |
|---|---|
| [index.html](index.en.html) | Contents — cover, learning goals, section links |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.en.html) | Main piece (single HTML, opens without install, about 30 minutes) |
| [prompts/](prompts/) | Prompts for cover and scene images (paste straight into Genspark, etc.) |
| `assets/img/` | Where to place the images (if empty, the page shows a placeholder cover) |

## Language

This series is available in the Korean original and six translated versions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: when you first open the Korean page, if your browser language is supported, it switches to that language version. Opening a translated address stays on it.
- Append `?lang=en` to the address to open that language directly.
- Language files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## Main piece structure

| Section | Content | Covered animal / case |
|---|---|---|
| Why animal brains first | Safety and decoding facts (fact) + a direct example of responding (interpretation), with a five-row pipeline comparison table | All |
| Animal brain dashboard | View four brains rotating and signal flow; bars show neuron counts with the covered range marked (log scale) | Fruit fly · crow · pig · monkey |
| Model map | Perceptron · multilayer perceptron · CNN/YOLO · decoder · reinforcement learning · end-to-end | — |
| ① Perceptron | The smallest neural network that jumps when something approaches | Fruit fly (running) |
| ② CNN and YOLO | Confidence threshold, precision and recall | Crow (feeling, verdict withheld) |
| ③ Decoder | Analog brain signal → digital data → leg movement prediction | Pig Gertrude (reading) |
| ④ Reinforcement learning | Rewards (banana smoothies), Q-learning Pong, RLHF connection | Monkey Pager (learning) |
| ⑤ end-to-end | One neural network from camera to steering | Tesla FSD v12 (comparison) |
| Showdown | Use all the channels or pick the good ones — fruit fly 80.0% vs AbaBot 70.0% | Monkey Pong decoder |
| ⑥ Applications | Autonomous drone from learned perception + reflexes + emergency rule; brain-signal exoskeleton case | Drone · robots |
| Experiment result cards | FlyWire, crow "saw it" neurons, Gertrude, BrainEx, Pager, FSD v12 (diagrams of the direction of results only) | — |
| Hands-on A–F | Colab code, AI prompts, terms, analogies, sources, educator tips | — |
| Knowledge index · bundle | Search and mini graph, ontology and bibliography ZIP (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS) | — |

## How to view

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `(root)`. Then `index.html` becomes the landing page.
- **On your computer:** download the repository and open `index.html` in a browser. Keep the files in the same folder so the links work.

## Adding images

| Key | Files | Prompt | Status |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | Done (1600·960 WebP) |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | Done (1600·960 WebP) |
| Scene and cut images, 5 | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | Pending (placeholder on the page) |

Put the cover as a WebP 1600×900 (220 KB or less) at the path above and the page switches to it automatically. The page is complete even without images.

## Accuracy labels

- Figures with the yellow stamp (**illustrative model · diagram · example values · rough model**) are not real measurements.
- Phrases like "reading thoughts" or "moving consciousness" from Neuralink and Tesla are **goals** the companies stated at the time, not demonstrated results.
- The crow consciousness study showed a neural marker, and the interpretation is still under debate, so the showdown does not give a verdict.
- Items needing confirmation (cross-checking Tesla's official material, the original paper table for monkey neuron counts, raw data on chip placement) are in the "Items to verify" list in the main piece's bundle section.

## Series

- Fruit Fly Special ①–③: [adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## Sources and attribution

Main sources: Dorkenwald et al. (2024) *Nature* · Olkowicz et al. (2016) *PNAS* · Stacho et al. (2020), Nieder et al. (2020) *Science* · Jelsing et al. (2006) *J. Exp. Biol.* · Vrselja et al. (2019) *Nature* · Herculano-Houzel et al. (2007) *PNAS* · Redmon et al. (2016) CVPR · Benabid et al. (2019) *The Lancet Neurology* · reports from Hankyoreh, KT Enterprise, Dong-A Science, CNN, and Tom's Guide · Not a Tesla App release notes. The full list is in the main piece's footer and bundle.

Neuralink, Tesla, and Minecraft are trademarks of their respective companies, and this repository is not affiliated with them. Article photos and paper figures are not used; everything is newly drawn. Font: IBM Plex Sans KR (Google Fonts, SIL Open Font License).

---

<a id="zh"></a>

# Neuralink为什么把芯片植入猪和猴子的大脑

![封面 — 方块原野上的四个角色与果蝇·乌鸦·猪·猴，信号汇集到算盘宝](assets/img/cover_4.webp)

**AI实验室解说仪表板 · 果蝇特别篇4** — 作者 Ahn Sangsun（M-Robo 公司 CEO）

这是一篇韩文交互解说：把伊隆·马斯克创办的Neuralink在猪（2020）、猴子（2021）大脑中植入芯片的实验，与果蝇连接图模拟、乌鸦大脑研究、特斯拉自动驾驶与YOLO，以及自主飞行无人机设计，用**一条管道**（感觉 → 编码器 → 大脑/模型 → 解码器 → 行动）并排放在一起，亲自运行。由博士、助手（Haru）、果蝇研究员、算盘宝主持。

| 文件 | 内容 |
|---|---|
| [index.html](index.zh.html) | 目录 — 封面、学习目标、章节导航 |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.zh.html) | 正文（单个HTML，无需安装即可打开，约30分钟） |
| [prompts/](prompts/) | 封面与场景插图生成指令（可直接粘贴到Genspark等工具） |
| `assets/img/` | 放置生成插图的位置（为空时页面以替代封面显示） |

## 语言

本系列提供韩文原版及6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框，或右下角的🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持语言，会切换到对应语言版。通过译文地址访问则直接打开。
- 在地址末尾加上`?lang=en`之类即可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## 正文结构

| 章节 | 内容 | 负责的动物 / 案例 |
|---|---|---|
| 为什么从动物大脑开始 | 安全与解码（事实）+ 立即反应的示例（解读），五行管道对比表 | 全部 |
| 动物大脑仪表板 | 用旋转与信号流查看四种大脑，以标出范围的神经元数量条形图（对数刻度） | 果蝇 · 乌鸦 · 猪 · 猴 |
| 模型地图 | 感知机 · 多层感知机 · CNN/YOLO · 解码器 · 强化学习 · 端到端 | — |
| ① 感知机 | 靠近就跳的最小神经网络 | 果蝇（运行） |
| ② CNN与YOLO | 置信度阈值、精确率与召回率 | 乌鸦（感受，判定保留） |
| ③ 解码器 | 模拟脑信号 → 数字数据 → 腿部动作预测 | 猪Gertrude（读取） |
| ④ 强化学习 | 奖励（香蕉奶昔）与Q-学习Pong、RLHF连接 | 猴子Pager（学习） |
| ⑤ end-to-end | 从摄像头到方向盘的一个神经网络 | 特斯拉FSD v12（对比） |
| 对决 | 全部通道用，还是挑着用？——果蝇80.0% vs 算盘宝70.0% | 猴子Pong解码器 |
| ⑥ 应用 | 学习的识别 + 反射 + 紧急规则构成的自主飞行无人机，以及脑信号外骨骼案例 | 无人机 · 机器人 |
| 实验结果卡片 | FlyWire、乌鸦“看见了”神经元、Gertrude、BrainEx、Pager、FSD v12（仅示意结果的方向） | — |
| 实践篇A~F | Colab代码、AI提示词、术语、比喻汇总、出处、教育者提示 | — |
| 知识索引 · 资料包 | 搜索·迷你图、本体·文献ZIP（JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS） | — |

## 如何查看

- **GitHub Pages：** Settings → Pages → Deploy from a branch → `main` / `(root)`。之后`index.html`即为首页。
- **本机：** 下载仓库后用浏览器打开`index.html`。文件需位于同一文件夹，链接才能正常工作。

## 插图放置

| 键 | 文件 | 指令 | 状态 |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | 完成（1600·960 WebP） |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | 完成（1600·960 WebP） |
| 场景·分镜 5张 | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | 待定（页面中仅有占位） |

封面请以WebP 1600×900（220 KB以下）放入上述路径，页面会自动替换。即使没有插图，页面也是完整的。

## 准确性标示

- 带黄色印章（**说明用模型 · 示意 · 示例值 · 概略模型**）的图并非实际测量值。
- Neuralink、特斯拉所说的“读取想法”“转移意识”等，是当时公司所述的**目标**，而非已演示的结果。
- 乌鸦意识研究显示了神经标志，但解释仍在讨论中，因此未作对决判定。
- 需要核实的项目（与特斯拉官方资料对照、猴子神经元数量的原论文表格、芯片位置的原始资料）见正文资料包部分的“需确认文献清单”。

## 系列

- 果蝇特别篇①~③：[adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## 出处与标注

主要出处：Dorkenwald等（2024）*Nature* · Olkowicz等（2016）*PNAS* · Stacho等（2020）、Nieder等（2020）*Science* · Jelsing等（2006）*J. Exp. Biol.* · Vrselja等（2019）*Nature* · Herculano-Houzel等（2007）*PNAS* · Redmon等（2016）CVPR · Benabid等（2019）*The Lancet Neurology* · 韩民族日报、KT Enterprise、东亚科学、CNN、Tom's Guide报道 · Not a Tesla App更新日志。完整列表见正文页脚与资料包。

Neuralink、特斯拉、Minecraft为各公司的商标，本仓库与这些公司无关。新闻照片与论文图未使用，而是重新绘制。字体：IBM Plex Sans KR（Google Fonts，SIL Open Font License）。

---

<a id="ja"></a>

# ニューラリンクはなぜブタとサルの脳にチップを入れたのか

![表紙 — ブロックの原っぱの四人のキャラクターと、ショウジョウバエ・カラス・ブタ・サル、信号がアバボットに集まる](assets/img/cover_4.webp)

**AI研究室解説ダッシュボード · ショウジョウバエ特別編 4** — 文 · Ahn Sangsun（株式会社M-Robo 代表）

イーロン・マスクが立ち上げたニューラリンクが、ブタ（2020）・サル（2021）の脳にチップを埋め込んだ実験を、ショウジョウバエの配線図シミュレーション、カラスの脳研究、テスラの自動運転・YOLO、そして自律飛行ドローンの設計まで **一本の線のパイプ**（感覚 → エンコーダ → 脳/モデル → デコーダ → 行動）で並べ、実際に動かして比べるインタラクティブな日本語解説です。博士 · 助手（ハル）· 初期ショウジョウバエ研究員 · アバボットが進行します。

| ファイル | 内容 |
|---|---|
| [index.html](index.ja.html) | 目次 — 表紙、学習目標、セクションへのショートカット |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.ja.html) | 本編（HTML一枚、インストール不要、約30分） |
| [prompts/](prompts/) | 表紙・場面の絵の生成指示文（Gensparkなどにそのまま貼り付け） |
| `assets/img/` | 受け取った絵を入れる場所（空なら、ページが代わりの表紙を描きます） |

## 言語

このシリーズは韓国語の原本と、外国語版6つで見られます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語であれば、その言語版へ移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## 本編の構成

| セクション | 内容 | 担当する動物 / 事例 |
|---|---|---|
| なぜ動物の脳からだったのか | 安全・解読（事実）＋すぐ反応する手本（解釈）、五行のパイプ比較表 | 全体 |
| 動物脳ダッシュボード | 四つの脳を回転・信号の流れで見る、対象範囲を示したニューロン数の棒グラフ（対数目盛り） | ショウジョウバエ · カラス · ブタ · サル |
| モデルマップ | パーセプトロン · 多層パーセプトロン · CNN/YOLO · デコーダ · 強化学習 · エンドツーエンド | — |
| ① パーセプトロン | 近づくと跳ぶ最小のニューラルネットワーク | ショウジョウバエ（回す） |
| ② CNNとYOLO | 確信度のしきい値、適合率・再現率 | カラス（感じる、判定保留） |
| ③ デコーダ | アナログの脳信号 → デジタルデータ → 脚の動きの予測 | ブタのゲルトルード（読む） |
| ④ 強化学習 | 報酬（バナナスムージー）とQラーニングのポン、RLHFのつながり | サルのパワー（学ばせる） |
| ⑤ end-to-end | カメラからハンドルまでニューラルネットワーク一つ | テスラ FSD v12（比較） |
| 対決 | チャンネルを全部使うか、選んで使うか — ショウジョウバエ80.0% vs アバボット70.0% | サルのポンのデコーダ |
| ⑥ 応用 | 学習した認識＋反射＋非常ルールで自律飛行ドローン、脳信号の外骨格の事例 | ドローン · ロボット |
| 実験結果カード | FlyWire、カラスの「見た」ニューロン、ゲルトルード、BrainEx、パワー、FSD v12（結果の方向だけを写した図） | — |
| 実習編 A〜F | Colabコード、AIプロンプト、用語、たとえのまとめ、出典、教育者のヒント | — |
| 知識索引 · パック | 検索・ミニグラフ、オントロジー・書誌ZIP（JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS） | — |

## 見方

- **GitHub Pages：** Settings → Pages → Deploy from a branch → `main` / `(root)`。すると `index.html` が最初の画面になります。
- **自分のパソコン：** リポジトリをダウンロードし、`index.html` をブラウザで開きます。ファイルは同じフォルダに置いておく必要があります。

## 絵の入れ方

| キー | ファイル | 指示文 | 状態 |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | 完了（1600·960 WebP） |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | 完了（1600·960 WebP） |
| 場面・コマ 5枚 | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | 待機（ページに場所だけあります） |

表紙はWebP 1600×900（220 KB以下）で上のパスに置くと、ページが自動で差し替えます。絵がなくてもページは完成した状態です。

## 正確性の表示

- 黄色のスタンプ（**説明用モデル · 図式 · 例示値 · 概略モデル**）が付いた図は、実際の測定値ではありません。
- ニューラリンク・テスラの「思考を読む」「意識を移す」などの言葉は、当時の会社が明かした**目標**であり、実証された結果ではありません。
- カラスの意識研究は神経指標を示したもので、解釈は議論中のため、対決の判定はしていません。
- 確認が必要な項目（テスラ公式資料との照合、サルのニューロン数の原論文の表、チップの位置の一次資料）は、本編のパックのセクションの「要確認リスト」にあります。

## シリーズ

- ショウジョウバエ特別編 ①〜③：[adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## 出典と表記

主な出典：Dorkenwald ら（2024）*Nature* · Olkowicz ら（2016）*PNAS* · Stacho ら（2020）、Nieder ら（2020）*Science* · Jelsing ら（2006）*J. Exp. Biol.* · Vrselja ら（2019）*Nature* · Herculano-Houzel ら（2007）*PNAS* · Redmon ら（2016）CVPR · Benabid ら（2019）*The Lancet Neurology* · ハンギョレ · KT Enterprise · 東亜サイエンス · CNN · Tom's Guideの報道 · Not a Tesla Appのリリースノート。全リストは本編のフッターとパックにあります。

ニューラリンク・テスラ・マインクラフトは各社の商標であり、このリポジトリはそれらの会社とは関係ありません。記事の写真や論文の図は使わず、新しく描きました。フォント：IBM Plex Sans KR（Google Fonts、SIL Open Font License）。

---

<a id="uz"></a>

# Nima uchun Neyralink cho'chqa va maymun miyasiga chip o'rnatdi

![Muqova — blok dalasida to‘rt personaj, pashsha, qarg‘a, cho‘chqa va maymun, signallar AbaBot ga yig‘iladi](assets/img/cover_4.webp)

**AI laboratoriyasi tushuntirish paneli · Pashsha maxsus son 4** — muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)

Ilon Mask asos solgan Neuralinkning cho‘chqa (2020) va maymun (2021) miyasiga chip qo‘ygan tajribasini, pashsha simlar xaritasi simulyatsiyasi, qarg‘a miya tadqiqoti, Tesla avtonom haydashi va YOLO, avtonom parvoz drone loyihasigacha **bitta quvur** (sezgi → kodlovchi → miya/model → dekoder → harakat) bo‘yicha qatorlab, o‘zingiz ishga tushirib ko‘radigan interaktiv o‘zbekcha tushuntirish. Doktor · yordamchi (Haru) · pashsha tadqiqotchisi · AbaBot olib boradi.

| Fayllar | Mazmun |
|---|---|
| [index.html](index.uz.html) | Mundarija — muqova, o‘rganish maqsadlari, bo‘limlarga havola |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.uz.html) | Asosiy qism (bitta HTML, o‘rnatmasdan ochiladi, taxminan 30 daqiqa) |
| [prompts/](prompts/) | Muqova va sahna rasmlarini yaratish ko‘rsatmasi (Genspark va b. ga to‘g‘ridan-to‘g‘ri nusxalang) |
| `assets/img/` | Olingan rasmlar qo‘yiladigan joy (bo‘sh bo‘lsa, sahifa zaxira muqovani ko‘rsatadi) |

## Til

Bu seriya koreys asl nusxasi va 6 ta tarjima tilida ko‘riladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchidan yoki pastki o‘ng 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi versiyaga o‘tadi. Tarjima manzilidan kirsangiz, o‘sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, shu tilda darhol ochiladi.
- Til fayli `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## Asosiy qism tuzilishi

| Bo‘lim | Mazmun | Mas’ul hayvon / misol |
|---|---|---|
| Nega avval hayvon miyasi | Xavfsizlik va dekodlash (fakt) + tezkor reaksiya beradigan namuna (talqin), besh qatorli quvur solishtirish jadvali | Hammasi |
| Hayvon miyasi paneli | To‘rt miyani aylantirish va signal oqimi bilan ko‘rish, kuchli qamrov ko‘rsatilgan neyron soni ustunlari (logarifmik shkala) | Pashsha · qarg‘a · cho‘chqa · maymun |
| Model xaritasi | Perseptron · ko‘p qatlamli perseptron · CNN/YOLO · dekoder · mustahkamlovchi o‘rganish · end-to-end | — |
| ① Perseptron | Yaqinlashsa sakraydigan eng kichik neyron tarmoq | Pashsha (aylantirish) |
| ② CNN va YOLO | Ishonch chegarasi, aniqlik va to‘liqlik | Qarg‘a (his qildirish, hukm kutilmoqda) |
| ③ Dekoder | Analog miya signali → raqamli ma’lumot → oyoq harakati bashorati | Cho‘chqa Gertruda (o‘qish) |
| ④ Mustahkamlovchi o‘rganish | Mukofot (banan smuti) va Q-o‘rganish pongi, RLHF bog‘lanishi | Maymun Pager (o‘rganish) |
| ⑤ end-to-end | Kameradan rulgacha bitta neyron tarmoq | Tesla FSD v12 (solishtirish) |
| Bellashuv | Barcha kanalni ishlatamizmi yoki tanlab ishlatamizmi — pashsha 80,0% va AbaBot 70,0% | Maymun pong dekoderi |
| ⑥ Amaliyot | O‘rgangan tanib olish + refleks + favqulodda qoida bilan avtonom parvoz drone, miya signali bilan exoskelet namunasi | Drone · robotlar |
| Tajriba natijalari kartalari | FlyWire, qarg‘a neyronlari, Gertruda, BrainEx, Pager, FSD v12 (natijaning faqat yo‘nalishi chizmada) | — |
| Amaliy qism A–F | Colab kodi, AI ko‘rsatmalari, atamalar, o‘xshatishlar, manbalar, o‘qituvchi maslahatlari | — |
| Bilimlar indeksi · to‘plam | Qidiruv · mini graf, ontologiya va bibliografiya ZIP (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS) | — |

## Qanday ko‘rish

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `(root)`. Shunda `index.html` birinchi sahifa bo‘ladi.
- **Kompyuterda:** omborni yuklab, `index.html` ni brauzerda oching. Havolalar ishlashi uchun fayllar bir papkada bo‘lishi kerak.

## Rasm qo‘yish

| Kalit | Fayllar | Ko‘rsatma | Holat |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | Tayyor (1600·960 WebP) |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | Tayyor (1600·960 WebP) |
| Sahna va kadrlar 5 ta | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | Kutilmoqda (sahifada joy bor) |

Muqova WebP 1600×900 (220 KB dan kam) bo‘lib yuqoridagi yo‘lga yuklansa, sahifa avtomatik almashtiradi. Rasm bo‘lmasa ham sahifa tayyor.

## Aniqlik belgisi

- Sariq muhr (**tushuntirish modeli · chizma · misol qiymatlar · taxminiy model**) bor rasmlar haqiqiy o‘lchov emas.
- Neuralink va Teslaning "fikrni o‘qish", "ongni ko‘chirish" kabi iboralari o‘sha paytda kompaniyalar e’lon qilgan **maqsad**, namoyish qilingan natija emas.
- Qarg‘a ong tadqiqoti neyron belgi ko‘rsatgan, talqin bahsli bo‘lgani uchun bellashuvda hukm chiqarilmagan.
- Tekshirish kerak bo‘lgan bandlar (Tesla rasmiy manbalari bilan solishtirish, maymun neyron soni asl maqola jadvali, chip joylashuvining asl ma’lumotlari) asosiy qismning to‘plam bo‘limidagi "Tekshirish kerak ro‘yxati"da.

## Seriya

- Pashsha maxsus son ①–③: [adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## Manbalar va belgilash

Asosiy manbalar: Dorkenwald va boshq. (2024) *Nature* · Olkowicz va boshq. (2016) *PNAS* · Stacho va boshq. (2020), Nieder va boshq. (2020) *Science* · Jelsing va boshq. (2006) *J. Exp. Biol.* · Vrselja va boshq. (2019) *Nature* · Herculano-Houzel va boshq. (2007) *PNAS* · Redmon va boshq. (2016) CVPR · Benabid va boshq. (2019) *The Lancet Neurology* · Hankyoreh · KT Enterprise · Dong-A Science · CNN · Tom's Guide xabarlari · Not a Tesla App reliz eslatmasi. To‘liq ro‘yxat asosiy qism pastki qismida va to‘plamda.

Neuralink, Tesla va Minecraft — tegishli kompaniyalarning savdo belgilari; bu ombor ularga aloqador emas. Gazeta fotosuratlari va maqola rasmlari ishlatilmagan, yangidan chizilgan. Shrift: IBM Plex Sans KR (Google Fonts, SIL Open Font License).

---

<a id="ru"></a>

# Зачем Neuralink ставил чипы в мозг свиньи и обезьяны

![Обложка — четыре персонажа на блочном поле, дрозофила, ворона, свинья и обезьяна, сигналы сходятся к АбаБоту](assets/img/cover_4.webp)

**Панель пояснений AI-лаборатории · Специальный выпуск о дрозофиле 4** — текст · Ahn Sangsun (генеральный директор M-Robo)

Интерактивное пояснение на корейском: эксперименты Neuralink (свинья в 2020, обезьяна в 2021) с чипами в мозгу, симуляция схемы мозга дрозофилы, исследование мозга вороны, автопилот Tesla и YOLO и проект дрона-автопилота — всё в **одной линии** (ощущение → кодировщик → мозг/модель → декодер → действие), которую можно запускать прямо на странице. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот.

| Файлы | Содержание |
|---|---|
| [index.html](index.ru.html) | Оглавление — обложка, цели обучения, переходы по разделам |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.ru.html) | Основная часть (один HTML, открывается без установки, около 30 минут) |
| [prompts/](prompts/) | Промпты для создания обложки и сцен (вставить в Genspark и др.) |
| `assets/img/` | Куда класть готовые картинки (если пусто, страница покажет запасную обложку) |

## Язык

Серия доступна на корейском оригинале и на шести языках.

- Как выбрать: в верхнем меню выберите язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматически: при первом открытии корейской страницы, если язык браузера поддерживается, страница перейдёт на переводную версию. Если открыт адрес переводной версии, она откроется сразу.
- Чтобы открыть сразу на нужном языке, добавьте в конец адреса `?lang=en` (или другой код).
- Файлы переводов имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## Структура основной части

| Раздел | Содержание | Животное / пример |
|---|---|---|
| Почему сначала мозг животных | Факты о безопасности и декодировании (факты) + пример, который сразу реагирует (интерпретация), таблица сравнения конвейеров в пять строк | Всё |
| Панель мозгов животных | Четыре мозга с поворотом и потоком сигналов, столбцы числа нейронов в охвате (логарифмическая шкала) | Дрозофила · ворона · свинья · обезьяна |
| Карта моделей | Перцептрон · многослойный перцептрон · CNN/YOLO · декодер · обучение с подкреплением · сквозная структура | — |
| ① Перцептрон | Простейшая нейросеть, которая прыгает, если приближается | Дрозофила (запуск) |
| ② CNN и YOLO | Порог уверенности, точность и полнота | Ворона (ощущение, решение отложено) |
| ③ Декодер | Аналоговый мозговой сигнал → цифровые данные → предсказание движения ноги | Свинья Гертруда (чтение) |
| ④ Обучение с подкреплением | Награда (банановый смузи), Q-обучение Pong и связь с RLHF | Обезьяна Фазер (обучение) |
| ⑤ end-to-end | Одна нейросеть от камеры до руля | Tesla FSD v12 (сравнение) |
| Поединок | Использовать все каналы или выбирать лучшие — дрозофила 80,0% против АбаБота 70,0% | Декодер для Pong у обезьяны |
| ⑥ Применение | Обученное распознавание + рефлексы + аварийные правила для автономного дрона, пример экзоскелета с сигналами мозга | Дрон · робот |
| Карточки экспериментов | FlyWire, нейрон «видел» у вороны, Гертруда, BrainEx, PhaseR, FSD v12 (схематично, только направление результатов) | — |
| Практикумы A–F | Код Colab, промпты для ИИ, термины, коллекция аналогий, источники, советы преподавателю | — |
| Указатель знаний · пакет | Поиск и мини-граф, онтология и библиография ZIP (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS) | — |

## Как пользоваться

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `(root)`. После этого `index.html` станет первой страницей.
- **На компьютере:** скачайте репозиторий и откройте `index.html` в браузере. Файлы должны оставаться в одной папке, чтобы ссылки работали.

## Куда класть картинки

| Ключ | Файлы | Промпт | Статус |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | Готово (1600·960 WebP) |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | Готово (1600·960 WebP) |
| Сцены и кадры, 5 изображений | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | Ожидает (место на странице уже есть) |

Обложку сохраните как WebP 1600×900 (не более 220 КБ) по указанному пути, и страница подменит её автоматически. Без картинок страница всё равно полностью работает.

## Пометки о точности

- Рисунки с жёлтым штампом (**учебная модель · схема · примерные значения · грубая модель**) не являются реальными измерениями.
- Выражения вроде «читать мысли» и «переносить сознание» у Neuralink и Tesla — это **цели**, которые заявляли компании, а не продемонстрированные результаты.
- Исследование сознания у вороны показало нейронный маркер, но интерпретация ещё обсуждается, поэтому вердикта в поединке нет.
- Пункты, требующие проверки (сверка с официальными данными Tesla, таблица из исходной статьи о числе нейронов обезьяны, исходные данные о положении чипа), перечислены в разделе «Пакет» основной части.

## Серия

- Специальный выпуск о дрозофиле ①–③: [adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## Источники и ссылки

Основные источники: Dorkenwald и др. (2024) *Nature* · Olkowicz и др. (2016) *PNAS* · Stacho и др. (2020), Nieder и др. (2020) *Science* · Jelsing и др. (2006) *J. Exp. Biol.* · Vrselja и др. (2019) *Nature* · Herculano-Houzel и др. (2007) *PNAS* · Redmon и др. (2016) CVPR · Benabid и др. (2019) *The Lancet Neurology* · репортажи Hankyoreh, KT Enterprise, Dong-A Science, CNN, Tom's Guide · примечания к релизу Not a Tesla App. Полный список — внизу основной части и в пакете.

Neuralink, Tesla и Minecraft — торговые марки соответствующих компаний; этот репозиторий с ними не связан. Фото из статей и рисунки из публикаций не используются, все изображения нарисованы заново. Шрифт: IBM Plex Sans KR (Google Fonts, SIL Open Font License).

---

<a id="vi"></a>

# Vì sao Neuralink cấy chip vào não lợn và khỉ

![Bìa — bốn nhân vật trên cánh đồng khối, ruồi giấm, quạ, lợn và khỉ, tín hiệu hội tụ về AbaBot](assets/img/cover_4.webp)

**Bảng giải thích Phòng thí nghiệm AI · Đặc biệt Ruồi giấm 4** — Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

Đây là phần giải thích tương tác tiếng Hàn, đặt thí nghiệm chip Neuralink của Elon Musk trên não lợn (2020) và khỉ (2021), mô phỏng dây nối não ruồi giấm, nghiên cứu não quạ, lái tự động Tesla và YOLO, cho đến thiết kế máy bay không người lái tự hành lên **một dòng đường ống** (cảm biến → bộ mã hóa → não/mô hình → bộ giải mã → hành động) và tự chạy thử. Tiến sĩ · trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt.

| Tệp | Nội dung |
|---|---|
| [index.html](index.vi.html) | Mục lục — bìa, mục tiêu học, đường tắt tới các mục |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.vi.html) | Phần chính (một HTML, mở không cần cài đặt, khoảng 30 phút) |
| [prompts/](prompts/) | Chỉ dẫn tạo ảnh bìa và cảnh (dán nguyên văn vào Genspark v.v.) |
| `assets/img/` | Nơi đặt ảnh tạo ra (nếu trống, trang sẽ dùng ảnh bìa thay thế) |

## Ngôn ngữ

Loạt bài này có bản tiếng Hàn gốc và sáu bản ngôn ngữ khác.

- Cách chọn: chọn ở hộp 🌐 ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở ngay.
- Thêm vào cuối địa chỉ kiểu `?lang=en` để mở ngay bằng ngôn ngữ đó.
- Tên file bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc phần chính

| Mục | Nội dung | Động vật / trường hợp đảm nhiệm |
|---|---|---|
| Vì sao bắt đầu từ não động vật | Hai sự kiện an toàn và giải mã (sự thật) + một ví dụ phản ứng ngay (diễn giải), bảng so sánh đường ống năm dòng | Tất cả |
| Bảng điều khiển não động vật | Xem bốn bộ não xoay và dòng tín hiệu, thanh số nơ-ron theo thang log có làm rõ phạm vi ước tính | Ruồi giấm · quạ · lợn · khỉ |
| Bản đồ mô hình | Perceptron · perceptron đa lớp · CNN/YOLO · bộ giải mã · học tăng cường · end-to-end | — |
| ① Perceptron | Mạng nơ-ron nhỏ nhất nhảy khi thấy đến gần | Ruồi giấm (chạy) |
| ② CNN và YOLO | Ngưỡng độ tin cậy, độ chính xác và độ phủ | Quạ (cảm nhận, hoãn phán quyết) |
| ③ Bộ giải mã | Tín hiệu não tương tự → dữ liệu số → dự đoán chuyển động chân | Lợn Gertrude (đọc) |
| ④ Học tăng cường | Phần thưởng (sinh tố chuối), Pong Q-learning và kết nối RLHF | Khỉ Pager (học) |
| ⑤ end-to-end | Một mạng nơ-ron từ camera đến vô lăng | Tesla FSD v12 (so sánh) |
| Đối đầu | Dùng hết kênh hay chọn lọc kênh — Ruồi giấm 80,0% so với AbaBot 70,0% | Bộ giải mã Pong của khỉ |
| ⑥ Ứng dụng | Máy bay không người lái tự hành bằng nhận diện đã học + phản xạ + quy tắc khẩn cấp, ví dụ ngoại khung điều khiển bằng tín hiệu não | Máy bay không người lái · robot |
| Thẻ kết quả thí nghiệm | FlyWire, nơ-ron quạ báo "thấy", Gertrude, BrainEx, Pager, FSD v12 (sơ đồ chỉ hướng kết quả) | — |
| Bài thực hành A~F | Mã Colab, prompt AI, thuật ngữ, bộ ví von, nguồn, mẹo cho giáo viên | — |
| Chỉ mục tri thức · gói | Tìm kiếm · đồ thị mini, ZIP ontology và thư mục (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS) | — |

## Cách xem

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `(root)`. Khi đó `index.html` sẽ là trang đầu.
- **Trên máy tính:** tải kho về rồi mở `index.html` bằng trình duyệt. Các file phải nằm cùng thư mục để liên kết hoạt động.

## Đặt ảnh

| Khóa | Tệp | Chỉ dẫn | Trạng thái |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | Hoàn thành (WebP 1600·960) |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | Hoàn thành (WebP 1600·960) |
| 5 ảnh cảnh · cắt | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | Đang chờ (chỉ có chỗ trống trên trang) |

Ảnh bìa là WebP 1600×900 (dưới 220 KB), đặt vào đường dẫn trên thì trang tự thay. Không có ảnh thì trang vẫn hoàn chỉnh.

## Ký hiệu độ chính xác

- Hình có dấu vàng (**mô hình minh họa · sơ đồ · giá trị ví dụ · mô hình phỏng chừng**) không phải là số đo thật.
- Các cụm như "đọc suy nghĩ", "chuyển ý thức" của Neuralink và Tesla là **mục tiêu** công ty nêu khi đó, không phải kết quả đã được trình diễn.
- Nghiên cứu ý thức của quạ cho thấy dấu hiệu thần kinh và cách diễn giải vẫn đang bàn luận, nên không đưa ra phán quyết thắng thua.
- Các mục cần xác nhận (đối chiếu tài liệu chính thức của Tesla, bảng số nơ-ron khỉ trong bài gốc, dữ liệu gốc vị trí chip) có trong "Danh sách cần kiểm tra" ở mục gói của phần chính.

## Loạt bài

- Đặc biệt Ruồi giấm ①~③: [adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## Nguồn và cách ghi

Nguồn chính: Dorkenwald và cộng sự (2024) *Nature* · Olkowicz và cộng sự (2016) *PNAS* · Stacho và cộng sự (2020), Nieder và cộng sự (2020) *Science* · Jelsing và cộng sự (2006) *J. Exp. Biol.* · Vrselja và cộng sự (2019) *Nature* · Herculano-Houzel và cộng sự (2007) *PNAS* · Redmon và cộng sự (2016) CVPR · Benabid và cộng sự (2019) *The Lancet Neurology* · Báo chí Hankyoreh · KT Enterprise · Dong-A Science · CNN · Tom's Guide · Ghi chú phát hành Not a Tesla App. Danh sách đầy đủ nằm ở chân trang phần chính và gói.

Neuralink, Tesla và Minecraft là thương hiệu của từng công ty; kho này không liên quan đến các công ty đó. Ảnh báo chí và hình trong bài báo không được dùng, mà vẽ mới. Phông chữ: IBM Plex Sans KR (Google Fonts, SIL Open Font License).

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Why did Neuralink implant chips in pig and monkey brains?

![Cover — four characters in a block field with fruit fly, crow, pig, and monkey, signals gathering into AbaBot](assets/img/cover_4.webp)

**AI Lab Explainer Dashboard · Fruit Fly Special 4** — by Ahn Sangsun (CEO, M-Robo Inc.)

An interactive English explainer that puts Neuralink's pig (2020) and monkey (2021) brain-chip experiments, the fruit fly wiring simulation, crow brain research, Tesla self-driving and YOLO, and autonomous drone design side by side as **one line of pipeline** (senses → encoder → brain/model → decoder → action), which you can run yourself. The Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot host.

| Files | Content |
|---|---|
| [index.html](index.en.html) | Contents — cover, learning goals, section links |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.en.html) | Main piece (single HTML, opens without install, about 30 minutes) |
| [prompts/](prompts/) | Prompts for cover and scene images (paste straight into Genspark, etc.) |
| `assets/img/` | Where to place the images (if empty, the page shows a placeholder cover) |

## Language

This series is available in the Korean original and six translated versions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: when you first open the Korean page, if your browser language is supported, it switches to that language version. Opening a translated address stays on it.
- Append `?lang=en` to the address to open that language directly.
- Language files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## Main piece structure

| Section | Content | Covered animal / case |
|---|---|---|
| Why animal brains first | Safety and decoding facts (fact) + a direct example of responding (interpretation), with a five-row pipeline comparison table | All |
| Animal brain dashboard | View four brains rotating and signal flow; bars show neuron counts with the covered range marked (log scale) | Fruit fly · crow · pig · monkey |
| Model map | Perceptron · multilayer perceptron · CNN/YOLO · decoder · reinforcement learning · end-to-end | — |
| ① Perceptron | The smallest neural network that jumps when something approaches | Fruit fly (running) |
| ② CNN and YOLO | Confidence threshold, precision and recall | Crow (feeling, verdict withheld) |
| ③ Decoder | Analog brain signal → digital data → leg movement prediction | Pig Gertrude (reading) |
| ④ Reinforcement learning | Rewards (banana smoothies), Q-learning Pong, RLHF connection | Monkey Pager (learning) |
| ⑤ end-to-end | One neural network from camera to steering | Tesla FSD v12 (comparison) |
| Showdown | Use all the channels or pick the good ones — fruit fly 80.0% vs AbaBot 70.0% | Monkey Pong decoder |
| ⑥ Applications | Autonomous drone from learned perception + reflexes + emergency rule; brain-signal exoskeleton case | Drone · robots |
| Experiment result cards | FlyWire, crow "saw it" neurons, Gertrude, BrainEx, Pager, FSD v12 (diagrams of the direction of results only) | — |
| Hands-on A–F | Colab code, AI prompts, terms, analogies, sources, educator tips | — |
| Knowledge index · bundle | Search and mini graph, ontology and bibliography ZIP (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS) | — |

## How to view

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `(root)`. Then `index.html` becomes the landing page.
- **On your computer:** download the repository and open `index.html` in a browser. Keep the files in the same folder so the links work.

## Adding images

| Key | Files | Prompt | Status |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | Done (1600·960 WebP) |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | Done (1600·960 WebP) |
| Scene and cut images, 5 | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | Pending (placeholder on the page) |

Put the cover as a WebP 1600×900 (220 KB or less) at the path above and the page switches to it automatically. The page is complete even without images.

## Accuracy labels

- Figures with the yellow stamp (**illustrative model · diagram · example values · rough model**) are not real measurements.
- Phrases like "reading thoughts" or "moving consciousness" from Neuralink and Tesla are **goals** the companies stated at the time, not demonstrated results.
- The crow consciousness study showed a neural marker, and the interpretation is still under debate, so the showdown does not give a verdict.
- Items needing confirmation (cross-checking Tesla's official material, the original paper table for monkey neuron counts, raw data on chip placement) are in the "Items to verify" list in the main piece's bundle section.

## Series

- Fruit Fly Special ①–③: [adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## Sources and attribution

Main sources: Dorkenwald et al. (2024) *Nature* · Olkowicz et al. (2016) *PNAS* · Stacho et al. (2020), Nieder et al. (2020) *Science* · Jelsing et al. (2006) *J. Exp. Biol.* · Vrselja et al. (2019) *Nature* · Herculano-Houzel et al. (2007) *PNAS* · Redmon et al. (2016) CVPR · Benabid et al. (2019) *The Lancet Neurology* · reports from Hankyoreh, KT Enterprise, Dong-A Science, CNN, and Tom's Guide · Not a Tesla App release notes. The full list is in the main piece's footer and bundle.

Neuralink, Tesla, and Minecraft are trademarks of their respective companies, and this repository is not affiliated with them. Article photos and paper figures are not used; everything is newly drawn. Font: IBM Plex Sans KR (Google Fonts, SIL Open Font License).

---

<a id="en"></a>

# Why did Neuralink implant chips in pig and monkey brains?

![Cover — four characters in a block field with fruit fly, crow, pig, and monkey, signals gathering into AbaBot](assets/img/cover_4.webp)

**AI Lab Explainer Dashboard · Fruit Fly Special 4** — by Ahn Sangsun (CEO, M-Robo Inc.)

An interactive English explainer that puts Neuralink's pig (2020) and monkey (2021) brain-chip experiments, the fruit fly wiring simulation, crow brain research, Tesla self-driving and YOLO, and autonomous drone design side by side as **one line of pipeline** (senses → encoder → brain/model → decoder → action), which you can run yourself. The Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot host.

| Files | Content |
|---|---|
| [index.html](index.en.html) | Contents — cover, learning goals, section links |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.en.html) | Main piece (single HTML, opens without install, about 30 minutes) |
| [prompts/](prompts/) | Prompts for cover and scene images (paste straight into Genspark, etc.) |
| `assets/img/` | Where to place the images (if empty, the page shows a placeholder cover) |

## Language

This series is available in the Korean original and six translated versions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: when you first open the Korean page, if your browser language is supported, it switches to that language version. Opening a translated address stays on it.
- Append `?lang=en` to the address to open that language directly.
- Language files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## Main piece structure

| Section | Content | Covered animal / case |
|---|---|---|
| Why animal brains first | Safety and decoding facts (fact) + a direct example of responding (interpretation), with a five-row pipeline comparison table | All |
| Animal brain dashboard | View four brains rotating and signal flow; bars show neuron counts with the covered range marked (log scale) | Fruit fly · crow · pig · monkey |
| Model map | Perceptron · multilayer perceptron · CNN/YOLO · decoder · reinforcement learning · end-to-end | — |
| ① Perceptron | The smallest neural network that jumps when something approaches | Fruit fly (running) |
| ② CNN and YOLO | Confidence threshold, precision and recall | Crow (feeling, verdict withheld) |
| ③ Decoder | Analog brain signal → digital data → leg movement prediction | Pig Gertrude (reading) |
| ④ Reinforcement learning | Rewards (banana smoothies), Q-learning Pong, RLHF connection | Monkey Pager (learning) |
| ⑤ end-to-end | One neural network from camera to steering | Tesla FSD v12 (comparison) |
| Showdown | Use all the channels or pick the good ones — fruit fly 80.0% vs AbaBot 70.0% | Monkey Pong decoder |
| ⑥ Applications | Autonomous drone from learned perception + reflexes + emergency rule; brain-signal exoskeleton case | Drone · robots |
| Experiment result cards | FlyWire, crow "saw it" neurons, Gertrude, BrainEx, Pager, FSD v12 (diagrams of the direction of results only) | — |
| Hands-on A–F | Colab code, AI prompts, terms, analogies, sources, educator tips | — |
| Knowledge index · bundle | Search and mini graph, ontology and bibliography ZIP (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS) | — |

## How to view

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `(root)`. Then `index.html` becomes the landing page.
- **On your computer:** download the repository and open `index.html` in a browser. Keep the files in the same folder so the links work.

## Adding images

| Key | Files | Prompt | Status |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | Done (1600·960 WebP) |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | Done (1600·960 WebP) |
| Scene and cut images, 5 | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | Pending (placeholder on the page) |

Put the cover as a WebP 1600×900 (220 KB or less) at the path above and the page switches to it automatically. The page is complete even without images.

## Accuracy labels

- Figures with the yellow stamp (**illustrative model · diagram · example values · rough model**) are not real measurements.
- Phrases like "reading thoughts" or "moving consciousness" from Neuralink and Tesla are **goals** the companies stated at the time, not demonstrated results.
- The crow consciousness study showed a neural marker, and the interpretation is still under debate, so the showdown does not give a verdict.
- Items needing confirmation (cross-checking Tesla's official material, the original paper table for monkey neuron counts, raw data on chip placement) are in the "Items to verify" list in the main piece's bundle section.

## Series

- Fruit Fly Special ①–③: [adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## Sources and attribution

Main sources: Dorkenwald et al. (2024) *Nature* · Olkowicz et al. (2016) *PNAS* · Stacho et al. (2020), Nieder et al. (2020) *Science* · Jelsing et al. (2006) *J. Exp. Biol.* · Vrselja et al. (2019) *Nature* · Herculano-Houzel et al. (2007) *PNAS* · Redmon et al. (2016) CVPR · Benabid et al. (2019) *The Lancet Neurology* · reports from Hankyoreh, KT Enterprise, Dong-A Science, CNN, and Tom's Guide · Not a Tesla App release notes. The full list is in the main piece's footer and bundle.

Neuralink, Tesla, and Minecraft are trademarks of their respective companies, and this repository is not affiliated with them. Article photos and paper figures are not used; everything is newly drawn. Font: IBM Plex Sans KR (Google Fonts, SIL Open Font License).

---

<a id="zh"></a>

# Neuralink为什么把芯片植入猪和猴子的大脑

![封面 — 方块原野上的四个角色与果蝇·乌鸦·猪·猴，信号汇集到算盘宝](assets/img/cover_4.webp)

**AI实验室解说仪表板 · 果蝇特别篇4** — 作者 Ahn Sangsun（M-Robo 公司 CEO）

这是一篇韩文交互解说：把伊隆·马斯克创办的Neuralink在猪（2020）、猴子（2021）大脑中植入芯片的实验，与果蝇连接图模拟、乌鸦大脑研究、特斯拉自动驾驶与YOLO，以及自主飞行无人机设计，用**一条管道**（感觉 → 编码器 → 大脑/模型 → 解码器 → 行动）并排放在一起，亲自运行。由博士、助手（Haru）、果蝇研究员、算盘宝主持。

| 文件 | 内容 |
|---|---|
| [index.html](index.zh.html) | 目录 — 封面、学习目标、章节导航 |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.zh.html) | 正文（单个HTML，无需安装即可打开，约30分钟） |
| [prompts/](prompts/) | 封面与场景插图生成指令（可直接粘贴到Genspark等工具） |
| `assets/img/` | 放置生成插图的位置（为空时页面以替代封面显示） |

## 语言

本系列提供韩文原版及6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框，或右下角的🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持语言，会切换到对应语言版。通过译文地址访问则直接打开。
- 在地址末尾加上`?lang=en`之类即可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## 正文结构

| 章节 | 内容 | 负责的动物 / 案例 |
|---|---|---|
| 为什么从动物大脑开始 | 安全与解码（事实）+ 立即反应的示例（解读），五行管道对比表 | 全部 |
| 动物大脑仪表板 | 用旋转与信号流查看四种大脑，以标出范围的神经元数量条形图（对数刻度） | 果蝇 · 乌鸦 · 猪 · 猴 |
| 模型地图 | 感知机 · 多层感知机 · CNN/YOLO · 解码器 · 强化学习 · 端到端 | — |
| ① 感知机 | 靠近就跳的最小神经网络 | 果蝇（运行） |
| ② CNN与YOLO | 置信度阈值、精确率与召回率 | 乌鸦（感受，判定保留） |
| ③ 解码器 | 模拟脑信号 → 数字数据 → 腿部动作预测 | 猪Gertrude（读取） |
| ④ 强化学习 | 奖励（香蕉奶昔）与Q-学习Pong、RLHF连接 | 猴子Pager（学习） |
| ⑤ end-to-end | 从摄像头到方向盘的一个神经网络 | 特斯拉FSD v12（对比） |
| 对决 | 全部通道用，还是挑着用？——果蝇80.0% vs 算盘宝70.0% | 猴子Pong解码器 |
| ⑥ 应用 | 学习的识别 + 反射 + 紧急规则构成的自主飞行无人机，以及脑信号外骨骼案例 | 无人机 · 机器人 |
| 实验结果卡片 | FlyWire、乌鸦“看见了”神经元、Gertrude、BrainEx、Pager、FSD v12（仅示意结果的方向） | — |
| 实践篇A~F | Colab代码、AI提示词、术语、比喻汇总、出处、教育者提示 | — |
| 知识索引 · 资料包 | 搜索·迷你图、本体·文献ZIP（JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS） | — |

## 如何查看

- **GitHub Pages：** Settings → Pages → Deploy from a branch → `main` / `(root)`。之后`index.html`即为首页。
- **本机：** 下载仓库后用浏览器打开`index.html`。文件需位于同一文件夹，链接才能正常工作。

## 插图放置

| 键 | 文件 | 指令 | 状态 |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | 完成（1600·960 WebP） |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | 完成（1600·960 WebP） |
| 场景·分镜 5张 | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | 待定（页面中仅有占位） |

封面请以WebP 1600×900（220 KB以下）放入上述路径，页面会自动替换。即使没有插图，页面也是完整的。

## 准确性标示

- 带黄色印章（**说明用模型 · 示意 · 示例值 · 概略模型**）的图并非实际测量值。
- Neuralink、特斯拉所说的“读取想法”“转移意识”等，是当时公司所述的**目标**，而非已演示的结果。
- 乌鸦意识研究显示了神经标志，但解释仍在讨论中，因此未作对决判定。
- 需要核实的项目（与特斯拉官方资料对照、猴子神经元数量的原论文表格、芯片位置的原始资料）见正文资料包部分的“需确认文献清单”。

## 系列

- 果蝇特别篇①~③：[adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## 出处与标注

主要出处：Dorkenwald等（2024）*Nature* · Olkowicz等（2016）*PNAS* · Stacho等（2020）、Nieder等（2020）*Science* · Jelsing等（2006）*J. Exp. Biol.* · Vrselja等（2019）*Nature* · Herculano-Houzel等（2007）*PNAS* · Redmon等（2016）CVPR · Benabid等（2019）*The Lancet Neurology* · 韩民族日报、KT Enterprise、东亚科学、CNN、Tom's Guide报道 · Not a Tesla App更新日志。完整列表见正文页脚与资料包。

Neuralink、特斯拉、Minecraft为各公司的商标，本仓库与这些公司无关。新闻照片与论文图未使用，而是重新绘制。字体：IBM Plex Sans KR（Google Fonts，SIL Open Font License）。

---

<a id="ja"></a>

# ニューラリンクはなぜブタとサルの脳にチップを入れたのか

![表紙 — ブロックの原っぱの四人のキャラクターと、ショウジョウバエ・カラス・ブタ・サル、信号がアバボットに集まる](assets/img/cover_4.webp)

**AI研究室解説ダッシュボード · ショウジョウバエ特別編 4** — 文 · Ahn Sangsun（株式会社M-Robo 代表）

イーロン・マスクが立ち上げたニューラリンクが、ブタ（2020）・サル（2021）の脳にチップを埋め込んだ実験を、ショウジョウバエの配線図シミュレーション、カラスの脳研究、テスラの自動運転・YOLO、そして自律飛行ドローンの設計まで **一本の線のパイプ**（感覚 → エンコーダ → 脳/モデル → デコーダ → 行動）で並べ、実際に動かして比べるインタラクティブな日本語解説です。博士 · 助手（ハル）· 初期ショウジョウバエ研究員 · アバボットが進行します。

| ファイル | 内容 |
|---|---|
| [index.html](index.ja.html) | 目次 — 表紙、学習目標、セクションへのショートカット |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.ja.html) | 本編（HTML一枚、インストール不要、約30分） |
| [prompts/](prompts/) | 表紙・場面の絵の生成指示文（Gensparkなどにそのまま貼り付け） |
| `assets/img/` | 受け取った絵を入れる場所（空なら、ページが代わりの表紙を描きます） |

## 言語

このシリーズは韓国語の原本と、外国語版6つで見られます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語であれば、その言語版へ移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## 本編の構成

| セクション | 内容 | 担当する動物 / 事例 |
|---|---|---|
| なぜ動物の脳からだったのか | 安全・解読（事実）＋すぐ反応する手本（解釈）、五行のパイプ比較表 | 全体 |
| 動物脳ダッシュボード | 四つの脳を回転・信号の流れで見る、対象範囲を示したニューロン数の棒グラフ（対数目盛り） | ショウジョウバエ · カラス · ブタ · サル |
| モデルマップ | パーセプトロン · 多層パーセプトロン · CNN/YOLO · デコーダ · 強化学習 · エンドツーエンド | — |
| ① パーセプトロン | 近づくと跳ぶ最小のニューラルネットワーク | ショウジョウバエ（回す） |
| ② CNNとYOLO | 確信度のしきい値、適合率・再現率 | カラス（感じる、判定保留） |
| ③ デコーダ | アナログの脳信号 → デジタルデータ → 脚の動きの予測 | ブタのゲルトルード（読む） |
| ④ 強化学習 | 報酬（バナナスムージー）とQラーニングのポン、RLHFのつながり | サルのパワー（学ばせる） |
| ⑤ end-to-end | カメラからハンドルまでニューラルネットワーク一つ | テスラ FSD v12（比較） |
| 対決 | チャンネルを全部使うか、選んで使うか — ショウジョウバエ80.0% vs アバボット70.0% | サルのポンのデコーダ |
| ⑥ 応用 | 学習した認識＋反射＋非常ルールで自律飛行ドローン、脳信号の外骨格の事例 | ドローン · ロボット |
| 実験結果カード | FlyWire、カラスの「見た」ニューロン、ゲルトルード、BrainEx、パワー、FSD v12（結果の方向だけを写した図） | — |
| 実習編 A〜F | Colabコード、AIプロンプト、用語、たとえのまとめ、出典、教育者のヒント | — |
| 知識索引 · パック | 検索・ミニグラフ、オントロジー・書誌ZIP（JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS） | — |

## 見方

- **GitHub Pages：** Settings → Pages → Deploy from a branch → `main` / `(root)`。すると `index.html` が最初の画面になります。
- **自分のパソコン：** リポジトリをダウンロードし、`index.html` をブラウザで開きます。ファイルは同じフォルダに置いておく必要があります。

## 絵の入れ方

| キー | ファイル | 指示文 | 状態 |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | 完了（1600·960 WebP） |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | 完了（1600·960 WebP） |
| 場面・コマ 5枚 | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | 待機（ページに場所だけあります） |

表紙はWebP 1600×900（220 KB以下）で上のパスに置くと、ページが自動で差し替えます。絵がなくてもページは完成した状態です。

## 正確性の表示

- 黄色のスタンプ（**説明用モデル · 図式 · 例示値 · 概略モデル**）が付いた図は、実際の測定値ではありません。
- ニューラリンク・テスラの「思考を読む」「意識を移す」などの言葉は、当時の会社が明かした**目標**であり、実証された結果ではありません。
- カラスの意識研究は神経指標を示したもので、解釈は議論中のため、対決の判定はしていません。
- 確認が必要な項目（テスラ公式資料との照合、サルのニューロン数の原論文の表、チップの位置の一次資料）は、本編のパックのセクションの「要確認リスト」にあります。

## シリーズ

- ショウジョウバエ特別編 ①〜③：[adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## 出典と表記

主な出典：Dorkenwald ら（2024）*Nature* · Olkowicz ら（2016）*PNAS* · Stacho ら（2020）、Nieder ら（2020）*Science* · Jelsing ら（2006）*J. Exp. Biol.* · Vrselja ら（2019）*Nature* · Herculano-Houzel ら（2007）*PNAS* · Redmon ら（2016）CVPR · Benabid ら（2019）*The Lancet Neurology* · ハンギョレ · KT Enterprise · 東亜サイエンス · CNN · Tom's Guideの報道 · Not a Tesla Appのリリースノート。全リストは本編のフッターとパックにあります。

ニューラリンク・テスラ・マインクラフトは各社の商標であり、このリポジトリはそれらの会社とは関係ありません。記事の写真や論文の図は使わず、新しく描きました。フォント：IBM Plex Sans KR（Google Fonts、SIL Open Font License）。

---

<a id="uz"></a>

# Nima uchun Neyralink cho'chqa va maymun miyasiga chip o'rnatdi

![Muqova — blok dalasida to‘rt personaj, pashsha, qarg‘a, cho‘chqa va maymun, signallar AbaBot ga yig‘iladi](assets/img/cover_4.webp)

**AI laboratoriyasi tushuntirish paneli · Pashsha maxsus son 4** — muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)

Ilon Mask asos solgan Neuralinkning cho‘chqa (2020) va maymun (2021) miyasiga chip qo‘ygan tajribasini, pashsha simlar xaritasi simulyatsiyasi, qarg‘a miya tadqiqoti, Tesla avtonom haydashi va YOLO, avtonom parvoz drone loyihasigacha **bitta quvur** (sezgi → kodlovchi → miya/model → dekoder → harakat) bo‘yicha qatorlab, o‘zingiz ishga tushirib ko‘radigan interaktiv o‘zbekcha tushuntirish. Doktor · yordamchi (Haru) · pashsha tadqiqotchisi · AbaBot olib boradi.

| Fayllar | Mazmun |
|---|---|
| [index.html](index.uz.html) | Mundarija — muqova, o‘rganish maqsadlari, bo‘limlarga havola |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.uz.html) | Asosiy qism (bitta HTML, o‘rnatmasdan ochiladi, taxminan 30 daqiqa) |
| [prompts/](prompts/) | Muqova va sahna rasmlarini yaratish ko‘rsatmasi (Genspark va b. ga to‘g‘ridan-to‘g‘ri nusxalang) |
| `assets/img/` | Olingan rasmlar qo‘yiladigan joy (bo‘sh bo‘lsa, sahifa zaxira muqovani ko‘rsatadi) |

## Til

Bu seriya koreys asl nusxasi va 6 ta tarjima tilida ko‘riladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchidan yoki pastki o‘ng 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi versiyaga o‘tadi. Tarjima manzilidan kirsangiz, o‘sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, shu tilda darhol ochiladi.
- Til fayli `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## Asosiy qism tuzilishi

| Bo‘lim | Mazmun | Mas’ul hayvon / misol |
|---|---|---|
| Nega avval hayvon miyasi | Xavfsizlik va dekodlash (fakt) + tezkor reaksiya beradigan namuna (talqin), besh qatorli quvur solishtirish jadvali | Hammasi |
| Hayvon miyasi paneli | To‘rt miyani aylantirish va signal oqimi bilan ko‘rish, kuchli qamrov ko‘rsatilgan neyron soni ustunlari (logarifmik shkala) | Pashsha · qarg‘a · cho‘chqa · maymun |
| Model xaritasi | Perseptron · ko‘p qatlamli perseptron · CNN/YOLO · dekoder · mustahkamlovchi o‘rganish · end-to-end | — |
| ① Perseptron | Yaqinlashsa sakraydigan eng kichik neyron tarmoq | Pashsha (aylantirish) |
| ② CNN va YOLO | Ishonch chegarasi, aniqlik va to‘liqlik | Qarg‘a (his qildirish, hukm kutilmoqda) |
| ③ Dekoder | Analog miya signali → raqamli ma’lumot → oyoq harakati bashorati | Cho‘chqa Gertruda (o‘qish) |
| ④ Mustahkamlovchi o‘rganish | Mukofot (banan smuti) va Q-o‘rganish pongi, RLHF bog‘lanishi | Maymun Pager (o‘rganish) |
| ⑤ end-to-end | Kameradan rulgacha bitta neyron tarmoq | Tesla FSD v12 (solishtirish) |
| Bellashuv | Barcha kanalni ishlatamizmi yoki tanlab ishlatamizmi — pashsha 80,0% va AbaBot 70,0% | Maymun pong dekoderi |
| ⑥ Amaliyot | O‘rgangan tanib olish + refleks + favqulodda qoida bilan avtonom parvoz drone, miya signali bilan exoskelet namunasi | Drone · robotlar |
| Tajriba natijalari kartalari | FlyWire, qarg‘a neyronlari, Gertruda, BrainEx, Pager, FSD v12 (natijaning faqat yo‘nalishi chizmada) | — |
| Amaliy qism A–F | Colab kodi, AI ko‘rsatmalari, atamalar, o‘xshatishlar, manbalar, o‘qituvchi maslahatlari | — |
| Bilimlar indeksi · to‘plam | Qidiruv · mini graf, ontologiya va bibliografiya ZIP (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS) | — |

## Qanday ko‘rish

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `(root)`. Shunda `index.html` birinchi sahifa bo‘ladi.
- **Kompyuterda:** omborni yuklab, `index.html` ni brauzerda oching. Havolalar ishlashi uchun fayllar bir papkada bo‘lishi kerak.

## Rasm qo‘yish

| Kalit | Fayllar | Ko‘rsatma | Holat |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | Tayyor (1600·960 WebP) |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | Tayyor (1600·960 WebP) |
| Sahna va kadrlar 5 ta | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | Kutilmoqda (sahifada joy bor) |

Muqova WebP 1600×900 (220 KB dan kam) bo‘lib yuqoridagi yo‘lga yuklansa, sahifa avtomatik almashtiradi. Rasm bo‘lmasa ham sahifa tayyor.

## Aniqlik belgisi

- Sariq muhr (**tushuntirish modeli · chizma · misol qiymatlar · taxminiy model**) bor rasmlar haqiqiy o‘lchov emas.
- Neuralink va Teslaning "fikrni o‘qish", "ongni ko‘chirish" kabi iboralari o‘sha paytda kompaniyalar e’lon qilgan **maqsad**, namoyish qilingan natija emas.
- Qarg‘a ong tadqiqoti neyron belgi ko‘rsatgan, talqin bahsli bo‘lgani uchun bellashuvda hukm chiqarilmagan.
- Tekshirish kerak bo‘lgan bandlar (Tesla rasmiy manbalari bilan solishtirish, maymun neyron soni asl maqola jadvali, chip joylashuvining asl ma’lumotlari) asosiy qismning to‘plam bo‘limidagi "Tekshirish kerak ro‘yxati"da.

## Seriya

- Pashsha maxsus son ①–③: [adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## Manbalar va belgilash

Asosiy manbalar: Dorkenwald va boshq. (2024) *Nature* · Olkowicz va boshq. (2016) *PNAS* · Stacho va boshq. (2020), Nieder va boshq. (2020) *Science* · Jelsing va boshq. (2006) *J. Exp. Biol.* · Vrselja va boshq. (2019) *Nature* · Herculano-Houzel va boshq. (2007) *PNAS* · Redmon va boshq. (2016) CVPR · Benabid va boshq. (2019) *The Lancet Neurology* · Hankyoreh · KT Enterprise · Dong-A Science · CNN · Tom's Guide xabarlari · Not a Tesla App reliz eslatmasi. To‘liq ro‘yxat asosiy qism pastki qismida va to‘plamda.

Neuralink, Tesla va Minecraft — tegishli kompaniyalarning savdo belgilari; bu ombor ularga aloqador emas. Gazeta fotosuratlari va maqola rasmlari ishlatilmagan, yangidan chizilgan. Shrift: IBM Plex Sans KR (Google Fonts, SIL Open Font License).

---

<a id="ru"></a>

# Зачем Neuralink ставил чипы в мозг свиньи и обезьяны

![Обложка — четыре персонажа на блочном поле, дрозофила, ворона, свинья и обезьяна, сигналы сходятся к АбаБоту](assets/img/cover_4.webp)

**Панель пояснений AI-лаборатории · Специальный выпуск о дрозофиле 4** — текст · Ahn Sangsun (генеральный директор M-Robo)

Интерактивное пояснение на корейском: эксперименты Neuralink (свинья в 2020, обезьяна в 2021) с чипами в мозгу, симуляция схемы мозга дрозофилы, исследование мозга вороны, автопилот Tesla и YOLO и проект дрона-автопилота — всё в **одной линии** (ощущение → кодировщик → мозг/модель → декодер → действие), которую можно запускать прямо на странице. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот.

| Файлы | Содержание |
|---|---|
| [index.html](index.ru.html) | Оглавление — обложка, цели обучения, переходы по разделам |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.ru.html) | Основная часть (один HTML, открывается без установки, около 30 минут) |
| [prompts/](prompts/) | Промпты для создания обложки и сцен (вставить в Genspark и др.) |
| `assets/img/` | Куда класть готовые картинки (если пусто, страница покажет запасную обложку) |

## Язык

Серия доступна на корейском оригинале и на шести языках.

- Как выбрать: в верхнем меню выберите язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматически: при первом открытии корейской страницы, если язык браузера поддерживается, страница перейдёт на переводную версию. Если открыт адрес переводной версии, она откроется сразу.
- Чтобы открыть сразу на нужном языке, добавьте в конец адреса `?lang=en` (или другой код).
- Файлы переводов имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## Структура основной части

| Раздел | Содержание | Животное / пример |
|---|---|---|
| Почему сначала мозг животных | Факты о безопасности и декодировании (факты) + пример, который сразу реагирует (интерпретация), таблица сравнения конвейеров в пять строк | Всё |
| Панель мозгов животных | Четыре мозга с поворотом и потоком сигналов, столбцы числа нейронов в охвате (логарифмическая шкала) | Дрозофила · ворона · свинья · обезьяна |
| Карта моделей | Перцептрон · многослойный перцептрон · CNN/YOLO · декодер · обучение с подкреплением · сквозная структура | — |
| ① Перцептрон | Простейшая нейросеть, которая прыгает, если приближается | Дрозофила (запуск) |
| ② CNN и YOLO | Порог уверенности, точность и полнота | Ворона (ощущение, решение отложено) |
| ③ Декодер | Аналоговый мозговой сигнал → цифровые данные → предсказание движения ноги | Свинья Гертруда (чтение) |
| ④ Обучение с подкреплением | Награда (банановый смузи), Q-обучение Pong и связь с RLHF | Обезьяна Фазер (обучение) |
| ⑤ end-to-end | Одна нейросеть от камеры до руля | Tesla FSD v12 (сравнение) |
| Поединок | Использовать все каналы или выбирать лучшие — дрозофила 80,0% против АбаБота 70,0% | Декодер для Pong у обезьяны |
| ⑥ Применение | Обученное распознавание + рефлексы + аварийные правила для автономного дрона, пример экзоскелета с сигналами мозга | Дрон · робот |
| Карточки экспериментов | FlyWire, нейрон «видел» у вороны, Гертруда, BrainEx, PhaseR, FSD v12 (схематично, только направление результатов) | — |
| Практикумы A–F | Код Colab, промпты для ИИ, термины, коллекция аналогий, источники, советы преподавателю | — |
| Указатель знаний · пакет | Поиск и мини-граф, онтология и библиография ZIP (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS) | — |

## Как пользоваться

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `(root)`. После этого `index.html` станет первой страницей.
- **На компьютере:** скачайте репозиторий и откройте `index.html` в браузере. Файлы должны оставаться в одной папке, чтобы ссылки работали.

## Куда класть картинки

| Ключ | Файлы | Промпт | Статус |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | Готово (1600·960 WebP) |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | Готово (1600·960 WebP) |
| Сцены и кадры, 5 изображений | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | Ожидает (место на странице уже есть) |

Обложку сохраните как WebP 1600×900 (не более 220 КБ) по указанному пути, и страница подменит её автоматически. Без картинок страница всё равно полностью работает.

## Пометки о точности

- Рисунки с жёлтым штампом (**учебная модель · схема · примерные значения · грубая модель**) не являются реальными измерениями.
- Выражения вроде «читать мысли» и «переносить сознание» у Neuralink и Tesla — это **цели**, которые заявляли компании, а не продемонстрированные результаты.
- Исследование сознания у вороны показало нейронный маркер, но интерпретация ещё обсуждается, поэтому вердикта в поединке нет.
- Пункты, требующие проверки (сверка с официальными данными Tesla, таблица из исходной статьи о числе нейронов обезьяны, исходные данные о положении чипа), перечислены в разделе «Пакет» основной части.

## Серия

- Специальный выпуск о дрозофиле ①–③: [adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## Источники и ссылки

Основные источники: Dorkenwald и др. (2024) *Nature* · Olkowicz и др. (2016) *PNAS* · Stacho и др. (2020), Nieder и др. (2020) *Science* · Jelsing и др. (2006) *J. Exp. Biol.* · Vrselja и др. (2019) *Nature* · Herculano-Houzel и др. (2007) *PNAS* · Redmon и др. (2016) CVPR · Benabid и др. (2019) *The Lancet Neurology* · репортажи Hankyoreh, KT Enterprise, Dong-A Science, CNN, Tom's Guide · примечания к релизу Not a Tesla App. Полный список — внизу основной части и в пакете.

Neuralink, Tesla и Minecraft — торговые марки соответствующих компаний; этот репозиторий с ними не связан. Фото из статей и рисунки из публикаций не используются, все изображения нарисованы заново. Шрифт: IBM Plex Sans KR (Google Fonts, SIL Open Font License).

---

<a id="vi"></a>

# Vì sao Neuralink cấy chip vào não lợn và khỉ

![Bìa — bốn nhân vật trên cánh đồng khối, ruồi giấm, quạ, lợn và khỉ, tín hiệu hội tụ về AbaBot](assets/img/cover_4.webp)

**Bảng giải thích Phòng thí nghiệm AI · Đặc biệt Ruồi giấm 4** — Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

Đây là phần giải thích tương tác tiếng Hàn, đặt thí nghiệm chip Neuralink của Elon Musk trên não lợn (2020) và khỉ (2021), mô phỏng dây nối não ruồi giấm, nghiên cứu não quạ, lái tự động Tesla và YOLO, cho đến thiết kế máy bay không người lái tự hành lên **một dòng đường ống** (cảm biến → bộ mã hóa → não/mô hình → bộ giải mã → hành động) và tự chạy thử. Tiến sĩ · trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt.

| Tệp | Nội dung |
|---|---|
| [index.html](index.vi.html) | Mục lục — bìa, mục tiêu học, đường tắt tới các mục |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.vi.html) | Phần chính (một HTML, mở không cần cài đặt, khoảng 30 phút) |
| [prompts/](prompts/) | Chỉ dẫn tạo ảnh bìa và cảnh (dán nguyên văn vào Genspark v.v.) |
| `assets/img/` | Nơi đặt ảnh tạo ra (nếu trống, trang sẽ dùng ảnh bìa thay thế) |

## Ngôn ngữ

Loạt bài này có bản tiếng Hàn gốc và sáu bản ngôn ngữ khác.

- Cách chọn: chọn ở hộp 🌐 ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở ngay.
- Thêm vào cuối địa chỉ kiểu `?lang=en` để mở ngay bằng ngôn ngữ đó.
- Tên file bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc phần chính

| Mục | Nội dung | Động vật / trường hợp đảm nhiệm |
|---|---|---|
| Vì sao bắt đầu từ não động vật | Hai sự kiện an toàn và giải mã (sự thật) + một ví dụ phản ứng ngay (diễn giải), bảng so sánh đường ống năm dòng | Tất cả |
| Bảng điều khiển não động vật | Xem bốn bộ não xoay và dòng tín hiệu, thanh số nơ-ron theo thang log có làm rõ phạm vi ước tính | Ruồi giấm · quạ · lợn · khỉ |
| Bản đồ mô hình | Perceptron · perceptron đa lớp · CNN/YOLO · bộ giải mã · học tăng cường · end-to-end | — |
| ① Perceptron | Mạng nơ-ron nhỏ nhất nhảy khi thấy đến gần | Ruồi giấm (chạy) |
| ② CNN và YOLO | Ngưỡng độ tin cậy, độ chính xác và độ phủ | Quạ (cảm nhận, hoãn phán quyết) |
| ③ Bộ giải mã | Tín hiệu não tương tự → dữ liệu số → dự đoán chuyển động chân | Lợn Gertrude (đọc) |
| ④ Học tăng cường | Phần thưởng (sinh tố chuối), Pong Q-learning và kết nối RLHF | Khỉ Pager (học) |
| ⑤ end-to-end | Một mạng nơ-ron từ camera đến vô lăng | Tesla FSD v12 (so sánh) |
| Đối đầu | Dùng hết kênh hay chọn lọc kênh — Ruồi giấm 80,0% so với AbaBot 70,0% | Bộ giải mã Pong của khỉ |
| ⑥ Ứng dụng | Máy bay không người lái tự hành bằng nhận diện đã học + phản xạ + quy tắc khẩn cấp, ví dụ ngoại khung điều khiển bằng tín hiệu não | Máy bay không người lái · robot |
| Thẻ kết quả thí nghiệm | FlyWire, nơ-ron quạ báo "thấy", Gertrude, BrainEx, Pager, FSD v12 (sơ đồ chỉ hướng kết quả) | — |
| Bài thực hành A~F | Mã Colab, prompt AI, thuật ngữ, bộ ví von, nguồn, mẹo cho giáo viên | — |
| Chỉ mục tri thức · gói | Tìm kiếm · đồ thị mini, ZIP ontology và thư mục (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS) | — |

## Cách xem

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `(root)`. Khi đó `index.html` sẽ là trang đầu.
- **Trên máy tính:** tải kho về rồi mở `index.html` bằng trình duyệt. Các file phải nằm cùng thư mục để liên kết hoạt động.

## Đặt ảnh

| Khóa | Tệp | Chỉ dẫn | Trạng thái |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | Hoàn thành (WebP 1600·960) |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | Hoàn thành (WebP 1600·960) |
| 5 ảnh cảnh · cắt | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | Đang chờ (chỉ có chỗ trống trên trang) |

Ảnh bìa là WebP 1600×900 (dưới 220 KB), đặt vào đường dẫn trên thì trang tự thay. Không có ảnh thì trang vẫn hoàn chỉnh.

## Ký hiệu độ chính xác

- Hình có dấu vàng (**mô hình minh họa · sơ đồ · giá trị ví dụ · mô hình phỏng chừng**) không phải là số đo thật.
- Các cụm như "đọc suy nghĩ", "chuyển ý thức" của Neuralink và Tesla là **mục tiêu** công ty nêu khi đó, không phải kết quả đã được trình diễn.
- Nghiên cứu ý thức của quạ cho thấy dấu hiệu thần kinh và cách diễn giải vẫn đang bàn luận, nên không đưa ra phán quyết thắng thua.
- Các mục cần xác nhận (đối chiếu tài liệu chính thức của Tesla, bảng số nơ-ron khỉ trong bài gốc, dữ liệu gốc vị trí chip) có trong "Danh sách cần kiểm tra" ở mục gói của phần chính.

## Loạt bài

- Đặc biệt Ruồi giấm ①~③: [adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## Nguồn và cách ghi

Nguồn chính: Dorkenwald và cộng sự (2024) *Nature* · Olkowicz và cộng sự (2016) *PNAS* · Stacho và cộng sự (2020), Nieder và cộng sự (2020) *Science* · Jelsing và cộng sự (2006) *J. Exp. Biol.* · Vrselja và cộng sự (2019) *Nature* · Herculano-Houzel và cộng sự (2007) *PNAS* · Redmon và cộng sự (2016) CVPR · Benabid và cộng sự (2019) *The Lancet Neurology* · Báo chí Hankyoreh · KT Enterprise · Dong-A Science · CNN · Tom's Guide · Ghi chú phát hành Not a Tesla App. Danh sách đầy đủ nằm ở chân trang phần chính và gói.

Neuralink, Tesla và Minecraft là thương hiệu của từng công ty; kho này không liên quan đến các công ty đó. Ảnh báo chí và hình trong bài báo không được dùng, mà vẽ mới. Phông chữ: IBM Plex Sans KR (Google Fonts, SIL Open Font License).

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Neuralink为什么把芯片植入猪和猴子的大脑

![封面 — 方块原野上的四个角色与果蝇·乌鸦·猪·猴，信号汇集到算盘宝](assets/img/cover_4.webp)

**AI实验室解说仪表板 · 果蝇特别篇4** — 作者 Ahn Sangsun（M-Robo 公司 CEO）

这是一篇韩文交互解说：把伊隆·马斯克创办的Neuralink在猪（2020）、猴子（2021）大脑中植入芯片的实验，与果蝇连接图模拟、乌鸦大脑研究、特斯拉自动驾驶与YOLO，以及自主飞行无人机设计，用**一条管道**（感觉 → 编码器 → 大脑/模型 → 解码器 → 行动）并排放在一起，亲自运行。由博士、助手（Haru）、果蝇研究员、算盘宝主持。

| 文件 | 内容 |
|---|---|
| [index.html](index.zh.html) | 目录 — 封面、学习目标、章节导航 |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.zh.html) | 正文（单个HTML，无需安装即可打开，约30分钟） |
| [prompts/](prompts/) | 封面与场景插图生成指令（可直接粘贴到Genspark等工具） |
| `assets/img/` | 放置生成插图的位置（为空时页面以替代封面显示） |

## 语言

本系列提供韩文原版及6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框，或右下角的🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持语言，会切换到对应语言版。通过译文地址访问则直接打开。
- 在地址末尾加上`?lang=en`之类即可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## 正文结构

| 章节 | 内容 | 负责的动物 / 案例 |
|---|---|---|
| 为什么从动物大脑开始 | 安全与解码（事实）+ 立即反应的示例（解读），五行管道对比表 | 全部 |
| 动物大脑仪表板 | 用旋转与信号流查看四种大脑，以标出范围的神经元数量条形图（对数刻度） | 果蝇 · 乌鸦 · 猪 · 猴 |
| 模型地图 | 感知机 · 多层感知机 · CNN/YOLO · 解码器 · 强化学习 · 端到端 | — |
| ① 感知机 | 靠近就跳的最小神经网络 | 果蝇（运行） |
| ② CNN与YOLO | 置信度阈值、精确率与召回率 | 乌鸦（感受，判定保留） |
| ③ 解码器 | 模拟脑信号 → 数字数据 → 腿部动作预测 | 猪Gertrude（读取） |
| ④ 强化学习 | 奖励（香蕉奶昔）与Q-学习Pong、RLHF连接 | 猴子Pager（学习） |
| ⑤ end-to-end | 从摄像头到方向盘的一个神经网络 | 特斯拉FSD v12（对比） |
| 对决 | 全部通道用，还是挑着用？——果蝇80.0% vs 算盘宝70.0% | 猴子Pong解码器 |
| ⑥ 应用 | 学习的识别 + 反射 + 紧急规则构成的自主飞行无人机，以及脑信号外骨骼案例 | 无人机 · 机器人 |
| 实验结果卡片 | FlyWire、乌鸦“看见了”神经元、Gertrude、BrainEx、Pager、FSD v12（仅示意结果的方向） | — |
| 实践篇A~F | Colab代码、AI提示词、术语、比喻汇总、出处、教育者提示 | — |
| 知识索引 · 资料包 | 搜索·迷你图、本体·文献ZIP（JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS） | — |

## 如何查看

- **GitHub Pages：** Settings → Pages → Deploy from a branch → `main` / `(root)`。之后`index.html`即为首页。
- **本机：** 下载仓库后用浏览器打开`index.html`。文件需位于同一文件夹，链接才能正常工作。

## 插图放置

| 键 | 文件 | 指令 | 状态 |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | 完成（1600·960 WebP） |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | 完成（1600·960 WebP） |
| 场景·分镜 5张 | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | 待定（页面中仅有占位） |

封面请以WebP 1600×900（220 KB以下）放入上述路径，页面会自动替换。即使没有插图，页面也是完整的。

## 准确性标示

- 带黄色印章（**说明用模型 · 示意 · 示例值 · 概略模型**）的图并非实际测量值。
- Neuralink、特斯拉所说的“读取想法”“转移意识”等，是当时公司所述的**目标**，而非已演示的结果。
- 乌鸦意识研究显示了神经标志，但解释仍在讨论中，因此未作对决判定。
- 需要核实的项目（与特斯拉官方资料对照、猴子神经元数量的原论文表格、芯片位置的原始资料）见正文资料包部分的“需确认文献清单”。

## 系列

- 果蝇特别篇①~③：[adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## 出处与标注

主要出处：Dorkenwald等（2024）*Nature* · Olkowicz等（2016）*PNAS* · Stacho等（2020）、Nieder等（2020）*Science* · Jelsing等（2006）*J. Exp. Biol.* · Vrselja等（2019）*Nature* · Herculano-Houzel等（2007）*PNAS* · Redmon等（2016）CVPR · Benabid等（2019）*The Lancet Neurology* · 韩民族日报、KT Enterprise、东亚科学、CNN、Tom's Guide报道 · Not a Tesla App更新日志。完整列表见正文页脚与资料包。

Neuralink、特斯拉、Minecraft为各公司的商标，本仓库与这些公司无关。新闻照片与论文图未使用，而是重新绘制。字体：IBM Plex Sans KR（Google Fonts，SIL Open Font License）。

---

<a id="en"></a>

# Why did Neuralink implant chips in pig and monkey brains?

![Cover — four characters in a block field with fruit fly, crow, pig, and monkey, signals gathering into AbaBot](assets/img/cover_4.webp)

**AI Lab Explainer Dashboard · Fruit Fly Special 4** — by Ahn Sangsun (CEO, M-Robo Inc.)

An interactive English explainer that puts Neuralink's pig (2020) and monkey (2021) brain-chip experiments, the fruit fly wiring simulation, crow brain research, Tesla self-driving and YOLO, and autonomous drone design side by side as **one line of pipeline** (senses → encoder → brain/model → decoder → action), which you can run yourself. The Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot host.

| Files | Content |
|---|---|
| [index.html](index.en.html) | Contents — cover, learning goals, section links |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.en.html) | Main piece (single HTML, opens without install, about 30 minutes) |
| [prompts/](prompts/) | Prompts for cover and scene images (paste straight into Genspark, etc.) |
| `assets/img/` | Where to place the images (if empty, the page shows a placeholder cover) |

## Language

This series is available in the Korean original and six translated versions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: when you first open the Korean page, if your browser language is supported, it switches to that language version. Opening a translated address stays on it.
- Append `?lang=en` to the address to open that language directly.
- Language files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## Main piece structure

| Section | Content | Covered animal / case |
|---|---|---|
| Why animal brains first | Safety and decoding facts (fact) + a direct example of responding (interpretation), with a five-row pipeline comparison table | All |
| Animal brain dashboard | View four brains rotating and signal flow; bars show neuron counts with the covered range marked (log scale) | Fruit fly · crow · pig · monkey |
| Model map | Perceptron · multilayer perceptron · CNN/YOLO · decoder · reinforcement learning · end-to-end | — |
| ① Perceptron | The smallest neural network that jumps when something approaches | Fruit fly (running) |
| ② CNN and YOLO | Confidence threshold, precision and recall | Crow (feeling, verdict withheld) |
| ③ Decoder | Analog brain signal → digital data → leg movement prediction | Pig Gertrude (reading) |
| ④ Reinforcement learning | Rewards (banana smoothies), Q-learning Pong, RLHF connection | Monkey Pager (learning) |
| ⑤ end-to-end | One neural network from camera to steering | Tesla FSD v12 (comparison) |
| Showdown | Use all the channels or pick the good ones — fruit fly 80.0% vs AbaBot 70.0% | Monkey Pong decoder |
| ⑥ Applications | Autonomous drone from learned perception + reflexes + emergency rule; brain-signal exoskeleton case | Drone · robots |
| Experiment result cards | FlyWire, crow "saw it" neurons, Gertrude, BrainEx, Pager, FSD v12 (diagrams of the direction of results only) | — |
| Hands-on A–F | Colab code, AI prompts, terms, analogies, sources, educator tips | — |
| Knowledge index · bundle | Search and mini graph, ontology and bibliography ZIP (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS) | — |

## How to view

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `(root)`. Then `index.html` becomes the landing page.
- **On your computer:** download the repository and open `index.html` in a browser. Keep the files in the same folder so the links work.

## Adding images

| Key | Files | Prompt | Status |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | Done (1600·960 WebP) |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | Done (1600·960 WebP) |
| Scene and cut images, 5 | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | Pending (placeholder on the page) |

Put the cover as a WebP 1600×900 (220 KB or less) at the path above and the page switches to it automatically. The page is complete even without images.

## Accuracy labels

- Figures with the yellow stamp (**illustrative model · diagram · example values · rough model**) are not real measurements.
- Phrases like "reading thoughts" or "moving consciousness" from Neuralink and Tesla are **goals** the companies stated at the time, not demonstrated results.
- The crow consciousness study showed a neural marker, and the interpretation is still under debate, so the showdown does not give a verdict.
- Items needing confirmation (cross-checking Tesla's official material, the original paper table for monkey neuron counts, raw data on chip placement) are in the "Items to verify" list in the main piece's bundle section.

## Series

- Fruit Fly Special ①–③: [adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## Sources and attribution

Main sources: Dorkenwald et al. (2024) *Nature* · Olkowicz et al. (2016) *PNAS* · Stacho et al. (2020), Nieder et al. (2020) *Science* · Jelsing et al. (2006) *J. Exp. Biol.* · Vrselja et al. (2019) *Nature* · Herculano-Houzel et al. (2007) *PNAS* · Redmon et al. (2016) CVPR · Benabid et al. (2019) *The Lancet Neurology* · reports from Hankyoreh, KT Enterprise, Dong-A Science, CNN, and Tom's Guide · Not a Tesla App release notes. The full list is in the main piece's footer and bundle.

Neuralink, Tesla, and Minecraft are trademarks of their respective companies, and this repository is not affiliated with them. Article photos and paper figures are not used; everything is newly drawn. Font: IBM Plex Sans KR (Google Fonts, SIL Open Font License).

---

<a id="zh"></a>

# Neuralink为什么把芯片植入猪和猴子的大脑

![封面 — 方块原野上的四个角色与果蝇·乌鸦·猪·猴，信号汇集到算盘宝](assets/img/cover_4.webp)

**AI实验室解说仪表板 · 果蝇特别篇4** — 作者 Ahn Sangsun（M-Robo 公司 CEO）

这是一篇韩文交互解说：把伊隆·马斯克创办的Neuralink在猪（2020）、猴子（2021）大脑中植入芯片的实验，与果蝇连接图模拟、乌鸦大脑研究、特斯拉自动驾驶与YOLO，以及自主飞行无人机设计，用**一条管道**（感觉 → 编码器 → 大脑/模型 → 解码器 → 行动）并排放在一起，亲自运行。由博士、助手（Haru）、果蝇研究员、算盘宝主持。

| 文件 | 内容 |
|---|---|
| [index.html](index.zh.html) | 目录 — 封面、学习目标、章节导航 |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.zh.html) | 正文（单个HTML，无需安装即可打开，约30分钟） |
| [prompts/](prompts/) | 封面与场景插图生成指令（可直接粘贴到Genspark等工具） |
| `assets/img/` | 放置生成插图的位置（为空时页面以替代封面显示） |

## 语言

本系列提供韩文原版及6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框，或右下角的🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持语言，会切换到对应语言版。通过译文地址访问则直接打开。
- 在地址末尾加上`?lang=en`之类即可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## 正文结构

| 章节 | 内容 | 负责的动物 / 案例 |
|---|---|---|
| 为什么从动物大脑开始 | 安全与解码（事实）+ 立即反应的示例（解读），五行管道对比表 | 全部 |
| 动物大脑仪表板 | 用旋转与信号流查看四种大脑，以标出范围的神经元数量条形图（对数刻度） | 果蝇 · 乌鸦 · 猪 · 猴 |
| 模型地图 | 感知机 · 多层感知机 · CNN/YOLO · 解码器 · 强化学习 · 端到端 | — |
| ① 感知机 | 靠近就跳的最小神经网络 | 果蝇（运行） |
| ② CNN与YOLO | 置信度阈值、精确率与召回率 | 乌鸦（感受，判定保留） |
| ③ 解码器 | 模拟脑信号 → 数字数据 → 腿部动作预测 | 猪Gertrude（读取） |
| ④ 强化学习 | 奖励（香蕉奶昔）与Q-学习Pong、RLHF连接 | 猴子Pager（学习） |
| ⑤ end-to-end | 从摄像头到方向盘的一个神经网络 | 特斯拉FSD v12（对比） |
| 对决 | 全部通道用，还是挑着用？——果蝇80.0% vs 算盘宝70.0% | 猴子Pong解码器 |
| ⑥ 应用 | 学习的识别 + 反射 + 紧急规则构成的自主飞行无人机，以及脑信号外骨骼案例 | 无人机 · 机器人 |
| 实验结果卡片 | FlyWire、乌鸦“看见了”神经元、Gertrude、BrainEx、Pager、FSD v12（仅示意结果的方向） | — |
| 实践篇A~F | Colab代码、AI提示词、术语、比喻汇总、出处、教育者提示 | — |
| 知识索引 · 资料包 | 搜索·迷你图、本体·文献ZIP（JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS） | — |

## 如何查看

- **GitHub Pages：** Settings → Pages → Deploy from a branch → `main` / `(root)`。之后`index.html`即为首页。
- **本机：** 下载仓库后用浏览器打开`index.html`。文件需位于同一文件夹，链接才能正常工作。

## 插图放置

| 键 | 文件 | 指令 | 状态 |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | 完成（1600·960 WebP） |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | 完成（1600·960 WebP） |
| 场景·分镜 5张 | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | 待定（页面中仅有占位） |

封面请以WebP 1600×900（220 KB以下）放入上述路径，页面会自动替换。即使没有插图，页面也是完整的。

## 准确性标示

- 带黄色印章（**说明用模型 · 示意 · 示例值 · 概略模型**）的图并非实际测量值。
- Neuralink、特斯拉所说的“读取想法”“转移意识”等，是当时公司所述的**目标**，而非已演示的结果。
- 乌鸦意识研究显示了神经标志，但解释仍在讨论中，因此未作对决判定。
- 需要核实的项目（与特斯拉官方资料对照、猴子神经元数量的原论文表格、芯片位置的原始资料）见正文资料包部分的“需确认文献清单”。

## 系列

- 果蝇特别篇①~③：[adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## 出处与标注

主要出处：Dorkenwald等（2024）*Nature* · Olkowicz等（2016）*PNAS* · Stacho等（2020）、Nieder等（2020）*Science* · Jelsing等（2006）*J. Exp. Biol.* · Vrselja等（2019）*Nature* · Herculano-Houzel等（2007）*PNAS* · Redmon等（2016）CVPR · Benabid等（2019）*The Lancet Neurology* · 韩民族日报、KT Enterprise、东亚科学、CNN、Tom's Guide报道 · Not a Tesla App更新日志。完整列表见正文页脚与资料包。

Neuralink、特斯拉、Minecraft为各公司的商标，本仓库与这些公司无关。新闻照片与论文图未使用，而是重新绘制。字体：IBM Plex Sans KR（Google Fonts，SIL Open Font License）。

---

<a id="ja"></a>

# ニューラリンクはなぜブタとサルの脳にチップを入れたのか

![表紙 — ブロックの原っぱの四人のキャラクターと、ショウジョウバエ・カラス・ブタ・サル、信号がアバボットに集まる](assets/img/cover_4.webp)

**AI研究室解説ダッシュボード · ショウジョウバエ特別編 4** — 文 · Ahn Sangsun（株式会社M-Robo 代表）

イーロン・マスクが立ち上げたニューラリンクが、ブタ（2020）・サル（2021）の脳にチップを埋め込んだ実験を、ショウジョウバエの配線図シミュレーション、カラスの脳研究、テスラの自動運転・YOLO、そして自律飛行ドローンの設計まで **一本の線のパイプ**（感覚 → エンコーダ → 脳/モデル → デコーダ → 行動）で並べ、実際に動かして比べるインタラクティブな日本語解説です。博士 · 助手（ハル）· 初期ショウジョウバエ研究員 · アバボットが進行します。

| ファイル | 内容 |
|---|---|
| [index.html](index.ja.html) | 目次 — 表紙、学習目標、セクションへのショートカット |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.ja.html) | 本編（HTML一枚、インストール不要、約30分） |
| [prompts/](prompts/) | 表紙・場面の絵の生成指示文（Gensparkなどにそのまま貼り付け） |
| `assets/img/` | 受け取った絵を入れる場所（空なら、ページが代わりの表紙を描きます） |

## 言語

このシリーズは韓国語の原本と、外国語版6つで見られます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語であれば、その言語版へ移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## 本編の構成

| セクション | 内容 | 担当する動物 / 事例 |
|---|---|---|
| なぜ動物の脳からだったのか | 安全・解読（事実）＋すぐ反応する手本（解釈）、五行のパイプ比較表 | 全体 |
| 動物脳ダッシュボード | 四つの脳を回転・信号の流れで見る、対象範囲を示したニューロン数の棒グラフ（対数目盛り） | ショウジョウバエ · カラス · ブタ · サル |
| モデルマップ | パーセプトロン · 多層パーセプトロン · CNN/YOLO · デコーダ · 強化学習 · エンドツーエンド | — |
| ① パーセプトロン | 近づくと跳ぶ最小のニューラルネットワーク | ショウジョウバエ（回す） |
| ② CNNとYOLO | 確信度のしきい値、適合率・再現率 | カラス（感じる、判定保留） |
| ③ デコーダ | アナログの脳信号 → デジタルデータ → 脚の動きの予測 | ブタのゲルトルード（読む） |
| ④ 強化学習 | 報酬（バナナスムージー）とQラーニングのポン、RLHFのつながり | サルのパワー（学ばせる） |
| ⑤ end-to-end | カメラからハンドルまでニューラルネットワーク一つ | テスラ FSD v12（比較） |
| 対決 | チャンネルを全部使うか、選んで使うか — ショウジョウバエ80.0% vs アバボット70.0% | サルのポンのデコーダ |
| ⑥ 応用 | 学習した認識＋反射＋非常ルールで自律飛行ドローン、脳信号の外骨格の事例 | ドローン · ロボット |
| 実験結果カード | FlyWire、カラスの「見た」ニューロン、ゲルトルード、BrainEx、パワー、FSD v12（結果の方向だけを写した図） | — |
| 実習編 A〜F | Colabコード、AIプロンプト、用語、たとえのまとめ、出典、教育者のヒント | — |
| 知識索引 · パック | 検索・ミニグラフ、オントロジー・書誌ZIP（JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS） | — |

## 見方

- **GitHub Pages：** Settings → Pages → Deploy from a branch → `main` / `(root)`。すると `index.html` が最初の画面になります。
- **自分のパソコン：** リポジトリをダウンロードし、`index.html` をブラウザで開きます。ファイルは同じフォルダに置いておく必要があります。

## 絵の入れ方

| キー | ファイル | 指示文 | 状態 |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | 完了（1600·960 WebP） |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | 完了（1600·960 WebP） |
| 場面・コマ 5枚 | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | 待機（ページに場所だけあります） |

表紙はWebP 1600×900（220 KB以下）で上のパスに置くと、ページが自動で差し替えます。絵がなくてもページは完成した状態です。

## 正確性の表示

- 黄色のスタンプ（**説明用モデル · 図式 · 例示値 · 概略モデル**）が付いた図は、実際の測定値ではありません。
- ニューラリンク・テスラの「思考を読む」「意識を移す」などの言葉は、当時の会社が明かした**目標**であり、実証された結果ではありません。
- カラスの意識研究は神経指標を示したもので、解釈は議論中のため、対決の判定はしていません。
- 確認が必要な項目（テスラ公式資料との照合、サルのニューロン数の原論文の表、チップの位置の一次資料）は、本編のパックのセクションの「要確認リスト」にあります。

## シリーズ

- ショウジョウバエ特別編 ①〜③：[adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## 出典と表記

主な出典：Dorkenwald ら（2024）*Nature* · Olkowicz ら（2016）*PNAS* · Stacho ら（2020）、Nieder ら（2020）*Science* · Jelsing ら（2006）*J. Exp. Biol.* · Vrselja ら（2019）*Nature* · Herculano-Houzel ら（2007）*PNAS* · Redmon ら（2016）CVPR · Benabid ら（2019）*The Lancet Neurology* · ハンギョレ · KT Enterprise · 東亜サイエンス · CNN · Tom's Guideの報道 · Not a Tesla Appのリリースノート。全リストは本編のフッターとパックにあります。

ニューラリンク・テスラ・マインクラフトは各社の商標であり、このリポジトリはそれらの会社とは関係ありません。記事の写真や論文の図は使わず、新しく描きました。フォント：IBM Plex Sans KR（Google Fonts、SIL Open Font License）。

---

<a id="uz"></a>

# Nima uchun Neyralink cho'chqa va maymun miyasiga chip o'rnatdi

![Muqova — blok dalasida to‘rt personaj, pashsha, qarg‘a, cho‘chqa va maymun, signallar AbaBot ga yig‘iladi](assets/img/cover_4.webp)

**AI laboratoriyasi tushuntirish paneli · Pashsha maxsus son 4** — muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)

Ilon Mask asos solgan Neuralinkning cho‘chqa (2020) va maymun (2021) miyasiga chip qo‘ygan tajribasini, pashsha simlar xaritasi simulyatsiyasi, qarg‘a miya tadqiqoti, Tesla avtonom haydashi va YOLO, avtonom parvoz drone loyihasigacha **bitta quvur** (sezgi → kodlovchi → miya/model → dekoder → harakat) bo‘yicha qatorlab, o‘zingiz ishga tushirib ko‘radigan interaktiv o‘zbekcha tushuntirish. Doktor · yordamchi (Haru) · pashsha tadqiqotchisi · AbaBot olib boradi.

| Fayllar | Mazmun |
|---|---|
| [index.html](index.uz.html) | Mundarija — muqova, o‘rganish maqsadlari, bo‘limlarga havola |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.uz.html) | Asosiy qism (bitta HTML, o‘rnatmasdan ochiladi, taxminan 30 daqiqa) |
| [prompts/](prompts/) | Muqova va sahna rasmlarini yaratish ko‘rsatmasi (Genspark va b. ga to‘g‘ridan-to‘g‘ri nusxalang) |
| `assets/img/` | Olingan rasmlar qo‘yiladigan joy (bo‘sh bo‘lsa, sahifa zaxira muqovani ko‘rsatadi) |

## Til

Bu seriya koreys asl nusxasi va 6 ta tarjima tilida ko‘riladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchidan yoki pastki o‘ng 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi versiyaga o‘tadi. Tarjima manzilidan kirsangiz, o‘sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, shu tilda darhol ochiladi.
- Til fayli `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## Asosiy qism tuzilishi

| Bo‘lim | Mazmun | Mas’ul hayvon / misol |
|---|---|---|
| Nega avval hayvon miyasi | Xavfsizlik va dekodlash (fakt) + tezkor reaksiya beradigan namuna (talqin), besh qatorli quvur solishtirish jadvali | Hammasi |
| Hayvon miyasi paneli | To‘rt miyani aylantirish va signal oqimi bilan ko‘rish, kuchli qamrov ko‘rsatilgan neyron soni ustunlari (logarifmik shkala) | Pashsha · qarg‘a · cho‘chqa · maymun |
| Model xaritasi | Perseptron · ko‘p qatlamli perseptron · CNN/YOLO · dekoder · mustahkamlovchi o‘rganish · end-to-end | — |
| ① Perseptron | Yaqinlashsa sakraydigan eng kichik neyron tarmoq | Pashsha (aylantirish) |
| ② CNN va YOLO | Ishonch chegarasi, aniqlik va to‘liqlik | Qarg‘a (his qildirish, hukm kutilmoqda) |
| ③ Dekoder | Analog miya signali → raqamli ma’lumot → oyoq harakati bashorati | Cho‘chqa Gertruda (o‘qish) |
| ④ Mustahkamlovchi o‘rganish | Mukofot (banan smuti) va Q-o‘rganish pongi, RLHF bog‘lanishi | Maymun Pager (o‘rganish) |
| ⑤ end-to-end | Kameradan rulgacha bitta neyron tarmoq | Tesla FSD v12 (solishtirish) |
| Bellashuv | Barcha kanalni ishlatamizmi yoki tanlab ishlatamizmi — pashsha 80,0% va AbaBot 70,0% | Maymun pong dekoderi |
| ⑥ Amaliyot | O‘rgangan tanib olish + refleks + favqulodda qoida bilan avtonom parvoz drone, miya signali bilan exoskelet namunasi | Drone · robotlar |
| Tajriba natijalari kartalari | FlyWire, qarg‘a neyronlari, Gertruda, BrainEx, Pager, FSD v12 (natijaning faqat yo‘nalishi chizmada) | — |
| Amaliy qism A–F | Colab kodi, AI ko‘rsatmalari, atamalar, o‘xshatishlar, manbalar, o‘qituvchi maslahatlari | — |
| Bilimlar indeksi · to‘plam | Qidiruv · mini graf, ontologiya va bibliografiya ZIP (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS) | — |

## Qanday ko‘rish

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `(root)`. Shunda `index.html` birinchi sahifa bo‘ladi.
- **Kompyuterda:** omborni yuklab, `index.html` ni brauzerda oching. Havolalar ishlashi uchun fayllar bir papkada bo‘lishi kerak.

## Rasm qo‘yish

| Kalit | Fayllar | Ko‘rsatma | Holat |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | Tayyor (1600·960 WebP) |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | Tayyor (1600·960 WebP) |
| Sahna va kadrlar 5 ta | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | Kutilmoqda (sahifada joy bor) |

Muqova WebP 1600×900 (220 KB dan kam) bo‘lib yuqoridagi yo‘lga yuklansa, sahifa avtomatik almashtiradi. Rasm bo‘lmasa ham sahifa tayyor.

## Aniqlik belgisi

- Sariq muhr (**tushuntirish modeli · chizma · misol qiymatlar · taxminiy model**) bor rasmlar haqiqiy o‘lchov emas.
- Neuralink va Teslaning "fikrni o‘qish", "ongni ko‘chirish" kabi iboralari o‘sha paytda kompaniyalar e’lon qilgan **maqsad**, namoyish qilingan natija emas.
- Qarg‘a ong tadqiqoti neyron belgi ko‘rsatgan, talqin bahsli bo‘lgani uchun bellashuvda hukm chiqarilmagan.
- Tekshirish kerak bo‘lgan bandlar (Tesla rasmiy manbalari bilan solishtirish, maymun neyron soni asl maqola jadvali, chip joylashuvining asl ma’lumotlari) asosiy qismning to‘plam bo‘limidagi "Tekshirish kerak ro‘yxati"da.

## Seriya

- Pashsha maxsus son ①–③: [adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## Manbalar va belgilash

Asosiy manbalar: Dorkenwald va boshq. (2024) *Nature* · Olkowicz va boshq. (2016) *PNAS* · Stacho va boshq. (2020), Nieder va boshq. (2020) *Science* · Jelsing va boshq. (2006) *J. Exp. Biol.* · Vrselja va boshq. (2019) *Nature* · Herculano-Houzel va boshq. (2007) *PNAS* · Redmon va boshq. (2016) CVPR · Benabid va boshq. (2019) *The Lancet Neurology* · Hankyoreh · KT Enterprise · Dong-A Science · CNN · Tom's Guide xabarlari · Not a Tesla App reliz eslatmasi. To‘liq ro‘yxat asosiy qism pastki qismida va to‘plamda.

Neuralink, Tesla va Minecraft — tegishli kompaniyalarning savdo belgilari; bu ombor ularga aloqador emas. Gazeta fotosuratlari va maqola rasmlari ishlatilmagan, yangidan chizilgan. Shrift: IBM Plex Sans KR (Google Fonts, SIL Open Font License).

---

<a id="ru"></a>

# Зачем Neuralink ставил чипы в мозг свиньи и обезьяны

![Обложка — четыре персонажа на блочном поле, дрозофила, ворона, свинья и обезьяна, сигналы сходятся к АбаБоту](assets/img/cover_4.webp)

**Панель пояснений AI-лаборатории · Специальный выпуск о дрозофиле 4** — текст · Ahn Sangsun (генеральный директор M-Robo)

Интерактивное пояснение на корейском: эксперименты Neuralink (свинья в 2020, обезьяна в 2021) с чипами в мозгу, симуляция схемы мозга дрозофилы, исследование мозга вороны, автопилот Tesla и YOLO и проект дрона-автопилота — всё в **одной линии** (ощущение → кодировщик → мозг/модель → декодер → действие), которую можно запускать прямо на странице. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот.

| Файлы | Содержание |
|---|---|
| [index.html](index.ru.html) | Оглавление — обложка, цели обучения, переходы по разделам |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.ru.html) | Основная часть (один HTML, открывается без установки, около 30 минут) |
| [prompts/](prompts/) | Промпты для создания обложки и сцен (вставить в Genspark и др.) |
| `assets/img/` | Куда класть готовые картинки (если пусто, страница покажет запасную обложку) |

## Язык

Серия доступна на корейском оригинале и на шести языках.

- Как выбрать: в верхнем меню выберите язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматически: при первом открытии корейской страницы, если язык браузера поддерживается, страница перейдёт на переводную версию. Если открыт адрес переводной версии, она откроется сразу.
- Чтобы открыть сразу на нужном языке, добавьте в конец адреса `?lang=en` (или другой код).
- Файлы переводов имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## Структура основной части

| Раздел | Содержание | Животное / пример |
|---|---|---|
| Почему сначала мозг животных | Факты о безопасности и декодировании (факты) + пример, который сразу реагирует (интерпретация), таблица сравнения конвейеров в пять строк | Всё |
| Панель мозгов животных | Четыре мозга с поворотом и потоком сигналов, столбцы числа нейронов в охвате (логарифмическая шкала) | Дрозофила · ворона · свинья · обезьяна |
| Карта моделей | Перцептрон · многослойный перцептрон · CNN/YOLO · декодер · обучение с подкреплением · сквозная структура | — |
| ① Перцептрон | Простейшая нейросеть, которая прыгает, если приближается | Дрозофила (запуск) |
| ② CNN и YOLO | Порог уверенности, точность и полнота | Ворона (ощущение, решение отложено) |
| ③ Декодер | Аналоговый мозговой сигнал → цифровые данные → предсказание движения ноги | Свинья Гертруда (чтение) |
| ④ Обучение с подкреплением | Награда (банановый смузи), Q-обучение Pong и связь с RLHF | Обезьяна Фазер (обучение) |
| ⑤ end-to-end | Одна нейросеть от камеры до руля | Tesla FSD v12 (сравнение) |
| Поединок | Использовать все каналы или выбирать лучшие — дрозофила 80,0% против АбаБота 70,0% | Декодер для Pong у обезьяны |
| ⑥ Применение | Обученное распознавание + рефлексы + аварийные правила для автономного дрона, пример экзоскелета с сигналами мозга | Дрон · робот |
| Карточки экспериментов | FlyWire, нейрон «видел» у вороны, Гертруда, BrainEx, PhaseR, FSD v12 (схематично, только направление результатов) | — |
| Практикумы A–F | Код Colab, промпты для ИИ, термины, коллекция аналогий, источники, советы преподавателю | — |
| Указатель знаний · пакет | Поиск и мини-граф, онтология и библиография ZIP (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS) | — |

## Как пользоваться

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `(root)`. После этого `index.html` станет первой страницей.
- **На компьютере:** скачайте репозиторий и откройте `index.html` в браузере. Файлы должны оставаться в одной папке, чтобы ссылки работали.

## Куда класть картинки

| Ключ | Файлы | Промпт | Статус |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | Готово (1600·960 WebP) |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | Готово (1600·960 WebP) |
| Сцены и кадры, 5 изображений | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | Ожидает (место на странице уже есть) |

Обложку сохраните как WebP 1600×900 (не более 220 КБ) по указанному пути, и страница подменит её автоматически. Без картинок страница всё равно полностью работает.

## Пометки о точности

- Рисунки с жёлтым штампом (**учебная модель · схема · примерные значения · грубая модель**) не являются реальными измерениями.
- Выражения вроде «читать мысли» и «переносить сознание» у Neuralink и Tesla — это **цели**, которые заявляли компании, а не продемонстрированные результаты.
- Исследование сознания у вороны показало нейронный маркер, но интерпретация ещё обсуждается, поэтому вердикта в поединке нет.
- Пункты, требующие проверки (сверка с официальными данными Tesla, таблица из исходной статьи о числе нейронов обезьяны, исходные данные о положении чипа), перечислены в разделе «Пакет» основной части.

## Серия

- Специальный выпуск о дрозофиле ①–③: [adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## Источники и ссылки

Основные источники: Dorkenwald и др. (2024) *Nature* · Olkowicz и др. (2016) *PNAS* · Stacho и др. (2020), Nieder и др. (2020) *Science* · Jelsing и др. (2006) *J. Exp. Biol.* · Vrselja и др. (2019) *Nature* · Herculano-Houzel и др. (2007) *PNAS* · Redmon и др. (2016) CVPR · Benabid и др. (2019) *The Lancet Neurology* · репортажи Hankyoreh, KT Enterprise, Dong-A Science, CNN, Tom's Guide · примечания к релизу Not a Tesla App. Полный список — внизу основной части и в пакете.

Neuralink, Tesla и Minecraft — торговые марки соответствующих компаний; этот репозиторий с ними не связан. Фото из статей и рисунки из публикаций не используются, все изображения нарисованы заново. Шрифт: IBM Plex Sans KR (Google Fonts, SIL Open Font License).

---

<a id="vi"></a>

# Vì sao Neuralink cấy chip vào não lợn và khỉ

![Bìa — bốn nhân vật trên cánh đồng khối, ruồi giấm, quạ, lợn và khỉ, tín hiệu hội tụ về AbaBot](assets/img/cover_4.webp)

**Bảng giải thích Phòng thí nghiệm AI · Đặc biệt Ruồi giấm 4** — Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

Đây là phần giải thích tương tác tiếng Hàn, đặt thí nghiệm chip Neuralink của Elon Musk trên não lợn (2020) và khỉ (2021), mô phỏng dây nối não ruồi giấm, nghiên cứu não quạ, lái tự động Tesla và YOLO, cho đến thiết kế máy bay không người lái tự hành lên **một dòng đường ống** (cảm biến → bộ mã hóa → não/mô hình → bộ giải mã → hành động) và tự chạy thử. Tiến sĩ · trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt.

| Tệp | Nội dung |
|---|---|
| [index.html](index.vi.html) | Mục lục — bìa, mục tiêu học, đường tắt tới các mục |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.vi.html) | Phần chính (một HTML, mở không cần cài đặt, khoảng 30 phút) |
| [prompts/](prompts/) | Chỉ dẫn tạo ảnh bìa và cảnh (dán nguyên văn vào Genspark v.v.) |
| `assets/img/` | Nơi đặt ảnh tạo ra (nếu trống, trang sẽ dùng ảnh bìa thay thế) |

## Ngôn ngữ

Loạt bài này có bản tiếng Hàn gốc và sáu bản ngôn ngữ khác.

- Cách chọn: chọn ở hộp 🌐 ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở ngay.
- Thêm vào cuối địa chỉ kiểu `?lang=en` để mở ngay bằng ngôn ngữ đó.
- Tên file bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc phần chính

| Mục | Nội dung | Động vật / trường hợp đảm nhiệm |
|---|---|---|
| Vì sao bắt đầu từ não động vật | Hai sự kiện an toàn và giải mã (sự thật) + một ví dụ phản ứng ngay (diễn giải), bảng so sánh đường ống năm dòng | Tất cả |
| Bảng điều khiển não động vật | Xem bốn bộ não xoay và dòng tín hiệu, thanh số nơ-ron theo thang log có làm rõ phạm vi ước tính | Ruồi giấm · quạ · lợn · khỉ |
| Bản đồ mô hình | Perceptron · perceptron đa lớp · CNN/YOLO · bộ giải mã · học tăng cường · end-to-end | — |
| ① Perceptron | Mạng nơ-ron nhỏ nhất nhảy khi thấy đến gần | Ruồi giấm (chạy) |
| ② CNN và YOLO | Ngưỡng độ tin cậy, độ chính xác và độ phủ | Quạ (cảm nhận, hoãn phán quyết) |
| ③ Bộ giải mã | Tín hiệu não tương tự → dữ liệu số → dự đoán chuyển động chân | Lợn Gertrude (đọc) |
| ④ Học tăng cường | Phần thưởng (sinh tố chuối), Pong Q-learning và kết nối RLHF | Khỉ Pager (học) |
| ⑤ end-to-end | Một mạng nơ-ron từ camera đến vô lăng | Tesla FSD v12 (so sánh) |
| Đối đầu | Dùng hết kênh hay chọn lọc kênh — Ruồi giấm 80,0% so với AbaBot 70,0% | Bộ giải mã Pong của khỉ |
| ⑥ Ứng dụng | Máy bay không người lái tự hành bằng nhận diện đã học + phản xạ + quy tắc khẩn cấp, ví dụ ngoại khung điều khiển bằng tín hiệu não | Máy bay không người lái · robot |
| Thẻ kết quả thí nghiệm | FlyWire, nơ-ron quạ báo "thấy", Gertrude, BrainEx, Pager, FSD v12 (sơ đồ chỉ hướng kết quả) | — |
| Bài thực hành A~F | Mã Colab, prompt AI, thuật ngữ, bộ ví von, nguồn, mẹo cho giáo viên | — |
| Chỉ mục tri thức · gói | Tìm kiếm · đồ thị mini, ZIP ontology và thư mục (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS) | — |

## Cách xem

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `(root)`. Khi đó `index.html` sẽ là trang đầu.
- **Trên máy tính:** tải kho về rồi mở `index.html` bằng trình duyệt. Các file phải nằm cùng thư mục để liên kết hoạt động.

## Đặt ảnh

| Khóa | Tệp | Chỉ dẫn | Trạng thái |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | Hoàn thành (WebP 1600·960) |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | Hoàn thành (WebP 1600·960) |
| 5 ảnh cảnh · cắt | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | Đang chờ (chỉ có chỗ trống trên trang) |

Ảnh bìa là WebP 1600×900 (dưới 220 KB), đặt vào đường dẫn trên thì trang tự thay. Không có ảnh thì trang vẫn hoàn chỉnh.

## Ký hiệu độ chính xác

- Hình có dấu vàng (**mô hình minh họa · sơ đồ · giá trị ví dụ · mô hình phỏng chừng**) không phải là số đo thật.
- Các cụm như "đọc suy nghĩ", "chuyển ý thức" của Neuralink và Tesla là **mục tiêu** công ty nêu khi đó, không phải kết quả đã được trình diễn.
- Nghiên cứu ý thức của quạ cho thấy dấu hiệu thần kinh và cách diễn giải vẫn đang bàn luận, nên không đưa ra phán quyết thắng thua.
- Các mục cần xác nhận (đối chiếu tài liệu chính thức của Tesla, bảng số nơ-ron khỉ trong bài gốc, dữ liệu gốc vị trí chip) có trong "Danh sách cần kiểm tra" ở mục gói của phần chính.

## Loạt bài

- Đặc biệt Ruồi giấm ①~③: [adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## Nguồn và cách ghi

Nguồn chính: Dorkenwald và cộng sự (2024) *Nature* · Olkowicz và cộng sự (2016) *PNAS* · Stacho và cộng sự (2020), Nieder và cộng sự (2020) *Science* · Jelsing và cộng sự (2006) *J. Exp. Biol.* · Vrselja và cộng sự (2019) *Nature* · Herculano-Houzel và cộng sự (2007) *PNAS* · Redmon và cộng sự (2016) CVPR · Benabid và cộng sự (2019) *The Lancet Neurology* · Báo chí Hankyoreh · KT Enterprise · Dong-A Science · CNN · Tom's Guide · Ghi chú phát hành Not a Tesla App. Danh sách đầy đủ nằm ở chân trang phần chính và gói.

Neuralink, Tesla và Minecraft là thương hiệu của từng công ty; kho này không liên quan đến các công ty đó. Ảnh báo chí và hình trong bài báo không được dùng, mà vẽ mới. Phông chữ: IBM Plex Sans KR (Google Fonts, SIL Open Font License).

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# ニューラリンクはなぜブタとサルの脳にチップを入れたのか

![表紙 — ブロックの原っぱの四人のキャラクターと、ショウジョウバエ・カラス・ブタ・サル、信号がアバボットに集まる](assets/img/cover_4.webp)

**AI研究室解説ダッシュボード · ショウジョウバエ特別編 4** — 文 · Ahn Sangsun（株式会社M-Robo 代表）

イーロン・マスクが立ち上げたニューラリンクが、ブタ（2020）・サル（2021）の脳にチップを埋め込んだ実験を、ショウジョウバエの配線図シミュレーション、カラスの脳研究、テスラの自動運転・YOLO、そして自律飛行ドローンの設計まで **一本の線のパイプ**（感覚 → エンコーダ → 脳/モデル → デコーダ → 行動）で並べ、実際に動かして比べるインタラクティブな日本語解説です。博士 · 助手（ハル）· 初期ショウジョウバエ研究員 · アバボットが進行します。

| ファイル | 内容 |
|---|---|
| [index.html](index.ja.html) | 目次 — 表紙、学習目標、セクションへのショートカット |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.ja.html) | 本編（HTML一枚、インストール不要、約30分） |
| [prompts/](prompts/) | 表紙・場面の絵の生成指示文（Gensparkなどにそのまま貼り付け） |
| `assets/img/` | 受け取った絵を入れる場所（空なら、ページが代わりの表紙を描きます） |

## 言語

このシリーズは韓国語の原本と、外国語版6つで見られます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語であれば、その言語版へ移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## 本編の構成

| セクション | 内容 | 担当する動物 / 事例 |
|---|---|---|
| なぜ動物の脳からだったのか | 安全・解読（事実）＋すぐ反応する手本（解釈）、五行のパイプ比較表 | 全体 |
| 動物脳ダッシュボード | 四つの脳を回転・信号の流れで見る、対象範囲を示したニューロン数の棒グラフ（対数目盛り） | ショウジョウバエ · カラス · ブタ · サル |
| モデルマップ | パーセプトロン · 多層パーセプトロン · CNN/YOLO · デコーダ · 強化学習 · エンドツーエンド | — |
| ① パーセプトロン | 近づくと跳ぶ最小のニューラルネットワーク | ショウジョウバエ（回す） |
| ② CNNとYOLO | 確信度のしきい値、適合率・再現率 | カラス（感じる、判定保留） |
| ③ デコーダ | アナログの脳信号 → デジタルデータ → 脚の動きの予測 | ブタのゲルトルード（読む） |
| ④ 強化学習 | 報酬（バナナスムージー）とQラーニングのポン、RLHFのつながり | サルのパワー（学ばせる） |
| ⑤ end-to-end | カメラからハンドルまでニューラルネットワーク一つ | テスラ FSD v12（比較） |
| 対決 | チャンネルを全部使うか、選んで使うか — ショウジョウバエ80.0% vs アバボット70.0% | サルのポンのデコーダ |
| ⑥ 応用 | 学習した認識＋反射＋非常ルールで自律飛行ドローン、脳信号の外骨格の事例 | ドローン · ロボット |
| 実験結果カード | FlyWire、カラスの「見た」ニューロン、ゲルトルード、BrainEx、パワー、FSD v12（結果の方向だけを写した図） | — |
| 実習編 A〜F | Colabコード、AIプロンプト、用語、たとえのまとめ、出典、教育者のヒント | — |
| 知識索引 · パック | 検索・ミニグラフ、オントロジー・書誌ZIP（JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS） | — |

## 見方

- **GitHub Pages：** Settings → Pages → Deploy from a branch → `main` / `(root)`。すると `index.html` が最初の画面になります。
- **自分のパソコン：** リポジトリをダウンロードし、`index.html` をブラウザで開きます。ファイルは同じフォルダに置いておく必要があります。

## 絵の入れ方

| キー | ファイル | 指示文 | 状態 |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | 完了（1600·960 WebP） |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | 完了（1600·960 WebP） |
| 場面・コマ 5枚 | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | 待機（ページに場所だけあります） |

表紙はWebP 1600×900（220 KB以下）で上のパスに置くと、ページが自動で差し替えます。絵がなくてもページは完成した状態です。

## 正確性の表示

- 黄色のスタンプ（**説明用モデル · 図式 · 例示値 · 概略モデル**）が付いた図は、実際の測定値ではありません。
- ニューラリンク・テスラの「思考を読む」「意識を移す」などの言葉は、当時の会社が明かした**目標**であり、実証された結果ではありません。
- カラスの意識研究は神経指標を示したもので、解釈は議論中のため、対決の判定はしていません。
- 確認が必要な項目（テスラ公式資料との照合、サルのニューロン数の原論文の表、チップの位置の一次資料）は、本編のパックのセクションの「要確認リスト」にあります。

## シリーズ

- ショウジョウバエ特別編 ①〜③：[adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## 出典と表記

主な出典：Dorkenwald ら（2024）*Nature* · Olkowicz ら（2016）*PNAS* · Stacho ら（2020）、Nieder ら（2020）*Science* · Jelsing ら（2006）*J. Exp. Biol.* · Vrselja ら（2019）*Nature* · Herculano-Houzel ら（2007）*PNAS* · Redmon ら（2016）CVPR · Benabid ら（2019）*The Lancet Neurology* · ハンギョレ · KT Enterprise · 東亜サイエンス · CNN · Tom's Guideの報道 · Not a Tesla Appのリリースノート。全リストは本編のフッターとパックにあります。

ニューラリンク・テスラ・マインクラフトは各社の商標であり、このリポジトリはそれらの会社とは関係ありません。記事の写真や論文の図は使わず、新しく描きました。フォント：IBM Plex Sans KR（Google Fonts、SIL Open Font License）。

---

<a id="en"></a>

# Why did Neuralink implant chips in pig and monkey brains?

![Cover — four characters in a block field with fruit fly, crow, pig, and monkey, signals gathering into AbaBot](assets/img/cover_4.webp)

**AI Lab Explainer Dashboard · Fruit Fly Special 4** — by Ahn Sangsun (CEO, M-Robo Inc.)

An interactive English explainer that puts Neuralink's pig (2020) and monkey (2021) brain-chip experiments, the fruit fly wiring simulation, crow brain research, Tesla self-driving and YOLO, and autonomous drone design side by side as **one line of pipeline** (senses → encoder → brain/model → decoder → action), which you can run yourself. The Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot host.

| Files | Content |
|---|---|
| [index.html](index.en.html) | Contents — cover, learning goals, section links |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.en.html) | Main piece (single HTML, opens without install, about 30 minutes) |
| [prompts/](prompts/) | Prompts for cover and scene images (paste straight into Genspark, etc.) |
| `assets/img/` | Where to place the images (if empty, the page shows a placeholder cover) |

## Language

This series is available in the Korean original and six translated versions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: when you first open the Korean page, if your browser language is supported, it switches to that language version. Opening a translated address stays on it.
- Append `?lang=en` to the address to open that language directly.
- Language files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## Main piece structure

| Section | Content | Covered animal / case |
|---|---|---|
| Why animal brains first | Safety and decoding facts (fact) + a direct example of responding (interpretation), with a five-row pipeline comparison table | All |
| Animal brain dashboard | View four brains rotating and signal flow; bars show neuron counts with the covered range marked (log scale) | Fruit fly · crow · pig · monkey |
| Model map | Perceptron · multilayer perceptron · CNN/YOLO · decoder · reinforcement learning · end-to-end | — |
| ① Perceptron | The smallest neural network that jumps when something approaches | Fruit fly (running) |
| ② CNN and YOLO | Confidence threshold, precision and recall | Crow (feeling, verdict withheld) |
| ③ Decoder | Analog brain signal → digital data → leg movement prediction | Pig Gertrude (reading) |
| ④ Reinforcement learning | Rewards (banana smoothies), Q-learning Pong, RLHF connection | Monkey Pager (learning) |
| ⑤ end-to-end | One neural network from camera to steering | Tesla FSD v12 (comparison) |
| Showdown | Use all the channels or pick the good ones — fruit fly 80.0% vs AbaBot 70.0% | Monkey Pong decoder |
| ⑥ Applications | Autonomous drone from learned perception + reflexes + emergency rule; brain-signal exoskeleton case | Drone · robots |
| Experiment result cards | FlyWire, crow "saw it" neurons, Gertrude, BrainEx, Pager, FSD v12 (diagrams of the direction of results only) | — |
| Hands-on A–F | Colab code, AI prompts, terms, analogies, sources, educator tips | — |
| Knowledge index · bundle | Search and mini graph, ontology and bibliography ZIP (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS) | — |

## How to view

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `(root)`. Then `index.html` becomes the landing page.
- **On your computer:** download the repository and open `index.html` in a browser. Keep the files in the same folder so the links work.

## Adding images

| Key | Files | Prompt | Status |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | Done (1600·960 WebP) |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | Done (1600·960 WebP) |
| Scene and cut images, 5 | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | Pending (placeholder on the page) |

Put the cover as a WebP 1600×900 (220 KB or less) at the path above and the page switches to it automatically. The page is complete even without images.

## Accuracy labels

- Figures with the yellow stamp (**illustrative model · diagram · example values · rough model**) are not real measurements.
- Phrases like "reading thoughts" or "moving consciousness" from Neuralink and Tesla are **goals** the companies stated at the time, not demonstrated results.
- The crow consciousness study showed a neural marker, and the interpretation is still under debate, so the showdown does not give a verdict.
- Items needing confirmation (cross-checking Tesla's official material, the original paper table for monkey neuron counts, raw data on chip placement) are in the "Items to verify" list in the main piece's bundle section.

## Series

- Fruit Fly Special ①–③: [adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## Sources and attribution

Main sources: Dorkenwald et al. (2024) *Nature* · Olkowicz et al. (2016) *PNAS* · Stacho et al. (2020), Nieder et al. (2020) *Science* · Jelsing et al. (2006) *J. Exp. Biol.* · Vrselja et al. (2019) *Nature* · Herculano-Houzel et al. (2007) *PNAS* · Redmon et al. (2016) CVPR · Benabid et al. (2019) *The Lancet Neurology* · reports from Hankyoreh, KT Enterprise, Dong-A Science, CNN, and Tom's Guide · Not a Tesla App release notes. The full list is in the main piece's footer and bundle.

Neuralink, Tesla, and Minecraft are trademarks of their respective companies, and this repository is not affiliated with them. Article photos and paper figures are not used; everything is newly drawn. Font: IBM Plex Sans KR (Google Fonts, SIL Open Font License).

---

<a id="zh"></a>

# Neuralink为什么把芯片植入猪和猴子的大脑

![封面 — 方块原野上的四个角色与果蝇·乌鸦·猪·猴，信号汇集到算盘宝](assets/img/cover_4.webp)

**AI实验室解说仪表板 · 果蝇特别篇4** — 作者 Ahn Sangsun（M-Robo 公司 CEO）

这是一篇韩文交互解说：把伊隆·马斯克创办的Neuralink在猪（2020）、猴子（2021）大脑中植入芯片的实验，与果蝇连接图模拟、乌鸦大脑研究、特斯拉自动驾驶与YOLO，以及自主飞行无人机设计，用**一条管道**（感觉 → 编码器 → 大脑/模型 → 解码器 → 行动）并排放在一起，亲自运行。由博士、助手（Haru）、果蝇研究员、算盘宝主持。

| 文件 | 内容 |
|---|---|
| [index.html](index.zh.html) | 目录 — 封面、学习目标、章节导航 |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.zh.html) | 正文（单个HTML，无需安装即可打开，约30分钟） |
| [prompts/](prompts/) | 封面与场景插图生成指令（可直接粘贴到Genspark等工具） |
| `assets/img/` | 放置生成插图的位置（为空时页面以替代封面显示） |

## 语言

本系列提供韩文原版及6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框，或右下角的🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持语言，会切换到对应语言版。通过译文地址访问则直接打开。
- 在地址末尾加上`?lang=en`之类即可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## 正文结构

| 章节 | 内容 | 负责的动物 / 案例 |
|---|---|---|
| 为什么从动物大脑开始 | 安全与解码（事实）+ 立即反应的示例（解读），五行管道对比表 | 全部 |
| 动物大脑仪表板 | 用旋转与信号流查看四种大脑，以标出范围的神经元数量条形图（对数刻度） | 果蝇 · 乌鸦 · 猪 · 猴 |
| 模型地图 | 感知机 · 多层感知机 · CNN/YOLO · 解码器 · 强化学习 · 端到端 | — |
| ① 感知机 | 靠近就跳的最小神经网络 | 果蝇（运行） |
| ② CNN与YOLO | 置信度阈值、精确率与召回率 | 乌鸦（感受，判定保留） |
| ③ 解码器 | 模拟脑信号 → 数字数据 → 腿部动作预测 | 猪Gertrude（读取） |
| ④ 强化学习 | 奖励（香蕉奶昔）与Q-学习Pong、RLHF连接 | 猴子Pager（学习） |
| ⑤ end-to-end | 从摄像头到方向盘的一个神经网络 | 特斯拉FSD v12（对比） |
| 对决 | 全部通道用，还是挑着用？——果蝇80.0% vs 算盘宝70.0% | 猴子Pong解码器 |
| ⑥ 应用 | 学习的识别 + 反射 + 紧急规则构成的自主飞行无人机，以及脑信号外骨骼案例 | 无人机 · 机器人 |
| 实验结果卡片 | FlyWire、乌鸦“看见了”神经元、Gertrude、BrainEx、Pager、FSD v12（仅示意结果的方向） | — |
| 实践篇A~F | Colab代码、AI提示词、术语、比喻汇总、出处、教育者提示 | — |
| 知识索引 · 资料包 | 搜索·迷你图、本体·文献ZIP（JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS） | — |

## 如何查看

- **GitHub Pages：** Settings → Pages → Deploy from a branch → `main` / `(root)`。之后`index.html`即为首页。
- **本机：** 下载仓库后用浏览器打开`index.html`。文件需位于同一文件夹，链接才能正常工作。

## 插图放置

| 键 | 文件 | 指令 | 状态 |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | 完成（1600·960 WebP） |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | 完成（1600·960 WebP） |
| 场景·分镜 5张 | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | 待定（页面中仅有占位） |

封面请以WebP 1600×900（220 KB以下）放入上述路径，页面会自动替换。即使没有插图，页面也是完整的。

## 准确性标示

- 带黄色印章（**说明用模型 · 示意 · 示例值 · 概略模型**）的图并非实际测量值。
- Neuralink、特斯拉所说的“读取想法”“转移意识”等，是当时公司所述的**目标**，而非已演示的结果。
- 乌鸦意识研究显示了神经标志，但解释仍在讨论中，因此未作对决判定。
- 需要核实的项目（与特斯拉官方资料对照、猴子神经元数量的原论文表格、芯片位置的原始资料）见正文资料包部分的“需确认文献清单”。

## 系列

- 果蝇特别篇①~③：[adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## 出处与标注

主要出处：Dorkenwald等（2024）*Nature* · Olkowicz等（2016）*PNAS* · Stacho等（2020）、Nieder等（2020）*Science* · Jelsing等（2006）*J. Exp. Biol.* · Vrselja等（2019）*Nature* · Herculano-Houzel等（2007）*PNAS* · Redmon等（2016）CVPR · Benabid等（2019）*The Lancet Neurology* · 韩民族日报、KT Enterprise、东亚科学、CNN、Tom's Guide报道 · Not a Tesla App更新日志。完整列表见正文页脚与资料包。

Neuralink、特斯拉、Minecraft为各公司的商标，本仓库与这些公司无关。新闻照片与论文图未使用，而是重新绘制。字体：IBM Plex Sans KR（Google Fonts，SIL Open Font License）。

---

<a id="ja"></a>

# ニューラリンクはなぜブタとサルの脳にチップを入れたのか

![表紙 — ブロックの原っぱの四人のキャラクターと、ショウジョウバエ・カラス・ブタ・サル、信号がアバボットに集まる](assets/img/cover_4.webp)

**AI研究室解説ダッシュボード · ショウジョウバエ特別編 4** — 文 · Ahn Sangsun（株式会社M-Robo 代表）

イーロン・マスクが立ち上げたニューラリンクが、ブタ（2020）・サル（2021）の脳にチップを埋め込んだ実験を、ショウジョウバエの配線図シミュレーション、カラスの脳研究、テスラの自動運転・YOLO、そして自律飛行ドローンの設計まで **一本の線のパイプ**（感覚 → エンコーダ → 脳/モデル → デコーダ → 行動）で並べ、実際に動かして比べるインタラクティブな日本語解説です。博士 · 助手（ハル）· 初期ショウジョウバエ研究員 · アバボットが進行します。

| ファイル | 内容 |
|---|---|
| [index.html](index.ja.html) | 目次 — 表紙、学習目標、セクションへのショートカット |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.ja.html) | 本編（HTML一枚、インストール不要、約30分） |
| [prompts/](prompts/) | 表紙・場面の絵の生成指示文（Gensparkなどにそのまま貼り付け） |
| `assets/img/` | 受け取った絵を入れる場所（空なら、ページが代わりの表紙を描きます） |

## 言語

このシリーズは韓国語の原本と、外国語版6つで見られます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語であれば、その言語版へ移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## 本編の構成

| セクション | 内容 | 担当する動物 / 事例 |
|---|---|---|
| なぜ動物の脳からだったのか | 安全・解読（事実）＋すぐ反応する手本（解釈）、五行のパイプ比較表 | 全体 |
| 動物脳ダッシュボード | 四つの脳を回転・信号の流れで見る、対象範囲を示したニューロン数の棒グラフ（対数目盛り） | ショウジョウバエ · カラス · ブタ · サル |
| モデルマップ | パーセプトロン · 多層パーセプトロン · CNN/YOLO · デコーダ · 強化学習 · エンドツーエンド | — |
| ① パーセプトロン | 近づくと跳ぶ最小のニューラルネットワーク | ショウジョウバエ（回す） |
| ② CNNとYOLO | 確信度のしきい値、適合率・再現率 | カラス（感じる、判定保留） |
| ③ デコーダ | アナログの脳信号 → デジタルデータ → 脚の動きの予測 | ブタのゲルトルード（読む） |
| ④ 強化学習 | 報酬（バナナスムージー）とQラーニングのポン、RLHFのつながり | サルのパワー（学ばせる） |
| ⑤ end-to-end | カメラからハンドルまでニューラルネットワーク一つ | テスラ FSD v12（比較） |
| 対決 | チャンネルを全部使うか、選んで使うか — ショウジョウバエ80.0% vs アバボット70.0% | サルのポンのデコーダ |
| ⑥ 応用 | 学習した認識＋反射＋非常ルールで自律飛行ドローン、脳信号の外骨格の事例 | ドローン · ロボット |
| 実験結果カード | FlyWire、カラスの「見た」ニューロン、ゲルトルード、BrainEx、パワー、FSD v12（結果の方向だけを写した図） | — |
| 実習編 A〜F | Colabコード、AIプロンプト、用語、たとえのまとめ、出典、教育者のヒント | — |
| 知識索引 · パック | 検索・ミニグラフ、オントロジー・書誌ZIP（JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS） | — |

## 見方

- **GitHub Pages：** Settings → Pages → Deploy from a branch → `main` / `(root)`。すると `index.html` が最初の画面になります。
- **自分のパソコン：** リポジトリをダウンロードし、`index.html` をブラウザで開きます。ファイルは同じフォルダに置いておく必要があります。

## 絵の入れ方

| キー | ファイル | 指示文 | 状態 |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | 完了（1600·960 WebP） |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | 完了（1600·960 WebP） |
| 場面・コマ 5枚 | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | 待機（ページに場所だけあります） |

表紙はWebP 1600×900（220 KB以下）で上のパスに置くと、ページが自動で差し替えます。絵がなくてもページは完成した状態です。

## 正確性の表示

- 黄色のスタンプ（**説明用モデル · 図式 · 例示値 · 概略モデル**）が付いた図は、実際の測定値ではありません。
- ニューラリンク・テスラの「思考を読む」「意識を移す」などの言葉は、当時の会社が明かした**目標**であり、実証された結果ではありません。
- カラスの意識研究は神経指標を示したもので、解釈は議論中のため、対決の判定はしていません。
- 確認が必要な項目（テスラ公式資料との照合、サルのニューロン数の原論文の表、チップの位置の一次資料）は、本編のパックのセクションの「要確認リスト」にあります。

## シリーズ

- ショウジョウバエ特別編 ①〜③：[adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## 出典と表記

主な出典：Dorkenwald ら（2024）*Nature* · Olkowicz ら（2016）*PNAS* · Stacho ら（2020）、Nieder ら（2020）*Science* · Jelsing ら（2006）*J. Exp. Biol.* · Vrselja ら（2019）*Nature* · Herculano-Houzel ら（2007）*PNAS* · Redmon ら（2016）CVPR · Benabid ら（2019）*The Lancet Neurology* · ハンギョレ · KT Enterprise · 東亜サイエンス · CNN · Tom's Guideの報道 · Not a Tesla Appのリリースノート。全リストは本編のフッターとパックにあります。

ニューラリンク・テスラ・マインクラフトは各社の商標であり、このリポジトリはそれらの会社とは関係ありません。記事の写真や論文の図は使わず、新しく描きました。フォント：IBM Plex Sans KR（Google Fonts、SIL Open Font License）。

---

<a id="uz"></a>

# Nima uchun Neyralink cho'chqa va maymun miyasiga chip o'rnatdi

![Muqova — blok dalasida to‘rt personaj, pashsha, qarg‘a, cho‘chqa va maymun, signallar AbaBot ga yig‘iladi](assets/img/cover_4.webp)

**AI laboratoriyasi tushuntirish paneli · Pashsha maxsus son 4** — muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)

Ilon Mask asos solgan Neuralinkning cho‘chqa (2020) va maymun (2021) miyasiga chip qo‘ygan tajribasini, pashsha simlar xaritasi simulyatsiyasi, qarg‘a miya tadqiqoti, Tesla avtonom haydashi va YOLO, avtonom parvoz drone loyihasigacha **bitta quvur** (sezgi → kodlovchi → miya/model → dekoder → harakat) bo‘yicha qatorlab, o‘zingiz ishga tushirib ko‘radigan interaktiv o‘zbekcha tushuntirish. Doktor · yordamchi (Haru) · pashsha tadqiqotchisi · AbaBot olib boradi.

| Fayllar | Mazmun |
|---|---|
| [index.html](index.uz.html) | Mundarija — muqova, o‘rganish maqsadlari, bo‘limlarga havola |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.uz.html) | Asosiy qism (bitta HTML, o‘rnatmasdan ochiladi, taxminan 30 daqiqa) |
| [prompts/](prompts/) | Muqova va sahna rasmlarini yaratish ko‘rsatmasi (Genspark va b. ga to‘g‘ridan-to‘g‘ri nusxalang) |
| `assets/img/` | Olingan rasmlar qo‘yiladigan joy (bo‘sh bo‘lsa, sahifa zaxira muqovani ko‘rsatadi) |

## Til

Bu seriya koreys asl nusxasi va 6 ta tarjima tilida ko‘riladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchidan yoki pastki o‘ng 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi versiyaga o‘tadi. Tarjima manzilidan kirsangiz, o‘sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, shu tilda darhol ochiladi.
- Til fayli `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## Asosiy qism tuzilishi

| Bo‘lim | Mazmun | Mas’ul hayvon / misol |
|---|---|---|
| Nega avval hayvon miyasi | Xavfsizlik va dekodlash (fakt) + tezkor reaksiya beradigan namuna (talqin), besh qatorli quvur solishtirish jadvali | Hammasi |
| Hayvon miyasi paneli | To‘rt miyani aylantirish va signal oqimi bilan ko‘rish, kuchli qamrov ko‘rsatilgan neyron soni ustunlari (logarifmik shkala) | Pashsha · qarg‘a · cho‘chqa · maymun |
| Model xaritasi | Perseptron · ko‘p qatlamli perseptron · CNN/YOLO · dekoder · mustahkamlovchi o‘rganish · end-to-end | — |
| ① Perseptron | Yaqinlashsa sakraydigan eng kichik neyron tarmoq | Pashsha (aylantirish) |
| ② CNN va YOLO | Ishonch chegarasi, aniqlik va to‘liqlik | Qarg‘a (his qildirish, hukm kutilmoqda) |
| ③ Dekoder | Analog miya signali → raqamli ma’lumot → oyoq harakati bashorati | Cho‘chqa Gertruda (o‘qish) |
| ④ Mustahkamlovchi o‘rganish | Mukofot (banan smuti) va Q-o‘rganish pongi, RLHF bog‘lanishi | Maymun Pager (o‘rganish) |
| ⑤ end-to-end | Kameradan rulgacha bitta neyron tarmoq | Tesla FSD v12 (solishtirish) |
| Bellashuv | Barcha kanalni ishlatamizmi yoki tanlab ishlatamizmi — pashsha 80,0% va AbaBot 70,0% | Maymun pong dekoderi |
| ⑥ Amaliyot | O‘rgangan tanib olish + refleks + favqulodda qoida bilan avtonom parvoz drone, miya signali bilan exoskelet namunasi | Drone · robotlar |
| Tajriba natijalari kartalari | FlyWire, qarg‘a neyronlari, Gertruda, BrainEx, Pager, FSD v12 (natijaning faqat yo‘nalishi chizmada) | — |
| Amaliy qism A–F | Colab kodi, AI ko‘rsatmalari, atamalar, o‘xshatishlar, manbalar, o‘qituvchi maslahatlari | — |
| Bilimlar indeksi · to‘plam | Qidiruv · mini graf, ontologiya va bibliografiya ZIP (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS) | — |

## Qanday ko‘rish

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `(root)`. Shunda `index.html` birinchi sahifa bo‘ladi.
- **Kompyuterda:** omborni yuklab, `index.html` ni brauzerda oching. Havolalar ishlashi uchun fayllar bir papkada bo‘lishi kerak.

## Rasm qo‘yish

| Kalit | Fayllar | Ko‘rsatma | Holat |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | Tayyor (1600·960 WebP) |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | Tayyor (1600·960 WebP) |
| Sahna va kadrlar 5 ta | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | Kutilmoqda (sahifada joy bor) |

Muqova WebP 1600×900 (220 KB dan kam) bo‘lib yuqoridagi yo‘lga yuklansa, sahifa avtomatik almashtiradi. Rasm bo‘lmasa ham sahifa tayyor.

## Aniqlik belgisi

- Sariq muhr (**tushuntirish modeli · chizma · misol qiymatlar · taxminiy model**) bor rasmlar haqiqiy o‘lchov emas.
- Neuralink va Teslaning "fikrni o‘qish", "ongni ko‘chirish" kabi iboralari o‘sha paytda kompaniyalar e’lon qilgan **maqsad**, namoyish qilingan natija emas.
- Qarg‘a ong tadqiqoti neyron belgi ko‘rsatgan, talqin bahsli bo‘lgani uchun bellashuvda hukm chiqarilmagan.
- Tekshirish kerak bo‘lgan bandlar (Tesla rasmiy manbalari bilan solishtirish, maymun neyron soni asl maqola jadvali, chip joylashuvining asl ma’lumotlari) asosiy qismning to‘plam bo‘limidagi "Tekshirish kerak ro‘yxati"da.

## Seriya

- Pashsha maxsus son ①–③: [adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## Manbalar va belgilash

Asosiy manbalar: Dorkenwald va boshq. (2024) *Nature* · Olkowicz va boshq. (2016) *PNAS* · Stacho va boshq. (2020), Nieder va boshq. (2020) *Science* · Jelsing va boshq. (2006) *J. Exp. Biol.* · Vrselja va boshq. (2019) *Nature* · Herculano-Houzel va boshq. (2007) *PNAS* · Redmon va boshq. (2016) CVPR · Benabid va boshq. (2019) *The Lancet Neurology* · Hankyoreh · KT Enterprise · Dong-A Science · CNN · Tom's Guide xabarlari · Not a Tesla App reliz eslatmasi. To‘liq ro‘yxat asosiy qism pastki qismida va to‘plamda.

Neuralink, Tesla va Minecraft — tegishli kompaniyalarning savdo belgilari; bu ombor ularga aloqador emas. Gazeta fotosuratlari va maqola rasmlari ishlatilmagan, yangidan chizilgan. Shrift: IBM Plex Sans KR (Google Fonts, SIL Open Font License).

---

<a id="ru"></a>

# Зачем Neuralink ставил чипы в мозг свиньи и обезьяны

![Обложка — четыре персонажа на блочном поле, дрозофила, ворона, свинья и обезьяна, сигналы сходятся к АбаБоту](assets/img/cover_4.webp)

**Панель пояснений AI-лаборатории · Специальный выпуск о дрозофиле 4** — текст · Ahn Sangsun (генеральный директор M-Robo)

Интерактивное пояснение на корейском: эксперименты Neuralink (свинья в 2020, обезьяна в 2021) с чипами в мозгу, симуляция схемы мозга дрозофилы, исследование мозга вороны, автопилот Tesla и YOLO и проект дрона-автопилота — всё в **одной линии** (ощущение → кодировщик → мозг/модель → декодер → действие), которую можно запускать прямо на странице. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот.

| Файлы | Содержание |
|---|---|
| [index.html](index.ru.html) | Оглавление — обложка, цели обучения, переходы по разделам |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.ru.html) | Основная часть (один HTML, открывается без установки, около 30 минут) |
| [prompts/](prompts/) | Промпты для создания обложки и сцен (вставить в Genspark и др.) |
| `assets/img/` | Куда класть готовые картинки (если пусто, страница покажет запасную обложку) |

## Язык

Серия доступна на корейском оригинале и на шести языках.

- Как выбрать: в верхнем меню выберите язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматически: при первом открытии корейской страницы, если язык браузера поддерживается, страница перейдёт на переводную версию. Если открыт адрес переводной версии, она откроется сразу.
- Чтобы открыть сразу на нужном языке, добавьте в конец адреса `?lang=en` (или другой код).
- Файлы переводов имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## Структура основной части

| Раздел | Содержание | Животное / пример |
|---|---|---|
| Почему сначала мозг животных | Факты о безопасности и декодировании (факты) + пример, который сразу реагирует (интерпретация), таблица сравнения конвейеров в пять строк | Всё |
| Панель мозгов животных | Четыре мозга с поворотом и потоком сигналов, столбцы числа нейронов в охвате (логарифмическая шкала) | Дрозофила · ворона · свинья · обезьяна |
| Карта моделей | Перцептрон · многослойный перцептрон · CNN/YOLO · декодер · обучение с подкреплением · сквозная структура | — |
| ① Перцептрон | Простейшая нейросеть, которая прыгает, если приближается | Дрозофила (запуск) |
| ② CNN и YOLO | Порог уверенности, точность и полнота | Ворона (ощущение, решение отложено) |
| ③ Декодер | Аналоговый мозговой сигнал → цифровые данные → предсказание движения ноги | Свинья Гертруда (чтение) |
| ④ Обучение с подкреплением | Награда (банановый смузи), Q-обучение Pong и связь с RLHF | Обезьяна Фазер (обучение) |
| ⑤ end-to-end | Одна нейросеть от камеры до руля | Tesla FSD v12 (сравнение) |
| Поединок | Использовать все каналы или выбирать лучшие — дрозофила 80,0% против АбаБота 70,0% | Декодер для Pong у обезьяны |
| ⑥ Применение | Обученное распознавание + рефлексы + аварийные правила для автономного дрона, пример экзоскелета с сигналами мозга | Дрон · робот |
| Карточки экспериментов | FlyWire, нейрон «видел» у вороны, Гертруда, BrainEx, PhaseR, FSD v12 (схематично, только направление результатов) | — |
| Практикумы A–F | Код Colab, промпты для ИИ, термины, коллекция аналогий, источники, советы преподавателю | — |
| Указатель знаний · пакет | Поиск и мини-граф, онтология и библиография ZIP (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS) | — |

## Как пользоваться

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `(root)`. После этого `index.html` станет первой страницей.
- **На компьютере:** скачайте репозиторий и откройте `index.html` в браузере. Файлы должны оставаться в одной папке, чтобы ссылки работали.

## Куда класть картинки

| Ключ | Файлы | Промпт | Статус |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | Готово (1600·960 WebP) |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | Готово (1600·960 WebP) |
| Сцены и кадры, 5 изображений | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | Ожидает (место на странице уже есть) |

Обложку сохраните как WebP 1600×900 (не более 220 КБ) по указанному пути, и страница подменит её автоматически. Без картинок страница всё равно полностью работает.

## Пометки о точности

- Рисунки с жёлтым штампом (**учебная модель · схема · примерные значения · грубая модель**) не являются реальными измерениями.
- Выражения вроде «читать мысли» и «переносить сознание» у Neuralink и Tesla — это **цели**, которые заявляли компании, а не продемонстрированные результаты.
- Исследование сознания у вороны показало нейронный маркер, но интерпретация ещё обсуждается, поэтому вердикта в поединке нет.
- Пункты, требующие проверки (сверка с официальными данными Tesla, таблица из исходной статьи о числе нейронов обезьяны, исходные данные о положении чипа), перечислены в разделе «Пакет» основной части.

## Серия

- Специальный выпуск о дрозофиле ①–③: [adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## Источники и ссылки

Основные источники: Dorkenwald и др. (2024) *Nature* · Olkowicz и др. (2016) *PNAS* · Stacho и др. (2020), Nieder и др. (2020) *Science* · Jelsing и др. (2006) *J. Exp. Biol.* · Vrselja и др. (2019) *Nature* · Herculano-Houzel и др. (2007) *PNAS* · Redmon и др. (2016) CVPR · Benabid и др. (2019) *The Lancet Neurology* · репортажи Hankyoreh, KT Enterprise, Dong-A Science, CNN, Tom's Guide · примечания к релизу Not a Tesla App. Полный список — внизу основной части и в пакете.

Neuralink, Tesla и Minecraft — торговые марки соответствующих компаний; этот репозиторий с ними не связан. Фото из статей и рисунки из публикаций не используются, все изображения нарисованы заново. Шрифт: IBM Plex Sans KR (Google Fonts, SIL Open Font License).

---

<a id="vi"></a>

# Vì sao Neuralink cấy chip vào não lợn và khỉ

![Bìa — bốn nhân vật trên cánh đồng khối, ruồi giấm, quạ, lợn và khỉ, tín hiệu hội tụ về AbaBot](assets/img/cover_4.webp)

**Bảng giải thích Phòng thí nghiệm AI · Đặc biệt Ruồi giấm 4** — Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

Đây là phần giải thích tương tác tiếng Hàn, đặt thí nghiệm chip Neuralink của Elon Musk trên não lợn (2020) và khỉ (2021), mô phỏng dây nối não ruồi giấm, nghiên cứu não quạ, lái tự động Tesla và YOLO, cho đến thiết kế máy bay không người lái tự hành lên **một dòng đường ống** (cảm biến → bộ mã hóa → não/mô hình → bộ giải mã → hành động) và tự chạy thử. Tiến sĩ · trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt.

| Tệp | Nội dung |
|---|---|
| [index.html](index.vi.html) | Mục lục — bìa, mục tiêu học, đường tắt tới các mục |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.vi.html) | Phần chính (một HTML, mở không cần cài đặt, khoảng 30 phút) |
| [prompts/](prompts/) | Chỉ dẫn tạo ảnh bìa và cảnh (dán nguyên văn vào Genspark v.v.) |
| `assets/img/` | Nơi đặt ảnh tạo ra (nếu trống, trang sẽ dùng ảnh bìa thay thế) |

## Ngôn ngữ

Loạt bài này có bản tiếng Hàn gốc và sáu bản ngôn ngữ khác.

- Cách chọn: chọn ở hộp 🌐 ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở ngay.
- Thêm vào cuối địa chỉ kiểu `?lang=en` để mở ngay bằng ngôn ngữ đó.
- Tên file bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc phần chính

| Mục | Nội dung | Động vật / trường hợp đảm nhiệm |
|---|---|---|
| Vì sao bắt đầu từ não động vật | Hai sự kiện an toàn và giải mã (sự thật) + một ví dụ phản ứng ngay (diễn giải), bảng so sánh đường ống năm dòng | Tất cả |
| Bảng điều khiển não động vật | Xem bốn bộ não xoay và dòng tín hiệu, thanh số nơ-ron theo thang log có làm rõ phạm vi ước tính | Ruồi giấm · quạ · lợn · khỉ |
| Bản đồ mô hình | Perceptron · perceptron đa lớp · CNN/YOLO · bộ giải mã · học tăng cường · end-to-end | — |
| ① Perceptron | Mạng nơ-ron nhỏ nhất nhảy khi thấy đến gần | Ruồi giấm (chạy) |
| ② CNN và YOLO | Ngưỡng độ tin cậy, độ chính xác và độ phủ | Quạ (cảm nhận, hoãn phán quyết) |
| ③ Bộ giải mã | Tín hiệu não tương tự → dữ liệu số → dự đoán chuyển động chân | Lợn Gertrude (đọc) |
| ④ Học tăng cường | Phần thưởng (sinh tố chuối), Pong Q-learning và kết nối RLHF | Khỉ Pager (học) |
| ⑤ end-to-end | Một mạng nơ-ron từ camera đến vô lăng | Tesla FSD v12 (so sánh) |
| Đối đầu | Dùng hết kênh hay chọn lọc kênh — Ruồi giấm 80,0% so với AbaBot 70,0% | Bộ giải mã Pong của khỉ |
| ⑥ Ứng dụng | Máy bay không người lái tự hành bằng nhận diện đã học + phản xạ + quy tắc khẩn cấp, ví dụ ngoại khung điều khiển bằng tín hiệu não | Máy bay không người lái · robot |
| Thẻ kết quả thí nghiệm | FlyWire, nơ-ron quạ báo "thấy", Gertrude, BrainEx, Pager, FSD v12 (sơ đồ chỉ hướng kết quả) | — |
| Bài thực hành A~F | Mã Colab, prompt AI, thuật ngữ, bộ ví von, nguồn, mẹo cho giáo viên | — |
| Chỉ mục tri thức · gói | Tìm kiếm · đồ thị mini, ZIP ontology và thư mục (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS) | — |

## Cách xem

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `(root)`. Khi đó `index.html` sẽ là trang đầu.
- **Trên máy tính:** tải kho về rồi mở `index.html` bằng trình duyệt. Các file phải nằm cùng thư mục để liên kết hoạt động.

## Đặt ảnh

| Khóa | Tệp | Chỉ dẫn | Trạng thái |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | Hoàn thành (WebP 1600·960) |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | Hoàn thành (WebP 1600·960) |
| 5 ảnh cảnh · cắt | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | Đang chờ (chỉ có chỗ trống trên trang) |

Ảnh bìa là WebP 1600×900 (dưới 220 KB), đặt vào đường dẫn trên thì trang tự thay. Không có ảnh thì trang vẫn hoàn chỉnh.

## Ký hiệu độ chính xác

- Hình có dấu vàng (**mô hình minh họa · sơ đồ · giá trị ví dụ · mô hình phỏng chừng**) không phải là số đo thật.
- Các cụm như "đọc suy nghĩ", "chuyển ý thức" của Neuralink và Tesla là **mục tiêu** công ty nêu khi đó, không phải kết quả đã được trình diễn.
- Nghiên cứu ý thức của quạ cho thấy dấu hiệu thần kinh và cách diễn giải vẫn đang bàn luận, nên không đưa ra phán quyết thắng thua.
- Các mục cần xác nhận (đối chiếu tài liệu chính thức của Tesla, bảng số nơ-ron khỉ trong bài gốc, dữ liệu gốc vị trí chip) có trong "Danh sách cần kiểm tra" ở mục gói của phần chính.

## Loạt bài

- Đặc biệt Ruồi giấm ①~③: [adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## Nguồn và cách ghi

Nguồn chính: Dorkenwald và cộng sự (2024) *Nature* · Olkowicz và cộng sự (2016) *PNAS* · Stacho và cộng sự (2020), Nieder và cộng sự (2020) *Science* · Jelsing và cộng sự (2006) *J. Exp. Biol.* · Vrselja và cộng sự (2019) *Nature* · Herculano-Houzel và cộng sự (2007) *PNAS* · Redmon và cộng sự (2016) CVPR · Benabid và cộng sự (2019) *The Lancet Neurology* · Báo chí Hankyoreh · KT Enterprise · Dong-A Science · CNN · Tom's Guide · Ghi chú phát hành Not a Tesla App. Danh sách đầy đủ nằm ở chân trang phần chính và gói.

Neuralink, Tesla và Minecraft là thương hiệu của từng công ty; kho này không liên quan đến các công ty đó. Ảnh báo chí và hình trong bài báo không được dùng, mà vẽ mới. Phông chữ: IBM Plex Sans KR (Google Fonts, SIL Open Font License).

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Nima uchun Neyralink cho'chqa va maymun miyasiga chip o'rnatdi

![Muqova — blok dalasida to‘rt personaj, pashsha, qarg‘a, cho‘chqa va maymun, signallar AbaBot ga yig‘iladi](assets/img/cover_4.webp)

**AI laboratoriyasi tushuntirish paneli · Pashsha maxsus son 4** — muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)

Ilon Mask asos solgan Neuralinkning cho‘chqa (2020) va maymun (2021) miyasiga chip qo‘ygan tajribasini, pashsha simlar xaritasi simulyatsiyasi, qarg‘a miya tadqiqoti, Tesla avtonom haydashi va YOLO, avtonom parvoz drone loyihasigacha **bitta quvur** (sezgi → kodlovchi → miya/model → dekoder → harakat) bo‘yicha qatorlab, o‘zingiz ishga tushirib ko‘radigan interaktiv o‘zbekcha tushuntirish. Doktor · yordamchi (Haru) · pashsha tadqiqotchisi · AbaBot olib boradi.

| Fayllar | Mazmun |
|---|---|
| [index.html](index.uz.html) | Mundarija — muqova, o‘rganish maqsadlari, bo‘limlarga havola |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.uz.html) | Asosiy qism (bitta HTML, o‘rnatmasdan ochiladi, taxminan 30 daqiqa) |
| [prompts/](prompts/) | Muqova va sahna rasmlarini yaratish ko‘rsatmasi (Genspark va b. ga to‘g‘ridan-to‘g‘ri nusxalang) |
| `assets/img/` | Olingan rasmlar qo‘yiladigan joy (bo‘sh bo‘lsa, sahifa zaxira muqovani ko‘rsatadi) |

## Til

Bu seriya koreys asl nusxasi va 6 ta tarjima tilida ko‘riladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchidan yoki pastki o‘ng 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi versiyaga o‘tadi. Tarjima manzilidan kirsangiz, o‘sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, shu tilda darhol ochiladi.
- Til fayli `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## Asosiy qism tuzilishi

| Bo‘lim | Mazmun | Mas’ul hayvon / misol |
|---|---|---|
| Nega avval hayvon miyasi | Xavfsizlik va dekodlash (fakt) + tezkor reaksiya beradigan namuna (talqin), besh qatorli quvur solishtirish jadvali | Hammasi |
| Hayvon miyasi paneli | To‘rt miyani aylantirish va signal oqimi bilan ko‘rish, kuchli qamrov ko‘rsatilgan neyron soni ustunlari (logarifmik shkala) | Pashsha · qarg‘a · cho‘chqa · maymun |
| Model xaritasi | Perseptron · ko‘p qatlamli perseptron · CNN/YOLO · dekoder · mustahkamlovchi o‘rganish · end-to-end | — |
| ① Perseptron | Yaqinlashsa sakraydigan eng kichik neyron tarmoq | Pashsha (aylantirish) |
| ② CNN va YOLO | Ishonch chegarasi, aniqlik va to‘liqlik | Qarg‘a (his qildirish, hukm kutilmoqda) |
| ③ Dekoder | Analog miya signali → raqamli ma’lumot → oyoq harakati bashorati | Cho‘chqa Gertruda (o‘qish) |
| ④ Mustahkamlovchi o‘rganish | Mukofot (banan smuti) va Q-o‘rganish pongi, RLHF bog‘lanishi | Maymun Pager (o‘rganish) |
| ⑤ end-to-end | Kameradan rulgacha bitta neyron tarmoq | Tesla FSD v12 (solishtirish) |
| Bellashuv | Barcha kanalni ishlatamizmi yoki tanlab ishlatamizmi — pashsha 80,0% va AbaBot 70,0% | Maymun pong dekoderi |
| ⑥ Amaliyot | O‘rgangan tanib olish + refleks + favqulodda qoida bilan avtonom parvoz drone, miya signali bilan exoskelet namunasi | Drone · robotlar |
| Tajriba natijalari kartalari | FlyWire, qarg‘a neyronlari, Gertruda, BrainEx, Pager, FSD v12 (natijaning faqat yo‘nalishi chizmada) | — |
| Amaliy qism A–F | Colab kodi, AI ko‘rsatmalari, atamalar, o‘xshatishlar, manbalar, o‘qituvchi maslahatlari | — |
| Bilimlar indeksi · to‘plam | Qidiruv · mini graf, ontologiya va bibliografiya ZIP (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS) | — |

## Qanday ko‘rish

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `(root)`. Shunda `index.html` birinchi sahifa bo‘ladi.
- **Kompyuterda:** omborni yuklab, `index.html` ni brauzerda oching. Havolalar ishlashi uchun fayllar bir papkada bo‘lishi kerak.

## Rasm qo‘yish

| Kalit | Fayllar | Ko‘rsatma | Holat |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | Tayyor (1600·960 WebP) |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | Tayyor (1600·960 WebP) |
| Sahna va kadrlar 5 ta | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | Kutilmoqda (sahifada joy bor) |

Muqova WebP 1600×900 (220 KB dan kam) bo‘lib yuqoridagi yo‘lga yuklansa, sahifa avtomatik almashtiradi. Rasm bo‘lmasa ham sahifa tayyor.

## Aniqlik belgisi

- Sariq muhr (**tushuntirish modeli · chizma · misol qiymatlar · taxminiy model**) bor rasmlar haqiqiy o‘lchov emas.
- Neuralink va Teslaning "fikrni o‘qish", "ongni ko‘chirish" kabi iboralari o‘sha paytda kompaniyalar e’lon qilgan **maqsad**, namoyish qilingan natija emas.
- Qarg‘a ong tadqiqoti neyron belgi ko‘rsatgan, talqin bahsli bo‘lgani uchun bellashuvda hukm chiqarilmagan.
- Tekshirish kerak bo‘lgan bandlar (Tesla rasmiy manbalari bilan solishtirish, maymun neyron soni asl maqola jadvali, chip joylashuvining asl ma’lumotlari) asosiy qismning to‘plam bo‘limidagi "Tekshirish kerak ro‘yxati"da.

## Seriya

- Pashsha maxsus son ①–③: [adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## Manbalar va belgilash

Asosiy manbalar: Dorkenwald va boshq. (2024) *Nature* · Olkowicz va boshq. (2016) *PNAS* · Stacho va boshq. (2020), Nieder va boshq. (2020) *Science* · Jelsing va boshq. (2006) *J. Exp. Biol.* · Vrselja va boshq. (2019) *Nature* · Herculano-Houzel va boshq. (2007) *PNAS* · Redmon va boshq. (2016) CVPR · Benabid va boshq. (2019) *The Lancet Neurology* · Hankyoreh · KT Enterprise · Dong-A Science · CNN · Tom's Guide xabarlari · Not a Tesla App reliz eslatmasi. To‘liq ro‘yxat asosiy qism pastki qismida va to‘plamda.

Neuralink, Tesla va Minecraft — tegishli kompaniyalarning savdo belgilari; bu ombor ularga aloqador emas. Gazeta fotosuratlari va maqola rasmlari ishlatilmagan, yangidan chizilgan. Shrift: IBM Plex Sans KR (Google Fonts, SIL Open Font License).

---

<a id="en"></a>

# Why did Neuralink implant chips in pig and monkey brains?

![Cover — four characters in a block field with fruit fly, crow, pig, and monkey, signals gathering into AbaBot](assets/img/cover_4.webp)

**AI Lab Explainer Dashboard · Fruit Fly Special 4** — by Ahn Sangsun (CEO, M-Robo Inc.)

An interactive English explainer that puts Neuralink's pig (2020) and monkey (2021) brain-chip experiments, the fruit fly wiring simulation, crow brain research, Tesla self-driving and YOLO, and autonomous drone design side by side as **one line of pipeline** (senses → encoder → brain/model → decoder → action), which you can run yourself. The Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot host.

| Files | Content |
|---|---|
| [index.html](index.en.html) | Contents — cover, learning goals, section links |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.en.html) | Main piece (single HTML, opens without install, about 30 minutes) |
| [prompts/](prompts/) | Prompts for cover and scene images (paste straight into Genspark, etc.) |
| `assets/img/` | Where to place the images (if empty, the page shows a placeholder cover) |

## Language

This series is available in the Korean original and six translated versions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: when you first open the Korean page, if your browser language is supported, it switches to that language version. Opening a translated address stays on it.
- Append `?lang=en` to the address to open that language directly.
- Language files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## Main piece structure

| Section | Content | Covered animal / case |
|---|---|---|
| Why animal brains first | Safety and decoding facts (fact) + a direct example of responding (interpretation), with a five-row pipeline comparison table | All |
| Animal brain dashboard | View four brains rotating and signal flow; bars show neuron counts with the covered range marked (log scale) | Fruit fly · crow · pig · monkey |
| Model map | Perceptron · multilayer perceptron · CNN/YOLO · decoder · reinforcement learning · end-to-end | — |
| ① Perceptron | The smallest neural network that jumps when something approaches | Fruit fly (running) |
| ② CNN and YOLO | Confidence threshold, precision and recall | Crow (feeling, verdict withheld) |
| ③ Decoder | Analog brain signal → digital data → leg movement prediction | Pig Gertrude (reading) |
| ④ Reinforcement learning | Rewards (banana smoothies), Q-learning Pong, RLHF connection | Monkey Pager (learning) |
| ⑤ end-to-end | One neural network from camera to steering | Tesla FSD v12 (comparison) |
| Showdown | Use all the channels or pick the good ones — fruit fly 80.0% vs AbaBot 70.0% | Monkey Pong decoder |
| ⑥ Applications | Autonomous drone from learned perception + reflexes + emergency rule; brain-signal exoskeleton case | Drone · robots |
| Experiment result cards | FlyWire, crow "saw it" neurons, Gertrude, BrainEx, Pager, FSD v12 (diagrams of the direction of results only) | — |
| Hands-on A–F | Colab code, AI prompts, terms, analogies, sources, educator tips | — |
| Knowledge index · bundle | Search and mini graph, ontology and bibliography ZIP (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS) | — |

## How to view

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `(root)`. Then `index.html` becomes the landing page.
- **On your computer:** download the repository and open `index.html` in a browser. Keep the files in the same folder so the links work.

## Adding images

| Key | Files | Prompt | Status |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | Done (1600·960 WebP) |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | Done (1600·960 WebP) |
| Scene and cut images, 5 | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | Pending (placeholder on the page) |

Put the cover as a WebP 1600×900 (220 KB or less) at the path above and the page switches to it automatically. The page is complete even without images.

## Accuracy labels

- Figures with the yellow stamp (**illustrative model · diagram · example values · rough model**) are not real measurements.
- Phrases like "reading thoughts" or "moving consciousness" from Neuralink and Tesla are **goals** the companies stated at the time, not demonstrated results.
- The crow consciousness study showed a neural marker, and the interpretation is still under debate, so the showdown does not give a verdict.
- Items needing confirmation (cross-checking Tesla's official material, the original paper table for monkey neuron counts, raw data on chip placement) are in the "Items to verify" list in the main piece's bundle section.

## Series

- Fruit Fly Special ①–③: [adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## Sources and attribution

Main sources: Dorkenwald et al. (2024) *Nature* · Olkowicz et al. (2016) *PNAS* · Stacho et al. (2020), Nieder et al. (2020) *Science* · Jelsing et al. (2006) *J. Exp. Biol.* · Vrselja et al. (2019) *Nature* · Herculano-Houzel et al. (2007) *PNAS* · Redmon et al. (2016) CVPR · Benabid et al. (2019) *The Lancet Neurology* · reports from Hankyoreh, KT Enterprise, Dong-A Science, CNN, and Tom's Guide · Not a Tesla App release notes. The full list is in the main piece's footer and bundle.

Neuralink, Tesla, and Minecraft are trademarks of their respective companies, and this repository is not affiliated with them. Article photos and paper figures are not used; everything is newly drawn. Font: IBM Plex Sans KR (Google Fonts, SIL Open Font License).

---

<a id="zh"></a>

# Neuralink为什么把芯片植入猪和猴子的大脑

![封面 — 方块原野上的四个角色与果蝇·乌鸦·猪·猴，信号汇集到算盘宝](assets/img/cover_4.webp)

**AI实验室解说仪表板 · 果蝇特别篇4** — 作者 Ahn Sangsun（M-Robo 公司 CEO）

这是一篇韩文交互解说：把伊隆·马斯克创办的Neuralink在猪（2020）、猴子（2021）大脑中植入芯片的实验，与果蝇连接图模拟、乌鸦大脑研究、特斯拉自动驾驶与YOLO，以及自主飞行无人机设计，用**一条管道**（感觉 → 编码器 → 大脑/模型 → 解码器 → 行动）并排放在一起，亲自运行。由博士、助手（Haru）、果蝇研究员、算盘宝主持。

| 文件 | 内容 |
|---|---|
| [index.html](index.zh.html) | 目录 — 封面、学习目标、章节导航 |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.zh.html) | 正文（单个HTML，无需安装即可打开，约30分钟） |
| [prompts/](prompts/) | 封面与场景插图生成指令（可直接粘贴到Genspark等工具） |
| `assets/img/` | 放置生成插图的位置（为空时页面以替代封面显示） |

## 语言

本系列提供韩文原版及6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框，或右下角的🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持语言，会切换到对应语言版。通过译文地址访问则直接打开。
- 在地址末尾加上`?lang=en`之类即可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## 正文结构

| 章节 | 内容 | 负责的动物 / 案例 |
|---|---|---|
| 为什么从动物大脑开始 | 安全与解码（事实）+ 立即反应的示例（解读），五行管道对比表 | 全部 |
| 动物大脑仪表板 | 用旋转与信号流查看四种大脑，以标出范围的神经元数量条形图（对数刻度） | 果蝇 · 乌鸦 · 猪 · 猴 |
| 模型地图 | 感知机 · 多层感知机 · CNN/YOLO · 解码器 · 强化学习 · 端到端 | — |
| ① 感知机 | 靠近就跳的最小神经网络 | 果蝇（运行） |
| ② CNN与YOLO | 置信度阈值、精确率与召回率 | 乌鸦（感受，判定保留） |
| ③ 解码器 | 模拟脑信号 → 数字数据 → 腿部动作预测 | 猪Gertrude（读取） |
| ④ 强化学习 | 奖励（香蕉奶昔）与Q-学习Pong、RLHF连接 | 猴子Pager（学习） |
| ⑤ end-to-end | 从摄像头到方向盘的一个神经网络 | 特斯拉FSD v12（对比） |
| 对决 | 全部通道用，还是挑着用？——果蝇80.0% vs 算盘宝70.0% | 猴子Pong解码器 |
| ⑥ 应用 | 学习的识别 + 反射 + 紧急规则构成的自主飞行无人机，以及脑信号外骨骼案例 | 无人机 · 机器人 |
| 实验结果卡片 | FlyWire、乌鸦“看见了”神经元、Gertrude、BrainEx、Pager、FSD v12（仅示意结果的方向） | — |
| 实践篇A~F | Colab代码、AI提示词、术语、比喻汇总、出处、教育者提示 | — |
| 知识索引 · 资料包 | 搜索·迷你图、本体·文献ZIP（JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS） | — |

## 如何查看

- **GitHub Pages：** Settings → Pages → Deploy from a branch → `main` / `(root)`。之后`index.html`即为首页。
- **本机：** 下载仓库后用浏览器打开`index.html`。文件需位于同一文件夹，链接才能正常工作。

## 插图放置

| 键 | 文件 | 指令 | 状态 |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | 完成（1600·960 WebP） |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | 完成（1600·960 WebP） |
| 场景·分镜 5张 | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | 待定（页面中仅有占位） |

封面请以WebP 1600×900（220 KB以下）放入上述路径，页面会自动替换。即使没有插图，页面也是完整的。

## 准确性标示

- 带黄色印章（**说明用模型 · 示意 · 示例值 · 概略模型**）的图并非实际测量值。
- Neuralink、特斯拉所说的“读取想法”“转移意识”等，是当时公司所述的**目标**，而非已演示的结果。
- 乌鸦意识研究显示了神经标志，但解释仍在讨论中，因此未作对决判定。
- 需要核实的项目（与特斯拉官方资料对照、猴子神经元数量的原论文表格、芯片位置的原始资料）见正文资料包部分的“需确认文献清单”。

## 系列

- 果蝇特别篇①~③：[adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## 出处与标注

主要出处：Dorkenwald等（2024）*Nature* · Olkowicz等（2016）*PNAS* · Stacho等（2020）、Nieder等（2020）*Science* · Jelsing等（2006）*J. Exp. Biol.* · Vrselja等（2019）*Nature* · Herculano-Houzel等（2007）*PNAS* · Redmon等（2016）CVPR · Benabid等（2019）*The Lancet Neurology* · 韩民族日报、KT Enterprise、东亚科学、CNN、Tom's Guide报道 · Not a Tesla App更新日志。完整列表见正文页脚与资料包。

Neuralink、特斯拉、Minecraft为各公司的商标，本仓库与这些公司无关。新闻照片与论文图未使用，而是重新绘制。字体：IBM Plex Sans KR（Google Fonts，SIL Open Font License）。

---

<a id="ja"></a>

# ニューラリンクはなぜブタとサルの脳にチップを入れたのか

![表紙 — ブロックの原っぱの四人のキャラクターと、ショウジョウバエ・カラス・ブタ・サル、信号がアバボットに集まる](assets/img/cover_4.webp)

**AI研究室解説ダッシュボード · ショウジョウバエ特別編 4** — 文 · Ahn Sangsun（株式会社M-Robo 代表）

イーロン・マスクが立ち上げたニューラリンクが、ブタ（2020）・サル（2021）の脳にチップを埋め込んだ実験を、ショウジョウバエの配線図シミュレーション、カラスの脳研究、テスラの自動運転・YOLO、そして自律飛行ドローンの設計まで **一本の線のパイプ**（感覚 → エンコーダ → 脳/モデル → デコーダ → 行動）で並べ、実際に動かして比べるインタラクティブな日本語解説です。博士 · 助手（ハル）· 初期ショウジョウバエ研究員 · アバボットが進行します。

| ファイル | 内容 |
|---|---|
| [index.html](index.ja.html) | 目次 — 表紙、学習目標、セクションへのショートカット |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.ja.html) | 本編（HTML一枚、インストール不要、約30分） |
| [prompts/](prompts/) | 表紙・場面の絵の生成指示文（Gensparkなどにそのまま貼り付け） |
| `assets/img/` | 受け取った絵を入れる場所（空なら、ページが代わりの表紙を描きます） |

## 言語

このシリーズは韓国語の原本と、外国語版6つで見られます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語であれば、その言語版へ移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## 本編の構成

| セクション | 内容 | 担当する動物 / 事例 |
|---|---|---|
| なぜ動物の脳からだったのか | 安全・解読（事実）＋すぐ反応する手本（解釈）、五行のパイプ比較表 | 全体 |
| 動物脳ダッシュボード | 四つの脳を回転・信号の流れで見る、対象範囲を示したニューロン数の棒グラフ（対数目盛り） | ショウジョウバエ · カラス · ブタ · サル |
| モデルマップ | パーセプトロン · 多層パーセプトロン · CNN/YOLO · デコーダ · 強化学習 · エンドツーエンド | — |
| ① パーセプトロン | 近づくと跳ぶ最小のニューラルネットワーク | ショウジョウバエ（回す） |
| ② CNNとYOLO | 確信度のしきい値、適合率・再現率 | カラス（感じる、判定保留） |
| ③ デコーダ | アナログの脳信号 → デジタルデータ → 脚の動きの予測 | ブタのゲルトルード（読む） |
| ④ 強化学習 | 報酬（バナナスムージー）とQラーニングのポン、RLHFのつながり | サルのパワー（学ばせる） |
| ⑤ end-to-end | カメラからハンドルまでニューラルネットワーク一つ | テスラ FSD v12（比較） |
| 対決 | チャンネルを全部使うか、選んで使うか — ショウジョウバエ80.0% vs アバボット70.0% | サルのポンのデコーダ |
| ⑥ 応用 | 学習した認識＋反射＋非常ルールで自律飛行ドローン、脳信号の外骨格の事例 | ドローン · ロボット |
| 実験結果カード | FlyWire、カラスの「見た」ニューロン、ゲルトルード、BrainEx、パワー、FSD v12（結果の方向だけを写した図） | — |
| 実習編 A〜F | Colabコード、AIプロンプト、用語、たとえのまとめ、出典、教育者のヒント | — |
| 知識索引 · パック | 検索・ミニグラフ、オントロジー・書誌ZIP（JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS） | — |

## 見方

- **GitHub Pages：** Settings → Pages → Deploy from a branch → `main` / `(root)`。すると `index.html` が最初の画面になります。
- **自分のパソコン：** リポジトリをダウンロードし、`index.html` をブラウザで開きます。ファイルは同じフォルダに置いておく必要があります。

## 絵の入れ方

| キー | ファイル | 指示文 | 状態 |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | 完了（1600·960 WebP） |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | 完了（1600·960 WebP） |
| 場面・コマ 5枚 | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | 待機（ページに場所だけあります） |

表紙はWebP 1600×900（220 KB以下）で上のパスに置くと、ページが自動で差し替えます。絵がなくてもページは完成した状態です。

## 正確性の表示

- 黄色のスタンプ（**説明用モデル · 図式 · 例示値 · 概略モデル**）が付いた図は、実際の測定値ではありません。
- ニューラリンク・テスラの「思考を読む」「意識を移す」などの言葉は、当時の会社が明かした**目標**であり、実証された結果ではありません。
- カラスの意識研究は神経指標を示したもので、解釈は議論中のため、対決の判定はしていません。
- 確認が必要な項目（テスラ公式資料との照合、サルのニューロン数の原論文の表、チップの位置の一次資料）は、本編のパックのセクションの「要確認リスト」にあります。

## シリーズ

- ショウジョウバエ特別編 ①〜③：[adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## 出典と表記

主な出典：Dorkenwald ら（2024）*Nature* · Olkowicz ら（2016）*PNAS* · Stacho ら（2020）、Nieder ら（2020）*Science* · Jelsing ら（2006）*J. Exp. Biol.* · Vrselja ら（2019）*Nature* · Herculano-Houzel ら（2007）*PNAS* · Redmon ら（2016）CVPR · Benabid ら（2019）*The Lancet Neurology* · ハンギョレ · KT Enterprise · 東亜サイエンス · CNN · Tom's Guideの報道 · Not a Tesla Appのリリースノート。全リストは本編のフッターとパックにあります。

ニューラリンク・テスラ・マインクラフトは各社の商標であり、このリポジトリはそれらの会社とは関係ありません。記事の写真や論文の図は使わず、新しく描きました。フォント：IBM Plex Sans KR（Google Fonts、SIL Open Font License）。

---

<a id="uz"></a>

# Nima uchun Neyralink cho'chqa va maymun miyasiga chip o'rnatdi

![Muqova — blok dalasida to‘rt personaj, pashsha, qarg‘a, cho‘chqa va maymun, signallar AbaBot ga yig‘iladi](assets/img/cover_4.webp)

**AI laboratoriyasi tushuntirish paneli · Pashsha maxsus son 4** — muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)

Ilon Mask asos solgan Neuralinkning cho‘chqa (2020) va maymun (2021) miyasiga chip qo‘ygan tajribasini, pashsha simlar xaritasi simulyatsiyasi, qarg‘a miya tadqiqoti, Tesla avtonom haydashi va YOLO, avtonom parvoz drone loyihasigacha **bitta quvur** (sezgi → kodlovchi → miya/model → dekoder → harakat) bo‘yicha qatorlab, o‘zingiz ishga tushirib ko‘radigan interaktiv o‘zbekcha tushuntirish. Doktor · yordamchi (Haru) · pashsha tadqiqotchisi · AbaBot olib boradi.

| Fayllar | Mazmun |
|---|---|
| [index.html](index.uz.html) | Mundarija — muqova, o‘rganish maqsadlari, bo‘limlarga havola |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.uz.html) | Asosiy qism (bitta HTML, o‘rnatmasdan ochiladi, taxminan 30 daqiqa) |
| [prompts/](prompts/) | Muqova va sahna rasmlarini yaratish ko‘rsatmasi (Genspark va b. ga to‘g‘ridan-to‘g‘ri nusxalang) |
| `assets/img/` | Olingan rasmlar qo‘yiladigan joy (bo‘sh bo‘lsa, sahifa zaxira muqovani ko‘rsatadi) |

## Til

Bu seriya koreys asl nusxasi va 6 ta tarjima tilida ko‘riladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchidan yoki pastki o‘ng 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi versiyaga o‘tadi. Tarjima manzilidan kirsangiz, o‘sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, shu tilda darhol ochiladi.
- Til fayli `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## Asosiy qism tuzilishi

| Bo‘lim | Mazmun | Mas’ul hayvon / misol |
|---|---|---|
| Nega avval hayvon miyasi | Xavfsizlik va dekodlash (fakt) + tezkor reaksiya beradigan namuna (talqin), besh qatorli quvur solishtirish jadvali | Hammasi |
| Hayvon miyasi paneli | To‘rt miyani aylantirish va signal oqimi bilan ko‘rish, kuchli qamrov ko‘rsatilgan neyron soni ustunlari (logarifmik shkala) | Pashsha · qarg‘a · cho‘chqa · maymun |
| Model xaritasi | Perseptron · ko‘p qatlamli perseptron · CNN/YOLO · dekoder · mustahkamlovchi o‘rganish · end-to-end | — |
| ① Perseptron | Yaqinlashsa sakraydigan eng kichik neyron tarmoq | Pashsha (aylantirish) |
| ② CNN va YOLO | Ishonch chegarasi, aniqlik va to‘liqlik | Qarg‘a (his qildirish, hukm kutilmoqda) |
| ③ Dekoder | Analog miya signali → raqamli ma’lumot → oyoq harakati bashorati | Cho‘chqa Gertruda (o‘qish) |
| ④ Mustahkamlovchi o‘rganish | Mukofot (banan smuti) va Q-o‘rganish pongi, RLHF bog‘lanishi | Maymun Pager (o‘rganish) |
| ⑤ end-to-end | Kameradan rulgacha bitta neyron tarmoq | Tesla FSD v12 (solishtirish) |
| Bellashuv | Barcha kanalni ishlatamizmi yoki tanlab ishlatamizmi — pashsha 80,0% va AbaBot 70,0% | Maymun pong dekoderi |
| ⑥ Amaliyot | O‘rgangan tanib olish + refleks + favqulodda qoida bilan avtonom parvoz drone, miya signali bilan exoskelet namunasi | Drone · robotlar |
| Tajriba natijalari kartalari | FlyWire, qarg‘a neyronlari, Gertruda, BrainEx, Pager, FSD v12 (natijaning faqat yo‘nalishi chizmada) | — |
| Amaliy qism A–F | Colab kodi, AI ko‘rsatmalari, atamalar, o‘xshatishlar, manbalar, o‘qituvchi maslahatlari | — |
| Bilimlar indeksi · to‘plam | Qidiruv · mini graf, ontologiya va bibliografiya ZIP (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS) | — |

## Qanday ko‘rish

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `(root)`. Shunda `index.html` birinchi sahifa bo‘ladi.
- **Kompyuterda:** omborni yuklab, `index.html` ni brauzerda oching. Havolalar ishlashi uchun fayllar bir papkada bo‘lishi kerak.

## Rasm qo‘yish

| Kalit | Fayllar | Ko‘rsatma | Holat |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | Tayyor (1600·960 WebP) |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | Tayyor (1600·960 WebP) |
| Sahna va kadrlar 5 ta | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | Kutilmoqda (sahifada joy bor) |

Muqova WebP 1600×900 (220 KB dan kam) bo‘lib yuqoridagi yo‘lga yuklansa, sahifa avtomatik almashtiradi. Rasm bo‘lmasa ham sahifa tayyor.

## Aniqlik belgisi

- Sariq muhr (**tushuntirish modeli · chizma · misol qiymatlar · taxminiy model**) bor rasmlar haqiqiy o‘lchov emas.
- Neuralink va Teslaning "fikrni o‘qish", "ongni ko‘chirish" kabi iboralari o‘sha paytda kompaniyalar e’lon qilgan **maqsad**, namoyish qilingan natija emas.
- Qarg‘a ong tadqiqoti neyron belgi ko‘rsatgan, talqin bahsli bo‘lgani uchun bellashuvda hukm chiqarilmagan.
- Tekshirish kerak bo‘lgan bandlar (Tesla rasmiy manbalari bilan solishtirish, maymun neyron soni asl maqola jadvali, chip joylashuvining asl ma’lumotlari) asosiy qismning to‘plam bo‘limidagi "Tekshirish kerak ro‘yxati"da.

## Seriya

- Pashsha maxsus son ①–③: [adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## Manbalar va belgilash

Asosiy manbalar: Dorkenwald va boshq. (2024) *Nature* · Olkowicz va boshq. (2016) *PNAS* · Stacho va boshq. (2020), Nieder va boshq. (2020) *Science* · Jelsing va boshq. (2006) *J. Exp. Biol.* · Vrselja va boshq. (2019) *Nature* · Herculano-Houzel va boshq. (2007) *PNAS* · Redmon va boshq. (2016) CVPR · Benabid va boshq. (2019) *The Lancet Neurology* · Hankyoreh · KT Enterprise · Dong-A Science · CNN · Tom's Guide xabarlari · Not a Tesla App reliz eslatmasi. To‘liq ro‘yxat asosiy qism pastki qismida va to‘plamda.

Neuralink, Tesla va Minecraft — tegishli kompaniyalarning savdo belgilari; bu ombor ularga aloqador emas. Gazeta fotosuratlari va maqola rasmlari ishlatilmagan, yangidan chizilgan. Shrift: IBM Plex Sans KR (Google Fonts, SIL Open Font License).

---

<a id="ru"></a>

# Зачем Neuralink ставил чипы в мозг свиньи и обезьяны

![Обложка — четыре персонажа на блочном поле, дрозофила, ворона, свинья и обезьяна, сигналы сходятся к АбаБоту](assets/img/cover_4.webp)

**Панель пояснений AI-лаборатории · Специальный выпуск о дрозофиле 4** — текст · Ahn Sangsun (генеральный директор M-Robo)

Интерактивное пояснение на корейском: эксперименты Neuralink (свинья в 2020, обезьяна в 2021) с чипами в мозгу, симуляция схемы мозга дрозофилы, исследование мозга вороны, автопилот Tesla и YOLO и проект дрона-автопилота — всё в **одной линии** (ощущение → кодировщик → мозг/модель → декодер → действие), которую можно запускать прямо на странице. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот.

| Файлы | Содержание |
|---|---|
| [index.html](index.ru.html) | Оглавление — обложка, цели обучения, переходы по разделам |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.ru.html) | Основная часть (один HTML, открывается без установки, около 30 минут) |
| [prompts/](prompts/) | Промпты для создания обложки и сцен (вставить в Genspark и др.) |
| `assets/img/` | Куда класть готовые картинки (если пусто, страница покажет запасную обложку) |

## Язык

Серия доступна на корейском оригинале и на шести языках.

- Как выбрать: в верхнем меню выберите язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматически: при первом открытии корейской страницы, если язык браузера поддерживается, страница перейдёт на переводную версию. Если открыт адрес переводной версии, она откроется сразу.
- Чтобы открыть сразу на нужном языке, добавьте в конец адреса `?lang=en` (или другой код).
- Файлы переводов имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## Структура основной части

| Раздел | Содержание | Животное / пример |
|---|---|---|
| Почему сначала мозг животных | Факты о безопасности и декодировании (факты) + пример, который сразу реагирует (интерпретация), таблица сравнения конвейеров в пять строк | Всё |
| Панель мозгов животных | Четыре мозга с поворотом и потоком сигналов, столбцы числа нейронов в охвате (логарифмическая шкала) | Дрозофила · ворона · свинья · обезьяна |
| Карта моделей | Перцептрон · многослойный перцептрон · CNN/YOLO · декодер · обучение с подкреплением · сквозная структура | — |
| ① Перцептрон | Простейшая нейросеть, которая прыгает, если приближается | Дрозофила (запуск) |
| ② CNN и YOLO | Порог уверенности, точность и полнота | Ворона (ощущение, решение отложено) |
| ③ Декодер | Аналоговый мозговой сигнал → цифровые данные → предсказание движения ноги | Свинья Гертруда (чтение) |
| ④ Обучение с подкреплением | Награда (банановый смузи), Q-обучение Pong и связь с RLHF | Обезьяна Фазер (обучение) |
| ⑤ end-to-end | Одна нейросеть от камеры до руля | Tesla FSD v12 (сравнение) |
| Поединок | Использовать все каналы или выбирать лучшие — дрозофила 80,0% против АбаБота 70,0% | Декодер для Pong у обезьяны |
| ⑥ Применение | Обученное распознавание + рефлексы + аварийные правила для автономного дрона, пример экзоскелета с сигналами мозга | Дрон · робот |
| Карточки экспериментов | FlyWire, нейрон «видел» у вороны, Гертруда, BrainEx, PhaseR, FSD v12 (схематично, только направление результатов) | — |
| Практикумы A–F | Код Colab, промпты для ИИ, термины, коллекция аналогий, источники, советы преподавателю | — |
| Указатель знаний · пакет | Поиск и мини-граф, онтология и библиография ZIP (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS) | — |

## Как пользоваться

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `(root)`. После этого `index.html` станет первой страницей.
- **На компьютере:** скачайте репозиторий и откройте `index.html` в браузере. Файлы должны оставаться в одной папке, чтобы ссылки работали.

## Куда класть картинки

| Ключ | Файлы | Промпт | Статус |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | Готово (1600·960 WebP) |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | Готово (1600·960 WebP) |
| Сцены и кадры, 5 изображений | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | Ожидает (место на странице уже есть) |

Обложку сохраните как WebP 1600×900 (не более 220 КБ) по указанному пути, и страница подменит её автоматически. Без картинок страница всё равно полностью работает.

## Пометки о точности

- Рисунки с жёлтым штампом (**учебная модель · схема · примерные значения · грубая модель**) не являются реальными измерениями.
- Выражения вроде «читать мысли» и «переносить сознание» у Neuralink и Tesla — это **цели**, которые заявляли компании, а не продемонстрированные результаты.
- Исследование сознания у вороны показало нейронный маркер, но интерпретация ещё обсуждается, поэтому вердикта в поединке нет.
- Пункты, требующие проверки (сверка с официальными данными Tesla, таблица из исходной статьи о числе нейронов обезьяны, исходные данные о положении чипа), перечислены в разделе «Пакет» основной части.

## Серия

- Специальный выпуск о дрозофиле ①–③: [adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## Источники и ссылки

Основные источники: Dorkenwald и др. (2024) *Nature* · Olkowicz и др. (2016) *PNAS* · Stacho и др. (2020), Nieder и др. (2020) *Science* · Jelsing и др. (2006) *J. Exp. Biol.* · Vrselja и др. (2019) *Nature* · Herculano-Houzel и др. (2007) *PNAS* · Redmon и др. (2016) CVPR · Benabid и др. (2019) *The Lancet Neurology* · репортажи Hankyoreh, KT Enterprise, Dong-A Science, CNN, Tom's Guide · примечания к релизу Not a Tesla App. Полный список — внизу основной части и в пакете.

Neuralink, Tesla и Minecraft — торговые марки соответствующих компаний; этот репозиторий с ними не связан. Фото из статей и рисунки из публикаций не используются, все изображения нарисованы заново. Шрифт: IBM Plex Sans KR (Google Fonts, SIL Open Font License).

---

<a id="vi"></a>

# Vì sao Neuralink cấy chip vào não lợn và khỉ

![Bìa — bốn nhân vật trên cánh đồng khối, ruồi giấm, quạ, lợn và khỉ, tín hiệu hội tụ về AbaBot](assets/img/cover_4.webp)

**Bảng giải thích Phòng thí nghiệm AI · Đặc biệt Ruồi giấm 4** — Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

Đây là phần giải thích tương tác tiếng Hàn, đặt thí nghiệm chip Neuralink của Elon Musk trên não lợn (2020) và khỉ (2021), mô phỏng dây nối não ruồi giấm, nghiên cứu não quạ, lái tự động Tesla và YOLO, cho đến thiết kế máy bay không người lái tự hành lên **một dòng đường ống** (cảm biến → bộ mã hóa → não/mô hình → bộ giải mã → hành động) và tự chạy thử. Tiến sĩ · trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt.

| Tệp | Nội dung |
|---|---|
| [index.html](index.vi.html) | Mục lục — bìa, mục tiêu học, đường tắt tới các mục |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.vi.html) | Phần chính (một HTML, mở không cần cài đặt, khoảng 30 phút) |
| [prompts/](prompts/) | Chỉ dẫn tạo ảnh bìa và cảnh (dán nguyên văn vào Genspark v.v.) |
| `assets/img/` | Nơi đặt ảnh tạo ra (nếu trống, trang sẽ dùng ảnh bìa thay thế) |

## Ngôn ngữ

Loạt bài này có bản tiếng Hàn gốc và sáu bản ngôn ngữ khác.

- Cách chọn: chọn ở hộp 🌐 ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở ngay.
- Thêm vào cuối địa chỉ kiểu `?lang=en` để mở ngay bằng ngôn ngữ đó.
- Tên file bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc phần chính

| Mục | Nội dung | Động vật / trường hợp đảm nhiệm |
|---|---|---|
| Vì sao bắt đầu từ não động vật | Hai sự kiện an toàn và giải mã (sự thật) + một ví dụ phản ứng ngay (diễn giải), bảng so sánh đường ống năm dòng | Tất cả |
| Bảng điều khiển não động vật | Xem bốn bộ não xoay và dòng tín hiệu, thanh số nơ-ron theo thang log có làm rõ phạm vi ước tính | Ruồi giấm · quạ · lợn · khỉ |
| Bản đồ mô hình | Perceptron · perceptron đa lớp · CNN/YOLO · bộ giải mã · học tăng cường · end-to-end | — |
| ① Perceptron | Mạng nơ-ron nhỏ nhất nhảy khi thấy đến gần | Ruồi giấm (chạy) |
| ② CNN và YOLO | Ngưỡng độ tin cậy, độ chính xác và độ phủ | Quạ (cảm nhận, hoãn phán quyết) |
| ③ Bộ giải mã | Tín hiệu não tương tự → dữ liệu số → dự đoán chuyển động chân | Lợn Gertrude (đọc) |
| ④ Học tăng cường | Phần thưởng (sinh tố chuối), Pong Q-learning và kết nối RLHF | Khỉ Pager (học) |
| ⑤ end-to-end | Một mạng nơ-ron từ camera đến vô lăng | Tesla FSD v12 (so sánh) |
| Đối đầu | Dùng hết kênh hay chọn lọc kênh — Ruồi giấm 80,0% so với AbaBot 70,0% | Bộ giải mã Pong của khỉ |
| ⑥ Ứng dụng | Máy bay không người lái tự hành bằng nhận diện đã học + phản xạ + quy tắc khẩn cấp, ví dụ ngoại khung điều khiển bằng tín hiệu não | Máy bay không người lái · robot |
| Thẻ kết quả thí nghiệm | FlyWire, nơ-ron quạ báo "thấy", Gertrude, BrainEx, Pager, FSD v12 (sơ đồ chỉ hướng kết quả) | — |
| Bài thực hành A~F | Mã Colab, prompt AI, thuật ngữ, bộ ví von, nguồn, mẹo cho giáo viên | — |
| Chỉ mục tri thức · gói | Tìm kiếm · đồ thị mini, ZIP ontology và thư mục (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS) | — |

## Cách xem

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `(root)`. Khi đó `index.html` sẽ là trang đầu.
- **Trên máy tính:** tải kho về rồi mở `index.html` bằng trình duyệt. Các file phải nằm cùng thư mục để liên kết hoạt động.

## Đặt ảnh

| Khóa | Tệp | Chỉ dẫn | Trạng thái |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | Hoàn thành (WebP 1600·960) |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | Hoàn thành (WebP 1600·960) |
| 5 ảnh cảnh · cắt | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | Đang chờ (chỉ có chỗ trống trên trang) |

Ảnh bìa là WebP 1600×900 (dưới 220 KB), đặt vào đường dẫn trên thì trang tự thay. Không có ảnh thì trang vẫn hoàn chỉnh.

## Ký hiệu độ chính xác

- Hình có dấu vàng (**mô hình minh họa · sơ đồ · giá trị ví dụ · mô hình phỏng chừng**) không phải là số đo thật.
- Các cụm như "đọc suy nghĩ", "chuyển ý thức" của Neuralink và Tesla là **mục tiêu** công ty nêu khi đó, không phải kết quả đã được trình diễn.
- Nghiên cứu ý thức của quạ cho thấy dấu hiệu thần kinh và cách diễn giải vẫn đang bàn luận, nên không đưa ra phán quyết thắng thua.
- Các mục cần xác nhận (đối chiếu tài liệu chính thức của Tesla, bảng số nơ-ron khỉ trong bài gốc, dữ liệu gốc vị trí chip) có trong "Danh sách cần kiểm tra" ở mục gói của phần chính.

## Loạt bài

- Đặc biệt Ruồi giấm ①~③: [adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## Nguồn và cách ghi

Nguồn chính: Dorkenwald và cộng sự (2024) *Nature* · Olkowicz và cộng sự (2016) *PNAS* · Stacho và cộng sự (2020), Nieder và cộng sự (2020) *Science* · Jelsing và cộng sự (2006) *J. Exp. Biol.* · Vrselja và cộng sự (2019) *Nature* · Herculano-Houzel và cộng sự (2007) *PNAS* · Redmon và cộng sự (2016) CVPR · Benabid và cộng sự (2019) *The Lancet Neurology* · Báo chí Hankyoreh · KT Enterprise · Dong-A Science · CNN · Tom's Guide · Ghi chú phát hành Not a Tesla App. Danh sách đầy đủ nằm ở chân trang phần chính và gói.

Neuralink, Tesla và Minecraft là thương hiệu của từng công ty; kho này không liên quan đến các công ty đó. Ảnh báo chí và hình trong bài báo không được dùng, mà vẽ mới. Phông chữ: IBM Plex Sans KR (Google Fonts, SIL Open Font License).

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Зачем Neuralink ставил чипы в мозг свиньи и обезьяны

![Обложка — четыре персонажа на блочном поле, дрозофила, ворона, свинья и обезьяна, сигналы сходятся к АбаБоту](assets/img/cover_4.webp)

**Панель пояснений AI-лаборатории · Специальный выпуск о дрозофиле 4** — текст · Ahn Sangsun (генеральный директор M-Robo)

Интерактивное пояснение на корейском: эксперименты Neuralink (свинья в 2020, обезьяна в 2021) с чипами в мозгу, симуляция схемы мозга дрозофилы, исследование мозга вороны, автопилот Tesla и YOLO и проект дрона-автопилота — всё в **одной линии** (ощущение → кодировщик → мозг/модель → декодер → действие), которую можно запускать прямо на странице. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот.

| Файлы | Содержание |
|---|---|
| [index.html](index.ru.html) | Оглавление — обложка, цели обучения, переходы по разделам |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.ru.html) | Основная часть (один HTML, открывается без установки, около 30 минут) |
| [prompts/](prompts/) | Промпты для создания обложки и сцен (вставить в Genspark и др.) |
| `assets/img/` | Куда класть готовые картинки (если пусто, страница покажет запасную обложку) |

## Язык

Серия доступна на корейском оригинале и на шести языках.

- Как выбрать: в верхнем меню выберите язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматически: при первом открытии корейской страницы, если язык браузера поддерживается, страница перейдёт на переводную версию. Если открыт адрес переводной версии, она откроется сразу.
- Чтобы открыть сразу на нужном языке, добавьте в конец адреса `?lang=en` (или другой код).
- Файлы переводов имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## Структура основной части

| Раздел | Содержание | Животное / пример |
|---|---|---|
| Почему сначала мозг животных | Факты о безопасности и декодировании (факты) + пример, который сразу реагирует (интерпретация), таблица сравнения конвейеров в пять строк | Всё |
| Панель мозгов животных | Четыре мозга с поворотом и потоком сигналов, столбцы числа нейронов в охвате (логарифмическая шкала) | Дрозофила · ворона · свинья · обезьяна |
| Карта моделей | Перцептрон · многослойный перцептрон · CNN/YOLO · декодер · обучение с подкреплением · сквозная структура | — |
| ① Перцептрон | Простейшая нейросеть, которая прыгает, если приближается | Дрозофила (запуск) |
| ② CNN и YOLO | Порог уверенности, точность и полнота | Ворона (ощущение, решение отложено) |
| ③ Декодер | Аналоговый мозговой сигнал → цифровые данные → предсказание движения ноги | Свинья Гертруда (чтение) |
| ④ Обучение с подкреплением | Награда (банановый смузи), Q-обучение Pong и связь с RLHF | Обезьяна Фазер (обучение) |
| ⑤ end-to-end | Одна нейросеть от камеры до руля | Tesla FSD v12 (сравнение) |
| Поединок | Использовать все каналы или выбирать лучшие — дрозофила 80,0% против АбаБота 70,0% | Декодер для Pong у обезьяны |
| ⑥ Применение | Обученное распознавание + рефлексы + аварийные правила для автономного дрона, пример экзоскелета с сигналами мозга | Дрон · робот |
| Карточки экспериментов | FlyWire, нейрон «видел» у вороны, Гертруда, BrainEx, PhaseR, FSD v12 (схематично, только направление результатов) | — |
| Практикумы A–F | Код Colab, промпты для ИИ, термины, коллекция аналогий, источники, советы преподавателю | — |
| Указатель знаний · пакет | Поиск и мини-граф, онтология и библиография ZIP (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS) | — |

## Как пользоваться

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `(root)`. После этого `index.html` станет первой страницей.
- **На компьютере:** скачайте репозиторий и откройте `index.html` в браузере. Файлы должны оставаться в одной папке, чтобы ссылки работали.

## Куда класть картинки

| Ключ | Файлы | Промпт | Статус |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | Готово (1600·960 WebP) |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | Готово (1600·960 WebP) |
| Сцены и кадры, 5 изображений | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | Ожидает (место на странице уже есть) |

Обложку сохраните как WebP 1600×900 (не более 220 КБ) по указанному пути, и страница подменит её автоматически. Без картинок страница всё равно полностью работает.

## Пометки о точности

- Рисунки с жёлтым штампом (**учебная модель · схема · примерные значения · грубая модель**) не являются реальными измерениями.
- Выражения вроде «читать мысли» и «переносить сознание» у Neuralink и Tesla — это **цели**, которые заявляли компании, а не продемонстрированные результаты.
- Исследование сознания у вороны показало нейронный маркер, но интерпретация ещё обсуждается, поэтому вердикта в поединке нет.
- Пункты, требующие проверки (сверка с официальными данными Tesla, таблица из исходной статьи о числе нейронов обезьяны, исходные данные о положении чипа), перечислены в разделе «Пакет» основной части.

## Серия

- Специальный выпуск о дрозофиле ①–③: [adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## Источники и ссылки

Основные источники: Dorkenwald и др. (2024) *Nature* · Olkowicz и др. (2016) *PNAS* · Stacho и др. (2020), Nieder и др. (2020) *Science* · Jelsing и др. (2006) *J. Exp. Biol.* · Vrselja и др. (2019) *Nature* · Herculano-Houzel и др. (2007) *PNAS* · Redmon и др. (2016) CVPR · Benabid и др. (2019) *The Lancet Neurology* · репортажи Hankyoreh, KT Enterprise, Dong-A Science, CNN, Tom's Guide · примечания к релизу Not a Tesla App. Полный список — внизу основной части и в пакете.

Neuralink, Tesla и Minecraft — торговые марки соответствующих компаний; этот репозиторий с ними не связан. Фото из статей и рисунки из публикаций не используются, все изображения нарисованы заново. Шрифт: IBM Plex Sans KR (Google Fonts, SIL Open Font License).

---

<a id="en"></a>

# Why did Neuralink implant chips in pig and monkey brains?

![Cover — four characters in a block field with fruit fly, crow, pig, and monkey, signals gathering into AbaBot](assets/img/cover_4.webp)

**AI Lab Explainer Dashboard · Fruit Fly Special 4** — by Ahn Sangsun (CEO, M-Robo Inc.)

An interactive English explainer that puts Neuralink's pig (2020) and monkey (2021) brain-chip experiments, the fruit fly wiring simulation, crow brain research, Tesla self-driving and YOLO, and autonomous drone design side by side as **one line of pipeline** (senses → encoder → brain/model → decoder → action), which you can run yourself. The Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot host.

| Files | Content |
|---|---|
| [index.html](index.en.html) | Contents — cover, learning goals, section links |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.en.html) | Main piece (single HTML, opens without install, about 30 minutes) |
| [prompts/](prompts/) | Prompts for cover and scene images (paste straight into Genspark, etc.) |
| `assets/img/` | Where to place the images (if empty, the page shows a placeholder cover) |

## Language

This series is available in the Korean original and six translated versions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: when you first open the Korean page, if your browser language is supported, it switches to that language version. Opening a translated address stays on it.
- Append `?lang=en` to the address to open that language directly.
- Language files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## Main piece structure

| Section | Content | Covered animal / case |
|---|---|---|
| Why animal brains first | Safety and decoding facts (fact) + a direct example of responding (interpretation), with a five-row pipeline comparison table | All |
| Animal brain dashboard | View four brains rotating and signal flow; bars show neuron counts with the covered range marked (log scale) | Fruit fly · crow · pig · monkey |
| Model map | Perceptron · multilayer perceptron · CNN/YOLO · decoder · reinforcement learning · end-to-end | — |
| ① Perceptron | The smallest neural network that jumps when something approaches | Fruit fly (running) |
| ② CNN and YOLO | Confidence threshold, precision and recall | Crow (feeling, verdict withheld) |
| ③ Decoder | Analog brain signal → digital data → leg movement prediction | Pig Gertrude (reading) |
| ④ Reinforcement learning | Rewards (banana smoothies), Q-learning Pong, RLHF connection | Monkey Pager (learning) |
| ⑤ end-to-end | One neural network from camera to steering | Tesla FSD v12 (comparison) |
| Showdown | Use all the channels or pick the good ones — fruit fly 80.0% vs AbaBot 70.0% | Monkey Pong decoder |
| ⑥ Applications | Autonomous drone from learned perception + reflexes + emergency rule; brain-signal exoskeleton case | Drone · robots |
| Experiment result cards | FlyWire, crow "saw it" neurons, Gertrude, BrainEx, Pager, FSD v12 (diagrams of the direction of results only) | — |
| Hands-on A–F | Colab code, AI prompts, terms, analogies, sources, educator tips | — |
| Knowledge index · bundle | Search and mini graph, ontology and bibliography ZIP (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS) | — |

## How to view

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `(root)`. Then `index.html` becomes the landing page.
- **On your computer:** download the repository and open `index.html` in a browser. Keep the files in the same folder so the links work.

## Adding images

| Key | Files | Prompt | Status |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | Done (1600·960 WebP) |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | Done (1600·960 WebP) |
| Scene and cut images, 5 | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | Pending (placeholder on the page) |

Put the cover as a WebP 1600×900 (220 KB or less) at the path above and the page switches to it automatically. The page is complete even without images.

## Accuracy labels

- Figures with the yellow stamp (**illustrative model · diagram · example values · rough model**) are not real measurements.
- Phrases like "reading thoughts" or "moving consciousness" from Neuralink and Tesla are **goals** the companies stated at the time, not demonstrated results.
- The crow consciousness study showed a neural marker, and the interpretation is still under debate, so the showdown does not give a verdict.
- Items needing confirmation (cross-checking Tesla's official material, the original paper table for monkey neuron counts, raw data on chip placement) are in the "Items to verify" list in the main piece's bundle section.

## Series

- Fruit Fly Special ①–③: [adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## Sources and attribution

Main sources: Dorkenwald et al. (2024) *Nature* · Olkowicz et al. (2016) *PNAS* · Stacho et al. (2020), Nieder et al. (2020) *Science* · Jelsing et al. (2006) *J. Exp. Biol.* · Vrselja et al. (2019) *Nature* · Herculano-Houzel et al. (2007) *PNAS* · Redmon et al. (2016) CVPR · Benabid et al. (2019) *The Lancet Neurology* · reports from Hankyoreh, KT Enterprise, Dong-A Science, CNN, and Tom's Guide · Not a Tesla App release notes. The full list is in the main piece's footer and bundle.

Neuralink, Tesla, and Minecraft are trademarks of their respective companies, and this repository is not affiliated with them. Article photos and paper figures are not used; everything is newly drawn. Font: IBM Plex Sans KR (Google Fonts, SIL Open Font License).

---

<a id="zh"></a>

# Neuralink为什么把芯片植入猪和猴子的大脑

![封面 — 方块原野上的四个角色与果蝇·乌鸦·猪·猴，信号汇集到算盘宝](assets/img/cover_4.webp)

**AI实验室解说仪表板 · 果蝇特别篇4** — 作者 Ahn Sangsun（M-Robo 公司 CEO）

这是一篇韩文交互解说：把伊隆·马斯克创办的Neuralink在猪（2020）、猴子（2021）大脑中植入芯片的实验，与果蝇连接图模拟、乌鸦大脑研究、特斯拉自动驾驶与YOLO，以及自主飞行无人机设计，用**一条管道**（感觉 → 编码器 → 大脑/模型 → 解码器 → 行动）并排放在一起，亲自运行。由博士、助手（Haru）、果蝇研究员、算盘宝主持。

| 文件 | 内容 |
|---|---|
| [index.html](index.zh.html) | 目录 — 封面、学习目标、章节导航 |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.zh.html) | 正文（单个HTML，无需安装即可打开，约30分钟） |
| [prompts/](prompts/) | 封面与场景插图生成指令（可直接粘贴到Genspark等工具） |
| `assets/img/` | 放置生成插图的位置（为空时页面以替代封面显示） |

## 语言

本系列提供韩文原版及6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框，或右下角的🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持语言，会切换到对应语言版。通过译文地址访问则直接打开。
- 在地址末尾加上`?lang=en`之类即可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## 正文结构

| 章节 | 内容 | 负责的动物 / 案例 |
|---|---|---|
| 为什么从动物大脑开始 | 安全与解码（事实）+ 立即反应的示例（解读），五行管道对比表 | 全部 |
| 动物大脑仪表板 | 用旋转与信号流查看四种大脑，以标出范围的神经元数量条形图（对数刻度） | 果蝇 · 乌鸦 · 猪 · 猴 |
| 模型地图 | 感知机 · 多层感知机 · CNN/YOLO · 解码器 · 强化学习 · 端到端 | — |
| ① 感知机 | 靠近就跳的最小神经网络 | 果蝇（运行） |
| ② CNN与YOLO | 置信度阈值、精确率与召回率 | 乌鸦（感受，判定保留） |
| ③ 解码器 | 模拟脑信号 → 数字数据 → 腿部动作预测 | 猪Gertrude（读取） |
| ④ 强化学习 | 奖励（香蕉奶昔）与Q-学习Pong、RLHF连接 | 猴子Pager（学习） |
| ⑤ end-to-end | 从摄像头到方向盘的一个神经网络 | 特斯拉FSD v12（对比） |
| 对决 | 全部通道用，还是挑着用？——果蝇80.0% vs 算盘宝70.0% | 猴子Pong解码器 |
| ⑥ 应用 | 学习的识别 + 反射 + 紧急规则构成的自主飞行无人机，以及脑信号外骨骼案例 | 无人机 · 机器人 |
| 实验结果卡片 | FlyWire、乌鸦“看见了”神经元、Gertrude、BrainEx、Pager、FSD v12（仅示意结果的方向） | — |
| 实践篇A~F | Colab代码、AI提示词、术语、比喻汇总、出处、教育者提示 | — |
| 知识索引 · 资料包 | 搜索·迷你图、本体·文献ZIP（JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS） | — |

## 如何查看

- **GitHub Pages：** Settings → Pages → Deploy from a branch → `main` / `(root)`。之后`index.html`即为首页。
- **本机：** 下载仓库后用浏览器打开`index.html`。文件需位于同一文件夹，链接才能正常工作。

## 插图放置

| 键 | 文件 | 指令 | 状态 |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | 完成（1600·960 WebP） |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | 完成（1600·960 WebP） |
| 场景·分镜 5张 | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | 待定（页面中仅有占位） |

封面请以WebP 1600×900（220 KB以下）放入上述路径，页面会自动替换。即使没有插图，页面也是完整的。

## 准确性标示

- 带黄色印章（**说明用模型 · 示意 · 示例值 · 概略模型**）的图并非实际测量值。
- Neuralink、特斯拉所说的“读取想法”“转移意识”等，是当时公司所述的**目标**，而非已演示的结果。
- 乌鸦意识研究显示了神经标志，但解释仍在讨论中，因此未作对决判定。
- 需要核实的项目（与特斯拉官方资料对照、猴子神经元数量的原论文表格、芯片位置的原始资料）见正文资料包部分的“需确认文献清单”。

## 系列

- 果蝇特别篇①~③：[adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## 出处与标注

主要出处：Dorkenwald等（2024）*Nature* · Olkowicz等（2016）*PNAS* · Stacho等（2020）、Nieder等（2020）*Science* · Jelsing等（2006）*J. Exp. Biol.* · Vrselja等（2019）*Nature* · Herculano-Houzel等（2007）*PNAS* · Redmon等（2016）CVPR · Benabid等（2019）*The Lancet Neurology* · 韩民族日报、KT Enterprise、东亚科学、CNN、Tom's Guide报道 · Not a Tesla App更新日志。完整列表见正文页脚与资料包。

Neuralink、特斯拉、Minecraft为各公司的商标，本仓库与这些公司无关。新闻照片与论文图未使用，而是重新绘制。字体：IBM Plex Sans KR（Google Fonts，SIL Open Font License）。

---

<a id="ja"></a>

# ニューラリンクはなぜブタとサルの脳にチップを入れたのか

![表紙 — ブロックの原っぱの四人のキャラクターと、ショウジョウバエ・カラス・ブタ・サル、信号がアバボットに集まる](assets/img/cover_4.webp)

**AI研究室解説ダッシュボード · ショウジョウバエ特別編 4** — 文 · Ahn Sangsun（株式会社M-Robo 代表）

イーロン・マスクが立ち上げたニューラリンクが、ブタ（2020）・サル（2021）の脳にチップを埋め込んだ実験を、ショウジョウバエの配線図シミュレーション、カラスの脳研究、テスラの自動運転・YOLO、そして自律飛行ドローンの設計まで **一本の線のパイプ**（感覚 → エンコーダ → 脳/モデル → デコーダ → 行動）で並べ、実際に動かして比べるインタラクティブな日本語解説です。博士 · 助手（ハル）· 初期ショウジョウバエ研究員 · アバボットが進行します。

| ファイル | 内容 |
|---|---|
| [index.html](index.ja.html) | 目次 — 表紙、学習目標、セクションへのショートカット |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.ja.html) | 本編（HTML一枚、インストール不要、約30分） |
| [prompts/](prompts/) | 表紙・場面の絵の生成指示文（Gensparkなどにそのまま貼り付け） |
| `assets/img/` | 受け取った絵を入れる場所（空なら、ページが代わりの表紙を描きます） |

## 言語

このシリーズは韓国語の原本と、外国語版6つで見られます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語であれば、その言語版へ移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## 本編の構成

| セクション | 内容 | 担当する動物 / 事例 |
|---|---|---|
| なぜ動物の脳からだったのか | 安全・解読（事実）＋すぐ反応する手本（解釈）、五行のパイプ比較表 | 全体 |
| 動物脳ダッシュボード | 四つの脳を回転・信号の流れで見る、対象範囲を示したニューロン数の棒グラフ（対数目盛り） | ショウジョウバエ · カラス · ブタ · サル |
| モデルマップ | パーセプトロン · 多層パーセプトロン · CNN/YOLO · デコーダ · 強化学習 · エンドツーエンド | — |
| ① パーセプトロン | 近づくと跳ぶ最小のニューラルネットワーク | ショウジョウバエ（回す） |
| ② CNNとYOLO | 確信度のしきい値、適合率・再現率 | カラス（感じる、判定保留） |
| ③ デコーダ | アナログの脳信号 → デジタルデータ → 脚の動きの予測 | ブタのゲルトルード（読む） |
| ④ 強化学習 | 報酬（バナナスムージー）とQラーニングのポン、RLHFのつながり | サルのパワー（学ばせる） |
| ⑤ end-to-end | カメラからハンドルまでニューラルネットワーク一つ | テスラ FSD v12（比較） |
| 対決 | チャンネルを全部使うか、選んで使うか — ショウジョウバエ80.0% vs アバボット70.0% | サルのポンのデコーダ |
| ⑥ 応用 | 学習した認識＋反射＋非常ルールで自律飛行ドローン、脳信号の外骨格の事例 | ドローン · ロボット |
| 実験結果カード | FlyWire、カラスの「見た」ニューロン、ゲルトルード、BrainEx、パワー、FSD v12（結果の方向だけを写した図） | — |
| 実習編 A〜F | Colabコード、AIプロンプト、用語、たとえのまとめ、出典、教育者のヒント | — |
| 知識索引 · パック | 検索・ミニグラフ、オントロジー・書誌ZIP（JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS） | — |

## 見方

- **GitHub Pages：** Settings → Pages → Deploy from a branch → `main` / `(root)`。すると `index.html` が最初の画面になります。
- **自分のパソコン：** リポジトリをダウンロードし、`index.html` をブラウザで開きます。ファイルは同じフォルダに置いておく必要があります。

## 絵の入れ方

| キー | ファイル | 指示文 | 状態 |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | 完了（1600·960 WebP） |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | 完了（1600·960 WebP） |
| 場面・コマ 5枚 | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | 待機（ページに場所だけあります） |

表紙はWebP 1600×900（220 KB以下）で上のパスに置くと、ページが自動で差し替えます。絵がなくてもページは完成した状態です。

## 正確性の表示

- 黄色のスタンプ（**説明用モデル · 図式 · 例示値 · 概略モデル**）が付いた図は、実際の測定値ではありません。
- ニューラリンク・テスラの「思考を読む」「意識を移す」などの言葉は、当時の会社が明かした**目標**であり、実証された結果ではありません。
- カラスの意識研究は神経指標を示したもので、解釈は議論中のため、対決の判定はしていません。
- 確認が必要な項目（テスラ公式資料との照合、サルのニューロン数の原論文の表、チップの位置の一次資料）は、本編のパックのセクションの「要確認リスト」にあります。

## シリーズ

- ショウジョウバエ特別編 ①〜③：[adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## 出典と表記

主な出典：Dorkenwald ら（2024）*Nature* · Olkowicz ら（2016）*PNAS* · Stacho ら（2020）、Nieder ら（2020）*Science* · Jelsing ら（2006）*J. Exp. Biol.* · Vrselja ら（2019）*Nature* · Herculano-Houzel ら（2007）*PNAS* · Redmon ら（2016）CVPR · Benabid ら（2019）*The Lancet Neurology* · ハンギョレ · KT Enterprise · 東亜サイエンス · CNN · Tom's Guideの報道 · Not a Tesla Appのリリースノート。全リストは本編のフッターとパックにあります。

ニューラリンク・テスラ・マインクラフトは各社の商標であり、このリポジトリはそれらの会社とは関係ありません。記事の写真や論文の図は使わず、新しく描きました。フォント：IBM Plex Sans KR（Google Fonts、SIL Open Font License）。

---

<a id="uz"></a>

# Nima uchun Neyralink cho'chqa va maymun miyasiga chip o'rnatdi

![Muqova — blok dalasida to‘rt personaj, pashsha, qarg‘a, cho‘chqa va maymun, signallar AbaBot ga yig‘iladi](assets/img/cover_4.webp)

**AI laboratoriyasi tushuntirish paneli · Pashsha maxsus son 4** — muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)

Ilon Mask asos solgan Neuralinkning cho‘chqa (2020) va maymun (2021) miyasiga chip qo‘ygan tajribasini, pashsha simlar xaritasi simulyatsiyasi, qarg‘a miya tadqiqoti, Tesla avtonom haydashi va YOLO, avtonom parvoz drone loyihasigacha **bitta quvur** (sezgi → kodlovchi → miya/model → dekoder → harakat) bo‘yicha qatorlab, o‘zingiz ishga tushirib ko‘radigan interaktiv o‘zbekcha tushuntirish. Doktor · yordamchi (Haru) · pashsha tadqiqotchisi · AbaBot olib boradi.

| Fayllar | Mazmun |
|---|---|
| [index.html](index.uz.html) | Mundarija — muqova, o‘rganish maqsadlari, bo‘limlarga havola |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.uz.html) | Asosiy qism (bitta HTML, o‘rnatmasdan ochiladi, taxminan 30 daqiqa) |
| [prompts/](prompts/) | Muqova va sahna rasmlarini yaratish ko‘rsatmasi (Genspark va b. ga to‘g‘ridan-to‘g‘ri nusxalang) |
| `assets/img/` | Olingan rasmlar qo‘yiladigan joy (bo‘sh bo‘lsa, sahifa zaxira muqovani ko‘rsatadi) |

## Til

Bu seriya koreys asl nusxasi va 6 ta tarjima tilida ko‘riladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchidan yoki pastki o‘ng 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi versiyaga o‘tadi. Tarjima manzilidan kirsangiz, o‘sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, shu tilda darhol ochiladi.
- Til fayli `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## Asosiy qism tuzilishi

| Bo‘lim | Mazmun | Mas’ul hayvon / misol |
|---|---|---|
| Nega avval hayvon miyasi | Xavfsizlik va dekodlash (fakt) + tezkor reaksiya beradigan namuna (talqin), besh qatorli quvur solishtirish jadvali | Hammasi |
| Hayvon miyasi paneli | To‘rt miyani aylantirish va signal oqimi bilan ko‘rish, kuchli qamrov ko‘rsatilgan neyron soni ustunlari (logarifmik shkala) | Pashsha · qarg‘a · cho‘chqa · maymun |
| Model xaritasi | Perseptron · ko‘p qatlamli perseptron · CNN/YOLO · dekoder · mustahkamlovchi o‘rganish · end-to-end | — |
| ① Perseptron | Yaqinlashsa sakraydigan eng kichik neyron tarmoq | Pashsha (aylantirish) |
| ② CNN va YOLO | Ishonch chegarasi, aniqlik va to‘liqlik | Qarg‘a (his qildirish, hukm kutilmoqda) |
| ③ Dekoder | Analog miya signali → raqamli ma’lumot → oyoq harakati bashorati | Cho‘chqa Gertruda (o‘qish) |
| ④ Mustahkamlovchi o‘rganish | Mukofot (banan smuti) va Q-o‘rganish pongi, RLHF bog‘lanishi | Maymun Pager (o‘rganish) |
| ⑤ end-to-end | Kameradan rulgacha bitta neyron tarmoq | Tesla FSD v12 (solishtirish) |
| Bellashuv | Barcha kanalni ishlatamizmi yoki tanlab ishlatamizmi — pashsha 80,0% va AbaBot 70,0% | Maymun pong dekoderi |
| ⑥ Amaliyot | O‘rgangan tanib olish + refleks + favqulodda qoida bilan avtonom parvoz drone, miya signali bilan exoskelet namunasi | Drone · robotlar |
| Tajriba natijalari kartalari | FlyWire, qarg‘a neyronlari, Gertruda, BrainEx, Pager, FSD v12 (natijaning faqat yo‘nalishi chizmada) | — |
| Amaliy qism A–F | Colab kodi, AI ko‘rsatmalari, atamalar, o‘xshatishlar, manbalar, o‘qituvchi maslahatlari | — |
| Bilimlar indeksi · to‘plam | Qidiruv · mini graf, ontologiya va bibliografiya ZIP (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS) | — |

## Qanday ko‘rish

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `(root)`. Shunda `index.html` birinchi sahifa bo‘ladi.
- **Kompyuterda:** omborni yuklab, `index.html` ni brauzerda oching. Havolalar ishlashi uchun fayllar bir papkada bo‘lishi kerak.

## Rasm qo‘yish

| Kalit | Fayllar | Ko‘rsatma | Holat |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | Tayyor (1600·960 WebP) |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | Tayyor (1600·960 WebP) |
| Sahna va kadrlar 5 ta | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | Kutilmoqda (sahifada joy bor) |

Muqova WebP 1600×900 (220 KB dan kam) bo‘lib yuqoridagi yo‘lga yuklansa, sahifa avtomatik almashtiradi. Rasm bo‘lmasa ham sahifa tayyor.

## Aniqlik belgisi

- Sariq muhr (**tushuntirish modeli · chizma · misol qiymatlar · taxminiy model**) bor rasmlar haqiqiy o‘lchov emas.
- Neuralink va Teslaning "fikrni o‘qish", "ongni ko‘chirish" kabi iboralari o‘sha paytda kompaniyalar e’lon qilgan **maqsad**, namoyish qilingan natija emas.
- Qarg‘a ong tadqiqoti neyron belgi ko‘rsatgan, talqin bahsli bo‘lgani uchun bellashuvda hukm chiqarilmagan.
- Tekshirish kerak bo‘lgan bandlar (Tesla rasmiy manbalari bilan solishtirish, maymun neyron soni asl maqola jadvali, chip joylashuvining asl ma’lumotlari) asosiy qismning to‘plam bo‘limidagi "Tekshirish kerak ro‘yxati"da.

## Seriya

- Pashsha maxsus son ①–③: [adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## Manbalar va belgilash

Asosiy manbalar: Dorkenwald va boshq. (2024) *Nature* · Olkowicz va boshq. (2016) *PNAS* · Stacho va boshq. (2020), Nieder va boshq. (2020) *Science* · Jelsing va boshq. (2006) *J. Exp. Biol.* · Vrselja va boshq. (2019) *Nature* · Herculano-Houzel va boshq. (2007) *PNAS* · Redmon va boshq. (2016) CVPR · Benabid va boshq. (2019) *The Lancet Neurology* · Hankyoreh · KT Enterprise · Dong-A Science · CNN · Tom's Guide xabarlari · Not a Tesla App reliz eslatmasi. To‘liq ro‘yxat asosiy qism pastki qismida va to‘plamda.

Neuralink, Tesla va Minecraft — tegishli kompaniyalarning savdo belgilari; bu ombor ularga aloqador emas. Gazeta fotosuratlari va maqola rasmlari ishlatilmagan, yangidan chizilgan. Shrift: IBM Plex Sans KR (Google Fonts, SIL Open Font License).

---

<a id="ru"></a>

# Зачем Neuralink ставил чипы в мозг свиньи и обезьяны

![Обложка — четыре персонажа на блочном поле, дрозофила, ворона, свинья и обезьяна, сигналы сходятся к АбаБоту](assets/img/cover_4.webp)

**Панель пояснений AI-лаборатории · Специальный выпуск о дрозофиле 4** — текст · Ahn Sangsun (генеральный директор M-Robo)

Интерактивное пояснение на корейском: эксперименты Neuralink (свинья в 2020, обезьяна в 2021) с чипами в мозгу, симуляция схемы мозга дрозофилы, исследование мозга вороны, автопилот Tesla и YOLO и проект дрона-автопилота — всё в **одной линии** (ощущение → кодировщик → мозг/модель → декодер → действие), которую можно запускать прямо на странице. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот.

| Файлы | Содержание |
|---|---|
| [index.html](index.ru.html) | Оглавление — обложка, цели обучения, переходы по разделам |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.ru.html) | Основная часть (один HTML, открывается без установки, около 30 минут) |
| [prompts/](prompts/) | Промпты для создания обложки и сцен (вставить в Genspark и др.) |
| `assets/img/` | Куда класть готовые картинки (если пусто, страница покажет запасную обложку) |

## Язык

Серия доступна на корейском оригинале и на шести языках.

- Как выбрать: в верхнем меню выберите язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматически: при первом открытии корейской страницы, если язык браузера поддерживается, страница перейдёт на переводную версию. Если открыт адрес переводной версии, она откроется сразу.
- Чтобы открыть сразу на нужном языке, добавьте в конец адреса `?lang=en` (или другой код).
- Файлы переводов имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## Структура основной части

| Раздел | Содержание | Животное / пример |
|---|---|---|
| Почему сначала мозг животных | Факты о безопасности и декодировании (факты) + пример, который сразу реагирует (интерпретация), таблица сравнения конвейеров в пять строк | Всё |
| Панель мозгов животных | Четыре мозга с поворотом и потоком сигналов, столбцы числа нейронов в охвате (логарифмическая шкала) | Дрозофила · ворона · свинья · обезьяна |
| Карта моделей | Перцептрон · многослойный перцептрон · CNN/YOLO · декодер · обучение с подкреплением · сквозная структура | — |
| ① Перцептрон | Простейшая нейросеть, которая прыгает, если приближается | Дрозофила (запуск) |
| ② CNN и YOLO | Порог уверенности, точность и полнота | Ворона (ощущение, решение отложено) |
| ③ Декодер | Аналоговый мозговой сигнал → цифровые данные → предсказание движения ноги | Свинья Гертруда (чтение) |
| ④ Обучение с подкреплением | Награда (банановый смузи), Q-обучение Pong и связь с RLHF | Обезьяна Фазер (обучение) |
| ⑤ end-to-end | Одна нейросеть от камеры до руля | Tesla FSD v12 (сравнение) |
| Поединок | Использовать все каналы или выбирать лучшие — дрозофила 80,0% против АбаБота 70,0% | Декодер для Pong у обезьяны |
| ⑥ Применение | Обученное распознавание + рефлексы + аварийные правила для автономного дрона, пример экзоскелета с сигналами мозга | Дрон · робот |
| Карточки экспериментов | FlyWire, нейрон «видел» у вороны, Гертруда, BrainEx, PhaseR, FSD v12 (схематично, только направление результатов) | — |
| Практикумы A–F | Код Colab, промпты для ИИ, термины, коллекция аналогий, источники, советы преподавателю | — |
| Указатель знаний · пакет | Поиск и мини-граф, онтология и библиография ZIP (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS) | — |

## Как пользоваться

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `(root)`. После этого `index.html` станет первой страницей.
- **На компьютере:** скачайте репозиторий и откройте `index.html` в браузере. Файлы должны оставаться в одной папке, чтобы ссылки работали.

## Куда класть картинки

| Ключ | Файлы | Промпт | Статус |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | Готово (1600·960 WebP) |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | Готово (1600·960 WebP) |
| Сцены и кадры, 5 изображений | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | Ожидает (место на странице уже есть) |

Обложку сохраните как WebP 1600×900 (не более 220 КБ) по указанному пути, и страница подменит её автоматически. Без картинок страница всё равно полностью работает.

## Пометки о точности

- Рисунки с жёлтым штампом (**учебная модель · схема · примерные значения · грубая модель**) не являются реальными измерениями.
- Выражения вроде «читать мысли» и «переносить сознание» у Neuralink и Tesla — это **цели**, которые заявляли компании, а не продемонстрированные результаты.
- Исследование сознания у вороны показало нейронный маркер, но интерпретация ещё обсуждается, поэтому вердикта в поединке нет.
- Пункты, требующие проверки (сверка с официальными данными Tesla, таблица из исходной статьи о числе нейронов обезьяны, исходные данные о положении чипа), перечислены в разделе «Пакет» основной части.

## Серия

- Специальный выпуск о дрозофиле ①–③: [adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## Источники и ссылки

Основные источники: Dorkenwald и др. (2024) *Nature* · Olkowicz и др. (2016) *PNAS* · Stacho и др. (2020), Nieder и др. (2020) *Science* · Jelsing и др. (2006) *J. Exp. Biol.* · Vrselja и др. (2019) *Nature* · Herculano-Houzel и др. (2007) *PNAS* · Redmon и др. (2016) CVPR · Benabid и др. (2019) *The Lancet Neurology* · репортажи Hankyoreh, KT Enterprise, Dong-A Science, CNN, Tom's Guide · примечания к релизу Not a Tesla App. Полный список — внизу основной части и в пакете.

Neuralink, Tesla и Minecraft — торговые марки соответствующих компаний; этот репозиторий с ними не связан. Фото из статей и рисунки из публикаций не используются, все изображения нарисованы заново. Шрифт: IBM Plex Sans KR (Google Fonts, SIL Open Font License).

---

<a id="vi"></a>

# Vì sao Neuralink cấy chip vào não lợn và khỉ

![Bìa — bốn nhân vật trên cánh đồng khối, ruồi giấm, quạ, lợn và khỉ, tín hiệu hội tụ về AbaBot](assets/img/cover_4.webp)

**Bảng giải thích Phòng thí nghiệm AI · Đặc biệt Ruồi giấm 4** — Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

Đây là phần giải thích tương tác tiếng Hàn, đặt thí nghiệm chip Neuralink của Elon Musk trên não lợn (2020) và khỉ (2021), mô phỏng dây nối não ruồi giấm, nghiên cứu não quạ, lái tự động Tesla và YOLO, cho đến thiết kế máy bay không người lái tự hành lên **một dòng đường ống** (cảm biến → bộ mã hóa → não/mô hình → bộ giải mã → hành động) và tự chạy thử. Tiến sĩ · trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt.

| Tệp | Nội dung |
|---|---|
| [index.html](index.vi.html) | Mục lục — bìa, mục tiêu học, đường tắt tới các mục |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.vi.html) | Phần chính (một HTML, mở không cần cài đặt, khoảng 30 phút) |
| [prompts/](prompts/) | Chỉ dẫn tạo ảnh bìa và cảnh (dán nguyên văn vào Genspark v.v.) |
| `assets/img/` | Nơi đặt ảnh tạo ra (nếu trống, trang sẽ dùng ảnh bìa thay thế) |

## Ngôn ngữ

Loạt bài này có bản tiếng Hàn gốc và sáu bản ngôn ngữ khác.

- Cách chọn: chọn ở hộp 🌐 ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở ngay.
- Thêm vào cuối địa chỉ kiểu `?lang=en` để mở ngay bằng ngôn ngữ đó.
- Tên file bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc phần chính

| Mục | Nội dung | Động vật / trường hợp đảm nhiệm |
|---|---|---|
| Vì sao bắt đầu từ não động vật | Hai sự kiện an toàn và giải mã (sự thật) + một ví dụ phản ứng ngay (diễn giải), bảng so sánh đường ống năm dòng | Tất cả |
| Bảng điều khiển não động vật | Xem bốn bộ não xoay và dòng tín hiệu, thanh số nơ-ron theo thang log có làm rõ phạm vi ước tính | Ruồi giấm · quạ · lợn · khỉ |
| Bản đồ mô hình | Perceptron · perceptron đa lớp · CNN/YOLO · bộ giải mã · học tăng cường · end-to-end | — |
| ① Perceptron | Mạng nơ-ron nhỏ nhất nhảy khi thấy đến gần | Ruồi giấm (chạy) |
| ② CNN và YOLO | Ngưỡng độ tin cậy, độ chính xác và độ phủ | Quạ (cảm nhận, hoãn phán quyết) |
| ③ Bộ giải mã | Tín hiệu não tương tự → dữ liệu số → dự đoán chuyển động chân | Lợn Gertrude (đọc) |
| ④ Học tăng cường | Phần thưởng (sinh tố chuối), Pong Q-learning và kết nối RLHF | Khỉ Pager (học) |
| ⑤ end-to-end | Một mạng nơ-ron từ camera đến vô lăng | Tesla FSD v12 (so sánh) |
| Đối đầu | Dùng hết kênh hay chọn lọc kênh — Ruồi giấm 80,0% so với AbaBot 70,0% | Bộ giải mã Pong của khỉ |
| ⑥ Ứng dụng | Máy bay không người lái tự hành bằng nhận diện đã học + phản xạ + quy tắc khẩn cấp, ví dụ ngoại khung điều khiển bằng tín hiệu não | Máy bay không người lái · robot |
| Thẻ kết quả thí nghiệm | FlyWire, nơ-ron quạ báo "thấy", Gertrude, BrainEx, Pager, FSD v12 (sơ đồ chỉ hướng kết quả) | — |
| Bài thực hành A~F | Mã Colab, prompt AI, thuật ngữ, bộ ví von, nguồn, mẹo cho giáo viên | — |
| Chỉ mục tri thức · gói | Tìm kiếm · đồ thị mini, ZIP ontology và thư mục (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS) | — |

## Cách xem

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `(root)`. Khi đó `index.html` sẽ là trang đầu.
- **Trên máy tính:** tải kho về rồi mở `index.html` bằng trình duyệt. Các file phải nằm cùng thư mục để liên kết hoạt động.

## Đặt ảnh

| Khóa | Tệp | Chỉ dẫn | Trạng thái |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | Hoàn thành (WebP 1600·960) |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | Hoàn thành (WebP 1600·960) |
| 5 ảnh cảnh · cắt | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | Đang chờ (chỉ có chỗ trống trên trang) |

Ảnh bìa là WebP 1600×900 (dưới 220 KB), đặt vào đường dẫn trên thì trang tự thay. Không có ảnh thì trang vẫn hoàn chỉnh.

## Ký hiệu độ chính xác

- Hình có dấu vàng (**mô hình minh họa · sơ đồ · giá trị ví dụ · mô hình phỏng chừng**) không phải là số đo thật.
- Các cụm như "đọc suy nghĩ", "chuyển ý thức" của Neuralink và Tesla là **mục tiêu** công ty nêu khi đó, không phải kết quả đã được trình diễn.
- Nghiên cứu ý thức của quạ cho thấy dấu hiệu thần kinh và cách diễn giải vẫn đang bàn luận, nên không đưa ra phán quyết thắng thua.
- Các mục cần xác nhận (đối chiếu tài liệu chính thức của Tesla, bảng số nơ-ron khỉ trong bài gốc, dữ liệu gốc vị trí chip) có trong "Danh sách cần kiểm tra" ở mục gói của phần chính.

## Loạt bài

- Đặc biệt Ruồi giấm ①~③: [adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## Nguồn và cách ghi

Nguồn chính: Dorkenwald và cộng sự (2024) *Nature* · Olkowicz và cộng sự (2016) *PNAS* · Stacho và cộng sự (2020), Nieder và cộng sự (2020) *Science* · Jelsing và cộng sự (2006) *J. Exp. Biol.* · Vrselja và cộng sự (2019) *Nature* · Herculano-Houzel và cộng sự (2007) *PNAS* · Redmon và cộng sự (2016) CVPR · Benabid và cộng sự (2019) *The Lancet Neurology* · Báo chí Hankyoreh · KT Enterprise · Dong-A Science · CNN · Tom's Guide · Ghi chú phát hành Not a Tesla App. Danh sách đầy đủ nằm ở chân trang phần chính và gói.

Neuralink, Tesla và Minecraft là thương hiệu của từng công ty; kho này không liên quan đến các công ty đó. Ảnh báo chí và hình trong bài báo không được dùng, mà vẽ mới. Phông chữ: IBM Plex Sans KR (Google Fonts, SIL Open Font License).

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Vì sao Neuralink cấy chip vào não lợn và khỉ

![Bìa — bốn nhân vật trên cánh đồng khối, ruồi giấm, quạ, lợn và khỉ, tín hiệu hội tụ về AbaBot](assets/img/cover_4.webp)

**Bảng giải thích Phòng thí nghiệm AI · Đặc biệt Ruồi giấm 4** — Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

Đây là phần giải thích tương tác tiếng Hàn, đặt thí nghiệm chip Neuralink của Elon Musk trên não lợn (2020) và khỉ (2021), mô phỏng dây nối não ruồi giấm, nghiên cứu não quạ, lái tự động Tesla và YOLO, cho đến thiết kế máy bay không người lái tự hành lên **một dòng đường ống** (cảm biến → bộ mã hóa → não/mô hình → bộ giải mã → hành động) và tự chạy thử. Tiến sĩ · trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt.

| Tệp | Nội dung |
|---|---|
| [index.html](index.vi.html) | Mục lục — bìa, mục tiêu học, đường tắt tới các mục |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.vi.html) | Phần chính (một HTML, mở không cần cài đặt, khoảng 30 phút) |
| [prompts/](prompts/) | Chỉ dẫn tạo ảnh bìa và cảnh (dán nguyên văn vào Genspark v.v.) |
| `assets/img/` | Nơi đặt ảnh tạo ra (nếu trống, trang sẽ dùng ảnh bìa thay thế) |

## Ngôn ngữ

Loạt bài này có bản tiếng Hàn gốc và sáu bản ngôn ngữ khác.

- Cách chọn: chọn ở hộp 🌐 ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở ngay.
- Thêm vào cuối địa chỉ kiểu `?lang=en` để mở ngay bằng ngôn ngữ đó.
- Tên file bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc phần chính

| Mục | Nội dung | Động vật / trường hợp đảm nhiệm |
|---|---|---|
| Vì sao bắt đầu từ não động vật | Hai sự kiện an toàn và giải mã (sự thật) + một ví dụ phản ứng ngay (diễn giải), bảng so sánh đường ống năm dòng | Tất cả |
| Bảng điều khiển não động vật | Xem bốn bộ não xoay và dòng tín hiệu, thanh số nơ-ron theo thang log có làm rõ phạm vi ước tính | Ruồi giấm · quạ · lợn · khỉ |
| Bản đồ mô hình | Perceptron · perceptron đa lớp · CNN/YOLO · bộ giải mã · học tăng cường · end-to-end | — |
| ① Perceptron | Mạng nơ-ron nhỏ nhất nhảy khi thấy đến gần | Ruồi giấm (chạy) |
| ② CNN và YOLO | Ngưỡng độ tin cậy, độ chính xác và độ phủ | Quạ (cảm nhận, hoãn phán quyết) |
| ③ Bộ giải mã | Tín hiệu não tương tự → dữ liệu số → dự đoán chuyển động chân | Lợn Gertrude (đọc) |
| ④ Học tăng cường | Phần thưởng (sinh tố chuối), Pong Q-learning và kết nối RLHF | Khỉ Pager (học) |
| ⑤ end-to-end | Một mạng nơ-ron từ camera đến vô lăng | Tesla FSD v12 (so sánh) |
| Đối đầu | Dùng hết kênh hay chọn lọc kênh — Ruồi giấm 80,0% so với AbaBot 70,0% | Bộ giải mã Pong của khỉ |
| ⑥ Ứng dụng | Máy bay không người lái tự hành bằng nhận diện đã học + phản xạ + quy tắc khẩn cấp, ví dụ ngoại khung điều khiển bằng tín hiệu não | Máy bay không người lái · robot |
| Thẻ kết quả thí nghiệm | FlyWire, nơ-ron quạ báo "thấy", Gertrude, BrainEx, Pager, FSD v12 (sơ đồ chỉ hướng kết quả) | — |
| Bài thực hành A~F | Mã Colab, prompt AI, thuật ngữ, bộ ví von, nguồn, mẹo cho giáo viên | — |
| Chỉ mục tri thức · gói | Tìm kiếm · đồ thị mini, ZIP ontology và thư mục (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS) | — |

## Cách xem

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `(root)`. Khi đó `index.html` sẽ là trang đầu.
- **Trên máy tính:** tải kho về rồi mở `index.html` bằng trình duyệt. Các file phải nằm cùng thư mục để liên kết hoạt động.

## Đặt ảnh

| Khóa | Tệp | Chỉ dẫn | Trạng thái |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | Hoàn thành (WebP 1600·960) |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | Hoàn thành (WebP 1600·960) |
| 5 ảnh cảnh · cắt | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | Đang chờ (chỉ có chỗ trống trên trang) |

Ảnh bìa là WebP 1600×900 (dưới 220 KB), đặt vào đường dẫn trên thì trang tự thay. Không có ảnh thì trang vẫn hoàn chỉnh.

## Ký hiệu độ chính xác

- Hình có dấu vàng (**mô hình minh họa · sơ đồ · giá trị ví dụ · mô hình phỏng chừng**) không phải là số đo thật.
- Các cụm như "đọc suy nghĩ", "chuyển ý thức" của Neuralink và Tesla là **mục tiêu** công ty nêu khi đó, không phải kết quả đã được trình diễn.
- Nghiên cứu ý thức của quạ cho thấy dấu hiệu thần kinh và cách diễn giải vẫn đang bàn luận, nên không đưa ra phán quyết thắng thua.
- Các mục cần xác nhận (đối chiếu tài liệu chính thức của Tesla, bảng số nơ-ron khỉ trong bài gốc, dữ liệu gốc vị trí chip) có trong "Danh sách cần kiểm tra" ở mục gói của phần chính.

## Loạt bài

- Đặc biệt Ruồi giấm ①~③: [adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## Nguồn và cách ghi

Nguồn chính: Dorkenwald và cộng sự (2024) *Nature* · Olkowicz và cộng sự (2016) *PNAS* · Stacho và cộng sự (2020), Nieder và cộng sự (2020) *Science* · Jelsing và cộng sự (2006) *J. Exp. Biol.* · Vrselja và cộng sự (2019) *Nature* · Herculano-Houzel và cộng sự (2007) *PNAS* · Redmon và cộng sự (2016) CVPR · Benabid và cộng sự (2019) *The Lancet Neurology* · Báo chí Hankyoreh · KT Enterprise · Dong-A Science · CNN · Tom's Guide · Ghi chú phát hành Not a Tesla App. Danh sách đầy đủ nằm ở chân trang phần chính và gói.

Neuralink, Tesla và Minecraft là thương hiệu của từng công ty; kho này không liên quan đến các công ty đó. Ảnh báo chí và hình trong bài báo không được dùng, mà vẽ mới. Phông chữ: IBM Plex Sans KR (Google Fonts, SIL Open Font License).

---

<a id="en"></a>

# Why did Neuralink implant chips in pig and monkey brains?

![Cover — four characters in a block field with fruit fly, crow, pig, and monkey, signals gathering into AbaBot](assets/img/cover_4.webp)

**AI Lab Explainer Dashboard · Fruit Fly Special 4** — by Ahn Sangsun (CEO, M-Robo Inc.)

An interactive English explainer that puts Neuralink's pig (2020) and monkey (2021) brain-chip experiments, the fruit fly wiring simulation, crow brain research, Tesla self-driving and YOLO, and autonomous drone design side by side as **one line of pipeline** (senses → encoder → brain/model → decoder → action), which you can run yourself. The Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot host.

| Files | Content |
|---|---|
| [index.html](index.en.html) | Contents — cover, learning goals, section links |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.en.html) | Main piece (single HTML, opens without install, about 30 minutes) |
| [prompts/](prompts/) | Prompts for cover and scene images (paste straight into Genspark, etc.) |
| `assets/img/` | Where to place the images (if empty, the page shows a placeholder cover) |

## Language

This series is available in the Korean original and six translated versions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: when you first open the Korean page, if your browser language is supported, it switches to that language version. Opening a translated address stays on it.
- Append `?lang=en` to the address to open that language directly.
- Language files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## Main piece structure

| Section | Content | Covered animal / case |
|---|---|---|
| Why animal brains first | Safety and decoding facts (fact) + a direct example of responding (interpretation), with a five-row pipeline comparison table | All |
| Animal brain dashboard | View four brains rotating and signal flow; bars show neuron counts with the covered range marked (log scale) | Fruit fly · crow · pig · monkey |
| Model map | Perceptron · multilayer perceptron · CNN/YOLO · decoder · reinforcement learning · end-to-end | — |
| ① Perceptron | The smallest neural network that jumps when something approaches | Fruit fly (running) |
| ② CNN and YOLO | Confidence threshold, precision and recall | Crow (feeling, verdict withheld) |
| ③ Decoder | Analog brain signal → digital data → leg movement prediction | Pig Gertrude (reading) |
| ④ Reinforcement learning | Rewards (banana smoothies), Q-learning Pong, RLHF connection | Monkey Pager (learning) |
| ⑤ end-to-end | One neural network from camera to steering | Tesla FSD v12 (comparison) |
| Showdown | Use all the channels or pick the good ones — fruit fly 80.0% vs AbaBot 70.0% | Monkey Pong decoder |
| ⑥ Applications | Autonomous drone from learned perception + reflexes + emergency rule; brain-signal exoskeleton case | Drone · robots |
| Experiment result cards | FlyWire, crow "saw it" neurons, Gertrude, BrainEx, Pager, FSD v12 (diagrams of the direction of results only) | — |
| Hands-on A–F | Colab code, AI prompts, terms, analogies, sources, educator tips | — |
| Knowledge index · bundle | Search and mini graph, ontology and bibliography ZIP (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS) | — |

## How to view

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `(root)`. Then `index.html` becomes the landing page.
- **On your computer:** download the repository and open `index.html` in a browser. Keep the files in the same folder so the links work.

## Adding images

| Key | Files | Prompt | Status |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | Done (1600·960 WebP) |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | Done (1600·960 WebP) |
| Scene and cut images, 5 | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | Pending (placeholder on the page) |

Put the cover as a WebP 1600×900 (220 KB or less) at the path above and the page switches to it automatically. The page is complete even without images.

## Accuracy labels

- Figures with the yellow stamp (**illustrative model · diagram · example values · rough model**) are not real measurements.
- Phrases like "reading thoughts" or "moving consciousness" from Neuralink and Tesla are **goals** the companies stated at the time, not demonstrated results.
- The crow consciousness study showed a neural marker, and the interpretation is still under debate, so the showdown does not give a verdict.
- Items needing confirmation (cross-checking Tesla's official material, the original paper table for monkey neuron counts, raw data on chip placement) are in the "Items to verify" list in the main piece's bundle section.

## Series

- Fruit Fly Special ①–③: [adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## Sources and attribution

Main sources: Dorkenwald et al. (2024) *Nature* · Olkowicz et al. (2016) *PNAS* · Stacho et al. (2020), Nieder et al. (2020) *Science* · Jelsing et al. (2006) *J. Exp. Biol.* · Vrselja et al. (2019) *Nature* · Herculano-Houzel et al. (2007) *PNAS* · Redmon et al. (2016) CVPR · Benabid et al. (2019) *The Lancet Neurology* · reports from Hankyoreh, KT Enterprise, Dong-A Science, CNN, and Tom's Guide · Not a Tesla App release notes. The full list is in the main piece's footer and bundle.

Neuralink, Tesla, and Minecraft are trademarks of their respective companies, and this repository is not affiliated with them. Article photos and paper figures are not used; everything is newly drawn. Font: IBM Plex Sans KR (Google Fonts, SIL Open Font License).

---

<a id="zh"></a>

# Neuralink为什么把芯片植入猪和猴子的大脑

![封面 — 方块原野上的四个角色与果蝇·乌鸦·猪·猴，信号汇集到算盘宝](assets/img/cover_4.webp)

**AI实验室解说仪表板 · 果蝇特别篇4** — 作者 Ahn Sangsun（M-Robo 公司 CEO）

这是一篇韩文交互解说：把伊隆·马斯克创办的Neuralink在猪（2020）、猴子（2021）大脑中植入芯片的实验，与果蝇连接图模拟、乌鸦大脑研究、特斯拉自动驾驶与YOLO，以及自主飞行无人机设计，用**一条管道**（感觉 → 编码器 → 大脑/模型 → 解码器 → 行动）并排放在一起，亲自运行。由博士、助手（Haru）、果蝇研究员、算盘宝主持。

| 文件 | 内容 |
|---|---|
| [index.html](index.zh.html) | 目录 — 封面、学习目标、章节导航 |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.zh.html) | 正文（单个HTML，无需安装即可打开，约30分钟） |
| [prompts/](prompts/) | 封面与场景插图生成指令（可直接粘贴到Genspark等工具） |
| `assets/img/` | 放置生成插图的位置（为空时页面以替代封面显示） |

## 语言

本系列提供韩文原版及6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框，或右下角的🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持语言，会切换到对应语言版。通过译文地址访问则直接打开。
- 在地址末尾加上`?lang=en`之类即可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## 正文结构

| 章节 | 内容 | 负责的动物 / 案例 |
|---|---|---|
| 为什么从动物大脑开始 | 安全与解码（事实）+ 立即反应的示例（解读），五行管道对比表 | 全部 |
| 动物大脑仪表板 | 用旋转与信号流查看四种大脑，以标出范围的神经元数量条形图（对数刻度） | 果蝇 · 乌鸦 · 猪 · 猴 |
| 模型地图 | 感知机 · 多层感知机 · CNN/YOLO · 解码器 · 强化学习 · 端到端 | — |
| ① 感知机 | 靠近就跳的最小神经网络 | 果蝇（运行） |
| ② CNN与YOLO | 置信度阈值、精确率与召回率 | 乌鸦（感受，判定保留） |
| ③ 解码器 | 模拟脑信号 → 数字数据 → 腿部动作预测 | 猪Gertrude（读取） |
| ④ 强化学习 | 奖励（香蕉奶昔）与Q-学习Pong、RLHF连接 | 猴子Pager（学习） |
| ⑤ end-to-end | 从摄像头到方向盘的一个神经网络 | 特斯拉FSD v12（对比） |
| 对决 | 全部通道用，还是挑着用？——果蝇80.0% vs 算盘宝70.0% | 猴子Pong解码器 |
| ⑥ 应用 | 学习的识别 + 反射 + 紧急规则构成的自主飞行无人机，以及脑信号外骨骼案例 | 无人机 · 机器人 |
| 实验结果卡片 | FlyWire、乌鸦“看见了”神经元、Gertrude、BrainEx、Pager、FSD v12（仅示意结果的方向） | — |
| 实践篇A~F | Colab代码、AI提示词、术语、比喻汇总、出处、教育者提示 | — |
| 知识索引 · 资料包 | 搜索·迷你图、本体·文献ZIP（JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS） | — |

## 如何查看

- **GitHub Pages：** Settings → Pages → Deploy from a branch → `main` / `(root)`。之后`index.html`即为首页。
- **本机：** 下载仓库后用浏览器打开`index.html`。文件需位于同一文件夹，链接才能正常工作。

## 插图放置

| 键 | 文件 | 指令 | 状态 |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | 完成（1600·960 WebP） |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | 完成（1600·960 WebP） |
| 场景·分镜 5张 | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | 待定（页面中仅有占位） |

封面请以WebP 1600×900（220 KB以下）放入上述路径，页面会自动替换。即使没有插图，页面也是完整的。

## 准确性标示

- 带黄色印章（**说明用模型 · 示意 · 示例值 · 概略模型**）的图并非实际测量值。
- Neuralink、特斯拉所说的“读取想法”“转移意识”等，是当时公司所述的**目标**，而非已演示的结果。
- 乌鸦意识研究显示了神经标志，但解释仍在讨论中，因此未作对决判定。
- 需要核实的项目（与特斯拉官方资料对照、猴子神经元数量的原论文表格、芯片位置的原始资料）见正文资料包部分的“需确认文献清单”。

## 系列

- 果蝇特别篇①~③：[adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## 出处与标注

主要出处：Dorkenwald等（2024）*Nature* · Olkowicz等（2016）*PNAS* · Stacho等（2020）、Nieder等（2020）*Science* · Jelsing等（2006）*J. Exp. Biol.* · Vrselja等（2019）*Nature* · Herculano-Houzel等（2007）*PNAS* · Redmon等（2016）CVPR · Benabid等（2019）*The Lancet Neurology* · 韩民族日报、KT Enterprise、东亚科学、CNN、Tom's Guide报道 · Not a Tesla App更新日志。完整列表见正文页脚与资料包。

Neuralink、特斯拉、Minecraft为各公司的商标，本仓库与这些公司无关。新闻照片与论文图未使用，而是重新绘制。字体：IBM Plex Sans KR（Google Fonts，SIL Open Font License）。

---

<a id="ja"></a>

# ニューラリンクはなぜブタとサルの脳にチップを入れたのか

![表紙 — ブロックの原っぱの四人のキャラクターと、ショウジョウバエ・カラス・ブタ・サル、信号がアバボットに集まる](assets/img/cover_4.webp)

**AI研究室解説ダッシュボード · ショウジョウバエ特別編 4** — 文 · Ahn Sangsun（株式会社M-Robo 代表）

イーロン・マスクが立ち上げたニューラリンクが、ブタ（2020）・サル（2021）の脳にチップを埋め込んだ実験を、ショウジョウバエの配線図シミュレーション、カラスの脳研究、テスラの自動運転・YOLO、そして自律飛行ドローンの設計まで **一本の線のパイプ**（感覚 → エンコーダ → 脳/モデル → デコーダ → 行動）で並べ、実際に動かして比べるインタラクティブな日本語解説です。博士 · 助手（ハル）· 初期ショウジョウバエ研究員 · アバボットが進行します。

| ファイル | 内容 |
|---|---|
| [index.html](index.ja.html) | 目次 — 表紙、学習目標、セクションへのショートカット |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.ja.html) | 本編（HTML一枚、インストール不要、約30分） |
| [prompts/](prompts/) | 表紙・場面の絵の生成指示文（Gensparkなどにそのまま貼り付け） |
| `assets/img/` | 受け取った絵を入れる場所（空なら、ページが代わりの表紙を描きます） |

## 言語

このシリーズは韓国語の原本と、外国語版6つで見られます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語であれば、その言語版へ移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## 本編の構成

| セクション | 内容 | 担当する動物 / 事例 |
|---|---|---|
| なぜ動物の脳からだったのか | 安全・解読（事実）＋すぐ反応する手本（解釈）、五行のパイプ比較表 | 全体 |
| 動物脳ダッシュボード | 四つの脳を回転・信号の流れで見る、対象範囲を示したニューロン数の棒グラフ（対数目盛り） | ショウジョウバエ · カラス · ブタ · サル |
| モデルマップ | パーセプトロン · 多層パーセプトロン · CNN/YOLO · デコーダ · 強化学習 · エンドツーエンド | — |
| ① パーセプトロン | 近づくと跳ぶ最小のニューラルネットワーク | ショウジョウバエ（回す） |
| ② CNNとYOLO | 確信度のしきい値、適合率・再現率 | カラス（感じる、判定保留） |
| ③ デコーダ | アナログの脳信号 → デジタルデータ → 脚の動きの予測 | ブタのゲルトルード（読む） |
| ④ 強化学習 | 報酬（バナナスムージー）とQラーニングのポン、RLHFのつながり | サルのパワー（学ばせる） |
| ⑤ end-to-end | カメラからハンドルまでニューラルネットワーク一つ | テスラ FSD v12（比較） |
| 対決 | チャンネルを全部使うか、選んで使うか — ショウジョウバエ80.0% vs アバボット70.0% | サルのポンのデコーダ |
| ⑥ 応用 | 学習した認識＋反射＋非常ルールで自律飛行ドローン、脳信号の外骨格の事例 | ドローン · ロボット |
| 実験結果カード | FlyWire、カラスの「見た」ニューロン、ゲルトルード、BrainEx、パワー、FSD v12（結果の方向だけを写した図） | — |
| 実習編 A〜F | Colabコード、AIプロンプト、用語、たとえのまとめ、出典、教育者のヒント | — |
| 知識索引 · パック | 検索・ミニグラフ、オントロジー・書誌ZIP（JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS） | — |

## 見方

- **GitHub Pages：** Settings → Pages → Deploy from a branch → `main` / `(root)`。すると `index.html` が最初の画面になります。
- **自分のパソコン：** リポジトリをダウンロードし、`index.html` をブラウザで開きます。ファイルは同じフォルダに置いておく必要があります。

## 絵の入れ方

| キー | ファイル | 指示文 | 状態 |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | 完了（1600·960 WebP） |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | 完了（1600·960 WebP） |
| 場面・コマ 5枚 | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | 待機（ページに場所だけあります） |

表紙はWebP 1600×900（220 KB以下）で上のパスに置くと、ページが自動で差し替えます。絵がなくてもページは完成した状態です。

## 正確性の表示

- 黄色のスタンプ（**説明用モデル · 図式 · 例示値 · 概略モデル**）が付いた図は、実際の測定値ではありません。
- ニューラリンク・テスラの「思考を読む」「意識を移す」などの言葉は、当時の会社が明かした**目標**であり、実証された結果ではありません。
- カラスの意識研究は神経指標を示したもので、解釈は議論中のため、対決の判定はしていません。
- 確認が必要な項目（テスラ公式資料との照合、サルのニューロン数の原論文の表、チップの位置の一次資料）は、本編のパックのセクションの「要確認リスト」にあります。

## シリーズ

- ショウジョウバエ特別編 ①〜③：[adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## 出典と表記

主な出典：Dorkenwald ら（2024）*Nature* · Olkowicz ら（2016）*PNAS* · Stacho ら（2020）、Nieder ら（2020）*Science* · Jelsing ら（2006）*J. Exp. Biol.* · Vrselja ら（2019）*Nature* · Herculano-Houzel ら（2007）*PNAS* · Redmon ら（2016）CVPR · Benabid ら（2019）*The Lancet Neurology* · ハンギョレ · KT Enterprise · 東亜サイエンス · CNN · Tom's Guideの報道 · Not a Tesla Appのリリースノート。全リストは本編のフッターとパックにあります。

ニューラリンク・テスラ・マインクラフトは各社の商標であり、このリポジトリはそれらの会社とは関係ありません。記事の写真や論文の図は使わず、新しく描きました。フォント：IBM Plex Sans KR（Google Fonts、SIL Open Font License）。

---

<a id="uz"></a>

# Nima uchun Neyralink cho'chqa va maymun miyasiga chip o'rnatdi

![Muqova — blok dalasida to‘rt personaj, pashsha, qarg‘a, cho‘chqa va maymun, signallar AbaBot ga yig‘iladi](assets/img/cover_4.webp)

**AI laboratoriyasi tushuntirish paneli · Pashsha maxsus son 4** — muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)

Ilon Mask asos solgan Neuralinkning cho‘chqa (2020) va maymun (2021) miyasiga chip qo‘ygan tajribasini, pashsha simlar xaritasi simulyatsiyasi, qarg‘a miya tadqiqoti, Tesla avtonom haydashi va YOLO, avtonom parvoz drone loyihasigacha **bitta quvur** (sezgi → kodlovchi → miya/model → dekoder → harakat) bo‘yicha qatorlab, o‘zingiz ishga tushirib ko‘radigan interaktiv o‘zbekcha tushuntirish. Doktor · yordamchi (Haru) · pashsha tadqiqotchisi · AbaBot olib boradi.

| Fayllar | Mazmun |
|---|---|
| [index.html](index.uz.html) | Mundarija — muqova, o‘rganish maqsadlari, bo‘limlarga havola |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.uz.html) | Asosiy qism (bitta HTML, o‘rnatmasdan ochiladi, taxminan 30 daqiqa) |
| [prompts/](prompts/) | Muqova va sahna rasmlarini yaratish ko‘rsatmasi (Genspark va b. ga to‘g‘ridan-to‘g‘ri nusxalang) |
| `assets/img/` | Olingan rasmlar qo‘yiladigan joy (bo‘sh bo‘lsa, sahifa zaxira muqovani ko‘rsatadi) |

## Til

Bu seriya koreys asl nusxasi va 6 ta tarjima tilida ko‘riladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchidan yoki pastki o‘ng 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi versiyaga o‘tadi. Tarjima manzilidan kirsangiz, o‘sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, shu tilda darhol ochiladi.
- Til fayli `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## Asosiy qism tuzilishi

| Bo‘lim | Mazmun | Mas’ul hayvon / misol |
|---|---|---|
| Nega avval hayvon miyasi | Xavfsizlik va dekodlash (fakt) + tezkor reaksiya beradigan namuna (talqin), besh qatorli quvur solishtirish jadvali | Hammasi |
| Hayvon miyasi paneli | To‘rt miyani aylantirish va signal oqimi bilan ko‘rish, kuchli qamrov ko‘rsatilgan neyron soni ustunlari (logarifmik shkala) | Pashsha · qarg‘a · cho‘chqa · maymun |
| Model xaritasi | Perseptron · ko‘p qatlamli perseptron · CNN/YOLO · dekoder · mustahkamlovchi o‘rganish · end-to-end | — |
| ① Perseptron | Yaqinlashsa sakraydigan eng kichik neyron tarmoq | Pashsha (aylantirish) |
| ② CNN va YOLO | Ishonch chegarasi, aniqlik va to‘liqlik | Qarg‘a (his qildirish, hukm kutilmoqda) |
| ③ Dekoder | Analog miya signali → raqamli ma’lumot → oyoq harakati bashorati | Cho‘chqa Gertruda (o‘qish) |
| ④ Mustahkamlovchi o‘rganish | Mukofot (banan smuti) va Q-o‘rganish pongi, RLHF bog‘lanishi | Maymun Pager (o‘rganish) |
| ⑤ end-to-end | Kameradan rulgacha bitta neyron tarmoq | Tesla FSD v12 (solishtirish) |
| Bellashuv | Barcha kanalni ishlatamizmi yoki tanlab ishlatamizmi — pashsha 80,0% va AbaBot 70,0% | Maymun pong dekoderi |
| ⑥ Amaliyot | O‘rgangan tanib olish + refleks + favqulodda qoida bilan avtonom parvoz drone, miya signali bilan exoskelet namunasi | Drone · robotlar |
| Tajriba natijalari kartalari | FlyWire, qarg‘a neyronlari, Gertruda, BrainEx, Pager, FSD v12 (natijaning faqat yo‘nalishi chizmada) | — |
| Amaliy qism A–F | Colab kodi, AI ko‘rsatmalari, atamalar, o‘xshatishlar, manbalar, o‘qituvchi maslahatlari | — |
| Bilimlar indeksi · to‘plam | Qidiruv · mini graf, ontologiya va bibliografiya ZIP (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS) | — |

## Qanday ko‘rish

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `(root)`. Shunda `index.html` birinchi sahifa bo‘ladi.
- **Kompyuterda:** omborni yuklab, `index.html` ni brauzerda oching. Havolalar ishlashi uchun fayllar bir papkada bo‘lishi kerak.

## Rasm qo‘yish

| Kalit | Fayllar | Ko‘rsatma | Holat |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | Tayyor (1600·960 WebP) |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | Tayyor (1600·960 WebP) |
| Sahna va kadrlar 5 ta | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | Kutilmoqda (sahifada joy bor) |

Muqova WebP 1600×900 (220 KB dan kam) bo‘lib yuqoridagi yo‘lga yuklansa, sahifa avtomatik almashtiradi. Rasm bo‘lmasa ham sahifa tayyor.

## Aniqlik belgisi

- Sariq muhr (**tushuntirish modeli · chizma · misol qiymatlar · taxminiy model**) bor rasmlar haqiqiy o‘lchov emas.
- Neuralink va Teslaning "fikrni o‘qish", "ongni ko‘chirish" kabi iboralari o‘sha paytda kompaniyalar e’lon qilgan **maqsad**, namoyish qilingan natija emas.
- Qarg‘a ong tadqiqoti neyron belgi ko‘rsatgan, talqin bahsli bo‘lgani uchun bellashuvda hukm chiqarilmagan.
- Tekshirish kerak bo‘lgan bandlar (Tesla rasmiy manbalari bilan solishtirish, maymun neyron soni asl maqola jadvali, chip joylashuvining asl ma’lumotlari) asosiy qismning to‘plam bo‘limidagi "Tekshirish kerak ro‘yxati"da.

## Seriya

- Pashsha maxsus son ①–③: [adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## Manbalar va belgilash

Asosiy manbalar: Dorkenwald va boshq. (2024) *Nature* · Olkowicz va boshq. (2016) *PNAS* · Stacho va boshq. (2020), Nieder va boshq. (2020) *Science* · Jelsing va boshq. (2006) *J. Exp. Biol.* · Vrselja va boshq. (2019) *Nature* · Herculano-Houzel va boshq. (2007) *PNAS* · Redmon va boshq. (2016) CVPR · Benabid va boshq. (2019) *The Lancet Neurology* · Hankyoreh · KT Enterprise · Dong-A Science · CNN · Tom's Guide xabarlari · Not a Tesla App reliz eslatmasi. To‘liq ro‘yxat asosiy qism pastki qismida va to‘plamda.

Neuralink, Tesla va Minecraft — tegishli kompaniyalarning savdo belgilari; bu ombor ularga aloqador emas. Gazeta fotosuratlari va maqola rasmlari ishlatilmagan, yangidan chizilgan. Shrift: IBM Plex Sans KR (Google Fonts, SIL Open Font License).

---

<a id="ru"></a>

# Зачем Neuralink ставил чипы в мозг свиньи и обезьяны

![Обложка — четыре персонажа на блочном поле, дрозофила, ворона, свинья и обезьяна, сигналы сходятся к АбаБоту](assets/img/cover_4.webp)

**Панель пояснений AI-лаборатории · Специальный выпуск о дрозофиле 4** — текст · Ahn Sangsun (генеральный директор M-Robo)

Интерактивное пояснение на корейском: эксперименты Neuralink (свинья в 2020, обезьяна в 2021) с чипами в мозгу, симуляция схемы мозга дрозофилы, исследование мозга вороны, автопилот Tesla и YOLO и проект дрона-автопилота — всё в **одной линии** (ощущение → кодировщик → мозг/модель → декодер → действие), которую можно запускать прямо на странице. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот.

| Файлы | Содержание |
|---|---|
| [index.html](index.ru.html) | Оглавление — обложка, цели обучения, переходы по разделам |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.ru.html) | Основная часть (один HTML, открывается без установки, около 30 минут) |
| [prompts/](prompts/) | Промпты для создания обложки и сцен (вставить в Genspark и др.) |
| `assets/img/` | Куда класть готовые картинки (если пусто, страница покажет запасную обложку) |

## Язык

Серия доступна на корейском оригинале и на шести языках.

- Как выбрать: в верхнем меню выберите язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматически: при первом открытии корейской страницы, если язык браузера поддерживается, страница перейдёт на переводную версию. Если открыт адрес переводной версии, она откроется сразу.
- Чтобы открыть сразу на нужном языке, добавьте в конец адреса `?lang=en` (или другой код).
- Файлы переводов имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## Структура основной части

| Раздел | Содержание | Животное / пример |
|---|---|---|
| Почему сначала мозг животных | Факты о безопасности и декодировании (факты) + пример, который сразу реагирует (интерпретация), таблица сравнения конвейеров в пять строк | Всё |
| Панель мозгов животных | Четыре мозга с поворотом и потоком сигналов, столбцы числа нейронов в охвате (логарифмическая шкала) | Дрозофила · ворона · свинья · обезьяна |
| Карта моделей | Перцептрон · многослойный перцептрон · CNN/YOLO · декодер · обучение с подкреплением · сквозная структура | — |
| ① Перцептрон | Простейшая нейросеть, которая прыгает, если приближается | Дрозофила (запуск) |
| ② CNN и YOLO | Порог уверенности, точность и полнота | Ворона (ощущение, решение отложено) |
| ③ Декодер | Аналоговый мозговой сигнал → цифровые данные → предсказание движения ноги | Свинья Гертруда (чтение) |
| ④ Обучение с подкреплением | Награда (банановый смузи), Q-обучение Pong и связь с RLHF | Обезьяна Фазер (обучение) |
| ⑤ end-to-end | Одна нейросеть от камеры до руля | Tesla FSD v12 (сравнение) |
| Поединок | Использовать все каналы или выбирать лучшие — дрозофила 80,0% против АбаБота 70,0% | Декодер для Pong у обезьяны |
| ⑥ Применение | Обученное распознавание + рефлексы + аварийные правила для автономного дрона, пример экзоскелета с сигналами мозга | Дрон · робот |
| Карточки экспериментов | FlyWire, нейрон «видел» у вороны, Гертруда, BrainEx, PhaseR, FSD v12 (схематично, только направление результатов) | — |
| Практикумы A–F | Код Colab, промпты для ИИ, термины, коллекция аналогий, источники, советы преподавателю | — |
| Указатель знаний · пакет | Поиск и мини-граф, онтология и библиография ZIP (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS) | — |

## Как пользоваться

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `(root)`. После этого `index.html` станет первой страницей.
- **На компьютере:** скачайте репозиторий и откройте `index.html` в браузере. Файлы должны оставаться в одной папке, чтобы ссылки работали.

## Куда класть картинки

| Ключ | Файлы | Промпт | Статус |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | Готово (1600·960 WebP) |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | Готово (1600·960 WebP) |
| Сцены и кадры, 5 изображений | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | Ожидает (место на странице уже есть) |

Обложку сохраните как WebP 1600×900 (не более 220 КБ) по указанному пути, и страница подменит её автоматически. Без картинок страница всё равно полностью работает.

## Пометки о точности

- Рисунки с жёлтым штампом (**учебная модель · схема · примерные значения · грубая модель**) не являются реальными измерениями.
- Выражения вроде «читать мысли» и «переносить сознание» у Neuralink и Tesla — это **цели**, которые заявляли компании, а не продемонстрированные результаты.
- Исследование сознания у вороны показало нейронный маркер, но интерпретация ещё обсуждается, поэтому вердикта в поединке нет.
- Пункты, требующие проверки (сверка с официальными данными Tesla, таблица из исходной статьи о числе нейронов обезьяны, исходные данные о положении чипа), перечислены в разделе «Пакет» основной части.

## Серия

- Специальный выпуск о дрозофиле ①–③: [adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## Источники и ссылки

Основные источники: Dorkenwald и др. (2024) *Nature* · Olkowicz и др. (2016) *PNAS* · Stacho и др. (2020), Nieder и др. (2020) *Science* · Jelsing и др. (2006) *J. Exp. Biol.* · Vrselja и др. (2019) *Nature* · Herculano-Houzel и др. (2007) *PNAS* · Redmon и др. (2016) CVPR · Benabid и др. (2019) *The Lancet Neurology* · репортажи Hankyoreh, KT Enterprise, Dong-A Science, CNN, Tom's Guide · примечания к релизу Not a Tesla App. Полный список — внизу основной части и в пакете.

Neuralink, Tesla и Minecraft — торговые марки соответствующих компаний; этот репозиторий с ними не связан. Фото из статей и рисунки из публикаций не используются, все изображения нарисованы заново. Шрифт: IBM Plex Sans KR (Google Fonts, SIL Open Font License).

---

<a id="vi"></a>

# Vì sao Neuralink cấy chip vào não lợn và khỉ

![Bìa — bốn nhân vật trên cánh đồng khối, ruồi giấm, quạ, lợn và khỉ, tín hiệu hội tụ về AbaBot](assets/img/cover_4.webp)

**Bảng giải thích Phòng thí nghiệm AI · Đặc biệt Ruồi giấm 4** — Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

Đây là phần giải thích tương tác tiếng Hàn, đặt thí nghiệm chip Neuralink của Elon Musk trên não lợn (2020) và khỉ (2021), mô phỏng dây nối não ruồi giấm, nghiên cứu não quạ, lái tự động Tesla và YOLO, cho đến thiết kế máy bay không người lái tự hành lên **một dòng đường ống** (cảm biến → bộ mã hóa → não/mô hình → bộ giải mã → hành động) và tự chạy thử. Tiến sĩ · trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt.

| Tệp | Nội dung |
|---|---|
| [index.html](index.vi.html) | Mục lục — bìa, mục tiêu học, đường tắt tới các mục |
| [4_neuralink_animal_brain_ai.html](4_neuralink_animal_brain_ai.vi.html) | Phần chính (một HTML, mở không cần cài đặt, khoảng 30 phút) |
| [prompts/](prompts/) | Chỉ dẫn tạo ảnh bìa và cảnh (dán nguyên văn vào Genspark v.v.) |
| `assets/img/` | Nơi đặt ảnh tạo ra (nếu trống, trang sẽ dùng ảnh bìa thay thế) |

## Ngôn ngữ

Loạt bài này có bản tiếng Hàn gốc và sáu bản ngôn ngữ khác.

- Cách chọn: chọn ở hộp 🌐 ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở ngay.
- Thêm vào cuối địa chỉ kiểu `?lang=en` để mở ngay bằng ngôn ngữ đó.
- Tên file bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/neuralink_animal_brain_ai/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc phần chính

| Mục | Nội dung | Động vật / trường hợp đảm nhiệm |
|---|---|---|
| Vì sao bắt đầu từ não động vật | Hai sự kiện an toàn và giải mã (sự thật) + một ví dụ phản ứng ngay (diễn giải), bảng so sánh đường ống năm dòng | Tất cả |
| Bảng điều khiển não động vật | Xem bốn bộ não xoay và dòng tín hiệu, thanh số nơ-ron theo thang log có làm rõ phạm vi ước tính | Ruồi giấm · quạ · lợn · khỉ |
| Bản đồ mô hình | Perceptron · perceptron đa lớp · CNN/YOLO · bộ giải mã · học tăng cường · end-to-end | — |
| ① Perceptron | Mạng nơ-ron nhỏ nhất nhảy khi thấy đến gần | Ruồi giấm (chạy) |
| ② CNN và YOLO | Ngưỡng độ tin cậy, độ chính xác và độ phủ | Quạ (cảm nhận, hoãn phán quyết) |
| ③ Bộ giải mã | Tín hiệu não tương tự → dữ liệu số → dự đoán chuyển động chân | Lợn Gertrude (đọc) |
| ④ Học tăng cường | Phần thưởng (sinh tố chuối), Pong Q-learning và kết nối RLHF | Khỉ Pager (học) |
| ⑤ end-to-end | Một mạng nơ-ron từ camera đến vô lăng | Tesla FSD v12 (so sánh) |
| Đối đầu | Dùng hết kênh hay chọn lọc kênh — Ruồi giấm 80,0% so với AbaBot 70,0% | Bộ giải mã Pong của khỉ |
| ⑥ Ứng dụng | Máy bay không người lái tự hành bằng nhận diện đã học + phản xạ + quy tắc khẩn cấp, ví dụ ngoại khung điều khiển bằng tín hiệu não | Máy bay không người lái · robot |
| Thẻ kết quả thí nghiệm | FlyWire, nơ-ron quạ báo "thấy", Gertrude, BrainEx, Pager, FSD v12 (sơ đồ chỉ hướng kết quả) | — |
| Bài thực hành A~F | Mã Colab, prompt AI, thuật ngữ, bộ ví von, nguồn, mẹo cho giáo viên | — |
| Chỉ mục tri thức · gói | Tìm kiếm · đồ thị mini, ZIP ontology và thư mục (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS) | — |

## Cách xem

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `(root)`. Khi đó `index.html` sẽ là trang đầu.
- **Trên máy tính:** tải kho về rồi mở `index.html` bằng trình duyệt. Các file phải nằm cùng thư mục để liên kết hoạt động.

## Đặt ảnh

| Khóa | Tệp | Chỉ dẫn | Trạng thái |
|---|---|---|---|
| `cover_index` | `assets/img/cover_index.webp` | [prompts/COVER_00_index.md](prompts/COVER_00_index.md) | Hoàn thành (WebP 1600·960) |
| `cover_4` | `assets/img/cover_4.webp` | [prompts/COVER_4_neuralink.md](prompts/COVER_4_neuralink.md) | Hoàn thành (WebP 1600·960) |
| 5 ảnh cảnh · cắt | — | [prompts/IMG_4_neuralink.md](prompts/IMG_4_neuralink.md) | Đang chờ (chỉ có chỗ trống trên trang) |

Ảnh bìa là WebP 1600×900 (dưới 220 KB), đặt vào đường dẫn trên thì trang tự thay. Không có ảnh thì trang vẫn hoàn chỉnh.

## Ký hiệu độ chính xác

- Hình có dấu vàng (**mô hình minh họa · sơ đồ · giá trị ví dụ · mô hình phỏng chừng**) không phải là số đo thật.
- Các cụm như "đọc suy nghĩ", "chuyển ý thức" của Neuralink và Tesla là **mục tiêu** công ty nêu khi đó, không phải kết quả đã được trình diễn.
- Nghiên cứu ý thức của quạ cho thấy dấu hiệu thần kinh và cách diễn giải vẫn đang bàn luận, nên không đưa ra phán quyết thắng thua.
- Các mục cần xác nhận (đối chiếu tài liệu chính thức của Tesla, bảng số nơ-ron khỉ trong bài gốc, dữ liệu gốc vị trí chip) có trong "Danh sách cần kiểm tra" ở mục gói của phần chính.

## Loạt bài

- Đặc biệt Ruồi giấm ①~③: [adminmrobo/AI_Model_Review_Fruit_fly_special](https://github.com/adminmrobo/AI_Model_Review_Fruit_fly_special)

## Nguồn và cách ghi

Nguồn chính: Dorkenwald và cộng sự (2024) *Nature* · Olkowicz và cộng sự (2016) *PNAS* · Stacho và cộng sự (2020), Nieder và cộng sự (2020) *Science* · Jelsing và cộng sự (2006) *J. Exp. Biol.* · Vrselja và cộng sự (2019) *Nature* · Herculano-Houzel và cộng sự (2007) *PNAS* · Redmon và cộng sự (2016) CVPR · Benabid và cộng sự (2019) *The Lancet Neurology* · Báo chí Hankyoreh · KT Enterprise · Dong-A Science · CNN · Tom's Guide · Ghi chú phát hành Not a Tesla App. Danh sách đầy đủ nằm ở chân trang phần chính và gói.

Neuralink, Tesla và Minecraft là thương hiệu của từng công ty; kho này không liên quan đến các công ty đó. Ảnh báo chí và hình trong bài báo không được dùng, mà vẽ mới. Phông chữ: IBM Plex Sans KR (Google Fonts, SIL Open Font License).
