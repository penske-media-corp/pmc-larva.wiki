* Getting the style guide right at the beginning is the most important thing
* If you are writing a bunch of CSS you're doing it wrong
* Locations for styling information via classes, in order of preference:
** Directly in Twig markup
** In the JS controller
** Custom CSS algorithm (universal name)
** Utilities in the PHP template (very rarely required due to logic)
** One-off CSS

## Banned practices

* Modules should not include modules
* Variants extending more than one variant
* More than three variants in objects or components
* String and any array manipulation methods
* Any JS in prototypes that is fancier than replacing a value in the pattern object
