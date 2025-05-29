# 📝 Writing Documentation

Clear documentation helps everyone: teammates, contributors, and your future self. This guide covers how to write, format, and organize documentation in this project.

---

## 📄 Where to Write Docs

- Use the **GitHub Wiki** for general knowledge, setup guides, architecture, etc.
- Use **code comments** (JSDoc/GoDoc) for inline technical documentation.
- Add **README.md files** inside important folders (e.g. `/components`, `/api`, etc.).

---

## 🧱 Formatting Guidelines

### ✅ Do:
- Use **headings** (`#`, `##`) to organize content
- Keep explanations **short and specific**
- Use **bullet points** and **code blocks** where needed
- Prefer **examples** over abstract theory

### ❌ Avoid:
- Walls of text without structure
- Overly generic info ("React is a JavaScript library…")

---

## 📚 Wiki Naming Conventions

- Use **Title Case** for wiki page titles (`Writing Documentation`, not `writing documentation`)
- Use **kebab-case** for internal links:  
  `[Writing Documentation](Writing-Documentation)`

---

## ✍️ Markdown Tips

```markdown
# H1 Title
## H2 Subtitle
**Bold**, _Italic_, `Inline Code`
```

```js
// Code block
const greet = () => console.log("Hello!");
```

---

## 🔁 When to Update Docs

- When changing a feature
- When adding new tools, APIs, or components
- When someone asks a question you answered — document it!

---

## 💡 Pro Tips

- Treat docs as part of the codebase.
- Ask someone new to read the docs — if they struggle, improve them.
- Document **why**, not just **how**.
