## React Componet Spec wiki!

The goal of this page is to describe how a React component should be specified for development.

**Component Name:** `<Layer/>`
**Component Props:**

Prop: align
Type: string
Possible Values: center|top|bottom|left|right
Default Value: none
Description: Which direction the layer contents should emanate from.

Prop: closer
Type: boolean
Possible Values: true|false|{node}
Description: Adds a visible control to close the layer. If the caller provides a node, it is the caller's responsibility to listen to events from the node.

Prop: flush
Type: boolean
Possible Values: true|false
Description: Whether the contents are flush with the edges or not. Defaults to false.

onClose  function () {...}
Function that will be called when the user clicks on the closer control. Clicking the closer control does not automatically cause the Layer to be removed. The recipient of this callback can still decide whether to continue rendering the Layer or not.