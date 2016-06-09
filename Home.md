The goal of this page is to describe how a React component should be specified for development.

### Sample Component Spec

**Component Name:** `<Layer/>`

**Component Description:** `A modal overlay, often containing a Form or any other child.`

***
### Props
***
**Prop:** `align`

**Type:** `string`

**Possible Values:** `center|top|bottom|left|right`

**Default Value:** `none`

**Description:** `Which direction the layer contents should emanate from.`
***
**Prop:** `closer`

**Type:** `boolean`

**Possible Values:** `true|false`

**Default Value:** `false`

**Description:** `Adds a visible control to close the layer. If the caller provides a node, it is the caller's responsibility to listen to events from the node.`
***
**Prop:** `onClose`

**Type:** `function`

**Possible Values:** `function () {...}`

**Default Value:** `function () {}`

**Description:** `Function that will be called when the user clicks on the closer control. Clicking the closer control does not automatically cause the Layer to be removed. The recipient of this callback can still decide whether to continue rendering the Layer or not.`
