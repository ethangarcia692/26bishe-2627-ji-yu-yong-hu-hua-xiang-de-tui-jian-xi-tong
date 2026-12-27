# 基于用户画像的推荐系统

> 毕业设计项目 · 26 毕设 · 编号 2627

随着互联的快速发展，出现了越来越多的信息过载问题，用户在面对海量电影资源面前往往难以选择出自己喜欢的电影。个性化推荐系统通过分析用户的历史行为和偏好，能够为用户提供精准的推荐服务，从而提升用户体验。该毕业设计的应用场景为电影查询和推荐，实现了一个基于用户画像的电影推荐系统，目的是为用户提供个性化的电影推荐服务。本系统使用BootStrap前端框架和Django作为后端框架，遵循MTV设计模式，使用MySQL和Redis数据库存储数据，其中redis存储热门电影信息。

## 功能概览

| 模块 | 主要内容 |
| --- | --- |
| 用户端（Web 页面） | 数据展示、查询检索、图表可视化与业务交互等 |
| 服务端 | 业务接口、登录鉴权与数据持久化 |
| 数据分析 | 数据采集与清洗、统计分析、可视化图表与结论展示 |
| 配套资料 | 毕业论文、开题报告、答辩 PPT、源码、数据库脚本与演示视频（本地保存） |

## 技术栈

| 层次 | 技术 |
| --- | --- |
| 后端 / 数据处理 | Python |

## 界面截图

| thesis er | home | recommend |
| :---: | :---: | :---: |
| ![thesis er](screenshots/01.jpg) | ![home](screenshots/02.jpg) | ![recommend](screenshots/03.jpg) |

| user profile flo | user profile tag |
| :---: | :---: |
| ![user profile flo](screenshots/04.png) | ![user profile tag](screenshots/05.png) |

## 目录结构

```text
26bishe-2627-ji-yu-yong-hu-hua-xiang-de-tui-jian-xi-tong/
├── README.md                # 项目说明文档
└── screenshots/             # 系统运行截图（5 张）
    ├── 01.jpg               # thesis er
    ├── 02.jpg               # home
    ├── 03.jpg               # recommend
    ├── 04.png               # user profile flo
    └── 05.png               # user profile tag
```

## 联系与咨询

需要完整毕业设计资料（源码、论文、答辩 PPT、演示视频）或相关定制开发，欢迎联系微信：**ykw5771323**（添加请备注「毕设」）。

## 说明

- 本仓库仅用于展示项目说明与界面截图，完整的源码、论文、PPT 与演示视频保存在本地资料中，未在此公开。
- 项目资料包括：毕业论文、开题报告、答辩 PPT、项目源码、数据库脚本与演示视频。
