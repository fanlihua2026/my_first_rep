---
status: 项目正文
datetime: 2026-05-27 16:30 +08:00
source: "[[Git GitHub Cursor 完整设置与日常使用手册]]"
tags:
  - knowledge-base
  - git
  - github
  - cursor
  - devops
---

# 第 1 步：Git + GitHub + Cursor 完整设置与日常使用手册

> 适用场景：在 macOS 上，用 Cursor 完成代码修改，并通过一句话「帮我提交并推送」同步到 GitHub。  
> 在「个人知识库 0 到 1 搭建项目」中，本手册属于第 1 步基础设施建设。  
> 目标：先让本地知识库、项目文件和后续搭建过程具备版本管理与远程同步能力，无需每次打开 GitHub Desktop。

---

## 零、在个人知识库搭建中的位置

个人知识库不是只靠 Obsidian 文件夹就能长期稳定运转，还需要一套基础设施来保证内容可以被记录、版本化、回滚和同步。

本手册解决的是第一层问题：把 Cursor、Git、本地项目和 GitHub 远程仓库打通。完成后，后续无论是整理知识库目录、沉淀项目手册、记录规则文档，还是给别人复用搭建流程，都可以通过 `commit + push` 留下清晰版本。

后续阶段会继续补充：

1. 知识库目录结构：Inbox、Projects、Wiki、Raw Source、Schema 等目录如何分工。
2. 碎片输入流程：临时想法如何进入 Inbox，什么时候升格为卡片或项目。
3. 项目化沉淀流程：可复用内容如何形成 README、手册、变更记录和素材目录。
4. 维护流程：如何定期清理、重构链接、记录版本变化。

---

## 一、最终效果

设置完成后，你可以：

1. 在 Cursor 里正常改代码、新建文件
2. 对 AI 说：**「帮我提交并推送」**
3. AI 自动完成：
   - `git add`（只添加你改动的文件）
   - `git commit`
   - `git push` 到 GitHub

GitHub 网页上会实时看到最新代码。

---

## 二、整体架构（先理解再操作）

| 组件 | 作用 |
|------|------|
| **Git** | 本地版本管理（提交历史、分支） |
| **GitHub 远程仓库** | 云端备份与协作 |
| **GitHub CLI (`gh`)** | 命令行登录 GitHub，解决推送认证 |
| **Cursor** | 写代码 + AI 代你执行 commit / push |

**不需要** GitHub Desktop 参与日常推送（仅可作为图形界面备选）。

---

## 三、一次性设置流程

### 步骤 1：在 GitHub 上创建空仓库

1. 登录 [GitHub](https://github.com)
2. 点击 **New repository**
3. 填写仓库名，例如：`my_first_rep`
4. 选择 Public 或 Private
5. **不要**勾选 “Add a README file”（保持空仓库）
6. 创建后记下仓库地址，例如：  
   `https://github.com/你的用户名/my_first_rep`

---

### 步骤 2：本地初始化 Git 项目

在 Terminal 中进入你的项目文件夹，例如：

```bash
cd /Users/你的用户名/Desktop/git
git init
```

默认分支一般为 `main`。

---

### 步骤 3：创建首次提交内容

至少放一个文件，例如 `README.md`：

```markdown
# my_first_rep

My first GitHub repository.
```

然后提交：

```bash
git add README.md
git commit -m "Initial commit."
```

> 若提示需要配置用户名邮箱，可临时指定（不修改全局配置）：  
> `git -c user.name="你的GitHub用户名" -c user.email="你的用户名@users.noreply.github.com" commit -m "Initial commit."`

---

### 步骤 4：关联远程仓库

```bash
git remote add origin https://github.com/你的用户名/my_first_rep.git
```

检查：

```bash
git remote -v
```

应显示 `origin` 指向你的 GitHub 仓库。

---

### 步骤 5：安装 GitHub CLI（`gh`）— 推荐方式

#### 方式 A：官方安装包（无 Homebrew 时推荐）

1. 打开 [GitHub CLI 下载页](https://cli.github.com/)
2. 下载 macOS 版本（如 `GH_2.x.x_macOS_amd64` 压缩包）
3. 解压后找到 `bin/gh` 文件
4. 将 `gh` 放到系统路径（只需做一次）：

```bash
sudo mkdir -p /usr/local/bin
sudo cp ~/Downloads/GH_2.92.0_macOS_amd64/bin/gh /usr/local/bin/gh
```

> 若你把整个 `bin` 文件夹移到了 `/usr/local`，实际路径可能是 `/usr/local/bin/bin/gh`，需修正为 `/usr/local/bin/gh`：  
> `sudo mv /usr/local/bin/bin/gh /usr/local/bin/gh`

5. 验证安装：

```bash
gh --version
```

应显示版本号，例如：`gh version 2.92.0`。

#### 方式 B：Homebrew（若已安装 brew）

```bash
brew install gh
```

---

### 步骤 6：登录 GitHub（关键一步）

在 Terminal 执行：

```bash
gh auth login
```

建议选项：

| 提示 | 选择 |
|------|------|
| Account | **GitHub.com** |
| Protocol | **HTTPS** |
| Authenticate Git with GitHub credentials? | **Yes** |
| How to authenticate | **Login with a web browser** |

流程说明：

1. Terminal 会显示 **8 位一次性验证码**（格式如 `XXXX-XXXX`）
2. 浏览器打开 GitHub 设备登录页
3. 在网页输入该验证码并授权
4. **回到 Terminal 按回车**，直到看到 `Logged in as 你的用户名`

验证登录：

```bash
gh auth status
```

应显示已登录 `github.com`。

---

### 步骤 7：首次推送到 GitHub

```bash
git push -u origin main
```

成功后，打开 GitHub 仓库页面应能看到 `README.md` 和提交记录。

> **备选**：若命令行推送因认证失败，可临时用 GitHub Desktop 点一次 **Push origin** 完成首次推送；完成 `gh auth login` 后，日常即可不再使用 Desktop。

---

## 四、日常使用（设置完成以后）

### 你对 Cursor 说

- 「帮我提交并推送」
- 「commit and push」
- 「把当前改动同步到 GitHub」

### AI 会自动执行

1. 检查 `git status`，确认有哪些改动
2. 只添加有意义的文件（**不上传** `.DS_Store` 等系统垃圾文件）
3. `git commit`（附简短说明）
4. `git push origin main`（通过 `gh` 已配置的认证）

### 你在 GitHub 上验证

刷新仓库页面，确认新文件或修改已出现。

---

## 五、推荐工作流

```
在 Cursor 里改代码
    ↓
确认改动无误
    ↓
对 AI 说：「帮我提交并推送」
    ↓
AI 执行 commit + push
    ↓
你在 GitHub 网页刷新确认
```

---

## 六、常见问题排查

### 1. `fatal: could not read Username for 'https://github.com'`

**原因**：未登录 GitHub CLI，或登录未完成。  
**解决**：重新执行 `gh auth login`，浏览器授权后**务必回到 Terminal 按回车**。

### 2. `gh: command not found`

**原因**：`gh` 未安装或未加入 PATH。  
**解决**：确认 `/usr/local/bin/gh` 存在，或重新按「步骤 5」安装。

### 3. GitHub Desktop 显示 `No local changes`，但有 `Publish branch`

**含义**：本地已有提交，但还没推到 GitHub。  
**解决**：点 **Publish branch** 或 **Push origin**（仅首次或 Desktop 用户需要）。

### 4. 网页显示文件时间是几十分钟前，不是「刚刚」

**正常现象**：GitHub 显示的是 **commit 创建时间**，不一定等于你点击 push 的时间。

### 5. `.DS_Store` 要不要提交？

**不要**。这是 macOS 自动生成的隐藏文件，提交无意义。日常推送时会自动忽略。

---

## 七、给别人的快速检查清单

帮他人配置时，按顺序打勾：

- [ ] GitHub 上已创建空仓库
- [ ] 本地 `git init` 完成
- [ ] 至少有一个文件并已 `git commit`
- [ ] `git remote add origin` 已指向正确仓库
- [ ] `gh` 已安装且 `gh --version` 正常
- [ ] `gh auth login` 完成且 `gh auth status` 显示已登录
- [ ] `git push -u origin main` 成功
- [ ] GitHub 网页能看到代码
- [ ] 在 Cursor 中测试一句「帮我提交并推送」

---

## 八、本仓库参考信息（示例）

| 项目 | 值 |
|------|-----|
| 本地路径 | `/Users/lihuafan/Desktop/git` |
| GitHub 仓库 | https://github.com/fanlihua2026/my_first_rep |
| 默认分支 | `main` |
| 远程地址 | `https://github.com/fanlihua2026/my_first_rep.git` |

---

## 九、相关链接

- [GitHub CLI 官网](https://cli.github.com/)
- [GitHub 新建仓库](https://github.com/new)
- [GitHub 设备登录（浏览器授权）](https://github.com/login/device)
- [Homebrew 官网](https://brew.sh/)（可选）

---

## 关联

- 所属项目：[[README]]（个人知识库 0 到 1 搭建项目）
- 实践环境：本地 git 项目 `GITHUB_CURSOR_操作手册.md`
- 知识库工作流：[[Obsidian AI知识库落地实践]]
- 混合架构：[[WORKFLOW]]（Obsidian + Cursor）

## 个人思考与追问

- 是否要把 `.DS_Store` 写入全局 `.gitignore`，避免每次都被 `git status` 提示？
- 多人协作时，是否改用 SSH 协议会更稳定？

---

*文档版本：2026-05-26 · 基于 fanlihua2026 / my_first_rep 实际配置流程整理*
