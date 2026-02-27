# 🚀 部署指南

## 快速部署到 GitHub Pages

### 第1步：创建 GitHub 仓库

1. 登录 GitHub: https://github.com
2. 点击右上角 **+** → **New repository**
3. 仓库名填写：`xiaoshu-status`
4. 选择 **Public**（公开）
5. 点击 **Create repository**

### 第2步：上传代码

```bash
# 进入项目目录
cd ~/.openclaw/workspace/xiaoshu-status

# 初始化 git
git init
git add .
git commit -m "Initial commit: 小帅状态看板"

# 连接远程仓库（替换为你的用户名）
git remote add origin https://github.com/你的用户名/xiaoshu-status.git

# 推送代码
git branch -M main
git push -u origin main
```

**或者手动上传：**
1. 在 GitHub 仓库页面点击 **Add file** → **Upload files**
2. 拖拽所有文件到上传区域
3. 点击 **Commit changes**

### 第3步：启用 GitHub Pages

1. 在仓库页面点击 **Settings**
2. 左侧菜单点击 **Pages**
3. **Source** 选择 **Deploy from a branch**
4. **Branch** 选择 **main** → **/(root)**
5. 点击 **Save**
6. 等待几分钟，访问显示的网址（如 `https://你的用户名.github.io/xiaoshu-status`）

### 第4步：配置自定义域名（可选）

1. 在仓库根目录创建文件 `CNAME`
2. 内容写入你的域名，如：`status.gonglugongshe.com`
3. 提交文件
4. 在你的域名服务商添加 CNAME 记录：
   - 主机记录: `status`
   - 记录值: `你的用户名.github.io`
5. 等待 DNS 生效（通常几分钟到几小时）

---

## 📊 自动更新说明

网站数据每5分钟自动更新一次：
- 通过 GitHub Actions 定时触发
- 自动运行 `update-status.js` 生成最新状态
- 无需手动维护

---

## 🔧 本地预览

```bash
cd xiaoshu-status

# 方式1: Python 简单服务器
python -m http.server 8080
# 访问 http://localhost:8080

# 方式2: Node.js
npx serve .
# 访问 http://localhost:3000
```

---

## 🎨 自定义样式

编辑 `index.html` 中的 CSS 变量：

```css
:root {
    --desert-sand: #E8D5B7;    /* 沙漠黄 */
    --desert-orange: #D4A574;   /* 沙漠橙 */
    --highway-blue: #2C5F7C;    /* 公路蓝 */
    --highway-dark: #1A3A4A;    /* 深蓝 */
    --success-green: #5A9A6E;   /* 成功绿 */
    --warning-orange: #E8A838;  /* 警告橙 */
    --error-red: #C75B5B;       /* 错误红 */
}
```

---

## 📱 截图预览

网站包含以下模块：
- 🟢 实时系统状态指示器
- ⏰ 定时任务列表
- 📊 系统性能指标
- 🛠️ 核心技能展示
- ⏱️ 最后更新时间

---

**部署完成后记得把网址发给我！** 🎉
