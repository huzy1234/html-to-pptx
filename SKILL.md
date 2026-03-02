---
name: html-to-pptx
description: HTML演示文稿转PowerPoint - 将包含Chart.js图表、FontAwesome图标、CSS渐变的HTML演示文稿转换为可编辑的PPTX文件
user-invocable: true
homepage: https://github.com/hzy/html-to-pptx
---

# HTML 演示文稿 → PowerPoint 转换器

将HTML演示文稿（使用Chart.js图表、FontAwesome图标、CSS渐变）转换为可编辑的PowerPoint (.pptx) 文件。

## 功能特性

- ✅ 支持 Chart.js 图表转换（甜甜圈图、雷达图、极坐标图、条形图等）
- ✅ 支持 FontAwesome 图标保留
- ✅ 支持 CSS 渐变背景
- ✅ 支持多页演示文稿（36+ 页）
- ✅ 16:9 标准宽屏比例
- ✅ 自动复制到下载目录

## 触发方式

### 直接转换本地HTML文件

```
/html-to-pptx /path/to/presentation.html
```

### 自然语言指令

- "把这个HTML文件转成PPT"
- "帮我把演示文稿转换成PowerPoint"
- "HTML转PPT /Users/hzy/Downloads/汇报.html"

## 前置条件

### 1. 依赖安装

确保以下工具已安装：

```bash
# Node.js 依赖（已在全局安装）
npm install -g pptxgenjs playwright sharp

# Python 依赖
pip install markitdown
```

### 2. 系统要求

- macOS / Linux
- Node.js 18+
- Python 3.8+
- Chromium 浏览器（Playwright 自动安装）

## 使用示例

### 示例 1：转换标准HTML演示文稿

**用户输入**：
```
/html-to-pptx /Users/hzy/Downloads/汇报.html
```

**执行流程**：
1. 读取HTML文件
2. 使用Playwright渲染每个slide为PNG图片
3. 保留Chart.js图表渲染
4. 创建36页PPT，每页使用PNG作为背景
5. 复制到下载目录

**输出**：
```
✅ HTML演示文稿已转换为PPT！

📄 源文件：/Users/hzy/Downloads/汇报.html
📊 页数：36 页

📊 PPT 已生成：
📁 文件：~/Downloads/汇报.pptx
📦 大小：4.7 MB

包含的图表：
- Slide 5: 甜甜圈图（政策目标）
- Slide 13: 雷达图（测评维度）
- Slide 20: 极坐标图（区域网络）
- Slide 25: 横向条形图（MDT模式）
```

### 示例 2：自定义输出文件名

**用户输入**：
```
把这个HTML转成PPT，输出文件叫"我的汇报.pptx"
/path/to/presentation.html
```

### 示例 3：转换其他HTML演示文稿

**用户输入**：
```
帮我把这份演示文稿转成PPT
/Users/Documents/培训课件.html
```

## 支持的HTML特性

### 图表类型（通过Chart.js）
- 🥧 甜甜圈图 (Doughnut)
- 🕸️ 雷达图 (Radar)
- 📊 极坐标图 (Polar Area)
- 📈 条形图 (Bar)
- 📉 折线图 (Line)
- 🥧 饼图 (Pie)

### 图标库
- FontAwesome 6.x
- 其他SVG图标

### 背景效果
- CSS 线性渐变
- CSS 径向渐变
- 纯色背景

### 布局
- 16:9 宽屏比例
- 响应式设计
- Flexbox/Grid布局

## 工作原理

### 核心技术方案

1. **Playwright渲染**：使用无头浏览器渲染每个slide为高清PNG
2. **图表保留**：Chart.js图表在渲染时自动保留
3. **PNG转PPT**：每张PNG作为PPT一页的背景图
4. **尺寸标准化**：1280x720像素，适配16:9比例

### 转换流程

```
HTML文件 → Playwright渲染 → PNG序列 → PPTX生成 → 下载目录
```

## 错误处理

### HTML文件不存在
```
❌ 错误：找不到HTML文件

请检查文件路径是否正确：
/path/to/presentation.html

建议：使用绝对路径或拖拽文件到终端
```

### 依赖缺失
```
❌ 错误：缺少必要依赖

请运行以下命令安装：
npm install -g pptxgenjs playwright sharp
pip install markitdown
```

### 渲染超时
```
❌ 错误：页面渲染超时

可能原因：
1. HTML包含大量动态内容
2. Chart.js图表数据过多
3. 网络请求超时

建议：
- 减少图表数据点
- 移除不必要的动画
- 检查HTML语法错误
```

## 输出说明

### 文件位置
- **默认**：`~/Downloads/{原文件名}.pptx`
- **自定义**：可指定输出路径

### 文件兼容性
- PowerPoint 2016+
- WPS Office
- Google Slides（导入）

### 限制
- 当前版本为图片嵌入形式（不可编辑文本）
- 图表为静态图片（非可编辑图表）
- 如需可编辑版本，请使用html2pptx深度转换

## 性能参考

| 页面数 | 预计时间 | 文件大小 |
|--------|----------|----------|
| 10页   | ~30秒   | ~1.5MB   |
| 20页   | ~60秒   | ~3MB     |
| 36页   | ~90秒   | ~5MB     |

## 高级用法

### 批量转换

将多个HTML文件放入一个目录：

```
/html-to-pptx /path/to/html/folder
```

### 指定输出目录

```
/html-to-pptx /path/to/file.html --output /path/to/output.pptx
```

## 相关Skills

- `pptx` - PPTX创建与编辑
- `anything-to-notebooklm` - 多格式转NotebookLM

---

**Skill创建时间**：2026-03-02
**最后更新**：2026-03-02
**版本**：v1.0.0
**作者**：老王
