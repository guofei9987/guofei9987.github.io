---
layout: post_pure
title: 个人开放数据
permalink: /api/
order: 9999
---

本站以 JSON 格式公开部分个人结构化数据，涵盖知识体系、阅读记录、学习成果、开源贡献与个人活动，供人类、程序及 AI 访问和使用。

#### 一、设计原则

- **数据化（Quantification）**：以结构化数据记录个人学习、创作与成长。
- **开放性（Openness）**：使数据易于访问、引用与复用。
- **长期主义（Long-termism）**：持续积累数据，记录个人知识体系的演化。

#### 二、数据接口（Data APIs）

| 分类 | 文件 | 说明 | 数据结构与主要字段 |
| --- | --- | --- | --- |
| 知识体系 | [/api/posts.json](https://www.guofei.site/api/posts.json) | 全部技术文章索引 | 对象数组：`date`, `title`, `url`, `categories`, `tags` |
| 知识体系 | [/tags.json](https://www.guofei.site/tags.json) | **技术**目录索引 | `[[tag, [[title, url], …]], …]` |
| 知识体系 | [/reading.json](https://www.guofei.site/reading.json) | **视野**目录索引 | `[[领域, [[子领域, 字数, 条目列表], …]], …]` |
| 知识体系 | [/os.json](https://www.guofei.site/os.json) | **开源**作品与工具索引 | `[[category, [[title, url], …]], …]` |
| 学习成果 | [/api/book_list.json](https://www.guofei.site/api/book_list.json) | 阅读记录与书籍评价 | 对象数组：`书名`, `作者`, `出版商`, `读完时间`, `打分`, `简评`, `读书笔记` |
| 学习成果 | [/api/certification.json](https://www.guofei.site/api/certification.json) | 专业证书与课程学习成果 | 对象：`professional`, `mooc` 等分类；条目包含 `title`, `cat`, `org`, `date`, `image`, `link` 等 |
| 个人统计 | [/api/achievement.json](https://www.guofei.site/api/achievement.json) | 文章、阅读、GitHub 与知乎等综合统计 | 对象：`cnt_blog`, `cnt_book`, `cnt_reading_words_precision`, `followers`, `star_cnt`, `fork_cnt`, `zhihu_agree` 等 |
| 个人统计 | [/api/cnt_github_repo.json](https://www.guofei.site/api/cnt_github_repo.json) | GitHub 非 Fork 仓库统计，按 Star 数降序排列 | 对象数组：`name`, `html_url`, `description`, `stargazers_count`, `forks_count`, `language` |
| 个人统计 | [/get_data/steam.json](https://www.guofei.site/get_data/steam.json) | Steam 游戏库统计，含游戏时长与成就 | 对象：`summary`（`total_games`, `total_playtime` 等），`games`（`name`, `appid`, `playtime_forever`, `achieved`, `total_achievements` 等） |

#### 三、数据约定（Data Conventions）

- **访问方式**：HTTP GET，无须身份认证。
- **数据格式**：JSON，UTF-8 编码。
- **URL**：以 `/` 开头的站内路径，以 `https://www.guofei.site` 为根地址。
- **字段类型**：部分统计值以字符串存储；部分字段可能缺失，或为空字符串、空数组。以实际 JSON 为准。
- **兼容性**：数据结构可能随网站迭代调整，调用方应兼容可选字段。

**更新机制（Update Mechanism）**

| 更新方式 | 说明 |
| --- | --- |
| 构建时生成 | 技术文章、技术目录、视野目录及开源目录随 Jekyll 构建更新。网站在 main 分支推送时触发构建，也配置了每日 23:00 UTC（北京时间次日 07:00）的定时构建。 |
| 人工维护 | 书单、证书等原始数据由人工维护，在网站构建时生成对应 JSON。 |
| 自动采集 | GitHub 统计在网站构建前采集；Steam 数据由独立 GitHub Actions 工作流采集，配置为每周一 04:00（北京时间）执行，也可手动触发。综合统计汇集站内及外部数据，各字段的更新时效可能不同。 |

以上时间为计划执行时间，实际数据更新时间取决于任务执行及部署结果。

**字段含义与单位（Field Semantics & Units）**

| 接口 | 字段 | 含义 |
| --- | --- | --- |
| `posts.json` | `date` | 文章日期，YYYY-MM-DD |
| `reading.json` | 子领域数组的第 2 项（索引 1） | 对应子领域的字数 |
| `book_list.json` | `打分` | ❤ 的数量表示评分 |
| `achievement.json` | `cnt_reading_words_precision` | 阅读笔记字数，字符串 |
| `achievement.json` | `followers`, `star_cnt`, `fork_cnt` | GitHub 关注者数、Star 总数及 Fork 总数，字符串 |
| `achievement.json` | `star_cnt_str`, `fork_cnt_str` 等 | 格式化展示字符串，不宜直接用于数值运算 |
| `steam.json` | `summary.total_games` | 游戏总数 |
| `steam.json` | `summary.total_playtime`, `games[].playtime_forever` | 总游戏时长、单个游戏累计时长，单位为分钟 |
| `steam.json` | `games[].achieved`, `games[].total_achievements` | 已解锁成就数、成就总数 |

#### 四、使用示例（Usage Examples）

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
