The minimal demo does a few basic things. It creates a single task that gets the time from the Linux kernel and displays it on the screen. The things to note are:

1. The task needs to check if 'q' has been pressed so it knows to exit. To do so it has to do a few things
    - Each tick the task first calls [`fetchEvents`](https://alxhoff.github.io/FreeRTOS-Emulator/group__tum__event.html#gab2044a019bdb4c1ceae68a634a461694) which triggers the TUM Event library to poll the SDL backend for any new events.
    - [`inputQueue`](https://alxhoff.github.io/FreeRTOS-Emulator/group__tum__event.html#gaf223cc1048747ffd25a530af9d4ac76b) then provides a fresh buttons lookup table from the TUM Events library.
    - The buttons mutex is taken to allow for safe access to the buttons lookup table
    - The buttons lookup table is queried to see if Q was pressed. This is done using the macro <br>
         ```#define KEYCODE(CHAR) SDL_SCANCODE_##CHAR```<br>
      as all key scancodes are actually the SDL library scancodes. More information on them can be found [here](https://wiki.libsdl.org/SDL_Scancode).
2. The task then wants to draw a string on the screen. To do this a few things are required.
    - It must call [`vBindDrawing`](https://alxhoff.github.io/FreeRTOS-Emulator/group__tum__draw.html#ga1e230292238f37d3dc8b9c6f27819c7d) which bind the OpenGL Context to that thread, allowing it to draw using the TUM Draw API. This is the only drawing task and as such the task only calls this in its init code.
    - The Linux kernel is then queried for the REALTIME clock value, done using the `struct timespec` variable `the_time` and the syscall `clock_gettime`. This returns the time in the format that is detailed [here](https://linux.die.net/man/3/clock_gettime).
    - A string is formatted using `sprintf` which is then queried for its size using [`tumGetTextSize`](https://alxhoff.github.io/FreeRTOS-Emulator/group__tum__draw.html#ga8e11da21f36bfa4805706ba5a3166e35) that will place the text's size in the variable `our_time_strings_width` and return `0` on success.
    - If `0` was returned then we have obtained the string's theoretical width on the screen and we can then draw it in the middle of the screen using a call to [`tumDrawText`](https://alxhoff.github.io/FreeRTOS-Emulator/group__tum__draw.html#ga271da4c94fa34c1f1def2adf07137201).
     - To show the newly drawn text on the screen we must trigger the screen to be updated, such that all changes can be drawn to the screen. This is done by calling [`vDrawUpdateScreen`](https://alxhoff.github.io/FreeRTOS-Emulator/group__tum__draw.html#ga7b09f253bfddbd5151e7b062845f2c2d).
3. Finally the task sleeps for 1000 milliseconds (1 second) using [`vTaskDelay`](https://www.freertos.org/a00127.html).