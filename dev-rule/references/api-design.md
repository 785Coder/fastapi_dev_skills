# 接口开发规范与 FastAPI 实现细则

全局 HTTP 接口强制规则及 CRUD 完整性见 [主文 §3.8](../SKILL.md)。本参考补充 HTTP 参数规范、FastAPI 路由、Pydantic Schema 及前端迁移文档的具体写法。

## 何时使用

- 设计、修改或评审任意后端 HTTP 接口时，应用主文 §3.8 及本参考中与技术栈无关的规则。
- 新增、生成、导入或持久化写入业务数据时，按主文 §3.8.2 同步检查并补齐五类 CRUD 接口。
- 新增 FastAPI 接口。
- 重构已有接口路径、请求方式或请求体。
- 将路径参数迁移到 query 或 body。
- GET / DELETE 使用 query 传参，POST / PUT / PATCH 使用 body 传参。
- 为前端输出接口迁移文档。
- 检查接口是否符合当前项目约定。

## 核心规范（第 1–4 条适用所有 HTTP 后端，第 5–7 条为 FastAPI 专项规范）

### 1. 请求方式必须符合 RESTful 语义

不能为了统一处理而把所有接口都改成 `POST`。请求方法按操作语义选择：

| 操作 | HTTP 方法 | 示例 |
|------|-----------|------|
| 创建资源 | `POST` | `POST /experts/create` |
| 获取列表 | `GET` | `GET /experts/list` |
| 获取详情 | `GET` | `GET /experts/get` |
| 全量更新资源 | `PUT` | `PUT /experts/update` |
| 部分更新资源 | `PATCH` | `PATCH /experts/update` |
| 删除资源 | `DELETE` | `DELETE /experts/delete` |
| 有副作用的非 CRUD 动作 | `POST` | `POST /experts/reset-password` |

判断原则：

- 获取信息用 `GET`。
- 删除信息用 `DELETE`。
- 全量更新用 `PUT`，部分更新用 `PATCH`。
- 创建信息用 `POST`。
- 重置密码、登录、刷新 token、上传文件等动作型接口一般用 `POST`。

### 2. 路径末尾必须包含明确动作词

所有业务接口的路径末尾必须包含与 HTTP 方法及实际操作一致的动作词，示例如下。

```http
POST   /experts/create
GET    /experts/list
GET    /experts/get
PUT    /experts/update
PATCH  /experts/update
DELETE /experts/delete
POST   /experts/reset-password
```

注意：动作词路径不代表所有请求都使用 `POST`。路径负责表达业务动作，HTTP 方法负责表达操作语义。

### 3. 严禁使用路径参数（Path Parameter）

**严禁在接口路径中使用 `{param}` 形式的路径参数。**

无论是什么场景、什么 HTTP 方法，一律禁止使用路径参数。

```http
// ❌ 严禁使用 — 路径参数
GET    /experts/{expert_id}
PUT    /experts/{expert_id}
DELETE /experts/{expert_id}
POST   /experts/{expert_id}/reset-password

// ✅ 正确做法 — 使用 query 或 body 传参
GET    /experts/get?expert_id=expert_2064000000000000001
PUT    /experts/update
DELETE /experts/delete?expert_id=expert_2064000000000000001
POST   /experts/reset-password
```

#### 为什么严禁路径参数

1. **路由冲突风险**：`GET /experts/{id}` 与 `GET /experts/list` 在部分框架/网关下可能产生解析歧义。
2. **缓存策略一致性**：固定路由有利于按接口配置缓存和监控，仍需根据 query 参数及授权条件正确配置缓存键。
3. **前端对接不统一**：query/body 传参可以统一封装拦截器，路径参数需要特殊处理。
4. **批量操作一致性**：query/body 可按接口契约接收多个 ID，便于复用传参方式。
5. **日志与监控复杂**：路径参数使同一接口的 URL 形态多样，增加日志聚合和链路追踪难度。

#### FastAPI 正确写法

```python
from fastapi import Query

# ❌ 严禁
@router.get("/{expert_id}")
async def get_expert(expert_id: str):
    ...

# ✅ 正确
@router.get("/get")
async def get_expert(expert_id: str = Query(...)):
    ...
```

### 4. 按 HTTP 方法区分 query / body 传参

本开发规范统一业务参数的传递位置，以避免 GET / DELETE 请求体的通用语义及中间件兼容性问题。认证等协议头按接口契约处理。

| HTTP 方法 | 传参方式 | 说明 |
|-----------|----------|------|
| `GET` | query | 获取信息，参数放在 URL 中 |
| `DELETE` | query | 删除信息，参数放在 URL 中 |
| `POST` | body | 创建资源或动作型接口 |
| `PUT` | body | 全量更新资源 |
| `PATCH` | body | 部分更新资源 |

#### GET / DELETE 示例（query 传参）

```http
GET /experts/list?page_no=1&page_size=20
DELETE /experts/delete?expert_id=expert_2064000000000000001
```

FastAPI 写法：

```python
from fastapi import Query

@router.get("/list")
async def list_experts(
    page_no: int = Query(1, ge=1),
    page_size: int = Query(20, ge=1, le=100),
):
    ...

@router.delete("/delete")
async def delete_expert(expert_id: str = Query(...)):
    ...
```

#### POST / PUT / PATCH 示例（body 传参）

```http
POST /experts/create
Content-Type: application/json

{
  "name": "张三",
  "title": "教授"
}
```

FastAPI 写法：

```python
from fastapi import Body

@router.post("/create")
async def create_expert(data: ExpertCreate):
    ...

@router.patch("/update")
async def update_expert(data: ExpertUpdate):
    ...
```

### 5. 不要使用裸 `dict` 接收请求体

避免：

```python
async def update_expert(data: dict):
    ...
```

原因：

- 无法清晰表达字段结构。
- OpenAPI 文档不友好。
- 校验弱，容易产生隐式约定。
- 前端对接不明确。

优先使用：

1. 已有 Pydantic schema。
2. 必要时在原 schema 上增加字段。
3. 单字段 body 使用 `Body(..., embed=True)`。

### 6. 不要新增没必要的 schema 类

如果只是为了把 `expert_id` 加到某个业务请求中，不要额外创建 `ExpertUpdateBody`、`PasswordResetBody` 这类包装类。

优先把新增字段合入原业务 schema：

```python
class ExpertUpdate(BaseModel):
    expert_id: str = Field(..., description="专家ID")
    phone: str | None = Field(None, description="手机号")
    title: str | None = Field(None, description="职称")
    role: str | None = Field(None, description="角色")
    organization: str | None = Field(None, description="所属单位")


class PasswordReset(BaseModel):
    expert_id: str = Field(..., description="专家ID")
    new_password: str = Field(..., description="新密码")
```

只有当请求体结构确实独立、可复用，或语义明显不同，才新增 schema。

### 7. Schema 命名保持业务简洁

避免在类型名里加入不必要的场景词，例如：

```python
ExpertAdminCreate
ExpertAdminUpdate
ExpertUpdateBody
PasswordResetBody
```

优先使用：

```python
ExpertCreate
ExpertUpdate
PasswordReset
```

如果某个 schema 只服务当前明确业务，也应优先保持名称简洁，避免过度拆分。

## 推荐 FastAPI 路由模板

以下示例的 `ExpertUpdate` 含可选修改字段，故采用 PATCH。全量替换时使用 PUT 及相应的完整请求 Schema。

```python
from fastapi import Query, Body

@router.post("/create", response_model=ResponseWrapper[ExpertProfile])
async def create_expert(data: ExpertCreate):
    ...


@router.get("/list", response_model=ResponseWrapper[PaginatedData[ExpertListItem]])
async def list_experts(
    page_no: int = Query(1, ge=1),
    page_size: int = Query(20, ge=1, le=100),
):
    ...


@router.get("/get", response_model=ResponseWrapper[ExpertProfile])
async def get_expert(expert_id: str = Query(...)):
    ...


@router.patch("/update", response_model=ResponseWrapper[ExpertProfile])
async def update_expert(data: ExpertUpdate):
    ...


@router.delete("/delete", response_model=ResponseWrapper[None])
async def delete_expert(expert_id: str = Query(...)):
    ...


@router.post("/reset-password", response_model=ResponseWrapper[None])
async def reset_password(data: PasswordReset):
    ...
```

## 前端迁移文档要求

接口变更后，必须同步输出或更新前端迁移文档，至少包含以下内容。

1. 接口清单。
2. 旧接口到新接口对照表。纯新增接口标注为新增。
3. 请求方法、路径、传参方式（query / body）。
4. TypeScript interface。
5. 前端封装示例。
6. 明确标注：不使用路径参数；`GET` / `DELETE` 使用 query，`POST` / `PUT` / `PATCH` 使用 body。

前端封装示例：

```ts
export async function listExperts(page_no = 1, page_size = 20) {
  return request.get('/experts/list', { params: { page_no, page_size } });
}

export async function getExpert(expert_id: string) {
  return request.get('/experts/get', { params: { expert_id } });
}

export async function updateExpert(data: ExpertUpdate) {
  return request.patch('/experts/update', data);
}

export async function deleteExpert(expert_id: string) {
  return request.delete('/experts/delete', { params: { expert_id } });
}
```

## 检查清单

完成接口修改后逐项检查以下内容。FastAPI 专项检查仅在相应技术栈适用。

- [ ] HTTP 方法符合 RESTful 操作语义，路径末尾有与实际操作一致的动作词。
- [ ] 触发 CRUD 完整性要求时，逐项检查对应业务资源的 create、delete、update、get、list，复用已有接口，补齐缺失项，并核实各接口可用性及权限。
- [ ] CRUD 清单中新增接口的授权、实际路由、请求响应契约、数据操作验证和文档已核对。
- [ ] **严禁路径参数**：所有接口路径中不存在 `{param}` 形式的路径参数。
- [ ] 获取接口使用 `GET`，传参使用 query。
- [ ] 删除接口使用 `DELETE`，传参使用 query。
- [ ] 全量更新接口使用 `PUT`，部分更新接口使用 `PATCH`，传参使用 body。
- [ ] 创建、生成、导入等写入型动作接口使用 `POST`，传参使用 body。只读动作使用 `GET`。
- [ ] `GET` / `DELETE` 不使用 body 传参。
- [ ] `POST` / `PUT` / `PATCH` 不使用 query 传参。
- [ ] 没有使用裸 `dict` 接收请求体。
- [ ] 没有新增不必要的 `*Body` 包装 schema。
- [ ] 新增字段优先合入原业务 schema。
- [ ] 前端迁移文档已同步更新。
- [ ] 运行适用接口测试，FastAPI 项目同时运行 Python 语法检查或相关测试。

## 常用验证命令

```bash
uv run --no-sync python -m py_compile app/controllers/<router>.py app/schemas/<schema>.py
```

如项目有对应测试，再运行相关测试。
