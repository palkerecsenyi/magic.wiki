# Introduction
A box container is a neat and simple way of containing forms, prompts and other important information within a page. A box container is specifically designed to be used as a full-width object (outside of columns), but can be used within columns too. A box is _not_ the equivalent of a _card_ in Bootstrap.
# Using boxes
To use a box, add the following code, preferably outside of any rows (although this still works fine):
~~~~
<div class="box">
  contents...
</div>
~~~~
[Demo](https://palkerecsenyi.github.io/magic/demos/demo2.html)
### Fluid box
Boxes can also be made 'fluid' (fill the whole area of their container) by adding the class `box-fluid`:
~~~~
<div class="box box-fluid">
  contents...
</div>
~~~~
That's it. Boxes can contain any other tags and will resize accordingly.
### Intended usage
Boxes can be effectively applied to several pages in a variety of ways, although their intended usage is, for example, a login box on a login page.
![Intended usage](https://image.ibb.co/dUOAjw/image.png)
More generally, boxes are intended to be used as full-width containers for contents that do some action, rather than just provide information. `Projects` are designed as column-contained information-providing versions of boxes.