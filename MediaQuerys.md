# MediaQuerys
Reglas importantes para el responsive de nuestra web

## CSS

### XS
```css
@media only screen and (min-width : 320px) and (max-width : 599px) {

}
```

### SM
```css
@media only screen and (min-width : 600px) and (max-width : 1023px) {

}
```
  
### MD
```css
@media only screen and (min-width : 1024px) and (max-width: 1439px) {

}
```
  
### LG
```css
@media only screen and (min-width : 1440px) and (max-width: 1919px) {

}
```

### Extra large devices (+2000px)
```css
@media only screen and (min-width : 2000px) {

}
```

### IOS

```css 
@supports (-webkit-touch-callout: none) or (-webkit-overflow-scrolling: touch) {
}
```

### EDGE
```css 
@supports (-ms-ime-align:auto) {
}
```

### FIREFOX
```css 
@-moz-document url-prefix() {
}
```
  
## JavaScript

```js
if (window.matchMedia('(max-width: 599px)').matches) {}

let isMobile = /iPhone|iPad|iPod|Android/i.test(navigator.userAgent);
if (isMobile) {
}
```
