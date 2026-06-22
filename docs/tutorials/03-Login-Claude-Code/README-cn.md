# Claude Code 登录指南：登录你的 AI 编程助手

## 📋 本节目标

- 理解 Claude Code 的两种登录方式（本地 vs 远程）
- 掌握在 GitHub Codespaces 等云端环境中登录 Claude Code
- 初步了解 OAuth 授权的基本概念

## 🎯 为什么要学这个？

想象一下：你有一个超级厉害的编程助手，它能帮你写代码、debug、重构项目。但问题是——你怎么证明"你是你"，让它知道你有权使用它？

这就是登录要解决的问题。

Claude Code 作为目前最强大的 AI 编程工具之一，它的登录方式设计得非常灵活：无论你是在自己的电脑上，还是在云端服务器上，甚至在一个只有命令行、没有图形界面的环境里，你都能成功登录并使用它。

今天我们要学的，就是如何在各种环境下顺利"接通"你的 Claude Code。

## 📝 前置知识提示

本教程假设：

- 你已经安装好了 Claude Code（在 Terminal 中输入 `` claude `` 命令不会报错）
- 你拥有一个 Claude 付费订阅账号（Pro、Max、Team 或 Enterprise）
- 你知道如何打开 Terminal（终端/命令行）

---

## 📖 登录流程详解

### 第一步：启动 Claude Code 并选择主题

在 Terminal 中输入 `` claude `` 并按回车，你会看到一个有趣的欢迎画面——一个像素风格的 Claude Logo（一个橙色的小机器人和灰色的云朵图案），以及 "Let's get started." 的提示语。

![01-claude-code-basic.png](img/03-Login-Claude-Code/03-Login-Claude-Code-1.png)
首先，Claude Code 会让你选择界面主题。你会看到一个红色边框高亮的选择菜单：

```
Choose the text style that looks best with your terminal
To change this later, run /theme

```

选项包括：

1. Dark mode ✓（深色模式，默认选中）
2. Light mode（浅色模式）
3. Dark mode (colorblind-friendly)（深色模式，色盲友好）
4. Light mode (colorblind-friendly)（浅色模式，色盲友好）
5. Dark mode (ANSI colors only)
6. Light mode (ANSI colors only)

用上下方向键选择你喜欢的主题，然后按回车确认。大多数人选择默认的 Dark mode 就好。

### 第二步：选择登录方式

主题选好后，你会看到登录方式的选择界面：

```
Claude Code can be used with your Claude subscription or billed based on API usage through your Console account.

Select login method:
> 1. Claude account with subscription · Pro, Max, Team, or Enterprise
  2. Anthropic Console account · API usage billing

```

![02-claude-code-basic.png](img/03-Login-Claude-Code/03-Login-Claude-Code-2.png)
这里有两个选项：

**选项 1：Claude account with subscription** 这是给按月订阅 Claude Pro/Max/Team/Enterprise 的用户用的。如果你每个月给 Claude 付订阅费，选这个。

**选项 2：Anthropic Console account** 这是给开发者用的，按 API 调用量计费。如果你是通过 Anthropic 开发者平台付费的，选这个。

**绝大多数学员应该选择选项 1**，用方向键选中后按回车。

---

### 第三步：完成授权（这里有两种情况！）

选择登录方式后，接下来的流程会因为你所在的环境不同而有所区别。

#### 情况 A：在本地电脑上（最简单）

如果你是在自己的 Mac 或 Windows 电脑上运行 Claude Code，系统通常会**自动打开浏览器**，跳转到一个授权页面。

页面上会显示：

```
Claude Code would like to connect to your Claude chat account

YOUR ACCOUNT WILL BE USED TO:
✓ Access your Anthropic profile information
✓ Contribute to your Claude subscription usage
✓ Access your Claude Code sessions

```

![03-claude-code-basic.png](img/03-Login-Claude-Code/03-Login-Claude-Code-3.png)
页面底部会显示你当前登录的账号（比如 [xxx@easyscalecloud.com](mailto:xxx@easyscalecloud.com)），确认无误后，点击那个白色的 **Authorize** 按钮即可。

点击后，浏览器会自动跳转，Terminal 中的 Claude Code 也会自动完成登录。搞定！

#### 情况 B：在 GitHub Codespaces 或远程服务器上（需要手动操作）

这是更常见的学习场景。为什么呢？因为：

- 我们不想"污染"自己的电脑环境
- Codespaces 是个沙盒，搞乱了也没关系
- 很多时候你需要在没有图形界面的服务器上工作

**问题来了**：Codespaces 里虽然有 Terminal，但它并没有真正的浏览器。当 Claude Code 试图打开授权页面时，它会让你本地电脑的浏览器打开一个 `` localhost:xxxxx `` 的地址——但这个地址指向的是你的本地电脑，而不是 Codespaces！

所以你可能会看到这样的错误页面：

```
This site can't be reached
localhost refused to connect.
ERR_CONNECTION_REFUSED

```

![04-claude-code-basic.png](img/03-Login-Claude-Code/03-Login-Claude-Code-4.png)
**别慌！Claude Code 的设计者早就想到了这个问题。**

当 Claude Code 检测到浏览器可能无法正常工作时，它会在 Terminal 中显示一个备用方案。你会看到类似这样的界面：

```
Browser didn't open? Use the url below to sign in (c to copy)

https://claude.ai/oauth/authorize?code=true&client_id=...（一长串 URL）

Paste code here if prompted >

```

![05-claude-code-basic.png](img/03-Login-Claude-Code/03-Login-Claude-Code-5.png)
**注意**：如果你在 VS Code 中使用 Codespaces，可能会先弹出一个对话框问你 "Do you want Code to open the external website?"。这个弹窗显示的是 Local Auth 的 URL，我们不需要它。点击 **Cancel** 关掉这个弹窗。

真正要用的是 Terminal 背景中显示的那个 URL（在 "Browser didn't open?" 提示下方）。

### 第四步：手动完成远程授权

1. **复制 URL**：在 Terminal 中，选中那个长长的 `` https://claude.ai/oauth/authorize?... `` URL，复制它
2. **在任意浏览器中打开**：可以是你本地电脑的 Chrome、Safari，甚至手机浏览器都行
3. **点击 Authorize**：和情况 A 一样，确认账号无误后点击授权
4. **获取 Authentication Code**：授权成功后，页面会显示：
```
Authentication Code
Paste this into Claude Code:

17R7uq...mpRdaE（一串验证码）

Copy Code

```
5. ![06-claude-code-basic.png](img/03-Login-Claude-Code/03-Login-Claude-Code-6.png)
点击 **Copy Code** 复制这串验证码
6. **粘贴到 Claude Code**：回到 Terminal，在 `` Paste code here if prompted > `` 后面粘贴刚才复制的验证码，然后按回车

![07-claude-code-basic.png](img/03-Login-Claude-Code/03-Login-Claude-Code-7.png)

6. **看到登录成功提示**：验证码正确后，你会看到：
```
Logged in as your-email@example.com
Login successful. Press Enter to continue...

```
![08-claude-code-basic.png](img/03-Login-Claude-Code/03-Login-Claude-Code-8.png)
按下回车键继续。

### 第五步：进入 Claude Code 主界面

登录成功后，你会看到一个全新的界面：

- 顶部显示 "Claude Code v2.1.12"（版本号可能不同）
- 左侧有个可爱的像素风 Claude 小头像
- 显示 "Welcome back [你的名字]!"
- 右侧有 "Tips for getting started" 提示区和 "Recent activity" 活动记录
- 底部是一个输入框，前面有个 `` > `` 符号，这就是你和 Claude Code 对话的地方

### 第六步：验证 AI 是否正常工作

现在来测试一下你的 AI 助手是否已经就绪。在底部的输入框中输入：

```
who are you?

```

按回车后，Claude Code 会回复类似这样的内容：

```
I'm Claude Code, Anthropic's official CLI tool for Claude. I help you with software engineering tasks like:

- Writing and debugging code
- Exploring and understanding codebases
- Adding new features and fixing bugs
- Running tests and builds
- Managing git operations
- And more

I'm integrated with your editor and can use tools to read files, run commands, search code, and execute specialized agents for complex tasks.

Is there something specific you'd like help with?

```

![09-claude-code-basic.png](img/03-Login-Claude-Code/03-Login-Claude-Code-9.png)
看到这个回复，说明你的 AI 编程助手已经成功上线了！**恭喜你，可以开始用上最强 Agent 了！**

---

## 🔑 简单理解：OAuth 是什么？

你可能好奇：为什么登录这么"麻烦"？为什么不能直接输入用户名密码？

这里涉及到一个叫 **OAuth** 的安全机制。用一个生活化的比喻来解释：

想象你住在一个高档小区（你的 Claude 订阅账号）。现在有一个外卖员（Claude Code）要给你送餐。

- **传统方式**：你把家门钥匙复印一把给外卖员。危险！万一钥匙丢了呢？
- **OAuth 方式**：外卖员到小区门口，保安（Claude 授权系统）打电话问你"有个叫 Claude Code 的要进来送餐，你同意吗？"你说"同意"，保安就给他开门，但不给他钥匙。

OAuth 的好处是：

- Claude Code 永远不会知道你的密码
- 你可以随时撤销授权
- 即使 Claude Code 有漏洞，你的账号也是安全的

你平时用"微信登录"、"Google 账号登录"各种 App，背后都是这个原理。今天可能是你第一次亲手"走"一遍这个流程，但这个概念会陪伴你整个技术生涯。

---

## 💡 小贴士

**如果你有多个 Claude 账号**，或者想切换账号登录，可以在 Claude Code 中输入：

```
/login

```

这会重新触发登录流程，让你选择不同的账号。

**如果你想更换主题**，可以输入：

```
/theme

```

---

## 👨‍🏫 导师寄语：为什么 Claude Code 的登录设计值得学习

你可能觉得，登录不就是登录吗？有什么值得多说的？

让我告诉你为什么这个看似简单的流程背后，藏着很深的产品设计智慧。

### "无浏览器也能工作"的设计哲学

Claude Code 的登录流程支持三种场景：

1. 本地电脑（自动打开浏览器）
2. 有浏览器但无法跳转回来（提供 authentication code）
3. 完全没有浏览器（复制 URL 到任何设备完成授权）

这种设计叫做**优雅降级（Graceful Degradation）**：在最理想的环境下提供最流畅的体验，但在条件不足时，仍然能完成核心功能。

这不仅是技术问题，更是产品思维。好的工具不会因为环境不完美就"罢工"，而是找到替代方案让用户完成任务。

### 命令行工具的力量

很多人第一次看到 Claude Code 会问："为什么不做成一个漂亮的 App？"

答案是：**命令行是最通用的界面**。

无论是你的 MacBook、公司的 Linux 服务器、云端的 Codespaces、还是树莓派上的 Ubuntu——只要有 Terminal，Claude Code 就能运行。这种"去中心化"的设计，让最强大的 AI 工具能够到达任何一个角落。

当你未来需要在生产服务器上调试代码、在 Docker 容器中排查问题、在 CI/CD 流水线中自动化任务时，你会感谢 Claude Code 选择了命令行。

### 这可能是你与 OAuth 的第一次"亲密接触"

今天你亲手完成了一次完整的 OAuth 授权流程。这个经历比看十篇文章都有价值。

因为你不再是"听说过 OAuth"，而是"用过 OAuth"。当你未来开发自己的应用、需要接入第三方登录时，你会想起今天的经历：啊，原来那个"用 Google 登录"的按钮背后，就是这个流程。

**恭喜你成功连接了当前最强大的 AI 编程助手！**

接下来，就是用它来创造价值的时候了。

---

## ✅ 完成检查清单

- [ ] 成功在 Terminal 中运行 `` claude `` 命令，看到欢迎界面
- [ ] 选择了适合自己的主题（Dark mode / Light mode）
- [ ] 选择了正确的登录方式（Subscription 用户选第一个）
- [ ] 成功完成授权（无论是自动跳转还是手动粘贴验证码）
- [ ] 看到 "Login successful" 提示并按回车进入主界面
- [ ] 看到 "Welcome back [你的名字]!" 欢迎信息
- [ ] 在 Claude Code 中输入 `` who are you? `` 并收到完整的自我介绍回复

## 💡 关键要点总结

1. **两种登录方式**：Subscription（按月订阅）和 API（按量计费），大多数人选前者
2. **本地 vs 远程**：本地电脑会自动打开浏览器；Codespaces 等环境需要手动复制 URL 和验证码
3. **OAuth 的本质**：让 Claude Code 获得访问你账号的权限，但不需要知道你的密码
4. **切换账号**：随时可以用 `` /login `` 命令重新登录
5. **命令行的优势**：在任何有 Terminal 的环境都能使用 Claude Code