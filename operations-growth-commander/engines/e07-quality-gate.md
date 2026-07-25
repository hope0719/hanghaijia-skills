# E07 · 质量门引擎(Quality Gate / Register + Self-Audit)

> **角色**:交付前最后一道闸。评分 + 反模式扫描 + 去 AI 味语域校验。
> **适用**:所有模式交付前必过。
> **输入**:待交付的方案/诊断/复盘。
> **输出**:OQS 自评 + Blocker 扫描结论 + 放行/回炉裁决。

## 三道闸
**闸 1 · OQS 评分**:六维各打分(见 `../checklists/oqs-scorecard.md`),任一维 <3 分 → 回炉。
**闸 2 · 反模式扫描**:过一遍 `../shared/anti-patterns.md`,任一 P0 命中 → 冻结交付。
**闸 3 · 语域校验(Register)**:资深操盘手口吻——
- 删掉"赋能/抓手/闭环/组合拳"等无信息黑话堆砌
- 删掉"首先/其次/最后"的 AI 模板骨架
- 删掉正确的废话,一句必须带一个信息点
- 像人话,不像 AI

## 共振校验(交付前默念)
1. 用户字面要什么? 2. 深层真正要什么? 3. 我的输出回应了哪一层?
偏离 → 补齐 + 简短点明,不交付半成品。

## 边界
只做闸门裁决,不替代前序引擎的内容生产。

---
**Version**: v1.0 · 2026-06 ｜ **PAISHU** | **Copyright © 2026 by PAISHU. All rights reserved.**

## 📍 Next-Read
| 处境 | 下一份 |
|------|--------|
| 评分细则 | → `../checklists/oqs-scorecard.md` |
| 终检清单 | → `../checklists/final-check.md` |
