---
title: Electron contextBridge 渲染侧替换 invoke 不可达——注入"看似成功"实为弱断言
type: knowledge
tags: [electron, contextbridge, testing, ipc, hidden]
severity: medium
status: resolved
first_seen: 2026-11-14
last_seen: 2026-11-14
occurrences: 1
---

## 错误描述

**发生时间**: 2026-11-14 21:45-22:05（Trace A05 搜索 R3 冒烟开发中）
**错误内容**: 在渲染进程通过 CDP `Runtime.evaluate` 替换 `window.trace.invoke`（preload 经 contextBridge 暴露的 IPC 桥）做故障注入——属性赋值（`t.invoke = wrapper`）与 `Object.defineProperty(t, 'invoke', { get: () => wrapper })` 两种方式均"看起来成功"：`typeof` 为 function、`window.trace.invoke !== original` 为 true、赋值不抛错。但真实桥调用 100% 绕过 wrapper——调用计数探针（包装层 push 数组后手动调一次 `window.trace.invoke` 再读计数）证实 `wrapper-bypassed`。基于此的注入型测试断言全部弱化：注入失效时（如注入"坏词返回错误"退化为"坏词真实无命中"），断言碰巧仍通过（隐性错误）。
**错误诱因**: `window.trace` 是 `contextBridge.exposeInMainWorld` 暴露到 main world 的**跨上下文代理**。渲染侧对它的属性赋值只落在代理自身的属性表（get 返回 own property，故比较/typeof 全部"正常"），但真实 IPC 函数调用由代理转发到 preload 上下文的原函数，不经过代理 own property——赋值与 defineProperty 都拦不到。

## 环境信息

- Windows 11 / Electron 44（contextIsolation 默认开启）/ Chromium CDP（Runtime.evaluate）
- 项目：溯源 Trace 桌面端 A05 搜索浮层返修（R2→R3），隔离生产 Electron 冒烟
- 关联历史：R2 交付的 S5c「生产窗 bridge 分流注入 23 错误」按此机制属注入未生效的弱断言（2026-11-14 Codex R3 独立复验确认："历史 renderer S5c 缺注入命中证据，本次以主进程记录取代其故障取证"）

## 复现步骤

1. main world evaluate：`const original = window.trace.invoke.bind(window.trace); window.trace.invoke = (ch, p) => { counter++; return original(ch, p) }`
2. 属性检查全部"正常"：`typeof window.trace.invoke === 'function'`、`window.trace.invoke !== original` 均为 true
3. 触发一次真实 IPC 调用（如搜索查询），读 `counter`——为 0，调用未经过 wrapper

## 解决方案

### 方案一：主进程级注入（已验证，做法可复现）

启动隔离 Electron 时给主进程开调试通道，经它在**主进程上下文**里替换目标 IPC 通道的处理函数：

1. 启动参数加 `--inspect=127.0.0.1:<端口>`（与渲染进程的 `--remote-debugging-port` 并存）；主进程调试端点为 `http://127.0.0.1:<端口>/json/list`，取 `type === 'node'` 的目标连接
2. 主进程上下文里全局 `require` 不可见，用 `process.mainModule.require.bind(process.mainModule)` 取 `electron`
3. 注入点：`ipcMain._invokeHandlers`（Electron 内部属性；44.2.0 下为 Map，值为处理函数本身）。`get(channel)` 取出原函数，`set(channel, 包装函数)`；包装函数签名 `(event, payload)`，返回值原样成为渲染侧 `invoke` 的结果——返回 `{ ok:false, code, message, data:null }` 即与真实失败形态一致
4. 包装函数内维护调用计数与每次调用的关键词、是否命中注入规则、去向（转发/失败/挂起后转发），供探针读回
5. 模式：透传、失败、挂起（直到显式释放）、延迟
6. 时序：处理函数可能注册得晚于连接，安装前先轮询 `has(channel)`；安装成功不等于生效，**必须用调用计数证明**（探针对每个场景断言计数增量，并设"不应发查询"的负对照，增量须为 0）

依据：Trace `CC-MOBILE-SEARCH-BASELINE-02`（2026-11-24）按此做法完成，注入脚本与驱动见 `D:/Code/.worktree/Trace/android-period-p1/docs/audit/evidence/2026-11-24-mobile-search-baseline/tools/main-inject.js` 与 `harness.cjs`。Codex 在 2026-11-14 的 R3 复验中也用主进程注入补齐了故障取证。

注意：`_invokeHandlers` 是内部属性，结构不符时注入脚本应直接返回"边界不存在"让探针失败，不要退回渲染侧替换。

### 方案二：防御性探针（无法主进程注入时）

1. 注入后立即做可达性探针：包装层维护调用计数，手动调一次被包装函数，计数不增长即判定注入无效——NEVER 用属性比较（`!==`）当注入生效证据
2. 注入无效时如实登记"生产级取证未覆盖"，指向单测受控覆盖，不伪造注入场景

## 预防措施

- 任何"替换桥/模块函数做注入"的验证，必须带**调用计数可达性探针**——注入"看似生效"（属性比较通过）与"实际可达"（调用经过包装层）是两回事
- Electron contextIsolation 架构下，渲染侧永远拦不到 contextBridge 真桥；故障注入一律走主进程 handler 层
- 注入型测试断言要自问：注入失效时该断言是否仍然通过？若是，此断言不构成注入生效的证据（弱断言）
- 主进程被长时间占用时（大量文件变更触发重建），经主进程转发的调试命令与 IPC 响应会延迟数十秒——探针的超时要按场景放宽，否则"求值超时"会被误判成功能失败
