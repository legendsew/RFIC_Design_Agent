# 网站计算候选设计

## 1 工作目录与执行入口

使用内容完整的 rfic_codex_project_web 工作副本。

- 运行 rfic_certify.py 完成认证。
- 运行 rfic_web_run.py 提交计算任务。
- 编辑 json/param.json 设置任务和参数。
- PA、单频点匹配、电感、T-Coil、变压器和多频点匹配任务，分别参照 param.pa.example.json、param.matchingcircuit.example.json、param.inductor.example.json、param.tcoil.example.json、param.transformer.example.json 和 param.widefreqmatch.example.json。值的类型必须与相应模板完全一致。

所有任务沿用同一 JSON 结构：顶层 task 指定任务，params 对象提供对应参数；将选定模板的内容写入 json/param.json 后运行 rfic_web_run.py，不是直接运行示例 JSON。

| task | 接口函数 | 功能 |
| --- | --- | --- |
| PA | PA_design() | PA 有源电路原理图设计 |
| MatchingCircuit | MatchingCircuit_design() | 单频点匹配网络设计 |
| Inductor | Inductor_design() | 电感设计 |
| TCoil | TCoil_design() | T-Coil 设计 |
| Transformer | Transformer_design() | 直接按 L、Q、k 等电学指标设计变压器 |
| WideFreqMatch | WideFreqMatch_design() | 按多频点负载与目标阻抗设计宽带匹配网络 |

当前接口不包含 LNA。普通设计只需修改参数文件，由运行脚本传入认证 Session；不直接重写 HTTP 请求或内部辅助函数。

只通过已有脚本执行在线任务。允许编辑参数 JSON，程序脚本仅允许创建或修改 run.py。

## 2 登录与余额处理

提交前查看 json/token.json。

1. 没有 token.json 时运行 rfic_certify.py，在用户桌面显示命令行，让用户输入账号密码。认证结束后关闭该界面。
2. token.json 存在仍可能过期。若 rfic_web_run.py 提示 token 过期并进入登录流程，终止主程序，不将该登录界面推送给用户，改为运行 rfic_certify.py 完成认证。
3. token 文件保存在本地，仅由认证客户端用于目标服务的鉴权请求；不得打印给第三方、写入公开报告或提交 GitHub，不上传到其他服务。
4. 主程序提示余额不足，表示账户积分小于 100，函数会终止。提醒用户充值，余额充足后继续提交。
5. 同时只提交一个任务，当前任务未返回前不提交新的任务。

账号或密码错误时，认证脚本会在同一窗口要求重新输入两项；输入 q 可取消，不自动重新打开窗口或提交设计。以有效 token 已保存、用户信息验证成功为认证完成依据，不能只凭进程结束或“登录成功”字样判断。若窗口随后提示登录失效并删除 token，本轮认证未完成，应重新运行认证脚本；网络错误也不能直接判为账号密码错误。

本节只约束 Windows 网站客户端：只有认证时的命令行显示给用户，其余网站执行过程不显示。Cadence 是否显示界面由该电路设计开始时确认的 show_gui 决定，不能将这里的规则套用于 Cadence。

## 3 从需求生成参数

将自然语言要求转成具体参数。

- 工艺节点、增益指标、OP1dB 指标必须由用户提供。
- 其余参数未明确提供时，可自行调整以满足需求。
- 用户已经明确的要求不能自行更改，必须满足。
- PA 和单频点匹配任务的工作频率取用户要求的中心频率。例如 23–25 GHz、中心 24 GHz 时提交 24 GHz。
- 多频点匹配任务不填写单一中心频率，按第 12 节提交覆盖用户频带的频率—阻抗表；不能只复制中心点阻抗到整张表。电感、T-Coil 和变压器的 frequency 按对应器件设计需求填写。
- 用户没有明确频率要求时可自行选择，但选定后保持不变。
- 要求超出合法参数范围时提醒用户更改要求。

## 4 PA 任务参数

在 param.json 中选择 PA 任务，提供下列字段。

| 字段 | 含义 | 合法取值 |
| --- | --- | --- |
| Tech | 工艺节点 | "65nm"、"40nm"、"28nm" |
| Vdda | 工作电压，V | 65nm 为 1.1、1.2、1.3；40nm 为 1.0、1.1、1.2；28nm 为 0.9、1.0、1.1 |
| Frequency | 工作频率，GHz | 1–80 |
| Gain_low | 增益低限 | 0–30 |
| Gain_up | 增益高限 | 0–30 |
| OP1dB_low | 1 dB 压缩点输出功率要求 | 0–25 |
| DE_P1dB_w | 压缩点漏极效率权重 | 1–100 |
| Iq_w | 静态电流权重 | 1–100 |
| NFmin_w | 最小噪声系数权重 | 1–100 |
| V_over | 超压选项 | 1.3、1.5、1.7、1.9 |

增益上下限要包含用户给出的增益指标。在线查询的 OP1dB 参数按原规则选在用户 OP1dB 指标以下，最终采纳时仍按用户的原始 OP1dB 指标判断是否达标。

根据用户需求选择三项权重。

- DE_P1dB_w 越高，网站越优先提高 DE_P1dB。
- Iq_w 越高，网站越优先降低 Iq。
- NFmin_w 越高，网站越优先降低 NFmin。
- V_over 未明确要求时由 Agent 选择。

## 5 单频点匹配网络任务参数

| 字段 | 含义 | 合法取值 |
| --- | --- | --- |
| freq_value | 中心频率，GHz | 0.5–80 |
| freq_scope | 中心频率两侧的百分比半带宽 | 0–15 |
| Z_L_real | 负载阻抗实部 | 0–1000 |
| Z_L_imag | 负载阻抗虚部 | -1000–1000 |
| Z_opt_real | 目标阻抗实部 | 0–1000 |
| Z_opt_imag | 目标阻抗虚部 | -1000–1000 |
| S11 | 最差可接受匹配度 S11_max | -100–0 |
| IL | 最大可接受插入损耗 IL_max | 0–100 |
| tech | 工艺节点 | "65nm"、"40nm"、"28nm" |
| layer_p_thickness | 主线圈金属层厚度 | 见下表 |
| layer_s_thickness | 副线圈金属层厚度 | 见下表 |
| input_type | 信号传输方式 | "DIFF_DIFF"、"SINGLE_DIFF"、"DIFF_SINGLE"、"SINGLE_SINGLE" |

### 5.1 频率范围

匹配网络的中心频率、工艺节点与 PA 一致，范围至少覆盖用户工作频带。

本节采用单频点阻抗及其附近频率范围进行设计，不代表已使用整个频带随频率变化的阻抗。宽带 PA 的匹配优化改用第 12 节的多频点匹配任务，逐频点测量与迭代流程见 optimization.md 第 8.3 节；不通过改变输入、输出网络的设计中心替代多频点阻抗设计。PA 网站任务仍按用户要求填写中心频率。

- 下限为 freq_value × (1 − freq_scope/100)。
- 上限为 freq_value × (1 + freq_scope/100)。
- 用户要求 9–11 GHz、中心 10 GHz 时，freq_value 填 10，freq_scope 填 10。

### 5.2 阻抗与信号方式

| 网络 | 负载阻抗 | 目标阻抗 | 默认信号方式 |
| --- | --- | --- | --- |
| 输入匹配 | PA 实际输入阻抗 Zin | 50 ohm | SINGLE_DIFF |
| 输出匹配 | 50 ohm | PA 的负载阻抗 ZL | DIFF_SINGLE |

网站 PA 返回的是 Zin,conj，需要取共轭得到实际 Zin 后再填写输入匹配负载。

S11 是可接受的最差匹配度，IL 是可接受的最大插损。用户未明确要求时，推荐 S11=-10、IL=1。用户有具体要求时按用户要求填写。

### 5.3 主副线圈厚度组合

| 工艺 | 主线圈厚度 | 对应可选副线圈厚度 |
| --- | --- | --- |
| 65nm | 3.4 | 3.4、2.8、1.45、0.9 |
| 40nm | 3.5 | 3.5、3、0.85 |
| 40nm | 3.4 | 3.4、2.9、0.9 |
| 28nm | 3.5 | 3.5、3、0.85 |

选择当前工艺节点下最厚的主、副线圈金属层。用户给出具体要求时按其要求填写。

## 6 PA 结果的评估与采纳

1. 提交后，程序先通过 print 输出增益、OP1dB、DE_P1dB 等计算指标，此时还没有用于 Wizard 的生成代码。
2. 由 Agent 阅读指标并决定是否采纳，不让用户作候选选择。
3. 拒绝时函数直接结束。自行调整 param.json，重新提交，不在每轮请求用户确认。
4. 采纳时网站返回形如 A/.../.../... 的生成代码，将指标与代码写入 pa_opt.json。
5. 采纳后读取该文件，供后续原理图导入和匹配网络设计使用。

## 7 单频点匹配结果的评估与采纳

1. 程序先后输出补偿电容 Cp、Cs，并将 Smith 圆图、插损图下载到 png。此时尚未下载最终归档。
2. 查看两张图，判断匹配度、插入损耗等是否满足要求。由 Agent 决定，不交给用户。
3. 拒绝时函数直接结束。调整 param.json 再提交，不在每轮请求用户确认。
4. 采纳后归档下载到 gds，其中 txt 文件包含匹配网络生成代码。
5. Cp/Cs 不会由程序自动写入本地。立即将数值、单位及其所属输入或输出网络保存到本次设计记录，供后续仿真调用。

## 8 反复计算仍未达标

网站结果应满足所有设计条件，自行调整参数并重复计算。经过至少 10 次调整仍未满足时，可以采纳最接近设计条件的一组。

该规则分别适用于 PA 和匹配任务。保留这组结果供后续流程使用，并明确仍需本地优化的未达标项。

成功返回但指标不达标，才计入候选调整；提交失败、计算失败、空结果或轮询超时不算有效候选。超时后先查询原订单，确认网站明确失败或取消后再按需要重试，不能直接反复提交并重复消耗积分。用户明确要求放弃旧订单时按其授权处理。

## 9 电感任务参数

task 选择 Inductor，参数参照 param.inductor.example.json。

| 字段 | 含义 | 合法取值 |
| --- | --- | --- |
| frequency | 工作频率，GHz，必填 | 0.5–80 |
| Q | 品质因子，必填 | 0–50；0 表示在目标 L 的 ±5% 内搜索最优 Q，不表示要求低 Q |
| L | 电感值，pH，必填 | 接口范围 40–25000，实际还受所选工艺限制；当前 65/40/28nm 按网站说明选择，不默认支持全部上限 |
| tech | 工艺节点，必填 | "65nm"、"40nm"、"28nm" |
| layer_thickness | 金属厚度，μm，必填 | 字符串，按第 9.1 节选择 |
| Inductor_Type | 电感结构，必填 | "Symmetric"、"Spiral"，需满足所选工艺和厚度组合 |
| input_type | 信号方式，必填 | "DIFF"、"SINGLE"，不是匹配任务的四种转换方式 |
| inductor_SRF | 自谐振频率下限，GHz，可选 | 留空或按网站约束填写，非空时不低于工作频率的 1.5 倍，最高 100 |
| L_max、W_max | 版图纵长、横长限制，μm，可选 | 留空或 40–100000 |
| download_name | 采纳后下载的归档，可选 | 默认 "inductor_all.zip"；其他名称必须在本次返回的 download_list 中 |

### 9.1 电感金属厚度组合

| 工艺 | 可选金属厚度，μm |
| --- | --- |
| 65nm | 3.4、2.8、1.45、0.9 |
| 40nm | 3.5、3.4、3、2.9、0.9、0.85 |
| 28nm | 3.5、2.8、0.85 |

厚度、结构和信号方式不是任意组合；以脚本从服务规格解析出的有效父子选项链为准。默认选择当前工艺最厚金属，用户另有要求时按其要求选择。

## 10 T-Coil 任务参数

task 选择 TCoil，参数参照 param.tcoil.example.json。

| 字段 | 含义 | 合法取值 |
| --- | --- | --- |
| frequency | 工作频率，GHz，必填 | 0.5–80 |
| L_pri | 主线圈电感，pH，必填 | 20–10000 |
| k | 耦合系数，必填 | 0.1–0.99 |
| tech | 工艺节点，必填 | "65nm"、"40nm" |
| layer_thickness | 金属厚度，μm，必填 | 65nm 为 "3.4"，40nm 为 "3.5" |
| ter_angle | 引线角度，必填 | 字符串 "0" 或 "180"，需与结构对应 |
| type | T-Coil 结构，必填 | 0° 对应 "Symm(Tap Down)" 或 "Symm(Tap Up)"；180° 对应 "Symmetric" |
| input_type | 信号方式，必填 | "SINGLE_SINGLE" |
| Q_pri | 主线圈品质因子，可选 | 留空或 2–50 |
| tcoil_SRF | 自谐振频率下限，GHz，可选 | 留空或 0.75–100，还需满足工作频率对应的网站约束 |
| terminal_l | 引线长度，μm，可选 | 留空或 10–100 |
| tap_l | 抽头长度，μm，可选 | 留空或 20–100 |
| L_max、W_max | 版图纵长、横长限制，μm，可选 | 留空或 40–100000 |
| download_name | 采纳后下载的归档，可选 | 默认 "T-Coil_all.zip"；其他名称以本次 download_list 为准 |

注意参数名 type 的大小写与拼写，不替换成 Transformer_Type 或 Inductor_Type。返回多个候选时比较 L、Q、k、SRF 和面积，不能因为文件名包含 all 就默认所有指标都满足。

## 11 变压器任务参数

task 选择 Transformer，参数参照 param.transformer.example.json。本任务直接设计变压器，不等同于给定负载、目标阻抗及补偿电容的匹配网络任务。

| 字段 | 含义 | 合法取值 |
| --- | --- | --- |
| frequency | 工作频率，GHz，必填 | 0.5–80 |
| Q_pri、Q_sec | 主、副线圈品质因子，必填 | 2–50 |
| L_pri、L_sec | 主、副线圈电感，pH，必填 | 40–25000，还需满足工艺及结构约束 |
| k | 耦合系数，必填 | 0.01–0.99 |
| tech | 工艺节点，必填 | "65nm"、"40nm"、"28nm" |
| layer_pri_thickness | 主线圈厚度，μm，必填 | 字符串，按服务有效规格选择 |
| layer_sec_thickness | 副线圈厚度，μm，必填 | 字符串，按服务有效规格选择 |
| Transformer_Type | 变压器结构，必填 | "Type1"、"Type2"，可用性取决于工艺及金属组合 |
| input_type | 信号方式，必填 | "DIFF_DIFF"、"SINGLE_DIFF"、"DIFF_SINGLE"、"SINGLE_SINGLE"，需满足有效规格组合 |
| SRF | 自谐振频率下限，GHz，可选 | 留空或 0.67–100，还需满足工作频率对应的网站约束 |
| L_max、W_max | 版图纵长、横长限制，μm，可选 | 留空或 40–100000 |
| download_name | 采纳后下载的归档，可选 | 默认 "Transformer_all.zip"；其他名称以本次 download_list 为准 |

金属厚度字段必须写为 layer_pri_thickness、layer_sec_thickness，不能使用匹配任务的 layer_p_thickness、layer_s_thickness。工艺、两层厚度、结构和信号方式共同决定有效属性 ID，不能将每个字段的可选值任意组合。

## 12 多频点匹配网络任务参数

task 选择 WideFreqMatch，参数参照 param.widefreqmatch.example.json。它接收随频率变化的负载和目标阻抗，适用于宽带 PA 输入、输出匹配网络设计；不是提交多个互不关联的单频网络。

| 字段 | 含义 | 合法取值 |
| --- | --- | --- |
| input_Zfreq | 多频点阻抗表，必填 | 包含 1–99 个对象的数组，字段见第 12.1 节；宽带设计应包含多个覆盖目标频带的频点 |
| S11 | 带内最差可接受匹配度，dB，必填 | -99.99 至 -0.01 |
| IL | 带内最大可接受插损，dB，必填 | 0.01–99.99 |
| tech | 工艺节点，必填 | "65nm"、"40nm"、"28nm" |
| layer_p_thickness、layer_s_thickness | 主、副线圈厚度，μm，必填 | 字符串；按当前服务的有效父子规格选择，不直接复用单频任务的属性 ID |
| input_type | 信号方式，必填 | "DIFF_DIFF"、"SINGLE_DIFF"、"DIFF_SINGLE"、"SINGLE_SINGLE"，需满足有效规格组合 |
| IL_fluc | 带内插损平坦度，dB，可选 | 留空或 1–80；指 max(IL)−min(IL)，不是 PA 增益平坦度 |
| L_max、W_max | 版图纵长、横长限制，μm，可选 | 留空或 40–100000 |
| download_name | 采纳后下载的候选归档，可选 | 默认 "Transformer_1.zip"；选择其他候选时以本次 download_list 为准 |

### 12.1 多频点阻抗表

input_Zfreq 每一行必须完整包含下列五个字段，频率严格递增且不得重复；所有阻抗均以 ohm 为单位，频率以 GHz 为单位，不附单位字符串。

| 字段 | 含义 | 合法取值 |
| --- | --- | --- |
| freq(GHz) | 该行工作频率，字段名必须逐字一致 | 0.5–80 |
| ZL_real、ZL_imag | 该频点负载阻抗的实部、虚部 | 实部 0–1000，虚部 -1000–1000 |
| Zopt_real、Zopt_imag | 该频点目标阻抗的实部、虚部 | 实部 0–1000，虚部 -1000–1000 |

例如可提交下列完整任务：

```json
{
    "task": "WideFreqMatch",
    "params": {
        "input_Zfreq": [
            {"freq(GHz)": 12, "ZL_real": 14, "ZL_imag": -58, "Zopt_real": 50, "Zopt_imag": 0},
            {"freq(GHz)": 13, "ZL_real": 15, "ZL_imag": -59, "Zopt_real": 50, "Zopt_imag": 0},
            {"freq(GHz)": 14, "ZL_real": 16, "ZL_imag": -58, "Zopt_real": 50, "Zopt_imag": 0}
        ],
        "S11": -10,
        "IL": 2,
        "IL_fluc": 2,
        "tech": "65nm",
        "layer_p_thickness": "3.4",
        "layer_s_thickness": "3.4",
        "input_type": "DIFF_DIFF",
        "L_max": "",
        "W_max": "",
        "download_name": "Transformer_1.zip"
    }
}
```

上述数值与 DIFF_DIFF 是已验证的接口示例，不是任意 PA 的通用阻抗与信号方式。实际 PA 输入、输出匹配按第 12.2 节映射。

### 12.2 宽带 PA 的阻抗映射

| 网络 | 各频点 ZL | 各频点 Zopt | 默认信号方式 |
| --- | --- | --- | --- |
| 输入匹配 | 测得的 PA 有源电路实际 Zin(f) | 50+j0 ohm | SINGLE_DIFF |
| 输出匹配 | 50+j0 ohm | 负载牵引得到的最佳 ZLoad(f) | DIFF_SINGLE |

测量所得实际 Zin 不再取共轭；只有采用网站 PA 返回的 Zin,conj 时才先取共轭。最佳 ZLoad 指外部应呈现给 PA 的负载，不是简单测量输出阻抗后取其共轭；必须结合增益、OP1dB 和效率目标通过负载牵引选择。各频点需采用一致的端口、参考平面和单端/差分定义，不重复进行半电路与差分阻抗换算。具体迭代见 optimization.md 第 8.3 节。

## 13 新增无源任务的结果与执行注意事项

本节适用于 Inductor、TCoil、Transformer 和 WideFreqMatch；原 PA 与单频点匹配仍分别按第 6、7 节处理。

1. 运行脚本调用对应接口，内部通过 service/info 按完整父子选项链解析 service_attribute_id，再提交订单。不需要把属性 ID 写进 param.json；不同服务之间不能混用 ID。
2. 程序轮询订单状态及结果。返回 CSV 后打印全部候选，并写入 json/<task>_opt.json，其中包含 order_id、service_param 和 result；result.csv 的各行包含相应候选的实际参数。提交后、结果返回前 result 为 null，不代表已经成功。
3. 网站返回的图片原样保存到 png/<task>；多频点匹配保存到 png/WideFreqMatch_<input_type>，包含 Smith.png、IL.png 和候选版图 SVG。电感、T-Coil、变压器的版图图像可能为 SVG，不强制声称都已生成 PNG。
4. Agent 根据实际指标与图像选择候选，并在确认提示输入 Y 才请求下载；不采纳时输入其他内容返回 None。默认 download_name 只指定下载哪一组，不保证该组性能最好。需改选其他候选时，应对已有订单使用返回的 download_list 与现有结果下载辅助函数，不仅为切换下载文件就重复提交计算。
5. 下载成功后归档保存到 gds/<task>；多频点匹配保存到 gds/WideFreqMatch_<input_type>。函数成功返回 0，不等同于用户性能指标已达标。归档中的 TXT 包含生成代码；宽带候选还可能包含结果 CSV，必须核对 GDS、TXT、Cp/Cs 和所选候选行一一对应。
6. 新增任务的 Cp/Cs 等结果已包含在对应 opt.json 的 result.csv 数据中，仍应将所选候选及电容值、单位、输入/输出归属写入设计记录。与旧单频点函数“不自动保存 Cp/Cs”的行为区分。
7. 每类任务再次运行会覆盖对应 opt.json；同任务、同信号方式、同文件名的图片和归档也可能覆盖。读取后立即保存本轮参数、频点、订单、全部候选及所选网络版本，不能把旧图、旧电容或旧代码与新结果混用。
8. 新增接口按网页格式序列化 service_param：使用紧凑 JSON，并保持已验证的参数顺序。多频点接口曾出现相同数值使用不同 JSON 空白和字段顺序时长时间无结果，对齐网页格式后成功；尚未单独确定是哪项差异触发问题。普通 param.json 仍可按模板缩进排版，不要把本地参数文件误改成字符串或手动拼 HTTP 请求。使用未更新的脚本出现同类问题时报告版本差异，不在设计过程中绕过脚本修改边界。
9. 本地轮询超时不是服务器已经失败。保留订单 ID，优先查询该订单；代码或状态查询异常也不表示设计已退款。网站明确失败、取消或按用户授权放弃旧订单后才考虑重提。不要因再次调用 rfic_web_run.py 而无意创建新订单。

已有新增无源订单需要继续取结果或下载另一候选时，可在 run.py 中调用已有的 PassiveCircuit_result(session, order_id, service_type, service_param, spec_param, download_name)，而不是调用会创建订单的设计函数。service_type 使用本次任务名；service_param 使用该订单原始参数，保留网站字段 input；spec_param 提取其工艺、金属、结构和信号方式字段，字段名按相应服务规格使用，不传 task 或 params 外壳。它会重新轮询该订单并提示确认，写入同名结果文件；完成前先备份已有有效结果。此方法不适用于旧 PA、MatchingCircuit 的专用处理流程，也不表示网站下载不消耗积分。

