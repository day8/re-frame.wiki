re-frame comes with a built in undo/redo story which is quite powerful and easy to use. 

### How It works

A reminder:  application state is stored in app-db.  Only an event handler can change this state. Only by the action of an event handler does something happen that we may want to undo. 

So when we talk about undoing an action, we are talking about simply going back to the state which existing before an event handler ran.

So, we can create an undoable event if we: 
  1. take a copy of what's in app-db, and saving it somewhere
  2. run the event handler, presumably causing a change to app-db. 

Later, to undo this event, we simply re-instate the saved-away state into app-db. That's it. The action will have been undone. 

### Won't that Be Expensive?

Wait on! Won't this "saving copies of app-db"  business be expensive.  What happens if I want to allow the user to undo up to 50 times?  I'd have to have 50 copies of app-db saved away, covering those last 50 actions. Yikkes. 50 copies.

But, actually, this is not a problem at all because ClojureScript uses immutable data structures, and that means two version of a data structure, like the map in app-db, will "share" a lot of state.  The version of app-db before one event and after it, will share most state. 

As a result, no, the 50 copies will not be very expensive. They'll be sharing a lot fo state and will likely NOT take up too much more room than a single copy of app-db.  So it is all very efficient, almost for free. 


### What do I do? 

You use `undoable` middleware on the event handlers whose actions you wish to make undoable.

```
(re-frame.core/register-handler 
  :your-handler-id
  (undoable "String that explains your action, optional")
  (fn [db [_]] ...))
```

That's it. 

### Other parts of the infrastructure

There's going to be widgets, right?  An undo button.  And a redo button. 

And these two buttons are going to have to be disabled, if there is nothing to redo, or undo.  And, if the user clicks the buttons, we need a way to cause the undo or redo to happen? 

### Disabling the buttons

There's two subscriptions available to you.  They return a stream of booleans. 

```
(subscribe [:undos?])
(subscribe [:redos?])
```

If we'd like to potentially undo an action, we must save the state in app-db BEFORE the action happens. 

Event handlers are the only way that state changes. So if we want to undo an action,  we just need to save the state BEFORE we perform the action.  Before the event handler is run.  

This can be done via middleware. 


```
```

```
(register-handler :your-handler
  ; this middleware from re-frame.core is all you need to enable undo
  (undoable "String that explains your action, optional")
  (fn [db [_]] ...))
```