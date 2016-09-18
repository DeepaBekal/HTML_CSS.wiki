>__Cascading Style Sheet, is a style sheet language used for describing appearance/presentation of a document written in markup language.__  

* __To give color to HTML element is possible through style:Inline style:__  
  
HTML   
```css
<h2 style="color : blue"> enter content </h2>    
```
* __Better way: Creating Cascading Style Sheet__  
Another way of doing the style is by creating .css file and referring to tag/id/class of HTML and using CSS elements to style HTML elements.  

Refer to class in style sheet using period "."  
HTML  
```css
<h2 class="blue">enter content </h2>  
```
CSS
```css
<style>
	.blue{
		color:blue;
	}
</style>
```
Same class can be applied to many elements which needs to be in blue.

* __Another way: create style tag in the HTML sheet itself :__  
 
HTML 
```css
<style>
h2{
    color:blue;
}
</style>
```

* __To set font size in CSS: font-size__  

HTML
```css
<style>
	p{
	  font-size: 16px;	<!-- very important to mention "px"-->
	}
</style>
```

* __To set a font type in CSS : font-family__  

HTML
```css
<style>
	p{
	  font-family: Sans-serif;
	}
</style>
```
Default fonts available are : Serif, Sans-serif, Monospace.  

----
Google fonts can be used and a link should be created in the head section of html :
```css
<link href="https://fonts.googleapis.com/css?family=Lobster" rel="stylesheet" type="text/css">  
```
----

* __To set a default font in absence of the specified font__  

HTML
```css
<style>
	p{
	  font-family: Helvetica, Sans-serif;
	}
</style>
```