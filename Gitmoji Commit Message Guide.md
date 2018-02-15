# Gitmoji Commit Message 规范

```
修订日期：18.02.11
```

## 概述

在项目开始便使用 gitmoji，不仅觉得看起来很呆萌，更重要的是 Emoji 包含的丰富的语义和情绪，使得提交记录非常好理解，阅读体验非常棒，如下图。

![mark](http://oxnc5ug9u.bkt.clouddn.com/pic/180210/h5baB6DA0B.png)

Emoji 在浏览/查看 git 日志时易于理解。因此在项目协作中也将采用 Gitmoji Commit Message 规范



## 目的

统一团队 Git commit 日志标准，提高易读性，便于后续代码 review ，版本发布以及日志自动化生成等等。

## 总体方案

坚持遵循关于提交的标准指南，会让在与他人合作使用 Git 时更容易。

### Gitmoji Commit Message 简介

每次提交，Commit message 都包括三个部分： Header ， Body  和  Footer。

```
type(scope) Subject(#ID)
BLANK LINE
Message Body
BLANK LINE
Footer
```

#### 基本规则

1. Commit Message 统一采用英文书写。
2. **Header 是必需的**，Body 和 Footer 可以省略。
3. Header 的标题（Subject）首字母需要大写。
4. 标题行结尾不能使用标点符号（如句号等）。


1. Header 必须包含**至少一个** type，type 从 [Emoji参考列表](https://github.com/arvinxx/LEGION/wiki/Type-Emoji-参考列表) 中选择。

2. 如 Commit 解决 Issue 在 Header 最后请以 (#ID)  结尾。同时在Body 中关闭 Issue 。（详情参考：[Closing issues using keywords](https://help.github.com/articles/closing-issues-using-keywords/)）

3. Header 与 Body 每一行必须控制在 72 个字符以内。

4. 在 Body 中使用 [MarkDown](https://github.com/younghz/Markdown) 语法进行书写.

5. 动词使用**一般现在时** 。（ "Add feature" 而不是 "Added feature"）

6. 使用**祈使句**语法。（ "Move cursor to…" 而不是  "Moves cursor to…"）

7. 在 Body 中说明「是什么」、「为什么」与「怎么做」。

8. 所有的 WIP ( Work In Progress ) Commits 必须要有 WIP 的 Emoji :construction: 。

   ​



**注意事项：**

在 Webstorm 中提交 Commit ( `CTL` / `CMD` + `K` ) 时会有信息提示字符数。

![mark](http://oxnc5ug9u.bkt.clouddn.com/pic/180210/0DjgK48A2L.png)



### 详细说明



#### 格式解析

```
type(scope) Subject # 标题行：72 个字符以内，描述主要变更内容
BLANK LINE # 空一行
Message Body # 主体内容：更详细的说明文本,每行在 72 个字符以内。
# 需要描述的信息包括:
# * 为什么这个变更是必须的? 它可能是用来修复一个 bug ，增加一个 feature ，提升性能、可靠性、稳定性等等
# * 它如何解决这个问题? 具体描述解决问题的步骤
# * 是否存在副作用、风险? 
BLANK LINE # 空一行
Footer # 尾部：如果需要的化可以添加一个链接到 issue 地址或者其它文档，或者关闭某个 issue 。
```



#### Header

Header部分只有一行，包括四个字段：`type`（必填）、`scope`（可选）和 `subject`（必填）、id。

##### **type**

<-! 如果`type`为 `feat` 和 `fix` ，则该 commit 将肯定出现在 Change log 之中。其他情况（`docs`、`chore`、`style`、`refactor`、`test`）由你决定，要不要放入 Change log，建议是不要。->

##### **scope**

`scope` 用于说明 commit 影响的范围，比如数据层、控制层、视图层等等，视项目不同而不同。

##### **subject**

`subject`是 commit 目的的简短描述，不超过 72 个字符。

> - 以动词开头，使用第一人称现在时，比如 `change`，而不是`changed`或`changes`
> - 第一个字母大写
> - 结尾不加句号（`.`）

##### ID

`id` 是 commit 相关联的 issue 编号。每一次 commit 都可以选择性的与某个 issue 关联。

比如在 message 中添加 \#n，就可以与第 n 个 issue 进行关联。

```
:emoji:(scope) Subject(#1)
```

这个提交会作为一个 comment ，出现在编号为1的 issue 记录中。

如果添加：

> - close \#n
> - closes \#n
> - closed \#n
> - fix \#n
> - fixes \#n
> - fixed \#n
> - resolve \#n
> - resolves \#n
> - resolved \#n

比如 

```
:bug:(scope) Fix bug(#4)
```

 则可以自动关闭第 4 个 issue 。

### 支持工具

为严格规范 Gitmoji Commit Message，本项目使用 [commitlint](https://github.com/marionebl/commitlint) 作为检查工具。请遵循以下规则，否则 commit 将无法提交：

* type 不能为空，且必须为 Type emoji 参考列表中所列emoji之一
* type 必须小写
* Header 与 Body 之间，Body 与 Footer 之间必须空一行
* Header 最大长度 72 个字符
* scope 永远小写
* 标题（Subject）必须以大写字母开头
* 标题不允许为空
* 标题不允许使用句号（`.`）