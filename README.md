# Lucky Campus 基础课

面向 7–15 岁孩子的 AI 入门课件：20 节课 + 1 节加餐（AI 术语小词典），共 42 课时。每节课 2 × 40 分钟，每道题都配有可以互动的图解，每节课结尾有一个小游戏。

在线访问：https://siliconlabcn-lab.github.io/luckycampus-basic-course/

## 课程目录

| 阶段 | 课次 | 内容 |
|---|---|---|
| 入门 | [01](lessons/01/) | 系统使用说明（体验课）/ 计算机基础 |
| | [02](lessons/02/) | 打字练习 |
| | [加餐](lessons/glossary/) | AI 术语小词典（26 个常用 AI 词） |
| AI 小伙伴 | [03](lessons/03-05/#lesson-3) | 认识 Agent |
| | [04](lessons/03-05/#lesson-4) | 认识 Agent / 提示词工程 |
| | [05](lessons/03-05/#lesson-5) | 提示词工程 |
| | [06](lessons/06/) | 提示词工程：把想法变成项目 |
| 3D 建模与打印 | [07](lessons/07/) | 认识 3D 打印 & 耗材 / 认识 Bambu Studio |
| | [08](lessons/08/) | 认识 Blender / 认识 Python |
| | [09](lessons/09/) | 认识 3D 建模最优解 / 成品 |
| AIGC 生图 | [10](lessons/10/) | 认识多模态 AIGC 生图（不含视频） |
| 发布与产品 | [11](lessons/11/) | Git / GitHub |
| | [12](lessons/12/) | URL 发布 / 域名部署 |
| | [13](lessons/13/) | 产品 UI/UX |
| 作品集 | [14](lessons/14/) | 作品集 1 · 讲清作品是什么 |
| | [15](lessons/15/) | 作品集 2 · 讲清怎样做出来 |
| | [16](lessons/16/) | 作品集 3 · 组织展览与讲解 |
| 工程化 | [17](lessons/17/) | 服务器 / 数据库 |
| | [18](lessons/18/) | Java 后端 / 从 Web 端走向软件 |
| 上架交付 | [19](lessons/19/) | 认识 Xcode / App Store |
| | [20](lessons/20/) | Steam / GitHub 仓库项目 README |

## 目录结构

```
index.html          课程目录主页
assets/lc.css       公共样式（多巴胺配色、卡片、按钮、游戏）
assets/lc.js        公共脚本（角色图、时间轴、问答游戏引擎）
lessons/NN/         每节课一个页面（第 03–05 课合在 lessons/03-05/，加餐课在 lessons/glossary/）
lessons/_template.html  新课模板
```

## 本地预览

用浏览器直接打开 `index.html` 即可；也可以在仓库目录运行 `python3 -m http.server`，再打开 http://localhost:8000 。
