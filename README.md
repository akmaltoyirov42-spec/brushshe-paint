# brushshe — a painting app

a desktop paint / image editor built in **python** with **customtkinter** for the UI and **pillow (PIL)** for all the actual image work. think MS Paint but a bit nicer looking, with light + dark themes. i got into this because i wanted to learn desktop GUI development properly — handling mouse events on a canvas, undo/redo, and editing real image pixels turned out to be way more involved (and more fun) than i expected.

runs on windows and linux.

![screenshot](https://raw.githubusercontent.com/limafresh/Brushshe/main/screenshot.png)

## what you can do

- **draw** with a brush — pick color, change thickness and shape
- **eraser, fill** (including gradient fill), **spray**, **eyedropper** (right-click to grab a color)
- **shapes** — rectangle, oval, line, bezier curve
- **text** with different fonts and sizes
- **stickers and frames** to decorate a picture
- **effects** — blur, grayscale, invert, contour and more
- **undo / redo** (ctrl+z / ctrl+y)
- **select** — rectangle, polygon, by-color, fuzzy select
- **zoom**, rotate, crop, resize the canvas
- **open** from a file or a URL, **save** to lots of formats (png, jpeg, gif, bmp, webp, pdf…)
- light + dark theme

## tech

- **customtkinter** — the modern-looking UI on top of tkinter
- **pillow (PIL)** — every image operation (drawing, filters, format conversion) goes through PIL
- the canvas is a tkinter canvas i draw onto, then mirror the changes into a PIL image so saving/effects work on real pixels
- undo/redo is its own little history stack (`Brushshe/core/bhhistory.py`)

the code is split up like:

```
Brushshe/
  main.py        entry point
  core/          brush, history, compositing, bezier math
  gui/           menus, toolbars, gallery, dialogs
  assets/        icons, fonts, frames, stickers
```

## run it

needs python 3.

```bash
git clone https://github.com/akmaltoyirov42-spec/brushshe-paint.git
cd brushshe-paint
pip install customtkinter Pillow
python Brushshe/main.py
```

## what's next

- add a layers system (right now it's a single flat canvas — layers would be the big upgrade)
- a couple more brush types (calligraphy / textured)
- keyboard shortcut cheatsheet inside the app
- maybe a basic plugin/add-on of my own to learn the add-on system

## credits

this is built on the open-source [Brushshe](https://github.com/limafresh/Brushshe) project by limafresh (GPL-3.0) — i used it to learn customtkinter + PIL. the stickers, icons and fonts are theirs / their listed sources. credit for the original app and artwork goes to them.
