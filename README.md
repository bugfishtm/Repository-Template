# Example Repository

---

## Headings
```markdown
# H1
## H2
### H3
#### H4
##### H5
###### H6
```

---

## Text Formatting
```markdown
**bold**
*italic*
~~strikethrough~~
**_bold italic_**
***bold italic***
<sub>subscript</sub>
<sup>superscript</sup>
`inline code`
```

---

## Blockquotes
```markdown
> Single quote
> > Nested quote
> > > Deeply nested
```

---

## Horizontal Rules
```markdown
---
***
___
```

---

## Lists

**Unordered:**
```markdown
- Item
  - Nested
    - Deeper
* Also works
+ Also works
```

**Ordered:**
```markdown
1. First
2. Second
   1. Nested ordered
```

**Task Lists:**
```markdown
- [x] Done
- [ ] Not done
```

---

## Links
```markdown
[text](https://url.com)
[text](https://url.com "hover tooltip")
[reference style][ref-id]
[ref-id]: https://url.com

<!-- Auto-link -->
https://url.com
<https://url.com>

<!-- Anchor links to headings -->
[Go to section](#section-name)
```

---

## Images
```markdown
![alt text](https://url/image.png)
![alt text](https://url/image.png "tooltip")

<!-- With link -->
[![alt](image_url)](link_url)

<!-- Resize via HTML -->
<img src="url" width="200" height="100">

<!-- Centering -->
<p align="center">
  <img src="url">
</p>
```

---

## Code Blocks
````markdown
```python
print("hello")
```

```javascript
const x = 1;
```

```diff
- removed line
+ added line
```

```bash
echo "shell"
```
````
GitHub supports syntax highlighting for nearly every language via the language tag.

---

## Tables
```markdown
| Left | Center | Right |
|:-----|:------:|------:|
| A    |   B    |     C |
| D    |   E    |     F |
```

---

## Alerts (Callout Boxes) — Native since 2023
```markdown
> [!NOTE]
> Informational note.

> [!TIP]
> Helpful tip.

> [!IMPORTANT]
> Critical info.

> [!WARNING]
> Warning.

> [!CAUTION]
> Dangerous action warning.
```

---

## Collapsible Sections
```markdown
<details>
<summary>Click to expand</summary>

Content goes here. Markdown **works** inside.

</details>
```

---

## HTML (GitHub allows a subset)
```markdown
<br>          <!-- line break -->
<hr>          <!-- horizontal rule -->
<b>bold</b>
<i>italic</i>
<kbd>Ctrl</kbd>   <!-- keyboard key style -->
<mark>highlight</mark>
<pre>preformatted text</pre>

<!-- Alignment -->
<p align="left | center | right">text</p>
<div align="center">content</div>
```

---

## Footnotes
```markdown
Some text.[^1]

[^1]: This is the footnote.
```

---

## Emoji
```markdown
:rocket:  :white_check_mark:  :warning:  :fire:
```
Full list: [github.com/ikatyang/emoji-cheat-sheet](https://github.com/ikatyang/emoji-cheat-sheet)

---

## Badges (inline images, no external JS)
```markdown
![badge](https://img.shields.io/badge/label-message-color)
```
Rendered as SVG images — GitHub fetches and renders them natively.

---

## Mermaid Diagrams — Native since 2022
````markdown
```mermaid
graph TD;
    A-->B;
    B-->C;
```

```mermaid
sequenceDiagram
    Alice->>Bob: Hello
    Bob-->>Alice: Hi!
```

```mermaid
pie title Pets
    "Dogs" : 40
    "Cats" : 35
    "Birds" : 25
```
````
Supports: flowchart, sequence, class, state, ER, Gantt, pie, gitGraph, etc.

---

## Math (LaTeX) — Native since 2022
```markdown
Inline: $E = mc^2$

Block:
$$
\frac{d}{dx}(x^n) = nx^{n-1}
$$
```

---

## Mentions & References (auto-linked by GitHub)
```markdown
@username          <!-- user mention -->
#123               <!-- issue/PR reference -->
owner/repo#123     <!-- cross-repo reference -->
SHA (commit hash)  <!-- auto-links to commit -->
```

---

## Line Breaks
```markdown
Two spaces at end of line  
forces a line break.

Or use <br>
```

---

## Escaping
```markdown
\*  \#  \_  \`  \[  \]  \!
```

---

**What GitHub does NOT render natively:**
- CSS stylesheets
- JavaScript
- iframes
- Custom fonts
- `style=""` attributes (stripped for security)