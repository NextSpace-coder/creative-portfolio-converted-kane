# Creative Portfolio - React Template

A modern and elegant personal portfolio template built with React and Vite, perfect for showcasing creative work, skills, and professional experience.

## 项目类型

**Personal Portfolio** - A creative portfolio website template designed for designers, developers, and creative professionals.

## 主要功能特性

- ✨ **Modern Design** - Clean and professional layout with smooth animations
- 📱 **Fully Responsive** - Works seamlessly across all devices and screen sizes
- 🎭 **Interactive Animations** - Smooth scroll animations and hover effects using Framer Motion
- 🎨 **Portfolio Showcase** - Dedicated sections to display your work and projects
- 📧 **Contact Form** - Built-in contact form for client inquiries
- 💼 **About Section** - Professional introduction and skills showcase
- 📝 **Blog Section** - Space for sharing thoughts and articles
- ⚡ **Fast Loading** - Optimized performance with Vite build tool
- 🌐 **SEO Friendly** - Proper meta tags and semantic HTML structure

## 技术栈

- **前端框架**: React 18+
- **构建工具**: Vite
- **样式方案**: CSS + Bootstrap 5
- **动画**: Framer Motion, React Spring
- **图标**: RemixIcon
- **轮播**: React Slick + Slick Carousel
- **滚动**: React Scroll
- **数据库**: Supabase (预配置)
- **其他依赖**: ESLint, TypeScript types

## 项目结构

```
├── src/
│   ├── components/           # 组件目录
│   │   ├── animations/       # 动画组件
│   │   │   ├── slideUp.jsx   # 上滑动画
│   │   │   └── zoomIn.jsx    # 缩放动画
│   │   ├── sections/         # 页面区块组件
│   │   │   ├── banner.jsx    # 首页横幅
│   │   │   ├── about.jsx     # 关于我们
│   │   │   ├── services.jsx  # 服务介绍
│   │   │   ├── portfolio.jsx # 作品展示
│   │   │   ├── experience.jsx # 工作经验
│   │   │   ├── testimonial.jsx # 客户评价
│   │   │   ├── blogs.jsx     # 博客文章
│   │   │   ├── pricing.jsx   # 价格方案
│   │   │   ├── contact/      # 联系方式
│   │   │   ├── header.jsx    # 页面头部
│   │   │   └── footer.jsx    # 页面底部
│   │   └── ui/               # UI组件
│   │       ├── lightbox.jsx  # 图片灯箱
│   │       ├── progressBar.jsx # 进度条
│   │       └── title.jsx     # 标题组件
│   ├── assets/               # 静态资源
│   │   ├── css/              # 样式文件
│   │   └── images/           # 图片资源
│   ├── utlits/               # 工具函数
│   │   └── fackData/         # 模拟数据
│   ├── integrations/         # 第三方集成
│   │   └── supabase/         # Supabase配置
│   ├── App.jsx               # 根组件
│   └── main.jsx              # 应用入口
├── public/                   # 公共资源
├── index.html                # HTML模板
├── vite.config.js            # Vite配置
└── package.json              # 项目依赖
```

## 页面功能

### 🏠 **首页横幅 (Banner)**
- 个人介绍和职业标签
- 吸引眼球的动画效果
- 专业技能展示

### 👤 **关于我 (About)**
- 个人简介和专业背景
- 技能列表和专长展示
- 社交媒体链接
- 简历下载按钮

### 🛠️ **服务 (Services)**
- 提供的专业服务
- 服务特色和优势
- 图标化展示

### 💼 **作品集 (Portfolio)**
- 项目展示和案例研究
- 图片画廊和详细描述
- 分类筛选功能

### 📈 **经验 (Experience)**
- 工作经历时间轴
- 教育背景展示
- 技能进度条

### 💬 **客户评价 (Testimonials)**
- 客户反馈和推荐
- 轮播展示效果

### 📝 **博客 (Blog)**
- 最新文章展示
- 文章预览和链接

### 💰 **定价 (Pricing)**
- 服务套餐和价格
- 功能对比表格

### 📞 **联系我们 (Contact)**
- 联系表单
- 联系方式信息
- 地理位置展示

## 安装和使用

### 环境要求

- Node.js 16+
- npm 或 pnpm

### 安装步骤

```bash
# 安装依赖
npm install
# 或
pnpm install

# 启动开发服务器
npm run dev
# 或
pnpm run dev

# 构建生产版本
npm run build
# 或
pnpm run build

# 预览构建结果
npm run preview
# 或
pnpm run preview
```

## 配置说明

### Supabase 集成

项目已预配置 Supabase 支持，如需使用请：

1. 在 `.env` 文件中添加环境变量：
```env
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

2. 根据需求修改 `src/integrations/supabase/types.ts` 中的数据库类型定义

### 自定义配置

- **样式定制**: 修改 `src/assets/css/` 中的CSS文件
- **内容更新**: 修改 `src/utlits/fackData/` 中的数据文件
- **组件定制**: 根据需求修改 `src/components/` 中的组件

## 浏览器支持

- Chrome (最新版本)
- Firefox (最新版本)
- Safari (最新版本)
- Edge (最新版本)

## 特色功能

- 🎨 **响应式设计** - 完美适配各种设备
- ⚡ **快速加载** - 优化的资源加载和代码分割
- 🔍 **SEO优化** - 良好的搜索引擎优化
- 🎭 **动画效果** - 丰富的交互动画
- 📱 **移动友好** - 移动端优先设计
- 🛠️ **易于定制** - 模块化的组件结构

## 注意事项

- 确保所有必要的依赖都已正确安装
- 开发时请使用现代浏览器以获得最佳体验
- 生产部署前请测试所有功能
- 定期更新依赖包以确保安全性

## 技术支持

如遇到问题，请检查：
1. Node.js 版本是否满足要求
2. 依赖包是否完全安装
3. 环境变量是否正确配置
4. 浏览器是否支持现代JS特性
