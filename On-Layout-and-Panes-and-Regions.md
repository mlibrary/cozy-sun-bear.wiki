On initialization, the `Reader` adds the class `cozy-container` to its container element, and then adds the following element hierarchy:

```html
<div class="cozy-container">
  <div class="cozy-module-top"></div>
  <div class="cozy-module-main">
    <div class="cozy-module-left"></div>
    <div class="cozy-module-book-cover">
       <div class="cozy-module-book"></div>
    </div>
    <div class="cozy-module-right"></div>
  </div>
  <div class="cozy-module-bottom"></div>
</div>
```

Controls are added to a *region*, e.g.

```javascript
cozy.control.title({ region: 'top.header.left' }).addTo(reader);
```

The *region* string is parsed into a hierarchy of panels; `top.header.left` results in:

```html
<div class="cozy-module-top">
  <div class="cozy-panel-header">
    <div class="cozy-panel-left">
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
  &lt;div class="cozy-module-top"&gt;
    &lt;div class="cozy-panel-header"&gt;
      &lt;div class="cozy-panel-left"&gt;&lt;/div&gt;
    &lt;/div&gt;
    &lt;div class="cozy-panel-toolbar"&gt;
      &lt;div class="cozy-panel-left"&gt;&lt;/div&gt;
      &lt;div class="cozy-panel-right"&gt;&lt;/div&gt;
    &lt;/div&gt;
  &lt;/div&gt;
  &lt;div class="cozy-module-main"&gt;
    &lt;div class="cozy-module-left"&gt;
      &lt;div class="cozy-panel-sidebar"&gt;&lt;/div&gt;
    &lt;/div&gt;
    &lt;div class="cozy-module-book-cover"&gt;
       &lt;div class="cozy-module-book"&gt;&lt;/div&gt;
    &lt;/div&gt;
    &lt;div class="cozy-module-right"&gt;
      &lt;div class="cozy-panel-sidebar"&gt;&lt;/div&gt;
    &lt;/div&gt;
  &lt;/div&gt;
  &lt;div class="cozy-module-bottom"&gt;
    &lt;div class="cozy-panel-footer"&gt;&lt;/div&gt;
  &lt;/div&gt;
&lt;/div&gt;
</pre>

