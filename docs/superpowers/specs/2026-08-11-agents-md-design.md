# 仓库级 AGENTS.md 设计说明

## 目标

在仓库根目录创建一份中文 `AGENTS.md`，帮助自动化编码代理快速理解 Cordys CRM 的实际结构、现有开发方式和版本生成链路。文档以仓库中的代码、构建文件和 CI 配置为事实来源，只增加避免误改、泄密和漏检所必需的约束。

## 范围

`AGENTS.md` 适用于整个仓库，不创建 `backend/` 或 `frontend/` 下的附加代理说明。文档覆盖以下内容：

1. 项目定位、规则适用范围和事实来源。
2. Maven 聚合工程、后端三个模块、前端 pnpm workspace 和安装镜像目录的职责。
3. 当前 Java、Spring Boot、Node.js、pnpm、Vue、TypeScript、数据库与缓存技术栈。
4. 后端、Web、Mobile 和全量构建的已有命令。
5. 从现有目录、ESLint、Prettier、Stylelint、Commitlint、Maven 与 CI 配置提炼的开发规范。
6. 数据库迁移、配置和敏感信息处理的必要约束。
7. Maven revision、前端包版本、Git 标签、Docker 标签和运行时 `CRM_VERSION` 之间的区别与数据流。
8. 按变更范围选择验证命令的提交前检查清单。

不在本次范围内的内容包括引入新工具、修改已有构建或发布流程、规定仓库尚未采用的分支模型，以及重写 `BUILD.md` 或 `CONTRIBUTING.md`。

## 文档结构

### 1. 使用原则

说明根文件覆盖全仓库；修改前应阅读目标模块的邻近代码与配置；已有实现和工具配置优先于泛化规则。将“仓库现状”写成陈述，将新增的保护性要求明确写为“必要约束”。

### 2. 架构与依赖关系

记录根 `pom.xml` 聚合 `frontend` 和 `backend`：

- `backend/framework` 提供公共响应、异常、工具、安全、MyBatis、文件和横切能力。
- `backend/crm` 依赖 `framework`，承载 CRM 领域模块、控制器、服务、Mapper、DTO、集成以及数据库迁移。
- `backend/app` 依赖 `framework` 与 `crm`，提供 `cn.cordys.Application` 启动入口、运行配置和静态资源装配。
- `frontend/packages/lib-shared` 提供 Web 与 Mobile 共用的 API、模型、类型、国际化和工具。
- `frontend/packages/web` 是 Naive UI 桌面端，`frontend/packages/mobile` 是 Vant 移动端；两者通过 Vite 构建。
- `installer` 保存 Docker 镜像、启动脚本及 MySQL、Redis、MCP、Cockpit 等安装资产。

依赖方向使用简短文字或 ASCII 表达，不加入需要额外维护的复杂图示。

### 3. 开发与验证

保留仓库已有命令及其适用范围：Maven Wrapper 的父 POM 安装、后端构建、前端构建与整仓打包；pnpm workspace 的 Web/Mobile 开发、类型检查、lint 和样式检查。测试要求按改动范围选择最小充分集合，并以 CI 中的前端构建和后端 Maven package 为基准。

### 4. 规范与必要约束

规范只引用当前可验证事实：Java 代码沿用领域模块内的 controller/service/mapper/domain/dto 分层；Vue/TypeScript 沿用现有 ESLint、Prettier、Stylelint 和邻近组件风格；提交消息使用仓库已配置的 Conventional Commits。必要约束限定为：

- 不覆盖或清理与当前任务无关的用户修改。
- 不提交密码、令牌、私钥或真实生产配置。
- 数据库变化通过 `backend/crm/src/main/resources/migration/<version>/ddl|dml` 新增脚本表达，不回写已经发布或执行的历史迁移。
- 不将自动修复扩散到无关文件；完成前运行与改动匹配的验证。
- 不因普通功能改动同步修改 Maven revision 或前端包的固定版本元数据。

### 5. 版本更新逻辑

明确以下链路：

1. 根 POM 使用 `${revision}`，默认值为 `main`，用于 Maven 模块坐标，不代表正式产品语义版本。
2. 前端各 `package.json` 当前为 `1.0.0`，主要作为 workspace 包元数据，不是发布版本来源。
3. 正式发布版本由构建工作流输入 `dockerImageTag`；非 `dev` 构建同时标记镜像 `latest`，并创建或重建同名 Git annotated tag。
4. 构建将运行时版本注入为 `CRM_VERSION=<dockerImageTag>-<shortSHA>`；Dockerfile 默认值为 `main`，应用无法读取环境变量时显示 `unknown`。
5. 判断当前源码状态应同时查看分支、HEAD、最近可达标签和工作区状态，不能只按标签列表中数值最大的版本判断。

文档只解释当前行为，不借本次变更调整发布机制。

## 错误处理与维护

遇到命令、路径或版本信息与文档不一致时，以仓库中的可执行配置和实际代码为准，并在同一变更中更新 `AGENTS.md`。无法运行某项验证时，应说明未运行的命令、原因和剩余风险，不把未执行的检查描述为通过。

## 验收标准

- 根目录存在一份中文 `AGENTS.md`，没有重复的模块级代理文件。
- 架构、工具版本、命令和版本链路均可追溯到当前仓库文件。
- 清楚区分现有事实、建议操作和必要约束。
- 内容完整，不包含未经仓库支持的强制流程。
- Markdown 结构清晰，路径和命令可直接复制使用。
