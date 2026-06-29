# Bootstrap CSS v2.3.2

## Purpose
Front-end CSS framework providing responsive grid system, typography, forms, buttons, and UI components. This is the core stylesheet for Bootstrap version 2.3.2, designed for building responsive web applications.

## Key Features

### Utility Classes
- **`.clearfix`** - Clear floats with before/after pseudo-elements
- **`.hide-text`** - Accessible text hiding technique
- **`.input-block-level`** - Full-width block-level inputs

### Image Styles
- **`.img-rounded`** - Rounded corners (6px border-radius)
- **`.img-polaroid`** - Polaroid-style border and shadow
- **`.img-circle`** - Circular images (500px border-radius)

### Grid System
- **`.container`** - Fixed-width container (940px)
- **`.row`** - Grid row with negative left margin
- **`.row-fluid`** - Fluid-width row (100% width with percentage-based columns)
- **`.span1` - `.span12`** - Column widths (60px - 940px)
- **`.offset1` - `.offset12`** - Column offsets (100px - 980px)

### Base Styles
- Responsive images (max-width: 100%)
- Form element normalization
- HTML5 element display fixes
- Print media styles

## Usage Examples

```html
<!-- Fixed grid layout -->
<div class="container">
  <div class="row">
    <div class="span4">Column 1</div>
    <div class="span4">Column 2</div>
    <div class="span4">Column 3</div>
  </div>
</div>

<!-- Fluid grid layout -->
<div class="row-fluid">
  <div class="span6">50% width</div>
  <div class="span6">50% width</div>
</div>

<!-- Image styles -->
<img src="photo.jpg" class="img-circle">
<img src="photo.jpg" class="img-polaroid">
```

## Dependencies
None - standalone CSS file

## License
Apache License v2.0 - Copyright 2013 Twitter, Inc

## Authors
Designed by @mdo and @fat