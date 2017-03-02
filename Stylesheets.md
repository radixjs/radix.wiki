## Stylesheets
Radix is made to use 2 different stylesheet types:

1. CSS
2. SCSS

### CSS
CSS is placed in the **assets/stylesheets** directory in our P.S.D. and then accessed using 
```
http://localhost:8080/assets/stylesheets/example.css
```

### Scss
Scss files are placed in the ***assets/stylesheets*** directory under our P.S.D are transpiled by the build system.

They are transpiled to **css** in the **assets/stylesheets** output subdirectory and can be accessed in browser like this:
```
http://localhost:8080/assets/stylesheets/example.css
```

> Scss has loads of benefits like variables, mixins and inherritance you can read up on it [here](http://sass-lang.com/guide)