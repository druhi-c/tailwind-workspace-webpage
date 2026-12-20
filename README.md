# Tailwind Hero Landing Page – Project Workspace

A hero landing page for "Project", a digital workspace platform with AI tools. Built with **Tailwind CSS (CDN)** and no custom CSS, to practise the positioning utilities `relative`, `absolute`, `sticky` and `fixed`.

## Files

```
index.html   # the whole page
README.md    # this file
```

## How to run

1. Download or clone the project folder.
2. Open `index.html` in any browser (or use VS Code's Live Server).
3. An internet connection is needed, because Tailwind and the placeholder images load from the web.

Tailwind is added with one line in the `<head>`:

```html
<script src="https://cdn.tailwindcss.com"></script>
```

## What the page includes

| Section | Description | Key utilities |
|---|---|---|
| Navbar | Logo "✦ Project" on the left; Product, Solutions, Resources, Pricing, Log in and a "Get AI free" button on the right | `sticky top-0 z-50` |
| Hero | Light orange to white gradient, centered headline "Write, plan, share. With AI at your side.", and a description | `bg-gradient-to-b from-orange-100 to-white`, `text-center` |
| CTA buttons | "Get AI free →" and "Request a demo", aligned horizontally with a gap | `relative`, `absolute` (arrow), `flex gap-4` |
| Dashboard preview | Main dashboard image centered inside a relative parent | `relative` parent, `absolute left-1/2 -translate-x-1/2` |
| Floating cards | Tasks (📋 "12 tasks completed today"), Project Status (✓ "On Track"), Team Activity (avatars, "+5 online") | `absolute`, `z-20`, `shadow-lg` |
| Chat widget | 💬 button pinned to the bottom-right corner | `fixed bottom-6 right-6 z-50` |

## Notes

- Only Tailwind utility classes are used (spacing `p-`/`m-`, colors `bg-`/`text-`, positioning). There is no `<style>` block and no CSS file.
- The dashboard image and avatars are placeholders (picsum.photos and pravatar.cc). They can be replaced with any image URL.
- Middle navbar links are hidden on small screens so the navbar fits on mobile.
