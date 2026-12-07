# 白血病干细胞（LSC）与肿瘤干细胞层级范式（Cancer Stem Cell Hierarchy）

- 日期 / date: 2026-12-07 08:09 (Asia/Shanghai)
- 学科 / field: 生理学或医学（肿瘤生物学 / 造血干细胞与白血病）
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved
- 候选研究者 / associated researcher: John E. Dick（Princess Margaret Cancer Centre, University Health Network；University of Toronto 分子遗传学系；Helga and Antonio De Gasperis 血液癌症干细胞研究讲席教授）

## 研究背景

肿瘤干细胞（cancer stem cell, CSC；在白血病中称白血病干细胞，leukemia stem cell, LSC）范式主张：在许多肿瘤内部，细胞并非等价地随机增殖，而是呈层级组织——只有稀有、具备自我更新与多向分化潜能的干细胞样细胞能够长期维持克隆、在连续移植中再起始疾病，并产生构成 bulk 肿瘤的大量分化后代；其余肿瘤细胞增殖或分化能力有限。这一「层级模型」与历史上的「随机模型」（stochastic model，认为任一肿瘤细胞都可能在特定条件下增殖成瘤）相对立。

在急性髓系白血病（AML）中，John E. Dick 实验室通过免疫缺陷小鼠异种移植与有限稀释分析，首次在体内功能上鉴定并富集了人类白血病起始细胞：

- **1994 年奠基实验**：Lapidot T, Sirard C, Vormoor J, Murdoch B, Hoang T, Caceres-Cortes J, Minden M, Paterson B, Caligiuri MA, Dick JE. 将 AML 患者细胞移植入严重联合免疫缺陷（SCID）小鼠，发现白血病在体内的起始能力局限于一个稀有亚群；有限稀释分析提示外周血中约每 250,000 个细胞含 1 个植入单位，且起始细胞富集于 CD34+CD38− 表型。论文：*A cell initiating human acute myeloid leukaemia after transplantation into SCID mice.* Nature. 1994;367(6464):645–648.
- **1997 年层级模型定型**：Bonnet D, Dick JE. 在 NOD/SCID 小鼠中鉴定出 SCID 白血病起始细胞（SL-IC），其表型为 Lin−CD34+CD38−，与正常 SCID 再增殖细胞相近；该亚群在体内具备分化、增殖与自我更新能力，可分化为白血病原始细胞，提示白血病克隆按层级组织，恶性转化的靶点更可能是原始造血细胞而非定向祖细胞。论文：*Human acute myeloid leukemia is organized as a hierarchy that originates from a primitive hematopoietic cell.* Nature Medicine. 1997;3:730–737.

后续研究将这一思路推广到多种血液肿瘤与实体瘤（如脑、乳腺、前列腺、皮肤、肠道等来源的肿瘤），并把 LSC/CSC 与化疗耐药、骨髓龛位驻留、疾病复发联系起来：处于静息状态、定位于骨髓内膜区的少数白血病细胞可在化疗后残留，并在二次受体中再植 AML。

荣誉与认可：Dick 于 2025 年当选 Clarivate 引文桂冠奖（Citation Laureate）生理学或医学方向得主，表彰其「鉴定白血病干细胞并确立其在治疗失败与疾病复发中的作用，从而改变了多种癌症及其疗法的研究方向」。除该引文桂冠外，截至本次调研未在公开检索中核实到拉斯克奖、科学突破奖等其他顶级荣誉授予本方向人物，故不列入。

## 待解命题

核心开放命题：给定一种肿瘤，其长期维持、连续移植再起始与复发是否主要由稀有、具自我更新与多向分化潜能的干细胞样亚群承担；该亚群是否在表型、细胞周期状态与龛位依赖上区别于 bulk 肿瘤细胞；常规治疗后残留并驱动复发的细胞是否主要属于这一亚群。

形式化上可概括为一个层级归属判断：设肿瘤细胞群体按「再起始能力 / 自我更新潜能」分层，则只有位于层级顶端的稀有亚群可在连续移植中重建完整疾病，bulk 分化后代不具备该能力。本仓库仅以 Lean 4 开放命题 stub 登记这一定性命题，不声称已给出可证明的数学模型或定理。

## 预期贡献

- **基础肿瘤生物学**：在层级模型与克隆演化、细胞可塑性之间厘清肿瘤内部异质性的来源，区分「干细胞样状态」与固定谱系身份。
- **治疗策略**：以 LSC/CSC 为靶点设计清除残留、防复发的方案（表面标志物靶向、龛位信号干扰、静息细胞再激活后联合化疗等），评估其与常规 bulk 肿瘤减瘤策略的互补性。
- **模型与检测**：完善免疫缺陷小鼠异种移植、有限稀释与体外成球/集落等功能检测判据，提高对肿瘤起始细胞鉴定的可重复性。
- **转化医学**：为白血病及其他难治肿瘤的风险分层、微小残留病（MRD）监测与复发预测提供细胞层面的解释框架。

## 局限与风险

- **模型依赖**：CSC 定义与表型随检测体系（小鼠品系、人源化程度、体外培养条件）变化；异种移植模型不能完全复现人体内的龛位、免疫与微环境约束。
- **表型异质性**：CD34+CD38− 等标志物在不同 AML 亚型与个体间并不完全一致；部分 LSC 可偏离经典表型，标志物富集不能替代功能验证。
- **范式争论**：层级模型与随机模型并非互斥；肿瘤内存在状态可塑性、去分化与克隆演化，「固定干细胞身份」的强表述受到挑战。
- **临床转化尚早**：以 LSC/CSC 为靶点的疗法在多数癌种仍处于研究阶段，安全性、特异性与对正常干细胞的毒性边界尚未充分确立。
- 本仓库的「有望获奖」判断基于公开研究热度、里程碑论文与既有影响力，不构成获奖预测，也不代表原创科研成果。

## 关键资料 References

1. Lapidot T, Sirard C, Vormoor J, Murdoch B, Hoang T, Caceres-Cortes J, Minden M, Paterson B, Caligiuri MA, Dick JE. *A cell initiating human acute myeloid leukaemia after transplantation into SCID mice.* Nature. 1994;367(6464):645–648. https://www.nature.com/articles/367645a0
2. Bonnet D, Dick JE. *Human acute myeloid leukemia is organized as a hierarchy that originates from a primitive hematopoietic cell.* Nature Medicine. 1997;3:730–737. 全文 PDF: http://web.mit.edu/7.31/restricted/pdfs/F05_and_earlier/bonnet.pdf
3. Clarivate. *2025 Citation Laureates in Physiology or Medicine*（Dick 获奖理由与机构信息）. https://clarivate.com/citation-laureates/physiologyormedicine/
4. Clarivate 新闻稿（2025 引文桂冠完整名单）. https://ir.clarivate.com/news-events/press-releases/news-details/2025/Clarivate-Unveils-Citation-Laureates-2025---Highlighting-Nobel-Class-Research-with-Global-Impact/default.aspx
5. Clarke MF, et al. *Understanding the cancer stem cell.* Nature Reviews Cancer. https://www.nature.com/articles/6605821
6. *Acute Myeloid Leukemia Stem Cells: Origin, Characteristics, and Clinical Implications.* PMC 综述. https://pmc.ncbi.nlm.nih.gov/articles/PMC10942736/
7. *Targeting a chronic problem: elimination of cancer stem cells in CML.* PMC 综述（含层级模型与原始文献对照）. https://pmc.ncbi.nlm.nih.gov/articles/PMC2637341/
8. *The birth of a paradigm: leukemia-initiating cells in acute myeloid leukemia.* PMC 综述（1994 论文卷期页码核对）. https://pmc.ncbi.nlm.nih.gov/articles/PMC12050915/pdf/1101051.pdf

## 仓库结构

- README.md：本中文摘要。
- README.en.md：与中文章节逐条对齐的英文版。
- Topic.lean：Lean 4 开放命题 stub（namespace NobelDaily；candidateStatement / candidate，sorry 标记开放目标）。
- lakefile.toml：Lake 工程配置，lean_lib 名为 NobelDaily。
- lean-toolchain：固定 Lean 4 工具链版本。
- .gitignore：忽略构建产物与清单文件。
- CHANGELOG.md：版本变更记录（中英双语）。

## 许可 / License

本仓库以 Apache-2.0 许可发布；内容为公开课题调研与形式化占位，不构成医疗建议或用药指导。

## 诚实边界 / Honesty Boundary

- 「有望获奖」是基于公开热度、里程碑论文与既有影响力的选题判断，不构成获奖预测，不代表原创科研成果。
- 云端运行环境未安装 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；Topic.lean 中的 sorry 不代表已完成证明。
- 本仓库不存储、也不提交任何凭证、token 或密码；外部写入以 GitHub OAuth 登录态为准。
