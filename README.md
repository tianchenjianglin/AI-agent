# AI Agent Station Study - AI智能体学习平台

## 项目概述
- 基于 DDD 的 AI 智能体学习平台，提供 Auto Agent 自动智能对话，SSE 流式响应与实时交互。
- 版本：Spring Boot 3.4，Java 17；模块化工程，支持 Docker 化部署与本地一键环境。

## 技术栈与架构
- 架构模式：DDD（领域驱动设计）
- 主要依赖：`Spring Boot`、`MyBatis`、`Spring AI`（OpenAI、MCP、Tika Reader）、`PGVector`、`Guava`、`Fastjson`
- 通信方式：`SSE` 流式响应
- 容器与编排：`Docker` / `docker-compose`

### 模块说明（源于顶层 `pom.xml`）
- `ai-agent-station-study-api`：接口契约与 DTO（如 `IAiAgentService`、请求/响应对象）
- `ai-agent-station-study-app`：应用入口与通用配置（`cn.bugstack.ai.Application`）
- `ai-agent-station-study-domain`：领域模型与核心业务逻辑
- `ai-agent-station-study-infrastructure`：持久化与网关适配（DAO/PO、Redis 等）
- `ai-agent-station-study-trigger`：接口层与任务调度（HTTP Controller、Job、Listener）
- `ai-agent-station-study-types`：通用类型、异常与枚举

## 目录结构（摘录）
```
ai-agent-station-study/
  ├── ai-agent-station-study-api/
  ├── ai-agent-station-study-app/
  │   ├── src/main/java/cn/bugstack/ai/Application.java
  │   ├── src/main/resources/application.yml
  │   └── src/main/resources/application-dev.yml
  ├── ai-agent-station-study-domain/
  ├── ai-agent-station-study-infrastructure/
  │   └── src/main/java/.../dao/po/AiClientToolMcp.java
  ├── ai-agent-station-study-trigger/
  │   └── src/main/java/.../http/AiAgentController.java
  ├── docs/dev-ops/
  │   ├── docker-compose-environment.yml
  │   └── docker-compose-app.yml
  └── pom.xml
```

## 运行环境与配置
- JDK：`17`
- Maven：建议 `3.8+`
- 端口：`dev` 环境默认 `8099`（`application-dev.yml`）
- 数据库：MySQL（默认 `13306`）
- 向量库：PostgreSQL + PGVector（docker 默认 `5432`，应用中请与 `application-*.yml` 保持一致）

### 本地一键启动环境
```bash
docker-compose -f docs/dev-ops/docker-compose-environment.yml up -d
```
- MySQL：`localhost:13306`，初始 SQL 位于 `docs/dev-ops/mysql/sql`
- phpMyAdmin：`http://localhost:8899`
- Redis：`localhost:16379`
- PGVector（PostgreSQL）：`localhost:5432`，初始化 SQL：`docs/dev-ops/pgvector/sql/init.sql`
- pgAdmin：`http://localhost:5050`
- 可选：Grafana/Prometheus/ELK（见 `docs/dev-ops`）

### Spring 应用配置（dev）
- 应用名：`ai-agent-station-study-app`（`application.yml`）
- 端口：`8099`
- 数据源：
  - MySQL：`jdbc:mysql://127.0.0.1:13306/ai-agent-station-study`（示例）
  - PGVector：`jdbc:postgresql://127.0.0.1:5432/ai-rag-knowledge`（示例）
- Spring AI：请使用环境变量方式配置，避免在仓库中存放明文密钥：
  - `SPRING_AI_OPENAI_BASE_URL`
  - `SPRING_AI_OPENAI_API_KEY`
  - 在 `application-*.yml` 中引用或通过启动参数传入

## 快速开始
### 1) 构建
```bash
mvn -T 1C -DskipTests=true clean package
```

### 2) 启动（两种方式）
- 开发运行：
```bash
mvn spring-boot:run -pl ai-agent-station-study-app -am
```
- JAR 启动：
```bash
java -jar ai-agent-station-study-app/target/ai-agent-station-study-app.jar --spring.profiles.active=dev
```

## API 文档
### Auto Agent（SSE 流式）
- 路径：`POST /api/v1/agent/auto_agent`
- 请求头：`Content-Type: application/json`，`Accept: text/event-stream`
- 请求体示例：
```json
{
  "aiAgentId": "3",
  "message": "检索AI agent学习的相关路线，列出一份学习计划",
  "sessionId": "session_1642345678901_abc123def",
  "maxStep": 5
}
```
- 返回：SSE 流，`data: { ... }` 格式；`type`/`subType`/`step`/`content`/`completed` 等字段。

### 装配智能体
- 路径：`POST /api/v1/agent/armory_agent`
- 请求体：`{"agentId": "<你的智能体ID>"}`
- 响应：`Response<Boolean>`，成功则 `data=true`

### 查询可用智能体
- 路径：`GET /api/v1/agent/query_available_agents`
- 响应：`List<AiAgentResponseDTO>`（`agentId/agentName/description/channel/strategy/status`）

### 前端集成要点（SSE）
- 建立 `fetch` POST 请求并按行解析 `data:` 前缀内容，终止标记可使用 `[DONE]` 或自然结束。
- 建议使用 Markdown 渲染 `content` 字段；处理断连与重试。

## 数据库与向量库
- 初始化 SQL：`docs/dev-ops/mysql/sql/ai-agent-station-study.sql`
- MyBatis 配置与 Mapper：`ai-agent-station-study-app/src/main/resources/mybatis`
- PGVector 初始化：`docs/dev-ops/pgvector/sql/init.sql`

## MCP 工具集成
- 实体：`AiClientToolMcp`（`transportType: sse|stdio`，`transportConfig`，`requestTimeout`，`status` 等）
- 依赖：`spring-ai-starter-mcp-client-webflux`
- 运行示例（可选）：
```bash
docker-compose -f docs/dev-ops/docker-compose-app.yml up -d
```
- 注意：`docker-compose-app.yml` 中存在个人化配置（如 Cookie、微信参数），请替换为你自己的占位值或改为环境变量。

## 构建与部署
- 打包：`mvn clean package`
- Docker：项目内置 `Dockerfile` 与脚本（`build.sh`/`push.sh`）
- 部署：根据 `docs/dev-ops` 的 compose 文件选择本地/云端方案

## 测试与示例
- 测试目录：`ai-agent-station-study-app/src/test/java`
- 运行：
```bash
mvn test -pl ai-agent-station-study-app
```
- 示例资源：`src/test/resources/data`

## 安全与配置
- 不要在代码库中提交密钥；使用环境变量或外部化配置管理。
- CORS：控制器已启用跨域（`@CrossOrigin`）。
- 日志与线程池：见 `application-dev.yml` 的 `logging` 与 `thread.pool.executor` 配置。

## 参考与附录
- Docker 使用文档：`https://bugstack.cn/md/road-map/docker.html`
- DDD 教程：概念、建模、工程与架构设计等系列文章（bugstack.cn）

---
如需保留现版 README 不改动，可在项目根目录新增 `README.all.md` 作为扩展版总览文档。

2. **访问前端页面**
   ```bash
   cd docs/dev-ops/nginx/html
   python3 -m http.server 8080
   ```
   
3. **打开浏览器访问**
   ```
   http://localhost:8080/index.html
   ```

