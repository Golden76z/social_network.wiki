# 🧪 Component Playground & shadcn/ui Guide

This guide explains how to use the `/playground` page as a live testbed for React components, and how to create components using **shadcn/ui** in a consistent, theme-aware, and maintainable way.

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

## 🎨 Theming with CSS Variables

The playground uses the following CSS variables:

- `--color-background`
- `--color-text`
- `--color-primary`
- `--color-border`

---

## ⚡ Creating Components with shadcn/ui
[Shadcn Components Library](https://ui.shadcn.com/docs/components)

**shadcn/ui** is a modern component system built with Tailwind and Radix. Use it for:

* Prebuilt UI elements
* Accessibility features
* Design token support

To set up:

```bash
npx shadcn-ui@latest init
```

Then install a component, like a button:

```bash
npx shadcn-ui@latest add button
```

Use it in your code:

```tsx
import { Button } from "@/components/ui/button";

<Button variant="default">Click Me</Button>
```