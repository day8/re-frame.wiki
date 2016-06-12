>  This document refers to an upcoming release of re-frame v0.8.0  (although most of the facilities outlined in here do exist in earlier versions too) 

re-frame comes with a built-in undo/redo story which is quite powerful and easy to use. 

### How It works

A reminder:  
  - application state is stored in app-db
  - only an event handler can change this state

So, only event handlers do things that we might want to undo. When we talk about undoing an user-initiated action, we are really talking about returning app-db to the state which existed before the event handler ran.

If the user clicked something which caused `(dispatch [:delete-item 42])` and that user now wants to undo their action,  we don't have to bother remembering how to reverse the action (add an item back in at a certain place?>).  Instead, we simply reinstate the version of app-db which existed prior to the event handler running. 

When the old state is reinstated, the GUIs will rerender and, bingo, we're back to where we were before they caused `(dispatch [:delete-item 42])` to happen. 

So, in summary, to create an undoable event:
  1. immediately before the event handler runs, we save a copy of what's in app-db
  2. run the event handler, presumably causing a change to app-db
  3. later, if we need to undo this event, we simply re-instate the saved-away app-db state.

### Won't that Be Expensive?

Wait on! 

Won't this business about "saving copies of app-db" take a lot of RAM?  What happens if the user has performed 50 undoable actions?  I'd need 50 copies of app-db saved away, covering those last 50 actions. Yikkes. 50 copies.

It turns out this is unlikely to be a problem.  The value in `app-db` is a map, which is an immutable data structure. When an immutable data structure is changed, it shares as much state as possible with the previous version of itself via a method called "structural sharing".  Under the covers, our 50 copies will be sharing a lot of state because they are 50 incremental revisions of the same map. 

So, no!, the 50 copies is unlikely to be very expensive. 

### Just Tell Me How To Do It

You use `re-frame.core/undoable` middleware on the event handlers whose actions you wish to make undoable. Like this:

```
(re-frame.core/register-handler 
  :your-handler-id
  (re-frame.core/undoable "This explains the action")
  (fn [db [_]] ...))
```

That's it. The `undoable` middleware saves (checkpoints) the current state of app-db BEFORE the event handler runs. 

In my experience, you won't want every event handler to be `undoable`.  Which is easy. Just don't add `undoable` middleware on those event handlers.  This gives you flexible, low level control over what is, and isn't, undoable.

### Widgets

There's going to be widgets, right?  There's got to be a way for the user to undo and redo. I'm thinking of buttons:  an undo button, and a redo button, although perhaps you'd prefer equivalent menu items.  Something. But let's assume buttons.

And these two buttons must be disabled if there's nothing to redo, or undo.  And, if the user clicks one of them, we need a way to cause the undo or redo to happen. 

### Disabling The Buttons

These subscriptions will allow you to disable/enable your buttons appropriately. 

```
;; Boolean. Is there anything to undo?
(subscribe [:undos?])   

;; Boolean. Is there anything to redo?  Ie. has the user undone one or more times? 
(subscribe [:redos?])   
```

Just to be clear: these subscriptions are a part of re-frame. You just use them.


### Button click 

When one of these buttons gets clicked, you'll be dispatching one of these: 
```
(dispatch [:undo])  
(dispatch [:redo]) 
```

Just to be clear: handlers for these events are already written. You just use them.

### The Result

Here's how an undo button might be coded:
```
(defn undo-button 
  []
   (let [undos?  (subscribe [:undos?])]       ;; only enable the button when there's undos
     (fn []
       [:input {:type "button" 
        :value "undo"
        :disabled  (empty? @undos?)
        :on-click #(dispatch [:undo]) }]])))   ;; clicking will undo the latest action   
```

### Displaying Actions

Sometimes you want a more sophisticated user experience.  

A list of recent undoable actions can be presented to the user, and they might navigate this list, and be allowed to undo to "a point in time". They might want to undo multiple steps with one mouse click. 

If so, you'll need to show the list of past actions. When you supply undoable middleware, you can provide an "explanation" which describes what happened. This list can be obtained:
```
;; a vector of strings. Explanations ordered oldest to most recent
(subscribe [:undo-explanations])  

;; a vector of strings. Ordered from most recent undo onward
(subscribe [:redo-explanations])
```

If the user chooses to undo multiple actions in one go, notice that you can supply the number in the events:
```
(dispatch [:undo 10])   ;; undo 10 actions 
(dispatch [:redo 10])   ;; redo 10 actions 
```

### Cleaning Up

If ever an exception happens, we've found this needs to be sent. 
```
(dispatch [::purge-redos])
```

### Configuration 

XXX call 