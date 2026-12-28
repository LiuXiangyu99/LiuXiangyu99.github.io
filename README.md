# liuxiangyu99.github.io

个人网站，用 Jekyll 搭建，由 GitHub Pages 自动构建。推送到 `main` 分支后，网站会自动更新。

## 改内容

| 想改什么 | 改哪个文件 |
|---|---|
| 首页大标题、自我介绍、联系方式、照片 | `_data/profile.yml` |
| 动态 | `_data/news.yml` |
| 论文 | `_data/publications.yml` |
| 项目 | `_data/projects.yml` |
| 经历、教育、奖项、技能 | `_data/cv.yml` |
| 网站名称（也就是你的名字）、网址 | `_config.yml` |
| 照片、PDF 简历 | 放进 `assets/files/`，再到 `_data/profile.yml` 填路径 |
| 字体、颜色、间距 | `assets/css/site.css` |

`news`、`publications`、`projects`、`cv` 这几个文件里现在只有注释掉的示例，所以对应的栏目不显示。复制示例，去掉每行开头的 `# `，填上内容，栏目就会自动出现。大标题和自我介绍留空（`""`）时也不显示。

如果文字里有英文冒号加空格（`: `），要用双引号把整段文字括起来，例如 `title: "Part one: the start"`。

## 写博客

在 `_posts/` 里新建一个文件，文件名格式是 `年-月-日-英文标题.md`，例如 `2027-01-05-my-first-post.md`：

```markdown
---
title: My first post
summary: One line for the list of posts.
---

正文用 Markdown 写。
```

`_posts/2026-12-28-how-to-write-a-post.md` 是格式示例，开头写了 `published: false`，所以不会出现在网站上。

## 在自己电脑上预览（可选）

需要先安装 Ruby。

```bash
bundle install
bundle exec jekyll serve
```

然后打开 http://localhost:4000 。

## 字体

Newsreader，SIL Open Font License，许可证见 `assets/fonts/LICENSE.txt`。
