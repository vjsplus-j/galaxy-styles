# 更新日志

所有值得注意的更改都将记录在此文件中。

格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)，
并且本项目遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## [1.0.0] - 2025-11-07

### 🎉 首次发布

完整的星空主题样式库，提供专业的设计系统。

### ✨ 核心功能

**设计令牌（Design Tokens）**
- ✅ `tokens/colors.scss` - 完整的颜色系统
  - 品牌色（主色、辅助色、强调色）
  - 功能色（成功、警告、错误、信息）
  - 中性色（灰度系统）
  - 渐变色（主色渐变、彩虹渐变、星云渐变）
  
- ✅ `tokens/typography.scss` - 字体系统
  - 字体族定义
  - 字体大小（xs ~ 9xl）
  - 字体粗细（100 ~ 900）
  - 行高和字间距
  
- ✅ `tokens/spacing.scss` - 间距系统
  - 基础间距（0 ~ 32）
  - 语义化间距（xs ~ 4xl）
  - 布局间距
  - 网格间距
  
- ✅ `tokens/radius.scss` - 圆角系统
  - 基础圆角（none ~ full）
  - 组件圆角预设
  
- ✅ `tokens/shadows.scss` - 阴影系统
  - 基础阴影（xs ~ 2xl）
  - 玻璃态阴影
  - 发光效果
  - 内阴影
  
- ✅ `tokens/animations.scss` - 动画系统
  - 动画时长（instant ~ slowest）
  - 缓动函数
  - 12+ 关键帧动画

**混入系统（Mixins）**
- ✅ `mixins/glass.scss` - 玻璃态效果
  - 基础玻璃态
  - 玻璃态卡片/按钮/导航栏/对话框
  - 磨砂玻璃
  
- ✅ `mixins/gradient.scss` - 渐变效果
  - 渐变背景
  - 渐变文字
  - 渐变边框
  - 星云渐变
  - 网格图案
  
- ✅ `mixins/responsive.scss` - 响应式系统
  - 6个断点（xs ~ 2xl）
  - 媒体查询混入
  - 设备检测（移动/平板/桌面）
  - 特殊查询（触摸、Retina、暗色模式）
  
- ✅ `mixins/utils.scss` - 工具混入
  - 布局工具（flex-center、absolute-center）
  - 文本工具（省略、禁用选择）
  - 滚动条工具
  - 清除浮动
  - 宽高比
  - 硬件加速
  - 过渡效果

**核心样式**
- ✅ `core/reset.scss` - CSS重置
- ✅ `core/base.scss` - 基础元素样式

**主题系统**
- ✅ `themes/galaxy-dark.scss` - 星空深色主题
  - CSS变量注入
  - 主题类
  - 组件主题

### 📦 导出

- ✅ 编译后的CSS文件
- ✅ SCSS源文件
- ✅ 支持按需导入
- ✅ 支持模块化导入

### 📚 文档

- ✅ 完整的README文档
- ✅ 详细的使用示例
- ✅ API参考

---

**Made with ❤️ by 李飞恒**
