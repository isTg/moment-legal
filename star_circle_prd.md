# 追星首页重做 PRD - 星圈动态

## 一、产品定位

将追星首页重构为"星圈动态"，结合抖音沉浸式体验和微信朋友圈社交互动，打造一个追星专属的动态分享社区。

## 二、核心功能

### 2.1 动态发布
- **文字内容**：支持文字描述（如"今天偶遇王源！"）
- **媒体附件**：最多3张图片 或 1个视频
- **关联明星**：可选关联已关注的明星
- **位置信息**：可选添加位置
- **事件类型**：偶遇/演唱会/见面会/日常/其他

### 2.2 信息流展示
- **时间线排列**：按发布时间倒序
- **卡片式设计**：沉浸式媒体展示
- **互动功能**：点赞、评论、分享
- **明星标签**：关联明星显示专属标签

### 2.3 权限控制
| 事件类型 | 可见范围 |
|---------|---------|
| 无关联明星 | 所有人可见 |
| 关联明星 | 仅关注该明星的用户可见 |

### 2.4 UI设计亮点
- **抖音风格**：大图/视频沉浸式展示、滑动交互
- **朋友圈风格**：头像+昵称+时间、九宫格图片、点赞评论
- **追星特色**：明星标签、应援色、专属徽章

## 三、数据模型

### 3.1 Event（动态）
```
- id: Int
- user_id: String
- content: String (文字内容)
- media_type: String (image/video)
- media_urls: String (JSON数组，最多3张图片或1个视频)
- celebrity_id: Int? (关联明星ID)
- location: String?
- event_type: String (encounter/concert/meetup/daily/other)
- like_count: Int
- comment_count: Int
- created_at: DateTime
```

### 3.2 EventLike（点赞）
```
- id: Int
- event_id: Int
- user_id: String
- created_at: DateTime
```

### 3.3 EventComment（评论）
```
- id: Int
- event_id: Int
- user_id: String
- content: String
- created_at: DateTime
```

## 四、API设计

### 4.1 发布动态
```
POST /api/events
Body: {
  "content": "今天偶遇王源！",
  "media_urls": ["url1", "url2"],
  "media_type": "image",
  "celebrity_id": 1,
  "location": "北京三里屯",
  "event_type": "encounter"
}
```

### 4.2 获取动态列表
```
GET /api/events?celebrity_id=&page=1&limit=20
Response: {
  "success": true,
  "data": [...],
  "has_more": true
}
```

### 4.3 点赞/取消点赞
```
POST /api/events/:id/like
DELETE /api/events/:id/like
```

### 4.4 评论
```
POST /api/events/:id/comments
Body: {"content": "太羡慕了！"}
```

## 五、UI设计规范

### 5.1 动态卡片
- 头像 + 昵称 + 时间（顶部）
- 文字内容（可展开/收起）
- 媒体区域（1图大图/2图并排/3图九宫格/视频播放器）
- 明星标签（可选，显示明星头像+名字）
- 互动栏（点赞、评论、分享）

### 5.2 颜色方案
- 主色：追星橙 #FF6B35
- 辅助：应援粉 #FF2D55
- 背景：浅灰 #F5F5F5
- 文字：深灰 #333333

### 5.3 图标资源
- 默认头像：渐变圆形 + 首字母
- 事件类型图标：🎬演唱会 🤝见面会 📍偶遇 📝日常
- 互动图标：❤️点赞 💬评论 📤分享

## 六、开发计划

### Phase 1：数据层（后端）
- [ ] 创建数据库表
- [ ] 实现CRUD API
- [ ] 权限过滤逻辑

### Phase 2：客户端数据层
- [ ] 数据模型
- [ ] API服务层

### Phase 3：UI实现
- [ ] 动态卡片组件
- [ ] 信息流页面
- [ ] 发布页面
- [ ] 评论弹窗

### Phase 4：优化
- [ ] 图片缓存
- [ ] 下拉刷新/上拉加载
- [ ] 动画效果
