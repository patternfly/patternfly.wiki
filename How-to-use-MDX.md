# Why MDX
Our previous solution of `index.js` files was inconsistent with the way [patternfly-react's docs](https://github.com/patternfly/patternfly-react/blob/master/packages/patternfly-4/react-core/src/components/AboutModal/AboutModal.md) and required some intimate JavaScript knowledge to import Markdown and use custom `<Example>` components. Also, from looking at an `index.js` file, it was impossible to know what was going to be rendered on a page.

MDX files clearly contain all the content that appears on a documentation page. It allows for us to consolidate our site configurations across [patternfly-next](https://pf4.patternfly.org), [patternfly-react](https://patternfly-react-surge.sh), and [patternfly-org](https://www.patternfly.org) and use one consistent documentation format.

# How to use MDX
MDX files look like this:
``````
---
title: About Modal Box
section: components
cssPrefix: pf-c-about-modal-box
---

## Examples
```hbs title=Basic isFullscreen
{{#> about-modal-box about-modal-box--attribute='aria-labelledby="about-modal-title"'}}
  {{#> about-modal-box-brand}}
    {{#> about-modal-box-brand-image about-modal-box-brand-image--attribute='src="/assets/images/pf_mini_logo_white.svg" alt="PatternFly brand logo"'}}
    {{/about-modal-box-brand-image}}
  {{/about-modal-box-brand}}
  {{#> about-modal-box-close}}
    {{#> button button--attribute='aria-label="Close dialog"' button--modifier="pf-m-plain"}}
      <i class="fas fa-times" aria-hidden="true"></i>
    {{/button}}
  {{/about-modal-box-close}}
  {{#> about-modal-box-header}}
    {{#> title titleType="h1" title--modifier="pf-m-4xl" title--attribute='id="about-modal-title"'}}
      Product name
    {{/title}}
  {{/about-modal-box-header}}
  {{#> about-modal-box-hero}}
  {{/about-modal-box-hero}}
  {{#> about-modal-box-content}}
    {{#> about-modal-box-body}}
      content
    {{/about-modal-box-body}}
    {{#> about-modal-box-strapline}}
      Trademark and copyright information here
    {{/about-modal-box-strapline}}
  {{/about-modal-box-content}}
{{/about-modal-box}}
```

## Documentation
### Accessibility
| Attribute | Applies to | Outcome |
| -- | -- | -- |
| `role="dialog"` | `.pf-c-about-modal-box` | Identifies the element that serves as the modal container. **Required** |
| `aria-labelledby="[id value of element describing modal]"` | `.pf-c-about-modal-box` | Gives the modal an accessible name by referring to the element that provides the dialog title. **Required when adequate titling element is present** |
| `aria-label="[title of modal]"` | `.pf-c-about-modal-box` | Gives the modal an accessible name. **Required when adequate titling element is _not_ present** |
| `aria-describedby="[id value of applicable content]"` | `.pf-c-about-modal-box` | Gives the modal an accessible description by referring to the modal content that describes the primary message or purpose of the dialog. Not used if there is no static text that describes the modal. |
| `aria-modal="true"` | `.pf-c-modal-box` | Tells assistive technologies that the windows underneath the current modal are not available for interaction. **Required** |
| `aria-label="Close Dialog"` | `.pf-c-modal-box__close .pf-c-button` | Provides an accessible name for the close button as it uses an icon instead of text. **Required** |
| `aria-hidden="true"` | Parent element containing the page contents when the modal is open. | Hides main contents of the page from screen readers. The element with `.pf-c-modal-box` must not be a descendent of the element with `aria-hidden="true"`. For more info see [trapping focus](../../../../accessibility-guide#trapping-focus) **Required** |

### Usage
| Class | Applied to | Outcome |
| -- | -- | -- |
| `.pf-c-about-modal-box` |  `<div>`, `<article>`  |  Initiates a modal box. |
| `.pf-c-about-modal-box__brand` |  `<div>` |  Initiates a modal box brand cell. |
| `.pf-c-about-modal-box__brand-image` |  `<img>` |  Initiates a modal box brand image. |
| `.pf-c-about-modal-box__close` |  `<div>` |  Initiates a modal box close cell. |
| `.pf-c-about-modal-box__header` |  `<div>`, `<header>` |  Initiates a modal box header cell. |
| `.pf-c-about-modal-box__hero` |  `<div>` |  Initiates a modal box hero cell. |
| `.pf-c-about-modal-box__content` |  `<div>` |  Initiates a modal box content cell. |
| `.pf-c-about-modal-box__body` |  `<div>` |  Initiates a modal box body cell. |
| `.pf-c-about-modal-box__strapline` |  `<p>` |  Initiates a modal box strapline cell. |
| `.pf-m-hover` | `.pf-c-about-modal-box__close .pf-c-button.pf-m-action` | Forces display of the hover state of the button. This state is primarily for demonstration purposes and would not normally be used in lieu of the `:hover` pseudo-class.
``````

### Adding multiple examples
Add as many code blocks as you'd like. They will all get compiled to HTML at build time, so page performance shouldn't be affected.
``````
```hbs title=Block-level
{{#> button button--modifier="pf-m-primary pf-m-block"}}
  Block level button
{{/button}}
```

```hbs title=Types
{{#> button button--modifier="pf-m-primary" button--IsSubmit="true"}}
  Submit
{{/button}}

{{#> button button--modifier="pf-m-primary" button--IsReset="true"}}
  Reset
{{/button}}

{{#> button button--modifier="pf-m-primary"}}
  Default
{{/button}}
```
``````

### Adding example CSS
You can import a CSS file inside your Markdown like this:
``````
---
title: Button
section: components
cssPrefix: pf-c-button
---

import './Button.css'
``````

**Please create per-example CSS files rather than use the global stylesheet.** Deep nested selectors get pulled into [patternfly-org](https://github.com/patternfly/patternfly-org) and are difficult to maintain.

Ping @redallen if you're interested in using SASS and some utilities to reduce duplicated CSS for layouts/utilities like this:
```
{
  padding: .5rem !important;
  border: 2px dashed #393f44;
}
```

#### Example DOM structure
Due to technical constraints, the DOM looks like this: 
```
<div id="ws-example-c-button-variations" class="ws-example-c-button ws-preview ">
  <div class="ws-preview-html">
    {Rendered Handlebars here}
  </div>
</div>
```
You can write selectors accordingly or globally modify the `ws-preview` class. Please do not use deep selectors in the global CSS file.