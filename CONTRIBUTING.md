# 贡献指南

## 这个项目的特殊性

整个游戏就是**一个 HTML 文件**（`index.html`）。没有构建步骤，没有依赖管理，改完保存刷新就是最新版。

这是优点，也是约束：改动要集中在这一个文件里。

## 怎么改

1. Fork 本仓库
2. 直接编辑 `index.html`
3. 用浏览器打开验证
4. 提 PR

## 代码结构导航

文件里四个 `<script>` 块，只需关注最后一个：

| 块 | 内容 | 要不要改 |
|---|---|---|
| #1 | ES5 兼容层（polyfill） | 极少改 |
| #2 | Three.js r128 Base64 | **不要改** |
| #3 | 引擎加载器 | 极少改 |
| #4 | 游戏主逻辑 | 主要改这里 |

块 #4 的关键入口：

```js
window.__startGame = function(){
  'use strict';
  // ... 全部游戏逻辑
  // 结尾：
  requestAnimationFrame(tick);
};
```

**注意**：所有函数和常量都是 `__startGame` 内部的局部变量，没有挂到 `window`。外部调试要通过文件末尾暴露的 `window.VoxelGame`（GAME_API）。

## 几个约定

- **改完必须验证语法**：文件很大，一个括号错位整块就报废
  ```bash
  node -e "
  const fs=require('fs'),vm=require('vm');
  const h=fs.readFileSync('index.html','utf8');
  const re=/<script\b[^>]*>([\s\S]*?)<\/script>/gi;let m,i=0;
  while((m=re.exec(h))){i++;try{new vm.Script(m[1]);console.log('block'+i+' OK')}catch(e){console.log('block'+i+' ERR '+e.message)}}
  "
  ```
- **注释写清「为什么」**：这个文件里已有大量说明性注释，解释了每个坑是怎么踩出来的。改动时请保持这个风格。
- **不要引入外部依赖**：想加库就先想清楚能不能手写。保持单文件是这个项目的核心价值。
- **性能敏感路径**：`getVoxel` / `setVoxel` / `tickInner` 是热路径，不要在里面做对象分配。

## 报告问题

提 Issue 时请说明：

- 浏览器与版本
- 复现步骤
- 控制台报错（如果有）
- 设备信息（独显 / 核显 / 手机型号）

## 关于贴图

目前方块贴图是程序化生成绘制的像素图（在 canvas 上画出来再打包成图集）。如果你有更好的美术方案，欢迎提 PR，但请保持「不引入外部图片文件」的原则——单文件不能依赖外部资源。
