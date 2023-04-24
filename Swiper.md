## Using SwiperJS for sliders/carousels

See https://swiperjs.com/swiper-api. Usage instructions for installing and using SwiperJS through NPM are at https://swiperjs.com/get-started#install-from-npm. The CSS is now loaded through JavaScript, so you don't need to add (S)CSS files.

## Error - using Navigation jumps two slides

If the Swiper jumps over a slide every time the user clicks on a Navigation button – e.g. 1…3…5 — then make sure `Swiper.use([Navigation]);`is removed from the source code. This is no longer necessary. (See https://swiperjs.com/swiper-api#using-js-modules.)