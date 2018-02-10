# Gitmoji Commit Message 规范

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
type(scope) Subject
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


1. Header 必须包含**至少一个** type，type 从 [Emoji参考列表](#suggested-emojis) 中选择。

2. 包含 Tracking Message Body **SHOULD** End with *at-least* One Issue Tracking ID Reference([GitHub Issues](https://github.com/features#issues)/[GitLab Issues](https://docs.gitlab.com/ee/user/project/issues/)/[Phabricator Tasks](http://phacility.com/phabricator/maniphest/)), Ex. `Issue #27`, `Ref T27` or `Ref T27, T56`or `Fixes T8`.
   It’s also [recommanded](https://slashsbin.com/issues/19) to use *Full URL to Issues*, instead of just Issue ID Number; Doing so will ease browsing issues from terminal.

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

Header部分只有一行，包括三个字段：`type`（必填）、`scope`（可选）和 `subject`（必填）。

##### **type**

<-! 如果`type`为 `feat` 和 `fix` ，则该 commit 将肯定出现在 Change log 之中。其他情况（`docs`、`chore`、`style`、`refactor`、`test`）由你决定，要不要放入 Change log，建议是不要。->

##### **scope**

`scope` 用于说明 commit 影响的范围，比如数据层、控制层、视图层等等，视项目不同而不同。

##### **Subject**

`subject`是 commit 目的的简短描述，不超过 72 个字符。

> - 以动词开头，使用第一人称现在时，比如 `change`，而不是`changed`或`changes`
> - 第一个字母大写
> - 结尾不加句号（`.`）



#### type emojis 参考列表

由于 commit message 使用英文撰写，在此使用英文描述，便于直接参考

| Emoji | Raw Emoji Code                | Description                              |
| ----- | ----------------------------- | ---------------------------------------- |
| 🎨    | `:art:`                       | when improving the **format**/structure of the code |
| 📰    | `:newspaper:`                 | when creating a **new file**             |
| 📝    | `:pencil:`                    | when **performing minor changes/fixing** the code or language |
| 📝    | `:memo:`                      | when documenting source code.            |
| ⚡️    | `:zap:`                       | when improving **performance**           |
| 📚    | `:books:`                     | when writing **docs**                    |
| 🐛    | `:bug:`                       | when fixing a **bug**, with [`@FIXME`](https://github.com/slashsBin/styleguide-todo-grammar#bug-report) Comment Tag |
| 🚑    | `:ambulance:`                 | Critical hotfix.                         |
| 🐧    | `:penguin:`                   | when fixing something on **Linux**       |
| 🍎    | `:apple:`                     | when fixing something on **Mac OS**      |
| 🏁    | `:checkered_flag:`            | when fixing something on **Windows**     |
| 🤖    | `:robot:`                     | Fixing something on Android.             |
| 🍏    | `:green_ale:`                 | Fixing something on iOS.                 |
| 🔥    | `:fire:`                      | when **removing code** or files, *maybe* with `@CHANGED` Comment Tag |
| 🚜    | `:tractor:`                   | when **change file structure**. Usually together with 🎨 |
| ♻️    | `:recycle:`                   | when **refactoring** code                |
| ✅     | `:white_check_mark:`          | when adding **tests**                    |
| 🔬    | `:microscope:`                | when adding **code coverage**            |
| 💚    | `:green_heart:`               | when fixing the **CI** build             |
| 🔒    | `:lock:`                      | when dealing with **security**           |
| ⬆️    | `:arrow_up:`                  | when upgrading **dependencies**          |
| ⬇️    | `:arrow_down:`                | when downgrading **dependencies**        |
| ⏩     | `:fast_forward:`              | when **forward-porting features** from an older version/branch |
| ⏪     | `:rewind:`                    | when **backporting features** from a newer version/branch or **Reverting** changes. |
| 🚨    | `:rotating_light:`            | when removing **linter**/strict/deprecation warnings |
| 💄    | `:lipstick:`                  | when improving **UI**/Cosmetic           |
| ♿️    | `:wheelchair:`                | when improving **accessibility**         |
| 🌐    | `:globe_with_meridians:`      | when dealing with **globalization**/internationalization/i18n/g11n |
| 🚧    | `:construction:`              | **WIP**(Work In Progress) Commits, *maybe* with `@REVIEW` Comment Tag |
| 💎    | `:gem:`                       | New **Release**                          |
| 🔖    | `:bookmark:`                  | Version **Tags**                         |
| 🎉    | `:tada:`                      | **Initial** Commit                       |
| 🔊    | `:loud_sound:`                | when Adding **Logs**                     |
| 🔇    | `:mute:`                      | when Reducing **Logs**                   |
| ✨     | `:sparkles:`                  | when introducing **New** Features        |
| 💬    | `:seech_balloon:`             | When updating text and literals.         |
| 💡    | `:bulb:`                      | New **Idea**, with `@IDEA` Comment Tag   |
| ❄️    | `:snowflake:`                 | changing **Configuration**, Usually together with 🐧 or 🎀 or 🚀 |
| 👷    | `:construction_worker:`       | Adding CI build system.                  |
| 📈    | `:chart_with_uwards_trend:`   | Adding analytics or tracking code.       |
| 🎀    | `:ribbon:`                    | Customer requested application **Customization**, with `@HACK` Comment Tag |
| 🚀    | `:rocket:`                    | Anything related to Deployments/**DevOps** |
| ➖     | `:heavy_minus_sign:`          | Removing a dependency.                   |
| ➕     | `:heavy_lus_sign:`            | Adding a dependency.                     |
| 🔧    | `:wrench:`                    | Changing configuration files.            |
| 💩    | `:hankey:`                    | Writing **bad code** that needs to be improved. |
| 🍃    | `:leaves:`                    | **MongoDB** Database specific (Migrations, Scripts, Extensions, ...) |
| 🏦    | `:bank:`                      | **Generic Database** specific (Migrations, Scripts, Extensions, ...) |
| 🐳    | `:whale:`                     | **Docker** Configuration                 |
| 🔀    | `:twisted_rightwards_arrows:` | Merging branches.                        |
| 📌    | `:pushpin:`                   | Pinning dependencies to specific versions. |
| 👥    | `:busts_in_silhouette:`       | Adding contributor(s).                   |
| 🚸    | `:children_crossing:`         | Improving user experience / usability.   |
| 🏗    | `:building_construction:`     | Making architectural changes.            |
| 📱    | `:iphone:`                    | Working on responsive design.            |
| 🤡    | `:clown_face:`                | Mocking things.                          |
| 👌    | `:ok_hand:`                   | When updating code due to code review changes. |
| 💥    | `:boom:`                      | Introducing breaking changes.            |
| 🍱    | `:bento:`                     | Adding or updating assets.               |
| ✏️    | `:pencil2:`                   | Fixing typos.                            |
| 📦    | `:package:`                   | When updating compiled files or packages. |
| 👽    | `:alien:`                     | Updating code due to external API changes. |
| 🚚    | `:truck:`                     | Moving or renaming files.                |
| 📄    | `:age_facing_u:`              | Adding or updating license.              |
| 👥    | `:busts_in_silhouette:`       | When adding **contributor**(s).          |
| 🗃    | `:card_file_box:`             | Performing database related changes.     |

