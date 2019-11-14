## Pattern Architecture
<dl>
  <dt>Pattern</dt>
  <dd>A pattern is markup supporting configuration for both data and HTML attribute values via an data object, called the pattern prototype. Each pattern has its own directory inside `project/assets/src/patterns`, and its own built template part inside `project/template-parts/patterns`</dd>
  <dt>Twig file</dt>
  <dd>A pattern's Twig file is the originating source of its markup. Any instance of the markup in another language is the result of the parser, or a script that transforms the Twig.</dd>
  <dt>Parser</dt>
  <dd>The parser is the script that transforms the Twig markup so that the patterns can be used in a format appropriate to the consuming application. For example, there is a Twig to PHP parser that results in PHP versions of the patterns, ready for use in WordPress applications.</dd>
  <dt>Node Prototype</dt>
  <dd>A pattern's Node prototype is a Node.js file stored alongside its Twig file. It exports an object containing default values for the pattern's configuration e.g. `project/assets/src/patterns/modules/header/header.prototype.js`.</dd>
  <dt>JSON Prototype</dt>
  <dd>The JSON prototype is the object exported from the Node prototype, written to a separate file as JSON so that it can provide default values to a consuming project.</dd>
  <dt>Prototype Variant</dt>
  <dd>A prototype variant is method to extend a pattern's prototype in order to adjust CSS classes so the pattern can be used in a different context e.g. `project/assets/src/patterns/modules/header/header.prototype.vip.js`</dd>
  <dt>Controller</dt>
  <dd>The controller is a file in a consuming project that corresponds directly with a module, and provides data to the module. In this file, the prototype JSON is used to construct a default object with CSS classes. This object properties with dummy data for text, URLs, or image sources, are overwritten with real data. In WordPress themes, these controllers exist in the template-parts/ directory and are named according to the module they control.</dd>
</dd>

## Pattern Types

Although Larva does not use the same terminology, it is helpful to be familiar with the concepts in [atomic design](http://atomicdesign.bradfrost.com/chapter-2/#the-atomic-design-methodology) for understanding the pattern types.

Patterns can either originate in the Larva mono-repo, or they can be built at the project-level. 
<dl>
  <dt>Component (c-*)</dt>
  <dd>A component is the smallest piece of interface, or "atoms" in atomic design. Components are generally oriented around a single HTML tag, along with a few options. Examples: `c-span`, `c-link`, `c-button` (which can either be a button tag or an anchor tag), and `c-icon` for pull icons from the SVG sprite.

<strong>Mostly from Larva</strong></dd>
  <dt>Object (o-*)</dt>
  <dd>Objects are akin to "molecules" in atomic design. Objects include 1 or more components or objects. Objects are re-usable and should be named according to their semantic HTML, not according to where they are used on the UI. Examples: `o-nav` is a nav around an unordered list, `o-figure`, `o-tease` is supports an image next to a heading and dek, `o-email-capture-form` is a simple email form with input.

<strong>Mostly from Larva</strong></dd>
  <dt>Module</dt>
  <dd>Modules are the highest level of interface, and do not have a namespace. Their names should correspond with product and design terminology, and they are not intended to be re-usable, though in some cases, one module is used in multiple places. This should be rare. Modules are build with containing markup, objects, and components. Examples: `header`, `header-sticky`, `trending-stories-roadblock`, `author`, `editors-pick`.

<strong>Mostly project-level</strong></dd>
  <dt>One-off</dt>
  <dd>A one-off pattern is a pattern that, for whatever reason, could not be built with the system architecture. These should be extremely rare and avoided at all costs. One-offs tend to occur when we rely on markup output by WordPress, or when we need to manipulate the rendering with PHP. `latest-news-stories-river` in Art News is an an example, where we needed to programmatically add modules according to an iterator. We should look for a way to avoid this in the future.

<strong>Exclusively project-level</strong>
</dd>
</dl>

## CSS
<dl>
  <dt>Generic</dt>
  <dd></dd>
  <dt>Algorithms</dt>
  <dd></dd>
  <dt>Utilities</dt>
  <dd></dd>
  <dt>JS</dt>
  <dd></dd>
  <dt>One-off</dt>
  <dd></dd>
  <dt>Chunk</dt>
  <dd></dd>
  <dt>Inline</dt>
  <dd></dd>
  <dt>Async</dt>
  <dd></dd>
</dl>

## Asset Building
<dl>
  <dt>Entry Point</dt>
  <dd></dd>
</dl> 
