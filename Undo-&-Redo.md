>  This document refers to an upcoming release of re-frame v0.8.0  (although most of the facilities outlined in here do exist in earlier versions too) 

re-frame comes with a built-in undo/redo story which is quite powerful and easy to use. 

### How It works

First, a reminder:  application state is stored in app-db.  Only an event handler can change this state. Only by the action of an event handler does something happen that we may want to undo. 

So when we talk about undoing an action, we are talking about simply going back to the app-db state which existing before an event handler ran.

So, if the user performed an action like `[:delete-item 42]` and they want to undo it, then we must reinstate the version of app-db which existed prior to the event handler running. 

So, we can create an undoable event if we: 
  1. take a copy of what's in app-db, and saving it somewhere
  2. then, run the event handler, presumably causing a change to app-db. 

Later, to undo this event, we simply re-instate the saved-away app-db state. That's it. The action will have been undone. 

### Won't that Be Expensive?

Wait on! 

Won't this business about "saving copies of app-db" take a lot of RAM?  What happens if the user has performed 50 undoable actions?  I'd need 50 copies of app-db saved away, covering those last 50 actions. Yikkes. 50 copies.

It turns out this is unlikely to be a problem.  The value in `app-db` is a map, which is an immutable data structure. Via the magic of "structural sharing", two copies/versions of `app-db` will share common state. Under the covers, our 50 copies will be sharing a massive amount of state. 

As a result, no!, the 50 copies will not be very expensive. 


### Just Tell Me How To Do It

You use `undoable` middleware on the event handlers whose actions you wish to make undoable.


```
  (require [re-frame.undo :as undo] ...
```

And then ...

```
(re-frame.core/register-handler 
  :your-handler-id
  (undo/undoable "This explains the action")
  (fn [db [_]] ...))
```

That's it. The `undoable` middleware saves/checkpoints the current state of app-db BEFORE the event handler runs. 

### Widgets

There's going to be widgets, right?  There has to be a mechanism by which the user can choose to undo or redo.  I'm thinking of buttons:  an undo button, and a redo button, although perhaps they are menu items.  Something. But let's assume buttons.

And these two buttons are going to have to be disabled if there is nothing to redo, or undo.  And, if the user clicks the buttons, we need a way to cause the undo or redo to happen. 

### Disabling The Buttons

These subscriptions allow you to disable/enable your buttons. 

```
;; Boolean. Is there anything to undo?
(subscribe [:undos?])   

;; Boolean. Is there anything to redo?  Ie. have we undone one or more actions? 
(subscribe [:redos?])   
```

Just to be clear: this comes baked into re-frame. The handlers for these queries are already written. 

### Button click 

When one of these buttons gets clicked, these events can be dispatched: 
```
(dispatch [:undo])  
(dispatch [:redo]) 
```

Just to be clear: this comes baked into re-frame. The handlers for these events are already written. 

### Displaying Actions

Sometimes you want more than just two buttons. 

If you are feeling fancy, you'd like to present the user with a list of the recent undoable actions they have performed, and allow them to select "a point in time" to which they can undo. If so, you'll need these:

```
;; a vector of strings. Explanations ordered oldest to most recent
(subscribe [:undo-explanations])  

;; a vector of strings. Ordered from most recent undo onward
(subscribe [:redo-explanations])
```

Should you provide lists which allow for user navigation of past or future actions, notice that you can actually supply the number of undos/redos you'd like to perform: 
```
(dispatch [:undo 10])   ;; the number of undos to perform is optional, defaults to 1
(dispatch [:redo 10])   ;; the number of redos to perform is optional, defaults to 1
```

### Cleaning Up

If ever an exception happens, we've found this needs to be sent. 
```
(dispatch [::purge-redos])
```

### Configuration 

XXX call 