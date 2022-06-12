The Keyboard class contains methods for controlling/manipulating the keyboard.

## Methods
class cornelius.**Keyboard**

- ### `press()`
   Press any key

   **Parameters**
    - **key** *(int)*: Key to press
   
   **Raises**
   - **InvalidKeyException** *(CorneliusException)*: If key is not **_str_** or **_int_**

   **Returns** -> *None*

- ### `release()`
    Release any key

   **Parameters**
    - **key** *(int)*: Key to release
   
   **Raises**
   - **InvalidKeyException** *(CorneliusException)*: If key is not **_str_** or **_int_**

   **Returns** -> *None*

- ### `is_pressed()`
    Check if a key is pressed.

   **Parameters**
    - **key** *(int)*: Key to check
   
   **Raises**
   - **TypeError** *(Exception)*: If key is not **_str_** or **_int_**

   **Returns**
   - **True**: If the key is pressed
   - **False**: Otherwise