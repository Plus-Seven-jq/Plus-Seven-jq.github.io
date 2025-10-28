# GitHub 部署指南

## 部署到 GitHub Pages

### 第一步：创建 GitHub 仓库（重要更新）

1. 访问 [GitHub](https://github.com) 并登录
2. 点击右上角 "+" 按钮，选择 "New repository"
3. 填写仓库信息：
   - Repository name: `Plus-Seven-jq.github.io`（必须按此格式）
   - Description: `智能文件分析平台`
   - 选择 Public（公开）
   - **不要勾选** "Add a README file"（重要）
4. 点击 "Create repository"

### 第二步：初始化本地 Git 仓库

```bash
# 在项目根目录执行以下命令
git init
git add .
git commit -m "Initial commit: 智能文件分析平台"
```

### 第三步：连接到远程仓库

```bash
# 将远程仓库地址替换为你的实际仓库地址
git remote add origin https://github.com/Plus-Seven-jq/Plus-Seven-jq.github.io.git
git branch -M main
git push -u origin main
```

### 第四步：启用 GitHub Pages

1. 进入你的 GitHub 仓库页面
2. 点击 "Settings" 标签
3. 在左侧菜单中找到 "Pages"
4. 在 "Source" 部分选择 "GitHub Actions"
5. 保存设置

### 第五步：验证部署

1. 推送代码后，GitHub Actions 会自动运行
2. 在仓库页面点击 "Actions" 标签查看部署状态
3. 部署完成后，访问：`https://Plus-Seven-jq.github.io`

## 文件说明

- `.github/workflows/deploy.yml` - GitHub Actions 部署配置
- `CNAME` - 自定义域名配置（可选）
- `netlify.toml` - Netlify 部署配置（备用）

## 部署特点

✅ **自动部署** - 每次推送到 main 分支时自动部署  
✅ **HTTPS 支持** - GitHub Pages 提供免费 SSL 证书  
✅ **全球 CDN** - 内容通过全球 CDN 加速  
✅ **自定义域名** - 支持绑定自己的域名  

## 故障排除

如果部署失败，请检查：
- GitHub Actions 日志中的错误信息
- 确保所有文件路径正确
- 验证 `index.html` 文件位于根目录

## 备用方案：Netlify 部署

如果 GitHub Pages 遇到问题，可以使用 Netlify：

1. 将代码推送到 GitHub
2. 登录 [Netlify](https://netlify.com)
3. 选择 "Import from Git"
4. 选择你的仓库
5. 部署设置保持默认即可

Netlify 部署地址：`https://你的项目名.netlify.app`