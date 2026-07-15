# QAX Tiger Illustrations

> 把网络安全内容里的风险、攻击路径、防御动作和证据链，变成黄蓝蜡笔风格的安全小虎正文配图。
>
> 16:9 横版 | 安全小虎 IP | 彩铅/油画棒质感 | 网络安全科普 | Codex Skill

## 这个仓库是什么

QAX Tiger Illustrations 是一个 Codex Skill，用来为网络安全文章、攻防分析、漏洞说明、日志研判、威胁建模、零信任、身份认证、应急响应和安全方法论内容设计正文配图。

本项目基于 [Ian Xiaohei Illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations) 的 skill 结构和工作流进行改造：保留“认知锚点 -> shot list -> 单图生成 -> QA”的核心方法，将原项目的小黑 IP、黑白手绘画风和通用内容场景，替换为 QAX 安全小虎、黄蓝蜡笔画风和网络安全专业场景。上游归属和派生说明见 [NOTICE.md](NOTICE.md)。

核心目标不是做传统安全架构图，而是先找到文章中的认知锚点，再让安全小虎通过核验、阻断、修补、隔离或取证等动作，把一个安全关系画清楚。

默认视觉 IP 是一只黄蓝白配色的拟人小虎：额头三段深蓝纹、深蓝眼罩纹、白色颊毛、深蓝 Polo 衫和条纹尾巴。它亲和、可靠、专业，并且必须参与画面的核心安全动作。

## 适合的内容

- 漏洞成因、利用路径和修复建议
- 攻击链、钓鱼、横向移动和数据外传
- 日志研判、告警聚合、溯源和取证
- 零信任、MFA、最小权限和身份认证
- 应急响应、隔离、恢复和复盘
- 安全运营、合规、风控和安全方法论

不适合用它制作真实攻击操作教程、密集产品仪表盘、复杂正式架构图或需要精确可编辑的矢量图。

## 视觉风格

- 明亮安全黄、钴蓝、藏蓝和暖白为主，橙红只作风险提醒
- 深蓝粗蜡笔轮廓，明显彩铅或油画棒颗粒
- 白色或极浅背景，一图只解释一个安全关系
- 小虎承担巡检、验证、阻断、修补、隔离、取证或恢复动作
- 中文标注控制在 3-6 处，每处尽量 2-8 个字
- 不使用光滑矢量、3D 塑料、照片、动漫或赛博霓虹风格
- 不做密集 PPT 信息图，不自动添加标题、Logo 或水印

角色基准图：

![QAX 安全小虎](qax-tiger-illustrations/assets/tiger-fullbody-transparent.png)

## 示例效果

### 传统渗透测试三大困境

![传统渗透测试三大困境](examples/images/01-three-pains.png)

### 四智能体端到端闭环

![四智能体端到端闭环](examples/images/02-four-agent-loop.png)

### 浏览器攻克业务逻辑

![浏览器攻克业务逻辑](examples/images/03-browser-logic.png)

### 插件与知识生态持续进化

![插件与知识生态持续进化](examples/images/04-evolving-ecosystem.png)

### 从平时到战时

![从平时到战时](examples/images/05-peacetime-wartime.png)

### 发现、整改、复测闭环

![发现、整改、复测闭环](examples/images/06-closed-loop-scale.png)

这些图片由本 skill 使用角色基准图生成并通过 QA，用于校准角色身份、蜡笔材质、文字密度和安全动作，不应被当成固定构图模板。

## 安装

```bash
git clone https://github.com/super480-claw/qax-tiger-illustrations.git
cd qax-tiger-illustrations
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R ./qax-tiger-illustrations "${CODEX_HOME:-$HOME/.codex}/skills/"
```

调用：

```text
Use $qax-tiger-illustrations 为这篇漏洞分析生成 4 张安全小虎正文配图。
```

## 怎么用

只做配图规划：

```text
Use $qax-tiger-illustrations 先不要生图。
分析下面这篇网络安全文章，输出 5 张 shot list。
每张写清放置位置、核心安全概念、构图、小虎动作、关键道具和中文短标注。

<粘贴文章>
```

直接生成：

```text
Use $qax-tiger-illustrations 把下面这篇应急响应复盘生成 4 张 16:9 正文配图。
保持安全小虎角色一致、黄蓝蜡笔质感、一图一个核心关系。

<粘贴文章>
```

修复角色走样：

```text
Use $qax-tiger-illustrations 修复这张图中的小虎形象。
保持构图和安全含义不变，恢复额头三段蓝纹、蓝色眼罩纹、白颊毛、蓝色 Polo 衫和条纹尾巴。
```

更多调用方式见 [examples/prompts.md](examples/prompts.md)。

## 工作流程

1. 提炼风险、攻击动作、防御动作、证据链和状态转折
2. 选择值得配图的认知锚点，而不是平均插图
3. 输出 shot list，每张图只选一个安全关系
4. 选择防线、攻击路径、取证、修补、隔离、信任检查或协作构图
5. 让小虎承担核心安全动作
6. 每张图单独生成，并使用角色基准图校准身份
7. 检查角色锚点、蜡笔画风、中文可读性和安全语义
8. 保存最终图片并报告用途和路径

## 目录结构

```text
.
├── README.md
├── LICENSE
├── NOTICE.md
├── examples/
│   ├── prompts.md
│   └── images/
│       ├── 01-three-pains.png
│       └── ...
└── qax-tiger-illustrations/
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    ├── assets/
    │   └── tiger-fullbody-transparent.png
    └── references/
        ├── tiger-ip.md
        ├── style-dna.md
        ├── composition-patterns.md
        ├── prompt-template.md
        └── qa-checklist.md
```

真正需要安装到 Codex 的是 `qax-tiger-illustrations/` 子目录。

## 注意事项

- 参考图和 prompt 锚点必须同时使用，不能只依赖图片相似度。
- 攻击、数据和信任流向必须专业准确，不要为了可爱牺牲语义。
- 如果移除小虎后图仍完全成立，说明角色只是装饰，应重写构图。
- 图片中的中文越短越稳定；错字多时减少文字并重生成。
- 不在图中放入真实账号、密钥、内部地址或可直接滥用的攻击细节。

## 上游与许可

本项目的 skill 组织方式和初始工作流派生自 [Ian Xiaohei Illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations)，感谢 Ian 的开源工作。派生说明见 [NOTICE.md](NOTICE.md)。

代码和文档继续遵循仓库中的 MIT License。原始版权声明保留在 [LICENSE](LICENSE) 中。
