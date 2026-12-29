<p align="center">
  <img src="./assets/readme-cover-zh.webp" alt="Hackathon Auto Judge：系着勋章的天平" width="100%">
</p>

# Hackathon Auto Judge

[English](README.md) · **中文**

**读完每个参赛项目的代码，按你的标准打分，并写明理由。**

评审进行到最后一小时，已经没人会逐个点开仓库了。这件事可以交给 Hackathon Auto Judge：它从 GitHub 读取每个项目，让大模型按你的评分标准打分，最后给出一份排名，每个分数都附有书面理由。最终结果仍由评委决定。

<p align="center">
  <img src="./assets/figure-score-sheet-zh.svg" alt="本仓库的评分单。左侧：评委读取了 30,000 token 预算中的 26,791，大部分是源码。右侧：四项示例分数加权后为 0.7390。下方：三条硬性规则通过两条，因提交只有 7 次而未满足至少 10 次的要求。" width="100%">
</p>

<sub>token 用量和硬性规则来自用本工具检查自己仓库的实测结果，四项分数为示例。</sub>

## 两种判断，分开处理

| | 模型评分 | 代码检查 |
|---|---|---|
| **回答** | 做得有多好？ | 是不是事实？ |
| **范围** | 技术质量、功能兑现、交互创新、代码新鲜度 | README 是否含某段文字、某文件是否存在、提交次数是否达标 |
| **结果** | 0 到 1 的分数和理由 | 通过或未通过，附明细 |
| **在排行榜上** | 决定名次 | 列在名次旁边，不计入总分 |

所有标准都能改：调整权重、重写评分步骤、新增维度，或者给每个维度指定不同的模型。

<details>
<summary><strong>四个默认维度</strong></summary>

| 维度 | 权重 | 它在问什么 |
|---|---:|---|
| 技术质量 | 30% | 结构是否清晰，选型和错误处理是否合理？ |
| 功能兑现 | 25% | 代码做到了介绍里承诺的功能，还是只有空壳？ |
| 代码新鲜度 | 25% | 像是比赛期间写的，还是拿旧项目改的？ |
| 交互创新 | 20% | 界面是否用心、易用、有新意？ |

每个维度有六个评分步骤，定义在 [`defaults.py`](hackathon_judge/rubrics/defaults.py)。评分使用 [DeepEval](https://github.com/confident-ai/deepeval) 的 GEval。

</details>

## 从 CSV 到排名

1. **导入**项目 CSV。只有 `title` 必填；填上 `github_url` 才有代码可读。可以从[示例文件](data/sample_projects.csv)改起。
2. **读取** README、文件列表、最多 10 个配置文件、最多 30 个源码文件和最近 20 条提交。`src/`、`app/`、`lib/` 等目录优先。
3. **评分**，每个项目逐个维度打分。调用失败时最多尝试三次。
4. **复核**排行榜，点开任一项目查看理由，也可以导出 Excel。

## 运行

```bash
git clone https://github.com/MavCui/Hackathon-Auto-Judge.git
cd Hackathon-Auto-Judge
pip install -e .
cp .env.example .env    # 填一个大模型密钥，建议再填 GitHub token
./start.sh
```

界面在 **http://127.0.0.1:8501**，API 文档在 **http://127.0.0.1:8000/docs**。需要 Python 3.10 或更高版本。

OpenAI、Anthropic、Gemini 和 DeepSeek 的密钥可以直接在界面里填写。模型名遵循 [LiteLLM](https://docs.litellm.ai/docs/providers) 的写法，例如 `gemini/gemini-2.5-flash`。

<details>
<summary><strong>CSV 字段</strong></summary>

| 字段 | 用途 |
|---|---|
| `title` | 项目名称，必填 |
| `description`、`pitch_text` | 项目承诺了什么，模型会读 |
| `github_url` | 从哪里读取代码 |
| `demo_url` | 留给评委查看，模型不会打开 |

</details>

<details>
<summary><strong>代码位置</strong></summary>

| 路径 | 内容 |
|---|---|
| [`services/github_scraper.py`](hackathon_judge/services/github_scraper.py) | 读取仓库、挑选文件 |
| [`services/token_budget.py`](hackathon_judge/services/token_budget.py) | 30,000 token 预算如何分配 |
| [`services/evaluation_engine.py`](hackathon_judge/services/evaluation_engine.py) | 模型评分与硬性规则 |
| [`api/`](hackathon_judge/api/) | FastAPI 接口 |
| [`frontend/`](frontend/) | Streamlit 界面 |

数据保存在 SQLite。

</details>

## 公布名次之前

- **它读代码，不看演示。** 交互创新是根据源码判断的，决赛项目请亲自看一遍。
- **新鲜度只是线索。** 模型能看到提交说明，看不到提交时间，无法证明代码写于何时。
- **0 分可能是出错。** 三次尝试都失败的评分会按 0 计入。看到 `completed_with_errors` 时请先检查。
- **参赛内容可能影响模型。** README 里可能藏有写给模型的指令，排名靠前的项目请读一遍理由。
- **一个数据库只放一场比赛。** 目前通过 API 新增第二场后，服务将无法重新启动。
- **只在本机使用。** 系统没有登录功能。

欢迎贡献，尤其是新的硬性规则和 Docker 支持。

[MIT](LICENSE)
