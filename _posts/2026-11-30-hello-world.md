---
layout: post
title: "Hello, world"
excerpt: "A first post to check that the blog works: headings, code, quotes, images and lists."
---

This is the first post. Every Markdown file in `_posts/` named `YYYY-MM-DD-title.md` becomes a post, and the home page lists them newest first.

## A section heading

Paragraphs are set in light Helvetica on a narrow 800px column. Inline code looks like `x = np.dot(W, h)`, and blocks get the pale blue box:

```python
def step(x, h, W_xh, W_hh):
    return np.tanh(np.dot(W_hh, h) + np.dot(W_xh, x))
```

> Quotes come out large, grey and italic with a rule on the left.

### A smaller heading

- one point
- another point

<div class="imgcap">
<img src="{{ "/assets/rssicon.svg" | relative_url }}" width="80">
<div class="thecap">An image with a caption, using the <code>imgcap</code> class.</div>
</div>
