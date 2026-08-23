---
layout: post_pure
title: 个人开放数据
permalink: /api/
order: 9999
---

本站以 JSON 格式公开部分个人结构化数据，涵盖知识体系、阅读记录、学习成果、开源贡献与个人活动，供人类、程序及 AI 访问和使用。

## 一、设计原则

- **数据化（Quantification）**：以结构化数据记录个人学习、创作与成长。
- **开放性（Openness）**：使数据易于访问、引用与复用。
- **长期主义（Long-termism）**：持续积累数据，记录个人知识体系的演化。

## 二、数据接口（Data APIs）

| 文件 | 说明 | 数据结构与主要字段 |
| --- | --- | --- |
| [/api/posts.json](https://www.guofei.site/api/posts.json) | 全部技术文章索引 | 对象数组：`date`, `title`, `url`, `categories`, `tags` |
| [/tags.json](https://www.guofei.site/tags.json) | **技术**目录索引 | `[[tag, [[title, url], …]], …]` |
| [/reading.json](https://www.guofei.site/reading.json) | **视野**目录索引 | `[[领域, [[子领域, 字数, 条目列表], …]], …]` |
| [/os.json](https://www.guofei.site/os.json) | **开源**作品与工具索引 | `[[category, [[title, url], …]], …]` |
| [/api/book_list.json](https://www.guofei.site/api/book_list.json) | 阅读记录与书籍评价 | 对象数组：`书名`, `作者`, `出版商`, `读完时间`, `打分`, `简评`, `读书笔记` |
| [/api/certification.json](https://www.guofei.site/api/certification.json) | 专业证书与课程学习成果 | 对象：`professional`, `mooc` 等分类；条目包含 `title`, `cat`, `org`, `date`, `image`, `link` 等 |
| [/api/achievement.json](https://www.guofei.site/api/achievement.json) | 文章、阅读、GitHub 与知乎等综合统计 | 对象：`cnt_blog`, `cnt_book`, `cnt_reading_words_precision`, `followers`, `star_cnt`, `fork_cnt`, `zhihu_agree` 等 |
| [/api/cnt_github_repo.json](https://www.guofei.site/api/cnt_github_repo.json) | GitHub 非 Fork 仓库统计，按 Star 数降序排列 | 对象数组：`name`, `html_url`, `description`, `stargazers_count`, `forks_count`, `language` |
| [/get_data/steam.json](https://www.guofei.site/get_data/steam.json) | Steam 游戏库统计，含游戏时长与成就 | 对象：`summary`（`total_games`, `total_playtime` 等），`games`（`name`, `appid`, `playtime_forever`, `achieved`, `total_achievements` 等） |

## 三、使用示例（Usage Examples）

```bash
# 下载书单
curl https://www.guofei.site/api/book_list.json -O
```

```python
import requests

base_url = "https://www.guofei.site"
response = requests.get(f"{base_url}/api/posts.json", timeout=10)
response.raise_for_status()
posts = response.json()

for post in posts[:5]:
    print(post["title"])
```
