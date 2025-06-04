# 🎨 Tailwind CSS Basics & Comparison with Vanilla CSS

Tailwind CSS is a utility-first CSS framework that lets you style elements by applying **predefined classes directly in your HTML/TSX**. It eliminates the need to write custom CSS for common styling patterns.

---

## 📌 What Is Tailwind CSS?

- ✅ **Utility-first**: Style directly in your markup with utility classes like `p-4`, `bg-blue-500`, `text-center`.
- ✅ **Responsive & Theme-aware**: Built-in support for responsive, dark mode, and theming.
- ✅ **No naming required**: Avoids creating and naming custom CSS classes.

---

## 🔁 Tailwind vs. Vanilla CSS

| Style        | Vanilla CSS                                      | Tailwind CSS              |
|--------------|---------------------------------------------------|---------------------------|
| Padding      | `padding: 1rem;`                                  | `p-4`                     |
| Margin top   | `margin-top: 2rem;`                               | `mt-8`                    |
| Background   | `background-color: #3b82f6;`                      | `bg-blue-500`             |
| Font weight  | `font-weight: bold;`                              | `font-bold`               |
| Text align   | `text-align: center;`                             | `text-center`             |
| Rounded      | `border-radius: 0.5rem;`                          | `rounded-lg`              |
| Display      | `display: flex;`                                  | `flex`                    |
| Flex center  | `display: flex; justify-content: center; align-items: center;` | `flex justify-center items-center` |
| Hover color  | `:hover { background-color: #2563eb; }`           | `hover:bg-blue-600`       |
| Responsive   | `@media (min-width: 768px) { font-size: 1.25rem; }` | `md:text-xl`              |

For a full list of conversions and quick references, see:  
👉 [Tailwind CSS Cheat Sheet (Nerdcave)](https://nerdcave.com/tailwind-cheat-sheet)

---

## 🧠 Key Concepts

### 📏 Spacing Scale
Tailwind uses a **4px base spacing scale**:
- `p-1` = 0.25rem (4px)
- `p-4` = 1rem (16px)
- `p-8` = 2rem (32px)

### 🎯 Responsive Prefixes
Add breakpoints like so:
- `sm:text-sm` → Applies on `min-width: 640px`
- `md:p-6` → Applies on `min-width: 768px`

### 🌘 Dark Mode
Use `dark:` prefix:
```html
<div class="bg-white dark:bg-black text-black dark:text-white">...</div>
```

### 🎨 Custom Colors with Variables
Tailwind supports CSS variables too. Example:

```css
:root[data-theme="light"] {
  --color-primary: #7c3aed;
}
```

```html
<div class="text-[var(--color-primary)]">Hello</div>
```

---

## ⚡ Pros of Tailwind

- 🔄 **Faster development** — no switching between HTML and CSS
- 🎨 **Consistent design** — enforced spacing, colors, typography
- 📦 **No unused styles** — PurgeCSS removes unused classes automatically
- 🛠️ **Highly customizable** — override config in `tailwind.config.js`

---

## 🛠 Example Component

**Vanilla CSS:**

```css
.card {
  background-color: #f1f5f9;
  padding: 1.5rem;
  border-radius: 0.75rem;
  text-align: center;
}
```

```html
<div class="card">Hello</div>
```

**Tailwind:**

```html
<div class="bg-slate-100 p-6 rounded-xl text-center">Hello</div>
```

Happy building! 🎉