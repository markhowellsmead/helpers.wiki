## 100vh in Mobile Safari

Mobile browsers (following iOS Safari) don't think that `100vh` relates to the visible window, but to the device height. Fair enough. Deduct the height of the toolbar from 100vh for these devices, thus.

```scss
@mixin vh100(){
	height: 100vh;
	@supports (-webkit-overflow-scrolling: touch) {
	    height: calc(100vh - 74px);
	}
}

@mixin vh100min(){
	min-height: 100vh;
	@supports (-webkit-overflow-scrolling: touch) {
	    min-height: calc(100vh - 74px);
	}
}
```

### Workaround for dynamically watching Viewport height

```javascript

const setVH = () = {
    let vh = window.innerHeight * 0.01;
    document.documentElement.style.setProperty('--vh', `${vh}px`);
};

setVH();

window.setTimeout(() => setVH, 1000);
window.addEventListener('resize', setVH);
```

```css
.fullheight {
    height: 100vh; /* Fallback for browsers that do not support Custom Properties */
    height: calc(var(--vh, 1vh) * 100);
}
```