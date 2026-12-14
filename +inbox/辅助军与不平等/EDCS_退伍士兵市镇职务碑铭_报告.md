# EDCS 数据库中退伍士兵担任市镇职务的碑铭

**检索、判定与统计报告**

数据源：EDCS（Epigraphik-Datenbank Clauss / Slaby，2022 年版），全库 537,261 条记录。

---

## 摘要

本报告从 EDCS 全库中检索“退伍士兵本人立碑、且铭文记载其本人担任市镇职务”的拉丁铭文，得到 **40 条铭文、39 个姓名**（主集，按姓名去重；L. Propertius Martialis 一人两碑，故实际约 39 人）；另附“所有提及退伍士兵市镇职务”的铭文 **101 条、94 个姓名**（辅集；辅集中至少 5 个姓名重复出现，实际人数低于 94），用于对照。

主集的核心结果：

- **decurio（市议员）23 条（57.5%）**，是最常见的市镇身份；
- **flamen（祭司，含 flamen perpetuus）16 条（40.0%）**，是第二常见的身份；
- 真正的市政长官较少：**duovir 6 条、quinquennalis 4 条、quaestor 2 条、aedilis 1 条**；
- 按服役类型：**军团 17 条、辅助军 5 条、城市步兵队 3 条、近卫军 1 条、未详 14 条**；
- 按行省：**Numidia 12 条、Dacia 10 条**，两地合计超过一半；
- 辅助军 5 条中，职务只有 decurio（3 条）与 flamen（2 条），未见 duovir / aedilis / quaestor；但样本仅 5 条，不能据此断言辅助军无法进入市政长官层级。辅集中辅助军确有个别 duovir / aedilis 案例。

---

## 一、研究问题与口径

### 1.1 问题

在 EDCS 数据库中，找出“担任市镇职务的退伍士兵（军团士兵与辅助军士兵）立起来的碑铭”，并统计其官职。

### 1.2 两套口径

| 口径 | 定义 | 数量 |
|---|---|---|
| **主集（立碑人集）** | 退伍者本人是立碑人（`posuit` / `fecit` / `votum solvit` / `dedicavit` / `suo sumptu` 等），且铭文明确记载其本人担任市镇职务 | 40 条 / 39 个姓名 |
| **辅集（全部提及）** | 所有提及退伍者市镇职务的铭文，包括妻、子、继承人、同僚、城市为其立碑者 | 101 条 / 94 个姓名 |

主集回答“退伍者自己刻石时强调什么职务”；辅集回答“退伍者担任过哪些市镇职务”。二者不能混为一谈：辅集中有 7 条纯 `tituli honorarii`（另有 1 条颂碑+工程碑），往往列出完整的 `cursus honorum`，会显著抬高 duovir / aedilis / quaestor 的出现率。

### 1.3 职务分层

| 层级 | 包含职务 | 说明 |
|---|---|---|
| 市政长官 `magistratus` | duovir / IIvir、aedilis、quaestor、IIIIvir、quinquennalis | 城市的行政长官 |
| 市议员 `decurio` | decurio coloniae / municipii / canabensium，含 decurio aedilicius、ornamenta decurionalia | 市议会成员，通常需财产资格 |
| 祭司职 `sacerdotium` | flamen（含 flamen perpetuus）、augur、pontifex、sevir Augustalis | 宗教—公共身份，常与市议员身份重叠 |
| 荣誉 `honos` | patronus、ornamenta | 单独标注，不计入“官职”主统计 |

### 1.4 “退伍”的判定

铭文含 `veteranus / veterana / veteranorum` 等词，或明确属于退伍者的 `curia veteranorum` / 社团。仅有 `ex signifero`、`ex corniculario` 等退役岗位线索者，只有在上下文明确指向退伍时收入，并标为 medium。

### 1.5 军团 / 辅助军的判定

`legio` 为军团；`auxilia` 为 ala、cohors、numerus 等辅助部队；`cohors praetoria` 与 `cohors urbana` 单列，不计入前两类。铭文未给出部队者标 `ignotus`。

---

## 二、数据与方法

1. 在 `data/EDCS_2022.ndjson`（537,261 条）中检索含 `veteran*` 的记录，得 **3,018 条**。
2. 叠加市镇职务词表（decurio、duovir、aedilis、quaestor、quattuorvir、quinquennalis、flamen、augur、pontifex、sevir、patronus 等），得 **492 条**候选。
3. 剔除 210 条 `diplomata militaria`、皇帝头衔 `pontifex maximus`、军队内部的 `decurio alae / cohortis`，并对 160 条“职务词邻近”候选、198 条主格 `veteranus` 候选逐条通读。
4. 人工判定三件事：职务是否属于退伍者本人；退伍者是否为立碑人；文本是否完整到足以判定。
5. 从 EDCS 原记录回填行省、地点、年代、铭文类型、文献编号与全文。

判定中最常见的五类噪声：

- `decurio alae / decurio cohortis`：骑兵队或步兵队内的军事 decurio，不是市镇元老；
- `pontifex maximus`：皇帝头衔；
- 职务属于死者、父亲、兄弟或儿子，而非铭文中的退伍者；
- `curator veteranorum`、`praefectus cohortis` 等军事/社团职务；
- `Veteranus` 作 cognomen（人名），并非退伍身份。

---

## 三、结果

### 3.1 主集：40 条本人立碑的铭文

一条铭文可同时记载多个职务，故各职务频次之和（54）大于铭文数（40），百分比之和也大于 100%。

| 职务                    | 类别   | 主集次数（n=40） | 主集占比  | 军团+辅助军（n=22） | 辅集次数（n=101） |
| --------------------- | ---- | ---------- | ----- | ------------ | ----------- |
| decurio 市议员           | 市议员  | 23         | 57.5% | 14           | 50          |
| flamen 祭司             | 祭司   | 16         | 40.0% | 7            | 28          |
| duovir 双人委员           | 市政长官 | 6          | 15.0% | 1            | 17          |
| quinquennalis 五年任长官   | 市政长官 | 4          | 10.0% | 3            | 9           |
| quaestor 财务官          | 市政长官 | 2          | 5.0%  | 1            | 14          |
| aedilis 营造官           | 市政长官 | 1          | 2.5%  | 0            | 11          |
| augur 占卜官             | 祭司   | 1          | 2.5%  | 0            | 1           |
| sevir Augustalis 六人祭司 | 祭司   | 1          | 2.5%  | 1            | 6           |
| pontifex 祭司           | 祭司   | 0          | 0.0%  | 0            | 6           |
| IIIIvir 四人委员          | 市政长官 | 0          | 0.0%  | 0            | 5           |

按“是否出现某一类职务”计（一条铭文归入多类）：

| 类别 | 铭文数 | 占比 |
|---|---|---|
| 市议员 decurio | 23 | 57.5% |
| 祭司职 sacerdotium | 18 | 45.0% |
| 市政长官 magistratus | 9 | 22.5% |

主集中没有任何一条铭文提到 `pontifex`；`aedilis` 只出现 1 次（EDCS-13001116 的 `decurio aedilicius`）。

### 3.2 辅集：101 条全部提及

| 职务 | 类别 | 辅集次数（n=101） | 辅集占比 |
|---|---|---|---|
| decurio 市议员 | 市议员 | 50 | 49.5% |
| flamen 祭司 | 祭司 | 28 | 27.7% |
| duovir 双人委员 | 市政长官 | 17 | 16.8% |
| quaestor 财务官 | 市政长官 | 14 | 13.9% |
| aedilis 营造官 | 市政长官 | 11 | 10.9% |
| quinquennalis 五年任长官 | 市政长官 | 9 | 8.9% |
| sevir Augustalis 六人祭司 | 祭司 | 6 | 5.9% |
| pontifex 祭司 | 祭司 | 6 | 5.9% |
| IIIIvir 四人委员 | 市政长官 | 5 | 5.0% |
| augur 占卜官 | 祭司 | 1 | 1.0% |

辅集的职务频次显著更高：decurio 50、flamen 28、duovir 17、quaestor 14、aedilis 11、quinquennalis 9、sevir 6、pontifex 6、quattuorvir 5、augur 1。与主集相比，辅集的 duovir、aedilis、quaestor、pontifex 明显更多，原因主要在于辅集包含 7 条纯颂碑（另有 1 条颂碑+工程碑）和 49 条墓碑（其中 10 条为本人所立），这些铭文更常列出完整仕途。

按类别计：市议员 50 条、祭司职 39 条、市政长官 38 条（一条铭文可归入多类）。

### 3.3 服役类型

| 服役类型 | 主集（n=40） | 主集占比 | 辅集（n=101） | 辅集占比 |
|---|---|---|---|---|
| 军团 | 17 | 42.5% | 47 | 46.5% |
| 辅助军 | 5 | 12.5% | 12 | 11.9% |
| 近卫军 | 1 | 2.5% | 8 | 7.9% |
| 城市步兵队 | 3 | 7.5% | 5 | 5.0% |
| 未详 | 14 | 35.0% | 29 | 28.7% |

主集中军团 17 条（42.5%）、辅助军 5 条（12.5%）、城市步兵队 3 条、近卫军 1 条；另有 14 条（35.0%）铭文未给出部队，无法判定。辅集的分布类似：军团 47 条（46.5%）、辅助军 12 条（11.9%）、近卫军 8 条、城市步兵队 5 条、未详 29 条（28.7%）。

军团与辅助军的对比（主集）：

| 服役 | 铭文数 | decurio | flamen | quinquennalis | quaestor | duovir | aedilis | sevir |
|---|---|---|---|---|---|---|---|---|
| 军团 legio | 17 | 11 | 5 | 3 | 1 | 1 | 0 | 1 |
| 辅助军 auxilia | 5 | 3 | 2 | 0 | 0 | 0 | 0 | 0 |

辅助军 5 条全部集中在 decurio 与 flamen，没有 duovir / aedilis / quaestor。但样本只有 5 条，且 3 条的职务是 `decurio canabensium / coloniae / municipii`，不宜据此推断辅助军整体的官职天花板。辅集中辅助军有 12 条，其中确实出现 duovir（3 条）、aedilis（1 条）、quinquennalis（2 条）、pontifex（1 条），说明辅助军退伍者并非不能进入市政长官层级。

### 3.4 行省分布

| 行省 | 主集（n=40） | 主集占比 | 辅集（n=101） |
|---|---|---|---|
| Numidia | 12 | 30.0% | 18 |
| Dacia | 10 | 25.0% | 18 |
| Africa proconsularis | 4 | 10.0% | 8 |
| Pannonia superior | 4 | 10.0% | 7 |
| Dalmatia | 2 | 5.0% | 5 |
| Moesia inferior | 2 | 5.0% | 6 |
| Moesia superior | 2 | 5.0% | 7 |
| Latium et Campania / Regio I | 1 | 2.5% | 6 |
| Mauretania Caesariensis | 1 | 2.5% | 3 |
| Transpadana / Regio XI | 1 | 2.5% | 2 |
| Umbria / Regio VI | 1 | 2.5% | 1 |

主集高度集中于 **Numidia（12 条，30.0%）** 与 **Dacia（10 条，25.0%）**，两地合计 22 条（55.0%）。北非三行省（Numidia、Africa proconsularis、Mauretania Caesariensis）合计 17 条（42.5%），多瑙河—巴尔干行省（Dacia、Pannonia、Moesia、Dalmatia）合计 20 条（50.0%）。这一分布既反映军队驻防与退伍定居的地理，也反映北非城市中 `flamen perpetuus` 碑铭的传统。

### 3.5 年代

主集 40 条中，EDCS 给出年代区间者 25 条（62.5%）；辅集 101 条中 69 条（68.3%）。按区间中点归入 50 年段：

| 年代段（按 EDCS 区间中点） | 主集 | 辅集 |
|---|---|---|
| ≤ 100 | 2 | 12 |
| 101–150 | 6 | 20 |
| 151–200 | 6 | 17 |
| 201–250 | 7 | 15 |
| 251–300 | 3 | 4 |
| > 300 | 1 | 1 |
| 合计 | 25 | 69 |

主集的年代重心在 2 世纪中至 3 世纪中（151–250 年合计 13 条），与安东尼—塞维鲁时期城市精英碑铭的总体节奏一致。由于 EDCS 的年代区间常常很宽（例如 107–270），上表只能作粗略趋势，不宜作精细分期。

### 3.6 职务组合模式

| 组合 | 铭文数 | 占比 |
|---|---|---|
| 只记 decurio | 15 | 37.5% |
| 只记祭司职 | 14 | 35.0% |
| 只记市政长官 | 2 | 5.0% |
| decurio + 市政长官 | 5 | 12.5% |
| decurio + 祭司 | 2 | 5.0% |
| 市政长官 + 祭司 | 1 | 2.5% |
| 三者兼有 | 1 | 2.5% |

- **15 条只记 decurio**，**14 条只记祭司职**，两者合计 29 条（72.5%）：退伍者的市镇身份绝大多数停留在“市议员”或“祭司”这一层。
- **只记市政长官者仅 2 条**：EDCS-09300472（duovir + quinquennalis）与 EDCS-11300757（quinquennalis canabensium）。
- **decurio + 市政长官 5 条**：EDCS-13001116、EDCS-26600919、EDCS-14501031、EDCS-11300758、EDCS-11201433。
- **三者兼有仅 1 条**：EDCS-04000893（decurio + flamen + duovir）。
- **decurio canabensium / quinquennalis canabensium 共 4 条**（EDCS-15800123、EDCS-15400031、EDCS-11300757、EDCS-11300758），占 10%。这类“军团营地附属聚落”的职务是否算市镇职务，学界有不同看法；本报告计入，但单独标注。

### 3.7 铭文类型与文体偏差

| 类型 | 主集 | 辅集 |
|---|---|---|
| `tituli sacri`（还愿碑） | 16 | 17 |
| `tituli operum`（工程碑） | 4 | 4 |
| `tituli operum; tituli sacri` | 4 | 4 |
| `tituli sepulcrales`（墓碑） | 10 | 49 |
| `tituli honorarii`（颂碑） | 0 | 7 |
| 其他/混合 | 0 | 6 |
| EDCS 未标 | 6 | 14 |

主集以还愿碑为主（20 条 sacral），墓碑只有 10 条，且没有颂碑。这解释了主集为何“官职种类少”：还愿碑通常只记与本次奉献有关的身份（如 `flamen` 或 `decurio`），不会罗列完整仕途；而辅集近半是墓碑（49 条，其中 10 条为本人所立），加上 7 条纯颂碑（另有 1 条颂碑+工程碑），才有条件列出 duovir / aedilis / quaestor 等完整经历。

因此，主集的 40 条更适合回答“退伍者自己在碑铭中强调什么市镇身份”，而不是“退伍者实际担任过哪些职务”的无偏样本。

---

## 四、解释

### 4.1 市议员与祭司：退伍者最常获得的市政身份

decurio 与 flamen 合计覆盖主集的绝大多数。两者都是“进入城市精英圈”的标志，但门槛不同：

- **decurio** 需要财产资格，通常由城市议会 cooptatio 或 adlectio 接纳；退伍者若在服役期间积累了一定资本，且定居于驻军城市，较容易进入。
- **flamen（perpetuus）** 是市政祭司，常由 decurio 阶层出任，需承担公共祭典与赞助费用；在北非城市，它几乎是城市精英的“标准配置”。

退伍者把 decurio / flamen 刻在还愿碑上，说明这两个身份最能体现其地方地位。

### 4.2 市政长官为何少

duovir、aedilis、quaestor 是年度长官，竞选与任职成本更高，且往往要求先经过 decurio 层级。退伍者若在中年以后才定居城市，未必有足够时间、财富与人脉走完整个 cursus。主集中只有 9 条（22.5%）出现市政长官，且多数与 decurio 同时出现；真正“只记长官”的 2 条都是 quinquennalis，其中 1 条还是 canabae 的 quinquennalis。

另一个原因是文体：还愿碑不必列完整仕途。辅集的颂碑与墓碑中 duovir / aedilis / quaestor 明显更多，说明不是退伍者“没有”这些职务，而是主集的碑铭类型不强调它们。

### 4.3 军团与辅助军

主集中军团 17 条、辅助军 5 条，比例约 3.4:1；辅集为 47:12，约 3.9:1。两者接近，说明在本数据集中辅助军退伍者担任市镇职务的碑铭确实少于军团，但差距没有达到“辅助军几乎不存在”的程度。

辅助军 5 条的职务全部是 decurio 或 flamen，没有市政长官。这可能与辅助军退伍者的定居模式有关：他们更常定居于军团营地旁的 `canabae`，在那里担任 `decurio canabensium` 或 `quinquennalis`，而不是进入殖民地的年度长官序列。EDCS-15400031（T. Flavius Longinus）是典型：他同时是 `decurio coloniae Dacicae`、`decurio municipii Napocae`、`decurio kanabensium`，跨三个共同体。

但必须强调：辅助军主集只有 5 条，且 14 条主集铭文未标部队。任何“辅助军官职天花板更低”的结论都只能是提示性的，不能当作统计证明。

### 4.4 北非的 flamen 模式

Numidia 12 条主集中，flamen 出现频率很高（EDCS-23100425、23100035、23100036、15700080、16201717、20600047、24800676、24800693、09701820 等）。这与北非城市以 `flamen perpetuus` 作为城市精英最高荣誉之一的制度背景一致。Dacia 则更多出现 decurio 与 canabae 职务（EDCS-15800123、15400031、11300757、11300758、11201433）。

### 4.5 自我表述 vs. 他人表述

主集与辅集的差异（40 vs 101；decurio 57.5% vs 49.5%；duovir 15.0% vs 16.8%；aedilis 2.5% vs 10.9%）本身就是结论：

- 退伍者自己立碑时，最愿意强调的是 decurio 与 flamen；
- 他人（继承人、城市、同僚）为退伍者立碑时，更可能完整罗列其全部职务，因此 aedilis、quaestor、pontifex 的比例上升。

如果论文要讨论“退伍者的社会流动”，应把“自我表述”与“他人评价”分开，不能把两者合并成一个比例。

---

## 五、局限

1. **EDCS 年代字段大量为空**：主集只有 25/40 有年代区间，辅集 69/101；年代统计只能作粗线条描述。
2. **“立碑人”判定依赖动词与句式**：残缺铭文中动词缺失者标 medium（主集 6 条），可能低估或高估。
3. **自选择偏差**：只有任 decurio / flamen 且有能力刻石者才留下碑铭；不能把 40 条的比例当作退伍群体真实的任职分布。
4. **EDCS 文本为规范化展开**：缩写还原可能有误；关键条目应核对 CIL / AE 原文（Excel 中已列 `publication`）。
5. **canabae 职务的归属**：`decurio canabensium`、`quinquennalis canabensium` 是否算“市镇职务”有争议；本报告计入并单独标注（4 条）。
6. **样本量小**：辅助军主集仅 5 条，军团/辅助军对比只能作提示性讨论。
7. **EDCS 覆盖偏差**：EDCS 对某些行省、某些铭文类型的收录并不均衡；行省分布不能直接当作历史现实分布。

---

## 六、附录：主集 40 条清单

| #   | EDCS-ID       | 姓名                          | 服役    | 部队                    | 市镇职务                                 | 行省                           | 年代      | 置信     |
| --- | ------------- | --------------------------- | ----- | --------------------- | ------------------------------------ | ---------------------------- | ------- | ------ |
| 1   | EDCS-13001116 | C. Vasidius Bellicus        | 城市步兵队 | cohors X urbana       | decurio 市议员；aedilis 营造官；duovir 双人委员  | Africa proconsularis         | —       | high   |
| 2   | EDCS-13001124 | C. Artorius Tertullus       | 未详    | —                     | flamen 祭司                            | Africa proconsularis         | —       | high   |
| 3   | EDCS-13000997 | L. Caelius Sabinus          | 城市步兵队 | cohors I urbana       | decurio 市议员；flamen 祭司                | Africa proconsularis         | —       | high   |
| 4   | EDCS-04000893 | Q. Obstorius Honoratus      | 城市步兵队 | cohors I urbana       | decurio 市议员；flamen 祭司；duovir 双人委员    | Africa proconsularis         | —       | high   |
| 5   | EDCS-15800123 | Claudius Atteius Celer      | 军团    | legio XIII Gemina     | decurio 市议员                          | Dacia                        | 201-300 | high   |
| 6   | EDCS-15400031 | T. Flavius Longinus         | 辅助军   | ala II Pannoniorum    | decurio 市议员                          | Dacia                        | 117-180 | high   |
| 7   | EDCS-08900553 | C. Iulius Frontonianus      | 军团    | legio V Macedonica    | decurio 市议员                          | Dacia                        | 180-211 | high   |
| 8   | EDCS-11200448 | Aurelius Laecanius Paulinus | 辅助军   | cohors I Vindelicorum | decurio 市议员                          | Dacia                        | 211-212 | high   |
| 9   | EDCS-24500528 | M. Antonius Maximus         | 未详    | —                     | decurio 市议员                          | Dacia                        | 238-244 | high   |
| 10  | EDCS-09700722 | Valerius Themo              | 未详    | —                     | decurio 市议员                          | Dacia                        | 201-300 | high   |
| 11  | EDCS-08901119 | M. Cocceius Alexander       | 未详    | —                     | augur 占卜官                            | Dacia                        | 231-270 | medium |
| 12  | EDCS-26600919 | L. Valerius Rufus           | 军团    | legio XIII Gemina     | decurio 市议员；quaestor 财务官；duovir 双人委员 | Dacia                        | 107-270 | high   |
| 13  | EDCS-28400663 | M. Ulpius Martialis         | 未详    | —                     | decurio 市议员                          | Dacia                        | 222-250 | medium |
| 14  | EDCS-30301358 | M. Nasidius Secundus        | 军团    | legio X Gemina        | decurio 市议员                          | Dalmatia                     | 131-200 | high   |
| 15  | EDCS-09300472 | P. Aelius Clemens iunior    | 未详    | —                     | duovir 双人委员；quinquennalis 五年任长官      | Dalmatia                     | 171-300 | high   |
| 16  | EDCS-14501031 | L. Caecilius Aemilianus     | 近卫军   | cohors I praetoria    | decurio 市议员；duovir 双人委员              | Latium et Campania / Regio I | —       | high   |
| 17  | EDCS-26300418 | L. Cassius Restutus         | 辅助军   | ex decurione alae     | flamen 祭司                            | Mauretania Caesariensis      | 235-235 | high   |
| 18  | EDCS-11300757 | T. Flavius Alexander        | 军团    | legio V Macedonica    | quinquennalis 五年任长官                  | Moesia inferior              | 138-161 | high   |
| 19  | EDCS-11300758 | L. Licinius Clemens         | 军团    | legio V Macedonica    | quinquennalis 五年任长官；decurio 市议员      | Moesia inferior              | 138-160 | high   |
| 20  | EDCS-11201433 | T. Aurelius Atticus         | 军团    | legio IIII Flavia     | quinquennalis 五年任长官；decurio 市议员      | Moesia superior              | 151-200 | high   |
| 21  | EDCS-30100673 | C. Iulius Valens            | 军团    | legio VII Claudia     | decurio 市议员                          | Moesia superior              | 151-250 | high   |
| 22  | EDCS-23100425 | C. Iulius Montanianus       | 军团    | legio III Augusta     | flamen 祭司                            | Numidia                      | —       | high   |
| 23  | EDCS-16202028 | T. Flavius Breucus          | 辅助军   | ala I Pannoniorum     | flamen 祭司                            | Numidia                      | —       | high   |
| 24  | EDCS-23600569 | C. Iulius Crescens          | 未详    | —                     | quaestor 财务官；duovir 双人委员；flamen 祭司   | Numidia                      | —       | high   |
| 25  | EDCS-31200126 | C. Munatius Felix           | 未详    | —                     | flamen 祭司                            | Numidia                      | —       | high   |
| 26  | EDCS-09701820 | C. Iulius Rogatus           | 军团    | legio III Augusta     | flamen 祭司                            | Numidia                      | —       | high   |
| 27  | EDCS-23100035 | L. Propertius Martialis     | 未详    | —                     | flamen 祭司                            | Numidia                      | —       | high   |
| 28  | EDCS-23100036 | L. Propertius Martialis     | 未详    | —                     | flamen 祭司                            | Numidia                      | —       | high   |
| 29  | EDCS-15700080 | M. Pompeius Pudentianus     | 未详    | —                     | flamen 祭司                            | Numidia                      | —       | high   |
| 30  | EDCS-09900287 | Aurelius Valerianus         | 辅助军   | ex decurione alae     | decurio 市议员                          | Pannonia superior            | 291-350 | high   |
| 31  | EDCS-26600215 | M. Valerius Marinus         | 军团    | legio I Adiutrix      | decurio 市议员                          | Pannonia superior            | 101-200 | high   |
| 32  | EDCS-26600441 | Iulius Victorinus           | 未详    | —                     | decurio 市议员                          | Pannonia superior            | 86-91   | high   |
| 33  | EDCS-26600364 | L. Valerius Censorinus      | 军团    | legio I Adiutrix      | decurio 市议员                          | Pannonia superior            | 101-150 | high   |
| 34  | EDCS-05100869 | C. Atilius Mocetius         | 军团    | legio VIII Augusta    | sevir Augustalis 六人祭司；decurio 市议员    | Transpadana / Regio XI       | 71-100  | high   |
| 35  | EDCS-21500273 | Sextus Restianus Iustus     | 未详    | —                     | decurio 市议员                          | Umbria / Regio VI            | 101-230 | high   |
| 36  | EDCS-16201717 | M. Virrius Diadumenus       | 军团    | legio III Augusta     | flamen 祭司                            | Numidia                      | —       | medium |
| 37  | EDCS-20600047 | P. Maccaeus Silvanus        | 未详    | —                     | flamen 祭司                            | Numidia                      | —       | high   |
| 38  | EDCS-24800676 | C. Antonius Alexander       | 军团    | legio III Augusta     | flamen 祭司                            | Numidia                      | 147-149 | medium |
| 39  | EDCS-24800693 | Q. Iulius Martialis         | 军团    | legio III Augusta     | flamen 祭司                            | Numidia                      | 147-149 | medium |
| 40  | EDCS-15800227 | C. Iulius Valerius          | 军团    | legio XIII Gemina     | decurio 市议员                          | Dacia                        | 193-211 | medium |

### 6.1 六条 medium 置信度条目

- **EDCS-08901119**（M. Cocceius Alexander，augur）：文本残缺，`veteranus ex centurione` 与 `augur municipii Septimi Porolissensis` 可辨，但动词与部分人名缺失。
- **EDCS-28400663**（M. Ulpius Martialis，decurio）：墓碑，`decurio coloniae Sarmizegetusae` 可辨，但立碑动词不完整。
- **EDCS-16201717**（M. Virrius Diadumenus，flamen）：`curia veteranorum` 成员，`flamen perpetuus` 可辨，但“退伍”身份由 curia 推得。
- **EDCS-24800676**（C. Antonius Alexander，flamen）：同上，`curia Hadriana felix veteranorum` 成员。
- **EDCS-24800693**（Q. Iulius Martialis，flamen）：同上。
- **EDCS-15800227**（C. Iulius Valerius，decurio）：还愿碑，`decurio coloniae Sarmizegetusae` 可辨，但 `votum solvit` 的动词缺失。

### 6.2 同人重复

主集中只有 L. Propertius Martialis 重复：EDCS-23100035、EDCS-23100036（均 Verecunda），按 2 条铭文计、按 1 人计，故主集为 40 条铭文、39 个姓名。

辅集的重复更多：L. Valerius Rufus（2 次）、T. Flavius Breucus（2 次）、L. Propertius Martialis（2 次）、M. Pompeius Pudentianus（4 次）、C. Iulius Valerius（2 次）。这些重复很可能多为同一人跨多块碑铭出现，因此辅集的实际人数低于 94；本报告只按“姓名”统计，不做进一步 prosopography 合并。

### 6.3 数据文件

- 工作簿：`outputs/EDCS_退伍士兵市镇职务碑铭.xlsx`（8 个工作表：说明、立碑人核心表、全部铭文、统计_按职务、统计_按服役类型、统计_按行省、统计_交叉、铭文全文）。
- 主集 CSV：`data/municipal_veterans/municipal_veterans_dedicator.csv`。
- 辅集 CSV：`data/municipal_veterans/municipal_veterans_all.csv`。
- 统计 JSON：`outputs/stats.json`。

---

*报告由 EDCS 2022 数据自动检索 + 人工逐条判定生成；所有 EDCS-ID 均可在 EDCS 数据库中回查。*
