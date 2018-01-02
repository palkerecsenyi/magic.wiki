## Introduction
Like most other CSS libraries, Magic uses a grid system to allow websites to be constructed with columns, rows and containers. A 'row' is a horizontal group of 12 columns (therefore allowing 1, 2, 3, 4, 6 and 12 column layouts).

## Using container, rows and columns.
### Containers
A `container` divider lays out a neat boundary for columns to go into. Most pages should be contained within a container. To create a `container`, add the following:
~~~~
<div class="container">
  contents...
</div>
~~~~

The largest visual difference will be the margins at either side of the page.
### Rows
All columns are contained inside rows, which (typically), are contained inside containers. A `row` is a horizontal group of 12 columns. Following on from the previous example, your code would look like this to implement a row.
~~~~
<div class="container">
  <div class="row">
    contents...
  </div>
</div>
~~~~
A row, by default, will have no visual implications, but are required for the functionality of columns.
### Columns
A `column` is a vertical group of elements, of which twelve are contained in a `row`. Each column in Magic is defined with the classes `col colX`, where X is the number of vertical spaces the column should occupy within the row. To continue our example:
~~~~
<div class="container">
  <div class="row">
    <div class="col col4">
      contents...
    </div>
    <div class="col col4">
      contents...
    </div>
    <div class="col col4">
      contents...
    </div>
  </div>
</div>
~~~~
[Demo](https://palkerecsenyi.github.io/magiclib/demos/demo1.html)

This would build three equally spaced columns within a row, each occupying 33.3333% of the row. Each div has the class `col4`, as three `col4`s add up to 12, which is a row. Many numbers are factors of 12, which is why it is the optimal number in this case. It can accomodate setups of:
* One full-width column
* Two half-width columns
* Three columns
* Four columns
* Six columns (each quite small)
* Twelve columns (each very small)
The `col` class name can't use decimal points. Only whole numbers 1-12.

Pages do not actually have to use evenly spaced columns. Any variance of columns works as long as the number following `col` adds up to 12.

## Next
[Box](https://github.com/palkerecsenyi/magiclib/wiki/Box)