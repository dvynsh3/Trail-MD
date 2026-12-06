# Sample
Every text option Trail MD understands. Click any line to see its syntax. #sample #demo

## Headings
# Heading 1
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5
###### Heading 6

## Text styles
Plain, **bold**, *italic*, ***bold italic***, ~~strikethrough~~, ==highlight== and `inline code`.
A link to the web: [Example](https://example.com). Bare links work too: https://example.com
A link to another note: [Walkthrough](Walkthrough.md). A note that does not exist, like [missing](missing.md), is dimmed; double-click it to create it.
%%This comment is hidden unless you click the line.%%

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

## Tasks
- [ ] Open task
- [x] Finished task
	- [ ] Nested task

## Quotes
> A plain quote.
>> A nested quote.
> - A list inside a quote

## Callouts
> [!note]
> A note.

> [!info]
> Some information.

> [!todo]
> Something to do.

> [!abstract]
> A summary.

> [!tip] Custom title
> Tips can have their own title.

> [!success]
> It worked.

> [!question]
> A question?

> [!warning]
> Watch out.

> [!failure]
> It failed.

> [!danger]
> Careful.

> [!bug]
> A bug report.

> [!example]
> An example.

> [!quote]
> Someone said this.

## Tables
Click a cell and type. Tab moves on, and Tab in the last cell adds a row.

| Left | Centre | Right |
|:--|:-:|--:|
| **Bold** | *Italic* | `Code` |
| ==Highlight== | ~~Strike~~ | [Link](https://example.com) |

## Code
```js
function hello(name) {
	return `Hello, ${name}!`;
}
```

## Footnotes
A sentence with a footnote.[^1] And an inline one.^[Written right in the text.]

[^1]: This is the footnote text.

## Diagrams and maths
Diagrams and maths need an internet connection the first time they are shown.

```mermaid
graph LR
A[Write] --> B[Preview]
B --> C[Export]
```

$$
\int_0^1 x^2\,dx = \frac{1}{3}
$$

## Rules
Three or more dashes, stars or underscores make a horizontal rule.

---

Done. Delete this note whenever you like.
