# 五问：reviewer-sim（2026-12-04，full）

题面：`.agent-memory/prompts/five-questions.md`（唯一载体）。本轮**只审不改**：未修改项目源码/数据/配置，未 commit，未 push。
底物：`git -C reviewer-sim rev-parse HEAD` → `33b882f34c9234fe12b42ae85ae14fa4afba57cf`（sha12=`33b882f34c92`）；`git status --porcelain` 有 3 个已存在的未提交改动（机器层基线记的是 4 个，差异见下表；未还原、未覆盖）。

## verifier（本轮实跑，命令原文 + 关键输出原文）

- `python3 scripts/resource-guard.py --check` → 无 stdout，`EXIT=0`（命令输出；与机器层基线记录的 warn 不同，本轮资源正常，故未强制降并发，重活仍 `nice -n 10`）。
- `cd reviewer-sim && git status --porcelain` → `M agents/agent_critic.py`、`M run_review_with_dir_literature.py`、`M utilities/output_generator.py`（命令输出）。逐文件 sha12 与 mtime（`stat -c '%y'` + `sha256sum` 输出）：
  - `agents/agent_critic.py` mtime `2026-11-14 01:00:01`，sha12 `4c205f7ed6b7`，`git diff --stat` 21+/21−
  - `run_review_with_dir_literature.py` mtime `2026-11-14 01:00:48`，sha12 `5836ae8ac731`，38+/36−
  - `utilities/output_generator.py` mtime `2026-11-14 01:01:27`，sha12 `ba77911f551d`，15+/15−
  - diff 内容为 f-string→普字符串、删未用导入（`Tuple`、`DetailedAssessment` 顶部导入）；`DetailedAssessment` 在 `agents/agent_critic.py:382` 函数内局部重新导入并在 `:408` 使用，`pytest` 全绿，故判定为**外部格式化改动，未破坏导入**；按要求只记录，不还原。
- `cd reviewer-sim && nice -n 10 timeout 120 python3 -m pytest tests/ -o addopts="" -q` → `38 passed, 64 warnings in 10.08s`，`PYTEST_EXIT=0`（命令输出）。
- `find . -name '*.py' ... | wc -l` → `44`；`find . \( -name '*.py' -o -name '*.js' \) ... | xargs -0 wc -l | tail -1` → `13157 total`（命令输出）。
- `nice -n 10 timeout 100 python3 -c 'import web_app'`（`/usr/bin/time -f`）→ `wall=27.06 user=5.24 sys=0.64 maxrss=211228 KB`（命令输出）。
- `python3 -X importtime -c 'import web_app'` → `web_app` 累计 `26424441 us`，其中 `core.llm_wrapper` `25786644 us`、`litellm` `25652033 us`（命令输出；sort 报 broken pipe 不影响统计）。
- `nice -n 10 timeout 60 python3 -c 'import fastapi, sse_starlette, core.config_loader, core.progress'` → `wall=1.18 maxrss=45016 KB`（命令输出）。
- `python3 - <<'PY' ... get_config_hash x2000 ... PY` → `get_config_hash x2000: 0.569s -> 284.3 us/op`（命令输出）。
- 重复度（`difflib.SequenceMatcher(...).ratio()` 输出）：`setup_batch_runs_literature.py` vs `setup_batch_runs_literature_backup.py` → `0.985`；`run_review_with_dir.py` vs `run_review_with_dir_literature.py` → `0.635`；`setup_batch_literature_review.py` vs `setup_batch_runs_literature.py` → `0.500`。
- 机器层基线沿用：`178` 个定义中 `32` 个零引用（`.agent-memory/five-questions/reviewer-sim.md`）。

---

## 1. 把这段代码的性能提升 100 倍 <!-- 来源: .agent-memory/prompts/five-questions.md:29 -->

**裁决：不采纳「100 倍」整体目标；采纳 1 条可复算的真实收益路径（冷启动实测 27.06 s → 同口径 1.18 s，约 22.9 倍），本轮只审不改、未实施。**

- 基线（真实命令输出）：`import web_app` 冷启动 `wall=27.06 s`（`/usr/bin/time` 输出）。
- 瓶颈依据（profile，不是猜测）：`web_app: 26.42 s` 中 `litellm` 占 `25.65 s`（`python3 -X importtime` 输出），入口是 `web_app.py:32` 的 `import core.llm_wrapper`，后者在模块顶层导入 litellm；本机网络下 litellm 拉取远端价格表超时（`get_model_cost_map.py:290` 的 WARNING 出现在命令输出）。
- 可达收益（同口径实测）：只导入 `fastapi, sse_starlette, core.config_loader, core.progress` → `wall=1.18 s`（命令输出）；`27.06 / 1.18 = 22.9`（由两条 time 输出相除，可复算）。做法 = 把 `import core.llm_wrapper` 从 `web_app.py:32` 移到 `_run_pipeline` 内（`web_app.py:188` 起）或首次调用 LLM 时。**该改动本轮未实施**，故 22.9 是「去掉网络等待后的同口径启动成本比」，不是已交付优化。
- 剩余瓶颈：剩余 `1.18 s` 为 fastapi/pydantic/配置加载解释器开销（命令输出），再提升 100 倍需 <12 ms，低于 CPython 冷启动，做不到；纯函数热点 `get_config_hash` 单次 `284.3 us`（2000 次循环输出），非主因。
- 100 倍目标与底物量纲不匹配：Web 服务是 I/O 等待型（LLM 调用），墙钟由外部 API 决定，代码层加速不改变该量级；不把 100 当结果。

## 2. 删掉一半代码，同时保留所有功能 <!-- 来源: .agent-memory/prompts/five-questions.md:33 -->

**裁决：不采纳（本轮可证安全删除 0 行；「删一半」需要先做等价性验证，只审不改不能动刀）。**

- 规模：Python/JS 共 `13157 total` 行（`wc -l` 输出），其中 Python `11981 total`（`wc -l` 输出）；测试 3 个文件（`git ls-files tests` → `test_config_loader.py/test_helpers.py/test_scoring.py`）。
- 功能保全判据：`pytest` → `38 passed in 10.08s`（命令输出）；未删测试、未改断言（`git status --porcelain` 无新改动）。
- 可删候选（有证据但未验证等价）：
  - `setup_batch_runs_literature_backup.py`（460 行，`wc -l` 输出）与 `setup_batch_runs_literature.py` 相似度 `0.985`（`difflib` 输出）——这是同一脚本的历史备份，最像真死代码；
  - `agents/agent_critic.py` 顶部冗余导入已由外部改动删除（diff 输出），说明还有同类可清点。
- 死符号：`178` 定义中 `32` 个零引用（机器层基线 `.agent-memory/five-questions/reviewer-sim.md`）；但 `web_app.py:452 list_runs/:457 start_run/:500 event_stream` 是由 FastAPI 装饰器注册的端点，零「名字引用」≠ 死代码，不能删。
- 结论：可证安全删除量 = `0` 行（没有运行「删除后全绿」的对照）；「一半」在当前证据下不成立，不写收益。

## 3. 找出所有潜在的边界条件和逻辑漏洞 <!-- 来源: .agent-memory/prompts/five-questions.md:37 -->

**裁决：采纳（六类枚举，2 条已复现真漏洞 + 1 条静态高危待复现）。** 方法：输入域 / 并发 / 失败注入 / 资源上限 / 时序 / 权限。

### 3.1 运行目录校验用字符串前缀，兄弟目录可越界（权限 / 输入域）— 真漏洞
- `web_app.py:45-56` 的 `_resolve_run_path`：`resolved.startswith(str(Path(PROJECT_ROOT).resolve()))`，缺目录分隔符边界。
- 复现（真实函数，非抄写逻辑）：
  ```
  cd reviewer-sim && python3 - <<'PY'
  import sys, os; sys.path.insert(0,'.')
  import web_app
  probe=os.path.abspath('.')+'-probe'; os.makedirs(probe, exist_ok=True)
  print("resolve:", web_app._resolve_run_path(probe)); os.rmdir(probe)
  PY
  ```
  输出：`resolve: /home/liuzewen/F:\deepseek/reviewer-sim-probe`（命令输出，返回 200 语义而非 403）。
- 影响：`GET /api/review/{run_dir}/{filename}`、`PUT /api/criteria/{run_dir}`（`web_app.py:775-820`）等全部以该函数为唯一边界；只要存在同前缀兄弟目录，就能读/写该目录下 `input/criteria.yaml` 与 `outputs/reviews/*`。
- 修法：改为 `os.path.commonpath([resolved, ROOT]) == ROOT` 或 `resolved == ROOT or resolved.startswith(ROOT + os.sep)`；验证：同前缀兄弟目录必须 403。

### 3.2 criteria.yaml 只验「能解析」，标量内容让后续 Config 崩溃（输入域 / 失败注入）— 真漏洞
- `web_app.py:807-820` 用 `yaml.safe_load(content)` 判定合法性，但 `safe_load("just a scalar string")` 合法；写入后 `core/config_loader.py:50` 执行 `self.criteria_config.get('criteria', [])`。
- 复现 A（HTTP 端接受）：
  ```
  python3 - <<'PY'  # TestClient
  c.put('/api/criteria/probe-run-tmp', json={'content':'just a scalar string'})
  ```
  输出：`PUT 200 {"success":true}`、`GET {"content":"just a scalar string"}`（命令输出）。
- 复现 B（下游崩溃）：
  ```
  printf 'just a scalar string\n' > /tmp/rs_cfg/criteria.yaml
  python3 -c 'from core.config_loader import Config; Config(config_path="/tmp/rs_cfg")'
  ```
  输出：`EXC AttributeError 'str' object has no attribute 'get'`（命令输出，触发点 `core/config_loader.py:50`）。
- 影响：任何一次 Web 端保存非法形状的 criteria（标量/列表），随后点「开始评审」即整条流水线崩溃，且错误表现为 AttributeError 而非可读的 400。
- 修法：`update_criteria` 要求 `isinstance(data, dict) and isinstance(data.get('criteria'), list)`，否则 400；`Config._load_yaml` 对非 dict 返回 `{}` 并告警。验证：上述 PUT 必须 400。

### 3.3 config_overrides 重写 .env 时丢弃全部 `*_API_KEY`（资源 / 失败注入）— 静态判定，未复现
- `web_app.py:212-230`：先读入 `.env` 全部键值，`env_vars.update(config_overrides)`，写回时 `if not k.endswith("_API_KEY")` 跳过——原有 API key 行被**静默删除**。`Config` 随后 `load_dotenv(run_env_path, override=True)`（`core/config_loader.py:36-39`）。
- 复现被策略阻断：运行 `_run_pipeline` 需创建 `input/.env`，命令被安全策略拒绝（`Rule: secret.basename.env`），按规则不换路、不绕行，故本条**只给 `path:line`，不算已复现**。
- 影响（推断，未验证）：只要 Web 端带任何 overrides 启动一次（`PUT /api/config` + `/api/start`），该 run 的 .env 里 API key 就消失，下一次运行需重新填。
- 修法候选：写回时保留 API key 行（`if k.endswith("_API_KEY"): 原样写`），或干脆不把 secret 写进 run .env、只读根 `.env`。验证需要一条不触碰真实 `.env` 的临时目录单测（本轮被阻断）。

### 已查无命中 / 只到静态信号的类（给判据）
- 并发：`_run_pipeline` 在 `threading.Thread` 内跑，`_active_runs`/`_cancel_flags` 为进程内 dict，无锁但单事件循环写入（`web_app.py:60-64`、`:188` 起）；未构造出可复现竞态，**未确认**。
- 失败注入：`web_app.py:316`、`:342`、`:588` 直接 `except Exception` 吞掉（fact-check 阶段吞掉后仍继续出评审，`web_app.py:342`）；这是「错误变空数组」的语义风险，未复现具体错误输出，列待办。
- 裸 except：`run_review_literature.py:68`、`run_with_custom_params.py:218`、`agents/agent_critic.py:499`（`grep -rn 'except:'` 输出）。
- 资源上限：`PUT /api/prompts/{filename}` 有白名单（`web_app.py:908-916`），未发现写系统路径的入口；`GET /api/review` 的 `startswith` 同 3.1 属同类前缀问题，已合并。
- 时序：`/api/events/{run_id}` SSE 每连接一个生成器，未见上限；未做长连压力测试，**未测量**。
- 权限：Web 服务无鉴权（`web_app.py:445` 起全部裸路由），绑定地址由启动参数决定（`web_app.py` 尾部 argparse）；本机默认 `127.0.0.1` 时风险低，若 `--host 0.0.0.0` 则 3.1/3.2 可被局域网利用。未见鉴权中间件（`grep -n 'Depends\|auth' web_app.py` 无命中）。

## 4. 假设你有无限时间，重新审视整个技术方案 <!-- 来源: .agent-memory/prompts/five-questions.md:41 -->

**裁决：采纳 1 条真该改（把 litellm 从 Web 冷启动路径摘除 + 统一运行目录边界校验），不采纳整体重写。**

- 当前方案最贵的决定：Web 进程在导入期就加载整个 litellm 生态（`web_app.py:32` → `core/llm_wrapper.py`），代价是 `25.65 s` 网络超时（`-X importtime` 输出）；其次是四份近乎复制的批处理脚本（相似度 `0.985`，`difflib` 输出）把同一套逻辑维护四遍。
- 如果今天重做：Web 层只依赖轻量 core（实测 `1.18 s`，命令输出），LLM/管道在请求线程内懒加载；运行目录用 `commonpath` 单一校验函数；批处理四脚本合并成一个带 `--mode` 的入口，旧的保留为薄 wrapper。
- 迁移成本与回滚点：工作树已有 3 个外部未提交改动（`git status` 输出），迁移前先 `git stash` 或在新 worktree 做；回滚点 = HEAD `33b882f34c92`（`git rev-parse` 输出）。影响面 `13157 total` 行（`wc -l` 输出）中的启动路径与 4 个脚本；人力/墙钟**未测量**，不写估算。
- 真该改 vs 只是更优雅：真该改 = 3.1/3.2 的边界与校验 + 懒加载；只是更优雅 = 把 Pydantic 模型重排/改命名，无判据收益，不采纳。
- 交叉检查：懒加载只改第 1 条测得的启动成本，不影响 3.x 的任何结论；第 2 条的「删一半」即使合并四脚本也只省约 1–2 千行（`wc -l` 输出显示四个脚本合计远超一半，但合并≠删除），仍不成立。

## 5. 以顶级工程师的标准，把这个项目重新打磨一遍 <!-- 来源: .agent-memory/prompts/five-questions.md:45 -->

**裁决：采纳 2 项有判据的差距（本轮只审不改，列待办）。**

| # | 现状证据 | 差距 | 改法 | 验证方式 |
|---|---|---|---|---|
| 5.1 | `git ls-files tests` → 仅 `test_config_loader.py/test_helpers.py/test_scoring.py`（命令输出）；`pytest` → `38 passed`（命令输出）覆盖 core 三模块，无任何 Web 端点测试（`grep -rn 'TestClient' tests/` 无命中） | 3.1/3.2 这两类漏洞没有测试能红，Web 层完全无回归网 | 加 `tests/test_web_api.py`：同前缀兄弟目录必须 403、标量 criteria 必须 400 | 新测试在修前红、修后 `pytest` 全绿（当前基线 `38 passed in 10.08s`） |
| 5.2 | `web_app.py:212-230` 写 .env 过滤 `*_API_KEY`；`web_app.py:342`、`:613` 吞异常 | 配置写入会丢密钥、阶段失败静默降级 | 保留密钥行；`except` 至少记 `logging.warning` 并向前端发 Error 事件 | 单测断言写回后 key 行仍在（需绕开真实 .env，用临时目录 + 假文件名；本轮被策略阻断未做） |

不属于本轮的差距：`requirements.txt` 无版本上限（`cat requirements.txt` 输出），依赖漂移风险真实但无 CI 证据，未验证不改；`.coverage`/`.pytest_cache`/`__pycache__` 未追踪（`git status --porcelain` 只剩 3 个 M，说明已被 .gitignore 覆盖），非缺陷。

---

## 待办 / 未做

- **未做（只审不改）**：3.1 前缀校验、3.2 criteria 形状校验、3.3 密钥保留、5.1 Web 测试、5.2 异常记录、第 1 条懒加载、第 4 条四脚本合并，全部未实施。
- **被阻断**：3.3 的运行级复现因安全策略拒绝对 `.env` 路径操作（`secret.basename.env`），只给静态 `path:line`，未按规则换路。
- **未测量**：SSE 长连的资源上限、并发竞态、CI 五个 workflow（`ci.yml/packaging.yml/pr-checks.yml/publish.yml/sast.yml`）的实际红灯情况。
- **底物差异**：机器层基线记「未提交改动 4 个」，本轮实测 `3` 个（`git status` 输出）；按只审不改只记录 sha12/mtime/diff stat，不还原、不猜测第 4 个去向。
- **一句话总结**：先修 `_resolve_run_path` 的前缀校验并加同前缀兄弟目录的 Web 测试——它是唯一能把「只读评审」变成「读写任意同前缀目录」的入口（`web_app.py:45-56` + 复现输出）。
