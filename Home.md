# Learning Log

## Glossary
### Web Basics
- **Web:** connected computers that have websites
- **Server:** computers that host websites
- **Client:** devices that access websites
- **Browser:** softwares that are used to specifically access websites on the client end

### Websites are written with three different programming languages:
- **HTML(Hyper Text Markup Language):** markup language that structures websites
- **CSS(Cascading Style Sheets):** modifies aesthetic attributes of websites
- **Javascript:** adds real-time interactions

## HTML Essentials

HTML is written using tags that instantiate its functions. Tags adopt the form: '<' ⌢ tag_name ⌢ '>'. Some tags are declared in the form: '<' ⌢ tag_name ⌢ '>' ... '<' ⌢ '/' ⌢ tag_name ⌢ '>', where ... represents the content within the scope of the functionality of the tag. Further, tags could have attributes to declare additional information about its function: '<' ⌢ tag_name ⌢ attribute_name ⌢ '=' ⌢ attribute_value ⌢ '>'.

`<!DOCTYPE HTML>`: signifies that the version of HTML that is running is up to date

`<meta charset = "utf-8>`: declares how texts are rendered

### Structure tags

`<html> ... </html>`: marks the beginning and the end of the webpage code

`<head> ... </head>`: helps the browser render the webpage

`<nav> ... </nav>`: section of a code for navigation links

`<title> ... </title>`: declares the name of the website that is shown in the tab, search results, bookmark etc

`<body> ... </body>`: what is shown on the webpage

### Text tags

`<h1> ... </h1>`: level-1 heading text

`<p> ... </p>`: paragraph text

`<br>`: adds line break

`<em> ... </em>`: italicize text

`<strong> ... </strong>`: bold text

`<ul> ... </ul>`: unordered lists(bullet point notes)

`<ol> ... </ol>`: ordered lists

`<li> ... </li>`: items within a list

### Functional tags

`<a href = "url" target = "_blank"> ... </a>`: the content of the tag works as an anchor to another webpage whose address is declared in the attribute: url. Set the target attribute to "_blank" to open the link on a new tab.

`<img src = "image url" alt = "description" width = "width pixels" length = "length pixels" >`: displays an image of the url declared in the src attribute. alt determines the alternative text to display if the image doesn't load.

### Table

```
<table>                                // adds table
    <thead>                            // hold column label
        <tr>                           // add one row of header cells
            <th>...</th>               // header cells
        </tr>
    </thead>
    <tbody>                            // hold column body
        <tr>                           // first row
            <td>...</td>               // body cells
        </tr>
    </tbody>
</table>
```
### Other tags

`<!-- ... -->`: comments for the viewer of the code

## CSS Essentials

CSS code is implemented into the html code through the tag: `<style> ... </style>`. The content within the style tag generally consists of two parts: selector and declaration. Selectors determine the object to style, whereas the declaration determines how to specifically style the selected object.

A piece of CSS code is generally formatted in the following manner:

```
selector{
    declaration: declaration_value;
}
```

### Selector
There are different ways to select specific objects to style. 
First, "body" can be used as a selector to select all items in the html code:

```
body{
    declaration: declaration_value;
}
```
A specific category of tags can be selected by simply calling the name of the tag in the selector:

```
tag_name {
    declaration: declaration_value;
}
```

To select a specific instance of a tag, first assign a unique id as an attribute:

`<p id = "unique_id"> ... </p>`

Then, use the id of the tag as a selector and add a "#" before it to select that specific instance of it:

```
#unique_id{
    declaration: declaration_value;
}
```

Additionally, users can select a specific group of a tag by assigning a class attribute:

`<p class = "class_name"> ... </p>`

Then, use the name of the class as a selector and add a "." before it to select tags that belong to that specific class:

```
.class_name{
    declaration: declaration_value;
}
```

### Complex selector

To apply the style rules of multiple different classes to one element, simply declare the tag in the following way:

`<p class: "class_one class_2...> ... </p>`

To be more specific, you can also select a specific type of tag that belongs to the class:

`tag_name.class_name{...}`

Additionally, you can select items based on what parent tags they belong to. For instance, you can select all the "strong" tags within "h1" tags:

`strong h1{...}`

Or, all items in class_1 within "p" tags within "li" tags:

`li p .class_1{...}`

To apply the same style rules to different selectors, simply add a comma between them:

`li p .class_1, strong h1, p...{...}`

### Pseudo-classes

Use pseudo-classes to select items based on properties that cannot be expressed with other selectors:

`a:link{...}`: selects all links that has not been visited

`a:visited{...}`: selects all links that the user has visited

`a:hover{...}`: selects the item that the mouse is hovering above

`a:active{...}`: selects item that is activated(like a link when it's clicked)

`a:focus{...}`: selects items that are selected with the tab key

### Rules of Specificity

When style rules contradict, the more specific selector overwrites the less specific ones:

id > class > tag

When two selectors have the same level of specificity, the one that appears later in the code overwrites.

### Other methods of implementing CSS code

Another way to implement CSS style is to add the style rules as an attribute of a tag:

`<tag_name style = "property_1: property_1_value;..."> ... </tag_name>`

Elsewise, if you want to apply the same CSS rules to multiple webpages, write the CSS code on an external style sheet and link it to each webpage through the following code:

`<link rel = "stylesheet" type = "text/css" href = "location of the stylesheet">`

### Declarations

`font-family: sans-serif/serif/other_font_types`: displays default sans-serif/serif/etc font on the user's computer

`font-family: specific_font, font_type`: first renders the specific_font. If the specific_font doesn't exist, load the default font of the selected font_type on the user's computer

More font types: monospace, cursive, fantasy ... 

`font-size: x px`: declares font size with the absolute unit of x pixels

`font-size: x em`: declares font size as x times larger than the body font size

`font-weight: bold`: bold text

`font-style: italic`: italicize text

`line-height: x px/x em`: space in between lines of text

`text-align: center/right/etc`: aligns text

`text-decoration: underline`: underlines text

### Grouping

Style a group of objects using the following tags:

`<span> ... </span>`: select all the texts within its scope

`<div> ... </div>`: select all the elements within its scope and group them as a block

Assign the div tag a unique id to select that specific block of elements. Change the length or the width of that block in CSS:

```
#unique_id{
    width: x%;                          //precentage of the window width
    height: x units;
    overflow: visible/hidden/auto       //determines the visibility of elements that lie beyond the block area. Setting it to auto creates a scroll bar if there is an overflow
    overflow-x/overflow-y: visible/...  //controls overflow in only the x or y dimensions
}
```

### Box properties
Every element in HTML is considered as a box that consists of 4 parts as illustrated in the diagram below:

<img width="389" height="280" alt="CSS box model" src="https://github.com/user-attachments/assets/2c2a4648-cc48-4fa5-b959-a2894f97677d" />

Change the box properties of any element in CSS code:

```
selector{
    margin-left/...: x px/auto                                                                              //set to auto to center the box on the webpage
    border-left/...: x px(border thickness) solid/ridge/dotted/etc(border style) rgb(r,g,b)(border color)
    padding-left/...: x px                                                                                  //space between the content and the border
}
```

### Position

Use the position property to move elements around. 

`top/left/...: x px;`

There are three modes to position an element:

`position: relative;`: position the element in its default position but offset it through the top/left/... properties

`position: absolute;`: position the element with the exact coordinates as specified through the top/left/... properties on the webpage

`position: fixed;`: position the element with the exact coordinates as specified through the top/left/... properties on the window

Additionally, you can wrap/unwrap an element around another element/the border with the following properties:

`float: left/right/...;`: wrap element around other elements/the border in the specified direction

`clear: both/left/right;`: unwrap element around other elements/the border in the specified direction
