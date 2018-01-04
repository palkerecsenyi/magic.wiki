# Introduction
A very key component of a dynamic website is an intuitive and smart button. A typical button in Magic appears like this: 

![Magic Button](https://image.ibb.co/bV0nxG/image.png)
# Adding buttons
Adding a button is simple:
~~~~
<button class="btn btn-default">Text</button>
~~~~
If you have imported standard.js (and jQuery), you can also add a link to the button using the data-link tag:
~~~~
<button class="btn btn-default" data-link="https://www.google.com">Text</button>
~~~~
The button will then behave as a regular link and take the user to the page on clicking it. As with `a` tags, the link can be relative (e.g. data-link="html/index.html").

[Demo](https://palkerecsenyi.github.io/magic/demos/demo3.html)

The same styling (except data-link) is applied to `<input type="submit">`
# Button colours
Buttons can also be changed to have different colours with different class names:
* `btn btn-default` - default blue button
* `btn btn-red` - red button
* `btn btn-yellow`
* `btn btn-green`