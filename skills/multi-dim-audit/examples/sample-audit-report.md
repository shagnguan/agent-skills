# 多维审计报告：用户与角色管理模块（脱敏示例）

> 本文件为 `multi-dim-audit` 技能**完整审计档**的标准产出示例（基于虚构通用 SaaS 后台），用于展示证据粒度、定级方式与报告结构。

- **审计档位**：完整审计档
- **审计目标**：重构用户与角色管理模块前的全链路风险梳理
- **技术栈识别**：React + TypeScript / Node.js (Express) / PostgreSQL + Redis
- **参考文档**：`README.md`、`docs/architecture.md`

---

## 1. 盘点范围（真实链路）

- **交互/表现层**：`web/src/pages/users/UserList.tsx`、`web/src/pages/users/UserModal.tsx`、`web/src/api/users.ts`
- **接口与服务层**：`server/src/routes/users.ts`、`server/src/middlewares/auth.ts`、`server/src/services/userService.ts`
- **数据存储层**：`server/prisma/schema.prisma`（`users`、`roles`、`user_roles`）、Redis 键 `session:<userId>` / `perm:<userId>`
- **上下游集成面**：认证服务 `server/src/services/authService.ts`、审计日志服务 `server/src/services/auditLogService.ts`

---

## 2. 总体评估摘要

- **核心结论**：该模块存在服务端越权与会话未失效两项高危风险，同时存在前端传参被后端静默丢弃、内存假分页与角色硬编码问题；建议先根治 P0 安全与数据闭环缺陷，再推进通用权限模型重构。
- **问题统计**：P0（`2` 条） / P1（`2` 条） / P2（`2` 条） / P3（`1` 条）
- **待确认假设**：
  - 线上是否存在外部定时任务或 BI 报表直接查询 `users.role_name` 冗余字段？

---

## 3. 多维问题清单（按 P0 → P3 排序）

| 级别 | 维度 | 问题描述 | 证据（文件/行号/表） | 建议方案 |
|---|---|---|---|---|
| P0 | 流程与安全风控 | 更新与禁用用户接口仅校验“已登录”，未在服务端校验操作人是否具备 `user:write` 权限，也未校验目标用户是否属于同一租户，存在越权风险（目前仅前端隐藏按钮）。 | `server/src/routes/users.ts:28-41`、`web/src/pages/users/UserList.tsx:112` | 在路由层挂载统一 RBAC 权限中间件，并在 Service 查询条件中强制拼入 `tenantId`。 |
| P0 | 流程与安全风控 | 管理员可禁用或删除自身账号；且禁用用户或重置密码后未清理 Redis 会话与权限缓存，旧 Token 在过期前仍可继续调用接口。 | `server/src/services/userService.ts:94-118` | 增加“禁止自删/自禁用及禁止清空最后一位超管”校验；状态/密码变更事务提交后主动吊销 `session:<userId>` 与 `perm:<userId>`。 |
| P1 | 数据一致性与模型健康 | 前端编辑表单提交了 `departmentId` 与 `phone`，但后端更新接口白名单漏掉了 `departmentId`，导致静默丢弃且前端提示“保存成功”。 | `web/src/pages/users/UserModal.tsx:76`、`server/src/services/userService.ts:63-70` | 统一前后端 DTO Schema（如共享 Zod/OpenAPI 契约），补齐字段校验与持久化映射。 |
| P1 | 代码质量与性能 | 用户列表接口先查出全表记录再在 Node.js 内存中 `.slice()` 分页，并在循环内逐条查询角色（N+1 查询），用户量增长后响应时间线性恶化。 | `server/src/services/userService.ts:19-36` | 改为真实数据库 `LIMIT/OFFSET`（限制最大 `pageSize <= 100`）+ 联表/批量 `IN` 查询角色。 |
| P2 | 模块集成与关联性 | 用户禁用、角色变更等高危操作未写入统一的 `auditLogService`，导致安全溯源出现盲区。 | `server/src/services/userService.ts:88-120` | 在写操作成功路径统一接入 `auditLogService.record()`，记录操作人、目标对象与变更前后摘要。 |
| P2 | 业务通用性与扩展性 | 权限判断逻辑中硬编码了特定初始客户的角色名字符串（`if (role.name === '总部运维组')`），导致跨租户自定义角色无法复用该能力。 | `server/src/services/userService.ts:141` | 改为基于细粒度权限点（Permission Code）或角色能力标识判断，消除角色名称硬编码。 |
| P3 | 功能完整性与闭环 | 删除用户成功后列表未重置页码，若删除的是最后一页唯一一条记录会停留在空页。 | `web/src/pages/users/UserList.tsx:89-95` | 删除后若当前页无剩余条目且 `page > 1`，自动回退至上一页并重新拉取。 |

---

## 4. 重构方案与风险评估

### 4.1 推荐方案与权衡
- **本次必做范围**：全部 P0（鉴权/多租户隔离、防呆与会话吊销）+ 全部 P1（DTO 对齐、真实分页与消除 N+1）。
- **可分期治理范围**：审计日志全量补齐（P2）、角色名称硬编码迁移为权限点（P2）及前端空页回退（P3）。

### 4.2 影响范围、迁移与回滚策略
- **影响面**：`/api/users/*` 全部读写接口、用户管理前端页面、Redis 会话与权限缓存读取方。
- **数据迁移与兼容性风险**：权限点改造需为历史租户角色补充默认权限映射脚本；本次先保留既有接口路径与返回字段结构，避免破坏其他调用方。
- **回滚策略**：新增校验与分页改造保持向后兼容，出现异常可直接回滚应用版本；权限映射脚本需具备幂等性。

---

## 5. 分阶段实施与验证建议

1. **阶段一：核心修复与重构实施**
   - 补齐服务端 RBAC 与租户隔离中间件；增加防自删/自禁用校验与缓存/会话清理。
   - 修复 `departmentId` 字段映射与服务端真实分页、批量角色查询。
   - 补齐审计日志埋点、移除角色名硬编码并修复前端空页回退。
2. **阶段二：独立测试与回归验证**
   - 编写权限与跨租户越权集成测试（普通用户、跨租户管理员、自删/自禁用、禁用后持旧 Token 请求）。
   - 验证 `departmentId` 保存与回显、大 `pageSize` 截断及分页边界。
3. **阶段三：迁移发布与生效验证**
   - 在预发环境执行历史角色权限点补数脚本并抽检数据。
   - 发布后观察 `/api/users` 延迟、403 拦截日志与 Redis 缓存命中率。

---

## 6. 待用户确认事项

- [ ] 是否认可上述定级并按「P0+P1 必做、P2/P3 同步清理」推进？
- [ ] 请确认线上是否存在外部系统直接依赖 `users.role_name` 字段。
- [ ] 是否需要将本报告保存至 `docs/audits/user-role-audit.md`？确认后即可开始实施。
