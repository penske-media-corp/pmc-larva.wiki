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

This will output the following CSS:

```language:css
.a-crop-16x9 {
	position: relative;
	padding-bottom: calc( ( 16 / 9 ) * 100% );

	img {
		position: absolute;
		width: 100%;
		height: 100%;
		object-fit: cover;
	}
}
```

It should be applied to an element wrapping an `img`:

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
* Pairs well with `o-figure` in larva-patterns, added to the `o_figure_crop_class` object property

# a-grid

## Use in a project:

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