Components take props inputs and return React elements describing what should render on the screen.

Components can be written as functions or classes.

If part of your UI will be reused or is complex, extract it into its own component.

"All React components must act like pure functions with respect to their props."

They can't modify their props - they must update state to change their output.

You can use state to render conditionally.

propTypes allows for type checking of props.

defaultProps allows for setting of defaults.

Snapshot testing ensures your UI doesn't change unexpectedly.