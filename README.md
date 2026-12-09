![logo](logo.png)
![pytermkit demo](demo.gif)

English | [Türkçe](README.tr.md)

### A lightweight terminal toolkit for Python

> [!NOTE]
> Provides terminal colors, text styles, cursor control, and utility functions using ANSI escape codes. It has no dependencies outside the standard library.

> Version: 1.0

<br>

## Download
```bash
git clone https://github.com/UlasKuzgunDev/pytermkit
```

You can also download the project as a ZIP file through the GitHub interface.

<br>

## Usage
Add `pytermkit.py` to your project, then import the classes you need:

```python
from pytermkit import Cursor, Fonts, Term

Term.set_color("green", "reset")
Term.set_font(("bold", True))
print("Hello, terminal!")
Term.set_font(("reset", True))
Term.set_color("reset", "reset")

Cursor.save()
Cursor.to_column(1)
Cursor.restore()
```

<br>

## Classes
### Colors
> Provides ANSI codes for foreground and background colors.

#### Available Colors

**Foreground:**
- reset
- red
- green
- yellow
- blue
- purple
- cyan
- gray
- light_red
- light_green
- light_yellow
- light_blue
- light_purple
- light_cyan
- light_gray

**Background:**
- reset
- red
- green
- yellow
- blue
- purple
- cyan
- gray

#### Methods
- `get_color_rgb(fg=(255, 255, 255), bg=(0, 0, 0))`
  > Returns a dictionary of ANSI color codes for the given RGB values. Each color must contain three integers between 0 and 255.

  ```python
  from pytermkit import Colors

  codes = Colors.get_color_rgb(fg=(255, 80, 80), bg=(20, 20, 20))
  print(codes["fg"] + codes["bg"] + "Example" + "\x1b[0m")
  ```

<br>
<hr>

### Cursor
> Provides useful methods for controlling the cursor.

#### Methods
- `up(n=1)`
    > Moves the cursor up.
- `down(n=1)`
    > Moves the cursor down.
- `right(n=1)`
    > Moves the cursor to the right.
- `left(n=1)`
    > Moves the cursor to the left.
- `to_column(n)`
    > Moves the cursor to the specified column. The column number must be at least 1.
- `hide()`
    > Hides the cursor.
- `show()`
    > Shows the cursor.
- `save()`
    > Saves the cursor position.
- `restore()`
    > Moves the cursor to the saved position.

<br>
<hr>

### Fonts
> Provides ANSI codes for text styles.

> [!WARNING]
> This class has no methods; styles are stored in the `Fonts.font` dictionary.

#### Available Fonts

- reset
- bold
- italic
- underline
- double_underline
- blink
- reverse
- hidden
- strike

> [!TIP]
> Access style codes with `Fonts.font[font_name][status]`. Use `True` to enable a style and `False` to disable it.

> [!WARNING]
> The `reset` code resets all text styles and foreground/background colors.

<br>
<hr>

### Term
> Provides utility methods to set terminal colors and text styles, clear the screen, and print text.

#### Methods
- `set_color(fg="reset", bg="reset")`
    > Sets the foreground and background colors by name. Color names are selected from the lists in the `Colors` class.
- `set_fg_color(color)`
    > Sets the foreground color only.
- `set_bg_color(color)`
    > Sets the background color only.
- `set_color_rgb(fg=(255, 255, 255), bg=(0, 0, 0))`
    > Sets the foreground and background colors using RGB values. Each color must contain three integers between 0 and 255.
- `set_font(fnt)`
    > Sets a text style. `fnt` is a pair such as `("bold", True)`; use `False` to disable the style.
- `clear()`
    > Clears the terminal screen.
- `clear_line()`
    > Clears the current line.
- `typewriter(*args, delay=0.05, sep=" ", end="\n")`
    > Prints text one character at a time. `delay` is the wait time between characters, in seconds.
- `add_lines(n=1)`
    > Adds the specified number of blank lines.

    ```python
    from pytermkit import Term

    Term.set_color("red", "reset")
    Term.typewriter("Text printed slowly", delay=0.03)
    Term.set_color("reset", "reset")
    ```
