# Sample test
A quick tour of what Trail MD renders. Click any line to see its syntax. #sample #demo

## Text styles
Plain, **bold**, *italic*, ~~strikethrough~~, ==highlight==, `inline code` and a [link](https://example.com). Bare links work too: https://example.com
A link to another note looks like [Welcome](Welcome.md) and opens that note when clicked. A link to a note that does not exist, like [missing](missing.md), is dimmed. %%This comment is hidden unless you click it.%%

## Lists
- Bullet one
	- Nested bullet
		- Deeper bullet
- Bullet two

1. First
2. Second
	1. Nested number
3. Third

a. Lettered
b. Also lettered

- [ ] Open task
- [x] Finished task (click the box to toggle)
	- [ ] Nested task

## Quotes and callouts
> A plain quote.
>> A nested quote.

> [!note]
> A note callout.

> [!tip] Custom title
> Tips can have their own title.

> [!warning]
> Watch out for this.

> [!question]+ Foldable style
> Obsidian-style callout markers are understood.

## Table
Click a cell and type. Tab moves to the next cell, and Tab in the last cell adds a row.

| Feature | Status | Notes |
|:--|:-:|--:|
| **Tables** | Works | Edit in place |
| Callouts | Works | 13 types |
| Mermaid | Needs internet | See below |

## Code
```js
function hello(name) {
	return `Hello, ${name}!`;
}
```

## Footnotes
Trail MD supports footnotes.[^1] Inline ones too.^[This is an inline footnote.]

[^1]: This is the footnote text.

## Diagrams and maths
```mermaid
graph LR
A[Write] --> B[Preview]
B --> C[Export]
```

$$
\int_0^1 x^2\,dx = \frac{1}{3}
$$

---
## Headings fold
Use the arrow beside any heading to fold it. Right-click for Fold all.
### Level 3
#### Level 4
