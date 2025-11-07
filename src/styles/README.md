# GMD WebAdmin 样式库

统一的设计系统和样式管理库，基于星空主题SDK设计。

## 📚 目录结构

```
src/styles/
├── core/                    # 核心基础
│   ├── reset.scss          # CSS重置
│   └── base.scss           # 基础元素样式
├── tokens/                  # 设计令牌
│   ├── colors.scss         # 颜色系统
│   ├── typography.scss     # 字体系统
│   ├── spacing.scss        # 间距系统
│   ├── radius.scss         # 圆角系统
│   ├── shadows.scss        # 阴影系统
│   └── animations.scss     # 动画系统
├── themes/                  # 主题系统
│   └── galaxy-dark.scss    # 星空深色主题
├── mixins/                  # Sass混入
│   ├── glass.scss          # 玻璃态效果
│   ├── gradient.scss       # 渐变效果
│   ├── responsive.scss     # 响应式
│   └── utils.scss          # 工具混入
├── utilities/               # 工具类（待实现）
├── components/              # 组件样式（待实现）
├── variables.scss           # 旧版变量（兼容）
└── index.scss              # 主入口
```

## 🎨 设计令牌（Design Tokens）

### 颜色系统

```scss
@use '@/styles/tokens/colors' as *;

// 品牌色
$color-primary: #42a5f5;
$color-secondary: #4dd0e1;
$color-accent: #5c6bc0;

// 功能色
$color-success: #66bb6a;
$color-warning: #ffa726;
$color-danger: #ef5350;
$color-info: #78909c;

// 文本颜色
$text-primary: #ffffff;
$text-secondary: rgba(255, 255, 255, 0.65);

// 背景颜色
$bg-base: #000000;
$bg-elevated: rgba(255, 255, 255, 0.06);

// 渐变
$gradient-primary: linear-gradient(135deg, #42a5f5 0%, #4dd0e1 100%);
$gradient-rainbow: linear-gradient(...);
```

### 间距系统

```scss
@use '@/styles/tokens/spacing' as *;

// 语义化间距
$spacing-xs: 4px;
$spacing-sm: 8px;
$spacing-md: 16px;
$spacing-lg: 24px;
$spacing-xl: 28px;
```

### 圆角系统

```scss
@use '@/styles/tokens/radius' as *;

$radius-sm: 4px;
$radius-md: 8px;
$radius-lg: 12px;
$radius-card: 12px;
```

### 阴影系统

```scss
@use '@/styles/tokens/shadows' as *;

$shadow-card: 0 4px 20px rgba(0, 0, 0, 0.25);
$shadow-glass: 0 8px 40px rgba(0, 0, 0, 0.35), inset 0 0 0 1px rgba(255, 255, 255, 0.06);
$glow-primary: 0 0 20px rgba(66, 165, 245, 0.4);
```

## 🎭 混入（Mixins）

### 玻璃态效果

```scss
@use '@/styles/mixins/glass' as *;

.my-card {
  @include glass-card; // 玻璃态卡片
}

.my-button {
  @include glass-button; // 玻璃态按钮
}

.my-navbar {
  @include glass-navbar; // 玻璃态导航栏
}
```

### 渐变效果

```scss
@use '@/styles/mixins/gradient' as *;

.title {
  @include gradient-text-primary; // 渐变文字
}

.button {
  @include gradient-primary; // 渐变背景
  @include gradient-animated; // 动画渐变
}

.border {
  @include gradient-border(2px, $gradient-rainbow); // 渐变边框
}

.background {
  @include nebula-gradient; // 星云渐变
  @include grid-pattern; // 网格图案
}
```

### 响应式

```scss
@use '@/styles/mixins/responsive' as *;

.element {
  font-size: 14px;

  @include md-up {
    // ≥768px
    font-size: 16px;
  }

  @include lg-up {
    // ≥1024px
    font-size: 18px;
  }

  @include mobile {
    // <768px
    padding: 12px;
  }

  @include desktop {
    // ≥1024px
    padding: 24px;
  }
}
```

### 工具混入

```scss
@use '@/styles/mixins/utils' as *;

.container {
  @include flex-center; // Flexbox居中
  @include custom-scrollbar; // 自定义滚动条
}

.text {
  @include text-ellipsis; // 单行省略
  @include text-ellipsis-multi(2); // 多行省略
}

.button {
  @include hover-lift; // 悬停上升效果
}
```

## 🌈 主题系统

### 使用CSS变量

```scss
.my-component {
  color: var(--text-primary);
  background: var(--bg-elevated);
  border-color: var(--border-base);
}
```

### 使用主题类

```html
<div class="glass-card">玻璃态卡片</div>
<button class="glass-button">玻璃态按钮</button>
<h1 class="gradient-text">渐变文字</h1>
<button class="gradient-button">渐变按钮</button>
```

## 📱 响应式断点

| 断点名称 | 最小宽度 | 适用场景 |
|---------|---------|---------|
| xs | 480px | 超小屏幕 |
| sm | 640px | 小屏幕 |
| md | 768px | 中等屏幕（平板） |
| lg | 1024px | 大屏幕（桌面） |
| xl | 1280px | 超大屏幕 |
| 2xl | 1536px | 2K屏幕 |

## 🔧 使用示例

### 在Vue组件中使用

```vue
<template>
  <div class="my-page">
    <div class="hero-section">
      <h1 class="title">欢迎使用</h1>
    </div>
  </div>
</template>

<style lang="scss" scoped>
@use '@/styles/tokens/colors' as *;
@use '@/styles/tokens/spacing' as *;
@use '@/styles/mixins/glass' as *;
@use '@/styles/mixins/gradient' as *;
@use '@/styles/mixins/responsive' as *;

.my-page {
  padding: $spacing-lg;

  @include mobile {
    padding: $spacing-md;
  }
}

.hero-section {
  @include glass-card;
  text-align: center;
}

.title {
  @include gradient-text-rainbow;
  font-size: 48px;

  @include mobile {
    font-size: 32px;
  }
}
</style>
```

### 创建自定义组件样式

```scss
// components/my-component.scss
@use '@/styles/tokens/colors' as *;
@use '@/styles/mixins/glass' as *;

.my-component {
  @include glass-medium;
  padding: 20px;
  border-radius: 12px;

  &__header {
    @include gradient-text-primary;
    font-size: 24px;
  }

  &__content {
    color: $text-secondary;
  }
}
```

## 🎨 设计原则

1. **一致性** - 统一的设计令牌确保视觉一致
2. **可维护性** - 模块化架构便于维护
3. **可扩展性** - 易于添加新主题和组件
4. **性能优化** - 按需导入，减少打包体积
5. **响应式** - 移动优先，适配所有设备

## 📖 最佳实践

1. **优先使用设计令牌** - 不要硬编码颜色和尺寸
2. **使用语义化变量** - 如 `$spacing-md` 而非 `16px`
3. **善用混入** - 复用常见样式模式
4. **响应式优先** - 考虑移动端体验
5. **保持简洁** - 避免过度嵌套和复杂选择器

## 🔄 迁移指南

### 从旧版variables.scss迁移

```scss
// 旧版
@use '@/styles/variables.scss' as *;

// 新版
@use '@/styles/tokens/colors' as *;
@use '@/styles/tokens/spacing' as *;
// ... 其他令牌
```

### 变量映射

| 旧版 | 新版 |
|-----|------|
| `$color-galaxy-primary` | `$color-primary` |
| `$spacing-md` | `$spacing-md` (保持一致) |
| `$radius-md` | `$radius-md` (保持一致) |
| `$shadow-glass` | `$shadow-glass` (保持一致) |

## 🚀 未来计划

- [ ] 完善工具类系统
- [ ] 添加组件样式库
- [ ] 支持浅色主题
- [ ] 添加主题切换功能
- [ ] CSS变量动态主题

---

**Made with ❤️ by 李飞恒**
