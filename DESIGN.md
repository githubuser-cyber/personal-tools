---
name: 个人工具箱
description: 浅底、白卡片、蓝按钮、玻璃顶栏的个人工具箱
colors:
  bg: "#f3f6fb"
  surface: "#ffffff"
  text: "#1a2332"
  text-regular: "#3d4a5c"
  muted: "#4e5b6e"
  placeholder: "#5c6b7e"
  primary: "#0b63ce"
  primary-hover: "#0a56b4"
  primary-active: "#084890"
  success: "#1f8a4c"
  warning: "#c47d0a"
  danger: "#d12f2f"
typography:
  body:
    fontFamily: "Segoe UI, PingFang SC, Hiragino Sans GB, Microsoft YaHei, sans-serif"
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.5
  title:
    fontFamily: "Segoe UI, PingFang SC, Hiragino Sans GB, Microsoft YaHei, sans-serif"
    fontSize: "22px"
    fontWeight: 700
    lineHeight: 1.3
  label:
    fontFamily: "Segoe UI, PingFang SC, Hiragino Sans GB, Microsoft YaHei, sans-serif"
    fontSize: "13px"
    fontWeight: 500
    lineHeight: 1.4
rounded:
  sm: "8px"
  md: "12px"
spacing:
  sm: "8px"
  md: "16px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.surface}"
    rounded: "{rounded.sm}"
    height: "36px"
  button-primary-hover:
    backgroundColor: "{colors.primary-hover}"
    textColor: "{colors.surface}"
  card:
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.md}"
    padding: "22px"
---

# Design System: 个人工具箱

## Overview

**Creative North Star: "常见工具箱"**

这是用户选定的常见浅色工具箱：浅灰蓝底、白卡片、实心蓝按钮、玻璃顶栏。页面先让人找到工具和当前任务，外观保持这一类产品已经熟悉的样子。

标题用实色深字，不用渐变字。次要说明用加深后的灰蓝，保证在浅底上可读。主操作只用一种蓝。

**Key Characteristics:**
- 浅底上的白卡片
- 实心蓝主按钮
- 玻璃顶栏
- 中文操作界面

## Colors

浅底配一种蓝，状态色只表示成功、提醒和危险。

### Primary
- **工具蓝** (#0b63ce): 主按钮、当前 Tab、链接和焦点。

### Neutral
- **浅底** (#f3f6fb): 页面底色。
- **白卡片** (#ffffff): 卡片、输入和面板。
- **正文** (#1a2332): 标题和主要文字。
- **说明** (#4e5b6e): 副标题、提示和占位说明。

### Named Rules
**The One Blue Rule.** 主操作和当前选择只用工具蓝，不用紫蓝渐变。

## Typography

**Body Font:** Segoe UI, PingFang SC, Hiragino Sans GB, Microsoft YaHei, sans-serif

中文界面用系统黑体。标题靠字号和字重区分，不用另一套展示字体。

### Hierarchy
- **Title** (700, 22–36px): 首页和工具页标题。
- **Body** (400, 15px, 1.5): 正文和表单。
- **Label** (500, 13px): 提示、标签和次要说明。

## Layout

首页是顶栏加三张工具卡片。工具页保持各自原有工作区宽度：周报较宽，拼图居中，剪贴板较窄。间距沿用各页现有节奏，触控高度在粗指针下至少 44px。

## Elevation & Depth

白卡片用轻阴影从浅底上分开。顶栏用玻璃模糊。阴影带偏移和模糊，不用彩色光晕当装饰。

**Shadow Vocabulary**
- **card** (`0 1px 2px rgba(15, 23, 42, 0.05), 0 8px 24px rgba(15, 39, 78, 0.08)`): 卡片和面板。
- **pop** (`0 16px 40px rgba(15, 39, 78, 0.16)`): 提醒和浮层。

## Shapes

首页、周报和剪贴板的卡片用 12px 圆角，按钮和输入用 8px 圆角。拼图页工作面板沿用 16px 圆角、控件 10px 圆角。边框是浅色细线，不用单侧色条当装饰。

## Components

### Buttons
主按钮是实心工具蓝底白字。次按钮是白底深字细边。悬停加深蓝，焦点是 2px 蓝环。

### Cards
白底、细边、轻阴影。首页工具卡片保持图标、名称、说明和打开入口。

### Inputs
白底、细边，聚焦时蓝边。占位文字用加深后的说明色。

### Navigation
玻璃顶栏放品牌、三个工具 Tab 和安装。当前 Tab 用白底和蓝字。

## Do's and Don'ts

### Do:
- **Do** 保持浅底、白卡片、蓝按钮和玻璃顶栏。
- **Do** 说明文字使用 #4e5b6e 或更深，保证浅底可读。
- **Do** 主按钮使用实心 #0b63ce。

### Don't:
- **Don't** 把标题做成渐变字。
- **Don't** 用紫蓝渐变当主按钮。
- **Don't** 为了换皮改工具逻辑、文案或确认步骤。
