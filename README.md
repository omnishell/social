```python
                               /00           /00
                              |__/          | 00
  /0000000  /000000   /0000000 /00  /000000 | 00
 /00_____/ /00__  00 /00_____/| 00 |____  00| 00
|  000000 | 00  \ 00| 00      | 00  /0000000| 00
 \____  00| 00  | 00| 00      | 00 /00__  00| 00
 /0000000/|  000000/|  0000000| 00|  0000000| 00
|_______/  \______/  \_______/|__/ \_______/|__/
```

# About

`social` is a social media content, template, and publishing tool for the [Omni framework](https://github.com/omnishell/omni). It manages post drafts, reusable templates, and publishing and interactions on LinkedIn from Markdown files with YAML frontmatter.

# Install

## Dependencies

- `bash`, `awk`, `curl`, `base64`, `cksum`
- Optional: `nc` (OAuth callback listener), `xdg-open` (open authorization URL)

## Installation

```bash
omni providers install omni
omni tools use social --provider omni
```

# Basic Usage

```bash
# Configure a LinkedIn platform
social platform set work -t linkedin --token "$LINKEDIN_ACCESS_TOKEN"

# Register a content directory and create a post
social content set posts ~/posts
social content new launch -d posts

# Publish the post
social publish launch -d posts
```

# Docs

For more details, see [docs/](docs/) or execute `omni doc social`.
