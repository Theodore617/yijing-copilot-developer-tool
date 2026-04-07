# 易经开发者助手

一款面向开发者的专业易经预测工具，支持VS Code插件和移动端Web应用。

## 🚀 快速开始

### 移动端访问
直接访问在线版本：[https://your-github-username.github.io/yijing-copilot-developer-tool/](https://your-github-username.github.io/yijing-copilot-developer-tool/)

### VS Code插件安装
1. 下载 `yijing-copilot-developer-tool-0.0.1.vsix`
2. VS Code中按 `Ctrl+Shift+P` → `Extensions: Install from VSIX`
3. 重启VS Code，在侧边栏找到"易经"图标

## 📱 移动端功能

- ✅ 六爻硬币起卦（随机算法）
- ✅ 手动起卦输入
- ✅ 完整64卦古籍解析
- ✅ 决策建议生成
- ✅ 历史记录管理
- ✅ 响应式设计，完美适配手机

## 💻 VS Code插件功能

- 🎯 正统六爻起卦算法
- 📖 完整卦辞爻辞数据库
- 🤖 AI优化决策建议
- ⌨️ 快捷键支持 (Ctrl+Alt+Y/G)
- 📋 结果导出功能
- 📚 历史记录保存

## 🛠️ 本地开发

### 环境要求
- Node.js 16+
- VS Code
- TypeScript

### 安装依赖
```bash
npm install
```

### 编译插件
```bash
npm run compile
```

### 打包插件
```bash
npm install -g vsce
vsce package
```

## 🌐 部署移动端

### 自动部署到GitHub Pages
1. 创建GitHub仓库
2. 推送代码到main分支
3. 启用GitHub Pages（Settings → Pages → Source: GitHub Actions）
4. 访问 `https://your-username.github.io/repository-name/`

### 手动部署
将 `web/` 目录上传到任意Web服务器即可。

## 📊 技术架构

- **前端**: HTML5 + CSS3 + JavaScript (ES6+)
- **数据**: JSON格式64卦古籍数据库
- **算法**: 传统六爻硬币起卦 + 随机模拟
- **部署**: GitHub Pages (CDN加速)

## 🎨 设计特色

- 🌙 暗色主题，完全适配开发者审美
- 📱 响应式布局，手机端完美体验
- 🎯 极简交互，无需复杂操作
- 💫 流畅动画，提升用户体验

## 📚 专业保证

- ✅ 基于正统《周易》古籍
- ✅ 严谨的易学算法逻辑
- ✅ 拒绝娱乐化解读
- ✅ 持续更新维护

## 📄 许可证

MIT License

## 🤝 贡献

欢迎提交Issue和Pull Request！

---

**开发者**: 易经开发者助手团队
**版本**: 0.0.1
**更新日期**: 2026年4月7日