# Git 提交规范

## 📝 提交信息格式

```
<type>(<scope>): <subject>

<body>

<footer>
```

### 示例
```
feat(auth): 添加用户登录功能

- 实现邮箱密码登录
- 添加记住密码功能
- 集成第三方登录

Closes #123
```

---

## 🎯 Type 类型

| Type | 说明 | 示例 |
|------|------|------|
| `feat` | 新功能 | feat: 添加用户注册 |
| `fix` | 修复bug | fix: 修复登录失败问题 |
| `docs` | 文档 | docs: 更新README |
| `style` | 格式 | style: 代码格式化 |
| `refactor` | 重构 | refactor: 优化组件结构 |
| `perf` | 性能 | perf: 优化列表渲染 |
| `test` | 测试 | test: 添加单元测试 |
| `chore` | 构建/工具 | chore: 更新依赖 |
| `revert` | 回滚 | revert: 撤销上次提交 |

---

## 📌 Scope 范围

Scope 说明影响的模块/组件：
```
feat(auth): 添加登录功能
feat(ui): 更新按钮样式
feat(api): 新增用户接口
fix(db): 修复数据库连接
```

**常用 Scope**：
- `auth` - 认证授权
- `ui` - 用户界面
- `api` - API接口
- `db` - 数据库
- `config` - 配置
- `deps` - 依赖

---

## ✍️ Subject 主题

- **简短**：不超过 50 字符
- **使用中文**（团队约定）
- **不要句号**：结尾不加标点
- **动词开头**：添加、修复、更新、删除

```
✅ 好：feat: 添加用户头像上传
❌ 差：feat: 添加了一个上传用户头像的功能。
```

---

## 📄 Body 正文

**详细描述**本次提交的内容：
```
添加了以下功能：
1. 支持拖拽上传
2. 图片裁剪
3. 进度显示

相关 issue: #123
```

**何时使用 Body**：
- 复杂功能
- 重大修改
- 需要说明原因

---

## 🏷️ Footer 页脚

**引用 Issue**：
```
Closes #123
Fixes #456
Refs #789
```

**关联 PR**：
```
Pull request: #99
```

**BREAKING CHANGE**（破坏性变更）：
```
BREAKING CHANGE: API 接口参数变更
```

---

## 🎯 实际示例

### 功能开发
```bash
git commit -m "feat(user): 添加个人中心页面"
```

### Bug 修复
```bash
git commit -m "fix(login): 修复Token过期处理"
```

### 文档更新
```bash
git commit -m "docs(readme): 更新安装说明"
```

### 重构
```bash
git commit -m "refactor(api): 简化错误处理逻辑"
```

### 性能优化
```bash
git commit -m "perf(list): 使用虚拟滚动优化长列表"
```

---

## 📋 常用命令

### 提交
```bash
# 普通提交
git commit -m "feat: 添加新功能"

# 多行提交
git commit -m "feat: 添加用户登录

- 邮箱密码登录
- 第三方登录
- 记住密码

Closes #123"

# 修改最后一次提交
git commit --amend -m "fix: 修复登录问题"
```

### 查看
```bash
# 查看提交历史
git log --oneline

# 查看最近3次
git log -3

# 查看某次提交详情
git show <commit-hash>
```

### 撤销
```bash
# 撤销最后一次提交（保留修改）
git reset --soft HEAD~1

# 撤销最后一次提交（丢弃修改）
git reset --hard HEAD~1

# 撤销指定提交
git revert <commit-hash>
```

---

## ⚠️ 注意事项

### 提交前检查
- [ ] 代码已测试
- [ ] 移除调试代码
- [ ] 更新相关文档
- [ ] 格式化代码

### 不要提交
- ❌ node_modules/
- ❌ .DS_Store
- ❌ dist/
- ❌ 环境变量文件
- ❌ 敏感信息

### .gitignore 示例
```
# 依赖
node_modules/
package-lock.json

# 构建产物
dist/
build/

# 环境变量
.env
.env.local

# 编辑器
.vscode/
.idea/

# 系统文件
.DS_Store
Thumbs.db
```

---

## 🔧 自动化工具

### Commitizen（交互式提交）
```bash
# 安装
npm install -g commitizen

# 使用
git add .
git cz
```

### Husky + Commitlint（强制规范）
```bash
# 安装
npm install -D husky commitlint

# 配置
npx husky-init
```

---

## 📚 延伸阅读

- [约定式提交](https://www.conventionalcommits.org/)
- [Angular 提交规范](https://github.com/angular/angular/blob/master/CONTRIBUTING.md#commit)

---

**创建日期**：2025-02-04
**适用范围**：所有使用 Git 的项目
