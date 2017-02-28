## Stylesheets
Radix is made to use 2 different stylesheet types:

1. CSS
2. SCSS

### CSS
CSS is placed in the **public** directory in our P.S.D. and then accessed using the absolute path

### Scss
Scss files are placed in the ***assets/stylesheets*** directory under our P.S.D only the files ending with ```.main.scss``` are transpiled by the build system.

They are transpiled to **css** in the **assets/stylesheets** output subdirectory and can be accessed in browser like this:
```
http://localhost:8080/assets/stylesheets/example.main.css
```

> Scss has loads of benefits like variables, mixins and inherritance you can read up on it [here](http://sass-lang.com/guide)

> Sass support will be added soon