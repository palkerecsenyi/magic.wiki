# Introduction
A very important part of any website is to have a user-friendly navigation bar. With Magic, you can make simple responsive navbars with very little markup.
# Basics
Unlike many other libraries, Magic will automatically begin styling any `nav` tag it sees. By default, all navbars are fixed (they remain with the user while they're scrolling. So to start building a navbar:
~~~~
<body>
  <!--Do NOT put a container here-->
  <nav>
    ...
  </nav>
~~~~
This will start a navbar. A navbar in Magic consists of two key parts: an icon placed on the left and menu items placed on the right. On tablets and below, these will stack on top of each other.
### Icon
##### Vector icon
Firstly, let's add an icon (with the class `nav-brand`). Magic prefers you to use a Scalable Vector Graphic (SVG) file in your navigation bar, as it will automatically adapt to the correct size and change to match the colour. To add an icon:
~~~~
<nav>
  <a href="#">
    <svg class="nav-brand">
      ...
    </svg>
  </a>
</nav>
~~~~
##### Text icon
You can also use plain text in place of your icon:
~~~~
<nav>
  <a class="nav-brand-text">
    Brand
  </a>
  ...
</nav>
~~~~
### Menu items
Most importantly, any menu probably needs to contain some menu items! Most websites have about 4, 5 or 6 menu items by default. Magic also likes 4, 5 or 6 menu items, but it will adapt to whatever amount you have. To add menu items:
~~~~
<nav>
  <a href="#">
    <svg class="nav-brand">
      ...
    </svg>
  </a>
  <ul class="nav-items">
    <li class="nav-item"><a href="#">Home</a></li>
    <li class="nav-item"><a href="#">About us</a></li>
    <li class="nav-item"><a href="#">Pricing</a></li>
    <li class="nav-item"><a href="#">Contact us</a></li>
  </ul>
</nav>
~~~~
[Demo](https://palkerecsenyi.github.io/magic/demos/demo5.html)

That's it. 