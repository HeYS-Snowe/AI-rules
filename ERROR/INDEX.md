# 错误资源库索引

> 自动维护 — 新增或更新条目时同步更新本文件
> 完整说明见 [README.md](README.md)

---

## 按类型

### code

- [check-then-write-race-atomic-create](entries/check-then-write-race-atomic-create.md) — 检查"不存在"与写入分离的并发覆盖：缺文件安装最终落盘必须用原子排他创建（硬链接 EEXIST），加检查不是修复
- [vue-router-cached-bootstrap-failure](entries/vue-router-cached-bootstrap-failure.md) — 路由重定向后的重复守卫调用会重跑失败的 store 初始化；缓存错误终态直到显式重试
- [inline-span-transform-ignored](entries/inline-span-transform-ignored.md) — 裸 span（非替换 inline）不可 transform，transform 计算值存在但被静默忽略，需 display:inline-block
- [catch-comment-claims-phantom-mechanism](entries/catch-comment-claims-phantom-mechanism.md) — 空 catch 注释声称"由别处弹出"但该机制不存在——采信注释前先验证机制真实存在
- [scroll-snap-container-mismatch](entries/scroll-snap-container-mismatch.md) — overflow 滚动容器与 JS 操纵的滚动器错位（scroll-snap 挂子容器而 JS 用 window.scrollTo），滚动静默失败
- [self-test-shares-reference-with-oracle](entries/self-test-shares-reference-with-oracle.md) — 比对器自检直接复用预期对象的引用，"故意改坏"的自检照样通过（隐性错误）：自检样本须深拷贝，且反向自检必须存在

### config

- [deepcode-mcp-http-unsupported](entries/deepcode-mcp-http-unsupported.md) — Deep Code MCP 仅支持 stdio，HTTP MCP 需用 mcp-remote 包装

### dependency

- [copied-venv-pip-target-source](entries/copied-venv-pip-target-source.md) — 复制 venv 后用 Scripts\pip.exe 安装包会落到原始 venv，用 python -m pip

### environment

- [git-clone-schannel-proxy-not-routed](entries/git-clone-schannel-proxy-not-routed.md) — GitHub clone 中途 schannel 断连：本机代理在跑但 git 未配代理在裸连；先 netstat 探端口再对 github.com 域配 proxy
- [windows-git-spawn-overhead](entries/windows-git-spawn-overhead.md) — Windows 循环内逐文件 spawnSync git 阻塞事件循环数秒，批量合并单进程
- [pygame-mixer-forces-stereo](entries/pygame-mixer-forces-stereo.md) — pygame mixer 强制 stereo，get_raw 需去交错才可当单声道（写 WAV/喂 ASR 前先实测 get_init）
- [flutter-gradle-init-repositories-conflict](entries/flutter-gradle-init-repositories-conflict.md) — 用户级 Gradle init 脚本全局注入仓库，与 Flutter included build 的 FAIL_ON_PROJECT_REPOS 冲突
- [flutter-pub-cache-cross-drive-rename](entries/flutter-pub-cache-cross-drive-rename.md) — Windows 上 Pub 更新依赖缓存时临时包目录跨盘重命名失败，本地验证可在现有依赖可用时使用 `--no-pub`
- [npm-ebusy-claude-exe-locked](entries/npm-ebusy-claude-exe-locked.md) — 运行中的 claude.exe 锁定文件导致 npm 全局更新报 EBUSY，先退出所有 Claude Code 会话再安装
- [dsh-cli-credential-schema-generation-gap](entries/dsh-cli-credential-schema-generation-gap.md) — dsh CLI 与桌面版凭证 schema 代差（rc.6 只认平铺格式）；改共享凭证文件致桌面版崩溃——桌面版与 CLI 代码独立、数据共享，动前盘点所有读者

### ai-behavior

- [heredoc-append-duplicate-symbol](entries/heredoc-append-duplicate-symbol.md) — heredoc 盲追加 TS 文件导致重复 main() 声明，优先用 Edit 工具

### workflow

- [deepcode-agentsmd-scope](entries/deepcode-agentsmd-scope.md) — 项目存在 AGENTS.md 时，Deep Code 用户级全局规则不加载

### knowledge

- [node-symlink-isdirectory-false](entries/node-symlink-isdirectory-false.md) — Node 符号链接条目 isDirectory() 为 false，扫描需检查 isSymbolicLink()
- [gitee-release-chinese-garbled](entries/gitee-release-chinese-garbled.md) — Gitee 发布四坑：令牌作 username、target_commitish、中文走 JSON 文件传输、附件 100MB 上限
- [gsap3-className-plugin-removed](entries/gsap3-className-plugin-removed.md) — GSAP 3 移除 className 特殊属性，className 补间把 class 写成字面量 "+=on"（隐性错误，加类改用 classList + delayedCall）
- [node-spawnsync-buffer-input](entries/node-spawnsync-buffer-input.md) — spawnSync encoding=buffer + 字符串 input 抛 ERR_UNKNOWN_ENCODING（被 catch 吞掉时静默失败）
- [terminal-glyph-width-mismatch](entries/terminal-glyph-width-mismatch.md) — 终端字符宽度三方（Ink 测量/终端渲染/项目自算）不一致导致动画帧抖动，修复靠实测不靠猜测
- [hidden-message-breaks-sequence-asserts](entries/hidden-message-breaks-sequence-asserts.md) — 新增隐藏消息打破角色序列断言，测试定位须 visibility 过滤
- [migration-script-not-idempotent](entries/migration-script-not-idempotent.md) — 迁移脚本必须幂等——数据已被迁移后重跑会二次嵌套目录
- [electron-contextbridge-renderer-inject-bypassed](entries/electron-contextbridge-renderer-inject-bypassed.md) — contextBridge 渲染侧替换 invoke"看似成功"实不可达（跨上下文代理），注入验证须调用计数探针+主进程注入（可复现做法：--inspect + ipcMain._invokeHandlers，见条目方案一）

---

## 按标签

### electron / testing

- [electron-contextbridge-renderer-inject-bypassed](entries/electron-contextbridge-renderer-inject-bypassed.md)
- [self-test-shares-reference-with-oracle](entries/self-test-shares-reference-with-oracle.md)

### deepcode

- [deepcode-mcp-http-unsupported](entries/deepcode-mcp-http-unsupported.md)
- [deepcode-agentsmd-scope](entries/deepcode-agentsmd-scope.md)
- [windows-git-spawn-overhead](entries/windows-git-spawn-overhead.md)
- [node-spawnsync-buffer-input](entries/node-spawnsync-buffer-input.md)
- [terminal-glyph-width-mismatch](entries/terminal-glyph-width-mismatch.md)

### node / filesystem

- [node-symlink-isdirectory-false](entries/node-symlink-isdirectory-false.md)
- [node-spawnsync-buffer-input](entries/node-spawnsync-buffer-input.md)

### mcp

- [deepcode-mcp-http-unsupported](entries/deepcode-mcp-http-unsupported.md)

### performance / git

- [windows-git-spawn-overhead](entries/windows-git-spawn-overhead.md)

### flutter / gradle

- [flutter-gradle-init-repositories-conflict](entries/flutter-gradle-init-repositories-conflict.md)

### flutter / windows

- [flutter-pub-cache-cross-drive-rename](entries/flutter-pub-cache-cross-drive-rename.md)

### npm / windows

- [npm-ebusy-claude-exe-locked](entries/npm-ebusy-claude-exe-locked.md)

### terminal / unicode

- [terminal-glyph-width-mismatch](entries/terminal-glyph-width-mismatch.md)

### css / transform

- [inline-span-transform-ignored](entries/inline-span-transform-ignored.md)

### vue / vue-router

- [vue-router-cached-bootstrap-failure](entries/vue-router-cached-bootstrap-failure.md)

### gitee / release

- [gitee-release-chinese-garbled](entries/gitee-release-chinese-garbled.md)
| [git-add-a-in-multi-agent-worktree](entries/git-add-a-in-multi-agent-worktree.md) | workflow | 雁阵共享仓库 git add -A 盲打打包并行删除（隐性错误） |
