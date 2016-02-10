# How to contribute
1. Draw the icon in graphics vector editor. Most popular are Inkscape, Adobe Illustrator, Corel Draw
2. Save it as a SVG file.
3. Add this line into a SVG file. Use text editor.
``` <!-- (c) mapshakers 2016, Licence: CC0 1.0 Universal, www.mapshakers.com  --> ```
4. Edit ```id``` attribute in ```svg``` element. The ```id``` (name) of an icon must be unique. 
5. Append svg icon into **TTF** font using FontForge.
6. Append the item to a JSON list and fill required values.
7. Run build tool ```cd src | node app.js```
8. Push to GitHub

# Space in font reserved for mapkeyicons
```U+E000 -> U+F8FF```