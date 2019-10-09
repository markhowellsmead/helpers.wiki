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