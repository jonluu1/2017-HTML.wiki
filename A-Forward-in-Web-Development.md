# A Forward in Web Development
__What is HTML and the Internet__

## A Brief History
Tim Berners-Lee created the world wide web or the WWW which we call the Internet.  This Internet was initially used by the government and academia to exchange information.  

### Components to the Internet 
1. HTML:: (HyperText Markup Language) the language that people us to create and share documents on the internet
2. URI/URL:: (Universal Resource Identifier/Universal Resource Locator) a 'link' that refers a HTML file somewhere on the Internet
3. HTTP:: (HyperText Transfer Protocol) allow people to exchange these documents

### HTML
HTML initially created to share research documents.  People from academia would post their studies on the Internet for other people in academia to reference or read.  While HTML was very simple when it was first created, it has developed into something much more.

One key thing about HTML is that it is a ```markup``` language.  Markup is a system of using annotating a document that makes it different from the rest of the document.  As stated in the name, we are "marking up" our text document to present them in a nice way for other people to see.  In HTML we'll be using tags ```<>```.  All of our markup is interpreted by an application, in our cause a web browser.    

##### Anatomy of HTML
Here is some example code
```
<!DOCTYPE html>
<html>
    <head>
        <title>This is a title</title>
    </head>
    <body>
    <h1>This is a first level heading</h1>
    *This is some text*
    </body>
</html>
```
We will now break this simple web page.

```!DOCTYPE``` The doctype is a declaration of what standard we will be using.  In html there are many different standards.  Some examples include HTML4, HTML5, and XHTML.

```html```  This is called the root element.  It is a wrapper for the entire document.  

```head```  The area inside the ```head``` tag contain data that we tell the browser to use.  In our case, the head contains the ```title``` tag which tells the browser what the name of our window or tab is.

```body```  The area here is what is displayed to the users in the browser.  In our case we have a ```h1``` tag which is a header tag.  We will covers these at a later time.

### Git What?
This course will be utilizing [Github](https://github.com/), a repository hosting website.  This is where we will be syncing and uploading our code to.  This is also where you will be submitting code for me to grade.  Please copy the link for your Github profile [here](https://docs.google.com/forms/d/e/1FAIpQLScSDdrBMHAI-zwR2DKX1exVO7tI4kd9VGQdviGoOgfSlM6PVg/viewform?usp=sf_link).