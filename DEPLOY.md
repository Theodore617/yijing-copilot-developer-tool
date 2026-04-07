# 易经开发者助手 - 部署指南

## 📱 移动端部署步骤

### 方法1：GitHub Pages（推荐）

1. **创建GitHub仓库**
   ```bash
   # 在GitHub上创建新仓库，命名为：yijing-copilot-developer-tool
   ```

2. **推送代码到GitHub**
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/yijing-copilot-developer-tool.git
   git branch -M main
   git push -u origin main
   ```

3. **启用GitHub Pages**
   - 进入仓库 Settings → Pages
   - Source 选择 "GitHub Actions"
   - 保存设置

4. **自动部署**
   - 推送代码后，GitHub Actions 会自动构建并部署
   - 访问地址：`https://YOUR_USERNAME.github.io/yijing-copilot-developer-tool/`

### 方法2：手动部署到其他平台

#### Vercel
1. 连接GitHub仓库
2. 设置构建命令：无（静态文件）
3. 发布目录：`web/`
4. 部署完成获取URL

#### Netlify
1. 拖拽 `web/` 文件夹到Netlify界面
2. 或连接GitHub仓库，设置发布目录为 `web/`
3. 获取自动生成的URL

#### 其他静态托管
- 阿里云OSS
- 腾讯云COS
- 七牛云
- 任何支持静态文件的Web服务器

### 方法3：本地测试

```bash
# 启动本地服务器
cd web/
python -m http.server 8000
# 或使用Node.js
npx http-server -p 8000

# 访问 http://localhost:8000
```

## 🔧 自定义配置

### 修改卦象数据
- 编辑 `web/hexagrams.json`
- 支持添加更多卦象或修改解读

### 自定义样式
- 修改 `web/index.html` 中的 `<style>` 标签
- 支持添加更多主题或响应式设计

### 添加新功能
- 在 `web/index.html` 的 `<script>` 标签中添加JavaScript代码
- 支持扩展AI决策逻辑或添加新算法

## 📊 性能优化

- 所有资源本地加载，无外部依赖
- 响应式设计，适配各种屏幕尺寸
- 本地存储历史记录，无需服务器
- 轻量级代码，快速加载

## 🔒 安全说明

- 纯静态应用，无后端服务
- 数据存储在用户本地浏览器
- 无隐私数据收集
- 支持离线使用

## 🚀 高级部署

### 使用CDN加速
- 将静态文件上传到CDN
- 修改HTML中的资源路径
- 提升全球访问速度

### PWA支持
添加Service Worker实现离线缓存：
```javascript
// 在index.html中添加
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('/sw.js');
}
```

### 多语言支持
- 创建语言文件
- 动态加载不同语言的卦象数据
- 支持国际化界面

---

部署完成后，您将获得一个可以直接在手机浏览器中访问的易经预测工具链接！