# Styling with Frontmatter

## What is frontmatter

Frontmatter is a small snippet of [YAML](https://en.wikipedia.org/wiki/YAML) that you can add to the top of your notes that adds additional context about the note. Currently, Obsidian understands 2 frontmatter entries – aliases and tags.

```md
---
aliases:
  - First Day at Job
tags:
  - important
  - work
  - todo
---
```

## Using frontmatter for styling

The calendar plugin will look at the frontmatter of your notes and add that metadata to the table. This means, you can use CSS snippets that target the calendar days themselves.

### Why?

Here are some basic use cases that might be interesting to you. You could use it to temporarily "flag" important days you need to review. You could "star" deadlines or project end dates. You could mark holidays or parties! For past days, maybe you just want to show when you got your new dog! Hopefully this gives you an idea for how versatile this feature can be. If you have any other ideas or cool use cases for it, feel free to send them my way!

Make sure to check out the [Example Tag Recipes](https://github.com/liamcain/obsidian-calendar-plugin/wiki#tag-recipes-)!