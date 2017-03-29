On initialization, the `Reader` adds the class `cozy-container` to its container element, and then adds the following element hierarchy:

```html
<div class="cozy-container">
  <div class="cozy-header"></div>
  <div class="cozy-main">
    <div class="cozy-book-cover">
       <div class="cozy-book"></div>
    </div>
  </div>
  <div class="cozy-footer"></div>
</div>
```

Controls are added to a *region*, e.g.

```javascript
cozy.control.title({ region: 'header.toolbar.header' }).addTo(reader);
```

The *region* string is parsed into **panel**, (widget), and **slot**, e.g. `header.toolbar.header` results in the structure:

```html
<div class="cozy-header">
  <div class="cozy-header--item cozy-slot-header">
    <div class="cozy-toolbar">
      <div class="cozy-control">
        <!-- control -->
      </div>
    </div>
  </div>
</div>
```

So if you set up the following controls:

```javascript
cozy.control.title({ region: 'header.toolbar.header' }).addTo(reader);
cozy.control.contents({ region: 'header.toolbar.top' }).addTo(reader);
cozy.control.pagePrevious({ region: 'main.toolbar.left' }).addTo(reader);
cozy.control.pageNext({ region: 'main.toolbar.right' }).addTo(reader);
cozy.control.publicationMetadata({ region: 'footer.toolbar.bottom' }).addTo(reader);
```

you'd have the structure:

<pre>
&lt;div class="cozy-container"&gt;
  &lt;div class="cozy-header"&gt;
    <strong>&lt;div class="cozy-slot-header"&gt;&lt;/div&gt;</strong>
    <strong>&lt;div class="cozy-slot-top"&gt;&lt;/div&gt;</strong>
  &lt;/div&gt;
  &lt;div class="cozy-main"&gt;
    <strong>&lt;div class="cozy-slot-left"&gt;&lt;/div&gt;</strong>
    &lt;div class="cozy-book-cover"&gt;
       &lt;div class="cozy-book"&gt;&lt;/div&gt;
    &lt;/div&gt;
    <strong>&lt;div class="cozy-slot-right"&gt;&lt;/div&gt;</strong>
  &lt;/div&gt;
  &lt;div class="cozy-footer"&gt;
    <strong>&lt;div class="cozy-slot-bottom"&gt;&lt;/div&gt;</strong>
  &lt;/div&gt;
&lt;/div&gt;
</pre>

In theory, there's logic to control what happens when the next control is added to a region --- e.g. the second control added to the *right* or *bottom* would be inserted before the first element (e.g. adding `B` to `A` gives `B A`).

`Reader` only creates `<div>`s and adds them to containers; it is assumed that style rules would deal with what `left` vs. `right` actually means.