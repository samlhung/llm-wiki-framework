# Wiki Page Schema

Wiki pages must start with YAML frontmatter:

```yaml
---
title: ""
page_type: "source|author|entity|concept|place|date|claim|query|synthesis"
status: "draft|reviewed|stable"
created: "YYYY-MM-DD"
updated: "YYYY-MM-DD"
sources: []
domains: []
tags: []
---
```

Required body sections depend on `page_type`, but every page must include:

- a clear first paragraph defining the subject;
- links to related wiki pages;
- citations to promoted source pages for material claims;
- an `Open Queries` section when uncertainty exists.

Use wiki links with relative Markdown links. Keep filenames lowercase, hyphenated, and stable.
