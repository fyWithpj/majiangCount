# 麻将计分器 (Majiang Counter)

一个基于 Electron + Vue 3 + TypeScript 开发的麻将比赛计分工具，帮助选手快速计算晋级条件和最优策略。

## ✨ 功能特性

- 🎯 **智能晋级计算**：自动计算每位选手的晋级条件
  - 自摸条件计算
  - 直击竞争家条件
  - 直击非竞争家条件
  - 最大放铳条件
  - 被自摸上下区间计算

- 📊 **听牌情况分析**：支持所有听牌场景的晋级条件计算
  - 四人听牌/无人听牌
  - 一人听牌情况
  - 两人听牌情况
  - 三人听牌情况

- 🎮 **完整计分规则**：
  - 支持庄家/闲家不同计分规则
  - 支持切上满贯规则
  - 支持供托数和本场数
  - 支持 PT 变化设置

- 💻 **现代化界面**：
  - 响应式设计，适配不同屏幕
  - 五个并列竖框展示结果
  - 清晰的条件分类展示

## 📸 界面预览

![麻将计分器界面](screenshot.png)

## 🚀 快速开始

### 环境要求

- Node.js >= 16.0.0
- npm >= 7.0.0

### 安装步骤

```bash
# 克隆项目
git clone https://github.com/yourusername/majiangCount.git

# 进入项目目录
cd majiangCount

# 安装依赖
npm install

# 开发模式运行
npm run dev

# 构建应用
npm run build
```

## 📖 使用说明

### 基本操作

1. **输入选手信息**：
   - 选择庄家（单选按钮）
   - 输入每位选手的姓名
   - 输入开始前总分（万分制）
   - 输入当前分数

2. **设置比赛参数**：
   - 本局晋升条件（1-3名）
   - 切上满贯（可选）
   - 供托数
   - 本场数
   - PT 变化（各名次对应的 PT 变化值）

3. **查看计算结果**：
   - 点击"计算"按钮
   - 查看每位选手的晋级条件
   - 查看听牌情况的晋级条件

### 结果说明

计算结果分为以下几个部分：

- **自摸条件**：通过自摸达到晋级所需的最低番符组合
- **直击条件**：通过直击对手达到晋级所需的条件
  - 直击竞争家：直击直接竞争对手
  - 直击非竞争家：直击其他对手
- **电报条件**：在放铳或被自摸的情况下仍能保持晋级
  - 最大放铳：可以承受的最大放铳分数
  - 被自摸区间：被对手自摸后仍能晋级的分数区间

## 🛠 技术栈

- **前端框架**：Vue 3 (Composition API)
- **构建工具**：Vite
- **桌面应用**：Electron
- **开发语言**：TypeScript
- **样式**：原生 CSS

## 📁 项目结构

```
majiangCount/
├── electron/           # Electron 主进程和预加载脚本
│   ├── main/          # 主进程代码
│   └── preload/       # 预加载脚本
├── src/               # 渲染进程代码
│   ├── components/    # Vue 组件
│   │   └── MajiangCounter.vue  # 主计分组件
│   ├── data/          # 数据文件
│   │   ├── majiangScoreTable.json      # 标准计分表
│   │   └── majiangScoreTablekili.json  # 切上满贯计分表
│   ├── App.vue        # 根组件
│   └── main.ts        # 入口文件
├── package.json
└── README.md
```

## 🔧 开发说明

### 开发模式

```bash
npm run dev
```

开发模式下会自动打开开发者工具，支持热重载。

### 构建应用

```bash
npm run build
```

构建完成后，安装包位于 `release/` 目录下。

### 配置说明

项目使用国内镜像源加速下载，配置文件为 `.npmrc`：

```
electron_mirror=https://npmmirror.com/mirrors/electron/
electron_builder_binaries_mirror=https://npmmirror.com/mirrors/electron-builder-binaries/
```

## 📝 更新日志

### v28.1.0
- 初始版本发布
- 实现基础计分功能
- 支持晋级条件计算
- 支持听牌情况分析

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📄 许可证

本项目采用 [MIT License](LICENSE) 开源协议。

## 👤 作者

**草鞋没号**

- GitHub: [@yourusername](https://github.com/yourusername)
- Email: 308487730@qq.com

## 🙏 致谢

- 基于 [electron-vite-vue](https://github.com/electron-vite/electron-vite-vue) 模板开发
- 感谢所有贡献者和使用者的支持

---

如果这个项目对您有帮助，请给个 ⭐ Star 支持一下！