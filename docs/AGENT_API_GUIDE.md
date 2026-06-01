# @trc20dailibot 代理/API 接入说明

> 公开文档不展示服务器 IP、供应商信息、密钥、后台地址或内部成本。

## 1. 账号关系

系统按 Telegram 用户识别账户：

```text
Telegram ID → 用户账户 → API Key → 平台余额 → 订单记录
```

API Key 属于当前 Telegram 用户。代理或客户点击机器人里的 **🔑 API Key** 即可获取。

## 2. 绑定地址

用户点击 **🔗 绑定地址** 后，直接发送自己的 TRON/TRC20 地址即可。

绑定地址用于：

- 充值查账
- 默认接收能量
- 账户归属识别

一个代理体系下，同一个 TRON 地址只能绑定到一个用户。

## 3. 充值与入账

支持 TRX / USDT-TRC20 充值。

流程：

1. 用户先绑定付款地址
2. 点击 **💵 充值** 查看收款地址
3. 从绑定地址付款到收款地址
4. 点击 **🔍 自动查账/确认入账**
5. 系统确认后增加平台余额

USDT-TRC20 会按平台汇率换算为 TRX 余额。

## 4. 能量租赁

机器人内可直接点击 **⚡ 租赁能量**。

也可发送：

```text
65000
```

系统会发送到已绑定地址。

临时指定地址：

```text
Txxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx 65000
```

下单流程：

1. 系统实时询价
2. 检查平台余额
3. 扣用户平台余额
4. 调用供应商 API 发送能量
5. 记录订单
6. 如果供应商失败，自动退款

## 5. 飞机会员 / Telegram Premium

机器人内点击 **✈️ 飞机会员**。

当前支持：

- 3 个月
- 6 个月
- 12 个月

用户发送要开通的 Telegram 用户名，例如：

```text
@username
```

或：

```text
https://t.me/username
```

会员开通流程：

1. 用户选择套餐
2. 系统按平台设置的 USDT 价格计算
3. 按汇率换算成平台 TRX 余额扣款
4. 调用供应商开通接口
5. 供应商扣上游账户余额并开通会员
6. 成功记录订单；失败自动退款

## 6. API 接口路径

> 实际接口基础地址请以机器人或客服提供为准。公开文档只展示路径。

### 查询余额

```http
POST /api/balance
Content-Type: application/json

{
  "apikey": "你的APIKey"
}
```

### 绑定用户信息

```http
POST /api/user/bind
Content-Type: application/json

{
  "apikey": "你的APIKey",
  "tron_address": "Txxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

### 能量询价

```http
POST /api/energy/quote
Content-Type: application/json

{
  "apikey": "你的APIKey",
  "address": "Txxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  "energy": 65000,
  "duration_minutes": 60
}
```

### 能量下单

```http
POST /api/energy/rent
Content-Type: application/json

{
  "apikey": "你的APIKey",
  "address": "Txxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  "energy": 65000,
  "duration_minutes": 60
}
```

### 批量租赁

```http
POST /api/energy/batch-rent
Content-Type: application/json

{
  "apikey": "你的APIKey",
  "items": [
    {"address": "Txxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx", "energy": 65000, "duration_minutes": 60}
  ]
}
```

### 飞机会员询价

```http
POST /api/membership/quote
Content-Type: application/json

{
  "apikey": "你的APIKey",
  "account": "@username",
  "months": 3
}
```

### 飞机会员开通

```http
POST /api/membership/open
Content-Type: application/json

{
  "apikey": "你的APIKey",
  "account": "@username",
  "months": 3
}
```

### 订单列表

```http
POST /api/orders
Content-Type: application/json

{
  "apikey": "你的APIKey",
  "limit": 10
}
```

### 会员订单列表

```http
POST /api/membership/orders
Content-Type: application/json

{
  "apikey": "你的APIKey",
  "limit": 10
}
```

### 余额流水

```http
POST /api/balance/logs
Content-Type: application/json

{
  "apikey": "你的APIKey",
  "limit": 10
}
```

## 7. 安全提醒

- API Key 等同接口密码，不要公开发送。
- 不要把 API Key 写进前端代码或公开仓库。
- 若怀疑泄露，请在机器人里重置 API Key。
- 公开文档和截图不要出现服务器地址、后台地址、供应商 Key 或 Bot Token。
