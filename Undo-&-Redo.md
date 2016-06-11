>  This document refers to an upcoming release of re-frame v0.8.0  (although the facilities outlined in here do exist in earlier versions too) 

re-frame comes with a built-in undo/redo story which is quite powerful and easy to use. 

### How It works

First, a reminder:  application state is stored in app-db.  Only an event handler can change this state. Only by the action of an event handler does something happen that we may want to undo. 

So when we talk about undoing an action, we are talking about simply going back to the app-db state which existing before an event handler ran.

So, we can create an undoable event if we: 
  1. take a copy of what's in app-db, and saving it somewhere
  2. then, run the event handler, presumably causing a change to app-db. 

Later, to undo this event, we simply re-instate the saved-away app-db state. That's it. The action will have been undone. 

### Won't that Be Expensive?

Wait on! Won't this business about "saving copies of app-db" take a lot of RAM?  What happens if the user has performed 50 undoable actions?  I'd need 50 copies of app-db saved away, covering those last 50 actions. Yikkes. 50 copies.

It turns out this is unlikely to be a problem.  The value in `app-db` is a map, which is an immutable data structure. Via the magic of "structural sharing", two copies/versions of `app-db` will share common state. Under the covers, our 50 copies will be sharing a massive amount of state. 

As a result, no!, the 50 copies will not be very expensive. 


### Tell me how to do it? 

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

### Other parts of the infrastructure

There's going to be widgets, right?  An undo button.  And a redo button. 

And these two buttons are going to have to be disabled, if there is nothing to redo, or undo.  And, if the user clicks the buttons, we need a way to cause the undo or redo to happen. 

### Disabling the buttons

There's these subscriptions available.  They return a stream of Booleans. 

```
;; boolean. Is there anything to undo? Anything "saved"?
(subscribe [:undos?])   

;; boolean. Is there anything to redo?  Ie. have we undone something.
(subscribe [:redos?])   
```

### Displaying Actions

If you want to present to the user a list of the undoable actions they have performed, and allow them to select "at point in time" to which they can return, then you'll need theses:

```
;; a vector of strings. Explanations ordered oldest to most recent
(subscribe [:undo-explanations])  

;; a vector of strings. Ordered from most recent undo onward
(subscribe [:redo-explanations])
```

### Making It Happen

There's events can be dispatched,  presumably on button press, or upon user selection of an undo/redo "explanation" to which they would like to return: 
```
(dispatch [:undo 10])   ;; the number of undos to perform is optional, defaults to 1
(dispatch [:redo 10])   ;; the number of redos to perform is optional, defaults to 1
```

### Cleaning Up

If ever an exception happens, we found this needed to be send. 
```
(dispatch [::purge-redos])
```

### Configuration 

XXX call 