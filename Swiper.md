## Using SwiperJS for sliders/carousels

See https://swiperjs.com/swiper-api. Usage instructions for installing and using SwiperJS through NPM are at https://swiperjs.com/get-started#install-from-npm. The **CSS is now loaded through JavaScript**, so you don't need to add (S)CSS files to the SCSS structure. You do, however, need to load the CSS through the JS file.

```javascript
import 'swiper/css';
import 'swiper/css/navigation';

import Swiper from 'swiper';
import { Navigation } from 'swiper/modules';

const swipers = document.querySelectorAll('.c-swiper__container');

if (!!swipers.length) {
    for (let i = 0; i < swipers.length; i++) {
        swipers[i].classList.add('c-swiper__container--' + i);

        new Swiper('.c-swiper__container--' + i, {
            autoHeight: false,
            slidesPerView: 1,
            slidesPerGroup: 1,
            modules: [Navigation],
            navigation: {
                nextEl: '.swiper-button-next',
                prevEl: '.swiper-button-prev',
            },
        });
    }
}
```

## Error - using Navigation jumps two slides

If the Swiper jumps over a slide every time the user clicks on a Navigation button – e.g. 1…3…5 — then make sure `Swiper.use([Navigation]);`is removed from the source code. This is no longer necessary. (See https://swiperjs.com/swiper-api#using-js-modules.)

## Alternatives

* Greensock
* SplideJS (acccessible!)