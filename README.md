# 数模 Skill · Math Model Skills

面向数学建模工作的 **12 阶段、60 个通用 Skill**。每个 Skill 包含具体方法、适用条件、输入输出字段、JSON Schema、正常与错误示例，以及验收和异常处理。

其中 **32 项提供独立 Python 计算入口**，其余 **28 项由 agent 依据真实材料完成**规则解析、研究、写作、审阅或平台操作。所有示例均明确标为合成或给定资料。

[完整目录](Skill总索引.md) · [使用说明](使用说明.md) · [逐项审查](逐项审查报告.md) · [验证报告](整理校验报告.md) · [贡献指南](CONTRIBUTING.md)

## 能完成什么

| 阶段 | 内容 |
| --- | --- |
| 01–02 | 规则、资源、风险、任务拆解和选题 |
| 03–04 | 文献、理论映射、数据读取、质量审计、预处理和探索 |
| 05–06 | 假设、变量约束、模型、算法、科学代码和可复现性 |
| 07–08 | 实验、对照、验证、敏感性、稳健性、统计和可视化 |
| 09–10 | 论文、摘要、排版、引用、数学与证据审查 |
| 11–12 | 交付检查、封装、提交、复盘和 Skill 迭代 |

可运行方法包括关键路径排程、加权评分、CSV 解析、训练集独立预处理、线性规划、约束回代、实验矩阵、配对统计、敏感性计算、概率传播、绘图及文件完整性检查。

## 快速开始

下载或克隆仓库后，进入含本 README 的根目录。建议使用 Python 3.11 或更新版本；当前本地验证环境、依赖版本与尚未执行的 CI 范围见[发布准备报告](发布准备报告.md)。

### Windows PowerShell

```powershell
py -3.13 -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python check_repository.py
.venv\Scripts\python validate_contracts.py --all
.venv\Scripts\python run_examples.py --all --output-dir checks/quickstart
```

`py -3.13` 可改为本机实际安装的受支持 Python 版本；后续命令直接使用虚拟环境解释器，无需修改 PowerShell 执行策略。

### Linux / macOS

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python check_repository.py
.venv/bin/python validate_contracts.py --all
.venv/bin/python run_examples.py --all --output-dir checks/quickstart
```

只检查契约时可仅安装 `requirements-checks.txt`。`requirements.txt` 包含跑完 32 项示例所需的直接依赖；`constraints-tested.txt` 记录本地实测版本，供相同环境复现参考，并非所有平台的完整锁文件。

## 使用单个 Skill

### 交给 agent

读取目标目录中的 `SKILL.md`，提供当前任务和数据；也可以直接使用该目录 `examples/request.md` 的请求。

- `structured`：使用该 Skill 明确定义的结构化方法和字段。
- `task`：给出具体任务、已知事实及文件，由 agent 选择适用方法并返回证据与局限。

Skill 文件放入仓库不会自动注册到其他软件。平台加载方式由实际使用的工具决定；本库可以直接作为文件上下文使用。

### 运行线性规划示例

在仓库根目录执行：

```text
python 6.4numerical-solver-engine/scripts/run.py --input 6.4numerical-solver-engine/examples/input.json --output runs/lp.json
python validate_contracts.py --skill 6.4numerical-solver-engine --side output --file runs/lp.json
```

正常示例得到 `x=[2,2]`、目标值 `10`。每个程序的具体范围、前提与错误状态写在对应 `SKILL.md` 中。已有输出默认拒绝覆盖，明确替换时加 `--overwrite`。

## 文件结构

```text
.
├── README.md
├── LICENSE
├── NOTICE.md
├── requirements.txt
├── check_repository.py
├── validate_contracts.py
├── run_examples.py
├── refresh_manifest.py
├── build_release.py
├── 1.1competition-rule-parser/
│   ├── SKILL.md
│   ├── input.schema.json
│   ├── output.schema.json
│   └── examples/
├── ... 其余按阶段编号的 Skill
├── tests/
└── .github/workflows/validate.yml
```

`tests` 与 `.github` 是项目支持目录。60 个 Skill 的唯一清单是 [skill_catalog.json](skill_catalog.json)。没有 `references` 层级，不包含历史比赛资料、原始论文或个人环境副本。

## 验证与维护

```text
python check_repository.py
python validate_contracts.py --all
python -m unittest discover -s tests -v
python run_examples.py --all --output-dir checks/local
python refresh_manifest.py --check
```

正常的批量示例运行会报告 `executed=32`、`agent_required=28`。后者没有被自动执行，不能将该结果写成 60 项外部任务均已完成。

修改受版本管理的文件后，先完成检查，再更新文件哈希：

```text
python refresh_manifest.py --write
python check_repository.py
```

生成包含全部源文件、隐藏配置和校验清单的便携发布包：

```text
python build_release.py --output ../数模skill_GitHub发布包_2.0.0.zip
```

脚本先检查仓库，再验证 ZIP 成员、CRC 与逐文件哈希，并生成同名 `.sha256` 文件。发布包用于保存和传递；建立 GitHub 仓库时上传解压后的内容，才能直接浏览源文件和运行工作流。

GitHub Actions 已配置 Ubuntu/Windows 与 Python 3.11/3.13 的检查矩阵。上传后由 GitHub 执行；本地通过不等于云端矩阵已运行。LaTeX 模板编译需要另行安装相应 TeX 工具，主 CI 不安装整套 TeX。

## 上传到 GitHub

将本目录作为仓库根目录，可用 GitHub Desktop 的“添加本地仓库/创建仓库”，或在本目录初始化 Git 后关联你自己的远程仓库。保留 `.github`、`.gitignore` 和 `.gitattributes` 等隐藏文件。`checks/`、`runs/`、缓存和虚拟环境会被忽略。

本仓库的工作流只做校验与示例测试，没有自动发布、提交比赛或使用账号凭证的步骤。发布前可运行上述检查，并查看[发布准备报告](发布准备报告.md)。

## 授权与来源

当前采用 **保留权利、未授予额外开源许可** 的发布状态，见 [LICENSE](LICENSE) 和 [NOTICE.md](NOTICE.md)。这不是 MIT/Apache 开源授权。历史参考材料存在不同许可，本次整理没有替它们扩大授权范围。

请勿把未核验文献、示例文本或预演状态当成真实检索、评审、证明或提交回执。实际使用须遵循当前比赛规则，并按各 Skill 验收标准核对证据。
