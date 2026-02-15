# Blog Cheatsheet - The Pseudocodeus

## Quick Commands

```bash
# Create new post (drafts default)
task new-post POST=my-post-title

# Preview with drafts
task build-drafts

# Build for production
hugo
```

## Post Workflow

```
Input:  idea → title slug
Process: hugo new → edit → preview → publish
Output:  content/posts/{slug}.md
```

### 1. Create

```bash
task new-post POST=why-poker-improves-decisions
```

Creates: `content/posts/why-poker-improves-decisions.md`

### 2. Edit

```toml
+++
date = '2026-02-15T10:00:00Z'
draft = true                    # false to publish
title = 'Why Poker Improves Decisions'
tags = ['poker', 'decisions']   # optional
+++

Content here...
```

### 3. Preview

```bash
task build-drafts
# Opens http://localhost:1313
```

### 4. Publish

Change `draft = true` → `draft = false`

```bash
hugo                    # builds to public/
git add . && git commit -m "new post: title"
git push
```

## Front Matter Template

```toml
+++
date = '2026-02-15T10:00:00Z'
draft = true
title = 'Post Title Here'
tags = ['tag1', 'tag2']
+++
```

## File Naming

Pattern: `{slug}.md` or `{slug}-{date}.md`

Examples:

- `why-poker-improves-decisions.md`
- `learning-by-doing-02-15-2026.md`

## Your Tags (from posts)

Use consistent tags across posts for better navigation.

## Directory Structure

```
content/
└── posts/           # Blog posts go here
    ├── my-first-post.md
    └── a-decision-making-story-12-20-2025.md
```

## Config Reference

- Theme: `typo`
- Home collection: `posts`
- Date format: `2 Jan 2006`
- Syntax highlight: `algol`
