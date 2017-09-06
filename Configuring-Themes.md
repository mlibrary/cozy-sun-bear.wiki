The `reader` configuration can have a `themes` array, made up of one or more theme configurations.

Themes can be defined via CSS links:

```javascript
{
  name: 'Solarized Light',
  klass: 'solarized-light',
  href: '/path/to/stylesheets/solarized-light.css'
}
```

or entirely in Javascript:

```javascript
{
    name: 'Solarized Light',
    klass: 'solarized-light',
    rules: {
        body: {
            background: '#fdf6e3',
            color: '#657b83',
            margin: '0 auto',
            padding: '1 em'
        },
        code: {
            'background-color': '#eee8d5',
            padding: '2px'
        },
        a: {
            color: '#b58900'
        },
        'a:visited': {
            color: '#cb4b16'
        },
        'a:hover': {
            color: '#cb4b16'
        },
        h1: { color: '#d33682', 'font-size': '2.8em' },
        h2: { color: '#859900', 'font-size': '2.4em' },
        h3: { color: '#859900', 'font-size': '1.8em' },
        h4: { color: '#859900', 'font-size': '1.4em' },
        h5: { color: '#859900', 'font-size': '1.3em' },
        h6: { color: '#859900', 'font-size': '1.15em' },
        pre: {
            'background-color': '#fdf6e3',
            color: '#657b83',
            border: '1pt solid #93a1a1',
            padding: '1em',
            'box-shadow': '5pt 5pt 8pt #eee8d5'
        }
    }
}
```