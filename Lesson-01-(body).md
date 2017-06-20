# Lesson 01 - ```body```
The ```<body>``` element is very simple to understand.  It hold the body of the document.  All of our text, link, images, etc. will go here.  There isn't enough time for me to go into depth for all the elements that can go into the ```<body>``` element so we will focus the the main ones that we will be using.  

### Headings
The headings element is denoted using the tag ```<hX>``` where X is a number between one(1) and six(6).As the heading number increases, it will less important.  
```html
<h1>This is heading 1</h1>
<h2>This is heading 2</h2>
<h3>This is heading 3</h3>
<h4>This is heading 4</h4>
<h5>This is heading 5</h5>
<h6>This is heading 6</h6>
```
This is what it would look like

# This is heading 1
## This is heading 2
### This is heading 3
#### This is heading 4
##### This is heading 5
###### This is heading 6

## Paragraphs
The paragraph elements is defined using the tag ```<p>``` and is used to wrap a block of text into a paragrpah.
  
```html
<p>The quick brown fox jumps over the lazy dog</p>
```

While text without this tag will default to this, we wrap our text in the ```<p>``` tag so that we can reference it or apply attributes to it later.

## Break
The break element is defined by just using the tag ```<br>```.  This will cause a "break" in the line or a line skip.
```html
<p>The<br>quick<br>brown<br>fox<br>jumps<br>over<br>the<br>lazy<br>dog</p>
```
The code here will look a little like this
```
The
quick
brown
fox
jumps
over
the
lazy
dog
```

## Link
The link element is defined using the ```<a>``` tag.  When using ```<a>```, it needs to be given an attribute.

#### Attributes
Attributes provide additional information about HTML elements.  _**ALL**_ HTML elements can have attributes.  The attributes are specified in the starting tag of an element and will come in as ```name = "value"```.

When using the ```<a>```, it need an attribute of the URL that the link will go to.  The attribute that is used with ```<a>``` is called ```href``` which stands for hypertext reference. In between the ```<a>``` tags will be what the hyperlink will say.
```html
<a href="https://github.com/jonluu1/2017-HTML/wiki">Class Wiki</a>
```
This would look like this
[Class Wiki](https://github.com/jonluu1/2017-HTML/wiki)