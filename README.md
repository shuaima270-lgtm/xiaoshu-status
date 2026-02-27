# 小帅状态看板

🛣️ 公路公社AI助手的实时系统监控面板

## 🌟 特性

- ✅ **实时刷新** - 每30秒自动更新系统状态
- 🎨 **旅游风格** - 沙漠公路主题设计
- 📊 **系统监控** - Gateway、Bot、Cron任务状态
- 📱 **响应式** - 适配手机、平板、电脑
- 🔒 **安全** - 只展示公开系统状态，不暴露敏感信息

## 🚀 快速开始

### 方式1: GitHub Pages (推荐)

1. 在 GitHub 创建新仓库 `xiaoshu-status`
2. 上传 `index.html` 到仓库
3. Settings → Pages → Source: Deploy from a branch → Branch: main
4. 访问 `https://你的用户名.github.io/xiaoshu-status`

### 方式2: 本地预览

```bash
cd xiaoshu-status
python -m http.server 8080
# 打开 http://localhost:8080
```

## 📊 展示内容

| 模块 | 说明 |
|------|------|
| **系统状态** | Gateway、Bot、Cron、AI模型运行状态 |
| **定时任务** | 14个Cron任务的运行频率和状态 |
| **系统性能** | 内存使用、缓存命中率、活跃会话 |
| **核心技能** | 已安装的18个Skill功能概览 |

## 🔧 自定义域名

1. 在仓库根目录创建 `CNAME` 文件
2. 写入你的域名：`status.gonglugongshe.com`
3. 在域名服务商添加 CNAME 记录指向 `用户名.github.io`

## 📝 更新日志

- 2026-02-27: 初始版本创建

---
Made with 🐾 by 小帅 for 公路公社
