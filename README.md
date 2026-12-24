# Session 01 – First HTML Page

**The first page of the course: the six heading levels and a paragraph, written by hand in a code editor and opened in the browser.**

![HTML5](https://img.shields.io/badge/HTML5-1f2937?style=flat-square)

🔗 **Live demo:** [https://gaber111.github.io/Session-01/](https://gaber111.github.io/Session-01/)

## 📖 1. Project Overview

Session 01 was about the tools before the page: create a file with an `.HTML` extension, type the tags by hand, save it, then open it in the browser to see what those tags do.

The page itself is deliberately small. It prints the same sentence at each of the six heading levels, `h1` down to `h6`, so the size each level gives can be compared side by side, then adds one paragraph of placeholder text underneath. There is no stylesheet yet, so everything on screen is the browser's own default styling.

## 📁 2. Project Structure

```text
📦 Session-01
 ┗ 📂 Session 01/
   ┣ 📜 Creativa Front End - Task 01.HTML
   ┣ 📜 Code Editor Task 01.png
   ┗ 📜 Output Task 01.png
```

### File Description

| File | Description |
| --- | --- |
| `Creativa Front End - Task 01.HTML` | The page: six headings and one paragraph. |
| `Code Editor Task 01.png` | The file open in the code editor, as it was written. |
| `Output Task 01.png` | The same file rendered in the browser. |

## 🛠️ 3. What the Page Uses

| Tag | What it does here |
| --- | --- |
| `h1` … `h6` | The six heading levels, each holding the same text so the difference in size is easy to see. |
| `p` | One paragraph of placeholder text below the headings. |

```html
<h1>Hello World</h1>
<h2>Hello World</h2>
<h3>Hello World</h3>
<h4>Hello World</h4>
<h5>Hello World</h5>
<h6>Hello World</h6>

<p>Lorem ipsum dolor sit amet consectetur adipisicing elit. ...</p>
```

## 🖼️ 4. Output

![Task 01 output](Session%2001/Output%20Task%2001.png)

## ▶️ 5. How to Run

Open `Session 01/Creativa Front End - Task 01.HTML` in any browser. Double-clicking the file is enough; there is nothing to install and no build step.

## 📝 6. What I Learned

- An HTML file is plain text. The extension and the tags are what make the browser treat it as a page.
- The six heading levels are a hierarchy, not six font sizes to pick from.
- In this first file the headings sit inside `<head>` instead of `<body>`. The browser displays them anyway, which is why the markup has to be read back in the code: a page that looks right on screen can still be structured wrongly.
