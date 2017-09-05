Highlighting is a function of the EPUB engine. Currently it is exposed for the `epub.js/v0.3` engine:

```javscript
// a CFI range
var cfiRange = "epubcfi(/6/14[Acknowledgement]!/4/4,/1:637,/1:665)";

// add a highlight
reader.annotations.highlight(cfiRange);

// add a highlight with data
reader.annotations.highlight(cfiRange, {});

// add a highlight with a callback
reader.annotations.highlight(cfiRange, {}, cb);
```

