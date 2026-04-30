# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

这是一个贪吃蛇网页游戏项目，使用纯 HTML/CSS/JavaScript 实现。

## 常用命令

- **运行游戏**: 直接在浏览器中打开 `index.html`
- **部署**: 这是一个静态网页项目，可以直接部署到任何静态托管服务

## 代码架构

项目采用单文件结构，所有代码都在 `index.html` 中：

- **HTML 结构**: 包含 Canvas 游戏画布、分数显示、开始按钮
- **CSS 样式**: 使用深色主题配色（#1a1a2e 背景，#00d9ff 蛇身，#e94560 食物）
- **JavaScript 游戏逻辑**:
  - `initGame()`: 初始化蛇的位置和游戏状态
  - `spawnFood()`: 随机生成食物位置
  - `draw()`: 渲染游戏画面
  - `update()`: 更新游戏状态（移动、碰撞检测、吃食物）
  - `gameOver()`: 处理游戏结束
  - `startGame()`: 开始/重新开始游戏

游戏使用 20x20 的网格，每个格子大小为 20px。

## 关键配置

- `gridSize = 20`: 每个格子的像素大小
- `tileCount = 20`: 网格的行列数
- `gameSpeed = 100`: 游戏循环间隔（毫秒）
