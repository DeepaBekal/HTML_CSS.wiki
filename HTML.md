>__Hyper Text Markup Language, is a markup language to describe web pages.__  

* This gives info of version of html to the browser.  
```javascript
<!DOCTYPE html>  
```
*Use shortcut html:5 followed by tab, the html tags of head, body is auto typed in the Sublime Text Editor.Sava a html file with .html extension*  

* __Opening tag:__  
```javascript
<tag>
```  

* __Closing tag:__  
```javascript
</tag>
```   

* __Basic contents of html file: tags html, head, body:__
```javascript
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Document</title>
</head>
<body>
  
</body>
</html>
```

* __specifies language code__  
```javascript
<html lang="en">
```  

* __specifies the character encoding for HTML5 document.__  
UTF-8 is character encoding for Unicode. 
```javascript
<meta charset="UTF-8">    //new way of defining charset attribute in HTML5
```
 

* __specifies the character encoding for HTML4 document.__  
```javascript
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
```


* __meta tag:__    
It is defined always inside head tag of HTML document. Metadata is the information about the data. Meta tag provides metadata of the HTML document. Information like keywords, author, last modified. Metadata wont be visible on the page but will be machine parsable.  


* __title tag:__  
Name entered in title tag is displayed in the tab area in the browser for each web page.  

* __Heading tag : h1, h2, h3, h4, h5, h6__  
H1 - usually used for heading  
H2 - usually used for sub-heading  
```javascript
<h1>enter content</h1>
```
More heading tags are H3, H4, H5, H6.  

* __Paragraph tag: p , normal sized paragraph text:__    
```javascript
<p>enter content</p>
```

* __To comment:__  
```javascript
<!-- enter comment-->
```

* __Italics:__  
```javascript
<em>data</em>
```


* __Bold:__  
```javascript
<strong>data</strong>
```  


* __Line break/new line:__  
```javascript
</br>  //at the end of line
```
  
* __unordered list:list with bullets__
```javascript
  <ul>
    <li></li>
  </ul>
```

* __ordered list:numbered list, no bullets__  
```javascript
<ol>
<li>enter content</li>
<li>enter content</li>
</ol>
```