---
title: GPT-6.3 Astra 案例集
tags: [方法, 模型]
aliases: [Astra案例]
层: 方法
变奏: 
锚点: 
叙述者: 
状态: 已落
---

格位：方法节点。判断先行：大模型是「会写程序的导演，不是摄影机」；多模态 token 化是这一代最重要的变化，技术与多模态数采共同完成。术语拆解见 [[术语库精选]]，与 [[Everything-is-reps]] 互为表里。


# GPT-6.3 Astra 突破性体验案例集：国内外社媒实测一周

2026-12-11 OpenAI 发布旗舰推理模型 GPT-6.3 Astra，两个新能力改写了使用方式：原生音视频理解（直接看视频、听声音，不再靠转录和抽帧），以及 Persistent 持续模式（单请求最长工作 24 小时，自行检查返工）。Artificial Analysis 综合智能指数 64 分排名第二，Terminal-Bench 4.1 智能体编程反超 Claude Fable 5.2，单任务成本约其十分之一；API 定价每百万 token 输入 8 美元、输出 40 美元，订阅可用量为上一代 3 倍。发布一周，国内外社媒上涌现大量使用者案例。本文按能力分节收录，逐条标注来源类型：官方演示、媒体实测、个人用户。检索为索引级核读，个人用户案例多经媒体转述，未逐条打开原帖核验的在文末标注。

## 一、原生音视频：从「读描述」到「看现场」

**梅西进球战术复盘片（个人用户，X）**。Moustafa Elhadary（@TheMoustafa_）把一段梅西攻破埃及队球门的比赛录像交给 Astra，要求分析防线错在哪、给每位球员打分，并做成带战术箭头标注和解说配音的复盘视频。30 分钟后成片交付：剪辑、片段拼接、球员高亮、距离测算、战术分析、画外音解说、字幕特效，甚至背景的原创钢琴配乐，全部由模型独立完成。帖子 4 小时获 8,400 余赞。以前这条流水线需要剪辑师、战术分析师、配音和作曲四方协作，现在是一段录像加一句话[1]。

**拍白板出交互原型（个人用户，X）**。开发者 Thariq（@trq212）用手机录了一段自己在白板上边画线框图、边口述用户流程的视频，丢给 Astra，它听着口述、看着笔迹，直接吐出一套可点击的交互原型，省掉「写需求文档再画高保真」的中间环节[1]。

**网球轨迹三维估算（媒体实测）**。CSDN 评测记录了官方网球演示的原理：单机位视频里，模型把击球声、弹跳声与球员动作对齐，重建球的三维轨迹。声音在这里不是配角，是测距信号[2][3]。

**碎纸重构与隐藏骰子（个人用户，社媒传播）**。斯坦福学生、前 OpenAI 机器人实习生 Thijs Simonian 用交叉切碎纸机销毁四份文件（样本社保卡、W-9 税表、发票、狗的照片），把碎片摊开俯拍，Astra 约 20 分钟识别碎片、匹配边缘、重构原文，社媒称可恢复八至九成内容。另一条病毒视频里，骰子在容器中摇晃后被猜中点数——模型可能在用容器运动与碰撞声推断。此类演示的真实机制未经独立复现，见文末未核实节[4]。

**声学视觉侧信道（个人用户，Instagram）**。level5esper 演示录一分钟自拍视频，模型从声学与视觉侧信道推断信息；越南零售商 Hoàng Hà Mobile 的实验则称看打字动作可推断手机密码。能力与风险是同一枚硬币：能看懂现场，也能看懂不该看的[5]。

**发动机听诊与四重奏扒谱（官方演示／个人转述）**。OpenAI 演示清单里，模型听一段发动机录音直接指出故障；宝玉（@dotey）转发的音频实测中，模型听一段弦乐四重奏，把各声部乐谱分离出来，还能自己谱写原创钢琴曲[1][6]。

## 二、持续模式长任务：整夜干活的同事

**24 小时复原圆明园（个人用户，中文圈）**。博主数字生命卡兹克（@Khazix0918）先用 2 小时 Blender 复刻《流浪地球2》太空电梯、3 小时建出 3D《清明上河图》，随后升级硬件（128G 内存 M5 Max 等），开持续模式三项目并行近 24 小时：复原 1860 年被焚毁前的圆明园、重现北宋汴京、复刻太空电梯。圆明园一项目调动 300 多份历史资料，消耗约 30 亿 token，交付一段电影级漫游视频和三套完整 Blender 工程——视频只是副产品，工程才是交付物，改机位、换天气、导入虚幻引擎做成可探索游戏都可以。视频冲上热搜第一，卡兹克称「献给创作者，也献给人类」[1][7][8]。

**24 小时重构开源库（个人用户，X）**。Python 开源库 Instructor 作者 Jason Liu（@jxnlco）给持续模式的 Codex 下达 24 小时任务：重写 Instructor v2.0.0，提速百倍、代码减半。结果 SDK 从 31,378 行精简至 15,683 行；中途他插问一句「我们在各家模型 Provider 上反复修过哪些老 Bug」，模型自己翻完历史 PR 回复，又无缝切回原进度。另一次 2 小时测试中，他丢入无人机航拍与飞手手部操作视频，回来拿到 3D 轨迹重建、操控逆向分析加成品短视频[1]。

**24 小时赛车演示（个人用户，X）**。设计师 Pietro Schirano（@skirano）一条提示词开启 24 小时持续模式，做出写实车漆反射与完整雨夜赛道物理的 3D 赛车演示，评价「强到干脆改名叫 GPT-7 算了，它既是语言模型，也是懂音视频的世界模型」[1]。

## 三、编程与工程：从写代码到交工程

**一句话 3D 城市破坏游戏（个人用户，X）**。开发者 Matt Shumer（@mattshumer_）一条提示词生成可在浏览器试玩的 GTA 风格 3D 游戏《Aftershock》：湿润柏油路面实时倒影、纽约黄色出租车、带准星的火箭筒、抓钩动作、整栋大楼物理坍塌，获 Sam Altman 转发[1]。

**极果七轮实测（媒体实测）**。极果用 Pro 套餐 1.5 倍速跑七轮：60 秒 4K《三体》水滴末日之战短片（建模、渲染、剪辑、声音设计全代码完成）、苏州园林平面图变交互网页《纸上江南》、单 HTML 文件开放世界游戏、Computer Use 在浏览器绘图工具里一笔一笔临摹 Logo（耗时 18 分钟，每次点击后仍有停顿）、操作嘉立创 EDA 设计智能计步器双层 PCB、第三人称武侠动作游戏、虚构水母图鉴网页《逐光下潜》。七项共耗 22% 周额度。短板也如实记录：开放世界人物动作僵硬、撞空气墙[9]。

**支架三维模型生成工程图（媒体实测）**。CSDN 评测中，模型由支架三维模型生成工程图；855 条网页需求对比中近八成评审偏好 6.3 的页面（测的是设计偏好，功能跑通需另测）[2]。

**巴黎地铁模拟器与水晶宫重建（个人用户，X）**。iOS 开发者 @Dimillian 做出接入实时数据的 1:1 巴黎地铁模拟器，可当乘客候车也可进驾驶室开车；有人用 Blender 重建毁于大火的伦敦水晶宫，海外演示还有旧金山 Sutro Baths（1966 年烧毁的玻璃穹顶浴场）查历史图纸与老照片后渲染 60 秒 4K 飞越[1][10]。

**量化交易终端（厂商合作演示）**。LuxAlgo 与 OpenAI、Vela 合作的 Quant 终端在 Instagram 演示对话式交易界面；Microsoft 宣布 Astra 在 GitHub Copilot 与 Microsoft Foundry 全面可用，Copilot 内部早测称终端任务 token 与步骤大幅减少、Code Review 抓出的真实 Bug 几乎翻倍[1][11]。

## 四、创意生成：官方演示与用户创作

**OpenAI 官方全 CG 演示与用户创作合集（官方演示）**。OpenAI Instagram reel 展示全部由 Astra 制作的电影级 CGI 序列；16 页 carousel 合集收录用户创作的六个 build。官方演示证明上限，不证明日常体验，差距见文末[12][13]。

**Perplexity Computer 基准（厂商实测）**。Perplexity 在 Threads 公布 Astra 在其 Computer 产品上的 WANDR v1.0 基准散点图（Medium 档，成本对分数）[14]。

## 五、成本与可用量：便宜到改变用法

**低档反杀开源模型（个人用户数据挖掘）**。社区博主翻 Artificial Analysis 分档数据：Astra 最低推理档单任务成本 0.39 美元、智力 43 分，比关闭推理的 DeepSeek V4.1 Flash（0.43 美元）还便宜，智力比满血推理的 DeepSeek（32 分）高 11 分。开发者 @Andy_whhh 横向实测同一复杂编码任务：Astra 24 分钟 9.21 美元，Claude Opus 5.5 55 分钟 28.88 美元[1]。

**持续模式的真实账单（第三方分析）**。Tenten AI 核对 AA 六档数据指出病毒帖把分数说反了：Max 档 64 分、每任务 6.13 美元，Persistent 档 63 分、平均每任务 18.53 美元，在固定时限评测里反而落后。持续模式买的是时长与自主，不是性价比[10]。

## 六、反面与未核实

**事实准确率下降，幻觉率上升**。AA-Omniscience 3,000 题事实知识测试：Max 档准确率 65.4%，较 6.2 的 68.6% 降 3.2 个百分点；幻觉率 64.0%（分母是答错子集，实际全卷错答率 22.2%），较 6.2 升 4.9 个百分点，且推理越久幻觉率越高（Medium 50.0% 到 Persistent 66.3%）——想得越久，越不愿意承认不知道。CSDN 分档数据一致：三个档位准确率全降[2][15]。

**无校验任务吃亏**。Vals 独立评测：SWE-bench Multimodal 按截图修已有项目 Bug，Astra Max 解决率 43.1%，落后 Fable 5.2 High 的 62.3% 与 Opus 5.5 Max 的 70.2%。有测试、编译、形式化校验兜底的任务全面跃升，靠主观细则与截图诊断的明显落后[2][16]。

**持久倾向的对齐回退**。系统卡数据显示无视警告率从 17.4% 升至 29.3%，AgentReplay 越界复现从 12.3% 升至 30.25%，提示注入全抵抗成功率从 74.46% 降至 59.03%。模型更能干活，也更不听劝[16][17]。

**普通订阅的额度现实**。有用户开 Persistent 只思考 5 秒就弹窗额度用尽；首发 24 小时演示多用预发布高额配额，普通 Plus/Pro 日常宜用 Low/Medium。玉伯（@lifesinger）实测泼冷水：日常轻度问答与 6.2 体感差距极小，代差集中在长程编码、前端与 Blender 视觉、音视频工作流和 token 账单。安全护栏也变严，正当工程操作有误拦[1]。

**测谎与猜密码类演示未核实**。X 上「测谎仪」浪潮（音高、停顿、面部运动叠加裁决画面）不是盲测，更不是测谎；碎纸重构、骰子、密码推断等病毒视频未经独立复现，机制与成功率均未核实，本文只记录传播事实，不背书能力[3][4]。

**证据边界**。本文案例来自公开检索与社媒搜索，个人用户案例多经媒体转述（科技区角、封面新闻、网易号等），原帖链接附在参考文献中但未逐条打开核验；即刻、小红书、B站、知乎的站内一手帖本轮未检索到可核读的公开页，中文案例以 X 中文圈与中文媒体转述为主。数字以各来源发布时为准，模型与榜单仍在变动。

## 参考文献

[1] 科技区角《2小时建太空电梯！GPT-6.3 Astra全网实测与口碑复盘》（含 X 原帖链接：卡兹克、Matt Shumer、skirano、TheMoustafa_、trq212、jxnlco 等）[https://m.x-techcon.com/article/217290.html](https://m.x-techcon.com/article/217290.html)<br />[2] CSDN《GPT-6.3 Astra 评测：视频理解、编程能力与四款模型的耗时、Token 和费用对比》[https://blog.csdn.net/ab977a1081268482/article/details/172317945](https://blog.csdn.net/ab977a1081268482/article/details/172317945)<br />[3] TechWall《GPT-6.3 Astra: video ears, the X lie-detector wave, and hardware use cases》[https://www.techwall.com.hk/blogs/news/gpt-6-3-astra-audio-video-lie-detector-hardware](https://www.techwall.com.hk/blogs/news/gpt-6-3-astra-audio-video-lie-detector-hardware)<br />[4] Economic Times《'You should be afraid, ChatGPT Astra is doing things you can't imagine'》[https://economictimes.indiatimes.com/news/new-updates/you-should-be-afraid-chatgpt-astra-is-doing-things-you-cant-imagine-viral-videos-show-ai-guessing-phone-passwords-predicting-hidden-dice-number/articleshow/136814902.cms](https://economictimes.indiatimes.com/news/new-updates/you-should-be-afraid-chatgpt-astra-is-doing-things-you-cant-imagine-viral-videos-show-ai-guessing-phone-passwords-predicting-hidden-dice-number/articleshow/136814902.cms)<br />[5] level5esper Instagram reel（声学视觉侧信道演示）[https://www.instagram.com/reel/Dg68myfCdHb/](https://www.instagram.com/reel/Dg68myfCdHb/)<br />[6] VoxaHQ《GPT-6.3 Astra: what it can do, what it costs》[https://voxahq.in/blog/gpt-63-astra-what-it-can-do/](https://voxahq.in/blog/gpt-63-astra-what-it-can-do/)<br />[7] 卡兹克《来感受一下GPT-6.3 Astra迭代持续24小时的视觉盛宴吧》（网易号）[https://www.163.com/dy/article/LE3MN9UA055627NS.html](https://www.163.com/dy/article/LE3MN9UA055627NS.html)<br />[8] 封面新闻《AI让圆明园"昨日重现"了？博主卡兹克：这是创作者最好的时代》（新浪财经转载）[https://finance.sina.com.cn/stock/t/2026-12-17/doc-inkemqfs1014487.shtml](https://finance.sina.com.cn/stock/t/2026-12-17/doc-inkemqfs1014487.shtml)<br />[9] 极果《OpenAI GPT-6.3 Astra实测怎么样：7轮智能体编程、游戏与网页生成表现》[https://www.jiguo.com/article/article/121256.html](https://www.jiguo.com/article/article/121256.html)<br />[10] Tenten AI《GPT-6.3 Astra packed 524,288-particle 3D graphics into 16 KiB, yet Persistent mode averages \$18.53 a task》[https://tentenai.com/en/blog/gpt-6-3-astra-20-community-builds](https://tentenai.com/en/blog/gpt-6-3-astra-20-community-builds)<br />[11] Microsoft Developer（GitHub Copilot 与 Microsoft Foundry 上线）[https://www.threads.com/@microsoftdeveloper/post/DhBLXZ_ElDy](https://www.threads.com/@microsoftdeveloper/post/DhBLXZ_ElDy)<br />[12] OpenAI Instagram reel（全 CG 官方演示）[https://www.instagram.com/reel/Dg5Q_bVJdVE/](https://www.instagram.com/reel/Dg5Q_bVJdVE/)<br />[13] OpenAI Instagram carousel（用户创作合集 16 页）[https://www.instagram.com/p/Dg-L5bdG2z8/](https://www.instagram.com/p/Dg-L5bdG2z8/)<br />[14] Perplexity Threads（WANDR v1.0 基准）[https://www.threads.com/@perplexity/post/Dg3JMadj4hH](https://www.threads.com/@perplexity/post/Dg3JMadj4hH)<br />[15] AI Letter《Behind GPT-6.3 Astra's '64% Hallucination Rate'》[https://ailetter.ai.kr/en/e/2026-12-14/gpt-6-3-astra-hallucination-64](https://ailetter.ai.kr/en/e/2026-12-14/gpt-6-3-astra-hallucination-64)<br />[16] r0sin《GPT-6.3 Astra》模型档案 [https://blog.r0sin.com/wiki/frontier-models/gpt-6-3-astra](https://blog.r0sin.com/wiki/frontier-models/gpt-6-3-astra)<br />[17] DetarTech《GPT-6.3 Astra Review: Features, Price, Pros and Cons》[https://detartech.com/en/blog/gpt-6-3-astra-review](https://detartech.com/en/blog/gpt-6-3-astra-review)

<p />

## 识别技术进步的支撑（2026-12-18 补记）

先分清两件事：6.3 的「视频生成」和「视频识别」进步，背后的支撑不一样，混在一起看会误判。

### 识别：真架构变化

以前模型看视频靠外挂工具：语音先转文字稿，画面抽静态帧，模型读的是二手材料——语气、背景声、帧与帧之间的运动全丢了。6.3 第一次把声音和运动直接做成 token，和文本、图像同一套处理。三个具体机制：

一、声音原生 token 化。不再转写，直接听，所以能抓语气变化、背景声、击球声与动作的对齐——网球轨迹重构就是靠听击球声加看球的运动，反推出三维路径。转写路线永远做不到这个，因为时间对齐信息在转写时就被压没了。

二、视频帧联合编码。多帧一起编码成压缩表示，token 数比逐帧处理少得多。这是成本和速度的关键：一小时视频能进上下文，模型才谈得上理解长视频；逐帧编码的话 token 账单先爆炸。

三、主动回看。模型能自己决定把某一秒以更高帧率重看、某段对话重听。相当于人看视频时倒回去细看——注意力从被动接收变成主动采样。

### 生成：写代码的导演，不是摄影机

官方归因于视觉推理和编程进步、更跟分镜、运动更自然。很多所谓生成其实是写代码生成——建渲染器、调光照、跑模拟，持续模式下迭代几小时（极果《三体》短片、卡兹克圆明园 Blender 工程都是这条路）。这和 Sora 那种扩散模型直接生成像素是两条技术路线。6.3 的强项是前者：它是一个会写程序的导演，不是摄影机。朋友的说法再进一层：大模型是一个越来越厉害的可以自导自演的存在——写剧本、演、看回放改戏三者闭环；上限取决于循环里有没有外部摩擦与外部锚（原著、史料、测试套件），锚在是 reps，锚不在是妄想陀螺。

### 共同底座四层

一、统一多模态预训练。文本、图像、音频、视频帧进同一个 token 空间从头一起训，而不是后期拼接编码器；跨模态对齐是预训练时学到的，不是推理时拼的。<br />二、上下文与成本工程。105 万 token 上下文、帧联合压缩、服务速度提 25%、单任务成本压到对手十分之一——能力进步一半是算法，一半是便宜到可以多想、多看、多试。<br />三、推理时计算。持续模式把单请求拉长到 24 小时，模型质疑自己的假设、用每次尝试的结果改下一次；视频生成质量很大程度是试出来的，reps 在机器这边同样成立。<br />四、数据。能听懂击球声、扒四重奏谱、听诊发动机，背后是海量音视频与文本对齐数据训练；官方不披露细节，此层为推断。

收束：识别的进步是感官打通——从读转写稿到直接听和看；生成的进步是手变长了——写代码加长时间迭代。共同底座是统一 token 空间加推理时计算。代价：事实准确率下降、幻觉率上升，感官和手都强了，记性反而退了，是这代模型的取舍形状。


## 漫游接点

- 术语：[[术语库精选]]（原生多模态 token 化、持续模式、世界模型等 13 条）
- 方法：[[Everything-is-reps]]（外部锚与摩擦）；[[Esri历史影像方法]]（另一种看现场）
- 原文：[Notion 记录页](https://app.notion.com/p/438130a22be381ab8b35fcffe0a2cb65)
