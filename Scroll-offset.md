Adds a scroll offset to the page, to stop anchor disappearing behind a fixed header.

```javascript
/**
 * Adjusts the HTML element offset because of a fixed
 * header. The value of --scroll-padding-top should be 
 * applied to the HTML element element in CSS.
 * 
 * mark@sayhello.ch, this version 7.2.2021
 */

const masthead = document.querySelector('.c-masthead');
document.documentElement.style.setProperty('--scroll-padding-top', 0);

const setAnchorOffset = function () {
    const height = Math.floor(masthead.offsetHeight);
    document.documentElement.style.setProperty('--scroll-padding-top', `${height}px`);
};

setAnchorOffset();
window.addEventListener('load', setAnchorOffset);
window.addEventListener('resize', setAnchorOffset);
window.addEventListener('orientationchange', setAnchorOffset);
window.addEventListener('scroll', setAnchorOffset);
```

```css
html {
    /* Will be overridden by JS */
    --scroll-padding-top: 0;
    scroll-padding-top: var(--scroll-padding-top);
}


/* Account for sub-pixel rendering */
[id] {
    scroll-snap-margin-top: -0.5px;
    scroll-margin-top: -0.5px;
}
```