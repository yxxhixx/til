# Font size that scales with the screen

```css
h1 {
  font-size: clamp(1.75rem, 1rem + 3vw, 3rem);
}
```

Never smaller than `1.75rem`, never larger than `3rem`, and fluid in between. No media queries needed.
