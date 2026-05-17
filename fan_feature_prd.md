# 追星功能升级 PRD

## 一、竞品分析

### 1.1 主流追星App功能对比

| 功能 | 超级星饭圈 | Owhat | 桃叭 | 微博超话 | 我们的设计 |
|------|-----------|-------|------|---------|-----------|
| 明星主页 | ✅ 完整资料 | ✅ | ✅ | ✅ | ✅ 百科级资料 |
| 日程追踪 | ✅ 行程表 | ✅ 活动 | ✅ 众筹 | ❌ | ✅ 日历+提醒 |
| 应援文案 | ❌ | ✅ 打榜文案 | ❌ | ✅ 超话文案 | ✅ 模板库 |
| 同好社区 | ✅ 圈子 | ✅ 社区 | ✅ 项目 | ✅ 超话 | ✅ 轻圈子 |
| 成就系统 | ❌ | ❌ | ✅ 等级 | ✅ 等级 | ✅ 追星成就 |
| 日历分享 | ❌ | ❌ | ❌ | ❌ | ✅ 独创 |
| 数据统计 | ✅ 排行 | ✅ | ✅ | ✅ | ✅ 追星报告 |

### 1.2 用户痛点分析

1. **信息分散**：明星信息散落在多个平台，需要切换查看
2. **日程遗忘**：重要活动/生日容易错过
3. **文案难找**：应援时找不到合适的文案
4. **缺乏仪式感**：没有追星成就和记录
5. **社交需求**：想找到同好交流

---

## 二、功能规划

### 2.1 模块架构

```
追星功能
├── 📱 明星主页（优化）
│   ├── 基础信息（头像、简介、生日、国籍）
│   ├── 动态时间线（作品、活动、新闻）
│   ├── 数据看板（热度、粉丝数、作品数）
│   └── 快捷操作（关注、分享、设置提醒）
│
├── 📅 追星日历（新增）
│   ├── 日历视图（月/周/日）
│   ├── 事件标记（生日、活动、作品上线）
│   ├── 提醒设置（提前1天/3天/7天）
│   ├── 日历分享（生成精美日历图）
│   └── 导出功能（添加到系统日历）
│
├── 📝 应援文案库（新增）
│   ├── 分类体系
│   │   ├── 生日应援
│   │   ├── 作品宣传
│   │   ├── 打榜控评
│   │   ├── 日常安利
│   │   ├── 节日祝福
│   │   └── 歌词文案
│   ├── 模板功能
│   │   ├── 一键复制
│   │   ├── 自定义编辑
│   │   ├── 收藏夹
│   │   └── 分享模板
│   └── 智能推荐
│       ├── 根据明星推荐
│       ├── 根据场景推荐
│       └── 热门文案排行
│
├── 👥 同好圈子（新增）
│   ├── 圈子列表
│   │   ├── 按明星分组
│   │   ├── 热门圈子推荐
│   │   └── 我加入的圈子
│   ├── 圈子功能
│   │   ├── 动态发布
│   │   ├── 话题讨论
│   │   ├── 图片分享
│   │   └── 点赞评论
│   └── 社交功能
│       ├── 关注同好
│       ├── 私信功能
│       └── 圈子活动
│
└── 🏆 追星成就（新增）
    ├── 成就体系
    │   ├── 追星天数
    │   ├── 关注明星数
    │   ├── 参与活动数
    │   ├── 分享次数
    │   └── 社交互动
    ├── 等级系统
    │   ├── 青铜粉丝
    │   ├── 白银粉丝
    │   ├── 黄金粉丝
    │   ├── 铂金粉丝
    │   └── 钻石粉丝
    ├── 徽章收集
    │   ├── 明星专属徽章
    │   ├── 活动徽章
    │   ├── 里程碑徽章
    │   └── 稀有徽章
    └── 追星报告
        ├── 月度报告
        ├── 年度报告
        └── 分享海报
```

### 2.2 功能优先级

| 优先级 | 功能 | 原因 |
|--------|------|------|
| P0 | 明星主页优化 | 基础体验提升 |
| P0 | 追星日历 | 核心差异化功能 |
| P1 | 应援文案库 | 高频使用场景 |
| P1 | 追星成就系统 | 提升用户粘性 |
| P2 | 同好圈子 | 社交需求，开发量大 |

---

## 三、详细设计

### 3.1 明星主页优化

#### 页面结构
```
┌─────────────────────────────────┐
│  [返回]              [分享] [更多] │
├─────────────────────────────────┤
│         [明星头像/封面]           │
│                                 │
│    林俊杰 JJ Lin                │
│    歌手 · 新加坡 · 1981-03-27    │
│    ⭐ 已关注  👥 12.5万粉丝      │
├─────────────────────────────────┤
│  [作品] [动态] [资讯] [数据]      │
├─────────────────────────────────┤
│                                 │
│  📊 数据看板                     │
│  ┌─────┬─────┬─────┐           │
│  │ 12  │ 8   │ 156 │           │
│  │专辑 │演唱 │奖项 │           │
│  └─────┴─────┴─────┘           │
│                                 │
│  📅 近期日程                     │
│  ┌───────────────────────┐     │
│  │ 5月10日 新加坡演唱会    │     │
│  │ 5月20日 新专辑发布      │     │
│  └───────────────────────┘     │
│                                 │
│  📰 最新资讯                     │
│  ┌───────────────────────┐     │
│  │ 林俊杰宣布世界巡回...   │     │
│  └───────────────────────┘     │
│                                 │
└─────────────────────────────────┘
```

#### 数据模型扩展
```swift
// Celebrity.swift 扩展
struct CelebrityDetail {
    // 基础信息
    let name: String
    let nameEn: String
    let avatarUrl: String
    let coverUrl: String  // 封面图
    let birthday: String
    let nationality: String
    let occupation: String
    let bio: String
    
    // 扩展信息
    let debutYear: Int?      // 出道年份
    let representativeWorks: [String]  // 代表作品
    let achievements: [String]  // 主要成就
    let socialLinks: [String: String]  // 社交媒体链接
    
    // 统计数据
    let fanCount: Int        // 粉丝数
    let workCount: Int       // 作品数
    let eventCount: Int      // 活动数
    
    // 用户相关
    let isFollowed: Bool
    let followedDays: Int    // 关注天数
    let reminderSettings: ReminderSettings
}
```

### 3.2 追星日历

#### 功能设计

1. **日历视图**
   - 月视图：显示当月所有事件
   - 周视图：显示本周详细安排
   - 列表视图：按时间排序的事件列表

2. **事件类型**
   - 🎂 生日（自动计算倒计时）
   - 🎬 作品上映/发布
   - 🎤 演唱会/活动
   - 📺 综艺/节目
   - 🏆 颁奖典礼
   - 📝 自定义事件

3. **提醒功能**
   - 提前1天/3天/7天提醒
   - 推送通知
   - 日历角标

4. **分享功能**
   - 生成精美日历图片
   - 包含明星信息+当月事件
   - 一键分享到社交平台

#### 界面设计
```
┌─────────────────────────────────┐
│  2026年5月            [<] [>]    │
├─────────────────────────────────┤
│  日  一  二  三  四  五  六      │
│  ─────────────────────────────  │
│      1   2   3   4   5   6      │
│  7   8   9  10  11  12  13      │
│ 14  15  16  17  18  19  20      │
│ 21  22  23  24  25  26  27      │
│ 28  29  30  31                  │
├─────────────────────────────────┤
│  📅 5月事件                     │
│  ┌───────────────────────┐     │
│  │ 🎂 5月10日 林俊杰生日    │     │
│  │ 🎤 5月15日 新加坡演唱会  │     │
│  │ 🎬 5月20日 新专辑发布    │     │
│  └───────────────────────┘     │
│                                 │
│  [📅 分享日历] [➕ 添加事件]     │
└─────────────────────────────────┘
```

#### 数据模型
```swift
// FanCalendarEvent.swift
struct FanCalendarEvent: Identifiable {
    let id: UUID
    let celebrityId: Int
    let title: String
    let eventType: EventType
    let date: Date
    let endDate: Date?
    let location: String?
    let description: String?
    let reminderDays: Int  // 提前几天提醒
    let isNotified: Bool
    
    enum EventType: String, CaseIterable {
        case birthday = "birthday"
        case concert = "concert"
        case release = "release"
        case show = "show"
        case award = "award"
        case custom = "custom"
        
        var icon: String {
            switch self {
            case .birthday: return "🎂"
            case .concert: return "🎤"
            case .release: return "🎬"
            case .show: return "📺"
            case .award: return "🏆"
            case .custom: return "📝"
            }
        }
    }
}
```

### 3.3 应援文案库

#### 分类体系

| 分类 | 场景 | 示例数量 |
|------|------|---------|
| 🎂 生日应援 | 生日祝福、应援口号 | 50+ |
| 🎬 作品宣传 | 新歌/新剧宣传语 | 80+ |
| 📣 打榜控评 | 超话签到、控评文案 | 100+ |
| 💝 日常安利 | 安利偶像的优点 | 60+ |
| 🎄 节日祝福 | 结合偶像的节日文案 | 40+ |
| 🎵 歌词文案 | 偶像歌词精选 | 100+ |
| 💪 励志语录 | 偶像说过的话 | 50+ |
| 🤝 同好交流 | 交友、入圈文案 | 30+ |

#### 模板设计

```swift
// SupportTemplate.swift
struct SupportTemplate: Identifiable {
    let id: UUID
    let category: TemplateCategory
    let title: String
    let content: String
    let celebrityId: Int?  // 关联明星，nil表示通用
    let tags: [String]
    let likeCount: Int
    let useCount: Int
    let isFavorited: Bool
    
    enum TemplateCategory: String, CaseIterable {
        case birthday = "birthday"
        case promotion = "promotion"
        case cheering = "cheering"
        case recommendation = "recommendation"
        case festival = "festival"
        case lyrics = "lyrics"
        case quote = "quote"
        case social = "social"
        
        var icon: String {
            switch self {
            case .birthday: return "🎂"
            case .promotion: return "🎬"
            case .cheering: return "📣"
            case .recommendation: return "💝"
            case .festival: return "🎄"
            case .lyrics: return "🎵"
            case .quote: return "💪"
            case .social: return "🤝"
            }
        }
        
        var name: String {
            switch self {
            case .birthday: return "生日应援"
            case .promotion: return "作品宣传"
            case .cheering: return "打榜控评"
            case .recommendation: return "日常安利"
            case .festival: return "节日祝福"
            case .lyrics: return "歌词文案"
            case .quote: return "励志语录"
            case .social: return "同好交流"
            }
        }
    }
}
```

#### 界面设计
```
┌─────────────────────────────────┐
│  📝 应援文案库        [搜索] [收藏] │
├─────────────────────────────────┤
│  [全部] [🎂生日] [🎬作品] [📣打榜] │
│  [💝安利] [🎄节日] [🎵歌词] [💪励志] │
├─────────────────────────────────┤
│                                 │
│  🔥 热门文案                     │
│  ┌───────────────────────┐     │
│  │ 「你的歌声是我生命中的   │     │
│  │   一道光，照亮了我所有   │     │
│  │   的黑暗时刻。」         │     │
│  │                 ❤️ 1.2万 │     │
│  │  [复制] [收藏] [分享]    │     │
│  └───────────────────────┘     │
│                                 │
│  📅 生日应援专区                  │
│  ┌───────────────────────┐     │
│  │ 「今天是你的生日，       │     │
│  │   也是我爱上你的第       │     │
│  │   365天。生日快乐！」    │     │
│  │                 ❤️ 8560 │     │
│  │  [复制] [收藏] [分享]    │     │
│  └───────────────────────┘     │
│                                 │
│  [➕ 分享我的文案]               │
└─────────────────────────────────┘
```

### 3.4 同好圈子

#### 功能设计

1. **圈子类型**
   - 明星专属圈子（如：林俊杰粉丝圈）
   - 主题圈子（如：华语音乐圈）
   - 地区圈子（如：北京粉丝圈）

2. **圈子功能**
   - 动态发布（文字+图片）
   - 话题讨论（创建/参与话题）
   - 点赞评论
   - 分享收藏

3. **社交功能**
   - 关注同好用户
   - 私信功能
   - 圈子活动（线上/线下）

#### 界面设计
```
┌─────────────────────────────────┐
│  👥 同好圈子          [搜索] [创建] │
├─────────────────────────────────┤
│  [推荐] [我加入的] [热门]         │
├─────────────────────────────────┤
│                                 │
│  🔥 热门圈子                     │
│  ┌───────────────────────┐     │
│  │ [头像] 林俊杰粉丝圈     │     │
│  │ 👥 12.5万成员 · 今日99+ │     │
│  │        [加入]          │     │
│  └───────────────────────┘     │
│  ┌───────────────────────┐     │
│  │ [头像] 华语音乐圈       │     │
│  │ 👥 8.2万成员 · 今日56   │     │
│  │        [加入]          │     │
│  └───────────────────────┘     │
│                                 │
│  📝 最新动态                     │
│  ┌───────────────────────┐     │
│  │ [头像] 用户A            │     │
│  │ 今天去看了JJ的演唱会，  │     │
│  │ 太震撼了！[图片]        │     │
│  │ ❤️ 128  💬 32  🔄 15   │     │
│  └───────────────────────┘     │
│                                 │
└─────────────────────────────────┘
```

### 3.5 追星成就系统

#### 成就体系

| 分类 | 成就 | 条件 | 奖励 |
|------|------|------|------|
| 🎯 追星天数 | 初次追星 | 关注第1个明星 | 青铜徽章 |
| | 忠实粉丝 | 追星满100天 | 白银徽章 |
| | 资深粉丝 | 追星满365天 | 黄金徽章 |
| | 元老粉丝 | 追星满1000天 | 铂金徽章 |
| ⭐ 关注明星 | 星光初现 | 关注1位明星 | +10积分 |
| | 星光璀璨 | 关注5位明星 | +50积分 |
| | 星河浩瀚 | 关注10位明星 | +100积分 |
| 📅 参与活动 | 活动达人 | 参与10个活动 | +20积分 |
| | 活动狂人 | 参与50个活动 | +100积分 |
| 📣 应援达人 | 应援新手 | 使用10次文案 | +10积分 |
| | 应援达人 | 使用50次文案 | +50积分 |
| 🤝 社交达人 | 入圈新手 | 加入1个圈子 | +10积分 |
| | 圈子达人 | 加入5个圈子 | +50积分 |
| 🎂 生日祝福 | 生日守护 | 祝福1位明星生日 | +20积分 |
| | 生日天使 | 祝福5位明星生日 | +100积分 |

#### 等级系统

| 等级 | 积分要求 | 特权 |
|------|---------|------|
| 🥉 青铜粉丝 | 0-99 | 基础功能 |
| 🥈 白银粉丝 | 100-499 | 专属徽章 |
| 🥇 黄金粉丝 | 500-1999 | 优先体验 |
| 💎 铂金粉丝 | 2000-4999 | 专属活动 |
| 👑 钻石粉丝 | 5000+ | 全部特权 |

#### 界面设计
```
┌─────────────────────────────────┐
│  🏆 我的成就                     │
├─────────────────────────────────┤
│                                 │
│  [头像] 用户昵称                 │
│  🥇 黄金粉丝 · 1250积分          │
│  ████████████░░░ 62%            │
│  距离铂金粉丝还需750积分         │
│                                 │
├─────────────────────────────────┤
│  📊 追星数据                     │
│  ┌─────┬─────┬─────┐           │
│  │ 365 │  3  │  12 │           │
│  │天数 │明星 │活动 │           │
│  └─────┴─────┴─────┘           │
├─────────────────────────────────┤
│  🏅 我的徽章 (8/20)              │
│  [🎂][⭐][📅][📣][🤝][🎉]      │
│  [+12个待解锁]                   │
├─────────────────────────────────┤
│  📋 最近成就                     │
│  ✅ 追星满1年 · 2026-05-01      │
│  ✅ 关注3位明星 · 2026-04-15    │
│  ✅ 使用10次文案 · 2026-04-10   │
├─────────────────────────────────┤
│  [📊 追星报告] [📤 分享成就]     │
└─────────────────────────────────┘
```

---

## 四、技术实现方案

### 4.1 数据库设计

```sql
-- 追星日历事件
CREATE TABLE fan_calendar_events (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    celebrity_id INTEGER NOT NULL,
    title TEXT NOT NULL,
    event_type TEXT NOT NULL,
    event_date TEXT NOT NULL,
    end_date TEXT,
    location TEXT,
    description TEXT,
    reminder_days INTEGER DEFAULT 1,
    is_notified INTEGER DEFAULT 0,
    created_at TEXT DEFAULT (datetime('now','localtime')),
    FOREIGN KEY (celebrity_id) REFERENCES celebrities(id)
);

-- 应援文案模板
CREATE TABLE support_templates (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    category TEXT NOT NULL,
    title TEXT NOT NULL,
    content TEXT NOT NULL,
    celebrity_id INTEGER,
    tags TEXT,
    like_count INTEGER DEFAULT 0,
    use_count INTEGER DEFAULT 0,
    created_at TEXT DEFAULT (datetime('now','localtime')),
    FOREIGN KEY (celebrity_id) REFERENCES celebrities(id)
);

-- 同好圈子
CREATE TABLE fan_circles (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    description TEXT,
    celebrity_id INTEGER,
    circle_type TEXT DEFAULT 'celebrity',
    member_count INTEGER DEFAULT 0,
    cover_url TEXT,
    created_at TEXT DEFAULT (datetime('now','localtime')),
    FOREIGN KEY (celebrity_id) REFERENCES celebrities(id)
);

-- 圈子成员
CREATE TABLE circle_members (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    circle_id INTEGER NOT NULL,
    user_id TEXT NOT NULL,
    role TEXT DEFAULT 'member',
    joined_at TEXT DEFAULT (datetime('now','localtime')),
    FOREIGN KEY (circle_id) REFERENCES fan_circles(id)
);

-- 圈子动态
CREATE TABLE circle_posts (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    circle_id INTEGER NOT NULL,
    user_id TEXT NOT NULL,
    content TEXT NOT NULL,
    images TEXT,
    like_count INTEGER DEFAULT 0,
    comment_count INTEGER DEFAULT 0,
    created_at TEXT DEFAULT (datetime('now','localtime')),
    FOREIGN KEY (circle_id) REFERENCES fan_circles(id)
);

-- 追星成就
CREATE TABLE fan_achievements (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id TEXT NOT NULL,
    achievement_type TEXT NOT NULL,
    achievement_name TEXT NOT NULL,
    description TEXT,
    points INTEGER DEFAULT 0,
    unlocked_at TEXT DEFAULT (datetime('now','localtime'))
);

-- 用户积分
CREATE TABLE user_points (
    user_id TEXT PRIMARY KEY,
    total_points INTEGER DEFAULT 0,
    level TEXT DEFAULT 'bronze',
    updated_at TEXT DEFAULT (datetime('now','localtime'))
);
```

### 4.2 API设计

#### 追星日历API
```
GET    /api/fan/calendar/events        # 获取日历事件
POST   /api/fan/calendar/events        # 创建事件
PUT    /api/fan/calendar/events/:id    # 更新事件
DELETE /api/fan/calendar/events/:id    # 删除事件
GET    /api/fan/calendar/share/:celebrityId  # 生成分享图
```

#### 应援文案API
```
GET    /api/fan/templates              # 获取文案列表
GET    /api/fan/templates/:category    # 按分类获取
POST   /api/fan/templates              # 创建文案
POST   /api/fan/templates/:id/like     # 点赞
POST   /api/fan/templates/:id/use      # 使用（计数+1）
GET    /api/fan/templates/favorites    # 收藏列表
POST   /api/fan/templates/:id/favorite # 收藏/取消
```

#### 同好圈子API
```
GET    /api/fan/circles                # 圈子列表
GET    /api/fan/circles/:id            # 圈子详情
POST   /api/fan/circles                # 创建圈子
POST   /api/fan/circles/:id/join       # 加入圈子
DELETE /api/fan/circles/:id/leave      # 退出圈子
GET    /api/fan/circles/:id/posts      # 圈子动态
POST   /api/fan/circles/:id/posts      # 发布动态
POST   /api/fan/posts/:id/like         # 点赞动态
POST   /api/fan/posts/:id/comment      # 评论
```

#### 追星成就API
```
GET    /api/fan/achievements           # 获取成就列表
GET    /api/fan/achievements/badges    # 获取徽章
GET    /api/fan/achievements/progress  # 获取进度
POST   /api/fan/achievements/check     # 检查并解锁成就
GET    /api/fan/achievements/report    # 生成追星报告
```

### 4.3 iOS端实现计划

#### 新增文件结构
```
Moment/Features/Fan/
├── FanView.swift                 # 追星主页（重构）
├── FanSearchView.swift           # 搜索明星
├── FanCelebrityDetailView.swift  # 明星详情（重构）
├── FanScheduleListView.swift     # 日程列表
├── FanCalendarView.swift         # 追星日历（新增）
├── FanCalendarShareView.swift    # 日历分享（新增）
├── SupportTemplateView.swift     # 应援文案库（新增）
├── FanCircleView.swift           # 同好圈子（新增）
├── FanAchievementView.swift      # 追星成就（新增）
└── FanReportView.swift           # 追星报告（新增）

Moment/Core/Models/
├── FanCalendarEvent.swift        # 日历事件模型
├── SupportTemplate.swift         # 文案模板模型
├── FanCircle.swift               # 圈子模型
├── CirclePost.swift              # 圈子动态模型
├── FanAchievement.swift          # 追星成就模型
└── UserPoints.swift              # 用户积分模型

Moment/Core/Services/
├── FanAPIService.swift           # 追星API服务（扩展）
├── FanCalendarService.swift      # 日历服务
├── SupportTemplateService.swift  # 文案服务
├── FanCircleService.swift        # 圈子服务
└── FanAchievementService.swift   # 成就服务
```

---

## 五、开发排期

### Phase 1：基础优化（1周）
- [ ] 明星主页UI重构
- [ ] 数据看板
- [ ] 快捷操作优化

### Phase 2：追星日历（1周）
- [ ] 日历视图（月/周/列表）
- [ ] 事件管理（CRUD）
- [ ] 提醒功能
- [ ] 日历分享图生成

### Phase 3：应援文案库（1周）
- [ ] 分类体系
- [ ] 文案模板库
- [ ] 收藏/分享功能
- [ ] 智能推荐

### Phase 4：追星成就（1周）
- [ ] 成就体系设计
- [ ] 等级系统
- [ ] 徽章收集
- [ ] 追星报告

### Phase 5：同好圈子（2周）
- [ ] 圈子基础功能
- [ ] 动态发布
- [ ] 社交功能
- [ ] 圈子活动

---

## 六、设计规范

### 6.1 色彩方案
- 主色调：#FF6B35（橙色）- 活力、热情
- 辅助色：#3B82F6（蓝色）- 信任、专业
- 成功色：#22C55E（绿色）
- 警告色：#F59E0B（黄色）
- 错误色：#EF4444（红色）

### 6.2 字体规范
- 标题：20-24px，Semibold
- 副标题：16-18px，Medium
- 正文：14-16px，Regular
- 辅助文字：12-13px，Regular

### 6.3 间距规范
- 页面边距：16px
- 卡片间距：12px
- 元素间距：8px
- 内边距：12-16px

### 6.4 圆角规范
- 大卡片：16px
- 小卡片：12px
- 按钮：8px
- 头像：圆形或12px圆角

---

## 七、核心交互原则

1. **简洁优先**：减少视觉噪音，突出核心信息
2. **一键操作**：常用功能一键直达
3. **即时反馈**：操作后立即给出反馈
4. **流畅动画**：转场动画自然流畅
5. **手势友好**：支持滑动、长按等手势
6. **个性化**：支持自定义主题、布局
