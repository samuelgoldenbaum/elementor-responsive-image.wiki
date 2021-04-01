## Configuration
### Content Tab
**Title**

The title attribute that is applied to the image.

Supports dynamic values.

***

**Alt Text**

The `alt` attribute that is applied to the image.

Supports dynamic values.

***

**Loading**

The `loading` attribute that is applied to the image.

Options:
1. Lazy: Defers loading the image until it reaches a calculated distance from the viewport, as defined by the browser.
2. Eager: Loads the image immediately, regardless of whether or not the image is currently within the visible viewport (this is the default value).

***

**Tag**

The HTML element to use for the image. Use the [picture](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/picture) element when you need to change the art direction as various breakpoints i.e. change to portrait orientation.

Options:
1. [img](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/img) element.
2. [picture](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/picture) element.

***

**Alignment**

Change the alignment of the image at various breakpoints

***

**Caption**

Add a [figcaption](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/figure) element within a [figure](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/figure) element. 

Supports dynamic values. 

_Requires the `Tag` control is set to `picture`_

***

**Link**

Allows the image to be wrapped in a hyperlink element. 

Supports dynamic values.

***

**Mobile Image**

The image to display for mobile resolutions.

Supports dynamic values.

***

**Mobile Image Orientation**

Adds the [orientation](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/orientation) requirement to the media breakpoint i.e.
`@media (orientation: landscape)`

Options:
1. Exclude - don't specify the orientation.
2. Landscape - specify the `landscape` orientation.
3. Portrait - specify the `portrait` orientation.

_Requires the `Tag` control is set to `picture`_

***

**Tablet Image**

The image to display for tablet resolutions.

Supports dynamic values.

***

**Tablet Image Orientation**

Adds the [orientation](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/orientation) requirement to the media breakpoint i.e.
`@media (orientation: landscape)`

Options:
1. Exclude - don't specify the orientation.
2. Landscape - specify the `landscape` orientation.
3. Portrait - specify the `portrait` orientation.

_Requires the `Tag` control is set to `picture`_

***

**Desktop Image**

The image to display for desktop resolutions.

Supports dynamic values.

***

**Desktop Image Orientation**

Adds the [orientation](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/orientation) requirement to the media breakpoint i.e.
`@media (orientation: landscape)`

Options:
1. Exclude - don't specify the orientation.
2. Landscape - specify the `landscape` orientation.
3. Portrait - specify the `portrait` orientation.

_Requires the `Tag` control is set to `picture`_

***