# 审判自己想要的东西，你要说我不要什么，而不是说我想要什么。

### 这个在ai里面用的是你不要想如何做到某件事，你要想让ai做到之后，你怎么在里面找茬，也就是说你不想要这里面的什么东西





# 输入$ 就可以打开你创建的skill了





# ai可以开拓新领域，所以把你的需求需要怎么完善，让它来帮你完善



# 由于你都可以使用ai了，所有攻广度，所有让ai生成的，让它把执行过的命令都打印到你给的文件中



# 什么时候用到skill，mcp，一般用codex或cc实现需求就是可能需要用到





# 不能拖动vscode里面文件到聊天框，可以直接右键然后选中复制文件路径



# 你用什么ai，遇到ai调用的问题，就去问对应的ai，而不是chatgpt的问题问deepseek



# 你在上个星期知道nestjs如何使用

### 所以你问ai这个放在那个文件里面，要是没有这个文件则要创建个什么名字的文件呢





# ai会帮你生成一些测试文件

### 你具体问问这些测试文件的作用是什么



# 每次修改前看有没有gitaddcommit，以及问问它修改什么呢



# 先问ai，要不要用skill，functionTool或Agent.md约束



# 修改UI界面的细节的方法

不需要提供 `class` 类名。你能说清楚**改哪个界面元素、现在有什么问题、希望改成什么样**，我就可以开始定位和修改；不熟悉前端术语也没关系，可以用日常语言描述，或在截图上圈出位置。信息有歧义时，我会先结合项目代码和截图定位，必要时再问你一个具体问题。

例如：

> 把订单列表每行的“状态”移到订单号右边，用小号文字，不要彩色底；只改订单列表，不影响其他页面。

复杂修改时，可以再补充页面位置、修改范围、桌面或手机场景，以及截图、组件名、文件路径或相关代码。知道具体数值时也可以写出来，例如 `gap: 16px -> 12px`；不知道数值也不影响开始，我可以根据描述提出合理调整。



### 可以把界面表达中的专用名词分成几类来记。实际沟通时，中文名称加英文术语通常最清楚。

**1. 页面结构与布局**

- 页面 Page、区块 Section、模块 Module、组件 Component
- 容器 Container、面板 Panel、卡片 Card
- 页头 Header、页脚 Footer、侧边栏 Sidebar、主内容区 Main Content
- 栅格 Grid、行 Row、列 Column、工具栏 Toolbar、操作栏 Action Bar
- 内边距 Padding、外边距 Margin、间距 Gap、对齐 Alignment

**2. 导航元素**
- 顶部导航栏 Navbar、侧边导航 Sidebar Navigation、底部导航 Bottom Navigation
- 标签页 Tabs、面包屑 Breadcrumb、分页器 Pagination、步骤条 Stepper
- 菜单 Menu、菜单项 Menu Item、子菜单 Submenu、下拉菜单 Dropdown Menu
- 返回按钮 Back Button、锚点导航 Anchor Navigation

**3. 操作与输入控件**
- 按钮 Button、主按钮 Primary Button、次按钮 Secondary Button
- 文字按钮 Text Button、链接 Link、图标按钮 Icon Button、危险操作按钮 Destructive Button
- 输入框 Input、文本域 Textarea、搜索框 Search Field
- 下拉选择框 Select、组合框 Combobox、级联选择 Cascader
- 单选框 Radio Button、复选框 Checkbox、开关 Switch/Toggle、滑块 Slider、步进器 Stepper
- 日期选择器 Date Picker、颜色选择器 Color Picker、上传控件 Upload、拖拽区域 Dropzone

**4. 数据展示元素**
- 列表 List、列表项 List Item、表格 Table
- 表头 Table Header、表格行 Table Row、单元格 Table Cell、操作列 Action Column
- 树 Tree、时间线 Timeline、折叠面板 Accordion/Collapse
- 标签 Tag、徽标 Badge、状态指示器 Status Indicator、头像 Avatar
- 进度条 Progress Bar、统计卡片 Stat Card、分隔线 Divider
- 空状态 Empty State、骨架屏 Skeleton Screen、缩略图 Thumbnail、图标 Icon

**5. 反馈与浮层**
- 提示文字 Helper Text、占位文字 Placeholder、校验提示 Error Message
- 工具提示 Tooltip、气泡卡片 Popover、确认气泡 Popconfirm
- 提示条 Alert/Banner、消息提示 Message/Toast、通知 Notification
- 对话框 Dialog、模态框 Modal、确认框 Confirmation Dialog、抽屉 Drawer
- 加载状态 Loading State、错误状态 Error State、成功状态 Success State
- 遮罩 Overlay/Mask、层级 Z-Index

**6. 交互状态**
- 默认态 Default
- 悬停态 Hover
- 聚焦态 Focus
- 按下态 Pressed/Active
- 选中态 Selected、勾选态 Checked
- 禁用态 Disabled、只读态 Readonly
- 展开态 Expanded、收起态 Collapsed
- 加载态 Loading、校验失败态 Invalid

**7. 视觉样式**
- 背景色 Background Color、文字色 Text Color、前景色 Foreground Color
- 边框 Border、圆角 Border Radius、阴影 Box Shadow
- 字号 Font Size、字重 Font Weight、行高 Line Height
- 透明度 Opacity、视觉层级 Visual Hierarchy、设计变量 Design Token
- 固定定位 Fixed、吸顶 Sticky、悬浮 Floating、响应式布局 Responsive Layout

描述一个界面元素时，推荐使用：

> **位置 + 元素名称 + 当前状态 + 要修改的属性 + 期望效果 + 影响范围**

例如：

> 订单列表页 > 表格上方筛选区的日期选择器当前处于禁用态，希望恢复为可用状态；只影响这个筛选项，不影响表格中的其他控件。

也可以用截图圈出元素，再补充它的名称。比如：“页头右侧的图标按钮，当前是悬停态，希望改成主色。”这样通常比只说 class 名更容易让设计和开发准确理解。



### 案例提示词

```
只修改前端ui界面，你先别修改，说说你对我的理解
run-section这个元素里面的所有子元素在运行都是展开的；但运行结束后用户只看到run-header和result-section，result-section里面的score-table-wrap也看不到，除非用户自己展开
```





# 问ai你模型支持最大的上下文是多少

### 也可以不问，一般一次为6万就行





# 让ai满足需求时，记得先git个本地仓库，然后让ai gitaddcommit

### 作用就是ai review





# skill介绍，YAML Frontmatter语法

## 一、全文概述
Skill 是 Claude Code 的**按需懒加载技能套件**，用来解决 CLAUDE.md 常驻规则费Token、rules 只能按文件路径匹配、无法承载复杂业务流程的痛点。
- 原理：客户端只预加载所有 Skill 的名字+简短描述（轻量）；模型根据用户需求自主判断要不要加载完整 `skill.md`，匹配成功后才拉取全文进入上下文，不相关技能全程不占token。
- 存放：分**全局（~/.claude/skills/xxx/skill.md）**、**项目级（项目根/.claude/skills/xxx/skill.md）**；强制结构：skills下一个文件夹对应一个技能，内部固定 `skill.md`。
- 能力形态：纯文本流程、代码模板、bash 命令；既可以作为规范约束，也可以教AI执行流水线、运行脚本（自动生成临时文件，执行后清理）。
- 和 MCP 对比：Skill 上手简单、写md就行，但模型理解有漂移风险；MCP稳定性高、参数严格，但是要开发服务、成本重、协议标准。
- 实战方向：适合封装 Git 提交规范、项目检索自动clone、日志自动追加这类多步骤流水线；写Skill优先使用系统原生命令（git/curl/mkdir），第三方pnpm/vite等容易环境缺失报错，要加异常兜底。
- 验证是否加载成功：输入 `/` 看下拉列表、查看日志 `Successfully loaded skill`。

&gt; 决策速记
&gt; CLAUDE.md：简短、永久生效、全会话注入
&gt; rules：绑定glob文件路径，@文件触发
&gt; skill：复杂流程/厚重规范，模型按需懒加载

---

## 二、YAML Frontmatter 详细解释（skill.md头部）
它是放在 `skill.md` 最顶部、用 `---` 包裹的元数据，**给 Claude Code 客户端读取，用来注册这个技能**，不是给模型执行的业务内容。
```markdown
---
name: mygit-skills
description: 当用户让你进行git提交的时候，一定要遵循此skill的规则
license: MIT
metadata:
  author: xxx
  version: 1.0
allowed-tools: ['read_file', 'write_to_file', 'run_command']
---
# 下面才是技能正文
```

### 字段逐个拆解
1. **`name`（必填）**
- 技能唯一标识，模型识别、日志打印、命令下拉列表都用这个名字
- 建议英文小写、横杠分隔，不要空格，例如 `find-project`
- ❌错误：`name:mygit`（冒号后无空格，YAML解析失败）
- ✅正确：`name: mygit-skills`

2. **`description`（必填，重中之重）**
&gt; 这是**模型判断要不要自动加载这个技能的核心依据**！
- 只会在初始化阶段把所有skill的description发给模型；模型靠这段文字对比用户需求，决定是否触发加载完整skill内容。
- 写法要求：清晰写明**触发场景**，不要写细节实现。
- 示例：`description: 用户需要查找项目、克隆仓库、打开本地项目时启用`
- 如果描述写得模糊，模型就识别不到，skill不会自动生效，只能手动@skill调用。

3. **`license`（可选）**
开源协议，仅标注用途，不影响执行，个人技能一般不写或者写MIT。

4. **`metadata`（可选）**
自定义扩展字段，**客户端和模型默认不读取使用**，纯给你自己记录信息：版本、作者、更新时间等，自由拓展。
```yaml
metadata:
  author: Zhang
  version: "1.1"
  update: "2026-10-24"
```

5. **`allowed-tools`（可选，安全管控）**
数组，用来限制这个skill被激活后，**模型可以调用哪些内置工具**，是权限隔离。
- 可用工具：`read_file`、`write_to_file`、`edit_file`、`run_command`、`grep_search`、`ask_user`
- 例子：`allowed-tools: ['read_file','run_command']`
- 作用：防止这套技能逻辑里意外调用危险工具（比如删除文件），做最小权限约束；不写这个字段=默认允许全部工具。

### YAML语法硬性规范（高频踩坑点）
1. 前后必须单独一行写 `---`，作为分隔标记，开头和结尾横线不能少
```
---  # 开始标记
键: 值
---  # 结束标记
```
2. **冒号后面必须跟一个英文空格**，YAML标准语法，缺失直接解析失败，技能加载失败
3. 列表短写法 `['a','b']` 或者多行横杠写法都支持
```yaml
allowed-tools:
  - read_file
  - run_command
```
4. 字符串一般不用引号；包含特殊符号、冒号、换行才需要双引号包裹
5. 缩进只能用空格，**禁止Tab制表符**，缩进对齐错会解析报错

### 和 Rule 的 Frontmatter 区分（容易混）
- Skill frontmatter：核心是 `name` + `description`，用于模型智能检索触发
- Rule frontmatter（Claude）：核心是 `paths` glob数组，靠文件路径匹配触发
```yaml
# rule 的 frontmatter
---
paths:
  - src/**/*.vue
---
```

### 补充：两种调用方式和frontmatter的关系
1. **自动触发**：模型对比用户prompt + skill的description，匹配成功，自动拉取全文（最核心价值）
2. **手动触发**：对话里直接 `@find-project`，绕过模型判断，强制加载该skill，此时description不再参与判断

如果你想要，我给你一份可以直接复制、拿来写新skill的标准frontmatter模板。

### Agent Skills 是一套**开放标准**，Windsurf、Cursor 都原生支持，只是各自目录路径、细节命名略有区别，`SKILL.md` 的格式几乎互通Claude





# ai强约束失效

### 问题源自你提示词和相关文档太多了，导致ai注意力下降

#### 解决

1. 将强约束写在对应文档末尾
2. 控制提示的token总量
3. 给所有文档优先级
   - 告诉大模型那些时参考，那些是强约束
4. 将强约束的提示词在发给大模型，让其再次根据你强约束的提示词看看已生成代码有无问题

# 简单的问题:比如验证那些让简单的ai来做（轻量级）



# agent

### 比如客服ai，完成这个业务需求有多步用到ai，每步用ai正确率只有96%，多步则变为了59%，所以不稳定

##### 解决就是每步能不使用ai就不使用ai



# 自动化skill





# 要是ai生成满足你需求的代码非常慢，反问他为什么这么慢
