# Generators

Available generators:
* `a-crop`
* `a-grid`
* `u-padding`
* `u-margin`
* `basic-utility-generator`
* `token-utility-generator`

## a-crop

### Usage:

```language:scss
// In assets/src/scss/##-algorithms/a-crop.common.inline.scss

@import 'setup';

$aspect-ratios: (
	'16x9': (16, 9),
);

@include a-crop( $aspect-ratios );
```

This will output the selector `a-crop-16x9`. 

It should be applied to an element directly wrapping an `img`, or `c_lazy_image_crop_class` in c_lazy_image. 

```language:html
<figure>
	<div class="a-crop-16x9">
		<img src="/path/to/image.jpg" alt="A placeholder image">
	</div>
	<figcaption>A caption for the image</figcaption>
</figure>
```

#### Notes:
* The `img` should be the only child of `a-crop`.

## a-grid

### Use in a project:

To add new grids in a project, create a-grid.{chunk}.inline.scss and add the following:

```langauge-scss
$grids: (
	(
		columns: 4,
		spans: ( 2, 3, ),
		breakpoint: tablet,
	),
);

@include a-grid( $grids );
```

See the a-grid README for usage examples.

## Basic Utility Generator
```language-scss
// In src/scss/00-settings/colors.scss, or similar
$colors-map: (
	'color-magenta': #913769,
);

// In src/scss/03-utilities/u-color.common.async.scss
@include basic-utility-generator( 'color', (
	'color-magenta',
), $colors-map );

// Outputs selector .u-color-magenta