* [[object-fit]]
* [Endless looping banner](https://css-tricks.com/infinite-all-css-scrolling-slideshow/)
* [Equalized cards with Flexbox](https://codepen.io/markwebch/pen/OEwwNp)
* [[Full-width breakout element]]
* [[Flexbox problems in IE]]
* [[iOS]]
* [[SCSS Mixins]]

## Flex grid row for Bootstrap 3

Don't forget to autoprefix this.

```scss
.row-flex {
    display: flex;
    flex-flow: row wrap;
    [class*='col-'] {
        float: none;
    }
    &.align-center {
        justify-content: center;
    }
}
```