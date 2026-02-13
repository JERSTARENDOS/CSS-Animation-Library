# 🎯 Quick Start Guide

Welcome to CSS Animation Library! Get started in 60 seconds.

## Installation

### Method 1: Direct HTML Link (Easiest)

```html
<link rel="stylesheet" href="path/to/css/main.css">
```

### Method 2: Use Minified Version (Production)

```html
<link rel="stylesheet" href="path/to/css/main.min.css">
```

### Method 3: SCSS Import (Customizable)

```scss
@import 'path/to/scss/main';
```

---

## 5-Minute Example

### Step 1: Add HTML

```html
<!DOCTYPE html>
<html>
<head>
  <link rel="stylesheet" href="css/main.css">
</head>
<body>
  <div class="animate-fadeInUp">
    Hello, Animated World! 👋
  </div>
</body>
</html>
```

### Step 2: Done! 🎉

Your element now fades in with an upward motion.

---

## Most Popular Animations

Quick reference for the 10 most useful animations:

| Animation | Class | Effect |
|-----------|-------|--------|
| Fade In | `.animate-fadeIn` | Smooth opacity fade |
| Slide Up | `.animate-slideInUp` | Slide from bottom |
| Bounce | `.animate-bounce` | Bouncy jumping motion |
| Rotate | `.animate-rotate` | Continuous spinning |
| Scale Up | `.animate-scaleUp` | Enlarges element |
| Zoom In | `.animate-zoomIn` | Scale + opacity entrance |
| Flip | `.animate-flipInX` | 3D flip effect |
| Shake | `.animate-shake` | Shaking motion |
| Float | `.animate-float` | Floating effect |
| Pulse | `.animate-pulse` | Pulsing scale |

---

## Common Customizations

### Make Animation Faster

Add `.animate-duration-sm` (500ms instead of 800ms):

```html
<div class="animate-fadeInUp animate-duration-sm">
  Faster animation
</div>
```

### Add Delay

Add `.animate-delay-sm` (200ms delay):

```html
<div class="animate-fadeInUp animate-delay-sm">
  Delayed animation
</div>
```

### Make Infinite

Add `.animate-infinite`:

```html
<div class="animate-bounce animate-infinite">
  Bounces forever
</div>
```

### Change Timing

Add `.animate-linear` or `.animate-ease-in-out`:

```html
<div class="animate-rotate animate-linear animate-infinite">
  Linear rotation
</div>
```

---

## Common Use Cases

### Button Hover Effect

```html
<button class="animate-pulse">Click Me</button>

<style>
  button:hover {
    animation: bounce 600ms ease-in-out;
  }
</style>
```

### Loading Spinner

```html
<div class="animate-rotate animate-infinite">
  ⏳
</div>
```

### Page Load Animation

```html
<div class="animate-fadeInUp animate-fill-forwards">
  Page content
</div>
```

### List of Staggered Items

```html
<ul>
  <li class="animate-slideInLeft" style="animation-delay: 0ms;">Item 1</li>
  <li class="animate-slideInLeft" style="animation-delay: 100ms;">Item 2</li>
  <li class="animate-slideInLeft" style="animation-delay: 200ms;">Item 3</li>
</ul>
```

---

## View Live Demo

Open `index.html` in your browser to see all 65+ animations in action!

---

## Next Steps

- 📖 Read [README.md](../README.md) for all 65+ animations
- 🎨 See [CUSTOMIZATION.md](./CUSTOMIZATION.md) for advanced customization
- 🚀 Check [ADVANCED.md](./ADVANCED.md) for JavaScript integration

---

## Need Help?

### Animation not showing?
1. Make sure CSS file is linked correctly
2. Check browser DevTools (F12) for errors
3. Verify animation class name is spelled correctly

### Want to customize colors/timing?
1. Edit variables in `scss/_variables.scss`
2. Run `npm run build`
3. New CSS will be generated

### Want to add custom animations?
1. Add `@keyframes` to `scss/_animations.scss`
2. Add utility class to `scss/_utilities.scss`
3. Run `npm run build`

---

**Happy Animating!** 🎨✨
