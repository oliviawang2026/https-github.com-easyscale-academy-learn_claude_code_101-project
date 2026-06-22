# Claude Code 基础操作（二）：用 URL 让 AI 读取网页

## 为什么要学这个？

你在网上找到一篇技术文档，想让 AI 帮你解读。传统做法是：复制全文 → 粘贴给 AI → 发现太长了粘贴不完 → 放弃。

**更聪明的做法：直接把链接丢给 AI，让它自己去读。**

Claude Code 可以直接访问网页内容。你只需要提供 URL，它就会帮你"打开"网页、阅读内容、然后回答你的问题。这比复制粘贴高效 10 倍。

---

## 怎么做？超级简单

直接在 Claude Code 输入框中粘贴 URL (例如这个 [https://code.claude.com/docs](https://code.claude.com/docs) )，然后说你想知道什么：

```
请帮我读一下这个页面，告诉我 Claude Code 的主要功能有哪些：
https://code.claude.com/docs
```

就这么简单。AI 会：

1. 访问这个网页
2. 读取页面内容
3. 根据你的问题给出回答

---

## 几种常见的问法

**让 AI 总结页面内容：**

```
读一下 https://code.claude.com/docs
帮我总结这个页面的要点

```

**让 AI 解释某个概念：**

```
https://docs.github.com/en/codespaces/about-codespaces/what-are-codespaces
这个页面讲的 Codespace 是什么意思？用简单的话解释一下

```

**让 AI 找特定信息：**

```
https://code.claude.com/docs
这个页面里有没有提到怎么安装？把安装步骤告诉我

```

---

## 小练习：动手试一试

**目标：** 让 Claude Code 帮你读取 Claude Code 的官方文档

**步骤：**

1. 打开 Claude Code
2. 输入以下内容（直接复制粘贴）：
```
请帮我读一下这个页面：https://code.claude.com/docs 用 3 句话告诉我 Claude Code 是什么

```
3. 按 Enter 发送

**预期结果：** AI 会访问这个官方文档页面，然后用简单的 3 句话告诉你 Claude Code 是什么工具、能做什么。

---

## 注意事项

**能读的网页：**

- 公开的网页（不需要登录的）
- 技术文档、博客文章、新闻页面等

**不能读的网页：**

- 需要登录才能看的页面（比如你的 Gmail 邮箱）
- 付费内容、会员专属内容
- 某些有访问限制的网站

如果 AI 说"无法访问这个页面"，通常就是遇到了上述限制。这时候你需要手动复制页面内容给 AI。

---

## 小结

- **直接粘贴 URL** 就能让 AI 读取网页内容
- 可以让 AI 总结、解释、或查找页面中的特定信息
- 比复制粘贴全文高效得多

下一篇，我们学习如何让 AI 读取截图。