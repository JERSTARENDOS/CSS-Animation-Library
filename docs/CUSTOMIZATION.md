# 🎨 Customization Guide

This guide explains how to customize the CSS Animation Library to match your project's needs.

## Table of Contents

1. [Customizing with SCSS Variables](#customizing-with-scss-variables)
2. [Creating Custom Animations](#creating-custom-animations)
3. [Adding Custom Durations](#adding-custom-durations)
4. [Modifying Colors and Effects](#modifying-colors-and-effects)
5. [Building Your Custom CSS](#building-your-custom-css)
6. [Performance Tuning](#performance-tuning)

---

## Customizing with SCSS Variables

The easiest way to customize the library is by modifying the variables in `scss/_variables.scss`.

### Changing Default Durations

```scss
// Original
$duration-xs: 300ms;
$duration-sm: 500ms;
$duration-md: 800ms;
$duration-lg: 1200ms;
$duration-xl: 1500ms;

// Customize for your project (e.g., faster animations)
$duration-xs: 150ms;
$duration-sm: 300ms;
$duration-md: 500ms;
$duration-lg: 800ms;
$duration-xl: 1000ms;
```

### Changing Default Delays

```scss
// Original
$delay-xs: 100ms;
$delay-sm: 200ms;
$delay-md: 400ms;
$delay-lg: 600ms;

// Custom delays
$delay-xs: 50ms;
$delay-sm: 100ms;
$delay-md: 200ms;
$delay-lg: 400ms;
```

### Changing Timing Functions

```scss
// Original
$ease-linear: linear;
$ease-ease: ease;
$ease-ease-in: ease-in;
$ease-ease-out: ease-out;
$ease-ease-in-out: ease-in-out;
$ease-custom: cubic-bezier(0.34, 1.56, 0.64, 1);

// Custom timing functions
$ease-custom: cubic-bezier(0.25, 0.46, 0.45, 0.94);  // Smooth easing
```

### Changing Colors

```scss
// Default colors
$primary-color: #3498db;
$secondary-color: #2ecc71;
$accent-color: #e74c3c;
$light-color: #ecf0f1;
$dark-color: #2c3e50;

// Custom brand colors
$primary-color: #007bff;      // Your brand blue
$secondary-color: #28a745;    // Your brand green
$accent-color: #dc3545;       // Your brand red
```

---

## Creating Custom Animations

Add your custom animations in `scss/_animations.scss` or create a new file.

### Basic Custom Animation

```scss
// Add to scss/_animations.scss
@keyframes slideInDiagonal {
  from {
    opacity: 0;
    transform: translateX(-50px) translateY(-50px);
  }
  to {
    opacity: 1;
    transform: translateX(0) translateY(0);
  }
}
```

### Creating Custom Utility Class

In `scss/_utilities.scss`:

```scss
.animate-slideInDiagonal {
  animation: slideInDiagonal $duration-md $ease-ease-out;
}
```

### Using Your Custom Animation

```html
<div class="animate-slideInDiagonal">
  Slides in diagonally!
</div>
```

---

## Adding Custom Durations

Create duration modifiers for specific use cases.

### Add to `scss/_utilities.scss`:

```scss
// Ultra-fast animations
.animate-duration-ultra-fast {
  animation-duration: 150ms;
}

// Slow motion animations (for marketing/showcase)
.animate-duration-slow-motion {
  animation-duration: 2000ms;
}

// Custom value
.animate-duration-custom {
  animation-duration: 900ms;
}
```

Usage:

```html
<div class="animate-bounce animate-duration-slow-motion">
  Bounces in slow motion
</div>
```

---

## Modifying Colors and Effects

### Customize Glow Color

In `scss/_animations.scss`, modify the `glow` animation:

```scss
@keyframes glow {
  0%, 100% {
    box-shadow: 0 0 5px rgba($primary-color, 0.5);  // Uses variable
  }
  50% {
    box-shadow: 0 0 20px rgba($primary-color, 0.8);
  }
}
```

### Create a Red Glow Variant

```scss
// Add custom glow variations
@keyframes glowRed {
  0%, 100% {
    box-shadow: 0 0 5px rgba(255, 0, 0, 0.5);
  }
  50% {
    box-shadow: 0 0 20px rgba(255, 0, 0, 0.8);
  }
}

.animate-glowRed {
  animation: glowRed $duration-md $ease-ease-in-out infinite;
}
```

### Create a Green Glow Variant

```scss
@keyframes glowGreen {
  0%, 100% {
    box-shadow: 0 0 5px rgba($secondary-color, 0.5);
  }
  50% {
    box-shadow: 0 0 20px rgba($secondary-color, 0.8);
  }
}

.animate-glowGreen {
  animation: glowGreen $duration-md $ease-ease-in-out infinite;
}
```

---

## Building Your Custom CSS

### Install Sass

```bash
npm install sass --save-dev
```

### Build Once

```bash
npm run build
```

### Watch for Changes

```bash
npm run watch
```

### Build Minified Version

```bash
npm run build:minify
```

---

## Performance Tuning

### Optimize Your Custom Animations

1. **Use Hardware Acceleration:**

```scss
@keyframes myCustomAnimation {
  from {
    opacity: 0;
    transform: translateY(20px);
    will-change: transform, opacity;
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
```

2. **Reduce Keyframe Complexity:**

```scss
// ❌ Too many keyframes
@keyframes slowPulse {
  0%, 100% { transform: scale(1); }
  10% { transform: scale(1.05); }
  20% { transform: scale(1.1); }
  30% { transform: scale(1.15); }
  // ... many more
}

// ✅ Simpler is faster
@keyframes simplePulse {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.1); }
}
```

3. **Disable Animations on Small Screens:**

```scss
@media (max-width: 768px) {
  .animate-bounce {
    animation: none;  // Disable for mobile
  }
}
```

---

## Advanced: Creating a Theme

Create a theme file to override variables for different contexts.

### Create `scss/_theme-dark.scss`

```scss
// Dark theme colors
$primary-color: #0d88d4;
$secondary-color: #10b981;
$accent-color: #f87171;
$light-color: #1f2937;
$dark-color: #f3f4f6;

$duration-md: 600ms;  // Faster animations for dark theme
```

### Create `scss/_theme-light.scss`

```scss
// Light theme colors
$primary-color: #3498db;
$secondary-color: #2ecc71;
$accent-color: #e74c3c;
$light-color: #ecf0f1;
$dark-color: #2c3e50;

$duration-md: 800ms;  // Slower animations for light theme
```

### Use in Main File

```scss
// scss/main.scss
@import 'variables';

// Import theme based on context
@import 'theme-light';  // or 'theme-dark'

@import 'animations';
@import 'utilities';
```

---

## Example: Complete Custom Setup

Here's a complete example of a customized setup:

### Step 1: Modify Variables

**scss/_variables.scss:**
```scss
// Brand colors
$primary-color: #ff6b35;
$secondary-color: #004e89;

// Fast animations
$duration-sm: 300ms;
$duration-md: 500ms;
$duration-lg: 800ms;

// Custom timing
$ease-custom: cubic-bezier(0.68, -0.55, 0.265, 1.55);
```

### Step 2: Add Custom Animation

**scss/_animations.scss:**
```scss
@keyframes brandPulse {
  0%, 100% {
    transform: scale(1);
    color: $primary-color;
  }
  50% {
    transform: scale(1.15);
    color: $secondary-color;
  }
}
```

### Step 3: Add Custom Utility

**scss/_utilities.scss:**
```scss
.animate-brandPulse {
  animation: brandPulse $duration-md $ease-custom infinite;
}
```

### Step 4: Build

```bash
npm run build
```

### Step 5: Use in HTML

```html
<div class="animate-brandPulse">
  Brand Animation!
</div>
```

---

## Tips & Best Practices

✅ **Do:**
- Use SCSS variables for consistency
- Test animations at different speeds
- Consider mobile performance
- Use GPU-accelerated properties (transform, opacity)
- Document your custom animations

❌ **Don't:**
- Over-complicate keyframe animations
- Use expensive properties (box-shadow, blur in keyframes)
- Create too many animation duration variants
- Animate position or size properties (use transform instead)
- Forget to minify for production

---

## Troubleshooting

### Animations Not Showing

```scss
// Make sure animation is applied with timing
.animate-custom {
  animation: customAnimation 800ms ease-out;  // Need duration and timing
}
```

### Animations Too Slow/Fast

Adjust in variables:
```scss
$duration-md: 500ms;  // Decrease for faster
```

### Performance Issues

Use GPU acceleration:
```scss
.animate-rotation {
  animation: rotate 1s linear infinite;
  will-change: transform;
  backface-visibility: hidden;  // GPU optimization
}
```

---

For more information, see the main [README.md](../README.md).
