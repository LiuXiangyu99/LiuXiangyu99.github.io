---
title: How to write a post
summary: A sample post that shows the formatting you can use. Delete it when you publish your own.
---

Every post is one text file in the `_posts` folder. The file name sets the date and the address: `2026-12-28-how-to-write-a-post.md` becomes `/blog/2026/how-to-write-a-post/`.

## Start with a title

The lines between the dashes at the top of the file hold the title and a one-line summary. The summary shows up in the list of posts.

```yaml
---
title: How to write a post
summary: A sample post that shows the formatting you can use.
---
```

## Then write in Markdown

You can use *italics*, **bold** and [links](https://www.markdownguide.org/basic-syntax/). Lists work too:

- Leave an empty line before the list.
- Start each line with a dash.

> Quotes start with a greater-than sign.

Code keeps its spacing and gets colours:

```python
def greet(name):
    # Say hello to one reader
    return f"Hello, {name}!"
```

Tables line up on their own:

| Folder | What goes in it |
|---|---|
| `_posts` | Blog posts |
| `_data` | Papers, projects, CV and contact details |
| `assets/files` | Photos and PDFs |
