# MediaQuerys
Reglas importantes para el responsive de nuestra web

## CSS

### XS
```css
  @media only screen and (min-width : 320px)
  and (max-width : 599px) {

  }
```

  // SM
  @media only screen and (min-width : 600px)
  and (max-width : 1023px) {

  }
  // MD
  @media only screen and (min-width : 1024px) and (max-width: 1439px) {

  }
  // LG
  @media only screen and (min-width : 1440px) and (max-width: 1919px) {

  }
  // Extra large devices (large desktops, 2000px and up)
  @media only screen and (min-width : 2000px) {

  }


//JS

if (window.matchMedia('(max-width: 599px)').matches) {}

let isMobile = /iPhone|iPad|iPod|Android/i.test(navigator.userAgent);
if (isMobile) {
}



// CSS

// IOS
@supports (-webkit-touch-callout: none) or (-webkit-overflow-scrolling: touch) {
}


// EDGE
@supports (-ms-ime-align:auto) {
}

// FIREFOX

@-moz-document url-prefix() {
}