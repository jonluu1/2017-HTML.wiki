# Lesson 01 - ```head```

The ```head``` element is used by the programmer to store metadata, or data about data, for our webpage.  This data can be read by our browser but will mainly not be displayed to the viewer.  frequently, the metadata will hold information about the document title, styles, link, scripts, and various other types of metadata.  The following tags _can_ be used for metadata.  ```title```, ```style```, ```meta```, ```link```, ```script```, ```base```.

### ```<title>```
The  ```<title>``` element is used to define the title of the document.  The information provided by the  ```<title>``` tag can 
* define the title of the tab
* provide a title when the page is added to favorites
* display a title for the page when it it looked up with a search engine.
```
<head>
  <title>Page Title</title>
</head>
```
Within this ```<head>``` element, there is a ```<title>``` element that the browser will call upon.

### ```<style>```
The ```<style>``` element is used to define information about styles in the document.  We will go into more depth about styles when we incorporate ```<style>``` with CSS.

### ```<link>```
The ```<link>``` element is used to link the site to an external style sheet.  Like the ```<style>``` element, we will go into more depth when we learn CSS.

### ```<meta>```
The ```<meta>``` element is used for a splattering of metadata including, but not limited to
* Character Sets
    + ```<meta charset="UTF-8">``` 
* Page Description
    + ```<meta name="description" content="HCCS Computer Class">```
* Keywords
    + ```<meta name="keywords" content="HTML, CSS, JavaScript, HCCS">```
* Author
    + ```<meta name="author" content="Jonathan Luu">```
There are more ```<meta>``` tag but we will really just be focusing on these.  If you want see the list of some other ```<meta>``` tag, there is a link [here](https://gist.github.com/kevinSuttle/1997924).

### ```<script>```
The ```<script>``` elements is used for client-side, on your machine, JavaScript.  We will touch the ```<script``` element a little right now but go into more depth in Lesson 03 when we learn JavaScript.

### ```<base>```
The ```<base>``` element sets the base URL for other URLs in the page.  We will not be using this as our sites only be accessible on _Github_ and our computers.