## Concepts

Review the background and "why" of Larva / problems it solves - see root [README](https://github.com/penske-media-corp/pmc-larva).

### Core packages for building a theme:
* Patterns
* Parser
* Larva CSS
* Larva Tokens

### Principles
* Close Enough – If a value from the Invision mock does not match what is provided by Larva, use what is closest from Larva, then discuss with tech lead and product manager to determine if it is close enough. 
* Good Friction – If Larva makes it difficult to write the CSS you are trying to write, that is likely intentional. Find another way to approach the problem that is easier. g.g. highly specific grid layouts, nudging elements with transforms and positioning, hard-coding widths and heights. 
* Slow Down – Larva forces you to slow down and think about the UI you are building. You will greatly benefit from pseudo-coding the markup and CSS, perhaps by printing the design and drawing on it, before diving in to programming it.

### Anticipated Pain Points
* It will be frustrating the first sprint or two until you have built up a common base of patterns, and you have become familiar with the language. Then things will move faster, and you'll _get_ it.
* Which utilities are in Larva, which are in the theme.
* IE11 support / asset building with Sass map defaults for two sets of tokens on a single site. 

### Possible Pitfalls (things that result in one-offs)
* Reverting to styling semantic-named CSS. It might be tempting, but don't do it because everything will fall apart. You can, however, do that in scratch-pad.scss to figure out the programming, then move the solution into utilities and algorithms.
* Allowing WordPress/PHP to control markup. This is the worst anti-pattern in Larva. If you have markup that exists outside of Twig, then every template that includes that markup will have to be a one-offs. One-offs breed.

## Agenda

1. 