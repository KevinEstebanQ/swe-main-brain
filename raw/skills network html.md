---
title: "Skills Network Editor"
source: "https://author-ide.skills.network/render?token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJtZF9pbnN0cnVjdGlvbnNfdXJsIjoiaHR0cHM6Ly9jZi1jb3Vyc2VzLWRhdGEuczMudXMuY2xvdWQtb2JqZWN0LXN0b3JhZ2UuYXBwZG9tYWluLmNsb3VkL0lCTURldmVsb3BlclNraWxsc05ldHdvcmstQ0QwMTAxRU4tU2tpbGxzTmV0d29yay9DaGVhdHNoZWV0cy9DMk0yJTIwY2hlYXRzaGVldCUyMHYxLjIubWQ_dD0xNzQ2MTIxMjE4IiwidG9vbF90eXBlIjoiaW5zdHJ1Y3Rpb25hbC1sYWIiLCJhdGxhc19maWxlX2lkIjoyNDQ3MiwiYWRtaW4iOmZhbHNlLCJpYXQiOjE3NTc0NDg4MTB9.7n2nQoieqose-NQmNvFP8StkjSdBUckhixUaumFMUy8"
author:
published:
created: 2026-05-10
description: "Skills Network Author IDE"
tags:
  - "clippings"
---
## Cheatsheet: HTML5 Overview

---
title: "Skills Network Editor"
source: "https://author-ide.skills.network/render?token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJtZF9pbnN0cnVjdGlvbnNfdXJsIjoiaHR0cHM6Ly9jZi1jb3Vyc2VzLWRhdGEuczMudXMuY2xvdWQtb2JqZWN0LXN0b3JhZ2UuYXBwZG9tYWluLmNsb3VkL0lCTURldmVsb3BlclNraWxsc05ldHdvcmstQ0QwMTAxRU4tU2tpbGxzTmV0d29yay9DaGVhdHNoZWV0cy9DMk0yJTIwY2hlYXRzaGVldCUyMHYxLjIubWQ_dD0xNzQ2MTIxMjE4IiwidG9vbF90eXBlIjoiaW5zdHJ1Y3Rpb25hbC1sYWIiLCJhdGxhc19maWxlX2lkIjoyNDQ3MiwiYWRtaW4iOmZhbHNlLCJpYXQiOjE3NTc0NDg4MTB9.7n2nQoieqose-NQmNvFP8StkjSdBUckhixUaumFMUy8"
author:
published:
created: 2026-05-10
description: "Skills Network Author IDE"
tags:
  - "clippings"
---
## Cheatsheet: HTML5 Overview

| Element | Description | Example |
| --- | --- | --- |
| <!-- --> | This tag denotes a comment in HTML, which is not displayed by a browser but can be useful to hide and document code. | ``` 1<!-- This is a comment --> ``` |
| <!DOCTYPE html> | All HTML documents must start with this declaration. It tells the browser what document type to expect. Note that this element has no ending tag. | ``` 123456789<!DOCTYPE html><html>    <head>      <!-- Metadata Here -->    </head>    <body>        <!-- Document Body Here -->    </body></html> ``` |
| <a href= “path”>link name</a> | This tag, called an “anchor tag” creates hyperlinks using the href attribute. In place of path enter the URL or path name to the page you want to link to. | ``` 1<a href="https://www.ibm.com">IBM</a> ``` |
| <body> | Contains the contents of the HTML document. It should contain all other tags besides the <head> element to display the body of the document. | ``` 123456789<!DOCTYPE html><html>  <head>    <!-- Metadata Here -->  </head>  <body>      <!-- Document Body Here -->  </body></html> ``` |
| <div> | Often used to separate sections in the body of a document in order to style that content with CSS. | ``` 123<div>This element has no particular semantic meaning but is often used in conjunction with CSS for styling purposes.</div> ``` |
| <h1> | Adds a level 1 heading to the HTML document. | ``` 1<h1>Thomas J. Watson</h1> ``` |
| <head> | Contains metadata and should be placed after the <html> tag and before the <body> tag. | ``` 123456789<!DOCTYPE html><html>    <head>        <!-- Metadata Here -->    </head>    <body>        <!-- Document Body Here -->    </body></html> ``` |
| <html> | The root element of an HTML document. All other tags in the document should be contained in this tag. | ``` 123456789<!DOCTYPE html><html>  <head>     <!-- Metadata Here -->  </head>  <body>      <!-- Document Body Here -->  </body></html> ``` |
| <img src=“path” width=“dim1” height=“dim2”> | This tag is used to place an img. In place of path insert a URL or a relative file path to the image location. Other optional attributes include width and height of the image in pixels. | ``` 1<img src=“https://upload.wikimedia.org/wikipedia/commons/7/7e/Thomas_J_Watson_Sr.jpg” width=“300” height=“300”/> ``` |
| <li> | Element that creates bulleted line items in an ordered or unordered list. Should be used in conjunction with the <ul> or <ol> tags. | ``` 1234<ul>    <li>Bullet point 1</li>    <li>Bullet point 2</li></ul> ``` |
| <link> | Used to link an external document, such as a CSS file, to an HTML document. | ``` 123<head>    <link rel=“stylesheet” href=“styles.css”></head> ``` |
| <meta> | Used to provide metadata about the HTML document. | ``` 123<head>    <meta name=“author” content=“Christopher Moore”></head> ``` |
| <ol> | Element that creates an ordered list using numbers. Should be used in conjunction with the <li> tag. | ``` 1234<ol>    <li>Numbered bullet point 1</li>    <li>Numbered bullet point 2</li></ol> ``` |
| <p> | This tag is used to identify a paragraph. It places a line break after the text it is enclosed in. | ``` 1<p>This is a paragraph of text. It can be as short or as long as needed.</p> ``` |
| <script> | Used to embed JavaScript in an HTML document. | ``` 123<script>    alert(“Hello World”);</script> ``` |
| <table> | This tag is used to denote a table. Should be used with <tr> (defines a table row) and <td> (defines a table cell within a row) tags. The <th> tag can also be used to define the table header row. | ``` 1234567891011121314<table>  <tr>    <th>Header cell 1</th>    <th>Header cell 2</th>  </tr>  <tr>    <td>First row first cell</td>    <td>First row second cell</td>  </tr>  <tr>    <td>Second row first cell</td>    <td>Second row second cell</td>  </tr></table> ``` |
| <td> | Denotes a cell within a row, within a table. | ``` 1<td>Cell Content</td> ``` |
| <th> | Denotes the header cells within a row within a table. | ``` 1234567891011121314<table>  <tr>    <th>Header cell 1</th>    <th>Header cell 2</th>  </tr>  <tr>    <td>First row first cell</td>    <td>First row second cell</td>  </tr>  <tr>    <td>Second row first cell</td>    <td>Second row second cell</td>  </tr></table> ``` |
| `<title>` | Defines the title of the HTML document displayed in the browser’s title bar and tabs. It is required in all HTML documents. It should be contained in the <head> tag. | ``` 123456789<!DOCTYPE html><html>    <head>        <title>Document Title</title>    </head>    <body>        <!-- Document Body Here -->    </body></html> ``` |
| <tr> | Denotes a row within a table. | ``` 1234567891011121314<table>  <tr>    <th>Header cell 1</th>    <th>Header cell 2</th>  </tr>  <tr>    <td>First row first cell</td>    <td>First row second cell</td>  </tr>  <tr>    <td>Second row first cell</td>    <td>Second row second cell</td>  </tr></table> ``` |
| <ul> | Element that creates an unordered list using bullets. Should be used in conjunction with the- tag. | ``` 1234<ul>    <li>Bullet point 1</li>    <li>Bullet point 2</li></ul> ``` |