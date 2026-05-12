---
title: "Skills Network Editor"
source: "https://author-ide.skills.network/render?token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJtZF9pbnN0cnVjdGlvbnNfdXJsIjoiaHR0cHM6Ly9jZi1jb3Vyc2VzLWRhdGEuczMudXMuY2xvdWQtb2JqZWN0LXN0b3JhZ2UuYXBwZG9tYWluLmNsb3VkL0lCTURldmVsb3BlclNraWxsc05ldHdvcmstQ0QwMTAxRU4tU2tpbGxzTmV0d29yay9SZWFkaW5ncy9Nb2R1bGUlMjAyL0NvbW1vbi1IVE1MLUVsZW1lbnRzLm1kP3Q9MTc0NjEyMTI2OCIsInRvb2xfdHlwZSI6Imluc3RydWN0aW9uYWwtbGFiIiwiYXRsYXNfZmlsZV9pZCI6MjQ0NzksImFkbWluIjpmYWxzZSwiaWF0IjoxNzU3NDQ4ODEzfQ.Ea8y0rjY0k_BVHFUmCjT0xoAKO8-fvz92PaHF2_SDqA"
author:
published:
created: 2026-05-10
description: "Skills Network Author IDE"
tags:
  - "clippings"
---
## Common HTML Elements

This reading will introduce you to the most common HTML elements you need to know as a web developer. The HTML elements described in this reading are key to your learning.

Estimated time needed: **25** minutes

## Objectives

After completing this reading section, you will be able to:

1. Use titles and headings to label information
2. Insert text using the paragraph element
3. Insert line breaks on a page
4. Add links to different sections of a page and other pages
5. Create a list of items
6. Add a table of data
7. Insert an image

## HTML Setup

Recall that an HTML document must always start by specifying the DOCTYPE. The entire content is then enclosed within an `<html>` tag. Within this tag, the content is further segregated into either the `<head>` or `<body>` elements of the code. The `<head>` tag contains all the metadata about the page, and the `<body>` tag contains the content that is displayed to the end user.

As per this setup, an empty HTML document without content or metadata should look as follows:

```html
123456789<!DOCTYPE html><html>    <head>        <!-- Metadata goes here -->    </head>    <body>        <!-- Content goes here -->    </body></html>
```

## Browser Tab Title

The title of the page appears on the browser tab when you open a webpage in the browser. For example, if you open [Google](https://www.google.com/) in a new tab, the browser title will display as “Google” along with the Google logo.

You can define the browser title using the `<title>` tag, which is placed within the `<head>` section of your HTML markup as follows:

```html
123<head>    <title>Sample Page Title</title></head>
```

## Page Headings

You can separate your information into different sections by using headings, as can be seen in this reading. HTML defines six different font sizes for headings. Each heading represents a different level of importance and text size.

HTML headings are defined with the following tags: `<h1>`, `<h2>`, `<h3>`, `<h4>`, `<h5>`, and `<h6>`. The number in these tags specifies the importance, with `<h1>` being the largest heading and `<h6>` being the smallest heading.

Since this element defines the content within a web page, it should be placed in the `<body>` section of your markup as follows:

```html
1234<body>    <h1>Most Important (and Largest) Heading</h1>    <h6>Least Important (and Smallest) Heading</h6></body>
```

## Adding Text

The `<p>` tag should be used to insert text into your HTML document. This element stands for paragraph and includes any text content, whether it is a single word or a 10-page essay.

Since this element defines content within a web page, it should be placed in the `<body>` section of your markup as follows:

```html
1234567<body>    <h1>Most Important (and Largest) Heading</h1>    <p>This is some text. The content within this paragraph element can be as short or as long as needed.</p>    <h6>Least Important (and Smallest) Heading</h6>    <p>This is another paragraph of text.</p></body>
```

## Using Line Breaks

A line break is used to complete one line and continue the remaining text  
at the start of a new line, like what was just done here.

This can be useful in many scenarios, such as when writing addresses. You can use the `<br>` tag to insert a line break in HTML. This is **not** a container tag and therefore does not have an end tag.

```html
123<body>    <p>This is some text that needs to be split up <br>here, <br>here, and <br>here.</p></body>
```

## Add Links to Other Pages

Web pages can link to other pages or other places on the same page via a *hyperlink*. The `<a>` tag defines a hyperlink in HTML, followed by the `href` attribute to define the destination address of the hyperlink.

Hyperlinks are normally inserted into text so that when you click some hyperlinked text, it takes you to the destination. For example, if you want to hyperlink the word “IBM” to the official IBM website, you can use the `<a>` tag with the `href` attribute as shown below:

```html
1 <a href="https://www.ibm.com">IBM</a>
```

In the example above, anytime a user clicks the “IBM” text, the IBM website will open in the current tab.

If you want a hyperlink to open a certain destination in a new tab, you can do so by adding `target="_blank"` to the `<a>` tag as follows:

```html
1 <a href="https://www.ibm.com" target="_blank">IBM</a>
```

Hyperlinks are also able to link to other places on the same page. You can link to the top of the current page in either of the following two ways:

```html
12 <a href="#">Top of Page</a> <a href="#top">Top of Page</a>
```

To link to a different section of the page, you can use the id of the section you want to link to, as follows:

```html
12345 <a href="#section">Link to section</a> ... <h1 id="section">Section</h1>
```

## Create a List

To create a list of items, you can use the `<ol>` (ordered list) tag for numbered lists and the `<ul>` (unordered list) tag for bulleted lists.

Each point within a list will be enclosed by a `<li>` opening and closing tag, which represents a *list item*. This same tag is used for both ordered and unordered lists.

```html
1234567891011121314<!-- Unordered List --><ul>    <li>This is a bullet point </li>    <li>The items in this list have no particular order </li>    <li>Each item will appear as a bullet, rather than a number </li></ul><!-- Ordered List --><ol>    <li>This is an ordered list </li>    <li>The items in this list have a particular order </li>    <li>Each item will be numbered, starting from 1 </li>    <li>This is the fourth point in the list </li></ol>
```

## Add a Table

Tables are often required to format data, as shown below.

![Table](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-CD0101EN-SkillsNetwork/Readings/Module%202/images/table.png)

A table is created with HTML using the `<table>` tag. Within the table, each row of data is represented using the `<tr>` (table row) tag. The column or row headings can be specified by the `<th>` (table heading) element. Finally, each data element within the table cells is specified using the `<td>` (table data) tag.

```html
12345678910111213141516171819202122<table>    <tr>        <th>Heading 1</th>        <th>Heading 2</th>        <th>Heading 3</th>    </tr>    <tr>        <td>H1 - Data Item 1</td>        <td>H2 - Data Item 1</td>        <td>H3 - Data Item 1</td>    </tr>    <tr>        <td>H1 - Data Item 2</td>        <td>H2 - Data Item 2</td>        <td>H3 - Data Item 2</td>    </tr>    <tr>        <td>H1 - Data Item 3</td>        <td>H2 - Data Item 3</td>        <td>H3 - Data Item 3</td>    </tr></table>
```

## Add an Image

Images can be added within a web page by using the `<img>` tag. Both external images (for instance, from the internet) and local images (for instance, files saved on your computer) can be used in this tag.

To add an image, you need to know the image file name and include it in the ‘src’ attribute. The ‘src’ attribute specifies an external resource that you want to link, such as the URL of an image. If you are referencing a file online, you can insert the URL of the image in this attribute. If you want to insert a local image, you should insert the file path of the image relative to the location of your HTML file.

The `<img>` tag also requires the ‘alt’ attribute, which defines alternative text to be displayed in the event the image cannot be loaded and when a screen reader is used.

The size of an image can also (optionally) be specified using the ‘width’ and ‘height’ attributes, with the numbers listed in pixels.

```
1234
```

## Congratulations

Congratulations! You have learned about some of the most common HTML elements you will be using as a web developer. Feel free to refer to this page as a reference when creating your own HTML documents.