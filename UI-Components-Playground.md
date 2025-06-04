# 🧪 Component Playground & shadcn/ui Guide

This guide explains how to use the `/playground` page as a live testbed for React components, and how to create components using **shadcn/ui** in a consistent, theme-aware, and maintainable way.
---

[Shadcn Components](https://ui.shadcn.com/docs/components)

---

## 🔬 What Is the Component Playground?

The `/playground` page is a developer tool for quickly testing UI components in isolation. It features:

- 📍 **Position control** (center, top-left, etc.)  
- 🎨 **Theme awareness** using `--color-*` CSS variables  
- 🧱 Easy drop-in space to test layout, spacing, responsiveness, etc.

**File Location:**  
`/pages/playground.tsx`

---

## 🛠️ Using the Playground

To test your component:

1. Open `/pages/playground.tsx`
2. Replace the placeholder content:

    ```tsx
    <p className="text-xl font-bold text-center">🧪 Your Component</p>
    ```

    with:

    ```tsx
    <MyCustomComponent />
    ```

3. Import your component:

    ```tsx
    import MyCustomComponent from "@/components/MyCustomComponent";
    ```

4. Run the dev server:

    ```bash
    npm run dev
    ```

Then open `http://localhost:3000/playground` in your browser.

---

## 🎮 Position Controls

Use the buttons at the top to test how your component behaves in different positions:

| Button Label   | Position Class                  |
|----------------|----------------------------------|
| `center`       | `justify-center items-center`   |
| `top-left`     | `justify-start items-start`     |
| `top-right`    | `justify-end items-start`       |
| `bottom-left`  | `justify-start items-end`       |
| `bottom-right` | `justify-end items-end`         |

---

## 🎨 Theming with CSS Variables

The playground uses the following CSS variables:

- `--color-background`
- `--color-text`
- `--color-primary`
- `--color-border`

Define them in `globals.css`:

```css
:root[data-theme='light'] {
  --color-background: #ffffff;
  --color-text: #1a1a1a;
  --color-primary: #7c3aed; /* purple-600 */
  --color-border: #e5e7eb;  /* gray-200 */
}

:root[data-theme='dark'] {
  --color-background: #0f172a;
  --color-text: #f1f5f9;
  --color-primary: #8b5cf6; /* purple-500 */
  --color-border: #334155;  /* gray-700 */
}
