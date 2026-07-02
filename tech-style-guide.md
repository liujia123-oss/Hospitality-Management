# 科技感前端界面 - 技术栈与设计要素

## 技术栈

| 层级 | 技术 | 加载方式 | 说明 |
|------|------|---------|------|
| UI 框架 | React 18 | CDN (jsDelivr) | UMD 生产版本 |
| 渲染 | ReactDOM 18 | CDN (jsDelivr) | createRoot API |
| 编译器 | Babel Standalone | CDN (jsDelivr) | 浏览器端 JSX 编译 |
| CSS 框架 | Tailwind CSS | Play CDN | 原子化 CSS |
| 图标 | 内联 SVG | 自建 Icon 组件 | 无外部图标库依赖 |
| 字体 | 系统字体栈 | 无需加载 | `-apple-system, BlinkMacSystemFont, 'Segoe UI', 'PingFang SC', 'Microsoft YaHei'` |
| 动画 | 纯 CSS Keyframes | 无需库 | 无 Three.js / GSAP 等重型依赖 |
| 背景特效 | Canvas 2D API | 原生浏览器 | 粒子网络 + 鼠标交互 |

## CDN 地址（国内可访问）

```html
<script src="https://cdn.tailwindcss.com"></script>
<script src="https://cdn.jsdelivr.net/npm/react@18/umd/react.production.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/react-dom@18/umd/react-dom.production.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@babel/standalone/babel.min.js"></script>
```

## 配色方案

| 角色 | 色值 | 用途 |
|------|------|------|
| 背景主色 | `#0a0a14` | 页面底色 |
| 卡片背景 | `rgba(255,255,255,0.025)` | 玻璃态卡片 |
| 导航背景 | `rgba(10,10,20,0.7)` | 玻璃态导航栏 |
| 科技蓝(主强调) | `#00d4ff` | 链接、按钮、高亮 |
| 霓虹紫(辅强调) | `#7c3aed` | 渐变、图表、装饰 |
| 深紫 | `#a855f7` | 渐变辅助 |
| 成功绿 | `#10b981` | 空闲/已预订/正向指标 |
| 警告黄 | `#fbbf24` | 打扫中/待确认 |
| 错误红 | `#ef4444` | 维修中/已取消 |
| 琥珀色 | `#f59e0b` | 中性指标 |
| 标题文字 | `#e8eaed` | 主要文字 |
| 次要文字 | `#9aa0a6` | 描述、标签 |
| 弱化文字 | `#9ca3af` / `#6b7280` | 时间、备注 |
| 边框 | `rgba(255,255,255,0.06)` | 卡片边框 |
| 边框 hover | `rgba(0,212,255,0.25)` | 卡片 hover 边框发光 |

## 核心 CSS 动画

```css
/* 卡片悬浮 */
@keyframes float {
  0%, 100% { transform: translateY(0px); }
  50% { transform: translateY(-8px); }
}

/* 边框发光呼吸 */
@keyframes glow-pulse {
  0%, 100% { box-shadow: 0 0 5px rgba(0,212,255,0.1), 0 0 20px rgba(0,212,255,0.05); }
  50% { box-shadow: 0 0 15px rgba(0,212,255,0.3), 0 0 40px rgba(0,212,255,0.1); }
}

/* 淡入上浮入场 */
@keyframes fade-in-up {
  from { opacity: 0; transform: translateY(24px); }
  to { opacity: 1; transform: translateY(0); }
}

/* 光泽扫过 */
@keyframes shimmer {
  0% { background-position: -200% 0; }
  100% { background-position: 200% 0; }
}

/* 数字弹性缩放 */
@keyframes count-up {
  from { opacity: 0; transform: scale(0.8); }
  to { opacity: 1; transform: scale(1); }
}

/* 左侧滑入 */
@keyframes slide-in-left {
  from { opacity: 0; transform: translateX(-20px); }
  to { opacity: 1; transform: translateX(0); }
}

/* 边框发光动画 */
@keyframes border-glow {
  0%, 100% { border-color: rgba(0,212,255,0.12); }
  50% { border-color: rgba(0,212,255,0.5); }
}
```

## 设计要素清单

### 玻璃态卡片 (Glassmorphism)
```css
.glass-card {
  background: rgba(255, 255, 255, 0.025);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.06);
  border-radius: 16px;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}
.glass-card:hover {
  transform: translateY(-3px);
  border-color: rgba(0, 212, 255, 0.25);
  box-shadow: 0 8px 32px rgba(0, 212, 255, 0.08);
}
```

### 玻璃态导航
```css
.glass-nav {
  background: rgba(10, 10, 20, 0.7);
  backdrop-filter: blur(24px);
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
}
```

### 渐变文字
```css
.text-gradient {
  background: linear-gradient(135deg, #00d4ff 0%, #7c3aed 50%, #a855f7 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
```

### 状态徽章
- `badge-available`: 绿色 - 空闲/已预订
- `badge-occupied`: 青色 - 已入住
- `badge-cleaning`: 黄色 - 打扫中/待确认
- `badge-maintenance`: 红色 - 维修中/已取消

### 粒子网络背景
- Canvas 2D + requestAnimationFrame
- 60个粒子随机漂浮
- 粒子间距 < 130px 时连线（透明度随距离变化）
- 鼠标 150px 范围内粒子被吸引
- 粒子颜色 `rgba(0, 212, 255, 0.5)`
- 连线颜色 `rgba(0, 212, 255, 0.08 * (1 - distance/130))`

### 数据表格样式
```css
.data-table th {
  background: rgba(255, 255, 255, 0.02);
  color: #9aa0a6;
  font-weight: 500;
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}
.data-table td {
  border-bottom: 1px solid rgba(255, 255, 255, 0.04);
}
.data-table tr:hover td {
  background: rgba(0, 212, 255, 0.03);
}
```

### 图表组件
- **MiniChart**: 内联 SVG 折线图 + 渐变填充区域
- **DonutChart**: 内联 SVG 环形图 + 动画 stroke-dashoffset
- **柱状图**: 纯 div + CSS 渐变背景 + hover tooltip
- **进度条**: 渐变色进度条 + shimmer 动画

### 导航链接
- 默认色 `#9aa0a6`
- 悬停/激活色 `#00d4ff`
- 激活态底部 2px 渐变下划线 `linear-gradient(90deg, #00d4ff, #7c3aed)`

### 其他细节
- 自定义滚动条: 4px 宽, 科技蓝半透明
- 页面入场: 各元素错峰淡入上浮 (stagger delay)
- 房态卡: 按状态分色背景 + 边框, hover 微缩放 1.02x
- 筛选按钮: 激活态青色背景 + 边框
- 头像: HSL 色相环分布圆形头像
- 订单号: 等宽字体 + 青色突出
