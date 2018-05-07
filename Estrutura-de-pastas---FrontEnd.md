<!DOCTYPE html>
<html>
<head>
 <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
 <meta name="Author" content="Made by 'tree'">
 <meta name="GENERATOR" content="$Version: $ tree v1.7.0 (c) 1996 - 2014 by Steve Baker, Thomas Moore, Francesc Rocher, Florian Sesser, Kyosuke Tokoro $">
</head>
<body>
	<h1>Directory Tree</h1><p>
	<a href="#src">src</a><br>
	├── <a href="#assets">assets</a><br>
	│   └── <a href="#imgs">imgs</a><br>
	├── <a href="#components">components</a><br>
	│   └── <a href="#user">User</a><br>
	│   &nbsp;&nbsp;&nbsp; ├── <a href="#models">models</a><br>
	│   &nbsp;&nbsp;&nbsp; └── <a href="#signup">signup</a><br>
	└── <a href="#pages">pages</a><br>
	<br><br>
	</p>
	<p>

7 directories
	<br><br>
	</p>
	<hr>
	<p class="VERSION">
		 tree v1.7.0 © 1996 - 2014 by Steve Baker and Thomas Moore <br>
		 HTML output hacked and copyleft © 1998 by Francesc Rocher <br>
		 JSON output hacked and copyleft © 2014 by Florian Sesser <br>
		 Charsets / OS/2 support © 2001 by Kyosuke Tokoro
	</p>
</body>
</html>

## src
* All main source files goes here.
## assets
* All static assets of the app goes here.
## imgs
* All images of the app goes here.
## components
* All components of the app goes here.
* Components are small, self containing and shareable functionalities.
* E.g: header, footer, forms, sections etc;
## User
* This is an example of how to organize components.
* All components relative to an User goes here.
* The name must follow the pattern 'YourName'.
## models
* If the component has models, they goes here.
## signup
* The component itself, generally contain a .jsx and a .css
## pages
* All pages of the app goes here.
* Pages are big components, they are responsible for mounting the pages of the project, wrapping the little components of the project.
* E.g: HomePage.jsx render the html of the Homepage of the app, so it can use all others components like a header component or a form component.