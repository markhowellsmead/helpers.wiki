This technique allows you to use CSS3 to display a “burger” icon comprised of pure HTML elements and CSS pseudo elements. No images! Based on an original technique at [tympanus.net](http://tympanus.net/Tutorials/AnimatedBorderMenus/index2.html) in 2014.

## HTML
    <a class="is-icon burger"><span>Menu</span></a>

## SCSS
The individual attributes are optional. The full mixin is [here](https://github.com/markhowellsmead/helpers/blob/master/scss/_icon_burger.scss).

    .is-icon.burger {
        @include css-button-menu(
            $css-button-menu-background:    transparent,
            $css-button-menu-colour:        rgb(255,0,0),
            $css-button-menu-speed:         300ms,
            $css-button-menu-linewidth:     2px,
            $css-button-menu-width:         20px,
            $css-button-menu-height:        20px
        );
    }

## Author
Mark Howells-Mead | www.permanenttourist.ch | Since 12th December 2014