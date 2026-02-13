# 📖 Advanced Usage Guide

Master advanced techniques for the CSS Animation Library.

## Table of Contents

1. [Combining Multiple Animations](#combining-multiple-animations)
2. [Staggered Animations](#staggered-animations)
3. [Animation Sequences](#animation-sequences)
4. [Responsive Animations](#responsive-animations)
5. [JavaScript Integration](#javascript-integration)
6. [Performance Optimization](#performance-optimization)

---

## Combining Multiple Animations

### Multiple Classes

Stack multiple animation classes for complex effects:

```html
<!-- Fade in, scaling up, and bouncing -->
<div class="animate-fadeIn animate-scaleUp animate-bounce">
  Triple Effect!
</div>
```

**Note:** When using multiple animation classes, the last one may override. Use custom CSS for true combination:

```css
.combo-effect {
  animation: fadeIn 800ms ease-out, scaleUp 800ms ease-out;
}
```

### CSS Custom Properties

Create flexible animation combinations:

```css
.animated-element {
  --duration: 800ms;
  --delay: 0ms;
  --timing: ease-out;
  
  animation: fadeInUp var(--duration) var(--timing);
  animation-delay: var(--delay);
}
```

Usage:

```html
<div class="animated-element" style="--duration: 1s; --delay: 200ms;">
  Custom animation
</div>
```

---

## Staggered Animations

Create sequential animations for list items:

### HTML

```html
<ul class="staggered-list">
  <li>Item 1</li>
  <li>Item 2</li>
  <li>Item 3</li>
  <li>Item 4</li>
</ul>
```

### CSS

```css
.staggered-list li {
  animation: slideInLeft 800ms ease-out forwards;
}

/* Stagger each item */
.staggered-list li:nth-child(1) { animation-delay: 0ms; }
.staggered-list li:nth-child(2) { animation-delay: 100ms; }
.staggered-list li:nth-child(3) { animation-delay: 200ms; }
.staggered-list li:nth-child(4) { animation-delay: 300ms; }
```

### SCSS Mixin Approach

```scss
@mixin staggered-animation($animation, $count, $delay: 100ms) {
  @for $i from 1 through $count {
    &:nth-child(#{$i}) {
      animation: $animation 800ms ease-out forwards;
      animation-delay: $delay * ($i - 1);
    }
  }
}

.staggered-list li {
  @include staggered-animation(slideInLeft, 4, 100ms);
}
```

---

## Animation Sequences

Play animations one after another:

### HTML

```html
<div id="sequence-demo">
  <div class="step-1">Step 1</div>
  <div class="step-2">Step 2</div>
  <div class="step-3">Step 3</div>
</div>
```

### CSS with Calculated Delays

```css
.step-1 {
  animation: slideInLeft 800ms ease-out forwards;
  animation-delay: 0ms;
}

.step-2 {
  animation: fadeInUp 800ms ease-out forwards;
  animation-delay: 800ms;  /* Start after step 1 */
}

.step-3 {
  animation: zoomIn 800ms ease-out forwards;
  animation-delay: 1600ms;  /* Start after step 2 */
}
```

### JavaScript Approach

```javascript
const elements = document.querySelectorAll('[data-sequence]');
let delay = 0;

elements.forEach((el, index) => {
  const duration = 800;
  el.style.animationDelay = `${delay}ms`;
  el.classList.add('animate-slideInUp');
  delay += duration + 100;
});
```

---

## Responsive Animations

Adjust animations based on screen size:

### HTML

```html
<div class="responsive-animate">
  Responsive Animation
</div>
```

### CSS

```css
/* Desktop: More elaborate animations */
@media (min-width: 1024px) {
  .responsive-animate {
    animation: bounceInDown 1000ms ease-out;
  }
}

/* Tablet: Medium animations */
@media (max-width: 1023px) and (min-width: 768px) {
  .responsive-animate {
    animation: fadeInUp 800ms ease-out;
  }
}

/* Mobile: Simple, fast animations */
@media (max-width: 767px) {
  .responsive-animate {
    animation: fadeIn 500ms ease-out;
  }
}
```

### Prefers Reduced Motion

Respect user preferences:

```css
/* Default animations */
.animate-element {
  animation: fadeInUp 800ms ease-out;
}

/* Disable for users who prefer reduced motion */
@media (prefers-reduced-motion: reduce) {
  .animate-element {
    animation: none;
    opacity: 1;
    transform: translateY(0);
  }
}
```

---

## JavaScript Integration

### Trigger Animations on Scroll

```javascript
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('animate-fadeInUp');
      observer.unobserve(entry.target);
    }
  });
});

document.querySelectorAll('[data-animate]').forEach(el => {
  observer.observe(el);
});
```

HTML:
```html
<div data-animate>Animates when scrolled into view</div>
```

### Restart Animation on Click

```javascript
document.querySelectorAll('.animation-box').forEach(box => {
  box.addEventListener('click', function() {
    const classes = this.className;
    
    // Remove animation classes
    this.classList.remove(...Array.from(this.classList).filter(c => c.includes('animate-')));
    
    // Trigger reflow
    void this.offsetWidth;
    
    // Re-add animation classes
    this.className = classes;
  });
});
```

### Control Animation Playback

```javascript
const element = document.querySelector('.animated-element');

// Pause
element.style.animationPlayState = 'paused';

// Resume
element.style.animationPlayState = 'running';

// Toggle
element.classList.toggle('animate-paused');
```

### Dynamic Duration

```javascript
const element = document.querySelector('.animated-element');

// Set custom duration
element.style.animationDuration = '2s';

// Or use CSS variable
element.style.setProperty('--duration', '2s');
```

---

## Performance Optimization

### 1. Use Will-Change Wisely

```css
/* Good: Only for elements that actually animate */
.animated-element {
  will-change: transform, opacity;
  animation: slideIn 800ms ease-out;
}

/* Bad: Too many elements with will-change */
div {
  will-change: all;  /* Expensive! */
}
```

### 2. Use Hardware Acceleration

```css
.smooth-animation {
  will-change: transform;
  transform: translateZ(0);  /* Force GPU */
  backface-visibility: hidden;  /* Prevent flickering */
}
```

### 3. Batched Animations

Create a class for batch optimizations:

```css
.batch-animate {
  will-change: transform;
  transform: translateZ(0);
  -webkit-backface-visibility: hidden;
  backface-visibility: hidden;
}
```

### 4. Debounce Animation Triggers

```javascript
function debounce(func, wait) {
  let timeout;
  return function(...args) {
    clearTimeout(timeout);
    timeout = setTimeout(() => func(...args), wait);
  };
}

const triggerAnimation = debounce(() => {
  document.querySelector('.elem').classList.add('animate-bounce');
}, 200);

window.addEventListener('scroll', triggerAnimation);
```

### 5. Lazy Load Animations

Only animate when needed:

```javascript
// Don't load animation CSS until requested
if (shouldAnimate) {
  const link = document.createElement('link');
  link.rel = 'stylesheet';
  link.href = 'css/animations.css';
  document.head.appendChild(link);
}
```

---

## Real-World Examples

### Loading State

```html
<div class="loader">
  <div class="animate-rotate animate-infinite">
    Loading...
  </div>
</div>
```

```css
.loader {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
}
```

### Card Hover Effect

```html
<div class="card">
  <h2>Title</h2>
  <p>Content</p>
</div>
```

```css
.card {
  transition: transform 300ms ease-out;
}

.card:hover {
  animation: bounce 600ms ease-in-out;
}
```

### List Item Transitions

```html
<ul class="list">
  <li>Item 1</li>
  <li>Item 2</li>
  <li>Item 3</li>
</ul>
```

```css
.list li {
  animation: slideInLeft 600ms ease-out;
}

.list li:nth-child(n) {
  animation-delay: calc(100ms * (var(--index) - 1));
}
```

### Alert/Toast Animation

```html
<div class="toast animate-slideInUp">
  Success message!
</div>
```

```css
.toast {
  position: fixed;
  bottom: 20px;
  right: 20px;
  animation: slideInUp 300ms ease-out, 
             slideOutDown 300ms ease-in 4.7s forwards;
}
```

JavaScript:
```javascript
function showToast(message) {
  const toast = document.createElement('div');
  toast.className = 'toast animate-slideInUp';
  toast.textContent = message;
  document.body.appendChild(toast);
  
  // Auto-remove after animation
  setTimeout(() => toast.remove(), 5000);
}
```

### Modal Appearance

```html
<div class="modal-overlay animate-fadeIn">
  <div class="modal animate-scaleUp">
    <h2>Modal Title</h2>
    <p>Modal content...</p>
  </div>
</div>
```

```css
.modal-overlay {
  animation: fadeIn 300ms ease-out;
  display: flex;
  justify-content: center;
  align-items: center;
}

.modal {
  animation: scaleUp 300ms ease-out;
}
```

---

## Common Issues & Solutions

### Animation Jank/Stuttering

**Problem:** Animation lags or stutters

**Solution:** Use hardware acceleration
```css
.element {
  will-change: transform;
  transform: translateZ(0);
}
```

### Animation Doesn't Start

**Problem:** Animation class not applying

**Solution:** Check specificity and ensure animation is defined
```css
/* Make sure animation exists */
@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

/* Ensure class is applied */
.animate-fadeIn {
  animation: fadeIn 800ms ease-in-out;
}
```

### Animation Resets Unexpectedly

**Problem:** Animation stops or restarts

**Solution:** Use `animation-fill-mode: forwards`
```css
.element {
  animation: slideInUp 800ms ease-out;
  animation-fill-mode: forwards;  /* Stay at end state */
}
```

---

For basic usage, see [README.md](../README.md)  
For customization, see [CUSTOMIZATION.md](./CUSTOMIZATION.md)
