## Using SwiperJS for sliders/carousels

See https://idangero.us/swiper/api/.

* Add the JavaScript as an NPM dependency, for compilation using Gulp: `npm i swiper@5 -D`. If you don't need to support IE11, then you can use the newest version:  `npm i swiper -D`.
* Link the library and initialise it in your [JavaScript file](https://github.com/markhowellsmead/helpers/blob/master/wordpress/Timber/views/partials/components/swiperjs/swiper.js).
* Add the SCSS from the NPM package (using [this method](https://github.com/markhowellsmead/helpers/blob/master/wordpress/Timber/views/partials/components/swiperjs/_swiper.scss)).
* Use [this Twig component file](https://github.com/markhowellsmead/helpers/blob/master/wordpress/Timber/views/partials/components/swiperjs/swiper.twig) as a starting point for the HTML.