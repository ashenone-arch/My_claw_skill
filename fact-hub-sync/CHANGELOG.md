# Fact Hub Sync CHANGELOG

> 版本历史记录。

## v3.5 (2026-09-14)

### 核心修复：log.md 一致时的"本地修改漏推"（自 v1.3 起潜伏）

v1.3 引入的快速路径在**两边 log.md 字节级一致**时，把**全部冲突无差别跳过**
（`tie_conflict.extend(conflict)`）。结合文件分类规则——只有"远程不存在"的文件才算
`local_only`（无条件推送），**"修改已有文件"必然被归为 `conflict`**——后果是：

> 任何**未伴随 log.md 更新**的本地修改都不会被推送，且只要 log.md 保持一致就不会自动补推。

实际表现：修改了已存在的 KB 文件但没写日志 → 同步输出恒为 `treating N conflicts as skipped`、
`PUSH 0`。实测事故：目录合并改了 4 个文件未写日志 → 首轮同步只删除了远程副本、合并内容未推送。

对称地，**未写日志的远程修改也不会被拉取**。

### 修复内容

- **log.md 一致时改为逐文件裁定**（不再无差别跳过）：用 `.syncstate` 快照与该文件当前
  远程 blob 比较——
  - 快照 blob == 当前远程 blob → 该文件在上次同步时本地与远程一致、且此后远程未变
    → **本地是唯一修改方 → 推送**
  - 否则（远程也变过 / 无快照）→ 无法判定 → 保守跳过
- **显式告警**：逐文件打印 `CONFLICT -> PUSH/SKIP` 原因；存在跳过项时追加
  `WARNING: N file(s) modified locally but NOT pushed (log.md unchanged and remote state ambiguous)
  — update log.md, then re-run sync`
- **SUMMARY 行**在存在跳过项时标注 `(WARNING: N file(s) NOT pushed)`
- **结果 JSON** 新增 `not_pushed_log_unchanged`（文件清单），使漏推可被程序化发现

### 为什么判据成立

`.syncstate` 记录的是上次同步时本地的 blob。若它与**当前远程** blob 相等，说明该文件在上次
同步时本地与远程一致、且此后远程没动过 → 本地改动可安全推送。若不等，可能是远程也变了、
也可能是此前被跳过的本地改动 → 无法判定，故保守跳过。该判据**不依赖 mtime**，与 v1.3 引入
快速路径的初衷（规避文件时间戳不可靠）不冲突。

### Changed

- **sync.py v2.3 → v2.4**：docstring / print / argparse / User-Agent 共 7 处版本号统一
- **SKILL.md v3.4 → v3.5**：核心机制与"增量原理"补充冲突逐文件裁定说明；踩坑日志新增 1 条
- **CHANGELOG.md**：新增 v3.5 条目

### 验证

- 语法编译通过；`--help` 显示 v2.4；7 处版本号一致
- 复现场景实测：对已存在文件追加 1 字节且**不写 log.md** → `LOG: log.md identical → per-file
  ruling against .syncstate snapshot` → `CONFLICT -> PUSH (remote unchanged since last sync)`
  → `Push 1/1`（修复前该场景恒为 PUSH 0）
- 还原测试：截断回原字节数后再次同步 → 再次推送还原；最终幂等同步 149 files 全 skip、
  本地与远程内容一致

---

## v3.4 (2026-09-14)

### 核心修复：删除检测失效（自 v2.0 起潜伏）

v2.0 条目声称新增"删除检测（安全保护）"，但该功能**从未真正落地**：`remote_deleted_locally`
只被初始化、**全文件 0 处 `.append` 赋值**，DELETE 分支（line 436-437、509-510）为死代码。后果：

1. `--allow-delete` 是**空操作**——传了也不会删除远程任何文件
2. "远程有、本地已删除"的文件被归入 `remote_only`（line 369）→ `to_pull`（line 431）
   → 被下载回本地（line 449），使**本地删除永远无法生效**

实际表现：合并/删除重复目录后，每次 `--mode sync` 都把目录重建回来。

### 修复内容

- **新增 `list_local_paths(local_root)`**：只遍历 `.md` 路径清单、不读文件内容；
  因不看内容，**不受增量 filter 影响**，不会把"因增量而未扫描"的文件误判为"已删除"
- **本地删除检测（步骤 6b）**：判定条件 = 在 `.syncstate` 快照 `file_blobs` 中
  + 本地已不存在 + 远程仍存在
- **从 `remote_only` 中排除**：被判为本地删除的文件不再被拉回
- **新增 `api_delete()` / `delete_file()`**：Contents API DELETE（需提供文件当前 blob SHA；
  缺失 SHA 时拒绝删除）
- **新增远程删除步骤（9b）**：仅在非 `pull` 模式且显式传 `--allow-delete` 时执行；
  否则只报告、不动远程
- **`main()` 新增 `allow_delete` 参数**，CLI `--allow-delete` 透传
- **结果 JSON 扩展**：新增 `deleted` / `delete_failed` / `allow_delete` 统计与
  `delete_failures` 列表；`success` 纳入删除失败判定；`message` 增加 `Delete x/y`
- **`.syncstate` 更新条件**补充 `delete_ok`（删除后需重建快照）

### 附带修复：增量模式重复拉取（自 v2.2 起潜伏）

增量扫描时 `local_files` 只是子集，却仍用 `path not in local_files` 判定"远程独有"，
导致**所有未纳入扫描的远程文件被误判为 remote-only 并重复拉回**——在多终端场景下
（远端变更触发 `effective_filter`）会覆盖本地尚未推送的编辑。

修复：增量模式下只有"不在快照中"的远程文件才算新文件（快照中已有的一定会被
`effective_filter` 覆盖扫描，无需重复拉取）。

### Changed

- **sync.py v2.2 → v2.3**：docstring / print / argparse / User-Agent 共 6 处版本号统一
- **SKILL.md v3.3 → v3.4**：
  - 核心机制与参数说明补上 `--allow-delete` 的语义（原文档遗漏该参数）
  - "增量原理"补充"同一份快照同时用于本地删除检测"
  - "角色"章节新增**规则适用范围**说明：操作员约束适用于执行同步任务；
    用户要求修改 skill 本身属维护范畴，不在该约束内
  - 踩坑日志新增 2 条（删除被静默拉回、增量模式重复拉取）
- **CHANGELOG.md**：新增 v3.4 条目

### Rationale

- 「本地删除」必须以**同步状态快照**为基准判定，而不是以"本地是否扫描到"为基准——
  后者在增量模式下会把"未扫描"与"已删除"混为一谈
- 反向同理：被判为"本地删除"的文件必须从 `remote_only` 中**先行剔除**，
  否则删除保护与拉取逻辑互相抵消
- 删除远程属破坏性操作，保持"默认不删、显式授权才删"的安全姿态

---

## v3.3 (2026-06-24)

### 核心修复：多终端并行同步漏同步（致命缺陷）

v3.1 的增量机制仅依赖本地 log.md 提取变更文件列表，这在多终端场景下失效：
终端A 的变更记录不在终端B 的 log.md 中，导致终端B sync 时远程文件被"假定一致跳过"。

### 新增：.syncstate.json 远程变更哨兵

- **`load_syncstate()`**：读取同步状态快照（上次同步时的远程 tree SHA + 所有文件 blob SHA）
- **`save_syncstate()`**：同步成功后保存新快照
- **`diff_remote_vs_snapshot()`**：对比当前 remote_tree vs 快照，精准定位远程变更文件
- **`get_remote_tree()` 返回值扩展**：从 `(dict, error)` → `(dict, tree_sha, error)`

### 增量逻辑改进

```
sync.py v3.3:
  1. load_syncstate() → 获取上次 tree SHA
  2. get_remote_tree() → 获取当前 tree SHA
  3. 若 tree SHA 未变 → 远程无变更，维持现有增量
  4. 若 tree SHA 变化 → diff_remote_vs_snapshot() → 找出远程变更文件 → 加入扫描列表
  5. 扫描完成后 save_syncstate()
```

### Changed

- **sync.py v2.1 → v2.2**：User-Agent 版本号同步更新
- **SKILL.md v3.2 → v3.3**：执行步骤从 4 步简化为 3 步（去掉手动 log.md 解析和 SYNC 标记追加）
- **.gitignore**：新增 `.syncstate.json` 排除规则
- **CHANGELOG.md**：新增 v3.3 条目

### Rationale

- v3.1 增量设计假定单终端操作，log.md 作为"同步状态"在两终端场景下不可靠
- GitHub tree SHA 是仓库文件树的内容哈希——任何文件变更都触发 tree SHA 变化
- 用 tree SHA 做"远程是否有变更"的哨兵，快照 diff 精准定位变更文件，零额外 API 调用
- 远程 tree SHA 不变的场景（>95%）维持零额外成本

---

## v3.2 (2026-06-04)

### Added
- SKILL.md 第一步新增步骤 2：操作员从当前对话的 `<system-reminder>` 中提取 Python 绝对路径，记为 `{PYTHON}` 占位符

### Changed
- 第三步 sync.py 调用命令中 `python` 替换为 `{PYTHON}`
- 退出前自检中 `python -c "..."` 替换为 `{PYTHON} -c "..."`

### Rationale
- 与 skill-sync v2.2 同源问题：`python` 命令在 Windows Git Bash 下解析不稳定（MSYS2 路径转换 / DLL 不兼容），sync.py 偶发 exit 49
- 方案：`{PYTHON}` 占位符 + `<system-reminder>` 动态注入，零隐私泄露、零维护负担

---

## v3.1 (2026-06-03)

### 新增：log.md 驱动的增量同步

知识库文件增多后，全量扫描所有 .md 文件计算 hash 的耗时线性增长。v3.1 利用 fact-hub v2.2 升级后的 log.md（含 `文件:` 字段），实现增量同步：

- **sync.py 新增 `--files` 参数**：逗号分隔的文件路径列表，仅对指定文件做扫描和 hash 计算（+ log.md 和 README.md 始终包含），其余文件假定与远程一致跳过
- **`scan_local_files()` 增加 `filter_files` 参数**：增量模式下跳过非目标文件
- **SKILL.md 执行步骤重构**：从 3 步（读配置→全量 sync→报告）升级为 4 步（读配置→读 log.md 提取变更→增量 sync→报告 + 追加 SYNC_MARK）
- **SYNC_MARK 机制**：每次同步完成后向 log.md 追加 `<!-- SYNC YYYY-MM-DD HH:MM | push: N, pull: M -->` 标记，作为下次增量同步的起点

#### 效果

| 场景 | v3.0 | v3.1 |
|------|------|------|
| 200 文件，2 个变更 | 200 次 read + 200 次 SHA | 4 次 read + 4 次 SHA |
| 200 文件，无变更 | 200 次 read + 200 次 SHA | 1 次 read log.md → 跳过 |
| 首次同步 | 全量扫描 | 回退全量（无 SYNC_MARK） |

### 依赖

- **fact-hub v2.2**：log.md 新增 `文件:` 字段记录每次写入的变更文件路径

---

## v3.0 (2026-06-03)

### 重大重构：加上"防 AI 越权"框架

v2.x 系列的 SKILL.md 执行步骤已经是脚本化指令（"直接运行 sync.py"），比 skill-sync v1.x 好得多。但缺少 skill-sync v2.0 引入的那套防止 AI 越权的框架。

v3.0 补上了完整的防护：

#### 新增

- **角色定义前置**：SKILL.md 开头明确定义 AI 为"操作员"，限定工作范围为三件事：读配置、跑 sync.py、展示结果
- **最高优先级铁律**：4 条禁止行为 + 对应的事故原因（heredoc 连续失败、重复实现 sync.py、时间戳取 last 导致方向反向、git 混用导致分叉）
- **退出前自检**：报告结果前检查 3 项：是否 write .py/.sh、是否 python -c/heredoc、是否自行调 API
- **踩坑日志**：4 个真实事故案例（来自 v1.1 和 v2.0 的实战教训）
- **`.gitignore`**：排除 `github-config.json`（含 Token）和 `__pycache__/`，提供 Git 层面的兜底保护

#### 架构变更

- **黑盒化**：从"快速参考"表中移除"GitHub API"作为检查差异的方式，改为全部依赖 sync.py
- **规则集中化**：将散落在"Windows 环境注意事项"中的规则整合进最高优先级铁律和踩坑日志
- **冗余精简**：移除"双向同步逻辑"详细表格（sync.py 内部已处理，AI 不需要知道细节）和"与 Git 的交互"章节（合并到踩坑日志）
- **触发条件保留**：保持不变，确保 skill 正常触发

#### 设计原则

与 skill-sync v2.0 一致：
1. 负向提示词放在正向指令之前
2. 模型身份为"操作员"而非"开发者"
3. 实现细节黑盒化——只给接口不给实现
4. 退出前自检利用 Chain-of-Thought 延迟纠正
5. 踩坑日志比抽象规则更有效

---

## v2.1 (2026-05-29)

### 性能优化
- **Git blob SHA 对比**（核心）：冲突检测阶段从逐文件 API 调用改为本地计算 Git blob SHA 后直接与 `remote_tree` 对比
  - `scan_local_files()` 新增 `git_blob_sha` 字段（公式：`sha1(b"blob " + len + b"\x00" + content)`）
  - 冲突检测循环：`remote_tree[rel_path] == git_blob_sha` 替代 `get_remote_file_sha1()`
  - N 文件 → 0 次额外 API 调用（v2.0 为 N 次 `GET /contents/{file}`）
- 版本号统一为 2.1（sync.py docstring / print / argparse 共 4 处）

### 文档更新
- SKILL.md：概述、frontmatter version、文件清单 同步更新

## v2.0 (2026-05-22)

### 核心修复
- **时间戳提取 Bug 修复**（致命）：`extract_last_log_time()` 和 `get_remote_log_time_and_sha1()` 中 `matches[-1]` 改为 `max(timestamps)`
  - 旧逻辑取正则匹配的最后一条，如果历史日志在文件末尾则取到最旧时间，导致方向判定完全反向
  - 新逻辑取所有匹配时间戳中的最大值，确保始终获取最新日志时间
  - 函数重命名：`extract_last_log_time` → `extract_latest_log_time`

### 新增功能
- **删除检测（安全保护）**：新增 `remote_deleted_locally` 分类，检测\"远程存在但本地已删除\"的文件
  - 默认不自动删除远程文件（安全考虑），仅在 SUMMARY 中列出
  - 新增 `--allow-delete` CLI 参数，需用户显式确认后才执行远程删除
  - 结果 JSON 新增 `locally_deleted` 统计和 `locally_deleted_files` 列表

### 文档更新
- **Git 交互警告**：新增\"与 Git 的交互\"章节，说明 sync.py (API) 和 git push 混用导致历史分叉的风险及处理方式
- **删除同步章节**：新增\"删除同步\"章节，描述 `--allow-delete` 模式的使用流程和用户确认要求
- 同步逻辑表新增\"远程有、本地已删除\"行

### 改进
- 版本号统一为 2.0（sync.py 从 v2.1 → v2.0，skill.md 从 v1.3 → v2.0）
- User-Agent 版本标识同步更新

---

## v1.3 (2026-05-19)

### 重大改进
- **log.md 优先裁定**（sync.py v2.1）：冲突方向判断从"逐文件查 commit 时间"改为"比较 log.md 最后日志时间"
  - 两边 log.md 内容一致 → 快速路径，全跳过（避免因文件时间戳不可靠导致的误判）
  - 远程日志更新 → 全量拉取覆盖本地
  - 本地日志更新 → 全量推送覆盖远程
  - log.md 不存在 → 回退到逐文件 commit 时间（兜底）
- **效率提升**：冲突裁定从 O(n) 次 API 调用降为 1 次（只查远程 log.md）

### 设计考量
- log.md 是 Fact Hub 的权威变更记录（精确到分钟），比文件 mtime 和 git commit 时间更可靠
- 避免回滚场景下本地 mtime 更新导致误推

---

## v1.2 (2026-05-19)

### 重大更新
- **新增 `sync.py`**：双向同步脚本，支持 sync/push/pull 三种模式，替代旧 push.py 成为推荐工具
- **双向同步逻辑**：远程优先，冲突时比较最后修改时间裁定方向（远程更新→拉取，本地更新→推送）
- **远程独有文件自动拉取**：解决旧版只能推送、不能拉取的缺陷

### 优化
- 执行步骤引用从 push.py 切换为 sync.py
- 快速参考表新增 sync/push/pull 三种模式的命令
- 保留 push.py 向后兼容

### 修复
- 本次同步恢复了远程独有的 `机器人/` 目录 3 个文件到本地

---

## v1.1 (2026-05-19)

### 简化
- **执行步骤从 5 步减为 3 步**：push.py 内部已完成扫描+对比+推送全流程，无需另写临时脚本重复实现

### 新增
- **Windows 环境注意事项**：3 条规则
  1. 禁止 bash heredoc（`<< 'EOF'`），改用 `write` + `run` 文件方式
  2. 不要另写临时扫描脚本，直接跑 push.py
  3. 使用系统内置 Python 绝对路径

### 教训来源
- 实战中连用两次 heredoc 全部 exit code 1，且另写扫描脚本重复实现了 push.py 已有功能，浪费 2 轮工具调用

---

## v1.0

- Fact Hub 同步工具初始版本
- 增量推送（SHA1 hash 对比）
- push.py 脚本实现扫描+对比+推送
- github-config.json 本地配置管理
