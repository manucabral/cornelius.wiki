The Cursor class contains methods for controlling the mouse.

## Methods
_class_ cornelius.**Cursor**
- ### `get()`
  Gets the current cursor position

  **Returns ->** _(tuple)_ with the next items
  - **x** _(int)_: The vertical position in pixels
  - **y** _(int)_: The horizontal position in pixels
  - **point** _(POINT)_


- ### `set(x, y)`
  Sets the cursor position (in pixels)

  **Parameters**
  - **x** _(int)_: The vertical position in pixels
  - **y** _(int)_: The horizontal position in pixels

  **Returns ->** _None_

- ### `press(button, repeat)`
  Press a mouse button
  
  **Parameters**
  - **button** _(int)_: The button id to press (1: left, 2: right)
  - **repeat** _(int)_: The number of times to press, default 1

  **Returns ->** _None_

- ### `is_pressed(button)`
  **Parameters**
  - **button** _(int)_: The button id to check (1: left, 2: right)

  **Returns ->** _(boolean)_ True if pressed, False otherwise

## Constants
- _class_ cornelius.Cursor.**RIGHT_BUTTON**
- _class_ cornelius.Cursor.**LEFT_BUTTON**