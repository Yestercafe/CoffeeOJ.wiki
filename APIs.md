## POST /api/v1/ping

返回 pong。

## POST /api/v1/user/register

注册用户。

| 字段             | 类型   | 描述     | 约束 |
| --------------- | ------ | -------- | ---- |
| nickname         | string | 昵称     | 唯一 |
| user_name        | string | 用户名   | 唯一 |
| password         | string | 密码     |      |
| password_confirm | string | 确认密码 |      |

## POST /api/v1/user/login

用户登录。

| 字段      | 类型   | 描述   | 约束 |
| --------- | ------ | ------ | ---- |
| user_name | string | 用户名 |      |
| password  | string | 密码   |      |

## GET /api/v1/user/fetch

获取某用户信息。

| 字段 | 类型 | 描述    | 约束 |
| ---- | ---- | ------- | ---- |
| id   | int  | 用户 ID |      |

## GET /api/v1/user/me

获取登录用户信息。

## DELETE /api/v1/user/logout

当前用户登出。

## POST /api/v1/problem/submit

提交代码。

| 字段        | 类型   | 描述        | 约束 |
| ----------- | ------ | ----------- | ---- |
| problem_id  | int    | 提交问题 ID |      |
| source_code | string | 提交代码    |      |
| lang        | string | 提交语言    | 如下 |

### 当前可选语言

- c
- cpp
- python
- rust

区分拼写和大小写。

## POST /api/v1/problem/add

添加问题。

| 字段       | 类型   | 描述                          | 约束      |
| ---------- | ------ | ----------------------------- | --------- |
| title      | string | 问题标题                      |           |
| memo_limit | int    | 内存限制（MB）                | $\ge 16$  |
| time_limit | int    | 时间限制（ms）                | $\ge 500$ |
| text       | string | 正文内容（Markdown 格式存储） |           |

## POST /api/v1/problem/delete

删除问题。

| 字段 | 类型 | 描述    | 约束 |
| ---- | ---- | ------- | ---- |
| id   | int  | 问题 ID |      |

## GET /api/v1/problem/fetch

获取问题信息。

| 字段 | 类型 | 描述    | 约束 |
| ---- | ---- | ------- | ---- |
| id   | int  | 问题 ID |      |

## GET /api/v1/problem/list

获取所以问题列表。

## POST /api/v1/problem/update

更新某问题的信息。

| 字段  | 类型   | 描述    | 约束 |
| ----- | ------ | ------- | ---- |
| id    | int    | 问题 ID |      |
| title | string | 新标题  |      |
| memo_limit | int    | 新内存限制（MB）           | $\ge 16$  |
| time_limit | int    | 新时间限制（ms）               | $\ge 500$ |
| text       | string | 新正文内容（Markdown 格式存储） |           |

## GET /api/v1/submission/fetch

获取某个提交的信息。

| 字段 | 类型 | 描述    | 约束 |
| ---- | ---- | ------- | ---- |
| id   | int  | 提交 ID |      |

## POST /api/v1/submission/rejudge

重判某个提交。

| 字段 | 类型 | 描述    | 约束 |
| ---- | ---- | ------- | ---- |
| id   | int  | 提交 ID |      |

