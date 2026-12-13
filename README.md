# RFIC Design Agent

用 Agent 结合RFIC-GPT 与 Cadence Virtuoso：从自然语言指标出发，获取有源核心和匹配网络的生成代码，在 Virtuoso 中生成电路与版图，用 EMX 和 Spectre 进行仿真验证，再按仿真结果优化迭代。

## 项目概述

### RFIC-GPT

冉谱的 RFIC-GPT(`https://service.icprophet.com`)，是一款智能生成式设计平台。通过建立针对工艺特性的垂直AI模型和智能体，在秒级时间，生成符合指标和面积的无源网络和“端到端”射频模拟单元电路的原理图和版图，为射频和高速模拟链路芯片设计师提供了快捷高效的便捷利器。它不仅是一款全新的国产智能化AI设计平台，在国际上也处于领先地位。RFIC-GPT 最大特点是协助射频设计者快速收敛，找到最优设计点、大幅度减少迭代次数、简化并加速复杂的设计流程。

### RFIC-Agent

本项目通过结合RFIC-GPT与Cadence Virtuoso，能根据RFIC-GPT的计算结果将原理图和版图导入Cadence Virtuoso，并根据实际仿真结果自行优化电路设计。在Agent中使用该Skill，用户仅使用自然语言，Agent便能自行完成电路仿真、优化的全流程。该Skill目前仅支持单级差分共源PA原理图的设计，版图级仿真和其它射频电路的设计功能正在开发中。

## 使用说明

本项目的开发和验证环境为Windows 10 系统主机，Linux CentOS 7虚拟机，Cadence Virtuoso 618 仿真软件，其余运行环境尚未验证。

### 安装 Skill

在 PowerShell 中执行：

```powershell
python "$env:USERPROFILE\.codex\skills\.system\skill-installer\scripts\install-skill-from-github.py" --repo legendsew/rfic_codex_design --path skills/rfic-desgin-agent --method git
```

### 使用 Skill

1. 在 Agent 中输入以下内容，即可调用 Skill：

   ```text
   $rfic-desgin-agent
   ```

2. 首次使用建议发送：

   ```text
   $rfic-desgin-agent 初次运行，检查并配置运行环境，暂不提交网站设计任务。
   ```

3. 使用 Skill 设计电路时，在调用名称后附上具体设计要求，并说明是否需要显示 Cadence 界面。例如：

   ```text
   $rfic-desgin-agent 生成一个PA，采用TSMC 65nm工艺，工作频段23–25GHz，中心频率24GHz，全带小信号增益至少18dB，增益平坦度小于1dB，1dB压缩点输出功率大于16dBm，1dB压缩点漏极效率大于25%，满足稳定性条件。Cadence不显示可视化界面。
   ```

4. 使用 Skill 时，需指定主机上的一个文件夹作为项目工作目录，Agent 会将必要文件部署到该目录中。

5. 同一个电路设计过程中，Cadence 的可视化设置必须保持不变，不能在生成、仿真或优化中途切换。

6. 如果所用 Agent 支持 `Goal` 模式，推荐使用该模式执行需要持续迭代优化的设计任务。

## 仓库内容

- [SKILL.md](skills/rfic-desgin-agent/SKILL.md)：供 Agent 识别任务、选择流程及读取执行规则。
- [references](skills/rfic-desgin-agent/references/)：环境部署、网站计算、函数调用、优化策略及结果验收的参考文档。
- `skills/rfic-desgin-agent/assets/rfic_codex_project_web/`：Windows 在线设计客户端，以及 PA、单频点匹配、多频点匹配、电感、T-Coil 和变压器的参数示例。
- `skills/rfic-desgin-agent/assets/rfic_codex_project/`：Cadence Python/SKILL 接口、部署配置示例和匹配端口符号库。


## Update
- `26/11/21` 更新了可选的可视化界面。  
- `26/12/13` 新增无源器件及多频点匹配网络。
