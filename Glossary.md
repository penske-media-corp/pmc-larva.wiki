## Pattern Architecture
<dl>
  <dt>Pattern</dt>
  <dd>A pattern is markup that supports configuration for both data and HTML attribute values.</dd>
  <dt>Twig file</dt>
  <dd>A pattern's Twig file is the originating source of its markup.</dd>
  <dt>Node Prototype</dt>
  <dd>A pattern's Node prototype is a Node.js file stored alongside its Twig file. It exports an object containing default values for the pattern's configuration e.g. patterns/modules/header/header.prototype.js.</dd>
  <dt>JSON Prototype</dt>
  <dd>The JSON prototype is the object exported from the Node prototype, written to a separate file as JSON so that it can provide default values to PHP.</dd>
  <dt>Prototype Variant</dt>
  <dd>A prototype variant is method to extend a pattern's prototype in order to adjust CSS classes so the pattern can be used in a different context e.g. patterns/modules/header/header.prototype.vip.js</dd>
  <dt>Controller</dt>
  <dd>The controller is a PHP template part that corresponds directly with a module. In this file, the prototype JSON is used to construct a default object with CSS classes. This object properties with dummy data for text, URLs, or image sources, are overwritten with real data.</dd>
## Pattern Types
  <dt>Component</dt>
  <dd></dd>
  <dt>Object</dt>
  <dd></dd>
  <dt>Module</dt>
  <dd></dd>
  <dt>One-off</dt>
  <dd></dd>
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
