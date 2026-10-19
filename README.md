## 🇬🇧 English
![logo](logo.jpg)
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
- ### Colors
    > Provides ANSI codes for foreground and background colors.

    ### Available Colors

        Foreground:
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

        Background:
        - reset
        - red
        - green
        - yellow
        - blue
        - purple
        - cyan
        - gray

    - ### Methods
        - `get_color_rgb(fg=(255, 255, 255), bg=(0, 0, 0))`
            > Returns a dictionary of ANSI color codes for the given RGB values. Each color must contain three integers between 0 and 255.

            ```python
            from pytermkit import Colors

            codes = Colors.get_color_rgb(fg=(255, 80, 80), bg=(20, 20, 20))
            print(codes["fg"] + codes["bg"] + "Example" + "\x1b[0m")
            ```

<br>
<hr>

- ### Cursor
    > Provides useful methods for controlling the cursor.
    - ### Methods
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

- ### Fonts
    > Provides ANSI codes for text styles.

    > [!WARNING]
    > This class has no methods; styles are stored in the `Fonts.font` dictionary.

### Available Fonts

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

- ### Term
    > Provides utility methods to set terminal colors and text styles, clear the screen, and print text.
    - ### Methods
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

<br>
<hr>

## 🇹🇷 Türkçe
![logo](logo.jpg)
### Python için hafif terminal araç kiti

> [!NOTE]
> ANSI kaçış kodlarını kullanarak terminal renkleri, yazı biçimleri, imleç kontrolü ve yardımcı işlevler sağlar. Standart kütüphane dışında bağımlılığı yoktur.

> Versiyon: 1.0

<br>

## İndirme
```bash
git clone https://github.com/UlasKuzgunDev/pytermkit
```

Projeyi GitHub arayüzü üzerinden ZIP olarak da indirebilirsiniz.

<br>

## Kullanım
`pytermkit.py` dosyasını projenize ekledikten sonra sınıfları içe aktarabilirsiniz:

```python
from pytermkit import Cursor, Fonts, Term

Term.set_color("green", "reset")
Term.set_font(("bold", True))
print("Merhaba, terminal!")
Term.set_font(("reset", True))
Term.set_color("reset", "reset")

Cursor.save()
Cursor.to_column(1)
Cursor.restore()
```

<br>

## Sınıflar
- ### Colors
    > Ön plan ve arka plan renkleri için ANSI kodları sağlar.

    ### Mevcut Renkler

        Foreground:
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

        Background:
        - reset
        - red
        - green
        - yellow
        - blue
        - purple
        - cyan
        - gray


    - ### Metotlar
        - `get_color_rgb(fg=(255, 255, 255), bg=(0, 0, 0))`
            > Verilen RGB değerleri için ANSI renk kodlarını sözlük olarak döndürür. Her renk üç adet, 0 ile 255 arasında tam sayı içermelidir.

            ```python
            from pytermkit import Colors

            codes = Colors.get_color_rgb(fg=(255, 80, 80), bg=(20, 20, 20))
            print(codes["fg"] + codes["bg"] + "Örnek" + "\x1b[0m")
            ```

<br>
<hr>


- ### Cursor
    > İmleç için kullanışlı metotlar barındırır.
    - ### Metotlar
        - `up(n=1)`
            > İmleci yukarı hareket ettirir.
        - `down(n=1)`
            > İmleci aşağı hareket ettirir.
        - `right(n=1)`
            > İmleci sağa hareket ettirir.
        - `left(n=1)`
            > İmleci sola hareket ettirir.
        - `to_column(n)`
            > İmleci belirtilen sütuna taşır. Sütun numarası 1 veya daha büyük olmalıdır.
        - `hide()`
            > İmleci gizler.
        - `show()`
            > İmleci gösterir.
        - `save()`
            > İmlecin konumunu kaydeder.
        - `restore()`
            > İmleci kaydedilen konuma götürür.


<br>
<hr>

- ### Fonts
    > Yazı biçimleri için ANSI kodları sağlar.

    > [!WARNING]
    > Metot barındırmaz; biçimler `Fonts.font` sözlüğünde tutulur.

### Mevcut Fontlar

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
> Biçim kodlarına `Fonts.font[font_name][durum]` şeklinde erişilir. `durum` değeri `True` ise biçim etkinleştirilir, `False` ise devre dışı bırakılır.

> [!WARNING]
> `reset` kodu tüm yazı biçimlerini ve ön plan/arka plan renklerini sıfırlar.

<br>
<hr>

- ### Term
    > Terminal renklerini ve yazı biçimlerini ayarlamak, ekranı temizlemek ve metin yazdırmak için yardımcı metotlar sağlar.
    - ### Metotlar
        - `set_color(fg="reset", bg="reset")`
            > Ön plan ve arka plan rengini isimle ayarlar. Renk adları `Colors` sınıfındaki listelerden seçilir.
        - `set_fg_color(color)`
            > Yalnızca ön plan rengini ayarlar.
        - `set_bg_color(color)`
            > Yalnızca arka plan rengini ayarlar.
        - `set_color_rgb(fg=(255, 255, 255), bg=(0, 0, 0))`
            > Ön plan ve arka plan rengini RGB değerleriyle ayarlar. Her renk üç adet, 0 ile 255 arasında tam sayı içermelidir.
        - `set_font(fnt)`
            > Yazı biçimini ayarlar. `fnt`, `("bold", True)` biçiminde bir ikilidir; biçimi kapatmak için `False` kullanılır.
        - `clear()`
            > Terminal ekranını temizler.
        - `clear_line()`
            > Geçerli satırı temizler.
        - `typewriter(*args, delay=0.05, sep=" ", end="\n")`
            > Metni karakter karakter yazdırır. `delay`, karakterler arasındaki saniye cinsinden bekleme süresidir.
        - `add_lines(n=1)`
            > Belirtilen sayıda boş satır ekler.

    ```python
    from pytermkit import Term

    Term.set_color("red", "reset")
    Term.typewriter("Yavaşça yazdırılan metin", delay=0.03)
    Term.set_color("reset", "reset")
    ```