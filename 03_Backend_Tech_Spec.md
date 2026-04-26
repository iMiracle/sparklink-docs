# Sparklink 后端技术开发文档

## 1. 技术架构

### 1.1 系统架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                         Clients                                 │
│    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐      │
│    │   Android   │    │     iOS     │    │     Web    │      │
│    └──────┬──────┘    └──────┬──────┘    └──────┬──────┘      │
└───────────┼───────────────────┼───────────────────┼─────────────┘
            │                   │                   │
            └───────────────────┼───────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                       API Gateway (Nginx)                        │
│                    SSL Termination / Load Balancer               │
└────────────────────────────────┬────────────────────────────────┘
                                 │
        ┌────────────────────────┼────────────────────────┐
        │                        │                        │
        ▼                        ▼                        ▼
┌───────────────┐        ┌───────────────┐        ┌───────────────┐
│  Auth Svc    │        │  Node Svc    │        │  Reward Svc  │
│   (Go/Gin)   │        │   (Go/Gin)   │        │   (Go/Gin)   │
└───────┬───────┘        └───────┬───────┘        └───────┬───────┘
        │                        │                        │
        └────────────────────────┼────────────────────────┘
                                 │
                                 ▼
        ┌──────────────────────────────────────────────────────────────┐
        │                    Data Layer                            │
        │  ┌────────────┐  ┌────────────┐  ┌────────────┐       │
        │  │   Redis    │  │  MySQL     │  │  Grafite  │       │
        │  │  (Cache)   │  │ (Storage)  │  │ (Metrics) │       │
        │  └────────────┘  └────────────┘  └────────────┘       │
        └────────────────────────────────────────────────────────���─────┘
```

### 1.2 技术栈选型

| 类别 | 技术选型 | 版本 | 说明 |
|------|---------|------|------|
| API框架 | Go + Gin | 1.20+ | 高性能http服务 |
| 数据库 | MySQL | 8.0 | 用户数据持久化 |
| 缓存 | Redis | 7.0 | 会话/热点数据 |
| 消息队列 | Redis Stream | - | 异步任务 |
| 日志 | Zap | - | 结构化日志 |
| 配置 | Viper | - | 多环境配置 |
| ORM | GORM | - | 数据库操作 |
| CI/CD | GitHub Actions | - | 自动化部署 |

### 1.3 部署架构

| 环境 | 机器配置 | 数量 | 说明 |
|------|---------|------|------|
| 开发 | 1C1G | 1 | 本地/容器 |
| 测试 | 2C2G | 1 | 验证环境 |
| 生产 | 4C8G | 2+ | 高可用 |

---

## 2. 核心模块设计

### 2.1 用户认证模块 (Auth Service)

#### 2.1.1 功能列表

| 功能 | 说明 |
|------|------|
| 手机号登录 | 短信验证码登录 |
| 邮箱登录 | 邮箱密码登录 |
| 设备绑定 | 账号设备管理 |
| Token签发 | JWT Token生成 |
| 刷新Token | 过期Token刷新 |

#### 2.1.2 数据模型

```go
// User 用户表
type User struct {
    ID            uint      `gorm:"primaryKey"`
    Email         string    `gorm:"uniqueIndex"`
    Phone         string    `gorm:"index"`
    Password      string    // 加密存储
    Nickname      string
    DeviceID      string    `gorm:"index"`
    ExpireTime    time.Time // VIP到期时间
    AdCredits     int       // 广告时长(分钟)
    ReferralCode  string    `gorm:"uniqueIndex"`
    ReferredBy    *uint     // 邀请人ID
    CreatedAt     time.Time
    UpdatedAt     time.Time
}

// Device 设备表
type Device struct {
    ID          uint      `gorm:"primaryKey"`
    UserID      uint      `gorm:"index"`
    DeviceID    string    `gorm:"uniqueIndex"`
    DeviceName string
    Platform    string    // ios/android
    LastLogin   time.Time
    IsActive   bool      `gorm:"default:true"`
    CreatedAt   time.Time
}
```

#### 2.1.3 API接口

| 接口 | 方法 | 说明 |
|------|------|------|
| `/api/v1/auth/sendcode` | POST | 发送验证码 |
| `/api/v1/auth/login` | POST | 登录/注册 |
| `/api/v1/auth/refresh` | POST | 刷新Token |
| `/api/v1/auth/logout` | POST | 登出 |

#### 2.1.4 登录流程

```
用户输入手机号/邮箱
       │
       ▼
发送验证码/验证密码
       │
       ▼
验证成功 → 生成JWT Token
       │
       ▼
绑定设备 → 返回Token+用户信息
       │
       ▼
登录成功
```

### 2.2 动态节点下发模块 (Node Service)

#### 2.2.1 三阶段节点策略

| 阶段 | 节点来源 | 说明 |
|------|---------|------|
| 验证期 | 免费机场API + 手工 | 快速验证产品方向 |
| 运营期 | 自建VPS | 稳定服务 |
| 扩展期 | 三方API | 弹性扩展 |

#### 2.2.2 节点下发逻辑

```go
// 请求参数
type NodeListRequest struct {
    UserID    uint   // 用户ID
    Protocol  string // 协议类型
    Type     string // 节点类型: free/vip/game/video
    Region   string // 地区筛选
}

// 响应参数
type NodeListResponse struct {
    Nodes     []Node  `json:"nodes"`
    Total    int    `json:"total"`
    UpdateAt int64  `json:"update_at"` // 列表更新时间戳
}

// Node 节点结构
type Node struct {
    ID          uint    `json:"id"`
    Name        string `json:"name"`
    Country     string `json:"country"`
    City        string `json:"city"`
    Protocol    string `json:"protocol"` // wireguard/v2ray/openvpn
    Type        string `json:"type"`      // free/vip/game/video
    Host        string `json:"host"`
    Port        int    `json:"port"`
    PublicKey   string `json:"public_key,omitempty"`
    Endpoint    string `json:"endpoint,omitempty"`
    Password    string `json:"password,omitempty"`
    Latency     int    `json:"latency"`    // ms
    Load        int    `json:"load"`       // 0-100
    Bandwidth   int64   `json:"bandwidth"`   // Mbps
    Status      string `json:"status"`      // online/offline/maintain
    CreatedAt   int64  `json:"created_at"`
}
```

#### 2.2.3 智能分配算法

```go
// 计算节点得分
func CalculateScore(node *Node, userLocation string) float64 {
    // 延迟得分 (50%权重)
    latencyScore := 1.0 - float64(node.Latency)/200.0
    if latencyScore < 0 {
        latencyScore = 0
    }

    // 负载得分 (30%权重)
    loadScore := 1.0 - float64(node.Load)/100.0

    // 距离得分 (20%权重)
    distanceScore := calculateDistanceScore(node.Country, userLocation)

    // 加权得分
    totalScore := 0.5*latencyScore + 0.3*loadScore + 0.2*distanceScore

    return totalScore
}

// 批量获取最优节点
func GetOptimalNodes(userID uint, protocol string, count int) []Node {
    // 1. 获取用户可用节点列表
    // 2. 根据协议筛选
    // 3. 计算得分排序
    // 4. 返回Top N
}
```

#### 2.2.4 API接口

| 接口 | 方法 | 说明 |
|------|------|------|
| `/api/v1/nodes/list` | GET | 获取节点列表 |
| `/api/v1/nodes/:id` | GET | 获取节点详情 |
| `/api/v1/nodes/ping` | POST | 上报延迟数据 |
| `/api/v1/nodes/favorites` | GET | 获取收藏节点 |
| `/api/v1/nodes/favorites` | POST | 添加收藏 |
| `/api/v1/nodes/favorites` | DELETE | 删除收藏 |

### 2.3 广告激励模块 (Reward Service)

#### 2.3.1 激励类型

| 激励类型 | 触发条件 | 奖励时长 |
|---------|---------|----------|
| 首次激励 | 首次看广告 | 120分钟 |
| 常规激励 | 每次观看广告 | 120分钟 |
| 每日签到 | 每日签到 | 30分钟 |
| 邀请好友 | 邀请成功 | 24小时VIP |
| 备用补偿 | 广告为空 | 15分钟 |

#### 2.3.2 广告回调处理

```go
// 广告回调请求
type AdRewardRequest struct {
    UserID      uint   `json:"user_id" form:"user_id"`
    AdPlatform  string `json:"ad_platform"`  // applovin/admob
    AdID        string `json:"ad_id"`
    TransactionID string `json:"transaction_id"`
    Nonce       string `json:"nonce"`       // 防重放
    Sign        string `json:"sign"`         // 签名校验
}

// 广告回调处理流程
func HandleAdCallback(req *AdRewardRequest) error {
    // 1. 验证Nonce是否已使用
    if IsNonceUsed(req.Nonce) {
        return ErrNonceUsed
    }

    // 2. 验证签名
    if !VerifySign(req) {
        return ErrInvalidSign
    }

    // 3. 调用广告平台SSV验证
    if !VerifyWithAdPlatform(req.AdPlatform, req.AdID) {
        return ErrAdNotRewarded
    }

    // 4. 发放时长奖励
    AddUserCredits(req.UserID, 120) // 120分钟

    // 5. 记录Nonce防止重放
    SaveNonce(req.Nonce, 24*time.Hour)

    return nil
}
```

#### 2.3.3 自动续杯模块

```go
// 续杯检测逻辑
func CheckAndAutoRefill() {
    // 1. 查询即将过期的用户
    users := GetUsersWithLowCredits(5) // <5分钟

    for _, user := range users {
        // 2. 检测用户状态（非游戏/视频全屏）
        if !IsUserInFullscreen(user.DeviceID) {
            // 3. 发送FCM通知
            SendFCMNotification(user.DeviceID, &Notification{
                Title:   "时长即将用完",
                Body:    "点击立即续期",
                Action:  "auto_refill",
            })
        }
    }
}
```

#### 2.3.4 API接口

| 接口 | 方法 | 说明 |
|------|------|------|
| `/api/v1/rewards/video` | POST | 激励视频回调 |
| `/api/v1/rewards/daily` | POST | 每日签到 |
| `/api/v1/rewards/invite` | GET | 获取邀请码 |
| `/api/v1/rewards/invite` | POST | 绑定邀请关系 |
| `/api/v1/rewards/credits` | GET | 获取用户时长 |

### 2.4 订阅计费模块 (Subscription Service)

#### 2.4.1 套餐定义

```go
// Subscription 订阅表
type Subscription struct {
    ID         uint      `gorm:"primaryKey"`
    UserID     uint      `gorm:"index"`
    Plan      string    `gorm:"index"` // weekly/monthly/quarterly/yearly
    Amount     float64   // 价格(USD)
    StartTime  time.Time
    ExpireTime time.Time
    Status     string    // active/expired/cancelled
    CreatedAt  time.Time
}
```

#### 2.4.2 套餐列表

| Plan | Amount | Duration | Features |
|------|--------|----------|----------|
| weekly | 2.99 | 7天 | VIP节点 |
| monthly | 9.99 | 30天 | VIP节点+无广告 |
| quarterly | 24.99 | 90天 | VIP节点+无广告 |
| yearly | 79.99 | 365天 | VIP节点+无广告+优先客服 |

#### 2.4.3 API接口

| 接口 | 方法 | 说明 |
|------|------|------|
| `/api/v1/subscription/plans` | GET | 获取套餐列表 |
| `/api/v1/subscription/create` | POST | 创建订阅 |
| `/api/v1/subscription/verify` | POST | 验证订阅(IAP) |
| `/api/v1/subscription/history` | GET | 订阅历史 |

### 2.5 节点健康监测模块 (Monitor Service)

#### 2.5.1 健康检测逻辑

```go
// 节点健康检测
func MonitorNodes() {
    for {
        nodes := GetAllNodes()

        for _, node := range nodes {
            // 1. TCP连接检测
            reachable := CheckTCP(node.Host, node.Port)

            // 2. 延迟检测
            latency := CheckLatency(node.Host)

            // 3. 更新节点状态
            if reachable {
                UpdateNodeStatus(node.ID, "online", latency)
            } else {
                UpdateNodeStatus(node.ID, "offline", 0)
            }
        }

        time.Sleep(60 * time.Second) // 每分钟检测
    }
}

// 更新节点负载
func UpdateNodeLoad(nodeID uint, load int) {
    db.Model(&Node{}).Where("id = ?", nodeID).Update("load", load)
}
```

#### 2.5.2 自动换IP脚本 (运营期)

```go
// 检测到节点被封后的处理
func HandleNodeBlocked(node *Node) {
    // 1. 标记节点为离线
    UpdateNodeStatus(node.ID, "offline", 0)

    // 2. 调用云服务商API更换IP
    newIP, err := CloudProvider.AllocateNewIP()
    if err != nil {
        Log.Error("Failed to allocate new IP", "error", err)
        return
    }

    // 3. 更新节点信息
    db.Model(&Node{}).Where("id = ?", node.ID).Updates(map[string]interface{}{
        "host": newIP,
    })

    // 4. 通知运维
    NotifyOps("Node #{node.ID} has been moved to #{newIP}")
}
```

---

## 3. API 接口规范

### 3.1 统一响应格式

```go
// 成功响应
type Response struct {
    Code    int         `json:"code"`
    Message string      `json:"message"`
    Data    interface{} `json:"data,omitempty"`
}

// 错误响应
type ErrorResponse struct {
    Code    int    `json:"code"`
    Error   string `json:"error"`
    Details string `json:"details,omitempty"`
}

// 示例
// {"code": 0, "message": "success", "data": {...}}
// {"code": 1001, "error": "invalid parameter", "details": "phone number format error"}
```

### 3.2 错误码定义

| 错误码 | 说明 |
|--------|------|
| 0 | 成功 |
| 1001 | 参数错误 |
| 1002 | 缺少参数 |
| 1003 | 不支持的操作 |
| 2001 | 用户不存在 |
| 2002 | 密码错误 |
| 2003 | Token过期 |
| 2004 | Token无效 |
| 3001 | 节点不存在 |
| 3002 | 节点不可用 |
| 4001 | 时长不足 |
| 4002 | 广告加载失败 |
| 5001 | 系统错误 |

### 3.3 接口列表

#### 认证接口

| 接口 | 方法 | 认证 | 说明 |
|------|------|------|------|
| `/api/v1/auth/sendcode` | POST | No | 发送验证码 |
| `/api/v1/auth/login` | POST | No | 登录/注册 |
| `/api/v1/auth/refresh` | POST | Yes | 刷新Token |
| `/api/v1/auth/logout` | POST | Yes | 登出 |
| `/api/v1/auth/device` | GET | Yes | 获取设备列表 |

#### 节点接口

| 接口 | 方法 | 认证 | 说明 |
|------|------|------|------|
| `/api/v1/nodes/list` | GET | Yes | 获取节点列表 |
| `/api/v1/nodes/:id` | GET | Yes | 获取节点详情 |
| `/api/v1/nodes/ping` | POST | Yes | 上报延迟 |
| `/api/v1/nodes/favorites` | GET | Yes | 收藏列表 |
| `/api/v1/nodes/favorites` | POST | Yes | 添加收藏 |
| `/api/v1/nodes/favorites` | DELETE | Yes | 删除收藏 |

#### 激励接口

| 接口 | 方法 | 认证 | 说明 |
|------|------|------|------|
| `/api/v1/rewards/video` | POST | Yes | 激励回调 |
| `/api/v1/rewards/daily` | POST | Yes | 每日签到 |
| `/api/v1/rewards/invite` | GET | Yes | 邀请信息 |
| `/api/v1/rewards/invite` | POST | Yes | 绑定邀请 |
| `/api/v1/rewards/credits` | GET | Yes | 时长信息 |

#### 订阅接口

| 接口 | 方法 | 认证 | 说明 |
|------|------|------|------|
| `/api/v1/subscription/plans` | GET | Yes | 套餐列表 |
| `/api/v1/subscription/create` | POST | Yes | 创建订阅 |
| `/api/v1/subscription/verify` | POST | Yes | 验证订阅 |

---

## 4. 数据库设计

### 4.1 数据库表

| 表名 | 说明 |
|------|------|
| users | 用户账号 |
| devices | 设备绑定 |
| nodes | 节点信息 |
| subscriptions | 订阅记录 |
| traffic_logs | 流量日志 |
| ad_logs | 广告记录 |
| daily_checkins | 每日签到 |
| invites | 邀请记录 |
| favorites | 收藏节点 |

### 4.2 Schema 定义

```sql
-- 用户表
CREATE TABLE `users` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `email` VARCHAR(255) DEFAULT NULL,
  `phone` VARCHAR(20) DEFAULT NULL,
  `password` VARCHAR(255) NOT NULL,
  `nickname` VARCHAR(50) DEFAULT NULL,
  `device_id` VARCHAR(64) NOT NULL,
  `expire_time` DATETIME DEFAULT NULL,
  `ad_credits` INT DEFAULT 0 COMMENT '广告时长(分钟)',
  `referral_code` VARCHAR(20) NOT NULL,
  `referred_by` INT UNSIGNED DEFAULT NULL,
  `created_at` DATETIME NOT NULL,
  `updated_at` DATETIME NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_email` (`email`),
  UNIQUE KEY `uk_phone` (`phone`),
  UNIQUE KEY `uk_referral_code` (`referral_code`),
  KEY `idx_device_id` (`device_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 设备表
CREATE TABLE `devices` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `user_id` INT UNSIGNED NOT NULL,
  `device_id` VARCHAR(64) NOT NULL,
  `device_name` VARCHAR(100) DEFAULT NULL,
  `platform` VARCHAR(20) DEFAULT NULL,
  `last_login` DATETIME DEFAULT NULL,
  `is_active` TINYINT(1) DEFAULT 1,
  `created_at` DATETIME NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_device_id` (`device_id`),
  KEY `idx_user_id` (`user_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 节点表
CREATE TABLE `nodes` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(50) NOT NULL,
  `country` VARCHAR(10) NOT NULL,
  `city` VARCHAR(50) NOT NULL,
  `protocol` VARCHAR(20) NOT NULL COMMENT 'wireguard/v2ray/openvpn',
  `node_type` VARCHAR(20) NOT NULL COMMENT 'free/vip/game/video',
  `host` VARCHAR(255) NOT NULL,
  `port` INT NOT NULL,
  `public_key` VARCHAR(255) DEFAULT NULL,
  `password` VARCHAR(255) DEFAULT NULL,
  `latency` INT DEFAULT 0,
  `load` INT DEFAULT 0,
  `bandwidth` BIGINT DEFAULT 0,
  `status` VARCHAR(20) DEFAULT 'online',
  `created_at` DATETIME NOT NULL,
  `updated_at` DATETIME NOT NULL,
  PRIMARY KEY (`id`),
  KEY `idx_status` (`status`),
  KEY `idx_type` (`node_type`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 订阅表
CREATE TABLE `subscriptions` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `user_id` INT UNSIGNED NOT NULL,
  `plan` VARCHAR(20) NOT NULL,
  `amount` DECIMAL(10,2) NOT NULL,
  `start_time` DATETIME NOT NULL,
  `expire_time` DATETIME NOT NULL,
  `status` VARCHAR(20) DEFAULT 'active',
  `created_at` DATETIME NOT NULL,
  PRIMARY KEY (`id`),
  KEY `idx_user_id` (`user_id`),
  KEY `idx_expire_time` (`expire_time`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 广告记录表
CREATE TABLE `ad_logs` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `user_id` INT UNSIGNED NOT NULL,
  `ad_platform` VARCHAR(20) NOT NULL,
  `ad_id` VARCHAR(64) NOT NULL,
  `transaction_id` VARCHAR(64) NOT NULL,
  `reward_amount` INT NOT NULL COMMENT '奖励时长(分钟)',
  `status` VARCHAR(20) DEFAULT 'success',
  `created_at` DATETIME NOT NULL,
  PRIMARY KEY (`id`),
  KEY `idx_user_id` (`user_id`),
  KEY `idx_transaction_id` (`transaction_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 每日签到表
CREATE TABLE `daily_checkins` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `user_id` INT UNSIGNED NOT NULL,
  `checkin_date` DATE NOT NULL,
  `reward_amount` INT NOT NULL,
  `created_at` DATETIME NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_user_date` (`user_id`, `checkin_date`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 邀请记录表
CREATE TABLE `invites` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `user_id` INT UNSIGNED NOT NULL COMMENT '邀请人',
  `invited_user_id` INT UNSIGNED NOT NULL COMMENT '被邀请人',
  `reward_amount` INT NOT NULL,
  `created_at` DATETIME NOT NULL,
  PRIMARY KEY (`id`),
  KEY `idx_user_id` (`user_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 收藏节点表
CREATE TABLE `favorites` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `user_id` INT UNSIGNED NOT NULL,
  `node_id` INT UNSIGNED NOT NULL,
  `created_at` DATETIME NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_user_node` (`user_id`, `node_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

### 4.3 Redis Key 设计

```
# 用户会话
session:{user_id}           -> JWT Token
# 用户时长
credits:{user_id}            -> int (分钟)
# 广告Nonce防重放
nonce:{nonce}              -> bool (24h过期)
# 节点负载缓存
node_load:{node_id}        -> int (1分钟过期)
# 用户在线状态
user_online:{user_id}       -> bool
# 设备Token
device_token:{device_id}     -> string
```

---

## 5. 安全与防作弊

### 5.1 SSL Certificate Pinning

```go
// 服务端配置
config := &tls.Config{
    MinVersion: tls.VersionTLS12,
    CipherSuites: []uint16{
        tls.TLS_AES_128_GCM_SHA256,
        tls.TLS_CHACHA20_POLY1305_SHA256,
    },
}
```

### 5.2 请求签名

```go
// 签名算法
func GenerateSign(secret string, params map[string]string) string {
    // 1. 按Key排序
    // 2. 拼接成字符串
    // 3. HMAC-SHA256签名
    return hmacSHA256(secret, joinedString)
}

// 验证签名
func VerifySign(req *AdRewardRequest) bool {
    expected := GenerateSign(APP_SECRET, map[string]string{
        "user_id":       strconv.FormatUint(uint64(req.UserID),  "ad_id":        req.AdID,
        "transaction":   req.TransactionID,
    })
    return hmac.Equal([]byte(expected), []byte(req.Sign))
}
```

### 5.3 防作弊策略

| 策略 | 实现 |
|------|------|
|Nonce防重放 | Redis存储Nonce，24h过期 |
| IP限制 | 同一IP每分钟≤10次 |
| 设备限制 | 同设备每小时≤5次 |
| SSV验证 | 对接广告平台服务端验证 |
| 签名校验 | HMAC-SHA256 |

### 5.4 限流策略

```go
// 限流配置
var RateLimitConfig = map[string]int{
    "/api/v1/auth/sendcode":   5,  // 每IP 5次/分钟
    "/api/v1/auth/login":       10, // 每IP 10次/分钟
    "/api/v1/rewards/video":   10, // 每用户 10次/天
    "/api/v1/nodes/ping":     60, // 每用户 60次/分钟
}
```

---

## 6. 日志与监控

### 6.1 日志规范

```go
// 结构化日志
log.Info("user login",
    "user_id", userID,
    "device_id", deviceID,
    "ip", ip,
    "method", "phone",
)

// 日志分级
// DEBUG: 开发调试
// INFO: 正常运行
// WARN: 异常但不影响
// ERROR: 错误需关注
// PANIC: 严重错误
```

### 6.2 监控指标

| 指标 | 说明 |
|------|------|
| QPS | 每秒请求数 |
| Latency | 接口延迟(P50/P95/P99) |
| Error Rate | 错误率 |
| CPU/Memory | 资源使用 |
| DB QPS | 数据库查询 |

### 6.3 告警规则

| 条件 | 级别 | 方式 |
|------|------|------|
| 错误率>5% | Warning | 通知 |
| 延迟>1s | Warning | 通知 |
| CPU>80% | Warning | 通知 |
| 服务不可用 | Critical | 电话 |

---

## 7. 三阶段兼容方案

### 7.1 验证期 (Month 1-2)

| 组件 | 方案 |
|------|------|
| 节点 | 免费机场API + 手工维护 |
| 节点API | 简单HTTP接口 |
| 后端 | 单机部署 |

### 7.2 运营期 (Month 3-6)

| 组件 | 方案 |
|------|------|
| 节点 | 自建VPS |
| 节点API | 动态下发配置 |
| 后端 | 主从分离 |

### 7.3 扩展期 (Month 6+)

| 组件 | 方案 |
|------|------|
| 节点 | 自建 + 三方API |
| 节点API | 路由层切换 |
| 后端 | 集群部署 |

---

## 8. 部署指南

### 8.1 Dockerfile

```dockerfile
FROM golang:1.20-alpine AS builder

WORKDIR /app
COPY . .
RUN go build -o sparklink-api .

FROM alpine:latest
RUN apk --no-cache add ca-certificates
COPY --from=builder /app/sparklink-api /usr/local/bin/
CMD ["sparklink-api"]
```

### 8.2 docker-compose.yaml

```yaml
version: '3.8'

services:
  api:
    build: .
    ports:
      - "8080:8080"
    environment:
      - ENV=production
      - DB_HOST=mysql
      - REDIS_HOST=redis
    depends_on:
      - mysql
      - redis

  mysql:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: root_password
      MYSQL_DATABASE: sparklink
    volumes:
      - mysql_data:/var/lib/mysql

  redis:
    image: redis:7.0-alpine

volumes:
  mysql_data:
```

---

## 9. 后端接口对比

### 各方案API差异

| 方案 | API风格 | 配置格式 | 说明 |
|------|--------|--------|--------|------|
| 免费机场 | HTTP REST | JSON | 需解析第三方格式 |
| 自建VPN | 自定义 | JSON/YAML | 完全可控 |
| 三方API | REST | JSON | 服务商定义 |

### 配置透传示例

```go
// 验证期：直接透传免费机场配置
type FreeNodeConfig struct {
    Server string `json:"server"`
    Port   int    `json:"port"`
    UUID   string `json:"uuid"`
}

// 运营期：自建配置
type BuiltInNodeConfig struct {
    Endpoint  string `json:"endpoint"`
    PublicKey string `json:"public_key"`
    PrivateKey string `json:"private_key"`
    Address   string `json:"address"`
    DNS       string `json:"dns"`
}

// 扩展期：三方配置
type ProviderNodeConfig struct {
    Provider string `json:"provider"` // provider-v2ray
    Token   string `json:"token"`
    SubURL  string `json:"sub_url"`
}
```

---

## 10. 附录

### 10.1 环境变量

```
ENV=production
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=***
DB_NAME=sparklink

REDIS_HOST=localhost
REDIS_PORT=6379

JWT_SECRET=***
APP_SECRET=***

FCM_SERVER_KEY=***

ALIYUN_ACCESS_KEY=***
```

### 10.2 代码结构

```
sparklink-backend/
├── cmd/
│   └── api/
│       └── main.go
├── internal/
│   ├── config/
│   ├── handler/
│   ├── middleware/
│   ├── model/
│   ├── repository/
│   ├── service/
│   └── utils/
├── pkg/
│   ├── logger/
│   ├── response/
│   └── errors/
├── go.mod
├── go.sum
└── Dockerfile
```

---

*文档版本：v1.0*
*最后更新：2024-xx-xx*