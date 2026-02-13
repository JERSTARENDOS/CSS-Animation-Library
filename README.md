# 🎨 CSS Animation Library

A lightweight, highly customizable collection of **smooth, performant CSS animations** ready to use in any project. No dependencies, pure CSS/SASS with GPU acceleration support.

> **Build beautiful animations with just a class name.**

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![Size](https://img.shields.io/badge/minified-~25kb-brightgreen.svg)

---

## ✨ Features

- 🚀 **65+ Pre-built Animations** - Fade, Bounce, Slide, Zoom, Rotate, Flip, and more
- ⚡ **High Performance** - GPU-accelerated with `will-change` optimization
- 🎯 **Lightweight** - Minimal CSS, no JavaScript dependencies
- 🎨 **Highly Customizable** - SASS variables and modifier classes
- 📱 **Responsive** - Works on all devices and browsers
- 💪 **Well-documented** - Easy-to-use class names and examples
- 🔧 **Flexible** - Control duration, delay, timing, and direction

---

## 📦 Installation

### Direct Link in HTML

```html
<link rel="stylesheet" href="css/main.css">
```

### NPM Installation (Coming Soon)

```bash
npm install css-animation-library
```

### Download Source

Clone or download the repository and use the `scss` or `css` files in your project.

---

## 🚀 Quick Start

### Basic Usage

Simply add the animation class to any HTML element:

```html
<div class="animate-fadeIn">This element fades in</div>
```

### With Modifiers

Customize animations with modifier classes:

```html
<!-- Fade in with slower duration -->
<div class="animate-fadeInUp animate-duration-lg">Slower fade in</div>

<!-- Bounce with delay -->
<div class="animate-bounce animate-delay-sm">Delayed bounce</div>

<!-- Continuous rotation -->
<div class="animate-rotate animate-infinite">Spinning</div>
```

---

## 📚 Available Animations

### Fade Animations
- `animate-fadeIn` - Fade in with opacity
- `animate-fadeOut` - Fade out
- `animate-fadeInDown` - Fade in from top
- `animate-fadeInUp` - Fade in from bottom
- `animate-fadeInLeft` - Fade in from left
- `animate-fadeInRight` - Fade in from right
- `animate-fadeOutDown`, `animate-fadeOutUp`, `animate-fadeOutLeft`, `animate-fadeOutRight`

### Bounce Animations
- `animate-bounce` - Bouncy jumping motion
- `animate-bounceIn` - Entrance with bounce effect
- `animate-bounceInDown` - Bounce in from top
- `animate-bounceInUp` - Bounce in from bottom
- `animate-bounceOut` - Exit with bounce

### Slide Animations
- `animate-slideInLeft` - Slide in from left
- `animate-slideInRight` - Slide in from right
- `animate-slideInUp` - Slide in from bottom
- `animate-slideInDown` - Slide in from top
- `animate-slideOutLeft`, `animate-slideOutRight`, etc.

### Zoom Animations
- `animate-zoomIn` - Scale in animation
- `animate-zoomOut` - Scale out animation
- `animate-zoomInDown` - Zoom with downward motion
- `animate-zoomInUp` - Zoom with upward motion
- `animate-zoomInLeft` - Zoom with left motion
- `animate-zoomInRight` - Zoom with right motion

### Rotate Animations
- `animate-rotate` - Continuous 360° rotation
- `animate-rotateClockwise` - Clockwise rotation
- `animate-rotateCounterClockwise` - Counter-clockwise rotation
- `animate-rotateIn` - Spin entrance
- `animate-rotateOut` - Spin exit

### Scale Animations
- `animate-scaleUp` - Smooth scale increase
- `animate-scaleDown` - Smooth scale decrease
- `animate-pulse` - Pulsing scale effect

### Flip Animations
- `animate-flipInX` - 3D flip on X axis
- `animate-flipInY` - 3D flip on Y axis
- `animate-flipOutX` - 3D flip exit on X axis
- `animate-flipOutY` - 3D flip exit on Y axis

### Special Effects
- `animate-shake` - Shake in X and Y
- `animate-shakeX` - Shake only on X axis
- `animate-shakeY` - Shake only on Y axis
- `animate-swing` - Swinging motion
- `animate-heartbeat` - Pulsing heartbeat effect
- `animate-blink` - Blinking effect
- `animate-blinkSlow` - Slower blink
- `animate-glow` - Glowing box effect
- `animate-glowText` - Glowing text effect
- `animate-wave` - Wave motion
- `animate-float` - Floating motion
- `animate-floatingLeft` - Float to the left
- `animate-floatingRight` - Float to the right
- `animate-tada` - Attention-seeking tada effect
- `animate-jello` - Jello shaking effect

---

## 🛠️ Customization with Modifier Classes

### Duration Modifiers

Control animation speed:

```html
<div class="animate-fadeInUp animate-duration-xs">300ms</div>
<div class="animate-fadeInUp animate-duration-sm">500ms</div>
<div class="animate-fadeInUp animate-duration-md">800ms (default)</div>
<div class="animate-fadeInUp animate-duration-lg">1200ms</div>
<div class="animate-fadeInUp animate-duration-xl">1500ms</div>
```

**Available:** `animate-duration-xs`, `animate-duration-sm`, `animate-duration-md`, `animate-duration-lg`, `animate-duration-xl`

### Delay Modifiers

Add animation delay:

```html
<div class="animate-fadeInUp animate-delay-xs">100ms delay</div>
<div class="animate-fadeInUp animate-delay-sm">200ms delay</div>
<div class="animate-fadeInUp animate-delay-md">400ms delay</div>
<div class="animate-fadeInUp animate-delay-lg">600ms delay</div>
```

**Available:** `animate-delay-xs`, `animate-delay-sm`, `animate-delay-md`, `animate-delay-lg`

### Timing Function Modifiers

Change animation easing:

```html
<div class="animate-bounce animate-linear">Linear timing</div>
<div class="animate-bounce animate-ease">Ease timing</div>
<div class="animate-bounce animate-ease-in">Ease in</div>
<div class="animate-bounce animate-ease-out">Ease out</div>
<div class="animate-bounce animate-ease-in-out">Ease in-out</div>
```

**Available:** `animate-linear`, `animate-ease`, `animate-ease-in`, `animate-ease-out`, `animate-ease-in-out`

### Iteration Modifiers

Control animation repetition:

```html
<div class="animate-bounce animate-once">Play once only</div>
<div class="animate-bounce animate-infinite">Loop infinitely</div>
```

### Fill Mode Modifiers

Control animation state:

```html
<div class="animate-slideInUp animate-fill-forwards">Stay at end state</div>
<div class="animate-slideInUp animate-fill-backwards">Start from beginning</div>
<div class="animate-slideInUp animate-fill-both">Fill both directions</div>
```

### Direction Modifiers

Change animation direction:

```html
<div class="animate-rotate animate-forward">Normal direction</div>
<div class="animate-rotate animate-reverse">Reverse direction</div>
<div class="animate-rotate animate-alternate">Alternate back and forth</div>
```

### Playback Control

Control animation playback:

```html
<div class="animate-rotate animate-infinite animate-paused">Paused</div>
<div class="animate-rotate animate-infinite animate-running">Running</div>
```

---

## ⚡ Performance Optimization

### GPU Acceleration

For smoother animations on complex elements:

```html
<div class="animate-rotate gpu-accelerate">Hardware accelerated</div>
```

### Will-Change Optimization

Help browsers optimize animations:

```html
<!-- For transform animations -->
<div class="animate-rotate will-animate-transform">Optimized transform</div>

<!-- For opacity changes -->
<div class="animate-fadeIn will-animate-opacity">Optimized opacity</div>

<!-- For both -->
<div class="animate-zoomIn will-animate-all">Optimized all</div>
```

---

## 🎨 Using SASS/SCSS

Customize variables in `scss/_variables.scss`:

```scss
// Change default duration
$duration-md: 1000ms;

// Change default timing functions
$ease-custom: cubic-bezier(0.34, 1.56, 0.64, 1);

// Change colors for glow effects
$primary-color: #ff6b6b;
```

Then compile the SCSS:

```bash
sass scss/main.scss css/main.css
```

---

## 📋 File Structure

```
css-animation-library/
├── css/
│   └── main.css              # Compiled CSS (ready to use)
├── scss/
│   ├── main.scss             # Main SCSS entry point
│   ├── _variables.scss       # Customizable variables
│   ├── _animations.scss      # Keyframe definitions
│   └── _utilities.scss       # Animation utility classes
├── index.html                # Demo page with examples
├── docs/                     # Documentation
└── README.md                 # This file
```

---

## 🖥️ Browser Support

- ✅ Chrome/Edge (Latest)
- ✅ Firefox (Latest)
- ✅ Safari (Latest)
- ✅ Opera (Latest)
- ✅ Mobile Browsers (iOS Safari, Chrome Mobile)
- ⚠️ IE 11 (Basic support, limited 3D transforms)

---

## 💡 Best Practices

1. **Combine animations for impact:**
   ```html
   <div class="animate-fadeInUp animate-duration-lg animate-delay-sm">
     Beautiful entrance
   </div>
   ```

2. **Use GPU acceleration for continuous animations:**
   ```html
   <div class="animate-rotate animate-infinite gpu-accelerate">
     Smooth rotation
   </div>
   ```

3. **Stagger animations with delays:**
   ```html
   <div class="animate-fadeInUp animate-delay-xs">First</div>
   <div class="animate-fadeInUp animate-delay-sm">Second</div>
   <div class="animate-fadeInUp animate-delay-md">Third</div>
   ```

4. **Use `animate-fill-forwards` to maintain end state:**
   ```html
   <div class="animate-slideInUp animate-fill-forwards">
     Stays visible at top
   </div>
   ```

5. **Optimize performance with `will-change`:**
   ```html
   <div class="animate-rotate animate-infinite will-animate-transform">
     Optimized rotation
   </div>
   ```

---

## 📖 Examples

### Fade In Section on Load

```html
<div class="animate-fadeIn">
  <h1>Welcome!</h1>
  <p>This section fades in smoothly.</p>
</div>
```

### Bouncing Button

```html
<button class="animate-bounce animate-infinite" style="animation-play-state: paused;">
  Click me!
</button>

<script>
  document.querySelector('button').addEventListener('click', () => {
    alert('Clicked!');
  });
</script>
```

### Staggered List Animation

```html
<ul>
  <li class="animate-slideInLeft animate-delay-xs">Item 1</li>
  <li class="animate-slideInLeft animate-delay-sm">Item 2</li>
  <li class="animate-slideInLeft animate-delay-md">Item 3</li>
</ul>
```

### Rotating Loader

```html
<div class="animate-rotate animate-infinite animate-linear">
  ⏳ Loading...
</div>
```

### Glowing Button

```html
<button class="animate-glow">
  Glow Effect
</button>
```

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

---

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 📬 Support & Feedback

- Found a bug? Open an issue
- Have a feature request? Create a discussion
- Want to contribute? Submit a pull request

---

## 🙌 Credits

Created with ❤️ for developers who love smooth animations.

**Version:** 1.0.0  
**Last Updated:** February 2026  
**Maintained by:** CSS Animation Library Team

---

**Happy Animating! 🎉**
