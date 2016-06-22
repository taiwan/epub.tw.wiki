## Footnote

```html
<p>...<a epub:type="noteref" href="#footnote1">...</a>...</p>
<aside id="footnote1" epub:type="footnote1">
  <p>...</p>
</aside>
```

`<a>` 的 `href` 對到 `<aside>` 的 `id`，這種寫法是 pop-up 的作法，如果是放在章節最後面可以用 `<ul><li /></ul>` 替代 `<aside>`