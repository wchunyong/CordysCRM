# AGENTS.md

## 适用范围与事实来源

本文件适用于整个 Cordys CRM 仓库。仓库中的可执行配置、模块 POM、package scripts、CI workflow 和目标目录中的既有代码优先于本文的概括；发现不一致时，应按实际配置执行并同步修正文档。

本文先记录仓库当前已有的结构和做法。额外加入的保护性要求集中列在“必要约束”一节，不应将通用偏好扩展成仓库规则。

## 项目概览

- 根工程是 Maven 聚合项目，聚合 `frontend` 与 `backend`。
- 后端模块关系是：`crm` 依赖 `framework`，`app` 依赖 `framework` 与 `crm`；`app` 是最终启动和打包模块。
- 前端是 pnpm workspace，包含 `lib-shared`、`web` 和 `mobile`。
- `installer` 负责 Docker 镜像、启动脚本及随镜像交付的安装资产。

主要目录职责如下：

| 路径 | 职责 |
| --- | --- |
| `backend/framework` | 公共响应、异常、工具、安全、MyBatis、文件处理和横切能力 |
| `backend/crm` | CRM 领域模块、Controller、Service、Mapper、DTO、外部集成、测试和数据库迁移 |
| `backend/app` | `cn.cordys.Application` 启动入口、运行配置、静态资源装配和可执行包构建 |
| `frontend/packages/lib-shared` | Web 与 Mobile 共用的 API、HTTP 封装、模型、类型、Hook、国际化资源和工具 |
| `frontend/packages/web` | 基于 Vue 3 与 Naive UI 的桌面端应用 |
| `frontend/packages/mobile` | 基于 Vue 3 与 Vant 的移动端应用 |
| `installer` | Dockerfile、服务启动脚本、MySQL/Redis 配置、MCP 与 Cockpit 资产 |

后端主要业务代码位于 `backend/crm/src/main/java/cn/cordys/crm/<domain>`，按 approval、clue、contract、customer、follow、form、opportunity、order、product、system 等领域组织。前端应用代码分别位于 `frontend/packages/web/src` 和 `frontend/packages/mobile/src`。

## 当前技术栈与工具链

以下版本来自当前仓库配置：

- Java 21、Spring Boot 3.5.14、Maven Wrapper。
- Node.js v22.16.0、pnpm 10.4.1。
- Vue 3、TypeScript 5.9.x、Vite。
- 桌面端组件库 Naive UI，移动端组件库 Vant。
- MySQL、Redis、MyBatis、Flyway、Shiro。
- Maven 使用 `${revision}` 统一模块版本，并通过 flatten-maven-plugin 解析 CI-friendly version。

优先使用仓库自带的 Maven Wrapper，避免本地 Maven 版本差异。Windows 下可将下文的 `./mvnw` 替换为 `.\mvnw.cmd`。

## 开发结构与现有规范

### 后端

- 沿用目标领域内已有的 `controller`、`service`、`mapper`、`domain`、`dto/request`、`dto/response` 等边界，不另建平行分层。
- 通用能力应先确认是否属于 `backend/framework`；CRM 业务能力保留在 `backend/crm`；启动和运行装配放在 `backend/app`。
- Mapper XML 可以与 Java Mapper 放在 `src/main/java` 下。根 POM 会将该目录中的 XML、properties、JSON、模板和 JavaScript 资源一并打包。
- 测试集中在 `backend/crm/src/test`，新增测试时沿用对应领域的包结构和现有 BaseTest/测试配置。
- 数据访问、权限、组织隔离、缓存和事务相关改动应参考同领域的现有实现，避免绕开已有拦截器、上下文或权限链路。

### 前端

- Web 与 Mobile 共用的 API、模型、类型、国际化和工具优先放在 `frontend/packages/lib-shared`；端侧专用逻辑保留在对应 package。
- Vue/TypeScript 代码沿用相邻组件的 Composition API、命名、目录和状态管理方式。
- 代码格式与静态检查以各 package 的 ESLint flat config、Prettier、Stylelint 和 import sorting 配置为准。
- `lint` 与 `lint:styles` 会执行自动修复；仅在目标 package 内运行，并在执行后检查 diff，避免格式化无关文件。

### 提交信息

`frontend/commitlint.config.cjs` 继承 `@commitlint/config-conventional`。提交信息沿用 Conventional Commits，例如：

- `feat: add customer filter`
- `fix: correct opportunity permission`
- `refactor: simplify follow service`
- `test: cover contract validation`
- `docs: update build guide`

保持提交和 PR 小而聚焦。较大功能先按 [CONTRIBUTING.md](./CONTRIBUTING.md) 的说明创建 issue 讨论，并确保拆分后的每个变更都能独立工作。

## 构建、开发与验证命令

### Maven 与后端

```bash
# 仅安装根 parent POM
./mvnw install -N

# 构建后端模块并跳过测试
./mvnw clean install -DskipTests -DskipAntRunForJenkins --file backend/pom.xml

# 构建整个仓库
./mvnw clean package

# 运行后端测试，不构建前端
./mvnw -B test -DskipAntRunForJenkins --file pom.xml -pl '!frontend'

# 通过 Maven 构建前端，范围与前端 CI 一致
./mvnw -T 1C -B package --file pom.xml -pl frontend
```

完整构建顺序和参数说明见 [BUILD.md](./BUILD.md)。后端 CI 对 `backend/**` 或根 POM 的 PR 执行 Maven package 并上传 JaCoCo 覆盖率；前端 CI 对 `frontend/**` 的 PR 执行 frontend Maven package。

### 前端 workspace

```bash
cd frontend
pnpm install

# Web
pnpm --filter @cordys/web dev
pnpm --filter @cordys/web build
pnpm --filter @cordys/web type:check
pnpm --filter @cordys/web lint
pnpm --filter @cordys/web lint:styles

# Mobile
pnpm --filter @cordys/mobile dev
pnpm --filter @cordys/mobile build
pnpm --filter @cordys/mobile type:check
pnpm --filter @cordys/mobile lint
pnpm --filter @cordys/mobile lint:styles
```

`build` 同时执行 `vue-tsc --noEmit` 和 Vite 生产构建。普通开发优先运行目标 package 的命令；跨端共享代码发生变化时，应至少验证受影响的 Web/Mobile 两端。

## 数据库与配置

- Flyway 已启用，迁移位置为 `classpath:migration`，历史表名为 `cordys_crm_version`，编码为 UTF-8。
- 迁移脚本位于 `backend/crm/src/main/resources/migration/<version>/ddl` 和 `backend/crm/src/main/resources/migration/<version>/dml`。
- 数据结构变化放入 `ddl`，初始化或修正数据放入 `dml`；文件名和 SQL 风格沿用同一版本目录中的现有脚本。
- 运行配置主要位于 `backend/app/src/main/resources`；测试配置位于 `backend/crm/src/test/resources`。
- 新增环境变量或外部配置项时，应同步检查 Dockerfile、启动脚本、应用读取端和部署说明是否需要调整。

## 版本与发布逻辑

仓库中存在多类“版本”字段，它们用途不同：

1. 根 `pom.xml` 的 `${revision}` 默认值为 `main`，用于 Maven reactor 和模块坐标，不是正式产品语义版本。
2. 前端 workspace 各 `package.json` 当前版本为 `1.0.0`，属于 package 元数据，不是产品发布版本来源。
3. `.github/workflows/build-and-push.yml` 手动接收 `dockerImageTag`。`dev` 只生成对应镜像标签；非 `dev` 值还会更新镜像的 `latest`，并创建或重建同名 annotated Git tag。
4. 构建工作流将运行时版本注入为 `CRM_VERSION=<dockerImageTag>-<shortSHA>`。
5. `installer/Dockerfile` 中 `CRM_VERSION` 的默认值是 `main`，随后写入镜像环境和 `/tmp/CRM_VERSION`；启动脚本重新导出该值。
6. `SystemService` 从环境变量读取 `CRM_VERSION`，值为空时回退为 `unknown`，并将其用于系统“关于/版本”信息。

运行时版本数据流如下：

```text
workflow dockerImageTag + Git short SHA
                 |
                 v
CRM_VERSION=<dockerImageTag>-<shortSHA>
                 |
                 v
Docker image environment -> startup script -> SystemService -> About/version API
```

判断当前源码处于什么版本时，应同时检查分支、HEAD、工作区状态和最近可达标签：

```bash
git branch --show-current
git log -1 --oneline --decorate
git status --short --branch
git describe --tags --always --dirty
```

不要仅按 `git tag` 中数值最大的标签判断当前版本，因为该标签可能位于其他分支。普通功能或修复不应顺带修改 `${revision}` 或前端的 `1.0.0`；只有明确调整构建/发布流程时才修改这些元数据，并同步检查完整版本链路。

## 必要约束

- 保留用户已有且与当前任务无关的修改，不清理、覆盖或批量重写无关文件。
- 不提交密码、令牌、私钥、生产凭据或真实客户数据；日志、测试数据和问题描述中也应脱敏。
- 数据库变化使用新的迁移脚本表达，不修改已经发布或执行的历史迁移。
- 配置改动保持环境中立；必须依赖环境变量时，说明变量名、用途和缺省行为。
- 自动修复和批量格式化限定在任务范围内，执行后检查实际 diff。
- 运行与改动模块匹配的验证；无法运行时，明确记录命令、原因和剩余风险，不把未执行的检查描述为已通过。
- 不擅自更改发布标签、重建已有标签、推送镜像或操作外部系统；这些动作需要明确的发布任务授权。

## 完成前检查

- 确认变更只涉及任务范围内的文件，并复查 `git diff`。
- 后端变更至少运行相关测试或后端 Maven 验证。
- Web/Mobile 变更至少运行对应 package 的 `type:check` 与 `build`；执行修复型 lint 后检查 diff。
- 共享前端代码变更验证所有受影响的消费端。
- 数据库变更确认使用新的迁移文件，且版本目录、DDL/DML 分类和升级顺序清晰。
- 配置或版本链路变更同步检查 Dockerfile、workflow、启动脚本和运行时读取端。
- 记录未执行的验证及原因，不把未运行的检查写成已通过。
