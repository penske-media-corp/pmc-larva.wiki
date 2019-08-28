# Mixin: pmc-breakpoint

Available breakpoints:
* `desktop-xl` - min-width: 1260px
* `desktop` - min-width: 1000px
* `desktop-max` - max-width: 999px
* `tablet` - min-width: 768px
* `mobile-max` - max-width: 767px

```
.u-order-n1\@desktop {
    @include pmc-breakpoint( desktop ) {
        order: -1
    }
}
```