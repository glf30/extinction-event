# Extinction Event

We'll start with an uninteractive website and end up at this highly interactive (if not revolutionary) [web app](https://ci-wdi-900.github.io/extinction-event/).

In between, we'll be adding a fair amount of JavaScript to make that happen!

### Setup And Guidelines

* You should get familiar with the `index.html` file. You are also absolutely welcome to add IDs and classes to make your querying easier or just more in your own personal style.

* Similarly, you should get accustomed to what's in `style.css` although you won't need to change anything in there.

* But you could and should notice that there are two `transition` rules being applied. These make it so that when those rules are changed--`width` on an `img` or `opacity` on the `li`s in the `ul`--those changes happen over 2 seconds, producing a neat effect.

### How To Achieve Extinction - A Walkthrough

1. The first step is our `ol`. The `li`s in there should all have an event listener on them that give them a `line-through` effect on them when they are clicked. The solution here is following the same pattern we did before--query the element, make a function that affects that target, then tie them together with an event listener--we have two options for this:
    * Either we'll need to query ALL of the elements with `querySelectorAll`, which will return an array (or array-like collection) that we can loop through, putting the same event listener on EACH individual item in the collection. 
   
3. The third one is a little different, but basically the same. We're just using images instead of `li`s, and you can find them by their surrounding `div` instead of `ol`/`ul`.
4. But this last step, the Meteor Me button mass extinction, is hugely different. How do we affect ALL the items we've covered so far on one single button press? It's not actually _that_ different. We'll just have to have a function that, when run, loops through all three sets of elements, applying the correct effect to each set. 
And you're DONE.


### Stretch Goals

* Use `forEach` instead of a loop. [This is a pretty good in-depth article on `forEach`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach), but you don't need to read the entire thing to use it!
* Make helper functions for your CSS changes. Right now, you may find yourself doing the `style` changes twice; once in the event listener on each item, and once in your "Meteor Me" button code. But you could write a helper function that takes in a node element and runs the `opacity` change (and one each for the other two!), and then call that on the element you want to change. It's not a huge win (Write Everything Twice, and that's exactly what we're doing), but it's a good exercise for when we DO need this kind of helper function.
