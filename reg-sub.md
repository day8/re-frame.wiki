>  This document describes features in the upcoming v0.8.0 release of re-frame 
>  See discussion:  https://github.com/Day8/re-frame/issues/170

>  THIS DOCUMENT IS STILL UNDER CONSTRUCTION

This document describes a replacement for `re-frame.core/register-sub`. 

This replacement, called `re-frame.core/reg-sub`, is a significant improvement and it should immediately become your preferred method of registering subscriptions. 

It allows us to write subscriptions handlers without ever using `reaction` directly.  subscription handlers defined via `reg-sub` are completely pure functions.

### Use

`reg-sub` takes two or three parameters:
  - the id of the subscription being registered. A key work. Typically namespaced in bigger apps. 
  - optional: a feeder function - this supplies the "input signals" which feed into this 
  - a computation function 

 
### Example

```clj
(reg-sub :showing
  (fn [db _]        ;; db, is the value in app-db
    (:showing db))) ;; I repeat:  db is a value. Not a ratom.  And this fn does not return a reaction, just a value.
```