# 专著正文的独立审读

按[多代理总入口](../SKILL.md#independent-monograph-review)判定是否派遣。主代理先读[专著正文标准](../../econ-writing-workflow/references/monographs/01_chapter_and_section_prose.md)，依[启动清单](controller_startup_checklist.md#monograph-review-scope)区分只读意见、写作和正式验收。已进入本流程时沿用当前分工，不循环加载。

新写一节时，动笔前完成适用的准备，成稿后再交独立审读。单节候审意见只覆盖实际读过的内容。是否启动正式验收、采用哪一种模式，按[原协议](exhaustive_semantic_qa_protocol.md#qa-scope-and-supported-inputs)依实际任务判定。不能因只写一节就按局部润色处理，也不能据此宣称全书已验收。仅按作者核定文本原样写回且结构未变时，核对写回结果即可，除非作者另要求审读。

## 派给谁

触发独立审读时，A、B 必派。每个角色由不同的原生子代理承担，审读者均不参与被审版本的起草或修改。遵守作者限定的范围、人数和读写权限。A 至 D 只提意见，不替代正式验收角色。学术审美审查沿用原有规定。

| 角色 | 首轮材料 | 要回答的问题 |
|---|---|---|
| A　独立读者 | 只给隐去标题和出处的开头或逐段首句。收回首次判断后，必要时再给同组尾句。 | 读者预期下文讲什么？相邻各项有何不同？哪处细节像主旨，哪处看不清？逐一定位。 |
| B　[论证逻辑](agent_roles.md#argument-logic-role) | 同一版本中被概括的正文、必要定义和相邻过渡。检查节首时，先不给 B 看节首，让其分别读各小节。检查小节首时，先不给 B 看小节首，让其分别读各分项。 | 各部分实际说明了什么？每项用一句话归纳并标明依据，指出并列、因果或递进关系，以及重复、遗漏、交叉或收束问题。 |
| C　经济学与证据 | 涉及实质经济论证、事实或数据时加派。给完整相关段落、比较条件、图表、出处及可核实材料。 | 借用[经济逻辑](agent_roles.md#economic-logic-scope-and-qualifiers)和[证据强度](agent_roles.md#evidence-and-claim-strength)的判断标准。主体的约束、选择和结果能否相接？证据支持到哪一步，有无缺口或口径误读？ |
| D　[中文措辞](agent_roles.md#diction-and-linter-role) | 系统润色时，待内容问题解决并通过适用的语义和文献检查，再给原句、邻段、须保留的术语和限定。 | 哪些位置口语化、指代不明、空泛或重复？怎样保留原意？ |

## 如何交接

- 复用同一份 [paper_state](paper_state_protocol.md)，记录作者要求及来源、保护项、证据、范围、版本指纹和原文位置。只读时可在会话内保留最小记录。若另有章节执笔代理，沿用[章节任务卡](section_agent_protocol.md#section-card)和[主代理协调流程](cross_agent_collaboration_protocol.md#core-rule)。
- 派遣、回收和补审遵循[原生派遣说明](controller_startup_checklist.md#native-dispatch)。按[任务交接](handoff_templates.md#delegation-template)和[返回模板](handoff_templates.md#return-template)只传适用字段。标明任务、角色、材料编号、可读范围、只读要求、问题和返回格式。回报实读范围、位置、原句依据、判断、疑点和未核部分。粘贴的摘录由主代理核对出处。
- 主代理分别准备材料并保管可能透露答案的字段。A 的原句按范围连续编号，保留原序、标点和限定，新旧版本用中性代号。保留原句自带的信息，不给标题、目录、预期层数、方案、结论或泄露答案的路径。A 不查全文。B 首轮只读指定正文，不看待检的概括、作者预期答案或 A 的判断。片段缺少可独立核对的正文时，B 只查片段内部的支持关系，明确哪些判断无法归纳。

## Word 正文

先确定作者指定的当前文件及可见修订版本。只读审稿可直接读取 Word，在原文件中定位章节、段落、表格、题注和注释。对照原顺序、引用、数字、标点和必要上下文，区分原稿、展示用摘录和写回稿。专读首句不能宣称核过全文。

若启动正式脚本，先按[输入要求](exhaustive_semantic_qa_protocol.md#qa-scope-and-supported-inputs)导出 UTF-8 的 `.md`、`.txt` 或 `.tex` 文本，并保留 Word 和导出稿各自的指纹及位置对应。核对所需可见内容，特别是表格、图注、脚注、公式、文本框和修订。普通段落提取可能遗漏这些对象。导出缺内容时补核并修正覆盖范围，未完整覆盖时不得报正式验收通过。

## 怎样判断与复查

收齐 A、B 的独立判断后，主代理按[专著正文标准](../../econ-writing-workflow/references/monographs/01_chapter_and_section_prose.md)第 8 节，把作者要求、B 读出的正文主张和 A 预期的内容逐项对照，回看完整原文与相邻分工。开头要覆盖主要判断，例证和参数可以留在正文。核对适用的 C、D 意见，依[通用冲突处理规则](integration_and_conflict_resolution.md#resolution-rules)裁决，列明原文位置、差异、最小建议、未决分歧及未核部分。

只问意见时保留原稿。获准修改后，从实际新稿重取改动段、相关各层概括、相邻首尾句及受影响的证据，交对应角色复读。盲读另派未见旧结论的新读者。旧稿意见不能充当新稿验收。
