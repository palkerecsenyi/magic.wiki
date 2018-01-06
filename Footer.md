# Introduction
Magic includes a footer, designed to go universally on the bottom of each page. Of course, it's fully responsive.
# Basic footer
A footer in Magic consists of a 'body' and a 'bottom'. The body contains a column for text and one for links. The bottom is a darker stripe designed for copyright text.
To make a basic footer in Magic:
~~~~
<!--close all container divs-->
<footer class="default"> <!--default can be replaced with red, yellow or green-->
  <div class="body"> <!--Main body-->
    <div class="content">
      <h1>Content</h1>
      <p>Add text as much as you want. Just make sure you have a H1 followed by a P.</p>
    </div>
    <div class="links">
      <ul>
        <li class="header">Links</a></li>
        <li><a href="#">About us</a></li>
        <li><a href="#">Contact us</a></li>
        <li><a href="#">Privacy</a></li>
      </ul>
    </div>
  </div>
  <div class="bottom"> <!--Darker stripe-->
    <p>&copy; Example 2018 <span class="right-float">Terms and Conditions</span></p>
  </div>
</footer>
~~~~
As demonstrated above in the bottom bar, to add right-aligned text, just use `<span class="right-float"></span>` within the `p` tag.
Colours can be automatically set by adding one of the following classes to the `footer` tag: `default`, `red`, `green`, `yellow`.
This code will generate a basic, responsive footer.
# Link categories
You can actually add more columns of links, to separate categories. These will resize automatically:
~~~~
...
<div class="links">
  <ul>
    <li class="header">Group 1</li>
    <li><a href="#">Link 1</a></li>
    <li><a href="#">Link 2</a></li>
    <li><a href="#">Link 3</a></li>
  </ul>
  <ul>
    <li class="header">Group 2</li>
    <li><a href="#">Link 1</a></li>
    <li><a href="#">Link 2</a></li>
    <li><a href="#">Link 3</a></li>
  </ul>
</div>
...
~~~~
### Example bottom row
A typical example for a bottom footer bar would be a copyright message on the left and a 'back-to-top' button on the right:
~~~~
<head>
  <script defer src="https://use.fontawesome.com/releases/v5.0.2/js/all.js"></script>
  ...
</head>
<body>
  ...
  <footer>
    ...
    <div class="bottom">
      <p>&copy; Example 2018 <span class="right-float"><a href="#" class="link"><i class="fas fa-arrow-up"></i> Back to Top</a></span></p>
    </div>
  </footer>
</body>
~~~~
This would result in:
![](https://image.ibb.co/gWTf6b/image.png)
[Demo](https://palkerecsenyi.github.io/magic/demos/demo6.html)