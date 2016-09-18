>__Cascading Style Sheet, is a style sheet language used for describing appearance/presentation of a document written in markup language.__  

* __To give color to HTML element is possible through style:Inline style:__    
```css
<h2 style="color : blue"> enter content </h2>    //in the HTML file
```
* __Better way: Creating Cascading Style Sheet__  
Another way of doing the style is by creating .css file and referring to tag/id/class of HTML and using CSS elements to style HTML elements.  
Eg.for class: Refer to the class in style sheet using period "."
```css
HTML
<h2 class="blue">enter content </h2>
CSS
<style>
	.blue{
		color:blue;
	}
</style>
```
Same class can be applied to many elements which needs to be in blue.

* __Another way: create style tag in the HTML sheet itself :__  
```css
<style>
h2{
    color:blue;
}
</style>
```