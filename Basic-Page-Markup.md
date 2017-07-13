Each page can have a unique logo that appears in the banner next to the site logo. Each page has a title that appears at the top of the page.

```
%%image = Arch.jpg
%%title = Computer Archeology
```

# Include

One markup file can include another.

```
%%include ../Hardware.mark
```

# Headings

Headings are specified in familiar github markdown format. Headings are automatically added to the page's navigation tree.

```
# Level one
## Level two
## More
# Back to level one
```
# Bullets

```
* Item
* Item
* Item
```

# Links

```
[some text](url)
[url]
```

# Tables

```
|= Header A | Header B |
| Item      | Item     |
| Item      | Item     |
```

# Blocks

A line that begins with ```{{{``` marks the beginning of a block of lines. The block ends with a line that contains only ```}}}```.

Types of blocks:
*  ```{{{``` A &lt;pre> formatted area (no &lt;p> elements are added)
*  ```{{{HTML``` A block of pure HTML that is not processed at all
*  ```{{{PlayMe``` A block of lines given the "playMe" styling class
*  ```{{{Memory``` A block of lines that contain tables of memory mappings (more on this below)

Other tokens on the end of the braces are used to match CSS styling. These generate regular, plain ```{{{``` described above but with class style. For instance:
*  ```{{{plainCode``` matches class style ```block_plainCode```
