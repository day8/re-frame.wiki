Of Interest:

  - A technique for forcing component re-creation <br>
    https://groups.google.com/forum/#!topic/reagent-project/tNY4gzk7TUY

  - Getting access to "props" (latest renderer params) in lifecycle functions <br>
    http://nils-blum-oeste.net/clojurescripts-reagent-using-props-in-lifecycle-hooks/

  - CSS Animation using React's CSSTransitionGroup <br>
    http://www.mattgreer.org/articles/a-game-made-with-reagent/

  - Can Reagent components work with html canvas? 
    https://www.reddit.com/r/Clojure/comments/3cq5hg/can_reagent_components_work_with_html_canvas/

  - Example Of Using DangerouslySetInnerHTML
    https://groups.google.com/forum/#!topic/reagent-project/PMZPUy5yBCc

  - On `index` as the key for a reagent component
    https://stackoverflow.com/questions/37164091/how-do-i-loop-through-a-subscribed-collection-in-re-frame-and-display-the-data-a/37186230#37186230


## Small FAQs:

### 1. How can I use an entity like "nbsp"

If you try to do this:
```clj
[:div  "hello" "&nbsp;" "there"]     ;; <--- note: attempt to use an entity
```
then you will see the string for the entity. Which is not what you want. 

Instead you should do this:

  1. Require in goog's string module...

  ```clj
  (:require [goog.string :as gstring])
  ```

  2. Use it like this ... 

  ```clj
   [:div "hello"  (gstring/unescapeEntities "&nbsp;") "there"]
  ```

Note that `unescapeEntities` relies on the DOM to produce a string with unescape entities;
in nodejs the DOM is unlikely to be available (unless you try using
[`jsdom`](https://www.npmjs.com/package/jsdom-global)).

### 2. How do I get props in component-will-receive-props

**Question**

So `:component-will-receive-props` is a function with this signature `(fn [this new-argv])`
How do I get new props from `new-argv` parameter. It’s a function.

**Answer**

`reagent.impl.util/extract-props`


### 3. Some Of My Attributes Don't Appear

**Question**

I want to render a table like:
```
[:table.table.table-bordered
 [:tbody
  [:tr
   [:th {:colspan "2"} "2"]]
  [:tr
   [:th 1]
   [:th 2]]]]
```
but, when I inspect the rendered HTML in the browser, there is no `colspan` property. What have I done wrong? 

**Answer**

https://github.com/reagent-project/reagent/issues/199


### 4. Using CommonJS modules

**Question**

I want to use some React components which are packed as CommonJS modules.  How do I do it?

**Answer**

http://stackoverflow.com/a/35734001

