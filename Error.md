# Introduction
An `error` class in Magic is not really an error. It corresponds with 'alerts' in Bootstrap. It's used to display responses to user interactions, like errors or successes.
# Adding errors
To add an error indicating a problem (which will adopt the size of any container), use the following code:
~~~~
<div class="error problem">
  content...
</div>
~~~~
or to indicate success:
~~~~
<div class="error success">
  content...
</div>
~~~~
[Demo](https://palkerecsenyi.github.io/magiclib/demos/demo4.html)

In the future, many more colors and states may be implemented, as well as a way to make errors dismissable.