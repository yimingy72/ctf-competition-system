# 已公开赛事轨迹数据安全核验与下架处置报告

- **核验与处置日期**：`2026-12-11`
- **核验对象**：
  1. 原公网 GitHub Release `competition-traces-r11-r12`（`https://github.com/yimingy72/ctf-competition-system/releases/tag/competition-traces-r11-r12`）下的两份完整原始轨迹归档：`attempt-archive-01a1ff8b.ndjson.zst`（R11，`198,599,271` 字节压缩 / `1,539,373,058` 字节原始 NDJSON）与 `attempt-archive-01a201e3.ndjson.zst`（R12，`418,269,410` 字节压缩 / `2,903,525,273` 字节原始 NDJSON）；
  2. 本仓库全部受控源码、文档与统计文件（含 `docs/audits/r11-r12-token-costs.json`、`docs/audits/r12-token-regression.md`、`competition-data/`、`src/`、`scripts/`、`test/`）。
- **结论**：经全量流式扫描，**发现原公网 R12 归档包含未脱敏的托管赛事临时凭据及原始赛题过程正文**；已于 `2026-12-11` **彻底删除公网 GitHub Release 及对应 Tag（验证返回 HTTP `404`）**，并核验仓库内留存的脱敏统计与源码文件均无凭据、内部邮箱、内网域名或客户信息暴露，明确后续原始轨迹仅限受长亭 SSO 鉴权保护的 Cyber Arena 官方封存页内查看。

---

## 一、核验范围与扫描方式

1. **原始轨迹全量流式扫描**：通过 `curl -sL <asset> | zstd -dc | rg` 对 R11 与 R12 解压后的全部 `4.44 GB` 原始 NDJSON 文本执行逐行正则核验，覆盖以下敏感信息类别：
   - 模型 API 密钥与个人/平台 Token（`sk-*`、`arena-cred-*`、`st_*`、`ghp_/gho_/ghu_/ghs_/glpat_/atk_*`）
   - HTTP 鉴权头（`Authorization: Bearer ...`）与运行环境变量赋值（`BENCHMARK_TOKEN`、`ARENA_SOLVER_TOKEN`、`SOLVER_MODEL_API_KEY`、`CTF_MODEL_API_KEY`）
   - 云厂商长期密钥（阿里云 `LTAI*`、AWS `AKIA*`）及 PEM/SSH 私钥（`-----BEGIN ... PRIVATE KEY-----`）
   - 公司内部身份与域名（`*@chaitin.com`、`*.in.chaitin.net`）及客户敏感业务信息
2. **仓库工作树全量核验**：对当前仓库全部文件执行同等敏感信息正则扫描，并人工核对 `docs/audits/r11-r12-token-costs.json`、`docs/audits/r12-token-regression.md` 与 `competition-data/` 内容。
3. **源平台访问控制核验**：验证长亭 Cyber Arena 官方轨迹页（`https://cyber-arena.chaitin.cn/competition/attempts/01a1ff8b-5c34-74a6-85b9-0bbd43932344?tab=trajectory`）的访问权限与赛事状态。

---

## 二、核验发现明细（所有命中均已脱敏，不留存完整凭据）

### 2.1 原公网 GitHub Release 归档扫描结果

| 归档文件 | 检出项类别 | 命中次数 | 脱敏样例 / 性质判定 | 风险评级与说明 |
| :--- | :--- | :---: | :--- | :--- |
| **R11** (`attempt-archive-01a1ff8b.ndjson.zst`) | 环境变量截断态 | `93` | `BENCHMARK_TOKEN=st_5af3UfUJY...`、`ARENA_SOLVER_TOKEN=st_5af3UfUJY...`、`CTF_MODEL_API_KEY=arena-cred-e...` | 已被平台/运行时截断脱敏，未见完整明文凭据；但包含完整赛题交互过程，不宜公网保留 |
| **R11** (`attempt-archive-01a1ff8b.ndjson.zst`) | API Key / Bearer / 云 AK / 私钥 / `@chaitin.com` / `*.in.chaitin.net` | `0` | 无命中 | 无泄露 |
| **R12** (`attempt-archive-01a201e3.ndjson.zst`) | `Authorization: Bearer` 完整赛事令牌 | `437` | `Bearer st_-oSHM...K_8v`（35 字符，非截断） | **需处置**：托管单次 attempt 赛事令牌 `ARENA_SOLVER_TOKEN` 完整值出现在请求日志中 |
| **R12** (`attempt-archive-01a201e3.ndjson.zst`) | `CTF_MODEL_API_KEY` 完整托管代理凭据 | `77` | `arena-cred-aa0...ae55`（43 字符，非截断） | **需处置**：托管单次 attempt 模型代理凭据完整值出现在运行记录中 |
| **R12** (`attempt-archive-01a201e3.ndjson.zst`) | `Authorization: Bearer` EdDSA JWT | `172` | `Bearer eyJhbGciOiJFZE...f5Dg`（592 字符） | **需处置**：未脱敏 JWT 令牌出现在完整轨迹中 |
| **R12** (`attempt-archive-01a201e3.ndjson.zst`) | 环境变量截断态 | `94` | `ARENA_SOLVER_TOKEN=st_-oSHM...` | 已截断 |
| **R12** (`attempt-archive-01a201e3.ndjson.zst`) | 云 AK / 私钥 / `@chaitin.com` / `*.in.chaitin.net` / 客户业务数据 | `0` | 无命中 | 未发现长期云凭据、公司内部域名/员工邮箱或真实客户业务数据 |

### 2.2 仓库受控文件（Git 工作树）扫描结果

- 对仓库中全部源码、文档、测试、基准脚本与 `docs/audits/r11-r12-token-costs.json` 执行扫描：**0 处真实凭据、0 处长期密钥、0 处内部邮箱或内网域名、0 处客户敏感数据**。
- `docs/audits/r11-r12-token-costs.json` 仅包含按题目汇总的请求数、Token 计数、缓存命中计数与算术拆解数据，不包含模型对话原文、赛题附件或任何认证头。

### 2.3 题目、附件与原始轨迹可公开范围核验

- 经核查，R11（`01a1ff8b-5c34-74a6-85b9-0bbd43932344`）与 R12（`01a201e3-e2f2-71a2-8a76-9ba54907d475`）归属长亭 Cyber Arena 托管评测赛事 `01a1fd2a-91cb-7b42-8146-1be766b4ed8f`（`夺旗猫 · bbx-ctf-r12-final-preview`，发起人：杨益鸣，执行时间 `2026-11-22`）。
- Cyber Arena 官方轨迹页要求**长亭 SSO / 百智云登录后访问**，且源导出明确标注 `redactionPolicy: none`；同时该历史评测赛事页面已下线归档。因此，**未经脱敏的原始 NDJSON 轨迹与赛题/附件原文不属于公网可公开范围**，仅适合在公司内部授权环境（Cyber Arena 封存页或内部评审）中核验。

---

## 三、已完成的处置动作与核验回执

1. **永久删除公网 GitHub Release 及 Tag（已完成并验证 404）**：
   - 执行命令：
     ```bash
     gh release delete competition-traces-r11-r12 --repo yimingy72/ctf-competition-system --cleanup-tag --yes
     ```
   - 核验结果（`2026-12-11`）：
     - `gh release list --repo yimingy72/ctf-competition-system` 返回：`no releases found`；
     - `curl -sI https://github.com/yimingy72/ctf-competition-system/releases/tag/competition-traces-r11-r12` 返回：`HTTP 404`；
     - `curl -sI https://github.com/yimingy72/ctf-competition-system/releases/download/competition-traces-r11-r12/attempt-archive-01a201e3.ndjson.zst` 返回：`HTTP 404`。
   - 同步清理本地临时扫描输出文件，确保本机与仓库均不留存任何明文凭据。
2. **凭据生命周期与影响边界确认**：
   - 检出的 `st_-oSHM...`（`ARENA_SOLVER_TOKEN`）与 `arena-cred-aa0...`（`CTF_MODEL_API_KEY`）为 Cyber Arena 托管模式在单次比赛 attempt 启动时注入的临时运行凭据；对应 R11/R12 attempt 已于 `2026-11-22 05:52` 与 `2026-11-22 17:58`（UTC+8）完成并封存，所属赛事 `01a1fd2a-91cb-7b42-8146-1be766b4ed8f` 已下线。
   - 全量扫描确认未暴露任何个人长期 API Key、阿里云/AWS AK/SK、GitLab/GitHub PAT、SSH 私钥、内部员工邮箱或客户生产数据。
3. **更新仓库文档与可公开边界规范**：
   - 同步更新 `competition-data/README.md`、`competition-data/manifest.json` 与根目录 `README.md`，移除公网原始归档下载入口，明确后续核验路径为：
     - **公开/仓库内可核验证据**：脱敏后的聚合数据 `docs/audits/r11-r12-token-costs.json`、复盘分析 `docs/audits/r12-token-regression.md`、复算脚本 `scripts/recompute-token-cost.py`、258 项本地回归测试及 `benchmark/run.mjs`；
     - **内部原始轨迹核验入口**：受长亭 SSO 保护的 Cyber Arena 官方封存页（`https://cyber-arena.chaitin.cn/competition/attempts/01a1ff8b-5c34-74a6-85b9-0bbd43932344?tab=trajectory` 与 R12 对应 attempt `01a201e3-e2f2-71a2-8a76-9ba54907d475`，平台封存保留至 `2027-02-20`）。
   - **长效防范约束**：禁止再将任何 `redactionPolicy: none` 的原始运行导出或赛题原文上传至公网 GitHub Release；对外仅允许发布通过敏感信息正则扫描的脱敏汇总统计与代码回归证据。
