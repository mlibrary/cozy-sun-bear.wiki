On initialization, the `Reader` adds the class `cozy-container` to its container element, and then adds the following element hierarchy:

```html
<div class="cozy-container">
  <div class="cozy-top"></div>
  <div class="cozy-main">
    <div class="cozy-left"></div>
    <div class="cozy-book-cover">
       <div class="cozy-book"></div>
    </div>
    <div class="cozy-right"></div>
  </div>
  <div class="cozy-bottom"></div>
</div>
```

Controls are added to a *region*, e.g.

```javascript
cozy.control.title({ region: 'top.header.left' }).addTo(reader);
```

The *region* string is parsed into a hierarchy of panels; `top.header.left` results in:

```html
<div class="cozy-top">
  <div class="cozy-top-header">
    <div class="cozy-top-header-left">
      <div class="cozy-control">
        <!-- control -->
      </div>
    </div>
  </div>
</div>
```

So if you set up the following controls:

```javascript
cozy.control.title({ region: 'top.header.left' }).addTo(reader);
cozy.control.contents({ region: 'top.toolbar.left' }).addTo(reader);
cozy.control.preferences({ region: 'top.toolbar.right' }).addTo(reader);
cozy.control.pagePrevious({ region: 'left.sidebar' }).addTo(reader);
cozy.control.pageNext({ region: 'right.sidebar' }).addTo(reader);
cozy.control.publicationMetadata({ region: 'bottom.footer' }).addTo(reader);
```

you'd have the structure:

<pre>
&lt;div class="cozy-container"&gt;
  &lt;div class="cozy-top"&gt;
    <strong>&lt;div class="cozy-top-header"&gt;
      &lt;div class="cozy-top-header-left"&gt;&lt;/div&gt;
    &lt;/div&gt;
    &lt;div class="cozy-top-toolbar"&gt;
      &lt;div class="cozy-top-toolbar-left"&gt;&lt;/div&gt;
      &lt;div class="cozy-top-toolbar-right"&gt;&lt;/div&gt;
    &lt;/div&gt;</strong>
  &lt;/div&gt;
  &lt;div class="cozy-main"&gt;
    &lt;div class="cozy-left"&gt;
      <strong>&lt;div class="cozy-left-sidebar"&gt;&lt;/div&gt;</strong>
    &lt;/div&gt;
    &lt;div class="cozy-book-cover"&gt;
       &lt;div class="cozy-book"&gt;&lt;/div&gt;
    &lt;/div&gt;
    &lt;div class="cozy-right"&gt;
      <strong>&lt;div class="cozy-right-sidebar"&gt;&lt;/div&gt;</strong>
    &lt;/div&gt;
  &lt;/div&gt;
  &lt;div class="cozy-bottom"&gt;
    <strong>&lt;div class="cozy-bottom-footer"&gt;&lt;/div&gt;</strong>
  &lt;/div&gt;
&lt;/div&gt;
</pre>

