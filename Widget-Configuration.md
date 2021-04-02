# Configuration

* [Content Tab](#content-tab)

* [Style Tab](#style-tab)

* [Advanced Tab](#advanced-tab)

## Content Tab

<img src="https://raw.githubusercontent.com/wiki/samuelgoldenbaum/elementor-responsive-image/images/screenshot-1.png" width="300px" />

### Settings

***

#### Title

The title attribute that is applied to the image.

Supports [dynamic values](https://elementor.com/help/dynamic-tags-pro/). _*Elementor Pro Required_

***

#### Alt Text 

The `alt` attribute that is applied to the image.

Supports [dynamic values](https://elementor.com/help/dynamic-tags-pro/). _*Elementor Pro Required_

***

#### Loading 

The `loading` attribute that is applied to the image.

Options:
1. Lazy: Defers loading the image until it reaches a calculated distance from the viewport, as defined by the browser.
2. Eager: Loads the image immediately, regardless of whether or not the image is currently within the visible viewport (this is the default value).

[More Info](https://developer.mozilla.org/en-US/docs/Web/Performance/Lazy_loading)

***

#### Tag 

The HTML tag to use for the image. Use the [picture](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/picture) tag when you need to change the art direction as various breakpoints i.e. change to portrait orientation.

Options:
1. [img](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/img) tag.
2. [picture](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/picture) tag.

***

#### Alignment

Change the alignment of the image within the wrapper at various breakpoints.

***

#### Caption

Add a [figcaption](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/figure) element within a [figure](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/figure) tag. 

Supports [dynamic values](https://elementor.com/help/dynamic-tags-pro/). _*Elementor Pro Required_

_Requires the `Tag` control is set to `picture.`_

***

#### Link

Allows the image to be wrapped in a hyperlink tag. 

Supports [dynamic values](https://elementor.com/help/dynamic-tags-pro/). _*Elementor Pro Required_

***

#### Mobile Image

The image to display for mobile resolutions. _*Mobile Image is required._

Supports [dynamic values](https://elementor.com/help/dynamic-tags-pro/). _*Elementor Pro Required_

***

#### Mobile Image Orientation

Adds the [orientation](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/orientation) requirement to the media breakpoint i.e.
`@media (orientation: landscape)`

Options:
1. Exclude - don't specify the orientation.
2. Landscape - specify the `landscape` orientation.
3. Portrait - specify the `portrait` orientation.

_Requires the `Tag` control is set to `picture.`_

***

#### Tablet Image

The image to display for tablet resolutions.

Supports [dynamic values](https://elementor.com/help/dynamic-tags-pro/). _*Elementor Pro Required_

***

#### Tablet Image Orientation

Adds the [orientation](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/orientation) requirement to the media breakpoint i.e.
`@media (orientation: landscape)`

Options:
1. Exclude - don't specify the orientation.
2. Landscape - specify the `landscape` orientation.
3. Portrait - specify the `portrait` orientation.

_Requires the `Tag` control is set to `picture.`_

***

#### Desktop Image

The image to display for desktop resolutions.

Supports [dynamic values](https://elementor.com/help/dynamic-tags-pro/). _*Elementor Pro Required_

***

#### Desktop Image Orientation

Adds the [orientation](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/orientation) requirement to the media breakpoint i.e.
`@media (orientation: landscape)`

Options:
1. Exclude - don't specify the orientation.
2. Landscape - specify the `landscape` orientation.
3. Portrait - specify the `portrait` orientation.

_Requires the `Tag` control is set to `picture.`_

***

## Style Tab

<img src="https://raw.githubusercontent.com/wiki/samuelgoldenbaum/elementor-responsive-image/images/style-tab.png" width="300px" />

See the [existing Elementor Image Style Options](https://elementor.com/help/image-widget/)

***

## Advanced Tab

<img src="https://raw.githubusercontent.com/wiki/samuelgoldenbaum/elementor-responsive-image/images/advanced-tab.png" width="300px" />

See the [existing Elementor Image Advanced Options](https://elementor.com/help/advanced-tab/)