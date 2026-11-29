---
title: 比对器自检与预期共享引用——"故意改坏"的自检照样通过
type: code
tags: [testing, self-test, reference-aliasing, hidden]
severity: medium
status: resolved
first_seen: 2026-11-24
last_seen: 2026-11-24
occurrences: 1
---

## 错误描述

**发生时间**: 2026-11-24（Trace 移动搜索基准，CC-MOBILE-SEARCH-BASELINE-02）
**错误内容**: 给一个"实际结果 vs 预期"的比对器写自检：`--self-test` 用预期文件充当实际结果（应退出 0），`--self-test --corrupt` 再故意改坏一处（应退出 1）。自比对退出 0，但故意改坏后**仍然退出 0**，报告"47 条全部一致"。比对器本身是正确的，是自检代码让它看起来无效。
**错误诱因**: 自检构造"实际结果"时直接复用了预期对象（`hits: testCase.expected`，同一引用），"改坏"改的是同一个对象，预期与实际一起变。更深一层：如果没写 `--corrupt` 这条反向自检，根本不会发现自比对是"引用相等"的空转。

## 环境信息

- Node.js 24 / 纯 JavaScript 命令行工具
- 项目：溯源 Trace 移动对齐基准，Android 搜索实现的比对工具

## 复现步骤

1. `expected = [{ snippet: 'A' }]`
2. `actual = [{ hits: expected[0] }]`
3. `actual[0].hits[0].snippet += '（改坏）'`
4. 比对 actual 与 expected → 全等

## 解决方案

### 方案一：自检样本深拷贝 + 反向自检必须存在

1. 自检用的"实际结果"一律由预期**深拷贝**得到（`JSON.parse(JSON.stringify(value))` 或等价的结构化克隆），再施加篡改
2. 每个比对器/验证器都配两条自检：正向（自比对通过）与反向（故意改坏必须失败）；交付前两条都要实跑并记录退出码
3. 篡改后确认篡改确实生效（改坏的值不等于原值），否则抛错而不是静默继续

## 预防措施

- "验证器自己有效吗"和"被验证的东西对吗"是两个问题；前者需要独立的反向证据
- 凡是"用预期当输入"的自检，默认怀疑它是空转，先写一条会失败的反向用例
- 同类教训：注入型测试的"注入看似生效"（见 [electron-contextbridge-renderer-inject-bypassed](electron-contextbridge-renderer-inject-bypassed.md)）——对照与证据必须真的在区分"对"与"错"
