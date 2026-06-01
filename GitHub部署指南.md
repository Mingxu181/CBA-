
# GitHub 部署指南

## 目录
1. 准备工作
2. 创建GitHub仓库
3. 初始化Git并推送
4. 启用GitHub Pages
5. 获取公开访问链接
6. 常见问题解决

---

## 1. 准备工作

### 1.1 注册GitHub账号
- 访问 https://github.com/
- 注册一个免费账号
- 验证邮箱

### 1.2 安装Git（如果没有）
- 访问 https://git-scm.com/downloads
- 下载并安装Windows版本
- 安装完成后打开PowerShell，输入 `git --version` 验证

---

## 2. 创建GitHub仓库

### 步骤：
1. 登录GitHub
2. 点击右上角的 **+** 按钮
3. 选择 **New repository**
4. 填写仓库信息：
   - **Repository name**: `CBA舆情分析`（或您喜欢的名称）
   - **Description**: 2026年CBA联赛社交媒体舆情分析
   - **Public/Private**: 选择 **Public**（公开可访问）
   - **Initialize this repository with**: 不要勾选任何选项
5. 点击 **Create repository**

---

## 3. 初始化Git并推送代码

### 3.1 打开PowerShell
在项目文件夹 `c:\Users\Administrator\Desktop\FineBI 链接` 中，按住 **Shift + 右键**，选择「在此处打开PowerShell窗口」

### 3.2 配置Git用户信息（首次使用）
```powershell
git config --global user.name "您的GitHub用户名"
git config --global user.email "您的GitHub邮箱"
```

### 3.3 初始化Git仓库
```powershell
git init
```

### 3.4 添加文件到暂存区
```powershell
git add .
```

### 3.5 提交代码
```powershell
git commit -m "2026年CBA联赛舆情分析项目"
```

### 3.6 关联远程仓库
将下面的 `您的用户名` 替换为您真实的GitHub用户名：
```powershell
git remote add origin https://github.com/您的用户名/CBA舆情分析.git
```

### 3.7 推送到GitHub
```powershell
git branch -M main
git push -u origin main
```

---

## 4. 启用GitHub Pages

### 步骤：
1. 进入您的GitHub仓库页面
2. 点击 **Settings**（设置）
3. 在左侧菜单找到 **Pages**
4. 在 **Build and deployment** 下：
   - **Source**: 选择 `Deploy from a branch`
   - **Branch**: 选择 `main` 分支，文件夹选择 `/ (root)`
5. 点击 **Save**

### 等待部署：
- 通常需要等待 **1-5分钟**
- 刷新页面，会看到绿色提示：`Your site is live at https://...`

---

## 5. 获取公开访问链接

部署成功后，您会得到类似这样的链接：
```
https://您的用户名.github.io/CBA舆情分析/
```

### 主要访问页面：
- 可视化网页：`https://您的用户名.github.io/CBA舆情分析/05_网页.html`
- 或直接访问根目录：`https://您的用户名.github.io/CBA舆情分析/`

---

## 6. 常见问题解决

### 问题1：推送时需要登录
**解决方法**：
- GitHub现在推荐使用 Personal Access Token (PAT)
- 访问：https://github.com/settings/tokens
- 点击 "Generate new token (classic)"
- 勾选 `repo` 权限
- 生成token后，保存好（只显示一次）
- 推送时，用户名输入GitHub账号，密码输入这个token

### 问题2：GitHub Pages显示404
**解决方法**：
- 确认分支选择正确（main）
- 确认文件已推送到仓库
- 等待5-10分钟再试
- 检查文件路径是否正确

### 问题3：不想公开某些文件
**解决方法**：
- 创建 `.gitignore` 文件
- 在里面添加不想提交的文件名
- 例如：
  ```
  *.env
  *.secret
  个人笔记.md
  ```

---

## 7. 快速检查清单

在部署前确认：
- [ ] GitHub账号已注册
- [ ] Git已安装并配置
- [ ] 仓库已创建
- [ ] 代码已推送到main分支
- [ ] GitHub Pages已启用
- [ ] 等待部署完成（1-5分钟）

---

## 8. 项目文件建议

建议的仓库文件结构：
```
CBA舆情分析/
├── 01_原始数据.xlsx
├── 02_处理后数据.xlsx
├── 03_数据分析完整报告.md
├── 04_FineBI仪表板说明.md
├── 05_网页.html
├── 06_PDF导出说明.md
├── GitHub部署指南.md
├── 交付清单.md
└── README.md
```

---

**祝您部署成功！** 🚀
