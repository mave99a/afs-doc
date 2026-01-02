# 部署指南

本文档说明如何将 AFS 技术文档部署到各种平台。

## 📦 文档内容

- 20 个 Markdown 文档
- 完整的导航结构
- 代码示例和图表
- 中文撰写

## 🚀 部署选项

### 选项 1: GitHub Pages (推荐)

**步骤**:

1. 创建 GitHub 仓库:
```bash
cd /path/to/workspace
git remote add origin https://github.com/yourusername/afs-docs.git
git push -u origin main
```

2. 启用 GitHub Pages:
   - 进入仓库设置 → Pages
   - Source: Deploy from branch
   - Branch: main / docs
   - 保存

3. 访问:
   - URL: `https://yourusername.github.io/afs-docs/`
   - 首页自动显示 README.md

**优点**:
- 完全免费
- 自动部署
- 支持自定义域名
- Markdown 原生渲染

### 选项 2: GitBook

**步骤**:

1. 注册 GitBook: https://www.gitbook.com

2. 导入方式 A - 连接 Git 仓库:
   - New Space → Import from Git
   - 连接你的 GitHub 仓库
   - 选择 docs/ 目录

3. 导入方式 B - 直接上传:
   - 上传 docs/ 目录
   - GitBook 自动识别 Markdown 结构

**优点**:
- 精美的界面
- 强大的搜索
- 支持协作编辑
- 多语言支持

### 选项 3: Read the Docs

**步骤**:

1. 创建 `.readthedocs.yaml`:
```yaml
version: 2

build:
  os: ubuntu-22.04
  tools:
    python: "3.11"

sphinx:
  configuration: docs/conf.py

formats:
  - pdf
  - epub
```

2. 创建 `docs/conf.py`:
```python
project = 'AFS Technical Documentation'
copyright = '2025'
author = 'AFS Team'

extensions = [
    'myst_parser',
    'sphinx.ext.autodoc',
]

source_suffix = {
    '.md': 'markdown',
}

language = 'zh_CN'
```

3. 连接 GitHub 仓库:
   - https://readthedocs.org
   - Import a Project
   - 选择你的仓库

**优点**:
- 支持多版本
- PDF/EPUB 导出
- 强大的搜索
- 免费托管

### 选项 4: VuePress / VitePress

**步骤**:

1. 安装 VitePress:
```bash
npm install -D vitepress
```

2. 创建 `docs/.vitepress/config.js`:
```javascript
export default {
  title: 'AFS 技术文档',
  description: '面向 GenAI 系统的上下文工程文件系统抽象',
  lang: 'zh-CN',
  
  themeConfig: {
    nav: [
      { text: '概览', link: '/overview' },
      { text: '架构', link: '/architecture' },
      { text: '实现', link: '/implementation' },
      { text: '案例', link: '/use-cases' }
    ],
    
    sidebar: [
      {
        text: '开始',
        items: [
          { text: 'AFS 概览', link: '/overview' }
        ]
      },
      {
        text: '架构设计',
        items: [
          { text: '架构总览', link: '/architecture' },
          { text: '文件系统抽象', link: '/architecture/abstraction' },
          { text: '设计约束', link: '/architecture/constraints' }
        ]
      },
      // ... 其他章节
    ]
  }
}
```

3. 构建和部署:
```bash
npm run docs:build
npm run docs:preview  # 本地预览
```

4. 部署到 Netlify/Vercel:
   - 连接 GitHub 仓库
   - Build command: `npm run docs:build`
   - Publish directory: `docs/.vitepress/dist`

**优点**:
- 现代化界面
- 极快的加载速度
- 支持 Vue 组件
- 主题可定制

### 选项 5: Docusaurus

**步骤**:

1. 创建 Docusaurus 站点:
```bash
npx create-docusaurus@latest website classic
cd website
```

2. 复制文档:
```bash
cp -r /path/to/workspace/docs/* ./docs/
```

3. 配置 `docusaurus.config.js`:
```javascript
module.exports = {
  title: 'AFS 技术文档',
  tagline: '面向 GenAI 系统的上下文工程',
  url: 'https://yourdomain.com',
  baseUrl: '/',
  
  i18n: {
    defaultLocale: 'zh-CN',
    locales: ['zh-CN'],
  },
  
  presets: [
    [
      'classic',
      {
        docs: {
          sidebarPath: require.resolve('./sidebars.js'),
          routeBasePath: '/',
        },
      },
    ],
  ],
};
```

4. 构建:
```bash
npm run build
npm run serve  # 本地预览
```

**优点**:
- Meta 官方支持
- 功能强大
- 文档版本管理
- 博客功能

### 选项 6: 静态 HTML

使用 Pandoc 转换为 HTML:

```bash
# 安装 Pandoc
brew install pandoc  # macOS
apt-get install pandoc  # Linux

# 转换单个文件
pandoc docs/overview.md -o overview.html

# 批量转换
for file in docs/**/*.md; do
  pandoc "$file" -o "${file%.md}.html" \
    --css style.css \
    --toc \
    --standalone
done
```

创建 `style.css`:
```css
body {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  line-height: 1.6;
}

code {
  background: #f4f4f4;
  padding: 2px 6px;
  border-radius: 3px;
}

pre {
  background: #f4f4f4;
  padding: 15px;
  border-radius: 5px;
  overflow-x: auto;
}
```

### 选项 7: PDF 导出

使用 Pandoc 生成 PDF:

```bash
# 单个文件
pandoc docs/overview.md -o afs-overview.pdf \
  --pdf-engine=xelatex \
  -V CJKmainfont="SimSun"

# 合并所有文档
pandoc docs/**/*.md -o afs-complete.pdf \
  --pdf-engine=xelatex \
  -V CJKmainfont="SimSun" \
  --toc \
  --number-sections
```

## 🔧 自定义配置

### 添加搜索功能

使用 Algolia DocSearch (免费):
1. 申请: https://docsearch.algolia.com
2. 配置搜索爬虫
3. 添加搜索组件

### 添加评论系统

使用 Giscus (基于 GitHub Discussions):
```html
<script src="https://giscus.app/client.js"
  data-repo="yourusername/afs-docs"
  data-repo-id="..."
  data-category="General"
  data-mapping="pathname"
  data-reactions-enabled="1"
  data-emit-metadata="0"
  data-input-position="bottom"
  data-theme="light"
  data-lang="zh-CN"
  crossorigin="anonymous"
  async>
</script>
```

### 添加分析

Google Analytics:
```html
<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

## 📱 移动端优化

确保文档在移动设备上良好显示:

1. **响应式设计**: 使用支持响应式的主题
2. **代码块**: 确保代码块可横向滚动
3. **导航**: 使用汉堡菜单
4. **图片**: 使用相对宽度

## 🌐 CDN 加速

使用 CDN 加速访问:

1. **jsDelivr**: 免费 CDN
   ```html
   <link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/yourusername/afs-docs@main/style.css">
   ```

2. **Cloudflare Pages**: 全球 CDN
   - 连接 GitHub 仓库
   - 自动部署
   - 免费 SSL

## ✅ 部署检查清单

- [ ] 所有链接可访问
- [ ] 图片正常显示
- [ ] 代码块语法高亮
- [ ] 移动端显示正常
- [ ] 搜索功能可用
- [ ] 导航菜单完整
- [ ] 页面加载速度快
- [ ] SEO 优化 (title, description)

## 🆘 常见问题

**Q: 中文字体显示异常?**
A: 确保使用支持中文的字体,如 SimSun, Microsoft YaHei 等。

**Q: 代码块没有语法高亮?**
A: 检查是否正确指定了语言标识符 (如 ```javascript)。

**Q: 链接失效?**
A: 确保所有相对路径正确,考虑使用绝对路径。

**Q: 部署后样式丢失?**
A: 检查 CSS 路径,确保正确引用。

## 📞 获取帮助

如有问题,可以:
1. 查看各平台的官方文档
2. 搜索社区讨论
3. 提交 Issue

---

**推荐**: 对于技术文档,推荐使用 **GitHub Pages + VitePress** 组合,部署简单,效果专业。
